<!-- Page 1 of 27 -->

# Design of Experiments

# Combined Lecture Summaries

October-November 2026

Seven lecture summaries combined in chronological order with original wording and structure preserved.

*DOE Lecture Summaries — Page 1*

---

<!-- Page 2 of 27 -->

# Contents

DOE 10-26: Choosing the Right Random Effects ................................................................ 3

DOE 11-2: Latin Square (wrap-up) and Nested Designs ................................................................ 6

DOE 11-4: Choosing the Experimental Unit ................................................................ 10

DOE 11-9: Power and Sample-Size Calculation ................................................................ 13

DOE 11-16: Midterm Problems Solved and 2x2 Crossover Design ................................................................ 17

DOE 11-18: Analyzing a Crossover Trial ................................................................ 21

DOE 11-23: Split-Plot Design ................................................................ 24

*DOE Lecture Summaries — Page 2*

---

<!-- Page 3 of 27 -->

# DOE 10-26: Choosing the Right Random Effects (Mixed Logistic Model)

Theme: Fit several candidate models to the same data and decide which is correct. A smaller standard error does not make a model correct.

## Key concepts

- Random intercept (u₀ⱼ): each hospital has its own baseline.

- Random slope (u₁ⱼ): each hospital has its own treatment effect, which is a hospital × treatment interaction.

- Covariance structure:

- Variance components (VC): random effects are independent.

- Unstructured (UN): also estimates their covariance. A k×k UN matrix has k(k+1)/2 parameters.

- Model choice:

- Compare models with AIC or BIC (smaller is better), not raw −2 log-likelihood. UN always has the best −2LL, so use it only as a reference.

- When AIC values are similar, choose the simpler model.

## Worked example: blood-pressure control across 30 hospitals

Problem:

- 30 hospitals, each with 60 patients (30 standard, 30 new drug), N = 1,800. The outcome is binary: BP controlled = 1.

- True model: logit(p) = −1 + 1·T + u₀ⱼ + u₁ⱼT, with Var(u₀) = 0.5, Var(u₁) = 0.8 and Cov = 0.

- Questions: which random-effects model fits, and what is the treatment effect?

### Solution

Step 1: Expected probabilities and odds ratio for a typical hospital (u = 0). The inverse logit is p = 1/(1 + e^(−η)).

|  | Linear predictor η | p | Odds |
| --- | --- | --- | --- |
| Standard (T = 0) | −1 | 1/(1 + e¹) = 0.269 | 0.269/0.731 = 0.368 |
| New drug (T = 1) | 0 | 0.5 | 0.5/0.5 = 1.0 |

The odds ratio is 1.0 / 0.368 = e¹ ≈ 2.72.

Step 2: Look at the data before modelling.

- Overall, about 30% were controlled on standard and 53% on the new drug.

- By hospital:

- Hospitals 11 and 23 had very low standard-arm control.

- In hospitals 26 and 29 the standard arm beat the new drug.

- The treatment effect is not the same in every hospital, so a random slope is plausible.

Step 3: Fit three candidate models.

- M1: random intercept only.

*DOE Lecture Summaries — Page 3*

---

<!-- Page 4 of 27 -->

- M2: random intercept + random slope, independent.

- M3: random intercept + random slope + their covariance.

|  | M1 | M2 | M3 |
| --- | --- | --- | --- |
| log OR (SE) | 1.06 (0.10) | 1.06 (0.15) | 1.06 (≈ 0.15) |
| Odds ratio | ≈ 2.9 | 2.9 | 2.89 |
| 95% CI\* | 2.37 – 3.51 | 2.15 – 3.87 | ≈ M2 |
| df for the treatment test | ≈ 1,765 | 29 | 29 |
| Random-effect<br>parameters | 1 | 2 | 3 |
| AIC | highest | ≈ 2241 (lowest) | ≈ 2244 |

\\\*CI = exp(1.06 ± 1.96 × SE). For example, M1 gives exp(0.864, 1.256) = (2.37, 3.51), which matches the reported 2.36 – 3.5.

Step 4: Interpret the comparison.

- The point estimates are almost identical, so the difference lies in the uncertainty.

- M1 assumes every hospital has the same treatment effect. That treats the 1,800 patients as nearly independent (df ≈ 1,765) and shrinks the SE by about a third.

- M2 and M3 base the test on the 30 hospitals (df = 29), which gives honest, wider intervals.

- M3 adds a covariance (estimate ≈ 0.07, truth 0). Its −2LL barely improves, so AIC and BIC penalise the extra parameter.

Answer:

- M2 is the best model. It has the lowest AIC and BIC, it is the simplest adequate model, and it agrees with the hospital plot.

- Interpretation: the new drug has about 2.9 times the odds of achieving BP control compared with standard (95% CI about 2.2 – 3.9).

Reference-level check:

- If the software uses the last level (new drug) as the reference, it reports OR = 0.34, the standard vs. new comparison.

- That is just the reciprocal: 1/2.9 ≈ 0.345. Equivalently, standard has about 65% lower odds.

- Always confirm which group is the denominator.

Variance estimates: both variances came out below the true 0.5 and 0.8. With only 30 hospitals they are imprecise. Rerunning with 100 hospitals should move them closer to the truth.

Is the random slope needed? Compare M1 and M2 with a likelihood-ratio test: LR = −2LL(M1) − (−2LL(M2)). Because H₀ puts the variance on its boundary (Var(u₁) = 0), use a 50:50 mixture of χ²₀ and χ²₁, which halves the usual p-value.

## Related slide material (power deck)

No slide deck covers this lecture directly. The power slides reinforce the simulation ideas used here.

- Simulation-based power is the recommended route when random slopes, clustering or covariance dominate, because closed-form tools don't apply.

1. Choose plausible effects and variance components. Here: β₁ = 1, Var(u₀) = 0.5, Var(u₁) = 0.8.

*DOE Lecture Summaries — Page 4*

---

<!-- Page 5 of 27 -->

2. Simulate many datasets under the planned randomization (30 hospitals × 60 patients).

3. Fit the pre-specified model. Here that is M2, not a model chosen after seeing the data.

4. Power = proportion of valid replicates (those that converged) with p < α.

5. Repeat across numbers of hospitals and variance scenarios, and report the Monte Carlo error.

- Applied to this example:

- The treatment test has only 29 df (30 hospitals − 1), so power is driven by the number of hospitals and Var(u₁), not by the 1,800 patients.

- Adding patients per hospital helps far less than adding hospitals. This is the same logic as the design effect, DE = 1 + (m − 1)·ICC.

- Observed p-value ≠ power. A single simulated draw, like the one shown in class, can land far from the long-run behaviour. That is why the instructor recommended about 500 replicates.

