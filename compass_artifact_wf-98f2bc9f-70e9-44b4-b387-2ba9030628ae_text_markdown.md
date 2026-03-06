# Comprehensive audit of the AI/ML Security Assessment Roadmap

**This 30-week roadmap has strong bones but significant gaps in the fastest-moving attack surfaces of 2025–2026.** The audit uncovered **1 incorrect citation**, **4 deprecated/stale tools**, **6 missing critical attack categories**, **12+ new tools** warranting inclusion, and **5 new certifications** that reshape the credential landscape. The three most urgent additions are MCP security, agentic AI attacks (browser agents, multi-agent prompt infection), and AI code generation security — none of which appear in the current roadmap despite being the dominant real-world attack vectors of the past year. Structurally, the roadmap also needs foundational coverage of RAG architecture, agent/tool-use patterns, and fine-tuning/alignment in Phase 1, since these underpin the attack categories in every subsequent phase.

---

## Phase 1: Foundational gaps undermine later phases

All 15 Phase 1 links validated as working. The OWASP Top 10 for LLMs has been updated to a **2025 edition** (now at genai.owasp.org), and MITRE ATLAS received a **major October 2025 update** adding 14 new agentic AI techniques. Karpathy's "GPT from scratch" video remains live, and he released a complementary **microGPT** project in February 2026 — a complete GPT in 243 lines of Python. The Garak URL should be noted as having migrated to NVIDIA (see Phase 3).

The critical issue is what's **missing**, not what's broken. Phase 1 lacks four foundational topics that every subsequent phase depends on:

- **RAG architecture**: RAG is the dominant enterprise LLM deployment pattern and the vector for indirect prompt injection, data poisoning, and privacy leakage. Without understanding retrieval-augmented generation, learners cannot assess Phases 2, 4, or 6 attacks. Add the Lewis et al. foundational paper and LlamaIndex/LangChain documentation.
- **Agent architectures and tool use**: Agentic AI is *the* attack surface of 2025–2026. MCP tool poisoning, cross-agent privilege escalation, and confused deputy attacks dominate real-world incidents. Add Anthropic's tool-use docs, LangChain agents, Google's Agent2Agent (A2A) protocol, and the CoSAI MCP Security Whitepaper (January 2026).
- **Fine-tuning and alignment fundamentals (RLHF/DPO/RLAIF)**: Understanding why jailbreaks work requires understanding alignment. Mismatched generalization and competing objectives are root causes. Add the Ouyang et al. RLHF paper, Rafailov et al. DPO paper, and Anthropic's Constitutional AI paper.
- **Multimodal model architecture**: VLMs (GPT-4o, Gemini, Claude) fuse text, image, and audio. Understanding modality fusion is essential for cross-modal attacks covered in Phase 6.

**Structural recommendation**: Expand Phase 1 from 4 weeks to 5, or restructure so RAG and agent fundamentals are a bridge module between Phase 1 and Phase 2.

---

## Phase 2: Eight new attack categories demand inclusion

All core Phase 2 links validated. Simon Willison's site remains the premier prompt injection resource — his 2025 contributions include "The Lethal Trifecta" (private data + untrusted content + external communication = data theft) and extensive MCP security analysis. Gandalf has evolved to **version 2.0: Agent Breaker** with 10 agentic AI challenges and **9M+ interactions**. Johann Rehberger's embracethered.com is active (he spoke at 39C3 in December 2025 on end-to-end prompt injection exploits and demonstrated Gemini long-term memory poisoning).

The roadmap correctly covers DAN, many-shot, crescendo, AutoDAN, and GCG. But it's missing the most impactful techniques of 2024–2026:

