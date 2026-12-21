---
title: "Mast Cell Activation Assays in Post-Acute Infection Syndromes Provide Evidence for Altered Mediator Release"
authors: "Rohrhofer J, Piatek K, Khalil M, Milicic M, Allerstorfer V, Rohr-Udilova N, Vopava S, Perkmann T, Stingl M, Westermeier F, Untersmayr E"
journal: "International Journal of Molecular Sciences"
year: 2026
doi: "10.3390/ijms272411530"
conditions: ["ME/CFS", "Long Covid", "MCAS"]
studyType: "Case-control, 36 patients and 40 controls, laboratory mast cell assay plus a 15-patient questionnaire"
design: case-control
topics: ["immune-system", "diagnosis-biomarkers", "treatment"]
kind: paper
reviewedOn: 2026-12-21
guideVersion: "0.10.1"
model: "claude-opus-5"
effort: "high"
draft: true
read:
  - "Full text, from the publisher's PDF at https://www.mdpi.com/1422-0067/27/24/11530"
  - "Figure 1 (recruitment flowchart), extracted from the PDF and viewed as an image"
  - "Figure 2, panels A to G, extracted from the PDF and viewed as an image, with panels A to D enlarged and viewed again"
  - "Supplementary material: Table S1, and Figure S1 (the flow cytometry gating strategy) viewed as an image"
  - "STIMULATE-ICP drug trial, full text: https://doi.org/10.1016/S1473-3099(26)00242-2"
  - "Omdal et al. 2018 on fatigue in mastocytosis, full text: https://doi.org/10.1177/2058738418803252"
  - "Bahri et al. 2018 on the mast cell activation test, abstract only: https://doi.org/10.1016/j.jaci.2018.01.043"
  - "Weinstock et al. 2021 and the Valent 2019 mast cell activation syndrome criteria: not opened, known only from this paper's own description of them"
score: 4
verdict: "A single unblinded pilot run, in which the only positive result is a composite measure built from two separate assay runs, cannot support the claim that mast cells behave differently in these illnesses."
confidence: "moderate"
importance: "moderate"
strengths:
  - "Post-exertional malaise required in both patient groups"
  - "Controls include people who caught the virus and recovered"
  - "Negative results shown, with every data point plotted"
  - "Frank limitations: no blinding, no repeat runs"
weaknesses:
  - "Key result is one composite from two separate runs"
  - "Tryptase below the test's measurable range in most samples"
  - "A second significant result is missing from the text"
  - "Questionnaire reached 15 of 36 patients, with no controls"
context:
  - note: "A randomised open-label trial published in July 2026 gave 193 people with Long Covid famotidine plus loratadine for 12 weeks. Their fatigue score fell 1.48 points further than usual care at 12 weeks, on a scale of 10 to 50, and 12 weeks after the drugs stopped the groups were no longer significantly different."
    source: "https://doi.org/10.1016/S1473-3099(26)00242-2"
guideNotes:
  - "Composite ratios: check whether either component is significant alone, and whether both came from the same assay run"
  - "Check whether the key laboratory readout sits above the assay's limit of quantification"
  - "Flow cytometry: check whether the gating excludes the very population the outcome is about"
  - "Plasma-transfer assays: the patients' own symptomatic drugs are in the plasma being tested"
---

## Study design

This is a cross-sectional case-control study in two parts: a laboratory experiment and a retrospective questionnaire.

There are four groups. Twenty people with post-COVID-19 syndrome (PCS) whose leading symptom was fatigue, the paper's "PCS Fatigue" group. Sixteen people with ME/CFS who had never had SARS-CoV-2 and whose illness began after Epstein-Barr virus (EBV) infection. Twenty people who had recovered from SARS-CoV-2 (convalescent controls). Twenty healthy people who had never had SARS-CoV-2. That is 36 patients and 40 controls. They were recruited between April 2021 and August 2022.

