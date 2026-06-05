# Prompt Strategy

This document describes the public-safe prompt strategy. It does not reproduce proprietary internal prompts.

## Overseas Fiction Orientation

The system is designed for overseas / English-language fiction.

Prompt strategy defaults toward:

- Western / North American / European broad appearance anchors when no ethnicity is specified
- photorealistic short-drama visuals
- cinematic lighting
- modern commercial fiction cover and video language
- no default Chinese face
- no anime, manga, cartoon, 3D, or game illustration style unless explicitly required

## Character Prompt Strategy

Character prompts focus on identity consistency:

- age and gender lock
- facial structure
- hair and clothing
- visual identity continuity
- wardrobe continuity
- single-character reference portrait
- clean background

The role image is not treated as a one-off illustration. It is a reference asset for downstream video generation.

## Scene Prompt Strategy

Scene prompts focus on reusable environment anchors:

- location type
- time of day
- lighting
- weather
- atmosphere
- key props
- spatial layout

## Storyboard Prompt Strategy

Storyboard prompts convert novel fragments into short visual actions:

- one shot per beat
- clear character action
- camera framing
- emotion
- visual continuity
- concise video prompt
- negative prompt for unwanted artifacts

## Negative Prompt Strategy

Negative prompts reduce common generation failures:

- extra people
- duplicate faces
- inconsistent identity
- text overlays
- watermark
- cartoon style
- collage layout
- split screen
- body distortion
- inappropriate clothing

## Public Example

```json
{
  "role_name": "Evelyn Carter",
  "prompt": "single-view character portrait, front view, one adult female character, photorealistic, cinematic lighting, shoulder-length chestnut hair, elegant navy coat, calm but guarded expression, Western urban romance drama style, simple solid-color background, identity consistency reference",
  "negative_prompt": "anime, cartoon, 3D render, extra people, duplicate person, split-screen, text, watermark, distorted face, inconsistent outfit"
}
```

