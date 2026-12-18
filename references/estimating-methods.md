# Estimating methods

## Reading drawings

Check title block (project, revision, scale, date), north point, grid lines and levels; read
general notes and specs first; cross-check architectural vs structural vs MEP; schedules (doors,
windows, finishes, rebar bending schedules) are often faster than scaling. Never scale a drawing
marked "do not scale" — use dimensions; raise an RFI for conflicts.

## Measurement standards

| Standard | Use |
|---|---|
| POMI (Principles of Measurement International, RICS) | Common in the Gulf for building works |
| NRM2 (RICS New Rules of Measurement 2) | UK-style building BOQs; NRM1 for cost planning |
| CESMM4 (ICE) | Civil engineering works |
Measure **net quantities as fixed**; allowances for waste, laps (unless the standard says
otherwise), working space and cutting go into **rates**, not quantities — follow the stated
standard's specific rules (e.g. rebar measured by mass from schedules, laps per standard).

## Typical trades and units

Excavation m³ · blinding/concrete m³ · formwork m² (contact area) · rebar tonnes · blockwork m² ·
plaster m² · screed m² · tiling m² · waterproofing m² · paint m² · doors/windows nr · MEP by
length (m) and number (nr) · steelwork tonnes.

## Waste factors (heuristics — state as assumptions)

| Material | Typical allowance |
|---|---|
| Ready-mix concrete | 2–5% |
| Rebar (cutting, offcuts; laps if not measured) | 3–8% |
| Blocks | 3–5% |
| Tiles (straight lay / diagonal or complex) | 5–10% / 10–15% |
| Plaster/render | 5–10% |
| Paint | 5–10% |
| Timber/formwork ply (reuses matter) | by number of uses |

## Unit-rate build-up template

```
Item: ____  Unit: ____  Measurement rule: ____
Material: qty per unit × price (incl. delivery) × (1 + waste)        = A
Labour:   gang cost per hour ÷ output (units per hour)                 = B
Plant:    hire rate ÷ output (+ fuel, operator)                        = C
Subcontract (if any)                                                   = D
Direct cost = A + B + C + D
+ site overheads/preliminaries %   + head-office overhead %
+ risk/contingency %   + profit %   (VAT shown separately)
```
Use your company's recorded outputs; published outputs (Spon's, etc.) are UK-based — adjust for
UAE labour productivity, heat-stress midday break (15 Jun–15 Sep, 12:30–15:00) and logistics.

## Checks

Top-20 items review; cost/m² GFA vs benchmarks; ratios (rebar kg/m³ concrete — typically
80–150 kg/m³ for buildings, check design); formwork m² per m³ concrete; arithmetic re-check in a
second method; every assumption listed.
