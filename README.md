# AI Studio · Lean v6.5

**A Windows workspace for coordinating AI-assisted engineering.** I wanted a small change to stay with one primary session, while a change involving permissions or dependencies could receive a separate review. Lean v6.5 put that decision in project instructions and kept a record for the next session.

This case study reconstructs the December 2026 v6.5 deployment from the version history in the later architecture notes. It describes the recorded setup. I have not reproduced the deployment from source here.

[Worked example and evidence limits](docs/review-example.md)

## How a task moved through the workspace

```mermaid
flowchart TD
    P["Project instructions and handoff"] --> C["Primary Codex session"]
    C --> Q{"Specialist review useful?"}
    Q -->|Routine task| W["Primary session handles the work"]
    Q -->|Scoped question| S["Selected specialist roles"]
    S -->|Findings| W
    W --> V["Check outcome and update handoff"]
    M["Approved workspace metadata"] --> R["Read-only PowerShell collector"]
    R --> D["Local monitoring dashboard"]
```

The dashboard was a separate project. Its job was to report workspace state. It had no task assignment role in this design.

## Implementation and stack

| Component | Recorded v6.5 behaviour |
| --- | --- |
| Native Windows and Codex | The primary session applied project-specific guidance and retained responsibility for integration. |
| TOML role definitions | Architecture, development, security, QA, UI/UX and independent review were available on demand. Default delegation was zero. Policy prohibited nested delegation and configured up to three concurrent specialists. |
| Markdown procedures | Three reusable procedures covered test-driven development, debugging and verification. Handoffs preserved the next action and outstanding uncertainty. |
| PowerShell and local monitoring | A separate collector reported inventory to a local dashboard. Obsidian summaries were recorded historically. |
| Recovery | The deployment history records configuration backups and SHA-256 integrity checks. Restore rehearsals appear in the later release. |

## What changed between releases

The v6.4 plan considered a broader toolset. The v6.5 deployment used project-specific instructions across four recorded workspaces. The monitor covered five workspaces because it included its own project. Those counts answer different questions.

The v6.6 release expanded the procedure library and reduced the recorded size of the root startup files. Those changes belong to the later release. File size alone cannot establish reduced model usage, latency or cost.

## Challenges and lessons

A dashboard can count six role definitions in several folders even when no specialist has run. I separate **available roles**, **configured limits** and **observed execution** when interpreting the inventory. Runtime enforcement of the concurrency limit still needs a controlled check.

Scanner coverage also depends on scope. The historical secret scan excluded a cache on a subsequent run. The original findings still need assessment. I would keep that investigation open even if the narrower scan returned no matches.

## Next improvements

- Record the actual roles selected in a fresh session and compare them with project policy.
- Exercise the concurrency limit in a disposable workspace and retain redacted evidence of the outcome.
- Review the original scanner findings in an authorised environment and document which paths each check covered.
- Compare equivalent tasks with and without the workspace guidance before making productivity claims.

This repository contains original documentation only. It excludes private agent instructions, transcripts, collector output, tool bundles and live configuration.
