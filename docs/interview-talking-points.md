# Interview Talking Points

## 30-Second Version

I worked on analyzing and documenting an AI novel-to-short-drama generation workflow. The system takes overseas fiction and converts it into short-form video through a multi-step pipeline: character extraction, character reference images, scene extraction, script segmentation, storyboard generation, TTS, shot-level video generation, and final composition.

The important part is that it is not a one-click demo. It has production controls such as step-level rerun, human confirmation, logs, preview, auto-resume, and single-scene regeneration.

## 2-Minute Version

The product goal was to make AI-generated short-drama content more controllable and scalable.

For long fiction, direct video generation is too unstable. So the workflow decomposes the problem into structured stages. First, an LLM reads the novel and extracts characters, relationships, scenes, and plot beats. Then image models generate identity-locked character references. The story is split into small narration and dialogue chunks, converted into storyboard shots, passed to TTS and video generation, and finally merged into a complete video.

The most valuable part is the operational harness. Each step can be inspected, confirmed, rerun, or resumed. If one role image or one scene video fails, the operator does not need to restart the whole task. This makes the workflow closer to a real production system instead of a black-box AI demo.

## Technical Product Points

- The system uses different model types for different jobs instead of expecting one model to solve everything.
- LLMs are responsible for story understanding and structured outputs.
- Image models are responsible for character references and visual anchors.
- TTS models are responsible for narration and role voices.
- Video models are responsible for shot-level generation.
- Deterministic media services are responsible for final composition.

## Production Design Points

- Long-running tasks need observable intermediate states.
- AI generation needs retry and partial recovery.
- Human review should happen before expensive downstream steps.
- Character consistency should be treated as a system feature, not only a prompt trick.
- Prompt design should match the target content market, such as overseas photorealistic fiction rather than domestic or anime defaults.

## STAR Example

Situation: The team needed to convert overseas fiction into short-form drama videos at scale.

Task: The challenge was to make the AI workflow controllable, inspectable, and recoverable.

Action: I analyzed the workflow and broke it into production stages, then summarized the model orchestration, prompt strategy, and operational harness needed for each stage.

Result: The workflow became easier to explain, debug, and present as an end-to-end AI content production system.

