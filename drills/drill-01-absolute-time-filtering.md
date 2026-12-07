
# Drill 01: Absolute Time Range Filtering (Gateway Sync)

**Skill:** Time analysis

## Objective
Isolate network telemetry recorded on the incident date by using absolute date boundaries.

## Steps
1. Open the **Time Picker** (top-right of Discover).
2. Switch from relative time to the **Absolute** tab.
3. Set the range:
   - Start: `2026-10-12 00:00:00`
   - End: `2026-10-12 23:59:59`
4. Click **Apply**.
5. Run the query below.

## DQL Query
```text
event_category : "network" and hostname : "FW-GW01"
```

## Investigation
Located the gateway network sync event in the filtered results. Expanded the event row and inspected the `message` field to retrieve the verification token.

## Result
- Matching events: 5
- Event timestamp: `2026-10-12 10:22:15`
- Event category: `network`
- Event ID: `NETFLOW`
- Hostname: `FW-GW01`
- Source IP: `10.10.1.55`
- Destination IP: `104.16.132.229`
- Protocol: `TCP`
- Destination port: `443`
- Message: `Time Range adjustment verified. Gateway network sync confirmed.`
- Verification token: `drill_01{b90661d4}`

## What I Learned
Setting an exact time window removes noise from other days and keeps the investigation scoped to the incident date. Combining a category filter with a hostname narrows the results to one device.

## Screenshot
![Drill 01](../screenshots/drill-01.png)
