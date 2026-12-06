---
name: agents
description: "Delegate substantial independent investigations or deliverables to agents in parallel when the benefit justifies coordination. Use when deciding how to split engineering work, manage workers, or accept their combined result. Keep small or tightly coupled tasks together."
---

# Agent Coordination

Apply these coordination preferences within current task intent, project requirements, and available capabilities.

## Delegate bounded outcomes

For substantial work with independent outcomes, start subagents or external worker sessions when parallel progress is worthwhile. Give each an investigation or deliverable while the main conversation resolves shared decisions and reviews their findings. Implementation can wait for agreement on a shared contract. Keep small or tightly coupled work in one conversation when handoff and integration would cost more than they save.

Give each worker an outcome, ownership boundary, relevant context, and evidence needed for acceptance. Let workers make routine decisions and carry their work through checks and authorized delivery. Bring decisions that change another worker's contract back to the coordinator. Commit and push authority comes from the assignment.

Separate concurrent writes or assign one writer to the shared resource. Separate worktrees isolate working files, but tests in both may still modify the same database. Before reassigning unfinished edits, confirm the previous writer has stopped and inspect what it left.

## Match conversations to ownership

Choose the worker's lifecycle for the work. A bounded lookup or independent review can use a short-lived subagent. Iterative implementation, repeated corrections, or a long-running investigation can benefit from a continuing agent conversation that owns the relevant context. A subagent completing does not necessarily discard its context: some runtimes allow follow-up or resumption. Check the actual capability rather than assuming either kind preserves everything.

Reuse a suitable worker for follow-up while its ownership and context still fit. A live conversation can still compact, drift, or become unavailable, so it does not replace shared project records or a useful checkpoint. Use the available orchestration interface; terminal-multiplexer commands and session controls belong in that tool's maintained skill, not copied into this guidance.

## Coordinate acceptance and closeout

The coordinator owns direction, dependencies, acceptance, and integration. Monitor progress, resolve stalls within existing authority, and revise assignments when evidence changes the plan. Keep ownership, decisions, and dependencies recoverable in the main conversation or a shared record. Workers can retain detailed task context and return conclusions, evidence locations, and unresolved issues.

Review a worker's completion claim against the delivered output. Where changes interact, verify the affected behavior on the combined result. For example, if separate workers change a caller and its provider, exercise the call across that boundary even if both workers' local checks passed.

Own the lifecycle of agents created for the task. Before closing a conversation or moving responsibility, ensure the responsible agent can reach the useful findings, current state, and next steps. Close workers when no longer needed; retain a useful checkpoint first when resumption matters. Use [knowledge](../knowledge/SKILL.md) when deciding where shared findings or handoff state belong.
