# CSE240A Branch Predictor (Final Project, Option 2)

UCSD CSE 240A (Fall 2026, Jishen Zhao) — Final Project Option 2: branch predictor.
A seven-bank TAGE-style hybrid predictor under the 64K-bit budget.

## Results (six visible traces, MRP %)

| Predictor | Avg MRP | Bits |
|---|---|---|
| gshare:13 | 5.599 | 16.4K |
| tournament:9:10:10 | 4.725 | 14.3K |
| **this project** | **2.2085** | 64,288 / 65,792 |

Beats both baselines on every visible trace (mm_1: 0.270 vs 2.581; fp_2: 0.219 vs 1.678);
stable across trace halves (2.2700 / 2.2922); gshare and tournament verified
bit-identical to the reference implementation (6.79M branches per predictor type);
Docker autograder image (gcc 5.4 / Ubuntu 16.04) builds clean with identical results.

## Design

Seven-bank TAGE (CBP2016-style family): 512-entry tagged banks; geometric global
histories 130/76/44/26/15/9/5 bits; per-bank tags 9-12 bits (LEN_TAG=12 with
per-bank truncation); 3-bit counters; multi-bit usefulness bits; provider/alternate
prediction; path-history + compressed-history mixing; 4,099-entry bimodal base;
allocation RNG seeded at 7 for determinism. Exact per-bank budget accounting:
64,288 bits self-reported.

## Layout

- `src/` — course framework (`main.c`, `predictor.h`, `Makefile`) + `predictor.c` (custom predictor)
- `traces/` — six visible SPEC-like traces (bz2)
- `report/` — report source (`main.tex`, `ref.bib`, `sig-alternate.cls`) + built `main.pdf`
  (ISCA sig-alternate two-column 10pt, 6 pages; the Gradescope submission is `report/main.pdf`)

## Build & run

```sh
cd src && make
./predictor --custom ../traces/int_1.bz2   # custom predictor on one trace
```

Configuration knobs are compile-time `-DTG_*` flags (swept ~60 configurations;
see the ablation table in the report).

## Report

`report/main.pdf` — design rationale, ablations, robustness and correctness
verification, and the AI-usage appendix (prompts, outputs, and what worked).