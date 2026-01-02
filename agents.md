# Project: SimpleT2V (Universal AI Video Generator)

## 📌 Overview
**SimpleT2V** is a standalone, portable Windows application designed to generate short videos from text prompts (**Text-to-Video**). 

The core philosophy of this project is **"Universal Compatibility"**. Unlike most AI applications that strictly require NVIDIA CUDA, this application utilizes **DirectML** to run efficiently on **any modern GPU**, including:
- **AMD Radeon** (RX 6000/7000 series, etc.)
- **Intel Arc** (A750, A770, etc.)
- **NVIDIA GeForce** (RTX 30/40 series, etc.)

The application is distributed as a **portable executable**, meaning users do not need to install Python, git, or complex dependencies.

---

## 🏗️ Technology Stack

### Core Engine
- **Language:** Python 3.10+
- **Inference Backend:** `torch-directml` (PyTorch backend for DirectX 12)
- **AI Library:** `diffusers` (Hugging Face), `transformers`, `accelerate`

### User Interface (UI)
- **Framework:** `Gradio`
- **Features:** Web-based local UI, Dynamic Model Selection, Real-time progress bars, Image preview, Video playback.

### Configuration
- **File:** `models.json`
- **Function:** Allows users to customize available models and define VRAM requirements.

### Distribution & Packaging
- **Tool:** `PyInstaller`
- **Format:** One-Directory Bundle (Portable Folder)
- **Strategy:** Local model management (users download models inside the app folder, not system paths).

---

## 🧠 Memory Management Strategy

To ensure stability across various hardware configurations (from 4GB VRAM laptops to high-end workstations), SimpleT2V employs a hybrid **RAM + VRAM** utilization strategy:

### 1. Sequential Pipeline (Default)
The application never loads both the Text-to-Image (T2I) and Image-to-Video (I2V) models simultaneously.
- **Process:** Load T2I -> Generate Image -> **Unload T2I from VRAM** -> Load I2V -> Generate Video.
- **Benefit:** Drastically reduces peak VRAM usage.

### 2. CPU Offloading & Low VRAM Mode
For systems with limited Video Memory (e.g., <6GB VRAM), the application supports **CPU Offloading**.
- **Mechanism:** The bulk of the model weights are kept in **System RAM** (DDR4/DDR5). Only the active layers being computed are momentarily moved to the GPU VRAM.
- **Trade-off:** Slower generation speed (due to PCIe data transfer overhead) but enables execution on hardware that would otherwise crash (OOM).

---

## 🤖 AI Models Pipeline

This application implements a modular 2-stage pipeline to achieve **Text-to-Video**, allowing users to mix and match models based on their hardware capabilities.

### Stage 1: Text-to-Image (T2I)
**Configurable via `models.json`.**
- **Standard Options:** `Stable Diffusion v1.5`, `DreamShaper 8`, `Realistic Vision` (Optimized for 4GB-6GB VRAM).
- **High-End Options:** `SDXL Base 1.0` (Requires 12GB+ VRAM for higher detail and prompt adherence).
- **Function:** Converts the user's text prompt into a high-quality initial frame.

### Stage 2: Image-to-Video (I2V)
**Configurable via `models.json`.**
- **Standard Option:** `SVD XT` (25 frames) or `SVD Standard` (14 frames).
- **Function:** Takes the generated image from Stage 1 and animates it into a short video clip.
- **Optimization:** Uses aggressive VRAM management (offloading Stage 1 models before loading Stage 2) to prevent OOM errors.

---

## 📂 Project Structure

```text
SimpleT2V/
├── agents.md             # Project documentation (This file)
├── models.json           # Configuration file for T2I and I2V models
├── app.py                # Main application logic (UI + AI Engine)
├── requirements.txt      # Python dependencies
└── build_exe.bat         # Script to package the app using PyInstaller (Planned)
```

## 🚀 Usage Workflow (User Perspective)
1.  User downloads and extracts the `SimpleT2V` folder.
2.  User runs `UniversalAI_Video.exe`.
3.  A console window opens showing logs and loading `models.json`.
4.  The default web browser opens `http://127.0.0.1:7860`.
5.  **Model Selection:** User selects their preferred T2I and I2V models from the dropdowns (labeled with recommended VRAM).
6.  **First Run:** The app automatically downloads selected models to the `models/` folder.
7.  **Generation:** User enters a prompt -> App generates Image -> App animates Video.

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
