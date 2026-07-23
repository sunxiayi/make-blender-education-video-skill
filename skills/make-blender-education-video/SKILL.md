---
name: make-blender-education-video
description: Create high-detail, fact-checked, English cinematic educational animations in Blender for science, engineering, architecture, construction, manufacturing, machines, infrastructure, energy, medicine, biology, computing, and other complex systems. Use when the agent must research or use supplied references, search GitHub for reusable topic-specific Blender workflows and assets, design a visual explanation, match a user-provided video or style direction, build a realistic or stylized Blender scene, burn in readable subtitles, secure approval of one representative frame, and deliver a verified 4K explainer.
---

# Make Blender Education Video

Create an English cinematic explainer that teaches a correct mental model and meets an explicit visual-quality reference.

## Non-negotiable output

- Produce English narration, subtitles, labels, chapter cards, and teaching overlays. Preserve official names, formulas, symbols, and necessary technical terms.
- Produce a cinematic explainer only. Do not create a Blender UI tutorial, cursor recording, or hybrid tutorial.
- Burn English subtitles into the final picture using the required subtitle style below.
- Default to 16:9, 4K, and 30 fps unless the user requests different delivery specifications.
- Never speed up, slow down, time-stretch, or time-compress generated narration, including micro-adjustments made only to fit shot boundaries. Treat native-speed narration as timing authority: regenerate it at the intended original speed when needed, then rearrange, extend, or retime the picture edit and rebuild subtitle timings around the resulting waveform.

## Run the required intake first

Before researching, planning, opening Blender, or creating an artifact, ask the user to confirm all of the following in one concise intake message. Prefill details already supplied, but always request explicit confirmation.

1. **Duration:** How long should the finished video be?
2. **Audience:** Who are the target viewers, and what can they already be expected to know?
3. **Learning outcome:** What should viewers be able to explain after watching?
4. **Visual reference:** Ask the user to upload or link an example video for quality, detailing, camera, lighting, and pacing reference, or describe the desired style in concrete terms. Require one of these before continuing.
5. **Research approach:** Ask whether the agent should research the subject, the user will supply reference articles, URLs, or files, or both. Ask the user to attach or link every source they want used.

Also confirm any choice that changes factual content, such as jurisdiction, construction system, species, machine variant, historical period, or required level of abstraction. Wait for the user's answers before continuing.

## Read the supporting references

- Read [evidence-and-explanation.md](references/evidence-and-explanation.md) before research, outlining, labeling, or narration.
- Read [github-workflow-discovery.md](references/github-workflow-discovery.md) before searching for, downloading, importing, or executing a GitHub resource.
- Read [story-patterns.md](references/story-patterns.md) before storyboarding. Select one primary pattern and at most two supporting patterns.
- Read [visual-quality.md](references/visual-quality.md) before modeling, shading, lighting, camera work, or rendering.
- Read [production-workflow.md](references/production-workflow.md) before narration, editing, or delivery.

## Resolve tools and paths

Resolve this skill's installed directory as an absolute path before invoking bundled scripts. Do not assume the current working directory is the skill directory.

After the intake and before production, verify that Blender, Python 3.9 or newer, FFmpeg, and FFprobe are available. Confirm that FFmpeg provides the required H.264 or H.265 encoder and ASS/libass subtitle filter. If a dependency is missing, report it before creating scenes or renders. Confirm that the selected subtitle font is installed; if Arial is unavailable, use a metrically suitable sans-serif substitute and visually recheck wrapping and safe margins.

## Follow the workflow

### 1. Establish the evidence boundary

Use the research approach chosen by the user. When the agent researches, use authoritative primary sources for every factual detail. Treat user-provided sources as required inputs, but do not assume they are correct; cross-check them when the user permits outside research. If the user restricts research to supplied material, omit or clearly flag anything those materials cannot verify.

Create a claim ledger covering narration, on-screen text, geometry, materials, proportions, sequence, motion, causal relationships, numbers, and symbolic visual encodings. Each entry must include its source and one of these statuses:

- `verified`: directly supported by authoritative evidence;
- `inferred`: a necessary conclusion supported by evidence and explicitly qualified;
- `conceptual`: a teaching abstraction labeled as conceptual, schematic, compressed, or not to scale.

Fact-check the outline, storyboard, narration, labels, and final visuals against this ledger. Never guess, fill gaps with plausible details, or present decorative choices as facts. If a detail cannot be verified, remove it or disclose its uncertainty.

### 2. Search GitHub for reusable Blender resources

After the required intake, always search GitHub for existing workflows, application templates, add-ons, scripts, Geometry Nodes setups, `.blend` files, and appropriately licensed 3D assets related to the exact topic. Follow [github-workflow-discovery.md](references/github-workflow-discovery.md).

Create `brief/github_resource_review.json` from [github_resource_review.template.json](assets/github_resource_review.template.json). Record the search queries, repository URL, exact commit or release, intended use, Blender compatibility, license, upstream asset provenance, dependencies, security review, and accept/reject decision for every serious candidate.

Treat GitHub resources as production accelerators, not factual authorities. Verify all scientific, medical, engineering, and historical claims independently through the evidence workflow. Never execute repository code or import active-content files before inspecting them. Do not reuse a repository without a clear compatible license and required attribution terms.

For human anatomy projects, evaluate [Z-Anatomy/Models-of-human-anatomy](https://github.com/Z-Anatomy/Models-of-human-anatomy) as one candidate. Review the license and provenance of each specific model before use because the repository includes material derived from multiple upstream sources.

### 3. Design the explanation

Define the exact learning outcome, audience assumptions, duration, technical scope, and truth level of the visuals. Select an explanatory pattern from [story-patterns.md](references/story-patterns.md), then create a shot table with one teaching objective, one visual action, and one narration idea per shot. Prefer 6–12 second shots and a clear causal order.

### 4. Translate the visual reference into a style brief

Inspect the supplied example video or style description. Record the intended level of detail, realism, material treatment, lighting, palette, camera language, motion pace, depth of field, typography, label behavior, and overall density. Use it as a quality and style target without copying distinctive frames or protected creative elements literally.

### 5. Create a safe project

Work in a dedicated directory and preserve source files and unrelated `.blend` files. Initialize the project with:

```bash
python3 /ABS/PATH/TO/SKILL/scripts/init_blender_education_project.py /ABS/PATH/project-name
```

Keep the brief, sources, scene files, renders, audio, overlays, reviews, QA, and deliverables separate.

### 6. Build the visual system

Use Blender Python, Geometry Nodes, or instancing for repeated or dense structures. Preserve plausible scale relationships. Add geometry where silhouette, parallax, contact, deformation, or close-up readability requires it. Use textures, decals, and shaders for sub-pixel information. Build reusable label, highlight, cutaway, exploded-view, and flow systems before animating individual shots.

### 7. Render exactly one approval frame and stop

Apply [visual-quality.md](references/visual-quality.md). Render exactly one representative 4K frame containing the hardest material, finest readable detail, darkest region, brightest highlight, intended depth of field, one representative label, and one sample burned-in subtitle.

Show the frame to the user and ask: **"Would you like to modify the style, level of detail, composition, lighting, labels, or subtitle treatment before I create the full video?"** Wait for an explicit response.

If the user requests changes, revise the scene and render one replacement frame for the next approval round. Do not render a motion sample, frame sequence, chapter, or full video until the user explicitly approves the current frame. This is a hard production gate.

### 8. Animate the approved visual system

After explicit frame approval, animate the full cinematic explainer. Use one dominant visual action per sentence, reveal structure in causal order, and preserve orientation between wide views and close-ups. Use transparency, isolation, section cuts, exploded views, color highlights, particles, arrows, or field lines only when each has a defined meaning.

Distinguish literal motion from teaching motion. Label impossible camera travel, compressed time, symbolic color, and conceptual flow wherever viewers could mistake them for reality.

### 9. Write English narration and burned-in subtitles

Explain each object, stage, or mechanism through four questions: what it is, what changes or moves, what causes the change, and why it matters to the whole system.

Maintain separate `display` and `tts` strings in English. Create a pronunciation map for acronyms, units, formulas, and product names. Target approximately -16 LUFS integrated, no true peak above -1.5 dBTP, 48 kHz audio, and exact timeline duration.

Generate narration at the intended native TTS speed and lock its waveform before final picture timing. Do not use `atempo`, `asetrate`, Rubber Band, phase-vocoder stretching, sample interpolation, NLE rate controls, or any other duration-changing process on narration. If the spoken material does not fit the requested duration, revise the script and regenerate it at native speed; otherwise let the finished duration change. To restore synchronization, rebuild shot boundaries, holds, transitions, overlays, and subtitle cues from the regenerated audio. Sample-rate conversion such as 24 kHz to 48 kHz is allowed only when it preserves the narration's duration and pitch.

Author captions as ASS using [subtitle.template.ass](assets/subtitle.template.ass) and burn them into every narrated scene. Match the supplied reference image:

- large white or very light gray sans-serif text;
- centered near the bottom of the frame;
- dark outline plus a subtle shadow for readability on any background;
- no opaque caption box;
- generous left and right safe margins;
- one line when readable and no more than two lines;
- natural sentence case, synchronized to the spoken phrase.

At 3840x2160, start with 92 px Arial, a 5 px dark outline, a 2 px shadow, 120 px horizontal margins, and a 90 px bottom margin. Adjust only when required for legibility while preserving the same visual treatment.

### 10. Assemble and verify

Copy [timeline_manifest.template.json](assets/timeline_manifest.template.json), list only approved source ranges, and preflight before encoding:

```bash
python3 /ABS/PATH/TO/SKILL/scripts/assemble_picture.py \
  --manifest /ABS/PATH/timeline_manifest.json --preflight-only
```

Lock timing, then burn the required ASS subtitles and teaching overlays:

```bash
python3 /ABS/PATH/TO/SKILL/scripts/compose_tutorial.py \
  --video /ABS/PATH/picture-master.mp4 \
  --narration /ABS/PATH/narration.wav \
  --captions /ABS/PATH/captions.ass \
  --overlay /ABS/PATH/teaching-overlay.ass \
  --output /ABS/PATH/final-4k.mp4 \
  --audio-language eng \
  --codec h264 --preset slow --crf 14 --fps 30
```

Run structural and full-decode QA:

```bash
python3 /ABS/PATH/TO/SKILL/scripts/verify_output.py /ABS/PATH/final-4k.mp4 \
  --expected-codec h264 --expected-fps 30 \
  --expected-duration EXPECTED_SECONDS \
  --report /ABS/PATH/final-4k.qa.json
```

Extract representative frames from every chapter and inspect them. Verify every visible factual detail against the claim ledger. Check subtitle readability, timing, safe margins, line wrapping, collisions, and consistency. Structural QA does not replace evidence review or visual review.

## Delivery requirements

Deliver the final MP4 with burned-in English subtitles, a safe `.blend` file, the ASS subtitle file, source and claim notes, the GitHub resource review with licenses and attributions, and QA JSON. Report the real resolution, frame rate, duration, codec, loudness, synchronization, use of scripts or TTS, third-party resources, and every conceptual or symbolic visualization.

Do not call the film complete while any unsupported claim, invented detail, misleading scale, unreadable or clipped subtitle, unexplained abstraction, black frame, color-tag error, audio drift, or decode failure remains.

## Bundled resources

- `scripts/init_blender_education_project.py`: create a non-destructive project and copy templates.
- `scripts/assemble_picture.py`: create a frame-exact BT.709 picture master.
- `scripts/compose_tutorial.py`: combine picture, narration, burned-in subtitles, and overlays.
- `scripts/verify_output.py`: verify 4K geometry, codec, tags, timing, audio, frames, and full decode.
- `assets/timeline_manifest.template.json`: starting point for edit decisions.
- `assets/narration_plan.template.json`: starting point for English narration and claim status.
- `assets/github_resource_review.template.json`: record GitHub candidates, compatibility, provenance, license, and safety decisions.
- `assets/subtitle.template.ass`: required burned-in subtitle treatment.
- `assets/teaching_overlay.template.ass`: starting point for English chapter cards and teaching labels.
