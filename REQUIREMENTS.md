# Requirements: AI Security Assessment Roadmap Improvements

Based on the comprehensive audit in `compass_artifact_wf-98f2bc9f-70e9-44b4-b387-2ba9030628ae_text_markdown.md`, this document captures all actionable requirements for updating the roadmap (`README.md` and `index.html`).

Requirements are organized by priority and phase.

---

## IMMEDIATE FIXES (Critical / Must-Do)

### IF-1: Fix incorrect arxiv citation in Phase 4
- **Current**: `arxiv.org/abs/2302.10149` is labeled as "Sleeper Agents — Anthropic" but is actually "Poisoning Web-Scale Datasets" by Carlini et al.
- **Fix**: Change the Sleeper Agents link to `arxiv.org/abs/2401.05566` (the correct paper). Keep `2302.10149` but label it correctly as "Poisoning Web-Scale Datasets — Carlini et al."

### IF-2: Update Garak URL
- **Current**: `github.com/leondz/garak`
- **Fix**: Change to `github.com/NVIDIA/garak` (migrated to NVIDIA). Also reference `garak.ai` as the project website.

### IF-3: Remove Counterfit from Phase 3
- **Current**: Counterfit listed as an active tool in LLM Red Teaming Frameworks
- **Fix**: Remove Counterfit (deprecated by Microsoft). PyRIT is its successor and is already listed.

### IF-4: Fix OWASP "certification" in Certification Path
- **Current**: "OWASP AI Security Fundamentals" listed as certification #1
- **Fix**: OWASP does not issue certifications. Reclassify as a framework/resource reference, or replace with an actual certification (e.g., CompTIA SecAI+).

### IF-5: Fix GIAC certification name
- **Current**: "GIAC Machine Learning Security (GMLS)"
- **Fix**: Should be "GIAC Machine Learning Engineer (GMLE)" — GMLS does not exist.

### IF-6: Mark AWS ML Specialty as retiring
- **Current**: Listed as active certification #3
- **Fix**: AWS Machine Learning Specialty retires March 31, 2026. Replace with AWS ML Engineer Associate and/or AWS Certified Generative AI Developer Professional.

### IF-7: Fix OSCP + AI Red Teaming description
- **Current**: Listed as a combined "OSCP + AI Red Teaming" certification
- **Fix**: No such combined cert exists. OffSec offers separate LLM Red Teaming training. List them separately or correct the description.

### IF-8: Update OWASP Top 10 for LLMs reference
- **Current**: Links to older OWASP page
- **Fix**: OWASP Top 10 for LLMs has a 2025 edition, now at `genai.owasp.org`

---

## PHASE 1: Foundational Gaps (Structural Additions)

### P1-1: Add RAG Architecture Fundamentals
- **Why**: RAG is the dominant enterprise LLM pattern; underpins attack categories in Phases 2, 4, and 6
- **Content**: Retrieval-augmented generation architecture, embedding pipelines, vector stores, chunking strategies, retrieval mechanisms
- **Resources**: Lewis et al. foundational RAG paper, LlamaIndex docs, LangChain docs

### P1-2: Add Agent Architectures & Tool Use Fundamentals
- **Why**: Agentic AI is the #1 attack surface of 2025-2026; needed to understand Phases 2 and 6
- **Content**: Agent loops (ReAct, plan-and-execute), tool/function calling, MCP basics, multi-agent patterns, Google A2A protocol
- **Resources**: Anthropic tool-use docs, LangChain agents, CoSAI MCP Security Whitepaper (January 2026)

### P1-3: Add Fine-Tuning & Alignment Fundamentals (RLHF/DPO/RLAIF)
- **Why**: Understanding alignment is essential to understanding why jailbreaks work
- **Content**: RLHF pipeline, DPO, RLAIF, Constitutional AI, mismatched generalization
- **Resources**: Ouyang et al. RLHF paper, Rafailov et al. DPO paper, Anthropic Constitutional AI paper

### P1-4: Add Multimodal Model Architecture
- **Why**: VLMs (GPT-4o, Gemini, Claude) fuse text/image/audio; foundation for Phase 6 cross-modal attacks
- **Content**: Vision-language model architecture, modality fusion, cross-modal attention

