# Saba Learning — visual design system

**Status:** Directional specification for the next visual asset pass  
**Prepared:** 6 December 2026

## Design intent

The learning environment should feel like entering a beautifully illustrated children's storybook: warm, curious, calm and recognisably connected to the child's world. It should not look like a generic worksheet portal or a dashboard assembled from icon-font glyphs.

## Visual language

- Picture-book illustration with tactile, hand-painted or softly textured detail.
- Warm natural light and a restrained palette drawn from Kashmir: meadow greens, apple reds, walnut browns, mountain blues, saffron and warm cream.
- Clear silhouettes and recognisable objects. Educational accuracy takes priority over decorative complexity.
- Use a mixture of contextual scenes and isolated object illustrations.
- Keep the visual hierarchy simple: one main idea per screen, clear action and readable text.
- Use consistent character design and illustration treatment across modules.

## Character and clothing rule

When a girl is depicted, her legs must be covered: trousers with a top, jeans, or a long dress/frock. Do not depict short dresses, skirts or shorts. Keep character age, proportions and clothing consistent across a sequence.

## Local setting

Use Kashmir naturally where it enriches understanding:
- apple orchards and apple trees;
- walnut trees and walnuts;
- horses and foals;
- meadows, streams and mountain foothills;
- familiar local birds, insects and small animals.

Do not force a Kashmiri backdrop into every illustration. A simple isolated object is preferable when it teaches the concept more clearly.

## Asset types

1. **Scene illustrations:** a setting that establishes context or a story.
2. **Object illustrations:** one recognisable object on a clean or transparent background.
3. **Character illustrations:** recurring people with stable appearance and clothing.
4. **Process illustrations:** a clear visual sequence such as seed → sprout → plant.
5. **Comparison pairs:** two or more objects shown at the same scale to support classification or contrast.

## Educational illustration rules

- Avoid abstract decorative symbols as substitutes for the object being taught.
- Do not rely on icon-font graphics for core learning content.
- Show the relevant feature clearly; do not hide it behind decoration.
- Avoid misleading anthropomorphism where it could confuse a science concept.
- Use a consistent viewpoint and lighting within a set.
- Leave clean negative space where the interface may place a label or prompt.
- Never bake essential instructional text into an image; keep text accessible and editable in the page.

## UI visual rules

- Large, readable type and generous line spacing.
- High-contrast controls with clear focus states.
- Touch targets suitable for a young learner.
- Rounded cards may be used, but avoid excessive card-on-card nesting.
- Motion should be subtle, purposeful and respect reduced-motion settings.
- The illustration should carry meaning; UI chrome should remain quiet.

## Asset metadata

Every approved image should have:
- descriptive filename;
- subject and learning purpose;
- asset type;
- source / generation note;
- alt text;
- crop guidance;
- module and lesson tags;
- approval status.

## Quality gate

Before an illustration enters the live site, check:
- Is the subject immediately recognisable?
- Is the science/content accurate?
- Does it match the established style?
- Is the character depiction compliant with the clothing rule?
- Does the image support a learning objective?
- Does it crop well on mobile and desktop?
- Is there an appropriate alt text description?

## Implementation constraint

Do not introduce a new graphics framework just to display images. Use the site's existing HTML/CSS patterns and a simple, organised asset directory. Audit existing typography and colour before changing global styles.
