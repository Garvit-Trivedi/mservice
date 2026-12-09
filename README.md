# 🤖 mservice– Multimodal Agentic AI Assistant

**mservice** is a real-time **multimodal AI assistant** capable of seeing, listening, reasoning, and speaking back.  
It combines **continuous voice capture, Groq Whisper speech-to-text, a LangGraph + Gemini ReAct agent, OpenCV + Groq Vision, ElevenLabs text-to-speech, and a live Gradio web UI** for natural human–AI interaction.

---

## 🔄 System Architecture & Flowchart

```mermaid
flowchart TD
    U["User Speaks + Webcam Feed"] --> REC["record_audio in speech_to_text.py\n(SpeechRecognition + PyAudio -> MP3)"]
    REC --> STT["transcribe_with_groq\n(Groq whisper-large-v3)"]
    STT --> EXIT{"Contains 'goodbye'?"}
    EXIT -- Yes --> STOP["Stop Listening Loop"]
    EXIT -- No --> AGENT["ask_agent in ai_agent.py\n(LangGraph ReAct + gemini-2.0-flash)"]

    AGENT --> NEED{"Needs Visual Context?"}
    NEED -- Yes --> TOOL["analyze_image_with_query in tools.py"]
    TOOL --> CAM["capture_image\n(OpenCV frame -> Base64 JPEG)"]
    CAM --> VIS["Groq Vision\n(meta-llama/llama-4-maverick-17b-128e-instruct)"]
    VIS --> AGENT

    NEED -- No --> RESP["Generate Final Text Response"]
    AGENT --> RESP

    RESP --> TTS["text_to_speech_with_elevenlabs\n(ElevenLabs eleven_multilingual_v2)"]
    TTS --> PLAY["Save final11.mp3 & Play via pydub"]
    RESP --> UI["Update Gradio Chatbot in main.py\n(Alongside ~30 FPS OpenCV Feed)"]
```

### How the Pipeline Works
1. **Live Video Stream (`main.py`)**: Gradio refreshes the webcam preview at ~30 FPS (`gr.Timer(0.033)`) using OpenCV (`cv2.VideoCapture(0)`).
2. **Continuous Voice Capture (`speech_to_text.py`)**: When the Gradio page loads (`demo.load`), `process_audio_and_chat()` starts listening via `SpeechRecognition` + `PyAudio`, exports the audio to `audio_question.mp3` via `pydub`/`ffmpeg`, and transcribes it using Groq's `whisper-large-v3`. Saying `"goodbye"` ends the loop.
3. **Agentic Reasoning (`ai_agent.py`)**: A LangGraph `create_react_agent` powered by Google's `gemini-2.0-flash` evaluates the transcribed prompt and decides whether it can answer directly or needs to inspect the camera.
4. **On-Demand Vision (`tools.py`)**: If visual context is required, the agent automatically invokes `analyze_image_with_query`, which captures a frame with OpenCV and queries Groq's `meta-llama/llama-4-maverick-17b-128e-instruct` vision model.
5. **Voice Synthesis & Chat Display (`text_to_speech.py` & `main.py`)**: The final reply is synthesized via ElevenLabs (`eleven_multilingual_v2`), saved as `final11.mp3` and played locally with `pydub`, while the conversation history updates in the Gradio `Chatbot` panel.

---

## 🌍 Features

- **🎤 Voice Input**: Continuous ambient-noise-adjusted microphone capture with fast transcription via **Groq Whisper** (`whisper-large-v3`).
- **👁️ Computer Vision**: Real-time **OpenCV** webcam streaming and on-demand visual reasoning via **Groq Llama 4 Maverick**.
- **🧠 Agentic Reasoning**: **LangGraph** ReAct agent backed by **Google Gemini** (`gemini-2.0-flash`) that autonomously decides when to use the vision tool.
- **🔊 Voice Output**: Expressive speech synthesis via **ElevenLabs** (`eleven_multilingual_v2`) and local playback via **pydub**.
- **💬 Interactive Gradio UI**: Two-column interface featuring the live webcam feed, chat history, and automatic continuous listening mode.

---

## 🛠️ Tech Stack

| Category | Technology / Model |
|---|---|
| Agent Orchestration | LangChain + LangGraph (`create_react_agent`) |
| Reasoning LLM | Google Gemini (`gemini-2.0-flash` via `langchain-google-genai`) |
| Speech-to-Text | `SpeechRecognition` + `PyAudio` + Groq (`whisper-large-v3`) |
| Vision Tool | OpenCV (`cv2`) + Groq (`meta-llama/llama-4-maverick-17b-128e-instruct`) |
| Text-to-Speech | ElevenLabs (`eleven_multilingual_v2`) + `pydub` |
| Web Interface | Gradio (`gr.Blocks`, `gr.Chatbot`, `gr.Timer`) |
| Audio / Media Utilities | `ffmpeg`, `python-dotenv` |

