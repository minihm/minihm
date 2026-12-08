<a href="https://minihm.com/gh"><picture>
<source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
<img src="assets/banner-light.png" alt="Min Ihm. Define problems with customers, build products with data. minihm.com" width="100%">
</picture></a>

10 years in data science and product, from enterprise data at Autodesk and 5 years at 6sense to heading data product and strategy at Pristine Data AI. Each product below comes with a study behind one of its product decisions.

**Portfolio: [minihm.com](https://minihm.com/gh)**

## Products

<table>
<tr>
<td width="40%"><a href="https://minihm.com/products/understudy/"><img src="assets/card-understudy.png" alt="Understudy"></a></td>
<td>

**Understudy** runs a product past thousands of synthetic users before launch and turns their sessions into findings, each with a trust level, so a team knows which results to act on.
I planted 5 defects at known doses in a web app and ran Understudy against it. Findings that name a specific element held up where page-level signals on their own did not.
[Understudy](https://minihm.com/products/understudy/) · [The study](https://minihm.com/studies/understudy-detection/) · [Repository](https://github.com/minihm/understudy-detection-study)

</td>
</tr>
<tr>
<td width="40%"><a href="https://minihm.com/products/sidestreet/"><img src="assets/card-sidestreet.png" alt="Sidestreet"></a></td>
<td>

**Sidestreet** plans what to do around a place, with a recommendation, the places to go before and after it, and a plan for the day.
I removed each layer of its engine in turn. The strict filter stayed off, since restoring it lost 16.7% of good answers with no measurable gain in quality.
[Sidestreet](https://minihm.com/products/sidestreet/) · [The study](https://minihm.com/studies/sidestreet-ablation/) · [Repository](https://github.com/minihm/sidestreet-ablation-study)

</td>
</tr>
<tr>
<td width="40%"><a href="https://minihm.com/products/verifiednews/"><img src="assets/card-verifiednews.png" alt="VerifiedNews"></a></td>
<td>

**VerifiedNews** breaks each news article into its claims and gives each claim a tier within its first week, based on how much evidence backs it.
I rechecked 600 week 1 verdicts months later. About 3 in 4 claims marked Contested were true, so I changed the rule that marks them.
[VerifiedNews](https://minihm.com/products/verifiednews/) · [The study](https://minihm.com/studies/verifiednews-reverification/) · [Repository](https://github.com/minihm/verifiednews-rescoring-study)

</td>
</tr>
</table>

## Study repositories

Each holds the design fixed in advance, the data, the analysis and a verifier that recomputes the published figures.

| Repository | What it holds |
|---|---|
| [understudy-detection-study](https://github.com/minihm/understudy-detection-study) | 5 seeded defects, synthetic populations, and the detection boundary |
| [sidestreet-ablation-study](https://github.com/minihm/sidestreet-ablation-study) | 9 arms, stability gates, and the cost of each retrieval layer |
| [verifiednews-rescoring-study](https://github.com/minihm/verifiednews-rescoring-study) | The 600-claim sample, the rescoring pipeline and its verifier |

## Memos

[The Reaction Gap](https://minihm.substack.com/p/the-reaction-gap)
Why viewers leave Netflix after a big scene to read the comments under its YouTube clip, how to size that behavior, and how to test a feature for it before building one.

[The System Is the Easy Part: Building Lookalike Modeling Under Real Constraints](https://minihm.substack.com/p/the-system-is-the-easy-part-building)
Notes from building B2B lookalike modeling without a warehouse.

## Contact

min.ihm626@gmail.com · [LinkedIn](https://www.linkedin.com/in/min-ihm) · SF Bay Area
