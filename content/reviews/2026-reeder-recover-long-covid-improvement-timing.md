---
title: "Timing of Long COVID Improvement in Prospectively Followed RECOVER-Adult Participants"
authors: "Reeder HT, Donohue SE, Martin JN, Hornig M, Mosier JM, Ashktorab H, Atieh O, Blomkalns AL, Brim H, Chen Y, Cortez MM, Erdmann NB, Fang M, Flaherman VJ, Goepfert P, Goldman JD, Hamburg NM, Han JE, Heath JR, Jacoby VL, Jolley SE, Kelly JD, Kelly SW, Kim C, Krishnan JA, Letts RJ, Levitan EB, Modes ME, McComsey GA, Metz TD, Mullington JM, Ofotokun I, Okumura MJ, Castillo Paredes C, Patterson TF, Peluso MJ, Reece R, Selvaggi CA, Sherif ZA, Simhan HN, Singh U, Taylor BS, Taylor BD, Thaweethai T, Trinity JD, Troxel AB, Utz PJ, Vasey AJ, Weinberger E, Wiley Z, Wisnivesky JP, Yee LM, Horwitz LI, Foulkes AS, Levy BD"
journal: "Annals of Internal Medicine"
year: 2026
doi: "10.7326/ANNALS-25-05275"
url: "https://www.acpjournals.org/doi/10.7326/ANNALS-25-05275"
conditions: ["Long Covid"]
studyType: "Prospective cohort, n=1,019 with likely long COVID at 12 months, followed up to 51 months after infection"
design: observational
topics: ["course-outcomes"]
kind: paper
reviewedOn: 2026-12-06
guideVersion: "0.10.1"
model: "claude-opus-5-5"
effort: "high"
read:
  - "Full text: NIH author manuscript from PubMed Central (PMC13822315), as XML from NCBI E-utilities; the publisher's page, PDF and XML returned 403"
  - "Figures 1 to 3, viewed as images from PubMed Central"
  - "Tables 1 and 2, read as text from the XML"
  - "Figures A1 to A3: captions only; the PDFs were behind a browser check"
  - "Supplement (Figures S1 to S6, Tables S1 to S3), the publisher's PDF supplied by the editor: text read, and Figures S3 to S6 viewed as images"
  - "Abstract of the published version, from Europe PMC (PMID 42970801)"
  - "Crossref metadata for the DOI: https://api.crossref.org/works/10.7326/ANNALS-25-05275"
  - "Cited protocol paper, Horwitz 2023, full text from PubMed Central: https://doi.org/10.1371/journal.pone.0286297"
  - "Cited index paper, Geng 2025 (JAMA), abstract and front matter only from PubMed Central: https://doi.org/10.1001/jama.2024.24184"
score: 6
verdict: "A large, carefully analysed cohort shows symptom scores often fall in the years after long COVID at one year, but without a comparison group or any check on relapse it cannot say how much of the 'half improve' figure is lasting recovery rather than normal ups and downs."
confidence: "high"
importance: "high"
strengths:
  - "Large prospective cohort, visits every 3 months"
  - "Sound survival methods; absolute, not relative, estimates"
  - "Careful not to claim causes"
  - "Shows a much worse outlook for multisystem symptoms"
weaknesses:
  - "Entry on one high score; no comparison group"
  - "Relapse after improvement not reported"
  - "Small score changes count as improvement"
  - "Abstract claims 'complete remission' from one visit"
guideNotes:
  - "Cohorts selected on a single high symptom score: check for regression to the mean, such as a large share 'improving' at the first follow-up visit"
  - "Recovery estimates from time to first improvement: check whether relapse afterwards is reported"
  - "Threshold-crossing outcomes: check how far above the threshold people started, and whether baseline score is adjusted for"
humanInput: none
---

## Study design

This is a prospective cohort analysis from RECOVER-Adult (Researching COVID to Enhance Recovery), the large cohort study of long COVID (LC) funded by the US National Institutes of Health (NIH). It asks a simple question: of people who look like they have long COVID one year after their first infection, how many get better, and when?

