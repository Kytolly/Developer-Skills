---
name: record-browser-gif
description: Record a browser or Web UI interaction demo as an optimized, deterministic GIF. Use when asked to record a GIF that demonstrates a browser workflow, and for any change to user-visible UI that needs a demonstration.
---

# Record a Browser GIF

Produce a short, truthful UI demonstration as a local GIF. Use an available browser-control tool for interaction and a deterministic encoder for repeatable timing, dimensions, and size.

## Stage the application

- Record against the exact tree you claim to demonstrate: record the commit, then build and boot from that tree with a fresh isolated browser context and scratch state.
- Use a real server, real credentials (via the app's normal config path - never echo keys), and real model rounds; do not substitute fixtures or mocks unless explicitly asked, and state it if you do.
- One storyboard equals one evidence run; never splice frames from separate runs.

## Record the flow

- Pick three to six states that tell one story; name frames lexically (00-initial.png).
- Keep one viewport and crop; wait for a concrete UI condition (unique label, enabled control, document title), never a fixed delay.
- Capture no secrets, personal data, or unrelated tabs.

## Encode

Use ffmpeg plus a deterministic encoder; one duration per frame (hold the final state longest). Reject fewer than two frames or mismatched dimensions.

## Verify

Read the encoded GIF itself (not only the source frames), confirm dimensions, duration, and size, and confirm no sensitive content. Report the absolute path and whether the recording used a real flow or a fixture.

## Publish (only when attaching to a pull request)

Push the GIF to a dedicated orphan assets branch (never the PR's own branch), then embed the raw-blob URL in the PR body. Verify the remote checksum and that the PR head matches the recorded commit.
