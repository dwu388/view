# DOE Midterm: Conceptual Study Sheet

**Exam emphasis:** The professor describes the exam as mostly conceptual. Prioritize recognizing and adapting a design from a scenario. The main calculation task is completing an ANOVA table, particularly factorial degrees of freedom, SS, MS, and F.

## 1. Six questions for every scenario

1. **Response:** What is measured? Is it continuous, binary, or a count?
2. **Treatments:** What did investigators deliberately assign? A factor has levels; a treatment combination includes one level of each factor. Measured baseline variables are covariates, not treatments.
3. **Experimental unit (EU):** What is the smallest unit that can *independently* receive treatment? The observational unit is where a response is measured and may differ from the EU.
4. **Assignment:** Unrestricted, within blocks, to whole clusters, or to combinations of factors? Are factors crossed (all combinations) or nested (each lower-level group belongs to just one upper-level group)?
5. **Scope:** Are levels specific interventions (fixed) or sampled representatives of a broader population (random)?
6. **Errors:** Are responses independent, with comparable variances? Are repeated measurements or subsamples correlated?

Randomization protects against assignment bias. Independent replication estimates experimental error. Blocking reduces variation from a known nuisance source. Subsamples and repeat readings from one EU are not new treatment replications.

| Situation | Treatment EU | Reason |
|---|---|---|
| Patients individually assigned drug; LDL measured twice | Patient | Two readings on one patient are related. |
| One therapy assigned per clinic, many patients measured | Clinic | Therapy is randomized at clinic level. |
| Fertilizer assigned to plots, several plants sampled | Plot | Plants are subsamples of the treated plot. |
| A, B, C, D assigned independently to plots within each field block | Plot | Block groups similar plots; plot receives treatment. |

## 2. Recognize the design and test

| Structure | Design/model | Test and warning |
|---|---|---|
| One factor freely assigned to independent EUs | CRD; one-way ANOVA | Test all treatment means equal with F = MS_treatment / MSE. Two equal-variance groups give F = t² for pooled two-sample t. |
| Two independent groups with unequal variance | Welch two-sample t; Welch ANOVA for several groups | Avoid forcing one pooled error variance. |
| Matched pairs or one before/after difference per EU | Paired t on within-pair differences | Number of independent pairs determines n. More complex longitudinal designs need correlated-data methods. |
| Every treatment appears once in every block, randomized within block | RCBD; response = block + treatment + error | Treatment F = MS_treatment / MSE. One observation per treatment × block cannot separately identify interaction. |
| Every A and B level occurs together, independent replication within cells | Crossed factorial; response = A + B + A×B + error | Test A×B interaction first. If important, interpret simple effects and cell means, not only marginal means. |
| Each B level belongs to only one A level | B nested in A; response = A + B(A) + error | With random B(A), balanced test for A uses MS_A / MS_B(A). |
| A fixed, B random, crossed and balanced | Mixed factorial | A and B main effects use MS_AB as denominator; interaction uses MSE. Default GLM Type III rows may have the wrong denominator. |
| Random effects, uneven cell sizes, or correlated continuous outcomes | PROC MIXED | Model random effects/covariance; simple balanced F ratios may cease to be exact. |
| Binary outcome with random effects | PROC GLIMMIX, binomial-logit | Coefficient is a log-odds contrast; exponentiate for odds ratio. |

**Denominator rule:** Under the null, choose an error mean square with the same random variation as the numerator but without the effect being tested. For ordinary all-fixed ANOVA this is usually MSE. Nested and mixed designs can require higher-level mean squares.

**Scope:** Latin square, split plot, crossover, and repeated measures are named on the PDF's opening agenda, but are not developed in detail. Their assignment or correlation structure cannot simply be ignored.

## 3. Modify the design when requirements change

| Change to scenario | Design adjustment | Consequence |
|---|---|---|
| Strong differences among sites/batches | Form homogeneous complete blocks; randomize treatments separately in each | Add block to the model; blocking may reduce residual MSE. |
| A second assigned factor matters | Cross the factors and include all treatment combinations, with independent replication in cells | Add A, B, A×B; examine interaction first. |
| Intervention must be delivered to whole clinics | Randomize multiple clinics to each arm | Clinic becomes EU; account for patients clustered within clinics. More patients in the same clinic do not replace more clinics. |
| Several samples taken from one treated unit | Preserve unit identifier; average or model within-unit correlation | Samples are not independent treatment replications. |
| Clinics each belong to exactly one hospital | Specify clinic nested within hospital | If clinics are random, hospital test may use MS_clinic(hospital). |
| Missing/unequal cells in a mixed design | Use an appropriate mixed model for actual imbalance | Balanced expected-mean-square F shortcuts may fail. |
| Need to estimate treatment × block interaction | Add independent replication within each treatment × block cell | Without it, standard RCBD interaction is confounded with error. |
| Response becomes binary | Define the binary endpoint and use a logit model | Report odds ratios/probabilities; dichotomizing a continuous response loses information. |

