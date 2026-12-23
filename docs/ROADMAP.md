# 24-Week Practical Roadmap

**Study target:** approximately 5 hours/week. Dates are flexible; advance based on verified competency.

| Week | Focus | Practical deliverable |
|---|---|---|
| 1 | Ubuntu VM audit | Resource and service inventory, sanitized |
| 2 | Linux essentials | SSH, users, permissions exercises |
| 3 | Linux troubleshooting | Diagnose and recover a test service |
| 4 | Zabbix fundamentals | CPU, RAM, disk and network monitoring |
| 5 | Zabbix templates | Reusable template and macros |
| 6 | Zabbix agents | Linux and Windows hosts |
| 7 | SNMP | Simulated network device monitoring |
| 8 | Alerting and discovery | Tested triggers and alert actions |
| 9 | NetBox installation | Accessible NetBox lab |
| 10 | DCIM inventory | Site, location, rack and devices |
| 11 | IPAM and cabling | VLANs, prefixes, interfaces and traces |
| 12 | NetBox API | Read-only inventory export |
| 13 | Grafana installation | Zabbix data source |
| 14 | Dashboard design | Core monitoring panels |
| 15 | Advanced visualization | Variables, thresholds and annotations |
| 16 | Operations dashboard | Documented dashboard export |
| 17 | SCADA fundamentals | PLC, HMI and signal model |
| 18 | Modbus TCP | Isolated register simulation |
| 19 | Simulated CRAH | Temperature and fan-state logic |
| 20 | Monitoring integration | Tested simulated alarm |
| 21 | Inventory reconciliation | NetBox and Zabbix mapping |
| 22 | Integrated dashboard | Cooling and host metrics |
| 23 | Fault investigation | Reproducible incident report |
| 24 | Final assessment | End-to-end demonstration |

## Security operations track

Use the Ubuntu and Zabbix lab to practise incident reporting before moving to security logs. These exercises are planned. The week numbers above refer to infrastructure work only.

| Stage | Study | Evidence to publish |
| --- | --- | --- |
| 1 · Identity | [Entra ID](https://learn.microsoft.com/en-us/training/modules/explore-basic-services-identity-types/) and [Active Directory](https://learn.microsoft.com/en-us/training/modules/introduction-to-ad-ds/) | Diagram comparing cloud and local identities in a fictional lab |
| 2 · Monitoring | [Sentinel overview](https://learn.microsoft.com/en-us/training/modules/intro-to-azure-sentinel/) | Diagram showing how a log becomes an alert |
| 3 · Queries | [First KQL statements](https://learn.microsoft.com/en-us/training/modules/construct-kusto-query-language-statements/) and [KQL for Sentinel](https://learn.microsoft.com/en-us/training/paths/sc-200-utilize-kql-for-azure-sentinel/) | Three queries on sample logs with expected and observed results |
| 4 · Investigation | [Connect logs](https://learn.microsoft.com/en-us/training/paths/sc-200-connect-logs-to-azure-sentinel/) and [Defender XDR](https://learn.microsoft.com/en-us/training/paths/sc-200-mitigate-threats-using-microsoft-365-defender/) | A sanitized incident report with a timeline, supporting events and a decision to close or escalate |

### First investigation question

Did a service stop, or did the monitoring system stop receiving data? Compare service logs with the last successful monitoring check. Record the time zone, the interval without data and any uncertainty before drawing a conclusion.

## Completion criteria
A week is complete only when the exercise is reproduced, its result is verified, and evidence is committed. Record unresolved problems explicitly. Never claim professional certification based on lab completion alone.
