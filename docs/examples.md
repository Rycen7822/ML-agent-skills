# ML Agent Workflow Examples

These examples show how the retained skills can be combined for deep learning research and LLM/agent engineering.

## 1. Literature-to-experiment loop for an LLM paper

**Skills:** `research-lookup`, `paper-lookup`, `literature-review`, `scientific-critical-thinking`, `pytorch-lightning`, `transformers`, `peer-review`

1. Use `research-lookup` for a broad current-state scan of the topic.
2. Use `paper-lookup` to collect primary papers and preprints from academic indexes.
3. Use `literature-review` to deduplicate, screen, summarize, and organize findings.
4. Use `scientific-critical-thinking` to extract claims, assumptions, threats to validity, and evaluation gaps.
5. Use `transformers` and `pytorch-lightning` to prototype the model, training loop, and ablations.
6. Use `peer-review` to stress-test methodology, statistics, reproducibility, and reporting before writing or submitting.

## 2. Agent tool-use graph analysis

**Skills:** `networkx`, `torch-geometric`, `scikit-learn`, `shap`, `markdown-mermaid-writing`

1. Represent tool calls, memory accesses, documents, or workflow steps as a graph.
2. Use `networkx` for graph construction, centrality, connected components, paths, and workflow dependency analysis.
3. Use `torch-geometric` when the graph becomes a learning problem such as tool selection, link prediction, policy transfer, or memory graph reasoning.
4. Use `scikit-learn` for non-GNN baselines and `shap` to explain model decisions.
5. Use `markdown-mermaid-writing` to document the final workflow graph and system architecture.

## 3. Resource-aware fine-tuning or inference deployment

**Skills:** `get-available-resources`, `optimize-for-gpu`, `transformers`, `pytorch-lightning`, `modal`

1. Start with `get-available-resources` to inspect CPU, GPU, RAM, disk, CUDA availability, and local constraints.
2. Use `transformers` for model loading, tokenization, generation, and fine-tuning entry points.
3. Use `pytorch-lightning` when the training loop needs reproducible structure, callbacks, logging, checkpointing, or multi-GPU execution.
4. Use `optimize-for-gpu` to decide whether GPU acceleration is appropriate and how to reduce bottlenecks.
5. Use `modal` to move heavy training, batch inference, queues, or web endpoints to serverless GPU/CPU infrastructure.

## 4. RAG document ingestion pipeline

**Skills:** `markitdown`, `liteparse`, `research-lookup`, `paper-lookup`, `markdown-mermaid-writing`

1. Use `paper-lookup` and `research-lookup` to collect papers, technical docs, and source URLs.
2. Use `markitdown` for broad conversion of PDFs, Office files, web pages, images, and structured files into Markdown.
3. Use `liteparse` when layout, OCR, page regions, or bounding boxes matter for RAG chunking and citation grounding.
4. Use `markdown-mermaid-writing` to document the ingestion, chunking, indexing, retrieval, and evaluation pipeline.

## 5. Reinforcement-learning agent baseline suite

**Skills:** `stable-baselines3`, `pufferlib`, `scikit-learn`, `statsmodels`, `pymc`

1. Use `stable-baselines3` for standard PPO/SAC/DQN/TD3/A2C baselines and quick reproducible experiments.
2. Use `pufferlib` when the bottleneck is throughput, vectorized environments, or multi-agent training speed.
3. Use `scikit-learn` for non-RL baselines over trajectory features or offline evaluation tables.
4. Use `statsmodels` for diagnostic statistical analysis and `pymc` when uncertainty-aware modeling is needed.

## 6. Paper-ready figures and review loop

**Skills:** `scientific-schematics`, `markdown-mermaid-writing`, `peer-review`, `scientific-critical-thinking`

1. Use `markdown-mermaid-writing` for editable architecture diagrams, workflow graphs, and method schematics during development.
2. Use `scientific-schematics` for final publication-quality figures or polished system diagrams.
3. Use `scientific-critical-thinking` to identify unsupported claims, weak controls, confounds, and missing baselines.
4. Use `peer-review` to generate a structured pre-submission critique.