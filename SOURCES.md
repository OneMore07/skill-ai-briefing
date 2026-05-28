# Default Source List

All sources used by the AI Daily Briefing skill. Each source has an ID, URL, fetch method, and layer assignment. Users can override any of these in `ai-briefing-config.yaml`.

> **Reliability note**: RSS/Atom feeds are stable and rarely break. HTML parse sources depend on page structure and may need updates if the site redesigns. JSON APIs are stable but may require authentication changes.

---

## Layer 1 — Official First-Party Sources

Highest priority. Direct announcements from AI labs.

| ID | Name | URL | Method | Stability |
|----|------|-----|--------|-----------|
| `anthropic` | Anthropic News | https://www.anthropic.com/news | HTML parse (fragile) | High content, structure may change |
| `openai` | OpenAI News | https://openai.com/news/ | HTML parse (fragile) | High content, structure may change |
| `deepmind` | Google DeepMind Blog | https://deepmind.google/blog/ | HTML parse (fragile) | High content, structure may change |
| `hf_blog` | Hugging Face Blog | https://huggingface.co/blog | HTML parse (fragile) | High content, structure may change |

**Extraction pattern**: Look for article cards/links with dates. Extract title, URL, and first paragraph as summary. Only include items from the last 24 hours.

---

## Layer 2 — Tech Media & Community

Core daily information flow. These sources provide breadth.

| ID | Name | URL | Method | Stability | Notes |
|----|------|-----|--------|-----------|-------|
| `techcrunch` | TechCrunch AI | https://techcrunch.com/category/artificial-intelligence/ | HTML parse (fragile) | Medium — layout changes occasionally | Primary tech media source |
| `hackernews` | Hacker News Front Page | https://news.ycombinator.com/front | HTML parse (stable) | High — minimal page structure | Filter: titles containing AI/LLM/GPT/Claude/ML/agent keywords |
| `github_trending` | GitHub Trending (Python) | https://mshibanami.github.io/GitHubTrendingRSS/daily/python.xml | RSS (stable) | High | Filter: AI/ML related repos |
| `producthunt` | Product Hunt | https://www.producthunt.com/feed | RSS (stable) | Medium — feed availability varies | Filter: AI category tags |
| `hn_show` | HN Show HN (24h) | https://hn.algolia.com/api/v1/search?tags=show_hn&numericFilters=created_at_i>{TIMESTAMP} | JSON API (stable) | High | Replace {TIMESTAMP} with unix_time - 86400 |

**Filtering keywords for HN/GitHub**: `AI`, `LLM`, `GPT`, `Claude`, `Gemini`, `agent`, `RAG`, `embedding`, `transformer`, `diffusion`, `neural`, `ML`, `NLP`, `computer vision`, `MCP`, `fine-tune`, `RLHF`, `inference`

---

## Layer 3 — Newsletters & Engineering Blogs

Curated perspectives and deep analysis.

| ID | Name | URL | Method | Stability | Notes |
|----|------|-----|--------|-----------|-------|
| `rundown` | The Rundown AI | https://rss.beehiiv.com/feeds/2R3C6Bt5wj.xml | RSS (stable) | Medium — occasionally unavailable | Quality AI newsletter |
| `techmeme` | Techmeme River | https://techmeme.com/river | HTML parse (fragile) | Medium | Aggregated tech news with editorial curation |
| `simonw` | Simon Willison's Blog | https://simonwillison.net/atom/everything/ | Atom (stable) | High | Deep LLM engineering analysis |
| `theverge_ai` | The Verge AI | https://www.theverge.com/rss/ai-artificial-intelligence/index.xml | RSS (stable) | High | Mainstream AI coverage with product focus |
| `arstechnica_ai` | Ars Technica AI | https://feeds.arstechnica.com/arstechnica/technology-lab | RSS (stable) | High | Technical depth, good analysis |
| `mit_tech_review` | MIT Technology Review | https://www.technologyreview.com/feed/ | RSS (stable) | High | Research-informed industry perspective |

---

## Layer 4 — Papers & Benchmarks

Research frontier. Enrichment module — failure does not block digest generation.

| ID | Name | URL | Method | Stability | Notes |
|----|------|-----|--------|-----------|-------|
| `hf_papers` | HuggingFace Trending Papers | https://huggingface.co/papers | HTML parse (fragile) | High content | Community-ranked; take top 5-10 |
| `arxiv` | arXiv cs.AI RSS | https://rss.arxiv.org/rss/cs.AI | RSS (stable) | High | Filter by keywords: LLM, Agent, MCP, Reasoning, RLHF, Multimodal |

**arXiv filtering keywords**: `LLM`, `large language model`, `agent`, `MCP`, `reasoning`, `chain-of-thought`, `RLHF`, `multimodal`, `retrieval-augmented`, `tool use`, `code generation`, `instruction tuning`

---

## Layer 5 — Regional Sources (Disabled by Default)

