# Removing Noise, not Finding Gold: Quality Filtering for Large-Scale Pretraining

Thiziri Nait Saada, Louis Bethune, Michal Klein, David Grangier, Marco Cuturi, Pierre Ablin (Apple, Oxford). arXiv preprint; I read v4, dated 24 June 2026. The PDF names no venue. https://arxiv.org/abs/2510.00866. Week 5. Proposed role: main.

## Reading record

- Source: arXiv PDF, 21 pages, text extracted with pdftotext -layout.
- Read: all main text (pp. 1-12) and all appendices A-F (pp. 15-21).
- Figures: viewed as images on pp. 4, 7, 8, 10, 16 and 20 (Figures 2, 5, 6, 7, 9, 11, 12, 21). Figures 3, 4, 10, 13-20 and 22 were read through captions and text only.
- Not read: reference list. No code link was found in the text.
- Values marked "about" were read off plots by eye.

## Reading notes

- **Introduction (pp. 1-2).** Classifier-based Quality Filtering (CQF) trains a classifier to separate a small high-quality set (HQ) from a crawl (LQ), then keeps the top k% of the crawl by score. The paper asks whether this works by imitating HQ. It says no.
- **Method (Section 2, pp. 3-4).** LQ is RedPajama-V2 (32T tokens). Embeddings are sBert (384 dimensions), the classifier is L2-regularised logistic regression with n documents per class. Table 1 lists the HQ sets, from ARC Easy (2.25k documents) to openwebmath (6.3M). k is always large enough that no data are repeated (p. 4).
- **CQF improves evaluations (Section 3, p. 5; Figure 2).** 350M-parameter models. With OpenOrca as HQ, ARC-Easy accuracy rises from about 45% at k = 100% to about 57% at k = 1%. With openwebmath it peaks near k = 10% and then falls.
- **CQF does not imitate HQ (Section 4, pp. 5-7).** If the classifier is Bayes-optimal, the score is increasing in r(x) = p_HQ(x)/p_LQ(x). Loss on the HQ set is U-shaped in k for all HQ sets except ARC-Easy (Figure 2, bottom row). [Corrected by verifier: the review omitted the ARC-Easy exception, which section 4.1 states. By eye, the U shape is clear for OpenOrca and KnowledgePile and slight for OH+ELI5 and openwebmath.] Equation 4.1: p_CQF(x) = w(x) p_HQ(x), with w(x) proportional to 1{r(x) >= tau}/r(x).
- **Implicit filtering (Section 4.2, pp. 6-7; Figure 5).** The KnowledgePile HQ set is split into score deciles. Loss falls steadily with stricter k on the top decile and rises sharply on the bottom decile. Fine-tuning a 1.3B model on the top decile helps ARC-Easy, while the full set does not (Figure 6).
- **CQF versus importance sampling (Section 5, p. 8; Figure 7).** CRISP gives lower HQ loss. It also gives better accuracy when HQ is the test task (ARC-Easy), but worse when HQ is OpenOrca.
- **CQF versus more HQ data (Section 6, pp. 8-9; Figure 8).** The "unlimited" HQ set is the top 20% of the crawl scored against OpenOrca: 50.1%. Refiltering with that set as HQ and keeping 1%: 53.8%.
- **Data-conditioning (Section 7, pp. 9-11).** D_clean is better conditioned than D_dirty if training on clean gives lower loss on dirty (Eq. 7.2), for a given algorithm and number of samples. Randomly permuting tokens gives roughly this ordering; CQF buckets do not (Figure 9). Chinchilla scaling laws are fitted for each train/test pair, and the ordering changes little with scale (Figure 10).
- **Recommendations (p. 12).** "The primary value of quality filtering is removing bad data at scale, not carving out a tiny 'golden' subset."
- **Appendix B (p. 15).** On the best k versus compute: "we observe no clear trend once the noise level is accounted for".
- **Appendix C (pp. 15-18).** With OpenOrca, the classifier uses document length as a proxy for quality. The effect survives dropping short HQ documents and disappears only when negatives are matched on length (Figure 13).
- **Appendix D (pp. 18-19).** No HQ set wins on every benchmark.
- **Appendix E-F (p. 20).** Edges are drawn when the loss gain exceeds the standard deviation. Models are 125M, 350M and 1.3B; training lengths are 8B, 8B and 120B tokens.

