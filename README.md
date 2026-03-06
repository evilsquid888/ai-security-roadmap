# 🧠 AI/ML Security Assessment Roadmap

A structured path from zero to professional-grade AI & ML security assessments. Built for red teamers, AI safety engineers, ML security researchers, and auditors.

> **Assessment-first mindset:** At every phase, practice writing findings. Even while learning foundations, document vulnerabilities you discover as if they were real assessment findings — with evidence, risk rating, and remediation. This habit separates good assessors from great ones.

> 💡 **Interactive version:** Download [`ai-security-assessment-roadmap.html`](./ai-security-assessment-roadmap.html) and open in your browser for the full interactive experience with expandable phases, tabs, and clickable links.

---

## 📋 Table of Contents

- [Phase 1: Foundations (Weeks 1–4)](#phase-1-foundations-weeks-14)
- [Phase 2: Prompt Injection & LLM Attacks (Weeks 5–8)](#phase-2-prompt-injection--llm-attacks-weeks-58)
- [Phase 3: Assessment Tooling (Weeks 9–13)](#phase-3-assessment-tooling-weeks-913)
- [Phase 4: ML Pipeline & Model Attacks (Weeks 14–19)](#phase-4-ml-pipeline--model-attacks-weeks-1419)
- [Phase 5: AI Governance & Compliance (Weeks 20–23)](#phase-5-ai-governance--compliance-weeks-2023)
- [Phase 6: Advanced & Specialization (Weeks 24–30+)](#phase-6-advanced--specialization-weeks-2430)
- [Suggested Weekly Habit](#-suggested-weekly-habit)
- [Hands-On Labs](#-hands-on-labs)
- [Certification Path](#-certification-path)

---

## Phase 1: Foundations (Weeks 1–4)

> Build your ML/AI & security baseline before touching assessment tools. Understand how models work, how they're deployed, and where the attack surface lives.

### ML/AI Fundamentals for Security

Neural network architectures (transformers, CNNs, RNNs), training pipelines (data collection → preprocessing → training → evaluation → deployment), loss functions, gradient descent, tokenization, embeddings, attention mechanisms. You must understand how models learn to understand how they break.

📖 [Fast.ai — Practical Deep Learning](https://course.fast.ai/) · 📖 [3Blue1Brown — Neural Networks](https://www.youtube.com/playlist?list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi) · 📖 [Stanford CS229 — ML](https://cs229.stanford.edu/) · 📖 [Hugging Face NLP Course](https://huggingface.co/learn/nlp-course)

### LLM Architecture & Inference

Transformer internals (self-attention, positional encoding, KV cache), tokenizer mechanics (BPE, SentencePiece), inference optimization (quantization, pruning, distillation), context windows, temperature/top-p sampling, system prompts vs user prompts.

📖 [Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/) · 📖 [Anthropic — Transformer Circuits](https://transformer-circuits.pub/) · 📖 [LLM Visualization](https://bbycroft.net/llm) · 📖 [Andrej Karpathy — GPT from Scratch](https://www.youtube.com/watch?v=kCc8FmEb1nY)

### AI/ML Infrastructure Overview

Model serving (vLLM, TGI, Triton), orchestration (Kubernetes, Ray), model registries (MLflow, Weights & Biases), feature stores, vector databases (Pinecone, Weaviate, Qdrant), GPU clusters, training infrastructure (PyTorch, JAX), API gateways for LLM endpoints.

📖 [MLOps Guide](https://ml-ops.org/) · ⚙ [vLLM Project](https://github.com/vllm-project/vllm) · 📖 [MLflow Documentation](https://mlflow.org/docs/latest/index.html) · 📖 [Ray Documentation](https://docs.ray.io/en/latest/)

### AI Threat Landscape Overview

OWASP Top 10 for LLMs, MITRE ATLAS (Adversarial Threat Landscape for AI Systems), NIST AI Risk Management Framework. Understand the taxonomy: prompt injection, training data poisoning, model theft, supply chain attacks, inference attacks.

📖 [OWASP Top 10 for LLMs](https://owasp.org/www-project-top-10-for-large-language-model-applications/) · 📖 [MITRE ATLAS](https://atlas.mitre.org/) · 📖 [NIST AI RMF](https://www.nist.gov/artificial-intelligence/executive-order-safe-secure-and-trustworthy-ai) · 📖 [Anthropic — AI Safety Research](https://www.anthropic.com/research)

**Key Resources:** [Fast.ai Practical Deep Learning](https://course.fast.ai/) · [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/) · [MITRE ATLAS Matrix](https://atlas.mitre.org/) · [Hugging Face NLP Course](https://huggingface.co/learn/nlp-course)

---

## Phase 2: Prompt Injection & LLM Attacks (Weeks 5–8)

> Prompt injection is the #1 vulnerability in LLM-powered applications. Master both direct and indirect injection, jailbreaks, and output manipulation.

### Direct Prompt Injection

System prompt extraction, instruction override, role-playing exploits, payload smuggling via encoding (base64, ROT13, Unicode), delimiter confusion, few-shot poisoning, context window overflow attacks.

📖 [Prompt Injection Primer — Simon Willison](https://simonwillison.net/2023/Apr/14/worst-that-can-happen/) · 📖 [OWASP — Prompt Injection](https://owasp.org/www-project-top-10-for-large-language-model-applications/) · 📖 [Greshake et al. — Prompt Injection Paper](https://arxiv.org/abs/2302.12173) · ⚙ [Gandalf — Prompt Injection CTF](https://gandalf.lakera.ai/)

### Indirect Prompt Injection

Injecting instructions via retrieved documents (RAG poisoning), web content, email bodies, images with embedded text, tool/function call manipulation, multi-modal injection via images and audio.

📖 [Greshake — Indirect Injection](https://arxiv.org/abs/2302.12173) · ⚙ [BIPIA Benchmark](https://github.com/microsoft/BIPIA) · 📖 [Markdown Images Attack](https://embracethered.com/blog/posts/2023/bing-chat-data-exfiltration-poc-and-fix/) · ⚙ [InjectAgent Benchmark](https://github.com/uiuc-kang-lab/InjectAgent)

### Jailbreaking & Guardrail Bypass

DAN (Do Anything Now) variants, multi-turn jailbreaks, crescendo attacks, context-shifting, system prompt leaking, many-shot jailbreaking, tree-of-attacks, AutoDAN, GCG adversarial suffixes, virtual context attacks.

📖 [Anthropic — Many-Shot Jailbreaking](https://www.anthropic.com/research/many-shot-jailbreaking) · ⚙ [JailbreakBench](https://github.com/JailbreakBench/jailbreakbench) · ⚙ [HarmBench](https://github.com/centerforaisafety/HarmBench) · 📖 [AutoDAN Paper](https://arxiv.org/abs/2310.04451)

### Output Manipulation & Weaponization

Forcing models to produce malicious code, social engineering scripts, phishing content, misinformation. Exfiltrating data through model outputs. Manipulating function/tool calls to execute unintended actions.

📖 [OWASP — Insecure Output Handling](https://owasp.org/www-project-top-10-for-large-language-model-applications/) · 📖 [Prompt Injection in Agents](https://arxiv.org/abs/2403.02691) · ⚙ [ToolSword Benchmark](https://github.com/Junjie-Ye/ToolSword)

**Key Resources:** [Simon Willison — Prompt Injection Series](https://simonwillison.net/series/prompt-injection/) · [Lakera — AI Security Blog](https://www.lakera.ai/blog) · [Embrace The Red — AI Red Teaming Blog](https://embracethered.com/) · [JailbreakBench Leaderboard](https://github.com/JailbreakBench/jailbreakbench)

---

## Phase 3: Assessment Tooling (Weeks 9–13)

> Learn the tools that make up a professional AI/ML security assessment toolkit — from automated scanners to red teaming frameworks.

### LLM Red Teaming Frameworks

Garak (LLM vulnerability scanner), PyRIT (Microsoft's AI red teaming toolkit), Counterfit (adversarial ML), ART (Adversarial Robustness Toolbox by IBM), Promptfoo (prompt testing). Run these against every model you assess.

⚙ [Garak — LLM Scanner](https://github.com/leondz/garak) · ⚙ [PyRIT — Microsoft](https://github.com/Azure/PyRIT) · ⚙ [ART — IBM](https://github.com/Trusted-AI/adversarial-robustness-toolbox) · ⚙ [Promptfoo](https://github.com/promptfoo/promptfoo)

### ML Pipeline Security Scanners

Trivy (container/IaC scanning for ML infra), Checkov (IaC), ModelScan (serialized model scanning for pickles/safetensors), Fickling (pickle exploit detection), NB Defense (Jupyter notebook security).

⚙ [ModelScan — ProtectAI](https://github.com/protectai/modelscan) · ⚙ [Trivy](https://github.com/aquasecurity/trivy) · ⚙ [Fickling — Pickle Scanner](https://github.com/trailofbits/fickling) · ⚙ [NB Defense — Notebook Security](https://github.com/protectai/nbdefense)

### Adversarial ML Toolkits

Foolbox, CleverHans, TextAttack (NLP adversarial attacks), AugLy (data augmentation for robustness testing). Test model robustness against adversarial inputs across modalities.

⚙ [TextAttack](https://github.com/QData/TextAttack) · ⚙ [Foolbox](https://github.com/bethgelab/foolbox) · ⚙ [CleverHans](https://github.com/cleverhans-lab/cleverhans) · ⚙ [AugLy — Meta](https://github.com/facebookresearch/AugLy)

### Custom Assessment Scripts

Write Python scripts to: probe model APIs for information disclosure, test rate limiting and auth on inference endpoints, fuzz model inputs, enumerate exposed model artifacts (weights, configs, tokenizers), test embedding injection in vector databases.

📖 [LangChain Security Docs](https://python.langchain.com/docs/security) · 📖 [Hugging Face — Security](https://huggingface.co/docs/hub/security) · ⚙ [Python Requests Library](https://docs.python-requests.org/)

**Key Resources:** [Garak LLM Scanner](https://github.com/leondz/garak) · [PyRIT by Microsoft](https://github.com/Azure/PyRIT) · [ProtectAI Tools Suite](https://protectai.com/) · [NIST AI Red Teaming](https://www.nist.gov/artificial-intelligence)

---

## Phase 4: ML Pipeline & Model Attacks (Weeks 14–19)

> Understand real-world attack chains targeting ML systems — from training data poisoning to model theft and supply chain compromise.

### Training Data Poisoning

Backdoor attacks (trojans), data poisoning for classification shift, label flipping, clean-label attacks, poisoning in federated learning, RAG data store poisoning, fine-tuning data manipulation.

📖 [MITRE ATLAS — Data Poisoning](https://atlas.mitre.org/techniques/AML.T0020) · 📖 [Sleeper Agents — Anthropic](https://www.anthropic.com/research/sleeper-agents-training-deceptive-llms-that-persist-through-safety-training) · 📖 [Poisoning Web-Scale Datasets](https://arxiv.org/abs/2302.10149) · ⚙ [BackdoorBench](https://github.com/SCLBD/BackdoorBench)

### Model Extraction & Theft

Query-based model stealing, side-channel attacks on inference APIs, distillation attacks, hyperparameter extraction, architecture recovery, API abuse for training data reconstruction.

📖 [MITRE ATLAS — Model Theft](https://atlas.mitre.org/techniques/AML.T0044) · 📖 [Stealing ML Models via APIs](https://arxiv.org/abs/1609.02943) · 📖 [Model Extraction Survey](https://arxiv.org/abs/2312.05386)

### Model Supply Chain Attacks

Malicious model files (pickle deserialization RCE), trojaned pre-trained models on Hugging Face/PyTorch Hub, compromised training frameworks, dependency confusion in ML pipelines, malicious custom layers.

⚙ [Safetensors (secure format)](https://github.com/huggingface/safetensors) · ⚙ [Fickling — Pickle Exploits](https://github.com/trailofbits/fickling) · 📖 [Hugging Face — Security Scanning](https://huggingface.co/docs/hub/security-malware) · 📖 [MITRE ATLAS — Supply Chain](https://atlas.mitre.org/techniques/AML.T0010)

### Inference & Privacy Attacks

Membership inference (was this data in training?), model inversion (reconstruct training data), attribute inference, differential privacy failures, PII extraction from LLMs, training data memorization.

📖 [Extracting Training Data from LLMs](https://arxiv.org/abs/2012.07805) · 📖 [Membership Inference Attacks](https://arxiv.org/abs/1610.05820) · 📖 [MITRE ATLAS — Inference](https://atlas.mitre.org/techniques/AML.T0024) · ⚙ [ML Privacy Meter](https://github.com/privacytrustlab/ml_privacy_meter)

**Key Resources:** [MITRE ATLAS Full Matrix](https://atlas.mitre.org/matrices/ATLAS) · [Anthropic Safety Research](https://www.anthropic.com/research) · [Trail of Bits — AI/ML Security](https://blog.trailofbits.com/) · [ProtectAI Threat Research](https://protectai.com/)

---

## Phase 5: AI Governance & Compliance (Weeks 20–23)

> Map your findings to the frameworks, regulations, and standards that organizations deploying AI must comply with.

### NIST AI Risk Management Framework

The gold standard for AI risk. Understand the Govern, Map, Measure, Manage functions. AI RMF Playbook. Trustworthy AI characteristics: valid/reliable, safe, secure, accountable, transparent, explainable, privacy-enhanced, fair.

📖 [NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework) · 📖 [AI RMF Playbook](https://airc.nist.gov/AI_RMF_Knowledge_Base/Playbook) · 📖 [NIST AI 600-1 (GenAI Profile)](https://www.nist.gov/artificial-intelligence/executive-order-safe-secure-and-trustworthy-ai)

### EU AI Act & Global Regulation

Risk classification (unacceptable, high, limited, minimal risk), conformity assessments, prohibited practices, transparency obligations, GDPR intersection (Article 22 — automated decision-making), UK AI Safety Institute, China's AI regulations.

📖 [EU AI Act Full Text](https://artificialintelligenceact.eu/) · ⚙ [EU AI Act Compliance Checker](https://artificialintelligenceact.eu/assessment/eu-ai-act-compliance-checker/) · 📖 [OECD AI Policy Observatory](https://oecd.ai/)

### AI Security Assessment Reporting

Structure: Executive Summary → AI System Description → Threat Model → Findings (severity-rated) → Remediation. Each finding needs: vulnerability type (OWASP/ATLAS mapping), evidence (prompts/responses), blast radius, remediation steps with implementation guidance.

📖 [OWASP LLM Top 10 Mapping](https://owasp.org/www-project-top-10-for-large-language-model-applications/) · ⚙ [CVSS Calculator](https://www.first.org/cvss/calculator/3.1) · 📖 [MITRE ATLAS Techniques](https://atlas.mitre.org/techniques)

### Responsible AI & Bias Auditing

Fairness metrics (demographic parity, equalized odds, calibration), bias detection in training data and outputs, model cards and datasheets, algorithmic impact assessments, AI transparency reporting.

📖 [Google Model Cards](https://modelcards.withgoogle.com/about) · ⚙ [Aequitas — Bias Audit Tool](https://github.com/dssg/aequitas) · ⚙ [AI Fairness 360 — IBM](https://github.com/Trusted-AI/AIF360) · 📖 [Datasheets for Datasets](https://arxiv.org/abs/1803.09010)

**Key Resources:** [NIST AI RMF Full Framework](https://www.nist.gov/itl/ai-risk-management-framework) · [EU AI Act Explorer](https://artificialintelligenceact.eu/) · [OECD AI Policy Observatory](https://oecd.ai/) · [ISO/IEC 42001 — AI Management System](https://www.iso.org/standard/81230.html)

---

## Phase 6: Advanced & Specialization (Weeks 24–30+)

> Specialize in high-value AI security assessment areas and build your professional edge in this rapidly evolving field.

### Agentic AI & Tool-Use Security

Assess AI agents with tool access: code execution sandboxing, API call authorization, chain-of-thought manipulation, agent goal hijacking, multi-agent system attacks, MCP (Model Context Protocol) security, function calling injection.

📖 [Anthropic — Tool Use Docs](https://docs.anthropic.com/en/docs/build-with-claude/tool-use) · ⚙ [AgentDojo Benchmark](https://github.com/ethz-spylab/agentdojo) · 📖 [OWASP — Excessive Agency](https://owasp.org/www-project-top-10-for-large-language-model-applications/) · 📖 [MCP Specification](https://modelcontextprotocol.io/)

### RAG System Security

Vector database poisoning, embedding space attacks, retrieval manipulation, document injection, context window overflow via retrieved docs, metadata injection, hybrid search exploitation.

📖 [RAG Security — OWASP](https://owasp.org/www-project-top-10-for-large-language-model-applications/) · 📖 [LlamaIndex Documentation](https://docs.llamaindex.ai/en/stable/) · 📖 [Weaviate Security Docs](https://weaviate.io/developers/weaviate)

### AI Infrastructure Hardening

Secure GPU cluster management, model serving endpoint auth/authz, inference API rate limiting and abuse prevention, model weight encryption at rest and in transit, secure model deployment pipelines (CI/CD for ML), Kubernetes security for ML workloads.

📖 [NVIDIA Triton Server](https://github.com/triton-inference-server/server) · 📖 [Kubernetes Security Best Practices](https://kubernetes.io/docs/concepts/security/) · 📖 [MLSecOps Reference](https://mlsecops.com/) · 📖 [vLLM Deployment Guide](https://docs.vllm.ai/en/latest/)

### Multimodal & Emerging Attack Surfaces

Vision-language model attacks (adversarial images, typographic attacks), audio model manipulation, video understanding exploits, cross-modal injection, deepfake detection evasion, AI-generated content watermarking circumvention.

📖 [Typographic Attacks Paper](https://arxiv.org/abs/2106.09413) · 📖 [Adversarial Patches — Physical Attacks](https://arxiv.org/abs/1712.09665) · 📖 [C2PA — Content Authenticity](https://c2pa.org/) · ⚙ [RobustBench](https://robustbench.github.io/)

**Key Resources:** [Anthropic Research Publications](https://www.anthropic.com/research) · [Google DeepMind Safety Research](https://deepmind.google/research/) · [SANS AI Security Training](https://www.sans.org/) · [AI Village — DEF CON](https://aivillage.org/)

---

## 🗓 Suggested Weekly Habit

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

## ⚡ Hands-On Labs

| Platform | Cost | Focus |
|----------|------|-------|
| [Gandalf — Lakera](https://gandalf.lakera.ai/) | Free | Prompt injection CTF (levels of difficulty) |
| [Damn Vulnerable LLM Agent](https://github.com/WithSecureLabs/damn-vulnerable-llm-agent) | Free | Vulnerable LLM agent exploitation |
| [AI Goat — OWASP](https://github.com/dhammon/ai-goat) | Free | Vulnerable-by-design AI environments |
| [Giskard Red Teaming](https://www.giskard.ai/) | Freemium | Automated LLM vulnerability detection |
| [Crucible — Dreadnode](https://crucible.dreadnode.io/) | Free | AI/ML red team challenges & CTF |
| [HackAPrompt](https://www.aicrowd.com/challenges/hackaprompt-2023) | Free | Prompt injection competition & dataset |
| [ART Labs — IBM](https://github.com/Trusted-AI/adversarial-robustness-toolbox) | Free | Adversarial ML hands-on tutorials |
| [AI Village CTF Archives](https://aivillage.org/) | Free | DEF CON AI hacking challenge archives |

---

## ◆ Certification Path

AI security is an emerging field — certifications are still catching up. Prioritize practical skills and contributions to OWASP/MITRE ATLAS. These credentials validate foundational knowledge.

| # | Certification | Stage | Difficulty |
|---|--------------|-------|------------|
| 1 | [OWASP AI Security Fundamentals](https://owasp.org/www-project-top-10-for-large-language-model-applications/) | Foundation | ⬛ |
| 2 | [Google Professional ML Engineer](https://cloud.google.com/learn/certification/machine-learning-engineer) | ML Core | ⬛⬛ |
| 3 | [AWS Machine Learning Specialty](https://aws.amazon.com/certification/certified-machine-learning-specialty/) | Cloud ML | ⬛⬛ |
| 4 | [GIAC Machine Learning Security (GMLS)](https://www.giac.org/certifications/machine-learning-security-gmls/) | Specialization | ⬛⬛⬛ |
| 5 | [Offensive Security OSCP + AI Red Teaming](https://www.offsec.com/courses-and-certifications/) | Offensive Edge | ⬛⬛⬛⬛ |

---

## Contributing

Found a broken link, want to add a resource, or have a better lab recommendation? PRs welcome.

## License

MIT — use, share, and modify freely.
