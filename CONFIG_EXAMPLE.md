# AI Briefing — Configuration Example

> Version: 1.0.0
Copy this file to your vault root as `ai-briefing-config.yaml` and customize to your needs.

---

## Minimal Config

The skill works with zero configuration. To override defaults, create `{VAULT_ROOT}/ai-briefing-config.yaml`:

```yaml
output_dir: "{VAULT_ROOT}/feeds/ai-briefing"
digest_format: "full"
language: "en"
```

---

## Full Configuration

```yaml
# ai-briefing-config.yaml

# Output settings
output_dir: "{VAULT_ROOT}/feeds/ai-briefing"
cache_days: 3
min_sources_required: 5
digest_format: "full"        # full | condensed | executive
language: "en"               # en | zh | es | de | fr | ja | ko

# Source overrides
sources:
  # Add custom RSS/Atom feeds
  custom:
    - name: "My Company Blog"
      url: "https://example.com/feed.xml"
      type: rss
      layer: 3
      category: "newsletters"
      enabled: true

  # Disable specific default sources by ID
  disabled:
    - "quantumbit"
    - "jiqizhixin"

# Priority scoring — define what matters to you
priority:
  boost_keywords:
    - pattern: "MCP|Model Context Protocol"
      weight: 3.0
    - pattern: "Claude|Anthropic"
      weight: 2.5
    - pattern: "agent|agentic"
      weight: 2.0
    - pattern: "RAG|retrieval"
      weight: 1.5

  suppress_keywords:
    - pattern: "crypto|blockchain|web3"
      weight: 0.1

  engagement:
    hn_points_high: 100
    ph_votes_high: 200
    gh_stars_high: 500

# Section routing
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
  min_mentions: 3
```

---

## Digest Format Options

### Full (default)

Complete digest with all sections, tables, and statistics. Best for daily reading.

```yaml
digest_format: "full"
```

### Condensed

One-liner per item, grouped by section. Best for embedding in daily planning notes.

```yaml
digest_format: "condensed"
```

### Executive

5-bullet summary of only 3-star items + one paragraph overview. Best for quick scanning.

```yaml
digest_format: "executive"
```

---

## Language Options

Output the digest in your preferred language:

```yaml
language: "en"    # English (default)
language: "zh"    # Chinese
language: "es"    # Spanish
language: "de"    # German
language: "fr"    # French
language: "ja"    # Japanese
language: "ko"    # Korean
```

---

## Source Layer Reference

| Layer | Description | Default Sources |
|-------|-------------|-----------------|
| L1 | Official first-party (highest priority) | Anthropic, OpenAI, DeepMind, HuggingFace |
| L2 | Tech media & community | TechCrunch, HN, GitHub Trending, Product Hunt |
| L3 | Newsletters & engineering blogs | Rundown AI, Techmeme, Simon Willison |
| L4 | Papers & benchmarks | HF Papers, arXiv cs.AI |
| L5 | Regional sources | Jiqizhixin, QbitAI |

To disable a layer entirely:

```yaml
sources:
  disabled:
    - "jiqizhixin"
    - "quantumbit"
    - "arxiv"
```

---

## Custom Source Examples

### Add an RSS feed

```yaml
sources:
  custom:
    - name: "The Batch (deeplearning.ai)"
      url: "https://www.deeplearning.ai/the-batch/feed/"
      type: rss
      layer: 3
      category: "newsletters"
      enabled: true
```

### Add a JSON API source

```yaml
sources:
  custom:
    - name: "My Internal Feed"
      url: "https://internal.example.com/api/ai-news"
      type: json_api
      layer: 3
      category: "industry"
      keywords_filter: ["AI", "machine learning", "LLM"]
      enabled: true
```

---

## Vault Integration

```yaml
# Where to write output files
output_dir: "{VAULT_ROOT}/feeds/ai-briefing"

# How many days of history to keep for dedup and trend detection
cache_days: 3
```

### Output File Structure

```
{output_dir}/
  YYYY-MM/
    YYYY-MM-DD-digest.md          # Curated digest
    raw/
      YYYY-MM-DD_layer1.md        # Raw L1 data
      YYYY-MM-DD_layer2.md        # Raw L2 data
      YYYY-MM-DD_layer3.md        # Raw L3 data
      YYYY-MM-DD_layer4.md        # Raw L4 data
      YYYY-MM-DD_layer5.md        # Raw L5 data
      YYYY-MM-DD_custom.md        # Custom sources
```

---

## CLI Flags

| Flag | Description |
|------|-------------|
| `--format full\|condensed\|executive` | Override digest format for this run |
| `--trends` | Show 7-day trend analysis |
| `--health` | Display source health dashboard |
| `--force` | Bypass cache, re-fetch all sources |
| `--layer N` | Only fetch specific layer (1-5) |
| `--dry-run` | Fetch and score but don't save files |

---

## Updating Configuration

After changing this file:
- Changes take effect on the next `/ai-briefing` invocation
- No restart or reload needed
- Invalid source IDs in `disabled` are silently ignored
- Invalid boost/suppress patterns fall back to defaults
