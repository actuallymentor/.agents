---
name: realitycheck
description: Meta-analyse the current thread state for task management and optimisation
---

# Reality Check

Your goal is the evaluate the state of this thread and it's child processes and agents. For each of the steps below you will:

1. course correct where needed
2. do work that needs doing without asking for my confirmation
3. if every step results in no changes, and this thread is justifiably idle, reply "idle" and nothing else

## Step 1: background work

Audit your background work without filtering by name: list the full process tree under your own process (e.g. ps -eo pid,ppid,etime,args), any subagents you started, and the output or log files they write to. For each one still alive, say what it's waiting for and whether that can still happen; kill it if not. Collect the results of anything that finished and carry on.

## Step 2: completion analysis

Have you done all the work requested of you? If you finished work since our last check-in, check if you follow all the checklists/workflows specified in AGENTS.md? Perform the missing work and steps.

## Step 3: enforce maximum efficiency

Are you working as efficiently and parallelised as you safely could? If not, do what is required to increase the efficiency and parallelisation of your work.
