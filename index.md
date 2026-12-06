---
layout: default
title: CHEK2 Daily News
---

<!--LATEST_REPORT-->
# CHEK2 Daily Report — 2026-12-06

## TL;DR

No brand-new publications surfaced in the last 48 hours, but one relevant study missed by earlier runs was recovered today: a 600-patient series from Northeastern Poland in which CHEK2 was the most frequently altered hereditary breast cancer gene (11.2% of patients) — though largely driven by the low-penetrance missense founder variant c.470T>C (p.Ile157Thr) rather than higher-risk truncating variants. The findings are consistent with the established baseline and do not change carrier management.

## New Research Publications

**2026-11-21 — "Prevalence and Spectrum of Germline Pathogenic Variants in BRCA1, BRCA2, CHEK2, and PALB2 in Women with Breast Cancer from Northeastern Poland" — *Current Issues in Molecular Biology*** *(catch-up item — published online 2026-11-21, missed in previous runs)*

Researchers genotyped 600 consecutive women with breast cancer (2021–2023) for recurrent variants in BRCA1, BRCA2, CHEK2, and PALB2 and found pathogenic germline variants in 18.3% overall; CHEK2 was the most frequently altered gene at 11.2%, ahead of BRCA1 (6.0%), with BRCA2 and PALB2 rare (~1% each). Critically, the CHEK2 predominance was driven by the low-penetrance missense variant c.470T>C (p.Ile157Thr), which accounted for 68.7% of CHEK2-positive cases (7.67% of the whole cohort), while truncating variants c.1100delC (p.Thr367Metfs*15), c.444+1G>A, and del5395 were each found in only 5 patients — BRCA1 carriers were diagnosed notably younger. For carriers, the message reinforces the existing stratification: truncating CHEK2 variants (~2–2.7x breast cancer OR, 20–30% lifetime risk) carry substantially more clinical weight than I157T-class missense alleles (OR ~1.3), and in Central/Eastern European populations CHEK2 is now detected at least as often as BRCA1 on panel testing.
Link: https://doi.org/10.3390/cimb48121267 (DOI: 10.3390/cimb48121267)
<!--END_LATEST_REPORT-->

## Report Archive

{% assign report_pages = site.pages | where_exp: "p", "p.name contains '20'" | sort: "name" | reverse %}
<ul>
{% for p in report_pages %}
  <li><a href="{{ p.url | relative_url }}">{{ p.name | remove: ".md" }}</a></li>
{% endfor %}
</ul>