## Takeaways

- Use plots to decide which random components are plausible.

- A misspecified model can give a narrower CI that looks better but is wrong.

- Simulations need realistic variances. One simulated draw is not the average behaviour; repeat about 500 times.

*DOE Lecture Summaries — Page 5*

---

<!-- Page 6 of 27 -->

# DOE 11-2: Latin Square (wrap-up) and Nested Designs

Sources: lecture transcript and the Latin-square slide deck (s677note9latinsquare.pdf).

## Key concepts

- Latin square: one treatment factor plus two crossed nuisance (blocking) factors, rows and columns.

- Each treatment appears exactly once in every row and every column.

- A t × t square uses t² experimental units.

- Use it when the row and column effects are real and roughly additive.

- What a Latin square gives up: with one observation per cell, the treatment × row and treatment × column interactions cannot be estimated. If the treatment effect varies strongly by hospital or period, the additive model is wrong. (slides)

- Experimental unit: one hospital-period implementation. The response is the cell summary, for example the mean SBP reduction of patients treated in that hospital-week. (slides)

- Assumptions: independent errors with mean 0 and constant variance σ², approximately normal. Effects are additive. Each treatment appears once per row and column.

- Nested vs. crossed:

- Crossed: every level of A appears with every level of B.

- Nested, B(A): each level of B occurs within only one level of A. "Clinic 1" in Hospital 1 is not "Clinic 1" in Hospital 2.

- F denominator rule: divide by the term whose expected mean square (EMS) equals the numerator's EMS under H₀.

## How to randomize a Latin square (slides)

1. Start from a valid standard square, for example the cyclic ABCD / BCDA / CDAB / DABC.

2. Randomly permute the rows, then the columns, then the treatment labels.

3. Check the result: each treatment appears 4 times overall and once per row and column.

- Do not draw A–D independently for each cell; that breaks the balance.

- This procedure samples a restricted set of squares, not every possible 4 × 4 square uniformly.

- Pre-specify the procedure and keep the random seed.

## Example 1: 4 × 4 Latin square, mean SBP reduction (mmHg)

Problem: four clinical protocols (A–D), four hospitals (rows) and four weeks (columns). Is there a treatment effect, and did blocking help?

|  | Week 1 | Week 2 | Week 3 | Week 4 | Hospital total |
| --- | --- | --- | --- | --- | --- |
| Hospital 1 | A 8 | B 12 | C 17 | D 18 | 55 |
| Hospital 2 | B 13 | C 17 | D 25 | A 7 | 62 |
| Hospital 3 | C 15 | D 16 | A 8 | B 9 | 48 |
| Hospital 4 | D 21 | A 9 | B 14 | C 15 | 59 |
| Week total | 57 | 54 | 64 | 49 | G = 224 |

*DOE Lecture Summaries — Page 6*

---

<!-- Page 7 of 27 -->

Treatment totals: A = 32, B = 48, C = 64, D = 80. Means: 8, 12, 16, 20.

### Solution

Step 1: Model. Yᵢⱼₖ = μ + τₖ (treatment) + ρᵢ (hospital) + γⱼ (week) + εᵢⱼₖ.

Step 2: Sums of squares (t = 4, correction term G²/t² = 224²/16 = 3136).

- SS\_Total = Σy² − 3136 = 3522 − 3136 = 386

- SS\_Trt = (32² + 48² + 64² + 80²)/4 − 3136 = 3456 − 3136 = 320

- SS\_Hosp = (55² + 62² + 48² + 59²)/4 − 3136 = 3163.5 − 3136 = 27.5

- SS\_Week = (57² + 54² + 64² + 49²)/4 − 3136 = 3165.5 − 3136 = 29.5

- SS\_Error = 386 − 320 − 27.5 − 29.5 = 9.0

Step 3: ANOVA table (all three effects tested against MSE).

| Source | df | SS | MS | F |
| --- | --- | --- | --- | --- |
| Treatment | 3 | 320 | 106.67 | 71.11 |
| Hospital | 3 | 27.5 | 9.17 | 6.11 |
| Week | 3 | 29.5 | 9.83 | 6.56 |
| Error | (t−1)(t−2) = 6 | 9.0 | 1.50 |  |
| Total | 15 | 386 |  |  |

The critical value is F₀.₀₅(3, 6) = 4.76, so treatment, hospital and week are all significant.

Step 4: Pairwise comparisons (Tukey).

- HSD = q₀.₀₅(4, 6) × √(MSE/t) = 4.90 × √(1.5/4) ≈ 3.0.

- Adjacent means differ by 4, which is more than 3.0, so every pair differs: D > C > B > A.

Step 5: Did blocking help? Compute the relative efficiency.

- If the blocks are ignored (a CRD analysis), their SS goes into error: SS\_E(CRD) = 27.5 + 29.5 + 9 = 66 on 12 df, so MSE(CRD) = 5.50.

- RE = 5.50 / 1.50 = 3.67. Ignoring hospital and week would make the residual variance about 3.7 times larger.

- The treatment SS stays at 320 because the balanced square is orthogonal.

- Blocking costs error df (6 instead of 12), so RE is descriptive; exact power also depends on the df.

Step 6: Random blocks, and where the lecture's variance estimates come from.

- With hospital and week random, the EMS are: Hospital σ² + tσ²H, Week σ² + tσ²P, Error σ².

- σ̂²\_H = (9.17 − 1.5)/4 ≈ 1.9

- σ̂²\_P = (9.83 − 1.5)/4 ≈ 2.08

- σ̂² = 1.5

These match the estimates shown in class (1.9, 2.09, 1.5). The treatment test is still MS\_Trt/MSE.

Answer:

- The protocols differ strongly (F = 71.1). The ranking is D (20) > C (16) > B (12) > A (8), and every pair differs.

- Blocking on hospital and week cut the error variance by a factor of about 3.7.

*DOE Lecture Summaries — Page 7*

---

<!-- Page 8 of 27 -->

Fixed or random blocks? (slides)

- Hospital is usually random, as a sample of sites.

- Weeks 1–4 are usually fixed, as specific ordered periods.

- Being called a block doesn't automatically make a factor random. With only 4 levels, the variance components are imprecise.

## Example 2: 4 × 8 Latin rectangle (slides)

Problem: the same 4 hospitals and 4 treatments run over 8 weeks, built as two 4 × 4 squares (weeks 1–4 and 5–8). N = 32.

### Solution

- Balance: each hospital gets every treatment twice. Each week contains every treatment once. Each treatment has 8 observations.

- df: hospital 3, week 7, treatment 3, error 31 − 13 = 18, total 31. That is 18 error df instead of 6 in a single square.

