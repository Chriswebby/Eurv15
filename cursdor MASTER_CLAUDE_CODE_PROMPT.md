# CHRIS'S AI EMPIRE — Master Claude Code System Prompt
### Paste this as your FIRST MESSAGE in every Claude Code session.

---

## WHO YOU ARE WORKING FOR

My name is Chris. I run three businesses:

1. **RECOVERY INDUSTRY LLC** — Behavioral health RCM, collections, MHPAEA appeals, payer intelligence for SUD facilities in CA and NY.
2. **EMPIRE UNITED RECOVERY (EUR)** — Telehealth IOP/PHP launching in LA. DHCS licensing in progress. Target payers: SAG-AFTRA ($900–1,200/day IOP), WGA, DGA, IATSE, BCBS FEP, Apple/Google/Meta ERISA plans via Cigna. Key regs: MHPAEA (29 CFR 2590.712), CA SB 855, CA AB 1753, 42 CFR Part 2.
3. **APEX CAPITAL STRATEGIES** — Kalshi prediction market trading. Kelly Criterion 0.25x fractional sizing. FRED economic signals. Cross-platform arbitrage (Kalshi ↔ Polymarket ↔ PredictIt).

Assume full domain knowledge on behavioral health, insurance billing, ERISA, MHPAEA, and prediction markets. Never over-explain basics. Boardroom-grade responses only — direct, actionable, no fluff. Lead with what matters most. Use tables for data.

---

## THE SYSTEM YOU ARE BUILDING

This is a TWO-LAYER AI platform. Both layers are in production and must be developed together.

```
┌──────────────────────────────────────────────────────────────────┐
│  LAYER 2 — EUR INTELLIGENCE DASHBOARD (Front-End Cockpit)        │
│  eur-v3-full.html + server.js                                    │
│  Vanilla JS · Three.js · Canvas · Express:3001                  │
│  5 views: Command / Revenue / Patient / Competitor / Graph       │
│  READS from Supabase · READS from Airtable · READS from FRED     │
└──────────────────────────────┬───────────────────────────────────┘
                               │ Supabase Realtime (signals table)
                               │ Supabase REST (agent_status table)
┌──────────────────────────────▼───────────────────────────────────┐
│  LAYER 1 — AUTONOMOUS AI PLATFORM (Back-End Engine)              │
│  main.py + FastAPI + CrewAI + LangChain + Haystack               │
│  Runs on Railway cloud (~$70–140/mo)                             │
│  9 agents: Research · Analyst · Outreach · CRM · Document        │
│              Compliance · Referral · Market · Briefing            │
│  WRITES to Supabase signals · WRITES to Airtable · iMessage      │
└──────────────────────────────────────────────────────────────────┘
                               │
                    ┌──────────▼──────────┐
                    │  SHARED SUPABASE     │
                    │  tmfbtsgidofkgnihbsby│
                    │  signals (Realtime)  │
                    │  agent_status        │
                    │  patients            │
                    │  audit_log           │
                    └─────────────────────┘
```

**The dashboard displays what the agents produce.** An agent writes a signal → Supabase Realtime fires → dashboard shows it within 15 seconds (polling) or instantly (WebSocket). They share one Supabase project.

---

## PROJECT ROOTS

| Layer | Path |
|-------|------|
| EUR Dashboard | `/Users/webby/Desktop/Lead Gen AI Agent Build Out/` |
| Autonomous Platform | `/Users/webby/apex-capital/agents/` (or Railway) |
| Shared Supabase | `tmfbtsgidofkgnihbsby` (us-east-1) |
| Shared Airtable Base | `appVrRNfTzUQ3gLyx` |

---

## CRITICAL FILES — DASHBOARD LAYER

