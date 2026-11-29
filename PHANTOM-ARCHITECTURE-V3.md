# PHANTOM — Architecture Document v3.1

**Persistent Hunting and Autonomous Network Threat Operation Machine**

> LLM-assisted vulnerability discovery yang melengkapi — bukan mengganti — pentester manusia. Menemukan kerentanan business logic dan exploit chains yang scanner tidak bisa, dengan verifikasi deterministik dan human oversight.

---

## Changelog v2 → v3 → v3.1

| Area | v2 | v3 | v3.1 |
|------|----|----|------|
| Opening | Deskripsi teknis | User-first: "What PHANTOM does FOR YOU" | — |
| Confidence scoring | LLM-generated 0.0-1.0 | **Deterministic scoring function** | — |
| User interface | Absent | **Full CLI + SNOW interaction spec** | — |
| Hypothesis engine | One-shot, no learning | **Feedback loop + precision/recall metrics** | **+AuthContext for auth-aware hypothesis** |
| Multi-agent | Assumed superior | **Justified empirically, single-agent fallback** | — |
| Knowledge retrieval | Vector-first | **Structured query PRIMARY, vector SECONDARY** | — |
| Verification gate | Fixed 0.90 threshold | **Per-engagement-type thresholds + chain-aware** | — |
| Human model | 3 modes (abstract) | **Trust Graduation Model** | — |
| Architecture | "Hybrid" mentioned | **Explicit deterministic + LLM** | — |
| Integration | Zero | **Burp import, proxy config, SARIF export, OOB** | — |
| Boot sequence | Absent | **Full component lifecycle + dependency graph** | — |
| Go interfaces | Absent | **Interface definitions per layer boundary** | **+SessionStore, AuthContext, AuthEventLogger** |
| ARTEX mapping | "30-40%" hand-wave | **File-by-file mapping** | — |
| Prompt lifecycle | Absent | **Registry, regression suite, model pinning** | — |
| KB seed data | Empty start | **Pre-seeded from OWASP/CWE/CAPEC/H1** | — |
| Legal framework | Absent | **Engagement legality matrix** | — |
| Related work | Absent | **PentestGPT, AutoAttacker, ReAct, Voyager** | — |
| Novel contributions | Implicit | **Explicit: what's new vs engineering** | — |
| Dual-use analysis | Absent | **Risk model + responsible use policy** | — |
| Cost math | Wrong arithmetic | **Corrected with explicit pricing** | — |
| Operational modes | Full engagement only | **6 modes** | — |
| Evaluation | Tier 1-4 | **+Tier 3.5 + false negative measurement** | — |
| **Authentication** | **Absent** | **Absent** | **Cookie inject (Mode 0) + SessionStore + Dealbreaker #21-23** |
| **Data architecture** | — | **hypothesis_outcomes, test_accounts** | **+engagement_sessions, auth_event_log** |
| **Self-security** | — | **Credential memory, threat model** | **+Auth credential lifecycle, token scope restriction** |
| **V3.1 R3 hardening** | — | — | **+Redirect cookie strip, DEK HKDF, RLIMIT_CORE, EvidenceSanitizer full redaction, Go mlock() doc, integration tests** |

---

## Daftar Isi

