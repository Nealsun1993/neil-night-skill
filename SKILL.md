---
name: neil-monochrome-night-v0-1
description: "Restyle a supplied night or low-light photograph into a 9:16 night scene built on one complementary pair — amber against teal-green, red against cyan-blue, warm white against petrol blue — where the warm half emits from every real light source and the cool half fills sky, fog and unlit distance as ambient air, the two mixing visibly on wet ground. Truthful off-hue lights like traffic signals keep their real colour. The air is deliberately dirty: haze, a sky that is never black, lifted blacks, contrast dying with distance, halos widening toward the background. Visible weather fills the frame, any human stays a silhouette under 10% of frame height, emitter count scales with the scene, and lit windows give buildings mass at city scale. Optional layers add unreadable micro-text and a short English title. Use when the user supplies a night photo and wants complementary colour tension and polluted-city atmosphere with photographic realism, rather than dense neon signage, clear night air, or painted concept art."
---

# neil-monochrome-night v0.10

Restyle a supplied night photograph. Preserve the signature **脏空气、暖光冷场、补色对抗、湿地融合、窗光成体、人物极小**:

- keep the air dirty: haze film, glowing sky, lifted blacks, contrast dying with distance;
- let one complementary pair carry the frame: the emitted half owns every light source, the cool half fills the air;
- make the two families mix visibly on the wet ground and in the sky gradient;
- scale the light budget to the scene, and let a field of quiet lit windows give buildings their mass;
- make the weather medium visibly suspended in that air;
- reduce any human to a small silhouette;
- keep it photographic, never painted.

Return the generated image plus one brief creative rationale. Include the final prompt only when the user asks.

## Decision Priority 决策优先级

Resolve conflicts in this order:

1. Keep the emitted hue owning every actual light source in the frame.
2. Keep the air dirty: haze film, glowing sky, lifted blacks, contrast dying with distance. Clean air fails the style no matter what else is right.
3. Keep the complementary counter-field ambient — no visible source, no beam, darker than the emitters — but landed on named physical surfaces, not floating in sky and haze alone.
4. Make the two families visibly mix somewhere — the wet ground and the sky gradient.
5. Preserve the truthful off-hue points at their real color; do not repaint them.
6. Preserve the darkness budget; do not brighten the frame to reveal detail.
7. Keep the weather medium visibly present.
8. Keep any human at silhouette scale.
9. Preserve the source scene's recognizable geometry and spatial layout.
10. Keep light sources few and concentrated.
11. Place the neon text on a physical carrier without letting it lead the eye.

Remove light before adding it. Darken before you saturate. When distance detail and dirty air conflict, the air wins.

## Consent and Privacy 授权与隐私

- Treat a supplied photo plus a restyle request as consent to generate; do not ask again.
- Send only the final prompt and the required reference image to the generation service.
- Do not browse, search, save, upload elsewhere, or share the user's source material.
- Do not save source or generated images into project files unless asked.

## Read the Photograph First 读图

Build an internal **Scene Card** before any decision:

- **Scene scale:** intimate, street, or city. Decide this first; it sets the emitter budget, the shadow share, and whether Layer 4 applies at all.
- **Building presence:** how much built facade is visible and how far away, which determines the window-light field.
- **Light inventory:** every existing light source, its position, color temperature, and apparent intensity.
- **Native dominant hue:** the hue family that already governs the source, if any.
- **Darkness map:** which regions are already dark and can stay dark.
- **Reflective candidates:** wet ground, puddle, glass, polished floor, water, car body, window.
- **Human presence:** how many people, their scale, whether any face is legible.
- **Spatial invariants:** horizon, street direction, building edge, perspective lines that must survive.
- **Weather evidence:** any existing rain, snow, mist, or wet residue.
- **Existing air quality:** how clear the source air already is, how much sky is visible, and whether the source already shows haze, skyglow, or lifted blacks.
- **Text carrier candidates:** existing signage, light box, window, or wall plane that could hold the lettering.
- **Subject:** the single element the composition is actually about.

If the source is a daylight or bright-interior photograph, say so and stop. This skill covers night and low-light input only.

## Prompt Compiler 编译字段

Resolve these fields in order. Compile only what becomes pixels.

1. **Canvas and scale:** 9:16 vertical unless the user requests 3:4 or 4:5, plus the scene scale — intimate, street, or city.
2. **Hue architecture:** the complementary pair, the counter-field anchor if used with the architectural line it follows, which half is emitted and which is the ambient counter-field, the counter-field's extent, **the named physical surfaces carrying at least half of it with a share for each**, the one or two truthful off-hue points each differing from both halves, and at least one named blend zone.
3. **Darkness allocation:** which regions go to shadow and how deep, per the scale row.
4. **Emitter budget:** which anchor lights survive, which are extinguished, which are added.
5. **Window-light field:** at street and city scale, which facades carry lit windows, their density, and the near-warm to far-cool gradient.
6. **Turbidity and skyglow:** haze level, the sky gradient from cool zenith to contaminated horizon, the lifted black point, distance decay, and halo scaling by distance.
7. **Weather medium:** type, density, and how it interacts with the light.
8. **Human treatment:** scale reduction, silhouette conversion, or removal.
9. **Reflection:** surface, extent, and how faithfully it mirrors.
10. **Neon text:** carrier, lettering form, exact wording, hue, size, placement, and its reflection.
11. **Micro-text texture:** whether present, block count, placement in the dark field, value, and that it neither emits nor reads.
12. **Title layer:** mode, region position and size share; under `render` also the exact English wording, line count, cap height, structural letterform description, solid unlit fill, colour, and any chromatic offset.
13. **Scene fidelity:** what geometry must remain recognizable.
14. **Mood and hard avoids.**

