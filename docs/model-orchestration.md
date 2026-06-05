# Model Orchestration

This public version describes the model architecture at a product level. Specific vendor credentials, private endpoints, and internal configuration values are intentionally excluded.

## Model Categories

| Stage | Model Type | Purpose |
| --- | --- | --- |
| Character extraction | LLM | Understand novel text and extract structured character profiles |
| Scene extraction | LLM | Identify locations, scene anchors, and reusable environments |
| Storyboard generation | LLM | Convert text fragments into visual shots |
| Character image | Image generation model | Generate identity-locked role portraits |
| Text-to-speech | TTS model | Generate narration and role dialogue |
| Shot video | Image/video generation model | Generate short video clips from references and prompts |
| Final composition | Media processing service | Merge videos, audio, BGM, and exports |

## Design Principle

The platform does not rely on one model to do everything.

Instead, it uses a pipeline architecture:

1. LLMs handle understanding and structured planning.
2. Image models handle character and reference visuals.
3. TTS models handle voice production.
4. Video models handle shot-level generation.
5. Media services handle deterministic final composition.

## Why This Matters

This separation makes the system easier to debug, retry, and improve.

If a role portrait fails, only the character image step needs to rerun. If a scene video is weak, only that scene can be regenerated. If voice duration is wrong, TTS can be re-probed without regenerating all visual assets.

