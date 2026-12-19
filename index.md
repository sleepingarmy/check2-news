---
layout: default
title: CHEK2 Daily News
---

<!--LATEST_REPORT-->
# CHEK2 Daily Report — 2026-12-19

## TL;DR
One new paper today — a drug-chemistry study reporting the first selective covalent CHK2 inhibitor. It is a laboratory tool compound, not a treatment, and does not change anything for CHEK2 mutation carriers today. No change to the established risk baseline.

## New Research Publications

**2026-12-18 — Checkmate for CHK2: Discovery of First-in-Class Covalent CHK2 Inhibitors with High Potency and Selectivity** — *Journal of Medicinal Chemistry*
Medicinal chemistry study describing (R)-12b, the first selective covalent inhibitor of CHK2 (the protein encoded by CHEK2). It binds irreversibly to a cysteine (Cys231) in the kinase, showing nanomolar potency and excellent selectivity across the kinome. Why it matters: this is an early-stage research tool for studying CHK2 biology — interesting because CHK2 has long been considered "undruggable" with selective compounds, but it is not a therapy and has no immediate implications for people carrying CHEK2 germline variants.
https://doi.org/10.1021/acs.jmedchem.6c03166 (PMID: 43211165)

---
Notes: No new bioRxiv/medRxiv preprints and no ClinicalTrials.gov updates in the last 7 days. No qualifying web news beyond previously reported items.
<!--END_LATEST_REPORT-->

## Report Archive

{% assign report_pages = site.pages | where_exp: "p", "p.name contains '20'" | sort: "name" | reverse %}
<ul>
{% for p in report_pages %}
  <li><a href="{{ p.url | relative_url }}">{{ p.name | remove: ".md" }}</a></li>
{% endfor %}
</ul>
