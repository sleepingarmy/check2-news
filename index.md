---
layout: default
title: CHEK2 Daily News
---

<!--LATEST_REPORT-->
# CHEK2 Daily Report — 2026-12-13

## TL;DR
A new Journal of Medical Genetics study confirms the recurrent CHEK2 exon 9–10 deletion (del5395) in Hungarian cancer patients is a founder mutation — all 26 carriers from 22 unrelated families share the identical 5,395 bp breakpoint and a common ~515 kb haplotype. This truncating deletion is one of the most frequent pathogenic CHEK2 alterations in Central European populations; the finding supports targeted testing and cascade screening in affected families but does not change existing risk estimates.

## New Research Publications

**2026-12-11 — Molecular and haplotype characterisation of the recurrent CHEK2 exon 9-10 deletion in Hungarian patients with cancer** — *Journal of Medical Genetics* (online ahead of print)
Among 3,713 individuals referred for hereditary cancer testing in Hungary, researchers identified 26 carriers of the CHEK2 exon 9–10 deletion from 22 unrelated families. Breakpoint sequencing showed the identical 5,395 bp deletion (chr22:29,092,559–29,097,953, GRCh37) in every carrier, and microsatellite analysis revealed a shared ~515 kb core haplotype, supporting a founder effect rather than independent recurrent events. This is a protein-truncating deletion (the same del5395 alteration known as a Polish founder mutation); for carriers it means this variant can be confirmed with targeted assays, simplifying cascade testing of relatives. Risk estimates remain in the established truncating-variant range.
https://doi.org/10.1136/jmg-2026-111910 (PMID: 43173022)

## News & Clinical Guidance

**2026-12-01 — SABCS 2026: Breast Cancer Index (BCI) data in BRCA1/2, CHEK2, and PALB2 carriers** — Hologic press release / San Antonio Breast Cancer Symposium
Among 11 BCI studies presented at SABCS 2026 (Dec 9–10 posters), one (P3-10-17) compares BCI prognostic and predictive profiles in pathogenic-variant carriers of BRCA1, BRCA2, CHEK2, and PALB2 with ER+/HER2− breast cancer versus matched registry patients, examining benefit of extended endocrine therapy. If validated, this could help individualize how long CHEK2 carriers with hormone-receptor-positive breast cancer stay on endocrine therapy. Full poster data not yet published.
https://www.hologic.com/about/press-release/new-findings-challenge-standard-care-endocrine-therapy-planning-patients-early

**2026-12-06 — CHEK2 founder mutations linked to increased ductal carcinoma in situ (DCIS) risk in Polish women** — Scienmag, covering *Hereditary Cancer in Clinical Practice* (2025;23:19)
In 564 Polish women with DCIS, 9.2% carried a CHEK2 founder variant. Overall CHEK2 carrier status conferred OR 1.7 for DCIS; truncating variants (c.1100delC, c.444+1G>A, del5395) conferred OR 3.0, and the missense c.470T>C (p.Ile157Thr) OR 1.5 — consistent with the established pattern that truncating variants carry roughly double the risk of I157T. Risk was highest for early-onset DCIS (≤50, OR 2.4) and for truncating carriers with family history (OR 4.2). The authors recommend DCIS patients be referred for genetic counseling and CHEK2 testing, and that surveillance of carriers watch for early in situ lesions. Ten-year survival of CHEK2 carriers with DCIS was excellent (100% vs 97% in non-carriers).
https://doi.org/10.1186/s13053-025-00320-z
<!--END_LATEST_REPORT-->

## Report Archive

{% assign report_pages = site.pages | where_exp: "p", "p.name contains '20'" | sort: "name" | reverse %}
<ul>
{% for p in report_pages %}
  <li><a href="{{ p.url | relative_url }}">{{ p.name | remove: ".md" }}</a></li>
{% endfor %}
</ul>
