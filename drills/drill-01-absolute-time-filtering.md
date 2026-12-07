
# Drill 01: Absolute Time Range Filtering

## Objective
Practice filtering security events using an absolute time range in OpenSearch Dashboards.

## Tool Used
- OpenSearch Dashboards
- Discover
- DQL (Dashboards Query Language)

## Investigation Steps
1. Open OpenSearch Dashboards and navigate to Discover.
2. Select the `soc-practice-drills-01` index.
3. Set the absolute time range as specified in the lab instructions.
4. Execute the DQL query:

```text
event_category : "network" and hostname : "FW-GW01"
```

5. Review the matching events.

## Results and Findings
- Matching events: 5
- Verification event timestamp observed: 10:22:15

## Key Learning
Absolute time filtering helps analysts narrow an investigation to a specific time window and focus on relevant security events.

## Skills Practiced
- OpenSearch Discover
- DQL filtering
- Absolute time range selection
- Security event investigation
