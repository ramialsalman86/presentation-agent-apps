# Presentation Agent

**Turn a prompt or your own documents into a finished, editable presentation — privately, on your own computer.**
The AI runs locally. Nothing is uploaded, no account, no subscription.

![Presentation Agent designing a deck, with live progress](screenshots/generating.png)

## Download

| Platform | Installer |
|---|---|
| **macOS** 13+ (Apple silicon and Intel) | [**Presentation-Agent-macOS.dmg**](https://github.com/ramialsalman86/presentation-agent-apps/releases/latest/download/Presentation-Agent-macOS.dmg) |
| **Windows** 10/11, 64-bit | [**Presentation-Agent-Windows-Setup.exe**](https://github.com/ramialsalman86/presentation-agent-apps/releases/latest/download/Presentation-Agent-Windows-Setup.exe) |

Release notes and older versions: [Releases](https://github.com/ramialsalman86/presentation-agent-apps/releases).

## How it works

**1. Describe it — or attach your documents.** PDF, Word, PowerPoint, Excel, CSV, Markdown and text.

![Home screen with a detailed prompt](screenshots/home.png)

**2. Review the storyline before anything is designed.** Rename, reorder, add or remove slides, change layouts and the theme.

![Outline review](screenshots/outline.png)

**3. Watch it build.** Current step, elapsed time, tokens and speed are always on screen (top image).

**4. Edit by asking — or directly.** "Add the metrics we'll track to the closing slide." Click to select, double-click to edit text, drag to move, undo anything.

![Editing with the assistant](screenshots/assistant.png)

## What the slides look like

Made from one prompt, no manual editing:

| | |
|---|---|
| ![Big numbers](screenshots/slide-numbers.png) | ![Chart](screenshots/slide-chart.png) |
| ![Three pillars](screenshots/slide-pillars.png) | ![Fact check](screenshots/fact-check.png) |

## Features

- **Works from your documents** — facts and figures come from your files, with sources in the speaker notes.
- **Shows where to look before the meeting** — every figure on a slide is checked against your documents, quietly:
  - quoted from your documents → unmarked
  - **calculated** from them (a ratio, change or difference) → dotted underline; hover to see the formula, e.g. "€9,800 − €7,400"
  - **no basis** in your documents → soft amber underline

  The editor shows "N without a source · N calculated" for the current slide. No banners on the slide; switch off in Settings for the final version.
- **Balanced, clean layouts** — 13 layouts (title, agenda, key points, comparison, pillars, big numbers, timeline, charts, quote, image + text, table, section, closing) and 6 themes. Columns, cards and steps are always filled evenly.
- **Present** full-screen, **export** to PowerPoint (editable text) or PDF.

## AI models

Chosen and downloaded once on first launch (you can switch any time):

| Model | Size | Best for |
|---|---|---|
| **Qwen3.5 4B** | 2.7 GB | Recommended for most computers (8 GB+ memory) |
| **Qwen3.5 2B** | 1.3 GB | Less memory; fastest |
| **DeepPresenter 9B** | 5.6 GB | Fine-tuned for presentations (ACL 2026); 16 GB memory recommended |

Or import any compatible `.gguf` file. On Intel Macs and Windows PCs, DeepPresenter runs in **Fast mode** by default (it writes the content, the app's layouts handle design) — many times faster on a CPU.

## Install

**macOS:** open the `.dmg`, drag **Presentation Agent** to **Applications**. First launch: right-click the app → **Open** → **Open** (not notarized yet).

**Windows:** run the installer (no admin rights needed). If SmartScreen warns: **More info** → **Run anyway** (not code-signed yet).

## System requirements

- macOS 13 Ventura or later (Apple silicon uses the GPU; Intel runs on the CPU)
- Windows 10 or 11, 64-bit (runs on the CPU; the engine picks the fastest code path for your processor)
- 8 GB memory minimum, 16 GB recommended; 2–6 GB disk for a model

## Privacy

Generation, editing and export all run on your computer with a built-in [llama.cpp](https://github.com/ggml-org/llama.cpp) engine. The only network access is the one-time model download from Hugging Face.
