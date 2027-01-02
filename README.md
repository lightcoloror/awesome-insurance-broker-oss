# Awesome Insurance Broker

[English](README.md) · [中文](README.zh-CN.md) · [More Open-Source Tools](https://tuyujia.com.cn/acan/tools.html#repos)

## 30-Second Problem

Comparing insurance policy terms or drafting public explainers is a high-consequence workflow that commonly breaks in three ways:

1. **Second-hand quotes without primary verification**: relying on screenshots or outdated blog posts without recording the issuing body, document number, version, and effective date.
2. **Apples-to-oranges comparisons**: mixing model clauses, actual product filings, and marketing brochures—or treating an unfound exclusion as proof that none exists.
3. **Untraceable updates**: when regulations or policy wordings change, teams cannot trace which published claims are affected or verify corrections.

This repository is a **zero-dependency, blank-template verification kit** (1 curated public-source index + 1 zero-PII underwriting/claims 20-Q&A compliance guide + 9 linked Markdown templates) that standardizes primary-source lookup, side-by-side comparison, pre-publication review, and versioned corrections.

## Review Workflow

```mermaid
flowchart LR
    A["Locate Official Primary Source (resources.md · 4 Public Portals)"] --> B["Record Source Card (templates/source-card.md · 10 Fields)"]
    B --> C["Compare Terms Like-for-Like (templates/compare-terms.md · 7 Dimensions)"]
    C --> D["Pre-Publish Compliance Check (templates/review.md · 6 Checkpoints)"]
    D --> E["Public Explainer or Internal Archive (Zero PII · Zero Guarantees)"]
    E --> F["Track Version Changes & Corrections (templates/correction.md · 8 Fields)"]
    F --> D
```

## 1-Line Quickstart

> Clone and copy the 4 blank templates to a working folder **outside** this repository before filling anything in:

```sh
git clone https://github.com/lightcoloror/awesome-insurance-broker-oss.git && mkdir -p my-insurance-review && cp awesome-insurance-broker-oss/templates/*.md my-insurance-review/
```

## Repository Inventory (16 Files Total)

| Goal | File | Verified Structure |
| --- | --- | --- |
| Find official primary texts | [resources.md](resources.md) | **4** authoritative PRC public portals (State Council Policy Library, NFRA Disclosure Portal, Insurance Association of China, Life/Health Product Info Lookup Guide); links only, no redistributed copies |
| Save a traceable citation | [templates/source-card.md](templates/source-card.md) | **10** structured fields + **3** checklists separating publication date, effective date, and access date |
| Compare two public texts | [templates/compare-terms.md](templates/compare-terms.md) | **7** comparison dimensions + **3** checklists (mark missing facts as unverified; never rank mismatched scopes) |
| Audit a draft before release | [templates/review.md](templates/review.md) | **6** compliance checkpoints + **4-column** gap log (strip absolute claims, separate quotes from commentary, check for PII) |
| Log and verify a correction | [templates/correction.md](templates/correction.md) | **8** change-tracking fields + **3** checklists (requires re-passing `review.md`) |
| Look up underwriting & claims Q&A (zero-PII) | [docs/underwriting-claims-20qa.md](docs/underwriting-claims-20qa.md) | **20** common health-insurance Q&As (`SYN-QA-01`–`20`) + **1-page** compliance redline & forbidden-word card |
| Inventory family protection needs | [templates/01-family-protection-needs-inventory.md](templates/01-family-protection-needs-inventory.md) | Synthetic example (`SYN-FAM-2027-01`) separating `0` from `待核` with consent-first checklist |
| Summarize existing policies safely | [templates/02-existing-policy-summary-card.md](templates/02-existing-policy-summary-card.md) | Synthetic example (`SYN-POL-01`–`04`) preventing shared-sum-assured double counting |
| Prepare pre-underwriting records | [templates/03-pre-underwriting-material-checklist.md](templates/03-pre-underwriting-material-checklist.md) | Synthetic timeline (`SYN-UW-2027-01`); organize existing reports only, never self-order tests |
| Log an annual policy review | [templates/04-annual-policy-review-record.md](templates/04-annual-policy-review-record.md) | 8 triggers + neutral 3-path choice (`Path A: Keep as-is` first) + 5 switch-risk checks |
| Share a 1-page annual checkup | [templates/family-annual-checkup-1page.md](templates/family-annual-checkup-1page.md) | Client-facing printable **12-item** traffic-light self-check (0 insurer/product/PII fields) |

## Scope & Compliance Boundaries

- **Good fit**: structured public-source research, term-by-term verification, pre-release compliance review, and auditable corrections for insurance brokers and researchers.
- **Strict redlines**:
  1. **No product/insurer endorsements or case advice**: templates verify public text only and never constitute underwriting/claims guarantees or individual advice.
  2. **Zero PII or filled records**: never commit client records, policies, medical files, filled templates, screenshots, or private attachments to this repository.
  3. **Primary text required**: search hits serve only as leads until the primary official text is opened and verified.

## License & Author

Licensed under [CC BY-SA 4.0](LICENSE). External official portals retain their respective terms and notices.

By [Bingcan (Lucas) Huang](https://tuyujia.com.cn/acan/) · [Other Tools](https://tuyujia.com.cn/acan/tools.html) · [CV](https://tuyujia.com.cn/acan/cv/index.html)