Participants fill in a symptom survey every 3 months. From it the study computes the 2024 Long COVID Research Index (LCRI), a weighted score from 0 to 30 built from 11 symptoms: post-exertional malaise (PEM), fatigue, brain fog, dizziness, palpitations, change in smell or taste, thirst, chronic cough, chest pain, shortness of breath and sleep apnea. A score of 11 or more counts as "likely LC".

The main cohort is everyone with an LCRI of 11 or more at the 12-month visit after first infection: 1,019 people. Their follow-up starts at that visit. Two more cohorts are built the same way at 18 months (1,283 people) and 24 months (1,488 people). The cohorts overlap, so one person can be in more than one.

There are three outcomes, each measured as time to the first visit at which it happens:

- Primary: two visits in a row with an LCRI below 11.
- Secondary: one visit with at least a 50% drop in LCRI from the starting visit, plus "Good" or better quality of life on the Global Health survey of the Patient-Reported Outcomes Measurement Information System (PROMIS).
- Secondary: one visit with an LCRI of 0.

The analysis uses Kaplan–Meier curves, the standard method for estimating how many people reach an event by each time point when follow-up lengths differ. People who do not reach the outcome are censored at their last visit. Adjusted estimates by age, sex, variant wave and LC subtype come from a discrete-time Cox model with regression standardisation. Missing visits (11–13% of follow-up visits) were filled in by multiple imputation.

The design fits the question. A prospective cohort with visits every 3 months and up to about 4 years of follow-up after infection is the right way to measure the course of an illness. There is no intervention and no comparison group in this analysis.

The paper does not say whether this analysis plan was registered or published before the analysis was run. The author contributions say the authors "developed the study protocol and analysis plan", but no registration is cited.

## Sample selection

**How people got into the cohort.** Of 13,501 RECOVER-Adult participants with a recorded infection, 9,802 had enrolled by their 12-month point, and 7,183 (73.3%) completed the 12-month symptom survey. Of those, 1,019 (14.2%) scored 11 or more (Figure 1). The 2,605 people who missed the 12-month visit were excluded. The paper does not compare them with those who attended, so we cannot tell whether sicker or healthier people were more likely to be missing.

RECOVER-Adult recruits through clinics, community outreach, public health test lists and self-referral through its website. The protocol paper shows a 15% cap on self-referred participants was removed in August 2022. Self-referral to a long COVID study likely favours people with symptoms. That does not bias this analysis much, since everyone in it already has symptoms, but it limits how far the cohort stands for people with long COVID in general. The cohort is 78% female.

**How infection was confirmed.** The paper says participants had a "documented SARS-CoV-2 infection". It does not say how many were confirmed by a test. The protocol allows the World Health Organization's suspected, probable or confirmed categories, plus antibody tests, and notes that people "with a clinical diagnosis of COVID were included even without a positive test history". So some participants will have had no positive test. For a cohort where 79% were infected in the Omicron era, when testing was widespread, this is a smaller worry than for early-pandemic cohorts. But the share is not reported.

**The case definition.** "Likely LC" here means an LCRI of 11 or more at a single visit. Two things follow from that.

First, the LCRI is a research classification tool. The 2024 update paper describes it as an index "for classifying symptomatic LC and 5 symptom subtypes", and describes 11 as the "optimal threshold to identify participants with highly symptomatic LC". The same paper reports that the index classed 4% of participants with no known prior infection as likely LC. So a score of 11 or more is not specific to long COVID, and the paper itself says "it is not possible to discern from available data whether the symptoms are attributable to SARS-CoV-2 infection."

Second, one visit at or above the line does not show a persistent illness. The definition the paper quotes in its introduction, from the National Academies of Sciences, Engineering, and Medicine (NASEM), requires the condition to be present for at least 3 months. Entry here required no earlier visit at or above 11.

**What the cohort does not report.** There is no ME/CFS status, no postural orthostatic tachycardia syndrome or orthostatic intolerance (POTS/OI) status and no mast cell activation syndrome (MCAS) status. Severity is described only by the LCRI itself (mean 15.8, median 15, interquartile range 12–18). There is no measure of function such as a work, activity or Bell scale score. PEM is one of the LCRI's items, and the paper says it was common across subtypes, but the frequencies are in Figure A1, which I could not open. Only 9.1% were hospitalised during the acute infection, which makes this mainly a non-hospitalised cohort. That is the more relevant group.

