---
name: coding-guidelines
description: Use when planning, writing, changing, or reviewing code. Covers reversible decisions, readable implementation, and house engineering defaults.
---

# Coding Guidelines

## Decisions and scope

- Make routine, reversible decisions using the request and repository conventions. State assumptions that affect the result. Ask when ambiguity could materially change the outcome, when proceeding could cross a stated boundary, or when a decision is costly to undo.
- Skip speculative work. If a credible failure mode warrants extra complexity, weigh its likelihood and impact against the maintenance cost. Keep the change focused and preserve behavior that callers rely on.
- Reuse repository code first. Prefer the standard library or an existing dependency when it fits. Add a dependency when it clearly simplifies the work or provides a capability the project needs.

## Changing existing code

- Refactor early in a feature change when the current design makes the new behavior hard to express or verify. Simplify the affected code before extending it. Rewrite a small, well-bounded piece when that yields clearer control flow or puts a rule in one place. Keep the refactor scoped to what the feature needs.
- Check how comparable features, items, and entry points handle the same rule. Aim for consistent behavior in validation, defaults, errors, and edge cases wherever the same rule applies. Follow the established behavior when it fits, and make intentional differences explicit in the code or tests.
- Prefer a shared implementation when multiple paths enforce the same rule and should change together. Keep separate implementations when the rules differ or sharing would make the paths harder to follow.

## Readable, reliable code

- Use names from the problem domain. Make inputs, main steps, and outputs easy to trace. Prefer straightforward control flow and add an abstraction when it makes the job easier to follow. A little duplication can be clearer than a shared abstraction.
- Comment on why a rule or constraint matters. Validate at trust boundaries and let unexpected failures surface clearly. Catch exceptions for useful context, cleanup, recovery, or boundary reporting. A clear error and nonzero exit can suffice for a small script.
- Verify changed behavior through its normal entry point. When refactoring, check that callers still get the behavior they rely on. When changing a shared rule, check representative paths for consistent results. Match the checks to the impact and realistic failure modes.
- Write logs for people first. Include useful diagnostic context and omit sensitive values. Add structured output when a consumer needs it. Make progress visible during long operations.
- Use familiar terms and units in the UI. Tell users when missing, stale, or estimated data changes how they should interpret a result or what they should do next. Keep implementation details in maintainer docs.