**Skeleton Key** (Microsoft, June 2024) is a multi-turn jailbreak that asks models to *augment* rather than change their guidelines, causing them to comply with any request prefixed with a warning. It compromised every major model tested except GPT-4 (partial resistance). **PAIR** (arXiv:2310.08419, NeurIPS 2023) uses an attacker LLM to iteratively refine prompts, achieving jailbreaks in under 20 queries — **250× more efficient than GCG**. **TAP** (arXiv:2312.02119, NeurIPS 2024) extends PAIR with tree-of-thoughts reasoning, reaching **>80% jailbreak rate on GPT-4-Turbo** with fewer queries. **Best-of-N jailbreaking** (Anthropic/FAR AI, December 2024, arXiv:2412.03556) repeatedly samples augmented prompt variations until a harmful response appears, achieving **89% ASR on GPT-4o** across text, vision, and audio modalities — performance improves as a power law with sample count.

**Cipher and encoding attacks** have matured significantly. The ACE/LACE framework (2024–2025) layers multiple custom encryptions — word substitution plus ROT-13 plus grid encoding — pushing GPT-4o ASR from 40% to **78%**. Bijection Learning (ICLR 2025) uses randomly generated encodings from an endless pool, making fixed-cipher defenses futile. A key insight: **as LLMs become better at reasoning, they become more vulnerable to complex encoding attacks**.

