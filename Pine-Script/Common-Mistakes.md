---
title: Common Pine Script Mistakes
tags: [pinescript, tips, mistakes]
---

# Common Pine Script Mistakes (and How to Avoid)

From community experience and docs:

1. **Repainting signals** — Using realtime `close` without confirmation. Prefer confirmed values or `barstate.isconfirmed`.
2. **Missing `//@version=6`** at the absolute top.
3. **Hard-coded magic numbers** — Always use `input.*`.
4. **Too many `request.security`** calls — Expensive; cache and minimize.
5. **Ignoring strategy() settings** for backtests (commissions, slippage, initial capital).
6. **Not testing across regimes** — Bull, bear, range, different assets.
7. **Forgetting to handle `na` values**.
8. **Over-complexity** in one script. Extract to functions/libraries.
9. **Publishing without proper description** and testing.
10. **Copy-paste without understanding** — especially security calls and execution timing.

Test incrementally. Use the visual tools (plots) to verify every step.
```

To include more "how to build trading knowledge" content, the notes already cover it well.

Finally, add a short note on using screeners/ideas in workflows. But to wrap up.

Let's update the todo and do a final listing + perhaps git init if appropriate, but no need unless specified.

The repo is the vault now.

Run a terminal to see total size or list key files.