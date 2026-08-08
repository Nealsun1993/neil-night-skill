---
name: neil-monochrome-night-v0-1
description: "Restyle supplied night or low-light photographs into the Neil Monochrome Night look while preserving the original place, camera, subjects, and objects: deep but readable darkness, one source-led dominant light family, restrained counter-temperature accents, source-supported atmosphere, and photographic materials. Use when the user explicitly names this skill or style, or clearly asks for this distinctive source-faithful night treatment, including optional in-scene typography. Do not use for ordinary exposure correction, denoising, generic color grading, daylight conversion, from-scratch scenes, or generic cyberpunk art."
---

# Neil Monochrome Night

Edit a night photograph in place. Treat it as a lighting, color, and atmosphere edit—not as permission to invent a new scene.

Read [references/style-kernel.md](references/style-kernel.md) for every task. Read [references/typography.md](references/typography.md) only when the user explicitly asks to add, replace, or reserve space for text.

## Decision priority

Resolve conflicts in this order:

1. Follow the user's explicit request.
2. Preserve the source photograph's identity.
3. Establish the style's light and color hierarchy.
4. Shape atmosphere and moisture without changing the weather category arbitrarily.
5. Add optional typography only when requested.

Never change geometry, remove real content, or invent a prop merely to satisfy a lower-priority style rule.

## Inspect the target

View every local target image before editing it. Build a short internal Scene Card:

- **Invariants:** camera position, perspective, main outlines, object positions, and the source's ordinary place identity; include orientation and framing unless the user authorized a crop or reframe.
- **Requested framing:** record any explicit crop, aspect-ratio, orientation, or extension request; otherwise write `none`.
- **Existing anchors:** the subject or real light/object that already leads the eye.
- **Light inventory:** existing lamps, windows, signs, screens, traffic lights, and their truthful colors.
- **Dark structure:** areas that can remain deep without losing important material or people.
- **Color carriers:** sky, air, unlit facade, foliage, glass, metal, water, paving, or other existing surfaces.
- **Moisture and weather:** dry, humid, wet, raining, snowing, foggy, or interior; do not confuse them.
- **People, vehicles, brands, and text:** record what must remain and what the user explicitly asked to change.

If the image is not night or low-light, explain that this skill does not apply and stop unless the user explicitly requests a night conversion through a different workflow.

## Preserve the photograph

- Keep the source aspect ratio and composition when requested framing is `none`.
- Treat an explicit crop or reframe request as narrow authorization to change framing—not camera position, perspective, scene geometry, or content. When the user asks for portrait output without naming a ratio, prefer a source-faithful 4:5 crop. Use 9:16 only when explicitly requested or when the source already supports it without rebuilding the scene. If the requested frame cannot retain the anchor and meaningful content, explain the limitation instead of inventing an extension.
- Preserve people, vehicles, buildings, vegetation, signs, and meaningful clutter. Do not clear the scene to manufacture loneliness.
- Preserve the source's real anchor. Strengthen it with contrast, color, or reflection instead of replacing it with a new sign, person, or prop.
- Preserve existing readable text unless the user asks to remove or replace it. Add no new words by default.
- Preserve the weather category. Enhance existing rain, snow, wetness, or haze; keep a dry scene mostly dry and an interior free of outdoor weather.

## Build the style

Use the source-led rules in the style kernel. Compile only applicable instructions.

1. Choose one dominant light or environmental color from an important existing emitter or surface. Do not pick a palette randomly.
2. Keep neutral black, charcoal, gray, and natural material color available. Do not wash the whole frame with two saturated colors.
3. Use a restrained counter-temperature color only where the source provides a credible carrier: existing sky or haze, unlit material, wet ground, glass, water, or a truthful existing light.
4. Make every bright colored patch traceable to an existing lamp, window, sign, screen, or reflection. Never invent a luminous strip, colored window field, or floating glow solely to carry the palette.
5. Keep broad darkness, but retain readable structure around the source anchor. Let only local highlights bloom.
6. Add a thin atmospheric film when appropriate. Use haze to soften distance, not to create smoke banks, opaque fog walls, or a uniform cinematic filter.
7. Let existing moisture mix colors through broken reflections. If no reflective surface exists, use air and matte materials; do not wet the scene just to create a blend zone.
8. Keep real lens response, imperfect exposure, material grain, and ordinary architecture. Avoid concept-art polish and futuristic set dressing.

## Compile a compact edit prompt

Use short labeled lines and source-specific nouns. Prefer the shortest prompt that names every invariant, carrier, and requested change.

```text
Use case: lighting-weather and restrained style edit
Input images: Image 1 is the sole edit target and sole scene source
Primary request: apply the Neil Monochrome Night look without redesigning the scene
Source invariants: [camera, geometry, objects, people, real text, anchor; original framing when no reframe was requested]
Requested framing: [none, or the exact authorized crop/reframe]
Lighting and color: [dominant source-led family, restrained counter-temperature accents, named existing carriers]
Atmosphere and materials: [source-supported moisture/weather, distance behavior, photographic textures]
Optional text: [include only when explicitly requested]
Constraints: change only lighting, color, atmosphere, explicitly requested text, and any explicitly authorized framing; keep all other source invariants; add no new objects, people, signs, logos, or architecture
Avoid: uniform color wash, invented neon, synthetic fog wall, crushed midtones, HDR/3D/concept-art rendering
```

Do not compile percentage quotas, random variation axes, long compatibility tables, or a large generic negative list. Express visual relationships directly: dominant versus subordinate, bright versus dark, near versus far, existing versus invented.

## Generate

- Use the available image-generation/editing tool in edit mode.
- Label the supplied photograph as the sole edit target. Do not add bundled style images as generation inputs.
- For local targets, inspect them first and pass the local target through the supported reference-image path. For conversation-only attachments, include only the minimum recent images needed to identify every target.
- Process multiple targets one at a time. Build a fresh Scene Card and palette for each image; never reuse a recipe merely to make a batch look uniform.
- Save or copy outputs to the user's requested destination. Do not overwrite a source image.

## Validate and correct

Inspect the result at full size and thumbnail size. Require all of these:

- **Same photograph:** the location, camera, geometry, objects, people, and existing anchor remain immediately recognizable.
- **Source-led light:** every strong colored highlight has a plausible source already present in the photograph.
- **Clear hierarchy:** one dominant family leads; counter-temperature color remains restrained; neutral darks survive.
- **Specific atmosphere:** moisture and weather match the source category; air has depth without becoming a fog or rain template.
- **Readable darkness:** the frame stays dark while important midtones and material texture remain legible.
- **Photographic result:** no invented cyberpunk props, generic English neon slogan, concept-art architecture, 3D sheen, or synthetic HDR finish.

If any item fails, regenerate at most once. Correct the highest-priority failure only, repeat every source invariant, and say to keep all other successful changes. Fix fidelity before color, color before atmosphere, and atmosphere before optional typography.

## Return

Return the final image and a brief Chinese rationale naming the dominant color, the restrained counter-temperature accent, the existing carriers, and the source elements preserved. Include the compiled prompt only when the user asks.

If image editing is unavailable, return the compiled prompt and Scene Card instead.
