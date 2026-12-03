# 🎬 Caption Studio (Followers Edition)

> **100% Local, Privacy-First AI Video Captioning & Reel Editor for Windows.**  
> Automatic word-level speech transcription, script-forced alignment, 30+ viral caption templates, live 60fps Remotion preview, and high-performance local MP4 export — **no API keys, no subscriptions, and zero cloud uploads required.**

---

## ✨ Key Features

- 🧠 **100% Local Speech Recognition**: Powered by `faster-whisper` (int8 quantized for speed on CPU/GPU). Audio never leaves your computer.
- ⚡ **Instant Script-Forced Alignment**: Paste your spoken script and align words with mathematical precision in under 2 seconds using `stable-ts`.
- 🇮🇳 **Hinglish & Indic Script Support**: Built-in automatic transliteration (Devanagari/Indic to Roman alphabet) for Hindi and Indian regional language reels.
- 🎨 **30+ Viral Caption Templates**: Pre-built styles inspired by top creators (Hormozi, Mr Beast, Kalakar, Karaoke, Box Highlight, Neon Glow, Kinetic Drop, and more).
- 👁️ **Instant React / Remotion Live Preview**: Powered by `@remotion/player`. Tweak fonts, sizes, accent colors, outlines, shadows, uppercase mode, and vertical positioning with real-time feedback.
- ✏️ **Interactive Word-Level Timing Editor**: Fix spelling, split words, adjust start/end timestamps, or re-align with audio on the fly.
- 🚀 **Hardware-Accelerated MP4 Export**: High-quality local rendering with Remotion and Chromium ANGLE OpenGL backend.

---

## 🛠️ Tech Stack

### Backend & AI
- **Python 3.12** in an isolated virtual environment (`.venv`)
- **FastAPI & Uvicorn**: Ultra-fast asynchronous local API (`http://127.0.0.1:8756`) running on `SelectorEventLoop` for stable Windows socket handling
- **faster-whisper & stable-ts**: Local AI speech-to-text and forced audio-text alignment
- **indic-transliteration**: Romanizes Devanagari and Indic scripts
- **FFmpeg (Gyan.FFmpeg)**: Video probing, rotation detection, audio extraction, and faststart optimization

### Frontend & Video Rendering
- **Node.js LTS** (v20+)
- **Remotion 4.0** (`@remotion/renderer`, `@remotion/player`, `@remotion/bundler`, `@remotion/google-fonts`)
- **React 19**: Powers in-browser live caption composition
- **esbuild**: Bundles preview modules into a standalone `static/player.js`
- **Vanilla HTML5 / Modern CSS**: Sleek dark UI with drag-and-drop workflow

---

## 📋 System Requirements

- **Operating System**: Windows 10 or Windows 11 (64-bit)
- **RAM**: Minimum 8 GB (16 GB recommended)
- **Disk Space**: ~4–6 GB free space (for Python venv, Node dependencies, FFmpeg, and Whisper models)
- **Internet**: Required only during initial setup (to download dependencies & Whisper models) and for streaming Google Fonts during preview/export.

---

## 🚀 Quick Start Guide

### 1. Initial Setup
1. Extract or clone this repository to a clean directory with a short path (e.g., `C:\CaptionStudio`).
2. Double-click **`SETUP.bat`**.
   - The setup script will verify or automatically install Python 3.12, Node.js LTS, and FFmpeg via Windows Package Manager (`winget`).
   - It will create the Python virtual environment, install packages from `requirements.txt`, and install npm dependencies in `remotion/`.
   - *Keep the setup window open until it displays "Setup complete".*

### 2. Launching the App
- **Silent Background Launch (Default)**: Double-click **`Caption Studio.vbs`**.
  - Opens `http://localhost:8756` directly in your default browser without keeping a terminal open.
- **Console Log Mode (Debugging)**: Run **`start.bat`** to view backend logs and server status in real time.

### 3. Stopping the App
- Double-click **`Stop Caption Studio.bat`** to cleanly terminate any running server processes on port `8756`.

---

## 📖 How to Use