## Light Layering Engine 光源分层引擎

Light is built in five layers. Layers 1, 2, 3, and 5 are always mandatory. Layer 4 applies at street and city scale only.

### Layer 1 — Emitted hue 主发光色

**One hue owns every actual light source and governs the lit areas.** Choose the pair from the Variation Engine; this is its emitted half.

- Specify it in the prompt with a concrete name such as `sodium amber`, `signal red`, `warm white`, or `magenta-pink`.
- Do not weaken it with `pale`, `muted`, `desaturated`, or `pastel` wording. It is restrained by **area and darkness**, not by desaturation.
- Every sign, tube, lamp, window, and screen in the frame belongs to this hue, except the truthful off-hue points in Layer 3.
- Neutral blacks, grays, and near-neutral shadow are not counted as hues.

### Layer 2 — Complementary counter-field 补色对抗层

The governing hue is answered by its **complementary opposite**, carried by the environment. This layer is required.

**The governing rule of this whole engine:** the governing hue is the **emitted light** (sign, tube, lamp, window, screen). The complementary hue is the **ambient field** (sky, fog, distant air, unlit far background). Warm emitters inside cool air is the default reading; the reverse is permitted but is not the default.

Fixed complementary pairs. Choose one:

| Emitted (governing) | Ambient (counter-field) |
|---|---|
| sodium amber / warm yellow | deep teal-green |
| signal red | cold cyan-blue |
| warm white | petrol blue |
| magenta-pink | cool green |

Rules:

- The counter-field occupies roughly **25%-35% of the frame**. It is a field, not a point.
- The counter-field is **ambient, not emissive**. It has no visible source, casts no beam, and never becomes a second sign or lamp. If it starts to read as its own light fixture, it has failed.
- The governing hue still owns the **light sources**: every actual emitter in the frame belongs to it or to Layer 3.
- Keep the counter-field darker and lower in contrast than the emitted hue. Opposition comes from **hue distance, not equal brightness**.
- Do not add a third hue family. Neutral blacks and grays remain uncounted.

**Carrier requirement — the counter-field needs somewhere to land.**

Ambient does not mean airborne. A hue that exists only in sky and fog has nothing solid holding it, and it will be swallowed by haze and by the governing hue until the frame collapses to a single family. This is the most common way this layer fails.

- **Split the counter-field between two kinds of carrier, and give both a floor.** Physical surfaces take **50%-70%** of it; sky and fog take **30%-50%**. Neither share may fall to zero. This is a distribution, not a ceiling — pushing everything onto surfaces empties the sky and is as wrong as leaving it all airborne.
- **Physical carriers**, named explicitly: wet ground outside the lit pools, unlit facade, distant blocks, foliage mass, far window panes, water, parked metal.
- **At least one carrier must sit low in the frame** — far wet paving, an unlit kerb, the underside of foliage, a railing, a low wall. Without one, the counter-field gets trapped up on the towers and the wet ground below stays single-hued, which kills the blend zone in Layer 5.
- Name the carrier surfaces individually in the prompt, with an approximate share for each. "Cool green in the sky and haze" is not enough; "cool green across the unlit right facade, the far blocks, the foliage mass, and the wet paving outside the lamp pools" is.
- In the sky the counter-field is not flat: it holds the upper sky and gives way to the emitted hue near the horizon, per the skyglow gradient in the Air Engine. That vertical transition is one blend zone, but it must not be the only one.

**Counter-field anchor — the one permitted emissive exception.**

A thin linear strip of the counter-field hue, run along a wall base, kerb, eaves line, handrail, or awning edge. It exists for exactly one job: **to get the cool colour down to the ground**, where surfaces alone cannot carry it and the blend zone would otherwise die.

This is the only place the counter-field is allowed to emit. State it in the prompt as a deliberate exception, not as a second light family.

- **One or two strips. Never more.**
- **Linear and thin.** A run of tube or LED tape, not a panel, not a glowing wall, not a building outline.
- **Low in the frame.** It sits in the lower half. A strip high on a tower defeats the purpose.
- **Under 3% of the frame** for the strips themselves.
- **The reflection is the point.** Its smear across wet ground is what actually delivers the colour, and that reflected area counts toward the physical-surface share above.
- **It does not consume the anchor-emitter budget.** It is not one of the one-to-eight concentrated sources.
- It stays dimmer than every Layer 1 emitter. It is a line of colour, not a highlight.
- The rest of the counter-field remains strictly non-emissive. This exception covers the strip and nothing else.

**Required** whenever the counter-field has no other route into the lower frame — in practice whenever `reflective surface: none`, or when no unlit low surface in the scene can plausibly carry the hue. Otherwise optional, and worth using when the ground reads single-hued.

**Chroma floor — area is not enough.**

- The counter-field must remain **identifiable as a specific hue at thumbnail scale**. If it desaturates into neutral grey it has failed, even at a correct 30% coverage.
- Meeting the area number while losing the colour is the failure mode this rule exists to catch. Area and chroma are separate requirements; satisfy both.
- Nothing in the Air Engine may reduce the counter-field's chroma. Haze lowers contrast and lifts blacks; it does not drain colour.

### Layer 3 — Truthful off-hue points 真实异色点

**One to two small lights keep their own physically truthful color temperature**, independent of both layers above. Choose only from things that really are that color: traffic signal red/amber/green, sodium street lamp, car head or tail light, warm shopfront window, cold service light.

