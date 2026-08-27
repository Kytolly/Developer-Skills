---
name: skill-readme
description: Generate a high-quality, code-consistent README for a repository using a dual-engine approach - code analysis (ground truth) plus user interview (intent). Use when the user asks to generate, write, update, or restructure a README.
whenToUse: Use for /skill-readme, generate README, write README, update README, or restructure an existing README.
---

# README Generation

Generate a well-structured, code-accurate, readable README. Code analysis is authoritative; the user interview supplies the narrative.

## Modes

- **interview** (default): full 6-phase pipeline.
- **direct**: skip the interview; auto-infer narrative from code (description from the package manifest, install from the detected package manager, usage from API signatures). Single-language output.

## Security first

Never read secret files: .env*, credentials.*, *.pem, *.key, *.token, id_rsa*, or any path containing secret, credential, or private_key. Replace all real values with placeholders like <YOUR_API_KEY>.

## Context budget

Size the project by counting source files (excluding node_modules, .git, dist, build, vendor, and similar):
- Small (at most 50 files): read up to 15 files (full analysis).
- Medium (50-200): up to 10 files (sampled).
- Large (more than 200): up to 6 files (summary).
- Empty (0): skip code analysis, degrade to interview-only.

## Pipeline

### Phase 0 - Security gate + existing README
Check for an existing README; identify retainable narrative versus technical facts to overwrite. Size the project.

### Phase 1 - Code analysis
Read the package manifest for name, version, dependencies, scripts. Find entry files; extract public API signatures, config keys, license. Stay within the size budget.

### Phase 2 - Interview (skip in direct mode)
Ask one question at a time: positioning, audience, install/run, usage, languages. After each answer, re-read code to verify; code wins on conflict (gap check, at most 2 rounds). In direct mode, auto-infer description, audience, install, and usage from code, tagged as auto-generated.

### Phase 3 - Generation + cross-validation
Build title + badges, table of contents, introduction, installation, usage, API reference, contributing, license. Then re-read up to 5 key source files and verify every technical claim (API, config keys, commands, dependencies); correct mismatches.

### Phase 4 - User review gate
Present the draft (tag sources: code / interview / auto-generated) and get approval before writing. At most 3 revision rounds.

### Phase 5 - Multilingual translation
Translate only descriptive text; keep code blocks and identifiers byte-identical. Add a language switcher. (Skipped in direct mode.)

### Phase 6 - Final output
Write the README(s), clean up checkpoint files, and report syntax usage and cross-validation results.

## GitHub syntax

Use centered badges, code blocks with language, tables, anchor-link TOC, alerts (> [!NOTE] and friends), collapsed sections, and task lists. Use Mermaid only for projects with three or more modules, marked experimental.

## Checkpoints and recovery

Write a checkpoint file after each phase. On resume, continue from the last completed phase.

## Edge cases

- Empty project: skip code analysis; in direct mode generate a minimal placeholder tagged as such.
- No package manager file: ask the user directly how to install.
- No LICENSE: ask about the intended license, tag as "to be confirmed".
- Existing README inconsistent with code: flag in Phase 0, highlight in Phase 4.
