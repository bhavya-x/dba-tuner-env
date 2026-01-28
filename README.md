<div align="center">

# 🗄️ DBA Tuner Env

**An OpenEnv environment where an AI agent learns to be a Database Administrator — rewriting SQL queries for measurable plan-cost reduction.**

[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![DuckDB](https://img.shields.io/badge/DuckDB-Engine-FFF000?style=flat-square&logo=duckdb&logoColor=black)](https://duckdb.org/)
[![Docker](https://img.shields.io/badge/Docker-OpenEnv-2496ED?style=flat-square&logo=docker&logoColor=white)](https://www.docker.com/)
[![OpenEnv](https://img.shields.io/badge/OpenEnv-RL%20Env-7E57C2?style=flat-square)](https://github.com/openenv)

</div>

---

## Overview

`dba-tuner-env` is a reinforcement-learning environment that frames query optimisation as an interactive task. The agent observes a slow analytical SQL query, optionally inspects its plan, and submits a rewritten equivalent. Reward is derived **deterministically** from the reduction in DuckDB's physical execution-tree operator count — no wall-clock timing involved, so runs are fully reproducible.

## Why this exists

Most "SQL tuning" benchmarks rely on noisy timing signals. Plan-tree complexity gives a clean, reproducible reward that captures the kind of structural simplifications a good DBA would make: predicate push-down, redundant-join elimination, expression hoisting, and so on.

## Quick Start

```python
from server.dba_tuner_env_environment import DbaTunerEnvironment
from models import DbaTunerAction

env = DbaTunerEnvironment()
obs = env.reset(seed=42, level=1)
print(obs.scenario_description)

# Inspect plan (one-time +0.1 reasoning bonus)
obs = env.step(DbaTunerAction(action_type="explain"))
print(obs.query_plan)

# Submit a rewrite
obs = env.step(DbaTunerAction(
    action_type="rewrite",
    sql=(
        "SELECT CASE WHEN total_amount > 500 THEN 'high' "
        "WHEN total_amount >= 100 THEN 'medium' ELSE 'low' END AS segment, "
        "COUNT(*) AS cnt FROM orders GROUP BY segment"
    )
))
print(f"Reward: {obs.reward:.2f}  Reduction: {obs.metadata['cost_reduction_ratio']:.2%}")

# Lock in the score
obs = env.step(DbaTunerAction(action_type="done"))
print(f"Final score: {obs.reward:.2f}")
env.close()
```

## Action Space

| Action | Effect |
|---|---|
| `explain` | Return DuckDB `EXPLAIN` output for the current query (+0.1 reasoning bonus, one-time) |
| `rewrite` | Submit candidate SQL; reward proportional to plan-cost reduction |
| `done` | Terminate episode and return final score |

## Reward Signal

```
reward = (original_op_count - rewritten_op_count) / original_op_count
       + 0.1 if explain was used
       - penalty for incorrect / non-equivalent rewrites
```

Equivalence is verified by executing both queries on the seeded DuckDB tables and comparing result sets.

## Building the Docker Image

```bash
docker build -t dba-tuner-env .
docker run -p 8000:8000 dba-tuner-env
# Web UI at http://localhost:8000/web
```

## Repository Layout

```
.
├── server/
│   ├── app.py
│   ├── dba_tuner_env_environment.py   # Environment implementation
│   └── requirements.txt
├── client.py                          # Reference client
├── inference.py                       # Inference helpers
├── models.py                          # Action / observation schemas
├── openenv.yaml                       # OpenEnv manifest
├── Dockerfile
└── pyproject.toml
```

## Co-Authors

Built collaboratively. See commit history for contributions from [@aksharagupta08012007](https://github.com/aksharagupta08012007).
