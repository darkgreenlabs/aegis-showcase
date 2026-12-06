# Design principles

## Give evidence and intent independent lifecycles

Recipes describe what production requires. Observations describe what was seen at a particular time. Configured operations, designated containers, and order lines capture intent that can outlast an observation. A derived plan combines these inputs for a decision. Production and delivery confirmations have their own history, so a plan can be recomputed as inventory changes while the obligation and its fulfilment record remain traceable.

## Preserve uncertainty and provenance

Missing evidence, an observed zero, and an old capture have different implications. A historical station capture can establish a total while leaving allocation unknown if it lacks container detail. A known shortage can block assembly even when another input is unknown. Observation timestamps and source context let an operator assess age and scope. Assembly and continuity calculations each apply the evidence rules appropriate to their decision.

## Model physical context

A material quantity has an owner, a location, and sometimes a container or production destination. Stock available elsewhere can support a transfer even when a destination is short. Material already staged as an input has a different role from free supply. When several producers reference the same station inventory, assembly readiness adds the shared total once.

## Share rules across interfaces

PostgreSQL is the source of truth for stored state. SQL views handle reusable joins, latest-record selection, and aggregates. Python handles recipe traversal, campaign calculations, and workflow derivation. Interfaces consume these results. Assembly readiness, for example, uses the same service in FastAPI and Streamlit.

## Build and verify small operational slices

A slice starts with one operator question and follows it through acquisition, storage, interpretation, and a usable result. Station allocation illustrates this progression. Captures gained immediate container detail, a SQL view combined that evidence with an objective mapping, and the Workbench presented allocated, loose, and other-container stock with provenance. The development ledger separately recorded schema activation, the scheduled capture, SQL-to-Workbench agreement, and operator checks.

## Use AI assistance within a reviewable development process

The repository explicitly gives Codex a role in bounded changes. The documented workflow starts with architecture, backlog, and implementation review before a scoped patch. Verification records distinguish focused tests, disposable database acceptance, deployment activation, and operator acceptance. The history includes examples of synthetic regression fixtures and deployed checks, such as testing that corrections retain fulfilment history and comparing scheduled inventory capture with the Workbench result. The public account describes this workflow at project level. Individual authorship and the division of work for specific releases are left unspecified.
