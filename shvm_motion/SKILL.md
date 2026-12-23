---
name: shvm-motion
description: Create original Shorts-style vertical motion videos using a Three.js 3D world with original 2D animated characters in Remotion. Activate only when the user explicitly requests Shvm/Short Video Motion.
---

# Shvm — Short Video Motion

## Method boundary

Shvm is a distinct method, separate from Pvm, Lvm, Svm, and Avm. Activate only on an explicit request for Shvm/Short Video Motion. Do not silently mix its 2D-character-in-3D-world style with another workflow. A project-specific user instruction overrides defaults below.

The visual approach is a lit, dimensional 3D environment with original 2D cartoon characters integrated into it. Use Three.js within Remotion when available. Camera movement, painted environments, depth, lighting, shadows, edge/ink treatments, and sound design may support the story. The source technique is inspiration only: never copy a reference video's plot, shots, characters, dialogue, sound, or artwork.

## User-facing defaults

- Language: the user's requested language, usually Persian.
- Duration: target 25–30 seconds. Default vertical frame: 720x1280 at 30 fps.
- Target MP4 size: at most 5,000,000 bytes. This is a measured output limit, not a promise; adjust bitrate/quality deliberately and report the actual result.
- The method needs more than a topic: prepare original script, approved narration/audio, storyboard, and designed scenes. Do not claim the rendering tool automatically creates a finished video.
- Use the user's approved voice/audio. Do not replace, cut, or speed it without permission. If new narration is needed, obtain the required voice approval using the available tool; never assume a voice ID is available in another session.

## Production workflow

1. Confirm topic, audience, objective, title, duration, aspect ratio, palette, audio/voice, cover color, and delivery needs. Ask only for missing essentials. For medical education, research reliable current sources; avoid personal diagnosis, unsupported claims, and medication doses; cite the evidence and request clinician review where appropriate.
2. Write an original concise script and CTA. A curiosity hook, escalating beats, simple analogy, and memorable ending can help when suitable; accuracy and clarity take precedence. Present the script/audio plan and time-coded storyboard for approval unless the user explicitly asks to skip approval.
3. Map every spoken phrase to an action, composition, camera move, lighting change, on-screen text, and transition. Base timing on the final audio's real duration and pauses, not equal scene splits. Kinetic text must appear in sync with the spoken words; no separate subtitle track unless requested.
4. Design original, consistent characters and a story-specific environment. Do not use simple dolls made from a few code-drawn shapes. Integrate 2D characters with scene lighting, shadows, scale, and perspective. Make camera and object motion clearly visible and meaningful; avoid repeating one static layout.
5. Mix only licensed/original music and sound effects beneath clear dialogue. Keep narration dominant and recheck synchronization after any audio or edit change.
6. Render representative frames first. Check story continuity, character consistency, composition, text shaping, mobile-safe areas, animation, and transitions before the full render.

## Cover and delivery

By default, do not add a cover or social caption unless requested. When a cover is requested, use the fixed portrait cover template (1080x1920 when supported): black or user-specified background color, title above a centered horizontal rectangular 16:9 image card, separate capsule CTA below, and brand signature at the bottom. Do not place text on the image card or embed the cover into the video unless asked.

Encode deliberately (normally H.264/yuv420p with AAC near 64 kb/s when audio is present). Measure the final byte size; if it exceeds 5,000,000 bytes, revise bitrate or resolution and encode again. A fixed CRF or command does not guarantee the limit. Full-decode the final MP4 and inspect opening, middle, ending, transitions, audio, duration, dimensions, frame rate, size, and several frames. Never call an unreviewed or unrendered file finished. Upload only requested deliverables to Drive if available; verify success before giving links.

## Execution and licensing limits

The upstream technique generally requires Node.js, Remotion, Three.js, Python, FFmpeg, disk space, and suitable browser/render resources. Check actual access and dependencies before promising a render; some assets or generated speech require separate tools. Do not install or run a source setup script that may reset the user's repository. Preserve required license notices for any reused code; independently verify licenses for fonts, images, music, and other assets.
