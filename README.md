# CICSA-Capstone-Lab-1

Hands-on OpenSearch SIEM investigations using DQL, Windows event analysis, network telemetry and search-and-pivot workflows as part of CICSA Capstone Practice Lab 1.

![Cybersecurity](https://img.shields.io/badge/Domain-Cybersecurity-blue)
![SIEM](https://img.shields.io/badge/Tool-OpenSearch-orange)
![Status](https://img.shields.io/badge/Status-Completed-success)

## OpenSearch SIEM Investigation & DQL

### Project Overview

This project documents my hands-on experience with OpenSearch Dashboards Discover and Dashboards Query Language (DQL) as part of my CICSA cybersecurity training.

The lab focuses on investigating simulated security telemetry, filtering events, identifying suspicious activities and correlating events across endpoints.

### Lab Environment

| Item | Detail |
|---|---|
| Platform | OpenSearch Dashboards (Discover), port 5601 |
| Target index | `soc-practice-drills-01` |
| Investigation window | 2026-10-12 00:00:00 to 2026-10-12 23:59:59 |
| Total drills | 10 progressive skills |
| Difficulty | Medium |

### Objectives

- Understand OpenSearch Discover.
- Perform searches using DQL.
- Investigate Windows security events.
- Analyze network telemetry.
- Identify unusual process executions.
- Perform event correlation and pivot investigations.
- Document investigation findings.

### Tools & Technologies

- OpenSearch Dashboards
- Discover
- Dashboards Query Language (DQL)
- Kali Linux
- Windows Security Event Logs
- Network Telemetry

### Practical Exercises

| Drill | Investigation | Skill | Write-up |
|---|---|---|---|
| 01 | Absolute Time Filtering | Time-based search | [drill-01](drills/drill-01-absolute-time-filtering.md) |
| 02 | Baseline System Event | Event investigation | [drill-02](drills/drill-02-baseline-system-event.md) |
| 03 | Event Category Filter | Field matching | [drill-03](drills/drill-03-event-category-filter.md) |
| 04 | Logon Failure | Authentication analysis | [drill-04](drills/drill-04-logon-failure.md) |
| 05 | Investigation Columns | Data visualization | [drill-05](drills/drill-05-investigation-columns.md) |
| 06 | Chronological Sorting | Timeline analysis | [drill-06](drills/drill-06-chronological-sorting.md) |
| 07 | Top Values Distribution | Outlier discovery | [drill-07](drills/drill-07-top-values-distribution.md) |
| 08 | Numeric Range Filtering | Numeric queries | [drill-08](drills/drill-08-numeric-range-filtering.md) |
| 09 | Boolean OR Syntax | Compound searches | [drill-09](drills/drill-09-boolean-or-syntax.md) |
| 10 | Search & Pivot Workflow | Event correlation | [drill-10](drills/drill-10-search-and-pivot-workflow.md) |

All DQL queries in one place: [queries.md](queries.md)

### Key Investigation Skills

1. Log analysis
2. SIEM searching
3. Windows event investigation
4. Network telemetry analysis
5. Process execution monitoring
6. Timeline reconstruction
7. User-based event correlation
8. Security alert investigation

### Key Findings

- Investigated simulated authentication events.
- Identified Windows Event IDs 4625 and 4688.
- Investigated suspicious process execution.
- Identified an anomalous network beacon event.
- Completed a multi-stage search and pivot workflow.

### Learning Outcomes

Developed practical familiarity with SIEM investigation workflows, DQL filtering, event analysis, suspicious activity identification and security documentation.

## Repository Structure

```
CICSA-Capstone-Lab-1/
├── README.md
├── queries.md              # every DQL query used, with purpose
├── drills/                 # one write-up per drill (01 to 10)
├── screenshots/            # add your Discover screenshots here
├── LICENSE
└── .gitignore
```

## Disclaimer

This repository contains educational lab work conducted in a controlled training environment using simulated security telemetry. It does not represent a production security incident or real-world client investigation. Verification tokens and flags from the lab are intentionally not published.

## Author

**Visalakshi A N**
Cybersecurity Learner | Aspiring SOC Analyst

**Interests:** SIEM | SOC Operations | Threat Detection | Incident Investigation
