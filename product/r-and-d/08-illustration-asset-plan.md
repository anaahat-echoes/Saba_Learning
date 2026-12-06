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

Still missing (identify and source before swapping out the placeholders):
- Local bird.
- Butterfly.
- Beetle.
- Mushroom.
- Stone.
- Wooden chair.
- Toy car.
- Seed germination sequence (four stages: dry seed, root, shoot, seedling).
- A plant turning towards light (for the Investigate stage's movement clue).

To source the rest: re-run the same generation approach once the account's image
quota resets (the prompts used for the first batch are a reasonable template — warm
watercolour/gouache storybook style, warm cream ground, soft natural light, no text,
square crop, subject fully visible and centred), or substitute externally-licensed
illustrations that meet the same style and accuracy requirements. Do not substitute
icon-font glyphs for these; the lesson code already isolates every image reference
in one `ASSET_SRC` map specifically so a real file can be dropped in later without
touching any other logic.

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
