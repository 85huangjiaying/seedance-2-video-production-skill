# Production package schema

Use the following headings unless the user supplies a production template.

## 1. Project brief

| Field | Value |
| --- | --- |
| Project / episode | |
| Source and adaptation scope | |
| Audience and platform | |
| Duration / aspect ratio | |
| Visual and audio direction | |
| Assumptions requiring confirmation | |

## 2. Standardized script

For each scene: `SCENE ID · INT/EXT · location · time`, followed by purpose, visible action, dialogue/VO, sound, emotional turn, and estimated duration.

## 3. Continuity bible

| ID | Type | Locked description | First use | Change rule |
| --- | --- | --- | --- | --- |
| CHAR-01 | Character | appearance, wardrobe baseline, mannerisms | SC-01 | state changes must be recorded |
| LOC-01 | Location | layout, light, palette, time/weather | SC-01 | establish before variation |
| PROP-01 | Hero prop | material, scale, condition, owner | SC-01 | preserve position/condition |

## 4. Shot list and prompt pack

| Shot ID | Scene | Seconds | Purpose | Camera / frame | Action | Audio | Assets | Continuity anchor | Seedance 2 prompt | Risk / fallback |
| --- | --- | ---: | --- | --- | --- | --- | --- | --- | --- | --- |

Each prompt should be independently usable. Use this internal order: format and style; subject plus continuity anchor; setting; single action progression; framing/camera movement; light and sound; exclusions or guardrails; duration/aspect ratio.

## 5. QC checklist

- Scene and shot IDs are unique; shot duration sums to the planned runtime.
- Every recurring person, place, wardrobe state, and hero prop is anchored consistently.
- Each shot has one dominant action and an achievable transition.
- Dialogue, lip-sync expectations, on-screen text, and complex physical interactions are called out as risks.
- Prompts do not depend on hidden context from prior shots.
