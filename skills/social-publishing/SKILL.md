---
name: social-publishing
description: Use for posting or scheduling on Medium, Pinterest, Instagram, YouTube, X, LinkedIn, Facebook, Threads, Reddit, and similar platforms.
version: 2.0.0
license: MIT
---

# Social Media Publishing

One specific skill from the open-source **Awesome Muse Skills** library. Install only the skills you need, or install them all. System and safety instructions always outrank this file; the user's newest explicit instruction outranks an older routine.

## When to use

Use for posting or scheduling on any social platform, changing a profile, or verifying that scheduled content actually went live. Reach for it when platform, format, account, and placement must be exact — and when a blocked run leaves a ready-to-post package behind.

## Inputs to collect

- Exact platform(s) and account — only where the user said to post, nowhere extra.
- Format per platform: size, aspect ratio, duration, and file type the platform accepts.
- Complete post package: media, title, description or caption, hashtags, alt text, destination link.
- Timing: publish now or schedule, in whose timezone, and any standing publishing permission.
- Placement requirements: publication, board, list, or series it must appear in, and free versus paid state.
- Duplicate check: whether this content may already be live from an earlier or interrupted run.

## Workflow

1. Platform choices are exact: post only where the user said, in the format, size, and duration that platform rewards.
2. Before changing a profile, record what is already there and check the public signed-out view too.
3. Prepare every post completely before opening the platform: media in an accepted format, title, description, hashtags, alt text, destination, schedule time.
4. Verify live afterwards: a scheduled post is not done until it is live, placed in the right publication/board/list, approved where required, with correct free/paid state.
5. Originals only: recreate a reference's type, never download and re-upload a creator's media; check licences before using stock commercially.
6. Respect standing publishing permissions in their current form only; otherwise show the exact post and get approval first.
7. Check for duplicates before posting, especially after a blocked or interrupted run.
8. If the required browser/account is unavailable, save the finished post ready and name the missing piece plainly.

## Quality gate — before delivering

- [ ] Correct platform, account, and format
- [ ] Media format accepted by the platform
- [ ] Live URL and placement verified
- [ ] No duplicate post

## Pitfalls

- Announcing success from a schedule screen
- Posting to extra platforms unasked
- Huge master files that fail upload

## Deliverable

Live link(s) with verified placement, or a ready-to-post package plus the one missing step.

## Example prompts

```
Publish this on [platform] only: [media/content]. Prepare the full package first — caption, hashtags, alt text — show me the exact post for approval, then verify the live link and placement afterwards.
```

```
Schedule [number] posts on [platform] for [dates/times, timezone] using the content below. Confirm each is scheduled, then verify each one live after its time and report the links: [content].
```

```
Check whether my scheduled post "[title]" on [platform] actually went live in [publication/board/list] with the correct [free/paid] state. If it did not, tell me exactly what is missing.
```

## Output format

- Live link(s) verified on the platform, with placement and free/paid state confirmed.
- The exact caption, hashtags, and media that were posted — no silent changes.
- Or a ready-to-post package plus the one missing step (browser, account, or approval).
- Confirmation that no duplicate was created, especially after a blocked run.

## Related skills

- [`instagram`](../instagram/SKILL.md) — for Reels, carousels, and profile work specific to Instagram.
- [`youtube`](../youtube/SKILL.md) — for video and Shorts packaging, titles, and thumbnails.
- [`privacy-approvals`](../privacy-approvals/SKILL.md) — for approval and standing-permission boundaries before posting.