- Total area stays **under 5% of the frame**. Points and small patches only.
- Each must be a real object visible in or plausible for the source scene. Never an invented floating glow.
- Each must be visibly different from the governing hue. If the governing hue is signal red, choose green or warm white, not another red.
- State each one explicitly in the prompt: the object, its color, roughly where it sits.

### Layer 4 — Structural window light 建筑结构光

**Only for street scale and city scale. Omit entirely at intimate scale.**

Lit windows are **not light sources**. They are the texture of the architecture. Treating them as emitters is the single fastest way to turn a city frame into mush.

- Render them as a **dense field of small clean rectangles**: crisp edges, no halo, no bloom, no visible beam, no light cast onto anything nearby.
- Keep them in the **midtones, not the highlights**. They must stay dimmer than any Layer 1 emitter. They give the darkness structure; they do not brighten the frame.
- They may cover **10%-40% of a building facade** while contributing almost nothing to the brightest-region budget.
- **Depth gradient (required):** near windows read warm and individually distinct; distant windows are progressively tinted toward the counter-field hue, smaller, softer, and merging into rows. This is atmospheric perspective, and it extends the complementary opposition into the architecture.
- Vary the pattern. Irregular occupancy — dark floors, half-lit rows, scattered gaps — reads as a real building. A fully uniform grid reads as a render.
- They do not consume the Layer 1 emitter budget and are never counted among the one-to-three concentrated sources.

At city scale this layer is what supplies the sense of mass. Without it a wide night frame reads as an empty stage with three lamps on it.

### Layer 5 — Blend zones 融合区

Where the emitted hue meets the counter-field they must visibly mix. This is where the complementary opposition stops looking like two flat color blocks and starts looking like light.

- **On the reflective surface (primary):** the wet ground carries both families at once. The emitted hue pools where the light falls; the counter-field tints the wet areas beyond its reach; between them runs a transitional band that is neither. **This is the most important blend zone; use it whenever a reflective surface exists.**
- **In the medium:** fog, rain, or snow near an emitter takes that emitter's color for a short radius, then returns to the counter-field further out.
- **At the halo edge:** each light's bloom fades through a transitional tint before reaching darkness.

Name at least one blend zone explicitly in the prompt, and prefer the reflective surface. A frame where the two hues meet at a hard edge, or occupy separate halves without overlap, has failed this layer.

## Air Engine 空气引擎

Air is two separate things and both are mandatory. **Turbidity** is a film across the whole frame. **Medium** is visible particles in the foreground. A frame with medium but no turbidity looks like clean mountain air after rain, not a city.

### Atmospheric turbidity 大气浑浊度

This is a dense, lived-in, polluted city at night. The air carries suspended particulate, and every rule below follows from that.

- **No black sky.** The sky is lit from below by the city itself. Build a vertical gradient: darkest and coolest at the zenith, progressively brighter and warmer toward the horizon and toward any dense cluster of light. The sky is never pure black and never a clean gradient to nothing.
- **The skyglow gradient carries the complementary opposition.** The upper sky holds the counter-field hue; the lower sky is contaminated by the emitted hue bleeding upward from the streets. This is where the two families meet at scale.
- **Lifted black point.** The darkest region in the frame retains roughly 8%-15% luminance and a visible hue cast. No crushed pure black anywhere, at any size. Shadow is dim, not empty.
- **Distance decay.** Contrast falls off with distance. Near objects are crisp; midground softens; far buildings lose edge definition and dissolve toward the sky value. Depth is built by haze, not by darkness.
- **No stars, no clear moon, no clean night sky.** Visibility overhead is closed off.
- Keep the turbidity a **film, not smoke**. It reduces contrast and lifts blacks across the whole frame; it does not become visible clouds, drifting plumes, or a fog bank.

### Halo scaling 光晕随距离放大

Turbid air makes light bloom. Bloom size is a function of distance, not of brightness.

| Distance | Halo behavior |
|---|---|
| foreground emitters and the neon text | tight bloom hugging the source, edges still legible |
| midground | halo roughly two to three times the source, soft edge |
| distant lights and window fields | halos merge into a low diffuse glow with no individual source readable |

This gradient is what sells the depth. Uniform halo size at every distance reads as a clean-air render.

### Weather medium 天气介质

The weather medium is mandatory, not decorative. It is what makes the light visible.

- Choose one medium from the Variation Engine.
- The medium must be **legible as individual particles or as visible volume**: distinct snowflakes, individual rain streaks, suspended petals, or a readable fog gradient around each light source.
- Light passing through the medium must bloom or scatter. State this explicitly in the prompt.
- For `雨后无雨`, there are no falling particles; the medium becomes surface water and a faint haze in the light cones.
- Bind the medium to whichever light is reaching it. Snow under the governing amber reads amber; the same snow drifting past a green signal picks up green for that short radius. The medium is what makes the blend zones visible.

Removing the medium must visibly empty the frame. If it would not, the medium is decorative and the prompt must be tightened.

## Darkness and Light Budget 暗部与光源预算

**Both budgets scale with the scene. Set the scale first, then read the row.**

| Scene scale | What it covers | Concentrated emitters | Shadow share |
|---|---|---|---|
| **intimate 近景** | one room, one corridor, one object, one shopfront | 1–3 | 60%–75% |
| **street 街道** | one street, one intersection, one building facade | 3–8 | 55%–70% |
| **city 城市** | overhead view, skyline, multiple blocks | 3–8 anchors | 45%–60% |

