---
title: "Heterogenous circulating miRNA changes in ME/CFS converge on a unified cluster of target genes: A computational analysis"
authors: "Kaczmarek MP"
journal: "PLOS ONE"
year: 2023
doi: "10.1371/journal.pone.0296060"
url: "https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0296060"
conditions: ["ME/CFS"]
studyType: "Computational re-analysis of 56 blood microRNAs pooled from four published case-control studies; no new samples"
topics: ["genetics", "heart-circulation", "muscle-metabolism", "viral-persistence"]
kind: paper
reviewedOn: 2026-12-22
guideVersion: "0.10.1"
model: "claude-opus-5-6"
effort: "medium"
read:
  - "Full text, from the publisher's XML"
  - "Figures 1 to 4, viewed as images"
  - "Supplementary files S1 Data, S2 Data, S3 Data, S1 Table (first rows) and S1 Appendix (first page)"
  - "The author's simulation data, used to re-run the main test: https://zenodo.org/record/7579158 (all summary scores; 1,817 of the 10,000 gene lists)"
  - "Source study, parts of the full text: Brenu 2014, https://doi.org/10.1371/journal.pone.0102783"
  - "Source study, parts of the full text: Almenar-Pérez 2020, https://doi.org/10.1038/s41598-020-58506-5"
  - "Source study, parts of the full text: Nepotchatykh 2020, https://doi.org/10.1038/s41598-020-76438-y"
  - "Source study, parts of the full text: Blauensteiner 2021, https://doi.org/10.1038/s41598-021-89834-9"
  - "Later study, parts of the full text: Seifert 2026, https://pmc.ncbi.nlm.nih.gov/articles/PMC12984851/"
  - "Abstracts only: Schreiner 2020, https://doi.org/10.4049/immunohorizons.2000006; Landi 2016, https://doi.org/10.1016/j.cyto.2015.11.018; Chevillet 2014, https://doi.org/10.1073/pnas.1408301111"
  - "STRING v11.5 protein links, and Europe PMC publication counts, for the re-run"
score: 3
verdict: "The claim that differing blood microRNA findings in ME/CFS converge on one set of genes rests on an unfair comparison: the pattern largely disappears when the random sets are as well studied as the ME/CFS set."
confidence: "high"
importance: "low"
strengths:
  - "Simulation data are public, so the test can be re-run"
  - "Good question: do differing results share targets?"
  - "Asks for lab experiments to follow"
weaknesses:
  - "Random comparison sets were far less studied molecules"
  - "Pooled results that were not significant or later reversed"
  - "Five molecules were pre-chosen for a blood vessel pathway"
  - "No measured gene or protein; herpesvirus link untested"
guideNotes:
  - "Target and pathway enrichment: check that the random comparison sets match on how well studied the molecules are, not only on how many there are"
  - "Pooling hits across studies: check whether some source studies pre-selected their candidates for a pathway, because that pathway then returns as a finding"
humanInput: minor
---

## Study design

This is a computational study by a single independent researcher. It has no new patients and no new samples.

MicroRNAs (miRNAs) are short pieces of RNA that lower the production of proteins by binding to messenger RNA. Several studies have found different levels of some miRNAs in the blood of people with ME/CFS, but the lists barely overlap. The paper asks a sensible question: could the different miRNAs still act on the same genes?

The steps were:

1. Pool every miRNA reported as different in blood in four studies. This gave 56: 37 higher and 19 lower in ME/CFS.
2. Look up their known target genes in miRTarBase, a database of miRNA–target pairs reported in the literature.
3. Score each gene: the number of raised miRNAs that target it, minus the number of lowered ones.
4. Count the links between the top 100 genes in STRING, a protein-interaction database.
5. Compare both results with 10,000 random sets of 56 miRNAs.
6. Rank the genes using a network of activating interactions, then interpret the top genes and look for links to herpesviruses.

The analysis was not described as pre-registered. The full simulation data are public, which is better than usual practice. This review used them to re-run the main test.

## Sample selection

