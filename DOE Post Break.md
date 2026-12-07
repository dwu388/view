# DOE 11-30: ANCOVA, Lord's Paradox and Simpson's Paradox

*Sources: lecture transcript, plus the ANCOVA slide from the power deck (`STAT677_DOE_Power_Sample_Size_With_Review_1.pdf`). The ANCOVA slide deck itself is not in the library.*

## Key concepts
- **ANCOVA = ANOVA + regression adjustment.** The model looks like regression with dummy variables, but the goals differ:
  - **DOE/ANCOVA:** the question is still *is there a treatment effect?* The continuous covariate is only there to sharpen that comparison.
  - **Regression:** the focus is prediction and the coefficients of the predictors.
- **Primary goal:** compare randomized treatment means **at a common covariate value** (e.g. at the same baseline blood pressure).
- **Why use a covariate:** it explains outcome variation you are not interested in (age, baseline BP, baseline biomarker, severity). Removing it **reduces residual error and increases precision**.
  - A covariate does **not** replace proper randomization or blocking.
  - If the covariate turns out non-significant, you can refit without it.
- **What qualifies as a covariate:**
  - Measured **before treatment assignment**, and therefore **not affected by the intervention**.
  - Predictive of the outcome, measured reliably, and **pre-specified**.
  - Typical examples: baseline value of the outcome, demographics. Screen for association with the outcome first.
- **Additive (common-slope) ANCOVA model:**
  Yᵢⱼ = μ + τᵢ + β(xᵢⱼ − x̄) + εᵢⱼ, with εᵢⱼ iid N(0, σ²).
  - τᵢ = effect of treatment i. xᵢⱼ = covariate of subject j in treatment i.
  - "Additive" means **no treatment × covariate interaction**: the treatment lines are parallel.
- **Heterogeneous-slopes model (test this first):**
  Yᵢⱼ = μ + τᵢ + β·x_c + δᵢ·x_c + εᵢⱼ, where **x_c = x − x̄** is the centered covariate.
  - Test H₀: all δᵢ = 0. If true, the treatment-specific slopes are equal and the additive model is fine.
  - If not, the treatment difference **depends on x**. Report it at pre-specified covariate values, and don't interpret one main-effect coefficient as *the* treatment effect.
  - Notation: x_c = centered only. x_sc (from STAT 610) = standardized: centered **and** scaled.
- **Adjusted vs. unadjusted means:**
  - Unadjusted mean = the raw average outcome in each group, whatever the groups' x values.
  - Adjusted (LS) mean = the group mean predicted **at a common x** (usually x̄). This is the fair comparison.
  - With parallel lines the adjusted difference is the same at any x. With an interaction it changes with x.
- **Always plot first:** Y against x, coloured by treatment, with a fitted line per group. Non-parallel lines signal an interaction.
- **Three ways to use a baseline measurement** (one post-baseline outcome):
  1. **Post-only:** ignores baseline. Valid under randomization but loses efficiency, so not recommended.
  2. **Change score (CFB, change from baseline):** Y_post − Y_base.
  3. **ANCOVA:** Y_post as outcome, baseline as covariate.
  - With longitudinal data (many post-baseline visits), use a longitudinal model instead.

## Centering the covariate: why it matters
- **Type III tests evaluate the treatment effect at x = 0.**
  - Uncentered, x = 0 means a baseline blood pressure of 0, a patient who doesn't exist.
  - Centered, x_c = 0 means the **average** baseline, so the treatment test is evaluated where the data are.
- **Without an interaction, centering changes nothing** (the lines are parallel, so the gap is the same everywhere).
- **With an interaction, centering changes the treatment test completely.** Always center before fitting ANCOVA.

### SAS notes
- Center with `PROC STANDARD data=orig out=anc mean=0; var x;`.
  - `mean=0` centers only and keeps the original variance and scale.
  - Adding `std=1` would fully standardize (a z-score). Don't standardize Y.
- **Put treatment in `CLASS`, but never the covariate.** A continuous x in `CLASS` would turn it into a factor (like `factor(x)` in R).
  - Additive: `class trt; model y = trt x;`
  - Interaction: `class trt; model y = trt x trt*x;` on the centered data set.