The experiment works like this. Plasma from each participant is added to LAD2 cells at 10% by volume for 30 minutes. LAD2 is a human mast cell line grown from the bone marrow of a patient with mast cell leukaemia. The cells are then checked for three signs of degranulation — the release of substances stored in granules inside the cell. Two are measured in the fluid around the cells: β-hexosaminidase, an enzyme, as a percentage of the cell's total content; and tryptase, a protease, as an absolute concentration. The third is the appearance of degranulation markers on the cell surface, measured by flow cytometry, a method that counts individual cells by the proteins on them. Baseline tryptase in the participant's own plasma is measured separately.

It is worth being clear about what this assay asks. It does not measure the participants' own mast cells. It asks whether something circulating in a participant's blood makes a cultured cell line release its granule contents — mast cell activation (MCA), in the paper's shorthand. That is a different question from whether a patient's mast cells are activated in their body, and the paper moves between the two.

The second part is a questionnaire. All 36 patients were contacted again, after the blood work, and asked about food and drug intolerance, symptoms after exertion or stress, and whether mast-cell-directed drugs had helped. Fifteen replied.

The authors describe the laboratory work plainly as "explicitly designed as a pilot experiment to generate preliminary data". They state that it was run without repeat experiments, without coefficients of variation, without blocking the immunoglobulin E (IgE) receptor before stimulation, and without a "plasma only" control for each participant. That description is accurate and it governs everything that follows.

## Sample selection

The case definitions are better than average. ME/CFS was diagnosed on the 2015 Institute of Medicine criteria, which require post-exertional malaise (PEM). PCS patients had to have fatigue, PEM and clinical signs of autonomic, orthostatic or neurocognitive dysregulation. Both patient groups are recorded as 100% PEM. Postural orthostatic tachycardia syndrome (POTS) was diagnosed in 20% of the PCS group and 37.5% of the ME/CFS group, and the paper reports it. Having a convalescent control group — people who caught the same virus and recovered — is the right comparison for post-COVID patients, and many studies do not bother.

Against that:

- PEM was not operationalised with a validated instrument such as the DePaul Symptom Questionnaire. It was taken from clinical history.
- Who made the ME/CFS diagnoses is not stated. The exclusion list is short — malignancy, diabetes, inflammatory bowel disease, sepsis, and recent immunosuppressives, antibiotics, analgesics or antacids — and no diagnostic work-up for other causes of fatigue is described. If the share of true ME/CFS cases is, say, 0.7, a real effect shrinks towards 0.7 of its size and the sample needed roughly doubles. With 16 patients this matters.
- Illness duration is not reported for anyone. The only floors given are at least 10 weeks since acute SARS-CoV-2 and at least 12 weeks since acute EBV infection. Ten weeks is short for a post-COVID cohort; three months is the usual minimum and six is better. The actual distribution would probably be reassuring, but it is not shown.
- There is no severity measure. No Bell scale, no functional capacity score, nothing. We cannot tell whether these are mildly affected people who can attend a university hospital for a blood draw or severely affected people, and in practice a cohort recruited this way will not include the housebound.
- PEM status at the time of blood sampling is not recorded. If plasma composition shifts during PEM, this is noise added to every group.
- How "SARS-CoV-2-naïve" was established for the ME/CFS and healthy groups is not stated. The screening described is a polymerase chain reaction (PCR) or antigen test before inclusion, which detects a current infection, not a past one. By 2022 silent infection was common, and nucleocapsid serology is not mentioned.
- Healthy controls are described only as healthy, not as sedentary, inactive or deconditioned.
- Anxiety or depression is reported in 10% and 18.75% of patients, with no instrument named.
- The groups are well matched on sex: exactly 75% female in all four. Median ages run from 30 to 39, with the convalescent group youngest and the ME/CFS group oldest.

One matching problem is specific to this design and goes unmentioned. Antihistamines, mast cell stabilisers and leukotriene inhibitors were not exclusion criteria. The follow-up shows that 11 of the 15 patients who answered were taking them. Those drugs circulate in plasma, and plasma is exactly what was added to the cells. The paper never says who was on what at the blood draw. The likely direction is to suppress degranulation, which works against the reported finding rather than creating it, but it is an uncontrolled difference in the material being tested, and the same drugs are the ones the paper goes on to recommend.

