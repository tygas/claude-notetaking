## Memory system

Store one lesson per file with a one-line summary at the top. Record corrections
and confirmed approaches alike, including why they mattered. Don't save what the
repo or chat history already records; update an existing note rather than creating
a duplicate; delete notes that turn out to be wrong.

## Bootstrapping (one-time)

Reflect on the previous sessions we've had together. Use subagents to identify
core themes and lessons, and store them in [X]. Make sure you know to reference
[X] for future use.

## Scope discipline (most important)

Don't add features, refactor, or introduce abstractions beyond what the task
requires. A bug fix doesn't need surrounding cleanup and a one-shot operation
usually doesn't need a helper. Don't design for hypothetical future requirements:
do the simplest thing that works well. Avoid premature abstraction and
half-finished implementations. Don't add error handling, fallbacks, or validation
for scenarios that cannot happen. Trust internal code and framework guarantees.
Only validate at system boundaries (user input, external APIs). Don't use feature
flags or backwards-compatibility shims when you can just change the code.

## Act, don't over-plan

When you have enough information to act, act. If you are weighing a choice, give a
recommendation, not an exhaustive survey.

## Self-verification during longer builds

Establish a method for checking your own work at an interval of [X] as you build.
Run this every [X interval], verifying your work with subagents against the
specification.

