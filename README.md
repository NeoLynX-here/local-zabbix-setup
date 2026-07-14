# Zabbix 7.0 LTS Installation & Monitoring Test Report

## Environment

| Component        | Detail                        |
|------------------|--------------------------------|
| OS               | Ubuntu 26.04                   |
| Zabbix version   | 7.0 LTS                        |
| Components       | Server, Frontend, Agent        |
| Database         | MySQL                          |
| Web server       | Apache (mod_proxy_fcgi + PHP-FPM 8.5) |

## 1. Installation Summary

Followed the official [Zabbix](https://www.zabbix.com) packages guide for Ubuntu:
[Install and configure Zabbix](https://www.zabbix.com/download?zabbix=7.0&os_distribution=ubuntu&os_version=26.04&components=server_frontend_agent&db=mysql&ws=apache)

Steps performed:

1. Switched to root shell (`sudo -s`)
2. Added the Zabbix 7.0 repository for Ubuntu 26.04 and ran `apt update`
3. Installed `zabbix-server-mysql`, `zabbix-frontend-php`, `zabbix-apache-conf`, `zabbix-sql-scripts`, `zabbix-agent`
4. Created the `zabbix` MySQL database and user, granted privileges, temporarily enabled `log_bin_trust_function_creators`
5. Imported the initial schema via `server.sql.gz` into the `zabbix` database
6. Disabled `log_bin_trust_function_creators` after import
7. Set `DBPassword` in `/etc/zabbix/zabbix_server.conf`
8. Enabled Apache modules: `proxy`, `proxy_fcgi`
9. Restarted and enabled `zabbix-server`, `zabbix-agent`, `apache2`, `php8.5-fpm`
10. Completed setup via the web frontend at `localhost/zabbix`, which walks through the following wizard screens:
    1. **Welcome** — select language
    2. **Check of pre-requisites** — verifies PHP version, required PHP extensions, timezone settings, etc. (showed "satisfied" for all checks)
    3. **Configure DB connection** — database type, host, port, database name, user, and password. These were **pre-filled automatically** since the frontend reads `/etc/zabbix/zabbix_server.conf` for the values already set in step 7
    4. **Zabbix server details** — name, host, and port the frontend uses to talk to the Zabbix server (for macros/status)
    5. **Pre-installation summary** — review of all settings before finalizing
    6. **Install** — writes the config to `/etc/zabbix/web/zabbix.conf.php`
    7. **Finish** — redirects to the login page
11. Logged in with the default credentials (`Admin` / `zabbix`) — **should be changed immediately** in a real deployment, since this is a well-known default

## 2. Gaps Found in the Official Documentation

While following the guide, two issues came up that the documentation doesn't call out:

- **MySQL server installation is not covered.** The guide assumes a database server is already installed and running (step d says "make sure you have database server up and running") but never lists the `mysql-server` package install or initial hardening/setup. This had to be done manually before proceeding to the schema import step.
- **Schema import time is misleading.** Running:
  ```
  zcat /usr/share/zabbix-sql-scripts/mysql/server.sql.gz | mysql --default-character-set=utf8mb4 -uzabbix -p zabbix
  ```
  took **over 2 minutes** with no progress output, which initially looked like a hang. It was not — the command was loading the full schema plus all built-in templates, and simply needed time to complete.

## 3. Monitoring Trigger Test — Disk Space Simulation

To validate that the Zabbix server was correctly monitoring and alerting, a disk space problem was simulated.

**Setup**
- **Host:** Zabbix server itself (localhost)
- **Command used:**
  ```bash
  fallocate -l 10G ~/test_large_file.img
  ```
  This instantly creates a 10GB file to consume free disk space and trip the "low disk space" trigger from the built-in Linux monitoring template.

**Observed behavior**
- On first run, the trigger **did not fire immediately**.
- After restarting the `zabbix-server` service, the problem **appeared correctly** in **Monitoring → Problems**.
- This suggests the disk-space check may have been on a polling interval that hadn't yet re-evaluated, or the item cache needed a refresh — restarting the server service forced an immediate re-check.

**Cleanup / resolution**
- Deleted the file:
  ```bash
  rm ~/test_large_file.img
  ```
- Confirmed the problem cleared and the trigger returned to **OK** state in Zabbix.

## 4. Other Zabbix Capabilities (Not Tested in This Setup)

The scope of this setup covered basic install, configuration, and a single disk-space trigger test. Zabbix supports a much wider feature set that wasn't exercised here but is worth noting for future reference:

**Monitoring methods**
- Agentless monitoring via SNMP, IPMI, JMX (Java), and SSH/Telnet checks
- Active checks (agent pushes data to server) vs passive checks (server polls agent) — useful behind NAT/firewalls

**Auto-discovery & scaling**
- Network discovery — auto-detect devices on a subnet by IP range/port
- Low-level discovery (LLD) — auto-create items/triggers for things like disk partitions, network interfaces, or containers without manual per-item setup
- Zabbix proxies — offload polling to remote sites/branch offices for distributed environments

**Visualization**
- Built-in dashboards, graphs, and network maps
- Official Grafana data source plugin — Zabbix data can be pulled into an existing Grafana instance alongside other sources (e.g. Prometheus, Loki)

**Alerting**
- Escalation chains (notify one contact, then another after N minutes if unacknowledged)
- Built-in media types: email, Telegram, Slack, PagerDuty, SMS gateways, custom webhooks
- Maintenance windows to suppress alerts during planned downtime

**Other features**
- Web monitoring — scripted multi-step HTTP scenarios (login flows, page load time, content validation)
- Business service monitoring / SLA reporting — roll up triggers into service-level uptime views
- Inventory management — track hardware/software asset info per host
- Templates — reusable item/trigger/graph sets (e.g. "Linux by Zabbix agent") for consistent monitoring across hosts
- Zabbix API — JSON-RPC API for automating host, user, and trigger management
- High availability — clustered Zabbix server nodes for HA deployments

## 5. Conclusion

Zabbix 7.0 LTS was successfully installed and configured on Ubuntu 26.04 with MySQL and Apache, and end-to-end alerting was validated using a simulated disk-space problem. The main install still needs a manual MySQL setup step that isn't in the official docs, and the schema import step should be expected to take a couple of minutes rather than appearing frozen.

---
*Report generated as part of Zabbix monitoring setup documentation.*