Two parts of Table 1 are close to circular. PEM is an inclusion criterion for the patients and effectively an exclusion for the controls, so the 100% against 0% and its p < 0.0001 are not findings. "Multisystem symptoms compatible with MCA" is defined in the methods as symptoms spanning at least two organ systems. ME/CFS and post-COVID syndrome are defined as multisystem illnesses. Reporting 90% and 93.75% in patients against 10% and 20% in controls therefore restates the entry criteria more than it discovers anything. Several rows have zero counts in both control groups, where the chi-squared test the paper used is not valid and Fisher's exact test would be needed. To the authors' credit, the statistics section says these p-values are descriptive and not confirmatory.

The questionnaire sample is the weakest part. Fifteen of 36 patients replied: 6 of 20 in the PCS group (30%) and 9 of 16 in the ME/CFS group (56%). Fifty-eight per cent did not respond. People who have mast cell symptoms, and who take mast cell drugs, are the people most likely to fill in a questionnaire about mast cell triggers. And no control group was sent this questionnaire at all.

## Outcome measures

All the laboratory measures are objective in the sense the guide uses: nobody's effort or expectation can move them. Performance bias is not the issue here. Validity is.

**Plasma baseline tryptase (Figure 2A).** Medians sit between about 1.65 and 2.1 µg/L in all four groups with no differences — unremarkable, as the authors say. The methods describe how tryptase was measured in the cell supernatant, on a clinical ImmunoCAP system, but never say how the baseline plasma measurement in this panel was made. Presumably the same platform; the paper does not say.

**β-hexosaminidase release (Figure 2C).** Released enzyme as a percentage of total cell content, measured with a fluorescent substrate. A conventional degranulation readout.

**Secreted tryptase (Figure 2D).** An absolute concentration in the supernatant, measured on a clinical ImmunoCAP system. Not normalised to the cells' total tryptase content.

**The ratio of the two (Figure 2B).** This is the paper's headline measure, and it has several problems at once.

It is a percentage divided by a concentration, so it carries units: the y-axis reads "(%)/(µg/L)". It is not the proportion of one mediator to another. The caption writes the denominator as mg/L while the axis says µg/L.

Its two components came from separate experimental set-ups. The β-hexosaminidase assay used 20,000 cells per well in 200 µL; the tryptase assay used 30,000 cells per well in 300 µL, in different plates. So the ratio divides a value from one run by a value from another, and any well-to-well or run-to-run variation feeds straight into it. With no repeat runs there is no way to know how large that variation is.

Most secreted tryptase values in Figure 2D sit below the black dotted line at 1 µg/L, which the caption identifies as the manufacturer's assay baseline threshold; the caption for Figure 2A calls the same 1 µg/L line the lower quantification threshold, adjusted for the dilution used. Counting points on the figure, roughly four in five samples fall below it. The ones that clear it are concentrated in one group: most of the convalescent controls' values sit at or above the line, against one or two in each of the other three groups. So the denominator of the headline ratio is below the manufacturer's threshold for most samples, and the group that most often exceeds it is the comparator in the headline comparison. A denominator that low makes a ratio unstable, because small absolute errors there produce large swings in the result.

And there is no plasma-only control for each participant, which the authors list as missing. Plasma contains both tryptase and β-hexosaminidase activity, and both are added to the well along with the plasma. Plasma tryptase medians sit near 2 µg/L; at a tenth of the volume that is roughly 0.2 µg/L carried into a supernatant measurement whose median is under 1 µg/L, and the unstimulated negative control line sits at about the same value. So a substantial share of the tryptase signal may not be cell release at all. Carry-over does not explain the group pattern — the ME/CFS group has the highest plasma tryptase and the lowest supernatant tryptase — but it adds unmeasured noise to the denominator.

**Flow cytometry (Figure 2E to G).** Here the gating defeats the measurement. Supplementary Figure S1 shows that events are first split by forward and side scatter into a gate labelled "LAD2_degranulating" (12.4% of events) and one labelled "LAD2_undegranulated" (39.8%). The analysis then proceeds inside the undegranulated gate, and the Figure 2 axes say so: "undegranulated CD63+ cells (%)". Cells that had degranulated were removed before degranulation markers were counted. The obvious readout — what share of cells fell into the degranulating gate — is never reported. The methods add that the undegranulated gate was defined partly by "lower expression of the degranulation markers CD63 and CD107a", which would make the panels close to circular; the supplementary figure shows the gate drawn on scatter alone. Either way, these three null results carry little weight.

