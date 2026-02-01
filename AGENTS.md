# AGENTS.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project Overview

A web crawler and AI analysis system for jiuyangongshe.com (韭研公社), a Chinese investment research community. The system crawls articles by keywords (stock names/codes/topics), parses content from Nuxt SSR pages, and uses Claude/Gemini for sentiment analysis to support daily stock market review ("涨停复盘").

**Language Note**: This is a Chinese-language project. Code comments, variable names, and output are primarily in Chinese. The target site (jiuyangongshe.com) is in Chinese.

## Setup and Installation

```powershell
# Setup virtual environment
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt

# Optional: Install Playwright for fallback rendering
pip install playwright
python -m playwright install chromium

# Optional: Install Gemini CLI for Gemini-based workflows
npm install -g @google/gemini-cli
```

## Common Development Commands

### Testing

```powershell
# Run all tests
pytest tests/

# Verbose output
pytest tests/ -v

# With coverage
pytest tests/ --cov=scripts

# Run specific test markers
pytest -m integration     # Integration tests only
pytest -m slow           # Slow tests
```

Test configuration is in `pytest.ini`. The test suite includes:
- Unit tests: `tests/unit/`
- Integration tests: `tests/integration/`
- Fixtures: `tests/fixtures/`

### Site Probing

Always probe the site first before making changes to scraping logic:

```powershell
# Probe article page structure
python -m src.jiuyangongshe.probe --url https://www.jiuyangongshe.com/a/jhplqy3zq4 --out probe_report.json

# Probe search functionality
python -m src.jiuyangongshe.probe --url https://www.jiuyangongshe.com/a/jhplqy3zq4 --search-keyword 信维通信 --out probe_report.json
```

### Crawling Operations

```powershell
# Interactive mode (recommended for exploration)
python run_interactive.py

# Single keyword fetch
python -m jygs_crawler fetch "光模块" --hours 48 --limit 20

# Batch fetch
python -m jygs_crawler fetch-batch "光模块" "AI" --hours 24

# CSV-based fetch (limitup stocks)
python -m jygs_crawler fetch-csv path/to/limitup.csv --tier "2板"

# Generate report
python -m jygs_crawler report --stocks "信维通信,立讯精密" --topics "光模块" --hours 48
```

### Analysis Operations

```powershell
# Topic analysis
python scripts/gemini_analyze.py --topic "商业航天" --data-dir output/题材/20260112/商业航天

# Stock analysis
python scripts/gemini_analyze.py --stock "神剑股份" --data-dir output/股票/20260112/神剑股份

# Knowledge base tracking
python scripts/track_sector.py --sector "AI医疗"

# Create new sector (requires keywords)
python scripts/track_sector.py --sector "商业航天" --keywords "航天,卫星"
```

Exit codes for `gemini_analyze.py`: `0`=success, `2`=quota exhausted, `3`=timeout

## Architecture

### Two-Tier Module System

The codebase follows a layered architecture:

```
┌─────────────────────────────────────────────────────┐
│           jygs_crawler/ (High-Level Layer)          │
│  - CLI interface, workflows, cross-day dedup        │
│  - Context packs for AI analysis                    │
└─────────────────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────┐
│             src/ (Low-Level Layer)                  │
│  - Site-specific scrapers (jiuyangongshe)          │
│  - HTTP/Playwright fetching, Nuxt SSR parsing      │
└─────────────────────────────────────────────────────┘
```

**Key modules:**

- `jygs_crawler/core.py`: `fetch_articles()` - main entry for single keyword
- `jygs_crawler/batch.py`: `fetch_articles_batch()` - multi-keyword batch
- `jygs_crawler/workflows/report.py`: `crawl_report()` - cross-day dedup workflow
- `src/jiuyangongshe/parse.py`: Nuxt `__NUXT__` content extraction
- `src/jiuyangongshe/search.py`: Search page scraping (HTTP + Playwright)

