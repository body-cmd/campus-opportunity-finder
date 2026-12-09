# MLH GHW CHALLENGE 2: Benchmark Grok Build's Models

## Benchmark prompt (identical for every attempt)
> "Write a Python function that reverses a string. Include a docstring and two example
> usages. Reply with code only, no explanations."
(This follows the challenge's own suggested example prompt.)

## Key finding: only ONE model is available on this account
`grok models` on this (free-tier) grok.com account lists exactly one model: **grok-4.7**
(default). Attempts to select any other model were rejected by the CLI:
- `grok-4.5`, `grok-4.1`, `grok-4.1-fast`, `grok-3` → all failed with
  `Couldn't set model '<id>': Invalid params: "unknown model id"` (raw outputs saved as
  `attempt-grok-4.5.txt`, `attempt-grok-4.1.txt`, `attempt-grok-4.1-fast.txt`,
  `attempt-grok-3.txt`).

So a true multi-model benchmark is **not possible on this account via the CLI** — no
Premium feature is involved; the other models simply are not offered to this account.
As the closest valid substitute, the same prompt was run 3 times on grok-4.7 at different
reasoning-effort settings (the only axis of variation the CLI exposes).

## Results (all three outputs executed in Python and verified correct)
| Run | Model | Reasoning effort | Wall time | Output file | Notes |
|-----|-------|------------------|-----------|-------------|-------|
| 1 | grok-4.7 | default | ~12 s | `attempt1-grok-4.7.txt` | One-line docstring; examples as inline prints with expected output in comments |
| 2 | grok-4.7 | low | ~14 s | `attempt-grok-4.7-effort-low.txt` | Full Google-style docstring (Args/Returns); examples stored in variables first |
| 3 | grok-4.7 | high | ~35 s | `attempt-grok-4.7-effort-high.txt` | Full Google-style docstring; concise inline-print examples |

All three returned the same core solution (`return s[::-1]`) and all example outputs were
verified by actually running the code (e.g. `olleh`, `nohtyp`).

## Pros and cons per configuration
- **grok-4.7 (default effort)** — Pro: fastest of the three and the leanest output; ideal
  for quick utility functions. Con: minimal one-line docstring, less documentation value.
- **grok-4.7 (low effort)** — Pro: most thorough documentation (full Args/Returns docstring)
  at near-default speed. Con: slightly more verbose example style; no speed benefit over
  default on this trivial prompt.
- **grok-4.7 (high effort)** — Pro: equally well documented as low effort with tidier
  examples. Con: ~3× slower (≈35 s) with no quality gain on a simple task — high effort only
  pays off on harder problems.

## Submission text (description of prompts, models, pros/cons)
I ran one fixed prompt ("Write a Python function that reverses a string, with a docstring
and two example usages") in Grok Build three times. My account only offers a single model,
Grok 4.7, so I benchmarked Grok 4.7 at its default, low, and high reasoning-effort settings:
default was fastest (~12 s) with a minimal docstring; low effort (~14 s) produced the most
complete documentation; high effort (~35 s) matched low effort's quality but was about 3×
slower, showing extra reasoning effort gives no benefit on simple tasks. All three outputs
ran correctly in Python. Note: Grok 4.5 / 4.1 / 3 were not selectable on this account
("unknown model id"), so a cross-model comparison was not possible.
