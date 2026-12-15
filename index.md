---
layout: default
title: CHEK2 Daily News
---

<!--LATEST_REPORT-->
# CHEK2 Daily Report — 2026-12-15

## TL;DR
No practice-changing CHEK2 findings today. Two new papers touch on CHEK2 indirectly: a large Swiss prospective study (PRoScreen) shows adding the 313-SNP polygenic risk score to CanRisk reclassified 37% of women with a family history but *negative* germline testing (including CHEK2-negative women), and an Australian review in *Pathology* summarizes current knowledge of hereditary breast cancer genes including CHEK2. Neither alters established CHEK2 risk estimates.

## New Research Publications

**2026-12-14 — Familial breast cancer: hereditary causes, pathological correlates and genetic testing guidelines** — *Pathology* (review)
A comprehensive Australian review of hereditary breast cancer, covering high-penetrance genes (BRCA1/2, TP53, PTEN, STK11, NF1, CDH1) and moderate-risk DNA-repair genes including CHEK2, PALB2, ATM, RAD51C, RAD51D, and BARD1. It summarizes pathology correlates, testing guidelines, and treatment implications. No new CHEK2 risk data — a reference-quality overview confirming the established picture (CHEK2 as a moderate-penetrance breast cancer predisposition gene).
https://doi.org/10.1016/j.pathol.2026.10.001 (PMID: 43181405)

**2026-12-14 — Clinical Impact of Polygenic Risk Score Integration Into CanRisk in Women With Familial Breast Cancer Risk and Negative Germline Testing: A Prospective Multicenter Study (PRoScreen)** — *Clinical Breast Cancer*
In 252 Swiss women with a family history of breast cancer but *negative* panel testing (BRCA1/2, TP53, PTEN, CDH1, STK11, PALB2, ATM, and CHEK2), adding the PRS313 polygenic score to CanRisk reclassified 37% into a different risk category — 19.4% up, 17.9% down — and doubled the number meeting high-risk surveillance criteria (7%→14%). Relevant to CHEK2 carriers mainly by contrast: it shows how much residual family-history risk exists even after a negative CHEK2 result, and that PRS-based refinement is moving toward clinical use.
https://doi.org/10.1016/j.clbc.2026.11.010 (PMID: 43186462)

## News & Clinical Guidance

**2026-12-04 — Inhibiting DNA polymerase theta in breast cancer: ART6043 phase I insights** — *Expert Opinion on Investigational Drugs* (review)
An expert-opinion review of ART6043, a first-in-class DNA polymerase theta (Polθ) inhibitor in Phase I/IIa (NCT05898399) combined with olaparib in homologous-recombination-deficient tumors. The authors note that activity in CHEK2-mutated tumors "warrants investigation" — early signal only, no CHEK2-specific efficacy data yet, and no predictive biomarker established. Worth watching but not actionable for carriers today.
https://doi.org/10.1080/13543784.2026.2772559
<!--END_LATEST_REPORT-->

## Report Archive

{% assign report_pages = site.pages | where_exp: "p", "p.name contains '20'" | sort: "name" | reverse %}
<ul>
{% for p in report_pages %}
  <li><a href="{{ p.url | relative_url }}">{{ p.name | remove: ".md" }}</a></li>
{% endfor %}
</ul>
