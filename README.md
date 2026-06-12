# pillow-consistency

[![skills.sh](https://skills.sh/b/guidogl/pillow-consistency)](https://skills.sh/guidogl/pillow-consistency)
[![License](https://img.shields.io/badge/License-Apache%202.0-green.svg)](./LICENSE.txt)
[![Agent Skills Spec](https://img.shields.io/badge/Agent%20Skills-Specification-blue)](https://agentskills.io)
[![Pillow](https://img.shields.io/badge/Pillow-10%2B-3776AB?logo=python&logoColor=white)](https://python-pillow.org)

An agent skill that makes generated pillow code consistent: one canonical, modern idiom set
instead of a mix of legacy and current APIs.

## What it does

Pillow 10 removed APIs that saturate training data: `Image.ANTIALIAS`, `getsize`/`textsize`. Generated code also saves RGBA to JPEG (raises), ignores EXIF orientation, and mutates with `thumbnail` while expecting `resize` semantics. This skill pins the canonical modern idioms — context-managed open, explicit mode conversion, `Resampling`/`Transpose` enums, textbbox metrics — and catalogs the silent image-corruption traps.

## Install

**skills.sh**

```bash
npx skills add guidogl/pillow-consistency
```

**Claude Code plugin marketplace**

```
/plugin marketplace add guidogl/pillow-consistency
```

## Contents

- `SKILL.md` — the skill instructions: canonical idioms, pitfalls, version notes, workflow.
- `references/pillow-patterns.md` — deep reference: legacy→modern migration map and
  expanded per-topic patterns, gotchas, and code examples.

## License

Apache-2.0 — see [`LICENSE.txt`](./LICENSE.txt).
