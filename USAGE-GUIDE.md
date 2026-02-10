# Research Data Orchestra — Complete Usage Guide

## Understanding User-Invokable vs. Subagents

### What "User-Invokable" Means

**You primarily interact with TWO agents:**
1. **@Strategist** — for planning new data extraction projects
2. **@Conductor** — for executing plans and managing ongoing extractions

**You RARELY (if ever) invoke subagents directly.** Subagents have `user-invokable: false` which means:
- They don't appear in your agent dropdown menu prominently
- They are designed to be called by Conductor/Strategist autonomously
- You CAN technically invoke them with `@Scout` etc., but you shouldn't need to

**The workflow is:**
```
You → @Strategist → (delegates to Scout/Analyst) → writes plan → hands off to Conductor
You → @Conductor → (delegates to Miner/Refiner/Sentinel/Scribe) → completes pipeline
```

---

## Step-by-Step Real Project Usage

### Project: Extract Daily Stock Returns + ESG Scores for S&P 500 (2018-2024)

#### Step 1: Planning Phase (Talk to @Strategist)

**Your prompt:**
```
@Strategist Plan an extraction pipeline for daily stock returns and ESG scores 
for S&P 500 constituents from 2018 to 2024. I have WRDS access for returns data 
and need recommendations for ESG data sources.
```

**What happens:**
1. Strategist invokes Scout to find existing data files/code in your workspace
2. Strategist invokes Analyst (parallel) to research:
   - CRSP daily returns structure
   - ESG data provider options (Refinitiv, MSCI, Sustainalytics)
3. Strategist writes a comprehensive plan to `docs/plans/extraction-plan-sp500-esg.md`
4. Strategist initializes backbone docs: `_SOURCES.md`, `_SCHEMA.md`, `_INDEX.md`
5. Strategist presents the plan and offers a handoff button: **"Start extraction with Conductor"**

**You review the plan and either:**
- Click the handoff button to start extraction
- OR type: `@Conductor Execute the extraction plan in docs/plans/extraction-plan-sp500-esg.md`

---

#### Step 2: Execution Phase (Talk to @Conductor)

**Your prompt (if not using handoff button):**
```
@Conductor Execute the extraction plan
```

**What happens (Phase 1 — Extract Returns):**
1. Conductor invokes Miner:
   - Miner reads `_SCHEMA.md` and `_SOURCES.md`
   - Miner writes Python script using WRDS library
   - Miner tests on 10 firms first, then scales to full S&P 500
   - Miner saves to `data/raw/sp500_returns_daily.parquet`
2. Conductor invokes Sentinel:
   - Sentinel validates row counts, date range, missing values
   - Sentinel checks for survivorship bias, stale prices
   - Sentinel writes `validation-report-returns.md`
   - Status: **APPROVED ✓**
3. Conductor invokes Scribe:
   - Scribe updates `_SOURCES.md` with extraction status
   - Scribe writes `source-profile-crsp.md` with field details
   - Scribe updates `_INDEX.md`

**Conductor pauses and presents:**
```
Phase 1 Complete: Daily Returns Extracted
- Rows: 456,789 (500 firms × ~1,826 trading days)
- Variables: date, PERMNO, RET, PRC, SHROUT
- Date range: 2018-01-02 to 2024-12-31
- Validation: APPROVED ✓

Files created:
- data/raw/sp500_returns_daily.parquet
- docs/details/source-profile-crsp.md
- docs/details/validation-report-returns.md

Ready to proceed to Phase 2?
```

**You respond:** `Yes, continue` or `Proceed`

---

**What happens (Phase 2 — Extract ESG):**
1. Conductor invokes Miner (parallel with Phase 1 if independent)
2. Similar extraction, validation, documentation cycle
3. Conductor pauses again for your approval

**You respond:** `Yes, continue`

---