Two further gaps in the same figure. A viability stain was used, but no viability gate appears in the gating strategy. CD117, a mast cell identity marker, was stained for, but no CD117 gate appears either and no CD117 data appear anywhere in the paper — although the Results state that "flow cytometric analysis of surface marker expression showed high expression of the mast cell identity marker CD117 which indicates full maturation and viability". Doublets were excluded on side scatter rather than forward scatter. The number of samples per group in each panel is never stated.

Nothing was measured for histamine, prostaglandin D2 or leukotrienes — the mediators the clinical argument is actually about.

## Bias

The assays were not blinded, and the paper says so in plain words: "Blinding was not implemented, and researchers performing the LAD2 assays and flow cytometric analyses were aware of the sample group assignments." Most papers leave this out. For a plate-based biochemical assay the scope for unconscious influence is narrower than for, say, scoring tissue sections, but it is not nil: plate layout, which samples get repeated, which wells are dropped.

The authors' starting position is stated openly in the introduction: "our central hypothesis is that post-infectious mast cell dysregulation does not operate via classical, IgE-mediated pathways, but rather through non-canonical activation routes." Having a hypothesis is not a flaw. What matters is what happens when most readouts come back null, and here the one positive result is presented as confirmation while the nulls are attributed to sample size.

Funding came from the Vienna Science and Technology Fund, grant ME-CFS24-004. One author is employed at a private Vienna practice, which is declared. No commercial interest in a mast cell drug is apparent.

Sample handling is a real concern and is not addressed. Plasma was stored at −20 °C for up to four years, with up to three freeze–thaw cycles. Minus 20 °C is not the usual choice for long-term plasma storage. Heparin was used as the anticoagulant rather than EDTA (ethylenediaminetetraacetic acid), and the paper's stated reason is sound: EDTA binds calcium, which mast cell degranulation needs, and makes the cells clump. One consequence goes unmentioned. Unlike EDTA, heparin leaves complement able to activate, so complement fragments generated during storage and thawing are among the plasma components that could set these cells off, and they vary with handling rather than with disease. Recruitment ran over 16 months, and there is no reason to think the four groups were recruited evenly across it; SARS-CoV-2-naïve ME/CFS patients and naïve healthy controls became harder to find as the period went on. Storage time per group, freeze–thaw count per sample, assay batch and plate position are not reported. The reader has no way to tell how much of the between-group variation in Figure 2 is biology and how much is handling.

## Statistical and methodological issues

The analysis is a Kruskal-Wallis test followed by Dunn's test with a Bonferroni correction, within each panel, two-tailed, with p < 0.05 taken as significant. Exact p-values are never given; the figure shows a single asterisk.

There are seven panels, each with six possible pairwise comparisons. Correcting within a panel is appropriate. There is no correction across the seven readouts. Two comparisons out of roughly 42 came out significant.

Here is what matters most, and it is visible only in the figure.

The two significant results are: in panel B, the β-hexosaminidase-to-tryptase ratio, PCS Fatigue against convalescent controls; and in panel D, secreted tryptase, convalescent controls against healthy controls.

**The second is not mentioned anywhere in the text.** The Results report the ratio finding, then state only that "No significant variations in receptor expression of classical degranulation markers (CD63 and CD107a) or MRGPRX2 were observed across the groups." Secreted tryptase on its own is never discussed. A reader who does not look closely at panel D will not learn that the two control groups differ significantly from each other on the measurement that forms the denominator of the headline result.

That difference deserves an explanation and gets none. The convalescent controls are people who had an asymptomatic or mild SARS-CoV-2 infection — with two unexplained exceptions — and recovered. Their plasma produced more tryptase release than the plasma of never-infected healthy controls — more, in fact, than either patient group. Either a mild infection leaves a lasting change in plasma that acts on mast cells, which would be interesting and is nowhere discussed, or something about batch, storage or handling differs between these groups. Both possibilities undermine the main comparison, because the main comparison is against this group.

