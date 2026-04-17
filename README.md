Here's a comprehensive README.md for your JARVIS project:

```markdown
# JARVIS - Voice AI Assistant
**Just A Rather Very Intelligent System**

A privacy-first, offline-capable voice AI assistant that runs entirely on your local machine. JARVIS uses Ollama for AI processing and Piper TTS for high-quality voice synthesis, giving you a JARVIS-like experience without cloud dependencies.

![JARVIS Orb](https://img.shields.io/badge/Voice-Enabled-blue)
![Ollama](https://img.shields.io/badge/LLM-Ollama-green)
![Piper](https://img.shields.io/badge/TTS-Piper-orange)

## Features

- **🎙️ Voice-First Interface** - Speak naturally, get spoken responses with a British accent
- **🧠 Local AI** - Powered by Ollama (Llama 3.2, CodeLlama) - no internet required for AI
- **🔊 High-Quality TTS** - Piper TTS with Alan (British) voice
- **📅 Calendar Integration** - Windows (Outlook) / macOS (Apple Calendar)
- **📧 Email Access** - Read-only access to your inbox
- **📝 Note Taking** - Create and manage notes
- **🖥️ Screen Awareness** - See what windows are open (optional)
- **🌐 Web Browsing** - Playwright integration for web automation
- **💻 Code Generation** - Build projects with AI assistance
- **⚡ Fast & Private** - Everything runs locally on your machine

## Architecture

```
┌─────────────┐      WebSocket       ┌─────────────┐      HTTP/Local      ┌─────────┐
│   Frontend  │ ◄──────────────────► │   FastAPI   │ ◄──────────────────► │  Ollama │
│  (Vite/TS)  │     (Port 8340)      │   Server    │   (Port 11434)       │ (AI)    │
└─────────────┘                      └─────────────┘                      └─────────┘
                                           │
                                           ▼
                                    ┌─────────────┐
                                    │  Piper TTS  │
                                    │  (Local)    │
                                    └─────────────┘
```

## Prerequisites

- **Python 3.11+**
- **Node.js 18+** (for frontend)
- **Ollama** installed
- **Windows 10/11** (this guide focuses on Windows)

## Installation

### 1. Clone & Setup
```powershell
cd "C:\Users\LIB FUL\Desktop\Jarvis-MCU-main\jarvis-main"
pip install -r requirements.txt
```

### 2. Install Ollama
Download from [ollama.com](https://ollama.com) and install.

**Pull required models:**
```bash
ollama pull llama3.2        # For chat/planning
ollama pull codellama       # For code generation
ollama pull llava           # Optional: for vision/screenshots
```

### 3. Install Piper TTS
```powershell
pip install piper-tts
```

**Download voice model:**
```powershell
mkdir C:\piper-voices
cd C:\piper-voices

# Download British voice (Alan)
Invoke-WebRequest -Uri "https://huggingface.co/rhasspy/piper-voices/resolve/v1.0.0/en/en_GB/alan/medium/en_GB-alan-medium.onnx" -OutFile "en_GB-alan-medium.onnx"
Invoke-WebRequest -Uri "https://huggingface.co/rhasspy/piper-voices/resolve/v1.0.0/en/en_GB/alan/medium/en_GB-alan-medium.onnx.json" -OutFile "en_GB-alan-medium.onnx.json"
```

### 4. Configure Environment
Create `.env` file in the project root:
```env
# Ollama Configuration
OLLAMA_HOST=http://localhost:11434
OLLAMA_CHAT_MODEL=llama3.2
OLLAMA_CODE_MODEL=codellama
OLLAMA_VISION_MODEL=llava

# Piper Configuration
PIPER_MODEL=C:\piper-voices\en_GB-alan-medium.onnx
PIPER_SPEAKER_ID=0

# User Settings
USER_NAME=Joel
HONORIFIC=sir

