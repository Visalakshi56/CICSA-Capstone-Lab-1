
# Drill 09: Compound Boolean OR Syntax

**Skill:** Compound searches / boolean logic

## Objective
Construct a multi-condition search using grouped Boolean operators.

## DQL Query
```text
process_name : ("mimikatz.exe" or "psexec.exe")
```

## Investigation
Searched for high-risk credential dumping and remote execution binaries in a single query, then expanded the `mimikatz.exe` document to find the token.

## Result
- Matching events: 1
- Timestamp: `2026-10-12 08:30:00`
- Event category: `process_creation`
- Event ID: `4688`
- Hostname: `WKSTN-FIN-02`
- Source IP: `10.10.2.15`
- Username: `admin`
- Process ID: `4120`
- Process name: `mimikatz.exe`
- Message: `Credential dumping utility initiated under elevated context.`
- Description: `Suspicious credential extraction tool execution detected.`
- Verification token: Keep in private notes.

## Security Relevance
`mimikatz.exe` is a well-known credential dumping tool and `psexec.exe` is commonly abused for lateral movement. Grouping values inside parentheses searches for either one in a single query.

![Drill 09](../screenshots/drill-09.png)