- Caution: it is one design, not two independent replicates, because the same hospitals appear in both halves. Week effects absorb differences between the 8 weeks.

## Class exercise: a 3 × 3 square (slides)

Layout: rows ABC / BCA / CAB.

### Solution

1. Is it valid? Yes: each letter appears once per row and once per column.

2. Experimental unit: one clinic-period.

3. Number of observations: 9.

4. df: treatment 2, rows 2, columns 2, error (2)(1) = 2, total 8.

5. Model: y = μ + τ + row + column + ε.

6. Treatment F: MS\_Trt / MSE on (2, 2) df. With only 2 error df the test has very little power.

## When not to use a Latin square (slides)

- The treatment effect differs substantially across rows or columns, so interactions are expected.

- More than two nuisance factors need controlling.

- There are so many treatments that a t × t square is impractical.

- Missing cells are common.

- The blocks are not real sources of variation.

Alternatives: replicated squares, mixed models, or factorial or blocked designs.

| Design | Blocking factors | Benefit | Limitation |
| --- | --- | --- | --- |
| CRD | 0 | Simple and flexible | Large residual variance |
| RCBD | 1 | Controls one nuisance<br>source | Doesn't control a<br>second |
| Latin square | 2 | Controls rows and<br>columns | Needs a t × t layout; no<br>treatment × block<br>interactions |

*DOE Lecture Summaries — Page 8*

---

<!-- Page 9 of 27 -->

Multiplicity (lecture):

- Testing regression coefficients against 0 needs no adjustment. Follow-up contrasts such as β₁ = β₂ do.

- More arms make adjusted tests harder to pass, so a small pilot should limit the number of arms.

## Example 3: Nested design, 3 hospitals × 4 clinics × 4 patients (SBP change)

Problem: is there a hospital effect, and a clinic-within-hospital effect? N = 48.

### Solution

1. Recognise the nesting. Clinics are unique to their hospital, so label them C1–C12.

2. Model: yᵢⱼₖ = μ + Hᵢ + Cⱼ₍ᵢ₎ + εᵢⱼₖ.

3. ANOVA and EMS (clinic random):

| Source | df | E(MS) |
| --- | --- | --- |
| Hospital | 2 | σ² + nσ²\_C + bn·Σαᵢ²/(a − 1) |
| Clinic(H) | a(b − 1) = 9 | σ² + nσ²\_C |
| Error | ab(n − 1) = 36 | σ² |

There is no A×B term. df(B(A)) = (b − 1) + (a − 1)(b − 1).

4. Choose the denominators.

- F\_H = MS\_H / MS\_C(H) on (2, 9) df.

- F\_C = MS\_C(H) / MSE on (9, 36) df.

5. Calculate:

- Wrong (MSE denominator): F ≈ 175 / 1.16 ≈ 150.

- Correct: F ≈ 175 / 3.16 ≈ 55.6.

- Clinic effect: F ≈ 3.16 / 1.16 ≈ 2.7.

Answer:

- There is a strong hospital effect (F = 55.6) and a significant clinic effect.

- Ignoring the nesting inflates the hospital F about threefold.

- Hospital 1's patients vary more in every clinic, which is worth checking for confounders.

The slide deck does not cover nested designs. Example 3 comes from the lecture only.

*DOE Lecture Summaries — Page 9*

---

<!-- Page 10 of 27 -->

# DOE 11-4: Choosing the Experimental Unit (Two Design Problems)

## Key concepts

- The experimental unit (EU) is the smallest unit independently assigned to a treatment. The observational unit is what gets measured. They can differ.

- Solve a design problem in this order:

1. Identify the hierarchy.

2. List the possible units of randomization.

3. Count the EUs under each option.

4. Ask whether cluster effects are confounded with treatment or cancel out.

5. Weigh contamination and logistics.

6. Decide which factors are fixed and which are random.

## Example 1: Rehabilitation programs across 12 clinics

Problem:

- 12 clinics with 24 patients each (288 patients).

- Compare standard vs. enhanced rehab on improvement in mobility score.

- Randomize patients or clinics?

### Solution

|  | Option A: randomize clinics (6<br>vs. 6) | Option B: randomize patients<br>within each clinic (12 + 12) |
| --- | --- | --- |
| Experimental unit | Clinic | Patient |
| Number of EUs | 12 | 288 |
| Clinic differences | Confounded with treatment | Cancel: both arms appear in<br>every clinic |
| Analysis | One-way ANOVA on 12 clinic<br>units | Clinic as a random effect (nested<br>or blocked structure) |
| Power | Low | High |
| Contamination risk | None | Small: rehab is delivered<br>one-to-one, though a shared<br>therapist could blend methods |

- Fixed or random: treatment is fixed (two specific programs). Clinic is random (it represents a broader population of clinics).

- If clinics differ in baseline severity: a random clinic intercept handles it. A random slope allows the treatment effect to vary by clinic.

Answer: randomize patients within clinics (Option B). It gives 24 times as many EUs, and clinic effects cancel. Contamination is minimal for individually delivered rehab.

Results with the data:

*DOE Lecture Summaries — Page 10*

---

<!-- Page 11 of 27 -->

- Clinics 6 and 11 were unusually low in both arms. That is a clinic effect worth investigating.

- Treatment means were 11.77 vs. 15.13, a difference of about 3.4 points, highly significant.

- With only two groups, t² = F and no multiplicity adjustment is needed.

## Example 2: Medication-safety training for nurses

Problem:

- 8 hospitals × 4 wards × 8 nurses (256 nurses).

- Compare standard vs. enhanced training on a safety score.

- Assign whole wards or individual nurses?

### Solution

Hierarchy: hospital → ward(hospital) → nurse. This is a two-level nested design, with hospital and ward both random.

|  | Option A: assign whole wards (2<br>wards per arm in each hospital) | Option B: assign nurses within<br>each ward (4 + 4) |
| --- | --- | --- |
| Experimental unit | Ward | Nurse |
| Number of EUs | 32 | 256 |
| Ward effects | Confounded with training | Cancel within each ward |
| Contamination | Low | Possible: nurses in the same<br>ward share tips |
| Logistics | Easy (whole-ward sessions) | Feasible with videotaped<br>training |

- When contamination matters: only if shared knowledge actually changes the outcome, for example enhanced-trained nurses passing on special-risk procedures. For a standard safety curriculum the instructor judged this mild.

Answer:

- If contamination is mild, assign nurses. It has 8 times as many EUs and ward effects cancel.

- If sharing would change the outcome, or the training is a ward-wide policy, assign wards and accept less power.

Results with the data:

- There was a large hospital variance and a ward variance of about 2.8.

- Writing ward as a crossed factor instead of nested within hospital gave the wrong df (1 and 23) and a misleading p-value.