The input is only as good as the four source studies: Brenu 2014, Almenar-Pérez 2020, Nepotchatykh 2020 and Blauensteiner 2021. They included 20, 15, 43 and 58 patients. Three of the four used the 1994 Fukuda criteria, alone or as an "and/or" option. Those criteria do not require post-exertional malaise (PEM). Only Nepotchatykh required the Canadian Consensus Criteria for everyone. Two studies, Almenar-Pérez and Blauensteiner, drew samples from the same UK ME/CFS biobank, so they are not clearly independent.

The paper pooled miRNAs "regardless of their fold-change, p-value and circumstances under which they were measured". It says this openly, but then calls all 56 "differentially expressed". Checking the source papers shows what that rule let in:

- **Results that were not significant.** Ten miRNAs from Almenar-Pérez had p-values between 0.05 and 0.1. Two of them (miR-21-5p and miR-126-3p) were also raised in Blauensteiner. The other eight have no significant result behind them in the four studies. They include miR-93-5p, which the paper ranks as the most influential miRNA of all, and let-7g-5p and miR-185-5p, which are also in its top ten.
- **Results that reversed.** Nepotchatykh found miR-4433a-5p, miR-6819-3p, miR-486-5p and miR-3620-3p lower in a discovery group of 11 patients. In the same paper's replication group of 32 patients, all four were significantly *higher*, at rest or after the stress test. The present paper lists them as decreased. It says no miRNA was "reported high in one study and low in another", which misses this reversal inside one study.
- **Results that could not be repeated.** Six more miRNAs from that discovery group gave too weak a signal to measure in the replication group. All six are in the pooled list.
- **Uncorrected results.** Brenu reported 19 miRNAs from sequencing six patients and six controls, and chose not to correct for multiple testing. Brenu calls 16 of the 19 too scarce to confirm reliably. All 19 are in the pooled list.

The list also mixes plasma, vesicles isolated from plasma, and samples taken after a 90-minute stress test.

## Outcome measures

The paper measures no gene, protein or function. Its outcomes are a count of database entries and a count of database links. When it says a gene such as VEGFA (the gene for vascular endothelial growth factor A, VEGF-A, which drives blood vessel growth) is under "strong translational suppression", that is a prediction, not an observation.

The score gives every miRNA the same weight. It ignores how much of the miRNA is in the blood, how large the difference was, and how strong the evidence for each target is.

## Bias

The largest bias here is in the databases. Some miRNAs and genes have been studied thousands of times, mostly in cancer research. They have more recorded targets and more recorded links because people looked. The author names the cancer bias of miRTarBase as a limitation, but only as a source of missing data. The paper does not consider that it could create the main result.

A second bias comes from candidate selection. Blauensteiner did not search broadly. It measured five miRNAs (miR-21, miR-34a, miR-92a, miR-126 and miR-200c) *because* they were already reported to regulate blood vessel function through the Sirt1/eNOS pathway. Sirt1 is a protein with many regulatory roles, and eNOS (endothelial nitric oxide synthase) is the enzyme that makes nitric oxide in blood vessels. Putting these five into the pool and then finding Sirt1 and blood vessel growth among the top results is partly circular. Four of the seven raised miRNAs that target SIRT1, and four of the thirteen that target VEGFA, are from this set of five.

The author declares no funding and no competing interests.

## Statistical and methodological issues

**The random sets were not a fair comparison.** They were drawn from all human miRNAs in miRTarBase. Most of those are obscure. The miRNAs that studies find in blood tend to be common and heavily studied. Matching only the number of miRNAs, as the paper did, compares famous molecules with unknown ones.

This can be checked with the author's public data, plus publication counts from Europe PMC (a literature database) and link data from STRING. The numbers below are this review's calculations, not the paper's. The median miRNA in the database has 94 known targets. The median raised ME/CFS miRNA has 214. The gap in attention is larger: the median name in the database appears in 3 paper titles or abstracts from before 2020, against 234 for the raised ME/CFS miRNAs.

For the re-run, each of the 56 miRNAs was swapped at random for one of the 20 most similar others, and this was repeated 4,000 times. In the table, "mean" is the average result of the random sets, and p is the share of random sets that scored at least as high as the ME/CFS set. A small p means the ME/CFS set stands out; a large p means it looks like any similar set.

