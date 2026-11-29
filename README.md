# Hi, I'm Folarera 👋

**Student Researcher | Computational Neuroscience · Cognitive Neuroscience · Neural Engineering · Theoretical Physics · Machine Learning**

I’m interested in understanding how the brain learns, remembers, perceives, and makes decisions—and in building computational systems informed by those processes.

My work spans computational and cognitive neuroscience, brain–computer interfaces, neural feedback, memory modelling, brain-inspired intelligent systems, and scientific machine learning. I also pursue theoretical physics through independent work on the assumptions and mathematical foundations of physical theories.

I build research software, design computational experiments, and investigate scientific questions. I aim to keep the distinction clear between an implemented system, an exploratory result, a proposed experiment, and an independently supported scientific conclusion.

---

## Research interests

- **Computational neuroscience:** neural computation, neural dynamics, models of learning and memory, and computational accounts of brain function.
- **Cognitive neuroscience:** learning, episodic memory, attention, perception, decision-making, and the neural basis of cognition.
- **Neural engineering and BCIs:** neural-signal analysis, brain–computer interfaces, feedback timing, and closed-loop systems.
- **Memory and learning systems:** hippocampal-inspired models, pattern separation, pattern completion, retrieval, and temporal credit assignment.
- **Brain-inspired intelligent systems:** computational architectures informed by mechanisms of biological cognition, adaptive systems, and learner modelling.
- **Machine learning and scientific AI:** model evaluation, reasoning assessment, local language models, and machine-learning methods for scientific investigation.
- **Theoretical physics:** general relativity, causal set theory, quantum gravity, and the mathematical foundations of physical theories.
- **Research methodology:** reproducibility, data provenance, validation, uncertainty, falsifiability, and reliable scientific software.

---

## Selected research projects

### 1. Neural Feedback Optimization Theory (NFOT)

