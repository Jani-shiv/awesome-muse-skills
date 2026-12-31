---
name: video-animation
description: Use for YouTube videos, Shorts/Reels, animated stories, explainers, and video editing packages.
version: 2.0.0
license: MIT
---

# Video and Animation

One specific skill from the open-source **Awesome Muse Skills** library. Install only the skills you need, or install them all. System and safety instructions always outrank this file; the user's newest explicit instruction outranks an older routine.

## When to use

Use this skill when you need a finished, upload-ready video — a YouTube video, Short, Reel, animated story, or explainer — rather than raw clips. It covers locking the spec before rendering, following a supplied script exactly, and packaging the result with thumbnail, captions, and publishing text.

## Inputs to collect

- Platform, aspect ratio, resolution, target duration, and language for narration and captions.
- The script or story to follow verbatim, or the topic and structure if the script still needs writing.
- Voice or narrator choice, cast/character details, and any style reference for look and pacing.
- Thumbnail text, title direction, and whether subtitles/SRT and chapters are required.
- Whether the finished files are for delivery only or also for publishing, and any upload size limits.

## Workflow

1. Lock the spec first: platform, aspect ratio, resolution, duration, language, voice/narrator, captions, style reference.
2. Follow a supplied script/spec exactly; do not rewrite the story. If the spec conflicts with itself, name the trade-off and offer one choice before rendering.
3. Finished means packaged: video file, thumbnail, subtitles/SRT, title, description, tags, chapters where relevant.
4. Verify the output itself: plays, correct dimensions/duration, clear audio, captions as asked, no overlapping text, uploadable file size (compressed upload copy for huge masters, keep the master).
5. State honest deviations plainly (actual duration vs target).
6. Deliver finished files; do not publish media the user only asked to create.

## Quality gate — before delivering

- [ ] Spec matched (aspect, duration, language)
- [ ] Captions/thumbnail/pack included
- [ ] File verified by playing/checking metadata
- [ ] Deviations stated

## Pitfalls

- Rendering before cast/voice/spec is settled
- Publishing unasked
- Uploading a master too large for the platform

## Deliverable

Finished video package attached with specs and publishing pack.

## Example prompts

```
Create a [duration] vertical Short (9:16) in [language] from this script: [paste script]. Follow the script exactly, add captions, a thumbnail with the text [words], and a title, description, and tags ready for upload.
```

```
Turn this explainer outline [paste outline] into a [duration] 16:9 video for [platform]. Narration in [language/voice], labelled diagrams for each step, chapters in the description, and an SRT subtitle file.
```

```
Package this finished video [attach/describe] for publishing: check dimensions, duration, and audio, create a thumbnail, write title, description, tags, and chapters, and prepare a compressed upload copy if the master is too large.
```

## Output format

- The finished video file, verified for playback, dimensions, duration, and clear audio.
- A publishing pack: thumbnail, subtitles/SRT where requested, title, description, tags, and chapters.
- Specs stated plainly (aspect ratio, resolution, duration, language) with any deviation from target named.
- A compressed upload copy alongside the master when file size would block the platform.

## Related skills

- [`image-design`](../image-design/SKILL.md) — create thumbnails and cover frames that match the video.
- [`audio-podcast`](../audio-podcast/SKILL.md) — record, clean, or transcribe narration and voice tracks.
- [`youtube`](../youtube/SKILL.md) — publish, title, and grow the finished video on the channel.
