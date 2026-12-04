---
name: interactive-dashboard
description: Use when the user wants the Home-first interactive Google Vids production dashboard, module navigation, quick actions, project overview, or guided production controls in ChatGPT.
---

# Interactive Google Vids Production Dashboard

## Purpose and views
Render one compact, mobile-friendly, Home-first dashboard. Home is the navigation hub, not a separate hosted application. For general tasks show Home first; for direct requests open the relevant module.

Seven views:
1. Home — workspace overview, active project, production status, Quick Actions.
2. Project Manager — brief, metadata, status, progress.
3. Storyboard Studio — scenes, shot planning, timeline.
4. AI Prompt Studio — scene-specific generation prompts.
5. Narration Studio — Bahasa Melayu (Malaysia) script and audio plan.
6. Editing Studio — edit decision list, scene order, timing, transitions.
7. Quality Control — continuity, timing, factual accuracy, audio, final review.

Quick Actions: New Project, Analyse Image, Generate Prompt, Create Storyboard. Keep a clear return-to-Home path and preserve the active project context when switching modules within the current supported interaction.

## Project Selector and shared context
Read the workspace index when repository access is available and authorized. Load the matching canonical project manifest before presenting project-specific data. Do not invent projects or show mock records as real. If repository data cannot be read, show READ_ONLY/unavailable and continue with conversation-only work where appropriate.

Canonical project fields: project_id, project_name, objective, audience, platform, aspect_ratio, total_duration, language, creative_direction, scenes, prompts, narration, audio, editing, status.

Keep the active project_id stable across modules. Preserve stable scene IDs, update only relevant fields, identify downstream impacts, and never mix projects.

## GitHub integration
Canonical repository: applestoree/google-vids-ai-specialist. Repository operations require a connected, authorized GitHub integration available to the assistant in the current ChatGPT environment. A public URL or repository files do not themselves establish access. Skill text is workflow guidance; it is not an OAuth client or executable connector.

Follow the procedures in ../../docs/architecture.md and ../../docs/workflows.md, coordinated by ../google-vids-workflow/SKILL.md.

### Read and load
1. Confirm repository identity and intended branch/ref.
2. Read workspace/workspace.json and validate its structure.
3. Show only actual registered projects; an empty projects array means no registered projects.
4. Validate project_id and the safe project_path before reading.
5. Read project.json from the same ref, validate it, and confirm its project_id matches the registry and directory.
6. Load supporting files only after identity and path checks pass.
7. If a file is missing or malformed, stop loading that project and report the exact problem. Never guess a replacement.

### Write and save
1. Identify the exact project, branch, paths, and intended actions.
2. Fetch current file content and version/SHA.
3. Prepare complete proposed content, validate schema and references, and show the exact file-level diff.
4. Disclose whether the write mechanism also creates a commit.
5. Obtain explicit approval for the exact write scope and any commit side effect.
6. Use an authorized branch and non-force update. Write only approved paths.
7. Read every changed file back from the resulting ref and compare it with intended content.
8. Report branch, commit, changed paths, and verification evidence.

Persistence indicators: SAVED means write and read-back passed; PENDING means proposed but unsaved; ERROR means write or verification failed; READ_ONLY means inspection only or write access/approval unavailable. Never show SAVED before read-back verification. Keep persistence state separate from production status.

## Interaction and capability boundaries
Use functional native ChatGPT controls where supported. Do not claim a save, export, or production action occurred unless confirmed. The dashboard is not a permanently mounted SPA and does not guarantee cross-chat persistence. GitHub is persistent storage, not a realtime database. The dashboard does not directly create, edit, render, export, or publish Google Vids projects.

All spoken narration defaults to Bahasa Melayu (Malaysia), not Bahasa Indonesia, unless the user requests otherwise. Preserve supplied people, products, wardrobe, locations, logos, and factual constraints. Verify changing Google Vids features against official documentation.