[![M8ven Score](https://m8ven.ai/badge/mcp/apumiaaifund/quote-pulse-demo)](https://m8ven.ai/mcp/apumiaaifund/quote-pulse-demo?s=readme)

---
project: quote-pulse
category: Vertical B2B SaaS & CNC Quoting Intelligence
verified: true
_synthetic: false
preservation: 100.0%
---

# QuotePulse — Deterministic Machine Shop Quoting Intelligence & Variance Engine

**QuotePulse** is a turnkey vertical SaaS & Go-To-Market kit built for **Independent US CNC & Job Machine Shops** ($149/month per shop flat-rate pricing model).

## Core Architecture (Zero-Float Setup & Margin Precision)
* **`app/quoting_engine.py`**: 28-digit `Decimal` Quoted-vs-Actual variance calculator (integer minutes & cents — eliminates IEEE 754 float drift on CNC setup/run margin erosion).
* **`app/main.py`**: 1-Click Win/Loss Capture (`won`, `lost_price`, `lost_lead_time`, `ghosted`) & basis-point Quote Hit Rate diagnostics.
* **`db/schema.sql`**: PostgreSQL / Supabase schema for ERP-agnostic CSV job imports.
* **`docs/`**: CNC Estimator Sales Playbook & Non-ERP Overlay Positioning Guide.
* **`tests/`**: Pytest deterministic verification suite.

## Commercial Source Code & Private Repo Access ($199)
Instant read-only GitHub repository provisioning via Stripe, Apple Pay, or PayPal: **[Buy QuotePulse CNC Commercial Kit ($199) ↗](https://app.lava.top/products/156bb2f1-d134-4852-a4a1-c25b404ff556)**
