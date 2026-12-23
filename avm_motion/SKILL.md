---
name: avm-motion
description: Produce presenter-led motion graphics from the user's own talking-avatar video. Remove its background, retain original dialogue, and compose Lemo-generated visuals and synchronized text in the remaining scene. No generated narration or music. Activate only when explicitly requested.
---

# Avm — Avatar Video Motion

## Purpose and method boundary

Avm means **Avatar Video Motion**. It is the user's presenter-led method: the user's own talking avatar is the narrator, while original motion graphics, imagery, and text appear in the remaining slide area, like a teacher speaking in front of a live visual board. Keep Avm separate from Pvm, Lvm, Shvm, and Svm. Activate only when explicitly requested; do not infer it from a generic video request.

## Non-negotiable rules

- Use the user's supplied video as the source of the presenter and dialogue. Preserve the avatar's identity, visible speech, and original audio. Never replace the presenter with a generated character or replace/dub the speech.
- Remove or key the original video background, then composite the retained presenter over a newly designed Lemo-style scene. The background graphics must occupy the usable space around/behind the presenter and must not cover the face, mouth, body, or readable gestures.
- Build original illustrations and visible motion that support the actual dialogue. Reveal the exact spoken words or phrases in the remaining scene area, synchronized to the source audio. Use measured timing or carefully checked listening; do not call estimates exact.
- **Do not generate or add voice-over, TTS, narration, dubbing, music, or a soundtrack.** Preserve source audio unchanged unless the user explicitly authorizes another audio edit.
- Ask the user for scene/text colors and a cover color for each project. Do not reuse colors from a previous project. Maintain contrast and phone readability.

## Inputs

Required: the user's presenter video. Also establish the topic if it is not clear from the clip, scene/text colors, and cover color. If the video is missing, ask the user to upload it and do not start rendering. If speech is unclear or exact word timing cannot be established with available tools, explain the limitation and request a transcript or timing help; never invent dialogue.

## Production workflow

1. Inspect the actual video: duration, frame size, frame rate, audio, presenter framing, speech clarity, and background. A login page, broken link, or still image is not a video source.
2. Transcribe the source dialogue and build a timestamped plan: spoken phrase, exact on-screen text, visual action, presenter placement, motion, and transition. Preserve the wording and message. Ask only for essential missing information.
3. Test background removal on representative frames. Inspect hair/body edges and motion for halos, holes, flicker, or damage to the presenter. If clean separation is not possible, disclose it and ask how to proceed.
4. Design a board-like animated scene using the user's chosen colors. Keep presenter scale, position, and lip-sync stable; adapt composition to the real source framing instead of assuming a fixed corner. Coordinate each visual and text reveal with the corresponding spoken section.
5. Use correct requested-language shaping (including RTL when needed), strong contrast, safe mobile margins, and legible type. Avoid covering the presenter or essential imagery.
6. Make the cover separately; do not use it as an opening frame unless asked.
7. Fully decode and inspect the finished file at the beginning, middle, end, and scene changes. Verify duration, dimensions, frame rate, source audio, background removal, readability, synchronization, and absence of added voice/music. Report only checks actually completed.

## Fixed cover law

Use the user's fixed portrait cover layout (1080x1920 when supported): the user supplies the cover color; keep the fixed hierarchy of headline above a centered, horizontal rectangular image card at exact 16:9, a separate capsule CTA below, and the brand signature at the bottom. Keep text off the image card. Change only the color requested by the user, not the layout. Make the cover a separate file.

## Delivery and limits

Do not assume a default duration, resolution, frame rate, file-size limit, or voice ID for Avm. Follow the source video and the user's explicit brief. Deliver only after the real render and checks succeed. Upload requested deliverables to Drive only if access is available and verify the upload before sharing links.

Never claim successful keying, rendering, synchronization, validation, or upload without evidence. Do not silently switch to another content method or use generated audio/music.
