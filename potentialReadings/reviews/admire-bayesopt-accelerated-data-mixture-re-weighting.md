# ADMIRE-BayesOpt: Accelerated Data MIxture RE-weighting for Language Models with Bayesian Optimization
- Authors: Shengzhuang Chen, Xu Ouyang (equal contribution), Michael Arthur Leopold Pearce, Thomas Hartvigsen, Jonathan Richard Schwarz
- Year: 2025 (version read: arXiv v2, 18 August 2025)
- Venue: arXiv preprint in the version read. The scout notes mention a TMLR listing; I did not check it, and a published version may differ.
- Link: https://arxiv.org/abs/2508.11551
- Week 5, proposed role: optional

## Reading record
- Status: read in full.
- Source: arXiv PDF, 25 pages, converted with pdftotext.
- Read: sections 1 to 7 (pages 1 to 16) and all of Appendix A (pages 21 to 25), which is one page of text plus figures.
- Figures: I opened Figures 4, 5 and 7 as images. I did not open Figures 6 and 8 to 11.
- Not read: the reference list; the released code and dataset.

## Reading notes
- **1 Introduction (p. 2-3).** A mixture is a point π on a simplex and y is an evaluation score, so choosing a mixture is regression plus search. Each data point (π, y) is a whole training run.
- **2 Related Work (p. 4-6).** RegMix fits a linear model from π to y; Data Mixing Law an exponential one; DoReMi trains a small proxy model. MFMS-GP (Yen et al. 2025) is concurrent work that also uses multi-fidelity Bayesian optimization.
- **3 Problem Definition (p. 6-7).** Find π* = arg min f(π, m) for a large target model m, within a compute budget. Model size plays the role of "fidelity".
- **4.1 Gaussian Process (p. 7-8).** Kernel = RBF on mixtures (one shared length scale) times a "downsampling" kernel on model size. The latter encodes that larger models do better, with just two parameters. Hyperparameters by maximum marginal likelihood.
- **4.2 Scheduling (p. 8-9).** Expected Improvement for one model size. Max-value Entropy Search per unit cost for several sizes.
- **5 Dataset (p. 9-12).** 460 instruction-tuning runs of Qwen2.5 (256 at 0.5B, 128 at 3B, 76 at 7B), 17 benchmarks, 13,119 GPU hours. Mixtures drawn from a Dirichlet centred on the human-tuned Tülu 3 weights.
- **5.1 (p. 9-10).** The best mixture on average can be near the bottom on one benchmark (HumanEval). Picking by in-distribution benchmarks alone underperforms on the full set.
- **5.2 (p. 10-11, Figure 4).** Length scales read as importance: math data matters for GSM8K. Fewer sources matter at 7B than at 0.5B.
- **6.1 Zero-shot transfer (p. 13-15, Figure 5).** 7B performance reaches 59.19 when tuned on 0.5B models and 59.35 when tuned on 7B. Speed-ups over RegMix range from 2 to 19 times. In the plots the human-chosen mixture is at about 0.591 and the best at about 0.594.
- **6.2 Multi-fidelity (p. 15-16, Figure 7).** On the Pile, 7.73 cost units against 24 (single fidelity) and 45 (best baselines). On Tülu, 5,652 minutes, 4.37 times faster than baselines.
- **Appendix A.1 (p. 21-22).** The acquisition function is optimized over the set of runs already completed. The Pile set has 48 runs at 1B; the Tülu set used has 60 at 7B.
- **Inconsistencies found.** Number of runs: "over 900" (p. 3), 460 (abstract, p. 9), 444 used (p. 22). 7B runs: 76 (p. 12) and 60 (p. 22). Section 3 minimizes an error; section 4 maximizes a score. The text says Data Mixing Laws "fail entirely" on transfer, but in Figure 5b its curve ends above the human-choice line in both transfer panels.

## Reviews
These five reviews are simulated. No real person wrote them.

### Reviewer 1: Biostatistician
**Summary.** A sensible sequential design for expensive experiments, evaluated in a way that hides whether the gains are real.

**Strengths**
- Treating each training run as one costly observation, and planning the next one, is adaptive design. That is a good frame for data mixing.
- They release 460 runs with outcomes on 17 benchmarks.

**Weaknesses**
- The effect is tiny. On the 7B task the human mixture is at about 0.591 and the best at about 0.594 (Figure 5b). No repeated training of one mixture with new seeds is reported, so I cannot tell this from noise.
- "Best mixture" means the largest of 60 noisy values. That is winner's curse. No fresh confirmation run is made.
- The "5 independent runs" repeat the search over the same table of results, not the model training.
- "500% speed-up" is time to reach a noisy maximum.

**Questions for the authors.** What is the between-seed standard deviation of the 7B score for one fixed mixture?

**What I gained.** An excellent example for teaching why the maximum of many noisy scores misleads.

**What I still did not understand.** Why RegMix only appears in the plots after dozens of runs, and how much of the speed-up that explains.

**Scores.** Quality 2, Clarity 3, Significance 2, Value to this group 3, Overall 3, Confidence 5.

### Reviewer 2: Psychometrician
**Summary.** The method optimizes an average of benchmarks as if it were a scale score. Their own data show it is not one.