## Worked example 1: centered vs. uncentered (synthetic data)
**Problem:** fit the same ANCOVA four ways (with/without interaction × centered/uncentered) and compare the Type III treatment tests.

### Solution

| Model | R² | Treatment test | Covariate | Interaction |
|---|---|---|---|---|
| Additive, uncentered | 0.60 | Highly significant (estimate **5.78**) | Very strong | — |
| Additive, centered | 0.60 | **Identical** | Identical | — |
| Interaction, uncentered | 0.67 | **Not significant** | Highly significant | Highly significant |
| Interaction, centered | ≈ 0.67 | **Highly significant** | Highly significant | Highly significant |

- **Additive model:** centering makes no difference, because the parallel lines are the same distance apart at every x.
- **Interaction model:** the uncentered test asks "is there a treatment difference at x = 0?", far outside the data where the lines may cross. Centering asks the question at the mean baseline.

**Answer:** centering only matters when there is a treatment × covariate interaction, but then it matters dramatically. Center by default.

## Worked example 2: Lord's paradox, change score vs. ANCOVA
**Problem:** 5 patients per group.
- The treatment group happens to have **low** baseline BP. The control group has **high** baseline BP (unbalanced, as in an observational study).
- The change scores (post − baseline) have the **same pattern in both groups** (e.g. 10, 10, 5, 5, …).
- Test for a treatment effect with post-only, change score and ANCOVA.

### Solution
**Step 1: Fit the three models.**

| Approach | Model df | Treatment p-value |
|---|---|---|
| Post-only | 1 (treatment) | — |
| Change score | 1 (treatment) | **p = 1.0**, no difference at all |
| ANCOVA | 2 (treatment + covariate) | **p ≈ 0**, a huge effect |

The same data give opposite conclusions. Both approaches are widely used, so this matters.

**Step 2: See why with the two models side by side.**
- ANCOVA: Y_post = μ + γ₁·Trt + γ₂·Y_base + ε, and **γ₂ is estimated** from the data.
- Change score: (Y_post − Y_base) = μ + γ₁·Trt + ε, which is ANCOVA with **γ₂ fixed at 1**. Knowing the coefficient lets you move baseline to the left-hand side.
- The two treatment estimates are:
  - Change score: (ȳ_T − ȳ_C) − **1**·(x̄_T − x̄_C)
  - ANCOVA: (ȳ_T − ȳ_C) − **γ̂₂**·(x̄_T − x̄_C)
  - Difference = **(1 − γ̂₂)(x̄_T − x̄_C)**.
- They disagree when **both** the baselines differ between groups **and** the estimated slope is away from 1. In the lecture example γ̂₂ ≈ **0.5**.

**Step 3: A numeric illustration** *(made-up numbers, not the lecture data).*
- Suppose the mean change is the same in both groups, so the change-score effect = **0**.
- Then ȳ_T − ȳ_C = x̄_T − x̄_C. Say the treatment baseline is 30 lower: x̄_T − x̄_C = −30.
- ANCOVA effect = −30 − 0.5(−30) = **−15**, a large apparent benefit of treatment.

**Answer:** the methods target **different adjusted comparisons**. Don't pick whichever gives the smaller p-value.

### The assumptions behind each
- **Change score:** the change must be comparable across groups (patients would have changed equally without treatment). Baseline-dependent trajectories, such as regression to the mean, violate this.
- **ANCOVA:** **conditional exchangeability**, i.e. groups are comparable once baseline is held fixed.
- **Neither removes unmeasured confounding.** In observational studies these assumptions can't be checked, so be conservative with causal claims.
- **In a randomized trial,** baseline is independent of treatment in expectation and both are unbiased. Chance imbalance still happens, especially with small n.
  - ANCOVA usually gives **better precision** when baseline predicts the outcome strongly.

## Worked example 3: Simpson's paradox (Jeter vs. Justice batting averages)
**Problem:** who is the better hitter?

| | 1995 | 1996 | Combined |
|---|---|---|---|
| Derek Jeter | 12/48 = **.250** | 183/582 = **.314** | 195/630 = **.310** |
| David Justice | 104/411 = **.253** | 45/140 = **.321** | 149/551 = **.270** |

