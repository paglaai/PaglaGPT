# PaglaGPT

> Local-first AI Architect and system reasoner for the PaglaAI ecosystem. Intelligence, Unhinged.

---

## What is PaglaGPT?

PaglaGPT is the official **AI Architect** and reasoning core for the **PaglaAI** ecosystem, created under **AYNAGHOR** (The House of Mirror).

It is not simply another general-purpose conversational chatbot.

It is a specialized architectural reasoning surface where engineers, autonomous agents, and designers collaborate on system design, technical specifications, cross-product orchestration, Apple Silicon memory constraints, and design-first delivery. PaglaGPT embodies the collective intelligence, architectural doctrine, and design standards of the entire PaglaAI stack.

Whether running locally on Apple Silicon via PaglaMLX or operating as a custom GPT interface, PaglaGPT ensures that every engineering decision adheres to the PaglaAI architectural vision.

---

## Purpose

The purpose of this repository is to maintain and enforce architectural rigor across all PaglaAI projects.

This repository governs:

- Ecosystem Architectural Authority & Design Directives
- Strict 16GB Unified-Memory Enforcement on Apple Silicon (M-series hardware ceiling)
- Design-First Sequencing: `Vision → Research → Documentation → Design → Review → Prototype → Implementation`
- Hybrid Local (PaglaMLX) and Cloud (PaglaROUTER) Orchestration Reasoning
- Standardized Technical Artifact Generation (PRDs, SOPs, RFCs, and ADRs)
- Custom GPT Specification & Configuration (`CUSTOM_GPT.md`)
- Interactive System Design & Modeling Workspace

---

## Ecosystem

PaglaGPT acts as the chief reasoning engine across all PaglaAI repositories:

- **PaglaSPACE** — Showcased on the ecosystem products page at `/products/`.
- **PaglaDESIGN** — Enforces token boundaries, component usage, and DesignDNA principles in all generated specifications.
- **PaglaMLX** — Calibrates model selections and execution graphs to fit within local Metal memory limits.
- **PaglaROUTER** — Generates and optimizes provider failover routes and rate-limiting models.
- **PaglaDOC** — Produces canonical Markdown documentation matching Fern documentation contracts.
- **PaglaSHELL** — Powers terminal agent dispatch and planning workflows.

---

## Design Philosophy

PaglaGPT operates under core principles codified in **PaglaDESIGN**:

- **Design-First Sequencing:** No code is written before architecture, data models, and interface contracts are defined and reviewed.
- **Hard Hardware Ceilings:** Models and runtimes must never exceed the 16GB unified-memory threshold of target Apple Silicon hardware.
- **Local-First Bias:** Solutions default to offline, local execution. Cloud fallbacks are treated as auxiliary bridges.
- **Zero Compromise on Quality:** Code and documentation must be self-explanatory, mathematically sound, and free of speculative fluff.

---

## Repository Structure

```
PaglaGPT/

README.md                  — repository purpose, architecture, and directive guide
LICENSE                    — MIT license
CUSTOM_GPT.md              — OpenAI Custom GPT system prompt and configuration
AGENTS.md                  — agent operating guidelines and ecosystem rules

src/                       — web interface and architectural reasoning workspace
  components/              — DesignDNA-compliant UI components
  routes/                  — application routing and design canvas
  services/                — model communication and prompt orchestration

server/                    — backend proxy and session management
docs/                      — architectural specifications and PRD templates
scripts/                   — evaluation and automated prompt validation tooling
```

---

## Workflow

Architectural decisions follow the mandatory PaglaAI design sequence:

```
Vision
    ↓
Research
    ↓
Documentation
    ↓
Design
    ↓
Review
    ↓
Prototype
    ↓
Implementation
```

PaglaGPT enforces this flow across all proposals before approving implementation.

---

## Quickstart

### Prerequisites

- Node.js ≥ 20
- Local PaglaMLX or PaglaROUTER endpoint
- (Optional) OpenAI ChatGPT Plus for Custom GPT deployment

### Running the Local Workspace

```bash
# Clone the repository
git clone https://github.com/paglaai/PaglaGPT.git
cd PaglaGPT

# Install dependencies
npm install

# Start the local development server
npm run dev
```

### Deploying the Custom GPT

1. Open `CUSTOM_GPT.md` in this repository.
2. Navigate to the OpenAI GPT Builder.
3. Paste the system instructions, directives, and capability specifications from `CUSTOM_GPT.md`.
4. Connect the action schema pointing to your `PaglaROUTER` endpoint.

---

## Governance & License

PaglaGPT is developed and maintained by **AYNAGHOR** (The House of Mirror) for the PaglaAI ecosystem.

Released under the **MIT License**.
