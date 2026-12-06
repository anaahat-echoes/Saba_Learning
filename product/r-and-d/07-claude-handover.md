# Claude handover — Saba Learning R&D

**Date:** 6 December 2026  
**Purpose:** Implementation brief after R&D review  
**Do not treat this handover as approval for a wholesale rebuild.**

## Repository context

Repository: `anaahat-echoes/Saba_Learning`

Read first:
- `CONTEXT.md`
- `STRATEGY.md`
- `Ag_brainstorms/README.md`
- `Ag_brainstorms/science/README.md`
- `Ag_brainstorms/science/living-nonliving/proposal.md`
- `Ag_brainstorms/science/living-nonliving/index.html`
- R&D documents in `product/r-and-d/`

The `Ag_brainstorms/science/` area is Agastya's working space for his ideas and experiments. It is not the production home for Our World and must not be used as the place to run the main website. When an idea is reviewed and formally approved, copy/adapt the approved contribution into the appropriate formal product or curriculum location on the main branch. Keep his original working files in his area; do not overwrite them. R&D specifications live in `product/r-and-d/`; approved Science curriculum lives in `curriculum/science/`; production website code belongs in the existing website structure under `docs/`.

## Product constraints

1. Preserve the existing Saba Learning website and its working English, Numbers, Classes, Book and Progress experiences.
2. Do not introduce a new framework or unnecessary dependencies.
3. Do not refactor unrelated modules.
4. Keep today's Classes as the weekly teaching hub. Activities should launch from a class and return to it; do not duplicate the full activity inside every dated class.
5. Our World should be a subject world alongside the existing worlds, not a separate application.
6. Respect the current repository's organically evolved structure. Prefer small, reversible additions.
7. Use British English.
8. Illustrations must follow the visual design system. Any depicted girl must have legs covered by trousers/jeans or a long dress.
9. Agastya's Life Detector and Sorting Game are his contribution. Preserve the original and credit the contribution in the formal implementation notes.

## Pedagogy

Use the established teaching principles:
- foundations before pace;
- retrieval and spaced practice;
- explicit modelling;
- I do → We do → You do;
- wait for self-correction;
- meaningful feedback;
- independent evidence, not exposure or game score;
- finish with a credible success.

For the Science chapter, use Discover → Investigate → Play → Explain.

## Chapter 1 requirements

Implement the Living and Non-living Things experience using the chapter specification:
- five characteristics: movement, nutrition, respiration, growth and reproduction;
- scientifically accurate handling of plants, seeds, fungi, toy cars, rivers and sleeping animals;
- Kashmir-relevant examples where useful;
- a learner explanation stage;
- teacher-facing misconception notes;
- short, age-appropriate vocabulary support.

Do not use the simplistic test "living things all move, eat, breathe and have babies individually". The chapter specification explains the necessary nuance.

## Learner evidence

Keep these distinct:
- introduced;
- supported/prompted;
- developing;
- secure for now.

For the immediate Chapter 1 post-lesson test, the tutor-facing labels may be Independent / Prompted / Not yet secure. Do not infer stable traits from one session.

## Visual implementation

- Replace icon-font symbols used as core science illustrations with actual subject illustrations.
- Keep the existing visual treatment of the site in mind; audit before changing global styles.
- Do not bake labels into images.
- Add descriptive alt text.
- Ensure responsive crops, keyboard access, clear focus and reduced-motion support.

## Delivery sequence

1. Review the R&D documents and flag contradictions or missing information.
2. Confirm scope/learner identity with the owner before finalising learner-specific assumptions.
3. Inspect existing site navigation and class launch/return behaviour. The intended user-facing addition is an **Our World** entry alongside the existing English/Word World and Numbers World destinations.
4. Propose the smallest integration plan.
5. Review Agastya's prototype as a contribution. Once the relevant ideas are approved, copy/adapt the approved interaction into the formal Our World implementation under the existing website structure. Build the Our World landing page and Science Chapter 1 as a separate module; preserve his original prototype in his working area.
6. Add Our World to the existing home/navigation. Give it a Science destination; connect Today's Class to the same Science lesson and return the learner to the class. Do not duplicate the lesson content in each dated class.
7. Test mobile, keyboard and learner flow.
8. Report changed files, tests run, known gaps and any owner decisions required.

## Explicit non-goals

- No wholesale redesign.
- No rewrite of English or Numbers.
- No new database or framework without a demonstrated need.
- No replacing existing class pages with a new lesson engine.
- No modifying Agastya's proposal or original prototype.
- No claiming mastery from a single score or tap-based sort.