---

## 📂 Project Structure

```text
mservice-Agentic-Assistant/
│
├── main.py               # Gradio UI, webcam stream (~30 FPS), and audio-chat loop
├── ai_agent.py           # LangGraph ReAct agent and Gemini configuration
├── tools.py              # OpenCV snapshot capture + Groq Vision tool
├── speech_to_text.py     # Microphone recording + Groq Whisper transcription
├── text_to_speech.py     # ElevenLabs TTS generation + pydub playback
│
├── requirements.txt      # Pinned Python dependencies
├── .env                  # Local API keys (create this before running)
└── README.md
```

---

## ⚙️ How to Run Locally

### Prerequisites
- **Python 3.10 – 3.12** *(recommended for prebuilt wheels of `PyAudio`, `numpy`, and `gradio==5.39.0`)*
- **`ffmpeg`** installed and available on your `PATH` (required by `pydub` for MP3 conversion/playback)
- **PortAudio** system library (required to build/run `PyAudio` on Linux/macOS):
  - **Ubuntu / Debian**:
    ```bash
    sudo apt update && sudo apt install -y ffmpeg portaudio19-dev python3-dev
    ```
  - **macOS (Homebrew)**:
    ```bash
    brew install ffmpeg portaudio
    ```
  - **Windows**: Install `ffmpeg` and add it to `PATH` (`PyAudio` usually installs via wheel).
- A working **microphone**, **webcam**, and **speakers/headphones**.

### 1️⃣ Clone the Repository
```bash
git clone <your-repository-url>
cd mservice-Agentic-Assistant
```

### 2️⃣ Create & Activate a Virtual Environment
```bash
python3 -m venv venv
source venv/bin/activate        # Linux / macOS
# venv\Scripts\activate         # Windows (PowerShell/CMD)
```

### 3️⃣ Install Python Dependencies
```bash
pip install --upgrade pip
pip install -r requirements.txt
```

### 4️⃣ Configure Environment Variables
Create a `.env` file in the root directory (`mservice-Agentic-Assistant/.env`) with your API keys:
```env
GROQ_API_KEY=your-groq-api-key
ELEVENLABS_API_KEY=your-elevenlabs-api-key
GOOGLE_API_KEY=your-gemini-api-key
```

### 5️⃣ Launch the Application
```bash
python main.py
```

Once started:
- Open **`http://localhost:7860`** (or `http://127.0.0.1:7860`) in your browser.
- Because `main.py` sets `share=True`, Gradio also prints a temporary public **`https://*.gradio.live`** URL in the terminal so you can preview or share it live while your machine is running.
- Click **Start Camera** to display the live feed and start speaking—continuous listening starts automatically when the page loads. Say **"goodbye"** to stop the voice loop.

### 📝 Platform & Deployment Notes
- **Linux / macOS Webcam Compatibility**: In `tools.py`, `capture_image()` currently uses `cv2.VideoCapture(idx, cv2.CAP_DSHOW)`. `cv2.CAP_DSHOW` (DirectShow) is Windows-specific—on Linux or macOS, remove `cv2.CAP_DSHOW` (`cv2.VideoCapture(idx)`). Also note that if the live feed in `main.py` holds camera index `0` open exclusively, `tools.py` may need to reuse `last_frame` from `main.py` instead of opening a second `VideoCapture` handle.
- **Deploying to the Cloud (e.g., Hugging Face Spaces / Render / Railway)**: The current code records from the *host machine's* microphone (`sr.Microphone`), opens the *host machine's* webcam (`cv2.VideoCapture`), and plays audio through the *host machine's* speakers (`pydub.playback.play`). To host on a remote server where users interact from their own browsers, switch mic/webcam/speaker I/O to browser-side Gradio components (`gr.Audio(sources=["microphone"])`, `gr.Image(sources=["webcam"])`, and `gr.Audio(autoplay=True)`).

---

## 💡 Example Queries

Try asking mservice:
- *"What do you see in the webcam right now?"*
- *"How many people are visible in the frame?"*
- *"Describe what is behind me."*
- *"Do I look tired today?"*
- *"What is the capital of Italy?"*

---

## 📈 Potential Applications

- Personal multimodal AI companions
- Accessibility assistants for visually impaired users
- Interactive educational & hands-free study assistants
- Smart workspace / desk visual assistants

---

## 👨‍💻 Author

Built with passion by **Garvit**
