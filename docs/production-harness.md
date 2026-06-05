# Production Harness

AI video generation is slow, costly, and failure-prone. A production system needs more than prompts. It needs operational harnesses around the model calls.

## Step-Level Execution

Each major stage can run independently:

- run
- rerun
- confirm
- fetch latest result
- inspect logs

This allows operators to fix one failed stage without restarting the entire workflow.

## Human-in-the-Loop Gates

Human confirmation can be inserted before expensive downstream steps.

Examples:

- confirm character extraction before image generation
- confirm role image before storyboard/video generation
- confirm storyboard before TTS and video generation

## Retry and Recovery

The system supports:

- failed step retry
- single role image regeneration
- single scene video regeneration
- scene reference image regeneration
- narration voice regeneration
- role voice regeneration
- automatic resume
- automatic stop

## Observability

The platform records intermediate outputs and model call snapshots for debugging.

Useful debugging surfaces include:

- task detail
- step status
- latest step result
- step logs
- streaming logs
- role list
- scene list
- generated videos
- final video result

## Why This Is Important

AI workflows are not deterministic. A reliable product needs to make failure recoverable, visible, and cheap to fix.

The harness turns AI generation from a black-box demo into an operable production workflow.

