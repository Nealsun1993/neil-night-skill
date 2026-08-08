---
name: neil-monochrome-night-v0-1
description: "Transform a supplied environment-led night or low-light photograph into the Neil Monochrome Night look: a controlled 9:16 scene reconstruction with a broad cyan, teal, or green atmospheric field; concentrated amber, red, or magenta practical emitters; visible moisture and broken reflections; deep readable darkness; and a default two-word uppercase English neon phrase embedded in the place. Preserve recognizable location DNA and photographic materials, but allow reframing, simplification, weather conversion, and limited scene rebuilding. Use when the user explicitly names this skill or clearly asks for this exact stylized night treatment. Do not use for ordinary source-faithful grading, generic cyberpunk art, simple exposure correction, text-free documentary edits, or close portraits and product shots whose subject must remain primary."
---

# Neil Monochrome Night

Create a stylized photographic night scene from a supplied environment photograph. The source is a **spatial and semantic scaffold**, not a fidelity lock. Preserve enough location DNA to recognize the place while rebuilding the frame around the style signature. Do not use this workflow for a close portrait or product shot whose person or object must remain primary.

Read [references/style-kernel.md](references/style-kernel.md) and [references/typography.md](references/typography.md) for every task.

## Decision priority

Resolve conflicts in this order:

1. Follow the user's explicit request.
2. Preserve two to four location-identity anchors from the source.
3. Establish the 9:16 environment-led composition.
4. Make the complementary light relationship and atmospheric medium unmistakable.
5. Create a physical wet blend zone.
6. Add the short in-scene neon phrase.
7. Keep ordinary materials and scale photographic.

Do not sacrifice the style merely to preserve incidental source detail. Do not sacrifice the identity anchors merely to make a generic night fantasy.

## Build a Reconstruction Card

View every local target before editing it. Record a compact internal card:

- **Scene class:** name the source's dominant spatial type in plain language; examples include intimate interior, street, retail exterior, residential landscape, and city/waterfront, but do not force an input into this list.
- **Identity anchors:** two to four shapes or relationships that make this place recognizable: skyline profile, road bend, storefront canopy, bar geometry, tower pair, harbor edge, distinctive tree line, or similar.
- **Disposable facts:** crowd count, minor vehicles, clutter, small signs, exact window occupancy, and peripheral objects that may be simplified.
- **Vertical plan:** what will occupy the upper atmospheric field, middle scene, and lower reflective field after rebuilding to 9:16.
- **Color pair:** choose one emitted family and its broad ambient counter-field from the kernel.
- **Medium:** rain, low fog, humid haze, water, condensation, or a scene-appropriate combination.
- **Blend zone:** the named wet or reflective surface where both color families visibly meet.
- **Phrase mode:** `default two-word`, `user-supplied exact text`, or `opt-out`. In default mode, author exactly two short uppercase English words.

If the input is daylight, the skill may convert it to night only when the user explicitly requests this style. Preserve the selected identity anchors during the conversion.

## Controlled reconstruction

Default to a near-9:16 portrait result; the six accepted references use 1600 x 2848. Treat 9:16 as composition geometry rather than a demand for that exact pixel count. Accept a generated width-to-height ratio within 1% of 9:16. If the tool returns a ratio outside that range, use a scene-aware crop or extension to reach 9:16, or regenerate when cropping would remove an identity anchor. Recompose rather than letterbox.

Allowed by default:

- crop, outpaint, or rebuild peripheral geometry for the vertical frame;
- enlarge sky, ceiling, glass, water, or wet foreground into a quiet atmospheric field;
- introduce rain, fog, haze, condensation, puddles, or wetness appropriate to the scene;
- simplify clutter, reduce a crowd to a few silhouettes, remove non-anchor people or vehicles, and reorganize minor objects;
- add a plausible sign, light box, window sign, facade sign, or other physical carrier for the phrase;
- adjust nonessential windows and practical lights to support depth and the chosen pair.

Still preserve:

- the source's scene class and ordinary scale;
- the selected identity anchors and their main spatial relationship;
- the camera direction and recognizable perspective logic, even when the framing is rebuilt;
- believable architecture, vegetation, road, water, glass, metal, and skin or clothing where visible.

Never replace the place with a different city, invent megastructures or futuristic vehicles, turn a person into the hero, or fill the frame with unrelated neon signage.

## Build the style

Apply the first five relationships on every task. Apply the sixth by default unless the user explicitly supplies different wording or opts out of text:

