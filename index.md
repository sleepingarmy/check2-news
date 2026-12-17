---
layout: default
title: CHEK2 Daily News
---

<!--LATEST_REPORT-->
# CHEK2 Daily Report — 2026-12-17

## TL;DR
One new paper today: a large Turkish hereditary-cancer referral cohort (5,000 tested, 170 CHEK2 variant carriers) shows the CHEK2 variant spectrum in Türkiye differs sharply from Northern/Central Europe — c.1100delC was found in only one carrier, while p.(Thr476Met) (c.1427C>T) was most common and two splice-region variants (c.592+3A>T, c.593-11_593-7del) not in the 2023 ACMG resource made up ~29% of variants. Most carriers had atypical/low-penetrance variants; the findings reinforce history-based management and highlight that European-derived risk data don't transfer directly to other populations.

## New Research Publications

**2026-12-16 — Most Common Germline CHEK2 Variants in a Turkish Hereditary Cancer Referral Cohort: Variant Spectrum, Clinical Phenotype, and Breast Cancer Characteristics** — *Genes, Chromosomes & Cancer*
Retrospective single-center study of 9 target CHEK2 variants among 5,000 people referred for multigene panel testing in İzmir, Türkiye (2024–2025); 170 (3.4%) carried a variant. The spectrum diverged markedly from European data: the missense variant c.1427C>T p.(Thr476Met) was most frequent (39.3% of the primary cohort), c.1100delC appeared in just one carrier, and two splice-region variants absent from the 2023 ACMG resource (c.592+3A>T and c.593-11_593-7del, both extremely rare in gnomAD) together accounted for 28.7% of variant records — c.592+3A>T may be an Eastern Mediterranean founder allele. Among affected women, 72.4% had breast cancer and nearly all evaluable tumors were luminal; no clinical feature differed significantly between the four recurrent variants, and two-thirds of carriers had atypical/low-penetrance variants, supporting history-based management. No change to established truncating-variant risk estimates — the takeaway is population-specific variant spectra.
https://doi.org/10.1002/gcc.70208 (PMID: 43194611)
<!--END_LATEST_REPORT-->

## Report Archive

{% assign report_pages = site.pages | where_exp: "p", "p.name contains '20'" | sort: "name" | reverse %}
<ul>
{% for p in report_pages %}
  <li><a href="{{ p.url | relative_url }}">{{ p.name | remove: ".md" }}</a></li>
{% endfor %}
</ul>