**Useful exam sentence:** “Originally, treatment was assigned to __, so the EU was __. The new requirement changes __. I would __; the new model contains __, and the treatment test uses __ as its error.”

## 4. Complete an ANOVA table

For each source, MS = SS / df. Thus SS = MS × df, and F = MS_effect / MS_appropriate_error. For the ordinary balanced ANOVA decomposition, total SS and df equal the sum of component SS and df. Check the design before using residual MSE as an F denominator.

| Design | Sources and df | Error df | Total df |
|---|---|---:|---:|
| CRD, t treatments, N independent EUs | Treatment t−1 | N−t | N−1 |
| RCBD, t treatments, b blocks, one EU per cell | Treatment t−1; block b−1 | (t−1)(b−1) | tb−1 |
| Replicated a×b factorial, n independent EUs per cell | A a−1; B b−1; A×B (a−1)(b−1) | ab(n−1) | abn−1 |
| Nested, a A levels, b B levels within each A, n observations per B | A a−1; B(A) a(b−1) | ab(n−1) | abn−1 |

**Example:** A 3×2 factorial with four independent EUs per cell has N = 24. Degrees of freedom: A 2, B 1, A×B 2, error 18, total 23. If SS_AB = 30 and MSE = 5, MS_AB = 30/2 = 15; if both factors are fixed, F_AB = 15/5 = 3. If one factor is random, check the appropriate denominator rather than automatically using 5.

A significant omnibus F means at least one relevant mean differs; it does not identify a pair. A nonsignificant F means insufficient evidence, not proof that means are equal.

## 5. Multiple comparisons and multiple tests

Define the *family of claims* before selecting an adjustment. All pairs among g treatments produce g(g−1)/2 comparisons. Unadjusted testing of every pair at .05 does not limit the probability of at least one false positive across the family to .05.

| Question | Choose | Goal |
|---|---|---|
| One prespecified contrast | Ordinary contrast t/F test | One planned inference; contrast coefficients sum to zero. |
| Several prespecified contrasts | Holm or Bonferroni | Strong familywise error rate (FWER). Bonferroni tests each at alpha/K; Holm steps through sorted p-values. |
| All pairs of means | Tukey HSD; Tukey-Kramer if unequal n | FWER over all pairs and simultaneous intervals under assumptions. |
| Each active group versus control | Dunnett | FWER for control comparisons only. |
| Contrast selected after seeing data | Scheffé | FWER over all possible contrasts; often conservative. |
| Many exploratory outcomes/biomarkers | Benjamini-Hochberg | False discovery rate (FDR): expected false fraction among discoveries, under its assumptions, not the probability of any false positive. |
| Identify treatments near best | MCB | Selection of a best-compatible subset. |

Unadjusted LSD is pooled pairwise t testing and does not give strong FWER protection. Protected LSD requires an initial significant overall F, but still generally lacks strong FWER control. Tukey, Holm, and Dunnett do not normally require an omnibus F pretest. A significant omnibus F with no adjusted significant pairs is possible.

**SAS grouping letters:** Shared letter means “not found significantly different by this method”; no shared letter means significantly different. If A has a, B has ab, and C has b, A and C differ, while A/B and B/C do not. Non-significance does not prove equivalence.

## 6. How to read SAS results

Read output in this order. First, use printed rows and summary tables to verify the sample size, groups, missing observations, and whether the observations represent independent experimental units. Next, identify the model effect that answers the question. For a factorial model, read the interaction before interpreting averaged main effects. Then read the relevant F statistic, its numerator and denominator degrees of freedom, and p-value. Finally, use the comparison table for estimates, direction, adjusted p-values, and confidence intervals.

