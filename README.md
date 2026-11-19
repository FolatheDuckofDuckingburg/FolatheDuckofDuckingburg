

# Hi, I'm Folarera 👋

**Student Researcher | Computational Neuroscience · Cognitive Neuroscience · Neural Engineering · Mathematical Physics**

I’m interested in understanding how complex systems work — from the mathematical structures underlying physical theories to the computational mechanisms through which the brain learns, remembers, perceives, and makes decisions.

My work and independent projects explore computational neuroscience, cognitive neuroscience, neural engineering, scientific computing, mathematical modelling, and reproducible research. I’m particularly interested in connecting mathematical theory with computational models and empirical investigation.

I build research software, investigate scientific questions, and develop tools for learning and scientific exploration.

---

## Research interests

My interests span several interconnected areas:

- **Computational neuroscience:** neural dynamics, neural computation, computational models of brain function, and learning systems.
- **Cognitive neuroscience:** the neural implementation of cognition, learning and memory, attention, executive function, perception, decision-making, and brain–behaviour relationships.
- **Neural engineering:** brain–computer interfaces, neural feedback systems, and closed-loop learning.
- **Mathematical neuroscience:** dynamical systems, mathematical descriptions of neural activity, and theoretical models of learning.
- **Mathematical physics:** foundations of physics, causal set theory, discrete spacetime, and mathematical structures in physical theories.
- **Scientific computing and scientific machine learning:** numerical methods, simulation, computational experimentation, and machine-learning-assisted scientific investigation.
- **Reproducibility and computational methodology:** provenance, validation, uncertainty, falsifiability, and reliable scientific software.
- **Computational creativity:** computational approaches to creative processes and generative systems.

I’m especially interested in research that connects mathematical descriptions, computational models, and meaningful scientific questions.

---

## Selected research and engineering projects

### 1. Neural Feedback Optimization Theory (NFOT)

