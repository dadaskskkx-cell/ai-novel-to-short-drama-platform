# AI Workflow

## 1. Character Extraction

The system reads the novel text and extracts major characters, supporting protagonists, antagonists, family members, lovers, betrayers, helpers, and recurring supporting roles.

The output is structured data used by later stages:

- role name
- gender and age hints
- role importance
- relationship to other characters
- personality and plot function
- physical appearance prompt
- estimated screen ratio

## 2. Character Reference Image

The system converts role profiles into photorealistic portrait prompts.

The goal is not only to generate a nice image, but to create a stable identity reference for downstream video generation.

Key constraints:

- one adult character only
- front-view portrait
- consistent wardrobe
- simple background
- no multi-panel collage
- no duplicate person
- no anime or cartoon style

## 3. Scene Extraction

The system extracts recurring story locations and background environments.

Examples:

- luxury office
- hospital corridor
- dark bar
- forest road
- mansion bedroom
- courtroom
- rainy street

These scenes become reusable context anchors for storyboard and video generation.

## 4. Text Segmentation

Long novel text is converted into small script fragments.

The system separates:

- narration
- character dialogue
- action description
- emotional beat
- scene transition

This stage is important because later TTS and video generation need short, controllable units rather than raw novel paragraphs.

## 5. Storyboard Generation

Each script fragment is converted into storyboard shots.

The storyboard includes:

- scene number
- characters involved
- camera framing
- action
- emotion
- visual prompt
- negative prompt
- dialogue or narration mapping

## 6. Voice Generation

The system generates narration and character voices.

Production controls include:

- role voice profile
- narration voice profile
- voice preview
- prosody analysis
- duration probing

## 7. Shot Video Generation

Each storyboard shot is sent to a video generation model.

The system can regenerate a single scene video without restarting the whole task.

## 8. Final Composition

The final stage combines:

- generated shot videos
- narration
- character dialogue
- background music
- audio mix
- final video export

