# News sources — editable list

Curated feed of high-signal sources for `/news`. Edit freely; the SKILL.md references this by reading both itself and this file when planning fan-out searches.

---

## AI — official releases (highest priority)

| Source | URL | Notes |
|---|---|---|
| Anthropic news | https://www.anthropic.com/news | Model releases, Claude features, MCP |
| OpenAI news | https://openai.com/news/ | GPT models, ChatGPT, API changes |
| Google DeepMind blog | https://deepmind.google/discover/blog/ | Gemini, research papers |
| Hugging Face blog | https://huggingface.co/blog | OSS models, training, community |
| Mistral news | https://mistral.ai/news | EU models, weights releases |
| Meta AI blog | https://ai.meta.com/blog/ | Llama, FAIR research |
| xAI news | https://x.ai/news | Grok |

## AI — practical / how-to / commentary

| Source | URL | Notes |
|---|---|---|
| Simon Willison | https://simonwillison.net/ | Best single-author LLM tracker, daily |
| Latent Space (swyx) | https://www.latent.space/ | Deep-dives, podcast, AI eng patterns |
| Anthropic engineering | https://www.anthropic.com/engineering | MCP, agents, Claude Code docs |
| Anthropic cookbook | https://github.com/anthropics/anthropic-cookbook | Code examples |
| OpenAI cookbook | https://cookbook.openai.com/ | Code examples |
| r/LocalLLaMA | https://www.reddit.com/r/LocalLLaMA/top/?t=week | OSS model community |
| r/ClaudeAI | https://www.reddit.com/r/ClaudeAI/top/?t=week | Claude usage patterns |
| Hacker News (front page) | https://news.ycombinator.com/ | Filter for AI/dev signal |

## Twitter / X accounts (search via WebSearch — no direct API)

**AI builders & researchers:**
- @karpathy — Andrej Karpathy (educational threads, OS demos)
- @simonw — Simon Willison (LLM news, demos)
- @swyx — Shawn Wang (AI eng, Latent Space)
- @sama — Sam Altman (OpenAI signals)
- @AnthropicAI — Anthropic official
- @OpenAI — OpenAI official
- @GoogleDeepMind — DeepMind official
- @jeremyphoward — Jeremy Howard (fast.ai)
- @ylecun — Yann LeCun
- @ID_AA_Carmack — John Carmack

**Security:**
- @briankrebs — Brian Krebs
- @campuscodi — Catalin Cimpanu (Risky Biz)
- @malwrhunterteam — Malware Hunter Team
- @vxunderground — vx-underground (samples, leaks)
- @gossithedog — Kevin Beaumont (threat intel, MS issues)
- @riskybusiness — Risky Biz podcast

**MSP/channel:**
- @huntresslabs — Huntress
- @cloudflare — Cloudflare
- @ConnectWise — ConnectWise

Search pattern: `site:x.com OR site:twitter.com (from:<handle> OR from:<handle>) <topic> <date range>`

## Cybersecurity — news outlets

| Source | URL | Notes |
|---|---|---|
| The Hacker News | https://thehackernews.com/ | High-volume, broad coverage |
| Bleeping Computer | https://www.bleepingcomputer.com/ | Excellent ransomware/CVE coverage |
| Krebs on Security | https://krebsonsecurity.com/ | Deep investigative |
| Dark Reading | https://www.darkreading.com/ | Enterprise-focused |
| SecurityWeek | https://www.securityweek.com/ | Industry news |
| SANS ISC Diary | https://isc.sans.edu/diary.html | Daily honeypot/IOC notes |
| Risky Business News | https://news.risky.biz/ | Tight daily briefing |
| The Record | https://therecord.media/ | Investigative cyber journalism |

## Cybersecurity — official sources

| Source | URL | Notes |
|---|---|---|
| CISA KEV | https://www.cisa.gov/known-exploited-vulnerabilities-catalog | Actively exploited CVEs — top priority |
| CISA alerts | https://www.cisa.gov/news-events/cybersecurity-advisories | All advisories |
| MSRC blog | https://msrc.microsoft.com/blog/ | Microsoft Security Response |
| Microsoft Security blog | https://www.microsoft.com/en-us/security/blog/ | Defender, Entra, M365 threats |

## MSP / channel / vendor stack (★ tag candidates)

Swap these for the vendors you actually run.

| Source | URL | Notes |
|---|---|---|
| Huntress blog | https://www.huntress.com/blog | ★ EDR/MDR |
| Cloudflare blog | https://blog.cloudflare.com/ | ★ DNS / web edge / Zero Trust |
| ConnectWise advisories | https://www.connectwise.com/company/trust/advisories | ★ PSA + ScreenConnect |
| Sophos News | https://news.sophos.com/ | ★ Firewall / email security |
| Axcient blog | https://axcient.com/blog/ | ★ Backup / BDR |
| Channel E2E | https://www.channele2e.com/ | MSP industry news |
| Channel Futures | https://www.channelfutures.com/ | MSP industry news |
| MSP360 blog | https://www.msp360.com/resources/blog/ | MSP best practices |

## Stack to flag with ★

When scanning for relevance, treat your deployed tools as triggers. A representative MSP stack:
- **PSA/RMM:** ConnectWise Manage, ConnectWise Automate, ScreenConnect, ImmyBot, Hudu
- **Security:** Huntress, Sophos Central, Sophos Firewall, Microsoft Defender, Cloudflare (Zero Trust, WARP, Tunnels, Access)
- **Backup:** Axcient x360Recover, Axcient x360Cloud
- **Identity / mail:** Microsoft 365, Entra ID (formerly Azure AD), CIPP
- **Network:** UniFi, Cloudflare
- **Voice:** OITVOIP / NetSapiens
- **AI/dev:** Anthropic (Claude API, Claude Code, MCP, Claude Agent SDK), Cursor

If a news item mentions any tool in your stack by name, ★ it and add a one-line **What to do**.