The ratio result itself is fragile for a second reason. Reading medians off the figure, the ratio runs at about 51 in PCS, 50 in ME/CFS, 42 in healthy controls and 33 in convalescent controls. So both patient groups sit above both control groups, which is the direction the hypothesis predicts. But only one of the four patient-versus-control comparisons reaches significance. PCS against healthy controls does not. ME/CFS, which the paper treats as the same kind of illness and which has almost the same median as PCS, does not reach significance against either control group.

And neither component of the ratio is significant on its own. Panel C, β-hexosaminidase release, shows no significant differences anywhere. Panel D shows none involving a patient group. The significance exists only in the composite. Working the numbers back from the figure, roughly two-thirds of the PCS-versus-convalescent gap in the ratio comes from higher β-hexosaminidase release and one-third from lower tryptase. Two non-significant differences in the same direction, multiplied together in an unvalidated composite built from separate assay runs, produce one asterisk. That is a thin foundation for a title.

Other points:

- There was no power calculation, no pre-registration and no analysis plan. For a pilot that is defensible. It does mean one positive result among seven readouts is hypothesis-generating, which is what the limitations paragraph says and what the abstract and conclusions do not.
- Table 2 has no statistical test and no control column.
- The two halves of the paper are never linked at the level of individuals. The 15 questionnaire responders all had plasma in the assay. If this ratio is to be a biomarker, the first question is whether the people with high ratios are the people with food intolerance, or the people who improved on antihistamines. With 15 people the test would be underpowered, but its complete absence means the biomarker claim has no support of any kind. The paper says the clinical picture "mirrored" the laboratory finding; mirroring was never tested.
- The medication result has a denominator problem. Figure 1 shows that among ME/CFS responders, 7 of 9 were taking mast-cell-directed medication and 2 had stopped, annotated "stopped, no benefit". Among those still taking it, 0 of 4 PCS patients and 0 of 7 ME/CFS patients reported no improvement. People who do not benefit stop taking a drug, which moves them out of the denominator. A clean sweep among current users is what that produces. The Results describe "the majority experiencing periodic or permanent symptomatic relief" and the abstract presents the improvement as a finding; neither mentions the selection.

## Biological plausibility

The hypothesis is reasonable on its face. Mast cell mediators cause vasodilatation, increased vascular permeability and gut symptoms, and many patients with these illnesses report food, drug and alcohol intolerance. Nothing about the idea is far-fetched.

But the paper never engages with PEM, which both patient groups had to have to be enrolled. Mast cell degranulation happens in minutes. PEM starts after a delay of hours to days and lasts for days. It is triggered by cognitive, orthostatic, emotional and sensory load as well as physical exertion, and it includes muscle symptoms when the muscles were not used. Any mechanism proposed for these illnesses has to say something about that pattern. This one is not asked to.

The natural experiment is informative without being decisive. In mastocytosis, mast cell numbers and mediator release are grossly raised. Fatigue in mastocytosis is common and severe: a controlled study of 28 patients and 28 age- and sex-matched healthy controls found clinically significant fatigue in about half the patients and in none of the controls. So mast cell activation can clearly make people very tired, and the hypothesis survives this test. What nobody appears to have done is apply PEM criteria to a mastocytosis cohort. That is a cheap and direct test, and its absence is a gap in the field rather than a fault of this paper.

The internal coherence of the result is also weak. If these patients' plasma carried a mast cell activating factor, the expectation is more surface CD63 and CD107a, and more secreted tryptase. Neither happened; the patient groups were, if anything, lower on tryptase than one control group. The authors handle this by describing the phenotype as "altered" rather than increased, which is difficult to disprove.

Finally, the assay answers a different question from the one the introduction poses. The introduction argues that mast cell activation in these conditions is chronic, local and tissue-resident, which is offered as the reason blood tryptase looks normal. A plasma-transfer assay tests whether something circulating in blood activates mast cells. If the problem is local, patient plasma need not do anything to a cell line; if patient plasma does act on a cell line, the factor is circulating, not local. The paper does not notice the mismatch, and it is the mismatch that would need resolving before this assay could mean what the title says it means.

