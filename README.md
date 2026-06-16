# EchoSync AI - The Ultimate Offline Voice Assistant

**EchoSync AI** is a secure, offline-first voice assistant designed to provide accurate transcription and voice-driven task management across Android and Windows. By leveraging advanced artificial intelligence model quantization and local optimization, this application ensures that all voice processing happens entirely on the user's hardware.

---

## 🚀 Project Vision & Abstract
The rapid adoption of AI in voice recognition has revolutionized interaction but introduced significant challenges regarding data privacy and network dependency. Most contemporary assistants rely on cloud infrastructure, exposing sensitive audio data to potential breaches and rendering them ineffective without stable internet.

**EchoSync AI** addresses these vulnerabilities as a robust, offline-first solution engineered for seamless Urdu and English transcription. Developed for both mobile (Flutter) and desktop (Python + Tauri), it guarantees:
- **Absolute Privacy**: No audio data ever leaves the device.
- **Zero Latency**: No network round trips mean real-time responsiveness.
- **Agentic Capability**: The desktop version includes an AI-driven task manager for scheduling and natural language queries.

---

## 🏛️ Project Team
*   **Zara Zainab** (BITF22M036)
*   **Ahmad Ali** (BITF22M038)

---

## 🛠️ Technology Stack

| Platform | Frontend/Shell | Backend/Engine | Data Persistence |
| :--- | :--- | :--- | :--- |
| **Android** | Flutter | TFLite / Whisper.cpp / Sherpa-ONNX | Hive (NoSQL) |
| **Desktop** | Tauri 2.0 (HTML/JS) | Python + FastAPI | SQLite (SQLAlchemy) |
| **AI Models** | STT, LLM, Noise Filtering | whisper-base, Llama 3.2, DTLN | - |

---

## 📁 Repository Structure
```text
Echosync-AI/
├── Echosync-Android-app/      # Flutter/Kotlin source code
│   ├── lib/                  # Flutter application logic
│   ├── android/              # Native Android configuration
│   └── assets/models/        # Local model storage
├── Echosync-AI-Desktop-App/   # Python/Tauri source code
│   ├── backend/              # FastAPI server & AI logic
│   ├── src-tauri/            # Tauri/Rust configuration
│   └── ui/                   # Frontend assets
├── README.md             
```

---

## 🌟 Key Features
1.  **Dual-Language Support**: Accurate transcription for both English and Urdu.
2.  **Privacy by Design**: Technically verifiable zero cloud transmission using local monitoring tools.
3.  **Agentic Assistant (Desktop)**: Not just transcription—supports voice-driven task creation, meeting scheduling, and reminder setting.
4.  **Local LLM Integration**: Uses a quantized Llama 3.2 3B model for local intent extraction and natural language question answering.
5.  **Offline Compliance**: Operates in completely isolated network environments.

---

## Application Deep Dive

The EchoSync application is a high-performance solution designed for on-device AI processing.

### 🧠 Modern AI Pipeline
The app features a modular pipeline allowing users to select from a variety of state-of-the-art models:

*   **Noise Cleaning (4 Options)**:
    *   `DTLN` & `DTLN-Quantized`
    *   `DeepFilterNet2` & `DeepFilterNet3`
*   **Speech-to-Text (STT) Models (4 Options)**:
    *   `whisper-base`, `whisper-small`, `whisper-medium`
    *   `whisper-large-v3-turbo`
*   **Local LLMs (4 Options)**:
    *   `Llama-3.2-1B-Instruct` & `Llama-3.2-3B-Instruct`
    *   `qwen2.5-0.5b-instruct` & `qwen2.5-1.5b-instruct`

### 🎙️ Advanced ASR Modes
Users can toggle between two primary Automatic Speech Recognition (ASR) modes directly from the home screen:
1.  **Real-time ASR**: Powered by `sherpa-onnx-streaming-en-20M` for instantaneous, live transcription.
2.  **Batch ASR**: Utilizes either `Whisper TFLite` or `Whisper.cpp` for processing audio after recording completion, ensuring maximum accuracy.

### ⚙️ Intelligent Engine Selection
*   **Configurability**: In the Settings menu, users can manually select their preferred engine (`TFLite` vs `Whisper.cpp`) for Batch ASR.
*   **Hardware Awareness**: The system automatically detects hardware capabilities. If the processor is too old to handle the high-performance `Whisper.cpp` engine, the app gracefully falls back to `TFLite` to ensure stability.

### 📥 Dynamic Model Management
EchoSync features a sophisticated **Model Download Screen** that provides:
*   **Cloud Registry**: A list of all available models hosted on cloud storage.
*   **Advanced Controls**: Full support for downloading, pausing, resuming, and canceling transfers with real-time speed and progress metrics.
*   **Extensibility**: Developers can easily add new models to the ecosystem by updating the `models.json` registry file and providing a corresponding cloud storage link.

---

## ⚙️ Setup & Installation

### Android Version
1.  **Clone & Fetch**: `git checkout main && flutter pub get`
2.  **Models**: Place quantized `.tflite` models into `local-models` or `assets/models/`.
3.  **Run**: Connect a device with USB Debugging enabled and run `flutter run`.

### Desktop Version (Windows)
1.  **Clone & Fetch**: `git checkout master`
2.  **Environment**: `pip install -r requirements.txt`
3.  **Models**: Place `faster-whisper` and `Llama GGUF` files in the `local-models` folder.
4.  **Run Backend**: `python main.py` (Starts FastAPI on port 8765).
5.  **Run Interface**: Open `test-ui.html` or build the Tauri app for a native experience.

---

## 📝 Success Criteria
- **Independence**: Launch and transcribe audio with zero internet connectivity.
- **Reliability**: Accurately process Urdu/English phrases despite heavy model compression.
- **Privacy**: Network analysis must show 0 bytes of audio data transmitted externally.
- **UX**: User-friendly interface to save, copy, and manage transcriptions locally.

---

## 📖 Methodology
We adopted an **Agile** methodology to handle the iterative nature of model optimization:
1.  **Selection**: Evaluating open-source STT and LLM models.
2.  **Quantization**: Compressing models (GGUF, TFLite) to fit consumer hardware without losing accuracy.
3.  **Integration**: Bridging AI engines with application shells (Flutter, Python, Tauri).
4.  **Validation**: Rigorous offline testing and network monitoring.

---

## 📦 Deployment
- **Android**: Generated via `flutter build apk --release`.
- **Desktop**: Python backend (FastAPI) paired with a Tauri shell. Native Windows executables produced via stable tagging on GitHub (v1.0.0).

---

## 📜 Contribution Guidelines
We welcome improvements in model efficiency and UI refinement.
1.  Fork and create a feature branch.
2.  **Constraint**: Proposed changes must strictly adhere to the offline-first privacy framework (No external APIs).
3.  Submit a PR for review.

---

## 📄 License
Developed as a Final Year Project at the **Punjab University College of Information Technology (PUCIT)**. All rights are reserved by the developers and the institution.

---
*Last Updated: 2026-06-11*
