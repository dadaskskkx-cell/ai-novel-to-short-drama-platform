# AI Novel-to-Short-Drama Generation Platform

This repository is a public, anonymized portfolio case study of an AI-native content production platform.

The product turns long-form overseas fiction into short-form cinematic video assets through a multi-step AI workflow: character extraction, identity-locked character images, scene understanding, script segmentation, storyboard generation, voice synthesis, shot video generation, and final video composition.

> Note: This is a sanitized portfolio version. It does not include proprietary source code, internal API documents, private logs, credentials, customer data, or company-specific deployment details.

## What This Project Demonstrates

- End-to-end AI content workflow design for fiction-to-video production.
- Multi-model orchestration across LLM, image generation, TTS, video generation, and media composition services.
- Human-in-the-loop review gates for production safety and quality control.
- Retry, rerun, preview, logging, and recovery mechanisms for long-running AI pipelines.
- Prompt engineering strategy for Western / overseas fiction, photorealistic character consistency, and cinematic short-drama output.

## Core Workflow

1. Extract major characters from novel text.
2. Generate character reference portraits with identity lock.
3. Extract scenes and locations.
4. Split text into narration/dialogue/script fragments.
5. Generate storyboard shots.
6. Generate voice tracks for narration and characters.
7. Generate per-shot videos.
8. Compose final video with audio mix and background music.

## Documents

- [Product Overview](docs/product-overview.md)
- [AI Workflow](docs/ai-workflow.md)
- [Model Orchestration](docs/model-orchestration.md)
- [Production Harness](docs/production-harness.md)
- [Prompt Strategy](docs/prompt-strategy.md)

## Public-Safe Scope

This repository focuses on product thinking, workflow design, and system architecture. All examples are generalized and rewritten for public demonstration.

