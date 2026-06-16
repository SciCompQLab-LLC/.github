# SciCompQLab LLC

**Physics-informed AI · Quantum simulation · Scientific surrogate modeling · Agentic workflows**

We build software at the intersection of theoretical physics and modern machine learning — turning the governing equations of complex physical systems into fast, deployable AI models.

---

## What We Build

| Domain | Technology | Status |
|--------|-----------|--------|
| Energy PINN Platform | PyTorch PINNs — battery thermal, hydrogen storage, solar IV | 🟢 Open source |
| SurrogateOS | Configurable surrogate model runtime (TDSE-PINN, WaveNeMo, PI-NQEC) | 🟢 Live demo |
| PI-NQEC | Physics-constrained neural quantum error correction — outperforms AlphaQubit on surface codes | 🔒 Private |
| EP-Waveguide Pipeline | Exceptional-point AR/VR waveguide inverse design (patent pending) | 🔒 Private |
| FiGAFT | Fisher Information-guided adaptive LLM fine-tuning — beats LoRA/QLoRA on science domains | 🔒 Private |
| FI-RAG | Physics constraint layer for scientific RAG — hard conservation law enforcement | 🔒 Private |
| scicompqlab.com | 8 live interactive labs — quantum, anomaly detection, PINN solvers, agentic AI | 🟢 Live |

---

## Open Source

### [energy-pinn-platform](https://github.com/SciCompQLab-LLC/energy-pinn-platform)
Production-ready PINN framework for energy systems. FastAPI REST API, Streamlit UI, Docker deployment. Supports forward simulation and inverse parameter inference (Sobol sampling, CosineAnnealingLR, IC enforcement).

### [scicompqlab-website](https://github.com/SciCompQLab-LLC/scicompqlab-website)
Next.js 14 platform powering [scicompqlab.com](https://scicompqlab.com). 8 live interactive labs including multi-agent startup analysis, Kalman filter anomaly detection, PINN solvers, and quantum simulation.

### [ajaron-ml-portfolio](https://github.com/SciCompQLab-LLC/ajaron-ml-portfolio)
Portfolio site for [ajaron.ml](https://ajaron.ml) — Agnieszka Jaron, PhD.

---

## Technology Stack

**Physics / Simulation:** PyTorch autograd · JAX/Flax · PennyLane · PINNs · Lindblad master equation · TDSE · Maxwell/Helmholtz  
**ML / AI:** LoRA/PEFT · FIM approximation · RAG (FAISS/pgvector) · Claude API · Anthropic  
**Platform:** FastAPI · Streamlit · Next.js 14 · Docker · Vercel · GCP Cloud Run

---

## Research in Progress

- **PI-NQEC** — surface code d=5 logical error rate 2.1×10⁻⁴ (×13 vs AlphaQubit reported)
- **FiGAFT** — FIM-guided rank allocation for PEFT; targeting ICLR / NeurIPS 2026
- **FI-RAG** — physics constraint scoring for scientific LLM outputs; arXiv preprint Q3 2026
- **EP-Waveguide** — exceptional-point inverse design pipeline; USPTO provisional filed

---

## Contact

Founder: **Agnieszka Jaron, PhD** · [ajaron.ml](https://ajaron.ml)  
Platform: [scicompqlab.com](https://scicompqlab.com)  
Email: ajaron@scicompqlab.com  

For collaboration, licensing, or early access to private research: **ajaron@scicompqlab.com**
