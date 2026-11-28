# Ultra · cinematic-scroll-site

**Ultra is a free Claude skill that builds high-end cinematic scroll websites with AI video.** By Mosh, [MoshMo Studio](https://www.instagram.com/moshmo.studio/).

📖 **Read the full article:** https://mosh-mo.vercel.app/blog/ultra-cinematic-scroll-site

![Scroll demo](images/demo.gif)

*Scroll demo (English version). AI-generated visuals. [Watch the MP4](images/demo.mp4).*

A cinematic site opens on a "wow" video, and when you scroll it tells a story. The film moves forward and back with the scroll, as if you were dragging it by hand, and shows the whole journey: from the first idea to the moment the customer gets the result.

This skill builds a site like that with Claude. It researches the brand and the competitors, writes the story, generates the frames and transitions on [fal.ai](https://fal.ai), stitches them into one film and builds the page. No complex code, no animation software.

To show it in practice, I built a concept site for an LED and neon events company. It opens on a festival stage, then the scroll walks through a sketch, planning, soldering, cabling, pixels, testing and the night build, all the way to the crowd with their hands up.

![The 8 chapters](images/chapters.jpg)
*AI-generated visuals: the eight frames of the story, from the sketch to the crowd.*

> A site that tells a process sells better than a site that only shows a result. The customer sees how much work is behind the moment.

---

## 🧰 What you need

- **Claude** with this skill (install at the bottom). It researches, writes the prompts and builds the page.
- **A [fal.ai](https://fal.ai) account** for images and video. `fal-ai/nano-banana` for frames, `fal-ai/kling-video/v2.5-turbo/pro/image-to-video` for transitions (it takes a start frame and an end frame).
- **The business's existing site:** logo, colors, products, real projects. Everything that is not the film comes from there.
- **ffmpeg** to stitch the clips. Claude Code runs it for you.
- One evening. Most of the time is waiting for video.

---

## 🎬 The 8 steps

1. **Research the brand.** Claude reads the business's site and pulls the colors, logo, products and clients. Every color on the page comes from there.
2. **Scan the best competitors worldwide.** Leading studios like Moment Factory and UVA put the work at the center with very little UI. Takeaway: the work is the hero, not the design.
3. **Write an 8-chapter story.** Each chapter is one frame, and every pair of frames must connect with one camera move.
4. **Generate 8 frames in one style.** The same suffix on every prompt: cinematic still, deep blacks, one accent color from the brand. Approve the frames before spending anything on video.
5. **Generate 7 transitions.** Each is a 5-second clip from one frame to the next. The strongest one: zooming out from the pixels to the LED wall in an empty hall.
6. **Stitch one film.** 7 transitions become a 35-second film, encoded with a keyframe every 4 frames so the browser can seek back and forth without stalling.
7. **Build a page whose scroll drives the film.** The film sits fixed in the background and the scroll position picks the second on screen. A short text card for each chapter fades in over it, and a side rail shows where you are.
8. **Wrap it in wow and real content.** A looping opening video, a closing with more wow moments (a wedding, a conference), then the site itself: products, projects, clients, about and contact, all from the business's real site.

![Closing moments](images/finale.jpg)
*AI-generated visuals: the two closing moments, a wedding and a conference, each a looping video.*

**The principle:** AI makes the atmosphere. Facts, products and clients come only from the business.

---

## 💬 Prompts to copy

**Start (in Claude, with the skill):**
```
Build a cinematic scroll site for [business name] using the cinematic-scroll-site skill. Their site: [URL]. Start with brand and competitor research, then propose 8 chapters for the story.
```

**Frame (template):**
```
Cinematic film still, photorealistic. [what we see in this chapter]. Deep black shadows, single accent color ([brand hex]), ARRI Alexa look, no text, no logos.
```

**Transition between two frames (start frame + end frame):**
```
One continuous smooth camera move: [what happens on the way from the first frame to the second]. Cinematic, slow, seamless, no cuts.
```

**Looping wow video (same frame as start and end):**
```
Seamless loop: [what moves in the image]. Camera returns to the starting framing at the end. Cinematic, no cuts, no text.
```

---

## 💰 What it costs on fal.ai

The whole site is 11 images and 55 seconds of video. At current fal.ai prices:

| What | Count | Approx. cost |
| --- | --- | --- |
| Transitions, 5 s, Kling 2.5 Turbo Pro | 7 (35 s) | $2.45 |
| Opening loop, 10 s | 1 | $0.70 |
| Closing loops, 5 s | 2 | $0.70 |
| Frames, Nano Banana | 11 | $0.44 |
| **Total** | | **≈ $4.30** |

Prices change: check them on fal.ai before you start. Most of the cost is video, so approve the frames first.

---

## 🔎 The fine print

- **Label every AI image.** On the concept site the whole film is marked "AI-generated visuals". Projects and products are the business's own, from its site.
- **It is a concept.** I built it as a proposal, not as a commission. A site like this goes live only with the business's approval.
- **Scrolling is less smooth on phones.** Mobile browsers seek video less well. The fix: an image sequence instead of a film.
- **The page is heavy.** Several videos on one page. Play each one only when it is on screen.
- **Not every transition works on the first try.** Jumps between distant scenes are harder than zooms or pull-backs.

---

## ❓ FAQ

**Do I need to code?**
No. Claude writes the page and stitches the film. You approve frames and clips.

**Is it only for event companies?**
No. Any business with a process worth showing: coffee from bean to cup, furniture from sketch to living room, a house from foundations to keys.

**Can I use another video tool?**
Yes. You need one that takes a start frame and an end frame.

---

## 📥 Install

**[⬇️ Download the skill (zip)](cinematic-scroll-site.zip)** · or [read SKILL.md](skill/cinematic-scroll-site/SKILL.md)

**Claude Code:**
```bash
mkdir -p ~/.claude/skills && cd ~/.claude/skills && curl -L -o css.zip https://github.com/moshabdesign-bit/cinematic-scroll-site/raw/main/cinematic-scroll-site.zip && unzip -o css.zip && rm css.zip
```

**Claude on the web or app:** Settings → Skills → upload the zip.

> **Disclaimer:** this guide and skill are for learning. No results are promised, and tool prices may change. The company the concept site was built for is not affiliated with this article.

**Want a site like this for your business?** [WhatsApp me](https://wa.me/972506358824) · [@moshmo.studio](https://www.instagram.com/moshmo.studio/)