Local-language AI coverage. Enrichment module.

> **Note**: These are Chinese-language sources. They are `enabled: false` by default. Enable them in your config if you read Chinese.

| ID | Name | URL | Method | Stability | Default | Notes |
|----|------|-----|--------|-----------|---------|-------|
| `jiqizhixin` | Jiqizhixin (Machine Intelligence) | https://www.jiqizhixin.com/ | HTML parse (fragile) | Medium | **disabled** | Chinese: AI news, paper summaries, industry |
| `quantumbit` | QbitAI (Quantum Bit) | https://www.qbitai.com/ | HTML parse (fragile) | Medium | **disabled** | Chinese: AI products, funding, companies |

To enable regional sources, add to your config:

```yaml
sources:
  # Remove from disabled list (or don't include them there)
  # Then they will be fetched by default
  enabled_regional:
    - "jiqizhixin"
    - "quantumbit"
```

---

## Adding Your Own Sources

### RSS/Atom Feeds (Easiest — recommended)

Any standard RSS or Atom feed works. These are the most reliable since feed formats rarely change.

```yaml
sources:
  custom:
    - name: "Source Name"
      id: "my_source"
      url: "https://example.com/feed.xml"
      type: rss          # rss | atom | json_api | html
      layer: 3           # 1-5, determines base priority
      category: "newsletters"  # Routing hint: newsletters | products | papers | opensource | industry
      enabled: true
      keywords_filter:   # Optional: only include items matching these
        - "AI"
        - "machine learning"
```

### JSON API Sources

For APIs that return JSON (like HN Algolia). Stable as long as the API contract holds.

```yaml
sources:
  custom:
    - name: "Custom API"
      id: "my_api"
      url: "https://api.example.com/items?filter=ai"
      type: json_api
      layer: 2
      category: "products"
      json_path:
        items: "$.results"        # JSONPath to item array
        title: "$.title"          # Path within each item
        url: "$.link"
        summary: "$.description"
        date: "$.published_at"
```

### HTML Parse Sources (Most Fragile)

For websites without feeds. These will break when the site redesigns — expect occasional maintenance.

```yaml
sources:
  custom:
    - name: "AI Blog"
      id: "ai_blog"
      url: "https://example.com/blog"
      type: html
      layer: 3
      category: "newsletters"
      selectors:
        container: "article.post"     # CSS selector for item container
        title: "h2 a"                 # Title element within container
        link: "h2 a[href]"           # Link attribute
        summary: "p.excerpt"          # Summary text
        date: "time[datetime]"        # Date element
```

---

## Suggested Additional Sources

These are not included by default but work well as custom additions:

| Name | URL | Type | Stability | Category |
|------|-----|------|-----------|----------|
| The Batch (Andrew Ng) | https://www.deeplearning.ai/the-batch/feed/ | RSS | High | newsletters |
| Latent Space Podcast | https://www.latent.space/feed | RSS | High | newsletters |
| AI Snake Oil | https://www.aisnakeoil.com/feed | RSS | High | newsletters |
| Import AI | https://importai.substack.com/feed | RSS | High | newsletters |
| The Gradient | https://thegradient.pub/rss/ | RSS | High | papers |
| Papers With Code | https://paperswithcode.com/latest | HTML parse | Medium | papers |
| VentureBeat AI | https://venturebeat.com/category/ai/feed/ | RSS | High | industry |
| Towards Data Science | https://towardsdatascience.com/feed | RSS | Medium | newsletters |
| Last Week in AI | https://lastweekin.ai/feed | RSS | High | newsletters |
| Ben's Bites | https://bensbites.beehiiv.com/feed | RSS | High | newsletters |

---

## Source Health Thresholds

| Status | Criteria | Action |
|--------|----------|--------|
| Healthy | Most fetches succeed over the past week | Normal operation |
| Degraded | Roughly half of fetches succeed | Continue fetching, flag in stats |
| Unreliable | Mostly failing | Warn user, suggest alternatives |
| Dead | 7+ consecutive failures | Auto-disable, notify user |

---

## Fetch Strategy

1. **Batch 1** (parallel): All Layer 1 + Layer 2 sources (9 concurrent requests)
2. **Batch 2** (parallel): Layer 3 + Layer 4 + Layer 5 + Custom sources
3. Each request has a 15-second timeout
4. Layer 1-2 must yield >= `min_sources_required` (default: 5) successes
5. Layer 4-5 are enrichment — their failure never blocks digest generation
6. Custom sources follow the same timeout and health tracking rules

---

## Method Reliability Summary

| Method | Reliability | Maintenance |
|--------|-------------|-------------|
| RSS / Atom | High — standardized format | Almost never breaks |
| JSON API | High — versioned contracts | Rare, usually announced |
| HTML parse | Low to Medium — depends on site structure | May break on redesigns; check monthly |

When choosing sources to add, prefer RSS/Atom feeds. Only use HTML parse when no feed is available.
