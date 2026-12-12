<div align="center">

# WebIntel 360°

### Institutional Website Intelligence, Technical SEO, AEO & GEO Research

**A data-driven case study of Lachoo Memorial College, Jodhpur, India**

![WebIntel 360 project cover](assets/Project_Cover.png)

**Version 2.0 · Independent research portfolio · December 2026**

[Executive Summary](reports/Executive_Summary.pdf) • [Master Report](reports/Master_Research_Report.pdf) • [Solution Handbook](reports/Technical_Solution_Handbook.pdf) • [Excel Dashboard](baseline/dashboard/SEO_Analytics_Dashboard.xlsx)

</div>

## Overview

WebIntel 360° is an independent, evidence-based website intelligence and digital optimization case study examining the public-facing website of Lachoo Memorial College (https://lachoomemorial.org/). It integrates technical SEO, web performance, indexing, accessibility, structured data, Answer Engine Optimization (AEO) and Generative Engine Optimization (GEO) into a structured research portfolio.

The objective is not to build another website or SEO tool, but to transform automated audit data into meaningful insights, practical remediation recommendations and executive-level documentation. Particular emphasis is placed on cross-tool comparison, evidence quality and distinguishing potential issues from verified defects.

## Research objectives

- Assess institutional website health and search discoverability.
- Compare audit results across matched URLs and identify agreements and discrepancies.
- Develop prioritized technical recommendations with implementation and validation criteria.
- Evaluate AI search readiness and answer-oriented content without assuming guaranteed rankings or citations.
- Communicate findings through research reports, data visualization and executive presentations.

## Research at a glance

| Metric | Result | Scope |
| --- | ---: | --- |
| Unique URLs analyzed | 50 | Original crawler coverage |
| Distinct audit tools | 3 | Crawler A, Tool B, SAGE |
| Page-level observations | 63 | 50 + 12 + 1, overlapping URLs |
| Average SEO score | 81.28 / 100 | Crawler A, 50 URLs |
| Average SEO score | 82.08 / 100 | Tool B, 12 URLs |
| AI search readiness | 76 / 100 | Supplied site-level summary |
| Broken internal pages | 0 | Original audited crawl |
| SAGE core checks | 96 | Homepage only, 15 categories |
| Master research report | 39 pages | Version 2.0 |

These are tool-specific metrics, not official search engine scores or directly interchangeable measurements.

## Data sources and methodology

| Source | Evidence | Coverage |
| --- | --- | --- |
| A | SEO audit crawler CSV | 50 URLs |
| B | Second SEO audit tool CSV | 12 URLs, all matched to A |
| C | Supplied SEO audit summary | Site-level findings and AI readiness |
| D | SAGE HTML, CSV and screenshot | One homepage assessment, already covered by A and B |

A duplicate crawler export was identified using matching SHA-256 hashes and excluded. Sources A and B were matched by exact URL for comparative analysis. The SAGE HTML, CSV and screenshot are three representations of one audit, not three separate audits. Source C is supporting evidence, not another audit tool.

**Workflow:** Source review → deduplication → URL matching → descriptive analytics → cross-tool comparison → issue classification → proposed remediation → validation planning.

Raw audit exports are retained privately and are not included in this repository package. The reports document source scope, findings and limitations.

## Key findings

### Site-level baseline

| Audit finding | Affected pages (of 50) |
| --- | ---: |
| Slow response flags | 34 |
| Missing H1 headings | 26 |
| Long titles | 25 |
| Thin content flags | 19 |
| Missing structured data | 18 |
| Skipped heading levels | 10 |
| Large image flags | 8 |
| Missing meta descriptions | 6 |
| Internal links to redirects | 5 |
| Noindex pages | 3 |
| Broken image flags | 2 |

The original audit did not detect an XML sitemap; its actual absence must be independently verified. Noindex directives may be intentional. Issue counts overlap and do not represent distinct affected URLs.

### SAGE homepage assessment (Version 2.0)

| SAGE metric | Score / 100 |
| --- | ---: |
| Overall HTML report score | 66 |
| SEO | 73 |
| GEO | 73 |
| AEO | 52 |
| AI View | 96 |
| Performance & Crawlability | 23 |
| Answer Targeting & Snippets | 25 |

Additional homepage flags include 73 image elements without explicit dimensions, 73 without lazy loading, 5 render-blocking scripts, 12 potentially non-focusable click handlers and 18 schema completeness recommendations. These are source-reported diagnostic signals, not independently verified defects. AI View 96 is a homepage-specific heuristic, not an improvement over the site-level readiness score of 76.

### Cross-tool triangulation

| Matched cohort metric | Crawler A | Tool B |
| --- | ---: | ---: |
| Matched URLs | 12 | 12 |
| Mean score | 87.00 | 82.08 |
| Mean recorded response | 4.70 s | 10.19 s |
| Homepage score | 96 | 83 |
| Homepage recorded response | 1.48 s | 27.29 s |
| Missing ALT observations | 0 | 93 |

Different scoring rules, extraction methods and measurement conditions can produce different results. Recorded response durations are not equivalent to user-perceived loading time. The ALT discrepancy requires manual rendered-DOM and accessibility review.

## Proposed optimization strategy

| Workstream | Recommended action | Validation approach |
| --- | --- | --- |
| Performance | Review caching, scripts, image delivery and measured bottlenecks | Repeat controlled tests; inspect field data when available |
| Content structure | Improve descriptive page headings and hierarchy | Review rendered HTML and page intent |
| Indexing | Verify sitemap endpoints, canonicals and intended noindex directives | Inspect HTTP responses and authorized Search Console data |
| Accessibility | Review image alternatives, link names and keyboard focus | Manual keyboard and accessibility testing |
| Structured data | Add or correct only relevant and accurate schema properties | Validate markup against visible content |
| AEO / GEO | Provide concise factual answers, useful FAQs and clear institutional information | Review content quality and extractability; measure visibility separately |

These are proposed recommendations. Production changes require authorization, staging tests and approval by the website owner.

## Project deliverables

### Version 2.0 research reports

| Document | Purpose |
| --- | --- |
| [Executive Summary](reports/Executive_Summary.pdf) | Two-page decision brief and project index |
| [Master Research Report](reports/Master_Research_Report.pdf) | Consolidated 39-page flagship report |
| [Comprehensive SEO Audit](reports/Comprehensive_SEO_Audit.pdf) | Website findings and homepage supplement |
| [Technical Solution Handbook](reports/Technical_Solution_Handbook.pdf) | Proposed fixes and validation guidance |
| [Comparative Audit Analysis](reports/Comparative_Audit_Analysis.pdf) | Matched URL and three-tool homepage comparison |
| [AI Search Readiness](reports/AI_Search_Readiness.pdf) | Site-level AI readiness and homepage AEO/GEO evidence |
| [SAGE Homepage Addendum](reports/SAGE_Homepage_Audit_Addendum.pdf) | Eight-page supplementary analysis of 96 core checks |

### Phase 1 baseline assets

| Asset | Format |
| --- | --- |
| [SEO Analytics Dashboard](baseline/dashboard/SEO_Analytics_Dashboard.xlsx) | Excel workbook |
| [Dashboard Preview](baseline/dashboard/Dashboard_Preview.pdf) | PDF |
| [Executive Presentation](baseline/presentation/Executive_Presentation.pdf) | PDF |
| [Editable Presentation](baseline/presentation/Executive_Presentation.pptx) | PowerPoint |
| [LinkedIn Showcase](baseline/showcase/LinkedIn_Showcase.pdf) | PDF carousel |

The dashboard, presentation and carousel remain original two-tool baseline assets. They were not refreshed for SAGE; consult the Version 2.0 reports for the latest consolidated research.

## Repository organization

```text
WebIntel360/
├── README.md
├── assets/
│   └── Project_Cover.png
├── reports/                  # Version 2.0 PDFs
│   ├── Executive_Summary.pdf
│   ├── Master_Research_Report.pdf
│   ├── Comprehensive_SEO_Audit.pdf
│   ├── Technical_Solution_Handbook.pdf
│   ├── Comparative_Audit_Analysis.pdf
│   ├── AI_Search_Readiness.pdf
│   └── SAGE_Homepage_Audit_Addendum.pdf
└── baseline/                 # Original two-tool assets
    ├── dashboard/
    ├── presentation/
    └── showcase/
```

## Skills and tools

| Area | Portfolio evidence |
| --- | --- |
| Data analytics | CSV review, deduplication, matched-cohort comparison |
| Business intelligence | Microsoft Excel dashboard, charts and issue register |
| Technical SEO | Metadata, headings, indexing and structured data analysis |
| AI search research | AEO, GEO, machine readability and answer readiness |
| Technical problem solving | Remediation recommendations and validation criteria |
| Research communication | Executive reports, technical documentation and presentations |

No installation or code execution is required. Start with the executive summary, then explore the master report and Excel dashboard for supporting detail.

## Limitations and responsible use

- The assessment reflects supplied audit snapshots dated 12 December 2026, not current live monitoring.
- Automated scores are not proof of ranking performance, accessibility compliance, security vulnerabilities or actual user experience.
- SAGE covers the homepage only; its results cannot be generalized to every page.
- No live website modifications, measured traffic gains, ranking improvements or official institutional commission are claimed.
- AI-assisted documentation should be reviewed against the underlying evidence. No redistribution rights over third-party source materials are granted by this repository.

## Author

**Himesh Kumar** — Independent research portfolio project

[LinkedIn](https://www.linkedin.com/in/himeshji/) · December 2026

This is an independent educational case study, not an official publication or endorsement by Lachoo Memorial College or the audit-tool providers.

---

**From Data to Insights. From Insights to Solutions.**
