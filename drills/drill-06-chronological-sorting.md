
# Drill 06: Chronological Event Sorting

**Skill:** Timeline analysis

## Objective
Order events chronologically to establish an investigation timeline.

## Steps
1. Clear the search bar completely.
2. Click the **Time (@timestamp)** column header to toggle sorting to **Ascending** (oldest first).
3. Inspect the very first row, which has `event_id: 6005`.
4. Expand the earliest row and read the `message` field.

## DQL Query
*(none, search bar cleared; sort `@timestamp` ascending)*

## Result
- Total events displayed: `685`
- Earliest visible timestamp: `2026-10-12 02:00:01`
- Event category: `system`
- Event ID: `6005`
- Hostname: `WIN-AD1`
- Source IP: `127.0.0.1`
- Username: `SYSTEM`
- Message: `Event Log service engine initialized at host boot.`
- Verification token: Pending private-note confirmation.

## What I Learned
Sorting oldest-first reveals what happened first, which is essential for timeline reconstruction. Event ID 6005 indicates that the Windows Event Log service started; it is not necessarily the exact system power-on time.

![Drill 06](../screenshots/drill-06.png)