| Output | What to interpret |
|---|---|
| Descriptive means and boxplots | Direction and size of observed differences, spread, and unusual values. A plot alone is not a significance test. |
| ANOVA Source, DF, SS, MS, F, Pr > F | The named effect's joint null hypothesis, with F = effect MS / appropriate error MS. Use the denominator associated with the actual design. |
| Type III Tests of Fixed Effects | The contribution of each fixed effect adjusted for the other model terms. In factorial designs, check the interaction row first. |
| Tests of Fixed Effects in a mixed model | Fixed-effect F, numerator df, model-based denominator df, and p-value after accounting for random variation. |
| Covariance Parameter Estimates | Estimated variation between clusters, between treatment effects across clusters, and among observations. These are variance estimates, not treatment mean comparisons. |
| LS-means and differences | Adjusted group or cell means and signed comparisons. Check which group was subtracted from which. |
| Adjustment label and confidence limits | The familywise or discovery-rate procedure behind a p-value or interval. A mean-difference interval excluding 0 supports that comparison; an odds-ratio interval excluding 1 supports an odds comparison. |
| Diagnostic plots and variance tests | Whether the assumed error distribution, constant spread, and independence appear reasonable. A nonsignificant diagnostic test does not prove an assumption. |

**A significant overall treatment test means at least one mean differs.** It does not tell you which groups differ. **A nonsignificant test means insufficient evidence**, not proof that the means are equal.

## 7. Output interpretation for the ten SAS examples

The numerical values below are calculated from the supplied datalines where possible. SAS may display different rounding. The multicenter trial uses simulated data; its realized estimates must be read from its SAS output.

### A. EX1: heights at times 35, 40, and 45

| Output | Expected result | Interpretation |
|---|---|---|
| Printed data | 12 rows, four heights at each of three times | The one-way analysis treats these as 12 independent observations. That is appropriate only if they come from independent units, rather than the same four units repeatedly measured. |
| Boxplots | Centers at time 40 and 45 exceed 35; time 40 has the largest observed spread | This describes the data, without identifying a significant pair. |
| Group means | 35: **5.4375**; 40: **8.2500**; 45: **8.3125** | Mean height appears lower at 35. |
| Time ANOVA | Time df 2, error df 9; SS_time 21.5729, SSE 21.0938; MS_time 10.7865, MSE 2.3438; **F(2,9) ≈ 4.60, p ≈ .042** | At .05, reject equal mean heights. At least one time mean differs; the table does not establish which pair differs. |
| Solution for parameters | Coded intercept and time-level coefficients with individual t tests | Their signs depend on the reference/parameter coding. Interpret the overall time F test for the joint question. |
| Levene equality-of-variance test | Approximate mean-centered p ≈ .09 | No strong evidence against equal variances at .05. Sample variances of about 0.93, 4.25, and 1.85 still merit visual inspection. |
| Residual diagnostics | Residual-versus-fitted and distribution displays if produced | Look for unequal vertical spread, outliers, and marked Q-Q departures. These assess the model's errors, not whether the raw group means are equal. |

### B. RCBD clinical: four treatments within five clinics

Each of the 20 printed observations belongs to one clinic and one treatment. In the intended randomized complete block interpretation, clinic is the block and an independently treated patient within clinic is the experimental unit.

| Output | Expected result | Interpretation |
|---|---|---|
| Treatment means / LS-means | **A 7.24, B 6.94, C 6.74, D 6.42** | In this balanced design, adjusted and raw treatment means coincide. D has the lowest observed HbA1c. |
| Clinic means | **6.80, 7.40, 6.40, 6.50, 7.075** | Clinics differ substantially in baseline level; accounting for clinic removes much of this source from residual variation. |
| ANOVA structure | Clinic df 4, treatment df 3, error df 12, total df 19; SS_clinic ≈ 2.718, SS_treatment ≈ 1.7815, SSE ≈ .006, MSE = .0005 | The model separates clinic and treatment variation. |
| Clinic test | **F(4,12) ≈ 1359**, very small p | Strong clinic-to-clinic differences in this illustrative dataset. This is not the treatment conclusion. |
| Treatment test | **F(3,12) ≈ 1187.67**, very small p | Reject equality of the four treatment means after accounting for clinic. |
| Tukey-adjusted pairwise differences | A−B .30; A−C .50; A−D .82; B−C .20; B−D .52; C−D .32. All six are significant at .05 here. | Positive first-minus-second differences indicate higher HbA1c for the first named treatment. Confirm the subtraction direction and adjusted intervals in the displayed table. |

The unusually small residual MSE makes even the .20 difference highly significant. With one observation per clinic × treatment combination, an interaction cannot be separated from residual error in this standard RCBD analysis.

### C. Two-way diabetes example: Drug × Exercise

