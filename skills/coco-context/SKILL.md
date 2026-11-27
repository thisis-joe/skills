---
name: coco-context
description: "Use when preparing a handoff, resuming work after interruption, managing context limits, recalling task history or maintaining a long-run decision trail."
license: MIT
---

# coco-context

**Contents:** [Procedure and output](#procedure-and-output) · [Stop signals](#stop-signals)

Preserve the minimum truthful context required to resume work safely.

Read the [common contract](../_coco-shared/contracts.md) before acting; when the request already shows that the file below applies, read both in one call. Initially and on new scope, risk, state, or missing prerequisites, check for task pickup after interruption, current-chat catchup, cross-chat recall, a portable handoff or phase-boundary choice, a long-run decision log, domain-language maintenance, profile-only workstyle capture, and owned worktree or simulator cleanup. If any applies or is unclear, read the [advanced modes](../_coco-shared/advanced/context.md) before dependent work.

## Procedure and output

1. Anchor the task identity and permitted scope, current branch/commit, authoritative artifacts and actual outstanding work. Inspect current state before trusting an older summary.
2. Load only the context needed for the next action. Prefer pointers, relevant sections and stable contracts over copying entire transcripts or source trees.
3. Keep the handoff compact. Carry the objective, constraints, consequential choices and their reasons, commits and evidence, outstanding work and next permitted action. Retain unavailable evidence and superseded decisions that still matter.
4. For long runs keep one decision trail of significant what/why/evidence/result events, not every keystroke. On resumption compare recent entries with Git/task state and report mismatches. Context prepares the reconciliation packet; the build phase owns completion-state writes. An authorized implementation-resume request may continue to build without another approval.
5. Recall only task-authorized history/artifacts. Distinguish remembered claims from current evidence; no cross-project private-history globbing or source-specific transcript paths.
6. Profile-only forensics uses derived metadata and citations without copying unrelated private content. Cross-tool handoff adapts to available capabilities rather than forcing a particular model or agent product.

On pickup, put a live product question left for its owner first, even when completed interim work is ready for review. Otherwise lead with the next permitted action. Include the compact evidence trail and verification limits.

## Stop signals

Stop and correct course on any of these, in addition to the [common stop signals](../_coco-shared/contracts.md#stop-signals):

- "More context is better" or "the window is huge": load only what the next action needs; focused context outperforms.
- Quality drifting as the session grows: reduce failed attempts, superseded drafts and verbose output to conclusions plus pointers.
- Invented APIs or imports, or reimplemented utilities that already exist: reread actual code and conventions before continuing.
- The same correction repeated because a project convention is written nowhere agents read: propose the missing rule instead of fixing by hand each time.
