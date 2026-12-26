# From Directions to Regions: Decomposing Activations in Language Models via Local Geometry

Or Shafran, Shaked Ronen, Omri Fahn, Shauli Ravfogel, Atticus Geiger, Mor Geva, 2026. ICML 2026 (PMLR 306) according to the PDF footer; I read arXiv v2, dated 28 September 2026. https://arxiv.org/abs/2602.02464. Week 9. Proposed role: main.

## Reading record

- Source: arXiv PDF v2, 30 pages, text extracted with pdftotext in both reading order and layout mode.
- Read: all main text (pp. 1-9) and appendices A-G (pp. 17-30), including the layer-by-layer tables and prompts.
- Figures: viewed as images for Figures 4 and 5 and Table 2. Figures 1, 2, 3, 6 and 7 were read through captions and text.
- Not read: reference list; the linked code.

## Reading notes

- **Introduction (pp. 1-2).** Sparse autoencoders (SAEs) describe an activation as a sum of a few global directions. The authors use a Mixture of Factor Analyzers (MFA) instead: an activation is a region (a centroid) plus a low-dimensional offset within the region.
- **Preliminaries (Section 2, pp. 2-3).** Factor analysis: x = Wz + e, covariance WW' + Psi with diagonal Psi. W is only identified up to rotation, and the authors say so. The mixture adds a component label with mean mu_k and loadings W_k (Eq. 2-4).
- **Method (Section 3, pp. 3-4).** Fitted by minimising the negative log-likelihood with gradient descent, starting from K-means. Responsibilities come from Bayes' theorem (Eq. 8); factor scores are posterior means (Eq. 9-10). Steering either interpolates towards a centroid (Eq. 14) or adds a loading offset (Eq. 15).
- **What is found (Section 4, pp. 4-6).** 12 models: Llama-3.1-8B and Gemma-2-2B, two layers each, K = 1K, 8K or 32K, rank R = 10 throughout, 100M activations from The Pile. Regions are "narrow" (one token) or "broad" (a theme). Of 670 components, 61% have at least one of three nearest neighbours with the same theme, as judged by an LLM.
- **MFA versus SAEs (Section 5, pp. 6-7).** Interpretability fraction, the share of contribution magnitude labelled interpretable: 0.96 +/- 0.2 for MFA and 0.29 +/- 0.2 for SAEs, based on 50 activations per method. MFA has two parts per activation; SAE features are judged one by one.
- **Localisation (Section 6.1, p. 7; Table 2).** On RAVEL, MFA beats PCA and SAEs and beats DBM on 5 of 6 tasks. On MCQA, MFA scores 80.2 (Gemma) and 70.5 (Llama); PCA gets 74.3 on Llama. DAS, which is supervised, gets 92.0 and 91.7.
- **Steering (Section 6.2, pp. 7-8; Figure 5).** MFA centroids beat SAE features in most settings, except Llama layer 8. Prompting and ReFT-r1 beat every unsupervised method. No gain from larger K.
- **Appendix A (p. 17; Table 3).** Three initialisations give very different spreads of centroids: mean pairwise distance 143.76, 108.26 and 71.92. Likelihood differences are described but no values are given.
- **Appendix B (pp. 17-18).** For semantic versus syntactic labels, human agreement is kappa = 0.29 on 58 loadings. For broad versus narrow it is 1.0 on 29 components.
- **Appendix D (pp. 18-19; Table 4).** Reconstruction error. The text says SAEs are better "across all settings", but the table shows MFA-32K better on Gemma layer 18 (4.477 against 4.595) and every MFA better on Llama layer 8 (0.004-0.005 against 0.023).
- **Appendix E (p. 19).** A single global factor analysis, with no mixture, "matched MFA having the same score" on RAVEL. On MCQA it reached only about 35%. The MFAs used for localisation are small (K from 25 to 250), trained on the benchmark's own training split, and the best of the parameter grid is reported.

## Reviews

These reviews are simulated. No real statistician wrote them.

### Reviewer 1: Biostatistician

**Summary.** An attractive model with comparisons that favour it by design. One result in the appendix removes much of the support for the central claim.

**Strengths**
- The benchmark is external (MIB), and competitor scores are taken from its paper.
- An ablation separates centroids from loadings: centroids alone keep RAVEL performance but drop MCQA from 80% to 39% (p. 7).

**Weaknesses**
- Appendix E reports that one global factor model matches the mixture on RAVEL. RAVEL is six of the eight tasks in Table 2. The main text presents those six as evidence for local geometry and does not mention this.
- Selection favours MFA. Its number of components and rank are tuned per benchmark and the best is reported; the SAEs were pretrained on general text and not tuned.
- Table 2 has no standard errors. The steering score is the best of about 15 strengths for each unit, for every method.
- Section 4 says 250 components were sampled from each of 12 models, "600 in total". That does not add up.

**Questions for the authors.** What is Table 2 with a fixed K and R, and with the single factor model as a column?

**What I gained.** A clear example of why ablations belong in the main text.

**What I still did not understand.** What a five-point difference on RAVEL means for understanding a model.

**Scores.** Quality 2, Clarity 3, Significance 3, Value to this group 3, Overall 3, Confidence 4.

### Reviewer 2: Psychometrician

**Summary.** At last, a model I have fitted myself. The authors know the rotation problem and choose their unit of analysis because of it. The labelling study is weak.

**Strengths**
- Section 2 states that W and WQ give the same covariance, and Section 3 concludes that "the meaningful object is not any single loading vector, but the local subspace" (p. 4). This is the correct reading of the model.
- It asks whether classes or continuous factors describe the data better. That is a live question in my field as well.

