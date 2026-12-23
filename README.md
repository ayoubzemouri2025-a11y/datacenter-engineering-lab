# Data Center Engineering Lab

**Ayoub Zemouri · Electromechanical Engineer**

I hold an MSc in Electromechanical Engineering and have worked with medical imaging equipment and data center infrastructure. In this personal lab, I use Linux and Zabbix to investigate service failures and test how monitoring behaves during recovery.

[Case studies](#case-studies) · [Lab roadmap](docs/ROADMAP.md) · [Security operations track](docs/ROADMAP.md#security-operations-track)

## Case studies

| Investigation | What I verified | What remains open |
| --- | --- | --- |
| [CPU alert and automatic recovery](02-zabbix/case-study-002-cpu-trigger-recovery.md) | A 15% CPU threshold triggered a warning at 15:00:35. Zabbix cleared it 49 seconds later at 15:01:24. | External notifications were outside the test scope. |
| [Zabbix service recovery](02-zabbix/case-study-001-service-recovery.md) | I restored the server service and enabled it at startup. | The cause of the VM timing issue remains unresolved. |

## Lab architecture

```mermaid
flowchart TD
    A["Windows 11 host"] --> B["VirtualBox"]
    B --> C["Ubuntu Server 24.04"]
    C --> D["Zabbix 7.0"]
    D --> E["CPU threshold alert"]
    E --> F["Recovery recorded in event history"]
```

All examples use personal or simulated infrastructure. No employer or client systems are included.

## Objectives
- Administer and troubleshoot Ubuntu Linux services.
- Configure Zabbix monitoring, templates, triggers, SNMP and alerting.
- Document racks, devices, IP networks and cabling in NetBox.
- Build operational dashboards with Grafana.
- Simulate industrial equipment and Modbus TCP telemetry safely.
- Integrate these tools into a reproducible virtual data center.

## Training projects

| Area | Focus | Status |
| --- | --- | --- |
| [Linux](01-linux/README.md) | SSH, permissions, systemd, logs, networking, backup | In progress — service troubleshooting documented |
| [Zabbix](02-zabbix/README.md) | Host monitoring, triggers, templates, SNMP | In progress — CPU trigger and recovery verified |
| [NetBox](03-netbox/README.md) | Sites, 42U racks, devices, IPAM, cabling, API | Planned |
| [Grafana](04-grafana/README.md) | Zabbix data source, variables, dashboards | Planned |
| [SCADA](05-scada/README.md) | Simulated PLC, Modbus TCP, alarms, HMI | Planned |
| [Integrated lab](06-integrated-project/README.md) | Simulated cooling fault, monitoring, documentation | Planned |

## Environment
Initial lab: Windows 11 host, Oracle VirtualBox 7.2.20, Ubuntu Server 24.04, Zabbix 7.0. Additional components will be installed only after checking capacity and protecting the existing configuration.

## Learning plan
See the [24-week roadmap](docs/ROADMAP.md) and [lab evidence template](docs/LAB-TEMPLATE.md).

## How to evaluate a project
Each completed project should contain: objective, architecture, prerequisites, reproducible steps, configuration or code, sanitized screenshots, test evidence, troubleshooting notes and lessons learned.

## Security and confidentiality
Never commit credentials, tokens, private keys, production IP addresses, employer documentation or sensitive screenshots. Use synthetic data and review every file before publication. See [security guidance](docs/SECURITY.md).

## Current studies

I am preparing for CompTIA Security+ and Cisco CCNA. Zabbix Certified Specialist training is scheduled for January 2027. My next security project will use sample event logs to practise KQL and incident reporting.

_Last updated 23 December 2026._
