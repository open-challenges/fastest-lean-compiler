---
spec: submission.md/v1
problem: ../../PROBLEM.md
title: Interpreter symbol cache and primitive fast paths
author: weihaoyang
date: 2026-12-03
code: https://github.com/weihaoyang/lean4/tree/42d03da621ea2aba48e771f8906deac83614e968
agent:
  model: OpenAI GPT-6
  harness: Codex
  role: backport, source review, and local build verification
---

# Interpreter symbol cache and primitive fast paths

This v4.36.0 candidate backports two general-purpose Lean IR interpreter optimizations. The first puts a per-interpreter, direct-mapped cache for persistent symbol names in front of the regular name map. The second evaluates native USize, UInt64, and Array primitives directly, keeping the upstream ownership rules and avoiding boxed calls.

The implementations are credited to upstream [Lean PR #16148](https://github.com/leanprover/lean4/pull/16148) and [Lean PR #16153](https://github.com/leanprover/lean4/pull/16153). The latter's upstream regression exercises wraparound, zero divisors, shift and conversion edges, and borrowed array access. Codex integrated the two changes on the benchmark's exact base and compiled the modified stage-1 C++ library with Apple Clang 21. The complete local toolchain build is in progress. The official comparison will establish Cedar speed and byte-for-byte theorem agreement.

Use the organizer's four-round sandbox to reproduce the comparison:

```sh
FLC_ROUNDS=4 python3 scripts/verify.py \
  --code https://github.com/weihaoyang/lean4/tree/42d03da621ea2aba48e771f8906deac83614e968 \
  --sandbox docker
```
