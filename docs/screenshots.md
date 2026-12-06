# AEGIS screenshot gallery

All five screenshots were captured from synthetic fixture replays. The Workbench views use implemented renderers with fictional operators, locations, and quantities. The continuity projection shows the implemented planner’s output in a fixture viewer.

## Workbench overview

[View the integrated Workbench screenshot in the README](../README.md#project-aegis). The same view brings together the chain summary, objective allocation, and intermediate and final assembly readiness.

## Objective station allocation

![Objective allocation showing 420 units at the station and a 60-unit objective shortfall](images/objective-station-allocation.png)

*Synthetic fixture replay. Assembly North requires 300 units of Material A. Of the 420 observed at the station, 240 are in the designated container, 40 are loose, and 140 are in other boxes. The objective still needs 60 units staged.*

## Installation reconciliation

![Observed installations showing one slot match and one unmatched configuration](images/installation-reconciliation.png)

*Synthetic fixture replay. Planet 200 matches a configured slot and its reported products agree. Planet 201 resolves to a known planet but has no matching configured slot. The selected evidence shows a reported product and an empty configured-operations list.*

## Assembly readiness

![Assembly readiness showing blocked final assembly and a one-unit minimum transfer for Branch A](images/assembly-readiness.png)

*Synthetic fixture replay. Final assembly is blocked because finished Branch B inventory is zero. Branch A has network stock for three cycles, limited by Beta, while the destination colony is one unit of Alpha short for the next cycle. Facility stock remains unknown.*

## Production continuity

![Whole-chain planner output showing two protected cycles and a preventative hauling workflow](images/production-continuity.png)

*Synthetic fixture replay of planner output in a fixture viewer. With two protected downstream cycles remaining, the planner places a preventative load-and-haul workflow in the* `DO_SOON` *queue.*