## Outcome measures

All three outcomes are self-reported symptom scores. With no intervention, the usual concern about performance bias does not apply. The question is what crossing these lines means.

**The primary outcome.** Two visits in a row below 11 is a threshold crossing. Its meaning depends on where a person starts. Someone at 11 who drops to 10 twice meets it. Someone at 25 who drops to 12 does not. At least a quarter of the cohort started at 11 or 12 (the lower end of the interquartile range is 12.0), one or two points above the line. The paper does not report how much the LCRI changed among those who met the outcome, and it does not cite any work on how much LCRI change is clinically important. It calls the outcome a "meaningful" reduction without showing that.

The requirement for two visits in a row is a good choice. It filters out some one-off dips. But it covers only about 3 months.

**The 50% reduction outcome.** This is relative to each person's starting score, so it does not favour people near the threshold. Pairing it with "Good" or better quality of life is sensible. The quality-of-life measure is a single item from the PROMIS Global Health survey (score of 3 or more), which is a coarse measure. It is met at a single visit.

**LCRI of 0.** The paper's conclusion calls this "complete remission of symptoms". It means none of the 11 index symptoms at one visit. Long COVID involves many symptoms outside the index; the LCRI does not include, for example, pain or gastrointestinal symptoms. A single visit with none of 11 symptoms is not complete remission.

**Durability.** None of the outcomes says whether the improvement lasted. Each is the first time a person meets the condition. The paper does not report how many later went back above the threshold. The NASEM definition it quotes describes long COVID as "continuous, relapsing and remitting, or progressive". In an illness that relapses, the share who have ever met a short improvement condition is larger than the share who are better at any given time. The curves in Figure 2 are the first of these, but they will be read as the second.

## Bias

**Regression to the mean and fluctuation.** This is the main problem. People were selected because their score was high at one visit. Symptom scores vary from visit to visit. Some people who were above 11 on the day would have been below it on a different day. When they are measured again, they will tend to score lower, even if nothing changed in their illness.

Figure 2 shows signs of this. At 18 months, the first visit at which the primary outcome can be met (below 11 at 15 and at 18 months), about 22% had already met it. In panel B, about 18% had halved their score and reported good quality of life at 15 months, the very first follow-up visit, 3 months after entry. In a group defined as having a chronic illness at one year, this early jump is what visit-to-visit fluctuation plus selection on a high score would produce. The same jump appears in the 18- and 24-month cohorts (Figure S4): about 19% and 18% meet the primary outcome at the first possible visit, and about 14% and 13% meet the 50% reduction outcome at the first follow-up visit. A jump that recurs at the start of every cohort, whenever it starts, fits an effect of how people were selected better than a burst of recovery that happens to fall 3 to 6 months after each entry point. True recovery may account for part of it. The data do not show how much.

The paper discusses fluctuation, but only in the direction that would make its estimates too low:

> "If individuals whose LCRI ebbs and flows in a window around 12-months after infection are more likely to show improvement, then the estimated probability of improvement may be underestimated."

That is true for people whose score happened to be below 11 at 12 months: they were left out. The reverse is also true and not mentioned. People whose score happened to be above 11 at 12 months were let in, and their later "improvement" is partly a return to their usual level. That pushes the estimate up. Which effect is larger is not knowable from the paper.

**Censoring.** The number at risk in Figure 2A falls from 984 at 12 months to 503 at 24 months and 114 at 36 months. Part of that fall is people reaching the outcome. The rest is censoring. Kaplan–Meier estimates are unbiased only if people who leave follow-up have the same outlook as those who stay. Much of the censoring is likely administrative: 79% were infected in the Omicron era (from December 2021) and many had not yet reached 36 months when the data were drawn. But the paper does not say how many withdrew or were lost, as opposed to reaching the end of available follow-up. Nor does it explain why fewer people are at risk at each cohort's starting visit than are in the cohort: 984 against 1,019 (Figure 2), and 1,224 against 1,283 and 1,342 against 1,488 in the later cohorts (Figure S4). People who feel better may be less inclined to keep filling in long COVID surveys. People who are very ill may find the visits too hard. The direction is unknown, and the paper gives no comparison of people who left with people who stayed.

