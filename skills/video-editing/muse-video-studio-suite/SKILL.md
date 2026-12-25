---
name: "muse-video-studio-suite"
description: "Unified AI Film & Video Production Router Skill for Muse AI, Claude Code, and Codex — combining 6 open-source video skills (Cinematic Shorts, Animated Short Films, Virtual Film Crew, Stickman 16-Style Director, 205 Viral Prompts Library, and Hand-Drawn Explainers) with Dual-Anchor Continuity Lock, Viral Hook Deconstruction, and WAV-First Audio Mastering."
---

# Muse Video Studio Suite — Unified 6-in-1 AI Video Production Skill

## Purpose
Solve the three biggest failure modes of short-form AI video generation (**10-second clip limits, character face/style drift across cuts, and disconnected audio/shots**) by routing every request through the right specialized workflow and enforcing **8 Production Continuity Rules**.

## 1. Workflow Router (Select by Project Type)

| Track | Best For | Upstream Reference Skill | Core Technique |
|---|---|---|---|
| **① Cinematic Shorts** | Realistic 9:16 / 16:9 POV, lifestyle, wuxia, symmetric cinema | `masonmosen/muse-video-prompt-skill` | **6-Part Timed-Beat Prompt** (`0-2s / 2-5s / 5-10s`) + `resume_from_snapshot_id` + frame extraction QA |
| **② Animated Short Films** | 2D/3D Pixar/Disney-style narrative shorts (30s–90s) | `sonlovinbot-team/Muse-animated-short-film` | **8-Stage Pipeline**: Character turnaround sheets -> Story Bible -> Match-cut Keyframes `K1..K(N+1)` -> Mega Prompts |
| **③ Commercial Ads & Film Crew** | Brand commercials, product macro shots, sci-fi trailers | `LuoJiangYong/muse-video-skill` | **6-Role Virtual Crew** (Director, Writer, DP, Art, VFX, Sound) + 38 benchmark film/ad cases + multi-model compiler |
| **④ Stickman Shorts (16 Styles)** | Viral storytime, horror/warm narratives, comedy & myth explainers | `CryptoYuyyy02/stickman-video-director` | **Dual Engine**: `A1–A8` Model Engine (Rubber Hose, Ghibli, Modern Story) & `B1–B8` Code Engine + **Viral 5-Beat Script** |
| **⑤ Viral Prompt Library & Remix** | Finding proven hooks, camera moves, and beat-cut templates | `apimodels/muse-video-prompts` | **205 Real-World Prompts** across 13 categories (Multi-shot beat cuts, POV, Vlog, Dance, Period/CG) + Viral Hook Deconstructor |
| **⑥ Hand-Drawn Explainers** | Article/topic -> whiteboard & stroke-by-stroke narrated explainers | `threerocks/sweety-handdraw-video` | **21 Hand-Drawn Styles** + voice-first timestamp pacing + stroke-order local Python/FFmpeg rendering (Claude Code / Codex) |

See `references/six-skills-directory.md` for full architecture comparisons and `references/prompt-templates.md` for copy-paste prompt contracts.

---

## 2. The 8 High-Leverage Production Rules (Enforced on Every Multi-Clip Build)

1. **Dual-Anchor + Snapshot Continuity Lock (`Zero Style Drift`)**:
   - Generate a master character/style reference sheet first and pre-crop to the exact target aspect ratio (`720x1280` for `9:16` or `1280x720` for `16:9`).
   - On every clip $N \ge 2$, pass **both** `[1] master_ref.jpg` + `[2] clip_(N-1) last frame (t=9.0s)` (or chain `resume_from_snapshot_id`) and **reuse the character description block word-for-word**. Never paraphrase character descriptions between clips.
2. **ASCII-Only Reference Filenames & Image-First Ordering**:
   - Reference image filenames MUST be pure ASCII (`ref_9x16.jpg`, never non-ASCII characters, which cause upstream HTTP `400 Bad Request`).
   - Always pass `{kind: "image"}` items **before** `{kind: "text"}` in multimodal calls.
3. **Pre-Crop Aspect Ratio Lock Before Clip 1**:
   - 1:1 square reference images (`1600x1600`) force square `960x960` video output if passed uncropped. Run `python3 bin/muse_studio.py crop-ref --input raw.webp --aspect 9:16 --output ref_9x16.jpg` before Clip 1.
4. **10-Second Beat Budgeting & `18–25 Word` Narration Rule**:
   - Built-in video models cap at `~10.0s` per clip (writing a 15s–30s timeline inside one prompt compresses the action).
   - Keep spoken dialogue/narration strictly within **18–25 English words** (or **50–58 CJK characters**) per 10s clip (`~8.5s` speech + `1.5s` breathing room) so audio never clips at `t=9.9s`.
5. **Explicit Lip-Sync & End-of-Clip Facial State Lock**:
   - **Narrator-Only**: `"off-screen narrator starting at 0.0s; characters react visually and never lip-sync the narrator."`
   - **On-Camera Dialogue**: `"ONLY [Speaker] moves their lips; all other characters keep mouths closed; hold expression through t=10.0s."`
6. **Strong Negative Constraints Block**:
   - Place critical exclusions in a dedicated `Restrictions / Avoid:` block (e.g., `"Strict first-person POV: camera operator's head/shoulders NEVER enter frame; no morphing hands, no extra fingers, no text watermarks, no face drift"`).
7. **Frame-Extraction Verification (`bin/extract_frames.py`)**:
   - Extract 4–6 evenly spaced frames per segment after generation (`python3 bin/extract_frames.py clip1.mp4 4`) to verify prompt adherence, character consistency, and boundary transitions before final delivery.
8. **WAV-First Loudnorm (`-16 LUFS`) + `+faststart` Mastering**:
   - Decode segment audio streams to `.wav`, normalize to `-16 LUFS` (`TP=-1.5, LRA=11`), verify matching video dimensions with `ffprobe`, and mux with `-c:v libx264 -pix_fmt yuv420p -movflags +faststart` (`python3 bin/muse_studio.py stitch`).

---

## 3. Viral Video Deconstruction -> Original Prompt Pipeline

When asked to **"find/analyze a viral video and recreate its hook/pacing in Muse AI"**:
1. **Discover / Intake**: Use social trend tools or inspect an authorized reference clip (see `references/viral-to-muse-workflow.md`).
2. **Extract Beat Skeleton**: Run `python3 bin/muse_studio.py deconstruct --input reference.mp4 --output-dir out/study` to sample frames and generate a timestamped **Viral 5-Beat / 6-Part Prompt Contract** (`0–2s Cold Hook`, `2–5s Rule/Escalation`, `5–8s Twist`, `8–10s Loop Payoff`).
3. **Compile Original Prompt**: Replace all source-specific identities/brands with original characters and compile via `python3 bin/muse_studio.py compile-prompt`.
