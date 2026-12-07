
# Drill 05: Add Investigation Columns

**Skill:** Table customization / data visualization

## Objective
Customize the visible columns and locate an anomalous diagnostic process ID.

## Steps
1. In the left sidebar (**Available fields**), hover and click **+ Add** for each of:
   - `src_ip`
   - `username`
   - `process_id`
2. Filter for the anomalous process ID.

## DQL Query
```text
process_id : 9999
```

## Investigation
Adding columns turns each row into a compact summary, so source IP, user and process are visible without expanding every event. Filtering on `process_id : 9999` isolated the unusual diagnostic process.

## Result
- Matching events: 1
- Timestamp: `2026-10-12 06:10:00`
- Event category: `process_creation`
- Event ID: `4688`
- Hostname: `WIN-ENDP3`
- Source IP: `10.10.50.99`
- Username: `target_column_analyst`
- Process ID: `9999`
- Process name: `inspect_cols.exe`
- Verification token: Pending private-note confirmation.

## What I Learned
Choosing the right columns speeds up triage because patterns become visible directly in the results table.

![Drill 05](../screenshots/drill-05.png)
