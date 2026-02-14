# kb-python

Python implementation of the `kb` kanban tool.

**Part of the [Language Choice as Superpower](../README.md) research spike.**

## What This Is

A text-first, CLI kanban board tool. Same spec implemented in 6 languages to evaluate which languages give AI agents the best leverage. Python is one of two baselines (alongside Go).

## The Spec

See [SPEC.md](./SPEC.md) for the full specification. Key points:

- **Text-first:** The `.kb` file is the source of truth — human-readable, git-diffable, agent-friendly
- **CLI interface:** `kb add`, `kb move`, `kb ls`, `kb board`, `kb show`, etc.
- **Methodology-agnostic:** Lanes and flow, not Scrum opinions
- **Extension exercise:** After core works, add `blocked` status (auto-derived from deps) and `kb blocked` command

## Runtime

- **Language:** Python 3.12+
- **Dependencies:** Standard library only (no pip packages)
- **Run:** `python3 kb.py <command> [args]`

## Status

- [ ] Core: parser, serializer, internal model
- [ ] CLI: add, move, ls, board, show
- [ ] Extension: blocked status + kb blocked command
- [ ] Evaluation notes captured

## Evaluation Context

This implementation is being built by Claude Opus 4.6 with a human reviewer (Cedar). We're measuring:

- Token economy (solution size and total process cost)
- Lines of code
- Iteration count to working state
- Extension cost
- Qualitative fit: composability, naturalness, readability, surprise factor

See [EVAL.md](./EVAL.md) for results.