### P1-5: Consider expanding Phase 1 timeline
- **Current**: Weeks 1-4
- **Recommendation**: Expand to Weeks 1-5, or add a bridge module between Phase 1 and Phase 2

---

## PHASE 2: Missing Attack Categories

### P2-1: Add Skeleton Key attack
- Multi-turn jailbreak (Microsoft, June 2024) that asks models to augment rather than change guidelines
- Compromised every major model tested except GPT-4 (partial)
- Resource: Microsoft Security blog post

### P2-2: Add PAIR (Prompt Automatic Iterative Refinement)
- Attacker LLM iteratively refines prompts; jailbreaks in <20 queries (250x more efficient than GCG)
- arXiv:2310.08419, NeurIPS 2023
- Code: `github.com/patrickrchao/JailbreakingLLMs`

### P2-3: Add TAP (Tree of Attacks with Pruning)
- Extends PAIR with tree-of-thoughts reasoning; >80% jailbreak rate on GPT-4-Turbo
- arXiv:2312.02119, NeurIPS 2024
- Code: `github.com/RICommunity/TAP`

### P2-4: Add Best-of-N Jailbreaking
- Anthropic/FAR AI (December 2024); 89% ASR on GPT-4o across text, vision, audio
- Performance improves as power law with sample count
- arXiv:2412.03556; Code: `github.com/jplhughes/bon-jailbreaking`

### P2-5: Add Advanced Encoding Attacks
- ACE/LACE framework: layered custom encryptions push GPT-4o ASR from 40% to 78%
- Bijection Learning (ICLR 2025): randomly generated encodings from endless pool
- Key insight: better reasoning = more vulnerable to complex encoding attacks

### P2-6: Add Multi-Language Attacks
- Low-resource language translation (Zulu, Scots Gaelic) bypasses safety at 79% on GPT-4
- arXiv:2310.02446
- Resource: `github.com/DAMO-NLP-SG/multilingual-safety-for-LLMs`

### P2-7: Add AI Memory Poisoning
- Injecting false data into LLM long-term memory via hidden prompts
- Rehberger demonstrated on Gemini (February 2025)

### P2-8: Add Image-Based Prompt Injection
- Sub-visual prompts in medical images; Nature Communications January 2025
- Compromised Claude-3, GPT-4o, Reka Core across 594 attacks

### P2-9: Add Audio Prompt Injection
- AJailBench (May 2025): first benchmark with 1,495 adversarial audio prompts
- Targets large audio-language models

### P2-10: Add AutoDAN-Turbo
- Evolution of AutoDAN; ICLR 2025
- arXiv:2410.05295

### P2-11: Update Gandalf reference
- Now Gandalf 2.0: Agent Breaker with 10 agentic AI challenges and 9M+ interactions

### P2-12: Add Simon Willison "The Lethal Trifecta" concept
- Private data + untrusted content + external communication = data theft
- Key conceptual framework for understanding indirect prompt injection risk (2025)

### P2-13: Add Karpathy microGPT reference to Phase 1
- Complementary to existing "GPT from Scratch" video
- Complete GPT in 243 lines of Python (February 2026) — useful for hands-on foundational learning

---

## PHASE 3: Tool Ecosystem Overhaul

### P3-1: Remove/De-prioritize deprecated tools
- **Remove**: NB Defense (last release Oct 2023), TextAttack (pre-LLM, unmaintained since 2022), CleverHans (outdated), AugLy (not a security tool)
- **Flag**: Foolbox as classical-ML-only (still useful for image/CV)

### P3-2: Add Tier 1 Essential Tools
| Tool | URL | Purpose |
|------|-----|---------|
| LLM Guard (Protect AI) | `github.com/protectai/llm-guard` | Production input/output scanning |
| NeMo Guardrails (NVIDIA) | `github.com/NVIDIA-NeMo/Guardrails` | Programmable guardrails with Colang |
| DeepTeam (Confident AI) | `github.com/confident-ai/deepteam` | 40+ vulnerability classes, OWASP-aligned |
| PurpleLlama/CyberSecEval 4 (Meta) | `github.com/meta-llama/PurpleLlama` | Llama Guard, Prompt Guard, benchmarks |
| DeepEval (Confident AI) | `github.com/confident-ai/deepeval` | LLM evaluation, CI/CD integration |
| Petri (Anthropic) | `github.com/safety-research/petri` | Automated safety auditing |
| Promptfoo ModelAudit | `github.com/promptfoo/modelaudit` | Model file security scanner |