| Cell mean HbA1c | Standard | Enhanced |
|---|---:|---:|
| Placebo | 7.55 | 7.35 |
| NewDrug | 6.95 | 6.15 |

The printed data show eight observations, two per cell. The class summaries include overall, marginal, and cell means; use the two-factor rows for the table above. The aggregated interaction plot should show nonparallel treatment lines.

| Output | Expected result | Interpretation |
|---|---|---|
| ANOVA df and error | Drug 1, Exercise 1, interaction 1, error 4; MSE = .005 | Independent replication in each cell permits a separate interaction test. |
| Drug Type III test | SS 1.62; **F(1,4)=324, p<.001** | Drug groups differ on average across exercise programs, but the average conceals a changing drug effect. |
| Exercise Type III test | SS .50; **F(1,4)=100, p<.001** | Exercise groups differ on average across drugs, with the same interaction qualification. |
| Drug × Exercise | SS .18; **F(1,4)=36, p≈.0039** | Start here: the drug effect depends on exercise. |
| Simple Drug effects / slices | NewDrug−Placebo = **−.60** with Standard, and **−1.20** with Enhanced | The NewDrug reduction is .60 larger under Enhanced exercise. Interpret the signed differences, intervals, and the labeled adjusted p-values for the selected comparison family. |

A marginal drug effect is an average over both exercise levels. When describing these results, state the two within-exercise drug differences rather than relying solely on that average.

### D. Replicated 3 × 2 factorial: A × B

| Mean response | B1 | B2 | B2−B1 |
|---|---:|---:|---:|
| A1 | 0 | −4 | −4 |
| A2 | −1 | −2 | −1 |
| A3 | −4 | 0 | +4 |

The printed data have 24 observations, four per cell. The B effect reverses direction across A. The overall averages hide the strong interaction.

| Source | df | SS | MS | F against MSE ≈ .667 | Interpretation |
|---|---:|---:|---:|---:|---|
| A | 2 | 1.333 | .667 | **1.00, p≈.387** | No evidence for an averaged A main effect at .05. |
| B | 1 | .667 | .667 | **1.00, p≈.331** | No evidence for an averaged B main effect at .05. |
| A×B | 2 | 65.333 | 32.667 | **49.00, p<.001** | Strong evidence that B's effect depends on A. |
| Error | 18 | 12 | .667 | — | Within-cell variation. |

The cell LS-means and confidence limits show the six estimated combinations. In the slice results, **slice by A** tests B within each A level; **slice by B** tests A within each B level. Read the particular adjusted pairwise result and its signed interval; do not claim all marginal means differ when the output primarily supports interaction. The negative outcome values need a stated response definition before calling them lower clinical HbA1c or larger improvement.

### E. HEART: ordered smoking and blood-pressure boxplots

These outputs are **descriptive plots only**. The smoking plot compares cholesterol medians, spread, and outliers across ordered smoking categories. The BP-status plot does the same across Optimal, Normal, High Normal, and High. A wider box indicates greater observed middle-half variability; an isolated point deserves investigation. The plots provide neither a p-value nor causal evidence, because smoking and BP status were observed rather than randomly assigned. The two plots can be interpreted separately.

### F. Four-group LDL trial: one-way ANOVA and multiple comparisons

| Group | N | Mean LDL | Sample variance |
|---|---:|---:|---:|
| Placebo | 8 | 160 | 25.714 |
| Low | 8 | 145 | 25.714 |
| High | 8 | 138 | 25.714 |
| Combo | 8 | 130 | 25.714 |

The printed rows show observations; summary statistics and boxplots show a descending pattern from Placebo to Combo. The treatment ANOVA has df 3 and 28, SS_treatment = 3894, SSE = 720, MS_treatment = 1298, MSE ≈ 25.714; **F(3,28) ≈ 50.48, p<.001**. At least one population mean differs.

| Follow-up output | What question it answers | What to read |
|---|---|---|
| Tukey all-pairs table | Which of all six pairs differ? | Signed difference, adjusted p-value, interval, and any letter grouping. |
| Bonferroni and Scheffé tables | Which comparisons survive those broader or different protections? | Method label and adjusted inference. The observed mean differences remain the same. |
| LSD, SNK, REGWQ tables | How less stringent or range-based methods classify groups | Their grouping letters and specific error protection. A significant LSD pair alone should not be reported as strong familywise evidence for all pairs. |
| Dunnett versus Placebo | Which active treatments differ from control? | Low−Placebo **−15**, High−Placebo **−22**, Combo−Placebo **−30**, subject to SAS's printed subtraction direction. |
| Contrast F tests | Does a particular weighted combination of means equal zero? | Contrast label, one numerator df, F, and p. Coefficient scaling changes the estimate/SS but not the one-df F conclusion. |
| Estimate t tests | What is the signed size of a specified mean comparison? | Estimate in mg/dL, SE, t, p, and interval if displayed. |
| Adjusted p-value output | Which contrast conclusions remain after Bonferroni, Holm, or FDR? | Match each comparison label to the column for the chosen adjustment; decide the family before reading significance. |

