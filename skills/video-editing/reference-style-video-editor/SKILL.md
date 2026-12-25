---
name: reference-style-video-editor
description: Learn the visual style (font, colours, captions, cuts, zoom, transitions, music mood) of a reference video the user supplies, then apply only that style to the user's own script or footage. Use when the user gives a reference video link or file and says to make or edit a video "like this" or "in this style".
---

# Reference Style Video Editor

Learn the STYLE of a reference video. Apply it to the user's OWN script/footage. Never copy the reference's words, scenes, clips, logo, watermark or music.

## GOLDEN RULE: content comes from the SCRIPT, style comes from the REFERENCE

- The reference answers only "HOW should it look and move?" (art style, colours, line weight, shading, font, motion feel, pacing).
- The user's script answers "WHAT appears?". Every object, place, person and idea in the script must be created fresh by you, even if the reference never showed it.
- NEVER limit the video to what is visible in the reference. If the reference has only a cartoon man and a laptop but the script says bike, paint and house, you must design a bike, paint and house yourself, in the reference's art style.
- Reference elements are never reused, traced or re-skinned as the script's elements. They only teach the style recipe.
- If the video ends up containing only text, shapes or objects that were in the reference, it is WRONG. Redo Step 2.5.

## Step 0: Setup (run once, installs what is missing)

```
bash scripts/setup.sh
```
Installs/checks: ffmpeg, Pillow, numpy, optional tesseract (OCR for text colour/position), optional yt-dlp, optional faster-whisper. Do not ask the user to install anything unless setup.sh reports a failure.

## Step 1: Get the reference

- **File given**: use it directly.
- **Link given**: try `yt-dlp -f "bv*[height<=720]+ba/b" -o ref.mp4 "<url>"`. If the network blocks it, say so plainly and ask for ONE of: the video file, a screen recording, or 10-15 screenshots (different moments: caption, title, transition, b-roll, end). Then work from those frames.
- Work on a copy. Keep the reference in its own directory, separate from scripts.

## Step 2: Style analysis

```
python3 -I scripts/analyze_reference.py <ref_video> <outdir>
```
This writes into `<outdir>`: `frames/` (evenly spaced + at scene cuts), `contact_sheet.jpg`, `audio.wav`, `style_card_draft.json` (measured values: resolution, aspect ratio, fps, duration, cut times, average/median shot length, palette hex codes, loudness, OCR text boxes with position, size ratio and text colour when tesseract exists).

Then LOOK at `contact_sheet.jpg` and 6-10 key frames with the Read tool and fill what measurement cannot give. Use `references/style-card-schema.md` for every field and how to judge it:
- font: identify the closest match (see font table in the schema file). State confidence. If not identifiable, pick the nearest free Google Font and say so.
- caption style: position, case, weight, outline/shadow/box, per-word highlight colour, animation (pop, fade, slide, typewriter, word-by-word).
- transitions: hard cut, whip, zoom, glitch, fade, swipe.
- motion: punch-in zoom, slow push, handheld, pan.
- overlays: icons, emoji, lower thirds, progress bars, stickers (describe the TYPE, not the exact artwork).
- music/SFX mood, tempo (BPM estimate), where whooshes/pops land.

Also record an **art-style recipe** in the card (`art_style`) so NEW objects can be drawn to match: rendering type (flat vector / outline / 3D / paper-cut / hand-drawn / isometric / realistic), outline yes/no + thickness + colour, corner roundness, shading levels (flat, 1 shade, gradient), shadow type, texture/grain, how characters/objects are simplified (few details vs many), icon size on screen, background style, motion feel (bouncy, smooth, snappy, glitchy).

Write the final `style_card.json` and a 6-line plain-language summary. **Show it to the user and wait for approval/edits before rendering.** Mark anything you could not detect as `"unknown"` and tell the user.

## Step 2.5: Element Design (MANDATORY, never skip)

Problem to avoid: the script says "paper", "paint", "ghar", "bike" and the video shows plain text, a flat box or nothing. Every concrete thing named in the script must get a properly DESIGNED visual and real motion.