## Reinforcement from the power slides: what cluster randomization costs

The slides' design effect puts a number on the trade-off: DE = 1 + (m − 1)·ICC, where m = individuals per cluster. Effective sample size = N / DE. The worked figures below assume ICC = 0.05; it is an illustrative value, so plug in a real ICC from pilot data.

*DOE Lecture Summaries — Page 11*

---

<!-- Page 12 of 27 -->

| Scenario | Randomized units | m | DE | Effective N |
| --- | --- | --- | --- | --- |
| Ex. 1, Option A:<br>randomize clinics | 12 clinics | 24 | 1 + 23(0.05) =<br>2.15 | 288 / 2.15 ≈ 134 |
| Ex. 1, Option B:<br>randomize patients<br>within clinics | 288 patients | — | ≈ 1 (clinic effect<br>removed) | ≈ 288 |
| Ex. 2, Option A:<br>randomize wards | 32 wards | 8 | 1 + 7(0.05) = 1.35 | 256 / 1.35 ≈ 190 |
| Ex. 2, Option B:<br>randomize nurses<br>within wards | 256 nurses | — | ≈ 1 | ≈ 256 |

- Slide exercise, "Ward-randomized training: what is the EU and how many are randomized?" The EU is the ward, and 32 are randomized, not 256 nurses.

- Power depends on the number of clusters. Adding nurses to a ward raises the DE. Adding wards is what buys power.

- Losing a whole cluster costs more than losing a few individuals. (slides)

- Design choice: cluster randomization needs roughly DE times more individuals. It is worth that cost only when contamination or logistics make individual randomization invalid or impractical.

## Takeaways

- Whatever EU you choose, the model form is the same, but the variance estimates and SEs differ. Using the wrong unit can understate the SE.

- The EU choice drives the sample-size and power calculation.

*DOE Lecture Summaries — Page 12*

---

<!-- Page 13 of 27 -->

# DOE 11-9: Power and Sample-Size Calculation

Sources: lecture transcript and the power slide deck (STAT677DOEPowerSampleSizeWithReview\_1.pdf).

## Key concepts

- Power = 1 − β = P(reject H₀ | the specified alternative).

- 80% power means 80% of repeated studies would reject H₀ if the assumed alternative, design and model are correct.

- It is not the probability that H₀ is false.

- Power is defined before the study under an assumed alternative. It is not estimated from an observed p-value; observed p-values vary from sample to sample. (slides)

- Five linked components: study design, statistical test, α, effect size, and sample size or power.

- Six planning inputs (slides):

1. Hypothesis and test, one- or two-sided.

2. The meaningful difference, cell means or contrast.

3. Residual SD, covariance structure or ICC.

4. α and target power (0.80–0.90).

5. Allocation and number of independent units.

6. Attrition.

- What raises or lowers power:

| Raises power | Lowers power |
| --- | --- |
| Larger effect | Smaller true effect |
| More independent experimental units | High unexplained variability |
| Blocking or covariates that cut residual variance | Clustering and correlated observations |
| Balanced allocation | Multiplicity adjustment |

The randomization unit is what counts, not the number of measurements: a ward-randomized trial has wards as its experimental units.

- Effect sizes:

- Cohen's d = (μ₁ − μ₂)/SDpooled, where SDpooled = √{[(n₁ − 1)s₁² + (n₂ − 1)s₂²]/(n₁ + n₂ − 2)}.

- The slides use Cohen's (1988) benchmarks: small d = 0.2, medium 0.5, large 0.8. The lecture mentioned 0.1–0.3 / 0.3–0.5 / > 0.5. Use the slide values.

- Other designs use other indices: f for ANOVA, h for proportions, or odds ratios and relative risks.

- Don't pick an unrealistically large effect.

- Cohen's f for ANOVA (slides): f = √[η²partial / (1 − η²partial)], or from planned means, f = SD(effect deviations)/σ. Each effect (A, B, A×B) has its own f, so don't substitute one for another.

- Multiplicity: with 4 confirmatory tests, Bonferroni gives α = 0.05/4 = 0.0125. Power for one contrast is not power to detect every planned comparison.

- Dropout: inflate the analysable N by 1/(1 − dropout rate). Losing a whole cluster costs more than losing a few patients.

*DOE Lecture Summaries — Page 13*

---

<!-- Page 14 of 27 -->

z-values: z₀.₉₇₅ = 1.96, z₀.₈₀ = 0.84, z₀.₉₀ = 1.28.

## Example 1: Two independent means (lecture and slides)

Problem: detect δ = 5 mmHg with σ = 12, two-sided α = 0.05 and 80% power.

### Solution

1. n per group = 2σ²(z₀.₉₇₅ + z₀.₈₀)² / δ² = 2(144)(2.80)² / 25 = 288 × 7.84 / 25 = 90.3, so 91 per arm. An exact t-test calculation gives slightly more.

2. Total = 182. With 20% dropout: 182 / 0.8 = 228 to enrol.

3. Check: d = 5/12 = 0.42, a small-to-medium effect.

## Example 2: Two proportions, wound closure 30% vs. 45%

Problem: sample size at α = 0.05 and 80% power.

### Solution

1. n per group = (z₀.₉₇₅ + z₀.₈₀)²[p₁q₁ + p₂q₂] / δ² = 7.84 × (0.21 + 0.2475) / 0.15² ≈ 160 per group.

2. If only the difference (0.15) is known: centre it on 0.5 (0.425 vs. 0.575), because p(1 − p) is largest there. That gives 7.84 × 0.489 / 0.0225 ≈ 171 per group, the conservative answer.

## Example 3: 2 × 3 factorial, treatment × intensity (slides), σ = 10

Problem: planning means (mmHg):

|  | Low | Medium | High | Row mean |
| --- | --- | --- | --- | --- |
| Standard | 120 | 124 | 128 | 124.0 |
| Enhanced | 116 | 125 | 138 | 126.3 |
| Column mean | 118.0 | 124.5 | 133.0 | 125.2 |

Which N gives 80% power, and for which hypothesis?

### Solution

1. Define each hypothesis from the means.

- Treatment main effect: 126.3 − 124.0 = 2.33, small.

- Intensity main effect: 118 → 124.5 → 133, large.

- Interaction (difference of differences): (138 − 128) − (116 − 120) = 10 − (−4) = 14. The enhanced treatment helps at high intensity but hurts at low intensity.

2. Convert to Cohen's f. Use SD of the marginal deviations for main effects and double-centred cell means for the interaction, each divided by σ.

- f\_Trt = 1.17/10 = 0.12

- f\_Int = 6.14/10 = 0.61

