# Style Kernel

Use this reference to make source-led decisions. Do not copy every line into the generation prompt.

## Contents

- Identity and stable reference traits
- Color architecture and physical carriers
- Darkness, air, weather, and moisture
- People, objects, scale, and drift guards
- Visual acceptance

## Identity

Create a real night or low-light photograph dominated by deep, structured darkness and a small number of practical lights. Let one source-led color family organize the frame, then use a restrained counter-temperature accent where the existing scene can physically carry it. Let real air, precipitation, glass, water, or damp surfaces connect the colors without turning the image into a generic cyberpunk set.

## What the references actually share

Keep these invariants:

- Preserve believable streets, interiors, vehicles, buildings, signs, and materials.
- Preserve the source hierarchy. When the source is environment-led, keep the environment ahead of any person or added graphic; when a person or object already leads, keep that subject primary.
- Use a real existing anchor: a pedestrian, vehicle, object, facade, sign, or light.
- Keep large dark fields while retaining structure and material around the anchor.
- Use weather or moisture specifically: rain, snow, puddles, droplets, humid air, or no precipitation according to the source.
- Use perspective, leading lines, foreground texture, depth, and selective reflection instead of a fixed composition template.
- Keep the image photographic, with local bloom, imperfect exposure, and natural material response.

Do not treat these as invariants; they vary across the references:

- exact hue or complementary pair;
- number of lights;
- presence of a person;
- city, street, interior, or close-object scale;
- reflection coverage;
- readable signage;
- portrait ratio or camera viewpoint.

## Color architecture

Choose color from the source, not from a random recipe.

### Default relationship

- Let one dominant family own the most important practical lights or the broad environmental field.
- Keep the second temperature visibly smaller, dimmer, or less saturated.
- Retain neutral black, charcoal, gray, off-white, and truthful material color between them.
- Preserve small real-color exceptions such as traffic signals, vehicle lamps, screens, or brand lighting already present.

### Useful source-led pairings

Use these as relationships, not mandatory swatches:

| Source evidence | Dominant treatment | Restrained response |
|---|---|---|
| warm street lamps, shop light, amber windows | amber or warm white practical light | petrol blue, deep teal, or cool gray in sky, glass, distant air, or unlit material |
| red or magenta sign/light already leads | red or magenta practical light | muted cyan, blue-green, or cold gray on existing background carriers |
| cool white or cyan scene already defines the place | cool blue/cyan environmental field | small truthful amber, red, or warm-white practical lights |
| nearly monochrome source | keep the native dominant family | use only tiny temperature separation; do not force a second field |

At thumbnail size, read one clear family first and the counter-temperature note second. If two saturated halves divide the frame evenly, reduce the secondary family or restore neutral material between them.

## Physical carriers

Name existing carriers in the prompt. Prefer two or three concrete nouns over an area quota.

- **Air carriers:** night sky, shallow haze, rain curtain, snowfall, distant humid air.
- **Matte carriers:** unlit facade, concrete, foliage, painted wall, asphalt outside a light pool.
- **Reflective carriers:** wet paving, puddle, water, glass, polished counter, vehicle body, metal.
- **Light sources:** existing lamp, window, sign, screen, traffic signal, vehicle lamp.

Keep emitted color attached to a source or its plausible reflection. Keep ambient color on air or material. Never create a new luminous object merely because a color lacks a carrier.

## Darkness and exposure

- Preserve broad darkness and negative space.
- Keep the source anchor and adjacent material readable.
- Allow small near-black pockets; avoid turning visible sky or a large important object into a flat empty void.
- Keep bloom local to practical lights. Do not make every window, reflection, or wet edge glow.
- Avoid global underexposure as a shortcut. Shape darkness selectively.

## Air, weather, and moisture

- Enhance the source's weather instead of replacing it with a standard rain scene.
- Use no falling rain in a dry interior or a dry street unless the user explicitly requests weather conversion.
- Use shallow haze to reduce distant contrast. Keep it transparent enough to preserve geometry.
- Render precipitation at a density and scale consistent with the source; avoid a uniform overlay.
- Let only already-wet or plausibly damp surfaces reflect strongly.
- Break reflections with surface texture, ripples, seams, dry patches, or viewing angle.

## People, objects, and scale

- Preserve every meaningful person and object unless the user asks for removal.
- Keep the source's existing hierarchy. Do not enlarge a person into a hero or erase a crowd to make the frame empty.
- Preserve ordinary scene scale. Do not add megastructures, underground halls, tunnels, cables, machinery, holograms, or futuristic vehicles.
- When reframing, crop or extend existing geometry conservatively; never redesign the location.

## Drift guards

Reject the result when any of these is true:

1. The output looks like a new location with the same topic.
2. A new slogan, neon sign, person, vehicle, building, or light strip became the anchor.
3. Rain, mirror wetness, or fog was applied uniformly to an unsupported scene.
4. Red/cyan or amber/teal became a full-frame two-color wash.
5. Midtones disappeared and only black plus glowing accents remain.
6. Lights or windows changed count or position without user instruction.
7. Materials look painted, rendered, plastic, or synthetically sharpened.
8. Every batch item converged on the same portrait composition or lonely-night narrative.

## Visual acceptance

At thumbnail size, recognize the same place and source anchor before noticing the style. At full size, trace every strong colored light to a source, read important materials inside the darkness, and see atmosphere as depth rather than decoration.