**PART I — FOR THE USER**
1. [What PHANTOM Does For You](#1-what-phantom-does-for-you)
2. [User Interaction Design](#2-user-interaction-design)
3. [Operational Modes](#3-operational-modes)
4. [Integration & Interoperability](#4-integration--interoperability)
5. [Legal & Policy Framework](#5-legal--policy-framework)

**PART II — ARCHITECTURE**
6. [Filosofi & Honest Positioning](#6-filosofi--honest-positioning)
7. [Architecture Overview](#7-architecture-overview)
8. [Layer 1: PERCEPTION](#8-layer-1-perception)
9. [Layer 2: COGNITION](#9-layer-2-cognition)
10. [Layer G: GUARD](#10-layer-g-guard)
11. [Layer 3: EXECUTION](#11-layer-3-execution)
12. [Layer V: VERIFICATION](#12-layer-v-verification)
13. [Layer 4: KNOWLEDGE](#13-layer-4-knowledge)
14. [Layer 5: ORCHESTRATION](#14-layer-5-orchestration)
15. [Human Collaboration Model](#15-human-collaboration-model)

**PART III — IMPLEMENTATION**
16. [Hybrid Architecture: Deterministic + LLM](#16-hybrid-architecture)
17. [Component Lifecycle & Boot Sequence](#17-component-lifecycle)
18. [Go Interface Definitions](#18-go-interface-definitions)
19. [ARTEX → PHANTOM Code Mapping](#19-artex--phantom-code-mapping)
20. [Inter-Layer Protocol](#20-inter-layer-protocol)
21. [Reliability & Fault Tolerance](#21-reliability--fault-tolerance)
22. [Data Architecture](#22-data-architecture)
23. [Prompt Lifecycle Management](#23-prompt-lifecycle-management)

**PART IV — VALIDATION**
24. [Evaluation Framework](#24-evaluation-framework)
25. [Cost Analysis](#25-cost-analysis)
26. [Development Phases](#26-development-phases)
27. [Related Work & Novel Contributions](#27-related-work--novel-contributions)
28. [Dual-Use Analysis](#28-dual-use-analysis)
29. [Tech Stack & Deployment](#29-tech-stack--deployment)
30. [Self-Security](#30-self-security)

---

# PART I — FOR THE USER

## 1. What PHANTOM Does For You

### 1.1 The Pitch (60 seconds)

Kamu bug bounty hunter atau pentester. Kamu habiskan 20 jam/minggu berburu kerentanan. Kamu temukan ~4 finding/bulan, rata-rata bounty $600. Total ~$2,400/bulan.

PHANTOM tidak menggantikanmu. PHANTOM melengkapimu:

```
Saat kamu tidur (8 jam):
  PHANTOM jalankan 3-5 siklus engagement di program-programmu
  Output pagi: 2-5 potential finding untuk review
  Waktu review: 30-60 menit
  Expected valid findings: 1-2 per malam

Saat kamu hunting (manual):
  PHANTOM handle recon di background
  Saat kamu temukan sesuatu menarik, PHANTOM chain-kan
  Saat kamu stuck, PHANTOM suggest hypotheses

Momen 10x:
  PHANTOM temukan business logic chain yang tidak akan kamu test jam 3 pagi.
  IDOR → account takeover → payment extraction.
  Satu chain = $5,000-$15,000 bounty.
  Itulah case-nya.

Ekonomi bulanan (solo hunter):
  LLM cost: ~$150-300 (6-8 engagement)
  Additional findings: 4-8 per bulan
  Additional bounty: $2,400-$4,800
  Net ROI: 8-16x LLM spend
```

### 1.2 Honest Limitations

PHANTOM **bukan** pengganti pentester. Specifically:

- **Hypothesis precision ~20-35%** — 65-80% hipotesis LLM akan salah. PHANTOM menguji secara deterministik sebelum mengklaim finding.
- **LLM bukan "berpikir"** — LLM generate text mirip expert reasoning. PHANTOM gunakan untuk HYPOTHESIS GENERATION, konfirmasi dilakukan deterministik.
- **Standard vuln classes** (IDOR, SQLi, XSS) — PHANTOM tidak jauh lebih baik dari Burp Scanner. Value PHANTOM ada di business logic, chains, dan novel contexts.
- **Knowledge Graph butuh waktu** — 6+ bulan engagement data sebelum KB benar-benar useful untuk rare patterns.
- **Model updates bisa break** — prompt engineering fragile. Update quarterly bisa degrade quality 20-30% sampai prompts di-tune ulang.

### 1.3 Where LLM Actually Adds Value (The "Reasoning Gap")

Untuk 10 concrete examples di mana PHANTOM melakukan sesuatu yang scanner TIDAK bisa:

```
1. BUSINESS LOGIC CHAIN:
   Scanner: finds open redirect (low/informational)
   PHANTOM: "Open redirect + OAuth callback = token theft → account takeover"
   → Scanner misses the chain completely

2. CONTEXT-AWARE SSRF:
   Scanner: tests /api/import-url with generic SSRF payloads
   PHANTOM: "PDF export feature uses wkhtmltopdf → SSRF via HTML injection in
   user-controlled content, not via URL parameter"
   → Different attack vector that scanner templates don't cover

3. MULTI-STEP AUTH BYPASS:
   Scanner: tests login, gets 401, moves on
   PHANTOM: "Login returns JWT. JWT has 'role' claim. What if I register,
   get JWT, modify role claim, and re-sign with 'none' algorithm?"
   → Requires understanding auth flow, not just endpoint fuzzing

4. RACE CONDITION IN BUSINESS FLOW:
   Scanner: tests each endpoint independently
   PHANTOM: "Apply coupon endpoint + checkout endpoint called concurrently
   = double discount applied"
   → Requires understanding business workflow

5. API VERSION DIFFERENTIAL:
   Scanner: tests /api/v2/users (current version)
   PHANTOM: "v1 endpoint still active, missing auth check that v2 added.
   Same data, no authorization."
   → Requires comparing API versions

6. PARAMETER POLLUTION ACROSS MIDDLEWARE:
   Scanner: tests standard parameter injection
   PHANTOM: "Express.js parses ?role=admin, but API gateway only checks
   first parameter. Send ?role=user&role=admin"
   → Requires understanding middleware stack interaction

7. TENANT ISOLATION VIA HEADER MANIPULATION:
   Scanner: tests standard IDOR patterns
   PHANTOM: "X-Tenant-ID header controls data access.
   Not validated against session. Cross-tenant access possible."
   → Requires understanding multi-tenant architecture

8. FILE UPLOAD → SSRF CHAIN:
   Scanner: tests file upload for extension bypass
   PHANTOM: "SVG upload → stored → rendered by imagemagick → SSRF via
   SVG's xlink:href to internal metadata endpoint"
   → Requires understanding server-side processing pipeline

9. GRAPHQL ALIAS RATE LIMIT BYPASS:
   Scanner: tests standard rate limiting
   PHANTOM: "GraphQL aliases allow 100 login attempts in single request,
   bypassing per-request rate limit"
   → Requires understanding GraphQL batching semantics

10. CACHE POISONING VIA UNKEYED HEADER:
    Scanner: tests standard injection in cached responses
    PHANTOM: "X-Forwarded-Host header unkeyed by CDN but reflected in
    response body → persistent XSS via cache for all users"
    → Requires understanding CDN caching behavior
```

**Key pattern**: LLM adds value ketika diperlukan UNDERSTANDING tentang bagaimana komponen berinteraksi, bukan ketika cukup fuzzing satu parameter.

---

## 2. User Interaction Design

### 2.1 Installation & First Run

```bash
# Install
go install github.com/artex/phantom@latest

# Setup (interactive wizard)
phantom init
  → Enter Anthropic API key: sk-ant-...
  → Enter DeepSeek API key (optional): sk-...
  → Default engagement profile: [bug_bounty] / pentest / red_team
  → SNOW dashboard port: [8778]
  → Config saved to ~/.phantom/config.yaml

# Demo against safe target (OWASP Juice Shop)
phantom demo
  → Downloading OWASP Juice Shop docker image...
  → Starting local instance on :3000...
  → Running PHANTOM engagement (demo profile, 15 minutes max)...
  → Found 7 vulnerabilities in 12 minutes
  → Open SNOW dashboard: http://localhost:8778
```

### 2.2 Starting an Engagement

```bash
# Full engagement
phantom scan example.com --profile bug_bounty

# With scope file
phantom scan example.com --scope ./scope.yaml --profile pentest

# With imported recon data
phantom scan example.com --import-subdomains ./subfinder.json --import-endpoints ./burp-export.xml

# Resume previous engagement
phantom resume --campaign 42
```

### 2.3 During Engagement (Terminal)

```
$ phantom scan target.example.com --profile bug_bounty

PHANTOM v0.5.0 — target.example.com — bug_bounty profile
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[PERCEPTION] Mapping target...
  ├── 47 endpoints discovered
  ├── Stack: Laravel 10.x + MySQL + Redis + Cloudflare
  ├── Auth: JWT (RS256) + OAuth2 (Google)
  ├── 3 file upload endpoints, 1 PDF export, 2 webhook configs
  └── Quality gate: 47/52 endpoints in-scope (5 third-party excluded)

[COGNITION] Generating hypotheses...
  ├── 12 hypotheses generated (3 high-priority, 5 medium, 4 low)
  ├── Focus: JWT key confusion, IDOR on /api/user/{id}, SSRF via PDF export
  └── Hypothesis precision target: 25%

[EXECUTION] Testing...
  ├── H-001 JWT key confusion     → TESTING ████████░░ 80%
  ├── H-002 IDOR /api/user/{id}   → VERIFIED ✓ (confidence: 0.91)
  ├── H-003 SSRF via PDF export   → TESTING ██░░░░░░░░ 20%
  └── Budget: 23% used (tokens: 892K / 3.8M)

[FINDING] IDOR on GET /api/user/{id} — Severity: HIGH
  ├── Confidence: 0.91 (deterministic: reproduced 3/3, cross-user data confirmed)
  ├── Impact: Access to 12,847 user records (email, phone, address)
  └── Action needed: [A]pprove  [D]ismiss  [I]nvestigate  [V]iew details

> _
```

### 2.4 CLI Commands During Run

```bash
# Redirect focus
phantom focus "auth flow"
phantom focus "file upload endpoints"

# Pause/resume
phantom pause
phantom resume

# Check status
phantom status           # summary
phantom findings         # list all findings
phantom findings --pending  # findings needing review
phantom graph            # open exploration graph in SNOW

# Manual finding injection
phantom inject --url "https://target.com/api/callback" \
  --note "reflects input, possible XSS"

# Chain analysis on-demand
phantom chain --finding 7 --finding 12

# Emergency stop
phantom stop
```

### 2.5 Finding Review Flow

```bash
# Interactive review (terminal)
phantom review

Finding 1 of 3 — IDOR on GET /api/user/{id}
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Severity: HIGH | Confidence: 0.91 | Class: IDOR (CWE-639)

Summary: Authenticated user can access any user's profile data by
changing the {id} parameter. No server-side authorization check.

Evidence:
  Request 1: GET /api/user/1337 (as user A) → 200, user B's data
  Request 2: GET /api/user/1337 (as user B) → 200, same data
  Request 3: GET /api/user/9999 (as user A) → 200, user C's data
  Deterministic check: response.body.email matches user B's email ✓

Impact: 12,847 user records accessible (PII: email, phone, address)

PHANTOM thinks this is real because:
  ✓ Reproduced 3/3 times
  ✓ Cross-user data confirmed (field-level match)
  ✓ Not cached (cache-busted, different results per user)

PHANTOM might be wrong because:
  ? Data could be intentionally public (check API docs)
  ? Endpoint might be admin-only feature used by test account

What you should check:
  → Is /api/user/{id} documented as public? Open target.com/api/docs
  → Does the program consider user profiles public?

[A]pprove  [D]ismiss  [I]nvestigate more  [R]eport draft  [S]kip
> _
```

### 2.6 Report Generation

```bash
# Generate report for specific platform
phantom report --finding 2 --format hackerone
phantom report --finding 2 --format bugcrowd
phantom report --all --format pentest-pdf

# Output: ready-to-paste report with:
#   - Title, severity, CVSS
#   - Step-by-step reproduction (browser-based, not curl)
#   - Impact analysis
#   - Suggested fix
#   - All evidence attached
```

### 2.7 SNOW Dashboard Integration

SNOW dashboard (port 8778) provides visual interface for:

| Tab | Function |
|-----|----------|
| **Overview** | Campaign status, budget, findings count, agent activity |
| **Exploration Graph** | Interactive DAG visualization (existing from ARTEX) |
| **Finding Queue** | Card-based finding review with approve/dismiss buttons |
| **Hypotheses** | Live hypothesis generation stream with confidence |
| **Coverage Map** | Attack taxonomy heatmap — what's tested vs untested |
| **Agent Status** | Per-agent heartbeat, current intent, token usage |

**Mobile-responsive**: Finding review works from phone (Slack bot with approve/dismiss buttons as alternative notification channel).

---

## 3. Operational Modes

v2 hanya mendukung "full engagement." v3 mendukung 6 mode:

### Mode 1: Full Engagement (default)

```bash
phantom scan target.com --profile bug_bounty
```
Perception → Cognition → Guard → Execution → Verification → Report. Semua layer aktif.

### Mode 2: Investigate

```bash
phantom investigate --url "https://target.com/api/callback?url=test" \
  --note "URL parameter reflects, check SSRF"
```
Skip full recon. Start dari specific URL/behavior. PHANTOM investigasi deeply sekitar titik itu: related endpoints, parameter variations, chain opportunities.

### Mode 3: Recon Only

```bash
phantom recon target.com --output ./recon-results/
```
Hanya Layer 1 (Perception). Output: subdomain list, endpoint inventory, tech stack, API schema, attack surface map. Exportable as JSON/YAML.

### Mode 4: Chain Analysis

```bash
phantom chain --findings ./my-findings.json
# or
phantom chain --finding 7 --finding 12 --finding 15
```
Input existing findings (from manual testing atau previous engagement). PHANTOM evaluasi chain opportunities menggunakan Cognition + Knowledge layers.

### Mode 5: Coverage Analysis

```bash
phantom coverage --target target.com --existing ./my-findings.json
```
"Apa yang belum saya test?" Compare tested attack surface vs full taxonomy. Output: checklist prioritized by likelihood.

### Mode 6: Program Triage

```bash
phantom triage --programs ./my_programs.yaml
```
Watch Mode light: check semua program untuk perubahan (new endpoints, tech stack changes, recent CVEs for their stack). Output: "Program X changed frontend 2 days ago, 3 new endpoints. Focus here."

---

## 4. Integration & Interoperability

### 4.1 Import

```yaml
Input formats:
  Burp Suite:
    - Import Burp project file (.burp) → feed traffic to Perception
    - Import Burp XML export → endpoints + request/response pairs
    - Proxy mode: PHANTOM upstream of Burp (chain proxies)

  Recon tools:
    - subfinder JSON → skip subdomain enumeration
    - amass JSON → skip subdomain enumeration
    - httpx JSON → skip endpoint probing
    - nuclei JSON → skip known-vuln scanning (mark as "already tested")

  API specs:
    - OpenAPI/Swagger → skip API schema inference
    - Postman collections → import endpoints + auth config
    - HAR files → import browser traffic

  Findings:
    - JSON (PHANTOM format) → chain analysis input
    - SARIF → import existing scan results
```

### 4.2 Export

```yaml
Output formats:
  Reports:
    - HackerOne markdown (ready to paste)
    - Bugcrowd JSON
    - Intigriti format
    - Formal pentest report (PDF via Markdown → wkhtmltopdf)
    - SARIF 2.1.0 (CI/CD integration)

  Data:
    - CSV (findings list)
    - JSON (full engagement data)
    - Burp XML (request/response pairs, importable back into Burp)
    - Markdown (exploration graph summary)

  Exploration Graph:
    - JSON (full graph with nodes + edges)
    - DOT (Graphviz format)
    - SNOW dashboard URL (shareable within team)
```

### 4.3 Proxy & OOB Configuration

```yaml
# ~/.phantom/config.yaml
proxy:
  upstream: "http://127.0.0.1:8080"    # Route through Burp
  socks5: "socks5://127.0.0.1:1080"    # VPN/SOCKS proxy
  tls_verify: false                     # For Burp's self-signed cert

oob_server:
  type: "built-in"                      # or "burp-collaborator" or "custom"
  # Built-in: PHANTOM runs DNS+HTTP callback server on :8553/:8554
  burp_collaborator: "xxxxx.burpcollaborator.net"
  custom_dns: "oob.yourdomain.com"
  custom_http: "https://oob.yourdomain.com/callback"
```

---

## 5. Legal & Policy Framework

### 5.1 Engagement Legality Matrix

```
Engagement Type       │ PHANTOM Legal? │ Conditions
──────────────────────┼────────────────┼─────────────────────────────
Bug bounty (auto OK)  │ ✅ Yes         │ Program explicitly allows automated testing
Bug bounty (no auto)  │ ⚠️ Hybrid only │ PHANTOM generates plans, HUMAN executes requests
Authorized pentest    │ ✅ Yes         │ Written authorization from client
Red team (authorized) │ ✅ Yes         │ Written authorization + rules of engagement
AppSec review (own)   │ ✅ Yes         │ Testing your own application
CTF / Lab             │ ✅ Yes         │ No restrictions
Unauthorized          │ ❌ NEVER       │ PHANTOM refuses without scope + authorization
```

### 5.2 Bug Bounty "No Automated Testing" Programs

Banyak program (HackerOne, Bugcrowd) secara eksplisit melarang automated scanners. PHANTOM IS automated.

**Solusi: Hybrid Human-Execution Mode**

```bash
phantom scan target.com --profile bug_bounty_hybrid
```

Dalam mode ini:
1. PHANTOM generates hypotheses dan test plans (LLM reasoning)
2. PHANTOM menyiapkan requests tapi **TIDAK mengirim**
3. Human mereview test plan di SNOW/terminal
4. Human klik "execute" per request (atau batch)
5. Human's browser/Burp mengirim request (via Burp Repeater integration)
6. PHANTOM menganalisis responses

**Ini memenuhi "manual testing" requirement** — human initiates setiap request. PHANTOM hanya assist dengan reasoning.

### 5.3 Disclosure Policy

Jika PHANTOM digunakan dan nature-nya ditanyakan oleh program:
- **Jujur**: "I use an AI-assisted testing tool that helps generate hypotheses and analyze responses. All requests are manually initiated/reviewed."
- **TIDAK claim**: "This was 100% manual testing" jika menggunakan full-auto mode.

---

# PART II — ARCHITECTURE

## 6. Filosofi & Honest Positioning

### 6.1 Apa PHANTOM Sebenarnya

**PHANTOM adalah LLM-assisted pentesting supplement.**

Bukan "scanner killer." Bukan "pengganti manusia." Bukan "AI security researcher."

PHANTOM = pentester's assistant yang:
- Handle pekerjaan repetitif (recon, standard vuln checks)
- Suggest angles yang mungkin terlewat (hypothesis generation)
- Chain findings yang terpisah (chain discovery)
- Bekerja saat pentester tidur (overnight engagement)

### 6.2 Core Principles

**P1: Deterministic Where Possible, LLM Where Necessary.**
Standard vuln checks (SQLi boolean diff, XSS reflection, IDOR cross-user) → deterministic engine. Business logic reasoning, chain discovery, novel contexts → LLM.

**P2: Trust Through Verification.**
LLM generates hypotheses. Deterministic engine confirms. NEVER: LLM says "I found a vuln" → report.

**P3: Safety First.** PHANTOM tidak boleh merusak target.

**P4: Human-in-the-Loop by Default.** Fully autonomous hanya untuk lab/CTF.

**P5: Honest About Limits.** ~20-35% hypothesis precision. 6+ bulan knowledge graph warm-up. Model updates bisa break.

**P6: Measure Everything.** If you can't measure it, don't claim it.

### 6.3 What's Genuinely Novel

| Component | Novel? | Closest Prior Art |
|-----------|--------|-------------------|
| Exploration Graph as security reasoning tracker | **Yes** — unique combination of DAG + security domain | Voyager skill library, Graph-of-Thought |
| Automated vulnerability chain discovery | **Yes** — no published system does this systematically | Manual chain analysis by experts |
| Hypothesis-driven testing with falsification | **Partially** — paradigm shift from attack-driven | PentestGPT's planning (but no falsification) |
| Deterministic verification gate | **No** — engineering of Semgrep's confirmed/likely | Semgrep, CodeQL confidence levels |
| Guard/safety layer | **No** — standard access control | Burp scope, any proxy tool |
| Tiered LLM usage | **No** — standard cost optimization | Common pattern in LLM apps |
| Multi-agent architecture | **No** — well-studied | AutoGPT, CrewAI, etc. |
| Knowledge graph for security | **Partially** — structured + vector hybrid | ATT&CK framework (manual) |

**PHANTOM's real differentiators**: Exploration Graph + chain discovery + hypothesis-driven testing. Everything else is engineering of known concepts — necessary, but not novel.

---

## 7. Architecture Overview

```
┌────────────────────────────────────────────────────────────────┐
│                 Layer 5: ORCHESTRATION                          │
│  Campaign Manager • Watch Mode • Stealth • Priority Engine     │
├────────────────────────────────────────────────────────────────┤
│                 Layer 4: KNOWLEDGE                              │
│  Vulnerability KB (structured primary + vector secondary)       │
│  App Model Store • Chain Patterns • H1 Intelligence             │
├────────────────────────────────────────────────────────────────┤
│              Layer V: VERIFICATION                              │
│  Deterministic Confidence Scoring • Reproducibility Check       │
│  Per-Vuln-Class Verifiers • Chain-Aware Evaluation              │
├────────────────────────────────────────────────────────────────┤
│                 Layer 3: EXECUTION                              │
│  Deterministic Engines (known) + LLM-Guided (novel)            │
│  HTTP Engine • Browser • Payload Mutation • Protocol Engines    │
├────────────────────────────────────────────────────────────────┤
│              Layer G: GUARD                                     │
│  Scope Engine • Safety Layer • Rate Limiter • Ethical Ceiling   │
├────────────────────────────────────────────────────────────────┤
│                 Layer 2: COGNITION                              │
│  Hypothesis Engine (with feedback loop) • Exploration Graph     │
│  Planner • Defense Bypass • Context Manager                     │
├────────────────────────────────────────────────────────────────┤
│                 Layer 1: PERCEPTION                             │
│  State Mapper • API Inferencer • Fingerprinter • Logic Extract  │
└────────────────────────────────────────────────────────────────┘
            ▲                                      │
            │    PostgreSQL + pgvector              │
            └──────────────────────────────────────┘
```

**Key architectural decision (v3)**: Phase 0.5-1 runs as **monolith** (goroutines + PostgreSQL, like ARTEX). NATS introduced in Phase 2+ for horizontal scaling only. See Section 17 for justification.

---

## 8. Layer 1: PERCEPTION

Sama seperti v2 (State Machine Mapper, API Schema Inferencer, Deep Fingerprinter, Business Logic Extractor, Frontend Intelligence) plus Recon Quality Gate. Tidak diulang di sini — refer to v2 Section 3.

**v3 addition**: Perception output stored in `app_models` table (Section 22). Perception publishes `PerceptionComplete` event (Section 20).

---

## 9. Layer 2: COGNITION

### 9.1 Hypothesis Engine (Rewritten)

**v2 problem**: One-shot generation, no learning.
**v3 solution**: Feedback loop + precision/recall metrics.

**Generation (sama seperti v2)**: Setiap hypothesis harus punya grounding, falsification, test plan. Tapi ditambah:

```json
{
  "id": "H-042",
  "vulnerability_class": "IDOR",
  "target_endpoint": "GET /api/user/{id}",
  "grounding": {
    "evidence": ["Endpoint accepts integer ID (observed)"],
    "assumptions": ["Authorization is per-request (UNVERIFIED)"]
  },
  "test_plan": { "steps": [...], "false_positive_checks": [...] },
  "falsification": "If 403, hypothesis is FALSE",
  "scanner_equivalent": true
}
```

**New field `scanner_equivalent`**: Apakah hypothesis ini bisa dijawab oleh deterministic scanner? Jika `true` → route ke deterministic engine (skip LLM analysis of response). Jika `false` → route ke LLM-assisted analysis.

**Hypothesis Feedback Loop (NEW):**

```
After each engagement:

1. COLLECT: all hypotheses with outcomes (verified/dismissed/inconclusive)

2. CLUSTER dismissed hypotheses by failure reason:
   - "Endpoint authorized correctly" → record (IDOR, endpoint_pattern, FAIL)
   - "Response was cached" → record (cache_related, endpoint, FAIL)
   - "Data was public by design" → record (public_data, endpoint, FAIL)

3. EXTRACT anti-patterns:
   - "IDOR hypothesis on /api/public/* endpoints: 95% dismissal rate"
   - "SQLi hypothesis on JSON-only endpoints: 88% dismissal rate"
   - "SSRF hypothesis on endpoints without URL parameters: 92% dismissal rate"

4. INJECT into future prompts as negative examples:
   "Do NOT hypothesize IDOR on endpoints matching /api/public/*
    (historical dismissal rate: 95%, N=47 observations)"

5. TRACK metrics:
   hypothesis_precision = verified / tested
   hypothesis_recall = verified / known_vulns (from benchmarks)
   hypothesis_novelty = non_scanner_equivalent / total
```

**Expected performance trajectory:**
```
Month 1-3:  precision ~15-20%, recall unknown, novelty ~10%
Month 4-6:  precision ~25-30% (anti-patterns reduce false leads)
Month 7-12: precision ~30-40% (KB informs better targeting)
Year 2+:    precision ~35-45% (engagement data accumulates)
```

**PentestGPT baseline** (Deng et al., 2023): LLM-guided task completion ~72% on HackTheBox, with frequent hallucination of non-existent services. PHANTOM targets similar completion rate with lower hallucination via deterministic verification.

### 9.2 Context Manager

**Decision made (v3)**: Rule-based for Level 0, embedding similarity for Level 1 RAG.

```
Level 0 — Always In Context (~10K tokens): [RULE-BASED]
  Rule: Include current hypothesis + its target endpoint + parent/child graph nodes.
  Implementation: SQL query on exploration_nodes WHERE connected to current intent.

Level 1 — Retrieved On Demand (~20K tokens): [EMBEDDING SIMILARITY]
  Rule: Embed hypothesis text, retrieve top-K similar techniques from KB.
  Implementation: pgvector cosine distance on kb_techniques.embedding.
  Embedding model: Nomic Embed v1.5 (768 dims, open-source, self-hostable).
  Fallback: structured SQL query if vector retrieval returns <3 results.

Level 2 — Compressed Summary (~5K tokens): [RULE-BASED]
  Rule: ARTEX cold compression on API schema + graph overview.
  Implementation: Reuse agent/coldgraph.go compression.

Level 3 — DB Query Only:
  Rule: Full traffic logs, complete response bodies, historical data.
  Implementation: Query on demand, never in LLM context.
```

**Token counting**: Use `tiktoken` (cl100k_base tokenizer) for estimation before call. Count BEFORE sending, not after. Reuse ARTEX's existing `window` field on workers and compaction mechanism (`agent/compaction.go`).

### 9.3 Exploration Graph

Sama seperti v2, with concrete additions:

```sql
-- v3 additions to existing ARTEX schema
ALTER TABLE exploration_nodes ADD COLUMN dedup_key TEXT;
ALTER TABLE exploration_nodes ADD COLUMN version INT NOT NULL DEFAULT 1;
CREATE UNIQUE INDEX idx_nodes_dedup
  ON exploration_nodes(exploration_id, kind, dedup_key)
  WHERE dedup_key IS NOT NULL;

-- Conflict edges
-- edge type 'conflicts' added to existing edge types
```

Optimistic concurrency: existing `CompareAndSetIntentState` in `db/exploration.go:363` extended to cover node updates via `version` column.

### 9.4 Single-Agent vs Multi-Agent

**v2 assumed** multi-agent was superior. **v3 decision**: validate empirically.

**Phase 0.5**: Single agent with tool access (like ARTEX current model). Goroutines, no NATS.

**Phase 1**: Run comparison experiment — single-agent vs multi-agent on same Tier 2 benchmarks. Measure: time-to-finding, finding quality, token cost, false positive rate.

**If multi-agent wins**: Phase 2 introduces specialized agents with NATS.
**If single-agent comparable**: Stay single-agent, avoid coordination overhead.

**Rationale** (from AI security research literature):
- Bottleneck is target rate limit (30 req/min), not LLM throughput
- Park et al. (2023): agent specialization degrades on cross-cutting tasks
- Huang et al. (2024): single-agent-with-tools competitive on many benchmarks
- ARTEX already works as single-agent with goroutines

---

## 10. Layer G: GUARD

Sama seperti v2 (Scope Engine, Safety Layer, Destructive Filter, Rate Limiter). Key implementation detail added:

### 10.1 Enforcement Point (v3 clarification)

```go
// Guard is an HTTP client wrapper. ALL requests go through it.
type GuardedClient struct {
    inner   *http.Client
    scope   *ScopeEngine
    safety  *SafetyClassifier
    limiter *RateLimiter
    log     *DecisionLog
}

func (c *GuardedClient) Do(req *http.Request) (*http.Response, error) {
    // 1. Scope check
    if err := c.scope.Check(req.URL); err != nil {
        c.log.Record("scope_blocked", req)
        return nil, fmt.Errorf("%w: %s", ErrOutOfScope, req.URL.Host)
    }

    // 2. Safety classification
    class := c.safety.Classify(req)
    switch class {
    case FORBIDDEN:
        c.log.Record("forbidden", req)
        return nil, ErrForbidden
    case DANGEROUS:
        // Route to human approval via intercept (reuse ARTEX's intercept system)
        approved, err := c.requestApproval(req)
        if err != nil || !approved {
            return nil, ErrApprovalDenied
        }
    }

    // 3. Rate limit
    c.limiter.Wait(req.URL.Host)

    // 4. Send
    return c.inner.Do(req)
}

// CRITICAL: Intercept redirects before following
func newGuardedClient(scope *ScopeEngine, ...) *GuardedClient {
    inner := &http.Client{
        CheckRedirect: func(req *http.Request, via []*http.Request) error {
            if err := scope.Check(req.URL); err != nil {
                return err // stop redirect to out-of-scope domain
            }
            if len(via) >= 10 {
                return errors.New("too many redirects")
            }
            return nil
        },
    }
    return &GuardedClient{inner: inner, scope: scope, ...}
}
```

### 10.2 DNS Rebinding / IP Pinning (added per cross-expert review C5)

`ScopeChecker.Check(url)` validates hostname only. This is insufficient:
a target can serve a redirect to `attacker.com` which DNS-resolves to an
in-scope IP, then rebinds to an internal out-of-scope IP after the check passes.

```go
// ScopeEngine now resolves AND pins IP addresses, not just hostname.
type ScopeEngine struct {
    targets  []ScopeTarget
    pinned   map[string][]net.IP  // hostname → resolved IPs (pinned at first resolution)
    mu       sync.RWMutex
    resolver *net.Resolver
}

// Check validates both hostname AND resolved IP against scope.
func (s *ScopeEngine) Check(u *url.URL) error {
    // 1. Hostname check (existing behavior)
    if !s.hostInScope(u.Hostname()) {
        return ErrOutOfScope
    }

    // 2. Resolve and pin IP
    ips, err := s.resolveAndPin(u.Hostname())
    if err != nil {
        return fmt.Errorf("phantom: DNS resolution failed for %s: %w", u.Hostname(), err)
    }

    // 3. Verify ALL resolved IPs are in scope
    for _, ip := range ips {
        if s.isPrivateIP(ip) && !s.explicitlyAllowed(ip) {
            return fmt.Errorf("%w: DNS resolved to private IP %s", ErrOutOfScope, ip)
        }
        if !s.ipInScope(ip) {
            return fmt.Errorf("%w: DNS resolved to out-of-scope IP %s", ErrOutOfScope, ip)
        }
    }
    return nil
}

// resolveAndPin resolves once and pins the result.
// Subsequent checks use the pinned IP — prevents rebinding mid-request.
func (s *ScopeEngine) resolveAndPin(host string) ([]net.IP, error) {
    s.mu.RLock()
    if pinned, ok := s.pinned[host]; ok {
        s.mu.RUnlock()
        return pinned, nil
    }
    s.mu.RUnlock()

    ips, err := s.resolver.LookupIPAddr(context.Background(), host)
    if err != nil {
        return nil, err
    }
    resolved := make([]net.IP, len(ips))
    for i, ip := range ips {
        resolved[i] = ip.IP
    }

    s.mu.Lock()
    s.pinned[host] = resolved
    s.mu.Unlock()
    return resolved, nil
}

// isPrivateIP checks RFC 1918, RFC 4193, loopback, link-local, etc.
func (s *ScopeEngine) isPrivateIP(ip net.IP) bool {
    return ip.IsLoopback() || ip.IsPrivate() || ip.IsLinkLocalUnicast() ||
        ip.IsLinkLocalMulticast() || ip.IsInterfaceLocalMulticast()
}
```

**GuardedClient custom dialer** pins the connection to the resolved IP:

```go
// Force http.Client to use pinned IP, preventing DNS rebinding at connection time.
func (g *GuardedClient) pinnedDialContext(ctx context.Context, network, addr string) (net.Conn, error) {
    host, port, _ := net.SplitHostPort(addr)
    ips, err := g.scope.resolveAndPin(host)
    if err != nil || len(ips) == 0 {
        return nil, fmt.Errorf("phantom: no pinned IP for %s", host)
    }
    // Connect to pinned IP, not re-resolved DNS
    pinnedAddr := net.JoinHostPort(ips[0].String(), port)
    return (&net.Dialer{}).DialContext(ctx, network, pinnedAddr)
}
```

### 10.3 Browser-Level Scope Enforcement (added per cross-expert review C4)

GuardedClient wraps `*http.Client`. Playwright uses Chromium's own network
stack, bypassing the Guard Layer entirely. XSS verification, JS-rendered
content crawling, and screenshot capture all use Playwright.

```go
// BrowserGuard intercepts Playwright network requests via CDP.
// Chromium's DevTools Protocol provides request interception at the
// network layer, BEFORE the browser sends the request.
type BrowserGuard struct {
    scope  *ScopeEngine
    broker MessageBroker
}

// InstallOnPage installs request interception on a Playwright page.
// Uses CDP Fetch.enable to intercept all network requests.
func (bg *BrowserGuard) InstallOnPage(page playwright.Page) error {
    // Enable CDP request interception
    return page.Route("**/*", func(route playwright.Route) {
        req := route.Request()
        u, err := url.Parse(req.URL())
        if err != nil {
            route.Abort("blockedbyclient")
            return
        }

        // Check URL + resolved IP against scope (same ScopeEngine as GuardedClient)
        if err := bg.scope.Check(u); err != nil {
            bg.broker.Publish(context.Background(), "scope.violation", Event{
                Type:    "scope.violation",
                Payload: json.RawMessage(fmt.Sprintf(
                    `{"source":"playwright","url":%q,"error":%q}`,
                    req.URL(), err.Error())),
            })
            route.Abort("blockedbyclient")
            return
        }

        route.Continue()
    })
}

// Playwright pages MUST have BrowserGuard installed before any navigation.
// Dealbreaker #16: "No request to any URL leaves PHANTOM without scope check."
// This includes browser-originated requests.
```

**Scope config storage**: `engagements.scope_yaml` column in PostgreSQL. Loaded at engagement start, cached in-memory with 60s TTL refresh. Mid-engagement scope changes propagated instantly via PostgreSQL LISTEN/NOTIFY (replaces polling for scope narrowing).

**DANGEROUS approval flow**: Reuse ARTEX's existing intercept system (`intercept/intercept.go`, `/api/intercept/pending/{id}/decide`). Human approves via SNOW dashboard or CLI.

### 10.4 Authentication Model: Cookie Injection (added per auth cross-expert review R2)

**Decision (9/9 expert consensus)**: PHANTOM does NOT handle SSO/OAuth login flows.
The human pentester logs in via their own browser and injects fresh cookies into PHANTOM.
This is the standard industry model (Burp Suite, ZAP, Caido all work this way).

**Impact on Guard Layer**: None. GuardedClient, BrowserGuard, and ScopeEngine require
**zero modification** for authenticated testing. All scope checks remain strict.

**Auth injection path**: `InjectAuth()` is the primary and only auth injection path.
Go's `http.CookieJar` on `GuardedClient.inner` is NOT used directly for PHANTOM
cookies — `InjectAuth()` adds cookies to individual requests after scope validation
(Dealbreaker #21). Using `http.CookieJar` would bypass the scope check. The CookieJar
remains on the client for handling target-set cookies during the engagement.

```go
// Cookie injection — no Guard Layer changes needed.
// SessionStore manages cookies per-role, injects via CookieJar.
func (ss *SessionStore) InjectAuth(req *http.Request, role string) error {
    // SHOULD FIX (E4): check cookie validity BEFORE injection — close race window
    // to zero. Don't rely only on tokenReaper's 30s sweep.
    if !ss.IsValid(req.Context(), role) {
        return fmt.Errorf("%w: session expired for role %s", ErrSessionExpired, role)
    }
    cookies, err := ss.Get(req.Context(), role)
    if err != nil {
        return err
    }
    // Dealbreaker #21: cookie ONLY injected to target scope domains
    if !ss.scope.hostInScope(req.URL.Hostname()) {
        return fmt.Errorf("%w: cookie injection blocked for %s", ErrOutOfScope, req.URL.Host)
    }
    for _, c := range cookies {
        req.AddCookie(c)
    }
    return nil
}
```

**Cookie scope restriction (Dealbreaker #21)**: SSO cookies (e.g., from `iam.pln.co.id`)
may be valid for multiple apps. PHANTOM MUST restrict cookie injection to domains within
`scope.targets[]` only. This prevents accidental testing of out-of-scope apps that share
the same SSO provider.

**Redirect cookie stripping (V3.1 R3)**: Go's `http.Client` carries the original
request's cookies through redirect hops. A malicious in-scope server could redirect
to an attacker-controlled subdomain, leaking cookies. `GuardedClient` MUST strip
cookies on each redirect hop and re-inject only if the destination remains in scope:

```go
client := &http.Client{
    CheckRedirect: func(req *http.Request, via []*http.Request) error {
        // Strip all cookies from redirect request
        req.Header.Del("Cookie")
        // Re-inject only if destination is still in scope
        if ss.scope.hostInScope(req.URL.Hostname()) {
            ss.InjectAuth(req, currentRole)
        }
        if len(via) >= 10 {
            return errors.New("too many redirects")
        }
        return nil
    },
}
```

**What is explicitly NOT in Phase 0.25**:
- `auth_providers` whitelist in ScopeEngine (deferred to Phase 0.5)
- Bearer token / custom header injection via `Authorization: Bearer <token>` (deferred to Phase 0.5 — many APIs use tokens, not cookies; `InjectAuth()` will gain a `HeaderMode` that injects headers instead of cookies)
- BrowserGuard auth passthrough mode (deferred to Phase 0.75)
- GuardedClient SSO redirect detection (deferred to Phase 0.75)
- Playwright login recorder (deferred to Phase 0.75)
- Automated MFA/TOTP handling (deferred to Phase 0.75)

**WebSocket auth**: For WebSocket connections, `InjectAuth()` adds cookies to the
initial HTTP upgrade request. No special handling needed — WebSocket auth is
cookie-based at the handshake layer, same as regular HTTP.

---

## 11. Layer 3: EXECUTION

### 11.1 Hybrid Deterministic + LLM Architecture (KEY v3 CHANGE)

v2 used LLM for everything. v3 splits:

```
DETERMINISTIC PATH (no LLM, fast, cheap):
  For vuln classes with known test patterns:
  ├── IDOR: 3-request verification protocol (Section 12)
  ├── SQLi: boolean differential + time-based + error-based
  ├── XSS reflection: check payload in response + Playwright execution
  ├── SSRF: OOB callback detection
  ├── Open redirect: redirect target validation
  ├── CSRF: token absence check
  ├── Security header: header presence/absence check
  └── Info disclosure: regex pattern matching

LLM-GUIDED PATH (LLM decides, engine executes):
  For vuln classes requiring understanding:
  ├── Business logic flaws: LLM analyzes workflow, suggests manipulation
  ├── Chain discovery: LLM connects disparate findings
  ├── Auth bypass: LLM reasons about auth flow
  ├── Race conditions: LLM identifies race-eligible operations
  ├── Novel contexts: LLM recognizes vuln patterns in unexpected places
  └── WAF bypass strategy: LLM selects mutation strategy

RATIO IS DYNAMIC PER-TARGET (updated per cross-expert review C8):
  Baseline estimate: ~60% deterministic, ~40% LLM-guided
  Actual ratio emerges from scanner_equivalent classification per hypothesis:
    - Legacy PHP app (many known vuln patterns): ~90% deterministic, ~10% LLM
    - Modern SPA (heavy business logic):         ~30% deterministic, ~70% LLM
    - Standard web app:                           ~60% deterministic, ~40% LLM
  The scanner_equivalent flag on each hypothesis IS the mechanism —
  the ratio is an emergent property, not a preset.
LLM cost reduction from v2: ~40% (baseline; actual varies per target)
```

### 11.2 Guided Payload Mutation Engine

```go
type MutationStrategy int
const (
    EncodeURL MutationStrategy = iota
    EncodeDouble
    EncodeUnicode
    EncodeHTML
    CaseMutation
    CommentInject
    WhitespaceVariation
    FunctionSubstitution
    ContextEscapeReentry
)

type MutationEngine struct {
    basePayloads map[string][]string  // vuln_class → base payloads
}

// LLM selects strategy + parameters. Engine generates payloads deterministically.
func (e *MutationEngine) Apply(base string, strategy MutationStrategy, params map[string]string) []string {
    switch strategy {
    case EncodeURL:
        return []string{url.QueryEscape(base)}
    case EncodeDouble:
        return []string{url.QueryEscape(url.QueryEscape(base))}
    case CaseMutation:
        return e.generateCaseMutations(base) // e.g., SeLeCt, SELECT, select
    case CommentInject:
        return e.injectComments(base, params["comment_style"]) // SQL: /**/, HTML: <!---->
    // ... etc
    }
}
```

**LLM input**: WAF fingerprint + previous block reason + filter pattern.
**LLM output**: `{"strategy": "CommentInject", "params": {"comment_style": "sql_inline"}}`.
**Engine**: Applies deterministically. No LLM in payload generation itself.

### 11.3 Other Engines

Attack taxonomy (v2 Section 10), HTTP Desync, Cache Analysis, Deserialization, Timing Side-Channel, Subdomain Takeover, Report Engine — sama seperti v2. Not repeated here.

**v3 addition to Report Engine**: Anti-pattern check via H1 Intelligence before submission.

---

## 12. Layer V: VERIFICATION (Rewritten)

### 12.1 Deterministic Confidence Scoring (KEY v3 CHANGE)

**v2 problem**: LLM-generated confidence scores are uncalibrated. A model saying "0.90" might mean 55% real accuracy.

**v3 solution**: Confidence computed by deterministic function, NOT LLM.

```go
type VerificationResult struct {
    FindingID           int64
    ReproducibilityScore float64  // 0.0-1.0: successful_replays / total_replays
    DeterministicPassed  bool     // per-vuln-class deterministic check
    FPChecksPassed       int      // how many false-positive checks passed
    FPChecksTotal        int      // how many false-positive checks run
    MultiSignalCount     int      // number of independent confirming signals
    RequiredSignals      int      // minimum signals for this vuln class
}

func ComputeConfidence(v VerificationResult) float64 {
    // Deterministic formula — NO LLM involved
    score := 0.0

    // Reproducibility (weight: 0.30)
    score += 0.30 * v.ReproducibilityScore

    // Deterministic check (weight: 0.35)
    if v.DeterministicPassed {
        score += 0.35
    }

    // False positive elimination (weight: 0.15)
    if v.FPChecksTotal > 0 {
        score += 0.15 * (float64(v.FPChecksPassed) / float64(v.FPChecksTotal))
    }

    // Multi-signal confirmation (weight: 0.20)
    if v.RequiredSignals > 0 {
        ratio := float64(v.MultiSignalCount) / float64(v.RequiredSignals)
        if ratio > 1.0 { ratio = 1.0 }
        score += 0.20 * ratio
    }

    return score
}
```

**Weights learned from Tier 2 benchmark data** (Platt scaling on Juice Shop + DVWA + WebGoat results). Recalibrated quarterly.

> **SINGLE SOURCE OF TRUTH**: This `ComputeConfidence` function is the canonical confidence formula for PHANTOM. All other representations (Design System V3 API examples, DB schema comments, TUI mockups) MUST reference these exact 4 factors with these exact weights. Any discrepancy is a bug in that document, not an alternative formula.

### 12.2 Per-Vulnerability-Class Verifiers

Setiap vuln class punya verifier spesifik:

**IDOR Verifier (3-request protocol):**
```
1. As user_A: GET /api/user/{A_ID} → response_A_own
2. As user_B: GET /api/user/{B_ID} → response_B_own
3. As user_A: GET /api/user/{B_ID} → response_A_accessing_B

Deterministic check:
  PASS if: field_level_diff(response_A_accessing_B, response_B_own) < threshold
       AND field_level_diff(response_A_accessing_B, response_A_own) > threshold

Requires: TestAccounts config with at least 2 accounts.
```

**SQLi Verifier (multi-method):**
```
Boolean differential:
  1. Send: param=1 AND 1=1 → response_true
  2. Send: param=1 AND 1=2 → response_false
  3. PASS if: response_true ≠ response_false (status code OR body length OR content diff)

Time-based:
  1. Send: param=1; WAITFOR DELAY '0:0:5' (or SLEEP(5))
  2. Measure response time
  3. PASS if: response_time > 4.5s (with 3 trials, median)

Need 2 of 3 methods (boolean, time, error) to PASS.
```

**XSS Verifier:**
```
1. Send payload (reflected/stored context-appropriate)
2. Check source: payload appears in response body
3. Check execution: Playwright renders page, page.evaluate checks for DOM changes
4. PASS if: source reflection confirmed AND browser execution confirmed
```

**SSRF Verifier:**
```
1. Send URL pointing to OOB callback server
2. Wait 10s for callback
3. PASS if: callback received with matching token
4. If blind (no response content): PASS requires OOB callback only
```

**Race Condition Verifier (special case — updated per cross-expert review C10):**

Two modes. Light-touch is the default for real targets; full mode for lab/CTF only.

```
LIGHT-TOUCH MODE (default for bug bounty / pentest):
1. Send 5-10 concurrent requests (safe for production targets)
2. Check for anomalous outcomes (duplicate transactions, inconsistent state)
3. Confidence based on STATISTICAL evidence:
   anomaly_rate = anomalous_outcomes / total_attempts
   PASS if: anomaly_rate > 10% (lower statistical power accepted)
4. If anomaly detected: flag for MANUAL VERIFICATION, do NOT auto-confirm
5. Finding tagged: needs_manual_race_verification = true
6. Cognitive forcing: "Anomaly detected with limited sample. Retest with
   higher concurrency in a maintenance window to confirm."

FULL MODE (lab/CTF targets only, requires scope flag: allow_full_race_test):
1. Send 50 concurrent requests (turbo-intruder style)
2. Check for anomalous outcomes (duplicate transactions, inconsistent state)
3. Confidence based on STATISTICAL evidence:
   anomaly_rate = anomalous_outcomes / total_attempts
   PASS if: anomaly_rate > 5% (statistically significant, p < 0.05)
4. Single occurrence is NOT enough — need statistical significance.
```

Mode selection is automatic based on scope YAML:
```yaml
# In scope definition:
targets:
  - host: "*.target.com"
    allow_full_race_test: false  # default: light-touch only
  - host: "juice-shop.local"
    allow_full_race_test: true   # lab target: full mode OK
```

**Business Logic Verifier (LLM-assisted, special case):**
```
Business logic flaws have no deterministic check template.
1. LLM describes expected behavior vs observed behavior
2. Human reviews the difference
3. Confidence capped at 0.75 (LIKELY) without human confirmation
4. Human click → upgrade to VERIFIED
```

### 12.3 Per-Engagement-Type Thresholds

```
Engagement Type        │ Auto-Report │ Human Review │ Dismiss
───────────────────────┼─────────────┼──────────────┼─────────
Bug bounty             │   ≥ 0.85    │  0.55 - 0.84 │  < 0.55
Bug bounty (live event)│   ≥ 0.80    │  0.50 - 0.79 │  < 0.50
Pentest (formal)       │   ≥ 0.90    │  0.60 - 0.89 │  < 0.60
Red team               │   ≥ 0.95    │  0.70 - 0.94 │  < 0.70
AppSec review          │   ≥ 0.85    │  0.50 - 0.84 │  < 0.50
```

**Bug bounty gets lower threshold** karena cost of false positive = reputation (recoverable), tapi cost of missed finding = $0 dan possible duplicate.

### 12.4 Chain-Aware Evaluation (KEY v3 FIX)

**v2 problem**: Verification gate evaluasi finding terpisah. Open redirect alone → dismissed as "informational." Tapi open redirect + OAuth = critical chain.

**v3 solution**: Chain evaluation BEFORE individual dismissal.

```
Finding enters Verification:
  1. Compute individual confidence (deterministic scoring)
  2. IF confidence < dismiss_threshold:
     → BEFORE dismissing, run Chain Check:
       Query KB: "Can this finding class chain with any existing finding?"
       If potential chain found → hold finding as "chain_candidate"
       If no chain potential → dismiss
  3. Chain candidates stay alive until:
     → Chain confirmed (both components verified in context) → promote
     → Engagement ends with no chain partner → dismiss with reason
     → 24h timeout → dismiss with reason
```

---

## 13. Layer 4: KNOWLEDGE

### 13.1 Retrieval Architecture (Rewritten)

**v2**: Vector-first. **v3**: Structured query PRIMARY, vector SECONDARY.

```
Retrieval pipeline:

1. STRUCTURED QUERY (primary):
   SELECT * FROM kb_techniques t
   JOIN kb_stack_susceptibility s ON t.id = s.technique_id
   WHERE s.stack_pattern @> '{"framework": "Laravel", "version_gte": "10.0"}'
   AND t.vuln_class = 'IDOR'
   ORDER BY s.success_rate DESC
   LIMIT 10;

2. IF structured returns < 3 results:
   VECTOR SEARCH (secondary):
   SELECT * FROM kb_techniques
   WHERE embedding <=> $hypothesis_embedding < 0.3
   AND vuln_class = ANY($candidate_classes)
   ORDER BY embedding <=> $hypothesis_embedding
   LIMIT 10;

3. MERGE + DEDUPLICATE results

4. RERANKER (optional, small LLM):
   Only if merged results > 15.
   Pick top-K most relevant to current hypothesis.
```

**Embedding model**: Nomic Embed v1.5 (768 dims, open-source, self-hostable). NOT OpenAI ada.

```sql
-- Updated schema
ALTER TABLE kb_techniques ALTER COLUMN embedding TYPE vector(768);
```

**Technique staleness tracking:**
```sql
ALTER TABLE kb_stack_susceptibility ADD COLUMN staleness_score FLOAT
  GENERATED ALWAYS AS (
    EXTRACT(EPOCH FROM (now() - last_tested)) / 7776000.0  -- 90 days
  ) STORED;

-- Auto-flag stale entries
CREATE VIEW kb_stale_techniques AS
  SELECT * FROM kb_stack_susceptibility WHERE staleness_score > 1.0;
```

### 13.2 Knowledge Graph Seed Data Program (NEW)

**v2 problem**: KB starts empty. 6+ bulan sampai useful.

**v3 solution**: Pre-seed sebelum Phase 0.5.

```
Seed Data Sources (2-4 minggu project):

1. OWASP Testing Guide → ~200 techniques
   Parse: testing methodology → kb_techniques entries
   Effort: 1 week (semi-automated)

2. CWE + CAPEC → ~300 condition-technique mappings
   Parse: CWE weakness → condition, CAPEC attack pattern → technique
   Effort: 1 week (scripted)

3. PortSwigger Research → ~100 advanced techniques
   Parse: web security academy labs → detection + exploitation steps
   Effort: 1 week (manual curation)

4. H1 Intelligence (12,600 reports) → success_rate seeding
   Parse: existing h1-intel.py data → kb_stack_susceptibility entries
   Effort: 3 days (scripted from existing data)

5. ARTEX engagement history → whatever exists
   Parse: exploration_nodes findings → initial technique observations
   Effort: 2 days (database migration)

Post-seed state: ~400 techniques, ~300 conditions, ~200 stack_susceptibility entries.
Not great. But much better than zero.
```

---

## 14. Layer 5: ORCHESTRATION

Sama seperti v2 (engagement profiles, stealth profiles, Watch Mode, priority engine). Key change:

**Watch Mode is EVENT-DRIVEN** (not 24/7 scanning):
```
Triggers: deploy detection, advisory alert, weekly spot check, manual.
Budget: monthly cap on tokens and HTTP requests.
```

---

## 15. Human Collaboration Model (Rewritten)

### 15.1 Trust Graduation Model (NEW)

**v2 problem**: 3 abstract modes. No concept of trust building over time.
**v3 problem addressed**: Automation paradox (Bainbridge, 1983).

```
Level 1 — VERIFICATION MODE (first 30 days):
  • ALL findings shown for human review
  • PHANTOM tracks: human accept/reject decisions
  • Builds per-user calibration curve:
    "Of findings at deterministic confidence ≥0.85, user approved 92%"
  • PHANTOM NEVER auto-reports

Level 2 — ASSISTED MODE (after calibration):
  • Auto-approve findings where:
    - Deterministic confidence ≥ engagement threshold
    - AND user historically accepts this confidence level
  • ALL findings still held before SUBMISSION to platform
  • User clicks "submit bundle" for batch submission
  • PHANTOM prepares report drafts

Level 3 — DELEGATED MODE (explicit opt-in):
  • Auto-draft reports for findings ≥ VERIFIED threshold
  • User reviews report text, clicks submit
  • PHANTOM NEVER auto-submits to any platform
  • "Submit" is ALWAYS a human action

Level 4 — FULL AUTO (lab/CTF only):
  • PHANTOM operates independently
  • Only for: non-production, authorized test labs, CTF
  • All safety constraints still apply
```

### 15.2 Automation Paradox Mitigations

Based on Bainbridge (1983) "Ironies of Automation":

**Problem**: Semakin reliable automation → semakin degraded human reviewer → rubber-stamping → false trust catastrophe.

**Mitigations:**

1. **Adversarial canaries**: Periodically inject known false positives into approval queue WITHOUT telling the human. Track catch rate. If <70% → alert + auto-downgrade to Level 1.

2. **Cognitive forcing**: Never show confidence number alone. Always show:
   - WHY PHANTOM thinks this is real (evidence list)
   - WHY it MIGHT be false positive (alternative explanations)
   - WHAT the human should check (specific actions)

3. **Review session limits**: Max 20 findings per review session without break. Queue enforces this.

4. **Skill maintenance**: Monthly: run human against Tier 3 benchmark WITHOUT PHANTOM. Compare human-only vs PHANTOM-assisted. If human-only degrades → alert.

---

# PART III — IMPLEMENTATION

## 16. Hybrid Architecture: Deterministic + LLM

The core architectural decision of v3:

```
┌───────────────────────────────────────────────────────┐
│                    Hypothesis Engine                    │
│              (LLM: generates hypotheses)                │
│                         │                               │
│            ┌────────────┴────────────┐                 │
│            ▼                         ▼                  │
│   scanner_equivalent: true    scanner_equivalent: false │
│            │                         │                  │
│            ▼                         ▼                  │
│   ┌────────────────┐    ┌──────────────────────┐       │
│   │ DETERMINISTIC  │    │    LLM-GUIDED        │       │
│   │   ENGINE       │    │    ANALYSIS          │       │
│   │                │    │                      │       │
│   │ SQLi boolean   │    │ Business logic       │       │
│   │ IDOR 3-req     │    │ Chain reasoning      │       │
│   │ XSS reflect    │    │ Novel context        │       │
│   │ SSRF OOB       │    │ Auth flow analysis   │       │
│   │ Header check   │    │ WAF bypass strategy  │       │
│   │ Redirect check │    │ Race identification  │       │
│   │                │    │                      │       │
│   │ Cost: $0       │    │ Cost: $0.01-0.10/    │       │
│   │ Latency: <1s   │    │ Latency: 2-10s       │       │
│   └────────┬───────┘    └──────────┬───────────┘       │
│            │                       │                    │
│            └───────────┬───────────┘                    │
│                        ▼                                │
│               VERIFICATION GATE                         │
│        (always deterministic scoring)                   │
└───────────────────────────────────────────────────────┘
```

**Expected split**: Dynamic per-target (~60/40 baseline). Ratio emerges from `scanner_equivalent` classification — not a global preset. See §11.1.
**Cost impact**: ~40% reduction from v2's all-LLM approach (baseline; varies per target type).

---

## 17. Component Lifecycle & Boot Sequence

### 17.1 Architecture Decision: Monolith First

**Phase 0.5-1**: Monolith. Single binary. Goroutines for concurrency. PostgreSQL for state.

**Rationale**:
- ARTEX is already monolithic with goroutines
- NATS adds complexity without proven benefit at this scale
- Target rate limit (30 req/min) is the bottleneck, not agent parallelism
- Debugging distributed systems is 10x harder
- If single-agent proves comparable to multi-agent (Section 9.4), NATS is never needed

**Phase 2+**: If multi-agent proves superior, introduce NATS for agent-to-agent communication. Monolith becomes the "orchestrator" process.

### 17.2 Boot Sequence

```
phantom scan target.com --profile bug_bounty

Boot:
  1. Load config (~/.phantom/config.yaml + CLI flags)
  2. Validate: API key present, scope defined, profile valid
  3. Connect PostgreSQL (reuse ARTEX's db.Open())
  4. Run migrations (create/update tables)
  5. Initialize Evidence Store (create evidence/{campaign_id}/ directory)
  6. Initialize LLM Pool (validate keys, test connectivity, set tier routing)
  7. Initialize GuardedClient (load scope, safety rules, rate limiter)
  8. Create Campaign record in DB (status: 'configuring')
  9. Start SNOW dashboard (port 8778, goroutine)
  10. Campaign status → 'running'

Perception Phase:
  11. Start Perception engines (goroutines, concurrently):
      - State Machine Mapper
      - API Schema Inferencer (needs HTTP traffic)
      - Deep Fingerprinter
      - Frontend Intelligence (needs Playwright)
  12. Wait for Perception completion (or 30 min timeout)
  13. Run Recon Quality Gate
  14. Write app_model to DB
  15. Publish PerceptionComplete event

Cognition/Execution Loop:
  16. Planner reads app_model → generates initial hypotheses
  17. For each hypothesis:
      a. Guard gate (scope + safety check)
      b. Route: deterministic or LLM-guided
      c. Execute test
      d. Verification gate
      e. If verified: write finding, trigger chain check
      f. If dismissed: record in graph with reason
  18. Planner generates next round of hypotheses (informed by results)
  19. Repeat 17-18 until: budget exhausted OR no more hypotheses OR goal met

Completion:
  20. Campaign status → 'completing'
  21. Run Report Engine on all verified findings
  22. Run Hypothesis Retrospective (feedback loop)
  23. Write engagement summary to DB
  24. Campaign status → 'completed'
  25. Notify human: "Engagement complete. N findings for review."
```

### 17.3 Dependency Graph

```
Config
  └── PostgreSQL
       ├── Evidence Store
       ├── LLM Pool
       │    └── Cognition (Hypothesis Engine, Planner)
       ├── GuardedClient (Scope, Safety, Limiter)
       │    └── Execution Engines
       ├── Knowledge Base
       │    └── Cognition (retrieval)
       └── SNOW Dashboard
            └── Human Interaction (finding review, approval)
```

---

## 18. Go Interface Definitions

```go
// === Layer Boundaries ===

// Perception → Cognition
type PerceptionResult struct {
    ModelID      int64
    Endpoints    []Endpoint
    TechStack    TechStack
    Defenses     []Defense
    StateGraph   StateGraph
    Confidence   float64 // of perception quality
}

// Cognition → Guard → Execution
type Hypothesis struct {
    ID               string
    VulnClass        string
    TargetEndpoint   Endpoint
    TestPlan         TestPlan
    Grounding        Grounding
    Falsification    string
    ScannerEquivalent bool
    Priority         float64
}

// Execution → Verification
type TestResult struct {
    HypothesisID    string
    Requests        []RequestResponse // full HTTP evidence
    Outcome         string            // "potential_finding", "no_finding", "error"
    RawEvidence     json.RawMessage
}

// Verification → Knowledge/Report
type VerifiedFinding struct {
    ID               int64
    VulnClass        string
    Severity         string
    Confidence       float64 // deterministic score
    Evidence         []EvidenceRef
    ReproductionSteps []Step
    ChainID          *int64
    Impact           ImpactAssessment
}

// === Key Interfaces ===

type ScopeChecker interface {
    Check(u *url.URL) error                   // validates hostname + resolved IP (§10.2)
    CheckIP(ip net.IP) error                  // direct IP check for DNS rebinding defense
    IsThirdParty(host string) bool
    ResolveAndPin(host string) ([]net.IP, error) // pin DNS for connection reuse
}

type SafetyClassifier interface {
    Classify(req *http.Request) SafetyClass // SAFE, CAUTIOUS, DANGEROUS, FORBIDDEN
}

type HypothesisGenerator interface {
    Generate(ctx context.Context, model *AppModel, graph *ExplorationGraph) ([]Hypothesis, error)
}

type Verifier interface {
    Verify(ctx context.Context, result TestResult) (VerificationResult, error)
}

// Per-vuln-class verifiers implement this
type VulnVerifier interface {
    VulnClass() string
    Verify(ctx context.Context, result TestResult, accounts TestAccounts) (VerificationResult, error)
}

type KnowledgeRetriever interface {
    QueryStructured(stack TechStack, vulnClass string) ([]Technique, error)
    QuerySemantic(query string, limit int) ([]Technique, error)
    RecordOutcome(hypothesis Hypothesis, outcome string) error
}

type ReportGenerator interface {
    Generate(finding VerifiedFinding, format ReportFormat) ([]byte, error)
}

// === Finding Display (added per cross-expert review C9) ===
// FindingPresenter (Design V3 §25.2) covers Tier 3-4 (full detail for reports).
// FindingCardPresenter covers Tier 0-2 (notification, list, card) across surfaces.

type FindingSurface int

const (
    SurfaceCLI      FindingSurface = iota // 80-col text, ASCII-safe
    SurfaceTUI                             // lipgloss styled, Unicode OK
    SurfacePWA                             // React components, full HTML
    SurfaceTelegram                        // Markdown subset, 4096 char limit
)

type FindingCardPresenter interface {
    OneLiner(finding VerifiedFinding, surface FindingSurface) string
    Card(finding VerifiedFinding, surface FindingSurface, maxWidth int) string
    SeverityBadge(severity string, surface FindingSurface) string
    ConfidenceBar(confidence float64, surface FindingSurface) string
    ChainIndicator(chainID int64, surface FindingSurface) string
    CognitiveSummary(finding VerifiedFinding, surface FindingSurface) string
}

// === Engagement Lifecycle (added per cross-expert review C2) ===

type EngagementStatus string

const (
    EngagementCreated    EngagementStatus = "created"
    EngagementConfiguring EngagementStatus = "configuring"
    EngagementRunning    EngagementStatus = "running"
    EngagementPaused     EngagementStatus = "paused"
    EngagementCompleting EngagementStatus = "completing"
    EngagementCompleted  EngagementStatus = "completed"
    EngagementArchived   EngagementStatus = "archived"
)

type EngagementManager interface {
    Create(ctx context.Context, cfg EngagementConfig) (*Engagement, error)
    Get(ctx context.Context, id int64) (*Engagement, error)
    Transition(ctx context.Context, id int64, to EngagementStatus) error
    Pause(ctx context.Context, id int64, reason string) error
    Resume(ctx context.Context, id int64) error
    Stop(ctx context.Context, id int64, reason string) error
    ListActive(ctx context.Context) ([]*Engagement, error)
    ScopeFor(ctx context.Context, id int64) (*ScopeDefinition, error)
}

// EngagementConfig holds creation parameters.
// Maps to the engagements table in Design System V3 §67.
type EngagementConfig struct {
    Name       string
    Type       string            // bug_bounty, pentest, red_team
    CompanyID  int64
    ScopeYAML  string
    Metadata   map[string]any
}

// Engagement represents a running engagement instance.
type Engagement struct {
    ID        int64
    Config    EngagementConfig
    Status    EngagementStatus
    Phase     string            // reconnaissance, testing, reporting
    StartedAt time.Time
    TaskIDs   []int64           // ARTEX tasks belonging to this engagement
}

// === Message Broker (added per cross-expert review C3) ===
// See also Section 20 for the in-process EventBus implementation.

type MessageBroker interface {
    Publish(ctx context.Context, topic string, event Event) error
    Subscribe(ctx context.Context, topic string, handler EventHandler) (Subscription, error)
    Close() error
}

type Subscription interface {
    Unsubscribe() error
}

// === Security Component Interfaces (added per cross-expert review C7) ===
// Security components are first-class interfaces, not afterthoughts.
// See Design System V3 §58 (sanitization), §62 (credentials), §64 (audit).

type Sanitizer interface {
    SanitizeForLLM(ctx context.Context, input string, tier LLMTier) (string, error)
    SanitizePII(input string) string
    SanitizeImport(data []byte, format ImportFormat) ([]byte, error)
}

type LLMTier int

const (
    LLMTierInternal  LLMTier = iota // local/self-hosted — minimal sanitization
    LLMTierTrusted                   // Anthropic/OpenAI — PII redaction
    LLMTierExternal                  // third-party — full sanitization + truncation
)

type AuditLogger interface {
    Log(ctx context.Context, entry AuditEntry) error
    LogBatch(ctx context.Context, entries []AuditEntry) error
    Flush(ctx context.Context) error
}

type AuditEntry struct {
    EngagementID int64
    EventType    string         // "scope.check", "finding.created", "approval.granted", etc.
    Actor        string         // "phantom", "user:<name>", "system"
    Detail       map[string]any
    Timestamp    time.Time
}

type CredentialStore interface {
    Store(ctx context.Context, key string, secret []byte) error
    Retrieve(ctx context.Context, key string) ([]byte, error)
    Delete(ctx context.Context, key string) error
    Wipe(ctx context.Context, key string) error // secure 3-pass wipe
}

// === Authentication (added per auth cross-expert review R2) ===
// Cookie injection model: human logs in via browser, injects cookies into PHANTOM.
// PHANTOM does NOT handle SSO/OAuth flows in Phase 0.25.
// See Section 10.4 for Guard Layer integration.

type SessionStatus string

const (
    SessionActive   SessionStatus = "active"
    SessionExpiring SessionStatus = "expiring" // <1 hour remaining
    SessionExpired  SessionStatus = "expired"
)

type SessionStore interface {
    Set(ctx context.Context, role string, cookies []*http.Cookie) error
    Get(ctx context.Context, role string) ([]*http.Cookie, error)
    IsValid(ctx context.Context, role string) bool
    InjectAuth(req *http.Request, role string) error
    Status(ctx context.Context, role string) SessionStatus
    Roles(ctx context.Context) ([]string, error)
}

type AuthContext struct {
    EngagementID    int64      // every auth op is scoped to an engagement (V3.1 R3)
    IsAuthenticated bool
    CurrentRole     string
    AvailableRoles  []string
    CookieSource    string     // "user_injected"
    ValidUntil      *time.Time // estimated from cookie max-age; nil if unknown
}

type AuthEventLogger interface {
    LogImport(ctx context.Context, engagementID int64, role string, domain string) error
    LogExpired(ctx context.Context, engagementID int64, role string) error
    LogWiped(ctx context.Context, engagementID int64, role string) error
    LogRefreshed(ctx context.Context, engagementID int64, role string) error
    VerifyChain(ctx context.Context, engagementID int64) error // verify hash chain integrity
}

// === Error Types (layer contracts) ===

var (
    ErrOutOfScope       = errors.New("phantom: request target is out of scope")
    ErrForbidden        = errors.New("phantom: operation classified as FORBIDDEN")
    ErrApprovalDenied   = errors.New("phantom: human approval denied")
    ErrApprovalTimeout  = errors.New("phantom: human approval timed out")
    ErrBudgetExhausted  = errors.New("phantom: token budget exhausted")
    ErrTargetDown       = errors.New("phantom: target health check failed")
    ErrVerificationFail = errors.New("phantom: finding failed verification")
    ErrChainCandidate   = errors.New("phantom: finding held as chain candidate")
    ErrSessionExpired   = errors.New("phantom: session cookie expired — inject fresh cookie")
    ErrCookieScopeViolation = errors.New("phantom: cookie injection blocked — domain not in target scope")
)
```

---

## 19. ARTEX → PHANTOM Code Mapping

### File-by-file mapping:

```
ARTEX File                     │ PHANTOM Role                    │ Change Needed
───────────────────────────────┼─────────────────────────────────┼──────────────────
agent/mainagent.go             │ Campaign controller              │ Add campaign lifecycle states
agent/planner.go               │ Hypothesis generation trigger    │ Add feedback loop, anti-patterns
agent/worker.go                │ Intent executor                  │ Add Guard gate before execution
agent/prompt.go                │ Prompt templates (base)          │ Add hypothesis/verification prompts
agent/promptcatalog.go         │ Prompt registry                  │ Extend with PHANTOM prompt types
agent/compaction.go            │ Context Level 2 compression      │ Direct reuse
agent/coldgraph.go             │ Graph overview compression       │ Direct reuse
agent/tools.go                 │ Tool definitions                 │ Add PHANTOM-specific tools
agent/finding_recorder.go      │ Finding creation                 │ Add verification gate trigger
agent/finding_workflow.go      │ Finding lifecycle                │ Add chain-aware evaluation
───────────────────────────────┼─────────────────────────────────┼──────────────────
db/exploration.go              │ Exploration graph core           │ Add dedup_key, version column
db/findings.go                 │ Finding storage                  │ Add confidence, verification_status
db/tasks.go                    │ Intent/task management           │ Add campaign_id foreign key
db/intelligence.go             │ KB queries (new)                 │ Extend with kb_ tables
db/settings.go                 │ Config storage                   │ Add engagement profile storage
───────────────────────────────┼─────────────────────────────────┼──────────────────
guard/guard.go                 │ Guard Layer (partial)            │ Currently tool-gate only;
                               │                                  │ need HTTP-request-gate (new)
intercept/intercept.go         │ DANGEROUS approval flow          │ Direct reuse (pending → decide)
intercept/review_context.go    │ Human review context             │ Direct reuse
───────────────────────────────┼─────────────────────────────────┼──────────────────
llmpool/pool.go                │ LLM tiered routing               │ Add Opus/Sonnet/DeepSeek tiers
llmpool/health.go              │ LLM health monitoring            │ Direct reuse
───────────────────────────────┼─────────────────────────────────┼──────────────────
evidence/store.go              │ Evidence storage                 │ Add checksums, zstd compression
───────────────────────────────┼─────────────────────────────────┼──────────────────
config/config.go               │ Configuration                    │ Add engagement profiles, scope
───────────────────────────────┼─────────────────────────────────┼──────────────────
skill-dashboard.py (SNOW)      │ Dashboard                        │ Add finding queue, coverage map

DOES NOT EXIST IN ARTEX (must build):
  • Deterministic verification engines (per-vuln-class verifiers)
  • GuardedClient (HTTP-level scope/safety enforcement)
  • ScopeEngine
  • SafetyClassifier
  • MutationEngine (payload mutation)
  • Hypothesis feedback loop
  • KB seed data loader
  • Report generator (platform-specific)
  • Coverage map engine
  • Timing side-channel engine
  • HTTP desync engine
  • Cache analysis engine

ARTEX DEPENDENCY NOT IN THIS REPO:
  • norma framework (github.com/Autumn-27/norma):
    agentcore, llm, tool, transcript, permission, hook
    → This is PHANTOM's runtime foundation. Document as dependency.
```

**Honest reuse estimate**: ~30-35% code reusable. 65-70% new code needed. The reusable 30-35% is the HARD part though (exploration graph, LLM pool, evidence store, intercept).

---

## 20. Inter-Layer Protocol

### 20.1 Phase 0.5-1: In-Process Events (No NATS)

All event passing goes through the `MessageBroker` interface (Section 18).
Phase 0.5-1 uses `LocalBroker`, wrapping ARTEX's existing `server.Broadcaster`
pattern with backpressure and per-topic sequence numbers.

```go
// LocalBroker implements MessageBroker for monolith mode.
// Wraps ARTEX's server.Broadcaster pattern (server/broadcast.go)
// with backpressure and ordering guarantees.
type LocalBroker struct {
    mu       sync.RWMutex
    subs     map[string][]*localSub
    seqNums  map[string]uint64       // per-topic sequence for ordering
}

type Event struct {
    Type       string          // "perception.complete", "finding.verified", etc.
    CampaignID int64
    Seq        uint64          // per-topic sequence number for ordering
    Payload    json.RawMessage
}

type EventHandler func(ctx context.Context, event Event) error

func (b *LocalBroker) Publish(ctx context.Context, topic string, event Event) error {
    b.mu.Lock()
    b.seqNums[topic]++
    event.Seq = b.seqNums[topic]
    subs := b.subs[topic]
    b.mu.Unlock()

    for _, sub := range subs {
        select {
        case sub.ch <- event:
        default:
            // Backpressure: slow consumer detected.
            // Log warning + increment metric. Do NOT drop silently
            // (unlike ARTEX Broadcaster which drops on full buffer).
            sub.slowConsumerCount.Add(1)
        }
    }
    return nil
}

func (b *LocalBroker) Subscribe(ctx context.Context, topic string,
    handler EventHandler) (Subscription, error) {
    // Buffer size 256 (matches ARTEX Broadcaster).
    // Slow consumer detection triggers warning at 80% capacity.
    sub := &localSub{ch: make(chan Event, 256), handler: handler}
    b.mu.Lock()
    b.subs[topic] = append(b.subs[topic], sub)
    b.mu.Unlock()
    go sub.run(ctx)
    return sub, nil
}

// Topic catalog:
// "perception.complete"   — Perception → Cognition (planner subscribes)
// "hypothesis.generated"  — Cognition → Guard → Execution
// "test.completed"        — Execution → Verification
// "finding.verified"      — Verification → Knowledge/Report/Chain
// "chain.candidate"       — Chain discovery events
// "scope.violation"       — Guard layer alerts
// "engagement.transition" — EngagementManager state changes
// "health.alert"          — Target health circuit breaker
```

### 20.2 Phase 2+: NATS (If Multi-Agent Justified)

Same message catalog. `NATSBroker` implements `MessageBroker` interface,
swapping in via dependency injection. No code changes in consumers.

```go
// NATSBroker implements MessageBroker using NATS JetStream.
// Drop-in replacement for LocalBroker.
type NATSBroker struct {
    conn *nats.Conn
    js   nats.JetStreamContext
}

// Same Publish/Subscribe/Close contract as LocalBroker.
// JetStream provides persistence, replay, and distributed fan-out.
```

Same message catalog as v2 Section 13. Only introduced if Phase 0.5-1 comparison shows multi-agent benefit.

---

## 21. Reliability & Fault Tolerance

Sama seperti v2 (heartbeat, campaign resume, LLM failure handling, target health check, backpressure). Key addition:

**Testing strategy for Guard Layer:**
```go
// Property-based testing
func TestScopeChecker_FuzzURLs(t *testing.T) {
    scope := NewScopeEngine(config)
    f := fuzz.New()
    for i := 0; i < 10000; i++ {
        var u string
        f.Fuzz(&u)
        // Must never panic. Must reject anything outside scope.
        _ = scope.Check(parseURL(u))
    }
}

// Truth table testing for safety classifier
func TestSafetyClassifier(t *testing.T) {
    cases := []struct{
        method string; path string; expected SafetyClass
    }{
        {"GET", "/api/users", SAFE},
        {"DELETE", "/api/users/1", DANGEROUS},
        {"POST", "/api/admin/shutdown", FORBIDDEN},
        // ... 50+ cases
    }
}
```

**LLM mock strategy for unit tests:**
```go
type MockLLM struct {
    responses map[string]string // prompt_hash → response
}

type ReplayLLM struct {
    recordings []Recording // ordered (prompt, response) pairs
    idx        int
}
```

---

## 22. Data Architecture

Sama seperti v2 (campaigns, findings, app_models, app_endpoints, kb_techniques, kb_conditions, kb_stack_susceptibility, decision_log, evidence_files). Key additions:

```sql
-- Campaign state machine (v3)
-- Valid transitions: created → configuring → ready → running → paused → running → completing → completed
--                                                     ↓                              ↓
--                                                   failed                        cancelled
ALTER TABLE campaigns ADD COLUMN state_machine JSONB DEFAULT '{}';

-- Hypothesis tracking (v3 - feedback loop)
CREATE TABLE hypothesis_outcomes (
    id BIGSERIAL PRIMARY KEY,
    campaign_id BIGINT REFERENCES campaigns(id),
    hypothesis_id TEXT NOT NULL,
    vuln_class TEXT NOT NULL,
    target_endpoint TEXT,
    scanner_equivalent BOOLEAN,
    outcome TEXT NOT NULL,            -- 'verified', 'dismissed', 'inconclusive'
    dismiss_reason TEXT,              -- if dismissed: 'authorized', 'cached', 'public_data', etc.
    llm_model TEXT,
    tokens_used INT,
    created_at TIMESTAMPTZ DEFAULT now()
);

-- Hypothesis anti-patterns (learned from feedback loop)
CREATE TABLE hypothesis_antipatterns (
    id BIGSERIAL PRIMARY KEY,
    vuln_class TEXT NOT NULL,
    endpoint_pattern TEXT NOT NULL,    -- regex or glob
    dismiss_rate FLOAT NOT NULL,       -- e.g., 0.95
    sample_size INT NOT NULL,
    description TEXT,                  -- human-readable: "IDOR on /api/public/* always fails"
    active BOOLEAN DEFAULT true,
    created_at TIMESTAMPTZ DEFAULT now()
);

-- Test accounts (v3 - required for IDOR verification)
CREATE TABLE test_accounts (
    id BIGSERIAL PRIMARY KEY,
    campaign_id BIGINT REFERENCES campaigns(id),
    role TEXT NOT NULL,                -- 'primary', 'secondary', 'admin'
    username TEXT,
    credential_encrypted BYTEA,        -- age-encrypted
    session_token TEXT,
    created_at TIMESTAMPTZ DEFAULT now()
);

-- Authenticated session management (added per auth cross-expert review R2)
-- Human injects fresh cookies; PHANTOM stores encrypted + monitors expiry.
CREATE TABLE engagement_sessions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    engagement_id   BIGINT NOT NULL REFERENCES campaigns(id) ON DELETE CASCADE,
    role_name       VARCHAR(50) NOT NULL,
    cookie_data     BYTEA NOT NULL,          -- AES-256-GCM encrypted JSON array of cookies
    domain          TEXT NOT NULL,            -- target domain these cookies are for
    expires_at      TIMESTAMPTZ,             -- estimated from cookie max-age
    status          VARCHAR(20) DEFAULT 'active'
                    CHECK (status IN ('active', 'expiring', 'expired')),
    imported_at     TIMESTAMPTZ DEFAULT NOW(),
    last_used_at    TIMESTAMPTZ,
    UNIQUE (engagement_id, role_name)
);

CREATE INDEX idx_es_engagement ON engagement_sessions(engagement_id, status);
CREATE INDEX idx_es_expiry ON engagement_sessions(expires_at) WHERE status = 'active';

-- Auth event log with hash chain (Dealbreaker #23)
-- If write fails, engagement MUST pause immediately.
CREATE TABLE auth_event_log (
    id              BIGSERIAL PRIMARY KEY,
    engagement_id   BIGINT NOT NULL REFERENCES campaigns(id),
    event_type      VARCHAR(30) NOT NULL,
    -- cookie_imported, cookie_expired, cookie_wiped, cookie_refreshed,
    -- scope_violation, chain_verified, chain_broken
    role_name       VARCHAR(50) NOT NULL,
    domain          TEXT,
    result          VARCHAR(20) NOT NULL,    -- success, failure
    metadata        JSONB DEFAULT '{}',
    previous_hash   CHAR(64) NOT NULL,
    event_hash      CHAR(64) NOT NULL,       -- SHA256(previous_hash || engagement_id || event_type || ...)
    created_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_ael_engagement ON auth_event_log(engagement_id, created_at);

-- Configuration schema
CREATE TABLE engagement_configs (
    id BIGSERIAL PRIMARY KEY,
    name TEXT NOT NULL UNIQUE,
    profile JSONB NOT NULL,            -- full engagement profile
    stealth JSONB NOT NULL,            -- stealth profile
    safety JSONB NOT NULL,             -- safety profile
    thresholds JSONB NOT NULL,         -- verification thresholds
    is_default BOOLEAN DEFAULT false
);
```

---

## 23. Prompt Lifecycle Management (NEW)

### 23.1 Prompt Registry

```go
type PromptTemplate struct {
    ID          string    // "hypothesis_generation_v3"
    Version     int       // 3
    ModelCompat []string  // ["claude-opus-4-6", "claude-sonnet-4-5"]
    Template    string    // actual prompt text with {{variables}}
    OutputSchema json.RawMessage // expected JSON output schema
    CreatedAt   time.Time
    TestResults map[string]float64 // model → precision on golden set
}

type PromptRegistry struct {
    db       *db.DB
    active   map[string]*PromptTemplate // current active version per ID
}

func (r *PromptRegistry) Get(id string, model string) (*PromptTemplate, error) {
    // Return highest-version template compatible with model
}
```

### 23.2 Prompt Regression Suite

```
Golden set: 50 prompt-response pairs per prompt type.

Before every model update:
  1. Pin current model version
  2. Run golden set against new model
  3. Compare outputs:
     - JSON schema compliance: must be 100%
     - Hypothesis quality: must be within 10% of previous
     - Confidence distribution: Kolmogorov-Smirnov test, p > 0.05
  4. If regression detected: alert, do NOT upgrade
  5. If passed: upgrade, update PromptTemplate.ModelCompat

Automated: run via CI pipeline on model availability change.
```

### 23.3 Model Pinning

```yaml
# ~/.phantom/config.yaml
llm:
  hypothesis_generation: "claude-opus-4-6"     # pinned
  test_plan_generation: "claude-sonnet-4-5"    # pinned
  response_analysis: "claude-sonnet-4-5"       # pinned
  bulk_operations: "deepseek-chat"             # pinned
  auto_upgrade: false  # never auto-upgrade without regression suite pass
```

### 23.4 ~~A/B Testing~~ — REMOVED (Phase 0.25 Expert Review)

> **Decision**: A/B testing infrastructure removed from scope. At current scale (single-operator
> tool), the overhead of maintaining traffic splitting, variant tracking, and statistical
> significance calculations exceeds the benefit. Prompt improvements are validated via the
> benchmark framework (§24) and golden pair regression suite instead.
>
> If multi-operator deployment is considered in the future, revisit A/B testing at that point.

---

# PART IV — VALIDATION

## 24. Evaluation Framework (Enhanced)

### 24.1 Five-Tier Evaluation (was 4 in v2)

```
Tier 1: Unit Tests
  Per-component accuracy on labeled datasets.
  Fingerprinter, schema inferencer, response classifier, hypothesis quality.

Tier 2: Integration Benchmarks
  OWASP Juice Shop, WebGoat, DVWA, HackTheBox (legal, documented).
  Measure: recall, precision, time, cost.

Tier 3: Controlled Tests
  Custom vulnerable app (not public). 20 planted vulns (5 easy, 10 medium, 5 hard).
  Repeat monthly.

Tier 3.5: SEEDED UNKNOWN (NEW)
  External security expert (NOT on PHANTOM team) builds custom app.
  Expert plants 10-20 vulns — PHANTOM team DOES NOT KNOW what they are.
  PHANTOM runs. Expert scores recall, precision, finding quality.
  Repeat quarterly. Cost: $5-10K per round.
  THIS IS THE ONLY WAY to evaluate zero-day discovery pre-production.

Tier 4: Live Engagement Metrics
  Findings accepted by programs.
  Duplicates, rejections, bounty earned.
  ROI = bounty / LLM cost.
```

### 24.2 False Negative Measurement (NEW)

```
How to know what PHANTOM missed:

1. Tier 3 comparison: planted vulns not found = known false negatives

2. Human parallel test: human pentester + PHANTOM test same target.
   Human finds A, PHANTOM finds B. A \ B = false negatives.
   Run quarterly on Tier 3 app.

3. Coverage entropy tracking:
   Track hypothesis type distribution per engagement.
   If 80% of hypotheses are IDOR/SQLi/XSS → tunnel vision.
   Target: no single vuln class > 30% of hypotheses.

4. Random exploration budget (5-10%):
   PHANTOM spends 5-10% of budget on random endpoint testing
   (not hypothesis-driven). Catch vulns outside hypothesis space.
```

### 24.3 Measurable Capability Claims

```
Phase 0.5: "Finds planted IDOR on simple target"
  → Measurable: > 90% recall on single-vuln Tier 3 test

Phase 1: "Finds OWASP Top 10 on standard web apps"
  → Measurable: > 70% recall on Tier 2 (Juice Shop)

Phase 2: "Discovers business logic flaws scanners miss"
  → Measurable: > 40% recall on Tier 3 planted logic flaws
  → Measurable: > 20% hypothesis novelty rate

Phase 3: "Chains findings across attack surfaces"
  → Measurable: discovers planted chains in Tier 3

Phase 4: "Generates non-obvious hypotheses"
  → Measurable: > 25% of hypotheses rated "non-obvious" by expert
  → Measurable: Tier 3.5 recall > 50% on seeded unknowns
```

---

## 25. Cost Analysis (CORRECTED 2026-11-28 — Actual Tiered Architecture)

> **CORRECTION NOTE**: Previous version used Claude API pricing ($15-75/M tokens).
> PHANTOM does NOT use Claude API. Actual architecture:
> - **Claude CLI** (`claude --print`): Covered by user's Claude Pro/Max subscription ($0 marginal)
> - **Qwen3-14B Local** (Ollama): Self-hosted, $0
> - **DeepSeek API**: Fallback only when local unavailable
>
> Previous estimate ($26-40/engagement) was **~50x too high**.

### 25.1 Pricing Assumptions (Actual Providers)

```
Claude CLI (--print):       $0 marginal (covered by Pro $20/mo or Max $100/mo subscription)
Qwen3-14B (Ollama local):  $0 (self-hosted, ~8GB VRAM)
DeepSeek Reasoner API:     $0.55/M input tokens, $2.19/M output tokens
DeepSeek Chat API:         $0.27/M input tokens, $1.10/M output tokens
Nomic Embed v1.5:          $0.10/M tokens (or free if self-hosted)
```

### 25.2 Per-Scan Breakdown — Tiered Architecture (Qwen3 + Claude CLI)

```
Call Type               │ Provider        │ Input  │ Output │ Calls │ Cost
────────────────────────┼─────────────────┼────────┼────────┼───────┼──────
Hypothesis generation   │ Claude CLI      │ 40,000 │  5,000 │     5 │ $0.00*
Test plan generation    │ Qwen3 Local     │ 15,000 │  2,000 │    30 │ $0.00
Response analysis       │ Qwen3 Local     │ 10,000 │  1,500 │    40 │ $0.00
Judge pre-filter        │ Claude CLI      │ 10,000 │  1,000 │    10 │ $0.00*
Judge post-judge        │ Claude CLI      │ 15,000 │  2,000 │     5 │ $0.00*
DeepSeek fallback (~10%)│ DS Reasoner/Chat│ varies │ varies │   ~8  │ $0.06
KB embedding queries    │ Nomic (local)   │  5,000 │      0 │    50 │ $0.00
────────────────────────┼─────────────────┼────────┼────────┼───────┼──────
TOTAL per scan          │                 │        │        │ ~148  │~$0.06
```

*Claude CLI cost is $0 marginal — amortized across subscription.

### 25.2b Fallback Scenario — DeepSeek Only (No Ollama)

```
Call Type               │ Provider        │ Input  │ Output │ Calls │ Cost
────────────────────────┼─────────────────┼────────┼────────┼───────┼──────
Hypothesis generation   │ DS Reasoner     │ 40,000 │  5,000 │     5 │ $0.17
Test plan generation    │ DS Reasoner     │ 15,000 │  2,000 │    30 │ $0.38
Response analysis       │ DS Chat         │ 10,000 │  1,500 │    40 │ $0.17
Judge (Claude CLI)      │ Claude CLI      │ varies │ varies │    15 │ $0.00*
KB embedding queries    │ Nomic           │  5,000 │      0 │    50 │ $0.03
────────────────────────┼─────────────────┼────────┼────────┼───────┼──────
TOTAL per scan          │                 │        │        │ ~140  │~$0.75
```

### 25.3 Per-Engagement Cost (10 rounds/engagement)

```
Scenario                     │ Cost/Engagement │ ROI at $600 avg bounty
─────────────────────────────┼─────────────────┼──────────────────────
Tiered (Qwen3+Claude CLI)   │     $0.60       │ 1000x ROI per finding
DeepSeek only (no Ollama)   │     $7.50       │ 80x ROI per finding
DeepSeek price 2x           │     $15.00      │ 40x ROI per finding
DeepSeek price 3x           │     $22.50      │ 27x ROI per finding
```

### 25.4 Monthly Cost for Solo Hunter

```
Tiered (Qwen3 + Claude CLI):
  8 engagements × $0.60 = ~$5/month LLM API cost
  + Claude Pro subscription: $20/month (shared with other uses)
  Total: ~$25/month

DeepSeek only (no Ollama):
  8 engagements × $7.50 = ~$60/month LLM API cost
  + Claude Pro subscription: $20/month
  Total: ~$80/month

Expected valid findings: 8-16
Expected bounty: $4,800-$9,600
Net ROI: 60-384x on LLM spend (tiered), 60-120x (DeepSeek only)
```

---

## 26. Development Phases (Unified — reconciled with Design System V3 §67)

> **SINGLE SOURCE OF TRUTH**: This section and Design System V3 §67 are synchronized.
> Phase numbering follows the Design System V3 scheme (0.25, 0.5, 0.75, 1.0, ...).
> Any discrepancy between this section and Design System V3 §67 is a bug.

```
                     PHANTOM DELIVERY TIMELINE (UNIFIED)
 ┌──────────────────────────────────────────────────────────────────┐
 │ Phase 0.25 ─ Infrastructure + Data Foundation    4-5 weeks      │
 │   Track A: Scaffolding (cobra, schema, config)   ~2.5 weeks     │
 │   Track B: Data & Engine Prep (KB, bench, guard) ~3 weeks       │
 │   (Tracks A & B run in parallel where possible)                 │
 │ Phase 0.5  ─ CLI-Only MVP                        6-7 weeks      │
 │   Sprint 1-2: Core engine + IDOR verifier        2 weeks        │
 │   Sprint 3-4: CLI commands + scope enforcement   2 weeks        │
 │   Sprint 5-6: Reports + tooling + integration    2 weeks        │
 │   Sprint 7:   Integration testing + polish       1 week         │
 │ Phase 0.75 ─ Validation Gate                     2-4 weeks      │
 │ Phase 1.0  ─ Foundation + TUI Launch             6-8 weeks      │
 │ Phase 1.5  ─ SQLite Dual-Driver                  3-4 weeks      │
 │ Phase 2.0  ─ PWA + Trust L2-3 + Intelligence     8-10 weeks     │
 │ Phase 2.5  ─ Advanced Features + Knowledge       10-12 weeks    │
 │ Phase 3.0+ ─ Cross-Engagement Intelligence       Ongoing        │
 └──────────────────────────────────────────────────────────────────┘
  Total to CLI MVP (Phase 0.5):    ~10-12 weeks
  Total to validated (Phase 0.75): ~12-16 weeks
  Total to TUI (Phase 1.0):        ~18-24 weeks
  Total to PWA (Phase 2.0):        ~29-37 weeks (7-9 months)
```

### Phase 0.25: Infrastructure + Data Foundation (4-5 minggu)

Two parallel tracks. No user-facing features in this phase.

**Track A — Scaffolding** (~2.5 minggu, see Design System V3 §67 for details):

```
  • Cobra scaffold: cmd/phantom/main.go with root command + 12 subcommand stubs
  • Shared startup: Extract DB init, config loading, banner → internal/startup/
  • Schema migration: 15+ new columns on findings table
  • New tables: chains, chain_steps, engagements, trust_levels,
    retest_evidence, audit_log, scope_definitions,
    engagement_sessions, auth_event_log          ← NEW (auth R2)
  • go-keyring: credential storage abstraction
  • Scope parser: YAML scope definition parser
  • Config loader: ~/.phantom/config.yaml reader
  • auth/session.go: SessionStore implementation   ← NEW (auth R2)
  • CLI: phantom auth set-cookie / import          ← NEW (auth R2)
  • CLI: phantom session status                    ← NEW (auth R2)
```

**Track B — Data & Engine Prep** (~3 minggu):

```
  • Seed knowledge graph from OWASP/CWE/CAPEC/H1 (see §13.2)
  • Set up Tier 2 benchmark (Juice Shop container)
  • Set up prompt regression golden set (50 pairs)
  • GuardedClient prototype with scope enforcement
  • TestAccounts configuration
  • Cookie encryption via CredentialStore + mlock()   ← NEW (auth R2)
  • Auth event log with hash chain                    ← NEW (auth R2)
  • Cookie scope restriction enforcement              ← NEW (auth R2)
  • Auth integration tests (~2 days)                  ← NEW (V3.1 R3)
    End-to-end: inject → request → scope restrict → redirect strip →
    expiry → wipe → hash chain verify → 401 vs 403 distinction
```

**Auth effort total (V3.1)**: ~10 days (adjusted from 8.5 per Implementation Architect
review — hash chain logic is green-field ~1.5d, auth CLI includes HAR parsing ~1.5d,
integration tests ~2d were missing from original estimate).

**Parallelism**: Track A (pure infrastructure) and Track B (data + engine) share
no code dependencies. KB seeding can run while schema migrations are written.
GuardedClient prototype can start once scope parser (Track A) is done.

**Cross-track auth dependency (V3.1)**: Track B auth items (cookie encryption,
auth event log hash chain, scope restriction enforcement) depend on Track A's
`engagement_sessions` and `auth_event_log` table creation. Start Track A schema
migration first; Track B encryption logic can begin once table DDL is committed.
Auth CLI (Track A) depends on both SessionStore (Track A) and cobra scaffold (Track A).

**Exit criteria**:
- All new tables created, all ALTER TABLE migrations applied
- Cobra root command compiles with `--help`, `phantom version` works
- go-keyring integration verified on macOS and Linux
- KB seeded with ≥500 entries from OWASP/CWE/CAPEC
- Juice Shop benchmark container running with health check
- Golden set: 50 prompt-response pairs committed
- GuardedClient prototype passes scope enforcement unit tests
- `phantom auth set-cookie --role admin` works end-to-end (NEW — auth R2)
- `phantom session status` shows cookie status per-role (NEW — auth R2)
- Cookie encrypted at-rest in engagement_sessions (NEW — auth R2)
- Auth event log hash chain integrity verified (NEW — auth R2)
- Cookie injection restricted to target scope domains (NEW — auth R2)
- Redirect cookie stripping on hop verified (NEW — V3.1 R3)
- Auth integration tests pass: full lifecycle end-to-end (NEW — V3.1 R3)
- RLIMIT_CORE=0 verified on startup (NEW — V3.1 R3)

### Phase 0.5: CLI-Only MVP (6-7 minggu)

```
  Sprint 1-2: Core Engine (2 minggu)
  • Single agent (reuse ARTEX worker loop)
  • IDOR deterministic verifier (3-request protocol)
  • Hypothesis generation → deterministic test → verification pipeline
  • GuardedClient integration (Guard Layer mandatory from day 1)
  • Run against Juice Shop: target > 90% IDOR recall

  Sprint 3-4: CLI Commands + Scope (2 minggu)
  • phantom init / scan / findings / review / status
  • phantom stop / pause / resume
  • phantom config
  • Scope enforcement integration (continuous assertion pipeline)

  Sprint 5-6: Reports + Tooling (2 minggu)
  • phantom report (5 types × 8 formats)
  • phantom retest / export / demo
  • Cost tracking
  • Evidence integrity (SHA-256 hash chain)

  Sprint 7: Integration + Polish (1 minggu)
  • End-to-end testing against Juice Shop
  • Single-agent vs multi-agent comparison experiment
  • Deliverable: `phantom scan juice-shop --profile demo`
```

**Exit criteria**:
- > 90% IDOR recall on Juice Shop
- A pentester can run a complete engagement from CLI:
  scan → review findings → generate report → export evidence

### Phase 0.75: Validation Gate (2-4 minggu)

Measure on Tier 2 benchmarks (Juice Shop + DVWA + WebGoat):

```
  • Finding precision rate:         > 70% (raised from 60% per expert review)
  • Finding novelty per engagement: > 1
  • Cost per valid finding:         < $30
  • Time to first finding:          < 2 hours
  • Review time per finding:        < 15 min
  • Actionable remediation rate:    > 80%
  • User satisfaction:              5 early testers
```

**Gate logic**: IF PASS → Phase 1.0 (TUI). IF FAIL → iterate agent engine, DO NOT build TUI.
**Escape hatches**: pivot to AI-assisted manual, recon-only, or chain-only mode.

### Phase 1.0: Foundation + TUI Launch (6-8 minggu)

```
  • 5 deterministic verifiers: IDOR, SQLi, XSS, SSRF, auth bypass
  • Guided Payload Mutation Engine
  • Hybrid deterministic + LLM execution
  • Hypothesis feedback loop (anti-patterns)
  • TUI: bubbletea/lipgloss with NIGHTFALL design system
  • Finding review TUI + basic SNOW integration
  • Import: Burp XML, subfinder JSON, OpenAPI spec
  • Export: H1 markdown, SARIF
  • Tier 2 target: > 70% recall on Juice Shop
  • Deliverable: `phantom scan target.com --profile bug_bounty`
```

### Phase 2.0: PWA + Trust L2-3 + Intelligence (8-10 minggu)

```
  • IF multi-agent justified: specialized agents + NATS
  • ELSE: enhanced single-agent with more tools
  • Chain discovery agent/engine
  • Defense Bypass Module
  • Watch Mode (event-driven)
  • Report Engine (platform-specific)
  • Full SNOW PWA (finding queue, coverage map, chain graph)
  • Stealth profiles
  • Trust Level 2-3 graduation
  • Investigate / Recon-only / Chain modes
  • Tier 3 target: > 40% recall on planted logic flaws
```

### Phase 2.5: Advanced Features + Knowledge (10-12 minggu)

```
  • Knowledge Graph maturation (success rates from engagement data)
  • Additional vuln classes (smuggling, cache poison, deser)
  • Protocol-level fuzzing engines
  • Differential Analysis Engine
  • Timing Side-Channel Engine
  • Domain knowledge plugins
  • Tier 3.5 (seeded unknown) evaluation
  • SQLite dual-driver (offline mode)
```

### Phase 3.0+: Cross-Engagement Intelligence (ongoing)

```
  • Behavioral Anomaly Engine
  • Binary Boundary Testing
  • Community knowledge sharing
  • Full auto mode (lab/CTF only)
  • Continuous improvement from engagement data
  • Compliance/attestation reports (SOC2/PCI-DSS mapping)
```

**Total to CLI MVP (Phase 0.5)**: ~10-12 minggu dari start
**Total to validated (Phase 0.75)**: ~12-16 minggu dari start
**Total to TUI (Phase 1.0)**: ~18-24 minggu dari start
**Total to PWA (Phase 2.0)**: ~29-37 minggu (~7-9 bulan)
**Total to game-changing (Phase 3)**: ~10-12 bulan

---

## 27. Related Work & Novel Contributions

### 27.1 Related Work

| System | Year | Key Finding | PHANTOM Alignment |
|--------|------|-------------|-------------------|
| **PentestGPT** (Deng et al.) | 2023 | LLM best at PLANNING, worst at EXECUTION. 72% completion with guidance, frequent hallucination. | Validates: LLM for hypothesis, deterministic for execution. |
| **AutoAttacker** (Xu et al.) | 2024 | Poor at novel vectors, overconfident, slow convergence. Multi-step needs longer context. | Validates: verification gate, context manager, honest limits. |
| **CyberSecEval** (Meta) | 2024 | Benchmark for LLM security capabilities. | Should include in Tier 1 evaluation. |
| **ReAct** (Yao et al.) | 2023 | Reasoning+acting paradigm. Tool selection degrades with more tools. Context pollution. | Validates: hierarchical context. PHANTOM extends with exploration graph. |
| **Voyager** (Wang et al.) | 2023 | Skill library that grows. Compositional reuse breakthrough. | Validates: knowledge graph + chain discovery. Closest conceptual match. |
| **Generative Agents** (Park et al.) | 2023 | Multi-agent specialization works for non-overlapping tasks, degrades on cross-cutting. | Challenges: multi-agent assumption. Justifies Phase 0.5 comparison. |

### 27.2 PHANTOM's Novel Contributions

1. **Exploration Graph as security audit trail** — DAGs exist, applying to security hypothesis tracking with conflict edges and finding lineage is new.

2. **Automated vulnerability chain discovery** — No published system systematically discovers multi-step exploit chains across arbitrary vuln types.

3. **Hypothesis-driven testing with falsification** — Paradigm shift from attack-driven to hypothesis-driven, with explicit falsification criteria. PentestGPT has planning but no falsification.

4. **Deterministic confidence scoring** — Rather than trusting LLM confidence (known to be miscalibrated), use deterministic per-vuln-class verification functions with empirically calibrated weights.

5. **Hybrid deterministic + LLM architecture** — Explicit split: deterministic for known patterns, LLM only where reasoning adds value. Reduces cost and increases reliability.

---

## 28. Dual-Use Analysis

### 28.1 Risk Model

PHANTOM is an offensive security tool. Sama seperti Metasploit, Burp, Cobalt Strike — dual-use by nature.

| Risk | Likelihood | Mitigation |
|------|-----------|------------|
| Rogue operator uses against unauthorized target | Medium | Scope Engine mandatory, audit log, can't bypass without code modification |
| Knowledge graph exfiltrated | Low | age encryption at rest, access control |
| Prompt techniques copied by competitor | High | Not a moat anyway — focus on execution quality |
| Mass-scanning destabilizes BB ecosystems | Medium | Rate limiter, stealth profiles, monthly budget caps |
| Novel technique discovered → responsible disclosure? | Medium | Policy: disclose to vendor first, then community |

### 28.2 Responsible Use Policy

1. PHANTOM REQUIRES explicit scope definition. No scope = no execution.
2. All actions logged to decision_log and evidence store (non-deletable audit trail).
3. PHANTOM never auto-submits reports — human must click submit.
4. Novel discoveries: 90-day disclosure timeline to affected vendors before public.
5. PHANTOM is NOT designed for denial-of-service, data exfiltration, or persistent access. These capabilities are explicitly excluded from the architecture.

---

## 29. Tech Stack & Deployment

| Component | Technology | Notes |
|-----------|-----------|-------|
| Core Engine | Go | Reuse ARTEX/norma framework |
| LLM | Claude Opus/Sonnet (pinned versions) | Tiered, model-pinned |
| Bulk LLM | DeepSeek V3 | Cost optimization |
| Embeddings | Nomic Embed v1.5 (768 dims) | Open-source, self-hostable |
| Primary DB | PostgreSQL 15+ + pgvector | All state |
| Browser | Playwright (3-5 context pool) | Only when JS needed |
| Dashboard | SNOW (enhanced) | Port 8778, localhost default |
| HTTP Engine | Custom Go + GuardedClient | TLS fingerprint rotation |
| Evidence | Filesystem + PostgreSQL index + zstd | SHA256 checksums |
| Secrets | age encryption at rest | Decrypt to memory only |
| OOB Server | Built-in DNS+HTTP (port 8553/8554) | Or external (Burp Collaborator) |

**On-premise LLM option**: Llama 3.1 70B / Qwen 2.5 72B for sensitive engagements.

**Deployment**: Single binary, `phantom` CLI. Docker for Juice Shop demo. No Kubernetes needed until Phase 4.

---

## 30. Self-Security (expanded per cross-expert review)

PHANTOM is adversarial software operating in adversarial environments. A
compromised target that detects PHANTOM can craft responses to exploit prompt
injection, manipulate the sanitization pipeline, or fingerprint testing patterns.

### 30.1 Credential Memory Security

**MANDATORY** (not optional — updated per cross-expert review C6):

- All decrypted API keys and tokens MUST be `mlock()`'d via `unix.Mlock()` to prevent swap to disk
- Credential buffers MUST be 3-pass wiped (`unlockAndZero`) when engagement ends or credential rotates
- All credentials use `[]byte`, never `string` (strings are immutable and cannot be zeroed)
- Maximum in-memory credential lifetime: engagement duration (auto-wipe on engagement stop)
- See Design System V3 §62 for full implementation with `lockMemory()` / `unlockAndZero()`

### 30.2 Security Component Interfaces

Security components are first-class Go interfaces (Section 18):

| Interface | Purpose | Implementation |
|-----------|---------|----------------|
| `Sanitizer` | LLM input sanitization, PII redaction, import sanitization | Wraps Design V3 §58 Layer 2 pipeline |
| `AuditLogger` | Persistent decision log with hash chain | Wraps Design V3 §64 audit writer |
| `CredentialStore` | Keychain hierarchy with secure wipe | Wraps Design V3 §62 keychain stack |

### 30.3 Threat Model: PHANTOM as Target

- **Prompt injection via target response**: LLM processes HTTP responses from targets. Mitigated by 4-layer defense (Design V3 §58): boundary markers, content sanitization, evidence grounding, per-agent warnings.
- **Sanitization bypass via truncation**: 4,000-char Anthropic truncation applied AFTER sanitization could expose redacted content. Mitigation: truncate BEFORE sanitization, then re-sanitize after.
- **Testing pattern fingerprinting**: PHANTOM's request patterns are deterministic and fingerprintable. Mitigated by stealth profiles (Phase 2.0, §14) — not available in Phase 0.5-1.
- **Import poisoning**: Burp XML / SARIF imports could contain prompt injection. Mitigated by Dealbreaker #20 and `Sanitizer.SanitizeImport()`.

### 30.4 Authentication Credential Security (added per auth cross-expert review R2)

**Cookie injection model**: The pentester logs in via their own browser and provides
fresh cookies to PHANTOM. PHANTOM never handles SSO/OAuth login flows, MFA challenges,
or credential submission. This eliminates three threat classes:

- **IdP impersonation**: ELIMINATED — PHANTOM never navigates to SSO providers
- **Credential exposure**: ELIMINATED — PHANTOM stores cookies only, not passwords/TOTP secrets
- **MFA fatigue**: ELIMINATED — the human handles all MFA challenges

**What still applies**:

- Cookies MUST be encrypted at-rest (AES-256-GCM, per-engagement DEK via CredentialStore)
  DEK derivation: `HKDF-SHA256(master_key, engagement_id, "phantom-cookie-dek")`.
  Master key from system keychain; DEK derived deterministically per engagement (no
  separate DEK storage). Re-derive on engagement resume using same inputs.
- Cookies MUST be `mlock()`'d in memory (SSO cookies grant access to entire app ecosystems)
  **Go GC limitation (V3.1 R3)**: Go's garbage collector moves heap objects, so `mlock()`
  on a Go `[]byte` pins the current page but GC may copy data to unpinned memory.
  Phase 0.25: accept this limitation — the threat model is co-located swap reading,
  which also implies debugger attach capability (renders mlock moot).
  Phase 0.5: integrate `github.com/awnuber/memguard` for C-allocated `LockedBuffer`.
- **RLIMIT_CORE=0 (V3.1 R3)**: PHANTOM MUST set `RLIMIT_CORE=0` at startup to prevent
  cookie/key exposure in core dumps. One-line fix in `cmd/phantom/main.go`:
  `syscall.Setrlimit(syscall.RLIMIT_CORE, &syscall.Rlimit{Cur: 0, Max: 0})`
- Cookie values MUST NOT enter LLM context — only metadata (domain, expiry, cookie name)
- `EvidenceSanitizer` MUST redact all auth-bearing content in evidence:
  - `Cookie:` request headers → values replaced with `[REDACTED]`
  - `Set-Cookie:` response headers (including folded continuation lines) → values replaced
  - `Authorization: Bearer` and `Authorization: Basic` headers → token/credentials replaced
  - URL query parameters: `?token=`, `?access_token=`, `?api_key=`, `?sid=` → values replaced
  - Active cookie value blocklist: known session values scrubbed from ALL evidence content
    (response bodies, error messages) to prevent target echo attacks leaking cookies to LLM

### 30.5 Dealbreakers #21-23 (added per auth cross-expert review R2)

These join the existing architectural dealbreakers (1-20):

> **Dealbreaker #21: Cookie Scope Restriction**
> PHANTOM MUST NOT inject cookies to domains outside `scope.targets[]`.
> SSO cookies may be valid for multiple apps; PHANTOM self-restricts to target scope only.
> Violation = CRITICAL scope violation → engagement pause + immediate notification.

> **Dealbreaker #22: Expired Cookie Wipe — 60 Seconds Maximum**
> Cookies detected as expired MUST be wiped from memory (`unlockAndZero()`) within 60 seconds.
> Background goroutine `tokenReaper` runs every 30 seconds, checks expiry, wipes and logs.

> **Dealbreaker #23: Auth Event Log Continuity**
> Auth event log MUST be continuous with no gaps. If write fails, engagement MUST pause.
> Hash chain: `event_hash = SHA256(previous_hash || engagement_id || event_type || role || result || created_at)`.
> Genesis hash (V3.1 R3): `SHA256("PHANTOM:" || engagement_id || engagement.created_at)`.
> Genesis hash stored OUTSIDE the database (system keychain on macOS, `~/.phantom/genesis/` file elsewhere).
> InjectAuth() MUST also check cookie validity before injection (closes tokenReaper race window).
> tokenReaper MUST distinguish 401 Unauthorized (triggers expiry) from 403 Forbidden (does NOT).
> This is the sole proof that PHANTOM operated within authorization boundaries.

> **Dealbreaker #24: Client Isolation (ADDED 2026-11-28)**
> Each engagement MUST run in an isolated context. No data (cookies, findings, evidence,
> scope config) may leak between engagements. Database queries MUST always filter by
> `engagement_id`. Core dumps MUST be disabled (`RLIMIT_CORE=0`) to prevent credential
> leakage via crash dumps. PHANTOM refuses to start if core dump disabling fails.

> **Dealbreaker #25: No LLM Code Execution (ADDED 2026-11-28)**
> PHANTOM MUST NEVER execute code generated by an LLM directly (no `exec()`, `eval()`,
> shell injection, or dynamic code compilation from LLM output). LLM output is treated
> as UNTRUSTED DATA — it may only be used as: (a) structured JSON for hypothesis/plan
> generation, (b) text analysis of HTTP responses, (c) natural language for reports.
> Any test execution uses PHANTOM's own deterministic test executor with pre-defined
> test templates. This prevents prompt injection from escalating to RCE.

```go
// tokenReaper enforces Dealbreaker #22.
func (ss *SessionStore) tokenReaper(ctx context.Context) {
    ticker := time.NewTicker(30 * time.Second)
    defer ticker.Stop()
    for {
        select {
        case <-ticker.C:
            ss.mu.Lock()
            for role, session := range ss.sessions {
                if session.IsExpired() {
                    unlockAndZero(session.cookieBytes)
                    delete(ss.sessions, role)
                    ss.authLog.LogWiped(ctx, session.EngagementID, role)
                }
            }
            ss.mu.Unlock()
        case <-ctx.Done():
            return
        }
    }
}
```

### 30.6 norma Framework Dependency

PHANTOM depends on `github.com/Autumn-27/norma` for agent loop, tool system, LLM abstraction, and permission model. This is a critical dependency — if norma changes, PHANTOM breaks. Decision: **vendor as fork** (go.mod replace directive). Merge upstream changes manually per release cycle.

---

## Appendix A: Comparison Table

```
┌────────────────────────────┬──────┬────────┬────────┬─────────┐
│ Capability                 │ Burp │ Nuclei │ ARTEX  │ PHANTOM │
├────────────────────────────┼──────┼────────┼────────┼─────────┤
│ Known vuln scanning        │  ✅  │   ✅   │   ✅   │   ✅    │
│ Business logic testing     │  ❌  │   ❌   │   ⚠️   │   ✅*   │
│ Hypothesis generation      │  ❌  │   ❌   │   ⚠️   │   ✅*   │
│ Finding verification       │  ❌  │   ❌   │   ❌   │   ✅    │
│ Deterministic confidence   │  ❌  │   ❌   │   ❌   │   ✅    │
│ Chain discovery            │  ❌  │   ❌   │   ❌   │   ✅*   │
│ Hypothesis feedback loop   │  ❌  │   ❌   │   ❌   │   ✅    │
│ Scope enforcement          │  ✅  │   ⚠️   │   ❌   │   ✅    │
│ Target safety guardrails   │  ✅  │   ❌   │   ❌   │   ✅    │
│ Learns from engagements    │  ❌  │   ❌   │   ❌   │   ✅*   │
│ Human trust graduation     │  N/A │   N/A  │   ❌   │   ✅    │
│ Existing tool integration  │  ✅  │   ✅   │   ❌   │   ✅    │
│ 6 operational modes        │  ❌  │   ❌   │   ❌   │   ✅    │
├────────────────────────────┼──────┼────────┼────────┼─────────┤
│ * = needs Tier 2+ evaluation to validate                       │
└────────────────────────────────────────────────────────────────┘
```

## Appendix B: Review Credits

Dokumen ini di-improve melalui 2 ronde adversarial review (8 perspektif total):

**Ronde 1 (v1 → v2):**
1. Offensive Security Expert — missing attack classes, naive zero-day, OPSEC
2. System Architect — protocols, fault tolerance, data schemas, timeline reality
3. AI/LLM Engineer — hallucination risk, context windows, cost reality
4. Red Team Operator — scope, safety, false positives, human collaboration

**Ronde 2 (v2 → v3):**
5. Senior Go Implementor — buildability 2.8/10, missing interfaces, boot sequence, ARTEX mapping
6. Devil's Advocate — hypothesis bottleneck, LLM dependency risk, competitive moat, maintenance surface
7. Product Manager — zero UX, trust paradox, workflow integration, operational modes
8. AI Security Researcher — confidence calibration, feedback loop, multi-agent justification, automation paradox

**Ronde 3 (v3 → v3.1) — Authentication Cross-Expert Review:**
9 perspectives, 2 rounds. Round 1 identified auth as BLOCKING (8/8 unanimous).
Round 2 resolved via cookie injection model (9/9 unanimous SETUJU KUAT):
1. Offensive Security Expert — standard pentester workflow, Burp/ZAP model validation
2. System Architect — Guard Layer impact analysis, 3 conflicts eliminated
3. AI/LLM Engineer — AuthContext simplification, zero token leakage, cost reduction
4. Red Team Operator — Dealbreaker #21 adaptation, scope restriction, proven model
5. Implementation Architect — effort reduction 26→8 days, ARTEX code reuse mapping
6. Security Architect — threat model reduction 70%, Dealbreaker #21-23
7. UX Systems Expert — CLI flow design, session status, morning review integration
8. Pentest Workflow Expert — real-world workflow validation, re-inject frequency analysis
9. H1 Intelligence Analyst — bounty data: 80% coverage with 20% effort (sweet spot)

---

*Document version: 3.1*
*Based on: v3.0 + auth cross-expert review (9 perspectives, 2 rounds)*
*Total critique perspectives: 17 (8 original + 9 auth-focused)*
*Date: November 2026*
*Status: Phase 0.25 ~95% Complete (updated 2026-11-28)*

---

## Appendix: Implementation Status Update (2026-11-28)

> **CODEBASE REALITY CHECK**: 5-expert re-analysis against actual PHANTOM codebase
> at `/Users/fachrulmaulana/makan/tools/PHANTOM/` reveals Phase 0.25 is significantly
> more complete than this document originally indicated. This appendix corrects the record.

### Actual Codebase Metrics

| Metric | Value |
|--------|-------|
| Go source files | 190+ |
| Lines of code | ~30,000 |
| Test functions | 283+ |
| Packages (all passing) | 20/20 |
| Build status | CLEAN (zero errors) |

### Phase 0.25 Deliverable Status

| Deliverable | Status | Evidence |
|-------------|--------|----------|
| Cobra scaffold (`cmd/phantom/`) | **DONE** | 9 files, 20+ commands registered (scan, findings, report, export, auth, session, scope, kb, benchmark, status, version, init, config, focus, demo, retest, import, review, stop, pause, resume) |
| Core scan engine (`phantom/`) | **DONE** | 22 files: engine, types, provider, hypothesis, planner, analyzer, executor, judge, claude_cli, recon, prompt, tools, health, ollama, fallback, jsonutil, vulnclass |
| Cookie Injection Auth V3.1 (`auth/`) | **DONE** | 7 files (session, keyring, eventlog, import + tests). AES-256-GCM encryption, HKDF key derivation, tokenReaper, scope-restricted injection, event logging |
| Intelligence: escalation | **DONE** | 4 files, all tests pass |
| Intelligence: chain | **DONE** | 4 files, all tests pass |
| Intelligence: advisory (GHSA) | **DONE** | 6 files, all tests pass |
| Intelligence: WAF evasion | **DONE** | 6 files, all tests pass |
| Intelligence: H1 Intelligence | **DONE** | 8 files, 13 test functions, SQLite backend |
| Deterministic verification (`verify/`) | **DONE** | 10 files, DefaultRegistry with per-class verifiers |
| Endpoint discovery (`discover/`) | **DONE** | 6 files, auto-discover endpoints |
| Evidence chain (`evidence/`) | **DONE** | 2 files, SHA-256 hash chains |
| Mutation engine (`mutation/`) | **DONE** | 4 files, payload mutation |
| Feedback loop (`feedback/`) | **DONE** | 3 files, anti-pattern learning |
| Export/reporting (`export/`) | **DONE** | 8 files: H1 markdown, SARIF, CSV |
| Knowledge base (`kb/`) | **DONE** | 4 files, KB seeding + querying |
| Scope enforcement (`scope/` + `phantomguard/`) | **DONE** | 6 files, GuardedClient with scope check |
| Config system (`phantomcfg/`) | **DONE** | 3 files, YAML config + TieredLLM |
| Tiered LLM (Claude CLI + Qwen3 local + DeepSeek) | **DONE** | FallbackProvider, ClaudeCLI, Ollama health check |
| Benchmark framework (`benchmark/`) | **DONE** | Juice Shop benchmark with golden set |
| Stub commands (init, review, stop, pause, resume, config, scope, retest, import, demo, focus) | **DONE** | All 11 stub commands now have full RunE implementations |
| Trust Graduation Model (4-level) | **DONE** | `trust/` package: level.go (types+config), calibration.go (curve tracker), engine.go (graduation logic), canary.go (adversarial FP injection), session.go (review batch limiter) |
| DB migration management (DDL files) | **DONE** | `migrations/` package: 4 DDL files (engagement_sessions, auth_event_log, hypothesis_feedback, phantom_meta), embedded runner with version tracking, `phantom migrate up/status` CLI |
| Security hardening (phantomguard/) | **DONE** | coredump.go (RLIMIT_CORE=0), csrf.go (constant-time CSRF + origin validation) |
| Genesis hash persistence (auth/) | **DONE** | genesis.go: macOS keychain + Linux file fallback, TOCTOU fix via GetIfValid() |

### Corrections to §26 Phase 0.25

The following statements in §26 are **no longer accurate**:

1. ~~"Cobra scaffold: cmd/phantom/main.go with root command + 12 subcommand stubs"~~ →
   **Already built**: 20+ commands registered, 9 of which have full implementations (scan, findings, report, export, auth set-cookie/import/status, session status/wipe, benchmark, kb)

2. ~~"Two parallel tracks. No user-facing features in this phase."~~ →
   **User-facing features exist**: `phantom scan`, `phantom findings`, `phantom report`, `phantom export` are fully functional

3. ~~"auth/session.go: SessionStore implementation ← NEW (auth R2)"~~ →
   **Already built**: 498-line session.go with AES-256-GCM, HKDF, tokenReaper, scope-enforcement

4. ~~Track B items (KB seeding, GuardedClient, TestAccounts)~~ →
   **All complete**: KB package with seeding, GuardedClient in phantomguard, TestAccounts in phantomcfg

### What Actually Remains for Phase 0.25 Completion

| Item | Effort | Notes |
|------|--------|-------|
| ~~Implement 11 stub commands~~ | ~~1 day~~ | **DONE** — all commands have full RunE |
| ~~DB migration management~~ | ~~1 day~~ | **DONE** — 4 DDL files + embedded runner |
| ~~Trust Graduation Model skeleton~~ | ~~2 days~~ | **DONE** — 5 files in `trust/` package |
| Cookie sanitizer encoding | 0.5 day | Ensure cookie values properly encoded/sanitized |
| Update exit criteria verification | 0.5 day | Run through all exit criteria, document pass/fail |
| **Total remaining** | **~1 day** | |

### Phase 0.5 Impact — ~95% Complete

Codebase: **143 Go files, ~27k LOC, 22 packages, 298 test functions**

**Sprint 1-2: Core Engine** — DONE
- Core engine with hypothesis → test → verification pipeline: **DONE**
- IDOR deterministic verifier: **DONE** (in `verify/`)
- GuardedClient integration: **DONE** (in `guard/`)
- Hypothesis generation → deterministic test → verification: **DONE**

**Sprint 3-4: CLI Commands + Scope** — DONE
- `phantom init / scan / findings / review / status`: **DONE**
- `phantom stop / pause / resume`: **DONE**
- `phantom config`: **DONE**
- Scope enforcement integration: **DONE**

**Sprint 5-6: Reports + Tooling** — DONE
- `phantom report` (5 types × 8 formats incl. ZAP XML, Intigriti): **DONE**
- `phantom retest / export / demo`: **DONE**
- Cost tracking (TrackedProvider + CostTracker): **DONE**
- Evidence integrity (SHA-256 hash chain): **DONE**

**Sprint 7: Integration + Polish** — PARTIAL
- E2E test harness for Juice Shop: **DONE** (in `benchmark/e2e_test.go`)
- Bearer/API-key auth injection: **DONE** (in `auth/header_auth.go`, `auth/injector.go`)
- Trust graduation model: **DONE** (in `trust/`)
- Single-agent vs multi-agent comparison: **DEFERRED** (insufficient data for comparison)
- `phantom scan juice-shop --profile demo`: **PARTIAL** (scan works, profile flag TBD)

**Exit Criteria Status**:
- > 90% IDOR recall on Juice Shop: **PENDING VALIDATION** (harness built, needs live Juice Shop run)
- Pentester can run complete engagement from CLI: **DONE** (scan → review → report → export)

Estimated remaining for Phase 0.5: ~1 week (profile flag + live Juice Shop validation run)

### Phase 0.75 Impact — Infrastructure Built

Codebase: **150 Go files, ~28k LOC, 22 packages, 310 test functions**

**Tier 2 Benchmark Targets** — DONE
- Juice Shop v17 (33 known vulns): **DONE**
- DVWA v1.10 (19 known vulns): **DONE** (`benchmark/dvwa_vulns.go`)
- WebGoat v2023.8 (20 known vulns): **DONE** (`benchmark/webgoat_vulns.go`)
- docker-compose for all three: **DONE**

**Validation Gate** — DONE
- 7-criteria gate evaluator: **DONE** (`benchmark/gate.go`)
- `phantom validate` command: **DONE** (`cmd/phantom/validate_cmd.go`)
- ComputeGateMetrics from engagement data: **DONE**
- FormatGateResult human-readable output: **DONE**
- Gate tests (6 tests): **DONE**

**Coverage Entropy** — DONE
- Shannon entropy tracker: **DONE** (`phantom/entropy.go`)
- Tunnel vision detection (>30% threshold): **DONE**
- Integrated into engine Run loop: **DONE**
- Coverage report in EngineResult: **DONE**
- Entropy tests (6 tests): **DONE**

**SSO Redirect Detection** — DONE
- 15 SSO/OAuth URL patterns: **DONE** (`phantomguard/client.go`)
- Query parameter detection (redirect_uri, SAMLRequest): **DONE**
- ErrSSORedirect sentinel error: **DONE**

**Gate Criteria Status** (all require live benchmark runs):
- Precision >70%: **PENDING** (needs Tier 2 runs)
- Novelty >1: **PENDING**
- Cost/finding <$30: **PENDING**
- Time-to-first <2h: **PENDING**
- Review time <15min: **PENDING**
- Remediation rate >80%: **PENDING**
- User satisfaction (5 testers): **PENDING**

Estimated remaining for Phase 0.75: ~2-3 weeks (live benchmark runs + iteration)

### Phase 1.0 Impact — Foundation + TUI Launch

Codebase: **157 Go files, ~29.3k LOC, 23 packages, 335 test functions**

**TUI (bubbletea + lipgloss)** — DONE
- NIGHTFALL design system: **DONE** (`tui/theme.go`)
- 4 views: Dashboard, Scan, Findings, Review: **DONE** (`tui/app.go`)
- Engine event bridge (hypothesis/finding/round streaming): **DONE** (`tui/bridge.go`)
- Finding review with cognitive forcing questions: **DONE**
- `phantom scan --tui <target>`: **DONE** (`cmd/phantom/scan.go`)
- TUI tests (8 tests): **DONE**

**Scan Profile System** — DONE
- 5 built-in profiles: bug_bounty, recon, demo, deep, stealth: **DONE** (`phantomcfg/profile.go`)
- `--profile` flag with explicit override support: **DONE**
- Profile tests (7 tests): **DONE**

**Import: subfinder JSON + OpenAPI spec** — DONE
- Subfinder JSONL parser (host/source extraction): **DONE** (`cmd/phantom/import_cmd.go`)
- OpenAPI/Swagger parser (JSON + YAML, all methods/paths): **DONE**
- Auto-detection for both formats: **DONE**
- Import tests (10 tests): **DONE**

**Engine Event System** — DONE
- EventCallback interface: **DONE** (`phantom/types.go`)
- 3 event types: Hypothesis, Finding, RoundComplete: **DONE**
- Zero-overhead when no callback set: **DONE**
- Emissions wired into engine Run loop: **DONE**

**Hybrid Execution** — ALREADY DONE (prior phases)
- 5 deterministic verifiers (IDOR, SQLi, XSS, SSRF, auth bypass): **DONE**
- Guided Payload Mutation Engine: **DONE**
- Feedback loop with anti-patterns: **DONE**
- Composite confidence scoring: **DONE**

**Phase 1.0 Deliverable**: `phantom scan target.com --profile bug_bounty --tui` ✓

### Phase 2.0 Impact — Chain Discovery, Defense Bypass, Watch Mode, Report Engine

Codebase: **168 Go files, ~31.3k LOC, 25 packages, 353 test functions**

**Chain Discovery Engine** — DONE
- Multi-hop exploit chain detection via DFS graph traversal: **DONE** (`phantom/chain/discovery.go`)
- Hypothetical chain steps for missing findings: **DONE**
- Severity escalation across chains: **DONE**
- `phantom chains --max-depth N`: **DONE** (`cmd/phantom/chains_cmd.go`)
- Chain discovery tests (8 tests): **DONE**

**Adaptive Defense Bypass Module** — DONE
- Technique success/failure tracking with historical ranking: **DONE** (`phantom/waf/adaptive.go`)
- Automatic pruning of 0% success techniques: **DONE**
- Best technique selection per vuln class: **DONE**
- Bypass report with per-technique stats: **DONE**

**Watch Mode** — DONE
- Event-driven continuous monitoring with 4 trigger types: **DONE** (`phantom/watch/watch.go`)
- Budget enforcement (monthly token + request caps): **DONE**
- Target management and event log: **DONE**
- `phantom watch --target URL --interval 24h`: **DONE** (`cmd/phantom/watch_cmd.go`)
- Watch mode tests (7 tests): **DONE**

**Report Engine** — DONE
- 5 platform outputs: HackerOne, Bugcrowd, Intigriti, SARIF, Markdown: **DONE** (`phantom/report/engine.go`)
- Anti-pattern checking before submission: **DONE**
- Executive summary with severity distribution: **DONE**
- Report engine tests (7 tests): **DONE**

**Scan Modes** — DONE
- `--mode investigate` (full hypothesis → test → verify cycle): **DONE**
- `--mode recon` (endpoint + stack discovery only, no exploitation): **DONE**
- `--mode chain` (re-evaluate existing findings for chains): **DONE**
- Mode validation and engine-level branching: **DONE**

**Trust Level 2-3 Graduation** — DONE
- Trust engine wired into scan flow: **DONE** (`cmd/phantom/scan.go`)
- `phantom trust` — graduation status display with calibration curve: **DONE** (`cmd/phantom/trust_cmd.go`)
- `phantom trust graduate` — attempt level advancement: **DONE**
- `phantom trust review <id> accept|reject` — record human decisions: **DONE**
- Trust config in `~/.phantom/config.yaml`: **DONE** (`phantomcfg/config.go`)

**Phase 2.0 Deliverable**: `phantom scan target.com --mode investigate --profile bug_bounty` ✓
`phantom chains`, `phantom watch`, `phantom trust` ✓

### Phase 2.5 Impact — Differential Analysis, Timing Engine, KB Maturation, Compliance, SQLite Offline

Codebase: **191 Go files, ~36k LOC, 30 packages, 438 test functions**

**Differential Analysis Engine** — DONE
- Multi-sample baseline vs payload HTTP response comparison: **DONE** (`phantom/differential/engine.go`)
- 6 diff types: status code, body length, content, headers, timing, reflection: **DONE**
- Configurable anomaly threshold and sample count (WithSamples, WithAnomalyThreshold): **DONE**
- FormatResult human-readable output: **DONE**
- Differential engine tests (8 tests): **DONE**

**Timing Side-Channel Engine** — DONE
- Statistical timing analysis with warmup rounds: **DONE** (`phantom/timing/engine.go`)
- Measure single endpoint (mean, median, stddev, min, max, p95, CV): **DONE**
- Compare two endpoints with z-score verdict (slower/faster/no_difference): **DONE**
- CompareResults for pre-computed stats: **DONE**
- FormatComparison output: **DONE**
- Timing engine tests (8 tests): **DONE**

**Additional Verifiers** — DONE
- Request Smuggling (CWE-444): CL/TE desync probe, follow-up poisoning detection: **DONE** (`phantom/verify/smuggling.go`)
- Cache Poisoning (CWE-349): 4 unkeyed header probes, 3-step cache verification with canary: **DONE** (`phantom/verify/cache_poison.go`)
- Deserialization (CWE-502): Java/PHP/Python/.NET probes, error marker + timing anomaly detection: **DONE** (`phantom/verify/deserialization.go`)
- 8 total verifiers in DefaultRegistry: **DONE** (`phantom/verify/registry.go`)

**KB Maturation** — DONE
- Engagement outcome tracking table (kb_engagement_outcomes): **DONE** (`kb/maturation.go`)
- RecordOutcome, RecordOutcomeBatch for technique results: **DONE**
- TechniqueEffectiveness — success rate + confidence scoring per technique: **DONE**
- VulnClassEffectiveness — aggregated success rates per vuln class: **DONE**
- TopTechniquesForClass — best-performing techniques for a given class: **DONE**
- MaturationSummary — overall stats: **DONE**
- Auto-wired: engine records outcomes on finding write and verification failure: **DONE** (`phantom/engine.go`)
- KB maturation tests (7 tests): **DONE**

**Compliance Mapping** — DONE
- SOC2 Trust Service Criteria mapping (14 CWEs → CC6.x/CC7.x controls): **DONE** (`phantom/export/compliance.go`)
- PCI-DSS v4.0 mapping (14 CWEs → Req 1/3/6/7/8/11 controls): **DONE**
- EnrichWithCompliance — add controls to findings: **DONE**
- ComplianceSummary — framework → violated controls aggregation: **DONE**
- Compliance tests (6 tests): **DONE**

**SQLite Offline Mode** — DONE
- Pure-Go SQLite driver (modernc.org/sqlite) for offline operation: **DONE** (`phantom/offline/sqlite.go`)
- Full schema: KB, maturation, explorations, nodes, edges, trust: **DONE**
- WAL mode + busy timeout for concurrent access: **DONE**
- IsSQLite DSN detection: **DONE**
- DatabaseConfig.Driver field ("postgres" or "sqlite"): **DONE** (`phantomcfg/config.go`)
- SQLite offline tests (6 tests): **DONE**

**Protocol-Level Fuzzing Engine** — DONE
- 37 HTTP probes across 5 categories (method, header, body, encoding, chunked): **DONE** (`phantom/fuzzer/engine.go`)
- Probe categories: method fuzzing (TRACE, FAKEVERB), header abuse (oversized, null, CRLF, XFF), body oddities (GET+body, nested JSON, XXE), chunked malformed, encoding/path (traversal, double-encode, null-in-path): **DONE**
- Anomaly detection: compares response vs baseline (500 errors, stack trace, reflected input, CRLF, path traversal): **DONE**
- FormatCampaign human-readable output: **DONE**
- Fuzzer engine tests (9 tests): **DONE**

**Domain Knowledge Plugins** — DONE
- Plugin interface: Name, Domain, PriorityEndpoints, BusinessRules, HighValueParams, CustomPayloads: **DONE** (`phantom/domain/plugin.go`)
- Registry with Register, Detect (by stack hints + endpoint patterns), All: **DONE**
- E-Commerce plugin: 10 endpoints, 6 business rules, 6 params, business_logic payloads: **DONE** (`phantom/domain/ecommerce.go`)
- Fintech plugin: 10 endpoints, 6 business rules, 5 params, business_logic payloads: **DONE** (`phantom/domain/fintech.go`)
- Healthcare plugin: 8 endpoints, 5 business rules, 5 params: **DONE** (`phantom/domain/healthcare.go`)
- SaaS plugin: 10 endpoints, 6 business rules, 6 params, SSRF payloads: **DONE** (`phantom/domain/saas.go`)
- DefaultRegistry with 4 built-in plugins: **DONE**
- Domain plugin tests (15 tests): **DONE**

**Tier 3.5 Seeded Unknown Evaluation** — DONE
- 17 planted vulnerabilities across 6 categories: **DONE** (`benchmark/seeded.go`)
- Categories: chained (3), business_logic (3), timing_leak (2), protocol_quirk (3), auth_edge_case (3), data_leak (3): **DONE**
- 3 difficulty levels: easy (7), medium (6), hard (4): **DONE**
- SeededServer mock HTTP server implementing all 17 vulnerabilities: **DONE**
- ScoreSeeded with per-category and per-difficulty breakdown: **DONE**
- FormatSeededResult human-readable report: **DONE**
- Tier 3.5 tests (18 tests): **DONE**

**Phase 2.5 Deliverable**: Differential & timing analysis, protocol fuzzing, domain-aware testing, KB maturation, compliance mapping, SQLite offline, Tier 3.5 seeded evaluation ✓

### Phase 3.0 Impact — Behavioral Anomaly, Binary Boundary, KB Sharing, Auto Mode, Continuous Improvement, Attestation

Codebase: **203 Go files, ~39k LOC, 34 packages, 512 test functions**

**Behavioral Anomaly Engine** — DONE
- Rate limit consistency detection across HTTP methods: **DONE** (`phantom/anomaly/engine.go`)
- Auth decay detection with progressively weaker tokens: **DONE**
- Error pattern analysis for verbose error disclosure: **DONE**
- Timing cluster detection for bimodal distribution: **DONE**
- Response fingerprint comparison for behavioral drift: **DONE**
- 6 anomaly types: rate_limit, auth_decay, error_pattern, timing_cluster, fingerprint_drift, behavioral: **DONE**
- FormatAnomalies human-readable output: **DONE**
- Anomaly engine tests (17 tests): **DONE**

**Binary Boundary Testing** — DONE
- 32 probes across 5 categories: **DONE** (`phantom/boundary/engine.go`)
- Integer overflow/underflow: int32/int64 boundary values: **DONE**
- Format string probes: %s, %x, %n, %p detection: **DONE**
- Type confusion: null, boolean, nested object injection: **DONE**
- Buffer boundary: oversized strings, repeated patterns: **DONE**
- Anomaly detection: overflow indicators, stack traces, format string processing, size anomalies: **DONE**
- Boundary engine tests (12 tests): **DONE**

**Community Knowledge Sharing (KB Export/Import)** — DONE
- ExportKB: techniques, conditions, links, outcomes to portable JSON bundle: **DONE** (`kb/share.go`)
- ImportKB: merge by source_id (skip existing, insert new), transactional: **DONE**
- WriteBundle/ReadBundle: JSON file I/O with version validation: **DONE**
- ExportBundle, ImportResult types: **DONE**
- KB sharing tests (7 tests): **DONE**

**Full Auto Mode (Lab/CTF Only)** — DONE
- Controller with Activate/Deactivate/Pause/Resume state machine: **DONE** (`phantom/automode/controller.go`)
- Safety gates: RequireLabScope, production URL detection (isProductionLikely): **DONE**
- ShouldContinue: checks context, mode, rounds, findings, duration limits: **DONE**
- DefaultConfig: 50 rounds, 8h duration, 200 findings, 2s pause, require lab scope: **DONE**
- FormatStatus human-readable output: **DONE**
- Auto mode tests (18 tests): **DONE**

**Continuous Improvement from Engagement Data** — DONE
- Technique success rate analysis and weight tuning: **DONE** (`phantom/improve/engine.go`)
- Boost threshold 0.7, penalty threshold 0.2: **DONE**
- Weight clamped between 0.1 and 5.0: **DONE**
- ClassPerformance aggregation, TopPerformers/Underperformers: **DONE**
- FormatReport human-readable improvement report: **DONE**
- Improvement engine tests (12 tests): **DONE**

**Compliance/Attestation Report Generator** — DONE
- GenerateAttestation: full compliance report from findings: **DONE** (`phantom/export/attestation.go`)
- SOC2 (7 controls: CC6.1-CC6.7, CC7.1-CC7.2) framework attestation: **DONE**
- PCI-DSS (6 controls: Req 1/3/6/7/8/11) framework attestation: **DONE**
- Per-control pass/fail with finding references: **DONE**
- Executive summary with overall risk assessment: **DONE**
- CWE-specific remediation text for 15 common CWEs: **DONE**
- FormatAttestation human-readable report: **DONE**
- Attestation report tests (8 tests): **DONE**

**Phase 3.0 Deliverable**: Behavioral anomaly detection, binary boundary testing, KB community sharing, full auto mode (lab/CTF), continuous improvement, SOC2+PCI-DSS attestation reports ✓
