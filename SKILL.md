---
name: bangla-evidence-documentary
description: Create, script, and render slow-paced Bangla documentary videos (history, finance, science, mystery) using 2D stick-figure and minimalist dark 2D scene animation (Beanie Survives visual style) with real documentary storytelling, exact JSON-synced Bengali captions, and low-RAM Android HyperFrames rendering. Use whenever the user asks to write a Bangla documentary script, design 2D animated documentary scenes, or render a documentary video without stock footage.
---
# Bangla Evidence Documentary

A production workflow for creating slow-paced, real-world Bangla documentaries (history, business scandals, science, true mysteries) using 2D stick-figure and minimalist dark 2D scene animation instead of stock footage or static black slides.

## When to Use

- Scripting a Bangla documentary (short demo or long-form 5 to 25+ minute video) on real historical, financial, or mystery topics.
- Building full-screen 2D stick-figure and minimalist SVG/HTML animated scenes in HyperFrames (`1920x1080`, `16:9`) without random stock video.
- Syncing ElevenLabs Bengali voiceovers with a companion `.json` timestamp file and rendering reliably on low-RAM Android devices.

## 1. Real Documentary Script and Pacing

- **Real Facts Only:** Tell real-world documentary stories (never fictional zombie or fantasy plots) and verify every on-screen number, date, and market-cap figure against real historical facts.
- **Cold Open (0:00 to 0:25):** Start in the middle of the climax, crisis, or contradiction. Skip greetings or channel intros.
- **Rewind and Deliberate Pacing:** Follow the hook with a sharp question ("Kintu kibhabe?" or "Asol ghotona ki?"), rewind to the origin, and insert pauses (`...` or line breaks) after heavy facts so the narration never feels rushed.
- **Mental Anchors:** Translate huge numbers or technical mechanics into everyday analogies rather than leaving raw statistics unexplained.
- **Chapter Beats and Twist:** Shift narrative beats every 2 to 3 minutes, and challenge the obvious assumption around the 65-75% mark before revealing the deeper truth.

## 2. 2D Stick-Figure Visual Style, Lighting, and Clarity

- **Full-Screen 2D Animated Scenes:** Build atmospheric, dark minimalist 2D vector (SVG/CSS) environments (offices, boardrooms, streets, cutaway buildings, trading floors, cars, maps) with expressive 2D stick-figure or silhouette characters acting out the documentary events.
- **Lighting and Contrast (Never Pitch-Black):** Never use pure pitch-black `#000000` backgrounds that swallow details on low-brightness phone screens. Use deep midnight-slate tones (`#101520` to `#182030`), add soft radial spotlights behind focal subjects, and give every stick figure, vehicle, and prop crisp `1.5px-2.5px` light or gold rim-outlines so every detail reads clearly.
- **Keep Scenes Moving:** Change camera framing, pan/zoom, or character poses every 3 to 5 seconds so frames feel alive like a 2D animated film rather than a static presentation.
- **Evidence Overlays Inside Scenes:** Place dated newspaper clippings, highlighted document excerpts, or compact charts inside the 2D scene only when proving a specific fact. Never leave an entire scene as a plain black background with PowerPoint boxes.
- **Typography:** Use `Bebas Neue` and `Inter` for clean dates, chapter titles, and numeric callouts, with generous top/side padding so headers never clip at screen edges.

## 3. Exact Audio and JSON Caption Sync

- **JSON-Driven Bengali Captions:** Always read word or line `start` and `end` timestamps directly from the companion `.json` file (e.g., in `/sdcard/dc_asseste/`). Never guess or paraphrase spoken words.
- **Caption Styling:** Bundle `Hind Siliguri` locally (zero missing Bengali glyphs) and render a single bottom caption line synced verbatim to the audio, highlighting key terms and numbers in gold or teal.
- **Audible Dark Audio Mix:** Keep ElevenLabs VO at `~ -14 LUFS`. Mix 100% CC0 human-composed dark documentary BGM at `-12 dB` relative (audible on phone speakers, never buried at `-18 dB` and never synthesized FFmpeg tones).
- **Ambience and SFX:** Layer subtle scene ambience (rain, ticking clock, office hum, paper rustle) with varied soft transition SFX.

## 4. Android Low-RAM HyperFrames Render Rules

- **Sandbox and Permissions:** Set `HYPERFRAMES_CHROME_SANDBOX=0` with software-GL, and apply `chmod go-w` on the app files directory if HyperFrames cache-guard blocks startup.
- **8-Second Segmented Rendering:** Never render 30+ second timelines in a single Chrome pass on 3 to 4 GB RAM phones (it silently OOMs around 45%). Render in **8-second segments** (`0-8`, `8-16`, etc.) inside **blocking shell calls** (never detached `setsid` across turns, which gets killed on new messages).
- **Concat and Export:** Join segments cleanly with `ffmpeg concat` and copy the final `.mp4` directly to `/sdcard/Download/`.