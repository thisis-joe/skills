# COCO 1.5.7 · Handoff and owner questions

## What changes

- Reuse the task record when the next worker can open it. Point to the decision and its reason. When the reason exists only in the conversation, preserve it in the existing decision sentence. On pickup, explain the chosen behavior and the reason together.
- Check each part of a proposed question against the applicable approved rules, including conditional follow-ups. If the team has already decided how to display a merged entry, use that rule when explaining the options. Ask only whether the entries should merge. When sources still conflict after checking their scope, authority and any explicit replacement, ask the owner which outcome to apply.
- Lead with a product question that is due now, even when the interim work is ready for independent review. Review can proceed while the owner decides. Honor an explicitly deferred decision at its agreed milestone.

## What was observed

Six new synthetic tasks compared the final question-selection rule with its immediate local predecessor (`2f88965`). Both versions asked every necessary question and had zero unnecessary questions. Authors asked the required question first in two of three applicable tasks with the predecessor and all three with the final rule. Successors did so in all three with both versions. Across twelve changed records per version, words added or replaced fell from 2,661 to 2,347. One task increased by 19 words. Each task was run once per version under one model setting. [Case results and scoring criteria](https://github.com/thisis-joe/skills/tree/v1.5.7/docs/evaluation/workflow-reassessment)

## Installation and recovery

```sh
npx --yes @thisis-joe/coco-skills@1.5.7 install --runtime codex
npx --yes @thisis-joe/coco-skills@1.5.7 install --runtime claude
```

Choose the same installation scope as before and start a new client session. To roll back, install pinned version `1.5.6` for the same runtime and destination.
