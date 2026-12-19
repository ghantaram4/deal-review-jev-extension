# Multi-Agent Deal Review — JEV Vendor Extension
**AI Engineering Portfolio | Multi-Agent System + Vendor Integration**

Extends the multi-agent deal review pipeline with a **JEV (Joint Enterprise Vendor)** routing layer. Adds vendor-specific compliance rules, report generation, and cross-vendor response normalization on top of the core three-agent review system.

---

## Architecture

```
Deal Document (JSON)
      │
      ▼
  [Extractor]                ← parse & validate deal terms
      │
      ▼
  [Policy Engine]            ← core lending rules
      │
      ▼
  [Vendor Router]            ← route to JEV vendor pipeline
      │
      ├── [JEV Compliance]   ← vendor-specific regulatory checks
      ├── [JEV Financial]    ← vendor payment terms analysis
      └── [JEV Risk]         ← vendor collateral rules
      │
      ▼
  [Vendor Response           ← normalize JEV response format
   Normalizer]                  to standard review schema
      │
      ▼
  [Aggregator]               ← merge vendor + internal findings
      │
      ▼
  [Human Review]             ← approval gate with audit token
      │
      ▼
  Decision + Audit Trail (SQLite)
```

---

## What This Extension Adds

| Feature | Base Pipeline | JEV Extension |
|---|---|---|
| Vendor Routing | None | Route deals to JEV vendor |
| Compliance Rules | Internal only | Internal + JEV-specific rules |
| Report Format | Standard JSON | JEV-normalized + standard |
| Response Handling | Direct | Cross-vendor normalization |

---

## Tech Stack

| Component | Implementation | Purpose |
|---|---|---|
| Vendor Integration | JEV routing layer | Vendor-specific deal evaluation |
| Response Normalization | Schema mapper | Standardize vendor outputs |
| Agent Framework | Multi-specialist panel | Compliance + Financial + Risk |
| Persistence | SQLite | Full audit trail |

---

## Project Structure

```
deal-review-jev-extension/
│
├── deal_review.py              ← Pipeline with JEV vendor routing
├── data/
│   ├── good.json               ← Deal documents
│   ├── evaluation.json         ← Expected outcomes
│   └── vendor_generate_report.json  ← JEV report fixtures
├── tests/                       ← Unit tests
├── tools/                       ← Release scanning
├── validation/                  ← Results
├── .github/workflows/           ← CI pipeline
├── requirements.txt
├── LICENSE                      ← MIT
└── README.md
```

---

## Setup & Usage

```bash
python -B deal_review.py review data/good.json --vendor jev
python -B deal_review.py evaluate
python -B -m unittest discover -s tests -v
```