### Data Flow

```
Keyword → search.py → fetch.py → parse.py (Nuxt/HTML) → cleaning.py → output (MD/JSON)
```

### Critical Technical Details

**Nuxt SSR Content Extraction**: Articles embed content in `window.__NUXT__` as HTML strings. `parse.py` extracts `content`, `create_time`, `nickname`, `stock_list` without JS rendering in most cases.

**Tiered Time Windows**: For limitup CSVs, lookback scales with tier:
- 首板 (first board): 24h
- 2板: 48h
- 3板: 72h
- 高位板 (4+): 96h

**Cross-Day Deduplication**: `data/seen_index.jsonl` tracks articles across runs using URL hash + content hash.

## Claude Code Integration

This project includes `.claude/` directory with skills, agents, and commands for Claude Code integration.

### Skill and Subagent Structure

```
.claude/
├── skills/                          # Workflow definitions
│   ├── limitup-workflow/            # Claude-based workflow
│   │   ├── SKILL.md
│   │   ├── STOCK_ANALYSIS_TEMPLATE.md
│   │   ├── TOPIC_ANALYSIS_TEMPLATE.md
│   ├── limitup-workflow-gemini/     # Gemini-based workflow
│   │   └── SKILL.md
│   └── shared/
│       └── troubleshooting.md
├── agents/                          # Subagent definitions
│   ├── gemini-analyzer.md           # Gemini analyzer (handles both stock/topic)
│   ├── claude-analyzer.md           # Claude analyzer
│   └── stock-attributor.md          # 个股归因分析师
└── commands/                        # User-facing slash commands
    ├── 复盘.md                       # /复盘 (Claude version)
    ├── 复盘g.md                      # /复盘g (Gemini version)
    └── 增量.md                       # /增量 (incremental)
```

### Workflow Comparison

| Feature | /复盘 (Claude) | /复盘g (Gemini) |
|---------|---------------|-----------------|
| Scale | < 20 stocks | > 50 stocks |
| Analysis Engine | Claude only | Gemini + Claude |
| Cost | High | Low |
| Output Structure | Flat | Tiered by board count |

### Subagent Design Principles

**CRITICAL**: Subagents receive tasks via natural language prompts, NOT structured parameters.

```python
# ❌ WRONG - structured parameters
Task(subagent_type="gemini-analyzer",
     topic="机器人", model="gemini-2.0-flash")

# ✅ CORRECT - natural language prompt
Task(
  subagent_type="gemini-analyzer",
  description="分析机器人题材",
  prompt="""
  请分析题材「机器人」的舆情数据。

  数据目录：output/题材/20260112/机器人/原始数据

  要求：
  - 使用默认模型（gemini-2.0-flash-preview）
  - 超时时间：600秒
  - 返回完整分析报告和摘要
  """
)
```

### Parallel Subagent Execution

All Task calls must be in a single message for parallel execution:

```python
# Launch 3 analyses in parallel (single message)
Task(subagent_type="gemini-analyzer", description="分析PCB", prompt="...")
Task(subagent_type="gemini-analyzer", description="分析光模块", prompt="...")
Task(subagent_type="gemini-analyzer", description="分析神剑股份", prompt="...")
```

## Key Design Patterns

### Crawl vs Analyze: Serial vs Parallel

**CRITICAL constraint for jiuyangongshe.com:**

| Phase | Execution | Reason |
|-------|-----------|--------|
| **Crawl** | Serial (one by one) | Avoid anti-scraping mechanisms |
| **Analyze** | Parallel (Gemini subagent) | Independent, improves efficiency |