```mermaid
flowchart LR
    A[1. Drop Video] --> B[2. Optional Script / Language]
    B --> C[3. Transcribe & Align]
    C --> D[4. Edit Timings & Pick Style]
    D --> E[5. Export MP4 Video]
```

1. **Upload Video**: Drag and drop your `.mp4`, `.mov`, or `.webm` reel (up to 2GB).
2. **Provide Script (Optional but Recommended)**:
   - If you have your spoken script, paste it into the script box for instantaneous, 100% accurate word timestamps.
   - Select your language (e.g., English, Hindi, Hinglish / Roman).
3. **Transcribe**: Click **Transcribe**. The AI will process the audio locally.
4. **Edit & Style**:
   - Inspect and edit words in the inline transcript editor.
   - Choose a caption preset from the gallery.
   - Customize font family, text color, accent highlight color, outline width, uppercase toggle, and Y-position.
5. **Export MP4**: Click **Export MP4**. The Remotion headless engine renders your video locally into the `out/` folder.

---

## 📁 Project Structure

```text
Caption-Studio-Followers/
├── GEMINI.md                          # Persistent project architecture & context guide
├── README.md                          # Project documentation and quick start guide
├── README-FIRST.txt                   # Quick Windows text instructions
├── VERSION.txt                        # Version and build details
├── server.py                          # FastAPI backend, endpoints, and job orchestrator
├── transcribe.py                      # Speech recognition (faster-whisper) & alignment (stable-ts)
├── render.py                          # Fallback FFmpeg/libass subtitle renderer
├── index.html                         # Single-page modern dark web UI
├── requirements.txt                   # Python dependencies
│
├── remotion/                          # Remotion React composition package
│   ├── package.json                   # Remotion, React, and Google Fonts dependencies
│   ├── renderjob.mjs                  # Headless rendering script invoking @remotion/renderer
│   ├── build.mjs                      # esbuild bundler producing static/player.js
│   └── src/
│       ├── Captions.jsx               # React component rendering timed caption lines & words
│       ├── Root.jsx                   # Remotion root registering compositions
│       ├── player-entry.jsx           # Browser preview entry point exposing window.CS
│       ├── templates.js               # 30+ viral caption styles and animation definitions
│       └── fonts.js                   # Google Fonts dynamic loader
│
├── static/
│   └── player.js                      # Compiled browser preview player bundle
├── work/                              # Ephemeral job working directories (<job_id>/)
├── out/                               # Rendered MP4 export directory
│
├── SETUP.bat                          # First-time Windows setup launcher
├── setup.ps1                          # PowerShell automated environment installer
├── start.bat                          # Server launcher with console log window
├── Caption Studio.vbs                 # Silent background app launcher
└── Stop Caption Studio.bat            # Script to stop server on port 8756
```

---

## 🔧 Troubleshooting & Tips

- **`winget` not found during setup**:
  - Install or update **App Installer** from the [Microsoft Store](https://apps.microsoft.com/detail/9nblggh4nns1).
- **Newly installed tools not detected**:
  - Restart your PC (or restart your shell) so Windows updates the environment path, then re-run `SETUP.bat`.
- **Port `8756` already in use**:
  - Run `Stop Caption Studio.bat` to terminate any previous instance.
- **Preview Player Changes**:
  - If you modify files under `remotion/src/` (such as `templates.js` or `Captions.jsx`), recompile the preview bundle:
    ```powershell
    cd remotion
    node build.mjs
    ```
- **Performance on Older CPUs**:
  - The first transcription run downloads the speech model (~150MB - 500MB). Subsequent transcriptions run much faster.
  - Supplying a spoken script uses lightweight alignment mode, taking only ~2 seconds.

---

## 🔒 Privacy & Local Processing

- **No Cloud Uploads**: All audio transcription and video processing happen directly on your machine.
- **Auto-Cleanup**: Temporary files in `work/` older than 24 hours are automatically purged when new jobs are run.
- **Local Host Guard**: The server only accepts requests originating from `localhost` / `127.0.0.1` for maximum security.

---

## 📄 License

This project is built for creators and reel editors. Feel free to customize and expand templates to match your brand style!