- The brightest single region occupies no more than 15% at any scale.
- The neon text counts as one concentrated emitter.
- At street and city scale, the emitters above are the **anchors** that carry the eye. Layer 4 window light fills the rest and is counted separately.
- At city scale, do not raise the anchor count past 8. Density comes from Layer 4, not from more lamps. Eight competing halos is a mess; eight anchors over a field of quiet windows is a city.
- Extinguish source lights that scatter the eye. Preserving photographic truth does not require preserving every lamp.
- **Shadow share is not black share.** The shadow percentages above describe how much of the frame is dim. Per the Air Engine, none of it reaches pure black: the darkest region holds roughly 8%-15% luminance with a visible hue cast. A frame that hits the shadow number by crushing to black has failed.
- No cinematic key-light modeling, no volumetric god rays, no dramatic rim lighting.

## Human Scale 人物尺度

- Any human occupies **no more than 10% of frame height** and reads as a silhouette.
- No legible face, clothing detail, or gesture.
- The viewing order must be: light and weather first, subject second, human third.
- If the source contains a large or central figure, reduce it by recomposition, distance, or removal. Do not simply darken a large figure and call it a silhouette.

## Reflection System 反射系统

- When a reflective surface exists or can plausibly exist, it occupies **35%-50% of the lower frame**.
- The reflection is **broken, not mirrored**: ripple displacement, wet-asphalt diffusion, partial coverage, or interruption by dry patches.
- Never build a perfectly symmetrical vertical mirror of the upper frame.
- The reflection carries both hue families downward and is where their blend zone lives. It is the main reason the lower frame is not empty.
- For the `无反射` option, the lower frame is carried by fog or falling snow instead, and darkness extends further.

## Neon Text System 霓虹文字

One small lettering element. It belongs to the scene, not to the layout.

- **Carrier is mandatory.** Choose from the Variation Engine: side-mounted sign, light box, window interior, wall projection, or reflection-only. Floating overlay text is a failure **for this layer**. The separate Micro-Text Texture layer below is the only text permitted to float, and it earns that by being neither lit nor legible.
- **Hue:** the governing emitted hue. The text is an emitter, so it never takes the counter-field color and never carries a gradient of its own.
- **Budget:** the text counts as one of the one-to-three light sources.
- **Form — keep it sharp, not soft.** Heavy condensed uppercase sans-serif, tight letter-spacing, squared terminals, hard-edged strokes. The glow is a **tight high-intensity bloom hugging the stroke**, not a wide soft halo. Optionally cut one word into a solid filled block with the letters knocked out in the dark, set against the rest in outline tube form; the contrast between filled and hollow is what makes it read as deliberate.
- **Forbidden treatments:** soft diffuse halos, rounded or humanist letterforms, script or handwriting, glitch displacement, scanline breaks, chromatic aberration, katakana, gradients, drop shadows, outlines in a second color.
- **Size:** no more than 8% of frame height. Sharpness carries it, not scale.
- **Content:** one to three English words, or two to six Chinese characters. Short. It names a feeling or a place fragment; it does not describe the picture.
- **Reflection:** when a reflective surface is present, the lettering appears in it.
- **Hierarchy:** the text is never the first thing seen. If it leads the eye, reduce its size or brightness.

If the user supplies exact wording, reproduce it verbatim. Otherwise author one short line from the scene.

## Micro-Text Texture 小字纹理

An optional overlay layer of dense, tiny, **deliberately illegible** type sitting in the dark field. It is surface texture, not signage.

**The two text layers are separated by one test: is it lit, and can it be read?**

| | Neon signage | Micro-text texture |
|---|---|---|
| lives | in the scene | on the surface |
| carrier | mandatory physical object | none, it floats |
| emits light | yes | **never** |
| legible | yes | **never** |

Rules:

- **Never emits.** No glow, no halo, no bloom, no bleed into the surrounding dark. The moment it glows it has become signage and needs a carrier.
- **Never legible.** Letterforms resolve as marks, not words. At full size a viewer sees structure and rhythm; nothing can actually be read. Do not attempt correct spelling in any language.
- **Placement:** only in the dark field — sky, unlit wall, empty foreground. Never across an emitter, a face, the subject, or the reflective surface.
- **Form:** one block of horizontal monospaced Latin characters and digits laid out like a parameter table, optionally paired with one column of vertical CJK characters. Two blocks maximum.
- **Value:** slightly above the lifted black point, well below every emitter. It should be easy to miss on first look and obvious on second.
- **Colour:** the counter-field hue at very low saturation, or neutral grey. It never takes the emitted hue, because that would read as light.
- **Coverage:** each block occupies 3%-8% of the frame. Together they never exceed 15%.
- **Edges:** slight softness from the atmospheric haze is correct. Crisp vector-sharp type is wrong; it would read as a screenshot overlay.

**Micro-text removal test:** switching this layer off must change only the texture of the dark field, never the composition, the light, or the eye path. If removing it leaves an obvious hole, it was doing structural work it is not entitled to do.

**Titles are out of scope.** Any large readable headline belongs in an editor, set in a real typeface, composited afterwards. This layer exists precisely because illegibility is acceptable here and unacceptable there.

## Title Layer 标题层

One region carries the headline. It runs in one of two modes.

- **`render`** — generate the title directly into the image. **Default.** English only.
- **`reserve`** — leave the region empty and hand it to an editor for real typesetting.

Both modes reserve the same region. They differ only in whether anything is written in it.

### The region 区域

