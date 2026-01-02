# Project: SimpleT2V (Universal AI Video Generator)

## 📌 Overview
**SimpleT2V** is a standalone, portable Windows application designed to generate short videos from text prompts (**Text-to-Video**). 

The core philosophy of this project is **"Universal Compatibility"**. Unlike most AI applications that strictly require NVIDIA CUDA, this application utilizes **DirectML** to run efficiently on **any modern GPU**, including:
- **AMD Radeon** (RX 6000/7000 series, etc.)
- **Intel Arc** (A750, A770, etc.)
- **NVIDIA GeForce** (RTX 30/40 series, etc.)

The application is distributed as a **portable executable**, meaning users do not need to install Python, git, or complex dependencies. Models are downloaded automatically upon the first run.

---

## 🏗️ Technology Stack

### Core Engine
- **Language:** Python 3.10+
- **Inference Backend:** `torch-directml` (PyTorch backend for DirectX 12)
- **AI Library:** `diffusers` (Hugging Face), `transformers`, `accelerate`

### User Interface (UI)
- **Framework:** `Gradio`
- **Features:** Web-based local UI, Real-time progress bars, Image preview, Video playback.

### Distribution & Packaging
- **Tool:** `PyInstaller`
- **Format:** One-Directory Bundle (Portable Folder)
- **Strategy:** Local model management (users download models inside the app folder, not system paths).

---

## 🤖 AI Models Pipeline

Since Stable Video Diffusion (SVD) is natively an **Image-to-Video** model, this application implements a 2-stage pipeline to achieve **Text-to-Video**:

### Stage 1: Text-to-Image (T2I)
- **Model:** `runwayml/stable-diffusion-v1-5`
- **Reason:** Lightweight, fast, and extremely stable on DirectML compared to SDXL.
- **Function:** Converts the user's text prompt into a high-quality initial frame (1024x576).

### Stage 2: Image-to-Video (I2V)
- **Model:** `stabilityai/stable-video-diffusion-img2vid-xt`
- **Function:** Takes the generated image from Stage 1 and animates it into a short video clip (typically 2-4 seconds).
- **Optimization:** Uses aggressive VRAM management (offloading Stage 1 models before loading Stage 2) to prevent OOM errors on consumer GPUs.

---

## 📂 Project Structure

```text
SimpleT2V/
├── agents.md             # Project documentation (This file)
├── app.py                # Main application logic (UI + AI Engine)
├── requirements.txt      # Python dependencies
└── build_exe.bat         # Script to package the app using PyInstaller (Planned)
```

## 🚀 Usage Workflow (User Perspective)
1.  User downloads and extracts the `SimpleT2V` folder.
2.  User runs `UniversalAI_Video.exe`.
3.  A console window opens to show logs.
4.  The default web browser opens `http://127.0.0.1:7860`.
5.  **First Run:** The app automatically downloads models (~6GB) to the `models/` folder.
6.  **Generation:** User enters a prompt -> App generates Image -> App animates Video.

## 🛠️ Development & Build Commands

### 1. Install Dependencies
```bash
pip install torch-directml diffusers transformers accelerate opencv-python gradio pyinstaller
```

### 2. Run from Source
```bash
python app.py
```

### 3. Build Portable EXE
```bash
pyinstaller --noconfirm --onedir --console --name "UniversalAI_Video" --icon=NONE --collect-all "gradio" --collect-all "torch_directml" --collect-all "diffusers" --hidden-import="gradio_client" app.py
```