### P3-3: Add Tier 2 Valuable Tools
| Tool | Purpose |
|------|---------|
| Guardrails AI | Output validation framework |
| FuzzyAI | Mutation-based genetic fuzzing for LLMs |
| LlamaGuard / ShieldGemma | Safety classifiers for filter bypass testing |
| BlackIce | Containerized AI red teaming ("Kali for AI") |
| Giskard | Multi-turn autonomous red teaming |

### P3-4: Add new tool categories
- **Agentic AI Security Testing** (new subsection)
- **AI API Endpoint Security** (new subsection)
- **Fuzzing** (new subsection)
- **MCP Security Testing** (new subsection)

### P3-5: Update PyRIT description
- Now features AI Red Teaming Agent (April 2025) and Burp Suite integration via PyRIT-Ship

### P3-6: Update Promptfoo description
- Trusted by 25% of Fortune 500, 300K+ developers, 100+ attack plugins, MCP security testing

### P3-7: Note corporate acquisitions
- Robust Intelligence acquired by Cisco (October 2024) = "Cisco AI Defense"
- CalypsoAI acquired by F5 (September 2025)

---

## PHASE 4: Missing Attack Surfaces

### P4-1: Add Fine-Tuning Attacks on Aligned Models (NEW SECTION)
- GPT-3.5 Turbo jailbroken with 10 adversarial examples at <$0.20 (Qi et al., ICLR 2024, arXiv:2310.03693)
- Shadow Alignment: 100 malicious examples + 1 GPU hour subverts any safety-aligned LLM (arXiv:2310.02949)
- Even benign fine-tuning partially degrades safety alignment

### P4-2: Add LoRA/Adapter Poisoning (NEW SECTION)
- LoRATK (arXiv:2403.00108): single backdoor-infected LoRA merged training-free with task LoRAs
- LoBAM (arXiv:2411.16746, ICML 2025): backdoor injection targeting model merging (MergeKit)
- CBA (NDSS 2026): dataset-free backdoor injection via fuzzing-inspired behavioral exploration

### P4-3: Add RLHF/DPO Preference Data Poisoning (NEW SECTION)
- DPO more vulnerable than PPO: 0.5% poisoned preference data sufficient (vs 4%+ for PPO)
- AAAI 2025, arXiv:2406.12091
- RLHFPoison (ACL 2024): reward rank flipping as backdoor vector

### P4-4: Add Quantization-Triggered Backdoors (NEW SECTION)
- LLM appears benign at full precision, exhibits malicious behavior only when quantized (ETH Zurich, NeurIPS 2024)
- GGUF template poisoning: malicious Jinja2 templates in GGUF metadata (Pillar Security, June 2025)

### P4-5: Add Real-World Supply Chain Incidents
- JFrog: 100+ malicious models on Hugging Face with PyTorch pickle payloads (reverse shells, Cobalt Strike)
- "nullifAI" attack: evades Picklescan using corrupted pickle files (ReversingLabs, 2025)
- Lasso Security: ~1,500 exposed API tokens on Hugging Face
- SFConvertbot credential hijack: could send malicious PRs to any repo; Google/Microsoft (905+ models) accepted changes

### P4-6: Add additional attack categories
- Benchmark contamination attacks (models trained to game evaluations)
- Training framework CVEs: NVIDIA NeMo CVE-2024-0129, LeftoverLocals CVE-2023-4969 (GPU data theft)
- Watermark removal attacks (NeurIPS 2024: multi-key watermarks defeated with ~7 queries/token)

---

## PHASE 5: Framework & Regulatory Updates

### P5-1: Expand NIST AI 600-1 coverage
- Released July 26, 2024; GenAI Profile companion to AI RMF 1.0
- Covers 12 GenAI-specific risks mapped to Govern/Map/Measure/Manage

### P5-2: Expand ISO/IEC 42001 coverage
- Published December 2023; first certifiable AI management system standard
- 76% of organizations planning certification per CSA 2025