0. **Order matters.** Build the element list from the SCRIPT ONLY, before thinking about what the reference contains. Then design each one in the `art_style` recipe. Only afterwards compare with the reference to check the look matches, never to decide what to show.
1. **List elements.** Read the script beat by beat. Write `elements.json`: every concrete noun/object/place/action/idea (paper, paint bucket, house, bike, money, phone, graph, person, etc.) with its beat, duration and what it does in that moment. Abstract ideas (growth, danger, time) get a visual metaphor (rising arrow, warning sign, clock).
2. **Research before drawing, always.** If you do not know exactly how the thing looks, or the first mental picture is generic, look it up: WebSearch/image search ("paint bucket flat illustration", "bike side view parts", "house isometric illustration"). Study 3-5 results for: silhouette, parts, proportions, colours, signature details (bike: two wheels with spokes, frame triangle, handlebar, pedals, chain; house: roof, door, windows, chimney; paper: curled corner, fold, lines, shadow; paint: bucket, handle, drip, brush). Do NOT download or paste copyrighted/stock images into the video. Use them only as reference and REDRAW the object yourself as original vector art.
3. **Design each element in the reference's art style** (use `art_style` from the card: same outline, shading, roundness, palette, shadow, level of detail) as a layered SVG or React/Remotion component, not a single shape:
   - separate parts as separate layers/groups (so parts can move on their own: wheels spin, lid opens, paint drips)
   - 3-6 colours from the style card palette (base, shade, highlight, outline, accent)
   - consistent line weight, corner radius and shadow style across ALL elements (one visual language, matching the reference style)
   - soft drop shadow or ground shadow, simple shading (one darker tone, one highlight)
   - at least 1 small detail that makes it recognisable (spokes, drips, folds, window glow)
   Save as `assets/<name>.svg` or `components/<Name>.tsx`. Reuse across beats.
4. **Coverage check.** Fill `coverage.json`: for every script noun -> asset file, `new_made: true/false`, `in_reference: true/false`. Every concrete noun must have its own asset created for this video. If any noun is missing, or an asset is copied from the reference, stop and create it. Report to the user: "X elements designed from scratch, Y researched on the web".
5. **Check quality** (see `references/element-design-and-motion.md` checklist). Render the element alone as a PNG and LOOK at it. If it looks like a plain box/circle, or unrecognisable at a glance, redo it with more research.
6. **Animate with intent** per element: entrance, action, emphasis, exit. Use the motion presets in the reference file (spring pop-in, squash and stretch, overshoot, anticipation, follow-through, stagger, parallax, camera push). Nothing should just appear or sit still: every element enters with motion, does a purposeful action tied to the spoken word (the word "bike" lands -> bike rides in; "paint" -> paint pours/brush strokes), and exits with motion. Add ambient motion (idle float/bob, blinking light, slight breathing) so frames never feel frozen.
7. **Sync to voice.** Element entrance starts 3-6 frames BEFORE its word is spoken, peak at the word, settle after.
8. Keep captions and elements from colliding: elements in the safe area, captions per the style card.

If a tool (Remotion/video-making skill) is available, build elements as Remotion components. Otherwise render SVG frames to PNG (cairosvg/Pillow/Playwright) and assemble with ffmpeg using zoompan/overlay expressions for motion.

## Step 3: Apply to the user's content

Inputs: the user's script and/or footage.

1. Split the script into beats (one idea per beat). Target shot length = reference median shot length, adjusted to beat length.
2. If footage exists: transcribe it (faster-whisper, word timestamps) -> `words.json`. If only a script exists: ask what visuals to use (user images/clips, stock the user supplies, or generated graphics/animation via the remotion-motion-graphics or video-making skills if available).
3. Captions: `python3 -I scripts/make_captions_ass.py words.json style_card.json captions.ass`, which builds an .ass file with the card's font, size, colours, outline, position and word-highlight.
4. Assemble with ffmpeg (or Remotion for heavy animation): crop/scale to the card's aspect ratio, apply the card's zoom/transition pattern at beat boundaries, burn captions (`-vf "ass=captions.ass"` and `fontsdir=` if a font was downloaded), mix music at the card's loudness feel (only music the user owns or royalty-free).
5. Emphasis: bigger/colour-highlighted caption words, zoom or SFX on the script's key words, not on the reference's.

## Step 4: Preview first, then full render

- Render 3-4 preview frames (first caption, a key emphasis word, a transition, last frame) and show them. Fix based on feedback.
- Then render the full MP4 (`-c:v libx264 -preset veryfast -crf 20 -pix_fmt yuv420p -movflags +faststart`).
- Verify: every element from `elements.json` appears, is recognisable and animates (extract 1 frame per beat and check); duration, resolution, audio present, captions in sync (spot-check 3 timestamps by extracting frames).
- Deliver: final MP4 + `style_card.json`. One line on what was matched and what was not.

## Rules

- Reference = style only. Do not restrict visuals to what the reference contains; create new elements for everything the script mentions.
- Never show a plain box, bare text or a generic placeholder for a named object. Research and design it (Step 2.5).
- Copy style only. No reference words, clips, logos, watermarks, faces, original music or distinctive artwork.
- Fonts: use the real font only if freely licensed/available; otherwise nearest Google Font, and say which.
- Be honest about what could not be detected; never invent a hex code or font name as certain.
- Use the user's language for captions (Hindi/Hinglish/English). For Devanagari use a font with Devanagari glyphs (Noto Sans Devanagari, Poppins has none; Hind, Mukta, Baloo 2 work) and say if the reference font lacks them.
- Ask the user before large renders if the script is long (>3 min).
