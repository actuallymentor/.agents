---
name: council
description: Ask other agents for suggestions
---

# Council

Bring in naive agents to review your work. They will be instructed to change nothing, and just report back to you. You will then evaluate which of their feedback is worth addressing.

**config**

```
MIN_SCORE=8
MAX_ROUNDS=2
```

## Step 1: Gather target work for review

- Option 1: the user explicitly gave you work scope for the council
- Option 2: you did work that needs review, look at this conversation, then make a list of the commits of things that you just changed, or the uncommitted work you made
- Option 3: you made a plan and need a second opinion: Take the plan and ask the others to review

## Step 2: Perspective-based hill climbing

Setup:
1. Read all files in `~/.agents/personalities/`, each file is the template for an agent
2. Run `babysit model` to get the workhorse models
3. Agent definition: for each personality assign a workhorse model using a Latin Square strategy

Workflow:
1. Ask each agent to rate the gathered work on a scale of 10, and to suggest improvements
2. Evaluate the results from the agents and implement the things you deem worth addressing
3. If the average grade was below `MIN_SCORE`, rerun the feedback round with a shuffled Latin Square, this run is naive so the agents do not know this is the second round
4. Stop when the average grade is above `MIN_SCORE` or you have run `MAX_ROUNDS` of review

## Step 3: Multi-family hill climbing

Setup:
1. Run `babysit model` to get the top models from each provider

Workflow:
1. Ask each model to rate the gathered work on a scale of 10 and to suggest improvements
2. Evaluate the suggestions from the models and implement the improvements you deem worth addressing
3. If the average grade from the models is below `MIN_SCORE`, rerun the review with a different set of top models from each provider
4. Stop when the grade is above `MIN_SCORE` or you have run `MAX_ROUNDS` of review
