# Mechanistic Interpretability as Statistical Estimation: A Variance Analysis
- Authors: Maxime Méloux, François Portet, Maxime Peyrard (Université Grenoble Alpes, CNRS, Grenoble INP, LIG)
- Year: first posted 2025; version read: arXiv v4, 28 May 2026
- Venue: ICML 2026 (PMLR 306), according to the notice on page 1
- Link: https://arxiv.org/abs/2510.00845
- Week 10, proposed role: optional

## Reading record
- Status: read in full.
- Source: arXiv PDF, 19 pages, two columns. Extracted with pdftotext in reading order. I also read pages 4 to 9 and 15 to 19 as page images.
- Read: sections 1 to 6 and the impact statement (pages 1 to 9).
- Appendix read: all of "Additional plots" (pages 15 to 19), with Figures 5 to 8 and Tables 3 to 10. It is the only appendix.
- Not read: the reference list (pages 10 to 14).

## Reading notes
- **1 Introduction (p. 1-2).** A circuit is a sub-network said to be responsible for a behaviour. Finding one is treated as estimation: score each edge by causal mediation analysis, average over inputs, then select. Current practice reports a point estimate. The introduction says non-identifiability "manifests as high variance".
- **3.1 Mediation (p. 3, Equation 1).** The score of an edge is its natural indirect effect: the change in output when the edge takes its value from a corrupted input while the rest of the input stays clean. For one input pair it is computed exactly, not estimated.
- **3.2 Estimation (p. 4).** Target: the mean score over a population of input pairs. Estimate: the sample mean. The circuit comes from a selection rule applied to the estimates, so it is a product of the whole pipeline and not only of the model.
- **3.3 Approximations (p. 4).** Exact scores need 2 × edges × samples forward passes. Edge attribution patching (EAP) replaces them with a first-order Taylor expansion. Two integrated-gradient versions and a two-point version refine it.
- **3.4 Metrics (p. 4-5).** "Variance" is change under resampling. "Robustness" is change under method choices. Structure is compared by the Jaccard index between edge sets. Function is measured by circuit error, the share of inputs on which circuit and full model give different outputs.
- **4 Setup (p. 5).** Three tasks: indirect object identification (IOI), subject-verb agreement (SVA), Greater-Than. Three models: gpt2-small, Llama-3.2-1B and its Instruct version. 100 bootstrap datasets. I did not find the number of inputs per dataset.
- **5.1 Edge scores (p. 5-6, Figure 2).** Across inputs, exact scores have a coefficient of variation (CV) near 0.5; for EAP it often exceeds 1.
- **5.2 Resampling (p. 6, Table 1).** Mean Jaccard: bootstrap 0.561, new datasets 0.790, paraphrased prompts 0.799. Mean circuit error: 0.440, 0.300, 0.150. Llama models are less stable than gpt2-small.
- **5.3 Method choices (p. 6-7, Table 2).** In Llama-Instruct, Jaccard to the median circuit falls to 0.086 (Greater-Than) and 0.071 (IOI). Circuit error hardly moves: six of seven Greater-Than settings give 0.19 or 0.20. Circuits have 3 to 33 edges.
- **5.4 Counterfactual (p. 6-7, Figure 4).** Changing the noise amplitude changes the circuit. The text puts the peak in instability near 0.2.
- **6.1 (p. 7-8).** More careful than the introduction: non-identifiability is a property that holds even with infinite data; instability is an empirical symptom that is consistent with it but does not prove it.
- **6.2 (p. 8).** Advice: report bootstrap stability, justify settings, vary the counterfactual. Tentative bar: mean Jaccard above 0.8 with at least 100 resamples.
- **6.3-6.4 (p. 8-9).** Limits: one family of methods, exact scores on gpt2-small only, simple tasks, all edges weighted equally. Future work: a posterior over graphs, Bayesian structure learning, shrinkage.
- **Appendix (p. 15-19).** Over 330 circuits for one task, 464 of 32,491 edges are ever selected; 7 appear in over 80% of circuits (Figure 6). Tables 4 to 6 give results by model and task.

