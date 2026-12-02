# Lesson Video Pipeline

A workflow that turns written course lessons into short, captioned study videos, built while completing the **Claude 101** course on Claude Academy.

## Problem

Reading long lesson text is slow for me, and I retain more from video. I wanted a repeatable way to get one short video per lesson, so I could move through the remaining chapters faster.

## Approach

```
Lesson text  ->  Key points  ->  Scene script  ->  Captioned video (silent)  ->  Review
```

1. **Input:** the lesson content, which I provide myself for personal study.
2. **Condense:** extract the key points and structure them into a short scene-by-scene script.
3. **Render:** produce a silent video with on-screen captions, around 5 to 6 minutes per lesson.
4. **Review:** I watch it, check it against the lesson, and request fixes.

Design choices:

- **Silent with captions:** quick to watch anywhere and easy to skim or pause.
- **One video per lesson:** small, predictable units, starting from the lesson I had reached in the course.
- **Consistent look:** the same layout and caption style across all lessons.

Details: [docs/process.md](docs/process.md)

## Scope and content

This repository contains the **method and tooling notes only**. The course lessons and the videos made from them are Anthropic course material and are not redistributed here. The pipeline is meant for personal study.

## Tech

Claude, video generation tooling, captions.

## Demo

> Add a short clip or screenshots of an original sample here (for example a video made from your own notes, not course material).

## What I learned

- Splitting the work into "condense" and "render" makes each step easy to check.
- Fixed duration and style keep the output consistent across many lessons.
- Reviewing against the source text catches condensing errors early.
