# Make Blender Education Video

An installable Codex skill for producing English, cinematic educational animations with Blender.

The skill guides Codex through the full production process: collecting a precise brief, researching and fact-checking the subject, finding reusable Blender workflows on GitHub, designing the explanation, building the scene, approving one representative frame, animating, burning in subtitles, and verifying the final video.

## What it enforces

- English cinematic explainers only
- A required duration, audience, learning outcome, and visual reference
- A clear choice between Codex-led research and user-supplied sources
- A claim ledger for factual, geometric, temporal, and visual accuracy
- A GitHub search for reusable, properly licensed Blender resources
- Exactly one 4K approval frame before any full-video render
- Large burned-in subtitles designed for readability
- Frame-exact assembly and final media QA

## Install

Download or clone this repository, then copy the skill into your Codex skills directory:

```bash
mkdir -p ~/.codex/skills
cp -R skills/make-blender-education-video ~/.codex/skills/
```

Restart Codex if the skill does not appear immediately.

## Requirements

- Codex with web, filesystem, and shell access
- Blender
- Python 3.9 or newer
- FFmpeg and FFprobe; FFmpeg should include H.264/H.265 encoding and libass subtitle support
- Enough local storage and render capacity for the requested resolution and duration

Topic-specific models, templates, add-ons, and TTS systems are optional. The skill evaluates them per project rather than bundling unreviewed third-party assets.

## Use

Invoke the skill explicitly:

```text
Use $make-blender-education-video to create a cinematic explainer showing how a heat pump works.
```

Codex will first ask for the duration, audience, learning outcome, visual reference or style direction, and research approach. It should not start production until those inputs are confirmed.

## Repository layout

```text
skills/make-blender-education-video/
├── SKILL.md
├── agents/openai.yaml
├── assets/
├── references/
└── scripts/
```

The Python utilities initialize a safe project structure, assemble a frame-exact picture master, burn in narration and ASS overlays, and verify the encoded output. They do not replace Blender or generate subject-specific geometry by themselves.

## Safety and licensing

The skill requires Codex to inspect third-party repositories, code, dependencies, asset provenance, and licenses before reuse. A repository license may not cover every bundled model, texture, dataset, font, or audio file.

No third-party Blender models or video references are included in this repository. External projects mentioned by the skill are discovery candidates, not dependencies or factual authorities.

## License

MIT. See [LICENSE](LICENSE).
