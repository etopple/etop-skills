---
name: news
description: Pull a fresh AI and cybersecurity news digest from across the web — model releases, security advisories, practical AI how-to tips, MSP-relevant vendor news. Invoke when the user types `/news`, asks "what's new in AI", "any security news", "what did OpenAI/Anthropic ship", "any CVEs I should care about", "what should I be reading this week". Combines WebSearch (Google + Twitter/X), WebFetch on a curated source list, and outputs a scannable digest with relevance tagging. Default window is last 7 days; supports `/news today`, `/news week`, `/news month`, `/news ai`, `/news cyber`, `/news msp`, `/news howto`.
---

# News Skill — AI & Cybersecurity Digest

Primary audience: an MSP owner or technically-minded operator who cares about:
- AI model releases, capability jumps, pricing changes (Anthropic, OpenAI, Google, Mistral, Meta, xAI)
- Practical AI "how to use it" updates — new SDK features, prompting techniques, agent patterns, MCP ecosystem
- Cybersecurity threats that touch MSPs: ransomware crews, M365 attack patterns, RMM/PSA exploits, n-day vulns in common tools (ConnectWise, Huntress, Sophos, Cloudflare, ScreenConnect, Axcient, Microsoft 365)
- Channel/MSP industry news (acquisitions, vendor moves)

Default tone: terse, scannable, link-rich. The reader will skim — no fluff, no "as an AI model" preamble.

> **Customize the stack.** The vendor list below is a representative MSP stack. Replace the tools in the "MSP-relevance tagging" and `sources.md` sections with the ones *you* actually run so the ★ flags map to your environment.

---

## Invocation

| Input | Behavior |
|---|---|
| `/news` | Full digest, last 7 days, all categories |
| `/news today` | Last 24 hours only |
| `/news week` | Last 7 days (default) |
| `/news month` | Last 30 days |
| `/news ai` | AI category only |
| `/news cyber` | Cybersecurity category only |
| `/news msp` | MSP / channel / vendor news only |
| `/news howto` | Practical AI tips, prompting, agent patterns, new SDK features |
| `/news <topic>` | Free-form topic (e.g. `/news Anthropic`, `/news ransomware`, `/news ScreenConnect CVE`) |

Combine: `/news today cyber`, `/news week ai howto`, etc.

---

## Execution flow

1. **Parse args.** Default window = 7 days, default categories = all.
2. **Fan out parallel searches.** Issue WebSearch and WebFetch calls in a single message — never serial. Aim for 10–20 parallel calls per run.
3. **Dedupe** by headline/URL similarity.
4. **Tag each item** with: source, date, category, and a relevance flag (★ = directly relevant to your stack).
5. **Synthesize the digest** in the output format below.

### Sources to hit (always parallel)

**AI — releases & capability:**
- `WebFetch` on these landing pages for the latest posts:
  - https://www.anthropic.com/news
  - https://openai.com/news/
  - https://deepmind.google/discover/blog/
  - https://huggingface.co/blog
  - https://mistral.ai/news
  - https://ai.meta.com/blog/
  - https://x.ai/news
- `WebSearch`: `"Anthropic OR OpenAI OR Google DeepMind OR Mistral" release announcement <date range>`
- `WebSearch`: `site:twitter.com OR site:x.com (sama OR karpathy OR AnthropicAI OR simonw) <date range>`

**AI — practical how-to / tooling:**
- `WebFetch`: https://simonwillison.net/ (Simon Willison — best single tracker for practical LLM news)
- `WebFetch`: https://www.latent.space/ (swyx)
- `WebSearch`: `"Claude Code" OR "Cursor" OR "MCP server" tips <date>`
- `WebSearch`: `site:reddit.com/r/LocalLLaMA OR site:reddit.com/r/ClaudeAI top <date>`
- `WebSearch`: `"prompt engineering" OR "agentic" technique <date>`

**Cybersecurity — news:**
- `WebFetch`: https://thehackernews.com/
- `WebFetch`: https://www.bleepingcomputer.com/
- `WebFetch`: https://krebsonsecurity.com/
- `WebFetch`: https://www.darkreading.com/
- `WebFetch`: https://isc.sans.edu/diary.html
- `WebFetch`: https://msrc.microsoft.com/blog/
- `WebSearch`: `CISA known exploited vulnerability <date>`
- `WebSearch`: `ransomware MSP <date>`

