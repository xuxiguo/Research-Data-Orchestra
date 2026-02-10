# AGENTS.md — Research Data Orchestra

## Overview
This workspace contains a multi-agent orchestration system for academic research data extraction. Agents cooperate through a shared 3-tier document system to extract, process, validate, and document research datasets.

## Document System
All agent communication happens through structured documents in `docs/`:
- **`docs/_backbone/`** — Tier 1: compact backbone files all agents reference (INDEX, SOURCES, SCHEMA, STATUS)
- **`docs/plans/`** — Tier 2: extraction plans and phase completion records
- **`docs/details/`** — Tier 3: detailed source profiles, validation reports, processing logs, data dictionaries

Agents should read `_INDEX.md` first and only load other documents when relevant.

## Docs Directory
docs/

## Language Conventions
- **Primary language:** Python (use `pandas`, `numpy`, `requests`, standard data science stack)
- **Secondary:** Stata (`.do` files) when Stata-specific operations are more efficient
- **Tertiary:** SAS when legacy systems or SAS-specific macros are required
- Prefer Parquet format for data files (typed, compressed, cross-platform)
- Also save `.dta` when downstream Stata processing is expected

## Data Directory Conventions
- `data/raw/` — untouched files as extracted from sources (NEVER modify)
- `data/processed/` — cleaned, transformed, merged datasets
- `data/final/` — analysis-ready datasets
- `scripts/` — extraction and processing scripts

## Coding Style
- Well-commented code with header blocks (purpose, input, output, date)
- Configuration variables at the top of scripts (dates, paths, parameters)
- Functions over monolithic scripts
- Error handling and logging for all data operations
- Checkpoint saves for long-running extractions

## Testing
- Always test extraction on a small sample before full run
- Validation is MANDATORY after every extraction and processing phase
- Cross-check row counts, date ranges, and merge rates against expectations
