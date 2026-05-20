# AgenticEOCRAG — Full EOC Document Intelligence Platform

> **Status:** Phase 1 (Lexical RAG, 9 supplemental benefit categories) → Building toward Phase 2 (Agentic extraction, structured DB, full EOC coverage)

---

## Vision

This project is building toward a **complete EOC intelligence platform** — not just a chatbot that answers questions about 9 supplemental benefits, but a system that extracts, structures, and analyzes every dimension of every Medicare EOC document automatically.

```
TODAY (Phase 1)                    TARGET (Phase 2+)
────────────────────               ──────────────────────────────────
Query → Lexical RAG                Upload → Extraction Agents
     → GPT answers                         → Structured DB
     9 benefit categories                       ↓
                                   Query → DB lookup (standard fields)
                                         → RAG (open-ended synthesis)
                                         → Analytics (cross-plan)
                                         → Agent (persona scenarios)
```

The chatbot is not the product. **The structured EOC dataset is the product.** The chatbot is one interface to it.

---

## What an EOC document actually contains

```
EOC Document (150–300 pages)
│
├── PLAN IDENTITY
│   ├── Plan type (HMO/PPO/PFFS/SNP), Contract/Plan ID (H-number)
│   ├── Service area (counties, zip codes)
│   ├── Premium & deductibles, Maximum Out-of-Pocket (MOOP)
│
├── MEDICAL COST STRUCTURE          ← Phase 2 target
│   ├── PCP / Specialist / ER / Urgent Care copay
│   ├── Inpatient hospital (per day / per stay)
│   ├── Outpatient surgery, Imaging, Labs, Preventive care
│   ├── Mental health, Dialysis, Ambulance, Home health
│
├── PRIOR AUTHORIZATION MAP         ← Phase 2 target (high value)
│   ├── Which services require PA / which don't
│   ├── Step therapy rules, Referral requirements
│
├── DRUG COST STRUCTURE             ← Phase 1 partial, Phase 2 complete
│   ├── Deductible stage, Initial coverage, Coverage gap, Catastrophic
│   ├── Mail order pricing, Specialty drug rules
│
├── NETWORK STRUCTURE               ← Phase 2 target
│   ├── In-network vs out-of-network rules
│   ├── Out-of-area emergency coverage, Continuity of care
│
├── SUPPLEMENTAL BENEFITS           ← Phase 1 complete (9 categories)
│   └── OTC/Flex, Dental, Vision, Hearing, Meals, Transport,
│       Telehealth, Fitness/Wellness, SSBCI/Utility Flex
│
├── MEMBER RIGHTS & APPEALS         ← Phase 2 target
│   ├── Grievance process, Coverage decision timelines
│   ├── Appeals process, Disenrollment rules
│
└── ELIGIBILITY & ENROLLMENT        ← Phase 2 target
    ├── SNP eligibility conditions, Enrollment periods
    └── Coordination of benefits (dual eligibles)
```

**Phase 1 covers ~15% of EOC document content. Phase 2 targets 100%.**

---

## Intelligence layers unlocked by full extraction

| Layer | Description | Phase 1 | Phase 2 |
|---|---|---|---|
| **1 — Field extraction** | "What is the PCP copay for Plan A?" | Supplemental only | All fields |
| **2 — Cross-plan comparison** | "Compare ER copays across 5 plans" | 9 categories | All fields |
| **3 — Persona analysis** | "Rank plans by annual cost for a diabetic on insulin" | Not possible | Enabled |
| **4 — Competitive intel** | "Where is Aetna stronger than UHC in Florida?" | Not possible | Enabled |
| **5 — Anomaly detection** | "This plan's ER copay is 3× market average" | Not possible | Enabled |
| **6 — Regulatory compliance** | "Which plans have non-standard grievance timelines?" | Not possible | Enabled |

---

## Target architecture (Phase 2)

