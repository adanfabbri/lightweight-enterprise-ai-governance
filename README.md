# Lightweight Enterprise AI Governance

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21716698.svg)](https://doi.org/10.5281/zenodo.21716698)

Code, synthetic scenarios, governance policies, protocol, and raw results for:

> **A Lightweight Governance Framework for Reliable Enterprise AI Agents:
> An Exploratory Evaluation**

**Author:** Adan Fabbri  
**ORCID:** [0009-0006-4871-6675](https://orcid.org/0009-0006-4871-6675)

## Study overview

This repository compares two configurations of the same language model for
synthetic enterprise IT incident analysis:

- **Basic condition:** incident classification, priority, recommended action,
  and human-approval decision.
- **Governed condition:** the same task plus explicit governance policies,
  risk classification, policy checks, decision rationale, and audit evidence.

The exploratory experiment used:

- 10 synthetic incident scenarios;
- 2 experimental conditions;
- 3 repetitions per scenario;
- 60 API calls;
- OpenAI model snapshot `gpt-5-mini-2025-08-07`.

No real company, customer, employee, ticket, credential, or confidential data
is included.

## Repository structure

```text
.
├── CITATION.cff
├── EXPERIMENT_PROTOCOL.md
├── GUIA_PT-BR.md
├── LICENSE
├── LICENSE-DATA
├── README.md
├── experiment.py
├── policies.txt
├── requirements.txt
├── scenarios.json
├── paper/
│   └── README.md
└── results/
    ├── README.md
    ├── results.csv
    └── summary.csv
```

## Results

- `results/results.csv`: the 60 raw structured API executions.
- `results/summary.csv`: the original automatically calculated aggregate summary.

Preserve the raw files unchanged. Any later human-reviewed interpretation should
be saved as a separate file rather than overwriting the original record.

## Reproduction

Python 3.10 or later is recommended.

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
```

Insert a valid project API key in the local `.env` file, then run:

```bash
python experiment.py validate
python experiment.py plan
python experiment.py run
```

The `.env` file is excluded from Git and must never be committed. Only the safe
`.env.example` template belongs in the repository.

## Limitations

This is an exploratory evaluation using synthetic incidents, one model snapshot,
and exact expected labels. It does not demonstrate production safety and should
not be generalized to all models or enterprise workflows.

## Citation

Please cite the archived experimental release as:

> Fabbri, A. (2026). *Lightweight Enterprise AI Governance Experiment*
> (Version v1.0.0) [Computer software]. Zenodo.
> https://doi.org/10.5281/zenodo.21716698

Version DOI: `10.5281/zenodo.21716698`  
Concept DOI: `10.5281/zenodo.21716697`

## Licenses

- Source code: [MIT License](LICENSE)
- Synthetic data, protocol, documentation, and figures:
  [CC BY 4.0](LICENSE-DATA)
