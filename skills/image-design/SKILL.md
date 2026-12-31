---
name: image-design
description: Use for cover images, thumbnails, posters, logos, social graphics, and photo editing or generation.
version: 2.0.0
license: MIT
---

# Image and Design

One specific skill from the open-source **Awesome Muse Skills** library. Install only the skills you need, or install them all. System and safety instructions always outrank this file; the user's newest explicit instruction outranks an older routine.

## When to use

Use this skill when you need a finished visual for a specific destination — a cover, thumbnail, poster, logo, or social graphic — or need an existing photo edited or resized. It is especially useful when exact dimensions, readable text, or a consistent series style matter more than a quick decorative image.

## Inputs to collect

- Destination platform and placement, with exact dimensions, aspect ratio, and accepted file formats.
- Purpose and audience: what the viewer should notice first and what action the image should prompt.
- Exact text to appear on the image (kept short), plus brand colours, fonts, or logo files if any.
- Style reference or description, and whether the series should vary in look or stay visually consistent.
- Source photos or assets to use, their licence status, and any elements that must not appear.

## Workflow

1. Lock the spec: platform, dimensions/aspect, style, text on image, brand colours, file format the destination accepts.
2. Full-bleed and cinematic when the platform rewards it; no accidental frames, watermarks, or blurred filler unless requested.
3. Text on images: few words, large, high contrast, no overlapping labels; check at thumbnail size.
4. Vary styles across a series instead of repeating one look; keep a recognisable thread.
5. Verify the actual file format and dimensions before upload; convert formats the platform rejects.
6. Originals only; check licences before commercial use of stock or fonts.

## Quality gate — before delivering

- [ ] Exact dimensions and accepted format
- [ ] Readable at small size
- [ ] No overlapping or clipped text
- [ ] File shown in the delivery message

## Pitfalls

- Decorative visuals that explain nothing
- Tiny text nobody can read on a phone

## Deliverable

Finished image(s) shown, with dimensions/format and where they will be used.

## Example prompts

```
Design a YouTube thumbnail at 1280x720 for a video titled [title]. Use the text [3-4 words] in large high-contrast type, a [style] background, and make sure it stays readable at small size on a phone.
```

```
Create a cover image for an article about [topic] sized [dimensions] for [platform]. Style: [photographic/illustrated/minimal], colours [palette], no text on the image, delivered as [JPG/PNG].
```

```
Make a set of [number] social graphics for [campaign] at [dimensions]. Keep one recognisable thread across the set but vary composition and colour so they do not look like repeats.
```

## Output format

- Finished image file(s) shown in the delivery message, not just described.
- Dimensions, aspect ratio, and file format stated for each image, matched to the destination.
- A note on where each image will be used and any licence or source information for stock or fonts.
- Text checked for spelling, contrast, and readability at thumbnail size, with no overlapping or clipped labels.

## Related skills

- [`video-animation`](../video-animation/SKILL.md) — pair thumbnails and covers with the video package they promote.
- [`social-publishing`](../social-publishing/SKILL.md) — schedule and publish the finished graphics with captions.
- [`writing-blogging`](../writing-blogging/SKILL.md) — match cover imagery to the article it introduces.