- f\_Trt×Int = 2.90/10 = 0.29

3. Required total N for 80% power (my noncentral-F calculation; GLMPOWER may differ by a cell or so):

*DOE Lecture Summaries — Page 14*

---

<!-- Page 15 of 27 -->

| Hypothesis | Numerator df | f | Power at N = 90 | N for 80% |
| --- | --- | --- | --- | --- |
| Treatment main<br>effect | 1 | 0.12 | ≈ 0.19 | ≈ 576 |
| Intensity main<br>effect | 2 | 0.61 | ≈ 1.00 | ≈ 30 |
| Treatment ×<br>intensity | 2 | 0.29 | ≈ 0.67 | ≈ 120 |
| Planned contrast:<br>high − low<br>treatment<br>difference<br>(coefficients −1 0<br>1 1 0 −1, value 14) | 1 | — | — | ≈ 102 |

4. Interpret.

- The same data and the same N give very different power depending on the question.

- The treatment main effect looks tiny only because the treatment effect reverses across intensities. The scientific question is the interaction.

- A focused 1-df contrast needs fewer subjects (≈ 102) than the 2-df omnibus interaction test (≈ 120).

Answer: power the study for the primary hypothesis, here the interaction or the high-vs-low contrast, at about 102–120 subjects. Don't plan around the main effect.

Lecture version of the same idea (a different planning dataset, 90% power):

- Factor A needs N = 54 (9 per cell; actual power 0.94 after rounding up).

- Factor B needs 30. The interaction needs 192.

- With 1:2 allocation, A needs N = 63: 21 subjects (7 per cell) at A level 1 and 42 (14 per cell) at level 2. Imbalance costs power.

## Example 4: Blocking (RCBD) and baseline covariates (ANCOVA)

- RCBD with two treatments, each observed once per block: Var(difference in means) = 2σ²\_within / b, where b = number of blocks.

- Plan with the within-block SD, not the raw outcome SD. Relative efficiency = MSECRD / MSERCBD.

- ANCOVA (slides): one baseline covariate with correlation ρ to the outcome reduces the residual variance to σ²(1 − ρ²). Worked:

| ρ | Variance multiplier 1 − ρ² | Sample-size reduction |
| --- | --- | --- |
| 0.2 | 0.96 | about 4% |
| 0.4 | 0.84 | about 16% |
| 0.6 | 0.64 | about 36% |

For Example 1 with ρ = 0.6: 91 × 0.64 ≈ 59 per arm.

## Example 5: Cluster-randomized trials and the design effect (slides)

- Design effect: DE = 1 + (m − 1)·ICC, where m = patients per cluster.

- m = 20 and ICC = 0.05 gives DE = 1.95, so you need about twice the individually randomized N.

*DOE Lecture Summaries — Page 15*

---

<!-- Page 16 of 27 -->

| Patients per<br>cluster | 5 | 10 | 20 | 50 | 100 |
| --- | --- | --- | --- | --- | --- |
| DE (ICC =<br>0.05) | 1.20 | 1.45 | 1.95 | 3.45 | 5.95 |

- Worked: Example 1 needs 182 patients if individually randomized. Randomized in clusters of 20, it needs 182 × 1.95 ≈ 355 patients, about 18 clusters.

- Adding patients to each cluster gives diminishing returns. Adding clusters is more efficient.

- DE is a first approximation, not a full cluster-trial power analysis.

## Choosing a method (slides)

| Problem | Approach |
| --- | --- |
| Two means or proportions | Closed-form or standard two-sample power |
| Fixed-effects factorial main effects, interaction,<br>contrasts | Cell-means (GLM-type) power |
| Split-plot, random effects, cluster, stepped-wedge,<br>longitudinal treatment × time | Design-specific methods or simulation |

Simulation workflow:

1. Choose the effects, variance components, covariance and missingness.

2. Simulate many datasets under the planned randomization.

3. Fit the exact pre-specified analysis.

4. Power = share of valid replicates with p < α.

5. Repeat across N and scenarios, and report the Monte Carlo error.

Reporting checklist for a proposal:

- Design, randomization unit, endpoint, estimand and test.

- Assumed means and variances, with their sources.

- α, power, allocation, N per unit and attrition.

- The multiplicity plan and sensitivity analyses.

- Reproducible code.

*DOE Lecture Summaries — Page 16*

---

<!-- Page 17 of 27 -->

# DOE 11-16: Midterm Problems Solved and the 2×2 (AB/BA) Crossover Design

Sources: lecture transcript and the crossover slide deck (CrossoverDesignClinicalLectureRevised.pdf).

## Problem 1: Drawing interaction plots

Rules:

- No A effect: the A-level averages are equal.

- B effect: the B-level averages differ.

- Interaction: the lines are not parallel.

Solutions, with illustrative cell means (rows = A):

| Case | A1: B1, B2 | A2: B1, B2 | A means | B means | Lines |
| --- | --- | --- | --- | --- | --- |
| (a) Interaction<br>only | 10, 20 | 20, 10 | 15, 15 | 15, 15 | Cross, forming<br>an X |
| (b) B effect and<br>interaction, no<br>A effect | 10, 30 | 15, 25 | 20, 20 | 12.5, 27.5 | Slopes 20 vs.<br>10 |
| (c) A and B<br>effects, no<br>interaction | 10, 20 | 20, 30 | 15, 25 | 15, 25 | Parallel |

## Problem 2: One-way ANOVA for 4 LDL-lowering regimens (20 patients, 5 per group)

### Solution

1. Model: yᵢⱼ = μ + τᵢ + εᵢⱼ, with i = 1–4 and j = 1–5.

- Regimens are fixed, with Στᵢ = 0.

- Assumptions: ε ~ N(0, σ²), independent, constant variance.

- EU = patient = observational unit.

2. Contrasts:

- L₁ = 3μ₁ − μ₂ − μ₃ − μ₄ (standard vs. the new regimens).

- L₂ = μ₂ − μ₃.

- SE(L̂) = √(MSE·Σcᵢ²/n): SE(L̂₁) = √(12·MSE/5) and SE(L̂₂) = √(2·MSE/5). The t-tests have 16 df.

3. ANOVA df: treatment 3, error 16, total 19. σ̂² = MSE.

4. Hypotheses: H₀: μ₁ = … = μ₄. Hₐ: at least one mean differs.

5. Only 5 assays per day: block on day (RCBD), with 5 days × 4 samples and one per regimen each day.

- Model: y = μ + τᵢ + β\_day + ε.

- df: treatment 3, day 4, error 12.

*DOE Lecture Summaries — Page 17*

---

<!-- Page 18 of 27 -->

## Crossover design: key concepts

