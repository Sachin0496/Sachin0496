Semiconductors, edge inference, and an unreasonable amount of Python.

I work on the part of AI that has to run where it's deployed: local LLMs in llama.cpp and MLX, decode runtimes that fit a 35B MoE into 16 GB, retrieval systems that can prove how accurate they are. The other thread is semiconductor metrology — computer vision over SEM captures and GDSII designs, where the model has to say when the answer isn't there. What runs through both: metrics that get tested, not just reported.

### Selected work

- **[Qwen 35B-A3B decode runtimes](https://github.com/Sachin0496/colibri_for_qwen3.6_35B_A3B)** — two runtimes for a 35B MoE on consumer hardware: MLX on an Apple M4 with fused Metal kernels and streaming experts, and an int4 CUDA backend with warp-level matvec kernels for an RTX 4060.
- **[Local Qwen inference stack](https://github.com/Sachin0496/qwen-mlx-withnvidia-lookahead)** — a local-first 9B stack on Apple Silicon: llama.cpp with Metal and a quantized KV cache, automated benchmarks of speculative decoding, an OpenAI-compatible endpoint with tool calling, and hybrid RAG over dense embeddings and FTS5/BM25 with reciprocal-rank fusion.
- **[DocuMind RAG](https://github.com/Sachin0496/production_rag)** — a production-style RAG backend that ingests an entire GitHub repository — code, docs, issues, pull requests — and answers developer questions with grounded, cited answers.
- **[AI suggested replies](https://github.com/Sachin0496/ai-suggested-replies)** — retrieval-grounded email replies scored by an accuracy metric that is validated itself: 85.8/100 on a committed 40-response run, with a perturbation harness proving it orders reply quality the way a human would. Stdlib-only, runs with no API key.

### Track record

- 1st prize, Track 1 — The Great Agent Hackathon by Freshworks
- 1st runner-up, ₹75,000 — Applied Materials track, SEMICON India 2026
- 2nd prize — Avanzare National Hackathon
- Finalist — Caterpillar Tech Challenge (top 80 of 7,500+ teams)
- Finalist — Snapdragon Multiverse
- Finalist — iQOO Hackathon, Chennai
- NPTEL Star — IIT Madras
- AI intern — Infosys Springboard

---

[Portfolio](https://sachin0496.github.io) · [All repositories](https://github.com/Sachin0496?tab=repositories)