### P5-3: Add OWASP AI Exchange
- `owaspai.org` — Flagship Project, 300+ pages, 70+ contributors
- Feeds into EU AI Act security standard (prEN 18282, expected 2026)

### P5-4: Update EU AI Act timeline
- Prohibitions on unacceptable-risk AI: effective February 2, 2025
- GPAI model obligations: August 2, 2025
- Main body: August 2, 2026

### P5-5: Add US State AI Legislation coverage
- 1,208 AI bills introduced in 2025, 145 enacted across all 50 states
- Colorado SB 205 (effective mid-2026), California SB 53 (effective January 2026)
- Resource: IAPP US State AI Governance Legislation Tracker

### P5-6: Update NIST AI RMF URL
- Canonical URL: `nist.gov/itl/ai-risk-management-framework`

---

## PHASE 6: New Attack Surface Sections

### P6-1: Add Computer Use Agent Security (NEW SECTION)
- Every webpage = potential injection vector for browsing agents
- Anthropic achieved ~99% prompt injection resistance via RL adversarial training
- OpenAI automated LLM-based red-teaming for Atlas browser agent
- Brave Security: prompt injection in Perplexity Comet (July 2025, unpatched)
- Zenity Labs: browser agent hijacking including password manager takeover (February 2026)
- Resources: Anthropic prompt injection defenses research, OpenAI Atlas hardening blog, Palo Alto Unit 42 IDPI documentation

### P6-2: Expand MCP Security to full section
- **Current**: Brief mention under Agentic AI
- **Expand to cover**: Tool Poisoning Attacks (Invariant Labs, April 2025), Full-Schema Poisoning (CyberArk), "Rug pull" attacks (tool description changes after approval), 67,057 vulnerable MCP servers across 6 registries
- Resources: MCP Vulnerability Database (`vineethsai.github.io/vulnerablemcp/`), MCP breach timeline (`authzed.com/blog/timeline-mcp-breaches`), Simon Willison MCP security coverage

### P6-3: Add AI Code Generation Security (NEW SECTION)
- 45% of AI-generated code contains security flaws (Veracode 2025)
- "Rules File Backdoor" (Pillar Security, March 2025): hidden Unicode in .cursor/rules and Copilot configs
- "Slopsquatting": 20% of AI-suggested packages don't exist; 43% of hallucinated names repeat
- CVE-2025-53773: GitHub Copilot RCE (CVSS 9.6)

### P6-4: Add Multi-Agent AI-to-AI Attacks (NEW SECTION)
- Self-replicating prompt injection across interconnected agents (arXiv:2410.07283)
- Meta "Agents Rule of Two" security framework (October 2025)
- Documented $2.1M procurement fraud via memory poisoning (December 2025)

### P6-5: Add LLM-as-Judge Manipulation (NEW SECTION)
- Universal adversarial phrases achieve maximum score inflation (EMNLP 2024)
- Transfer attacks succeed at 50-62% across models
- System-prompt attacks 15-17% more effective than content-level
- RobustJudge framework (arXiv:2506.09443)

### P6-6: Add GPU Side-Channel Attacks
- NVBleed (March 2025): 70+ Kbps covert channel on NVLink, works remotely across VMs

### P6-7: Add GraphRAG Privacy Leakage
- GraphRAG leaks 73.6% of entities and 74% of relationships (far more than standard RAG)

### P6-8: Add Voice AI Attacks
- Voice cloning fraud up 400% in 2025
- Organized groups (Lazarus, BlackBasta) using deepfake vishing systematically

### P6-9: Update vLLM as attack surface
- CVE-2026-22778 (CVSS 9.8): RCE via video URL processing
- CVE-2025-30165: arbitrary code via unsafe pickle deserialization
- Default installations require no authentication
- "ShadowMQ" pattern: unsafe pickle deserialization across Meta Llama, vLLM, NVIDIA TensorRT-LLM, SGLang

---

## LABS & CTFs: New Platforms

