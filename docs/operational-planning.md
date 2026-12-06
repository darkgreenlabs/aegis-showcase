# Operational planning case study

An operator needs 300 units of **Material A** staged for **Assembly North**. Station inventory shows 420 units. How much is staged for this objective, and does the production chain need immediate intervention?

All names, quantities, and scenarios below are synthetic. The tables explain implemented decision rules and are illustrative rather than captured application output.

## 1. Measure stock against declared intent

The operator configures a mapping for the production group, character, station, material, and exact container name, **Assembly North Reserve**. The declared requirement is 300 units. A scheduled station capture provides the station total and immediate parent breakdown.

| Evidence from one capture | Units |
| --- | ---: |
| In the designated reserve container | 240 |
| Loose at the station | 40 |
| In another container | 140 |
| Total at the station | 420 |

The allocation view reports 240 allocated and 60 remaining to source against the objective. The operator can consider moving the 40 loose units and check whether 20 from the other container can be reassigned. The destination mapping expresses the operator's intent, while the reported allocation comes from observed custody. A subsequent capture can confirm the move.

If the capture has a station total but lacks parent detail, the allocated and remaining quantities are unknown. If the operator maps the container before declaring demand, the allocated quantity can still be observed and the remaining requirement stays unknown. In both cases the operator knows which missing input would resolve the decision.

## 2. Check assembly and continuity separately

In a separate readiness check for the same illustrative operation, a recipe consumes 20 units of Material A and 10 of Material B per cycle. The applicable readiness ledger shows 120 units of A and 30 of B in its network inventory scope. This scope is distinct from the container allocation above.

| Required input | Network quantity | Units per cycle | Cycles supported |
| --- | ---: | ---: | ---: |
| Material A | 120 | 20 | 6 |
| Material B | 30 | 10 | 3 |

The minimum is three cycles, limited by Material B. If the resolved destination colony has an observed five units of B, it is five units short of the next schematic cycle there. The network has enough B to consider a transfer. Facility-level staging remains unconfirmed. Final assembly has its own readiness check using finished inputs, so upstream capacity alone cannot establish final readiness.

The continuity planner separately considers downstream protection. A stopped feeder with enough stock in a configured protection buffer can be monitored while buffered production continues. When a confirmed shortage requires upstream production, the derived operator workflow can link production, export, custody transfer, receipt or hauling, and refill. The resulting order of work follows the physical dependencies. AEGIS presents the workflow for the operator to carry out.

## What transfers to other domains

Warehouse allocation, maintenance supply, and production planning share this problem. Aggregate stock, stock dedicated to an objective, and material physically staged at a destination support different decisions. Combining declared intent with evidence at the right level of detail exposes actionable shortfalls while preserving uncertainty about the rest.