## Interpretation and spin

The limitations paragraph in this paper is genuinely good. It names the cross-sectional design, the cell line, the absence of repeat runs, the missing plasma-only control, the missing IgE blockade and recall bias in the questionnaire. The abstract and the conclusions do not match it.

The title is "Mast Cell Activation Assays in Post-Acute Infection Syndromes Provide Evidence for Altered Mediator Release".

The abstract says: "we observed a significant shift toward an altered degranulation phenotype in PAIS patients, characterized by an elevated ratio of secreted β-hexosaminidase and tryptase". What was observed is one significant comparison, for one of the two patient groups, against one of the two control groups, on a composite measure, in a single unreplicated run.

The abstract also says: "Clinically, this functional shift was mirrored by susceptibility to MCA triggers, with PAIS patients having higher rates of food and drug intolerances and stress-induced gastrointestinal exacerbations." Higher than whom? Table 2 has two columns, both of them patients. No control group was given this questionnaire. These rates are not compared with anything.

And: "Crucially, a subset of PAIS patients independently utilizing mast-cell-stabilizing medications (such as antihistamines, mast cell stabilizers, and leukotriene inhibitors) reported symptomatic improvement." Eleven people, retrospectively, unblinded, with no comparison group, and with the known non-responders moved out of the denominator.

The discussion states that the result "provides initial evidence for an IgE-independent activation profile". The IgE receptor was not blocked. The limitations paragraph on the next page says so.

The conclusions go furthest: "Because atypical degranulation profiles routinely evade standard tryptase-based allergy diagnostics, adopting broader functional assays in clinical practice could significantly reduce long diagnostic delays. Modulating this immune axis opens immediate avenues to alleviate debilitating systemic symptoms, including orthostatic intolerance, extreme fatigue and gastrointestinal distress, thereby substantially improving the patient's quality of life." No diagnostic pathway was tested. No treatment was tested. The paper also sets up a choice between "permanent viral immune imprinting or a prolonged Th2-biased immune shift" as the thing future work must decide between, having measured neither.

One description is wrong. The discussion says, of mast cell activation tests (MATs): "MATs are frequently used to determine whether mast cells are releasing excessive amounts of inflammatory chemicals, such as histamine and tryptase, that may be causing symptoms throughout the body." The first paper cited for that sentence set the test up differently. It grew mast cells from each patient's own blood precursors, coated them with that patient's serum, then added a specific allergen, and used the result to tell real peanut allergy from mere sensitisation. It is a test of whether a patient's antibodies can trigger degranulation against a named allergen. It does not measure whether a patient's mast cells are releasing mediators in the body. This paper's assay drops the allergen, drops the patient's own cells, and uses whole plasma, so it is a third thing again. The same mismatch undercuts the paper's reason for choosing a cell line — "minimizing donor-specific variability" — since the cited test deliberately uses each donor's own cells.

A number of small errors suggest the manuscript was not read closely before it was published. The caption for Figure 2C gives the formula for β-hexosaminidase release entirely in terms of tryptase. The ratio's denominator is mg/L in the caption and µg/L on the axis. The methods say participants had "an asymptomatic or mild disease course, with four expectations in the PCS group and two expectations in the convalescent control group" — presumably exceptions, and what they were is not said. The abbreviation list defines two abbreviations, CD35 and ELISA (enzyme-linked immunosorbent assay), that appear nowhere in the paper. The heading of section 2.1 reads "High Prevalence of Symptoms Associated with Multisystem Symptoms Compatible with MCA". None of these changes a result.

## What this demonstrates

- Baseline plasma tryptase is normal in post-COVID fatigue and in ME/CFS, and does not differ from either control group. This is consistent with existing practice and worth having on record with data points shown.
- Patient plasma did not change the surface degranulation markers measured here, though the gating makes that null hard to interpret.
- In one unreplicated run, a composite of β-hexosaminidase release and secreted tryptase differed between post-COVID patients and convalescent controls. That is a reason to repeat the experiment properly. It is not evidence that mast cells behave differently in these illnesses.
- Patients with these diagnoses report multisystem symptoms, intolerances and benefit from antihistamines. That was already established from questionnaire studies, and the design here — partly circular inclusion criteria, a 42% response rate, no controls — adds little.