Administrative censoring also means the later parts of the curve rest more on people infected earlier. The adjusted analysis finds that people infected before Omicron improved less (35.9% by 36 months, against 48.3% for Omicron). So the 36-month figure leans on the group that improved less. This probably pulls the overall estimate down a little.

**Reinfection before the start.** Excluding people reinfected between first infection and the starting visit leaves the curves almost unchanged (Figures S5 and S6). That result is reassuring.

**Author bias.** The authors are RECOVER investigators. Several disclose ties to drug companies, such as consulting fees from Gilead, AstraZeneca or BioVie, but none has an obvious stake in a natural-history result. Patient representatives were co-authors and part of the writing committee. The paper's conclusion points two ways, towards "natural recovery" and towards "the urgent need for placebo-controlled therapeutic intervention trials". I see no sign of a preferred answer, apart from the one-sided limitation above.

## Statistical and methodological issues

The core methods are sound and well chosen. Kaplan–Meier curves with log-log confidence intervals, a discrete-time model that matches visits every 3 months, regression standardisation to give absolute adjusted probabilities rather than hazard ratios, and 25 imputed datasets pooled by Rubin's rules are all appropriate. Only one participant died, so competing risks do not matter. The authors explain collider bias clearly: conditioning on having long COVID can create links between pre-infection health and recovery that are not causal. They decline to interpret the adjusted estimates as causal for that reason. That is correct and better than many cohort papers.

Some points weaken the analysis:

- **No adjustment for starting score.** The adjusted model includes age, sex, subtype, wave, hospitalisation, vaccination, reinfection, cardiovascular disease, diabetes, obesity and rural residence. It does not include the LCRI at the starting visit. For the primary outcome and for LCRI of 0, people who start higher have further to fall. Subtypes are ordered by how many symptoms they have, so subtype 5 (multisystem) probably starts with the highest scores. The paper does not report starting LCRI by subtype. Part of the subtype gradient could come from distance to the threshold, not a different prognosis. Table S1 helps here. On the 50% reduction outcome, which does not depend on distance to the threshold, subtype 5 still does worst: 37.8% by 36 months, against 62.9% for subtype 1. But the gap is 25 percentage points rather than the 41 on the primary outcome (18.6% against 59.6%), and the adjusted hazard ratio for subtype 5 against subtype 1 is 0.47 rather than 0.20 (Table S3). So the multisystem subtype really does improve less, but the primary outcome exaggerates by how much. The paper's statement that "similar patterns" hold across all outcomes is also only partly true: on the 50% outcome, subtype 2 does slightly better than subtype 1 (66.3% against 62.9%), and on the LCRI-of-0 outcome the wave difference almost disappears (25.2% Omicron against 22.9% pre-Omicron, Table S2).
- **Imputation and thresholds.** Missing LCRI values were imputed as continuous numbers and then turned into events. Imputed values near 11 can cross the line by chance. With 11–13% of visits imputed, some events will rest on imputed visits. The paper does not say how many.
- **Reinfection during follow-up.** The paper excludes reinfection near the starting visit and runs a sensitivity analysis without people reinfected before the starting visit. It does not address reinfections after the start, which could delay improvement or cause relapse.
- **Treatments.** The paper notes that treatment use during follow-up was not examined.
- **The later cohorts.** The abstract says that among people with likely LC at 18 and 24 months, "relative timing of subsequent symptom improvement was similar." That holds for the 18-month cohort: 34.1% met the primary outcome within 12 months of the start and 47.4% within 24 months, against 36.2% and 50.1% in the 12-month cohort. It does not hold well for the 24-month cohort: 27.1% and 38.8% (Figure S4). That is about a quarter lower. The results section calls this "generally slightly smaller". The 24-month cohort has more people infected before Omicron (52%, against 21% in the 12-month cohort), and they improve less, so the difference may partly reflect that. But the plain reading is that the longer people have had likely LC, the lower their chance of improving, and the abstract does not say so.
- **Overlap between cohorts.** The discussion suggests that overlap "may explain why the prospective probability of improving is similar across the three cohorts." The overlap is real but partial (Figure S3). Of the 1,283 people in the 18-month cohort, 488 (38%) are also in the 12-month cohort. Of the 1,488 in the 24-month cohort, 454 (31%) are. The figure's caption has the single-cohort counts in the wrong order: the bars show 387 people only in the 12-month cohort and 721 only in the 24-month cohort, not the other way round.

