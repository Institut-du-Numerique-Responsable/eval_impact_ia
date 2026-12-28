<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Institut-du-Numerique-Responsable/.github/main/profile/assets/inr-logo-horizontal-blanc.svg">
    <img src="https://raw.githubusercontent.com/Institut-du-Numerique-Responsable/.github/main/profile/assets/inr-logo-horizontal-couleur.svg" alt="Institut du Numérique Responsable" width="300">
  </picture>
</p>

🇫🇷 [Lire en français](README.md)

# resource & document base for an AI environmental impact calculator

[![CC0 1.0 license](https://img.shields.io/badge/license-CC0_1.0-6a9955?style=flat-square)](LICENSE)
[![60 references](https://img.shields.io/badge/references-60_publications-2c6e9b?style=flat-square)](#a-documentary-references)
[![92 resources](https://img.shields.io/badge/resources-92_resources-2c6e9b?style=flat-square)](#b-software-resources)
[![Indicators CO2e kWh water ADPe](https://img.shields.io/badge/indicators-gCO₂e_·_kWh_·_water_·_ADPe-4c8c4a?style=flat-square)](#c-proposed-methodology)
[![Last update](https://img.shields.io/github/last-commit/Institut-du-Numerique-Responsable/eval_impact_ia?style=flat-square&label=last%20update&color=888888)](https://github.com/Institut-du-Numerique-Responsable/eval_impact_ia/commits/main)
[![Institut du Numérique Responsable](https://img.shields.io/badge/Institut%20du%20Numérique%20Responsable-0055a4?style=flat-square&logo=organization&logoColor=white)](https://institutnr.org)
[![Maintained by INR](https://img.shields.io/badge/maintained%20by-INR-0055a4?style=flat-square&logo=organization)](https://institutnr.org)

> **In brief**: 60 documentary references and 92 resources (67 software resources, 25 EcoInfo pages) for calculating the environmental impact of AI in terms of carbon, energy, water and abiotic resources (ADPe). You will find a proposed method and tools such as CodeCarbon, EcoLogits, Scaphandre and perf-sentinel.

## About the project

The [Institut du Numérique Responsable](https://institutnr.org) (INR), a French organization committed to eco-designed and frugal digital technology, develops and maintains **eval_impact_ia**. We classify publications and tools according to their role in a calculator: method, measurement, estimation, standardization.

The scope covers model training and inference, hardware manufacturing and data center cooling. [SOURCES.md](SOURCES.md) details the sources we have searched and those we have ruled out.

INR checks the links, updates the repository every month and runs the French-speaking and international community around the topic. To suggest a resource, follow [CONTRIBUTING.md](CONTRIBUTING.md).

Contact: [contact@institutnr.org](mailto:contact@institutnr.org) | [@INR_Numerique](https://twitter.com/INR_Numerique)

---

## Use cases

### For researchers
- **Find publications** on the LCA of LLMs → [Section A.1](#a1-full-lca-of-a-model-reference-methods)
- **Compare methodologies** → [Section A.2](#a2-training-and-inference-energy-predictive-models)
- **Study infrastructure** → [Section A.3](#a3-infrastructure-data-center-hpc-storage)
- **Analyze public policies** → [Section A.4](#a4-framing-public-policies-rebound-effect)
- **Cite verified sources** → [SOURCES.md](SOURCES.md)

### For engineers and developers
- **Measure the impact of a model** → [Section B.1](#b1-estimate-the-impact-of-an-ai-model)
- **Measure electricity consumption** → [Section B.2](#b2-measure-electricity-consumption)
- **Estimate manufacturing impacts** → [Section B.3](#b3-estimate-manufacturing-impacts-hardware-lca)
- **Convert to carbon** → [Section B.4](#b4-convert-to-carbon-electricity-intensity-and-cloud)
- **Standardize the calculation** → [Section B.5](#b5-standardize-the-calculation)
- **Integrate into CI/CD** → [Section B.6](#b6-integrate-into-cicd-and-scheduling)
- **Measure on the digital service side** → [Section B.7](#b7-measure-on-the-digital-service-side)
- **Use digital commons** → [Section B.8](#b8-digital-commons-guides-and-curated-lists)
- **Explore EcoInfo resources** → [Section B.9](#b9-ecoinfo-resources-cnrs)

### For decision-makers and managers
- **Understand the issues** → [Section A.4](#a4-framing-public-policies-rebound-effect)
- **Find institutional reports** → [Section D.1](#d1-reference-reports-updated-every-year)
- **Identify laboratories** → [Section D.2](#d2-laboratories-that-publish-regularly)
- **Access networks** → [Section D.3](#d3-networks-and-portals-to-query-directly)
- **Consult databases** → [Section D.5](#d5-databases-and-emission-factors)

---

## Contents

Four indicators: carbon (gCO₂e), energy (kWh), water (L), abiotic
resources (gSbe).

- [A. Documentary references](#a-documentary-references): 60 references, mainly from HAL and arXiv. The method, the orders of magnitude, the framing.
- [B. Software resources](#b-software-resources): 67 software resources, mainly GitHub and GitLab repositories, and 25 EcoInfo pages.
- [C. Proposed methodology](#c-proposed-methodology): calculation summary and seven points to watch.
- [SOURCES.md](SOURCES.md): the sources analyzed, the sorting method and the exclusions.
- [D. Where to look for other sources](#d-where-to-look-for-other-sources):
  - [D.1 Annual reports](#d1-reference-reports-updated-every-year) ·
  - [D.2 Laboratories](#d2-laboratories-that-publish-regularly) ·
  - [D.3 Networks](#d3-networks-and-portals-to-query-directly) ·
  - [D.4 Data center operators](#d4-data-center-operator-reports) ·
  - [D.5 Databases](#d5-databases-and-emission-factors) ·
  - [D.6 Events and training](#d6-events-training-and-specialized-media) ·
  - [D.7 Foresight](#d7-monitoring-and-foresight-analysis) ·
  - [D.8 Security](#d8-security-and-compliance) ·
  - [D.9 Community](#d9-community-and-encyclopedic-resources)

---

## A. Documentary references

Publications arranged by calculator building block. HAL for French-language
research, arXiv for the rest.

### A.1 Full LCA of a model: reference methods

| Reference | Year | Type | Contribution |
|---|---|---|---|
| [Life Cycle Assessment of Pre-training the Lucie 7B Open-Source LLM on the Jean Zay Supercomputer](https://hal.science/hal-05685132v1) | 2026 | Report | The full LCA of a real LLM pre-training run on a supercomputer. The reference closest to the goal. |
| [More than carbon: cradle-to-grave environmental impacts of GenAI training on the Nvidia A100 GPU](https://hal.science/hal-05667182v1) | 2026 | Article | Multi-criteria, cradle to grave, at GPU level. One of the few quantified LCIs for this range of hardware. |
| [L'empreinte environnementale complète d'un usage numérique](https://theses.hal.science/tel-04874694v1) | 2024 | Thesis | LCA framework for a digital service, from the user device to the data center. |
| [Analysis of the Relationship Between Carbon Footprint and Mineral Resource Depletion in the LCA of Digital Systems](https://hal.science/hal-05631178v1) | 2026 | Conference paper | Why not stop at carbon: the GWP / ADPe pair. |
| [Automating Inventory for LCA of Computing Systems through Machine Vision](https://hal.science/hal-05661956v1) | 2026 | Conference paper | Automating the hardware inventory, a classic LCA bottleneck. |
| [LCA of Mistral Large 2](https://mistral.ai/fr/news/our-contribution-to-a-global-environmental-standard-for-ai/) | 2025 | Product LCA | The only model publisher to release a full LCA: 20.4 ktCO₂e, 281,000 m³ of water and 660 kg Sb eq for training and 18 months of use, then 1.14 gCO₂e and 45 mL of water for a 400-token response. Compliant with the ISO 14040/44 standards and the GHG Protocol Product Standard, conducted with Carbone 4 and ADEME, reviewed by Resilio and Hubblo. The reporting format to aim for. |
| [Beyond Efficiency: A Systematic Review of Energy Consumption and Carbon Footprint Across the AI Lifecycle](https://doi.org/10.3390/su18031359) | 2026 | Systematic review | Summary of quantitative studies across the whole life cycle: training, inference, hardware, infrastructure. The starting point for setting a scope. |
| [Generative AI impact assessment through a life cycle analysis of multiple data center typologies](https://doi.org/10.1016/j.apenergy.2025.127288) | 2026 | Article (Applied Energy) | Compares the LCA of several data center architectures and shows how much the choice of model and location matters. |
| [Quantifying and Disclosing the Environmental Footprint of AI in Research: Life Cycle-Informed Framework and Open-Access Calculator](https://doi.org/10.2196/90770) | 2026 | Article (JMIR AI) | Complete calculation framework: operational energy, grid intensity, PUE, water, hardware manufacturing. Defines a minimum set of data to publish for a result to be verifiable. |
| [Estimating the Carbon Footprint of BLOOM, a 176B Parameter Language Model](https://arxiv.org/abs/2211.02001) | 2022 | Preprint | Hugging Face breaks down the footprint of an open LLM: training, hardware manufacturing, deployment. The breakdown model to reuse. |

### A.2 Training and inference energy: predictive models

| Reference | Year | Type | Contribution |
|---|---|---|---|
| [WattLayer: Get Layers Right to Estimate Inference Energy of Neural Networks](https://hal.science/hal-05681820v1) | 2026 | Conference paper | Estimates inference energy **layer by layer**. |
| [A Framework for Analytical Performance and Energy Prediction of DL Training on GPUs](https://minesparis-psl.hal.science/hal-05398496v1) | 2025 | Conference paper | Predictive analytical model, without instrumenting the machine. |
| [Assessing the Energy and Carbon Emissions of Neural Speaker Verification Model in Training and Inference](https://hal.science/hal-05643961v1) | 2026 | Conference paper | Measurement protocol comparing training and inference. |
| [Energy-Aware Deep Learning on GPUs through Parameter Sharing and Mixed Precision Training](https://minesparis-psl.hal.science/hal-05393922v1) | 2025 | Conference paper | Quantifies the effect of implementation choices (precision, parameter sharing) on consumption. |
| [Energy-Aware Scheduling of Large-Scale Deep Learning Training](https://hal.science/hal-05531422v1) | 2026 | Conference paper | Energy-aware scheduling of large-scale training. |
| [Adaptive Inference for Cost-Efficient Deep Neural Networks](https://hal.science/tel-05504891v2) | 2026 | Thesis | Adaptive inference: adjusting the cost to the difficulty of the input. |
| [A Testbed Framework for Estimating the Environmental Impact of Agentic AI Workflows in HPC](https://hal.science/hal-05594455v1) | 2026 | Conference paper | Covers **agentic workflows**: several chained calls, cumulative cost. |
| [Heuristique, CSP ou LLM ? Étude comparative du coût énergétique du placement de services](https://hal.science/hal-05713191v1) | 2026 | Conference paper | Compares the energy cost of AI with that of a conventional algorithmic alternative. |
| [Estimating the environmental impact of Generative-AI services using an LCA-based methodology](https://inria.hal.science/hal-04346102v2) | 2024 | Conference paper | End-to-end LCA of an image generation service (Stable Diffusion), including user devices and network. Separates manufacturing impacts from use impacts. |
| [Empirical Evaluation of the Energy Impact of Large Language Models for Code Generation and Optimization](https://theses.hal.science/tel-05369950) | 2025 | Thesis | Measures the energy of code assistants and shows that optimizing code with an LLM only pays off if the code runs often enough. |
| [The Carbon Cost of Intelligence: A Domain-Specific Framework for Measuring AI Energy and Emissions](https://doi.org/10.3390/en19030642) | 2026 | Article (Energies) | Segments the footprint by workload type, with empirical measurements on GPT-4. Useful for reasoning by use rather than by model. |
| [Llama 2: Open Foundation and Fine-Tuned Chat Models](https://arxiv.org/abs/2307.09288) | 2023 | Technical report | One of the few model reports to document hardware, pre-training duration and carbon estimate. The level of transparency to demand. |
| [From Words to Watts: Benchmarking the Energy Costs of Large Language Model Inference](https://arxiv.org/abs/2310.03003) | 2023 | Preprint | MIT Lincoln Laboratory measures the inference energy of LLMs on a supercomputer, by model size and by configuration. |
| [Power Hungry Processing: Watts Driving the Cost of AI Deployment?](https://arxiv.org/abs/2311.16863) | 2023 | Preprint | Hugging Face compares inference energy by task: image generation costs orders of magnitude more than classification. |
| [Great Power, Great Responsibility: Recommendations for Reducing Energy for Training Language Models](https://arxiv.org/abs/2205.09646) | 2022 | Preprint | MIT quantifies the savings from GPU power capping and early stopping of training. |
| [Carbon Emissions and Large Neural Network Training](https://arxiv.org/abs/2104.10350) | 2021 | Preprint | Google and Berkeley set out the factors that make the footprint vary by a factor of 100: model, hardware, data center, electricity mix. |
| [Carbontracker: Tracking and Predicting the Carbon Footprint of Training Deep Learning Models](https://arxiv.org/abs/2007.03051) | 2020 | Preprint | The University of Copenhagen describes the prediction method implemented in `carbontracker` (part B.1). |
| [Quantifying the Carbon Emissions of Machine Learning](https://arxiv.org/abs/1910.09700) | 2019 | Preprint | The founding paper of the ML CO2 Impact calculator (part B.1). The minimal formula, worth knowing before making it more complex. |
| [Energy and Policy Considerations for Deep Learning in NLP](https://arxiv.org/abs/1906.02243) | 2019 | Preprint | The text that opened up the subject, by quantifying language model training and hyperparameter search. |

### A.3 Infrastructure: data center, HPC, storage

| Reference | Year | Type | Contribution |
|---|---|---|---|
| [The Environmental Impacts Of High-Performance Computing: A Systematic Mapping Study](https://hal.science/hal-05601113v2) | 2026 | Review | Mapping of the literature. Start here. |
| [Analyse de l'empreinte carbone du HPC](https://hal.science/hal-05248774v1) | 2025 | Conference paper | Carbon footprint of a computing center, in French. |
| [Life Cycle Assessment of Edge Data Centers](https://hal-lirmm.ccsd.cnrs.fr/lirmm-05015619v2) | 2025 | Article | LCA with renewables and refurbished servers. |
| [Micro-Datacenters Model for Carbon Footprint Assessment and Energy Optimization](https://hal.science/hal-05252340v1) | 2025 | Poster | Calculation model for micro data centers. |
| [Modélisation et évaluation d'un concept de mini data center à faible impact environnemental](https://hal.science/tel-05520680v1) | 2025 | Thesis | Detailed design and evaluation. |
| [Carbon Footprint of Storage in Data Centers: the Impact of Using SSDs for Key-Value Stores](https://hal.science/hal-05447447v1) | 2025 | Conference paper | Storage, an item that calculators leave out. |
| [Carbon Topography Representation: Improving Impacts of Data Center Lifecycle](https://hal.science/hal-05138320v1) | 2025 | Conference paper | Spatial representation of impacts across the life cycle. |
| [ETP4HPC SRA 6 White Paper — Energy Efficiency and Sustainability](https://hal.science/hal-05494490v1) | 2026 | Report | European HPC roadmap. |
| [Energy-Aware Computing in the Year 2026](https://minesparis-psl.hal.science/hal-05632692v1) | 2026 | Conference paper | State of the art in energy-efficient computing. |
| [The carbon and water footprints of data centers and what this could mean for artificial intelligence](https://doi.org/10.1016/j.patter.2025.101430) | 2026 | Article (Patterns) | Covers carbon and water together at data center level, and points out what operators do not publish. |
| [Making AI Less "Thirsty": Uncovering and Addressing the Secret Water Footprint of AI Models](https://arxiv.org/abs/2304.03271) | 2023 | Preprint | The Ren Research Group (UC Riverside) separates the water consumed on site for cooling from the water consumed off site to generate electricity. The main source on the water dimension. |

### A.4 Framing, public policies, rebound effect

| Reference | Year | Type | Contribution |
|---|---|---|---|
| [Recommandations pour une action publique en faveur d'une IA générative respectueuse de l'environnement](https://hal.science/hal-04371031v2) | 2023 | Report | Frames the French position on sustainable generative AI. |
| [Promouvoir des modèles d'intelligence artificielle frugale pour et par les politiques publiques](https://hal.science/hal-04510171v1) | 2024 | Report | Defines frugal AI and its levers. |
| [The Environmental Impacts of Machine Learning Training Keep Rising — Evidencing Rebound Effect](https://hal.science/hal-04839926v5) | 2025 | Article | Shows empirically that efficiency gains are absorbed by growth in use. |
| [When rebound effect is not a side effect](https://hal.science/hal-05566029v1) | 2026 | Article | Sociotechnical analysis of the rebound effect in digital technology. |
| [How Hyper-Datafication Impacts the Sustainability Costs in Frontier AI](https://inria.hal.science/hal-05651665v1) | 2026 | Conference paper (FAccT) | Sustainability costs linked to the explosion of data. |
| [Environmental Cost of Artificial Intelligence: Carbon, Water and Land Footprints](https://unu.edu/inweh/collection/environmental-cost-of-AIs-Enrgy-Use-Carbon-water-and-land-footprints) | 2026 | Report (UNU-INWEH) | The United Nations University quantifies three footprints, including land, and documents the limits of public data. [PDF](https://collections.unu.edu/eserv/UNU:10647/UNU-INWEH-Report-The_Env_Cost_of_AI-2026.pdf) |
| [Scenario-based forecasting of the global energy demand and carbon footprint of artificial intelligence](https://pmc.ncbi.nlm.nih.gov/articles/PMC12978478/) | 2026 | Article (PLOS ONE) | Simulation framework up to 2050, separating component manufacturing, transport and electricity. |
| [A Systematic Review of Green and Sustainable AI: Taxonomy, Metrics, Challenges, and Open Research Directions](https://doi.org/10.3390/su18084115) | 2026 | Systematic review | Taxonomy of practices and metrics. Serves as a reading grid for classifying an indicator. |
| [AI carbon footprint: The non-negligible hidden emission source](https://pmc.ncbi.nlm.nih.gov/articles/PMC12657291/) | 2025 | Article (Eco-Environment & Health) | Lists the overlooked emission sources: cooling, GPU manufacturing, supply chain. |
| [L'IA générative, du changement climatique](https://carbone4.com/fr/articles/ia-generative-du-changement-climatique) | 2026 | Analysis (Carbone 4) | Aggregates the figures available on the French side and documents what model publishers do not publish. |
| [AI Index Report, energy and environment chapter](https://hai.stanford.edu/ai-index/2026-ai-index-report) | 2026 | Annual report | Stanford HAI publishes the only quantified tracking that is comparable from one year to the next: training emissions by model, data center power capacity, inference water. |
| [Green AI](https://arxiv.org/abs/1907.10597) | 2019 | Preprint | Opposes the race for performance at any cost and proposes efficiency as a criterion for evaluating research work. |

### A.5 Reporting, education, perception

| Reference | Year | Type | Contribution |
|---|---|---|---|
| [EcoDashAI: A Visual Analytics Dashboard for Multi-Criteria Evaluation of Language Models Frugality](https://hal.science/hal-05629071v1) | 2026 | Conference paper | How to **display** a multi-criteria result without reducing it to a single figure. |
| [Estimer l'empreinte carbone via LLM : vers une architecture frugale et adaptative](https://hal.science/hal-05694015v1) | 2026 | Conference paper | Using an LLM in the calculator itself, at a controlled cost. |
| [The Invisible Cost of AI-Empowered Education](https://hal.science/hal-05630227v1) | 2025 | Conference paper | How users perceive the footprint. |
| [Cross-Cultural Differences in Perceptions of the Environmental Impact of Generative AI](https://hal.science/hal-05630387v1) | 2026 | Conference paper | Cultural variations in this perception. |
| [TD programmation — empreinte environnementale du numérique](https://hal.science/hal-05017574v1) | 2025 | Course material | Ready-to-use exercises. |
| [Les ressources pour enseigner le numérique responsable en IUT](https://hal.science/hal-05632185v1) | 2026 | Chapter | Overview of teaching resources. |
| [L'IA générative est-elle soutenable ? Le vrai coût écologique d'un prompt](https://theconversation.com/lia-generative-est-elle-soutenable-le-vrai-cout-ecologique-dun-prompt-269432) | 2025 | Article | Analysis for the general public of the environmental costs of prompts. |
| [Enquête : derrière l'IA, les travailleurs précaires des pays du Sud](https://theconversation.com/enquete-derriere-lia-les-travailleurs-precaires-des-pays-du-sud-201503) | 2025 | Article | Investigation into the hidden social costs of AI. |

---

## B. Software resources

Code repositories arranged by **role in the calculator**, GitHub and GitLab
combined.

### B.1 Estimate the impact of an AI model

| Resource | Platform | Contribution |
|---|---|---|
| [mlco2/codecarbon](https://github.com/mlco2/codecarbon) | GitHub | Emissions of a Python computation, training and inference alike: measured kWh (RAPL/NVML) × regional carbon intensity. Decorator, CSV output, dashboard. |
| [mlco2/ecologits](https://github.com/mlco2/ecologits) | GitHub | **Impact of an LLM API call** without access to the machine: energy, GWP and ADPe estimated from tokens and model size. Use it when you do not have access to the hardware. |
| [saintslab/carbontracker](https://github.com/saintslab/carbontracker) | GitHub | Measures **and predicts** the energy and carbon of a training run, by extrapolating from the first epochs. |
| [ml-energy/zeus](https://github.com/ml-energy/zeus) | GitHub | Measures **and optimizes** the energy of AI applications (energy/time trade-off via GPU DVFS). |
| [Breakend/experiment-impact-tracker](https://github.com/Breakend/experiment-impact-tracker) | GitHub | Tracking of ML experiments, with generation of an impact paragraph for publication. |
| [mlco2/impact](https://github.com/mlco2/impact) | GitHub | ML CO2 Impact: the original web calculator (Lacoste et al.), simple and educational formula. |
| [Helmholtz-AI-Energy/perun](https://github.com/Helmholtz-AI-Energy/perun) | GitHub | Energy of Python applications, geared towards HPC / multi-node MPI. |
| [HewlettPackard/sustain-cluster](https://github.com/HewlettPackard/sustain-cluster) | GitHub | Gymnasium environment for benchmarking sustainable scheduling of AI clusters. |
| [huggingface/AIEnergyScore](https://github.com/huggingface/AIEnergyScore) | GitHub | **Comparable rating** of model energy efficiency: standardized benchmark methodology. |
| [genai-impact/ecologits-calculator](https://huggingface.co/spaces/genai-impact/ecologits-calculator) | Hugging Face Space | Interactive calculator for estimating the carbon footprint of LLM queries (alternative implementation of EcoLogits). |
| [SNCFdevelopers/ImpactIA](https://github.com/SNCFdevelopers/ImpactIA) | GitHub | **Impact'IA**: footprint calculator for 30 LLMs (Google, Anthropic, OpenAI, Mistral) per token: GHG, water, electricity, over the life cycle. Detailed methodology document. Joint work by SNCF, Resilio and Wavestone. |
| [robintra/perf-sentinel](https://github.com/robintra/perf-sentinel) | GitHub | Detection of **I/O anti-patterns** (N+1, redundant and slow queries) in OpenTelemetry traces, with **carbon scoring per request** (SCI-aligned). CI/CD quality gate, HTML dashboard, Prometheus metrics. Polyglot, lightweight (<20 MB), self-hosted. |
| [Ren-Research/Making-AI-Less-Thirsty](https://github.com/Ren-Research/Making-AI-Less-Thirsty) | GitHub | **Water footprint of AI**: cooling and water from the electricity mix. The main source on this dimension. |
| [ecs-lab/llm-inference-energy-benchmark](https://gitlab.com/ecs-lab/llm-inference-energy-benchmark) | GitLab | **Measurement dataset**: power, traces and throughput of 13 LLMs (1.3B→9B) on H100 / TensorRT-LLM. Enough to **calibrate and validate** an analytical model (*SweetSpot* paper, ICPE 2026). |
| [inria/magnet/declearn/energy](https://gitlab.inria.fr/magnet/declearn/energy) | GitLab INRIA | Consumption of a federated learning framework. |

### B.2 Measure electricity consumption

| Resource | Platform | Contribution |
|---|---|---|
| [hubblo-org/scaphandre](https://github.com/hubblo-org/scaphandre) | GitHub | Energy metrology agent (RAPL, cgroups, VM), Prometheus exporter. What most infrastructure teams deploy. |
| [sustainable-computing-io/kepler](https://github.com/sustainable-computing-io/kepler) | GitHub | Energy per **Kubernetes** pod/container/node (eBPF + models), Prometheus exporter. |
| [green-coding-solutions/green-metrics-tool](https://github.com/green-coding-solutions/green-metrics-tool) | GitHub | Complete measurement bench: energy and emissions of a piece of software, timelines, git integration, version comparison. |
| [powerapi-ng/powerapi](https://github.com/powerapi-ng/powerapi) | GitHub | Framework for building *software-defined power meters*. See [smartwatts-formula](https://github.com/powerapi-ng/smartwatts-formula) (self-adaptive model) and [pyJoules](https://github.com/powerapi-ng/pyJoules) (energy of a code block). |
| [joular/powerjoular](https://github.com/joular/powerjoular) | GitHub | Consumption **per process**, cross-platform (RAPL + Nvidia). [joularjx](https://github.com/joular/joularjx) goes down to Java source code level. |
| [tdurieux/EnergiBridge](https://github.com/tdurieux/EnergiBridge) | GitHub | Cross-platform measurement (Linux/macOS/Windows, Intel/AMD/Apple Silicon), where RAPL is not enough. |
| [kajalv/nvml-power](https://github.com/kajalv/nvml-power) | GitHub | GPU power through NVML polling. The minimal GPU building block. |
| [irit/sepia-pub/expetator](https://gitlab.irit.fr/sepia-pub/expetator) | GitLab IRIT | HPC benchmark campaigns with DVFS levers and low-level monitoring (hardware counters, RAPL) on Grid'5000. |
| [sosy-lab/cpu-energy-meter](https://gitlab.com/sosy-lab/software/cpu-energy-meter) | GitLab | Intel CPU energy via RAPL. Small, auditable. |
| [inria/majay/energy-consumption-of-gpu-benchmarks](https://gitlab.inria.fr/majay/energy-consumption-of-gpu-benchmarks) | GitLab INRIA | Compares GPU consumption measurement tools and decides between them. |
| [inria/mbelgaid/python-energy](https://gitlab.inria.fr/mbelgaid/python-energy) | GitLab INRIA | Energy induced by Python optimization tools (transpilers, JIT). |
| [inria/delamare/tutoriel-mesure-energie-wid2](https://gitlab.inria.fr/delamare/tutoriel-mesure-energie-wid2) | GitLab INRIA | Energy measurement **tutorial**. Educational starting point. |

### B.3 Estimate manufacturing impacts (hardware LCA)

| Resource | Platform | Contribution |
|---|---|---|
| [in2p3/impacts-hpc](https://gitlab.in2p3.fr/impacts-hpc/impacts-hpc) | GitLab IN2P3 | Python library that estimates the impact of a data center *job* in GWP, ADPe and primary energy, and makes each result **explainable, sourced and accompanied by its uncertainty**. The model to copy. [Documentation](https://impacthpc-cc8227.pages.in2p3.fr/index.html) · [ontology](https://gitlab.in2p3.fr/impacts-hpc/ontology-impactshpc) |
| [Boavizta/environmental-footprint-data](https://github.com/Boavizta/environmental-footprint-data) | GitHub | Open database of the environmental impacts of equipment, drawn from manufacturer data sheets. |
| [Boavizta/boaviztapi](https://github.com/Boavizta/boaviztapi) | GitHub | **API for manufacturing impacts** (server, CPU, GPU, RAM, SSD): GWP, ADPe, PE. Covers the *embodied* part that CodeCarbon ignores. |
| [cloud-carbon-footprint/cloud-carbon-coefficients](https://github.com/cloud-carbon-footprint/cloud-carbon-coefficients) | GitHub | Notebooks that derive the energy/carbon coefficients of the cloud. They set out **the method**, not only the result. |
| [in2p3/ecoinfo/ecodiag](https://gitlab.in2p3.fr/ecoinfo/ecodiag) | GitLab IN2P3 | Carbon assessment of an IT estate using a hardware LCA approach. Dated, but the model is easy to read. |

### B.4 Convert to carbon: electricity intensity and cloud

| Resource | Platform | Contribution |
|---|---|---|
| [electricitymaps/electricitymaps-contrib](https://github.com/electricitymaps/electricitymaps-contrib) | GitHub | Open source parsers for the **carbon intensity of the grid** worldwide. Provides hourly, localized gCO₂e/kWh. |
| [cloud-carbon-footprint/cloud-carbon-footprint](https://github.com/cloud-carbon-footprint/cloud-carbon-footprint) | GitHub | kWh + tCO₂e from AWS/GCP/Azure bills. [Backstage plugin](https://github.com/cloud-carbon-footprint/ccf-backstage-plugin) available. |
| [Green-Software-Foundation/carbon-aware-sdk](https://github.com/Green-Software-Foundation/carbon-aware-sdk) | GitHub | SDK for shifting or placing a computation according to carbon intensity. |
| [Green-Software-Foundation/real-time-cloud](https://github.com/Green-Software-Foundation/real-time-cloud) | GitHub | Real-time energy/carbon data standards for cloud providers. |
| [GoogleCloudPlatform/region-picker](https://github.com/GoogleCloudPlatform/region-picker) | GitHub | Choice of a cloud region, balancing carbon, price and latency. |
| [Cambridge-Sustainable-Computing-Lab/GreenAlgorithms4HPC](https://github.com/Cambridge-Sustainable-Computing-Lab/GreenAlgorithms4HPC) | GitHub | Energy + carbon report for your own Slurm jobs. HPC counterpart of Green Algorithms. |
| [fledee/ecodynelec](https://gitlab.com/fledee/ecodynelec) | GitLab | Impacts of European electricity by **tracking flows between countries**, and therefore based on the mix actually consumed. |
| [elioth/dynco2](https://gitlab.com/elioth/dynco2) | GitLab | Instantaneous radiative forcing of a series of emissions (DynCO2 model), to go beyond gCO₂e. |
| [meltano/tap-carbon-intensity](https://gitlab.com/meltano/tap-carbon-intensity) | GitLab | Connector to the Carbon Intensity API (UK). |
| [inria/mlanvin/compute_carbon_footprint_g5k](https://gitlab.inria.fr/mlanvin/compute_carbon_footprint_g5k) | GitLab INRIA | Carbon of a Grid'5000 job. The model remains simple (power ∝ CPU usage, capped at TDP) and **documents its scope and exclusions**. |

### B.5 Standardize the calculation

| Resource | Platform | Contribution |
|---|---|---|
| [Green-Software-Foundation/sci](https://github.com/Green-Software-Foundation/sci) | GitHub | **Software Carbon Intensity**: normative specification, `SCI = (E × I + M) / R`. Reference framework for structuring a calculator. |
| [Green-Software-Foundation/if](https://github.com/Green-Software-Foundation/if) | GitHub | Impact Framework: declarative pipeline (YAML) made up of plugins. The architecture to draw on for the tool to be built. |
| [Comparia](https://www.comparia.beta.gouv.fr/) | Government platform | Tool for comparing the environmental impacts of digital services (in development). |

### B.6 Integrate into CI/CD and scheduling

| Resource | Platform | Contribution |
|---|---|---|
| [gwittebolle/claude-carbon](https://github.com/gwittebolle/claude-carbon) | GitHub | Carbon footprint of **coding agent sessions**, the use case next to ours. |
| [green-coding-solutions/eco-ci-energy-estimation](https://github.com/green-coding-solutions/eco-ci-energy-estimation) | GitHub | Energy estimation in GitHub Actions, GitLab CI and Jenkins. |
| [GreenScheduler/cats](https://github.com/GreenScheduler/cats) | GitHub | Climate-Aware Task Scheduler: shifts a job to a low-carbon time slot. |
| [Institut-du-Numerique-Responsable/green-claude](https://github.com/Institut-du-Numerique-Responsable/green-claude) | GitHub | Eco-design skill (RGESN, GR491, Green Software) for Claude Code. |
| [deepshotinc/gitgreen](https://gitlab.com/deepshotinc/gitgreen) | GitLab | *Carbon-aware* CI/CD for GitLab on GCP. [Self-hosted version](https://gitlab.com/deepshotinc/gitgreen-server). |
| [youneslaaroussi/duoops](https://gitlab.com/youneslaaroussi/duoops) | GitLab | CLI and transparency portal for GitLab pipelines, including emissions. |
| [dimasna96/greenstatus](https://gitlab.com/dimasna96/greenstatus) | GitLab | CI/CD component: API tests + CO₂ calculation, report published on GitLab Pages. |
| [demeringo/scaphandre-runner](https://gitlab.com/demeringo/scaphandre-runner) | GitLab | Running Scaphandre in GitLab CI. |
| [sustainable-computing-systems/carbond](https://gitlab.com/sustainable-computing-systems/carbond) | GitLab | System daemon for *carbon awareness*. |

### B.7 Measure on the digital service side

| Resource | Platform | Contribution |
|---|---|---|
| [marmelab/greenframe-cli](https://github.com/marmelab/greenframe-cli) | GitHub | Carbon footprint of a **user scenario** on a web application. Real containerized measurement, with no intermediate model. |
| [green-code-initiative/creedengo-rules-specifications](https://github.com/green-code-initiative/creedengo-rules-specifications) | GitHub | Software eco-design rules for SonarQube (formerly ecoCode). |
| [cnumr/EcoIndex](https://github.com/cnumr/EcoIndex) | GitHub | EcoIndex: environmental score of a web page. See [EcoIndex_python](https://github.com/cnumr/EcoIndex_python). |
| [green-code-initiative/EcoSonar](https://github.com/green-code-initiative/EcoSonar) | GitHub | Eco-design audit integrated into CI. |
| [wholegrain/carbon-api-2-0](https://gitlab.com/wholegrain/carbon-api-2-0) | GitLab | Website Carbon API. Deprecated, but its calculation model is easy to read. |
| [wholegrain/website-carbon-badges](https://gitlab.com/wholegrain/website-carbon-badges) | GitLab | Emission badges for a web page. |
| [gibbonjoyeux/bare-tracker-extension](https://gitlab.com/gibbonjoyeux/bare-tracker-extension) | GitLab | Browser extension showing the impact of browsing. |

### B.8 Digital commons, guides and curated lists

| Resource | Platform | Contribution |
|---|---|---|
| [aac-ademe/consortium-ia-durable](https://gitlab.com/aac-ademe/consortium-ia-durable) | GitLab | ADEME digital commons that coordinates CodeCarbon and EcoLogits, publishes a [sustainable AI guide](https://challengedata.ens.fr/ia_durable/guide) and runs a training space (`toy_projects_fr` branch). The entry point on the French side. |
| [AI Environmental Footprint Calculator](https://doi.org/10.2196/90770) | JMIR AI | Open-access calculator covering energy, PUE, water and manufacturing, with the method published alongside (part A.1). |
| [samuelrince/awesome-green-ai](https://github.com/samuelrince/awesome-green-ai) | GitHub | Curated list of Green AI tools and resources, for further monitoring of the field. |
| [schaDev/GreenCoding-measuring-tools](https://github.com/schaDev/GreenCoding-measuring-tools) | GitHub | Comparative overview of tools for measuring the energy/CO₂ of software. |
| [in2p3/ecoinfo/bonnes-pratiques](https://gitlab.in2p3.fr/ecoinfo/bonnes-pratiques) | GitLab IN2P3 | EcoInfo (CNRS) guide to good IT practices in higher education and research (ESR). |
| [aac-ademe](https://gitlab.com/aac-ademe) | GitLab | Complete group of the ADEME calls for digital commons, including `datacenter-footprint`. |

### B.9 EcoInfo resources (CNRS)

Resources from the [EcoInfo](https://ecoinfo.cnrs.fr/) website, the French network for eco-responsible computing.

| Resource | Type | Date | Categories | Contribution |
|---|---|---|---|---|
| [Impact environnemental de l'IA](https://ecoinfo.cnrs.fr/2019/10/01/impact-environnemental-de-lia/) | Article | 2019 | AI | Full analysis of the environmental impacts of AI. |
| [Consommation énergétique de l'utilisation de l'IA](https://ecoinfo.cnrs.fr/2021/06/12/consommation-energetique-de-lutilisation-de-lia/) | Article | 2021 | AI, Energy, Taking action | Focus on energy consumption in the inference and use phase. |
| [Les impacts sociaux de l'IA](https://ecoinfo.cnrs.fr/2022/03/15/impacts-sociaux-de-lia/) | Article | 2022 | AI, Social aspects | Analysis of the social issues linked to AI. |
| [Évaluer les impacts d'un projet d'IA](https://ecoinfo.cnrs.fr/2022/12/14/evaluer-les-impacts-dun-projet-dia/) | Article | 2022 | AI, Good practices | Methodology for assessing the impact of an AI project. |
| [BGES_DC](https://ecoinfo.cnrs.fr/2026/08/28/bges_dc/) | Resource | 2026 | Data centers | Greenhouse gas emissions assessment of data centers. |
| [Le vrai coût énergétique du numérique](https://ecoinfo.cnrs.fr/2022/10/21/le-vrai-cout-energetique-du-numerique/) | Article | 2022 | Data centers, Energy | In-depth analysis of real energy costs. |
| [Guide des bonnes pratiques du Code de Conduite européen sur les Datacentres](https://ecoinfo.cnrs.fr/2020/05/19/guide-des-bonnes-pratiques-du-code-de-conduite-europeen-sur-les-datacentres/) | Guide | 2020 | Data centers | Recommendations for eco-responsible data centers. |
| [Mesurer la consommation électrique d'un serveur](https://ecoinfo.cnrs.fr/2019/09/13/mesurer-la-consommation-electrique-dun-serveur/) | Guide | 2019 | Data centers, Measurements | Methods for measuring electricity consumption. |
| [Plaquette « Je code : les bonnes pratiques en éco-conception](https://ecoinfo.cnrs.fr/2026/03/05/plaquette-je-code-les-bonnes-pratiques-en-eco-conception-de-service-numerique-a-destination-des-developpeurs-de-logiciels/) | Guide | 2026 | Eco-design | Good practices for developers. |
| [Formation : Impact environnemental du numérique](https://ecoinfo.cnrs.fr/2020/06/23/formation-2020-impact-environnemental-du-numerique-comprendre-et-agir/) | Training | 2020 | LCA, Eco-design | Full training course on the environmental impact of digital technology. |
| [ANF 2023 : Impacts environnementaux du numérique — les 8R](https://ecoinfo.cnrs.fr/2023/05/04/anf-2023-impacts-environnementaux-du-numerique-les-8r/) | Workshop | 2023 | Taking action | The 8R method for reducing environmental impact. |
| [MOOC : Impacts environnementaux du numérique](https://ecoinfo.cnrs.fr/2022/01/11/mooc-impacts-environnementaux-du-numerique/) | MOOC | 2022 | Taking action | Online course on environmental impacts. |
| [Datacentre éco-responsable à l'université Lille 1](https://ecoinfo.cnrs.fr/2015/12/23/datacentre-eco-responsable-a-luniversite-de-lilles/) | Case study | 2015 | Data centers | Concrete example of an eco-responsible data center. |
| [Froggy: supercalculateur refroidi à l'eau tiède](https://ecoinfo.cnrs.fr/2014/09/10/froggy-un-supercalculateur-refroidi-avec-de-leau-tiede-universite-de-grenoble/) | Case study | 2014 | Data centers | Innovation in data center cooling. |
| [Panorama des systèmes de refroidissement en Datacentres](https://ecoinfo.cnrs.fr/2009/10/08/panorama-des-principaux-systemes-de-refroidissement-en-datacentres/) | Guide | 2009 | Data centers | Comparison of cooling solutions. |
| [Le Free Cooling](https://ecoinfo.cnrs.fr/2009/10/08/le-free-cooling/) | Guide | 2009 | Data centers | Free cooling technique. |
| [Guide des bonnes pratiques pour améliorer l'efficience énergétique](https://ecoinfo.cnrs.fr/2009/09/15/datacentres-guide-des-bonnes-pratiques-pour-ameliorer-leur-efficience-energetique/) | Guide | 2009 | Data centers, Energy | Recommendations for energy optimization. |
| [« Carbon neutralities » of ICT companies](https://ecoinfo.cnrs.fr/2022/07/05/carbon-neutralities-of-ict-companies/) | Article | 2022 | Data, Energy | Analysis of the carbon neutrality claims of IT companies. |
| [Les « neutralités carbone » des entreprises du numérique](https://ecoinfo.cnrs.fr/2022/03/17/les-neutralites-carbone-des-entreprises-du-numerique/) | Article | 2022 | Data, Energy | French version of the analysis above. |
| [Références ACV PC](https://ecoinfo.cnrs.fr/2010/04/12/references-acv-pc/) | Database | 2010 | LCA | References for the LCAs of PCs. |
| [Calculer l'empreinte carbone d'1 heure de calcul sur un cœur](https://ecoinfo.cnrs.fr/2020/04/24/calculer-lempreinte-carbone-d1-heure-de-calcul-sur-un-coeur/) | Guide | 2020 | Data centers, Energy, Measurements | Practical calculation methodology. |
| [Code de Conduite européen sur les Datacentres](https://ecoinfo.cnrs.fr/2019/05/06/code-de-conduite-europeen-sur-les-datacentres/) | Guide | 2019 | Data centers | European framework for sustainable data centers. |
| [Audit de salles informatiques (datacentre)](https://ecoinfo.cnrs.fr/2019/02/12/audit-de-salles-informatiques-datacentre/) | Guide | 2019 | Data centers | Energy audit methodology. |
| [Eco-conception](https://ecoinfo.cnrs.fr/2019/02/19/eco-conception/) | Guide | 2019 | Eco-design | Fundamental principles of eco-design. |
| [Agir vers la sobriété numérique](https://ecoinfo.cnrs.fr/2021/03/01/agir-vers-la-sobriete-numerique/) | Guide | 2021 | Taking action | Strategies for reducing the digital footprint. |

---
## C. Proposed methodology

Calculation summary drawn from parts A and B.

One calculation per indicator: grams of CO₂e, liters and grams of Sb
cannot be added together.

```
Energy (kWh)   = Compute_energy × PUE

Carbon (gCO₂e) = Energy × Carbon_intensity
                + Manufacturing_GWP × Amortized_share

Water (L)         = Compute_energy × WUE
                + Energy × Electricity_water_intensity
                + Manufacturing_water × Amortized_share

ADPe (gSbe)     = Energy × Electricity_ADPe_factor
                + Manufacturing_ADPe × Amortized_share
```

| Term | Unit | Definition |
|---|---|---|
| Compute_energy | kWh | Energy of the IT equipment: measurement (RAPL/NVML) or analytical model |
| PUE | unitless | Data center overhead: cooling, infrastructure |
| Carbon_intensity | gCO₂e/kWh | Electricity mix, hourly and local if possible |
| WUE | L/kWh | On-site cooling water, relative to IT energy |
| Electricity_water_intensity | L/kWh | Water consumed off site to generate electricity |
| Electricity_ADPe_factor | gSbe/kWh | Abiotic resources used to generate electricity |
| Manufacturing_* | gCO₂e, L or gSbe | Manufacturing impact of GPUs, CPUs, RAM and storage |
| Amortized_share | unitless | Time in use ÷ lifetime, × share of the hardware reserved for the computation |

Seven points to watch, with the sections that document them:

| # | Point to watch | See |
|---|---|---|
| 1 | **State the scope.** Training alone ≠ training + inference + data + network + user device. | A.1, B.4 |
| 2 | **Go beyond carbon.** ADPe and water change the conclusions. | A.1, B.1, B.3 |
| 3 | **Amortize manufacturing.** *Embodied* impact dominates as soon as the period of use is short. | A.1, B.3 |
| 4 | **Give the uncertainty and the sources**, not a single figure. | B.3, A.5 |
| 5 | **Local and hourly carbon intensity**, not a global average. | B.4 |
| 6 | **Separate measurement from estimation.** Measure when you have the machine, model when you only have an API. | A.2, B.1, B.2 |
| 7 | **Align with an existing spec.** The framework is already written. | B.5 |

---

## D. Where to look for other sources

Parts A and B list documents and code. This part gives the
places they come from, so that you can keep monitoring the field without starting again from a
search engine.

### D.1 Reference reports, updated every year

| Source | What you will find | Access |
|---|---|---|
| **Stanford HAI, AI Index Report** | An entire chapter on energy and the environment: power capacity of AI data centers, training emissions by model, inference water, efficiency gap between models. The only quantified and comparable annual tracking. | [AI Index 2026](https://hai.stanford.edu/ai-index/2026-ai-index-report) · [energy and environment section](https://hai.stanford.edu/topics/energy-environment) |
| **International Energy Agency** | Projections of data center and AI electricity consumption worldwide. The source to cite for macro-level orders of magnitude. | [Energy and AI](https://www.iea.org/reports/energy-and-ai) |
| **Arcep and ADEME** | Assessment of the environmental footprint of digital technology in France, with public methodology and data. The French regulatory reference. | [Arcep dossier](https://www.arcep.fr/la-regulation/grands-dossiers-thematiques-transverses/lempreinte-environnementale-du-numerique.html) |
| **Hugging Face, AI Energy Score** | Energy efficiency ranking of models, published measurement protocol. Used for comparing before choosing a model. | [Leaderboard](https://huggingface.co/spaces/AIEnergyScore/Leaderboard) |

### D.2 Laboratories that publish regularly

| Laboratory | What you will find | Access |
|---|---|---|
| **MIT Lincoln Laboratory Supercomputing Center** | Measuring and reducing the energy of LLMs on a supercomputer: GPU power capping, early stopping of training, data center instrumentation. See *From Words to Watts*, which quantifies inference energy. | [LLSC](https://www.ll.mit.edu/r-d/cyber-security-and-information-sciences/lincoln-laboratory-supercomputing-center) · [From Words to Watts](https://arxiv.org/abs/2310.03003) · [MIT Sustainability](https://sustainability.mit.edu/) |
| **University of Copenhagen, Department of Computer Science** | The team of Raghavendra Selvan, which produced `carbontracker` (part B.1) and works on *climate-aware AI*. Publications and measurement datasets available. | [Selvan's page](https://raghavian.github.io/) · [DIKU news](https://di.ku.dk/english/news/2023/what-can-we-do-about-the-increasing-carbon-footprint-of-ai/) · [KU research portal](https://researchprofiles.ku.dk/en/publications/carbontracker-tracking-and-predicting-the-carbon-footprint-of-tra/) |
| **Sorbonne Université, LIP6** | Energy-efficient scheduling, software and mobile energy profiling, consumption of network services. More than 150 HAL deposits on the subject. | [LIP6](https://www.lip6.fr/) · [Sorbonne HAL portal](https://hal.sorbonne-universite.fr/) |
| **EPFL and University of Lausanne** | Footprint of digital technology at the scale of a country and a campus, digital sobriety. The 2025 Swiss study brings together EPFL, UNIL and IMD. | [EPFL research and sustainability](https://www.epfl.ch/about/sustainability/research-innovation/) · [Digital sobriety](https://actu.epfl.ch/news/la-sobriete-numerique-passe-au-rang-des-priorite-2/) · [IGD, UNIL](https://www.unil.ch/igd/home.html) |
| **Ren Research Group** | The water footprint of AI, the angle least covered elsewhere. Code and data for *Making AI Less Thirsty*. | [Repositories](https://github.com/Ren-Research) · [Article](https://arxiv.org/abs/2304.03271) |
| **Inria, IRISA, LIG** | Energy-efficient computing, carbon-aware scheduling, metrology on Grid'5000. More than 500 HAL deposits for IRISA, 200 for LIG. | [Inria HAL portal](https://inria.hal.science/) |
| **CIS CNRS** | The CNRS center for computing and society (Centre Informatique et Société). Works on the societal issues of digital technology. | [GDR CIS presentation](https://cis.cnrs.fr/presentation-gdr/) |
| **Sorbonne Université** | Work on AI and sustainability, including environmental impact. | [AI and society dossier](https://www.sorbonne-universite.fr/dossiers/intelligence-artificielle/lia-dans-leducation-entre-opportunites-et-defis) |

### D.3 Networks and portals to query directly

| Source | What you will find | Access |
|---|---|---|
| **EcoInfo, CNRS service group** | The French network for responsible computing in research: guides, calculators, feedback from the field. | [ecoinfo.cnrs.fr](https://ecoinfo.cnrs.fr/) |
| **Labos 1point5** | Carbon footprint of research laboratories, including the calculation related to computing resources. Open tools and data. | [labos1point5.org](https://labos1point5.org/) |
| **HAL** | The engine behind part A. Querying by laboratory collection gives cleaner results than a free search. | [HAL search](https://hal.science/search/index/?q=%22empreinte+carbone%22+IA) |
| **arXiv** | The English-language literature, often published there before any review. Categories `cs.LG`, `cs.CY` and `cs.DC`. | [arXiv cs.CY](https://arxiv.org/list/cs.CY/recent) |

### D.4 Data center operator reports

These reports follow the GHG Protocol and are audited, which makes them the
most solid primary source on infrastructure. Two limits to keep in
mind: the figures aggregate AI and the rest of the business, and the
Scope 3 boundary varies from one operator to another.

| Operator | What you will find | Access |
|---|---|---|
| **Google** | Scope 1 to 3 emissions, share of data centers, electricity and water consumption, effect of AI on the trajectory. | [Reports](https://sustainability.google/reports/) |
| **Microsoft** | Annual emissions, data center construction, renewable electricity purchases, carbon capture projects. A data sheet accompanies the report. | [Annual report](https://www.microsoft.com/en-us/corporate-responsibility/sustainability/report) |
| **Amazon** | Group emissions, purchased electricity, share of AWS data centers. | [Reporting](https://sustainability.aboutamazon.com/reporting) |
| **Meta** | Strong growth in Scope 3, driven by server manufacturing and data center construction. | [Sustainability](https://sustainability.atmeta.com/) |
| **Apple** | Detailed reports, useful for the hardware accounting method. | [Environment](https://www.apple.com/environment/) |
| **NVIDIA** | Scope 3 exceeds 99% of the total: purchases of goods and services, upstream transport, use of products. The most useful data for amortizing the manufacturing of a GPU. | [Sustainability](https://www.nvidia.com/en-us/sustainability/) · [Report archive](https://www.nvidia.com/en-gb/foundation/archives/) |
| **Mistral AI** | The only model publisher to release a full product LCA, detailed in part A.1. | [Publication](https://mistral.ai/fr/news/our-contribution-to-a-global-environmental-standard-for-ai/) |
| **Greenpeace, critical analysis** | What NVIDIA's reporting leaves out, in particular GPU use emissions not covered by targets and the concentration of upstream emissions in East Asia. To be read alongside the official report. | [Analysis](https://www.greenpeace.org/usa/behind-nvidias-record-profits-a-growing-climate-disaster/) |

### D.5 Databases and emission factors

| Source | What you will find | Access |
|---|---|---|
| **ecoinvent** | The reference database for LCA, with processes related to electronic equipment, data centers and electricity by region. Paid license. | [ecoinvent.org](https://ecoinvent.org) |
| **Base Empreinte, ADEME** | Public emission factors and LCA datasets, on the French side. | [base-empreinte.ademe.fr](https://base-empreinte.ademe.fr/) |
| **Boavizta** | Manufacturing impacts of equipment, open access and queryable by API (part B.3). | [Data](https://github.com/Boavizta/environmental-footprint-data) |
| **Electricity Maps** | Carbon intensity of the grid, hourly and by zone (part B.4). | [Repository](https://github.com/electricitymaps/electricitymaps-contrib) |

### D.6 Events, training and specialized media

| Source | What you will find | Access |
|---|---|---|
| **IA4Dev 2025** | French-language conference on sustainable AI, with feedback from experience and practical workshops. | [ia4dev-2025.sciencesconf.org](https://ia4dev-2025.sciencesconf.org/resource/page/id/1) |
| **Fun-MOOC MOOC: IA et Société** | Open online course on the societal and environmental issues of AI, accessible to all. | [fun-mooc.fr/IA-et-société](https://www.fun-mooc.fr/fr/cours/intelligence-artificielle-et-societe/) |
| **INR MOOC: responsible AI** | Online course on responsible AI, addressing environmental and ethical aspects. | [academie-nr.org](https://www.academie-nr.org/mooc-ia) |
| **Canal U: ENVOL training** | Video training on AI as a development aid, including modules on environmental impact. | [canal-u.tv/ENVOl](https://www.canal-u.tv/chaines/devlog/formation-envol-l-intelligence-artificielle-en-aide-au-developpement) |
| **RAG'AR'ENN** | Breton network for responsible AI, local resources and events. | [ragarenn.eskemm-numerique.fr](https://ragarenn.eskemm-numerique.fr/index.html) |
| **Emmy, CNRS video platform** | Talks and training on AI and the environment. Restricted access: CNRS authentication (Janus). | [emmy.cnrs.fr](https://emmy.cnrs.fr/) |

### D.7 Monitoring and foresight analysis

| Source | What you will find | Access |
|---|---|---|
| **CaFeIA** | Collaborative blog on frugal and responsible AI, technical analyses and feedback from the field. | [cafeia.org](https://cafeia.org/) |
| **NMN.gl** | Technical blog on AI and learning, with analyses of energy efficiency. | [nmn.gl/blog/ai-and-learning](https://nmn.gl/blog/ai-and-learning) |
| **Le Grand Continent** | European think tank, geopolitical and technological analyses including AI and its impacts. | [legrandcontinent.eu/IA-MIT](https://legrandcontinent.eu/fr/2025/06/19/chatgpt-cerveau-etude-mit/) |
| **The Meta News** | News on AI in Europe, coverage of responsible research initiatives. | [themeta.news/mistral-recherche](https://themeta.news/mistral-gagnant-pour-la-recherche/) |
| **IANA Data** | Reflection on ethics and society, including the cognitive and environmental impact of AI tools. | [iana-data.org/éthique-IA](https://www.iana-data.org/ethique-et-societe/843-lutilisation-exageree-doutils-dia-altere-les-capacites-cognitives-humaines.html) |
| **DataCamp: Mistral Vibe 2.0** | Technical article on generative AI tools and their footprint, concrete use cases. | [datacamp.com/fr/blog/mistral-vibe-2-0](https://www.datacamp.com/fr/blog/mistral-vibe-2-0) |

### D.8 Security and compliance

| Source | What you will find | Access |
|---|---|---|
| **ANSSI: AI programming assistants** | Security recommendations for generative AI tools, good practices and risks. | [cyber.gouv.fr/assistants-IA](https://cyber.gouv.fr/actualites/lanssi-et-le-bsi-publient-leurs-recommandations-de-securite-concernant-les-assistants-de-programmation-bases-sur-lia/) |
| **ANSSI: Generative AI systems** | Security framework for AI systems, including the assessment of environmental risks. | [cyber.gouv.fr/recommandations-IA](https://cyber.gouv.fr/publications/recommandations-de-securite-pour-un-systeme-dia-generative) |
| **CNIL: AI and GDPR** | Recommendations for responsible innovation, including the environmental dimension. | [cnil.fr/IA-RGPD](https://www.cnil.fr/fr/ia-et-rgpd-la-cnil-publie-ses-nouvelles-recommandations-pour-accompagner-une-innovation-responsable) |
| **French Ministry for the Economy** | Interactive RAG v4 guide on generative AI, including sustainability aspects. | [entreprises.gouv.fr/guide-RAG](https://www.entreprises.gouv.fr/files/files/Publications/2024/Guides/20241127-bro-guide-ragv4-interactif.pdf) |

### D.9 Community and encyclopedic resources

| Source | What you will find | Access |
|---|---|---|
| **Wikipedia: Vibe Coding** | Encyclopedia page on *vibe coding*, historical context and impact on development practices. | [fr.wikipedia.org/wiki/Vibe_coding](https://fr.wikipedia.org/wiki/Vibe_coding) |
