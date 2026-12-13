# AGI Atlas

A reading-first, single-file curriculum and career guide spanning **70 topics** across three tracks, where every concept lives in one canonical home topic with cross-track **See also** links:

1. **AI Engineering (24 topics):** Python, DSA, SQL, Backend APIs, Math for ML, Data Preparation & Feature Engineering, ML Fundamentals, Deep Learning, LLMs & APIs, Prompting, Context Engineering, Retrieval & RAG (including multilingual/code-switched retrieval), Structured Outputs & Tools, Agent Workflows, MCP & Skills, Agent Memory, Harness Engineering, Evaluation, Observability, Fine-Tuning & MLOps, Inference Engineering, Deployment & Cloud, AI Security & Reliability, and AI System Design.
2. **AI Research (23 topics):** Proofs & Discrete Math, Linear Algebra, Calculus & Autodiff, Probability, Statistical Inference, Information Theory, Optimization Theory, Statistical Learning Theory, Training Dynamics, Representation Learning, Vision & Multimodal, Probabilistic Generative Models, Diffusion & Flow Matching, Transformer Architecture, Pretraining, Reinforcement Learning, Post-Training & Alignment, Interpretability & Robustness, Paper Reading, Reproduction & Replication, Research Questions & Data Design, Controlled Experiments & Analysis, and Scientific Writing, Peer Review & Release.
3. **Hardware & Chips (23 topics):** Circuits, Semiconductors & CMOS, Binary Arithmetic & Formats, Combinational Logic, Sequential Logic & Timing, C/C++ for Systems, CPU Architecture & RISC-V, Memory Hierarchy & OS, Parallel Architecture, Performance Measurement, GPU Architecture, CUDA Programming, GPU Memory & Kernel Tuning, Matmul & Attention Kernels, Compilers & Triton, Quantization & Edge Inference, Distributed Training Systems, Verilog & SystemVerilog, RTL Design & Interfaces, Design Verification, AI Accelerator Architecture, FPGA Prototyping, ASIC Design & Physical Layout, and Timing, Signoff & Hardware Research.

## Features

- **Reading-first resources:** Every topic links directly to unique primary documentation, textbooks, and foundational papers, plus cross-topic **See also** links.
- **Progress checkboxes:** Plain subtopic checklists saved automatically in browser `localStorage` (`agi-atlas-progress-v3`, with one-time migration from earlier versions).
- **Projects, Interviews & Career:** 15 benchmarked project blueprints, 35 structured interview prompts, and evidence-first career templates across all three tracks.

## Run Locally

Open `index.html` directly in any modern browser, or serve it locally:

```bash
python -m http.server 8000
```
