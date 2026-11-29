# AI Architecture Blueprint — Harness, Guardrails & LLM Core

[![Launch Interactive Blueprint](https://img.shields.io/badge/▶_Open_Interactive_Blueprint-0ea5e9?style=for-the-badge)](https://yorigins-0.github.io/ai-architecture-blueprint/)

An interactive visual blueprint explaining how modern production AI systems are engineered around a probabilistic LLM core. Designed with analogies to **bioinformatics QC pipelines**, this tool breaks down the deterministic layers required to make AI reliable.

## What's Inside

* **Input Guardrails:** Prompt injection detection, PII masking, and scope validation.
* **AI Harness (Orchestration):** Agent loop, tool calling, context management (RAG), and state handling.
* **Probabilistic LLM Core:** Treating the model as an API/compute engine with constrained decoding.
* **Output Guardrails & Auto-Retry:** Strict Pydantic schema validation, deterministic checks, and semantic verification.
* **Observability & Evals (QC):** Tracing, token/latency monitoring, and automated golden-dataset evaluations.

## Interactive Features

* **Layer Filtering:** Isolate Input Rails, Harness, LLM Core, Output Rails, or Observability.
* **Technical Inspector:** Click any block to view its architecture role, bioinformatics analogy, Python/Pydantic code snippet, and standard tool stack.
* **Live Flow Simulator:** Run 3 animated scenarios (*Standard + Tool Call*, *Prompt Injection Blocked*, and *Validation Error + Auto-Retry*) with a live telemetry console.

## Run Locally

No build step required. Clone the repository and open `index.html` in any modern browser:

```bash
git clone [https://github.com/yorigins-0/ai-architecture-blueprint.git](https://github.com/yorigins-0/ai-architecture-blueprint.git)
cd ai-architecture-blueprint