| Random sets matched on | Convergence score (ME/CFS: 561) | Links between top genes (ME/CFS: about 300) |
|---|---|---|
| Nothing but set size, as in the paper | mean 377, p = 0.002 | mean 62, p < 0.001 |
| Number of known targets | mean 581, p = 0.70 | mean 64, p < 0.001 |
| Known targets and publications | mean 562 to 585, p = 0.52 to 0.74 | mean 185 to 203, p = 0.03 to 0.07 |
| The same, without Blauensteiner's five (ME/CFS: 449 and about 110) | mean 470 to 473, p = 0.75 to 0.80 | mean 142 to 151, p = 0.72 to 0.79 |

The links are counted at 0.4, the lowest STRING threshold the paper used. At the stricter thresholds of 0.7 and 0.9, the third row gives p = 0.02 to 0.05 and the last row p = 0.47 to 0.67. The ranges come from two ways of defining "most similar".

So the first claim, that the miRNAs target the same genes more than chance (p ≈ 0.0018), disappears once the number of known targets is matched. The second claim, that these genes are unusually connected (p ≲ 0.0001), shrinks to borderline once research attention is matched too. The extra links that remain depend on the five miRNAs that were chosen for a shared pathway.

One result holds up better. VEGFA's score of 11 stays unusual against matched sets (p about 0.002). Without Blauensteiner's five, it falls to 7 (p = 0.02 to 0.03). That is one gene picked out after seeing the ranking, so it is a lead at most.

This re-run has limits. The publication count is crude, a slightly later version of STRING was used, and the most famous miRNAs, such as miR-21, have no equally famous match. That last point makes the matched test easier for the paper to pass, not harder.

**The claim was not tested directly.** The abstract says the miRNAs, "although different between patients, seem to mainly target the same specific set of genes". The paper has no data on individual patients. It also never compares the four studies' target lists with each other. It merges them into one list and scores that, which cannot show that separate studies converge.

**The network ranking is not independent support.** The paper finds it remarkable that the network ranking agrees with the target count: they share 5 of their top 10. But both favour well-studied genes. The network step also removed all inhibiting interactions, so the model can only predict suppression.

## Biological plausibility

Whether miRNAs in blood reach cells in sufficient amounts to change them is disputed. Chevillet 2014 found far less than one copy of a given miRNA per exosome (a small vesicle released by cells), even for the most abundant ones. The paper does not discuss dose.

The argument about transforming growth factor beta (TGF-β) contains a problem of direction. TGF-β is a signalling protein with roles in immunity and tissue repair. The paper lists Smad7 (score 5) and Smad6 (score 2) among the "downstream effectors" whose suppression would weaken this signal. Both are known as inhibitors of the pathway. Suppressing them would be expected to strengthen it.

The support for SOD2, an antioxidant enzyme, is thin once the inputs are checked. Six raised miRNAs target it. Three of them (let-7g-5p, miR-93-5p and miR-185-5p) were not significant in their source study, and a fourth (miR-6717-5p) could not be measured in replication.

The paper does not address the features that a mechanism of ME/CFS has to explain: why PEM follows such different triggers, why it is delayed, and why it lasts as long as it does.

A later study offers a small test. Seifert 2026 measured miRNAs in plasma vesicles from people with ME/CFS after COVID-19. In 12 patients and 15 controls, miR-374a-5p did not differ, and miR-126-3p tended to be lower (p = 0.055). This paper lists both as raised. The study is small and covers one subgroup, so it is weak evidence, but it does not support a stable pattern.

## Interpretation and spin

The abstract says the results are "corroborating and explaining previous direct observations in ME/CFS" and "establish an appreciable and possibly central role for circulating microRNAs in ME/CFS etiology". A count of database entries cannot establish a role in causing a disease. The text calls the clustering "remarkably statistically robust" and "highly unlikely to arise by chance". That holds only against the unfair comparison.