**What happens (Phase 3 — Merge & Process):**
1. Conductor invokes Refiner:
   - Refiner reads both datasets
   - Refiner merges on PERMNO-date (reports merge diagnostics: 92% match rate)
   - Refiner constructs analysis variables (e.g., ESG-adjusted returns)
   - Refiner saves to `data/processed/sp500_returns_esg_merged.parquet`
2. Conductor invokes Sentinel:
   - Sentinel validates merge quality, checks cross-variable consistency
   - Status: **APPROVED with notes** (notes: 8% of return observations have no ESG match)
3. Conductor invokes Scribe:
   - Scribe writes `processing-log-merge.md` with merge diagnostics
   - Scribe updates `_SCHEMA.md` with new constructed variables

**Conductor pauses** again for your approval.

---

**What happens (Final Phase — Documentation):**
1. Conductor invokes Sentinel for final cross-validation
2. Conductor invokes Scribe to write:
   - `data-dictionary-sp500-esg.md` (paper-appendix quality)
   - Complete variable definitions, sources, construction methods
3. Conductor writes `extraction-complete.md`

**Conductor presents final summary:**
```
Extraction Complete: S&P 500 Returns + ESG (2018-2024)

Final dataset:
- 420,456 observations (92% merge rate)
- 18 variables (6 from CRSP, 5 from ESG, 7 constructed)
- Panel: firm-date (daily frequency)

Files produced:
- data/processed/sp500_returns_esg_merged.parquet
- docs/details/data-dictionary-sp500-esg.md

All documentation in docs/ — ready for analysis!
```

---

## Common Prompts You'll Use

### When Starting a New Project

```
@Strategist Plan extraction for [describe your data need]
```

**Real examples:**
- `@Strategist Plan extraction of quarterly earnings call transcripts for tech firms, 2020-2024`
- `@Strategist Plan extraction of mutual fund holdings from CRSP, monthly, 2015-2023`
- `@Strategist Plan extraction of merger announcement dates and deal characteristics from SDC Platinum`

### When Executing a Plan

```
@Conductor Execute the extraction plan
```

Or more specific:
```
@Conductor Resume extraction from Phase 3
```

### When Investigating Data Issues

If Sentinel reports issues, you can ask Conductor to investigate:
```
@Conductor The validation report shows 15% missing ESG scores. Investigate 
why and recommend a strategy (drop observations vs. impute vs. partial coverage)
```

### When Updating Documentation

```
@Conductor Update the data dictionary to include the new winsorized variables 
I just created in my analysis script
```

### When You Need to Modify the Plan Mid-Execution

```
@Conductor Change Phase 3 to also extract institutional ownership from 13F 
filings while we're merging the datasets
```

---

## Transferring Your Previous Project to This Orchestration System

### Scenario: You Have an Existing Research Project

**Current state:**
- Messy extraction scripts scattered in `/scripts/`
- Data files in various formats (`.csv`, `.dta`, `.xlsx`)
- No systematic documentation
- Variable naming is inconsistent
- Not sure which data was extracted when or from where

### Migration Strategy

#### Option 1: Let Strategist Reverse-Engineer (Recommended)

**Your prompt:**
```
@Strategist Analyze my existing project and create a structured extraction plan 
that documents what I already have. My goal is to:
1. Understand what data I've already extracted
2. Document variable definitions and sources
3. Create a reproducible pipeline for future updates

The project has files in data/ and scripts/ — explore those and propose a 
migration plan.
```

**What happens:**
1. Strategist invokes Scout to catalog all data files and extraction scripts
2. Strategist invokes Analyst to understand the data structure and sources
3. Strategist writes a "migration plan" with:
   - Current state documentation
   - Recommended restructuring (raw → processed → final)
   - Recommended backbone document creation
4. Strategist hands off to Conductor to execute the migration

#### Option 2: Incremental Migration (Low Risk)

**Step 1: Document what you have**
```
@Conductor Initialize the document system for my existing project. Catalog 
what I have in data/ and scripts/ and create initial backbone documents.
```

