# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

AI/ML Security Assessment Roadmap — a structured 30-week learning path for red teamers, AI safety engineers, ML security researchers, and auditors. The project is a **static content site** with no build system, package manager, or backend. It ships as two parallel representations of the same roadmap content:

- **`index.html`** — Self-contained interactive single-page web app (~60KB, HTML + inline CSS + inline JS)
- **`README.md`** — Plain Markdown version of the identical content

Supporting documents:
- **`REQUIREMENTS.md`** — Prioritized list of planned improvements, organized by phase
- **`compass_artifact_*.md`** — Comprehensive audit with gap analysis and recommended additions

## Build / Run / Test

There is **no build step, no dependencies, and no test suite**.

- To preview: open `index.html` directly in a browser (`file://` or any static server)
- To validate: visually inspect in a browser; check that all external links resolve
- No linter, formatter, or CI pipeline is configured

## Architecture

### index.html

A single-file interactive web app with everything inline:

- **CSS**: Dark theme using CSS custom properties defined in `:root` (key vars: `--bg`, `--surface`, `--border`, `--accent`, `--text`, `--green`). Fonts: JetBrains Mono (headings/code) and IBM Plex Sans (body text) loaded from Google Fonts CDN.
- **JS**: Vanilla JavaScript at the bottom of the file. Handles phase expand/collapse, topic checkbox state (persisted to `localStorage`), tab switching (Roadmap / Weekly Habit / Labs / Certs), overall progress calculation, and weekly streak tracking. No frameworks or libraries.
- **HTML structure**: Header with progress bar and tabs, then a `.content` div containing `.tab-panel` sections. The Roadmap panel has `.phase` blocks, each with a `.phase-header` (clickable) and `.phase-body` (expandable) containing `.topic` cards with `.topic-checkbox`, description, and `.topic-links`.

Key CSS classes for navigation:
- `.phase` — top-level phase container (6 total)
- `.topic` — individual learning topic within a phase
- `.topic-link-tag.learn` — green-styled resource link (articles, papers)
- `.topic-link-tag.tool` — blue-styled resource link (tools, frameworks)
- `.tab` / `.tab-panel` — tab navigation system

### README.md

Standard Markdown with `## Phase N` headings mirroring the HTML phases. Each topic is an `### H3` heading followed by a description paragraph and emoji-prefixed resource links.

## Content Structure

The roadmap has 6 phases, each containing multiple topic sections with descriptions and curated external resource links:

1. **Foundations** (Weeks 1-5) — ML/AI fundamentals, LLM architecture, RAG, agents, fine-tuning, infrastructure, threat landscape
2. **Prompt Injection & LLM Attacks** (Weeks 6-10) — jailbreaks, indirect prompt injection, multi-turn attacks
3. **Assessment Tooling** (Weeks 11-15) — red teaming frameworks (PyRIT, Garak), scanners, evaluation harnesses
4. **ML Pipeline & Model Attacks** (Weeks 16-21) — data poisoning, model extraction, supply chain, adversarial ML
5. **AI Governance & Compliance** (Weeks 22-25) — NIST AI RMF, EU AI Act, assessment reporting
6. **Advanced & Specialization** (Weeks 26-35+) — agentic AI security, RAG attacks, multimodal, MCP

## Key Conventions

- **Keep `index.html` and `README.md` in sync.** They represent the same roadmap. Any content change must be applied to both files.
- **The HTML file is large.** Navigate by searching for phase headings (e.g., "Phase 3") or topic names rather than scrolling.
- **Resource links are external.** They point to OWASP, MITRE ATLAS, GitHub repos, arxiv papers, vendor docs. Verify URLs are live before adding or modifying.
- **Link styling convention in HTML:** Use `class="topic-link-tag learn"` for educational resources (papers, courses, docs) and `class="topic-link-tag tool"` for tools and frameworks.
- **Markdown link convention:** Prefix with emoji indicators — `📖` for learning resources, `⚙` for tools.
- **No trailing whitespace or mixed indentation.** The HTML uses 2-space indentation throughout.
- **localStorage keys:** The JS persists user progress under keys prefixed with the topic/phase structure. Changing topic IDs or order will reset user progress.

## Known Issues / Planned Work

See `REQUIREMENTS.md` for the full backlog. Key items include fixing incorrect arxiv citations, updating deprecated tool URLs (e.g., Garak moved to NVIDIA), removing deprecated tools (Counterfit), and correcting certification listings.