What it does not demonstrate: that mast cells are activated in these patients; that any such activation is IgE-independent or runs through MRGPRX2, a receptor that lets mast cells respond to drugs and neuropeptides without antibodies; that this assay could work as a diagnostic test; or that mast-cell-directed drugs help.

## Critical missing elements

- A plasma-only control well for each participant. Without it, enzyme that came from the plasma is counted as release from the cells. The authors list this as missing.
- Repeat runs and coefficients of variation. One pilot run gives no estimate of assay noise. The authors list this too.
- Both components of the ratio measured in the same wells.
- The share of cells falling into the degranulating gate — the natural flow cytometry readout, which was discarded in favour of counting markers on cells defined as not having degranulated.
- Any positive test of the proposed mechanism: an MRGPRX2 antagonist, a knockdown, IgE receptor blockade, or fractionation of plasma to identify the active component. The central hypothesis is assumed throughout and tested nowhere.
- Histamine, prostaglandin D2 or leukotriene measurements.
- Any individual-level link between the laboratory result and a clinical feature.
- A control group for the follow-up questionnaire.
- Illness duration, severity, and PEM status at sampling.
- Storage time, freeze–thaw count, assay batch and plate layout by group.
- What medication participants were taking when blood was drawn.
- The underlying numbers. Data are "available on request from the corresponding author".

## Context beyond the paper

The clinical half is not independent of earlier work. The paper states that the symptoms in Table 1 "were previously characterized in our related clinical investigation", citing the group's 2025 study of gastrointestinal barrier disruption in post-COVID fatigue patients. Table 1 should be read as a re-presentation of a described cohort, not as new clinical data.

The consensus criteria for mast cell activation syndrome (MCAS) that the paper cites have three limbs: typical episodic multisystem symptoms; a transient rise in a mast cell mediator during an episode; and a response to mast-cell-targeting drugs. This cohort meets the first and offers uncontrolled self-report for the third. The second was not tested. Figure 2A shows baseline tryptase outside any episode, which is not what the criterion asks for; no mediator was measured during a symptom flare. That matters for the paper's framing, because its case for new functional assays rests on normal baseline tryptase, and normal baseline tryptase was never the thing the criterion was about. The paper is explicit that its symptom category "does not establish a diagnosis of MCAS", which is to its credit. The framing of the rest of the paper pulls the other way.

The drug experiment has since been run in Long Covid, and the paper does not cite it. The STIMULATE-ICP trial randomised 193 people with Long Covid to famotidine 40 mg plus loratadine 10 mg, against 196 who received usual care only, open-label, for 12 weeks. At 12 weeks the antihistamine group's fatigue score fell 1.48 points further than usual care on a 10-to-50 scale (95% confidence interval −2.88 to −0.08, p = 0.038). At 24 weeks, 12 weeks after the drugs were stopped, the groups were not significantly different. Colchicine, which does not target mast cells, produced an effect of the same size (−1.49, p = 0.041). The trial's authors concluded that "Long-term long COVID symptom benefit is unlikely with these drugs alone." In an open-label trial, a 1.5-point difference that is matched by a drug with an unrelated mechanism and does not survive withdrawal is weak support for the mast cell account.

## Recommendations

For the authors, the experiment is worth doing properly:

- Run it again with a plasma-only well for every participant, both mediators measured in the same wells, technical replicates, blinded sample labels and a randomised plate layout, and report the coefficient of variation.
- Report the proportion of cells in the degranulating gate, and gate on viability and CD117 as the methods imply was done.
- If secreted tryptase stays below the assay's quantification limit, stop dividing by it. A readout that is unquantifiable in most samples cannot be a denominator.
- Test the mechanism rather than assuming it: an MRGPRX2 antagonist or knockdown, IgE receptor blockade, and depletion or fractionation of plasma to find what is active.
- Correlate the assay with clinical features in individuals, and state in advance which correlation would count as support.
- Bring the abstract and conclusions into line with the limitations paragraph, which is accurate.