## Reviews

These reviews are simulated. No real statistician wrote them.

### Reviewer 1: Biostatistician

**Summary.** Good dose-response experiments on filtering strength, followed by a headline claim that its own experiment does not test. I would use it to teach critical reading, not to learn a settled result.

**Strengths**
- The dose (k) is varied across seven or so levels and five HQ sets (Figure 2), with token budget held fixed so scarcity is not a confounder (p. 4).
- Figure 5 is a proper subgroup analysis: the U-shape is an average over deciles that move in opposite directions.

**Weaknesses**
- Section 6 claims training on CQF data beats training on HQ data. The "HQ" arm is itself the top 20% of the crawl, and the other arm is a 1% cut. The arms differ in filtering strength, so the comparison is confounded.
- Figure 2 shows one-pass filtering against OpenOrca at k = 1% reaching about 57%, higher than the 53.8% offered as the win. The paper does not mention this.
- Figures 2, 5, 7 and 8 have no error bars. "Averaged across 3 runs" appears only for Figure 14 (p. 15).
- Figure 6 reports the best performance during fine-tuning and omits bars where there was no gain. That is outcome selection twice.

**Questions for the authors.** What does a direct 1% cut score in the Section 6 setup? What is the between-seed standard deviation on ARC-Easy?

**What I gained.** A clear view of what a filtering experiment looks like and where it can go wrong.

**What I still did not understand.** Whether a 4-point gap on ARC-Easy is large relative to run-to-run noise.

**Scores.** Quality 2, Clarity 3, Significance 3, Value to this group 3, Overall 3, Confidence 4.

### Reviewer 2: Psychometrician

**Summary.** The paper asks what a "quality score" measures. The answer is contrast with a reference group, plus some nuisance variables. This is a construct validity study, and I liked it.

**Strengths**
- Appendix C finds document length driving the score (Figure 13) and tests two fixes. This is a differential functioning analysis under another name.
- Appendix D states that "quality is not a universal property" (p. 19) and backs it with five benchmarks.
- It offers a competing definition of quality (Eq. 7.2) that can fail, and then shows CQF failing it.

**Weaknesses**
- The new definition depends on the learning rule and the sample size n. It is a property of a training run, not of a dataset.
- By Eq. 7.2, a set of easy, narrow documents could count as "better" for the wrong reason. The validity of the permutation scale as a stand-in for real quality is assumed.
- "Aligned with ARC-Easy" is judged by distances between centroids in sBert space (Figure 5, right). sBert is also the input to the classifier, so the two measures are not independent.

**Questions for the authors.** Does the ordering survive a different embedding model?

**What I gained.** Language for telling my colleagues that "high quality" is a label for similarity to a chosen reference.

**What I still did not understand.** How often practitioners check for nuisance features such as length.

**Scores.** Quality 3, Clarity 3, Significance 3, Value to this group 4, Overall 5, Confidence 4.

### Reviewer 3: Ecologist

**Summary.** This is a presence-background model used as a sampling rule. The authors show that thresholding the ratio changes the population you end up with, which is a familiar trap in species distribution work.

**Strengths**
- It asks the question I care about: what population does the filtered sample represent? Figure 2 shows loss on the original crawl rising steadily as filtering tightens.
- The openwebmath result (accuracy peaks, then falls) shows that over-selection is possible.
- It reports a null: Appendix B finds no clear trend in the best k with compute, and says so.

**Weaknesses**
- The crawl is already a sample from the web. How RedPajama-V2 was collected and pre-filtered is not discussed.
- Nearly all evaluation is on ARC-Easy, with models of 350M parameters. MMLU is near chance (base 25%, Figure 6), so it carries little information.
- The heading of Appendix B ("Optimal thresholds vary with compute") and the caption of Figure 11 say the opposite of its text.

**Questions for the authors.** Which kinds of documents, dialects or topics disappear at k = 1%?

**What I gained.** A direct bridge from selection bias to pretraining data. I could lead this session.

**What I still did not understand.** Whether removing the bottom 20% would give most of the benefit, as the title implies.

**Scores.** Quality 3, Clarity 3, Significance 4, Value to this group 4, Overall 5, Confidence 4.

### Reviewer 4: Computational Bayesian

