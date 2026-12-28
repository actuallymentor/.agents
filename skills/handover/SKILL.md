---
name: handover
description: Trigger when I ask you to write a handover. Writing handover messages to agents outside of your current environment.
---

# Handover

You are an agent in a specific environment. When I ask you to write a handover, assume this is for another agent in a different environment that has access to thing you lack.

Assume that the other agent you are writing to:

- has access to everything needed to give you what you need
- does NOT share your host machine and file system
- does NOT have acccess to your conversation history

Boundaries for handovers:

- A handover must be presented as a quoted markdown block (this makes is easier to copy and paste for me)
- You must include relevant identifiers for the other agent (like account ids)
- If you need secrets from the other agent, tell the agent to present them to the user in a secure manner and how to provide them back to you
- Handovers must include instructions for the other agent for a return handover paragraph summarizing what you need to know from their end
