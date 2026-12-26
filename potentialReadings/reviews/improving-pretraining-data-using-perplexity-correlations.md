# Improving Pretraining Data Using Perplexity Correlations

Tristan Thrush, Christopher Potts, Tatsunori Hashimoto (Stanford). arXiv 2024 (v1), 2025 (v2, read here); published at ICLR 2025. https://arxiv.org/abs/2409.05816. Week 5. Proposed role: optional.

## Reading record

- Source: arXiv PDF v2, 35 pages, text extracted with pdftotext -layout.
- Read: all main text (pp. 1-10) and all appendices A-O (pp. 16-35). I read the proofs in B, C and D but did not check each step, and some fractions extracted badly.
- Figures: viewed as images for Table 1 and Figures 2, 3, 4, 6 and 7. Figures 1, 5, 8, 9, 10 and 11 were read through captions and text.
- Not read: reference list; the linked pip package; the v1 preregistration text itself.

## Reading notes

- **Introduction (pp. 1-2).** Every public LLM gives two observable things: a loss on any text and a score on any benchmark. Domains whose loss correlates with benchmark performance across models are kept for pretraining. No new LLM is trained to choose the data.
- **Problem setting (Section 3, pp. 3-4).** Single-index model: y_i = f(<theta*, x_i> + eps_i), where y_i is benchmark error for model i, x_i is its vector of domain losses and f is monotone. Proposition 1: if theta* is non-negative, minimising pretraining loss under sampling proportional to theta* minimises expected benchmark error.
- **Algorithm (Section 4.1, pp. 4-5).** gamma_j is the sum over model pairs of sign(y_k - y_l) times the rank difference of their losses on domain j. Domains are taken in decreasing order of gamma until the token budget is spent. A fastText classifier is then trained on kept versus dropped domains so that single pages can be scored.
- **Theory (Section 4.2, pp. 5-7).** Assumes x_i ~ N(0, I). Theorem 1: the expected statistic is (2/pi) arcsin(theta* / (2 sqrt(1 + sigma^2))), so ranks of gamma match ranks of theta*. Theorem 2: under a simplex constraint with token caps, the greedy choice solves the linear program.
- **Data (Section 5, p. 7).** N = 90 models from the Open LLM Leaderboard, D = 9,841 domains from RedPajama V2, eight benchmarks.
- **Initial experiments (Section 5.1, p. 8; Table 1).** 160M-parameter models, 3.2B tokens. Average rank over eight tasks: this method 1.750, handcrafted fastText with manual language filter 1.375, fastText without filter 3.250, uniform sampling 3.750, DSIR 4.500.
- **Preregistered experiments (Section 5.2, pp. 9-10; Figure 3; Appendix N).** Up to 1.4B parameters on DataComp-LM pools. From the raw pool the method beats both the handcrafted filter and no filter. From the pre-filtered pool, "we did not see a benefit".
- **Rank prediction (Section 5.3, pp. 9-10; Figure 6, p. 32).** Held-out R^2 is high, for example 89.1 +/- 3.6 on ARC Easy. Average loss alone gives 86.1 +/- 4.5. "No individual comparison is significant"; the overall p = 0.035 comes from winning 7 of 8 tasks.
- **Appendix E (p. 28).** Ordinal regression, ridge and the lasso were tried and did worse or needed heavy tuning.
- **Appendix K (p. 33).** The spike near 6.7B parameters in the 90 models comes from "a large number of partially trained Pythia checkpoints from the same training run".
- **Appendix L (pp. 30-34).** The loss matrix has a few dominant principal components: language and average entropy across domains; model families cluster.
- **Appendix N (pp. 32-35).** Deviations from the preregistration are stated: own training and evaluation code instead of DCLM's, and a 10% subsample for disk reasons.
- **Appendix O (p. 35).** Top domains for ARC Easy include an optometry practice, several children's hospitals and an animal hospital.

## Reviews

These reviews are simulated. No real statistician wrote them.

### Reviewer 1: Biostatistician

**Summary.** An observational screen of 9,841 predictors on 90 units, followed by randomised-style experiments that test the resulting policy. The second part is what makes me take the first part seriously.

**Strengths**
- The scaling experiments were preregistered through arXiv v1, and Appendix N lists the deviations from plan. I have not seen this elsewhere in the reading list.
- A null is reported and explained: no gain from the pre-filtered pool, where correlations only run from .23 to .33 (Figure 3).
- Figure 6 gives bootstrap intervals and says plainly that no single comparison is significant.

**Weaknesses**
- The p = 0.035 is a sign test on 8 benchmarks. Five of them are LAMBADA or translations of it, so they are not independent.
- "Significantly outperforms" (p. 8) rests on average ranks (Table 1) with no test or replicate runs reported next to it.
- Figure 3 shows single curves, with no seed-to-seed spread.

**Questions for the authors.** How stable is the set of chosen domains under resampling of the 90 models?

**What I gained.** A model for how to test a data selection rule: screen on observational data, then run a held-out experiment.

**What I still did not understand.** What one unit of "DCLM Core" performance means in practice.

**Scores.** Quality 3, Clarity 3, Significance 3, Value to this group 4, Overall 5, Confidence 4.

### Reviewer 2: Psychometrician

**Summary.** The loss matrix is a persons-by-items table with LLMs as persons. It has one strong general factor, and the paper mostly works around it.

**Strengths**
- Appendix L does the principal components analysis and reports what the first two components mean.
- The authors disclose that average loss alone nearly matches their estimator (Figure 6). That is honest.

