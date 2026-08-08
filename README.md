# Zurich Kotak General Insurance — Interactive Account Research

![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Live-success)
![Static Site](https://img.shields.io/badge/Static%20Site-No%20Build-blue)
![Sources](https://img.shields.io/badge/Sources-13%20public-information-orange)
![License](https://img.shields.io/badge/Use-Portfolio%20Case%20Study-green)

An interactive, single-page research case study benchmarking **Zurich Kotak General Insurance** against five listed peers, mapping stakeholder power and interest, scoring three opportunity hypotheses, and laying out a 90-day validation plan — all derived from a 13-source public-information fact base.

**Live site:** https://liyrs58.github.io/zurich-kotak-research/

## What This Project Shows

Zurich Kotak is a 70:30 general insurance joint venture formed when Zurich Insurance Group acquired majority ownership of the former Kotak Mahindra General Insurance in June 2024. The first full post-transaction reporting year (FY2025-26, ended 31 March 2026) shows a clear tension: premium growth is outpacing the wider non-life market, but the combined ratio has moved the wrong way and the audited loss after tax has widened.

This project takes that tension seriously and turns it into a structured research output. Rather than presenting a finished pitch, it asks the harder question — *what can actually be concluded from public information, and what still requires validation?* Every material fact resolves to a cited source, every opportunity is labelled a hypothesis, and every gap is marked.

The deliverable is an editorial research site, not a dashboard. It uses chapter-aware visual framing, serif numerals for headline data, and a persistent figure that changes composition across the seven narrative chapters: position, peers, stakeholders, opportunities, plan, method and sources.

## Key Findings

- **Growth momentum exceeds the market, but profitability has not followed** — gross direct premium reached Rs 2,238.7 crore (FY2025-26), growing 16.9% versus a ~9.3% non-life market, while the loss after tax widened to Rs 278.57 crore.
- **Underwriting economics are the central concern** — the independently verified FY2025 combined ratio is 118.79%; the company-reported FY2026 figure is 135% and is explicitly labelled as requiring independent verification.
- **Solvency remains comfortably above the IRDAI control level** — 5.73x (FY2025, verified) vs 1.50x floor; the FY2026 figure of 3.15x is company-reported.
- **Market share is below 1%** — 0.67% of non-life gross written premium, implying premium momentum is a scale story rather than a share story.
- **Power is concentrated, interest is not** — four stakeholder groups land in the "manage closely" quadrant, pointing the next 90 days at belief validation rather than commercial execution.
- **Of three scored opportunity hypotheses, profitable-growth reporting is the best evidenced** — weighted score 4.65 / 5, ahead of commercial and SME scale-up (4.00) and digital and bancassurance optimisation (3.50).
- **Every material fact resolves to a record** — 13 public sources (ZK-01 to ZK-13) covering company filings, regulator circulars, the joint transaction announcement and industry council data.

## Skills Demonstrated

| Area | Evidence |
|------|----------|
| Research design | Constructs a fact base from 13 cited public sources with explicit evidence classification (verified / interpretation / hypothesis / requires validation) |
| Financial analysis | Benchmarks growth, combined ratio, solvency and market share against five peers with a stated accounting-basis comparability caveat |
| Stakeholder analysis | Power-interest grid mapping shareholder, executive, regulator and distribution cohorts |
| Opportunity prioritisation | Weighted scoring of three hypotheses across evidence, impact, access and delivery risk |
| Editorial frontend | Single-page static site with chapter-aware visuals, accessible numerals and reduced-motion support |
| Data integrity | Every number traces to a source ID; gaps are labelled, not hidden |
| Communication | Six-page companion case-study PDF linking the narrative to the interactive site |

## How to View

The live site is hosted on GitHub Pages:

> https://liyrs58.github.io/zurich-kotak-research/

To view locally, open `index.html` in any modern browser — there is no build step and no server requirement.

```bash
# optional: serve locally to inspect network behaviour
python3 -m http.server 8000
# then open http://localhost:8000
```

The companion six-page report is linked from the site and also available directly as `case-study.pdf` in this repository.

## Source Basis

All analysis is built from 13 public sources, catalogued internally as ZK-01 through ZK-13:

| Source | Type | Used for |
|--------|------|----------|
| ZK-01 to ZK-03 | Company website + joint press releases | Ownership structure, transaction, product footprint |
| ZK-04 | Annual Report FY2025-26 | Premium, combined ratio, solvency, AUM, branch network |
| ZK-05 | General Insurance Council March 2026 flash | Market share, industry growth |
| ZK-06, ZK-07 | Form NL-42 + EGM transcript | Board, KMP, MD and CEO appointment |
| ZK-08 | Kotak Mahindra Bank Directors' Report | 30% associate status confirmation |
| ZK-09 to ZK-11 | IRDAI master circulars | Governance, rural/social obligations, policyholder protection |
| ZK-12 | Company documents index | Annual report and notice access |
| ZK-13 | Commercial scale-up media release | Ajey Hegde appointment, commercial-line thesis |

No confidential, proprietary or third-party-analyst material was used.

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Research site | Single-file HTML, CSS, vanilla JavaScript |
| Typography | Libre Baskerville (serif) + Source Sans 3 (sans), with Baskerville / Georgia and system sans fallbacks |
| Visual model | SVG account compass + chapter-aware dynamic figures |
| Companion report | ReportLab PDF (six pages) |
| Hosting | GitHub Pages (static) |
| Accessibility | Reduced-motion media query, responsive mobile layout |

## Project Structure

```
zurich-kotak-research/
├── index.html         # the interactive research site
├── case-study.pdf     # the six-page companion report
└── README.md          # this file
```

## Limitations

This is an independent, portfolio case study.

- It is **not commissioned** by Zurich Kotak General Insurance, Zurich Insurance Group, Kotak Mahindra Bank, Deloitte or any other organisation.
- It relies **only on public information** — 13 sources, accessed 4 August 2026. It does not use or reference confidential, proprietary or non-public client material.
- All opportunity statements are **research hypotheses requiring validation** by the organisation before any commercial use.
- FY2026 combined ratio (135%) and solvency (3.15x) are company-reported and have **not been independently verified**; the latest independently located figures are FY2025 (118.79% and 5.73x respectively).
- Competitor combined ratios are not perfectly comparable because of differences in accounting treatment (IGAAP vs Ind AS with deferred acquisition costs) and reporting periods.
- The 0.67% public market share is rounded, making any premium figure derived from it approximate.

## Author

**Rudra Pratap Singh**

Portfolio case study prepared for recruitment and professional demonstration. Any resemblance to actual account-planning, pursuit or client-engagement material is coincidental.