**Repository:** [NCCL-Research/Neural-Feedback-Optimization-Theory](https://github.com/NCCL-Research/Neural-Feedback-Optimization-Theory)

NFOT is a research programme investigating whether trial-level feedback timing and its distribution contain information about performance in closed-loop learning systems.

A central operational variable is the **Write-Back Gap**:

\[
L = t_{\mathrm{fb}} - t_0
\]

In the historical BCI analysis, \(t_0\) is the first verified `StimulusBegin` rising edge in Phase 2, and \(t_{\mathrm{fb}}\) is the corresponding `DisplayResult` software event marker in Phase 3. This is a software-recorded event interval—not a measurement of physical display onset, neural processing time, or a biological eligibility trace.

**Current direction:**
- Reconstruct and audit the provenance of historical event-level data.
- Refine operational definitions, analysis specifications, and falsification criteria.
- Develop an instrumented prospective experiment comparing feedback-timing conditions while controlling their mean.
- Separate implementation checks, observational associations, prospective causal evidence, and proposed mechanisms.

**Publication status:** A version 6 manuscript was submitted to *Computational Brain & Behavior* and the submission was rejected. The research programme continues; no causal effect or biological mechanism is claimed as established.

### 2. VampireBCI

**Repository:** [FolatheDuckofDuckingburg/VampireBCI](https://github.com/FolatheDuckofDuckingburg/VampireBCI)

A conservative Python pipeline for extracting trial-level feedback-timing and target-selection information from bigP3BCI-format EDF recordings.

The maintained implementation emphasizes:
- Explicit event and file provenance.
- Trial-level event pairing and timing extraction.
- Conservative target and correctness reconstruction.
- Fail-closed handling of ambiguous or incomplete event streams.
- Automated tests for software behaviour.

The tests establish properties of the extraction implementation; they do not independently validate the scientific interpretation of the source dataset.

### 3. The Memory Machine

**Repository:** [NCCL-Research/The-Memory-Machine](https://github.com/NCCL-Research/The-Memory-Machine)

A cognitive-science and computational-neuroscience project exploring episodic memory through a hybrid cognitive and computational model inspired by hippocampal memory mechanisms.

The research focuses on:
- Pattern separation and representations of overlapping experiences.
- Pattern completion and retrieval from incomplete cues.
- Episodic retrieval under interference.
- Representational information preservation, robustness, and capacity.

**Current status:** MM-01 has an implemented computational runner, encoder baselines, reproducibility checks, and automated tests. The protocol remains preliminary; the full experiment has not been run. MM-02 and biological validation have not been completed. The model is an experimental computational framework, not a claim of biological equivalence.

### 4. RADIANT

**Repository:** [NCCL-Research/RADIANT](https://github.com/NCCL-Research/RADIANT)

**RADIANT (Reasoning Analysis and Diagnostic Investigation for Advanced Neural-informed Tutoring)** investigates whether AI tutors can diagnose mathematical reasoning from students’ intermediate work rather than relying only on final answers.

The evaluation framework is being developed around:
- Diagnosis accuracy against protocol-defined reference labels.
- Sensitivity to controlled changes in relevant evidence.
- Consistency across paraphrases that preserve the underlying reasoning.
- Abstention, coverage, and selective accuracy.
- Evidence attribution and feedback quality, evaluated separately from label correctness.

Typed research records, baseline metrics, pair-aware evaluation utilities, and validated JSONL data structures are implemented. The benchmark casebook, finalized protocol, model evaluation, and confirmatory results are not yet complete. No diagnostic-performance results are claimed.

### 5. Noggimigo

**Repository:** [NCCL-Research/noggimigo](https://github.com/NCCL-Research/noggimigo)

An open-source, locally runnable Socratic AI tutoring engine. Noggimigo is a tutoring system—not a language model.

Its deterministic core handles lesson progression, answer verification, hints, session state, and structured feedback. Optional local language models can help generate teaching messages, but they do not decide whether an answer is correct or whether a learner advances.

Current components include:
- Reusable tutoring sessions and explicit curriculum definitions.
- Exact fraction, decimal, and text answer verification.
- Misconception-aware feedback and progressive hints.
- Configurable teaching preferences and bounded session history.
- Exploratory learner-modelling baselines, including Bayesian Knowledge Tracing estimates.
- Evaluation metrics such as Brier score, expected calibration error, and monotonicity.
- Optional local Hugging Face Transformers and Ollama integration.

The learner-modelling and evaluation components are developing baselines, not validated measures of an individual learner’s abilities.

### 6. AST and AST-RI

**Repository:** [FolatheDuckofDuckingburg/assumption-stress-testing](https://github.com/FolatheDuckofDuckingburg/assumption-stress-testing)

AST is an independent theoretical-physics research initiative. It examines the assumptions and mathematical foundations of physical theories, reproduces established results, and studies the consistency and consequences of carefully specified changes to theoretical assumptions.

Its areas of investigation include general relativity, gravitation, black-hole physics, causal set theory, quantum gravity, cosmology, quantum field theory, and theoretical particle physics.

**AST-RI** is the theoretical-physics research-intelligence initiative within this work. Its initial infrastructure includes a source registry and research-organization specifications.

The project distinguishes mathematical consistency from physical evidence. Reproducing an established result, formalizing a proposition, or running a computational experiment does not by itself establish a new physical theory.

### 7. AXIOM

**Repository:** [The-AXIOM-Programming-Language/AXIOM](https://github.com/The-AXIOM-Programming-Language/AXIOM)

AXIOM is an independent scientific programming language being developed for computational neuroscience.

The project is transitioning from a Python-hosted prototype to a native Rust toolchain. The current native implementation includes a small language core, syntax checking, arithmetic and string expressions, scientific unit scale names, and command-line execution. The neuroscience interpreter supports an initial neuron-simulation workflow.

Longer-term goals include typed scientific expressions, dimensional unit checking, reproducible numerical simulation, neuroscience primitives, and structured data export. These remain roadmap goals unless documented as implemented in the repository.

---

## Engineering and applied AI

### Noggin

**Repository:** [NCCL-Research/Noggin](https://github.com/NCCL-Research/Noggin)

An early-stage educational platform exploring accessible, flexible learning experiences. The current application includes a prototype learner interface, authored curriculum, learner presentation preferences, and integration with Noggimigo.

The platform is not yet a complete adaptive-learning system: production learner accounts, cross-device progress synchronization, and full parent or teacher portals remain outside the current implementation.

[Visit Noggin](https://noggin-gbdy.onrender.com/)

### PenPal

**Repository:** [NCCL-Research/PenPal](https://github.com/NCCL-Research/PenPal)

An adaptive, social-first language-learning project exploring accessible reading, writing, and communication experiences. Its design direction includes configurable text presentation, phonetic scaffolding, and multisensory learning support.

### AI Benchmark Observatory

**Repository:** [FolatheDuckofDuckingburg/ai-benchmark-observatory](https://github.com/FolatheDuckofDuckingburg/ai-benchmark-observatory)

An observational analysis comparing chat-tuned and pretrained language-model entries across several reasoning and instruction-following benchmarks using an archived 2025 Open LLM Leaderboard snapshot.

The analysis distinguishes group differences from causal effects. The current pipeline can reproduce analyses from committed transcriptions, but those transcriptions have not all been independently verified against the original source export. Results should be interpreted with those provenance and matching limitations in mind.

### Graphify contributions and evaluation

**Repository:** [FolatheDuckofDuckingburg/graphify](https://github.com/FolatheDuckofDuckingburg/graphify)

Exploration and contribution work in code-graph tooling, including AST-based relationships, semantic code context, and evaluation of coding-agent workflows. I’m interested in controlled tests of when graph-based context improves software-engineering tasks.

### AskVerity OS

**Repository:** [FolatheDuckofDuckingburg/AskVerity-OS](https://github.com/FolatheDuckofDuckingburg/AskVerity-OS)

A lightweight browser-based desktop environment with an optional local language-model connection through Ollama. It explores local-first software, transparent capability boundaries, and model-assisted interaction without requiring a hosted inference API.

---

## Neural Computation and Cognition Lab

**Organization:** [Neural Computation and Cognition Lab (NCCL)](https://github.com/NCCL-Research)

NCCL is a research and development initiative focused on computational and cognitive neuroscience, neural engineering, and brain-inspired intelligent systems.

Its long-term direction is to connect:
1. Computational models of neural systems and cognition.
2. Research on learning, memory, attention, and perception.
3. Neural-signal analysis and brain–computer interfaces.
4. Computational approaches to assistive and adaptive technologies.
5. Reproducible scientific software and responsible machine learning.

NCCL's project descriptions represent a mixture of active development, preliminary research, and longer-term directions; they should not be read as claims of completed or clinically validated programmes.

---

## Technical interests and tools

- **Programming:** Python, Rust, TypeScript, JavaScript, C++, Lean 4.
- **Scientific computing:** NumPy, SciPy, numerical modelling, simulation, statistical analysis.
- **Neuroscience:** BCI data analysis, EDF event processing, neural modelling, experimental design, cognitive and computational neuroscience.
- **Machine learning:** Hugging Face, Transformers, PyTorch, local language models, model evaluation.
- **Research engineering:** Git, GitHub, VS Code, automated testing, CI, data provenance, reproducibility.

Tools and languages vary by project; a technology appearing here does not imply equal depth or production use across every repository.

---

## Research philosophy

I value careful scientific reasoning over impressive-sounding claims.

My approach emphasizes:
- Reproducibility and transparent methodology.
- Clear separation between observations, interpretations, hypotheses, and conclusions.
- Explicit data and event provenance.
- Appropriate uncertainty, limitations, and negative results.
- Falsifiable research questions and independent validation.
- Software that can be inspected, tested, and reproduced.

A working implementation is not automatically a validated scientific result. A model is not automatically a faithful representation of biology. A mathematically consistent proposal is not automatically a physically true theory.

---

## Find me elsewhere

- **GitHub:** [@FolatheDuckofDuckingburg](https://github.com/FolatheDuckofDuckingburg)
- **Research organization:** [Neural Computation and Cognition Lab](https://github.com/NCCL-Research)
- **ORCID:** [0009-0007-2148-5675](https://orcid.org/0009-0007-2148-5675)
- **Hugging Face:** [FolatheDuckofDuckingburg](https://huggingface.co/FolatheDuckofDuckingburg)

---

*Understanding the brain, building computational systems inspired by it, and investigating the physical principles that shape our world.*
