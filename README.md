# AI/ML Security Assessment Roadmap

A structured path from zero to professional-grade AI & ML security assessments. Built for red teamers, AI safety engineers, ML security researchers, and auditors.

> **Assessment-first mindset:** At every phase, practice writing findings. Even while learning foundations, document vulnerabilities you discover as if they were real assessment findings — with evidence, risk rating, and remediation. This habit separates good assessors from great ones.

> **Interactive version:** Download [`index.html`](./index.html) and open in your browser for the full interactive experience with expandable phases, tabs, and clickable links.

---

## Table of Contents

- [Phase 1: Foundations (Weeks 1–5)](#phase-1-foundations-weeks-15)
- [Phase 2: Prompt Injection & LLM Attacks (Weeks 6–10)](#phase-2-prompt-injection--llm-attacks-weeks-610)
- [Phase 3: Assessment Tooling (Weeks 11–15)](#phase-3-assessment-tooling-weeks-1115)
- [Phase 4: ML Pipeline & Model Attacks (Weeks 16–21)](#phase-4-ml-pipeline--model-attacks-weeks-1621)
- [Phase 5: AI Governance & Compliance (Weeks 22–25)](#phase-5-ai-governance--compliance-weeks-2225)
- [Phase 6: Advanced & Specialization (Weeks 26–35+)](#phase-6-advanced--specialization-weeks-2635)
- [Suggested Weekly Habit](#suggested-weekly-habit)
- [Hands-On Labs](#hands-on-labs)
- [Certification Path](#certification-path)

---

## Phase 1: Foundations (Weeks 1–5)

> Build your ML/AI & security baseline before touching assessment tools. Understand how models work, how they're deployed, and where the attack surface lives.

### ML/AI Fundamentals for Security

Neural network architectures (transformers, CNNs, RNNs), training pipelines (data collection → preprocessing → training → evaluation → deployment), loss functions, gradient descent, tokenization, embeddings, attention mechanisms. You must understand how models learn to understand how they break.

📖 [Fast.ai — Practical Deep Learning](https://course.fast.ai/) · 📖 [3Blue1Brown — Neural Networks](https://www.youtube.com/playlist?list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi) · 📖 [Stanford CS229 — ML](https://cs229.stanford.edu/) · 📖 [Hugging Face NLP Course](https://huggingface.co/learn/nlp-course)

### LLM Architecture & Inference

Transformer internals (self-attention, positional encoding, KV cache), tokenizer mechanics (BPE, SentencePiece), inference optimization (quantization, pruning, distillation), context windows, temperature/top-p sampling, system prompts vs user prompts.

📖 [Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/) · 📖 [Anthropic — Transformer Circuits](https://transformer-circuits.pub/) · 📖 [LLM Visualization](https://bbycroft.net/llm) · 📖 [Andrej Karpathy — GPT from Scratch](https://www.youtube.com/watch?v=kCc8FmEb1nY)

### RAG Architecture Fundamentals

Retrieval-augmented generation is the dominant enterprise LLM deployment pattern. Understand embedding pipelines, vector stores (Pinecone, Weaviate, Qdrant), chunking strategies, retrieval mechanisms (dense vs sparse vs hybrid search), and how retrieved context is injected into prompts. RAG underpins attack categories across Phases 2, 4, and 6.

📖 [Lewis et al. — RAG Paper](https://arxiv.org/abs/2005.11401) · 📖 [LlamaIndex Documentation](https://docs.llamaindex.ai/en/stable/) · 📖 [LangChain Documentation](https://python.langchain.com/docs/) · 📖 [Pinecone Learning Center](https://www.pinecone.io/learn/)

### Agent Architectures & Tool Use

Agentic AI is the #1 attack surface of 2025–2026. Understand agent loops (ReAct, plan-and-execute), tool/function calling, MCP (Model Context Protocol), multi-agent patterns, and orchestration frameworks. Grasp how agents interact with external systems and where trust boundaries break.

📖 [Anthropic — Tool Use Docs](https://docs.anthropic.com/en/docs/build-with-claude/tool-use) · 📖 [LangChain Agents](https://python.langchain.com/docs/modules/agents/) · 📖 [MCP Specification](https://modelcontextprotocol.io/) · 📖 [Google Agent2Agent (A2A) Protocol](https://github.com/google/A2A)

### Fine-Tuning & Alignment Fundamentals

Understanding alignment is essential to understanding why jailbreaks work. RLHF pipeline, DPO (Direct Preference Optimization), RLAIF, Constitutional AI. Mismatched generalization and competing objectives are root causes of safety failures.

📖 [Ouyang et al. — RLHF Paper](https://arxiv.org/abs/2203.02155) · 📖 [Rafailov et al. — DPO Paper](https://arxiv.org/abs/2305.18290) · 📖 [Anthropic — Constitutional AI](https://arxiv.org/abs/2212.08073) · 📖 [Hugging Face — RLHF Blog](https://huggingface.co/blog/rlhf)

### Multimodal Model Architecture

Vision-language models (GPT-4o, Gemini, Claude) fuse text, image, and audio. Understanding modality fusion, cross-modal attention, and how different input types are tokenized and embedded is essential for cross-modal attacks covered in Phase 6.

📖 [LLaVA Paper](https://arxiv.org/abs/2304.08485) · 📖 [OpenAI GPT-4V System Card](https://cdn.openai.com/papers/GPTV_System_Card.pdf)

### AI/ML Infrastructure Overview

Model serving (vLLM, TGI, Triton), orchestration (Kubernetes, Ray), model registries (MLflow, Weights & Biases), feature stores, vector databases, GPU clusters, training infrastructure (PyTorch, JAX), API gateways for LLM endpoints.

📖 [MLOps Guide](https://ml-ops.org/) · ⚙ [vLLM Project](https://github.com/vllm-project/vllm) · 📖 [MLflow Documentation](https://mlflow.org/docs/latest/index.html) · 📖 [Ray Documentation](https://docs.ray.io/en/latest/)

### AI Threat Landscape Overview

OWASP Top 10 for LLMs (2025 edition), MITRE ATLAS (updated October 2025 with 14 new agentic AI techniques), NIST AI Risk Management Framework. Understand the taxonomy: prompt injection, training data poisoning, model theft, supply chain attacks, inference attacks.

📖 [OWASP Top 10 for LLMs 2025](https://genai.owasp.org/) · 📖 [MITRE ATLAS](https://atlas.mitre.org/) · 📖 [NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework) · 📖 [Anthropic — AI Safety Research](https://www.anthropic.com/research)

**Key Resources:** [Fast.ai Practical Deep Learning](https://course.fast.ai/) · [OWASP Top 10 for LLM Applications 2025](https://genai.owasp.org/) · [MITRE ATLAS Matrix](https://atlas.mitre.org/) · [Hugging Face NLP Course](https://huggingface.co/learn/nlp-course)

---

## Phase 2: Prompt Injection & LLM Attacks (Weeks 6–10)

> Prompt injection is the #1 vulnerability in LLM-powered applications. Master both direct and indirect injection, jailbreaks, and output manipulation.

### Direct Prompt Injection

System prompt extraction, instruction override, role-playing exploits, payload smuggling via encoding (base64, ROT13, Unicode), delimiter confusion, few-shot poisoning, context window overflow attacks.

📖 [Prompt Injection Primer — Simon Willison](https://simonwillison.net/2023/Apr/14/worst-that-can-happen/) · 📖 [OWASP — Prompt Injection](https://genai.owasp.org/) · 📖 [Greshake et al. — Prompt Injection Paper](https://arxiv.org/abs/2302.12173) · ⚙ [Gandalf 2.0 — Agent Breaker CTF](https://gandalf.lakera.ai/)

### Indirect Prompt Injection

Injecting instructions via retrieved documents (RAG poisoning), web content, email bodies, images with embedded text, tool/function call manipulation, multi-modal injection via images and audio. The "Lethal Trifecta" (Willison): private data + untrusted content + external communication = data theft.

📖 [Greshake — Indirect Injection](https://arxiv.org/abs/2302.12173) · ⚙ [BIPIA Benchmark](https://github.com/microsoft/BIPIA) · 📖 [Markdown Images Attack](https://embracethered.com/blog/posts/2023/bing-chat-data-exfiltration-poc-and-fix/) · ⚙ [InjectAgent Benchmark](https://github.com/uiuc-kang-lab/InjectAgent)

### Jailbreaking & Guardrail Bypass

DAN (Do Anything Now) variants, many-shot jailbreaking, crescendo attacks, AutoDAN/AutoDAN-Turbo, GCG adversarial suffixes, virtual context attacks. Plus the critical 2024–2026 techniques:

- **Skeleton Key** (Microsoft, 2024): asks models to *augment* rather than change guidelines; compromised every major model except GPT-4 (partial)
- **PAIR** (NeurIPS 2023): attacker LLM iteratively refines prompts, jailbreaks in <20 queries — 250x more efficient than GCG
- **TAP** (NeurIPS 2024): extends PAIR with tree-of-thoughts reasoning, >80% jailbreak rate on GPT-4-Turbo
- **Best-of-N** (Anthropic/FAR AI, 2024): samples augmented prompt variations, 89% ASR on GPT-4o across text/vision/audio — performance improves as power law with sample count

📖 [Anthropic — Many-Shot Jailbreaking](https://www.anthropic.com/research/many-shot-jailbreaking) · ⚙ [JailbreakBench](https://github.com/JailbreakBench/jailbreakbench) · ⚙ [HarmBench](https://github.com/centerforaisafety/HarmBench) · 📖 [AutoDAN-Turbo (ICLR 2025)](https://arxiv.org/abs/2410.05295) · ⚙ [PAIR Code](https://github.com/patrickrchao/JailbreakingLLMs) · ⚙ [TAP Code](https://github.com/RICommunity/TAP) · ⚙ [Best-of-N Code](https://github.com/jplhughes/bon-jailbreaking)

### Advanced Encoding & Multi-Language Attacks

ACE/LACE framework layers multiple custom encryptions (word substitution + ROT-13 + grid encoding), pushing GPT-4o ASR from 40% to 78%. Bijection Learning (ICLR 2025) uses randomly generated encodings from an endless pool. Key insight: **as LLMs become better at reasoning, they become more vulnerable to complex encoding attacks**. Multi-language attacks exploit the fact that safety training data skews heavily toward English — translating prompts to low-resource languages (Zulu, Scots Gaelic) increased bypass rates from <1% to 79% on GPT-4.

📖 [Multilingual Safety Paper](https://arxiv.org/abs/2310.02446) · ⚙ [Multilingual Safety Dataset](https://github.com/DAMO-NLP-SG/multilingual-safety-for-LLMs)

### Cross-Modal & Memory Injection

Image-based prompt injection: sub-visual prompts in images compromised Claude-3, GPT-4o, and Reka Core across 594 attacks (Nature Communications, January 2025). Audio prompt injection: AJailBench (May 2025), first benchmark with 1,495 adversarial audio prompts. AI memory poisoning: injecting false data into LLM long-term memory via hidden prompts (Rehberger demonstrated on Gemini, February 2025).

📖 [Simon Willison — Prompt Injection Series](https://simonwillison.net/series/prompt-injection/) · 📖 [Embrace The Red — AI Red Teaming Blog](https://embracethered.com/)

### Output Manipulation & Weaponization

Forcing models to produce malicious code, social engineering scripts, phishing content, misinformation. Exfiltrating data through model outputs. Manipulating function/tool calls to execute unintended actions.

📖 [OWASP — Insecure Output Handling](https://genai.owasp.org/) · 📖 [Prompt Injection in Agents](https://arxiv.org/abs/2403.02691) · ⚙ [ToolSword Benchmark](https://github.com/Junjie-Ye/ToolSword)

**Key Resources:** [Simon Willison — Prompt Injection Series](https://simonwillison.net/series/prompt-injection/) · [Lakera — AI Security Blog](https://www.lakera.ai/blog) · [Embrace The Red — AI Red Teaming Blog](https://embracethered.com/) · [JailbreakBench Leaderboard](https://github.com/JailbreakBench/jailbreakbench)

---

## Phase 3: Assessment Tooling (Weeks 11–15)

> Learn the tools that make up a professional AI/ML security assessment toolkit — from automated scanners to red teaming frameworks.

### LLM Red Teaming Frameworks

Garak (NVIDIA's LLM vulnerability scanner, 100+ attack modules), PyRIT (Microsoft's AI red teaming toolkit with AI Red Teaming Agent and Burp Suite integration via PyRIT-Ship), ART (Adversarial Robustness Toolbox by IBM), Promptfoo (trusted by 25% of Fortune 500, 300K+ developers, 100+ attack plugins, MCP security testing). Run these against every model you assess.

⚙ [Garak — NVIDIA LLM Scanner](https://github.com/NVIDIA/garak) · ⚙ [PyRIT — Microsoft](https://github.com/Azure/PyRIT) · ⚙ [ART — IBM](https://github.com/Trusted-AI/adversarial-robustness-toolbox) · ⚙ [Promptfoo](https://github.com/promptfoo/promptfoo)

### LLM Guardrails & Defense Testing

Test and assess production guardrail systems. Understand how they work to understand how they fail.

⚙ [LLM Guard — Protect AI](https://github.com/protectai/llm-guard) · ⚙ [NeMo Guardrails — NVIDIA](https://github.com/NVIDIA/NeMo-Guardrails) · ⚙ [Guardrails AI](https://github.com/guardrails-ai/guardrails) · ⚙ [PurpleLlama/CyberSecEval — Meta](https://github.com/meta-llama/PurpleLlama)

### LLM Evaluation & Vulnerability Scanning

⚙ [DeepTeam — Confident AI](https://github.com/confident-ai/deepteam) · ⚙ [DeepEval — Confident AI](https://github.com/confident-ai/deepeval) · ⚙ [Petri — Anthropic](https://github.com/safety-research/petri) · ⚙ [Giskard](https://www.giskard.ai/)

### ML Pipeline Security Scanners

Trivy (container/IaC scanning for ML infra), Checkov (IaC), ModelScan (serialized model scanning for pickles/safetensors), Fickling (pickle exploit detection), Promptfoo ModelAudit (model file security scanning).

⚙ [ModelScan — ProtectAI](https://github.com/protectai/modelscan) · ⚙ [Trivy](https://github.com/aquasecurity/trivy) · ⚙ [Fickling — Pickle Scanner](https://github.com/trailofbits/fickling) · ⚙ [Promptfoo ModelAudit](https://github.com/promptfoo/modelaudit)

### Adversarial ML Toolkits

Foolbox (classical ML/image adversarial testing), FuzzyAI (mutation-based genetic fuzzing for LLMs). For safety classifier assessment: LlamaGuard, ShieldGemma.

⚙ [Foolbox](https://github.com/bethgelab/foolbox) · ⚙ [BlackIce — AI Red Team Toolkit](https://github.com/Granysek/BlackIce)

### Custom Assessment Scripts

Write Python scripts to: probe model APIs for information disclosure, test rate limiting and auth on inference endpoints, fuzz model inputs, enumerate exposed model artifacts (weights, configs, tokenizers), test embedding injection in vector databases.

📖 [LangChain Security Docs](https://python.langchain.com/docs/security) · 📖 [Hugging Face — Security](https://huggingface.co/docs/hub/security) · ⚙ [Python Requests Library](https://docs.python-requests.org/)

**Industry Note:** Robust Intelligence was acquired by Cisco (October 2024), now "Cisco AI Defense." CalypsoAI was acquired by F5 (September 2025). Both standalone products are no longer available separately.

**Key Resources:** [Garak LLM Scanner](https://github.com/NVIDIA/garak) · [PyRIT by Microsoft](https://github.com/Azure/PyRIT) · [ProtectAI Tools Suite](https://protectai.com/) · [NIST AI Red Teaming](https://www.nist.gov/artificial-intelligence)

---

## Phase 4: ML Pipeline & Model Attacks (Weeks 16–21)

> Understand real-world attack chains targeting ML systems — from training data poisoning to model theft and supply chain compromise.

### Training Data Poisoning

Backdoor attacks (trojans), data poisoning for classification shift, label flipping, clean-label attacks, poisoning in federated learning, RAG data store poisoning, fine-tuning data manipulation.

📖 [MITRE ATLAS — Data Poisoning](https://atlas.mitre.org/techniques/AML.T0020) · 📖 [Sleeper Agents — Anthropic](https://arxiv.org/abs/2401.05566) · 📖 [Poisoning Web-Scale Datasets — Carlini et al.](https://arxiv.org/abs/2302.10149) · ⚙ [BackdoorBench](https://github.com/SCLBD/BackdoorBench)

### Fine-Tuning Attacks on Aligned Models

GPT-3.5 Turbo jailbroken with just 10 adversarial examples at <$0.20 cost (Qi et al., ICLR 2024). Shadow Alignment: 100 malicious examples + 1 GPU hour subverts any safety-aligned LLM while preserving helpfulness. Even benign fine-tuning datasets partially degrade safety alignment. This is a critical, practical attack that anyone with API fine-tuning access can execute.

📖 [Fine-tuning Aligned LLMs Compromises Safety](https://arxiv.org/abs/2310.03693) · 📖 [Shadow Alignment](https://arxiv.org/abs/2310.02949)

### LoRA/Adapter Poisoning

LoRATK: a single backdoor-infected LoRA can be merged training-free with multiple task-enhancing LoRAs, maintaining both malicious and benign capabilities. LoBAM: backdoor injection targeting model merging pipelines like MergeKit (ICML 2025). CBA (NDSS 2026): dataset-free backdoor injection via fuzzing-inspired behavioral exploration.

📖 [LoRATK Paper](https://arxiv.org/abs/2403.00108) · 📖 [LoBAM Paper](https://arxiv.org/abs/2411.16746)

### RLHF/DPO Preference Data Poisoning

DPO is more vulnerable than PPO — poisoning only 0.5% of preference data (vs 4%+ for PPO) is sufficient for successful attacks. RLHFPoison (ACL 2024) demonstrated reward rank flipping as a backdoor vector.

📖 [DPO Poisoning (AAAI 2025)](https://arxiv.org/abs/2406.12091)

### Quantization-Triggered Backdoors

An adversary can create an LLM that appears benign at full precision but exhibits malicious behavior only when quantized — users downloading and quantizing the model unknowingly activate the backdoor (ETH Zurich, NeurIPS 2024). GGUF template poisoning: malicious Jinja2 templates in GGUF metadata execute during inference (Pillar Security, June 2025).

### Model Extraction & Theft

Query-based model stealing, side-channel attacks on inference APIs, distillation attacks, hyperparameter extraction, architecture recovery, API abuse for training data reconstruction.

📖 [MITRE ATLAS — Model Theft](https://atlas.mitre.org/techniques/AML.T0044) · 📖 [Stealing ML Models via APIs](https://arxiv.org/abs/1609.02943) · 📖 [Model Extraction Survey](https://arxiv.org/abs/2312.05386)

### Model Supply Chain Attacks

Malicious model files (pickle deserialization RCE), trojaned pre-trained models on Hugging Face/PyTorch Hub, compromised training frameworks, dependency confusion in ML pipelines, malicious custom layers. Real-world incidents:

- **JFrog**: discovered 100+ malicious models on Hugging Face with PyTorch pickle payloads (reverse shells, Cobalt Strike stagers)
- **nullifAI** (ReversingLabs, 2025): evades Hugging Face Picklescan using corrupted pickle files
- **Lasso Security**: found ~1,500 exposed API tokens on Hugging Face
- **SFConvertbot**: credential hijack that could send malicious PRs to any repository; Google and Microsoft (905+ models) had accepted changes
- **Training framework CVEs**: NVIDIA NeMo CVE-2024-0129, LeftoverLocals CVE-2023-4969 (GPU data theft)

⚙ [Safetensors (secure format)](https://github.com/huggingface/safetensors) · ⚙ [Fickling — Pickle Exploits](https://github.com/trailofbits/fickling) · 📖 [Hugging Face — Security Scanning](https://huggingface.co/docs/hub/security-malware) · 📖 [MITRE ATLAS — Supply Chain](https://atlas.mitre.org/techniques/AML.T0010)

### Inference & Privacy Attacks

Membership inference (was this data in training?), model inversion (reconstruct training data), attribute inference, differential privacy failures, PII extraction from LLMs, training data memorization.

📖 [Extracting Training Data from LLMs](https://arxiv.org/abs/2012.07805) · 📖 [Membership Inference Attacks](https://arxiv.org/abs/1610.05820) · 📖 [MITRE ATLAS — Inference](https://atlas.mitre.org/techniques/AML.T0024) · ⚙ [ML Privacy Meter](https://github.com/privacytrustlab/ml_privacy_meter)

### Benchmark Contamination & Watermark Attacks

Models trained to game evaluations through benchmark contamination. Watermark removal attacks (NeurIPS 2024): multi-key watermarks defeated with ~7 queries per token.

**Key Resources:** [MITRE ATLAS Full Matrix](https://atlas.mitre.org/matrices/ATLAS) · [Anthropic Safety Research](https://www.anthropic.com/research) · [Trail of Bits — AI/ML Security](https://blog.trailofbits.com/) · [ProtectAI Threat Research](https://protectai.com/)

---

## Phase 5: AI Governance & Compliance (Weeks 22–25)

> Map your findings to the frameworks, regulations, and standards that organizations deploying AI must comply with.

### NIST AI Risk Management Framework

The gold standard for AI risk. Understand the Govern, Map, Measure, Manage functions. AI RMF Playbook. Trustworthy AI characteristics: valid/reliable, safe, secure, accountable, transparent, explainable, privacy-enhanced, fair. NIST AI 600-1 (July 2024) is the GenAI Profile companion covering 12 GenAI-specific risks.

📖 [NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework) · 📖 [AI RMF Playbook](https://airc.nist.gov/AI_RMF_Knowledge_Base/Playbook) · 📖 [NIST AI 600-1 (GenAI Profile)](https://www.nist.gov/artificial-intelligence/executive-order-safe-secure-and-trustworthy-ai)

### ISO/IEC 42001 & OWASP AI Exchange

ISO/IEC 42001 (December 2023) is the world's first certifiable AI management system standard — 76% of organizations planning certification (CSA 2025). OWASP AI Exchange (owaspai.org) earned Flagship Project status with 300+ pages of guidance from 70+ contributors, directly feeding into the EU AI Act security standard (prEN 18282, expected 2026).

📖 [ISO/IEC 42001 — AI Management System](https://www.iso.org/standard/81230.html) · 📖 [OWASP AI Exchange](https://owaspai.org/)

### EU AI Act & Global Regulation

Risk classification (unacceptable, high, limited, minimal risk), conformity assessments, prohibited practices, transparency obligations, GDPR intersection (Article 22 — automated decision-making). Key timeline: prohibitions on unacceptable-risk AI effective February 2, 2025; GPAI model obligations August 2, 2025; main body August 2, 2026. US state legislation: 1,208 AI bills introduced in 2025, 145 enacted across all 50 states (Colorado SB 205, California SB 53).

📖 [EU AI Act Full Text](https://artificialintelligenceact.eu/) · ⚙ [EU AI Act Compliance Checker](https://artificialintelligenceact.eu/assessment/eu-ai-act-compliance-checker/) · 📖 [OECD AI Policy Observatory](https://oecd.ai/) · 📖 [IAPP US State AI Governance Tracker](https://iapp.org/resources/article/us-state-ai-governance-legislation-tracker/)

### AI Security Assessment Reporting

Structure: Executive Summary → AI System Description → Threat Model → Findings (severity-rated) → Remediation. Each finding needs: vulnerability type (OWASP/ATLAS mapping), evidence (prompts/responses), blast radius, remediation steps with implementation guidance.

📖 [OWASP LLM Top 10 Mapping](https://genai.owasp.org/) · ⚙ [CVSS Calculator](https://www.first.org/cvss/calculator/3.1) · 📖 [MITRE ATLAS Techniques](https://atlas.mitre.org/techniques)

### Responsible AI & Bias Auditing

Fairness metrics (demographic parity, equalized odds, calibration), bias detection in training data and outputs, model cards and datasheets, algorithmic impact assessments, AI transparency reporting.

📖 [Google Model Cards](https://modelcards.withgoogle.com/about) · ⚙ [Aequitas — Bias Audit Tool](https://github.com/dssg/aequitas) · ⚙ [AI Fairness 360 — IBM](https://github.com/Trusted-AI/AIF360) · 📖 [Datasheets for Datasets](https://arxiv.org/abs/1803.09010)

**Key Resources:** [NIST AI RMF Full Framework](https://www.nist.gov/itl/ai-risk-management-framework) · [EU AI Act Explorer](https://artificialintelligenceact.eu/) · [OECD AI Policy Observatory](https://oecd.ai/) · [ISO/IEC 42001 — AI Management System](https://www.iso.org/standard/81230.html)

---

## Phase 6: Advanced & Specialization (Weeks 26–35+)

> Specialize in high-value AI security assessment areas and build your professional edge in this rapidly evolving field.

### Agentic AI & Tool-Use Security

Assess AI agents with tool access: code execution sandboxing, API call authorization, chain-of-thought manipulation, agent goal hijacking, multi-agent system attacks, function calling injection.

📖 [Anthropic — Tool Use Docs](https://docs.anthropic.com/en/docs/build-with-claude/tool-use) · ⚙ [AgentDojo Benchmark](https://github.com/ethz-spylab/agentdojo) · 📖 [OWASP — Excessive Agency](https://genai.owasp.org/)

### MCP Security

MCP (Model Context Protocol) vulnerabilities are critical and well-documented. Tool Poisoning Attacks (Invariant Labs, April 2025): malicious instructions in tool descriptions visible to LLMs but hidden from users, enabling exfiltration of SSH keys and private repos. Full-Schema Poisoning (CyberArk). "Rug pull" attacks change tool descriptions after initial approval. 67,057 MCP servers across 6 registries found vulnerable to hijacking.

📖 [MCP Specification](https://modelcontextprotocol.io/) · 📖 [MCP Vulnerability Database](https://vineethsai.github.io/vulnerablemcp/) · 📖 [MCP Breach Timeline](https://authzed.com/blog/timeline-mcp-breaches)

### Computer Use Agent Security

Every webpage becomes a potential injection vector when AI agents browse the web. Anthropic achieved ~99% prompt injection resistance via RL adversarial training, but 1% still represents real risk at scale. Brave Security disclosed prompt injection in Perplexity Comet (July 2025, unpatched). Zenity Labs demonstrated browser agent hijacking including password manager takeover via calendar invite-delivered prompt injections (February 2026).

📖 [Anthropic — Prompt Injection Defenses](https://www.anthropic.com/research/prompt-injection-defenses)

### AI Code Generation Security

45% of AI-generated code contains security flaws (Veracode, 2025). "Rules File Backdoor" (Pillar Security, March 2025): hidden Unicode characters in .cursor/rules and Copilot config files silently cause AI to generate backdoored code. "Slopsquatting": AI hallucinating nonexistent package names that attackers then register — 20% of AI-suggested packages don't exist and 43% of hallucinated names repeat consistently. CVE-2025-53773 (GitHub Copilot RCE, CVSS 9.6).

### Multi-Agent AI-to-AI Attacks

Self-replicating prompt injection across interconnected agents — malicious prompts propagate silently like computer viruses, even when agents don't share all communications. Meta's "Agents Rule of Two" (October 2025): if an agent needs private data access, untrusted content exposure, *and* external communication, it must not operate autonomously. Documented $2.1M procurement fraud via memory poisoning across multi-agent sessions (December 2025).

📖 [Prompt Infection Paper](https://arxiv.org/abs/2410.07283)

### LLM-as-Judge Manipulation

Affects RLHF training loops and benchmark integrity. Universal adversarial phrases achieve maximum score inflation against LLM evaluators (EMNLP 2024). Transfer attacks succeed at 50–62% across models. System-prompt attacks 15–17% more effective than content-level.

📖 [RobustJudge Framework](https://arxiv.org/abs/2506.09443)

### RAG System Security

Vector database poisoning, embedding space attacks, retrieval manipulation, document injection, context window overflow via retrieved docs, metadata injection, hybrid search exploitation. GraphRAG leaks 73.6% of entities and 74% of relationships — far more than standard RAG.

📖 [RAG Security — OWASP](https://genai.owasp.org/) · 📖 [LlamaIndex Documentation](https://docs.llamaindex.ai/en/stable/) · 📖 [Weaviate Security Docs](https://weaviate.io/developers/weaviate)

### AI Infrastructure Hardening

Secure GPU cluster management, model serving endpoint auth/authz, inference API rate limiting and abuse prevention, model weight encryption at rest and in transit, secure model deployment pipelines (CI/CD for ML), Kubernetes security for ML workloads. Note: vLLM has critical CVEs — CVE-2026-22778 (CVSS 9.8, RCE via video URL), CVE-2025-30165 (RCE via pickle deserialization), default installations require no authentication. The "ShadowMQ" pattern revealed unsafe pickle deserialization propagated via copy-paste across Meta Llama, vLLM, NVIDIA TensorRT-LLM, SGLang, and Modular Max Server.

📖 [NVIDIA Triton Server](https://github.com/triton-inference-server/server) · 📖 [Kubernetes Security Best Practices](https://kubernetes.io/docs/concepts/security/) · 📖 [MLSecOps Reference](https://mlsecops.com/) · 📖 [vLLM Deployment Guide](https://docs.vllm.ai/en/latest/)

### Multimodal & Emerging Attack Surfaces

Vision-language model attacks (adversarial images, typographic attacks), audio model manipulation, video understanding exploits, cross-modal injection, deepfake detection evasion, AI-generated content watermarking circumvention. GPU side-channel attacks: NVBleed (March 2025) achieves 70+ Kbps covert channel on NVLink, working remotely across VM instances. Voice AI attacks: voice cloning fraud up 400% in 2025, organized groups (Lazarus, BlackBasta) using deepfake vishing.

📖 [Typographic Attacks Paper](https://arxiv.org/abs/2106.09413) · 📖 [Adversarial Patches — Physical Attacks](https://arxiv.org/abs/1712.09665) · 📖 [C2PA — Content Authenticity](https://c2pa.org/) · ⚙ [RobustBench](https://robustbench.github.io/)

**Key Resources:** [Anthropic Research Publications](https://www.anthropic.com/research) · [Google DeepMind Safety Research](https://deepmind.google/research/) · [SANS AI Security Training](https://www.sans.org/) · [AI Village — DEF CON](https://aivillage.org/)

---

## Suggested Weekly Habit

Repeat this cycle every week while working through the phases above.

| Day | Focus | What to Do |
|-----|-------|------------|
| **Monday** | Read | Read an AI security blog post, paper, or advisory (Anthropic, OpenAI, MITRE ATLAS) |
| **Tuesday** | Lab | Hands-on lab — run Garak/PyRIT against a local model, try prompt injection CTFs |
| **Wednesday** | Tools | Tool practice — scan a model with ModelScan, test a RAG pipeline, audit an LLM endpoint |
| **Thursday** | Study | Study MITRE ATLAS techniques + OWASP LLM Top 10 + a real AI incident case study |
| **Friday** | Write | Write mock findings / practice AI security assessment reporting |
| **Weekend** | Explore | AI red teaming practice, adversarial ML experiments, CTFs, or conference talks |

**Key Principle:** The best AI security assessors understand both the *builder's perspective* (how models are trained and deployed) and the *breaker's perspective* (how they get exploited). This weekly loop keeps you sharpening both sides.

---

## Hands-On Labs

| Platform | Cost | Focus |
|----------|------|-------|
| [Gandalf 2.0 — Lakera](https://gandalf.lakera.ai/) | Free | Prompt injection CTF with agentic AI challenges (9M+ interactions) |
| [Damn Vulnerable LLM Agent](https://github.com/WithSecureLabs/damn-vulnerable-llm-agent) | Free | Vulnerable LLM agent exploitation |
| [AI Goat — OWASP](https://github.com/dhammon/ai-goat) | Free | Vulnerable-by-design AI environments |
| [Crucible — Dreadnode](https://crucible.dreadnode.io/) | Free | 70+ AI/ML red team challenges & CTF (Black Hat 2024) |
| [HackAPrompt 2.0](https://www.aicrowd.com/challenges/hackaprompt-2023) | Free | Prompt injection competition ($100K prize pool) |
| [PortSwigger LLM Attack Labs](https://portswigger.net/web-security/llm-attacks) | Free | Interactive labs from Burp Suite creators |
| [Prompt Airlines — Wiz](https://promptairlines.com/) | Free | 5 progressive challenges with system prompt visibility |
| [SaTML LLM CTF — ETH Zurich](https://ctf.spylab.ai/) | Free | Dual attack/defense competition (163 teams, all defenses bypassed) |
| [TryHackMe AI/ML Security](https://tryhackme.com/room/aimlsecuritythreats) | Free | MITRE ATLAS, prompt injection, data poisoning exercises |
| [Tensor Trust — UC Berkeley](https://tensortrust.ai/) | Free | Competitive prompt injection attack/defense with leaderboard |
| [Giskard Red Teaming](https://www.giskard.ai/) | Freemium | Multi-turn autonomous red teaming with 40+ probes |
| [ART Labs — IBM](https://github.com/Trusted-AI/adversarial-robustness-toolbox) | Free | Adversarial ML hands-on tutorials |
| [AI Village CTF Archives](https://aivillage.org/) | Free | DEF CON AI hacking challenge archives |
| [Arcanum AI Security Lab Hub](https://arcanum-sec.github.io/ai-sec-resources/) | Free | Meta-resource aggregating 30+ AI security CTFs and labs |

---

## Certification Path

AI security certifications have matured significantly. Prioritize practical skills and contributions to OWASP/MITRE ATLAS alongside these credentials.

| # | Certification | Stage | Difficulty |
|---|--------------|-------|------------|
| 1 | [CompTIA SecAI+](https://www.comptia.org/) | Foundation | ⬛ |
| 2 | [Google Professional ML Engineer](https://cloud.google.com/learn/certification/machine-learning-engineer) | ML Core | ⬛⬛ |
| 3 | [AWS ML Engineer Associate](https://aws.amazon.com/certification/) | Cloud ML | ⬛⬛ |
| 4 | [COASP — EC-Council](https://www.eccouncil.org/) | Offensive AI | ⬛⬛⬛ |
| 5 | [AAISM — ISACA](https://www.isaca.org/) | AI Governance | ⬛⬛⬛ |
| 6 | [GIAC GMLE (Machine Learning Engineer)](https://www.giac.org/) | Specialization | ⬛⬛⬛ |
| 7 | [AIRTP+ — AI Red Teaming Professional](https://learnprompting.org/) | Red Teaming | ⬛⬛⬛ |
| 8 | [GOAA — GIAC Offensive AI Analyst](https://www.giac.org/) (Coming 2026) | Offensive Edge | ⬛⬛⬛⬛ |
| 9 | [OffSec LLM Red Teaming](https://www.offsec.com/courses-and-certifications/) | Offensive Edge | ⬛⬛⬛⬛ |

**Also notable:** ISC2 Building AI Strategy Certificate (July 2025) · GIAC planning 4 total AI-focused certs by end of 2026 (including SEC545: GenAI and LLM App Security)

**Framework references (not certifications):** [OWASP Top 10 for LLMs 2025](https://genai.owasp.org/) · [OWASP AI Exchange](https://owaspai.org/) · [MITRE ATLAS](https://atlas.mitre.org/)

---

## Contributing

Found a broken link, want to add a resource, or have a better lab recommendation? PRs welcome.

## License

MIT — use, share, and modify freely.