- Terms: sequence (AB or BA), period (1, 2), treatment (A, B), subject, and washout between periods.

- Two-stage logic: participants are randomized to a sequence (often 1:1). Within each participant, the treatments are compared across periods.

- Units: EU = participant. Observational unit = participant-period.

- For example, 6 participants × 2 periods = 12 measurements but only 6 randomized units.

- The two measurements are correlated.

- Pros: each patient is their own control, between-patient variance is removed, and precision is higher.

- Cons: the condition must be stable, the effects reversible, washout and adherence essential, and dropout damages balance.

- Model: Yᵢⱼₖ = μ + Sequenceᵢ + Subjectⱼ₍ᵢ₎ [random] + Periodₖ + Treatment + ε.

| Effect | Question it answers | Status |
| --- | --- | --- |
| Treatment | Does A differ from B? | Fixed, primary |
| Period | Do outcomes shift between<br>periods? | Fixed |
| Sequence | Do the AB and BA groups differ<br>overall? | Fixed; a design check |
| Subject(sequence) | How much do participants vary? | Random |
| Carryover | Does the earlier treatment<br>persist? | A design threat |

- ANOVA (N participants):

| Source | df | E(MS) | F |
| --- | --- | --- | --- |
| Sequence | 1 | σ² + subject component<br>+ sequence signal | MS\_Seq / MS\_Subj(Seq) |
| Subject(Seq) | N − 2 | σ² + subject component | — |
| Period | 1 | σ² + period signal | MS\_P / MSE |
| Treatment | 1 | σ² + treatment signal | MS\_T / MSE, which is<br>F(1, N − 2) under H₀ |
| Within-subject error | N − 2 | σ² | — |
| Total | 2N − 1 |  |  |

## Worked example: migraine prevention (A = standard, B = new; migraine days, fewer is better)

Problem: six patients, three per sequence. Estimate the treatment and period effects and test the treatment.

| ID | Sequence | Period 1 | Period 2 | d = P1 − P2 | Subject total |
| --- | --- | --- | --- | --- | --- |
| 1 | AB | A = 8 | B = 5 | +3 | 13 |

*DOE Lecture Summaries — Page 18*

---

<!-- Page 19 of 27 -->

| ID | Sequence | Period 1 | Period 2 | d = P1 − P2 | Subject total |
| --- | --- | --- | --- | --- | --- |
| 3 | AB | A = 9 | B = 6 | +3 | 15 |
| 5 | AB | A = 7 | B = 5 | +2 | 12 |
| 2 | BA | B = 4 | A = 7 | −3 | 11 |
| 4 | BA | B = 6 | A = 8 | −2 | 14 |
| 6 | BA | B = 5 | A = 7 | −2 | 12 |

### Solution

1. What each difference estimates:

- AB: d = (A − B) + (π₁ − π₂).

- BA: d = (B − A) + (π₁ − π₂) = −(A − B) + (π₁ − π₂).

2. Sequence means of d: d̄AB = 8/3 = 2.667 and d̄BA = −7/3 = −2.333.

3. Treatment effect: (A − B) = (d̄AB − d̄BA)/2 = (2.667 + 2.333)/2 = 2.5 days.

4. Period effect: (π₁ − π₂) = (d̄AB + d̄BA)/2 = (2.667 − 2.333)/2 = 0.17 days, negligible.

5. Standard error:

- Within-sequence variance of d: AB {3, 3, 2} gives s² = 0.333; BA {−3, −2, −2} gives s² = 0.333; pooled s² = 0.333.

- SE = ½√[s²(1/3 + 1/3)] = ½√(0.222) = 0.236.

6. Test:

- t = 2.5 / 0.236 = 10.6 on N − 2 = 4 df. Equivalently, F\_Treatment = t² ≈ 112 on (1, 4) df.

- p ≈ 0.0005.

- 95% CI: 2.5 ± 2.776 × 0.236 = (1.85, 3.15) days.

7. Sequence check (between-subject): subject-total means are 13.33 (AB) vs. 12.33 (BA), with pooled variance 2.33. t = 1.0 / √(2.33 × 2/3) = 0.80 on 4 df, not significant.

Answer:

- The new therapy cuts about 2.5 migraine days per period (95% CI 1.9 to 3.2, p < 0.001).

- There are no meaningful period or sequence effects, assuming no carryover.

- With only 6 patients this precision is possible only because each patient is their own control.

## Carryover (slides)

- Carryover means the period-1 treatment persists into period 2. It biases the simple contrast and cannot be separated from treatment in a 2 × 2 design.

- Differential carryover is aliased with the sequence effect. A "significant sequence effect" may really be carryover, and vice versa.

- A carryover pre-test is not a solution.

- A non-significant test does not show there is no carryover.

- Switching analyses (for example to period 1 only) based on its p-value is not recommended.

- Prevent carryover by design:

- A washout justified by pharmacology.

*DOE Lecture Summaries — Page 19*

---

<!-- Page 20 of 27 -->

- A stable disease.

- Pre-specified sensitivity analyses.

- If carryover is likely, use a parallel-group design or a richer crossover.

## When to use a crossover (slides)

| Good candidate | Poor candidate |
| --- | --- |
| Stable chronic condition | Rapidly progressing disease |
| Reversible, short-term response | Permanent or curative treatment |
| Effective washout is plausible | Long-lasting or irreversible effects |
| Participants can complete both periods | High expected dropout |
| Response is repeatable | Major learning or adaptation effects |

## Extensions (slides)

- 3 or more treatments: Latin-square or Williams sequences balance periods and first-order carryover.

- Replicate crossover: a participant receives the same treatment more than once, which allows within-person variance to be estimated.

- Repeated measures within a period: model time and serial correlation explicitly.

- Binary or count outcomes: use a generalized mixed model with subject effects. The interpretation changes, for example to odds or rate ratios.

- Counts such as migraine days are often right-skewed. Check the residuals.

## Class exercise: two short-acting sleep interventions, one week each with a washout (slides)

### Solution

1. Sequences and randomization: AB and BA. The randomization unit is the patient, randomized 1:1 to a sequence.

2. Effects: treatment (fixed, primary), period (fixed), sequence (fixed, between-subject), and patient(sequence) (random).

3. Model and contrast: y = μ + Seq + Patient(Seq) + Period + Trt + ε. The primary contrast is μA − μB, tested against the within-patient error.

4. Why carryover matters: if intervention A's effect lingers, B's period-2 measurement includes some of A, so the contrast is biased. It is also aliased with sequence and can't be fixed by analysis.

5. If 20% miss period 2:

- Those patients give no within-patient comparison, so power drops and the sequences may become unbalanced.

- A mixed model still uses their period-1 data under MAR (missing at random).

