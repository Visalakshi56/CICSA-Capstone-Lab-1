
# Drill 10: Search & Pivot Workflow (Challenge Solve)

**Skill:** Event correlation (final capstone)

## Objective
Execute an end-to-end, multi-stage correlation workflow to discover the challenge flag.

## Step A: Find the security alert
```text
message : *pivot*
```

Expanded the alert document and identified the suspect username: `pivot_suspect_user`.

### Actual result
- Matching events: 1
- Timestamp: `2026-10-12 09:05:00`
- Event category: `authentication`
- Event ID: `4625`
- Hostname: `WIN-AD1`
- Source IP: `10.10.10.201`
- Username: `pivot_suspect_user`

## Step B: Pivot to the user
Cleared the search bar and investigated all process executions by the suspect.

```text
username : "pivot_suspect_user"
```

### Actual result
- Matching events: 2

## Step C: Extract the flag
Located the `process_creation` event where `process_name` is `cmd.exe`, expanded the document and inspected the `command_line` / `message` field for the official flag.

### Actual result
- Timestamp: `2026-10-12 09:12:00`
- Event ID: `4688`
- Hostname: `SRV-FILE-01`
- Source IP: `10.10.10.201`
- Username: `pivot_suspect_user`
- Process ID: `6844`
- Process name: `cmd.exe`
- Challenge flag: Keep in private notes; do not publish without provider permission.

## Security Relevance
This is the core SOC workflow: start from an alert, identify the entity involved (a user), then pivot to everything that entity did. Process creation events (Windows Event ID 4688) show what commands were run.

![Drill 10](../screenshots/drill-10.png)