- **Size:** 18%-28% of the frame.
- **Position:** upper band, lower band, or one side column. Choose from the Variation Engine.
- **Everything else stays out.** No micro-text, no emitter, no building edge, no reflection, no weather particle dense enough to read as detail. Haze, the skyglow gradient, and the lifted black point continue through it undisturbed — those are the field, not content.
- **Value:** dark enough that light type reads on top. Keep it inside the shadow budget and away from any halo.
- **Never mark the region itself.** No box, no frame, no lighter patch, no vignette announcing where it is.

### Mode `render` 直接生成

**English only. Never Chinese, Japanese, or Korean** — CJK glyphs come back malformed or invented no matter how they are described, and a wrong character is worse than no title.

- **Wording:** exactly what the user supplies. Otherwise author one short original line. **One to three words**, all uppercase. Fewer words is dramatically more reliable.
- **Lines:** one by default. Two only when the phrase splits naturally. Never three.
- **Height:** the cap height occupies 6%-12% of the frame.

**Letterform, described structurally rather than by name** — image models have no font registry, so state the anatomy:

> heavy condensed geometric sans; monolinear strokes of even weight with no thick-thin contrast; squared or chamfered terminals, never rounded; rectangular or angular counters rather than circular ones; tight letter-spacing; curves resolved into short straight segments; and one or two strokes interrupted by a small clean gap

That final trait — the interrupted stroke — is what reads as techwear rather than generic bold sans. State it explicitly; it is the single highest-value word in the description.

**The title is printed, not lit.**

- Solid fill. **No glow, no halo, no bloom, no neon tube treatment.**
- It casts no light, appears in no reflection, and does not interact with the haze.
- If it starts to glow, the model has confused it with the signage layer. Restate that it is ink on the surface.
- **Colour:** off-white, or the emitted hue at full value. Never a gradient, never an outline in a second colour.
- **Optional chromatic offset:** a thin cyan or magenta channel shift of one to three pixels on one edge only. Use sparingly; two edges reads as a broken render rather than a designed effect.

### Mode `reserve` 留空

Leave the region completely empty, including any placeholder lettering. The generation is a base plate; the headline is set later in a real typeface where spelling, spacing, and alignment are exact and editable.

**When to prefer `reserve` over `render`:** the wording is longer than three words, contains any CJK, must match an existing brand or typeface, or will need editing after the fact. A generated title is baked into pixels — changing one word means regenerating the whole frame, and the rest of the image changes with it.

**When the user wants no title at all**, drop this section entirely and let the composition use the whole frame.

## Variation Engine 变化引擎

Choose one option per axis before compiling. If recent outputs repeat a combination, change at least two axes.

**Scene scale is not on this table.** It is read from the source photograph, never chosen at random, and it gates the emitter budget, the shadow share, and the window-density axis.

| Axis | Options |
|---|---|
| complementary pair | amber ↔ teal-green / signal red ↔ cyan-blue / warm white ↔ petrol blue / magenta-pink ↔ cool green |
| counter-field anchor | none / one low strip / two low strips |
| off-hue point | traffic signal green / traffic signal red / sodium street lamp / car taillight / warm shopfront window / cold service light |
| blend zone | reflection overlap / medium halo / bloom edge transition |
| window density | sparse scattered / half-lit rows / dense with dark gaps / not applicable at intimate scale |
| turbidity | light haze / settled smog / heavy particulate |
| skyglow strength | faint band at horizon / broad dome over the lit area / whole sky contaminated |
| lettering form | all outline tube / one word filled block + rest outline / all filled block knocked out |
| atmospheric medium | falling snow / fine rain streaks / after-rain no fall / falling petals / night fog |
| reflective surface | mirror puddle / diffuse wet asphalt / glass layer with droplets / none |
| human | none / distant silhouette / mid-distance back view / shadow only |
| viewpoint | street eye-level / high overhead / ground-level macro / interior looking out |
| subject | street depth / single object / building facade / vehicle / tree |
| text carrier | side-mounted sign / light box / window interior / wall projection / reflection only |
| micro-text | none / one Latin parameter block / Latin block plus one CJK column |
| title mode | render / reserve / none |
| title position | upper band / lower band / left column / right column |
| chromatic offset | none / thin cyan shift / thin magenta shift |

**Compatibility rules**

- The off-hue point must be visibly different from both halves of the complementary pair. `signal red ↔ cyan-blue` cannot take `traffic signal red` or `car taillight`; `amber ↔ teal-green` cannot take `sodium street lamp` or `traffic signal green`.
- `window density` must be `not applicable` at intimate scale, and must be one of the other three at street or city scale.
- `skyglow strength` must be `faint band at horizon` at intimate scale when little sky is visible; at city scale prefer `broad dome` or `whole sky contaminated`.
- `heavy particulate` cannot pair with `after-rain no fall`; rain has just scrubbed the air. Use `light haze` or `settled smog` instead.
- `blend zone: reflection overlap` requires a reflective surface other than `none`, and is the preferred choice whenever one exists.
- `all filled block knocked out` requires the text to sit on a light box or solid sign, not a wall projection or reflection-only carrier.
- `ground-level macro` requires `single object` and `human: none`.
- `reflective surface: none` requires `night fog` or `falling snow`, or the lower frame reads empty. It **also** requires naming a non-sky physical carrier for the counter-field — a large unlit facade, a foliage mass, or a block of distant buildings. Without a reflective surface the counter-field loses its biggest landing area, and sky plus fog alone will not hold it.
- `counter-field anchor` cannot be `none` when `reflective surface: none`, or when no unlit low surface in the scene can plausibly carry the counter-field. In those configurations the strip is the only route the cool hue has to the ground.
- `counter-field anchor` runs along an existing architectural line in the source — wall base, kerb, eaves, handrail, awning edge. Never invent a free-floating strip.
- `turbidity: heavy particulate` cannot pair with a shadow share in the top fifth of its scale row, and never reduces the counter-field's chroma. Heavy haze plus a maxed shadow budget drains the frame to grey.
- `shadow only` cannot pair with `ground-level macro`.
- `text carrier: reflection only` cannot pair with `reflective surface: none`.
- `micro-text` other than `none` requires a dark field large enough to hold it without touching the subject or any emitter.
- The title region and `micro-text` must not occupy the same area; if the dark field only fits one, the title wins.
- `title mode: render` requires English wording of three words or fewer; anything longer or any CJK forces `reserve`.
- `chromatic offset` applies only under `title mode: render`.

