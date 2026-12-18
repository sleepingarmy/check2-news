---
layout: default
title: CHEK2 Daily News
---

<!--LATEST_REPORT-->
# CHEK2 Daily Report — 2026-12-18

## TL;DR
Two new papers today, neither altering the established risk baseline. A review of PARP inhibitors in metastatic hormone-sensitive prostate cancer reiterates that men with ATM or CHEK2 mutations derive minimal benefit from PARP inhibition — reinforcing that CHEK2-mutant prostate cancer should not be managed like BRCA1/2-mutant disease. Separately, an MD Anderson study of 395 advanced sarcoma patients found CHEK2 was the second most common germline mutated gene (3 of 26 carriers), supporting broader germline testing in sarcoma care.

## New Research Publications

**2026-12-17 — The role of PARP inhibition and HRR alterations in mHSPC: current evidence and future perspectives** — *Therapeutic Advances in Medical Oncology*
A review of PARP inhibitor (PARPi) therapy in metastatic hormone-sensitive prostate cancer, covering the phase III AMPLITUDE and TALAPRO-3 trials of PARPi combined with androgen receptor pathway inhibitors. Early AMPLITUDE results show improved radiographic progression-free survival in HRR-mutated disease, but the review highlights minimal benefit in ATM/CHEK2-mutant populations and open questions about gene-specific response. Why it matters: CHEK2 mutations roughly double prostate cancer risk, but CHEK2-mutant tumors behave differently from BRCA1/2-mutant ones — carriers should not assume PARP inhibitors will help them, and gene-specific trial data remain needed.
https://doi.org/10.1177/17588359261449096 (PMID: 43208033)

**2026-12-17 — Incidence of germline mutations identified through standard of care genomic testing in advanced sarcomas: retrospective, single center study** — *ESMO Open*
Retrospective study of 395 advanced sarcoma patients at MD Anderson who had tumor sequencing with matched germline analysis as routine care; 26 (6.6%) carried pathogenic/likely pathogenic germline mutations. TP53 was most frequent (8/26), followed by CHEK2 (3/26, 11.5%); germline mutations were enriched in leiomyosarcoma (13.0%; OR 3.10). Notably, 88.5% of carriers had no prior knowledge of a hereditary predisposition and 57.7% would not have met standard testing criteria. Why it matters: supports offering genomic sequencing plus genetic counseling in sarcoma regardless of family history; the CHEK2 finding is small (n=3) and does not establish a new sarcoma risk estimate — it changes nothing about established CHEK2 breast/prostate risk figures.
https://doi.org/10.1016/j.esmoop.2026.108664 (PMID: 43205200)

---
Notes: No new bioRxiv/medRxiv preprints and no ClinicalTrials.gov updates in the last 7 days. No qualifying web news (the recurring Michigan Rogel "no extra mortality risk" story and the NCCN/I157T management paper trace to already-published work; a SABCS supplement abstract on CHEK2 in a Middle Eastern cohort is from the February 2026 issue and overlaps the Turkish cohort reported 2026-12-17).
<!--END_LATEST_REPORT-->

## Report Archive

{% assign report_pages = site.pages | where_exp: "p", "p.name contains '20'" | sort: "name" | reverse %}
<ul>
{% for p in report_pages %}
  <li><a href="{{ p.url | relative_url }}">{{ p.name | remove: ".md" }}</a></li>
{% endfor %}
</ul>
