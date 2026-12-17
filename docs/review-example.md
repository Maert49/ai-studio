# When should a specialist get involved?

[Back to Lean v6.5](../README.md)

The same project policy can support two very different tasks. These are synthetic walkthroughs of the decision, with no execution results implied.

| Decision | Correct a typo | Add a dashboard field |
| --- | --- | --- |
| What changes? | Display text only | A new value crosses the collection boundary |
| Who handles it? | Primary session | Primary session owns the change and requests a scoped security review |
| What evidence matters? | A diff limited to the intended text | A fixture with allowed and excluded fields, plus the rendered output |
| What would stop the change? | Unrelated edits | Private paths or transcript text appearing in the snapshot |

## Example handoff for the second task

```text
Goal          Show the age of the most recent approved snapshot.
Input         Observation time and a synthetic workspace label.
Excluded      Machine paths, account names and raw session content.
Review        Check which fields cross the collection boundary.
Acceptance    Missing observations must be distinguishable from fresh ones.
Status        Proposed example. No checks run.
```

## How to read the inventory

A dashboard count is only as useful as its unit. Six role files repeated in five folders yield thirty definitions. That arithmetic says nothing about active sessions, successful reviews or time saved. A runtime claim would need a dated execution record with the triggering task, selected role and result.

The same distinction applies to recovery. A matching digest can identify an unchanged backup. An actual recovery test needs to restore it and check that the intended workspace behaviour returns.