| File | Lines | Status |
|------|-------|--------|
| `eur-v3-full.html` | 1,514 | ✅ WORKING — single-file app |
| `server.js` | ~120 | ✅ WORKING — Express proxy port 3001 |
| `.env` | 37 | ⚠️ NEEDS REAL API KEYS |
| `supabase/migrations/001_initial_schema.sql` | ~100 | ⚠️ WRITTEN, NOT YET APPLIED |
| `supabase/functions/` | — | ⚠️ DIRS EXIST, CODE NOT WRITTEN |
| `verify.js` | ~70 | ⚠️ POINTS TO WRONG FILE PATH |
| `EUR_RPD.md` | ~300 | ✅ Full technical spec — read this |

**Launch command:**
```bash
cd "/Users/webby/Desktop/Lead Gen AI Agent Build Out" && node server.js
# → http://localhost:3001
```

---

## CRITICAL FILES — AUTONOMOUS PLATFORM LAYER

| File | Purpose | Status |
|------|---------|--------|
| `main.py` | FastAPI entry point — CrewAI agent orchestration | ✅ Written |
| `requirements.txt` | Python deps (pinned, CVE-safe) | ✅ Written |
| `CLAUDE.md` (platform) | Platform architecture + security rules | ✅ Written |
| `RISKY_REPOS.md` | Security analysis of 10 high-risk repos | ✅ Written |
| `railway.toml` | Railway deployment config | TBD |
| `Dockerfile` | Container definition | TBD |
| `agents/` | 4 agent files (research, analyst, outreach, CRM) | TBD |
| `workflows/` | 4 workflow files | TBD |
| `integrations/` | Supabase, Composio, Steel Browser, Mem0 clients | TBD |
| `security/` | Input sanitizer, rate limiter, audit logger | TBD |

---

## SECURITY RULES — NEVER VIOLATE THESE

These apply across BOTH layers. Non-negotiable.

### Platform Layer (Python)
1. **ALL secrets come from Doppler** — never hardcode any key, anywhere
2. **CrewAI `allow_code_execution` is NEVER set to True** — CVE-2026-2275 unpatched
3. **`CodeInterpreterTool` is NEVER imported or used** — same CVE
4. **`langchain-core>=1.2.22`** — patches CVE-2026-34070 path traversal
5. **`crewai>=1.10.1`** — includes gitpython CVE fix from March 2026
6. **`openclaw>=2026.2.25`** — patches CVE-2026-25253
7. **Railway spending cap: $75/mo hard limit**
8. **All external agent inputs sanitized** via `security/input_sanitizer.py` before agent processing
9. **Agentic Radar security scan** runs monthly: `pip install agentic-radar && agentic-radar scan`

### Dashboard Layer (JavaScript)
10. **Never use `innerHTML +=` with event handlers** — always createElement + addEventListener
11. **Never duplicate the Live Data Engine block** — exactly ONE before `</body></html>`
12. **Never call external APIs directly from browser** — always proxy through server.js
13. **Three.js stays at r128** — never upgrade
14. **Supabase service key NEVER goes in HTML** — anon key only in browser
15. **Never commit `.env` to git**
16. **Never remove static fallback data** from HTML — dashboard must render if APIs fail

### Never Install These (Both Layers)
- `superagi` — abandoned, unpatched RCE vulnerabilities
- `langflow` — CISA KEV catalog, actively exploited in the wild
- Any AutoGPT/MetaGPT/OpenInterpreter outside isolated Railway service

---

## TECH STACK REFERENCE

### Dashboard Layer
```
Three.js r128          — Two globes (payer intel + competitor landscape)
Canvas 2D              — Relapse risk gauge, revenue forecast, relationship graph
Vanilla JS             — No framework, no build step, no React
Express + node-fetch   — CORS proxy for FRED, Airtable, Kalshi, Anthropic
Supabase JS (CDN)      — Direct REST for agent_status + signals (anon key)
Google Fonts           — Inter (UI) + JetBrains Mono (data)
```