Problems I noticed while reading:
- **Figure 7 weakens the main claim about EAP.** On IOI the CV histograms for exact scores and EAP almost coincide, with both peaks above 1. There, the approximation adds little relative variation. The "CV ≈ 0.5" result is from Greater-Than. The text of 5.1 says the experiment used IOI; the Figure 2 caption says Greater-Than.
- **Table 1 averages over different tasks.** Paraphrasing omits SVA, where Llama circuit error is about 0.75 to 0.80. From Table 4, I get a bootstrap mean without SVA of about 0.38 for circuit error and 0.43 for Jaccard. Bootstrap is still the least stable, but the published gaps are not like for like.
- **The bootstrap result is odd.** Fresh datasets from the same source should vary about as much as bootstrap samples of the same size. Here they are far more stable, and Llama IOI error falls from 0.66 to 0.15 (Tables 4 and 5). Different dataset sizes or sources could explain this. The paper does not say.
- **A trivial case raises the averages.** For gpt2-small on SVA most circuits have one edge (Table 9), and the Jaccard index is 1.00 with no variance.
- **Small errors.** "Appendix 6.4" does not exist. Figure 8 shows the Jaccard CV highest at 0.5, not 0.2.

## Reviews
These five reviews are simulated: one AI model wrote them in five voices, and no real statistician was consulted.

### Reviewer 1: biostatistician
**Summary.** The paper asks for uncertainty statements on circuits and shows that bootstrap and method changes give different circuits.

**Strengths.**
- It states a target parameter and an estimator (3.2). I have not seen that elsewhere in this reading list.
- It varies data and method separately, and reports results by model and task (Tables 4 to 6).
- Section 6.1 does not over-claim about identifiability.

**Weaknesses.**
- It confuses spread between inputs with uncertainty about the mean. A CV of 1 across inputs is harmless with 1,000 inputs. The number of inputs is not given.
- Table 1 compares averages over different sets of tasks.
- Bootstrap samples vary more than fresh samples, and the paper reads this as a finding about mechanisms. I would first look for a design fault.
- The 0.8 threshold has no derivation.

**Questions for the authors.** How many inputs are in each dataset? What is the standard error of each mean edge score?

**What I gained.** A clear example of selection after noisy estimation, which I can explain to any trial statistician.

**What I still did not understand.** How the selection rule fixes the number of edges, and so how much instability comes from a cut-off.

**Scores.** Quality 2, Clarity 3, Significance 3, Value to this group 4, Overall 3, Confidence 4

### Reviewer 2: psychometrician
**Summary.** The paper treats a circuit as a construct whose measurement depends on the instrument, and checks its reliability.

**Strengths.**
- Method variance is shown directly: on Greater-Than, six of seven settings have nearly the same error, yet Jaccard to the median circuit is as low as 0.086 (Table 2). Different structures fit equally well. We know this problem from factor models.
- It separates non-identifiability from instability (6.1). Many papers in my own field do not.
- It says the circuit answers a question set by the counterfactual (5.4).

**Weaknesses.**
- Reliability is studied without validity. A circuit with error 0.69 does not reproduce the behaviour, so I would not call it a measurement of anything.
- The introduction still says non-identifiability appears as high variance. A non-identified model can give a perfectly stable wrong answer.
- Jaccard treats two edges that do the same job as a total mismatch.

**Questions for the authors.** Do circuits with low overlap behave alike on new inputs? If so, is there an equivalence class to report?

**What I gained.** The best discussion material for week 10: reliability, method effects and equivalent models in one short paper.

**What I still did not understand.** Whether the 7 edges found in over 80% of circuits would do the task alone.

**Scores.** Quality 3, Clarity 3, Significance 4, Value to this group 4, Overall 5, Confidence 4

### Reviewer 3: ecologist
**Summary.** Causal effects of edges differ between inputs, and circuits found in one sample often differ from those found in the next.

**Strengths.**
- It asks which population of prompts a circuit describes (3.2).
- It tests new samples and paraphrases as well as the bootstrap.
- It tries a second model family. Stability is worse there, which warns against generalizing from gpt2-small.

**Weaknesses.**
- The variation between inputs may be the interesting result. Perhaps different sentences use different edges. The paper calls it instability and does not look for groups of inputs.
- The prompts come from templates, so even the "distribution shift" stays in a narrow habitat.
- Two sizes of model, from two families, cannot support a claim about size.

**Questions for the authors.** Can sentence features predict the edge scores? A mixed model would be a natural first step.

**What I gained.** A reason to ask for the sampling frame whenever someone shows me a circuit.

