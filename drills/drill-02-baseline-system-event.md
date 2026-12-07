
# Drill 02: Practice Index & Baseline System Event

**Skill:** Event investigation (foundation)

## Objective
Verify the index pattern and inspect the baseline system audit event.

## Steps
1. Confirm the top-left index pattern dropdown is set to `soc-practice-drills-01`.
2. Run the query below to isolate the baseline audit initialization.

## DQL Query
```text
event_category : "system" and event_id : 100
```

## Investigation
Clicked the `>` arrow on the matching row to expand it and read the `message` field for the verification token.

## Result
- Event ID: `100`
- Hostname: `SOC-SIEM-CORE-01`
- Verification token: Pending screenshot confirmation.

## What I Learned
Always confirm the correct index pattern before searching. A baseline event gives a reference point for what normal system activity looks like.

## Screenshot
![Drill 02](../screenshots/drill-02.png)
