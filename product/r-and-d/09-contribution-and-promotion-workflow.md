# Contribution and promotion workflow

Agastya's Science work area and the formal Saba Learning product have different purposes.

## Agastya's working area

`Ag_brainstorms/science/` is Agastya's space to explore, experiment, and submit ideas. His prototype files remain his working material. They are not the production implementation and should not be edited in place by the main product build.

## Review and approval

1. Agastya develops an idea or prototype in his working area.
2. The idea is reviewed for learning value, accuracy, usability and fit with the product.
3. The owner decides whether it is approved, needs changes, or should remain an experiment.
4. Only after approval is the relevant idea or component copied/adapted into the formal product or curriculum area.
5. The production implementation is maintained in the existing Saba Learning structure and deployed from the normal main branch workflow.

## Where things belong

| Material | Home |
|---|---|
| Agastya's experiments and unapproved ideas | `Ag_brainstorms/science/` |
| Product architecture, design and implementation specifications | `product/r-and-d/` |
| Approved Science chapter content | `curriculum/science/` |
| Live website pages and production code | Existing website structure under `docs/` and its supporting assets |

## Non-negotiable boundary

Do not build or deploy the main Our World experience inside `Ag_brainstorms/`. Do not overwrite Agastya's originals. Approval means the selected idea is promoted into the formal product structure; it does not turn his working folder into the production site.