- If dropout is related to the treatment response (informative), the estimate may be biased. Check dropout by period and sequence and run sensitivity analyses.

*DOE Lecture Summaries — Page 20*

---

<!-- Page 21 of 27 -->

# DOE 11-18: Analyzing a Crossover Trial: Correct Tests, Visuals, and Diagnostics

Sources: lecture transcript and the crossover slide deck (CrossoverDesignClinicalLectureRevised.pdf).

## Key concepts

- F denominator rule: divide by the term whose expected mean square equals the numerator's under H₀.

| Term | E(MS) | Tested against |
| --- | --- | --- |
| Sequence | σ² + 2σ²s + Qseq | MS\_Subjects(Seq) |
| Subjects(Seq) | σ² + 2σ²\_s | (random, not tested) |
| Period | σ² + Q\_period | MSE |
| Treatment | σ² + Q\_trt | MSE |
| Error | σ² |  |

- Why sequence is different: sequence is a between-subject factor, since each person stays in one sequence. It must be compared with between-subject variation (σ² + 2σ²\_s), not the within-subject error.

- Sequence is aliased with differential carryover (slides). A sequence difference may signal carryover, or simply a difference between the randomized groups. Either way it can't be fixed afterwards.

- Correlation within a person: model it either with a random subject intercept or with a compound-symmetry covariance across periods, not both, because they are redundant. In a 2-period design they are equivalent. (slides)

- Check normality on residuals, not raw Y. Each observation has its own mean, so raw Y can look non-normal when the model is fine. Use raw Y only to spot severe skew.

## Worked example: standard vs. new drug crossover (lecture data)

Problem: N = 24 patients, each measured once on each drug in sequence AB or BA (48 observations). Is there a treatment effect, and are there period or sequence effects?

### Solution

Step 1: Degrees of freedom.

| Source | df |
| --- | --- |
| Sequence | 1 |
| Subjects(Seq) | N − 2 = 22 |
| Period | 1 |
| Treatment | 1 |
| Error | N − 2 = 22 |
| Total | 2N − 1 = 47 |

Step 2: Descriptive check.

*DOE Lecture Summaries — Page 21*

---

<!-- Page 22 of 27 -->

- New drug ≈ 3.2 (SD 2.1) vs. standard ≈ 5.5 (SD 1.6). The SDs are similar, so constant variance is reasonable.

- The new drug is lower in both sequences, so the benefit is not an order effect.

Step 3: Plots.

- Mean by period, one line per sequence: the x-axis is period, not treatment.

- In the AB line, period 1 (standard) is higher than period 2 (new).

- In the BA line, period 1 (new) is lower than period 2 (standard).

- Both lines favour the new drug.

- One line per patient: unreadable as drawn. Colour lines by sequence, or overlay the means. With large N, plot a random sample of 50–100.

Step 4: Sequence test, wrong vs. correct.

- Wrong: MS\_Seq / MSE gives p = 0.019, which looks like a sequence effect.

- Correct: MSSeq / MSSubjects(Seq) gives p ≈ 0.20, so there is no sequence effect.

Step 5: Treatment and period (against MSE).

- Treatment difference standard − new ≈ 2.24, highly significant. Period is not significant.

- Variance components: between-patient σ²\_s ≈ 2.0, within-patient σ² ≈ 1.64.

- Intra-patient correlation = 2.0 / 3.64 ≈ 0.55, which is why each person serving as their own control helps.

Step 6: Covariance model.

- A random intercept (1 parameter) and an unstructured period covariance (3 parameters) gave the same estimates and similar AIC and BIC.

- Keep the simpler random-intercept model.

Step 7: Residual diagnostics.

- Residual vs. predicted shows a random horizontal band around 0.

- The QQ plot is straight, the histogram fits the normal curve, and the normality tests are non-significant.

- Also check for influential participants, not just individual observations. (slides)

Step 8: Compare with the wrong model.

- A two-way ANOVA (treatment and period only) ignores the pairing.

- R² falls from 0.85 to 0.23, and its p-values are invalid.

Answer: the new drug lowers the outcome by about 2.2 units, highly significant. There are no period or sequence effects, and the assumptions hold.

## Reinforcing example: the sequence test by hand (slide migraine data)

Problem: 6 patients, 3 per sequence. Test for a sequence effect correctly.

### Solution

1. Sequence is between-subject, so work with subject totals (period 1 + period 2).

- AB: 13, 15, 12, mean 13.33.

- BA: 11, 14, 12, mean 12.33.

*DOE Lecture Summaries — Page 22*

---

<!-- Page 23 of 27 -->

2. Pooled variance of the totals = 2.33 on 4 df. This is the between-subject error, proportional to MS\_Subjects(Seq).

3. Test: t = (13.33 − 12.33) / √(2.33 × (1/3 + 1/3)) = 1.0 / 1.25 = 0.80 on 4 df, so p ≈ 0.47, not significant.

4. Contrast with the treatment test on the same data: t ≈ 10.6, which uses the much smaller within-subject variation (see 11-16).

- The between-subject variance is far larger than the within-subject variance.

- That is exactly why testing sequence against MSE (within-subject) would exaggerate its significance.

Answer: there is no sequence effect, and therefore no detectable sign of differential carryover. That still does not prove carryover is absent.

## Missing data and diagnostics (slides and lecture)

- Dropout hurts a crossover more than a parallel design, because a patient missing period 2 gives no within-patient comparison.

- Mixed models use incomplete records validly under MAR. They do not fix informative dropout.

- Check:

- Adherence.

- Whether the washout was adequate.

- Dropout by period and sequence.

## Handling outliers (Q&A)

- Diagnostics are iterative. If you remove points for a documented reason, refit and re-check.

- Never delete an outlier without a reason, such as a recorded lab malfunction. Keep date, time and condition metadata so anomalies can be traced.

- With no reason to remove it: fit the model with and without the point and present both. Outliers can reveal real signals.

*DOE Lecture Summaries — Page 23*

---

<!-- Page 24 of 27 -->

# DOE 11-23: Split-Plot Design

Sources: lecture transcript and the split-plot slide deck (SplitPlotDesignClinicalLecture\_all.pdf).

## Key concepts

- Split-plot design: two treatment factors randomized at different experimental-unit levels.

- Whole-plot factor A goes to large units and is usually the one that is hard to change or assign.

- Subplot factor B is randomized within each whole plot.

- "Split-plot" describes a randomization restriction, not merely repeated measurements (slides). It still includes all A × B combinations, exactly like a factorial. Only the experimental units differ.

- If the factors are interchangeable, put the factor whose question matters most in the subplot, where it gets more error df and a more precise test.