**Strengths**
- Figure 3 and section 6.3.1 show that the best-on-average mixture can be near the worst on HumanEval. That is evidence against a single dimension, and they report it.
- They separate in-distribution and out-of-distribution benchmarks and show the choice matters.

**Weaknesses**
- The outcome is "the unweighted mean across all domains". No factor structure, no reliability, no weighting argument.
- The importance matrix (Figure 4) reads single length scales as influence. Mixture weights sum to one, so sources are not separately identified, and no uncertainty is shown.

**Questions for the authors.** How stable are the length scales if you refit on half of the 60 runs?

**What I gained.** A dataset on which one could fit a proper multi-outcome model.

**What I still did not understand.** What "importance" means for a source whose weight cannot move without moving others.

**Scores.** Quality 2, Clarity 3, Significance 3, Value to this group 3, Overall 3, Confidence 4.

### Reviewer 3: Ecologist
**Summary.** Useful question, small sampled region. The search never leaves the neighbourhood of an existing human answer.

**Strengths**
- The transfer question (does a mixture tuned at 0.5B work at 7B?) is about extrapolation across scale, and is tested directly: 59.19 against 59.35.

**Weaknesses**
- The mixtures are Dirichlet draws centred on the tuned Tülu weights. The claim that they "comprehensively cover" a 17-dimensional simplex with 256 points is not credible.
- One model family and one collection for fine-tuning.
- Section 5.2 interprets a few bright cells as confirming expectations. The other cells are not discussed.

**Questions for the authors.** What happens with a flat Dirichlet?

**What I gained.** The size of model used for a pilot study matters.

**What I still did not understand.** What a "domain" is here, since the No Robots set turned out to contain instruction-following data.

**Scores.** Quality 2, Clarity 3, Significance 2, Value to this group 2, Overall 2, Confidence 3.

### Reviewer 4: Computational Bayesian
**Summary.** Standard BoTorch parts, clearly put together. It is the one data-selection paper where I know every equation.

**Strengths**
- Equations 1 to 9 are complete: kernel, posterior, acquisition function, cost per model size. Appendix A.1 names the exact BoTorch classes.
- The downsampling kernel is a neat way to share strength across model sizes with two parameters.
- It is a real use of Gaussian processes in LLM training.

**Weaknesses**
- The "optimization" picks from a finite list of finished runs (Appendix A.1). With 48 or 60 candidates at the top level this is a ranking exercise, not a search over the simplex.
- The RBF kernel uses Euclidean distance on compositions, with one length scale. No alternative is tried.
- Hyperparameters are point estimates starting from a single observation. For a paper about uncertainty, that is thin.
- Run counts disagree between sections (900, 460, 444).

**Questions for the authors.** Does integrating over hyperparameters change the early choices?

**What I gained.** A clean worked example that joins my tools to this field.

**What I still did not understand.** Why MFMS-GP with a Matérn kernel, which also reaches the best mixture in Figure 7b, is described as failing to find it.

**Scores.** Quality 3, Clarity 3, Significance 3, Value to this group 4, Overall 5, Confidence 5.

### Reviewer 5: First-year PhD student
**Summary.** If you know Gaussian processes, this is readable. If not, section 4 is a wall.

**Strengths**
- Figure 1 gives the loop in four steps.
- The set-up (mixture in, score out) made "data mixing" concrete for me.

**Weaknesses**
- Lost at: Max-value Entropy Search (Equations 7 to 9), the downsampling kernel (Equation 3), and "zero-shot transfer", which is used in a new sense.
- Benchmarks (IFEval, GSM8K, TruthfulQA) are never described.
- Figure 5 is hard to read. I could not separate several curves.

**Questions for the authors.** How large is a 0.002 change in the score, in terms a user would notice?

**What I gained.** Why people tune on small models and hope it carries over.

**What I still did not understand.** Fidelity against cost against model size.

**Scores.** Quality 3, Clarity 2, Significance 2, Value to this group 3, Overall 3, Confidence 3.

## Synthesis
**Pros.** Familiar tools (Gaussian processes, adaptive design) used on a central problem. Short. Complete equations. Released data. The benchmarks-disagree finding is useful by itself.

**Cons.** Very small effects without between-seed noise. Search limited to finished runs near a human-tuned mixture. Conflicting run counts. Some claims are stronger than the figures.

**Where the reviewers disagree.** The computational Bayesian values it as a bridge to familiar methods. The biostatistician and ecologist think the evaluation cannot support the claims; the ecologist would drop it.

**Prerequisites not covered in weeks 1 to 4.** Bayesian optimization and acquisition functions; the instruction-tuning benchmarks; DoReMi and RegMix (partly covered by Albalak et al. section 3.8).

**Sections to assign.** Sections 1, 3, 4.1, 5.1 and 6.1, Figures 5 and 7, and Appendix A.1. About 10 pages. Skip the entropy-search derivation.

**Open problem.** Does the best data mixture at small scale stay best at large scale, and how would we know with only a few large runs?

**Discussion question.** You have 60 noisy runs at the target size. How would you decide whether the top mixture is really better than the human-chosen one?