```
Document upload: H1045-057-000.pdf
        │
        ▼
Extraction Agent runs ONCE at index time (~30–60 sec, ~$0.10–0.30/doc)
        │
        ├── Pass 1: Structure discovery → map sections/appendices
        ├── Pass 2: Medical cost extraction → Benefits Chart
        ├── Pass 3: Prior auth extraction → PA appendix
        ├── Pass 4: Drug cost extraction → Part D section (all 4 stages)
        ├── Pass 5: Supplemental benefits → current 9 categories
        └── Pass 6: Network, eligibility, member rights
        │
        ▼
Structured DB: one complete record per plan (~150–200 fields)
        │
        ├── Quick Insights → direct DB queries, no RAG
        ├── Persona analysis → agent calculates scenario costs from DB
        ├── Competitive intel → analytics across all 898 plans
        ├── Anomaly detection → statistical comparison vs market
        └── RAG stays → open-ended synthesis, novel/edge questions
```

---

## Current architecture (Phase 1)

```
┌─────────────────────────────────────────────────────────────────────────┐
│  UPLOAD TIME  (once per document)                                       │
│                                                                         │
│  PDF → PageIndex.fromPdf(buffer)                                        │
│      → TreeNode[] structure (hierarchical sections with summaries)      │
│      → saved as /tmp/hw-tree-index/<uuid>.json                         │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│  QUERY TIME  (three-phase pipeline)                                     │
│                                                                         │
│  Phase 0: Query rewrite + category classification (gpt-4o-mini)        │
│  Phase 1: Keyword pre-filtering (BM25-style, BENEFIT_SYNONYMS map)      │
│  Phase 2: Per-doc node selection (gpt-4o-mini, category instructions)   │
│  Phase 3: Answer generation with grounding (gpt-4o streaming)          │
└─────────────────────────────────────────────────────────────────────────┘
```

### Key files

| File | Role |
|---|---|
| `app/api/chat/route.js` | Core RAG pipeline — all 3 phases, category patterns, extraction schemas |
| `app/api/upload/route.js` | PDF ingestion — PageIndex.fromPdf() |
| `app/api/index-pdf/route.js` | Re-indexing endpoint |
| `app/page.jsx` | Full chat UI — Quick Insights cards (9 categories), plan selector, chart engine |
| `lib/treeIndex.js` | Tree node utilities — save/load index, getNodes, getNodeContents (relevance-ordered) |

---

## Phase 2 implementation plan

### Step 1 — Expand extraction schema (3–5 weeks)
Define ~150–200 fields across all EOC sections. Data modeling exercise — no code change until schema is finalized.

### Step 2 — Build extraction agents per section (6–10 weeks)
```
BenefitsChartAgent   → reads copay table, extracts all rows
DrugCoverageAgent    → reads Part D section, all 4 stages, all 5 tiers
PriorAuthAgent       → reads PA appendix, extracts all rules as structured list
SupplementalAgent    → current 9 categories, moved to index time
NetworkAgent         → service area, referral rules, out-of-area coverage
EligibilityAgent     → SNP conditions, enrollment periods, MOOP
```

### Step 3 — Structured DB (3–5 weeks, parallel with Step 2)
One record per plan. All fields populated at index time. Queryable by plan, payor, state, benefit type, field value. Current RAG pipeline stays as fallback for open-ended queries.

### Step 4 — Insight layers (3–5 weeks per layer)
- Cross-plan analytics queries
- Persona cost calculator (annual out-of-pocket scenarios)
- Anomaly detection (vs market average)
- Competitive intelligence dashboard

---

## Setup

```bash
npm install
cp .env.example .env.local
# Fill in PAGEINDEX_API_KEY in .env.local
npm run dev
# → http://localhost:3000
```

## Environment variables

| Variable | Description |
|---|---|
| `PAGEINDEX_API_KEY` | Required — used by pageindex library + OpenAI calls |
| `INDEXING_MODEL` | `gpt-4o-mini` — TOC extraction + summaries at upload time |
| `SELECTION_MODEL` | `gpt-4o-mini` — node selection at query time |
| `ANSWER_MODEL` | `gpt-4o` — answer generation |
| `MAX_NODES_PER_QUERY` | `4` — max nodes in answer context per doc |
| `MAX_CONTEXT_CHARS` | `75000` — total context budget across all docs |

## Deploy to Vercel

```bash
vercel --prod
# Add PAGEINDEX_API_KEY in Vercel dashboard → Settings → Environment Variables
```