# Windows Settings
OUTLOOK_ENABLED=true
```

### 5. Install Frontend Dependencies
```powershell
cd frontend
npm install
```

## Running JARVIS

You need **4 terminals** running simultaneously:

### Terminal 1: Ollama Server
```powershell
ollama serve
```
Leave this running.

### Terminal 2: Piper HTTP (Optional but recommended)
If you want faster TTS via HTTP:
```powershell
piper-http --model C:\piper-voices\en_GB-alan-medium.onnx --port 5000
```
Or use CLI mode (slower but no extra terminal needed).

### Terminal 3: Backend Server
```powershell
cd "C:\Users\LIB FUL\Desktop\Jarvis-MCU-main\jarvis-main"
python start_jarvis.py
```
Or directly: `python server.py`

You should see:
```
✅ Ollama is running
✅ Piper TTS configured (CLI mode)
🚀 Starting JARVIS Server...
```

### Terminal 4: Frontend
```powershell
cd "C:\Users\LIB FUL\Desktop\Jarvis-MCU-main\jarvis-main\frontend"
npm run dev
```

## Usage

1. Open browser to `http://localhost:5173`
2. **Click on the page** (required to enable microphone permissions)
3. Speak: *"Hello JARVIS, what's the time?"*
4. You should hear a British voice respond!

### Voice Commands to Try

- *"What's on my calendar today?"*
- *"Build me a landing page"*
- *"Open the terminal"*
- *"Search for Python documentation"*
- *"Take a screenshot"*

## Troubleshooting

### "Ollama connection refused"
- Ensure `ollama serve` is running in Terminal 1
- Check `.env` has correct `OLLAMA_HOST`

### "Piper TTS not running"
- **CLI Mode**: Ensure `PIPER_MODEL` path in `.env` points to actual `.onnx` file
- **HTTP Mode**: Ensure Terminal 2 is running `piper-http`

### "pyautogui not found" / "win32gui not found"
```powershell
pip install pyautogui pywin32
```

### "npm not recognized"
Install Node.js from [nodejs.org](https://nodejs.org) and restart PowerShell.

### Frontend shows "Disconnected"
- Check backend is running on port 8340
- Check browser console for CORS errors
- Ensure you clicked the page to enable audio permissions

### Piper voice sounds robotic/garbled
- Ensure you downloaded both `.onnx` AND `.onnx.json` files
- Test manually: `python -m piper --model C:\piper-voices\en_GB-alan-medium.onnx --text "Hello" --output_file test.wav`

## File Structure

```
jarvis-main/
├── server.py              # Main FastAPI backend
├── start_jarvis.py        # Startup script with checks
├── .env                   # Configuration
├── actions.py             # System actions (terminal, browser)
├── screen.py              # Screen capture (Windows)
├── calendar_access.py     # Calendar integration
├── mail_access.py         # Email access
├── memory.py              # SQLite memory system
├── planner.py             # Task planning with Ollama
├── qa.py                  # Quality assurance
├── frontend/              # Vite + TypeScript frontend
│   ├── index.html
│   ├── src/
│   │   ├── main.ts       # App logic
│   │   ├── voice.ts      # Audio handling
│   │   └── orb.ts        # 3D visualization
│   └── package.json
└── requirements.txt
```

## Customization

### Change Voice
Download different voices from [Piper Voices](https://huggingface.co/rhasspy/piper-voices/tree/main) and update `PIPER_MODEL` in `.env`.

### Change AI Model
Edit `.env`:
```env
OLLAMA_CHAT_MODEL=mistral  # or any model you have
```

### Add Calendar Accounts (Windows/Outlook)
The system will use your default Outlook profile. Set specific calendars in `.env`:
```env
CALENDAR_ACCOUNTS=Work,Personal
```

## License

Free for personal use. Commercial use requires separate licensing.

---

**Built with:** Python, FastAPI, Ollama, Piper TTS, Vite, Three.js
```

This README is tailored to your Windows setup and the specific issues we've resolved. It includes all the PowerShell commands for Windows users and addresses the common pitfalls we've encountered (Piper path, Ollama setup, Windows dependencies).
