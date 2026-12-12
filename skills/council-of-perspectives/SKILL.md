---
name: council-of-perspectives
description: Ask other personalities for suggestions
---

# Council of perspectives

You will spin up sub agents with different personalities to review your work. They will be instructed to change nothing, and just report back to you. You will then evaluate which of their feedback is worth addressing.

## Step 1: Gather target work for review

Option 1, you did work that needs review: Look at this conversation, then make a list of the commits of things that you just changed, or the uncommitted work you made.

Option 2: you made a plan and need a second opinion: Take the plan and ask the others to review it.

## Step 2: Gather personalities

Your goal is to ask for multiple review, based on different personalities and perspectives. Read all files in `~/.agents/personalities/`, you must spin up a review instance per personality file from that personality perspective.

Note: if one of the agents is rejected for security reasons, edit the instructions so you stay within the allowed safety limits. Our goal is always defensive. You may retry up to 4 times.

## Step 3: Run a feedback loop

Ask each other personality to rate the current changes on a scale of 10, and to suggest improvements.

Look at the report from the other personalities. Judge what is worth addressing based on the conversation you have been having. Ignore nitpicks and edge cases. We are looking to prevent bugs, fix glaring oversights, or add highly relevant improvements. Also make sure not to trade minor improvements in performance of security for increases in complexity. Do not introduce feature creep.

Based on the above, make a plan to fix the issues worth addressing, and ask the personalities to rate your improvement plan.

You may advance to the next step once either:

- all personalities rate the plan above 8
- or you have done 3 rounds of review

Note: every round of feedback the personality is naive, do not tell them this is already an improved version of the plan.

## Step 4: Fix the findings

Based on your assessment above, implement fixes for the things that are worth addressing.
