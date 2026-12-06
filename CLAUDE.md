# Project Guide: Restaurant POS

A multi-tenant restaurant POS. Guests scan a table QR code and order from their phones. Staff confirm, cook, serve and bill.

## Documentation map

| File | What it holds | ID format |
|---|---|---|
| docs/glossary.md | Shared vocabulary | - |
| docs/prd.md | What the product must do | `PRD_P.T.S` |
| docs/hld/00-index.md | Design decisions and their reasons | `HLD_P.T.S` |
| docs/tech_approach/00-index.md | Tables, endpoints, jobs | `Tech_P.T.S` |
| docs/ui_ux/00-index.md | Visual and interaction rules | `UX_P.T.S` |
| docs/progress.md | The work list and status | task `P.T.S` |
| docs/ui_ux/design_progress.md | Screen design and polish status | - |
| docs/braindump.md | Ideas and open questions. Not requirements | `Q`, `A` |

`P` is the phase, `T` the topic, `S` the item. The same `P.T` is the same topic in every set.

## How to work

1. Pick the first task in docs/progress.md that is not done or blocked, unless told otherwise.
2. Read every ID on its `Refs` line.
3. Inspect the existing code before changing it.
4. Build, test, then update progress.
5. If the documents do not decide something, record it in docs/braindump.md. Do not guess silently.

## Project rules

@docs/rules.md
