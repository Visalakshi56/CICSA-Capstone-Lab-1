
# Drill 03: Event Category Filter

**Skill:** Field matching

## Objective
Practice exact field-value matching on authentication telemetry.

## DQL Query
```text
event_category : "authentication" and username : "auditor_sec"
```

## Investigation
Expanded the matching Kerberos logon event and read the `message` field for the verification token.

## Result
- Event category: `authentication`
- Username: `auditor_sec`
- Event type: Kerberos logon
- Hostname: `WIN-AD1`
- Verification token: Pending private-note confirmation.

## What I Learned
Combining `event_category` with `username` using `and` returns only events that satisfy both conditions, which is the basis of user-focused authentication analysis.

![Drill 03](../screenshots/drill-03.png)