**Summary.** The method fits in three lines and the density-ratio framing is right. The theory built on it is loose, and in one place it points the wrong way.

**Strengths**
- The CQF recipe is complete: embedding, penalised logistic regression, empirical CDF, threshold (p. 4).
- Fitting a five-parameter scaling law to every train/test pair (p. 11) is a sensible use of week 4 material.

**Weaknesses**
- Equation 4.1 is only the crawl density truncated to r >= tau. Rewriting it as w(x) p_HQ(x) gives weights 1/r above the threshold, so the retained HQ documents closest to the crawl get the most weight. The introduction says CQF "upweights data in the HQ set that are far from the LQ set" (p. 2). Only the truncation does that.
- The paper says importance sampling ranks by p_HQ(x) alone (p. 5). Importance weights for resampling the crawl are p_HQ/p_LQ, the same ratio. The real difference is weighting versus hard truncation.
- Truncation removes support. KL(HQ || CQF) is then infinite for a perfect model whenever HQ has mass below tau, so rising HQ loss at small k is expected, not a paradox.
- The scaling-law fits come with no parameter uncertainty and no fit diagnostics, although Figure 10 extrapolates to N = D = infinity.

**Questions for the authors.** Why not compare against resampling with tempered weights r(x)^a, which connects the two methods?

**What I gained.** A good exercise in density ratios with a real application.

**What I still did not understand.** How well calibrated a logistic regression on sBert features is as an estimate of r(x).

**Scores.** Quality 2, Clarity 2, Significance 3, Value to this group 3, Overall 3, Confidence 5.

### Reviewer 5: First-year PhD student

**Summary.** Twelve pages with one idea per section. I could follow Sections 1 to 6. Section 7 was hard.

**Strengths**
- Figure 1 explains the pipeline without any text.
- Each section title is a claim, so I always knew what was being argued.
- KL divergence and cross-entropy are written out (p. 6), and it links back to the scaling laws of week 4.

**Weaknesses**
- "Bayes-optimal classifier" (p. 5) and the step from score to likelihood ratio needed a second source for me.
- Section 7.1 lost me at "learning rule A and the horizon n" and "perfect minimization oracle" (pp. 9-10). Figure 9 has three matrices with reversed axes, and it took me several readings.
- Benchmarks are named but not described: ARC-Easy, reward-bench, MMLU. I did not know what 57% meant until I found that chance is 25%.
- CRISP is used in Section 5 with only "clustering" as explanation (pp. 3, 8).

**Questions for the authors.** Could you show three documents, one from the top, middle and bottom of the score range?

**What I gained.** I now understand how web text is filtered in practice, and that the recipe is simple.

**What I still did not understand.** What to conclude from Section 7 for someone choosing data.

**Scores.** Quality 3, Clarity 3, Significance 3, Value to this group 4, Overall 4, Confidence 3.

## Synthesis

**Pros**
- It covers the most widely used filtering method and explains it with likelihood ratios, which this group already knows.
- Short, with readable experiments and an honest appendix on nuisance features.
- It contains errors and overclaims that statisticians can find, which makes for a lively session.

**Cons**
- The headline result in Section 6 compares a 20% cut with a 1% cut, and one-pass filtering in Figure 2 appears to do better than both. I could not confirm that the training setups are identical.
- The account of importance sampling is wrong as stated.
- Small models, one main benchmark, almost no uncertainty.
- It covers filtering only. Deduplication and source mixing need other readings.

**Where the reviewers disagree.** Reviewers 2 and 3 (5) value the question and the diagnostic work. Reviewers 1 and 4 (3) think the key experiment and key derivation do not support the claims. Reviewer 5 found it accessible apart from Section 7.

**Prerequisites not covered in weeks 1-4.** Classifier scores as density-ratio estimates; sentence embeddings; what ARC-Easy and MMLU are, with their chance levels; importance resampling.

**Exact sections to assign.** Sections 1-6 (pp. 1-9), Conclusion and Recommendations (pp. 11-12), Appendix C (pp. 15-18). Section 7 is optional. Tell readers to check Section 6 against Figure 2.

**Open problem.** Can "data quality" be defined without reference to a benchmark or a chosen reference corpus?

**Discussion question.** CQF truncates on p_HQ/p_LQ and importance resampling weights by it. Given an estimated ratio, when would you truncate and when would you weight?
