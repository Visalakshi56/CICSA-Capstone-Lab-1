
# Drill 04: Event ID Filter (Logon Failures)

**Skill:** Authentication analysis / event isolation

## Objective
Isolate Windows Event ID 4625 (failed logon).

## DQL Query
```text
event_category : "authentication" and event_id : "4625" and username : "finance_temp_admin"
```

## Investigation
Searched for logon failures caused by bad password events for the `finance_temp_admin` account, then expanded the document and checked the `message` field.

## Result
- Matching events: 1
- Timestamp: `2026-10-12 05:45:00`
- Event ID: `4625`
- Hostname: `WIN-AD2`
- Username: `finance_temp_admin`
- Source IP: `10.10.10.15`
- Port: `3389`
- Protocol: `TCP`
- Message: `Logon failure detected: Bad password submitted.`
- Verification token: Keep in private notes.

## Security Relevance
Event ID 4625 records a failed logon. Repeated 4625 events against one account, especially a temporary or privileged one, can indicate password guessing or brute-force activity.

![Drill 04](../screenshots/drill-04.png)