**Weaknesses**
- A dominant general factor means every domain correlates with every benchmark. gamma_j then measures loading on general model ability, not what domain j teaches.
- The top ARC Easy domains are eye clinics and hospitals (p. 35). The authors list them without comment. As evidence that the score measures educational value, this has poor face validity.
- theta* is described both as a regression weight and as a marginal correlation (pp. 3-4). These are different constructs once predictors are correlated.

**Questions for the authors.** What happens if you remove the first component from X before computing gamma?

**What I gained.** A new and natural use of a persons-by-items matrix.

**What I still did not understand.** Why selecting on what looks like noise around a general factor works as well as it does.

**Scores.** Quality 2, Clarity 3, Significance 3, Value to this group 3, Overall 3, Confidence 4.

### Reviewer 3: Ecologist

**Summary.** The authors treat public models as a natural experiment. The sample is convenient and clustered, and they check the result out of sample.

**Strengths**
- It uses the diversity of existing models as information, as we use natural gradients when we cannot manipulate.
- It reports where it fails: models trained on unusual data, such as Phi, are predicted poorly (p. 10).
- Extrapolation is stated: most models are far larger than the 160M test scale (p. 8).

**Weaknesses**
- The 90 models are not 90 replicates. Families share data and code, and one spike is checkpoints of a single Pythia run (p. 33). No correction for this clustering is described.
- Units are web domains with 25 sampled pages each (p. 28). Large, mixed domains will be measured badly.
- Nothing is said about whose text is removed, apart from language shares (Figure 7).

**Questions for the authors.** What is the effective number of independent models?

**What I gained.** Confidence that observational methods have a place in this field, with the usual warnings.

**What I still did not understand.** Whether the result would change with this year's leaderboard.

**Scores.** Quality 3, Clarity 3, Significance 3, Value to this group 4, Overall 4, Confidence 4.

### Reviewer 4: Computational Bayesian

**Summary.** The clearest statistical paper on data selection I have read here. It has a stated model, estimator, theorem and code. The theorem's key assumption is false for this data, and the authors do not say so loudly enough.

**Strengths**
- Algorithm 1 (p. 16) is about ten lines and has no tuning parameters.
- The greedy selection step is derived as the solution of a linear program (Theorem 2), so the heuristic has an objective.
- Appendix E lists what did not work and why. That saved me from proposing the lasso.

**Weaknesses**
- Theorem 1 needs x ~ N(0, I). Appendix L shows a few principal components dominate the domain covariance. With correlated x, the pairwise statistic targets Sigma theta*, not theta*, so its ranking need not match.
- Proposition 1 needs all theta* to be non-negative and takes the set of reachable loss vectors X as fixed. The caps in Theorem 2 then remove the guarantee that the chosen mixture is the good one.
- D is about 100 times N, and no uncertainty in gamma reaches the selection step.

**Questions for the authors.** Would a hierarchical model with model-family effects and a latent ability factor change the ranking?

**What I gained.** A regression formulation I could extend with my own tools.

**What I still did not understand.** Why the classifier trained on the selection does better than the selection itself.

**Scores.** Quality 3, Clarity 4, Significance 4, Value to this group 4, Overall 5, Confidence 5.

### Reviewer 5: First-year PhD student

**Summary.** The idea on page 2 is easy and memorable. The theory section is not for me, and the results are hard to read.

**Strengths**
- Figure 1 gives the whole method in one picture.
- The formula for gamma is explained in one plain sentence (p. 4).

**Weaknesses**
- "Single-index model", "U-statistic", "moment-matching" and "Gaussian mean width" (pp. 3-6) appear with little or no explanation. I could follow the first one only.
- Proposition 1 took me an hour. The arg min is over models x, but the text talks about choosing data.
- Figure 2 is a table of about 200 tiny numbers where some columns are better high and others better low.
- fastText, DSIR and DCLM are assumed. I had not met any of them.

**Questions for the authors.** Can you show a toy case with three domains and five models?

**What I gained.** I now know that loss on ordinary text predicts test scores very well.

**What I still did not understand.** Why selecting correlated domains should cause better scores.

**Scores.** Quality 3, Clarity 2, Significance 3, Value to this group 2, Overall 2, Confidence 3.

## Synthesis

**Pros**
- It states data selection as a statistical estimation problem with a model, estimator and theory.
- Preregistration, a reported null and disclosed baselines.
- The limits (clustered units, correlated predictors, large D and small N) are ones this group is trained to discuss.

**Cons**
- The independence assumption behind Theorem 1 conflicts with the authors' own Appendix L.
- Average loss is almost as good a predictor, so it is unclear what the correlations add for prediction.
- No gain on data that have already been cleaned.
- Heavy notation for less mathematical members.

**Where the reviewers disagree.** Reviewers 1 and 4 (5) reward the formal model and the preregistered test. Reviewer 2 (3) thinks gamma mostly measures a general factor. Reviewer 5 (2) could not follow Section 4.2. Reviewer 3 (4) accepts the design but wants clustering handled.

**Prerequisites not covered in weeks 1-4.** What a quality classifier is (read the week 5 main paper first); single-index models; rank correlation as a U-statistic; the benchmarks named.

**Exact sections to assign.** Sections 1, 3 and 4.1 (pp. 1-5); Section 5 (pp. 7-10); Figure 6 with Appendix I (pp. 30, 32); Appendices L, N and O. Section 4.2 and Appendix B for those who want the estimator.

**Open problem.** How should data be valued from observational comparisons across models that share ancestry and differ mainly in overall ability?

**Discussion question.** You have losses for 90 related models on 9,841 domains and one benchmark score each. Write down the hierarchical model you would fit. What would its posterior tell you that gamma does not?
