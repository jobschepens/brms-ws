# Self-Declared AI Transparency

[![AI assistance: moderate](https://img.shields.io/badge/AI_assistance-moderate-8a5a00)](https://sfb1252.github.io/talks/about/ai-assistance-levels/)

This repository uses AI tools for drafting documentation, debugging code, and maintaining container/CI configurations. To make that usage transparent, we follow the four-level self-declaration scale used across the [CRC 1252 Workshop Series](https://sfb1252.github.io/talks/about/ai-assistance-levels/) (adapted from the [HIFIS self-declaration](https://www.hifis.net/news/2025/07/17/self-declared-ai-assistance/), CC BY 4.0, and aligned with the University of Cologne *KI-Richtlinie* §9.2).

## The Four Levels

| Badge | Level | What it means |
| --- | --- | --- |
| ![AI assistance: none](https://img.shields.io/badge/AI_assistance-none-2e6b3e) | **none** | No AI tools were used in writing or editing. |
| ![AI assistance: light](https://img.shields.io/badge/AI_assistance-light-0b6e8f) | **light** | AI was used for grammar, spelling, or sentence-level wording only; the author wrote the text. |
| ![AI assistance: moderate](https://img.shields.io/badge/AI_assistance-moderate-8a5a00) | **moderate** | AI was used to rewrite, summarise, debug, or suggest changes to work written by the author. |
| ![AI assistance: heavy](https://img.shields.io/badge/AI_assistance-heavy-a02c2c) | **heavy** | Text, code, or structure was primarily drafted by an AI tool from human-provided direction, then reviewed and edited by a human. |

## Repository Declarations

| Area | Level | Notes |
| --- | --- | --- |
| **Workshop tutorials & scripts** (`materials/scripts/`) | ![AI assistance: moderate](https://img.shields.io/badge/AI_assistance-moderate-8a5a00) | Statistical design, examples, and verification by the author; AI assisted with code examples, explanations, and debugging. |
| **Container, Binder & CI configs** (`Dockerfile`, `binder/`, `.github/`) | ![AI assistance: heavy](https://img.shields.io/badge/AI_assistance-heavy-a02c2c) | Drafted and iteratively refined with AI assistance, then tested and verified in CI (`verify-packages.R`). |
| **Repository documentation** (`README.md`, `README-*.md`) | ![AI assistance: heavy](https://img.shields.io/badge/AI_assistance-heavy-a02c2c) | Structured and rewritten with AI assistance from author-provided content and reviewed before publishing. |

## Models Used

The code and materials in this repository have been developed with the assistance of several AI models, including:

- **Anthropic Claude Sonnet 4 / 4.5** (via GitHub Copilot Education)
- **Google Gemini / Antigravity** (recent documentation, container, and workflow updates)

## Transparency Logs

Logs do not cover every minor edit, but key exploratory debugging and verification sessions are recorded here:

- [**Investigating Effect Size Discrepancy**](./Investigating%20Effect%20Size%20Discrepancy.md) — Investigation into a discrepancy between code effect size and hypothesis test estimates.

### Log Format

Logs generally include:

- **Model:** The AI agent/model used.
- **Date & Objective:** Context of the session.
- **Verification:** Steps taken by a human to verify the AI's output.

---

[← Back to Repository README](../README.md) · [CRC 1252 AI Assistance Levels](https://sfb1252.github.io/talks/about/ai-assistance-levels/)
