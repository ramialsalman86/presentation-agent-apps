# Presentation Agent

Turn a prompt or your own documents into a finished, editable presentation — privately, on your own computer.
The AI model runs locally; nothing is uploaded.

![Home screen](screenshots/home.png)

## Download

| Platform | Installer | Size |
|---|---|---|
| **macOS** 13 or later (Apple silicon and Intel) | [Presentation-Agent-macOS.dmg](https://github.com/ramialsalman86/presentation-agent-apps/releases/latest/download/Presentation-Agent-macOS.dmg) | 26 MB |
| **Windows** 10/11, 64-bit | [Presentation-Agent-Windows-Setup.exe](https://github.com/ramialsalman86/presentation-agent-apps/releases/latest/download/Presentation-Agent-Windows-Setup.exe) | 17 MB |

All versions are on the [Releases page](https://github.com/ramialsalman86/presentation-agent-apps/releases).

## Install

**macOS**
1. Open `Presentation-Agent-macOS.dmg` and drag **Presentation Agent** to **Applications**.
2. The app isn't notarized yet, so the first time: right-click the app → **Open** → **Open**.

**Windows**
1. Run `Presentation-Agent-Windows-Setup.exe`. It installs for your user account (no admin rights needed).
2. The installer isn't code-signed yet, so Windows SmartScreen may warn: click **More info** → **Run anyway**.

On first launch, pick an AI model to download (one time). The app recommends one for your computer.

## Features

- **Prompt or documents** — PDF, Word (.docx), PowerPoint, Excel, CSV, Markdown and text. Facts and figures come from your files, with sources in the speaker notes.
- **Review the outline first** — rename, reorder, add or remove slides and pick a theme before anything is designed.
- **Live progress** — current step, elapsed time and generation speed are always visible.
- **Edit by asking** — "make this slide more concise", "add a slide about risks", "switch to a dark theme".
- **Edit directly** — click to select, double-click to edit text, drag to move, format from the toolbar; undo/redo.
- **Balanced layouts** — comparison columns, cards, steps and big numbers are always filled evenly; the app re-asks the model when a layout comes back lopsided.
- **Six designed themes** and 13 layouts: title, agenda, key points, comparison, pillars, big numbers, timeline, charts, quote, image + text, table, section, closing.
- **Flags its own numbers** — when a deck is built from your documents, every figure that can't be traced back to them is highlighted on the slide, and the editor shows how many figures on the current slide need checking. Can be switched off in Settings for the final version.
- **Present** full-screen, and **export** to PowerPoint (editable text) or PDF.

![Editor with assistant](screenshots/editor.png)

### Every figure is checked against your sources

Numbers that don't appear in your documents (here a percentage the model computed itself) are marked directly on the slide, so you know exactly what to verify before presenting.

![Unverified figure marked on a slide](screenshots/unverified.png)

## AI models

| Model | Size | Best for |
|---|---|---|
| **Qwen3.5 4B** | 2.7 GB | Recommended for most computers (8 GB+ memory) |
| **Qwen3.5 2B** | 1.3 GB | Computers with less memory; fastest |
| **DeepPresenter 9B** | 5.6 GB | Fine-tuned for presentations; 16 GB memory recommended |

You can also import any compatible `.gguf` model file in Settings.
DeepPresenter runs in **Fast mode** by default on Intel Macs and Windows PCs (it writes the content and the app's layouts handle the design), which is many times faster than its free-form HTML mode.

## System requirements

- **macOS** 13 Ventura or later. Apple silicon uses the GPU; Intel Macs run on the CPU.
- **Windows** 10 or 11, 64-bit. Runs on the CPU; the engine picks the fastest code path for your processor automatically.
- **Memory:** 8 GB minimum, 16 GB recommended. **Disk:** 2–6 GB for a model.

## Privacy

Generation, editing and export all run on your computer with a built-in [llama.cpp](https://github.com/ggml-org/llama.cpp) engine.
The only network access is the one-time model download from Hugging Face.
