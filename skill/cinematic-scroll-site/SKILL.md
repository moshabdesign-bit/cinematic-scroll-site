---
name: cinematic-scroll-site
description: Use when building a high-end cinematic scroll website for a real business, where a pre-rendered AI film scrubs with the scroll and tells the business's process from first idea to final result. Uses fal.ai for images and video. Covers brand research, competitor scan, keyframes, video transitions, stitching and the scroll page. By Mosh, MoshMo Studio.
---

# cinematic-scroll-site

A site that tells a process sells better than a site that only shows a result. This skill builds one: a looping "wow" video on load, then a film that moves forward and back with the scroll, from the first sketch to the final moment, then the business's real content.

## 0. Ground rules

- AI makes the atmosphere. Facts come only from the business: products, specs, projects, clients, reviews, team, contact. Never invent numbers or clients.
- Label every AI image or video on the page ("AI-generated visuals").
- A concept for a business that did not order it says so in the footer, and is not published under their name without their approval.
- Quote every paid generation to the person first, with its cost. Get images approved before any video is made.

## 1. Research (free)

1. Read the business's site: logo, exact colors, fonts, products with specs, real project photos, clients, reviews, team, contact details, every nav section.
2. Scan 3-5 of the best competitors worldwide. One line on what each does well. Decide the one thing this site leads with.
3. Check the plan: colors from the brand, a headline that says what + for whom, one primary button, no invented stats.

## 2. Story (free)

Write 8 chapters that walk the business's real process, from idea to result. A short headline + one line each. Each chapter is ONE frame; each pair of neighbouring frames must connect with ONE camera move (push in, pull back, crane, rack focus). Prefer transitions that zoom in or pull back: they work far more often than jumps between unrelated scenes.

Add one "wow" opening (the peak moment, as a seamless loop) and 1-3 closing "wow" moments (other kinds of events or results).

## 3. Frames on fal.ai (cheap: show and approve)

Model: `fal-ai/nano-banana` (about $0.04 per image), 16:9. Same suffix on every prompt so they read as one film:

`Cinematic film still, photorealistic. <scene>. Deep black shadows, single accent color (<brand hex>), ARRI Alexa look, no text, no logos.`

Show all frames as one grid. Wait for approval. Replace any frame on request.

## 4. Video on fal.ai (the main cost: quote first)

Model: `fal-ai/kling-video/v2.5-turbo/pro/image-to-video` (about $0.07 per second). It takes `image_url` (start) and `tail_image_url` (end).

- Transitions: start = chapter N, end = chapter N+1, `duration: "5"`. Prompt: `One continuous smooth camera move: <what happens>. Cinematic, slow, seamless, no cuts.`
- Loops (opening and closings): start = end = the same image. Prompt: `Seamless loop: <what moves>. Camera returns to the starting framing at the end.` Opening: `duration: "10"`.

Typical budget: 11 images + 55 seconds of video ≈ $4.30 at current fal prices. Check prices before quoting.

## 5. Stitch

Trim each transition to exactly 5 s, scale to 1280x720, 24 fps, concat, and encode H.264 with a keyframe every 4 frames so seeking is smooth:

`ffmpeg ... concat=n=7:v=1:a=0 ... -c:v libx264 -crf 27 -g 4 -keyint_min 4 -sc_threshold 0 -pix_fmt yuv420p -movflags +faststart -an film.mp4`

Keep it under 15 MB. Encode the loops separately (1080p opening, smaller closings).

## 6. The page

- Hero: full-screen looping video (muted, autoplay, playsinline, poster), headline, one button, "scroll" cue.
- Film: a fixed full-screen `<video>`, fetched as a blob so seeking is local. Scroll progress between the first and last chapter maps to `currentTime`, eased with a lerp in `requestAnimationFrame`. Chapter text cards fade in over it; a side rail shows the active chapter and jumps on click. Show the chapter's still until the video is ready.
- Closings: looping videos that play only while on screen (IntersectionObserver).
- Then every section the business's real site has, with their real content.
- Works at phone width; respects `prefers-reduced-motion`; a form that cannot send says so.

## 7. Hand-off

Give the link, the total cost, what is AI and what is real, and the known limits (phone scrubbing is less smooth; several videos make the page heavy).
