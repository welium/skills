---
name: coding-guidelines
description: Use when planning, writing, changing, or reviewing code. Covers reversible decisions, readable implementation, and house engineering defaults.
---

# Coding Guidelines

## Decisions and scope

- Make routine, reversible decisions using the request and repository conventions. State assumptions that affect the result. Ask when ambiguity could materially change the outcome, when proceeding could cross a stated boundary, or when a decision is costly to undo.
- Skip speculative work. If a credible failure mode warrants extra complexity, weigh its likelihood and impact against the maintenance cost. Keep the change focused and preserve behavior that callers rely on.
- Reuse existing code, the standard library, or a dependency the project already uses when it fits. When the alternative is building and maintaining substantial functionality yourself, prefer a well-maintained library. Choose a license compatible with the project’s intended use and distribution. Among comparable options, prefer a permissive license.”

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
- Keep implementation details in maintainer docs, away from user-facing UI.

## Ongoing maintenance

- Start migrating as soon as upstream deprecates an API or dependency you use. Complete the migration well before support ends. Remove compatibility workarounds as soon as all supported versions and callers can use the replacement.
- Fix technical debt promptly when it slows development, causes recurring failures, or makes changes risky. Prioritize a focused refactor or rewrite when it can resolve the underlying problem faster than repeated patches.
- Investigate warnings your change introduces or exposes in the code you touch. Fix the cause before calling the change complete. Avoid simply suppressing or ignoring warnings without understanding and addressing the underlying issue.
