---
name: ai-briefing
description: "AI Daily Briefing — fetches up to 16+ sources in parallel, deduplicates overlapping coverage, scores by configurable priorities, routes to 7 sections, and outputs a polished digest. Supports trend detection, source health monitoring, and multiple output formats."
version: 1.0.0
triggers:
  - /ai-briefing
  - /ai-briefing --format condensed
  - /ai-briefing --format executive
  - /ai-briefing --trends
  - /ai-briefing --health
---

# AI Daily Briefing

Fetch, deduplicate, score, and route AI news into a structured daily digest. Covers official announcements, tech media, newsletters, papers, and regional sources — all configurable.

---

## Configuration

All configuration lives in `{VAULT_ROOT}/ai-briefing-config.yaml`. If the file does not exist, use the defaults defined in SOURCES.md.

```yaml
# ai-briefing-config.yaml
output_dir: "{VAULT_ROOT}/feeds/ai-briefing"
cache_days: 3                    # Days of history for dedup & trend detection
min_sources_required: 5          # Minimum successful sources before degraded mode
digest_format: "full"            # full | condensed | executive
language: "en"                   # Output language (en, zh, es, de, fr, ja, ko)

# Source overrides — add/remove/disable sources
sources:
  # Add custom RSS feeds
  custom:
    - name: "My Company Blog"
      url: "https://example.com/feed.xml"
      type: rss
      layer: 3
      category: "newsletters"
      enabled: true

  # Disable specific default sources
  disabled:
    - "quantumbit"    # Disable by source ID
    - "jiqizhixin"

# Priority scoring weights — define what matters to YOU
priority:
  # Keywords that boost score (regex supported)
  boost_keywords:
    - pattern: "MCP|Model Context Protocol"
      weight: 3.0
    - pattern: "Claude|Anthropic"
      weight: 2.5
    - pattern: "agent|agentic"
      weight: 2.0
    - pattern: "RAG|retrieval"
      weight: 1.5

  # Keywords that reduce score
  suppress_keywords:
    - pattern: "crypto|blockchain|web3"
      weight: 0.1

  # Engagement thresholds for bonus scoring
  engagement:
    hn_points_high: 100
    ph_votes_high: 200
    gh_stars_high: 500

# Section routing — customize which sections appear
sections:
  major_releases:
    enabled: true
    emoji: "📢"
    title: "Major Releases"
    min_priority: 3
  products:
    enabled: true
    emoji: "🚀"
    title: "New Products"
  industry:
    enabled: true
    emoji: "📰"
    title: "Industry News"
  opensource:
    enabled: true
    emoji: "🔥"
    title: "Open Source Trending"
  papers:
    enabled: true
    emoji: "📄"
    title: "Papers"
  regional:
    enabled: true
    emoji: "🌏"
    title: "Regional"
  quicklinks:
    enabled: true
    emoji: "📎"
    title: "Quick Links"
    max_items: 10

# Trend detection
trends:
  enabled: true
  lookback_days: 7
  min_mentions: 3          # Minimum mentions across days to flag as trend
```

---

## Source Architecture (5 Layers)

### Layer 1 — Official First-Party Sources (Highest Priority)

Primary announcements from AI labs. These are ground truth.

| ID | Source | URL | Method |
|----|--------|-----|--------|
| anthropic | Anthropic News | `https://www.anthropic.com/news` | HTML parse |
| openai | OpenAI News | `https://openai.com/news/` | HTML parse |
| deepmind | Google DeepMind Blog | `https://deepmind.google/blog/` | HTML parse |
| hf_blog | Hugging Face Blog | `https://huggingface.co/blog` | HTML parse |

### Layer 2 — Tech Media & Community (Core Daily Flow)

| ID | Source | URL | Method | Notes |
|----|--------|-----|--------|-------|
| techcrunch | TechCrunch AI | `https://techcrunch.com/category/artificial-intelligence/` | HTML parse | Authoritative tech media |
| hackernews | Hacker News | `https://news.ycombinator.com/front` | HTML parse | Filter by AI keywords |
| github_trending | GitHub Trending | `https://mshibanami.github.io/GitHubTrendingRSS/daily/python.xml` | RSS | Open source AI trends |
| producthunt | Product Hunt | `https://www.producthunt.com/feed` | RSS | Filter AI products |
| hn_show | HN Show HN | `https://hn.algolia.com/api/v1/search?tags=show_hn&numericFilters=created_at_i>TIMESTAMP` | JSON API | 24h window |

> `TIMESTAMP` = current Unix time - 86400

### Layer 3 — Newsletters & Engineering Blogs

