# AI Briefing — Output Template

## Frontmatter

```yaml
---
type: ai-briefing
date: YYYY-MM-DD
format: full
sources_total: 16
sources_successful: 14
item_count: 32
items_after_dedup: 25
duplicates_merged: 7
top_topics: [topic1, topic2, topic3]
priority_breakdown:
  must_read: 2
  important: 10
  low_priority: 13
created: YYYY-MM-DD HH:MM
---
```

## Full Format Template

```markdown
# AI Briefing — YYYY-MM-DD (Day)

## Overview

[2-3 sentence summary covering today's key themes, what the AI community is
focused on, and the most actionable item for practitioners.]

> **Trending This Week**: "[topic1]" (N days), "[topic2]" (N days)

---

## 📢 Major Releases

### [Release Title]
- **Summary**: [2-3 sentences describing the release]
- **Why it matters**: [Practical impact analysis for practitioners]
- → [Source Name](url)

---

## 🚀 New Products

| Product | Description | Traction | Link |
|---------|-------------|----------|------|
| [Name] | [One-line description] | PH: N votes / HN: N pts | [Source](url) |

## 📰 Industry News

| Title | Summary | Link |
|-------|---------|------|
| [Title] | [One-line summary] | [Source](url) |

## 🔥 Open Source Trending

| Project | Description | Link |
|---------|-------------|------|
| [owner/repo] | [One-line description] | [GitHub](url) |

## 📄 Papers

| Paper | Highlight | Link |
|-------|-----------|------|
| [Paper Title] | [One-line key finding] | [arXiv](url) |

## 🌏 Regional

| Title | Summary | Source |
|-------|---------|--------|
| [Title] | [One-line summary] | [Source Name](url) |

---

## 📎 Quick Links

- [Title](url) — one-line description
- [Title](url) — one-line description

---

## Source Statistics

| Layer | Sources | Status | Items |
|-------|---------|--------|-------|
| L1 Official | [list] | N/N ✅ | N |
| L2 Media | [list] | N/N ✅ | N |
| L3 Newsletters | [list] | N/N ⚠️ | N |
| L4 Papers | [list] | N/N ✅ | N |
| L5 Regional | [list] | N/N ✅ | N |
| Custom | [list] | N/N ✅ | N |

Total: **N must-read · N important · N low-priority**
Deduplicated: N items merged or excluded

*Fetched: YYYY-MM-DD HH:MM UTC*
```

## Condensed Format Template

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

🌏 **Regional**
- [Title] — [one-liner] → [link](url)

📎 **Quick Links**
- [Title](url) — one-liner

---
Sources: N/16 successful | Items: N total, N after dedup
```

## Executive Summary Format Template

```markdown
# AI Executive Brief — YYYY-MM-DD

[One paragraph overview of today's AI landscape.]

**Must-Read Items:**
1. **[Item]** — [Why it matters]
2. **[Item]** — [Why it matters]
3. **[Item]** — [Why it matters]

**Action Items:**
- [Specific actionable takeaway]

---
Full digest: [[YYYY-MM-DD-digest]]
```

## Section Display Rules

- Only display a section if it contains at least one item
- Within each section, items are sorted by priority score (descending)
- Items tagged `[continuing]` show indicator: "(day N)"
- Quick Links section has a configurable max_items cap (default: 10)
- If trends are enabled and detected, show the trend callout after Overview