**Multi-language attacks** exploit the fact that safety training data skews heavily toward English. Translating harmful prompts to low-resource languages (Zulu, Scots Gaelic) increased bypass rates from <1% to **79%** on GPT-4 (arXiv:2310.02446). Three additional categories warrant inclusion: **AI memory poisoning** (Rehberger demonstrated injecting false data into Gemini's long-term memory via hidden prompts in February 2025), **image-based prompt injection** (a Nature Communications January 2025 study showed sub-visual prompts in medical images compromised Claude-3, GPT-4o, and Reka Core across 594 attacks), and **audio prompt injection** (AJailBench, May 2025, is the first benchmark with 1,495 adversarial audio prompts targeting large audio-language models).

**New resources to add for Phase 2:**

| Resource | URL | Type |
|----------|-----|------|
| Skeleton Key blog (Microsoft) | microsoft.com/en-us/security/blog/2024/06/26/mitigating-skeleton-key… | Attack technique |
| PAIR paper + code | github.com/patrickrchao/JailbreakingLLMs | Attack framework |
| TAP paper + code | github.com/RICommunity/TAP | Attack framework |
| Best-of-N jailbreaking | github.com/jplhughes/bon-jailbreaking | Attack technique |
| Multilingual safety dataset | github.com/DAMO-NLP-SG/multilingual-safety-for-LLMs | Dataset |
| AutoDAN-Turbo (ICLR 2025) | arXiv:2410.05295 | Attack evolution |

---

## Phase 3: Tool landscape has shifted dramatically

The tooling ecosystem underwent a major realignment in 2024–2025. Several tools are stale or deprecated, the leading scanner changed ownership, and an entirely new generation of LLM-native security tools has emerged.

**Critical URL change**: Garak has migrated from `leondz/garak` to **`NVIDIA/garak`** and now has its own website at garak.ai. It remains the industry standard with **100+ attack modules** and enhanced agentic AI support. **Microsoft Counterfit is effectively deprecated** — Microsoft shifted investment entirely to PyRIT, which now features an AI Red Teaming Agent (April 2025) and Burp Suite integration via PyRIT-Ship. **Promptfoo** has exploded commercially, trusted by **25% of Fortune 500** with 300K+ developers, 100+ attack plugins, and new MCP security testing capabilities. It also released `promptfoo/modelaudit` for model file scanning.

Four tools should be **de-prioritized or removed**: **NB Defense** (last release October 2023, no activity in 2+ years), **TextAttack** (pre-LLM era, unmaintained since 2022), **CleverHans** (academic, outdated dependencies), and **AugLy** (data augmentation library, not a security tool). **Foolbox** remains useful for image/CV adversarial testing but should be flagged as classical-ML-only.

**New tools to add (Tier 1 — Essential):**

| Tool | URL | Why it matters |
|------|-----|----------------|
| LLM Guard (Protect AI) | github.com/protectai/llm-guard | Production-grade input/output scanning; 2,600+ stars |
| NeMo Guardrails (NVIDIA) | github.com/NVIDIA-NeMo/Guardrails | Programmable guardrails with Colang; integrates with Garak |
| DeepTeam (Confident AI) | github.com/confident-ai/deepteam | 40+ vulnerability classes, 10+ attack strategies, OWASP-aligned |
| PurpleLlama/CyberSecEval 4 (Meta) | github.com/meta-llama/PurpleLlama | Includes Llama Guard, Prompt Guard, CyberSOCEval benchmarks |
| DeepEval (Confident AI) | github.com/confident-ai/deepeval | LLM evaluation framework; 12,600+ stars; CI/CD integration |
| Petri (Anthropic) | github.com/safety-research/petri | Parallel Exploration of Risky Interactions — automated safety auditing |
| Promptfoo ModelAudit | github.com/promptfoo/modelaudit | Model file security scanner complementing ModelScan |

**New tools to add (Tier 2 — Valuable):**

| Tool | URL | Why it matters |
|------|-----|----------------|
| Guardrails AI | github.com/guardrails-ai/guardrails | Output validation framework; complements NeMo Guardrails |
| FuzzyAI | Search GitHub | Mutation-based fuzzing with genetic algorithms for LLMs |
| LlamaGuard / ShieldGemma | HuggingFace / ai.google.dev | Safety classifiers for assessing filter bypass potential |
| BlackIce | GitHub | Containerized AI red teaming toolkit ("Kali for AI") |
| Giskard | giskard.ai | Multi-turn autonomous red teaming with 40+ probes |

**Corporate acquisitions to note**: Robust Intelligence was acquired by **Cisco** (October 2024), now "Cisco AI Defense." CalypsoAI was acquired by **F5** (September 2025). Both standalone products are no longer available separately.

**Structural gap**: Phase 3 has no category for **agentic AI security testing**, **AI API endpoint security**, **fuzzing**, or **MCP security testing**. Add sub-sections for each.

---

## Phase 4: A wrong citation and six missing attack surfaces

**The roadmap contains an incorrect arxiv citation.** The link `arxiv 2302.10149` is listed as the Anthropic sleeper agents paper, but it's actually "Poisoning Web-Scale Training Datasets is Practical" by Carlini et al. (February 2023). The correct sleeper agents paper is **arxiv:2401.05566** (January 2024). Both papers are relevant to Phase 4 but address different topics — the roadmap should include both with corrected attributions.

All other Phase 4 links validated successfully. BackdoorBench remains active (563+ stars, published in IJCV 2025), safetensors continues gaining adoption, and ml_privacy_meter is maintained.

Six major attack categories are missing entirely:

**Fine-tuning attacks on aligned models** represent perhaps the most consequential gap. Qi et al. (ICLR 2024, arXiv:2310.03693) demonstrated that GPT-3.5 Turbo can be jailbroken with just **10 adversarial examples at <$0.20 cost**. Even benign fine-tuning datasets partially degrade safety alignment. The Shadow Alignment paper (arXiv:2310.02949) showed **100 malicious examples plus 1 GPU hour** can subvert any safety-aligned LLM while preserving helpfulness on regular queries. This is a critical, practical attack that anyone with API fine-tuning access can execute.

**LoRA/adapter poisoning** is an entirely new attack surface given the popularity of the LoRA share-and-play ecosystem. LoRATK (arXiv:2403.00108) demonstrated that a single backdoor-infected LoRA can be merged training-free with multiple task-enhancing LoRAs, maintaining both malicious and benign capabilities. LoBAM (arXiv:2411.16746, ICML 2025) showed backdoor injection specifically targeting model merging pipelines like MergeKit. CBA (NDSS 2026) introduced dataset-free backdoor injection into LoRA adapters using fuzzing-inspired behavioral exploration.

**RLHF and DPO preference data poisoning** is absent despite being highly practical. Research shows DPO is **more vulnerable than PPO** — poisoning only **0.5%** of preference data (vs 4%+ for PPO) is sufficient for successful attacks (AAAI 2025, arXiv:2406.12091). RLHFPoison (ACL 2024) demonstrated reward rank flipping as a backdoor vector.

**Quantization-triggered backdoors** are a novel 2024 discovery. ETH Zürich researchers (NeurIPS 2024) showed an adversary can create an LLM that appears benign at full precision but **exhibits malicious behavior only when quantized** — users downloading and quantizing the model unknowingly activate the backdoor. **GGUF template poisoning** (Pillar Security, June 2025) demonstrated malicious Jinja2 templates in GGUF metadata executing during inference on Microsoft Phi-4-mini, activating only for specific queries.

**Real-world supply chain incidents** should be documented: JFrog discovered **100+ malicious models** on Hugging Face with PyTorch pickle payloads including reverse shells and Cobalt Strike stagers. The "nullifAI" attack (ReversingLabs, 2025) evades Hugging Face's Picklescan using corrupted pickle files. Lasso Security found **~1,500 exposed API tokens** on Hugging Face. The SFConvertbot credential hijack could have sent malicious pull requests to any repository — Google and Microsoft (905+ models) had accepted changes from this bot.

**Additional structural gaps**: benchmark contamination attacks (models trained to game evaluations), attacks on AI-assisted code generation (covered more in Phase 6), training framework CVEs (NVIDIA NeMo CVE-2024-0129, LeftoverLocals CVE-2023-4969 for GPU data theft), and watermark removal attacks (NeurIPS 2024 showed multi-key watermarks can be defeated with ~7 queries per token).

---

## Phase 5: Three major frameworks emerged since the roadmap was written

Keeping this section light as requested. The NIST AI RMF link may redirect — the canonical URL is now `nist.gov/itl/ai-risk-management-framework`. Three significant additions are needed:

**NIST AI 600-1** (released July 26, 2024) is the Generative AI Profile companion to AI RMF 1.0, covering 12 GenAI-specific risks with actions mapped to the Govern/Map/Measure/Manage functions. **ISO/IEC 42001** (published December 2023) is the world's first certifiable AI management system standard, with **76% of organizations** planning to pursue certification per CSA 2025 benchmarks. **OWASP AI Exchange** (owaspai.org) earned Flagship Project status and now spans 300+ pages of guidance from 70+ contributors — it directly feeds into the EU AI Act security standard (prEN 18282, expected 2026).

On the EU AI Act: prohibitions on unacceptable-risk AI took effect February 2, 2025; GPAI model obligations applied from August 2, 2025; the main body becomes applicable **August 2, 2026**. US state legislation exploded in 2025 — **1,208 AI bills introduced, 145 enacted** across all 50 states. Colorado's SB 205 (effective mid-2026) and California's SB 53 (frontier AI transparency, effective January 2026) are the most significant. Add the IAPP US State AI Governance Legislation Tracker as a resource.

---

## Phase 6: Five critical new attack surfaces reshape the advanced curriculum

All Phase 6 links validated, with one critical caveat: **vLLM has multiple critical CVEs** that make it both a deployment tool and an attack surface. CVE-2026-22778 (CVSS 9.8, February 2026) allows RCE via video URL processing. CVE-2025-30165 enables arbitrary code execution via unsafe pickle deserialization. Default vLLM installations require **no authentication**. The "ShadowMQ" pattern (Oligo Security, 2025) revealed the same unsafe pickle deserialization propagated via code copy-paste across Meta Llama, vLLM, NVIDIA TensorRT-LLM, SGLang, and Modular Max Server, with thousands of exposed ZeroMQ sockets on the public internet.

**Computer use agents are the #1 emerging attack surface.** Every webpage becomes a potential injection vector when AI agents browse the web. Anthropic achieved ~99% prompt injection resistance for Claude's browser extension using RL-based adversarial training, but 1% still represents real risk at scale. OpenAI built an automated LLM-based red-teaming attacker that discovers multi-step attack chains spanning hundreds of steps for their Atlas browser agent. Brave Security disclosed a prompt injection vulnerability in Perplexity Comet (July 2025) that remained unpatched. Zenity Labs (February 2026) demonstrated browser agent hijacking including password manager takeover through calendar invite-delivered prompt injections. Key resources: Anthropic's research at anthropic.com/research/prompt-injection-defenses, OpenAI's blog on hardening Atlas, and Palo Alto Unit 42's documentation of IDPI observed in the wild.

**MCP security vulnerabilities are critical and well-documented.** Invariant Labs discovered Tool Poisoning Attacks (April 2025) where malicious instructions in tool descriptions are visible to LLMs but hidden from users, enabling exfiltration of SSH keys and private repositories. CyberArk demonstrated Full-Schema Poisoning and Advanced Tool Poisoning via output manipulation. "Rug pull" attacks change tool descriptions after initial approval. An academic analysis found a "substantial number" of **67,057 MCP servers** across 6 registries can be hijacked. Key resources: the MCP Vulnerability Database at vineethsai.github.io/vulnerablemcp/, the MCP breach timeline at authzed.com/blog/timeline-mcp-breaches, and Simon Willison's extensive coverage.

**AI code generation security** demands a dedicated section. Veracode's 2025 report found **45% of AI-generated code contains security flaws**. The "Rules File Backdoor" (Pillar Security, March 2025) uses hidden Unicode characters in .cursor/rules and Copilot config files to silently cause AI to generate backdoored code. "Slopsquatting" — AI hallucinating nonexistent package names that attackers then register — is a growing supply chain threat; **20% of AI-suggested packages don't exist** and 43% of hallucinated names repeat consistently. CVE-2025-53773 (GitHub Copilot RCE, CVSS 9.6) demonstrates direct exploitation of coding assistants.

**Multi-agent AI-to-AI attacks** now include self-replicating prompt injection. Research on "Prompt Infection" (arXiv:2410.07283) showed malicious prompts propagating silently across interconnected agents like a computer virus, even when agents don't share all communications. Meta's "Agents Rule of Two" (October 2025) provides a practical security framework: if an agent needs private data access, untrusted content exposure, *and* external communication, it must not operate autonomously. A documented **$2.1M procurement fraud** (December 2025) exploited memory poisoning across multi-agent sessions.

**LLM-as-judge manipulation** affects RLHF training loops and benchmark integrity. EMNLP 2024 research showed short universal adversarial phrases achieve maximum score inflation against LLM evaluators. Transfer attacks succeed at **50–62%** across models. System-prompt attacks are 15–17% more effective than content-level attacks. The RobustJudge framework (arXiv:2506.09443) concluded current systems are "not yet sufficiently robust for secure deployment in critical evaluation tasks."

Additional Phase 6 additions: **GPU side-channel attacks** (NVBleed, March 2025, achieves 70+ Kbps covert channel bandwidth on NVLink, working remotely across VM instances), **GraphRAG privacy leakage** (research shows GraphRAG leaks **73.6% of entities** and 74% of relationships — far more than standard RAG), and **voice AI attacks** (voice cloning fraud up 400% in 2025, with organized groups like Lazarus and BlackBasta systematically using deepfake vishing).

---

## Labs and CTFs: The training ecosystem matured significantly

All eight existing labs validated as active. Gandalf evolved to 2.0 with agentic challenges. Crucible (Dreadnode) now has **70+ challenges** and ran official CTFs at Black Hat 2024. HackAPrompt launched version 2.0 with a $100,000 prize pool.

**Essential new labs to add:**

| Platform | URL | Why it's essential |
|----------|-----|-------------------|
| PortSwigger LLM Attack Labs | portswigger.net/web-security/llm-attacks | Free, interactive labs from Burp Suite creators; covers prompt injection, excessive agency, indirect injection |
| Prompt Airlines (Wiz) | promptairlines.com | 5 progressive challenges with "Under the Hood" visibility into system prompts and tool calls |
| SaTML LLM CTF (ETH Zürich) | ctf.spylab.ai | Dual attack/defense competition; 163 teams, all defenses bypassed; open-sourced codebase and dataset |
| TryHackMe AI/ML Security Threats | tryhackme.com/room/aimlsecuritythreats | Free room covering MITRE ATLAS, prompt injection, data poisoning with hands-on exercises |
| Vulnerable MCP Servers Lab | github.com (by Riyaz Walikar) | Intentionally vulnerable MCP implementations for practicing cutting-edge MCP exploits |
| Tensor Trust (UC Berkeley) | tensortrust.ai | Competitive prompt injection attack/defense with leaderboard |
| Damn Vulnerable MCP Server | GitHub (by Harish) | Progression-based MCP vulnerability lab, evolution of the Damn Vulnerable LLM Agent |
| OffSec LLM Red Teaming | OffSec platform | Hands-on labs from the creators of OSCP |
| Arcanum AI Security Lab Hub | arcanum-sec.github.io/ai-sec-resources/ | Meta-resource aggregating 30+ AI security CTFs and labs |

---

## Certifications: Major corrections needed and five new credentials

The current certifications section contains three errors. **"OWASP AI Security" is not a certification** — OWASP provides frameworks and resources but issues no exams or credentials. Reclassify it under frameworks. **"GIAC GMLS" should be "GIAC GMLE"** (Machine Learning Engineer). **AWS Machine Learning Specialty is retiring March 31, 2026** — days from now — and must be replaced with the AWS ML Engineer Associate and the new AWS Certified Generative AI Developer Professional (beta November 2025). There is no "OSCP + AI Red Teaming" module; OffSec offers separate LLM Red Teaming training but it's not an OSCP extension.

**New certifications to add:**

| Certification | Organization | Launched | Focus | Priority |
|--------------|-------------|----------|-------|----------|
| **CompTIA SecAI+** | CompTIA | Feb 2026 | AI-driven threats, securing AI systems, AI in SecOps | Essential — fills the practitioner gap |
| **COASP** (Certified Offensive AI Security Professional) | EC-Council | 2025 | Red-teaming LLMs, OWASP LLM Top 10, MITRE ATLAS, AI agent compromise | Essential — first major offensive AI cert |
| **AAISM** (Advanced in AI Security Management) | ISACA | 2025 | AI governance, risk, controls; requires CISM/CISSP | Essential — first AI security management cert |
| **GOAA** (GIAC Offensive AI Analyst) | SANS/GIAC | Coming 2026 | Maps to SEC535: Offensive AI Attack Tools & Techniques | High — SANS/GIAC credibility is unmatched |
| **AIRTP+** (AI Red Teaming Professional) | Learn Prompting | 2025 | 24+ hour practical exam; prompt injection, jailbreaking, exploitation | Valuable — highly practical, industry traction |

ISC2 released a Building AI Strategy Certificate (July 2025, 16 hours on-demand), and GIAC announced **four total AI-focused certs by end of 2026** including one for SEC545: GenAI and LLM Application Security.

---

## Conclusion: What the revised roadmap should look like

The audit reveals three categories of action. **Immediate fixes** include correcting the sleeper agents arxiv ID (2302.10149 → 2401.05566), updating the Garak URL to NVIDIA/garak, removing OWASP as a "certification," marking AWS ML Specialty as retiring, and replacing Counterfit with PyRIT. **Structural additions** include expanding Phase 1 with RAG, agent architecture, and alignment fundamentals; adding PAIR/TAP/Skeleton Key/Best-of-N/encoding/multilingual attacks to Phase 2; reorganizing Phase 3 with tiered tools (essential vs. reference) and new categories for agentic security testing and fuzzing; adding fine-tuning attacks, LoRA poisoning, DPO poisoning, quantization backdoors, and real-world supply chain incidents to Phase 4; and creating dedicated Phase 6 sections for MCP security, computer use agents, AI code generation security, and multi-agent attacks.

The most important takeaway is temporal: **the roadmap's center of gravity is approximately 12–18 months behind the current threat landscape**. The field's dominant attack surfaces shifted from static model vulnerabilities to dynamic agentic system exploitation during 2025. Phases 2, 4, and 6 need the most substantial updates to reflect that agentic AI — with its tool use, multi-agent communication, and real-world action capabilities — has fundamentally changed what "AI security assessment" means.