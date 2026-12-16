# Sachin A S

AI Engineer · CS Undergrad (Coimbatore, India) — LLMs on silicon, edge voice & vision, robotics, and multi-agent systems.

**[Portfolio](https://sachin0496.github.io)** · **[LinkedIn](https://linkedin.com/in/as-sachin)** · **[Hugging Face](https://huggingface.co/Sachin0496as)** · **[Kaggle](https://www.kaggle.com/sachin0496)** · **[Email](mailto:sachin0621as@gmail.com)** · **[llms.txt](https://sachin0496.github.io/llms.txt)**

---

I build and ship AI systems that run under real hardware constraints — locally on edge devices (Raspberry Pi 5, Arduino UNO Q, Snapdragon Hexagon NPU, Apple Silicon, MI300X/RTX GPUs) and in the cloud (FastAPI, Docker, AWS). My work spans custom inference kernels, multilingual voice and speech pipelines, computer vision for semiconductor metrology, autonomous fleet simulation, and policy-gated multi-agent automation.

### Selected Builds

| Project | What it does | Links |
| --- | --- | --- |
| **Gaja Alert** | Arduino UNO Q + Snapdragon Hexagon NPU cascade: YAMNet/XGBoost audio triggers YOLO + quantized `Qwen3-VL-4B` (W4A16, QAIRT) + multilingual TTS | [Code](https://github.com/Team-Highest/Gaja-alert) · [Write-up](https://sachin0496.github.io/projects/gaja-alert.md) |
| **Redline** | Zero-PyTorch Rust + HIP/ROCm batch-1 BF16 LLM inference engine for `Qwen3.8-27B` on AMD MI300X (−5.3% vs SGLang, −9.3% vs vLLM) | [Code](https://github.com/vhmaadhav/redline) · [Write-up](https://sachin0496.github.io/projects/redline.md) |
| **Drift-Sense** | CPU-only cross-magnification SEM/GDSII reference localizer with calibrated absence rejection (90.8% real SEM; IRIS 2027, IIT Madras) | [Code](https://github.com/vhmaadhav/semicon-driftsense) · [Write-up](https://sachin0496.github.io/projects/drift-sense.md) |
| **CrisisCrew** | Six coordinated MCP agents for incident triage, Bayesian root-cause ranking, and recovery behind a policy gate & hash-chained audit log | [Code](https://github.com/Sachin0496/crisiscrew) · [Write-up](https://sachin0496.github.io/projects/crisiscrew.md) |
| **PunarGati** | Offline physiotherapy coach on Snapdragon Hexagon NPU (MoveNet/RTMPose via ONNX Runtime QNN) with 7-language TTS & local LLM | [Code](https://github.com/Sachin0496/punargati) |
| **Rakshak-Edge** | Offline arm64 Android & Raspberry Pi 5 scam detector + SpinQuant INT4 `Llama 3.2 1B` receipt verifier (27/27 Android tests) | [Code](https://github.com/vhmaadhav/rakshak-edge) · [Write-up](https://sachin0496.github.io/projects/rakshak-edge.md) |
| **DocuMind** | 5-service Dockerized RAG over GitHub repos (FastAPI, Qdrant, PostgreSQL, Celery/Redis, Next.js) with reranking & citations | [Code](https://github.com/Sachin0496/production_rag) |
| **KSP Crime Copilot** | English & Kannada voice-to-SQL assistant with `sqlglot` read-only guardrails and local `Qwen3 8B` Ollama fallback | [Code](https://github.com/Sachin0496/datathon) |
| **Qwen 35B-A3B Runtimes** | Local MoE decode runtimes on consumer hardware: MLX fused Metal kernels (M4) and INT4 CUDA matvec kernels (RTX 4060) | [Code](https://github.com/Sachin0496/colibri_for_qwen3.6_35B_A3B) |
| **Mouna** | Offline silent lip-to-speech on phone NPU (LipLearner PyTorch → ONNX + browser DTW fallback; false triggers 23% → 7%) | [Code](https://github.com/Sachin0496/IQOO_Finals) · [Demo](https://mouna-spike.vercel.app) |
| **Audio Translator** | Multilingual speech-to-speech translation and dubbing pipeline (ASR → NMT → TTS) served via FastAPI | [Code](https://github.com/Sachin0496/Audio_Translator) |
| **Terra Mine & CAC 2027 Rover** | Autonomous haul-fleet simulator + Raspberry Pi HIL 3D digital twin (Top 10 / 7,500+); ROS 2 autonomous rover stack | [Rover](https://github.com/Sachin0496/cac-2027-rover) · [Write-up](https://sachin0496.github.io/projects/terra-mine.md) |

### Research, Recognition & Open Source

- **Publication:** Co-author of *Drift-Sense* — accepted for presentation at **IRIS 2027** (Shaastra, IIT Madras; Springer LNEE proceedings submitted).
- **Hackathons & Competitions:** **1st Prize (Track 1)**, Freshworks Great Agent Hackathon (`CrisisCrew`); **National 1st Runner-Up**, SEMICON India 2026 Applied Materials track (`Drift-Sense`); **Top 10 in track / 7,500+ teams**, Caterpillar Tech Challenge 2026 (`Terra Mine`); **2nd Prize**, Avanzare National Hackathon; **National Finalist**, Snapdragon Multiverse (`Gaja Alert`); **Finalist**, iQOO Hackathon Chennai (`Mouna`).
- **Experience & Credentials:** AI Intern, **Infosys Springboard** (2025 — predictive maintenance FastAPI + XGBoost); **NPTEL Star** (IIT Madras); **Cisco CCNA 1 & 2** (2026).
- **Open Artifacts:** [Hugging Face](https://huggingface.co/Sachin0496as) (`distilbert-finance-sentiment` ONNX Space & public datasets) · [Kaggle](https://www.kaggle.com/sachin0496) (30+ reproducible LLM/quantization notebooks) · [Portfolio plain-text index (`llms.txt`)](https://sachin0496.github.io/llms.txt)
