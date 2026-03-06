# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a static content project: an AI/ML Security Assessment Roadmap. It consists of a single interactive HTML page (`index.html`) and a companion Markdown version (`README.md`) covering a 30-week structured learning path for AI security professionals.

There is no build system, package manager, linter, or test suite. Changes are made directly to the HTML and Markdown files.

## Architecture

- **`index.html`** — Self-contained single-file interactive web app (HTML + inline CSS + inline JS). Uses JetBrains Mono and IBM Plex Sans via Google Fonts CDN. Dark theme with CSS custom properties in `:root`. Features expandable phase sections, tabbed content areas, and clickable resource links. All styles and scripts are inline — no external CSS/JS files.
- **`README.md`** — Plain Markdown version of the same roadmap content, structured with the same 6 phases.

## Content Structure (both files)

The roadmap has 6 phases, each with multiple topic sections containing descriptions and curated resource links:
1. Foundations (ML/AI fundamentals, LLM architecture, infrastructure, threat landscape)
2. Prompt Injection & LLM Attacks
3. Assessment Tooling (red teaming frameworks, scanners)
4. ML Pipeline & Model Attacks (poisoning, extraction, supply chain)
5. AI Governance & Compliance (NIST, EU AI Act, reporting)
6. Advanced & Specialization (agentic AI, RAG security, multimodal)

## Key Considerations

- When editing content, keep `index.html` and `README.md` in sync — they represent the same roadmap.
- The HTML file is large (~50KB) with all markup, styles, and scripts inline. Navigate by searching for phase headings or section titles.
- Resource links point to external sites (OWASP, MITRE ATLAS, GitHub repos, arxiv papers). Verify links are current before adding or modifying.
