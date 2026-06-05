# Portfolio Case Study

## Background

Short-form drama production teams often need to test many story hooks quickly. Traditional production requires manual script adaptation, casting references, visual planning, voice recording, video editing, and post-production.

The platform described here explores a more scalable approach: using AI models as specialized production workers inside a controlled workflow.

## Challenge

One-shot video generation is not reliable enough for production.

The real challenge is not simply "generate a video from a novel." The harder problems are:

- How to preserve character identity across many generated shots.
- How to split long fiction into short controllable visual beats.
- How to separate narration, dialogue, emotion, and action.
- How to let operators inspect and fix intermediate outputs.
- How to avoid rerunning expensive steps when only one scene fails.
- How to make AI generation explainable enough for production teams.

## Solution

The system uses a step-based generation workflow.

Instead of sending the whole novel into one model, it decomposes the task:

1. Read and structure the story.
2. Extract characters and scenes.
3. Create stable visual references.
4. Convert text into storyboard shots.
5. Generate voices and videos per shot.
6. Compose a final short-drama video.

Each step produces inspectable intermediate data.

## Why The Workflow Matters

This design turns AI generation from a black-box tool into an operable content pipeline.

Operators can:

- preview text chunks before generation
- confirm role extraction before character image generation
- regenerate a single character portrait
- regenerate a single scene video
- inspect logs for each step
- retry failed steps
- resume a partially completed task

## Public-Safe Example Output Shape

```json
{
  "scene_number": 12,
  "location": "rainy city street outside a luxury hotel",
  "characters": ["Evelyn Carter", "Adrian Blake"],
  "narration": "Evelyn finally understood why Adrian had disappeared that night.",
  "dialogue": [
    {
      "speaker": "Adrian Blake",
      "line": "I was trying to protect you."
    }
  ],
  "visual_prompt": "cinematic photorealistic short drama shot, rainy street, emotional confrontation, medium close-up, neon reflection, tense romantic atmosphere",
  "negative_prompt": "anime, cartoon, extra people, duplicate faces, text, watermark, distorted hands"
}
```

## Impact

The workflow is designed to improve:

- production speed
- creative iteration
- role consistency
- operational traceability
- cost control through partial reruns
- reliability of long-running AI generation tasks

