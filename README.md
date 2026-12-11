# pfsense-testing

CyberCZ sandbox definition for **pfSense-Firewall** (apache/mysql-testing pattern).

- Glance image: `pfSense-Firewall`
- mgmt_user: `admin`
- flavor: `mcte.webdashboard`
- group: `freebsd`

Wazuh manager IP and MCTE tags come from `provisioning/playbook.yml`.
The agent also reads the firewall filter log at `/var/log/filter.log`.
Put image-specific behavior in `provisioning/roles/custom-configuration/tasks/custom.yml`.