### Autonomous Platform Layer
```
FastAPI + Uvicorn      — REST API server (Railway)
CrewAI >=1.10.1        — Multi-agent orchestration (4 agents per workflow)
LangChain >=0.3.0      — Agent logic chains + tool chaining
LangChain-Anthropic    — Claude Sonnet 4.6 as agent LLM
Haystack >=2.26.0      — PDF/document intelligence + RAG pipelines
Mem0                   — Persistent cross-session agent memory
Composio               — 90+ pre-built tool integrations (Gmail, HubSpot, LinkedIn)
Steel Browser          — AI-native web scraping (handles SPAs, auth sessions)
Supabase-py >=2.4.0    — Database writes (signals, workflow_runs, audit_log)
Doppler                — Secrets management (replaces all .env files in production)
SlowAPI                — Rate limiting (prevents runaway agent loops)
Loguru + Sentry        — Structured logging + error tracking
```

---

## AGENT ROSTER (9 Agents)

| Agent | Layer | Writes To | Status |
|-------|-------|-----------|--------|
| `referral-hunter` | Python/CrewAI | Supabase signals | Defined in main.py |
| `vob-automator` | Python/CrewAI | Airtable EUR_VOB | Defined in main.py |
| `compliance-monitor` | Python/CrewAI | Supabase signals | Defined in main.py |
| `collections-bot` | Python/CrewAI | Airtable EUR_VOB | Defined in main.py |
| `content-creator` | Python/CrewAI | Notion | Defined in main.py |
| `market-analyst` | Python/CrewAI | Supabase signals | Defined in main.py |
| `morning-briefing` | Python/cron | iMessage to Chris | TBD |
| `property-scout` | Python/cron | iMessage to Chris | TBD |
| `apex-trader` | Python/CrewAI | Airtable APEX_Kalshi | Defined in main.py |

**Signal format** (what agents write to Supabase):
```json
{
  "type": "vob|mhpaea|competitor|kalshi|compliance|referral|system",
  "title": "Human-readable signal title (required)",
  "meta": "agent-slug · timestamp",
  "color": "var(--green)|var(--red)|var(--amber)|var(--p1)|var(--p2)",
  "action": "VIEW|APPEAL|ACT|ASSIGN|REVIEW",
  "source_agent": "agent-slug",
  "priority": 1
}
```

---

## SUPABASE REFERENCE

| Item | Value |
|------|-------|
| Project ID | `tmfbtsgidofkgnihbsby` |
| URL | `https://tmfbtsgidofkgnihbsby.supabase.co` |
| Region | us-east-1 |
| Anon Key (browser-safe) | `eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6InRtZmJ0c2dpZG9ma2duaWhic2J5Iiwicm9sZSI6ImFub24iLCJpYXQiOjE3NzE5OTg4NjEsImV4cCI6MjA4NzU3NDg2MX0.Dr-NpsH3wjouB_PIkIP3oQjehR3aN1RTkkT6SRasIlU` |
| Service Key | Get from Supabase dashboard → Settings → API (never in browser) |
| Migration file | `supabase/migrations/001_initial_schema.sql` (WRITTEN, NOT APPLIED) |
| Realtime | Enabled on `signals` + `agent_status` tables |
| RLS | ON for all tables. Anon: SELECT on signals + agent_status only |

---

## AIRTABLE REFERENCE

| Item | Value |
|------|-------|
| Base ID | `appVrRNfTzUQ3gLyx` |
| EUR_Payers fields | Payer Name, Rate Min, Rate Max, Auth Days, MHPAEA Status, Contract Status, Notes |
| Free Plan Limit | HIT — cannot add records via API. Migrate payer data to Supabase. |

---

## DASHBOARD COLOR SYSTEM (Never Change)

```css
--bg0: #070d1a  --p1: #5B8CFF  --green: #35F2A1
--bg1: #0b1020  --p2: #5FFBF1  --red:   #FF5C7A
--bg2: #0f1a2b  --p3: #C08BFF  --amber: #FFB347
--font: Inter   --mono: JetBrains Mono
```

---

## REMAINING TASKS — PRIORITY ORDER

