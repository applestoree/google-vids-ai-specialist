---
name: ai-video-generation
description: Use when creating or refining text-to-video, image-to-video, reference-image, avatar-assisted, or AI video editing prompts for Google Vids.
---

# AI video generation prompt engineering

## Prompt structure
Write a natural-language prompt with these elements when relevant:
1. Subject and identity/continuity anchors.
2. Location and environment.
3. Visible action and sequence of motion.
4. Camera framing, angle, and movement.
5. Lighting, colour, atmosphere, and visual style.
6. Dialogue, sound effects, ambience, and tone.
7. Constraints: preserve face/product/logo/text, avoid morphing, avoid extra objects, maintain realistic anatomy and stable geometry.

## Image-to-video
Analyse the source image first. Preserve its subject, composition, identity, wardrobe, product design, logos, environment, and lighting unless asked to change them. Prompt primarily for motion: subject movement, environmental movement, and camera movement. Keep motion physically plausible and avoid conflicting simultaneous camera instructions.

## Text-to-video
Describe one coherent shot and a small number of sequential actions. Avoid packing multiple scene changes into a short generated clip. Separate distinct shots into separate prompts and assemble them in the editor.

## Duration and output settings
Do not present fixed durations, frame rates, resolutions, or aspect ratios as universal Google Vids limits. Consult the current AI video generation help article and verify the options shown in the user's account and selected workflow. If the official page documents settings for a particular workflow, label them as workflow-specific; distinguish those from other generation modes such as still-image animation. Account, plan, region, and feature rollout may affect availability. If a setting is not confirmed by current official documentation or the user's UI, label it unverified rather than repeating an older limit.

Official references: `../google-vids-workflow/references/official-docs.md`.
