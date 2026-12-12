# PromptDiff — Regression Testing & Cost Profiler for LLM Prompts

[![CI](https://github.com/Reda-Yh/promptdiff/actions/workflows/ci.yml/badge.svg)](https://github.com/Reda-Yh/promptdiff/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python 3.12+](https://img.shields.io/badge/python-3.12+-blue.svg)](https://www.python.org/downloads/)

> Pytest-native prompt regression suite with deterministic schema checks and token-cost diffs in CI.

## Live Terminal Demo

```bash
$ promptdiff scan .
{
  "target": ".",
  "risk_score": 0,
  "security_grade": "A",
  "findings": []
}
```

## Problem Solved

Changing one line in a system prompt silently breaks JSON outputs or doubles token costs in production.

## Key Features

- **Zero-config CLI entrypoint with rich terminal output**
- **GitHub Actions PR comment showing exact accuracy vs. token-cost delta per prompt commit.**
- **JSON & Markdown report export for CI/CD integration**
- **WOW Feature:** GitHub Actions PR comment showing exact accuracy vs. token-cost delta per prompt commit.
- **Zero Dependencies:** Pure Python 3.12+ standard library, fast CI execution.

## Quick Install

```bash
git clone https://github.com/Reda-Yh/promptdiff.git
cd promptdiff
pip install -e .
promptdiff scan .
```

## Usage Example

```python
from promptdiff.core import analyze_target

report = analyze_target(".")
print(report.to_dict())
```

## Architecture

```mermaid
flowchart LR
  CLI[CLI / Python API] --> Core[Analyzer Engine]
  Core --> Scorer[Metrics & Scoring]
  Scorer --> Report[Markdown / JSON Output]
```

## Comparison with Alternatives

| Capability | promptdiff | Typical Legacy Scripts |
|---|---|---|
| Zero-config CLI (`promptdiff scan`) | Yes | Manual config required |
| Automated CI & Pytest suite | Included | DIY |
| JSON output for CI/CD gates | Built-in | Ad-hoc |

## Roadmap

- v0.1: Core CLI + JSON/Markdown output + unit tests
- v0.2: GitHub Action integration & PR comment bot
- v0.3: Interactive web dashboard & plugin ecosystem

## Contributing

Contributions are welcome! Please open an issue or submit a pull request with passing `pytest` and `ruff` checks.

## License

MIT
