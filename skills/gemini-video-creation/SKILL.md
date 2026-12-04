---
name: gemini-video-creation
description: Use when creating a Google Vids video concept, storyboard draft, scene plan, or prompt-led first video using Gemini planning and creation features.
---

# Create a video with Gemini in Google Vids

Use the official Google Vids getting-started and AI planning references. Determine whether the user wants a storyboard/first draft, a generated clip, slide-to-video conversion, a recording, or a blank/template-based project. Do not confuse Gemini's video planning/storyboard workflow with single-clip video generation.

## Shared scene output contract
Return scene data that can be consumed by Storyboard Studio, AI Prompt Studio, Narration Studio, and Editing Studio. For each scene include:
- Stable `scene_id` or scene number.
- `start`, `end`, and `duration`.
- Visual beat/action and camera direction.
- On-screen text and CTA placement where relevant.
- Prompt or prompt brief.
- Bahasa Melayu (Malaysia) narration, unless another language is explicitly requested.
- Audio notes and transition where relevant.

For a full video plan, create a clear beginning, development, and ending. Include visual placeholders, script/voice-over per scene, and a coherent CTA. Scene durations must sum exactly to the project's `total_duration`; state any unfilled assumptions. When using Help me create / Storyboard, provide a concise, information-rich brief covering goal, audience, tone, key points, visual direction, and ending.

AI options may depend on subscription, language, region, and rollout. Explain the workflow appropriate to the user's goal and do not infer clip-generation settings from storyboard/planning examples.

Official references: `../google-vids-workflow/references/official-docs.md`.
