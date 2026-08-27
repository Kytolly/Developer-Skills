---
name: readme
description: Generate a high-quality, code-consistent README for a repository using a dual-engine approach - code analysis (ground truth) plus user interview (intent). Use when the user asks to generate, write, update, or restructure a README.
whenToUse: Use for /readme, generate README, write README, update README, or restructure an existing README.
---

# README Generation

Generate a well-structured, code-accurate, readable README. Code analysis is authoritative; the user interview supplies the narrative. Two modes: interview (default) and direct.

## Modes

- interview (default): 6-phase pipeline - security gate, code analysis, interview, generation + cross-validation, user review, translation.
- direct: skip the interview; auto-infer narrative from code (description from the package manifest, install from the detected package manager, usage from API signatures). Single-language output.

## Security first

Never read secret files: .env*, credentials.*, *.pem, *.key, *.token, id_rsa*, or any path containing secret, credential, or private_key. Replace all real values with placeholders like <YOUR_API_KEY>.

## Pipeline

### Phase 0 - Security gate + existing README
Check for an existing README and identify retainable narrative versus technical facts to overwrite. Count source files to size the project (small/medium/large/empty), which bounds the Phase 1 read budget.

### Phase 1 - Code analysis
Read the package manifest (package.json, pyproject.toml, Cargo.toml, go.mod, and so on) for name, version, dependencies, scripts. Find entry files and extract public API signatures, config keys, and license. Stay within the size budget (small <15 files, medium <10, large <6).

### Phase 2 - Interview (skip in direct mode)
Ask one question at a time: positioning, audience, install/run, usage, languages. Re-read code to verify each claim; code wins on conflict (gap check, at most 2 rounds).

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

## Recovery

Write a checkpoint file after each phase; on resume, continue from the last completed phase.