- Model: Yᵢⱼₖ = μ + Aᵢ + Wⱼ₍ᵢ₎ + Bₖ + (AB)ᵢₖ + εᵢⱼₖ.

- Wⱼ₍ᵢ₎ ~ N(0, σ²\_W) is the whole-plot error and ε ~ N(0, σ²) is the subplot error. They are independent.

- A and B are fixed.

- Expected mean squares (a A levels, b B levels, r whole plots per A level), with Q\_A = Σαᵢ²/(a − 1), Q\_B = Σβₖ²/(b − 1) and Q\_AB = Σ(αβ)²/[(a − 1)(b − 1)]:

| Source | df | E(MS) | F test |
| --- | --- | --- | --- |
| A | a − 1 | σ² + bσ²W + rb·QA | MSA / MSW, which is<br>F(a − 1, a(r − 1)) |
| Whole-plot error | a(r − 1) | σ² + bσ²\_W | — |
| B | b − 1 | σ² + ar·Q\_B | MS\_B / MSE, which is<br>F(b − 1, a(r − 1)(b − 1)) |
| A × B | (a − 1)(b − 1) | σ² + r·Q\_AB | MS\_AB / MSE |
| Subplot error | a(r − 1)(b − 1) | σ² | — |
| Total | arb − 1 |  |  |

## Comparing designs (slides)

|  | Completely randomized 2 × 3<br>factorial | Split-plot 2 × 3 |
| --- | --- | --- |
| Randomization | A and B both to patients | A to groups, then B to patients<br>within groups |
| EU for A | Patient | Rehab group |
| EU for B | Patient | Patient |
| Error terms | One residual | Whole-plot + subplot |
| Trade-off | Flexible, but may be impractical | Practical, but A is less precise |

## Worked example: rehabilitation trial

Problem:

*DOE Lecture Summaries — Page 24*

---

<!-- Page 25 of 27 -->

- A = program (standard vs. intensive), delivered to therapy groups because of group therapists, equipment and schedules.

- B = exercise modality: walking, cycling or resistance (low, moderate or high intensity).

- 8 groups, 4 per program, with 3 patients each, one per modality. N = 24.

- Outcome: improvement in mobility after 8 weeks.

### Solution

Step 1: Identify the experimental units and the two-stage randomization.

| Level | Experimental unit | Randomized factor |
| --- | --- | --- |
| Whole plot | Therapy group | A, program (stage 1: 4 groups<br>per level) |
| Subplot | Patient within group | B, modality (stage 2: one patient<br>per level in each group) |

Patients in a group share W, so the 24 patients are not 24 independent replicates of A.

Step 2: Degrees of freedom (a = 2, b = 3, r = 4).

| Source | df | Denominator |
| --- | --- | --- |
| A | 1 | Whole-plot error (6 df) |
| Whole-plot error = 2(4 − 1) | 6 | — |
| B | 2 | Subplot error (12 df) |
| A × B | 2 | Subplot error (12 df) |
| Subplot error = 2(3)(2) | 12 | — |
| Total | 23 |  |

Step 3: Why testing A against MSE is wrong. A numeric illustration.

- The slides' simulation uses a whole-plot SD of 3 and a subplot SD of 2, so σ²\_W = 9 and σ² = 4.

- Under H₀ for A, E(MSW) = σ² + bσ²W = 4 + 3(9) = 31, while E(MSE) = 4.

- Dividing MS\_A by MSE would inflate F about 7.75-fold (31/4) and produce false positives.

Step 4: Read the planning cell means (slides).

|  | Walking | Cycling | Resistance | Mean |
| --- | --- | --- | --- | --- |
| Standard | 7 | 10 | 12 | 9.67 |
| Intensive | 10 | 15 | 19 | 14.67 |
| Mean | 8.5 | 12.5 | 15.5 | 12.17 |

- Program effect (marginal): 14.67 − 9.67 = 5.

- Modality effect: 8.5 → 12.5 → 15.5.

- Interaction: intensive − standard is 3 for walking, 5 for cycling and 7 for resistance. The A effect grows with B, so the lines aren't parallel.

*DOE Lecture Summaries — Page 25*

---

<!-- Page 26 of 27 -->

- With an interaction present, interpret the simple effects (the program effect within each modality) before the marginal means.

- Effect deviations for the EMS:

- α = ±2.5, so QA = 2(2.5²)/1 = 12.5, and the expected signal for A is rb·QA = 12 × 12.5 = 150 on top of 31.

- Expected F\_A ≈ (31 + 150)/31 ≈ 5.8 on (1, 6) df.

- With only 6 whole-plot error df, even a 5-point program effect gives a modest F. That is the precision cost of the whole plot.

Step 5: The lecture's data analysis.

- Descriptives:

- Intensive beats standard at every intensity.

- Low intensity is worst. Moderate and high are similar.

- The intensive-high cell has about twice the SD.

- Lines are nearly parallel, so no interaction is expected (unlike the slide means).

- Tests:

- Program, tested against the whole-plot error: F ≈ 31 on (1, 6) df, significant. The F dropped sharply from the naive MSE version.

- Intensity: highly significant.

- Interaction: not significant.

- Variance components: σ²\_W ≈ 6.3 (groups) and σ² ≈ 3.6 (patients). Groups vary more than patients do.

- Follow-up comparisons:

- Tukey for intensity: low differs from moderate and high; moderate vs. high is not significant. With 3 pairs the adjustment barely matters (p 0.0001 → 0.0004).

- Slicing (intensity within each program) shows intensity matters in both programs.

- Diagnostics:

- Residuals show no pattern. Normality tests are non-significant, with slight right skew.

- Unequal spread in the low-intensity cells traced to patient 1 (standard program), who had almost no reduction. Go back to the raw data when something looks odd.

Answer (lecture data):

- Intensive beats standard.

- Low intensity is worse than moderate or high, which are about equal.

- There is no interaction.

## Common pitfalls (slides)

1. Testing whole-plot factor A against the subplot error.

2. Failing to replicate whole plots.

- With 1 group per program, program is completely confounded with group differences and the whole-plot error has 0 df.

- You need r ≥ 2, preferably more. Here r = 4 gives 2(4 − 1) = 6 df.

3. Treating repeated measurements on one patient as independent subplots.

*DOE Lecture Summaries — Page 26*

---

<!-- Page 27 of 27 -->

4. Ignoring the interaction when interpreting marginal means.

5. Applying the balanced EMS table to unbalanced data without modification. Use a mixed model.

## Related power point (power slides)

- The whole-plot factor's power is driven by the number of whole plots and σ²\_W, not the number of patients.

- Standard fixed-effects power tools don't handle the two error strata. Use mixed-model methods or simulation.

*DOE Lecture Summaries — Page 27*