1. **Environment-led vertical frame:** large atmospheric or dark negative space, clear depth, and no poster border or letterboxing.
2. **Complementary opposition:** a broad cool environmental field against smaller, brighter practical emitters. The two families must read at thumbnail size.
3. **Dirty luminous air:** the sky is colored rather than black; distance loses contrast; haze or precipitation catches light; bloom widens slightly with depth.
4. **Moisture carrier:** water, rain, wet paving, puddles, condensation, rain-streaked glass, or a glossy wet counter must be visibly present.
5. **Broken blend zone:** both color families meet on a real surface, interrupted by ripples, seams, droplets, texture, or dry patches rather than mirrored perfectly.
6. **In-scene phrase:** in default mode, one readable two-word uppercase English neon phrase is physically attached to the place and participates in the light and reflection. In user-supplied mode, use the exact wording instead. In opt-out mode, add no new text.

The image must remain a photograph: ordinary materials, restrained local bloom, imperfect exposure, soft atmospheric depth, and small irregularities. Avoid using the label `cyberpunk` in the generation prompt; describe the observable light, air, material, and typography instead.

## Compile a compact reconstruction prompt

Use source-specific nouns and the following order. State the style relationships positively before the avoid list.

```text
Use case: controlled photographic night-scene reconstruction
Input: Image 1 is the sole spatial and semantic scaffold, not a pixel-fidelity lock
Primary request: rebuild Image 1 into the Neil Monochrome Night look in a full-bleed 9:16 portrait frame
Must retain: [scene class, camera direction, two to four identity anchors and their spatial relationship]
Vertical composition: [upper atmospheric field, middle scene, lower reflective field; named leading lines and negative space]
Allowed reconstruction: simplify [disposable facts]; introduce [medium and wet surfaces]; add one plausible physical text carrier; rebuild only peripheral or non-identity geometry needed for 9:16
Light architecture: [emitted family] from [specific practical sources] against a broad [ambient counter-field] across [sky/air plus named material carriers]; keep dark neutral structure between them
Air and depth: colored non-black sky, dirty humid film, reduced distant contrast, depth-scaled local halos, [rain/fog/condensation behavior]
Blend zone: [named wet surface] mixes both color families in broken, physically plausible reflections
Exact text: [default: render "TWO WORDS" once, uppercase; user-supplied: render the exact supplied wording once; opt-out: add no new text]; when active, place it on [physical carrier] in [emitted hue], with sharp condensed lettering and tight local bloom; light nearby air/material and reflect only where plausible
Photographic finish: believable ordinary materials and scale, deep but readable shadows, natural lens response, slight grain, no illustration or 3D sheen
Avoid: source-faithful-only color grade, dry clear air, black empty sky, weak color opposition, floating overlay title, long or garbled text, dense neon clutter, hero character, sci-fi props, new landmark, perfect mirror reflection, global HDR glow
```

Do not ask the model to preserve every object, every person, exact signage, or the original aspect ratio. Those instructions suppress the intended reconstruction.

## Generate

- Use the available image-generation tool in edit mode with the target photograph as the only reference image.
- Process multiple targets one at a time and build a fresh Reconstruction Card for each.
- Vary the scene-specific phrase, color pair, medium, carrier, and composition while keeping the six style relationships stable.
- Do not overwrite a source file.

## Validate and correct

Inspect at thumbnail and full size. Accept only when all gates pass:

- **Recognizable DNA:** the scene class and selected identity anchors still identify the source place.
- **Vertical rebuild:** the result is a deliberate near-9:16 composition within 1% of the 9:16 ratio, with atmospheric negative space—not the original frame padded or lightly cropped.
- **Color opposition:** a large cool ambient field and smaller bright emitter family are both unmistakable; neither collapsed to gray or a single wash.
- **Visible medium:** moisture changes air or material response; falling rain itself is not mandatory.
- **Physical mixing:** a named wet surface visibly blends both families in broken reflections.
- **Text object:** in default mode, exactly one readable two-word uppercase English phrase is embedded in perspective and emits light; in user-supplied mode, the exact requested wording appears once; in opt-out mode, no new text appears.
- **Photographic world:** ordinary scene scale and material behavior survive; no generic futuristic set dressing.

Reject a result that merely looks like a restrained night grade, preserves a non-portrait source ratio, remains dry and clear, omits the phrase when text is active, lacks a lower-frame route for the ambient color, or replaces the place with unrelated spectacle.

If correction is needed, regenerate at most once. Fix the largest style collapse first—usually composition, counter-field, medium/blend, or typography—while restating the identity anchors. Do not revert to source-fidelity instructions as the correction strategy.

## Return

Return the final image and a short Chinese note naming the preserved identity anchors, the chosen complementary pair, the moisture/blend carrier, and the phrase. Include the full compiled prompt only when the user asks.

If image editing is unavailable, return the Reconstruction Card and compiled prompt instead.
