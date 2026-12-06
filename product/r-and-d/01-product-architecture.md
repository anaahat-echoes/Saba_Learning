# Saba Learning — Product architecture (provisional)

**Status:** R&D draft, based on repository evidence  
**Prepared:** 6 December 2026

## Product intent

Saba Learning is best understood as a connected learning environment rather than a collection of unrelated games. Its job is to help a tutor or parent plan purposeful learning, present engaging practice, observe what the learner can do independently, and use that evidence to decide what comes next.

## Architecture

### 1. Learner layer
A learner record holds only information that changes teaching decisions:
- age/grade and language context, when confirmed;
- current strengths and learning needs;
- skills introduced, practised and independently demonstrated;
- misconceptions and recurring errors;
- confidence/engagement observations;
- review schedule and next mastery gates.

Do not collapse these into one score. Exposure, supported success and independent mastery are different states.

### 2. Subject worlds
Each subject is a distinct learning space with its own curriculum and domain language. Existing evidence includes:
- English World: letters, listening, blending, building words, word ladders and reading.
- Numbers World: number concepts and practice.
- Science: a proposed Living or non-living experience in the contributor area.
- Book/reading experience: an existing reading surface.

Subject worlds may share visual and interaction components, but must not share inappropriate assumptions about progression or assessment.

### 3. Lesson orchestration
The class experience is the bridge between curriculum and the learner:
- select a learning objective;
- choose a short sequence of activities;
- include retrieval/review of prior learning;
- introduce or model a new idea;
- provide guided practice;
- provide an independent check;
- record evidence and next steps.

The dated class pages and upcoming class page are the starting point. Do not replace them until their current role and data flow are understood.

### 4. Evidence and progression
Every activity should declare:
- learning objective;
- prerequisite knowledge;
- what the learner must do;
- what counts as a correct or meaningful response;
- what feedback is given;
- what evidence is recorded;
- whether the result is prompted, supported or independent.

Progress should be represented at skill level, not inferred from a game score alone.

### 5. Tutor/parent layer
The adult-facing experience should make it easy to:
- understand the current learning priority;
- see what evidence supports the learner's status;
- prepare or adjust a lesson;
- distinguish a one-off slip from a recurring misconception;
- choose the next small teaching move.

It should not turn the adult into a data-entry clerk.

## Shared interaction pattern

A reusable activity can follow this pattern where appropriate:

1. **Orient:** explain the task in child-friendly language.
2. **Model:** show one example if the concept is new.
3. **Try:** invite the learner to act.
4. **Respond:** give specific, kind feedback.
5. **Retry or extend:** adapt based on the response.
6. **Reflect:** briefly name what was learned.
7. **Record:** store the evidence needed by the learner model.

Not every activity needs all seven steps. A quick retrieval game should remain quick.

## Navigation proposal

Use a small number of stable top-level destinations:
- Home / Today's learning
- Subject worlds
- Books / reading
- Progress
- Teacher tools

This is a proposal, not an instruction to redesign the current home page immediately.

## Non-functional requirements

- Child-first readability and touch targets.
- Responsive layout for tablets and phones.
- Keyboard and screen-reader access where practical.
- Reduced-motion support.
- Fast loading and graceful failure when external fonts/icons are unavailable.
- No loss of progress on a transient activity error.
- Clear separation between child-facing content and adult-only notes.
- British English spelling and punctuation unless a curriculum source requires otherwise.

## Decisions still open

- Whether the current class pages are authored manually, generated from structured lesson data, or a hybrid.
- Whether progress is stored locally, in a repository data file, or in a service.
- Whether all subject worlds share one learner model or use subject-specific skill records.
- Whether Saba Learning is the sole target product or an architectural reference for another learner's system.
