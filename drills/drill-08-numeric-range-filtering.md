
# Drill 08: Numeric Range Boundaries

**Skill:** Numeric queries

## Objective
Filter numerical telemetry metrics using comparison boundaries.

## DQL Query
```text
packet_size >= 750 and packet_size <= 775
```

## Investigation
Queried for network packets between 750 and 775 bytes. Only one event matched (packet size 762). Expanded it and read the `message` field.

## Result
- Matching events: 1
- Timestamp: `2026-10-12 07:18:00`
- Event category: `network`
- Event ID: `NETFLOW`
- Hostname: `FW-GW01`
- Source IP: `10.10.1.89`
- Destination IP: `194.26.29.112`
- Port: `9001`
- Protocol: `UDP`
- Packet size: `762 bytes`
- Message: `UDP transmission envelope matched boundary rules (762 bytes).`
- Description: `Specific packet anomaly within calibrated numeric boundary.`
- Verification token: Keep in private notes.

## What I Learned
Comparison operators (`>`, `>=`, `<`, `<=`) let me bound numeric fields precisely, which helps find packets of an unusual size.

**Note:** The supplied query uses inclusive boundaries (`>=` and `<=`).

![Drill 08](../screenshots/drill-08.png)