## Interpretation and spin

The results section describes the numbers accurately. The problem is the wording in the abstract's conclusion:

> "Among persons with likely LC 12 months after initial SARS-CoV-2 infection, one half experience meaningful reductions in symptoms by 36 months, whereas a quarter experience complete remission of symptoms."

"Meaningful" is not established. The primary outcome is a threshold crossing, and for a quarter of the cohort that can mean a drop of one or two points. "Complete remission of symptoms" describes an LCRI of 0 at one visit: none of 11 listed symptoms, on one day, with no check on whether it lasted. "Experience" suggests a lasting state. What was measured is the first time a short condition was met.

The discussion is more careful: "about half improved within the following two years" and "had no LCRI symptoms". Those phrasings are fair. The abstract is what will be quoted.

The abstract also calls the timing of improvement "similar" in the 18- and 24-month cohorts. For the 24-month cohort it was about a quarter lower (see above). For a patient who has been ill for two years, that difference matters.

The second half of the conclusion, that natural improvement makes "placebo-controlled therapeutic intervention trials" necessary, is well supported. If anything, the regression-to-the-mean problem makes the point stronger. An uncontrolled trial that enrols people on a high score will see improvement whatever the treatment.

## What this demonstrates

In a large US cohort of people with a high symptom score one year after COVID, scores tend to fall over the next two to three years. By the Kaplan–Meier estimate, about 36% have two visits in a row below the threshold by 24 months after infection and about 50% by 36 months. About 27% have a visit with none of the 11 index symptoms by 36 months.

The outlook differs a lot by symptom pattern. By 36 months, the adjusted estimate for the primary outcome was 59.6% in subtype 1 (smell or taste change most prominent) and 18.6% in subtype 5 (multisystem symptoms). Part of that gap comes from how the primary outcome works. On the 50% reduction outcome the figures are 62.9% and 37.8% (Table S1). The multisystem subtype still improves least on every outcome. For readers interested in the PEM- and fatigue-heavy form of long COVID that overlaps with ME/CFS, the subtype 5 figures are likely more relevant than the headline average, though the paper does not report ME/CFS status, so this cannot be checked.

The chance of improvement also looks lower the longer people have been ill. In the cohort with likely LC at 24 months, 38.8% met the primary outcome within the next two years, against 50.1% in the 12-month cohort.

What it does not show:

- How much of the improvement is real change and how much is fluctuation and selection on a high score. There is no comparison group to separate them.
- Whether improvement lasts. Relapse after meeting an outcome is not reported.
- Whether the improvement is clinically important or changes function. No function or work measure was used.
- Anything about causes. The authors say this themselves.

## Critical missing elements

- **A benchmark for regression to the mean.** RECOVER-Adult includes people with no known infection, and the 2024 index paper reports that 4% of them score as likely LC. Running the same analysis on that group would show how much "improvement" comes from fluctuation and selection alone. Alternatively, requiring a score of 11 or more at two visits in a row for entry would reduce the problem.
- **Durability.** The share who are below the threshold at each later visit, or a multi-state model that counts relapses, would show how many stay better.
- **Size of change.** The distribution of LCRI change among those who met the primary outcome, and the starting LCRI by subtype.
- **Censoring.** Counts of withdrawal and loss to follow-up, separate from the end of available data, and a comparison of people who left with those who stayed.
- **Clinical characterisation.** ME/CFS, POTS/OI and MCAS status, and a functional measure.
- **How infection was confirmed**, with the share confirmed by a test.

