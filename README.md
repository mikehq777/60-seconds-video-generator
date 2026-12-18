# AI Video Creator Workflow

A scripted, AI-friendly workflow for making **1-minute vertical explainer videos** (YouTube Shorts, TikTok, Reels): 2D stick-figure characters animated inside detailed 3D sets, a cloned narrator voice, one-word captions and an animated subscribe end card.

Everything is plain Markdown, so you can hand it to any AI assistant (ChatGPT, Claude, Gemini, a local model) and have it plan, script and build a video with you.

## 🎬 Demo videos

See finished videos made with this workflow: **[youtube.com/@storyinjust1minute](https://www.youtube.com/@storyinjust1minute)**


https://github.com/user-attachments/assets/31d7a395-880d-40d6-bcbb-45fa94e0600a


## ✨ What's inside

- **Style guide**: flat meme-face stick figures in warmly lit, textured 3D sets, a camera that never stops moving, cuts on words.
- **Mandatory template**: subscribe pop-up with a click animation on the last second, animated characters, detailed scenery, fixed tech spec.
- **Script formulas**: two story shapes ("they laughed, it worked" and "build it up step by step"), with templates and word counts.
- **Tool recipes**: how to drive Blender, AniCraft, SoundCraft, a Chatterbox voice clone, faster-whisper, ffmpeg and ImageMagick from scripts.
- **Step-by-step pipeline**: from topic and research to the final MP4 and upload text.
- **Upload text format**: titles, description, hashtags, tags and sources.

## 🚀 Quick start

1. Open [`00_ALL_IN_ONE.md`](00_ALL_IN_ONE.md) and paste it into your AI assistant.
2. Give it a topic, for example: *"Make a new video about the first light bulb."*
3. Let it write the script and shot list, then run (or generate) the scripts for each pipeline step.

For more detail, read the numbered files in order.

## 📁 Contents

| File | What it covers |
|---|---|
| [`00_ALL_IN_ONE.md`](00_ALL_IN_ONE.md) | Everything below in one paste-ready brief |
| [`01_Visual_Style.md`](01_Visual_Style.md) | Characters, sets, camera, captions, audio |
| [`02_Mandatory_Video_Template.md`](02_Mandatory_Video_Template.md) | Rules every video follows, plus the technical spec |
| [`03_Script_Writing.md`](03_Script_Writing.md) | Story shapes, word counts, writing habits, fact rules |
| [`04_Tools_and_How_To_Script_Them.md`](04_Tools_and_How_To_Script_Them.md) | Blender, AniCraft, SoundCraft, Chatterbox, faster-whisper, ffmpeg, ImageMagick |
| [`05_Production_Pipeline.md`](05_Production_Pipeline.md) | Topic to finished video, step by step |
| [`06_Title_Description_and_Tags.md`](06_Title_Description_and_Tags.md) | Upload text format and rules |
| [`07_Reusable_Assets_and_File_Rules.md`](07_Reusable_Assets_and_File_Rules.md) | Shared files to keep and cleanup rules |

## 🔄 Pipeline at a glance

```
Topic + research
  -> Script + shot list (160-225 words)
  -> Voice clone (Chatterbox) + word timings (faster-whisper)
  -> Audio mix: voice, music bed, SFX (SoundCraft)
  -> Characters + movement loops (AniCraft)
  -> 3D sets, camera, render (Blender Eevee)
  -> Captions + subscribe end card + -14 LUFS encode (ImageMagick, ffmpeg)
  -> Final 1080x1920 MP4 + upload text
```

## 🧰 Requirements

- macOS on Apple Silicon (other systems work with small path changes)
- [Blender](https://www.blender.org/) 5.x (Eevee)
- AniCraft (scriptable 2D vector animator) and SoundCraft (scriptable DAW), or equivalents you can drive from scripts
- Python 3 with [Chatterbox TTS](https://github.com/resemble-ai/chatterbox) and [faster-whisper](https://github.com/SYSTRAN/faster-whisper)
- [ffmpeg](https://ffmpeg.org/) and [ImageMagick](https://imagemagick.org/)
- A clean 1-2 minute voice sample for cloning (only clone a voice you have the right to use)

## 📐 Output spec

1080x1920, 30 fps, 45-65 s, H.264 + AAC 48 kHz, -14 LUFS / -1 dBTP, burned-in one-word captions.

## ⚖️ Content rules

- Every fact is researched and sourced in the description.
- Invented side characters are flagged as cartoon stand-ins.
- No invented claims or quotes about real, named people.
