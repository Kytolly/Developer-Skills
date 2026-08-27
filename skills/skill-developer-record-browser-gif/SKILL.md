---
name: skill-developer-record-browser-gif
description: Record a browser or Web UI interaction demo as an optimized, deterministic GIF. Use when asked to record a GIF that demonstrates a browser workflow, and for any change to user-visible UI that needs a demonstration.
---

# Record a Browser GIF

Produce a short, truthful UI demonstration as a local GIF. Use the available browser-control tool for interaction and a deterministic encoder for repeatable timing, dimensions, and size.

## Every GUI pull request includes a GIF

A pull request that changes user-visible GUI behavior MUST include a demonstration GIF. The recording itself is part of the evidence: use a real server booted from that pull request's tree, real credentials, and real model rounds. Never substitute fixtures, mocks, synthetic events, or test-only hooks unless explicitly asked, and state it if you do.

## Keep recording separate from publication

Recording produces frame images and one local GIF only; it never mutates remote state. Publication (pushing to an assets branch and embedding in the PR body) is a separate final step, only when the task includes attaching the GIF.

## Stage the application

1. Require a clean worktree, record its exact commit, then build that recorded tree. A GIF recorded against another commit's build misattributes the evidence.
2. Boot one server from that tree with fresh scratch state and a fresh isolated browser context, so persisted client state cannot affect the evidence. Source credentials through the app's normal path; never echo keys.
3. One storyboard equals one evidence run; every published frame comes from that server and state. Never splice frames from separate runs.

## Record the flow

- Pick three to six states that tell one story (typed, running, settled, detail); name frames lexically (00-initial.png).
- Keep one viewport and crop; wait for a concrete UI condition (unique label, enabled control, changed title, completed response), never a fixed delay. Make completion predicates match an exact-text element, not a substring that the user's own prompt echo also satisfies.
- When the claim involves a tool call or recovery, include a frame showing the tool identity, status or error, and the downstream result.
- Capture no secrets, personal data, unrelated tabs, or transient notifications.

## Encode the GIF

Use ffmpeg plus a deterministic encoder. Provide one duration per frame (hold the final state longest). The encoder rejects fewer than two frames, mismatched dimensions or durations, and oversized output. For a large artifact, reduce max-width first, then colors or fps.

## Verify the artifact

Read the encoded GIF itself (not only the source frames), confirm dimensions, duration, size, and that the transition is legible and the last state holds long enough. Confirm no sensitive content. Report the absolute path and whether the recording used a real flow or a fixture.

## Publish to an assets branch (only when attaching to a PR)

Never commit a GIF to the PR's own branch; binary media bloats history. Push to a dedicated orphan assets branch (media only). Verify the remote checksum, then embed the raw-blob URL in the PR body. Before editing the PR body, re-read its live head and require it to match the recorded commit.