**Repository:** [Noggin-Labs/Neural-Feedback-Optimization-Theory](https://github.com/Noggin-Labs/Neural-Feedback-Optimization-Theory)

NFOT investigates the relationship between feedback timing and performance in closed-loop neural and learning systems.

A central quantity is the **Write-Back Gap**:

[
L=t\_{fb}-t_0
]

where (t_0) represents the first stimulus onset and (t\_{fb}) represents the onset of the corresponding feedback display.

The research explores whether feedback timing may be associated with differences in learning and performance, while examining the methodological requirements for interpreting those relationships.

**Research status:**

- Version 6 has been submitted to *Computational Brain & Behavior* and is currently with the editor.
- Version 7 is a subsequent research iteration, not the submitted manuscript.
- Earlier analyses are treated as reported findings requiring appropriate provenance checks and independent validation.

Related directions include source-level data auditing, model specification, falsification criteria, and prospective experimental design.

### 2. VampireBCI

**Repository:** [FolatheDuckofDuckingburg/VampireBCI](https://github.com/FolatheDuckofDuckingburg/VampireBCI)

A Python-based research pipeline for extracting trial-level feedback timing and target-selection information from BCI recordings.

The project emphasizes:

- Explicit event provenance.
- Trial-level timing extraction.
- Target-selection and correctness information.
- Conservative handling of ambiguous records.
- Validation through automated software tests.

The aim is to make relevant experimental data easier to inspect and analyze without silently inferring missing information.

### 3. AXIOM

**Repository:** [AXIOM-Neuro/AXIOM](https://github.com/AXIOM-Neuro/AXIOM)

AXIOM is a domain-specific language and computational environment for computational neuroscience.

Its developing capabilities include:

- A custom `.ax` language.
- Lexer, parser, and interpreter.
- Current-driven leaky integrate-and-fire neuron models.
- Unit-aware quantities.
- Numerical integration methods.
- Stimulus generation and recording.
- Python interfaces and an optional C++ numerical backend.

The longer-term goal is to develop a useful environment for expressing and experimenting with computational neuroscience models.

### 4. RADIANT

**Repository:** [Noggin-Labs/RADIANT](https://github.com/Noggin-Labs/RADIANT)

An exploration of AI tutor evaluation, focusing on the quality and reliability of generated explanations.

Research directions include:

- Evidence-grounded explanations.
- Answer verification.
- Reasoning evaluation.
- Reliability and consistency.
- Structured assessment of educational responses.

The project is concerned with evaluating whether an AI tutor's explanations are supported, rather than simply whether they sound convincing.

### 5. Noggimigo

**Repository:** [Noggin-Labs/Noggimigo](https://github.com/Noggin-Labs/Noggimigo)

An experimental Socratic tutoring engine designed around structured teaching, deterministic verification, and adaptable explanations.

Current development includes:

- Structured lesson progression.
- Deterministic answer verification.
- Misconception-aware feedback.
- Progressive hints.
- Configurable teaching preferences.
- Optional local language-model integration.
- Exploratory learner-modelling approaches.

The central design principle is that language models may assist with explanations, but authoritative answer verification should remain grounded in deterministic checks wherever possible.

### 6. Cavity-Flow-Lab

**Repository:** [FolatheDuckofDuckingburg/Cavity-Flow-Lab](https://github.com/FolatheDuckofDuckingburg/Cavity-Flow-Lab)

A numerical computing project exploring the two-dimensional incompressible Navier–Stokes equations through the lid-driven cavity problem.

The implementation explores:

- Staggered-grid velocity representations.
- Pressure correction and projection.
- Numerical advection and diffusion.
- Adaptive timestep selection.
- Divergence diagnostics.
- Grid studies and benchmark tooling.

The project is an opportunity to investigate numerical methods, simulation design, and the practical challenges of computational fluid dynamics.

### 7. Assumption Stress Testing (AST)

**Repository:** [FolatheDuckofDuckingburg/assumption-stress-testing](https://github.com/FolatheDuckofDuckingburg/assumption-stress-testing)

A computational exploration of how assumptions affect the recovery of underlying structures from synthetic observations.

The project investigates:

- Synthetic graph generation.
- Statistical dependence and mutual information.
- Pairwise graph inference.
- Precision, recall, and F1 evaluation.
- Repeated-seed experimentation.
- Formalization of selected mathematical propositions in Lean 4.

AST is exploratory. Its synthetic experiments investigate the behaviour of a particular inference setup; they do not establish new physical theories or demonstrate that existing physical theories are incorrect.

### 8. Graphify contributions and evaluation

**Repository fork:** [FolatheDuckofDuckingburg/graphify](https://github.com/FolatheDuckofDuckingburg/graphify)

Work in the Graphify ecosystem has involved exploring code-graph construction and semantic relationships in software.

Areas of interest include:

- Ruby mixin resolution.
- TypeScript property and `this.field` inference.
- AST-based code analysis.
- Semantic graph accuracy.
- Comparative evaluation of coding-agent workflows.

I’m also interested in designing controlled benchmarks to investigate when code-graph context improves software-engineering tasks.

### 9. Noggin

**Repository:** [Noggin-Labs/Noggin](https://github.com/Noggin-Labs/Noggin)

An educational technology project exploring adaptive and accessible learning experiences.

Its broader direction includes interactive lessons, learner-facing tools, tutoring support, and flexible learning experiences.

Accessibility considerations include predictable navigation, flexible pacing, alternative explanations, and configurable presentation.

[Visit Noggin](https://noggin-gbdy.onrender.com/)

### 10. PenPal

**Repository:** [Noggin-Labs/PenPal](https://github.com/Noggin-Labs/PenPal)

An exploration of accessible, social-first language learning.

The project considers how language-learning tools can accommodate different reading and communication preferences through customizable text presentation, phonetic support, and multisensory learning resources.

### 11. Math Lab

**Repository:** [Math-Lab-official/math-lab](https://github.com/Math-Lab-official/math-lab)

A developing collaborative mathematics initiative created by Emily Bu (**[@mathlabofficial\_](https://www.instagram.com/mathlabofficial_/))&#x20;**&#x66;ocused on mathematical investigations, problem-solving, and proof.

Its direction includes local mathematical communities, shared investigations, learning resources, and opportunities to explore mathematics collaboratively.

---

## Long-term research vision:&#x20;

### Neural Computation and Cognition Lab

The **Neural Computation and Cognition Lab (NCCL)** is my long-term vision for a research environment connecting mathematical, computational, cognitive, and engineering approaches to understanding the nervous system.

Its envisioned research programmes include:

1. **Computational Neuroscience** — modelling neural systems, neural dynamics, and information processing.
2. **Cognitive Neuroscience** — investigating the neural mechanisms underlying learning, memory, attention, perception, and decision-making.
3. **Neural Engineering** — developing computational and engineering approaches to interacting with neural systems.
4. **Brain–Computer Interfaces** — studying closed-loop interaction, neural feedback, and adaptive systems.
5. **Mathematical Neuroscience** — developing mathematical descriptions of neural and cognitive phenomena.
6. **Scientific Machine Learning** — investigating machine-learning methods for scientific modelling, analysis, and discovery.

The broader ambition is to bring mathematical theory, computational experimentation, empirical research, and reproducible scientific software into one research environment.

---

## Technical interests and tools

**Programming:** Python, TypeScript, JavaScript, Ruby, C++, Lean 4

**Scientific computing:** NumPy, SciPy, numerical simulation, statistical analysis, computational modelling

**Neuroscience and research:** computational neuroscience, BCI data analysis, neural modelling, experimental methodology, reproducibility, cognitive neuroscience

**Machine learning:** Hugging Face, local language models, model evaluation, scientific machine learning

**Development:** Git, GitHub, VS Code, Linux environments, automated testing, CI

**Mathematics:** algebra, calculus, linear algebra, differential equations, probability, statistics, mathematical modelling

---

## Research philosophy

I value careful scientific reasoning over impressive-sounding claims.

My approach emphasizes:

- Reproducibility and transparent methodology.
- Clear separation between observations, interpretations, and hypotheses.
- Explicit documentation of data provenance.
- Appropriate uncertainty and limitations.
- Falsifiable research questions.
- Computational tools that can be inspected and tested.
- Mathematical clarity and empirical accountability.

A working implementation is not automatically a validated scientific result, and a promising hypothesis is not an established mechanism.

---

## Find me elsewhere

- **GitHub:** [@FolatheDuckofDuckingburg](https://github.com/FolatheDuckofDuckingburg)
- **Research organization:** [Noggin Labs](https://github.com/Noggin-Labs)
- **ORCID:** [0009-0007-2148-5675](https://orcid.org/0009-0007-2148-5675)

---

*Exploring the mathematics of complex systems, the computational foundations of cognition, and the engineering of intelligent tools.*

