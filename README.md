# AI Daily Briefing

Stay current on AI without opening 16 tabs every morning.
This Claude Code skill fetches, deduplicates, and prioritizes AI news into a single markdown digest you actually want to read.

```
Sources (16+)     Deduplicate       Score & Rank      Route           Output
 Anthropic  ─┐                                                    ┌─ Major Releases
 OpenAI     ─┤   ┌───────────┐   ┌─────────────┐   ┌────────┐   ├─ New Products
 TechCrunch ─┼──>│ URL match │──>│ Tier weight │──>│ Section│──>├─ Industry
 HN / GitHub─┤   │ Title sim │   │ Recency     │   │ assign │   ├─ Open Source
 arXiv      ─┤   │ Content   │   │ Engagement  │   └────────┘   ├─ Papers
 RSS feeds  ─┘   │ overlap   │   │ Keywords    │                 ├─ Regional
                  └───────────┘   └─────────────┘                 └─ Quick Links
```

---

## What You Get

Here is what a condensed daily digest looks like:

```markdown
# AI Briefing — 2025-06-12

**Overview**: Claude 4 launched with 500k context. A new open-source agent
framework hit 5k GitHub stars overnight. MCP protocol got a breaking update.

📢 **Major Releases**
- Claude 4 Launch — 500k context, 40% cheaper API → [Anthropic](url)

🚀 **New Products**
- AgentKit — open-source agent orchestration, 5.2k stars → [GitHub](url)
- VoiceFlow 3.0 — no-code voice AI with MCP support → [Product Hunt](url)

📰 **Industry**
- OpenAI valued at $300B after new funding round → [TechCrunch](url)

🔥 **Open Source**
- langchain-mcp — MCP adapter for LangChain → [GitHub](url)

📄 **Papers**
- Scaling Reasoning via Verifiers — new RLHF approach → [arXiv](url)

📎 **Quick Links**
- [Gemini API price drop](url) — 50% reduction on Flash
- [Stable Diffusion 4](url) — architecture overhaul

---
Sources: 14/16 successful | Items: 32 total, 25 after dedup
```

---

## Output Formats

| Format | Best for | What you get |
|--------|----------|--------------|
| `full` | Daily reading | Tables, summaries, source stats, trend callouts |
| `condensed` | Quick scan | One line per item, grouped by section |
| `executive` | Decision-makers | 3-5 must-read bullets + one paragraph overview |

---

## Quick Start

1. Copy the skill folder into your Claude Code skills directory:

```bash
# Claude Code project skills
cp -r ai-briefing/ your-project/.claude/skills/ai-briefing/

# Or user-level skills (available across all projects)
cp -r ai-briefing/ ~/.claude/skills/ai-briefing/
```

2. Run it:

```
/ai-briefing
```

That is it. No config file needed — defaults work out of the box.

### Optional: customize your feed

Copy [`CONFIG_EXAMPLE.md`](./CONFIG_EXAMPLE.md) as a starting point, then create `ai-briefing-config.yaml` in your vault root. See CONFIG_EXAMPLE.md for the full reference including source overrides, priority weights, section routing, and trend detection.

```yaml
digest_format: "condensed"
output_dir: "{VAULT_ROOT}/feeds/ai-briefing"

priority:
  boost_keywords:
    - pattern: "MCP|agent|Claude"
      weight: 2.5
  suppress_keywords:
    - pattern: "crypto|blockchain"
      weight: 0.1

sources:
  disabled:
    - "jiqizhixin"    # Chinese source, not needed
  custom:
    - name: "Latent Space"
      url: "https://www.latent.space/feed"
      type: rss
      layer: 3
```

---

## How It Works

1. **Fetch** — Pulls 16 sources in parallel (official blogs, HN, GitHub Trending, RSS feeds, arXiv). 15s timeout per source. Layers 4-5 are enrichment; their failure never blocks your digest.

2. **Deduplicate** — Three passes: exact URL match, title similarity check, then content overlap detection. The same story reported by TechCrunch and HN becomes one entry with both sources cited.

3. **Score** — Each item gets a priority based on source tier, recency, engagement metrics (HN points, GitHub stars, PH votes), and your keyword boosts/suppressions.

4. **Route** — Items land in the right section (Releases, Products, Papers, etc.) based on source type and content signals.

5. **Output** — Generates a markdown file in your chosen format. Saves raw data for reference.

---

## Sources

16 default sources across 5 layers:

| Layer | Sources | Fetch method |
|-------|---------|--------------|
| L1 Official | Anthropic, OpenAI, DeepMind, HuggingFace | HTML parse |
| L2 Media | TechCrunch, Hacker News, GitHub Trending, Product Hunt, HN Show | HTML/RSS/API |
| L3 Newsletters | Rundown AI, Techmeme, Simon Willison | RSS/HTML |
| L4 Papers | HuggingFace Papers, arXiv cs.AI | HTML/RSS |
| L5 Regional | Jiqizhixin, QbitAI (Chinese, disabled by default) | HTML parse |

Add any RSS/Atom feed as a custom source. See `SOURCES.md` for the full list with URLs and configuration examples.

---

## CLI Options

```
/ai-briefing                          Default full digest
/ai-briefing --format condensed       One-liner per item
/ai-briefing --format executive       Must-read bullets only
/ai-briefing --trends                 7-day trend analysis
/ai-briefing --health                 Source reliability dashboard
/ai-briefing --force                  Bypass cache, re-fetch everything
```

---

## File Structure

| File | Purpose |
|------|---------|
| `SKILL.md` | The skill definition — instructions the AI agent follows |
| `SOURCES.md` | Source list with URLs, methods, and how to add your own |
| `TEMPLATE.md` | Output templates for all three formats |
| `README.md` | This file |
| `LICENSE` | MIT License |

---

## Requirements

- Claude Code (or any AI agent with shell access and tool use)
- Internet access for fetching sources
- Write access to your output directory

---

## License

MIT — see [LICENSE](./LICENSE).
