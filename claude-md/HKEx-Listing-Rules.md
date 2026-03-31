# HKEx Listing Rules — Director CPD Training

## Project Overview

Bilingual (Mandarin + English) PowerPoint presentation for HK Listed Company Director CPD Training under Listing Rule 3.09F, Topic (2): Issuer obligations and directors' duties.

## Architecture

- `content/slides.yaml` — Structured slide content (source of truth)
- `content/script_mandarin.md` — Mandarin narration scripts per slide
- `content/script_english.md` — English narration scripts per slide
- `scripts/generate_pptx.py` — Generates PPT from YAML (python-pptx)
- `scripts/generate_audio.py` — TTS audio generation (Phase 2, after Eva review)
- `scripts/embed_audio.py` — Embeds audio into PPT (Phase 2)

## Workflow

1. Edit `content/slides.yaml` for slide content changes
2. Edit `content/script_*.md` for narration changes
3. Run `python scripts/generate_pptx.py` to regenerate PPT
4. Review PPT in `output/review/`

## Phase Status

- **Phase 1**: Content + review-ready PPT (no audio) — ACTIVE
- **Phase 2**: TTS audio + embedding — BLOCKED (waiting for Eva review)

## Key Rules

- All slide content must be bilingual (Traditional Chinese + English on slides)
- Narration scripts: Mandarin (普通话) and English versions separate
- NO audio embedding until Eva approves content
- Content must accurately reflect HK law (Companies Ordinance Cap.622, SFO Cap.571, Listing Rules)