For the treatment order Combo, High, Low, Placebo, Combo minus the average of the other three is **−17.67 mg/dL**; the active-treatment average minus Placebo is **−22.33 mg/dL**. The three orthogonal contrast SS, about 2992.67, 645.33, and 256, sum to the treatment SS of 3894. This partitions treatment variation into three specific questions; it does not mean all three adjusted claims have identical error protection.

### G. LDL1 variant: diagnostics, Welch, and unequal-variance model

The alternate LDL1 data change the Combo outcomes while retaining the other groups. Combo mean becomes **133.75**, with variance **138.214**; each other group's variance remains **25.714**. The ordinary pooled analysis has MSE ≈ 53.839 and **F(3,28) ≈ 19.71, p<.001**, but its common-variance assumption is doubtful.

| Output | What it says |
|---|---|
| Group boxplots | Combo has much greater observed spread than the other groups. |
| Brown-Forsythe, Levene, Bartlett | Approximate p-values .013, .012, .038, respectively, for equality of variances. These support unequal group variances; Bartlett is more sensitive to nonnormality. |
| Residual versus fitted | Four fitted-mean bands; compare their vertical spread. A wider Combo band supports heteroscedasticity. |
| Studentized residuals / Cook's D | Identify unusually distant or influential observations for investigation, not automatic deletion. |
| Residual Q-Q / Shapiro-Wilk | Check approximate residual normality. This is a different null from equal treatment means or equal variances. |
| Log-scale residuals and variance result | See whether transformation stabilizes variance. Here the Combo log variance still appears much larger, so do not assume the problem disappeared. |
| Welch ANOVA | Overall test of equal treatment means that does not pool one common variance; approximately **F≈27.33, p<.001** with Welch denominator df. |
| Heterogeneous-variance mixed model | Separate treatment residual variances, a treatment fixed-effect test, and pairwise estimates with model-based SE and Satterthwaite df. Interpret signed differences on original LDL scale. |

The original LDL dataset and LDL1 are **different data examples**. Compare each result with the data and variance assumptions that produced it.

### H. MULTTEST: adjusted p-values

For a valid table of raw p-values, Bonferroni, Holm, and FDR columns answer different questions. **Bonferroni/Holm** address the chance of at least one false rejection in the specified family; **BH-FDR** addresses the expected false fraction among rejections under its conditions. Match adjusted values back to the test labels before concluding. Sorting input rows should change display order, not a label-matched adjustment.

The supplied toy example as written does not yield ten clean p-value/ID pairs: it declares only one input variable while showing two numbers on each line, including values greater than 1. If an output shows invalid or unexpected Raw_P rows, **do not interpret its adjusted p-values**. Verify the printed input values and number of hypotheses first.

### I. EX2: five soils with unequal group sizes

The wide and transposed printouts should establish which values are missing. The long-form descriptive output has **20 nonmissing yields**, with group sizes **3, 5, 4, 5, 3** and means **35.60, 23.42, 15.375, 33.74, 29.867** for soil1 through soil5.

| Output | Expected result and interpretation |
|---|---|
| Soil boxplots | Compare observed centers, spreads, and potential outliers; soil3 has the lowest mean. |
| One-way soil ANOVA | Soil df 4, error df 15; SS_soil ≈ 1077.631, SSE ≈ 361.574, MSE ≈ 24.105; **F(4,15) ≈ 11.18, p≈.00021**. Reject equality of all soil means if observations are independent and error assumptions fit. |
| Tukey adjusted comparisons | Read the particular soil-pair difference and adjusted p-value or interval; unequal n requires the Tukey-Kramer form. The overall F alone identifies no pair. |
| Labeled “3-1” estimate | Coefficients in soil1, soil2, soil3, soil4, soil5 order actually estimate **soil3−soil5 ≈ −14.49**, despite the label. Interpret the coefficients and class-level order, not the label alone. |