**Weaknesses**
- After saying single loadings have no meaning, Section 4 labels single loadings as semantic or syntactic (Figure 3), and Tables 1, 14 and 15 name them. No rotation criterion is stated.
- Human agreement on those labels is kappa = 0.29, called "moderate" (p. 18). By the usual scale it is fair at best. The LLM annotator then agrees with people more than they agree with each other.
- Rank is fixed at 10 for every component, with no fit index or held-out likelihood shown.

**Questions for the authors.** Did you try varimax or a similar rotation before labelling?

**What I gained.** A way to read SAEs as one factor model among several.

**What I still did not understand.** Whether two runs find the same regions.

**Scores.** Quality 3, Clarity 4, Significance 4, Value to this group 4, Overall 5, Confidence 5.

### Reviewer 3: Ecologist

**Summary.** The paper says plainly that the model describes the activations of the corpus it was fitted on. I wish the results had been tested for that.

**Strengths**
- The limitation paragraph in Appendix D says that rare or out-of-distribution activations are forced into the nearest region and reconstructed badly.
- Two model families are compared, and they differ: Gemma regions are mostly narrow, Llama's mostly broad (Figure 3). The authors do not hide it.

**Weaknesses**
- Everything is fitted on The Pile. Whether the regions change with another corpus is not tested. That matters because mixture components follow sampling density.
- 32,000 components is a choice, and larger K mostly splits broad themes into smaller ones (p. 8). There is no argument for any K being natural.
- The interpretability comparison uses 50 activations per method.

**Questions for the authors.** How much of the "narrow" class is just frequent tokens getting their own cluster?

**What I gained.** The thought that a "feature" may be a place and not a direction.

**What I still did not understand.** What fraction of activations are poorly explained by every component.

**Scores.** Quality 3, Clarity 3, Significance 3, Value to this group 3, Overall 3, Confidence 3.

### Reviewer 4: Computational Bayesian

**Summary.** This is the paper I will show colleagues. It has a likelihood, latent variables, responsibilities and posterior means, and it scales to 100 million activations. It stops at a point estimate, which leaves obvious work for us.

**Strengths**
- Equations 1-10 give the complete generative model and inference formulas. I could implement it from two pages.
- Interventions follow from the model: move towards mu, or move within W (Eq. 14-15). The ablation backs this up (additive centroid steering drops from 0.24 to 0.124, p. 20).
- Code and all 12 trained models are released.

**Weaknesses**
- Table 3 shows that initialisation changes the solution a lot, and random starts reach worse likelihoods. No likelihood values, seeds or matching of components across runs are reported.
- There are no priors on means, loadings or weights, and no treatment of the number of components.
- Responsibilities over 32,000 Gaussians in thousands of dimensions will be close to 0 or 1. The model is then nearly a hard partition, and the talk of "mixtures of components" (p. 3) is mostly formal.
- A hard partition conflicts with superposition, where an activation combines many features at once. The paper does not discuss this tension.

**Questions for the authors.** How does held-out log-likelihood change with K and R?

**What I gained.** A direct route from my own toolkit into interpretability.

**What I still did not understand.** How to compare a density model with an SAE on equal terms.

**Scores.** Quality 3, Clarity 4, Significance 4, Value to this group 4, Overall 5, Confidence 5.

### Reviewer 5: First-year PhD student

**Summary.** The model section was fine because I know factor analysis. The rest assumes I already know SAEs and several benchmarks.

**Strengths**
- Figure 1 and Table 1 give concrete examples: a "National" region whose loadings separate sports, committees and registers.
- Section 2 defines every symbol.

**Weaknesses**
- SAEs are the main comparison, but no equation for an SAE appears until x = aF on p. 6. As the week's first reading this would not work.
- "Localization", "causal variable", "DBM", "DAS", "RAVEL" and "MCQA" (p. 7) are described in one or two sentences each. I could not say what an accuracy of 85.7 means there.
- "Residual stream", "steering" and "ReFT-r1" are used without explanation.

**Questions for the authors.** Can you walk through one localisation example from input to score?

**What I gained.** The difference between a direction and a region.

**What I still did not understand.** All of Section 6.1.

**Scores.** Quality 3, Clarity 2, Significance 3, Value to this group 3, Overall 2, Confidence 3.

## Synthesis

**Pros**
- A classical latent variable model applied to LLM activations, with full equations and correct handling of rotation in the theory.
- It gives the group something to compare SAEs against, in language they already speak.
- Trained models are public.

**Cons**
- It depends on SAEs being understood first.
- A single factor model matches the mixture on six of eight localisation tasks, and this is only in Appendix E.
- Tuning is uneven between methods, some statements contradict the tables, and there is no stability analysis across seeds.
- Section 6 needs knowledge of several benchmarks.

**Where the reviewers disagree.** Reviewers 2 and 4 (5) value the model and its fit to this group. Reviewers 1 and 3 (3) find the evidence for local geometry weak. Reviewer 5 (2) could not follow the evaluation. The split is about model versus evidence.

**Prerequisites not covered in weeks 1-4.** What an SAE is (needs another week 9 reading first); activation steering; causal localisation benchmarks. The residual stream is in week 1 and superposition in week 8.

**Exact sections to assign.** Sections 1-5 (pp. 1-7), Table 2 with the results paragraph of 6.1 (p. 7), Appendix A, and the "global Factor Analysis" paragraph of Appendix E (p. 19). It works better as the second main reading of week 9, after a paper that introduces SAEs, or as optional. I would not use it as the only main reading.

**Open problem.** Which geometry describes activations better, sparse sums of global directions or local low-dimensional regions, and what held-out test could decide?

**Discussion question.** A single factor model, a mixture of factor analysers and a sparse autoencoder all fit activations. What prior or likelihood does each imply, and how would you compare them?