*(The transcript says 451 at-bats for Justice in 1995. 104/411 is the figure that gives .253.)*

### Solution
1. **By season:** Justice is better in **both** years.
2. **Combined:** Jeter is much better (.310 vs. .270).
3. **Why:** the **weights (sample sizes) differ**.
   - Most of Jeter's at-bats come from his strong year (1996, 582 AB).
   - Most of Justice's come from his weaker year (1995, 411 AB).
   - The combined average is a weighted average of the seasons, with very different weights.

**Answer:** **Simpson's paradox** is when an aggregated association differs from, or reverses, the within-subgroup associations.

### Graphical version (no sample-size imbalance needed)
- Overall correlation between X and Y is **r = −0.74** (strongly negative).
- Within each year (years 1–5), r is about **+0.7 to +0.8** (strongly positive).
- The reversal is driven by a **confounder** (year) that is left out of the overall analysis.
- **What to report:** the association **adjusted for or stratified by** the confounder. The pooled −0.74 alone is misleading.
- Other classic examples: treatment outcomes by risk stratum, admissions by department.

## ANCOVA vs. RCBD
| | RCBD | ANCOVA |
|---|---|---|
| Adjusts for | A **categorical** blocking factor (e.g. sex) | A **quantitative** covariate (e.g. baseline BP) |
| Effect | Removes block-to-block variation | Removes the variation explained by x |

- Both reduce unexplained variation when the variable is informative.
- Categorizing a continuous covariate to use it as a block **loses information**, so keep it continuous.
- The two can be combined: ANCOVA can supplement blocking.

## Power and ANCOVA
- With a common slope, the residual variance becomes about **σ²(1 − ρ²)**, where ρ = corr(X, Y) *(power slides; see 11-9)*. The stronger ρ is, the bigger the gain.
- SAS sensitivity analysis: `PROC GLMPOWER … ncovariates=1 corrxy=.2 .4 .6`.
- **Instructor's advice: leave the covariate out of the power calculation** unless budget forces it.
  - You don't know ρ, and guessing it too high **overstates power** (so the sample size is too small).
  - Planning without it is conservative. Adding the covariate at analysis is then a bonus gain in power.

## Assumptions and diagnostics
1. A **linear** covariate–outcome relationship.
2. A **common slope**. If not, include the treatment × covariate interaction.
3. Independent experimental units, and a correct error structure (constant variance, no covariance).
4. Check the residuals for constant variance and normality, and look for influential observations. Save the residuals and predicted values after fitting.
5. **Missing covariates or outcomes need explicit handling**, e.g. imputation.

## Worked example 4: plant growth ANCOVA in SAS (synthetic data)
**Problem:**
- 3 treatments (A, B, C), 5 plants each (N = 15).
- Y = final height (post-baseline). X = initial height (covariate).

### Solution
**Step 1: Descriptives by treatment.**
- A and B have similar final heights but very **different initial heights**.
- A and C have similar initial heights but very **different final heights**.
- A's SD is about **twice** C's. With n = 5 per group, nothing here is conclusive.

**Step 2: Plot Y vs. X by group.**
- Shorter seedlings grew more. The trend is the same within each group.
- Overall corr(initial, final) = **−0.74**, a strong negative association.

**Step 3: Common-slope model** (`model height = trt initheight;`, three parallel lines).
- Treatment and covariate are both highly significant.
- **All three pairwise comparisons are significant, even with Tukey adjustment.**

**Step 4: Add the interaction** (`model height = trt initheight trt*initheight;`).
- R² is very high. In real designed experiments an R² of 0.3–0.4 already counts as a strong signal.
- Type III: **the interaction is not significant, and the treatment effect is now not significant either**.
- Pairwise: A vs. B and A vs. C are still significant, but **B vs. C is not**.
- Error df drop from 15 − 4 = **11** (common slope) to 15 − 6 = **9** (interaction).
- *Recall the centering lesson:* in an interaction model the Type III treatment test is evaluated at x = 0, so check that initial height was centered before reading it.

