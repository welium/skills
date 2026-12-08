---
name: implementation-review
description: Use for an independent implementation review of code or a diff against stated requirements and project conventions.
---

# Implementation Review

## Review the change

1. Identify the stated requirements and repository conventions. Review the diff and affected tests yourself against those criteria. Leave tracked files untouched and keep any files created by checks temporary.
2. Trace the behavior through its normal entry point and realistic failure paths. Check whether the change meets the requirements, works with existing callers and data, and respects security boundaries. Look for regressions, failures that leave inconsistent state, and errors that callers or maintainers would miss or struggle to diagnose.
3. Check whether dependencies and artifacts are current, have relevant security updates, and work with the project's stack. Prefer established libraries and frameworks when they fit the project.
4. Flag complexity when it creates a concrete risk or a meaningful maintenance cost. Look for unclear names, deep nesting, long functions, needless optimization, or code that is hard to change in isolation. Simple control flow and limited duplication can be appropriate. Check formatting and style against repository conventions. Treat speculative concerns and personal style preferences as optional.
5. Run the checks that cover the changed behavior and realistic failure paths. A representative run may be enough for a one-off script.

## Report the verdict

Lead with one verdict. It determines whether delivery can proceed only when the user or workflow requires it.

- `APPROVED` when the requirements and checks support approval.
- `CHANGES_REQUIRED` when a material issue remains.
- `BLOCKED` when missing evidence prevents a decision.

Rank findings by impact. For each finding, give the location, evidence, consequence, and smallest fix that resolves the issue. List the checks you ran and any meaningful gaps in what you could verify.