| ID | Source | URL | Method | Notes |
|----|--------|-----|--------|-------|
| rundown | Rundown AI | `https://rss.beehiiv.com/feeds/2R3C6Bt5wj.xml` | RSS | Occasionally unavailable |
| techmeme | Techmeme | `https://techmeme.com/river` | HTML parse | Tech news aggregator |
| simonw | Simon Willison | `https://simonwillison.net/atom/everything/` | Atom/RSS | Deep LLM engineering |

### Layer 4 — Papers & Benchmarks (Enrichment)

| ID | Source | URL | Method | Notes |
|----|--------|-----|--------|-------|
| hf_papers | HuggingFace Papers | `https://huggingface.co/papers` | HTML parse | Community-ranked, top 5-10 |
| arxiv | arXiv cs.AI | `https://rss.arxiv.org/rss/cs.AI` | RSS | Filter by keywords |

### Layer 5 — Regional Sources (Enrichment)

| ID | Source | URL | Method | Notes |
|----|--------|-----|--------|-------|
| jiqizhixin | Jiqizhixin (Machine Intelligence) | `https://www.jiqizhixin.com/` | HTML parse | Chinese AI news |
| quantumbit | QbitAI (Quantum Bit) | `https://www.qbitai.com/` | HTML parse | Chinese AI industry |

### Custom Sources (RSS/Atom)

Users can add any RSS/Atom feed via config. Each custom source needs:
- `name`: Display name
- `url`: Feed URL
- `type`: `rss` | `atom` | `json_api` | `html`
- `layer`: 1-5 (determines priority tier)
- `category`: Routing hint for section assignment
- `keywords_filter`: Optional array of keywords to filter entries

---

## Source Health Monitoring (Optional)

Track reliability of each source over a rolling window. If you want persistent tracking, the skill can maintain a `.health.json` file in your output directory. This is optional — the skill works fine without it.

Health statuses:
- `healthy`: Most fetches succeed over the past week
- `degraded`: Intermittent failures (roughly half succeed)
- `unreliable`: Mostly failing
- `dead`: 7+ consecutive failures — auto-disabled with a note to the user

Run `/ai-briefing --health` to display the current health dashboard.

When health tracking is active, the skill updates status after each run and uses it to warn you about sources that may need replacement.

---

## Workflow

### 1. Check Cache

Look for `{OUTPUT_DIR}/YYYY-MM/YYYY-MM-DD-digest.md`. If it exists with today's date and the requested format, return cached content.

### 2. Fetch Sources (Parallel)

```
Batch 1 (parallel): Layer 1 (4 sources) + Layer 2 (5 sources) = 9 concurrent
Batch 2 (parallel): Layer 3 (3) + Layer 4 (2) + Layer 5 (2) + Custom (N)
```

For each source:
- Execute curl with 15s timeout
- Parse response (HTML/RSS/JSON depending on source type)
- Extract: title, URL, summary, source tag, engagement metrics
- Optionally update health stats

Minimum threshold: Layer 1-2 must yield >= `min_sources_required` successful fetches. Below threshold triggers degraded mode.

### 3. Deduplicate

Three-pass deduplication:

**Pass 1 — Exact URL match**: Remove entries pointing to the same URL.

**Pass 2 — Title similarity** (fast):
- Normalize titles (lowercase, strip punctuation, remove common prefixes like "Breaking:" or "New:")
- Compare word overlap between titles
- Merge when titles are near-identical in wording
  - Example duplicate: "OpenAI launches GPT-5" vs "GPT-5 launched by OpenAI" (same event, reworded)
  - Example duplicate: "Anthropic releases Claude 4" vs "Claude 4 released today" (same announcement)
  - NOT a duplicate: "OpenAI launches GPT-5" vs "OpenAI raises $10B" (same company, different news)
- Keep the entry with the richer description; combine source tags

**Pass 3 — Content overlap** (thorough):
- For remaining entries, compare summaries for semantic overlap
- Merge when two items clearly describe the same event or announcement from different sources
  - Example: TechCrunch and The Verge both covering the same product launch with different angles
  - Example: An arXiv paper and a blog post summarizing that same paper
  - NOT a duplicate: Two items about the same company but covering unrelated topics
- Cross-reference against last `cache_days` archives
- Entries that appeared in prior days get tagged `[continuing]`
- Fully duplicate entries from prior days are excluded

### 4. Priority Scoring

Each entry receives a composite score:

```
score = base_tier_weight
      * recency_factor        (1.0 for today, 0.8 for yesterday)
      * novelty_factor        (1.0 if new, 0.5 if continuing)
      * engagement_factor     (1.0 base + normalized engagement bonus)
      * keyword_boost         (from config priority.boost_keywords)
      * keyword_suppress      (from config priority.suppress_keywords)
```

