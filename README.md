# Project AEGIS

**Darkgreen Labs · Operational intelligence for EVE Online**

AEGIS is a private operations and logistics system for EVE Online, a multiplayer game with player-run manufacturing and supply chains. This public engineering showcase documents how the system turns inventory observations, production recipes, and operator intent into decisions about what to build, what to move, and which shortages need attention.

A station can appear well stocked while the container designated for a production objective is short. A stopped feeder can look urgent while downstream buffers still cover several production cycles. AEGIS models those distinctions so an operator can trace an action back to its evidence.

![AEGIS Workbench showing the Assembly North chain summary, station allocation, and assembly readiness](docs/images/workbench-overview.png)

*Synthetic fixture replay. The Workbench shows 240 of 300 required units allocated to Assembly North, while final assembly is blocked because only one of two finished intermediate inputs is ready.*

## Implemented capabilities

| Capability | Operational answer |
| --- | --- |
| Scheduled data acquisition | Which inventory was observed, where was it held, and when was it captured? Selected ingestion jobs run on a configured cadence and persist results in PostgreSQL. |
| Installation reconciliation | Where do observed planetary installations and configured operations match, and which discrepancies need operator review? |
| Objective stock allocation | How much observed station stock is staged in the named container for an objective, and how much remains to stage or source against the declared requirement? |
| Assembly and continuity planning | Which materials constrain assembly, which destination shortages are confirmed, and which upstream interruptions warrant intervention given current buffers? |
| Manufacturing campaign planning | What jobs, transfers, and remaining material requirements follow from a multi-product request? The planner consolidates shared demand and accounts for stock once within the calculation. |
| Production orders and fulfilment | What did the operator request, and what production, delivery, payment, or contract evidence has been recorded? |

## How it was built

The operator defines the decision to support, the evidence that can justify it, and the cases that should remain unknown. Codex assists within that scope. The documented workflow starts with the existing architecture and backlog, then moves through implementation, targeted tests, and activation checks. The operator controls deployment and acceptance decisions.

Station allocation shows how this worked in practice. The scheduled capture gained container-level detail. A PostgreSQL view matched observed contents to an operator-defined objective, and the Workbench exposed the shortfall and its evidence. A recorded deployment check followed an unattended capture through the SQL result and a fresh Workbench session. Both reported the same allocation and left remaining demand unknown because no target had been set.

## Stack and status

AEGIS uses Python, PostgreSQL, FastAPI, Streamlit, and a Python CLI. It combines the EVE Swagger Interface (ESI), the Static Data Export (SDE), and operator-submitted colony observations. Scheduled ingestion uses Docker Compose and systemd.

The private project's records document deployed checks for scheduled station inventory and allocation, installation reconciliation rendering, assembly readiness, the whole-chain plan, and fulfilment evidence. Throughput and time-to-depletion forecasting, automated fulfilment imports, and task execution remain future work. This repository contains engineering documentation. Its worked example and screenshots use synthetic fixtures.

- [System architecture](docs/architecture.md)
- [Design principles and AI-assisted development](docs/design-principles.md)
- [Operational planning case study](docs/operational-planning.md)
- [Screenshot gallery](docs/screenshots.md)
