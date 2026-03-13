# Etemenanqui — Project Wiki

> *"A machine language for machine minds."*
> **Etemenanqui Cognitive Compression Protocol v1.0 — Model B**
> *CNGSM · Cloves Nascimento · Founded March 13, 2026*

---

## Navigation

| Page | Description |
|------|-------------|
| [[Home]] | This page — project overview and status |
| [[Architecture]] | Model B spec: H2 inventory, CVC roots, markers, fusion rules |
| [[Lexicon]] | All 52 roots organized by domain |
| [[Benchmarks]] | Empirical results across 3 metric layers |
| [[MCP-Server]] | MCP tool reference — installation and all 7 tools |
| [[Integration-Guide]] | How to plug Etemenanqui into any LLM agent |
| [[Semantic-Evaluation]] | Rubric, scoring, and 0.91 audit results |
| [[Roadmap]] | Current status, open issues, next milestones |
| [[Contributing]] | How to add roots, submit benchmarks, report issues |
| [[FAQ]] | Common questions from engineers |

---

## What Is Etemenanqui?

Etemenanqui is an **artificial protocol language** — not a human language, not a programming language. It is a mathematically engineered compression layer that sits between human intent and LLM execution.

```
Human instruction (English)   →   Etemenanqui   →   LLM
"Initialize context window.        ran sok .          ↓
 Load grammar rules.               ler .           executes
 Set token limit."                 set tok lim .   correctly
```

**What it solves:** BPE tokenizers (GPT-4, Claude, etc.) were trained on English. Technical English averages **1.99 tokens/word**. Etemenanqui reduces that to **0.92 tokens/word** in code domains — a BPE ratio of **0.504** — cutting token costs nearly in half.

---

## Current Status

| Component | Status | Version |
|-----------|--------|---------|
| Model B Specification | ✅ Stable | 1.0.0 |
| Lexicon (seed) | ✅ 52 roots | 1.0.0 |
| Translator (EN/PT → ET) | ✅ Production | 1.0.0 |
| MCP Server | ✅ 7 tools | 1.0.0 |
| Semantic Evaluation | ✅ Score 0.91 | 1.0.0 |
| CI Pipeline | ✅ Passing | — |
| tiktoken real benchmark | 🔄 In progress | — |
| Tokenizer co-training | 📋 Roadmap | — |
| Domain expansion (medical) | 📋 Roadmap | — |
| Domain expansion (legal) | 📋 Roadmap | — |

---

## Key Numbers

| Metric | Value | Context |
|--------|-------|---------|
| BPE ratio — code domain | **0.504** | ~50% token savings vs English |
| BPE ratio — technical domain | **0.742** | ~26% token savings |
| tokens/word — Etemenanqui | **0.92** | vs 1.99 English code |
| Semantic score D1 (fidelity) | **2.95 / 3.0** | LLM-as-judge, 15 cases |
| Semantic score D3 (hallucination) | **3.00 / 3.0** | Zero invented steps |
| Overall semantic score | **0.91** | ✓✓✓ Production-ready |
| Lexicon roots | **52** | Seed — extensible |
| H2 inventory | **14 chars** | 10C + 4V |

---

## 5-Minute Quick Start

```bash
# 1. Clone
git clone https://github.com/clovesnascimento/etemenanqui.git
cd etemenanqui

# 2. Install
pip install "mcp[cli]" pydantic openai

# 3. Compress a prompt
python etemenanqui_translator.py

# 4. Run MCP server (for Claude Desktop or any MCP client)
python etemenanqui_mcp_server.py

# 5. Run semantic evaluation
python etemenanqui_eval.py --mode dry
```

---

## Repository Structure

```
etemenanqui/
├── README.md                    ← Official manifesto
├── ENGINEER_MANUAL.md           ← Full technical manual (EN, 828 lines)
├── lexicon.json                 ← 52 CVC roots + grammar markers
├── etemenanqui_translator.py    ← EN/PT → Etemenanqui module
├── etemenanqui_mcp_server.py    ← MCP Server (7 tools, 3 resources)
├── etemenanqui_mcp_pyproject.toml
├── etemenanqui_eval.py          ← Semantic evaluation suite
├── etemenanqui_pipeline.py      ← 3-layer metrics pipeline
├── tradutor_agente.py           ← Professional translator agent (DeepSeek)
├── corpus/
│   ├── corpus_tecnico_EN.txt    ← Reference English corpus
│   └── corpus_tecnico_ET.txt    ← Validated Etemenanqui corpus
├── logo.svg / logo_gold.svg     ← Visual assets
├── social_preview.svg
└── .github/workflows/
    └── validate.yml             ← CI: H2 + CVC + phonotactics
```

---

## The Philosophical Foundation

The project draws from two sources:

**Babel myth** (*Genesis 11:1–9*): humanity once shared one language — enabling ambitious construction — until fragmentation halted the work. Modern BPE tokenizers recreated this fragmentation: they split knowledge opaquely, wasting context and computation.

**Shannon's Information Theory** (1948): natural language carries ~50% structural redundancy. Every technical prompt sent in English pays this cost in full.

Etemenanqui is the engineering answer: eliminate redundancy, align with BPE mechanics, speak in the machine's native frequency.

> *The new tower has been built. And now, it speaks perfectly in the language of machines.*

---

*Wiki maintained by CNGSM · Last updated: March 2026*
