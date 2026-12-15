---
title: Research
ref: research
permalink: /en/research/
description: Master's thesis on Bayesian inventory estimation in the Chilean Ministry of Health's Food Programs.
---
## Master's thesis

### Bayesian estimation and monitoring of available inventory under imperfect records: an application to the Food Programs of the Chilean Ministry of Health

<p class="meta">Master's thesis in Operations Management and Industrial Engineering degree thesis | University of Chile, 2026 | Written in Spanish<br>
Advisor: Marcelo Olivares Acuña | Committee: Rafael Epstein Numhauser and Cristian Cofré Sasso</p>

[See the thesis on the Master in Operations Management website](https://www.mgo.uchile.cl/tesis/) (in Spanish)

{% comment %}[COMPLETAR: replace with the University of Chile Library repository link]{% endcomment %}

**Context.** The Food Programs of the Chilean Ministry of Health (MINSAL) secure the nutritional requirements of mothers, infants and older adults. In 2024 they served roughly 1.6 million beneficiaries. Across the network, manual and digital records coexist with little integration, and unobserved flows, such as shrinkage or transfers, create inventory record errors. This makes it hard to assess inventory management and anticipate stockouts.

**What I did.**

- I modeled inventory records as a dynamic Bayesian network, estimated with the Expectation–Maximization algorithm, and validated its performance against alternative scenarios.
- With the model, I measured logistics indicators that are comparable across facilities: service level, fill rate, inventory turnover, excess inventory and stockout probability.
- I carried out an econometric study to identify which factors are associated with systematic differences in efficiency and service.

**Findings.**

- Service level is driven mainly by coverage (days of inventory) and, secondarily, by replenishment decisions and excess inventory.
- Inventory turnover is particularly sensitive to territorial and climate-related frictions.
- The efficiency–service frontier shows diminishing marginal returns: it pays to bring low-coverage areas up to intermediate levels before pursuing service levels close to 100%.
- The diagnosis identified an opportunity to improve the service level of Purita milk deliveries in the Santiago Metropolitan Region by 3%.

**How much inventory each point of service costs.** The curve shows the fill rate (the share of demand that is actually served) expected at a facility depending on how many days of inventory it holds relative to its usual level. Raising it from 90% to 95% requires multiplying coverage by 1.77; gaining the next three points, from 95% to 98%, requires multiplying it again by 1.85. Each additional point of service costs more inventory, which is why it pays to prioritize low-coverage facilities rather than chase levels close to 100%.

<figure class="chart">
  <a href="{{ '/assets/img/tesis/curva-respuesta-en.svg' | relative_url }}" target="_blank" rel="noopener"><img src="{{ '/assets/img/tesis/curva-respuesta-en.svg' | relative_url }}" alt="Line chart: expected fill rate rises quickly from 90% to 95% as days of inventory increase, then flattens near 100%. Going from 90% to 95% requires 1.77 times more days of inventory, and going from 95% to 98% requires 1.85 times more." width="720" height="430" loading="lazy"></a>
  <figcaption>Estimated response curve of fill rate to changes in days of inventory, with its confidence interval, for a reference facility (a primary care center in the Santiago Metropolitan Region). Adapted from Figure 5.20 of the thesis.</figcaption>
</figure>

**Implications.** Strengthen data governance and system integration between MINSAL and CENABAST, and design inventory policies differentiated by territory.

## Research assistance

### Data science applied to electoral districts

<p class="meta">Department of Industrial Engineering, University of Chile | 2023<br>
Supervised by Professor Charles Thraves (Assistant Professor, University of Chile; Ph.D. in Operations Research, MIT)</p>

I contributed to a data science project that applied deep learning techniques to study electoral district manipulation (gerrymandering), identifying voting patterns and distributions across Chile's municipalities.

{% comment %}[COMPLETAR: link to publication, if any]{% endcomment %}
