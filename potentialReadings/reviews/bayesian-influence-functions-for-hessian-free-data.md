# Bayesian Influence Functions for Hessian-Free Data Attribution

Philipp Alexander Kreer, Wilson Wu, Maxwell Adam, Zach Furman, Jesse Hoogland. 2025; camera-ready version February 2026. ICLR 2026 according to the arXiv comment field. arXiv 2509.26544v2. https://arxiv.org/abs/2509.26544
Week 6, proposed role: optional.

## Reading record

- Source: PDF from arXiv (v2, 27 Feb 2026), 37 pages, converted with pdftotext.
- Read: all main text (sections 1 to 6 and statements, pages 1 to 10) and the text of all appendices (A to D, pages 13 to 24), plus every figure caption through page 37.
- Figures looked at as images: 2, 4, 5 and 14. Figures 1, 3, 6 to 13 and 15 to 20 were read by caption or extracted labels only.
- Page 2 has some garbled maths in the extracted text; the content was clear from equations 1 and 2 and appendix A.
- Not read: references.

## Reading notes

- **1 Introduction (p. 2).** Influence functions ask how a model would change if one training example were weighted slightly differently. They need an inverse Hessian, which does not exist for the flat, degenerate losses of neural networks. The proposal replaces that inverse with a covariance under a local posterior.
- **2.1 Classical (p. 2-3, equation 2).** IF(z_i, φ) = −∇φᵀ H⁻¹ ∇ℓ_i at a local minimum.
- **2.2 Bayesian (p. 3, equations 3-4).** Differentiate a posterior expectation with respect to a data weight. The result is BIF(z_i, φ) = −Cov(ℓ_i(w), φ(w)).
- **2.3 Local version (p. 3, equations 5-6).** Replace the prior with a Gaussian of precision γ centred on the trained weights w*. The leading term is then the damped influence function.
- **3.1 Sampling (p. 4).** Stochastic gradient Langevin dynamics (SGLD), several chains started at w*, then a sample covariance of losses. nβ, the effective sample size, is tuned.
- **3.2 Practice (p. 4).** Influence can be computed for every pair of tokens. A normalised version is a posterior correlation between −1 and 1.
- **3.3 Comparison (p. 4-6, Table 1).** EK-FAC (a structured Hessian approximation) has a fitting cost cubic in layer width. BIF has no fitting stage but needs forward passes over all data at each draw. The authors say standard SGLD convergence guarantees may not hold.
- **4.2 Retraining test (p. 7, Figure 4).** On CIFAR-10 with ResNet-9, scores are compared with actual retraining by the linear datamodelling score (LDS), a rank correlation. By eye BIF peaks near 0.39 and EK-FAC near 0.34; with the full attribution set both are lower and their error bars overlap.
- **4.3 Scaling (p. 7-8, Figure 5).** The caption says BIF is "2 orders of magnitude faster" on the largest model. By eye the plot shows roughly 350 against 20 minutes, which is closer to 15 to 20 times.
- **6 Discussion (p. 9).** Main limitation: accuracy depends on posterior sampling, and good values of step size, γ and β are not known.
- **A.1-A.2 (p. 13-14, equations 12, 17).** Under a Laplace approximation the BIF equals the classical influence function plus a trace term in Hessians and higher terms. The authors note that this approximation is invalid for neural networks.
- **B.1-B.2 (p. 16-17, Table 3).** Language runs sample attention weights only (some add MLP weights). The scaling and ResNet runs use zero burn-in. γ ranges from 300 to 50,000 across experiments.
- **C.2-C.3 (p. 19-21, Table 5).** LDS "varies substantially across seeds". Finetuning Pythia-14M gives BIF 0.110, EK-FAC 0.221 and GradSim 0.198 (standard deviations 0.11 to 0.13), with BIF at its best after "a wide hyperparameter search".
- **D.2 (p. 22-23).** On Pythia-2.8B neither method gives readily interpretable top examples for a whole completion; token overlap explains much of it.

## Reviews

These reviews are simulated. No real statistician wrote them.

### Reviewer 1: Biostatistician

**Summary.** An elegant identity with mixed evidence. It works about as well as the competitor on a small image model and about half as well on the one language model that was tested against retraining.

**Strengths**
- The evaluation is counterfactual: 100 retrained models per setting, and the whole pipeline is repeated for five seeds (section C.2).
- The authors report their own failure in Table 5 and question the outcome measure itself (p. 19).

**Weaknesses**
- The abstract claims "state-of-the-art results on predicting retraining experiments". The language result (0.110 against 0.221) gets one sentence in the main text (p. 7).
- The figure of 0.110 is the maximum of a tuning search on the outcome, so it is optimistic.
- No table tests a difference. In Table 5 the standard deviations are as large as the gap.

**Questions for the authors.** What is the LDS of BIF on a held-out set of subsets after tuning?

**What I gained.** Case influence, which I use in regression diagnostics, applies to training data.

**What I still did not understand.** What an LDS of 0.3 allows me to decide.

**Scores.** Quality 2, Clarity 3, Significance 3, Value to this group 3, Overall 3, Confidence 4.

### Reviewer 2: Psychometrician

**Summary.** The per-token maps are striking, but I do not see evidence that the correlation measures influence rather than similarity.

**Strengths**
- Normalising the covariance to a correlation (section 3.2) separates association from item variance, which is the right instinct.
- The non-identified case is faced directly: section 2.3 explains why the usual quantity is undefined for singular models.

