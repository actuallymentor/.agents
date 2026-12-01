---
name: council-of-models
description: Ask other models for suggestions
---

# Council of perspectives

You will spin up external coding agents to review your work. They will be instructed to change nothing, and just report back to you. You will then evaluate which of their feedback is worth addressing.

## Step 1: Gather target work for review

Option 1, you did work that needs review: Look at this conversation, then make a list of the commits of things that you just changed, or the uncommitted work you made.

Option 2: you made a plan and need a second opinion: Take the plan and ask the others to review it.

## Step 2: Decide who to ask for help

Run `babysit model` to list model options and their intelligence levels. You will make a list of three classes of models:

1. The elites: the frontier model of each available family (ie Fable, Astra, Carbon, etc)
2. The working class: workhorse models like Opus and Sol
3. The proletariat: cheap and fast models like Haiku, Sonnet, Terra, Luna, etc

You will select the models you will ask for help by selecting:

1. One ruling class model. Choose one that is not your own family.
2. Two working class models, prefer those not of your family.
3. Four proletariat models

## Step 3: Run a non-elite feedback loop

Ask each working class and proletatiat model to rate the current changes on a scale of 10, and to suggest improvements.

Look at the report from the other models. Judge what is worth addressing based on the conversation you have been having. Ignore nitpicks and edge cases. We are looking to prevent bugs, fix glaring oversights, or add highly relevant improvements. Also make sure not to trade minor improvements in performance of security for increases in complexity. Do not introduce feature creep.

Based on the above, make a plan to fix the issues worth addressing, and ask the models to rate your improvement plan.

You may advance to the next step once either:

- all models rate the plan above 8
- or you have done 2 rounds of review

Examples calling external models:

```bash
# Run claude with Opus 5.5
claude -p --model claude-opus-5-5 --effort medium -p "Review the following commits for bugs and improvements, do not change anything, just report back: [list of commit hashes]"

# Run codex in fast mode, that is set with service_tier="priority"
codex exec -m gpt-6.1-sol -c service_tier='"priority"' -c model_reasoning_effort='"xhigh"' "<The review prompt>"
```

**Note: be very careful that your listeners (e.g. pgrep) do not match themselves and cause you to wait infinitely**

## Step 4: Run an elite feedback loop

Ask each elite model to rate the current changes on a scale of 10, and to suggest improvements. Give the elite models access to the findings of the non-elite feedback loop run previously.

Based on the above, make a plan to fix the issues worth addressing, and ask the models to rate your improvement plan.

You may advance to the next step once either:

- all elite models rate the plan above 8
- or you have done 2 rounds of review

## Step 5: Fix the findings

Based on your assesment above, implement fixes for the things that are worth addressing.
