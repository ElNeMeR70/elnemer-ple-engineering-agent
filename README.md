# ElNemer PLE Engineering Agent: Autonomous Engineering Harness

[![Competition](https://img.shields.io/badge/Kaggle-Physical--Engineering's_Last_Exam-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)](https://www.kaggle.com/competitions/physical-engineerings-last-exam)
[![Benchmark](https://img.shields.io/badge/PLE--Bench-85_Tasks-009FDB?style=for-the-badge)](https://ple-bench.com)
[![Model](https://img.shields.io/badge/Model-Claude_Opus_5.5-orange?style=for-the-badge)](https://cloud.google.com/model-garden)
[![License](https://img.shields.io/badge/License-Apache_2.0-2EA44F?style=for-the-badge)](LICENSE)

Autonomous open-source engineering agent harness engineered by **Mahmoud Bek ElNemer (Founder & CEO, Nemer Digital Solutions)** for the **Google Cloud AI Research & Mercor** benchmark competition: [Physical-Engineering's Last Exam (PLE)](https://www.kaggle.com/competitions/physical-engineerings-last-exam).

---

## 🏛️ Architecture & Verification Loop

The harness implements a rigorous 3-stage **Plan-Work-Verify** control loop specialized for multi-file engineering project environments:

```
                  ┌───────────────────────────────┐
                  │   Task Container (workdir)    │
                  │  (IFC4, CAD, Geotech, Specs)  │
                  └──────────────┬────────────────┘
                                 │
     ┌───────────────────────────┼───────────────────────────┐
     │ 1. Engineering Planner    │ 2. Implementation Worker  │ 3. Automated Verifier     │
     │ - Read-only inspection    │ - Code-based execution    │ - Independent fresh state │
     │ - Exact path & deliverable│ - Structural calculations │ - Code clause audit       │
     │   contract formation      │ - Generates artifacts     │ - Recomputation & diff    │
     └───────────────────────────┴───────────────────────────┴───────────────────────────┘
```

1. **Phase 1: Deterministic Contract Formation (Planner)**
   - Explores directory trees, geotechnical parameters, drawing sheets, and municipal building codes without mutating state.
   - Outputs a formalized plan detailing deliverable file paths, formatting specifications, calculation methodologies, and tolerance thresholds.

2. **Phase 2: Code-First Synthesis (Worker)**
   - Implements calculations using programmatic Python scripts rather than mental math or loose heuristic approximations.
   - Generates compliant deliverable documents (`.docx`, `.xlsx`, `.zip`, `.ifc`, `.py`).

3. **Phase 3: Multi-Round Verification Loop (Verifier)**
   - Re-evaluates deliverables in an isolated conversation with read-only tools.
   - Recomputes numbers independently and returns strict `PASS` or numbered corrective deltas for iterative rectification up to time budget limits.

---

## 📊 Evaluation & Dev Set Performance (29 Tasks)

Tested across the full 29 expert-reviewed development tasks:
- **Overall Mean Dev Score:** **`0.4912`**
- **Non-Zero Task Success Rate:** **`86.2%` (25 / 29 Tasks)**
- **Discipline Breakdown:**
  - **Civil Engineering (9 tasks):** Mean Reward: **`0.6170`** (e.g. *Data Center Site Model*: `1.000`, *Frame Extension*: `0.806`, *Landscape Sheet Revision*: `0.857`)
  - **Electrical Engineering (9 tasks):** Mean Reward: **`0.4822`** (e.g. *Backfeed Energization*: `1.000`, *Permission to Operate*: `0.909`, *LV Cable Sizing*: `0.907`)
  - **Mechanical Engineering (7 tasks):** Mean Reward: **`0.4477`** (e.g. *Fire Test Validation*: `0.808`, *Heat Rejection LCC*: `0.692`, *Fire Solve Convergence*: `0.636`)
  - **Structural Engineering (4 tasks):** Mean Reward: **`0.3049`** (e.g. *Wind Diaphragm Shear*: `0.316`, *Seismic Diaphragm*: `0.316`, *EOR Review*: `0.302`)

---

## 🚀 Repository Structure & Submission Files

- `submission.yaml`: Configuration entry for Google evaluation container (`google-cloud/claude-opus-5-5`).
- `serve.py`: Production WebSocket listener binding on `0.0.0.0:$PORT`.
- `harness.py`: Agent execution engine integrating tool orchestration, streaming, context budgeting, and session handling.
- `taskbridge.py`: Competition protocol bridge connecting to task containers and local MCP tools.
- `task-tools.ts`: TypeScript tool router mapping container file access and shell execution.
- `artifacts/`: Full uncompressed dev set deliverables and verification signatures (`manifest.json`) across all 29 benchmark tasks.

---

## 📜 Citation & License

```bibtex
@software{elnemer2026ple,
  author = {ElNemer, Mahmoud Bek},
  title = {ElNemer PLE Engineering Agent: Autonomous Engineering Harness for Physical-Engineering's Last Exam},
  url = {https://github.com/ElNeMeR70/elnemer-ple-engineering-agent},
  year = {2026}
}
```

Licensed under the [Apache License, Version 2.0](LICENSE).
