Welcome to the Blender-Vibe-AI-Pipeline-Development wiki!
# BlenderVibeAI ⚡

**Zero-friction, fully portable Python + Blender AI pipeline with Vulkan GPU acceleration & automated self-healing execution.**

Designed specifically for low-end CPUs and 2 GB VRAM GPUs (NVIDIA Kepler GTX 765M & Intel HD Graphics targets).

---

## 🌟 Key Features

- **Hardware Acceleration via Vulkan**:
  Bypasses legacy Kepler CUDA 11/12 incompatibilities by utilizing Vulkan 1.1 tensor offloading (`n_gpu_layers=16`) to the 2 GB VRAM GPU, taking compute strain off the CPU.
- **Auto-Model Detection**:
  Scans `D:\projects\Cartoon ai\models\llm` and defaults to the fast, lightweight 1.1 GB model (`deepseek-r1-distill-qwen-1.5b-q4_k_m.gguf`), with dynamic model switching supported in the UI.
- **Autonomous Self-Healing Loop**:
  If a generated script triggers a Blender runtime or syntax error, the engine intercepts the traceback, injects it into the LLM context, and autonomously self-corrects the code (up to 2 retries) before completing.
- **Thread-Safe Blender Bridge Addon**:
  Compatible with Blender 3.6 through Blender 5.2 LTS. Executes Python commands on Blender's main loop via `bpy.app.timers` without thread deadlocks or crashes.
- **Dark-Mode Web Studio**:
  Responsive developer UI on `http://127.0.0.1:8000` with prompt presets, syntax-styled code viewer, Blender scene inspection, and visual self-healing timeline.
- **One-Click Portable Launch**:
  `app/run_portable.bat` handles environment setup, runtime checks, server initialization, and browser opening.

---

## 📁 Directory Structure

```
blender auto/
├── app/
│   ├── config.py            # Model auto-detection & hardware settings
│   ├── mcp_server.py        # Vulkan LLM engine & self-healing retry loop
│   ├── web_bridge.py        # FastAPI server & API endpoints
│   ├── requirements.txt     # Python dependencies
│   ├── run_portable.bat     # One-click portable launcher
│   ├── vcomp140.dll         # OpenMP runtime support library
│   └── static/
│       └── index.html       # Dark-mode Studio Web UI
├── blender_addon/
│   └── mcp_blender_bridge.py # Blender 3.6+ N-Panel bridge addon
├── tests/
│   ├── test_pipeline.py     # Live bridge & model verification
│   ├── test_api.py          # FastAPI endpoint verification
│   └── test_self_healing_unit.py # Error feedback & self-healing tests
└── README.md
```

---

## 🚀 Getting Started

### 1. Enable the Blender Bridge Addon

1. Open **Blender** (3.6, 4.x, or 5.2 LTS).
2. Go to the **Scripting** workspace, open `blender_addon/mcp_blender_bridge.py`, and click **Run Script** (or install as an Add-on via `Edit > Preferences > Add-ons > Install`).
3. In the 3D Viewport, press `N` to open the sidebar and select the **BlenderVibeAI** tab.
4. The bridge automatically starts listening on `127.0.0.1:9876`.

### 2. Launch BlenderVibeAI Studio

Double-click `app/run_portable.bat` or run:

```cmd
python -m uvicorn app.web_bridge:app --host 127.0.0.1 --port 8000
```

Open your browser to [http://127.0.0.1:8000](http://127.0.0.1:8000).

### 3. Generate & Automate

1. Type a natural language description (e.g., *"Create a procedural spiral staircase with wooden steps and metal railings"*).
2. Click **⚡ Generate & Run in Blender** (or press `Ctrl+Enter`).
3. Watch the real-time execution in Blender, view scene info, and inspect the self-healing timeline!