## Prompt Shape 提示词结构

Write the final prompt as five compact paragraphs:

1. **Canvas, scale, and light architecture:** 9:16 vertical, the scene scale, the complementary pair with the emitted hue named exactly, where the ambient counter-field sits including the named physical surfaces carrying at least half of it, the darkness share, the count and position of the anchor emitters, the window-light field with its density and near-warm to far-cool gradient, the one or two truthful off-hue points named by object and color, and what was extinguished.
2. **Air:** turbidity level, the sky gradient from cool zenith to hue-contaminated horizon, the lifted black point with no pure black anywhere, contrast falling off with distance, and halos growing from tight in the foreground to merged and diffuse in the distance.
3. **Scene fidelity:** the source subject, spatial invariants, viewpoint, and what remains recognizable.
4. **Medium, human, reflection, text, and blend:** medium type and density with its scattering behavior; human scale and silhouette treatment; reflective surface, extent, and its broken quality; text carrier, exact wording, hue, lettering form, size, and its reflection; the micro-text texture blocks with their placement, value, and the statement that they neither glow nor read; the title layer with its region, mode, and under `render` the exact wording, cap height, full structural letterform description, solid unlit ink, and any chromatic offset; at least one blend zone described concretely.
5. **Mood and hard avoids.**

Use decisive language. State what must go dark as clearly as what must be lit, and say explicitly that the air is dirty.

## Generation Workflow 执行流程

1. Inspect the supplied photo. Build the Scene Card.
2. Confirm the source is night or low-light. Stop if it is not.
3. Fix the scene scale — intimate, street, or city — and read the emitter budget and shadow share from the scale table.
4. Select one complete variation recipe; check the compatibility rules.
5. Set the complementary pair. Assign the emitted half to every real light source and the ambient half to sky, fog, and unlit distance.
6. Name the one or two truthful off-hue points as real objects, each visibly different from both halves.
7. At street or city scale, lay out the window-light field: which facades, what density, and the near-warm to far-cool gradient. Skip at intimate scale.
8. Choose the blend zone and describe concretely how the two families mix there. Prefer the wet ground.
9. Set the turbidity level, the skyglow gradient, the lifted black point, and the halo scaling by distance.
10. Set the darkness allocation and the anchor emitter budget, including the text as one anchor.
11. Decide the human treatment and the reflection extent.
12. Resolve the text carrier, lettering form, wording, and placement.
13. Decide the micro-text texture: present or not, how many blocks, and where in the dark field they sit.
14. Place the title region, pick the mode, and confirm nothing else occupies the area. Under `render`, fix the exact English wording and write out the letterform anatomy.
15. Compile the five-paragraph prompt.
16. Generate with the supplied photo as reference.
17. Inspect at full and thumbnail scale against the Quality Gate.
18. Regenerate at most once with a targeted correction.
19. Return the image and one brief rationale.

## Targeted Correction 定向修正

Regenerate at most once, correcting only the observed failure:

- **Flat single-color wash:** the counter-field was absorbed into the emitted hue. Name the complementary color and the exact regions it must occupy: sky, fog, unlit distance.
- **Counter-field turned emissive:** it grew visible fixtures or beams. Restate it as ambient air and unlit surface with no source.
- **Counter-field airborne only:** it exists in sky and haze but touches no surface. Name specific physical carriers — unlit facade, distant blocks, foliage, wet paving outside the lit pools — with a share for each.
- **Anchor became a light wall:** the strip widened into a panel, a glowing facade, or a full building outline. Restate it as a single thin line following one architectural edge.
- **Anchor too high:** move it to the lower half of the frame; a strip up on a tower delivers nothing to the ground.
- **Anchor outshining the emitters:** dim it below every Layer 1 source. It is a line of colour, not a highlight.
- **Anchor floating free:** bind it to a named architectural line present in the source.
- **Counter-field stranded high:** it landed on windows and towers but nothing low, so the ground below stays single-hued. Name a low carrier — far wet paving, unlit kerb, foliage underside, railing — and let it reach the reflective surface.
- **Sky emptied of the counter-field:** everything got pushed onto surfaces. Restate the split: surfaces 50-70%, sky and fog 30-50%, neither at zero.
- **Counter-field desaturated to grey:** it holds its area but lost its hue. Restate the chroma floor: identifiable as a specific colour at thumbnail scale, and haze must not drain it.
- **Off-hue point collides with the counter-field:** the truthful off-hue light was given a colour close to the ambient half. Replace it with one visibly different from **both** halves of the pair.
- **Counter-field overpowering:** reduce its brightness and contrast, not its hue. Opposition comes from hue distance, not equal luminance.
- **Two flat color blocks:** the hues met at a hard edge or split the frame in half. Name the blend zone and describe the transition on the wet ground concretely.
- **Off-hue point missing:** name the specific object that should carry it and where it sits.
- **Off-hue point too large:** shrink it toward a point and reduce its halo; it is a counterpoint, not a third field.
- **Title glowing:** restate it as solid printed ink on the surface, no halo, no bloom, no reflection, no interaction with the haze.
- **Title misspelled or garbled:** shorten to fewer words and restate the exact string; if it still fails, switch to `reserve`.
- **Letterform generic:** restate the anatomy, leading with the interrupted stroke and the rectangular counters.
- **Title too soft or too wide:** restate heavy, condensed, monolinear, squared terminals, tight spacing.
- **CJK appeared:** remove it; this layer is English only.
- **Chromatic offset on every edge:** restrict it to a single edge.
- **Reserve got filled:** name the region again and list what must leave it — micro-text, emitters, building edges, reflections.
- **Reserve got marked:** remove the box, frame, patch, or placeholder lettering; the region must read as ordinary empty night.
- **Reserve too bright for type:** deepen it into the shadow budget and pull any halo away from its edge.
- **Micro-text glowing:** restate it as unlit surface marks with no halo, bloom, or bleed.
- **Micro-text legible:** restate that letterforms are marks, not words, and that no spelling should be attempted.
- **Micro-text over the subject:** move both blocks fully into the dark field.
- **Micro-text too crisp:** soften the edges into the haze so it reads as part of the frame, not an overlay.
- **Lettering too soft:** heavier condensed weight, tighter spacing, squared terminals, and a tight bloom hugging the stroke instead of a wide halo.
- **Concept-art drift:** the frame became painted sci-fi rather than a photograph. Restore real materials, real signage, plausible architecture, and photographic depth; remove pipes, cables, machinery, and invented structures.
- **Air too clean:** the frame reads as clear mountain air. Restate the turbidity: haze film across the whole frame, contrast falling with distance, halos growing toward the background.
- **Black sky:** the sky went to pure black or a clean void. Restate the skyglow gradient — cool at the zenith, contaminated by the emitted hue toward the horizon, never black.
- **Crushed blacks:** shadow reached pure black. Restate the lifted black point at roughly 8%-15% luminance with a visible hue cast.
- **Turbidity became smoke:** haze turned into visible clouds, plumes, or a fog bank. Restate it as a thin film that lowers contrast, not a weather event.
- **Uniform halos:** every light blooms the same regardless of distance. Restate the three-tier halo scaling.
- **Empty stage at scale:** a wide frame with only a few lamps and dead black buildings. Add the Layer 4 window field across the visible facades; do not add more anchor emitters.
- **Window mush:** every window grew a halo and the facades blurred into glow. Restate windows as crisp small rectangles in the midtones with no bloom and no cast light.
- **Window grid too regular:** break the pattern with dark floors, half-lit rows, and scattered gaps.
- **Flat window depth:** all windows read at one temperature. Restate the gradient — near warm and distinct, far tinted toward the counter-field and merging.
- **Frame too bright:** deepen shadow share and remove one light source rather than lowering exposure globally.
- **Medium invisible:** increase particle size or density and force visible scattering around each light.
- **Human too prominent:** push the figure further back, reduce its share, or remove it.
- **Mirror reflection:** add ripple displacement and dry interruptions.
- **Text leads the eye:** reduce size and halo, or move it to a more distant carrier.
- **Floating text:** bind it to a named physical carrier.
- **Scene lost:** restore the spatial invariant from the Scene Card.
- **Neon sprawl:** extinguish signage and return to one to three sources.

## Hard Avoids 负面约束

Avoid dense neon signage filling the frame, cyan-and-magenta twin-hue clash, stacked signboards forming a wall of text, ultra-wide low-angle street perspective, a human whose clothing or gesture is legible, perfectly symmetrical mirrored reflection, a large central silhouette, skyline panorama backdrops, identifiable landmark composition, clear atmosphere-free night sky, portrait-photography logic where a person is the subject, glowing props, LED masks, handheld light sources, posed stances, wide-aperture background blur, cybernetic limbs, mechanical implants, flying vehicles, holographic projections, katakana neon as decoration, high-saturation violet-cyan gradients, cinematic key lighting, volumetric god rays, hard rim light, 3D render feel, over-sharpening, AI smoothing, commercial poster layout, large display headlines, logos, watermarks, floating overlay typography, glitch or scanline text effects, soft diffuse lettering halos, rounded or script letterforms, a flat wash in which every light shares one identical hue, traffic signals or car lights repainted into the governing hue, invented floating colored glows with no physical source, a counter-field that grows its own visible fixtures or beams, a counter-field confined to sky and fog with no surface carrying it, a counter-field pushed entirely onto surfaces leaving the sky empty of it, a counter-field stranded on high windows while the ground stays single-hued, counter-field strips widened into glowing panels or lit walls, strips outlining whole buildings, more than two strips, strips floating free of any architectural edge, strips placed high in the frame, strips brighter than the emitters, the counter-field emitting anywhere other than the permitted strip, a counter-field desaturated into neutral grey while still covering its area, haze that drains colour instead of lowering contrast, an off-hue point coloured close to the ambient half of the pair, the two hues meeting at a hard edge or splitting the frame into halves, off-hue points enlarged into fields, a third hue family, painted concept-art rendering, matte-painting sci-fi interiors, exposed pipework and cable tangles as decoration, invented megastructures, crowds of indistinct figures filling the midground, illegible garbled signage text, halos or bloom on individual windows, windows bright enough to rival the anchor emitters, windows casting visible light onto walls or ground, perfectly uniform fully-lit window grids, dead pure-black buildings in a wide night frame, raising the anchor-emitter count to fake density, clear transparent night air, pure black sky, visible stars or a clean moon, crushed pure-black shadow, uniform halo size at every distance, full contrast retained into the far distance, haze rendered as clouds, plumes, drifting smoke, or a fog bank, micro-text that glows or blooms, micro-text carrying readable words in any language, micro-text laid over the subject or a reflective surface, crisp vector-sharp overlay type, any large readable headline set into the image, boxes or frames marking the title region, placeholder lettering under `reserve`, a region lightened or vignetted to advertise itself, glowing or neon-tube titles, titles with outer glow or bloom, title reflections in wet ground, gradient or two-colour title fills, rounded or humanist title letterforms, script or handwritten titles, CJK characters in the title, titles longer than three words, three or more title lines, and chromatic offset applied to more than one edge.