**Step 5: How to report it.**
- In principle, a non-significant interaction means you drop it and go back to the common-slope model. But the conclusion flips depending on that choice.
- Instructor's report:
  - Call the result **inconclusive**. Don't claim a highly significant treatment effect.
  - Note the tiny sample (5 per group, few error df).
  - Check constant variance and the other diagnostics, and consider a **non-parametric** analysis if normality is doubtful.

**Answer:** with small samples, one or two influential points can flip the conclusion. Be cautious, and plan a larger sample if you can.

## Course logistics
- Project presentations follow. Claim your data set (don't reuse another group's). You may move your presentation to Monday.
- Next lecture (12-2) covers fractional factorial designs, which are used for **compound screening** in clinical development.


# DOE 12-2: Fractional Factorial Designs, Confounding with Blocks, and Aliasing

*Source: lecture transcript (no slide deck for this lecture is in the library).*

## Final exam preview
- **Identify the right design** from a description (e.g. crossover vs. split-plot). This is the most important consulting skill.
- **Identify the experimental unit.** Without it you can't randomize.
- **Write the design model.**
- **Choose the correct analysis.** You'll get two outputs (e.g. a two-way ANOVA vs. a crossover analysis) and must pick the right one, then read the answer from it (e.g. is there a treatment A effect?). No code writing.
- **A fractional factorial question:** choose the confounding factors, assign the treatment combinations to blocks, and say which effects are aliased.
- 3–4 straightforward questions. A guideline announcement comes this weekend.
- Presentations next week (Monday and Wednesday, both on Zoom): **12 minutes maximum**.

## Key concepts
- **Why fractions:** a 2ᵏ full factorial (k factors, 2 levels each) needs 2ᵏ runs for a single replicate.
  - k = 4 needs 16 runs. k = 8 needs **256**.
  - A 1/8 fraction of the 2⁸ needs only **32**.
  - Used to **screen** many candidate compounds efficiently. The price is that some effects can no longer be estimated, and you must know which ones.
- **Notation: 2ᵏ⁻ᵖ_R**
  - k = number of factors. p = number of **generators** (independently chosen confounded effects). Don't just subtract them: they mean different things.
  - Runs = 2ᵏ⁻ᵖ. Fraction = 1/2ᵖ. Example: 2⁴⁻² has 4 runs, a ¼ fraction.
  - Subscript R = **resolution**, written as a Roman numeral (III, IV, V). The transcript says "Greek letters".
  - Some texts write q instead of p. It means the same thing.
- **The same algebra serves two purposes:**
  - **Fractional factorial:** run only **one** of the 2ᵖ pieces.
  - **Confounding in blocks:** run **all** 2ᵖ pieces as separate blocks of size 2ᵏ⁻ᵖ, which together make one complete replicate.
  - Example: 2³⁻¹ gives 2 blocks of 4. 2⁴⁻² gives 4 blocks of 4.
- **Coding:** use **−1 / +1** (0/1 or ±0.5 are also possible, but the SAS code assumes ±1).
  - With ±1 coding, **effect = 2 × regression coefficient** (high − low spans 2 units).
- **Interaction columns** are the elementwise products of the main-effect columns, e.g. AB = A × B.
- **Squares cancel:** A² = B² = I (identity, all +1), because (±1)² = 1.
- **Number of confounded effects:** p generators → 2ᵖ − 1 confounded effects (the generators plus all their products, the **generalized interactions**).
  - p = 1: 1 effect.
  - p = 2: 3 effects (G₁, G₂ and G₁G₂).
- **Choosing what to confound:** **sacrifice the highest-order interactions and protect main effects, then two-factor interactions.** Always check the generalized interaction too, because it may be a low-order effect.
- **Alias:** two effects whose contrast columns are identical (or exact negatives) in the runs you observe, so they **cannot be separated**. Find aliases by **multiplying an effect by the defining word** (squares cancel).
- **Resolution** (= length of the shortest word in the defining relation):

| Resolution | Main effects aliased with | 2-factor interactions aliased with | Verdict |
|---|---|---|---|
| II | Other **main effects** | — | Avoid: can't even test main effects |
| III | 2-factor interactions | Main effects | Main effects are clear of each other |
| IV | 3-factor interactions | Other 2-factor interactions | Already quite good |
| V | 4-factor interactions | 3-factor interactions | Better, but needs more runs |