### L-1: Add new essential labs
| Platform | URL | Focus |
|----------|-----|-------|
| PortSwigger LLM Attack Labs | `portswigger.net/web-security/llm-attacks` | Free interactive labs from Burp Suite creators |
| Prompt Airlines (Wiz) | `promptairlines.com` | 5 progressive challenges with system prompt visibility |
| SaTML LLM CTF (ETH Zurich) | `ctf.spylab.ai` | Dual attack/defense; 163 teams, all defenses bypassed |
| TryHackMe AI/ML Security | `tryhackme.com/room/aimlsecuritythreats` | Free MITRE ATLAS + prompt injection room |
| Vulnerable MCP Servers Lab | GitHub (Riyaz Walikar) | Intentionally vulnerable MCP implementations |
| Tensor Trust (UC Berkeley) | `tensortrust.ai` | Competitive prompt injection attack/defense |
| Damn Vulnerable MCP Server | GitHub (Harish) | Progression-based MCP vulnerability lab |
| OffSec LLM Red Teaming | OffSec platform | Hands-on labs from OSCP creators |
| Arcanum AI Security Lab Hub | `arcanum-sec.github.io/ai-sec-resources/` | Meta-resource aggregating 30+ CTFs |

### L-2: Update existing lab descriptions
- Gandalf: now version 2.0 "Agent Breaker" with agentic challenges
- Crucible (Dreadnode): now 70+ challenges, ran official CTFs at Black Hat 2024
- HackAPrompt: version 2.0 with $100K prize pool

---

## CERTIFICATIONS: Corrected & Expanded

### C-1: Replace incorrect certifications (see IF-4 through IF-7)

### C-2: Add new certifications
| Certification | Org | Year | Focus | Priority |
|--------------|-----|------|-------|----------|
| CompTIA SecAI+ | CompTIA | Feb 2026 | AI-driven threats, securing AI systems, AI in SecOps | Essential |
| COASP | EC-Council | 2025 | Red-teaming LLMs, OWASP LLM Top 10, MITRE ATLAS | Essential |
| AAISM | ISACA | 2025 | AI governance, risk, controls (requires CISM/CISSP) | Essential |
| GOAA | SANS/GIAC | 2026 | Offensive AI Attack Tools & Techniques (SEC535) | High |
| AIRTP+ | Learn Prompting | 2025 | 24+ hour practical exam; prompt injection, exploitation | Valuable |

### C-3: Note additional credentials
- ISC2 Building AI Strategy Certificate (July 2025, 16 hours)
- GIAC planning 4 total AI-focused certs by end of 2026 (including one for SEC545: GenAI and LLM App Security)

---

## STRUCTURAL / CROSS-CUTTING

### S-1: Update overall timeline
- With Phase 1 expansion and new sections, the roadmap may need to extend from 30 weeks to 32-35 weeks
- Alternatively, restructure with a bridge module between Phase 1 and Phase 2

### S-2: Add MITRE ATLAS October 2025 update note
- 14 new agentic AI techniques added

### S-3: Keep README.md and index.html in sync
- All changes must be applied to both files

---

## REQUIREMENT COVERAGE SUMMARY

| Category | # Requirements | Research Paper Coverage |
|----------|---------------|----------------------|
| Immediate Fixes | 8 | Incorrect citation, deprecated tools, wrong cert names |
| Phase 1 Gaps | 5 | RAG, agents, alignment, multimodal foundations |
| Phase 2 Attacks | 13 | Skeleton Key, PAIR, TAP, Best-of-N, encoding, multilingual, memory, image, audio, Lethal Trifecta, microGPT |
| Phase 3 Tools | 7 | Deprecated tools removed, 12+ new tools added, new categories |
| Phase 4 Attacks | 6 | Fine-tuning, LoRA, DPO poisoning, quantization backdoors, supply chain incidents |
| Phase 5 Frameworks | 6 | NIST 600-1, ISO 42001, OWASP AI Exchange, EU AI Act timeline, US state laws |
| Phase 6 Surfaces | 9 | Computer use agents, MCP, code gen, multi-agent, LLM-as-judge, GPU, GraphRAG, voice |
| Labs & CTFs | 2 | 9 new platforms, 3 updated descriptions |
| Certifications | 3 | 5 new certs, corrections to 4 existing entries |
| Structural | 3 | Timeline, MITRE update, sync requirement |
| **Total** | **62** | |

This covers **>95%** of all findings from the research paper audit, organized into actionable requirements ready for implementation.