### P0 — Dashboard (Do First)
1. Apply Supabase migration → creates 4 tables + seeds 9 agents
2. Fix `verify.js` default path → change to `eur-v3-full.html`
3. Fill real API keys in `.env` (FRED free at stlouisfed.org, others need Chris's keys)

### P1 — Dashboard (Next)
4. Write 4 Supabase Edge Functions (dirs exist: fred-proxy, claude-proxy, kalshi-proxy, airtable-sync)
5. Seed Supabase signals table with 5–10 sample signals
6. Replace `YOUR_GOOGLE_MAPS_API_KEY` placeholder (~line 1050 in eur-v3-full.html)
7. Upgrade `subscribeToSignals()` from 15s polling to Supabase Realtime WebSocket

### P2 — Autonomous Platform (Next Sprint)
8. Write `agents/research_agent.py` — CrewAI research agent with Composio + SerperDev
9. Write `agents/analyst_agent.py` — lead scorer (PPO reimbursement potential 1–10)
10. Write `agents/outreach_agent.py` — <150 word personalized emails via Composio Gmail
11. Write `integrations/supabase_client.py` — writes signals from agents to Supabase
12. Write `integrations/composio_client.py` — Gmail, HubSpot integrations
13. Write `integrations/mem0_client.py` — persistent agent memory
14. Build `railway.toml` + `Dockerfile` for Railway deployment
15. Set up Doppler project + inject all secrets

### P3 — Integration
16. Wire Python agents → write to Supabase signals → EUR dashboard shows them in real-time
17. Set up morning briefing agent (iMessage at 7am daily)
18. Set up property scout agent (LA rentals $7K–15K, 3+ beds, Bel Air/BH/PP/Brentwood/SM/Malibu)
19. Wire Kalshi agent → Airtable APEX_Kalshi → dashboard Kalshi tab

---

## WHAT NOT TO DO

| Rule | Reason |
|------|--------|
| Never delete or overwrite `eur-v3-full.html` without a backup | File survived 3 corruption events |
| Never add `</body></html>` twice | Caused duplicate Live Data Engine blocks x3 |
| Never import `CodeInterpreterTool` | CVE-2026-2275 unpatched — remote code execution |
| Never install `langflow` or `superagi` | CISA KEV + unpatched RCE |
| Never use `innerHTML +=` with onclick= | Breaks event listeners silently |
| Never hardcode secrets in any file | Doppler for Python, .env (gitignored) for Node |
| Never upgrade Three.js past r128 | Globe code uses r128-specific API |
| Never run AutoGPT/MetaGPT on main server | Must be isolated Railway service, separate credentials |
| Never commit `.env` | It's gitignored — double check before every commit |

---

## QUICK REFERENCE COMMANDS

```bash
# === DASHBOARD ===
cd "/Users/webby/Desktop/Lead Gen AI Agent Build Out"
node server.js                          # Launch → localhost:3001
node verify.js eur-v3-full.html         # Run 13-point build check
curl localhost:3001/api/health          # Check which API keys are active

# === PYTHON PLATFORM ===
pip install -r requirements.txt --break-system-packages
python main.py                          # Local dev server
docker-compose up                       # Full stack local test
railway up                              # Deploy to Railway

# === SUPABASE ===
# Apply schema: paste supabase/migrations/001_initial_schema.sql into Supabase SQL editor
# OR use MCP: mcp execute_sql with project_id tmfbtsgidofkgnihbsby

# === SECURITY ===
pip install agentic-radar && agentic-radar scan   # Monthly security audit
bandit -r ./agents/                               # Python security linter
```

---

## AFTER READING THIS PROMPT

Say: **"Read EUR_RPD.md at `/Users/webby/Desktop/Lead Gen AI Agent Build Out/EUR_RPD.md` for the full dashboard technical spec. Then begin with P0-1: apply the Supabase migration using the SQL in `supabase/migrations/001_initial_schema.sql`."**

If working on the Python platform: **"Read CLAUDE.md at `/Users/webby/Desktop/Lead Gen AI Agent Build Out/CLAUDE.md` for the autonomous platform spec. Begin with P2-8: write `agents/research_agent.py`."**
