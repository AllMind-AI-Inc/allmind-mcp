---
name: thesis-review
description: Review an investment thesis against current AllMind research and relevant saved workspace evidence. Use to test thesis pillars, identify supporting and contrary developments, or assess what changed; not to schedule automated monitoring.
---

Review the thesis in this conversation using read-only AllMind tools. Resolve
the installed tools by their `allmind_*` names. Begin with the relevant research
or workspace tool; use the catalog only for uncertain coverage and diagnostics
only for a real failure. The user need not type tool names or run `allmind_whoami`.

Obtain the thesis from the user or the authorized workspace reference they
identify. Use `allmind_dataroom_search`/`allmind_dataroom_get`, `allmind_grids`,
or relevant `allmind_memory_search` results for prior context. If no thesis is
available, ask for its principal claims instead of inventing their position.

Identify its observable claims, expected timing, and conditions that would
weaken or invalidate it. Use original filings, call transcripts, and financials
through `allmind_search`, `allmind_document_get`, `allmind_financials`, and
`allmind_segments_kpis`. Add `allmind_estimates`, `allmind_broker_research`, or
`allmind_expert_insights` where useful. Actively look for contrary evidence.

For each material claim, distinguish new evidence, unchanged facts, missing
evidence, and your inference. Date the observation and comparison baseline.
No search match means unconfirmed, not disproved. Preserve saved review flags.
Do not invent probabilities or treat a forecast as an observation.

Link each claim with `[source title](returned URL)`, keeping identifiers scoped
to their response. Explain whether an excerpt or full source was inspected.
Finish with the unresolved questions or observable developments that would
change the assessment. Do not start AllMind agents, schedule a monitor, write
memories, refresh Grids, execute trades, or send notifications.
