# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

This is a creative production workspace for generating an AI music video for the Russian song **"Буревестник"** (Burevestnik / Stormy Petrel). The target generation platform is **Seedance 2.0**.

The repository contains:
- `text.txt` — complete lyrics of the song (4 verses, Russian)
- `Буревестник (1).wav` — the source audio track (45 MB)
- `.claude/skills/video-prompt-builder/` — custom Claude skill for generating structured video prompts

## Song content

"Буревестник" is a chamber-pop art song in Russian. Thematically it contrasts the soaring petrel (буревестник) over a grey sea with human disillusionment: the search for happiness in the sky yielding only rain and cold, and the question of whether one belongs anywhere. The song has four verses; the fourth mirrors the first. The emotional arc moves from proud observation → dark social imagery → existential search → return to the opening image.

## How to work in this project

There are no build commands, dependency managers, or test suites. All work is creative and generative.

**To create a video prompt**, invoke the `/video-prompt-builder` skill (or use Claude with the skill loaded). The skill reads the reference example at `.claude/skills/video-prompt-builder/references/effects-breakdown-reference.txt` to calibrate detail level, then produces a four-section structured prompt from a creative brief.

## Video prompt output structure

Every generated prompt must contain these four sections in order:

1. **SHOT-BY-SHOT EFFECTS TIMELINE** — each shot as a timestamped block: effect name(s), visual description, camera behaviour, speed/timing, and transition logic. Stacked effects are listed explicitly. The "hero" effect is called out.
2. **MASTER EFFECTS INVENTORY** — numbered list of every distinct effect, usage count, shot references, and one-line role description.
3. **EFFECTS DENSITY MAP** — timeline segments rated HIGH / MEDIUM / LOW density.
4. **ENERGY ARC** — three-act narrative of how energy opens, develops, and resolves.

Duration defaults: 5–10 s → 4–7 shots; 10–20 s → 8–14 shots; 20–30 s → 12–20 shots. Default to 15–20 s if unspecified.

## Key creative principles

- Contrast high-density and low-density moments; avoid consecutive high-intensity shots.
- Every video needs at least one signature/hero effect — call it out explicitly.
- Transitions are creative shots, not connectors.
- Use specific language Seedance 2.0 can interpret: describe visual results, not editing software techniques.
- Effects must resolve — the ending should feel intentional.

## Skill reference

The effects breakdown reference at `.claude/skills/video-prompt-builder/references/effects-breakdown-reference.txt` contains a fully worked example (Hoka Athletic Brand Film, 21.2 s, 14 shots, 12 distinct effects). Read it before generating any prompt to calibrate the expected level of detail.