## Recommendations

**For patients and clinicians.** The paper gives a rough answer to a real question. Many people with high symptom scores at one year score lower later. But "half improve" is not "half recover". The figure includes people who dipped just below a line, and the paper does not show whether the improvement lasted. For people with the multisystem pattern, the estimate is about one in five by three years after infection on the main outcome, and about two in five on the 50% reduction outcome. The true figure for lasting recovery may be lower. For people who are still ill at two years, the figures are lower than the headline.

**For trialists.** The main lesson stands: trials in long COVID need concurrent controls. The early jump in Figure 2 also suggests requiring symptoms at two or more visits before enrolment, to cut the improvement that comes from selection on a high score.

**For the authors.** Report the analyses listed above, especially the uninfected benchmark and relapse after improvement. Tone down "meaningful" and "complete remission" in the abstract, and say there that the 24-month cohort improved less. Correct the caption of Figure S3.

## Final assessment

This is a well-executed descriptive analysis from a large prospective cohort, with methods suited to the question and an unusually clear treatment of collider bias. The numbers in the main text are reported accurately, apart from small slips in the supplement's captions, and the confidence intervals are tight. The conclusion that trials need placebo controls follows directly from the data.

The main claim, as worded in the abstract, is weaker than stated. Three problems compound each other. Entry on a single high score, with no comparison group, means some of the measured improvement is regression to the mean, and the early jump in Figure 2 suggests that share is not small. The outcomes are first crossings of short conditions, with no check on relapse in an illness that the definition the paper quotes describes as possibly relapsing and remitting. And the primary outcome is a threshold that some people met with a one- or two-point change. The paper names only the version of the fluctuation problem that would make its estimates too low. The supplement adds two smaller points: the subtype gradient is partly an effect of the threshold, and the 24-month cohort improved less than the abstract's "similar" suggests.

What prevents a higher score: no way to separate true improvement from fluctuation and selection, no data on durability, and abstract wording ("meaningful", "complete remission") that goes beyond what was measured. What prevents a lower score: the design is the right one for the question, the cohort is large and followed prospectively, the statistics are sound, the results hold when people reinfected before the start are left out, the subgroup findings are reported as descriptive rather than causal, and the main practical conclusion is correct. The descriptive numbers themselves are not in doubt; their meaning is. That places it in the band for a real contribution whose main claim is weaker than stated.

I read the NIH author manuscript, not the version of record, and the publisher's supplement. I could not open Figures A1–A3; the figures behind A2 and A3 are in Tables S1 and S2, but the symptom frequencies by subtype in Figure A1 are unchecked.

## Executive summary

This study followed 1,019 people in RECOVER-Adult, a large US cohort, who had a high score on a long COVID symptom index one year after their first COVID infection. It asked how many fell below the long COVID threshold, and when. About 36% had two visits in a row below it by two years after infection, and about 50% by three years. About 27% had a visit with none of the index's 11 symptoms by three years. People with a multisystem symptom pattern fared much worse: about 19% met the main outcome by three years, against about 60% of those whose main symptom was a change in smell or taste. On a measure that counts halving the score, the gap was smaller, 38% against 63%, but still large. People who still had likely long COVID at two years improved less than those at one year: about 39% met the main outcome over the next two years, against 50%.

The methods are sound and the numbers are reported accurately. The authors are careful not to claim causes. Their point that treatment trials need placebo groups is well supported.

But the headline overstates what was measured. People entered the study because their score was high at one visit. Scores go up and down, so some fall later without any real change in the illness. This is called regression to the mean. The steep early rise in the improvement curves fits that. There was no comparison group to measure it. The study also counts only the first time someone met an improvement condition. It does not say how many got worse again. For a quarter of the cohort, "improvement" could mean a drop of one or two points. The abstract calls this "meaningful" and calls a single symptom-free visit "complete remission", which the data do not show. It also calls the outlook at two years "similar" to the outlook at one year, when it was about a quarter lower. There is no information on ME/CFS status or daily function.

Grade: 6 / 10.