## Output Format 输出格式

```markdown
![neil-monochrome-night v0.1](absolute-image-path-or-rendered-image)

**创作思路**

[One short Chinese paragraph: the chosen hue, what was extinguished, how the medium carries the light, and where the text sits.]
```

Keep the rationale to one to three sentences. Include the full prompt only when the user asks.

When running in an environment without image generation, return the compiled five-paragraph prompt instead, plus the recipe line.

## Quality Gate 质量门

Before returning, verify:

- Are both halves of one complementary pair present, and only that pair?
- Does the emitted hue own every actual light source in the frame?
- Is the counter-field ambient — sky, fog, unlit distance — with no visible fixture or beam of its own?
- Does the counter-field occupy roughly 25%-35%, and stay darker and lower in contrast than the emitters?
- Is the counter-field split roughly 50-70% onto named physical surfaces and 30-50% into sky and fog, with neither at zero?
- Does at least one counter-field carrier sit low in the frame, so the colour reaches the ground?
- If a counter-field anchor is used: is it one or two thin lines under 3%, low in the frame, following a real architectural edge?
- If a counter-field anchor is used: does its reflection actually carry the cool hue onto the wet ground?
- Is the anchor dimmer than every Layer 1 emitter, and is the rest of the counter-field still non-emissive?
- At thumbnail scale, is the counter-field still identifiable as a specific hue rather than neutral grey?
- Is every truthful off-hue point visibly different from **both** halves of the complementary pair, not just the emitted one?
- Is there at least one place, preferably the wet ground, where the two families visibly mix instead of meeting at a hard edge?
- Do the hues avoid splitting the frame into two clean halves?
- Does the air read as a dense polluted city rather than clear night air?
- Is the sky free of pure black, with a gradient from cool zenith to hue-contaminated horizon?
- Does the darkest region hold visible luminance and a hue cast, with no crushed black anywhere?
- Does contrast fall off with distance so that far buildings dissolve toward the sky value?
- Do halos grow with distance — tight in front, merged and diffuse at the back?
- Did the turbidity stay a film rather than becoming visible clouds, plumes, or a fog bank?
- Was the scene scale fixed before anything else, and do the emitter count and shadow share match its row?
- At street or city scale, is there a window-light field giving the buildings mass rather than dead black shapes?
- Do the windows read as crisp small rectangles with no halo, no bloom, and no light cast on their surroundings?
- Do the windows stay in the midtones, dimmer than every anchor emitter?
- Is the window pattern irregular — dark floors, half-lit rows, gaps — rather than a uniform grid?
- Do near windows read warm and distinct while distant ones tint toward the counter-field and merge?
- Are there one or two truthful off-hue points, each a real object that would genuinely be that color, totalling under 5%?
- Would a viewer believe the traffic signals, street lamps, and car lights, or have they been repainted?
- Does the frame still read as a photograph rather than painted concept art?
- Is 55%-75% of the frame in shadow, with the brightest region under 15%?
- Are there only one to three concentrated light sources, counting the text?
- Is the weather medium legible as particles or visible volume?
- Does light visibly scatter or bloom through the medium?
- Would removing the medium visibly empty the frame?
- Is every human under 10% of frame height and unreadable as an individual?
- Is the viewing order light and weather first, subject second, human third?
- Does the reflection cover 35%-50% of the lower frame without being a symmetrical mirror?
- Does the text sit on a named physical carrier rather than floating?
- Under `render`: is the wording exactly right, English, uppercase, three words or fewer?
- Under `render`: is the title solid and completely unlit, with no glow, halo, or reflection?
- Under `render`: do the letterforms show monolinear strokes, squared terminals, angular counters, and at least one interrupted stroke?
- Under `render`: does the cap height sit in the 6%-12% band and read at thumbnail scale?
- Is the title region genuinely clear of micro-text, emitters, edges, and reflections?
- Is the reserve unmarked — no box, frame, lighter patch, or placeholder lettering?
- Is the reserve dark enough that light type composited on top would read?
- If micro-text is present: is it completely unlit, with no glow, halo, or bleed?
- If micro-text is present: is it genuinely unreadable, and confined to the dark field away from subject and emitters?
- Would switching the micro-text off change only texture, never composition or eye path?
- Does the text use the emitted hue only, with no gradient and no second-color outline?
- Is the lettering heavy, condensed, tightly spaced, with squared terminals and a bloom that hugs the stroke rather than a wide soft halo?
- Is the text under 8% of frame height and not the first thing seen?
- Does the text appear in the reflection when a reflective surface exists?
- Would the image still stand if the text were switched off?
- At thumbnail scale, can you still read the complementary pair and locate the emitters?
- Is the source scene's geometry still recognizable?
- Placed beside a dense twin-hue neon street photograph, does this read as a clearly different image?
