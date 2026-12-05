---
layout: default
title: CHEK2 Daily News
---

<!--LATEST_REPORT-->
# CHEK2 Daily Report — 2026-12-05

## TL;DR

Two new publications today, neither of which changes the established CHEK2 risk baseline. The more notable is one of the largest hereditary-cancer germline studies yet from Latin America: in 1,500 Mexican individuals with suspected hereditary cancer, CHEK2 was among the five most frequently altered genes alongside BRCA1, BRCA2, MLH1, and CDKN2A — reinforcing that CHEK2 is a major contributor across populations, not just those of European ancestry. A second study mapped homologous recombination repair gene alterations (including CHEK2) in rare cutaneous adnexal carcinomas, with implications mainly for tumor testing rather than carriers.

## New Research Publications

**2026-11-25 — "The genomic landscape of hereditary cancer in 1,500 Mexican individuals using pan-cancer sequencing panels: a single-center cross-sectional study" — *The Lancet Regional Health – Americas***

Researchers at Mexico's National Cancer Institute performed germline multigene panel testing (263- or 322-gene panels) in 1,500 individuals referred for suspected hereditary cancer between 2016 and 2018. Pathogenic or likely pathogenic variants were found in 23.2% of participants (368 variants across 40 genes), and BRCA1, BRCA2, CHEK2, MLH1, and CDKN2A were the most frequently altered genes, with 20 genes accounting for 93.2% of all findings; a targeted screen also confirmed the BRCA1 ex9-12del founder variant in 14.6% of those tested. For CHEK2 carriers, the takeaway is that CHEK2 ranks among the top hereditary cancer genes in an underrepresented Latin American population, supporting the generalizability of CHEK2-associated risk beyond European-ancestry cohorts — this is confirmatory epidemiology rather than a change to risk estimates (truncating variants ~2–2.7x breast cancer OR, 20–30% lifetime breast risk; I157T/S428F low-penetrance OR ~1.3; ~2x prostate risk).
Link: https://pubmed.ncbi.nlm.nih.gov/43135357/ (PMID: 43135357, DOI: 10.1016/j.lana.2026.101705)

**2026-11-18 — "Homologous recombination repair gene alterations occur across cutaneous adnexal carcinoma subtypes: a genomic cohort analysis, scoping review, and case report" — *Frontiers in Oncology***

A Washington University team combined a Tempus database cohort (81 patients with rare skin adnexal carcinomas) with a scoping review to estimate how often homologous recombination repair (HRR) genes — ATM, CHEK2, PALB2, BRCA1, BRCA2, RAD51 — are altered in these tumors. About 24.7% of tumors carried at least one somatic HRR mutation (up to 50% of sebaceous adenocarcinomas), and 13.9% of patients with germline data carried an HRR variant; across the literature cases BRCA1, BRCA2, and ATM predominated. CHEK2 was one of the HRR genes assessed rather than a leading hit, and the clinical relevance is the suggestion that HRR testing (and possibly PARP-inhibitor sensitivity) may matter in advanced adnexal carcinomas — this does not change germline CHEK2 carrier management.
Link: https://pubmed.ncbi.nlm.nih.gov/43128647/ (PMID: 43128647, DOI: 10.3389/fonc.2026.2014671)
<!--END_LATEST_REPORT-->

## Report Archive

{% assign report_pages = site.pages | where_exp: "p", "p.name contains '20'" | sort: "name" | reverse %}
<ul>
{% for p in report_pages %}
  <li><a href="{{ p.url | relative_url }}">{{ p.name | remove: ".md" }}</a></li>
{% endfor %}
</ul>
