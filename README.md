# Research Data Orchestra

A multi-agent orchestration system for VS Code Copilot designed for academic research data extraction workflows. Enables complex data pipelines through intelligent agent delegation and parallel execution.

> Built upon the architecture of [Copilot Atlas](https://github.com/bigguy345/Github-Copilot-Atlas), adapted for empirical research data extraction.

> **Note:** Best supported on VS Code Insiders (as of February 2026) for access to the latest agent orchestration features.

## Overview

This repository contains custom agent prompts that work together to handle the complete research data extraction lifecycle: **Planning → Schema Design → Source Setup → Extraction → Processing → Validation → Documentation**. The system uses a conductor-delegate pattern where orchestrators coordinate specialized subagents to build research datasets efficiently.

## Architecture

### Primary Agents (User-Invokable)

**You primarily interact with these TWO agents using `@Strategist` and `@Conductor`:**

- **Conductor** (`Conductor.agent.md`) — THE ORCHESTRATOR
  - **Model:** Claude Opus 4 (copilot) — Maximum reasoning capability
  - Orchestrates the full data extraction pipeline
  - Delegates to all subagents for research, extraction, processing, validation, and documentation
  - Manages the 3-tier document system and pipeline state
  - Handles phase tracking and user approval gates
  - Users invoke with `@Conductor` — subagents are called autonomously

- **Strategist** (`Strategist.agent.md`) — THE PLANNER
  - **Model:** Claude Opus 4 (copilot) — Maximum planning capability
  - Researches data requirements, assesses source feasibility
  - Writes comprehensive extraction plans
  - Automatically hands off to Conductor for execution
  - Supports parallel research across multiple data sources
  - Users invoke with `@Strategist` — subagents are called autonomously

### Specialized Subagents (Called Autonomously)

**You rarely invoke these directly — Conductor and Strategist call them as needed:**

- **Scout-subagent** (`Scout-subagent.agent.md`) — THE SOURCE DISCOVERER
  - **Model:** Gemini 3 Flash — Fast discovery without heavy reasoning
  - Rapid discovery of data sources, APIs, databases, web pages
  - Read-only exploration (no edits/commands)
  - MANDATORY parallel search strategy (3-10 simultaneous searches)
  - Returns structured source catalogs

- **Analyst-subagent** (`Analyst-subagent.agent.md`) — THE DEEP RESEARCHER
  - **Model:** Claude Opus 4 — Deep analysis requires strong reasoning
  - Deep analysis of data source structures, schemas, and documentation
  - Can delegate to Scout for broader discovery
  - Returns structured source profiles with fields, access methods, and quality notes

- **Miner-subagent** (`Miner-subagent.agent.md`) — THE EXTRACTOR
  - **Model:** Claude Opus 4 — Complex extraction code requires superior generation
  - Writes and runs extraction code (Python → Stata → SAS priority)
  - Handles APIs, databases, web scraping, file parsing
  - Tests on small samples before scaling up
  - Includes error handling, retries, and checkpoint saves

- **Refiner-subagent** (`Refiner-subagent.agent.md`) — THE DATA PROCESSOR
  - **Model:** Claude Opus 4 — Complex transformations and merge logic
  - Cleans, transforms, merges, and constructs variables
  - Follows schema definitions from backbone documents
  - Reports merge diagnostics and processing statistics
  - Preserves raw data — never modifies in place

- **Sentinel-subagent** (`Sentinel-subagent.agent.md`) — THE DATA VALIDATOR
  - **Model:** Claude Opus 4 — Detecting subtle biases requires strong reasoning
  - Validates data quality, completeness, consistency
  - Returns structured reports (APPROVED / NEEDS_REVISION / FAILED)
  - Checks for research-specific issues (survivorship bias, look-ahead bias, stale data)
  - Provides summary statistics and quality metrics

- **Scribe-subagent** (`Scribe-subagent.agent.md`) — THE DOCUMENTER
  - **Model:** Gemini 3 Flash — Template-based documentation doesn't need heavy reasoning
  - Maintains data dictionaries, provenance records, methodology notes
  - Updates backbone documents after every phase
  - Creates paper-appendix-quality documentation
  - Ensures full reproducibility

## Three-Tier Document System

The key innovation for context-efficient multi-agent collaboration. Agents only load what they need:

```
docs/
├── _backbone/                        ← TIER 1: Always referenced (small, high-signal)
│   ├── _INDEX.md                     ← Master registry of all docs with relevance tags
│   ├── _SOURCES.md                   ← Data source catalog (name | type | access | status)
│   ├── _SCHEMA.md                    ← Variable definitions, panel structure, merge keys
│   └── _STATUS.md                    ← Pipeline progress tracker
│
├── plans/                            ← TIER 2: Referenced per phase (medium detail)
│   ├── extraction-plan-{name}.md     ← Extraction plan from Strategist
│   ├── phase-{N}-complete.md         ← Phase completion records
│   └── phase-{N}-issues.md           ← Issues/blockers encountered
│
└── details/                          ← TIER 3: Deep dive only (load on demand)
    ├── source-profile-{name}.md      ← Detailed source docs, API fields, rate limits
    ├── validation-report-{name}.md   ← Full data quality reports with statistics
    ├── processing-log-{name}.md      ← Transformation steps, merge diagnostics
    └── data-dictionary-{name}.md     ← Complete variable dictionary for paper appendix
```

### How It Saves Context

| Agent | Reads | Approx. Tokens |
|-------|-------|----------------|
| Scout | `_INDEX.md` + `_SOURCES.md` | ~500 |
| Miner | `_INDEX.md` + `_SCHEMA.md` + relevant `source-profile` | ~1,500 |
| Sentinel | `_INDEX.md` + `_SCHEMA.md` + relevant `validation-report` | ~1,500 |
| Scribe | `_INDEX.md` + all backbone + relevant details | ~2,000 |
| **Monolithic approach** | **Everything** | **~10,000+** |

## Key Features

### Context Conservation
- Subagents load only relevant documents via the index system
- Backbone documents (~500 tokens) replace full codebase scanning
- Results flow through structured documents, not massive context dumps

### Parallel Agent Execution
- Scout: 3-10 parallel searches in first batch
- Analyst: Parallel research across multiple data sources
- Miner: Parallel extraction for independent sources
- Maximum 10 parallel agents per phase

### Research-Quality Validation
- Schema compliance checking
- Completeness and consistency validation
- Research-specific checks: survivorship bias, look-ahead bias, stale data, merge quality
- Structured validation reports with APPROVED / NEEDS_REVISION / FAILED status

### Reproducible Documentation
- Paper-appendix-quality data dictionaries
- Full data provenance tracking
- Processing logs with merge diagnostics
- Version-controlled methodology notes

## Installation

1. **Clone or download this repository:**
   ```bash
   git clone <this-repo-url>
   ```

2. **Copy agent files to VS Code User prompts directory:**
   - **Windows:** `%APPDATA%\Code\User\prompts\` (or `Code - Insiders`)
   - **macOS:** `~/Library/Application Support/Code/User/prompts/` (or `Code - Insiders`)
   - **Linux:** `~/.config/Code/User/prompts/` (or `Code - Insiders`)

   Or place them in your workspace's `.github/agents/` folder for project-specific use.

3. **Copy `AGENTS.md` to your research project workspace root** to provide workspace-level conventions.

4. **Reload VS Code** to recognize the new agents.

## Usage

### Planning a Data Extraction with Strategist

```
@Strategist Plan extraction of daily stock returns and firm fundamentals for S&P 500, 2015-2025
```

Strategist will:
1. Research available data sources (delegating to Scout/Analyst)
2. Write a comprehensive extraction plan with phases
3. Initialize backbone documents (SOURCES, SCHEMA)
4. Offer to hand off to Conductor for execution

### Executing an Extraction Plan with Conductor

```
@Conductor Execute the extraction plan in docs/plans/extraction-plan-sp500.md
```

Or: Accept the hand-off from Strategist by clicking `Start extraction with Conductor`

Conductor will:
1. Initialize the document system (if not already done)
2. Delegate Phase 1 extraction to Miner
3. Delegate validation to Sentinel
4. Delegate documentation to Scribe
5. Present results and wait for approval
6. Continue through all phases

### Direct Source Discovery with Scout

```
@Scout Find all WRDS-related files and database connections in this workspace
```

### Deep Source Analysis with Analyst

```
@Analyst Research the structure of CRSP daily stock returns data
```

## Workflow Example

```
User: @Strategist Plan extraction of ESG scores and daily returns, 2018-2024

Strategist:
  ├─ @Scout → Find existing data files and extraction code
  ├─ @Analyst → Research returns data availability
  ├─ @Analyst → Research ESG data providers
  └─ Writes extraction plan → Offers hand-off to Conductor

User: Yes, start extraction

Conductor:
  │
  ├─ Phase 0: Initialize docs/ system
  │
  ├─ Phase 1: Extract Daily Returns
  │   ├─ @Miner → Write and run CRSP extraction script
  │   ├─ @Sentinel → Validate returns data ✓
  │   └─ @Scribe → Document source profile + update schema
  │
  ├─ Phase 2: Extract ESG Scores
  │   ├─ @Miner → Write and run ESG extraction script
  │   ├─ @Sentinel → Validate ESG data ✓
  │   └─ @Scribe → Document source profile
  │
  ├─ Phase 3: Merge and Construct Variables
  │   ├─ @Refiner → Merge returns + ESG, construct analysis vars
  │   ├─ @Sentinel → Validate merged panel (coverage, merge quality) ✓
  │   └─ @Scribe → Write processing log + update schema
  │
  └─ Phase 4: Final Documentation
      ├─ @Sentinel → Final cross-source validation ✓
      ├─ @Scribe → Write complete data dictionary
      └─ User receives: clean dataset + full documentation
```

## Configuration

### Document Directory
Agents check for docs directory configuration:
1. Look for `AGENTS.md` file in workspace
2. Find docs directory specification
3. Default to `docs/` if not specified

### Tool Requirements
All agents declare required tools in YAML frontmatter. Key differences:
- **Scout**: Read-only tools (search only)
- **Analyst**: Read + fetch (can access external documentation)
- **Miner/Refiner**: Full edit + execute (can write and run code)
- **Sentinel**: Read + execute (can run validation code, write reports)
- **Scribe**: Edit only (writes documentation, no code execution)

### Language Priority
1. **Python** — default for all extraction and processing
2. **Stata** — when `.do` files are more efficient or already exist
3. **SAS** — when legacy systems or SAS-specific macros are required

### Adding Custom Subagents

Ask the Conductor to create new specialized subagents:

```
@Conductor Create a new subagent called ML-Engineer that specializes in
feature engineering and machine learning model training for research.
```

Or create manually following the templates in this repository.

## Requirements

- **VS Code Insiders** (recommended)
- **GitHub Copilot** subscription with multi-agent support
- **VS Code Settings:**
  ```json
  {
    "chat.customAgentInSubagent.enabled": true,
    "github.copilot.chat.responsesApiReasoningEffort": "high"
  }
  ```

## License

MIT License — See the original [Copilot Atlas](https://github.com/bigguy345/Github-Copilot-Atlas) for base architecture credits.