Conductor will:
- Invoke Scribe to create `docs/` structure
- Invoke Scout to find all data files and scripts
- Invoke Scribe to write `_SOURCES.md`, `_SCHEMA.md` (initially incomplete)
- Invoke Scribe to write data dictionaries based on existing files

**Step 2: Future extractions use the new system**
```
@Strategist I need to add firm-level COVID impact data to my existing project. 
Plan an extraction that integrates with what I already have.
```

**Step 3: Gradually refactor old extractions**

When you need to update old data:
```
@Conductor Re-extract CRSP returns using the new pipeline system with proper 
validation and documentation. Replace the old messy script.
```

#### Option 3: Fresh Start with Data Import

If your existing data is already clean:
```
@Conductor Import my existing clean dataset from data/legacy/final_panel.dta 
and create complete documentation for it. Then set up the pipeline for future 
updates.
```

---

## Tips for Effective Prompts

### Be Specific About:
- **Time horizon:** "2015-2024" not "recent years"
- **Frequency:** "daily", "monthly", "quarterly"
- **Universe:** "S&P 500", "CRSP common stocks", "US mutual funds"
- **Variables:** "returns, market cap, book-to-market" not "firm characteristics"
- **Data sources if known:** "WRDS CRSP" not "some stock database"

### Let Agents Choose When:
- Extraction method (API vs. bulk download)
- Programming language (they default to Python but can use Stata/SAS when better)
- Processing approach (how to handle missing values, outliers)

### Use "Approve and Continue" Workflow:
- Don't try to script the entire pipeline upfront
- Let Conductor pause after each phase
- Review the data and validation reports
- Approve to continue or request revisions

---

## Model Intelligence: Claude Opus 4 Integration

**Updated agent models:**
- **Conductor:** Claude Opus 4 — Orchestrates complex pipelines, makes strategic decisions
- **Strategist:** Claude Opus 4 — Plans extraction strategies, writes comprehensive plans
- **Analyst:** Claude Opus 4 — Deep research on complex data sources
- **Miner:** Claude Opus 4 — Writes sophisticated extraction code
- **Refiner:** Claude Opus 4 — Complex data transformations and merging
- **Sentinel:** Claude Opus 4 — Advanced validation and bias detection
- **Scout:** Gemini 3 Flash — Fast discovery (doesn't need heavy reasoning)
- **Scribe:** Gemini 3 Flash — Documentation (template-based, doesn't need heavy reasoning)

**Why Opus:**
- Best at reasoning through complex orchestration decisions
- Superior code generation for extraction scripts
- Better at analyzing data quality issues
- Stronger at detecting subtle biases in research data

**Cost consideration:** Opus is more expensive but worth it for research data quality. The context savings from the 3-tier document system offset much of the cost.

---

## When Things Go Wrong

### Extraction Fails
```
@Conductor The WRDS extraction failed with authentication error. Debug and retry.
```

### Validation Fails
```
@Conductor Sentinel flagged major survivorship bias. Investigate and propose solutions.
```

### Data Doesn't Match Expectations
```
@Conductor I expected 500 firms but only got 487 matched. Investigate the 13 
missing firms and determine if this is acceptable.
```

### Need to Restart a Phase
```
@Conductor Restart Phase 2 from scratch — the ESG data source changed their API.
```

---

## Advanced: Direct Subagent Invocation (Rare Cases)

While you normally don't need to invoke subagents directly, you CAN if needed:

**Quickly discover sources without full planning:**
```
@Scout Find all files related to Compustat fundamentals in this workspace
```

**Validate an existing dataset:**
```
@Sentinel Validate the dataset at data/my_custom_panel.parquet against 
the schema in docs/_backbone/_SCHEMA.md
```

**Generate documentation for external data:**
```
@Scribe Write a data dictionary for the dataset I manually downloaded 
from Bloomberg Terminal (file: data/bloomberg_custom.xlsx)
```

But 95% of the time, you just talk to **@Strategist** and **@Conductor**.
