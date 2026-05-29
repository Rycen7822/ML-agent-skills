# ML Agent Skills

A pruned fork of [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) focused on **deep learning research, LLM/agent engineering, research retrieval, document/RAG preprocessing, visualization, and review workflows**.

This fork intentionally keeps a small, high-signal subset instead of the full scientific/clinical/wet-lab catalog. It currently contains **23 skills**.

## What changed

The fork keeps the ML/agent/research workflow skills that are most useful for deep learning research and LLM/agent engineering:

- ML/DL core: `transformers`, `pytorch-lightning`, `scikit-learn`, `shap`, `statsmodels`, `pymc`
- Agent systems and compute: `autoskill`, `modal`, `get-available-resources`, `optimize-for-gpu`
- RL and graph workflows: `pufferlib`, `stable-baselines3`, `networkx`, `torch-geometric`
- Research-agent workflows: `research-lookup`, `paper-lookup`, `literature-review`, `peer-review`, `scientific-critical-thinking`
- Documents, RAG, and diagrams: `markitdown`, `liteparse`, `markdown-mermaid-writing`, `scientific-schematics`

The fork removes broad domain-specific scientific stacks that are outside the current ML-agent focus, including protein/bio foundation-model resources, single-cell/genomics, healthcare AI, materials/chemistry/physics, wet-lab/clinical workflows, and time-series forecasting. `hugging-science` is also not kept because it is a broad scientific-ML resource catalog that would reintroduce many of those domains.

## Install individual skills

Install only what you need. Example:

```bash
gh skill install Rycen7822/ML-agent-skills transformers
gh skill install Rycen7822/ML-agent-skills pytorch-lightning
gh skill install Rycen7822/ML-agent-skills research-lookup
```

Install the recommended core set:

```bash
# DL / ML core
gh skill install Rycen7822/ML-agent-skills transformers
gh skill install Rycen7822/ML-agent-skills pytorch-lightning
gh skill install Rycen7822/ML-agent-skills scikit-learn
gh skill install Rycen7822/ML-agent-skills shap
gh skill install Rycen7822/ML-agent-skills statsmodels
gh skill install Rycen7822/ML-agent-skills pymc

# Agent engineering core
gh skill install Rycen7822/ML-agent-skills autoskill
gh skill install Rycen7822/ML-agent-skills modal
gh skill install Rycen7822/ML-agent-skills get-available-resources
gh skill install Rycen7822/ML-agent-skills optimize-for-gpu
gh skill install Rycen7822/ML-agent-skills networkx
gh skill install Rycen7822/ML-agent-skills torch-geometric

# Research-agent / paper-agent core
gh skill install Rycen7822/ML-agent-skills research-lookup
gh skill install Rycen7822/ML-agent-skills paper-lookup
gh skill install Rycen7822/ML-agent-skills literature-review
gh skill install Rycen7822/ML-agent-skills peer-review
gh skill install Rycen7822/ML-agent-skills scientific-critical-thinking
gh skill install Rycen7822/ML-agent-skills markitdown
gh skill install Rycen7822/ML-agent-skills liteparse
gh skill install Rycen7822/ML-agent-skills markdown-mermaid-writing
```

Optional additions for a fuller research-agent system:

```bash
gh skill install Rycen7822/ML-agent-skills scientific-schematics
gh skill install Rycen7822/ML-agent-skills pufferlib
gh skill install Rycen7822/ML-agent-skills stable-baselines3
```

## Skill list

See [docs/skills.md](docs/skills.md) for the concise skill index and [docs/examples.md](docs/examples.md) for example ML-agent workflows.

## Repository layout

```text
skills/<skill-name>/SKILL.md        # Main skill instructions
skills/<skill-name>/references/     # Optional reference docs
skills/<skill-name>/scripts/        # Optional helper scripts
```

Every retained skill has a `SKILL.md` file and keeps its original supporting files.

## Security note

Agent skills can influence tool use and code execution. Review each `SKILL.md` before installing. This fork preserves the upstream scanning workflow, but the previous full-catalog scan report is no longer representative after pruning. Run the scanner locally or trigger the workflow if you need a fresh scan for this reduced subset.

## Credits and license

This repository is derived from `K-Dense-AI/scientific-agent-skills`. Retained skills and original documentation remain under the upstream license terms in [LICENSE.md](LICENSE.md).