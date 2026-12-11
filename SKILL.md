---
name: bangla-evidence-documentary
description: Create, script, and render slow-paced, evidence-first Bangla documentary videos inspired by Dhruv Rathee's storytelling and visual proof style using HyperFrames without random stock footage. Use whenever the user asks to write a Bangla documentary script, plan documentary visuals, design HyperFrames scenes, or build a long-form history, finance, science, or mystery video.
---
# Bangla Evidence Documentary

A production workflow for scripting, designing, and rendering slow-paced, high-retention Bangla documentary videos in HyperFrames. Replaces generic stock footage with primary visual proof, custom HTML/CSS evidence cards, and deliberate storytelling pacing.

## When to Use

- Writing a Bangla documentary script (short 1-minute demo or long-form 5 to 25+ minute video) on history, finance, science, aviation, or mystery topics.
- Building HyperFrames compositions (`1920x1080`, `16:9`) without random stock video clips.
- Syncing ElevenLabs Bengali voiceovers with `Hind Siliguri` captions, CC0 background music, and varied transition SFX.

## 1. Script and Pacing Rules (Dhruv Rathee Formula)

- **Cold Open (0:00 to 0:25):** Start directly in the middle of the climax, shocking contradiction, or crisis. Never open with greetings or "Today we will learn about..." intros.
- **Rewind Transition:** Follow the hook with a sharp question ("Kintu kibhabe?" / "Asol ghotona ki?") and rewind to the origin of the story.
- **Breathing Room (No Rushing):** Keep narration calm and unhurried. Insert intentional pauses (`...` or paragraph breaks) in the voiceover script after heavy facts so viewers can absorb the context.
- **Mental Anchors:** Translate huge numbers or complex technical failures into everyday comparisons (e.g., time scales or familiar objects) rather than leaving raw numbers unexplained.
- **Chapter Beats and Mid-Video Twist:** Introduce a clear narrative shift every 2 to 3 minutes (or every scene beat in shorter demos), and challenge the obvious assumption around the 65-75% mark before revealing the deeper truth.

## 2. Evidence-First Visual Rules (No Random Stock)

Never auto-fill scenes with generic or off-brand stock videos. Build every scene from verifiable visual layers:

- **Subject-Accurate Primary Photos (Public Domain / CC0):** Source real historical or exact-match photos (e.g., Wikimedia Commons) and apply slow, subtle Ken Burns zoom/pan motion. Verify the subject matches the script (never substitute a different car model, city, or era).
- **Newspaper Cutting Cards:** Create crisp HTML/CSS newspaper clipping overlays with publication mastheads, dates, headlines, and key sentences highlighted in yellow.
- **Document and Report Highlights:** Render court judgments, financial filings, or official memos as clean dark-mode or paper cards with animated yellow marker highlights on the exact quoted line.
- **Maps and Timelines:** Use clean SVG/HTML route maps, location pins, and chronological timeline bars to anchor where and when events happen.
- **Animated Data and Number Callouts:** Display large, high-contrast numbers, percentages, and animated bar or line charts whenever financial figures, dates, or statistics are spoken.

## 3. HyperFrames Typography and Captions

- **Canvas:** `1920x1080` (`16:9`), 30fps, clean dark cinematic aesthetic with subtle vignette.
- **English / Numeric Display Titles:** Use `Bebas Neue` and `Inter` for bold dates, chapter headers, and chart labels.
- **Bengali Captions:** Use `Hind Siliguri` bundled locally (verify zero missing Bengali glyphs). Render as a clean single line at the bottom, synced word-for-word to the actual spoken voiceover audio, highlighting key terms and numbers in gold or teal.

## 4. Audio and Copyright Safety (100% CC0)

- **Voiceover:** Use the user's ElevenLabs Bengali voiceover (`~ -14 LUFS`) as the master timing reference. Match scene durations and transitions strictly to the voiceover timestamps.
- **Background Music:** Use only 100% copyright-free (CC0), human-composed dark documentary tracks mixed softly underneath (`~ -18 dB` relative, with smooth fade-in/fade-out). Never use harsh synthesized FFmpeg tones.
- **Per-Transition SFX:** Pair scene changes and data reveals with varied, subtle sound effects (soft sub-bass drop, airy whoosh, data/ticker clicks, muted impact) rather than repeating one loud effect.

## 5. Pre-Render Verification Checklist

Before finalizing any render, verify:

1. **Visual Accuracy:** Every photo and card matches the exact entity, year, and claim in the script.
2. **Caption Sync:** On-screen Bengali captions match the spoken ElevenLabs audio verbatim with no overlapping lines or missing glyphs.
3. **Pacing Check:** No rushed transitions; at least 0.5 seconds of breathing room around major scene shifts.
4. **Copyright Check:** Every external image and audio track is verified CC0 / Public Domain or custom-generated in HTML/CSS/SVG.
