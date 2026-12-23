---
name: svm-motion
description: Produce a short, story-led motion video using the user's Svm (Story Video Motion) method. Activate only when the user explicitly requests Svm/SVM or Story Video Motion.
---

# Svm — Story Video Motion

## Method boundary and purpose

Svm means **Story Video Motion**. It is an independent prompt-led method, not Pvm, Lvm, Shvm, or Avm. Use it only when explicitly selected. Do not transfer another method's duration, visual style, narration rules, or deliverables unless the user asks. Explicit instructions for the current project override defaults.

Svm creates a compact, visually rich story from the user's prompt. Its default visual identity is surreal, narrative, magical, and vividly colored, with cinematic, anime, or comic influence when useful. Do not replace this with muted realism. Every shot, effect, transition, and motion should advance the story rather than repeat a template.

## Defaults

- Duration: 10–15 seconds unless the project explicitly specifies otherwise.
- Format: vertical 9:16, 720x1280 at 30 fps unless the user requests a different frame shape.
- Final MP4 size: no more than 5,000,000 bytes. Measure and verify it; settings alone do not guarantee compliance.
- Narration: English by default, using an approved voice or user-supplied audio. Voice identifiers are session-specific; do not assume another agent can access them. If no approved voice/audio is available, ask for the needed audio or approval rather than silently substituting a voice.
- No subtitles, burned-in captions, SRT, or social-media caption by default. If a short title is requested, keep it concise and distinct from subtitles. Translate the exact spoken narration into Persian as separate response text when requested/required; never burn that translation into the video.
- Do not create a cover by default. If the user explicitly requests one, make it separately and follow the user's fixed cover law and supplied color.

## Workflow

1. Turn the prompt into a clear short narrative arc with a strong opening and resolved ending. Preserve its intended meaning and tone. Ask only essential questions; do not infer missing project-specific preferences from another method.
2. Draft original narration and a shot plan before rendering. Keep speech concise enough for the requested duration without rushing. If the project requires approval, wait for it. Never copy a reference video's script, plot, character, shots, or audio.
3. Use the approved final narration/audio and its actual duration. Do not trim or time-stretch approved audio without permission. Make image/action changes land on meaningful words and beats. If audio is unavailable, do not claim exact synchronization.
4. Create original surreal imagery and motion with a varied cinematic language: composition, scale, camera angle, layers, light, effects, and transitions should fit the story. Text is omitted unless requested; if included, use readable user-requested language and keep it brief.
5. For factual or medical stories, verify claims with reliable current sources, avoid personal diagnoses and unsupported medication instructions, and retain source links. Clarity and safety outrank drama.

## Export and verification

Use H.264/yuv420p and AAC audio when appropriate. Set bitrate based on the real duration, then measure the final file. If larger than 5,000,000 bytes, re-encode deliberately while preserving acceptable quality; do not reduce below 720p for a 720p target. Decode the entire MP4 and inspect opening, middle, ending, transitions, audio, dimensions, frame rate, duration, and several frames. Do not report checks that were not performed.

Default Svm Drive delivery is only the final MP4 and its verified link. Do not upload narration, translation files, editable projects, source packs, or ZIP archives. Keep any required translation as response text. If the user explicitly requests a cover, caption, or additional asset, follow that specific override and upload only those requested deliverables if Drive is available.
