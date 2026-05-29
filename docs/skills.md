# ML Agent Skills Index

This fork keeps **23** skills centered on deep learning research, LLM/agent engineering, research retrieval, document/RAG preprocessing, and review workflows.

## DL / ML core

| Skill | Use |
| --- | --- |
| `transformers` | Hugging Face Transformers for Hub models, pipelines, text generation, tokenizers, Trainer fine-tuning, and NLP/vision/audio/multimodal tasks. |
| `pytorch-lightning` | Structured PyTorch training with LightningModules, Trainers, multi-GPU/TPU support, callbacks, and experiment logging. |
| `scikit-learn` | Classical ML baselines, preprocessing, model evaluation, pipelines, hyperparameter tuning, and supervised/unsupervised learning. |
| `shap` | Model interpretability and feature attribution with SHAP plots and prediction explanations. |
| `statsmodels` | Statistical modeling, diagnostics, inference, OLS/GLM/mixed models, ARIMA, and rigorous statistical baselines. |
| `pymc` | Bayesian modeling, hierarchical models, MCMC/NUTS, variational inference, posterior checks, and uncertainty analysis. |

## Agent systems, compute, and deployment

| Skill | Use |
| --- | --- |
| `autoskill` | Detect repeated workflows, match them to existing skills, and draft new skills or composition recipes. |
| `modal` | Serverless CPU/GPU execution for ML training, fine-tuning, inference, batch jobs, queues, and web endpoints. |
| `get-available-resources` | Inspect CPU, GPU, RAM, disk, and environment resources before compute-heavy tasks. |
| `optimize-for-gpu` | GPU acceleration patterns with CuPy, Numba CUDA, RAPIDS, cuDF, cuML, cuGraph, cuVS, and related libraries. |

## RL and graph workflows

| Skill | Use |
| --- | --- |
| `pufferlib` | High-throughput reinforcement learning, vectorized environments, multi-agent systems, and fast parallel training. |
| `stable-baselines3` | Standard RL algorithms such as PPO, SAC, DQN, TD3, DDPG, and A2C with a production-ready API. |
| `networkx` | Agent/tool/workflow/citation graph construction, graph algorithms, centrality, paths, communities, and network analysis. |
| `torch-geometric` | Graph neural networks with PyTorch Geometric for node/link/graph prediction, heterogeneous graphs, sampling, and message passing. |

## Research-agent and paper-agent workflows

| Skill | Use |
| --- | --- |
| `research-lookup` | Current research lookup with routed web/deep-research providers for technical and scientific questions. |
| `paper-lookup` | Search PubMed, PMC, bioRxiv, medRxiv, arXiv, OpenAlex, Crossref, Semantic Scholar, CORE, and Unpaywall. |
| `literature-review` | Systematic literature reviews, database searches, deduplication, screening, synthesis, and citation verification. |
| `peer-review` | Structured manuscript or grant review focused on methodology, statistics, reporting standards, reproducibility, and ethics. |
| `scientific-critical-thinking` | Evaluate claims, evidence quality, experimental design validity, confounds, bias, and threats to validity. |

## Documents, RAG, and diagrams

| Skill | Use |
| --- | --- |
| `markitdown` | Convert PDFs, Office files, images/OCR, HTML, CSV, JSON, XML, ZIP, YouTube URLs, and other formats to Markdown. |
| `liteparse` | Local layout-aware document/PDF parsing with text, bounding boxes, OCR, and structured JSON for RAG ingestion. |
| `markdown-mermaid-writing` | Markdown and Mermaid diagrams for agent architecture docs, workflow graphs, experiment flowcharts, and technical reports. |
| `scientific-schematics` | Publication-quality scientific diagrams and system schematics with iterative quality review. |

## Intentionally removed domains

This fork intentionally removes broad scientific/clinical/domain-specific skill families that are not central to the ML-agent workflow: protein and bio foundation models, single-cell/genomics, healthcare AI, materials/chemistry/physics, drug discovery, clinical/regulatory, wet-lab automation, presentation extras, and time-series forecasting. `hugging-science` is not included because it is a broad scientific-ML catalog spanning many removed domains.