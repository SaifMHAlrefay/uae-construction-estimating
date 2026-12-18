# AI and tools for estimating

## Safe uses of AI

- Extract text, schedules and quantities from **vector PDFs** and spreadsheets; classify BOQ items;
  draft RFQs/LPOs/emails; parse supplier quotes into a bid tab; check arithmetic; summarise specs
  and contract clauses (with citations to clause numbers).
- Image-based take-off from scanned drawings is **unreliable** — scale errors, missed layers,
  hallucinated dimensions. Use it for a first pass only.

## Controls

1. Every AI quantity has a source reference (drawing, sheet, grid, schedule row).
2. Human spot-checks: all high-value items + ≥10% random sample; record variances.
3. Keep units explicit (m vs mm; tonnes vs kg); run unit sanity checks (rebar kg/m³ concrete).
4. Prices only from dated supplier quotes or your own database, never from model memory.
5. Keep client drawings private — use tools with appropriate data handling.

## Software

Bluebeam Revu (PDF take-off/markups), CostX and Cubit (2D/BIM take-off), Planswift, Autodesk
Takeoff; Excel/Google Sheets templates for BOQs and bid tabs; BIM (Revit/IFC) quantity extraction
needs model checking (element classification, LOD).

## Building your own estimating agent

Pipeline: drawings → extracted elements (with references) → quantities via measurement rules →
rates from a dated price database → BOQ → RFQ/bid-tab generator. Add an audit log, unit tests on
known projects, and a "confidence/needs-review" flag per item.