- Interpreting an aliased effect requires the assumption that **higher-order interactions are negligible**. Then a significant "A" is credited to A, not to its 3-way alias.

## Building the sign (contrast) table
You must be able to build this table, because everything else follows from it.
1. List the runs in **standard order**: (1), a, b, ab, c, ac, bc, abc, then d, ad, … for a 4th factor.
   - A lowercase letter means that factor is at its high level. (1) = all low.
2. **Main-effect columns:** **+ if the run label contains that letter, − if not.** The instructor phrases this as "remove the letter: nothing left → +, letter still there → −".
   - Shortcut pattern in standard order: A alternates − +, B goes − − + +, C goes in fours, D in eights.
   - Only use the shortcut if the rows really are in standard order.
3. **Interaction columns:** multiply the main-effect columns.

**2³ sign table:**

| Run | A | B | C | AB | AC | BC | ABC |
|---|---|---|---|---|---|---|---|
| (1) | − | − | − | + | + | + | − |
| a | + | − | − | − | − | + | + |
| b | − | + | − | − | + | − | + |
| ab | + | + | − | + | − | − | − |
| c | − | − | + | + | − | − | + |
| ac | + | − | + | − | + | − | − |
| bc | − | + | + | − | − | + | − |
| abc | + | + | + | + | + | + | + |

## Worked example 1: 2³ in two blocks of 4 (2³⁻¹), confounding ABC
**Problem:** three factors A, B, C, with blocks of size 4. Which effect should be confounded with blocks, and which runs go in each block?

### Solution
**Step 1: Choose the confounded effect.**
- The effects are A, B, C, AB, AC, BC and ABC.
- Sacrifice the highest order: **ABC**. Only one is needed, since p = 1.

**Step 2: Split the runs on the sign of the ABC column.**

| Block | ABC sign | Runs |
|---|---|---|
| 1 | + | **a, b, c, abc** |
| 2 | − | **(1), ab, ac, bc** |

**Step 3: Check what is still estimable.**
- ABC is all + in block 1 and all − in block 2, so it is **confounded with blocks**.
- Every other column has **two + and two −** within each block, so the block effect cancels.

**Step 4: Aliases if only one block is run** (defining relation I = ABC).
- A·ABC = A²BC = **BC**, so A = BC.
- B = AC and C = AB.
- This is **resolution III**: main effects are aliased with 2-factor interactions.

**Answer:** blocks {a, b, c, abc} and {(1), ab, ac, bc}. Everything except ABC can be estimated from the two blocks together.

## Worked example 2: 2⁴ in four blocks of 4 (2⁴⁻²)
**Problem:** four factors A, B, C, D in blocks of size 4, so p = 2 generators are needed. Choose them and assign the 16 runs.

### Solution
**Step 1: Choose two generators, and check their product.**

| Generators G₁, G₂ | Product G₁G₂ | Effects lost | Verdict |
|---|---|---|---|
| ABCD, BCD | AB²C²D² = **A** | ABCD, BCD, **A** | Bad: a main effect is lost |
| ABC, BCD | AB²C²D = **AD** | ABC, BCD, AD | OK |
| **ABC, ABD** (lecture choice) | A²B²CD = **CD** | **ABC, ABD, CD** | OK |

Picking the two highest-order words isn't automatically best. **Always compute the product.**

**Step 2: Assign runs by the signs of ABC and ABD.** In each of the four sign combinations, 4 runs go in one block.

| Block | ABC | ABD | Runs |
|---|---|---|---|
| 1 | + | + | **a, b, cd, abcd** |
| 2 | + | − | **c, ad, bd, abc** |
| 3 | − | + | **d, ac, bc, abd** |
| 4 | − | − | **(1), ab, acd, bcd** |

- In words, block 1 contains:
  - A high with B, C, D low.
  - B high with A, C, D low.
  - C and D high with A, B low.
  - Everything high.