The best match with earlier findings is VEGF-A, the protein made from the top-ranked gene. Landi 2016, which the paper cites, measured it in plasma and found it clearly lower in 100 people with long-standing ME/CFS than in 79 controls. That fits the prediction, but a low plasma level can have many causes and does not show that miRNAs suppress it. The other matches are looser. With 128 top genes, many of them involved in many processes, it is easy to find some that fit. The paper does fairly note where the picture is unclear, for example on cell death, where the genes point both ways. It also says that latent herpesvirus activity is one possible cause among others.

The herpesvirus argument has no comparison group. The paper reports that 8 of its 10 top miRNAs "have been proven to be upregulated by various herpesviruses". These are among the most studied miRNAs there are. Herpesviruses are also studied widely, and mostly in tumours and infected cell lines. Without checking ten other well-known miRNAs, the figure of 8 out of 10 cannot be interpreted. Several of the ten were also reported as lowered by a herpesvirus.

## What this demonstrates

It demonstrates that the published lists of blood miRNAs in ME/CFS barely overlap: 4 of 56 appeared in two studies and none in three. That is a useful observation, and the simplest reading is that many of the reported differences are noise or depend on the method.

It does not demonstrate that the different miRNAs act on a shared set of genes, that any gene is suppressed in patients, or that herpesviruses are involved.

## Critical missing elements

- Random sets matched for number of known targets and research attention, or drawn from miRNAs that can be detected in blood.
- A direct test of whether the four studies' target lists agree with each other.
- A repeat using only miRNAs that were significant and replicated.
- The ME/CFS set's own score and link counts next to the random average. The text gives only the p-values.
- A comparison with miRNA lists from other diseases, to show that the pattern is specific to ME/CFS.

## Recommendations

For readers: do not cite this paper as evidence that VEGF-A, SOD2, Sirt1 or TGF-β signalling is suppressed in ME/CFS. Lower VEGF-A in plasma has been reported directly (Landi 2016) and should be cited from there. The claim that miRNAs cause any of this needs experiments.

For researchers: the paper's own suggestion is the right next step. Expose relevant cells to patients' blood, or to vesicles from it, and measure gene activity. A design that also removes or blocks the miRNAs would show whether they are the cause. First, though, the field needs a blood miRNA difference that replicates in a large group with PEM required for inclusion.

## Final assessment

The question is good and the data sharing is exemplary for a one-person project. The author states the pooling rule plainly, acknowledges database gaps, and calls for experiments. These things prevent a lower score. So does the fact that some excess connection between the genes, and VEGFA's high score, survive part of the stricter testing.

What prevents a higher score is that the headline result depends on an unsuitable comparison. The convergence claim goes from p ≈ 0.002 to p above 0.5 when random sets have similar numbers of known targets. The connection claim becomes borderline, and the extra links that are left rest on five miRNAs chosen in advance for a shared pathway. The input list includes results that were not significant, that reversed, or that could not be measured again. The later sections build on that ranking, and the abstract presents them as explanation.

Confidence in this judgement is high, because the main test could be re-run on the author's public data, with publication counts and STRING links added.

## Executive summary

MicroRNAs are tiny molecules that turn down the production of proteins. Studies of microRNAs in the blood of people with ME/CFS keep finding different ones. This paper asks whether the different microRNAs still act on the same genes. It pools 56 of them from four studies, looks up their known target genes in databases, and concludes that they converge on one connected group of genes. It links this group to poor blood vessel adaptation, weaker antioxidant defences, mitochondrial changes and possibly dormant herpesviruses.

The main result does not hold up. The author compared the ME/CFS microRNAs with random ones, but the ME/CFS set contains some of the most studied microRNAs in biology, and most random ones are obscure. Well-studied molecules have more recorded targets because more people have looked. This review re-ran the test with the author's public data and fairer random sets. The convergence on the same genes disappeared. The connections between the genes became borderline, and what remained came from five microRNAs that one source study had chosen because of their role in blood vessels.

The input was also weak. The pooled list includes microRNAs that were not significantly different in their source study, and four that went in the opposite direction when that study repeated the measurement. No gene or protein was measured in patients. The herpesvirus link has no comparison group.

The question was worth asking, and sharing the full data made this check possible. But the paper does not show that microRNAs play a role in ME/CFS.

Grade: 3 / 10.
