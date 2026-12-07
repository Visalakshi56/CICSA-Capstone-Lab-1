
# Drill 07: Top Values Distribution

**Skill:** Outlier discovery

## Objective
Identify high-volume telemetry outliers using OpenSearch field summaries.

## Steps
1. In the left sidebar, click the field name `src_ip`.
2. Review the **Top 5 values** popup. The busiest IP address was `10.10.99.77`.
3. Filter for that IP to isolate the anomalous beacon.

## DQL Query
```text
src_ip : "10.10.99.77" and message : *beacon*
```

## Investigation
Expanded the single matching beacon row to find the verification token.

## Result
- Matching events: 1
- Timestamp: `2026-10-12 04:58:00`
- Event category: `network`
- Event ID: `NETFLOW`
- Hostname: `WKSTN-IT-01`
- Source IP: `10.10.99.77`
- Destination IP: `10.10.1.12`
- Port: `80`
- Protocol: `TCP`
- Packet size: `540 bytes`
- Description: `Outbound session heartbeat #43`
- Message: `Anomalous heartbeat beacon on top talker 10.10.99.77.`
- Verification token: Keep in private notes.

## Security Relevance
A host generating unusually high volumes of regular traffic can indicate command-and-control beaconing. Top-values summaries are a fast way to spot such outliers.

![Drill 07](../screenshots/drill-07.png)