Base tier weights:
| Tier | Weight | Criteria |
|------|--------|----------|
| Must-Read (3 stars) | x3.0 | New LLM releases, protocol updates, major platform AI integrations, breaking API changes |
| Important (2 stars) | x1.5 | Directly usable AI tools, workflow automation, significant feature releases |
| Low Priority (1 star) | x0.3 | Unknown startups, leaderboards, pure research without tooling, opinion pieces |

### 5. Section Routing

Each deduplicated entry is routed to one section based on:

| Section | Routing Rules |
|---------|---------------|
| Major Releases | From L1 official sources; new model launches; API breaking changes; protocol updates; platform-level integrations |
| New Products | From Product Hunt / HN Show HN; new AI tools/apps; new agent frameworks |
| Industry News | Deep reports/analysis; funding/IPO; strategy shifts; policy/regulation |
| Open Source Trending | GitHub Trending AI projects; major open source releases |
| Papers | HuggingFace Trending Papers; high-impact arXiv papers |
| Regional | Regional source content not already merged into English sections |
| Quick Links | Items below the 2-star threshold |

Sections with no content are omitted from output.

### 6. Trend Detection

When `trends.enabled` is true:

- Load digests from the past `trends.lookback_days` days
- Extract named entities and topic keywords from each day
- Count occurrences across days
- Topics appearing >= `trends.min_mentions` times are flagged
- Output a "Trending This Week" callout at the top of the digest

### 7. Generate Output

Based on `digest_format`:

- **full**: Complete digest with all sections, tables, and statistics (see TEMPLATE.md)
- **condensed**: One-liner per item, grouped by section, no tables
- **executive**: 5-bullet summary of only 3-star items + one paragraph overview

### 8. Save Files

```
{OUTPUT_DIR}/YYYY-MM/YYYY-MM-DD-digest.md          (curated digest)
{OUTPUT_DIR}/YYYY-MM/raw/YYYY-MM-DD_layer1.md      (L1 raw data)
{OUTPUT_DIR}/YYYY-MM/raw/YYYY-MM-DD_layer2.md      (L2 raw data)
{OUTPUT_DIR}/YYYY-MM/raw/YYYY-MM-DD_layer3.md      (L3 raw data)
{OUTPUT_DIR}/YYYY-MM/raw/YYYY-MM-DD_layer4.md      (L4 raw data)
{OUTPUT_DIR}/YYYY-MM/raw/YYYY-MM-DD_layer5.md      (L5 raw data)
{OUTPUT_DIR}/YYYY-MM/raw/YYYY-MM-DD_custom.md      (Custom sources)
```

---

## Output Formats

### Full Format (default)

See TEMPLATE.md for the complete structure.

### Condensed Format

```markdown
# AI Briefing — YYYY-MM-DD

**Overview**: [2-3 sentences]

📢 **Major Releases**
- [Title] — [one-liner] → [link](url)

🚀 **New Products**
- [Title] — [one-liner] → [link](url)

📰 **Industry**
- [Title] — [one-liner] → [link](url)

🔥 **Open Source**
- [repo] — [one-liner] → [link](url)

📄 **Papers**
- [Title] — [one-liner] → [link](url)

📎 **Quick Links**
- [Title](url) — one-liner

---
Sources: N/16 successful | Items: N total, N after dedup
```

### Executive Summary Format

```markdown
# AI Executive Brief — YYYY-MM-DD

[One paragraph overview of today's AI landscape]

**Must-Read Items:**
1. [Item] — [Why it matters]
2. [Item] — [Why it matters]
3. [Item] — [Why it matters]

**Action Items:**
- [Specific actionable takeaway]

---
Full digest: [[YYYY-MM-DD-digest]]
```

---

## CLI Options

| Flag | Description |
|------|-------------|
| `--format full\|condensed\|executive` | Override digest format |
| `--trends` | Show 7-day trend analysis |
| `--health` | Display source health dashboard |
| `--force` | Bypass cache, re-fetch all sources |
| `--layer N` | Only fetch specific layer (1-5) |
| `--dry-run` | Fetch and score but don't save files |

---

## Error Handling

| Scenario | Behavior |
|----------|----------|
| Single source down | Continue with others, mark in health stats and output stats |
| Layer 1-2 success < min_sources_required | Degraded mode: generate minimal digest, add `[partial sources]` warning |
| Layer 4-5 all fail | Normal operation, skip those sections, note in stats |
| All sources down | Fall back to most recent cached digest, add `[cached content — sources unavailable]` |
| Empty results | Create minimal digest: "No new AI content detected today" |
| Config file missing | Use all defaults from SOURCES.md |
| Malformed RSS/HTML | Log error, skip source, update health stats |

---

## Integration

This skill can be called by other workflows:

```yaml
# Example: daily planning workflow calls ai-briefing
steps:
  - skill: ai-briefing
    args:
      format: condensed
      save: true
    output_var: ai_digest
```

The condensed format is designed for embedding in larger daily planning documents.
