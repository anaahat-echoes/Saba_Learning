# Saba Learning — R&D foundation audit

**Prepared:** 6 December 2026  
**Status:** Initial repository audit; design work not yet authorised against an assumed learner identity.

## 1. What exists in the repository

The current repository is a functioning learning environment, not a blank slate.

- `CONTEXT.md` describes a one-to-one English phonics tutoring programme for a six-year-old Kashmiri girl for whom English is a second language.
- `STRATEGY.md` establishes a teaching approach centred on blending, confidence, phoneme-first instruction, delayed correction, spaced repetition and explicit mastery gates.
- `docs/english/` contains interactive English activities, including letters, listening, blending, word building, word ladders and reading.
- `docs/numbers/` contains an interactive Numbers World.
- `docs/classes/` contains dated class experiences and an upcoming class page.
- `docs/progress/` contains a progress interface.
- `docs/book/` contains a book/reading experience.
- `Ag_brainstorms/science/living-nonliving/` contains a proposed interactive Science lesson with a Life Detector, five signs-of-life cards and a sorting game.

## 2. Existing pedagogical decisions to preserve

The current strategy already makes several important decisions. The wider product should inherit these unless evidence shows they need revision:

1. Build foundational skills before moving quickly through a syllabus.
2. Use modelling, guided practice and independent practice.
3. Give the learner time to self-correct before supplying an answer.
4. Revisit previously learned material through spaced practice.
5. Use explicit mastery gates rather than assuming that exposure equals learning.
6. Protect confidence and finish learning sessions with a meaningful success.
7. Track independently demonstrated knowledge separately from material merely introduced.

## 3. Product architecture — initial map

This is a provisional map based on the repository's actual structure, not a claim that all modules are complete.

| Layer | Existing evidence | R&D task |
|---|---|---|
| Learner experience | English, Numbers, Book and class pages | Define one coherent navigation and progression model |
| Subject worlds | English and Numbers; Science proposal | Specify how subject modules share common interaction patterns |
| Lesson orchestration | Dated class pages and upcoming class | Define how a teacher assembles and sequences a class |
| Learner model | Context, known words and progress records | Define evidence, mastery, review and learner-state data |
| Teaching system | Strategy and lesson notes | Convert principles into operational teacher behaviours |
| Visual language | Existing activity pages | Audit consistency and establish reusable design tokens and illustration rules |

## 4. Important distinction: evidence versus assumption

The existing files provide evidence about the current learner, teaching approach and working software. They do not establish that every proposed feature has been tested with the learner.

All future R&D documents should label statements as one of:

- **Observed:** directly recorded in a class, assessment or learner interaction.
- **Existing design:** already implemented or explicitly specified in the repository.
- **Working assumption:** a reasonable provisional choice used to keep design moving.
- **Open question:** requires observation, parent/teacher input or a learner test.

## 5. Scope and repository safety

This audit is stored in `Ag_brainstorms/`, the repository's designated proposal area. Existing formal curriculum, class pages and working modules are not changed by this audit.

No existing prototype should be replaced merely to make the architecture look uniform. Reuse, adapt or retire components only after a documented review of their learning purpose and actual behaviour.

## 6. Identity and scope clarification required

The repository's current `CONTEXT.md` identifies the learner as Saba, a six-year-old Kashmiri girl. The recent planning conversation referred to building around Agastya's work.

Before learner-specific profiles, illustrations and curriculum assumptions are finalised, confirm whether this R&D package is for:

- Saba Learning as represented by this repository; or
- Agastya's separate learning system, with this repository serving as a reference or prototype.

This is a material distinction. The product architecture can be shared, but learner profiles, age-level assumptions, curriculum and visual representation must not be transferred between children without evidence.