**Step 3: Verify.**
- **CD** is constant within each block (+ in blocks 1 and 4, − in blocks 2 and 3), so it is confounded with blocks too.
- Every main effect and every other 2-factor interaction has two + and two − in each block. For example, A in block 1: a +, b −, cd −, abcd +.

**Answer:**
- A, B, C, D, AB, AC, AD, BC, BD, the remaining 3-way interactions and ABCD are **not** confounded with blocks.
- **ABC, ABD and CD are confounded** with blocks and can't be tested.
- If the CD interaction matters to you, choose different generators (e.g. ABC and BCD, which lose AD instead).

*Caution:* this is fine as a **blocking** scheme for a full replicate. If you ran only **one** of these blocks as a 2⁴⁻² fraction, the defining relation I = ABC = ABD = CD contains a 2-letter word, so it is **resolution II** (C aliased with D). With only 4 runs and 4 factors, that can't be avoided.

## Worked example 3: aliases in a 2⁴⁻¹ with I = ABCD
**Problem:** a half fraction of 2⁴ (8 runs) using ABCD as the generator. List the aliases and give the resolution.

### Solution
1. **Main effects:**
   - A·ABCD = **BCD**
   - B = **ACD**
   - C = **ABD**
   - D = **ABC**
2. **Two-factor interactions:**
   - AB·ABCD = **CD**
   - AC = **BD**
   - AD = **BC**
3. **Resolution:**
   - Main effects are aliased only with 3-factor interactions.
   - Two-factor interactions are aliased with other two-factor interactions.
   - The defining word ABCD has length 4.

**Answer:** **resolution IV**. If 3-factor interactions are negligible, a significant "A" is attributed to A. AB and CD still can't be separated.

## Worked example 4: analyzing a blocked 2³ in SAS (3 replicates)
**Problem:**
- 2³ factorial, run as 2 blocks of 4 with ABC confounded, **replicated 3 times**: 24 observations and 6 blocks.
- Outcome = reduction (larger is better).

### Solution
**Step 1: Descriptives and plots.**
- **abc (all factors high) gives the largest reduction.**
- Plot by each factor's high vs. low level, by block and by replicate. There is no obvious block or replicate effect.

**Step 2: Analyze each replicate separately?** This doesn't work.
- Each replicate has 8 runs, and the intercept, block and effects use **all the df**.
- **No error df** remain, so there are no F tests.
- Dropping some interactions would free df, but that isn't the preferred route.

**Step 3: Combined analysis.**
- Code A, B, C as numeric **−1/+1** and keep them **out of `CLASS`**. In this setting they are treated as continuous, unlike in ordinary ANOVA.
- Put `rep` and `block` in `CLASS`, with **blocks nested within replicates**: `model y = rep block(rep) A B C A*B A*C B*C A*B*C;`.
- Degrees of freedom:

| Source | df |
|---|---|
| Replicates | 2 |
| Blocks(rep) | 3 |
| A, B, C, AB, AC, BC | 6 (1 each) |
| ABC | 0 (confounded with blocks) |
| Error | 12 |
| Total | 23 |

- **Effects = 2 × coefficients** under ±1 coding. Use a coefficient of 2 in the `ESTIMATE` statements.

**Step 4: Interpret.**
- All main effects and two-factor interactions are tested against the error term.
- **ABC is not interpretable.** It was confounded with blocks in **every** replicate (complete confounding), so a "significant" ABC could just be a block effect.
- *Note:* with **partial confounding** (a different effect confounded in each replicate, e.g. ABC in rep 1, AB in rep 2 …), every effect can be estimated from the replicates where it isn't confounded.

**Answer:** fit replicate and block(replicate) with numeric ±1 factors. Report effects as 2 × coefficient, and never interpret an effect that is confounded with blocks.

## Exam checklist
1. Build the **sign table** for the factors.
2. Choose generators. Add **one column per generator**, and include the generalized interaction(s).
3. **Assign runs to blocks:**
   - One generator: 2 blocks (+ and −).
   - Two generators: 4 blocks (++, +−, −+, −−).
4. List what is **confounded with blocks** and what is still testable.
5. Find **aliases** (multiply by the defining words) and state the **resolution**. Aim to keep main effects and two-factor interactions estimable.
