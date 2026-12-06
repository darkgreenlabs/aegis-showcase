# System architecture

AEGIS combines two kinds of game data. The Static Data Export (SDE) describes item types, blueprints, and production recipes. The EVE Swagger Interface (ESI) supplies observations such as owned assets. Planetary Industry, the game's colony-based production system, also uses operator-captured observations from the RIFT tool. Operators maintain the supply chains, production objectives, and orders that give these observations meaning.

```mermaid
flowchart LR
    SDE["Static Data Export"] --> Import["Reference data import"]
    ESI["EVE Swagger Interface"] --> Runner["Scheduled ingestion"]
    RIFT["RIFT observation export"] --> Capture["Workbench capture and validation"]
    Operator["Operator intent"] --> Write["Configuration and order write paths"]
    Import --> DB[("PostgreSQL records")]
    Runner --> DB
    Capture --> DB
    Write --> DB
    DB --> Views["SQL views and repository queries"]
    Views --> Domain["Python domain services"]
    Domain --> API["FastAPI"]
    Domain --> Workbench["Streamlit Workbench"]
    API --> CLI["API clients, including CLI commands"]
```

The diagram shows representative paths. Workbench can call shared query and service code directly, as it does for assembly readiness. The CLI also has maintenance and inspection paths.

## Evidence and storage

| Component | Responsibility |
| --- | --- |
| Ingestion | Selects due jobs using the last successful pull and the configured interval. Station captures retain time, quantities, and immediate parent detail where available. |
| Observation capture | Validates and normalizes a submitted colony observation, checks for duplicates, and persists the capture. An inventory refresh has its own outcome after observation capture. |
| PostgreSQL | Holds normalized reference data, observed records, configuration, production orders, and fulfilment evidence. Views expose reusable latest-state and reporting logic. |
| Reconciliation | Compares observed installations with configured operations. Review surfaces expose unresolved differences for operator judgment. |
| Domain services | Traverse recipe dependencies, calculate readiness and campaign demand, and derive dependency-linked operator tasks. |
| Presentation and access | FastAPI exposes structured results and order workflows. Streamlit supports capture, configuration, and operational review. CLI commands support selected API workflows and administrative work. |

## Two planning paths

**Planetary supply chains.** Configured objective membership and canonical recipes determine which producers and inputs matter. Latest colony and station evidence feeds readiness and recovery analysis. The system tracks producer output, shared station stock, and destination inputs as distinct evidence. Assembly readiness evaluates material coverage and destination shortages. The whole-chain operations plan separately evaluates continuity, retaining a diagnostic action graph and projecting prioritized workflows for the operator.

**Manufacturing campaigns.** An ad hoc request or the stored lines of a production order feed the same campaign service. It consolidates shared demand before rounding production runs and tracks stock use within each calculation across relevant ownership and location boundaries. It evaluates manufacturing and reaction dependencies, producing job, transfer, and sourcing requirements. A reaction is an intermediate-material production process. The order calculation reads a consistent database snapshot and leaves the original order quantities intact.

Fulfilment has a separate evidence model. Operator records link production and delivery to order lines and payment and contract assertions to the order. Corrections retain void history, and summaries use active evidence. Lifecycle changes remain operator-controlled.

## Scope of the deployed design

Station allocation describes stock observed in a designated container. Campaign stock use is scoped to a single calculation. Both are advisory, with execution left to the operator. The whole-chain planner emits derived tasks and uses protected production cycles as a continuity signal. Forecasting time to depletion, routing optimization, persistent task execution, and cross-order inventory reservations are outside the capabilities presented here.
