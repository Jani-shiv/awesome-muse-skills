---
name: audio-podcast
description: Use for voice notes, narration, podcasts, briefings, transcription, and audio editing.
version: 2.0.0
license: MIT
---

# Audio, Voice, and Podcast

One specific skill from the open-source **Awesome Muse Skills** library. Install only the skills you need, or install them all. System and safety instructions always outrank this file; the user's newest explicit instruction outranks an older routine.

## When to use

Use this skill when the deliverable is sound: a voice note, narration, podcast episode, audio briefing, or a transcript of existing audio. It is the right choice when voice, language, pacing, and pronunciation need to be settled before generation, and when published audio needs titles, chapters, and transcripts.

## Inputs to collect

- Purpose and platform: private voice note, podcast episode, briefing, or narration for video.
- Voice, language, pace, tone, and target length, plus correct pronunciation of names and terms.
- The script or source text, or the recording to transcribe with any speaker labels needed.
- Required format and quality, and whether transcript, captions, chapters, or show notes are needed.
- Any words or passages likely to be unclear in a recording, so uncertainty can be labelled rather than guessed.

## Workflow

1. Lock voice, language, pace, length, and format before generating; match the audience and platform.
2. Script for the ear: short sentences, signposting, numbers spoken clearly.
3. Verify the audio file: duration, loudness, no clipping, correct language/pronunciation of names.
4. Provide transcript/captions and episode title/description/chapters for published audio.
5. Transcribe in bounded chunks and resume interrupted work without starting over; label uncertain words instead of guessing.

## Quality gate — before delivering

- [ ] Audio listened to or waveform/duration checked
- [ ] Transcript included where useful
- [ ] Names pronounced correctly

## Pitfalls

- Delivering unheard audio
- Guessing unclear transcript words

## Deliverable

Audio file attached with duration, transcript, and publishing notes.

## Example prompts

```
Turn this text [paste text] into a [duration] voice note in [language] with a [warm/clear/energetic] voice at a natural pace. Pronounce [names/terms] as [phonetic guide] and attach the audio with a transcript.
```

```
Produce a podcast episode from this outline [paste outline]: script written for the ear, [duration] target, episode title, description, chapters with timestamps, and a full transcript.
```

```
Transcribe this recording [attach file] in [language]. Label speakers as [Speaker 1/Speaker 2], mark uncertain words instead of guessing, and return a clean transcript plus a short summary of decisions.
```

## Output format

- The audio file attached, with duration, language, and format stated.
- A transcript or captions where useful, with uncertain words clearly labelled.
- For published audio: episode title, description, and chapters ready to paste into the platform.
- A quality note confirming the audio was checked for loudness, clipping, and pronunciation.

## Related skills

- [`video-animation`](../video-animation/SKILL.md) — add narration and voice tracks to a finished video package.
- [`writing-blogging`](../writing-blogging/SKILL.md) — turn episode transcripts into articles and show notes.
- [`public-speaking`](../public-speaking/SKILL.md) — prepare scripts and delivery for talks, pitches, and presentations.
