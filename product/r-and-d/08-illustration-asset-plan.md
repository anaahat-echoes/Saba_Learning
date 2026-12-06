# Our World — Chapter 1 illustration asset plan

**Status:** Art direction established. Seven of the first-batch assets have now been
generated and committed as production assets under
`docs/science/living-nonliving/images/`. Generation stopped when the session's
image-generation credit quota was reached; the remaining assets are still missing
(see below) and the lesson shows an honest "picture coming soon" placeholder for
each one rather than a substituted icon.

## First asset batch

Produced (in `docs/science/living-nonliving/images/`):
- `horse-running.png` — a single horse running (movement example).
- `horse-and-foal.png` — white adult horse and black foal together.
- `horse-sleeping.png` — sleeping horse.
- `apple-tree.png` — apple tree.
- `apple-seed.png` — apple, cut apple and seed together.
- `walnut-tree.png` — walnut tree with walnuts.
- `river.png` — river in a mountain landscape.
- `toy-car.png` — wired into `ASSET_SRC` as `toyCar`, used by Discover and Play.
  The owner sourced this one directly rather than through generation.

Still missing (identify and source before swapping out the placeholders).
This list grew in the Agastya-merge revision, which folded his 12 sorting
items into the Play pool (see `curriculum/science/chapter-01-living-and-nonliving.md`
and the lesson's `SORT_POOL`):
- Bird, Butterfly, Cat, Fish, Flower (living — from Agastya's list, plus the
  existing Bird).
- Rock (Agastya's naming for the existing "Stone" item), Teddy bear, Ball,
  Book, Pencil (non-living — all from Agastya's list).
- Mushroom, Wooden chair (non-living/tricky — existing formal-lesson items).
- A simple "Chair" for the Life Detector (see below) can reuse the Wooden
  chair placeholder/asset once produced.

To source the rest: re-run the same generation approach once the account's image
quota resets (the prompts used for the first batch are a reasonable template — warm
watercolour/gouache storybook style, warm cream ground, soft natural light, no text,
square crop, subject fully visible and centred), or substitute externally-licensed
illustrations that meet the same style and accuracy requirements. Do not substitute
icon-font glyphs for these; the lesson code already isolates every image reference
in one `ASSET_SRC` map specifically so a real file can be dropped in later without
touching any other logic. A retry (for a cat illustration, as a quota check) was
attempted during the Agastya-merge revision and the quota was still exhausted.

## Short video/animation needs (Investigate stage)

The owner asked that anything requiring the child to notice *change over time* —
tree movement, how a tree gets its food, a mushroom growing, seed germination — be
*shown* (short video, time-lapse or animation) before she's asked to reason about
it, rather than asked about abstractly. Real video generation wasn't attempted this
pass: Canva's video tool is scoped to product/marketing guides (ads, demos,
unboxings), not a natural fit for a nature time-lapse, it requires explicit
per-use approval given its cost, and the image quota above suggests the same
credit pool is already under pressure.

Instead, the Investigate stage (now "The Secret Life of Plants", a five-question
plant-focused discovery) opens with the owner-supplied plant movement video
(https://youtu.be/yTzSIXUU_ds) as its own standalone "watch" screen, before any
question is asked — she watches it once, up front, and the questions that follow
draw on what she noticed in it (question 4, "Do plants move?", explicitly refers
back to it). Questions 1–3 each use a hand-built tap-through "flipbook" — 2–3
emoji frames with a caption, advanced by the child tapping "Next ▶" at her own
pace (see `PLANT_QUESTIONS[].show.frames` in the lesson's script). This is a
genuine small animation the child drives herself, not a static picture standing
in for motion. If real video/time-lapse footage becomes available for questions
1–3 later (licensed stock
footage is probably the better source for authentic nature time-lapses, rather
than AI generation), it should replace that question's flipbook, not supplement
it.

## Production requirements
- Generate each illustration as an independent image, not a cropped panel from the contact sheet.
- Use the watercolor/gouache storybook style, warm cream ground, natural light and Kashmir-informed landscape where it supports the learning.
- Keep subjects recognisable and scientifically accurate.
- No baked-in labels or UI.
- Supply alt text and crop guidance separately.
- Any girl depicted must wear trousers/jeans or a long dress covering her legs.
- Review each asset before adding it to the formal asset library.

## Initial horse colour choice
The adult horse is white; the foal is black. This colour pairing is the approved reference for the first Science chapter's horse illustration.