For clinicians and patients, nothing here changes practice. Normal tryptase in these patients is expected, and this paper confirms it with data shown. The case for antihistamines and mast cell stabilisers rests where it did before: on patient-reported benefit, which is real for some people and some symptoms, and on one open-label trial whose small effect disappeared when the drugs were stopped.

For the field, the mastocytosis question is worth someone's time. Applying PEM criteria to a well-characterised mast cell disease cohort would test the hypothesis more directly than any plasma transfer assay, and it needs no new technology.

## Final assessment

What prevents a higher score is that the single positive result cannot carry the title. It is a composite of two measurements made in separate assay runs, with a denominator that sits below the manufacturer's marked threshold in about four of every five samples, from one unreplicated, unblinded experiment with no background subtraction. Neither component is significant on its own. Neither patient group differs significantly from healthy controls. The one other significant comparison in the figure — between the two control groups, on the denominator — is left out of the text, and it is exactly the comparison that should make a reader cautious about the first. The clinical half restates inclusion criteria as findings, and rests otherwise on a 15-person uncontrolled questionnaire whose medication denominator excludes the people who stopped because the drugs did not work. On that basis the conclusions recommend changing clinical diagnostics and predict relief of fatigue, orthostatic intolerance and gut symptoms.

What prevents a lower score is that nothing is hidden or dressed up in the data themselves. Every data point is plotted. The null results are shown rather than dropped. The limitations paragraph is specific and honest, and names most of the problems above, including the absence of blinding, which papers routinely omit. The cohort is better defined than many: PEM was required in both patient groups, ME/CFS was diagnosed on Institute of Medicine criteria, POTS status is reported, and the convalescent control group is the right comparison to have chosen. The methods are described in enough detail to repeat. The normal baseline tryptase finding is a small real contribution. This is a pilot experiment written up as a finding; the work underneath it is not worthless, and done properly it is worth doing.

Grade: 4 / 10.

## Executive summary

This Austrian study asked whether blood plasma from people with post-COVID syndrome or ME/CFS makes mast cells — immune cells that release histamine and other substances — behave differently. Plasma from 36 patients and 40 controls was added to a laboratory mast cell line, and three signs of cell activation were measured. The patients were also sent a questionnaire about food and drug intolerances and about whether antihistamines had helped them.

Almost everything came back negative. The patients' own blood tryptase, the standard clinical marker of mast cell disease, was normal and no different from controls. The surface markers of cell activation showed no differences. One measure did differ: a ratio made by dividing released enzyme by released tryptase, which was higher in post-COVID patients than in people who had caught the virus and recovered.

That one result is too fragile to support the paper's title. The two numbers in the ratio came from separate experiments, so differences between runs feed straight into it. The tryptase figure at the bottom of the ratio sat below the level the manufacturer marks as reliable in about four of every five samples. Neither of the two numbers was significant on its own. Neither patient group differed from the healthy control group. And the figure holds a second significant difference, between the two control groups, on that same tryptase measurement, which the text never mentions — so the group the patients were compared against is itself the odd one out. The authors state clearly that this was a pilot run with no repeat experiments, no blinding and no background controls. That description is right, and it does not match the abstract.

The clinical half adds little. Both patient groups had to have symptoms in several body systems to be enrolled, so finding that they have symptoms in several body systems is close to a restatement of the entry criteria. The questionnaire reached 15 of 36 patients, had no control group, and counted drug benefit only among people still taking the drugs — the ones who stopped because nothing happened had already been moved out of the denominator.

What keeps this from a lower grade is honesty. Every data point is shown, the negative results are reported rather than buried, the limitations section is unusually frank, and the patient groups are better defined than in most studies of these illnesses: post-exertional malaise was required, and there is a control group of people who caught the same virus and recovered. The experiment is worth repeating with background controls, repeat runs and blinded samples. As published, it does not show that mast cells behave differently in these conditions.

Grade: 4 / 10.
