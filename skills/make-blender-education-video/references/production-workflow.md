# Production Workflow

## Project layout

Use `brief/`, `sources/`, `scene/`, `renders/`, `audio/`, `overlays/`, `review/`, `qa/`, and `deliverables/`. Keep raw sources immutable and save descriptive Blender milestones.

## Approval gates

1. Confirm duration, audience, learning outcome, visual reference or style description, and research approach.
2. Review topic-specific GitHub candidates, licenses, provenance, compatibility, and proposed use.
3. Approve the English learning outcome, scope, claim ledger, storyboard, and visual grammar.
4. Approve exactly one 4K style frame containing a representative subtitle.
5. Approve an English voice sample.
6. Approve a low-resolution frame-exact edit.
7. Pass final evidence, visual, subtitle, audio, metadata, sync, and decode QA.

Do not render a motion sample or any full-video frames before the user explicitly approves the single style frame. If the user requests style changes, render one replacement frame and ask again.

## Blender strategy

Search GitHub for topic-specific Blender workflows and assets before modeling. Record candidates in `brief/github_resource_review.json`; review licenses, provenance, compatibility, dependencies, and code safety before use. Use scripts, Geometry Nodes, or instancing for repeated or dense structures. Preserve real scale and coordinate conventions. Build reusable systems for exploded views, section cuts, labels, highlights, and flows. Produce a cinematic explainer rather than recording Blender UI operations.

## Narration

Copy `assets/narration_plan.template.json` after the required intake is complete. Keep cue boundaries on exact frames when practical. Maintain separate English display and TTS text plus a pronunciation dictionary.

Generate a 48 kHz WAV master. Measure the encoded final audio, not only the source. Target approximately −16 LUFS integrated and no true peak above −1.5 dBTP unless the destination requires a different standard.

Treat native-speed narration as the timing master. Never change narration duration to force it into pre-existing shot windows, even by a small amount. Prohibit tempo or rate filters, pitch-preserving time stretching, sample interpolation, and NLE speed controls on generated speech. When timing does not fit:

1. Revise the script if the requested total duration is strict, then regenerate the narration at the intended original TTS speed.
2. Lock the regenerated waveform without duration-changing processing.
3. Measure the real cue and section durations.
4. Rearrange, extend, hold, or visually retime the shots to those measurements.
5. Regenerate subtitle, overlay, and chapter-card timings from the same audio timeline.
6. Verify each source cue duration equals its placed duration and record that no post-generation time stretch was used.

Allow sample-rate conversion only when it preserves duration and pitch. Loudness normalization, EQ, compression, and limiting may be applied if they do not alter speech timing.

## Picture and overlays

Copy `assets/timeline_manifest.template.json`. Select only clean source ranges. Exclude errors, wrong values, stalls, black frames, blocking dialogs, and unstable renders.

Create captions from `assets/subtitle.template.ass` and burn them into the picture. Use large white sans-serif text centered near the bottom, with a dark outline, subtle shadow, no opaque box, generous side margins, and no more than two lines. Use ASS overlays for deterministic chapter cards and labels. Inspect exact subtitle and overlay frames visually.

Run `assemble_picture.py` first in preflight mode, then at review resolution, then at 4K. Use motivated cuts and transitions for scale, section, or process changes.

## Composition

Use `compose_tutorial.py` to combine picture, narration, burned-in subtitles, and overlays. Always set the audio language to `eng`. Prefer H.264/`avc1` for compatibility and H.265/`hvc1` Main10 for supported high-quality archives.

## QA

Use `verify_output.py` to require one video and one audio stream, 3840×2160, requested constant frame rate, correct codec tag and pixel format, BT.709 metadata, AAC 48 kHz stereo, expected duration, correct frame count, synchronized streams, and clean full decode.

Create a contact sheet at chapter boundaries. Inspect labels, symbolic legends, section cuts, transparency, black regions, subtitle readability and collisions, aliasing, render noise, and temporal artifacts. Recheck every visible detail against the claim ledger. Structural QA never replaces evidence or visual QA.