```python
# ❌ WRONG: parallel crawling triggers anti-scraping
Bash("python -m jygs_crawler fetch 光模块")  # simultaneously
Bash("python -m jygs_crawler fetch PCB")     # launched

# ✅ CORRECT: serial crawling, wait for completion
Bash("python -m jygs_crawler fetch 光模块")  # wait for completion
Bash("python -m jygs_crawler fetch PCB")     # then execute

# ✅ CORRECT: analysis can be parallel
Task(subagent_type="gemini-analyzer", prompt="分析光模块")  # simultaneously
Task(subagent_type="gemini-analyzer", prompt="分析PCB")     # launched
```

### Gemini Analysis Batching Strategy

When using Gemini subagents, batch requests to avoid API rate limits:

- **Batch size**: 4 subagents in parallel
- **Wait mechanism**: Wait for ALL in current batch to complete before starting next batch
- **Subagent return**: Only return status and paths, not full analysis content
- **Batch interval**: Optional 3-second delay between batches

Example for 77 stocks:
```
Batch 1 (4 stocks) → Wait for all → [Optional: sleep 3s]
Batch 2 (4 stocks) → Wait for all → [Optional: sleep 3s]
...
Batch 20 (1 stock) → Wait for completion
```

## Output Structure

### Topic Analysis

```
output/题材/{YYYYMMDD}/{题材名}/
├── articles.json          # Raw article data
├── articles.md            # Article content
├── gemini_analysis.md     # Gemini analysis
└── gemini_analysis.json   # Structured data (if extracted)
```

### Stock Analysis (CSV mode)

```
output/股票/{YYYYMMDD}/{板}/
├── {股票名}/
│   ├── articles.json
│   ├── articles.md
│   └── gemini_analysis.md
└── ...

output/summary/{YYYYMMDD}/
├── 高位板_summary.md      # Claude cross-analysis
├── 2板_summary.md
└── full_summary.md        # Complete summary
```

### Knowledge Base Structure

```
output/知识库/{板块名}/
├── 板块档案.json          # Tracking days, historical highs, leaders
├── 板块日志.md            # Readable historical records
├── 边际变化.jsonl         # Structured change records
├── 股价数据_{YYYYMMDD}.json
├── 梯队快照/
│   └── {YYYYMMDD}.json
└── 标的归因/
    └── {股票名}.json
```

## Configuration

- `config/config.yaml`: Main config (rate limit, Playwright, time windows)
- `config/keywords.txt`: One keyword per line (overrides YAML)
- `config/favorites.json`: Saved keyword collections for interactive mode
- `data/seen_index.jsonl`: Cross-day deduplication index

## Knowledge Base System (进行中)

The project includes an in-progress knowledge base system for tracking sector trends over time.

**Philosophy**: Information presentation tool, NOT a decision-making tool. The tool presents objective data (tier structure, progression, attribution). Users make judgments about momentum and decisions.

**Core scripts:**
- `scripts/track_sector.py`: Main tracking workflow entry
- `scripts/fetch_sector_data.py`: Fetch sector data from xuangubao
- `scripts/generate_tier_snapshot.py`: Generate tier snapshots
- `scripts/gemini_analyze.py`: Gemini stock analysis

**Workflow progress**: See `docs/知识库建设进展.md` for current state and next steps.

## Development Guidelines

1. **Rate Limiting**: Always respect site rate limits. Default is 1 req/s. Adjust in `config/config.yaml` if needed (0.5-2 req/s recommended).

2. **Site Changes**: When parsing fails, run probe tool first and check `logs/` directory before making changes.

3. **Testing Changes**: Run relevant tests after modifying crawler or parser logic.

4. **Playwright Usage**: Only enable when HTTP parsing fails. Most articles can be parsed without JS rendering.

5. **Commit Messages**: Include co-author line when making commits:
   ```
   Co-Authored-By: Warp <agent@warp.dev>
   ```

## Compliance

- Only crawl minimum necessary data
- Respect rate limits (0.5-2 req/s recommended)
- Do not bypass captcha/login controls
- Site structure may change - always probe first when issues occur
- This tool is for personal information organization and research only; does not constitute investment advice