**MSP / vendor (your stack) — ALWAYS check these, flag any hit with ★:**
- `WebFetch`: https://www.huntress.com/blog
- `WebFetch`: https://blog.cloudflare.com/
- `WebSearch`: `ConnectWise CVE OR advisory <date>`
- `WebSearch`: `ScreenConnect vulnerability <date>`
- `WebSearch`: `Sophos OR Axcient advisory <date>`
- `WebSearch`: `"Microsoft 365" OR "Entra" outage OR vulnerability <date>`
- `WebSearch`: `site:channele2e.com OR site:channelfutures.com <date>`

**Twitter/X (via search — no direct API):**
- `WebSearch`: `site:x.com OR site:twitter.com (from:karpathy OR from:simonw OR from:swyx OR from:sama OR from:AnthropicAI) <date range>`
- `WebSearch`: `site:x.com OR site:twitter.com (from:campuscodi OR from:briankrebs OR from:malwrhunterteam) <date range>` (security)

---

## Relevance tagging (★)

Flag with ★ if the item involves any tool in *your* stack. A representative MSP stack:
- ConnectWise Manage / Automate / ScreenConnect
- Huntress, Sophos, Axcient, Cloudflare, Microsoft 365, Entra ID, Hudu, ImmyBot, Uptime Kuma
- Ransomware crews known to target MSPs (BlackCat/ALPHV successors, LockBit successors, Akira, Play, Royal/Conti spinoffs)
- Supply-chain attacks on RMM/PSA/MSP tooling
- Anthropic/Claude API changes that affect agentic workflows you run (MCP, Claude Code, Claude Agent SDK)
- Your sales/marketing/automation stack (CRM, SEO, outreach tools)

If an item is ★, add a one-line **What to do:** beneath it — e.g. "Patch SC servers to 25.x by EOD" or "Watch for the new MCP transport in our config".

---

## Output format

Keep it terse. No filler. Markdown only — no emojis except ★.

```
# News digest — <window> (<today's date>)

## AI — releases
- **<Headline>** — <1–2 sentence summary>. [Source](url) · <YYYY-MM-DD>
- ...

## AI — practical / how-to
- **<Headline>** — <what it is, why it's useful>. [Source](url) · <YYYY-MM-DD>
- ...

## Cybersecurity
- ★ **<Headline>** — <summary>. [Source](url) · <YYYY-MM-DD>
  **What to do:** <one line action>
- **<Headline>** — <summary>. [Source](url) · <YYYY-MM-DD>
- ...

## MSP / channel
- ★ **<Headline>** — <summary>. [Source](url) · <YYYY-MM-DD>
- ...

---
**Action shortlist** (★ items only):
1. <action> — <ticket/asset/system>
2. ...
```

Rules:
- **Max 5 items per section.** If there are more, pick the highest-signal ones.
- **No item without a working source link.** If you can't link it, drop it.
- **Date every item.** If you can't verify the date, mark as `· (date unclear)` and demote.
- **Lead with ★ items** in each section.
- **Action shortlist** only appears if there's at least one ★ item. Otherwise omit.

---

## What NOT to do

- Don't paraphrase from training data — these are *news*, time-bound. Every claim needs a recent web source.
- Don't include items older than the window unless the user explicitly asks (`/news month` extends, otherwise stay tight).
- Don't summarize anything you couldn't fetch — if WebSearch returned a headline but WebFetch failed and the snippet is too thin, drop it rather than guess.
- Don't recap things the reader already knows — only mention model news if it's *new* relative to the window.
- Don't add an "AI safety / ethics discourse" section. If a regulatory or policy item is operationally relevant (e.g. EU AI Act enforcement date), put it under MSP/channel; otherwise skip.
- Don't lecture or editorialize. State what happened, link the source.

---

## Extending the source list

If the user says "also check X" during a run, add the source to the appropriate parallel-fetch bucket for *this* run, and offer to persist it to [sources.md](sources.md) for future runs.
