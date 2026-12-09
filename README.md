# titlecase-go

A [Harbor](https://github.com/laude-institute/harbor) evaluation task that challenges an AI agent to port [`ppannuto/python-titlecase`](https://github.com/ppannuto/python-titlecase) (commit `42f43e2de55bf003b286c6f8e8d8b2d26676a167`, `2024-04-05`, MIT License) into a Go CLI program using only the Go standard library.

## Overview

The agent starts inside `/workspace/repo` with the original Python repository and must:

1. Build a Go program in `/workspace/repo` that reads one title per line from `stdin` and writes the titlecased result to `stdout`, one title per line.
2. Use **only the Go standard library** (no external Go modules).
3. Remove all `.py` files from `/workspace/repo` and ensure `go build ./...` succeeds.
4. Match the original Python `titlecase()` output **byte for byte** across all inputs.

### Why This Task Is Hard

The original `python-titlecase` implementation relies on Python regular expressions with look-ahead, look-behind, and back-references. Go's standard `regexp` package (RE2) does not support these features, so an agent cannot mechanically translate the regexes—it must re-implement the tokenization and edge-case rules with explicit rune/string logic. Subtle bugs surface on rare inputs such as Unicode dashes, smart quotes, `O'`/`l'`/`d'` apostrophe casing, `Mc` prefixes, honorifics (`Mr`, `Mrs`, `Ms`, `Dr`), inline periods (`example.com`), mixed-case brands (`iTunes`), and all-caps lines with initials (`WASHINGTON, D.C.`).

## Task Anatomy

```text
titlecase-go/
├── instruction.md              # Task prompt visible to the agent
├── task.toml                   # Harbor configuration (timeouts, separate verifier)
├── environment/
│   ├── Dockerfile              # Agent container (FROM golang:1.23, WORKDIR /workspace/repo)
│   └── python-titlecase/       # Source Python repo + NOTES.md rule analysis
├── solution/
│   └── solve.sh                # Reference oracle solution in Go
├── cheat/
│   └── solve.sh                # Cheat check (hardcodes visible answers, no real port)
├── tests/
│   ├── Dockerfile              # Separate verifier container (python:3.12-slim + Go 1.23)
│   ├── test.sh                 # Verifier entry point (runs harbor-rewardkit)
│   ├── reward.toml             # Weighted-mean aggregation config
│   ├── build.py                # Criterion: go build ./... passes
│   ├── no_python.py            # Criterion: no .py files remain AND build passes
│   ├── behaviour.py            # Criterion: exact line-match rate on hidden inputs
│   ├── gen.py                  # Deterministic fixture generator (random.seed(1))
│   └── data/
│       ├── inputs.txt          # 2,000 visible test inputs
│       ├── expected.txt        # 2,000 visible expected outputs
│       ├── hidden_inputs.txt   # 2,000 hidden test inputs
│       └── hidden_expected.txt # 2,000 hidden expected outputs
└── screenshot/
    ├── oracle.png              # Oracle run screenshot
    └── nop.png                 # Nop run screenshot
```

## Verification & Scoring

The verifier runs in a **separate container** (`environment_mode = "separate"` in `task.toml`) so the agent cannot access `tests/` or the hidden fixtures. Grading uses `harbor-rewardkit` (`tests/reward.toml`) with `weighted-mean` aggregation:

| Criterion | Weight | Description |
|---|---:|---|
| `build` | `1.0` | `1.0` if `go build ./...` succeeds in `/workspace/repo`, else `0.0`. |
| `no_python` | `1.0` | `1.0` if no `*.py` files exist under `/workspace/repo` **and** `go build ./...` succeeds, else `0.0`. |
| `behaviour` | `4.0` | Builds the Go binary, feeds `tests/data/hidden_inputs.txt` via `stdin`, and scores the fraction of lines matching `tests/data/hidden_expected.txt` byte for byte. |

Expected reward benchmarks:
- **Nothing done (`nop`):** `(0×1 + 0×1 + 0×4) / 6 = 0.000`
- **Build only:** `(1×1 + 0×1 + 0×4) / 6 ≈ 0.167`
- **Perfect solution (`oracle`):** `(1×1 + 1×1 + 1×4) / 6 = 1.000`

## Running Harbor

Validate the task with the reference solution (`oracle`), the do-nothing baseline (`nop`), or a model/agent:

```bash
# Reference solution (must score 1.0)
harbor run -p ./titlecase-go -a oracle

# Do-nothing baseline (must score 0.0)
harbor run -p ./titlecase-go -a nop

# Run with an agent and model
harbor run -p ./titlecase-go -a <agent> -m <provider/model>

# Open the results viewer (http://127.0.0.1:8080)
harbor view ./jobs
```

## Harbor Evaluation Results

| Evaluation | Expected Score | Actual Score | Status |
|---|---:|---:|---|
| Oracle | 1.0 | 1.000 | PASS |
| Nop | 0.0 | 0.000 | PASS |
| Cheat | Below 0.2 | 0.167 | PASS |

### Reward Evidence

- Oracle reward: `1.000` ([oracle.png](screenshot/oracle.png))
- Nop reward: `0.000` ([nop.png](screenshot/nop.png))
- Cheat reward: `0.167` — `cheat/solve.sh` builds a Go binary that prints hardcoded lines from `answers.txt` without deleting Python files or implementing `titlecase`, so it only earns the `build` weight (`1/6 ≈ 0.167`) and fails `no_python` and `behaviour` on the hidden test set.

## Task Reflection

1. **Rules the agent got wrong most often:** Sub-phrase capitalization after punctuation and Unicode dashes, apostrophe casing (such as `l'Grange` versus `O'Grange`), and preserving inline periods and mixed-case acronyms in all-caps lines. These cases were challenging when translating Python regex behavior into Go's standard library.
2. **What would make the task harder:** Extend the task to cover the optional callback handler and whitespace-related flags (`preserve_blank_lines` and `normalise_space_characters`), with additional hidden tests for multiline inputs, non-ASCII apostrophes, and Unicode punctuation.