**Weaknesses**
- The validity evidence for language is that related words light up (Figure 2). Appendix D.2 admits that token overlap drives much of the full-completion result.
- The qualitative plots use the normalised score. For the retraining tests it is unclear which score is used: appendix C.3 speaks of a "correlation matrix" for one version and "covariance matrices" for the other. Those are different measures.
- BIF and EK-FAC sometimes disagree in sign (p. 22). The authors "hypothesize that both observations are true", which cannot be checked as stated.

**Questions for the authors.** Would plain embedding similarity produce the same maps as Figure 2?

**What I gained.** The idea of a posterior correlation between two items' losses as a relation between items.

**What I still did not understand.** How to choose γ if it is part of the definition of the quantity being measured.

**Scores.** Quality 2, Clarity 3, Significance 3, Value to this group 3, Overall 4, Confidence 4.

### Reviewer 3: Ecologist

**Summary.** Not a data selection paper for my purposes. No data are selected, and the data sets are tiny samples of what the model saw.

**Strengths**
- It states when each method is appropriate: BIF for few queries or token-level work, EK-FAC for many queries (section 3.3).

**Weaknesses**
- The scaling study attributes to 400 sequences from the Pile and 18 queries (section 4.3). That says nothing about finding influential text in a corpus.
- The main quantitative result is on CIFAR-10 images, with one epoch of retraining (Table 4). Transfer to language is assumed, and Table 5 argues against it.
- Section 4.2 says the aim is to "inform interventions such as data filtering", but no filtering experiment is shown.

**Questions for the authors.** If you drop the examples BIF ranks lowest, does the model improve?

**What I gained.** Little I could use for week 6.

**What I still did not understand.** Almost all of section 3.3, which assumes I know EK-FAC.

**Scores.** Quality 2, Clarity 2, Significance 2, Value to this group 2, Overall 2, Confidence 3.

### Reviewer 4: Computational Bayesian

**Summary.** This is the paper on the list written in my language: weighted likelihood, posterior covariance, Langevin sampling. I would assign it, partly because its sampling practice is so open to criticism.

**Strengths**
- Equation 4 is a two-line derivation that every member can check, and it links to the infinitesimal jackknife work of Giordano and Broderick.
- The Laplace expansion (equations 12 and 17) shows exactly what is gained over the classical form and what is assumed.
- Traces for four chains are printed (Figure 14), and Table 3 lists all settings.

**Weaknesses**
- There is no R-hat, effective sample size or Monte Carlo error for any covariance. In Figure 14 four overlapping chains look fine, yet the best LDS is 0.110. All chains start at the same point, w*, so agreement is weak evidence.
- The "posterior" is mostly a design choice. γ runs from 300 to 50,000 and nβ from 10 to 2,000 (Table 3). With a very large γ, equation 17 tends to −∇φᵀ∇ℓ/γ, which is GradSim, so I want to see where in that range each result sits.
- Algorithm 1 writes to column (c−1)C + t. For C chains of length T it should be (c−1)T + t; as printed, chains overwrite each other.
- "2 orders of magnitude faster" (Figure 5) looks like less than 20 times on the plot.

**Questions for the authors.** What is the effective sample size for a typical pair of losses?

**What I gained.** A working link between Bayesian robustness and data attribution, and a problem where better samplers would matter.

**What I still did not understand.** Why retraining with SGD should resemble this local posterior at all.

**Scores.** Quality 3, Clarity 4, Significance 4, Value to this group 4, Overall 5, Confidence 5.

### Reviewer 5: First-year PhD student

**Summary.** Section 2 was a pleasure and section 3.3 was a wall.

**Strengths**
- Sections 2.1 to 2.3 take two pages and build up one formula in three steps.
- Figure 2 shows what an influence between words looks like.

**Weaknesses**
- Lost at: "EK-FAC", "Kronecker factors", "singular model", "tempered Gibbs measure", "Fisher information matrix as Gauss-Newton Hessian", "TRAK", "eNTK".
- The sign convention hurts. Red means positive correlation, which is negative influence, which means the example helps (Figure 2).
- β is a vector of data weights in section 2 and a scalar temperature in section 3.1.

**Questions for the authors.** Does positive influence mean that the training example raises or lowers the query loss?

**What I gained.** I can explain data attribution as "which losses move together when the weights wiggle".

**What I still did not understand.** Why a singular model breaks the classical version in practice.

**Scores.** Quality 3, Clarity 2, Significance 3, Value to this group 3, Overall 4, Confidence 2.

## Synthesis

**Pros.** The closest match to the group's own tools. A short derivation, explicit assumptions and an honest appendix. It gives members something they could improve: samplers and diagnostics.

**Cons.** The headline claim rests on a small image model. In the one language retraining test BIF scores half as well as EK-FAC and below GradSim. There are no convergence diagnostics beyond traces. It does not select data.

**Where the reviewers disagree.** Strongly. The computational Bayesian wants it for the shared language and the open sampling problem. The ecologist would drop it because it says nothing about choosing data. The biostatistician objects to the gap between the abstract and Table 5.

**Prerequisites not covered in weeks 1-4.** Classical influence functions, EK-FAC, singular models, SGLD, and the linear datamodelling score. Members will know Laplace approximation and MCMC.

**Sections to assign (as optional).** Sections 1, 2, 3.1, 3.2, 4.2 and 6, appendix A.1, and appendix C.3 with Table 5. Skip section 3.3 except for its "In short" list. Read Table 5 alongside the abstract.

**Open problem.** Which local posterior, if any, matches what retraining does, and how can we tell whether the sampler has reached it?

**Discussion question.** γ and β define the posterior and are also tuned to maximise the score. Is the result still a Bayesian quantity, or a tuned similarity measure?