**What I still did not understand.** How the meta-dataset differs from the original data, and why it gives much lower error on Llama IOI.

**Scores.** Quality 3, Clarity 3, Significance 3, Value to this group 3, Overall 4, Confidence 3

### Reviewer 4: computational Bayesian
**Summary.** A bootstrap study of one family of circuit-finding algorithms. The title promises estimation theory, but the content is a sensitivity analysis.

**Strengths.**
- The pipeline is written down well enough to replace each part.
- The proposed directions are right: a posterior over graphs and shrinkage of edge scores (6.4).

**Weaknesses.**
- None of those directions is tried. Shrinkage or a hierarchical model for edge scores would have been cheap.
- There is no variance decomposition, although the abstract says the sources are "systematically" decomposed. Section 6.4 lists it as future work.
- The claim that EAP amplifies variance fails to show in Figure 7, where the two histograms nearly coincide.
- Averaging 32,491 noisy scores and keeping about 20 must be unstable near the cut-off. The paper offers no null model for how much instability to expect.
- Section 5.1 and Figure 2 disagree on the task, and dataset sizes are missing. I could not reproduce this from the text.

**Questions for the authors.** What overlap would independent noise with the same score distribution give?

**What I gained.** A project idea, and little method.

**What I still did not understand.** What the "median circuit" is in formal terms.

**Scores.** Quality 2, Clarity 2, Significance 2, Value to this group 2, Overall 2, Confidence 4

### Reviewer 5: first-year PhD student
**Summary.** People draw diagrams of which model parts do a task. This paper shows that the diagram changes if you redraw the data or change a setting.

**Strengths.**
- Figure 1 made the point before I read any mathematics.
- Bootstrap, coefficient of variation and Jaccard index are things I already know.
- The advice in 6.2 is short and concrete.

**Weaknesses.**
- I was lost at "activation patching", "logit difference" and "edge" in 3.1. The paper never says what an edge joins inside a transformer. I only worked it out from Table 3.
- Section 3.3 lists four estimators in four bullets. "Integrated gradients" is not explained.
- "Sum", "mean-positional" and "patching" in Table 2 are not defined where they are used.

**Questions for the authors.** Could you show one small circuit and say in words what it does?

**What I gained.** I now see that a circuit is an estimate, which nobody had told me.

**What I still did not understand.** Why anyone reports a circuit that disagrees with its own model on 69% of inputs.

**Scores.** Quality 3, Clarity 2, Significance 3, Value to this group 4, Overall 4, Confidence 2

## Synthesis
**Pros**
- States interpretability as estimation: target, estimator, selection rule, uncertainty.
- Short (9 pages) and written in terms statisticians know.
- Shows that method choices alone can give nearly disjoint circuits with nearly equal error.
- Separates non-identifiability from instability in 6.1.

**Cons**
- Treats variation between inputs as if it were estimation error, and gives no dataset sizes.
- Many of the unstable circuits also fail to reproduce the model (error about 0.7).
- Averages in Table 1 are not like for like; Figure 7 does not support the claim about EAP on IOI.
- It is about circuits, not sparse autoencoder features, so its link to week 10 is indirect.

**Where the reviewers disagree**
- The psychometrician sees the clearest case of method variance and equivalent models in the programme. The computational Bayesian sees a sensitivity analysis that leaves the real statistical work undone.
- The ecologist thinks the variation between inputs is signal. The biostatistician thinks it is a confusion of two variances.

**Prerequisites not covered in weeks 1-4**
- Circuits as graphs of attention heads and MLP layers (week 8 covers this).
- Activation patching and counterfactual inputs.
- Natural indirect effects from causal mediation analysis.
- Integrated gradients (a one-line definition is enough).

**Sections to assign**
- Sections 1, 3.1, 3.2, 5.1 to 5.3, 6.1 and 6.2; Figure 1 and Table 2 (about 6 pages).
- From the appendix: Figure 7 beside Figure 2, and Table 4 beside Table 5.
- It fits after week 8. In week 10 it works as an optional companion on circuits.

**Open problem**
- A posterior over circuits that separates three things: real differences between inputs, estimation error, and circuits that are equivalent in function.

**Discussion question**
- Two circuits share 9% of their edges and have the same error. Is that a failure of the method, a sign of non-identifiability, or two correct descriptions of one model? What data would tell these apart?