A row ID in the printed wide data does not itself establish a randomized block design. The experimental unit and assignment determine whether a one-way analysis or a block model is appropriate.

### J. Multicenter LDL: continuous and binary mixed models

This simulation contains **12 hospitals × 2 treatments × 20 patients = 480 observations** before the unbalanced subset. Standard and NewDrug are the two specific treatment levels; hospitals and treatment-by-hospital variation enter the mixed model. The generated sample means and p-values depend on the realized simulation; use the actual displayed SAS numbers rather than the population means of 112 and 100 mg/dL as if they were estimates.

| Output | What to interpret |
|---|---|
| Printed rows and treatment summaries | Verify 480 records, 240 per treatment if complete, and the observed mean/SD of continuous LDL. The hospital × treatment summaries should have 20 patients per cell. |
| LDL boxplots and hospital interaction plot | Compare patient-level spreads and hospital-specific mean treatment gaps. Uneven gaps suggest that treatment response varies across hospitals. |
| Continuous MIXED “Tests of Fixed Effects” | Treatment F, numerator/denominator df, p. H0: equal adjusted mean LDL between Standard and NewDrug across the modeled hospital population. |
| Continuous “Solution” and LS-mean difference | The reference coding, adjusted difference in **mg/dL**, SE, interval, and p. A difference CI excluding zero supports a treatment effect; check the subtraction direction. |
| Covariance Parameter Estimates | Separate hospital, treatment×hospital, and patient-level residual variance. A small random variance is not itself a formal p-value or an automatic reason to discard a design term. |
| Continuous model residual plots/Q-Q | Whether the normal-error and approximately constant within-model spread assumptions appear reasonable. Compare patient- and hospital-level patterns. |
| Gaussian GLIMMIX fit | An alternative fit of the continuous normal/identity model. Compare its fixed estimate and variance assumptions with MIXED; do not focus only on a p-value threshold. |
| Binary treatment × target frequencies | Counts and observed target-attainment percentages. The ordinary chi-square table ignores hospital clustering, so its p-value is not the main multicenter treatment inference. |
| Hospital-specific target frequencies | Detect sparse or empty hospital × treatment × event cells that may affect a binary mixed-model fit. |
| Binary target mean by treatment | Since the outcome is 0/1, this mean is the observed **proportion below LDL 100 mg/dL**. |
| Logistic GLIMMIX fixed treatment test | A test of treatment's effect on **log odds** of target attainment, conditional on the modeled hospital structure. |
| Odds ratio and LS-means on inverse-link scale | OR compares treatment odds, with null value 1; model-based inverse-linked LS-means give probabilities with intervals. Verify numerator/reference coding and distinguish probabilities from mean LDL. |
| Full versus random-intercept-only logistic fits | The full model permits treatment effects to vary by hospital; the simpler model permits hospital baseline odds to vary but assumes a common treatment log-odds effect. Compare fit/convergence and treatment inference with that distinction. |
| Unbalanced hospital × treatment frequencies and N comparison | Actual numbers retained in each cell and total N < 480. Mixed-model inference accommodates unequal counts; the simple balanced F shortcuts do not automatically apply. |
| Unbalanced continuous and binary mixed fits | Read fixed treatment effect, appropriate denominator df or OR, intervals, variance estimates, and convergence. The binary unbalanced fit uses only a hospital random intercept, while the continuous fit retains treatment×hospital variation. |

The continuous analysis asks **how many mg/dL** treatment changes LDL on average; the binary analysis asks **how treatment changes the odds of being below 100 mg/dL**. Their p-values can differ because the scientific outcomes differ, and dichotomizing LDL discards information.

### Coverage of the ten scripts

| Attached script | Guide section |
|---|---|
| ex1_24.sas | A |
| rcbd_26.sas | B |
| twoway_26.sas | C–D |
| change_order.sas | E |
| LDL_example_multiple comparisions.sas | F |
| LDL_example_multiple comparisions_2.sas | F–G |
| diagnostic_anova.sas | G |
| mult_fdr.sas | H |
| ex2_24.sas | I |
| factorial_mixed_ldl_example.sas | J |

## 8. Exam checklist

For each output, state **(1)** the design and independently assigned unit; **(2)** the response and null hypothesis; **(3)** the correct F denominator or mixed-model test; **(4)** the estimate, df, p-value, and response-specific conclusion; **(5)** interaction/simple effects where applicable; **(6)** the exact comparison family and adjustment; and **(7)** whether diagnostic results support the analysis.
