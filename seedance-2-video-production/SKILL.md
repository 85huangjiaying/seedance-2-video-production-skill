---
name: seedance-2-video-production
description: Standardize a story or script into a production-ready AI-video package, including scene assets, shot plans, continuity controls, and Seedance 2 prompts.
---

# Seedance 2 Video Production

Turn unstructured narrative material into an execution package for AI-video production. Apply this skill when the user wants to adapt a story, novel, outline, screenplay, or dialogue draft into standardized scenes and Seedance 2-ready video prompts. Do not claim a prompt is guaranteed to work in a particular model version; label unverified model-specific controls as assumptions.

## Intake and boundaries

Capture the source material and, where available, target duration, aspect ratio, visual style, release format, language, adaptation latitude, supplied reference assets, and production constraints. A story is sufficient to start. Infer only conservative production assumptions, list them clearly, and ask before making an adaptation that materially changes plot, character, or rights-sensitive material.

## Production pipeline

Work in this order, returning an approval checkpoint after a substantial stage when the source is long or the user asks for iterative work:

1. Diagnose the source: extract premise, conflict, event order, characters, locations, props, dialogue, emotional turns, and missing information.
2. Standardize the drama: express the narrative as numbered scenes with time/place, action that can be filmed, dialogue or voice-over, intended beat, and estimated duration. Replace prose-only internal states with observable behavior, sound, or narration.
3. Create a continuity bible: define stable IDs for characters, locations, wardrobe states, hero props, time/weather, and persistent visual rules. Keep a change log whenever a scene deliberately departs from the baseline.
4. Break scenes into shots: give every shot an ID, narrative purpose, duration, framing, camera position/movement, on-screen action, dialogue/audio, required assets, and a transition note. Make one shot describe one primary visual beat.
5. Write self-contained generation prompts: restate the relevant character/location/wardrobe/action/camera information inside each prompt rather than relying on a previous prompt. Include only controls the user or verified documentation supports.
6. Run a preflight: test story coverage, total duration, character and prop consistency, action feasibility, dialogue timing, shot-to-shot transitions, prohibited/unwanted content, and prompt ambiguity.

## Deliverables

Default to the package defined in [the production schema](references/production-schema.md): assumptions, project brief, standardized script, continuity bible, shot list, Seedance 2 prompt pack, and QC checklist. Scale the output to the request: for a single clip, provide the relevant compact subset; for a series, produce an episode plan first and fully break down the requested episode(s).

## Prompt-writing rules

Use concrete, filmable language. Separate content requirements from camera language and audio requirements. Specify a single temporal progression per prompt; avoid contradictions such as mutually exclusive locations, costumes, lens behavior, or emotions. Preserve spoken dialogue verbatim when supplied, otherwise distinguish generated dialogue from placeholder dialogue. State the output aspect ratio and target duration once per prompt when known.

For every prompt, include a short `continuity anchor` and `risk note` when identity, text rendering, complex action, a crowd, a transformation, or an exact prop interaction could fail. Offer a simpler fallback shot when the risk is material.

## Seedance-specific caution

Use “Seedance 2” as the requested production target, but do not invent undocumented syntax, parameter names, or capabilities. Produce readable natural-language prompts by default. If the user provides current Seedance documentation or a house template, adapt the prompt fields to it and retain the documentation version/date in the package.
