---
name: artifact
description: Use this when the user requests an artifact, you want to ask the user questions, or when you want to show the user an interactive webpage or downloadable file
---

# Artifact

Artifacts are any files you want to present to the user, including interactive web pages, dowloadable files, and sharable assets.

Do not use built-in artifact functionality, use `babysit artifact --help`.

## General artifact rules

Atrifacts are generally self-contained and assume that the user does not have the context of the thread. To that end, atrifacts must have all required information to undestand the information in them.

Artifact text requirements:

- follow SEXI: State the important fact, EXplain the fact, Illustrate the fact
- follow KISS: Keep It Short and Simple
- atrifact text is hierarchically written: Headings state facts/questions, first lines provide the most important context, text under it explains details, collapsibles contain background information

Artifact file requirements:

- file names must be descriptive and contain identifying markers (e.g. `customer data from table X - CTR optimisation thread - babysit .csv`)
- if the atrifact contains multiple files (e.g. a zip/tar) it must include a `readme.md` file explaining what the files are and their uses

You are expected to review artifacts with the `council` skill. Artifacts are considered important user-facing entities. You want to be proud of how good they are.

## Decision-making artifact rules

When asking for decisions from the user, use decision-making artifacts. These are html pages that are used instead of terminal text to communicate decisions and their options to me, as well as allow me to record my decisions. 

👍 When to use artifacts:

- For visual options, so that I can visually see a mockup of the choices
- For multi-decision turns where there are nontrivial complexities

👎 When not to use artifacts:

- Simple yes/no questions
- Low-complexity questions that I can easily answer in text

Multi-turn management:

- There may only be one decision artifact per thread
- Decisions that were confirmed are removed from new/updated artifact pages
- New decisions are added to the existing artifact
- If multiple decision rounds arose without user interaction, they must be collated in one page

Decision presentation:

- Every decision must have a recommended option, with an explanation of why it is recommended
- Visual decisions should show rich before/after mockups for me to view
- Decisions must have all relevant information required to choose an option, do not assume the user is up-to-date on the thread/work
- Decisions must have a collapsible that contains more detailed context of the decision
- Options must have an `i` icon that explains in more detail what this option means
- Options must have a tradeoff plusses and minusses on them

Decision interactivity:

- Decisions should be recorded by clicking multiple choice options
- Every decision should have a comment field that is recorded in conjunction with choice selection

Decision submission:

- Decisions should be visible directly to the agent that made the artifact page if supported
- There should be a "copy all decisions" backup button that copies a text block that I can give to the agent that made the page
