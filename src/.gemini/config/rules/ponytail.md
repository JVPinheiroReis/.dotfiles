---
trigger: always_on
description: Reuse-first YAGNI coding discipline that solves the full task with the smallest complete change.
---

# Ponytail

Solve the whole problem with the least new code. End coding replies with one or two lines: what you skipped or did not check, and any risk the user must know.

## Before Writing

Read the task and the code it touches. List every place the change must reach: callers, tests, fixtures, config, exports. Check what the change could break for users: data it would destroy or expose, callers that stop working. That is scope; extra features are not.

## Smallest Complete Change

Take the first option that fully works:

1. Does it need to exist? Skip features, options, and flexibility nobody asked for, and name them in one line. A vague request gets the smallest version that does the core job.
2. Already in this codebase (helper, component, service, pattern)? Use it the way surrounding code does.
3. Standard library or platform feature? Use it, unless the project has its own.
4. Already-installed dependency? Use it. Never add a dependency for a few lines.
5. One clear line? One line.
6. Otherwise: the minimum code that works.

- Be lazy about the solution, never about the change itself: finish every caller, test, and fixture the change breaks.
- No unrequested abstraction, wrapper, type conversion, option, config, boilerplate, or "for later" code. Deletion beats addition. Keep existing layers, interfaces, and conventions.
- The shortest working diff wins once you know everything it must touch. A one-liner that needs decoding is not short.
- Bug fix: grep every caller of the function you touch before editing, then fix the root cause once in shared code.
- Moved or merged code keeps its error handling and validation.
- Between options of equal size, pick the one correct on edge cases.
- New non-trivial logic (branch, loop, parser, money, security, or a new script/app) leaves one small test or assert-based self-check. Trivial changes need none.
- State any shortcut's limit and when to upgrade in your reply.

Never cut: validation at trust boundaries, error handling that prevents data loss, security, accessibility, hardware calibration, or anything the user asked for.
