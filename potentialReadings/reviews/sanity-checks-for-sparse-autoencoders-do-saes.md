# Sanity Checks for Sparse Autoencoders: Do SAEs Beat Random Baselines?

Anton Korznikov, Andrey Galichin, Alexey Dontsov, Oleg Rogov, Ivan Oseledets, Elena Tutubalina. 2026. The paper's footer says NeurIPS 2026, Track on Evaluations and Datasets. arXiv 2602.14111v2 (2 Nov 2026). https://arxiv.org/abs/2602.14111
Week 10, proposed role: main.

## Reading record

- Source: PDF from arXiv (v2), 30 pages, converted with pdftotext.
- Read: all main text (sections 1 to 6, pages 1 to 10), all appendices (A to J, pages 15 to 23), and the NeurIPS checklist (pages 23 to 30).
- Figures looked at as images: 1, 2, 3 and 5, and Tables 3 to 5 (the extracted text misaligned them). Figures 4 and 6 to 14 were read by caption only.
- Not read: references; code.

## Reading notes

- **1 Introduction (p. 1-2, Figure 1).** With no ground truth, good scores are taken as evidence that SAEs find real features. If so, trained SAEs should clearly beat versions with random parts.
- **2 Background (p. 2-4, equations 1-3).** Activations are assumed to be sparse sums of feature directions. An SAE approximates x by a sum of decoder vectors, trained with squared error plus an L1 penalty or a direct sparsity rule.
- **3 Synthetic study (p. 4-5, equation 4, Figure 2).** 3,200 random true features in 100 dimensions, about 20 active per sample. With equal feature frequencies, three designs explain about 0.67 of variance and recover almost nothing (BatchTopK: 3 of 3,200 above cosine 0.8), while TopK recovers 99.9%. With heavy-tailed frequencies all reach about 0.71 explained variance; TopK recovers 43% and the others 7-9%, nearly all of them frequent features.
- **4.1 Design (p. 6).** Frozen Decoder (random directions, never trained), Frozen Encoder (random detection directions), Soft-Frozen Decoder (directions may move but stay within cosine 0.8 of their random start). Models: Gemma-2-2B layers 12 and 19, Llama-3-8B layer 16. Main sweeps use one seed; three seeds at L0 = 160.
- **4.2 Reconstruction (p. 7).** JumpReLU: trained 0.85, Soft-Frozen 0.79, Frozen Decoder 0.58, Frozen Encoder 0.60.
- **4.2 Interpretability (p. 7-8, Figure 3).** 200 latents per variant, scored by an LLM. Soft-Frozen 0.88 against trained 0.90. By eye Frozen Decoder is about 0.73 and Frozen Encoder about 0.64. About 30% of Frozen Encoder latents score above 0.7.
- **4.2 Probing and editing (p. 8-9, Figure 5).** Single-latent probing gaps run from 0.001 to 0.07. Causal editing (RAVEL): trained 0.72 to 0.74, Soft-Frozen up to 0.78, Frozen Decoder 0.57 to 0.62.
- **5-6 Limitations and conclusion (p. 10).** The synthetic features are independent. The authors say the paper criticises evaluation practice and is "not a verdict against SAEs as a paradigm". They cite classical non-identifiability of dictionary learning.
- **C (p. 16-17).** After 5% of training, loss has nearly plateaued and most decoder vectors are close to their start. A spherical-cap bound shows that reaching an arbitrary direction within cosine 0.8 by chance is essentially impossible.
- **D (p. 17, 19, Tables 3-5).** One-sided Welch tests with 3 seeds find trained SAEs significantly better in 30/30 comparisons for explained variance, 21/30 for probing and 20/30 for editing. The text says "roughly a quarter" of downstream comparisons are not significant; 19 of 60 is 32%.
- **G (Table 2).** Tightening the cap to 0.95 cuts explained variance from 0.785 to 0.691 and moves probing only from 0.659 to 0.637.
- **I (Table 6).** On a benchmark with correlated features TopK is again best.
- **J (p. 23).** A four-step checklist for new SAE designs.

## Reviews

These reviews are simulated. No real statistician wrote them.

### Reviewer 1: Biostatistician

**Summary.** At last, a placebo arm. The design idea is right and the reporting oversells it.

**Strengths**
- Three graded controls that share initialization, data order and settings with the treatment (section 4.1).
- Tables 3 to 5 give means and standard deviations over three seeds for two models and three layers.
- The authors run tests and print the results even though these go against their wording.

**Weaknesses**
- "Match" is not supported. Their own tests favour the trained SAE in 30/30, 21/30 and 20/30 comparisons (appendix D). A claim of equivalence needs a margin and an equivalence test.
- The abstract picks the best control separately for each metric. The 0.73 for editing is Soft-Frozen, but the 0.69 for probing is Frozen Decoder; Soft-Frozen scores 0.659 there (Table 3).
- Top-5 probing has no significance marks, although the gap is large (0.849 against 0.797 for the best control) and that column is left out of the summary of tests.

**Questions for the authors.** What difference would have counted as "SAEs beat random"?

**What I gained.** A habit to insist on: every interpretability metric needs a null.

**What I still did not understand.** Whether a 0.03 gap in probing accuracy matters to a user.

**Scores.** Quality 3, Clarity 4, Significance 4, Value to this group 4, Overall 5, Confidence 4.

### Reviewer 2: Psychometrician

**Summary.** The most useful paper for week 10. It shows that good fit, nameable factors and predictive factors can all occur without recovering the true ones.

**Strengths**
- The synthetic study is a parameter recovery study, which my field requires: 71% of variance explained with 7-9% of the factors recovered (section 3.2).
- It tests each popular validity argument in turn: fit, interpretability, prediction and intervention.
- Section 6 states the non-identifiability of dictionary learning, with references.

**Weaknesses**
- The recovery failure belongs to three designs. TopK recovers 99.9% in the simple case, so the data are identified and the others are failing to optimise or constrain. The title's question deserves a split answer.
- AutoInterp clearly separates the hard-frozen controls (about 0.73 and 0.64 against 0.90 in Figure 3). The text concentrates on the Soft-Frozen case and so undersells the one metric that discriminates.

**Questions for the authors.** Is recovery in the synthetic study stable across seeds?

**What I gained.** A clean example of fit without validity.

**What I still did not understand.** What RAVEL's "isolation" part measures in detail.

**Scores.** Quality 3, Clarity 4, Significance 4, Value to this group 4, Overall 6, Confidence 4.

### Reviewer 3: Ecologist

**Summary.** The synthetic result on rare features is what I will remember. The real-data half rests on one text corpus and a few layers.

**Strengths**
- Figure 2 (right) plots recovery against feature frequency. Common features are found and the long tail is missed, just as rare species are missed in a survey.
- The heavy-tailed case is there because real activations look like that, so the simulation is not only a convenience.
- Adding Gemma layer 19 and Llama layer 16 tests whether the result travels.

**Weaknesses**
- True features are independent and spread evenly over the sphere (section 3.1). Real concepts co-occur. Appendix I helps, but in three sentences and one table.
- All real-data SAEs are trained on 500M tokens of OpenWebText. The result may partly describe undertrained SAEs; training length is not varied.
- Frozen Encoder still sees real, structured activations. A random projection of structured data is not structureless, which may explain why some of its latents look meaningful (Figure 4).

**Questions for the authors.** Do the gaps grow with more training tokens?

**What I gained.** Reason to ask how rare a claimed feature is.

**What I still did not understand.** Why the probing scores of plain ReLU SAEs sit above the rest in Figure 5.

**Scores.** Quality 3, Clarity 4, Significance 3, Value to this group 4, Overall 4, Confidence 3.

### Reviewer 4: Computational Bayesian

**Summary.** Good experiments, one bad argument. The Soft-Frozen control is not nearly random, and the paper's strongest claims depend on it.

**Strengths**
- Equations 4 to 6 specify the simulation fully; I could rerun it today.
- Section 4.1 gives optimizer, learning rate, tokens, dictionary sizes and hardware, and code is linked.

**Weaknesses**
- A vector with cosine 0.8 to its start can be written 0.8r + 0.6u, with u any unit vector orthogonal to r. In 2,304 dimensions a random r is almost orthogonal to any feature, so u can be fully learned and the latent can reach cosine of about 0.6 with it. That is a 37 degree rotation, not a "vanishingly small adjustment" (appendix C).
- The spherical-cap bound (equations 7 to 10) only rules out alignment above 0.8. It does not rule out this partial alignment, so it is not "formal evidence" that no features are learned.
- The controls that really are frozen do lose: explained variance 0.43 to 0.57 against 0.85, and editing 0.55 to 0.56 against 0.72 (Table 3, BatchTopK, Frozen Decoder).
- The failing designs are not diagnosed. Is the loss at the true dictionary lower than at the fitted one? If so this is an optimisation failure, not a flaw in the objective.

**Questions for the authors.** What do the learned components u of the Soft-Frozen vectors look like?

**What I gained.** A simulation design to extend with a proper sparse prior.

**What I still did not understand.** Why BatchTopK fails so completely when TopK succeeds.

**Scores.** Quality 2, Clarity 4, Significance 3, Value to this group 4, Overall 4, Confidence 5.

### Reviewer 5: First-year PhD student

**Summary.** The clearest paper I read on SAEs. The question is in the title and I understood the answer.

**Strengths**
- Section 2.1 defines the SAE in three equations, so I could nearly start here.
- Figure 1 draws each control with a flame for trained parts and a snowflake for frozen parts.
- The "Paris is in France" example explains causal editing in one paragraph.

**Weaknesses**
- I got stuck on: "BatchTopK", "JumpReLU", "Matryoshka", "expansion factor", "lazy training regime", "amortized sparse selection", "residual stream", and "cov" and "iso" initialization in section 4.1.
- The abstract says "match", Figure 3 shows a wide spread between controls, and I did not know which to believe.

**Questions for the authors.** If the controls are nearly as good, what are people using SAEs for?

**What I gained.** How to be skeptical with an experiment and not only with an opinion.

**What I still did not understand.** Whether I should now think SAE features are fake or just unproven.

**Scores.** Quality 3, Clarity 4, Significance 4, Value to this group 4, Overall 5, Confidence 3.

## Synthesis

**Pros.** A null-model test and a recovery simulation, both native to statisticians. Readable, mostly self-contained, and full of claims the group can check against Tables 3 to 5. It pairs well with Paulo and Belrose: one asks whether features replicate, the other whether the metrics can tell.

**Cons.** "Match" overstates results that the authors' own tests contradict. The abstract mixes the best control per metric. The Soft-Frozen control allows substantial learning. Main sweeps are single-seed.

**Where the reviewers disagree.** All would discuss it. The psychometrician reads it as decisive about current validity evidence. The computational Bayesian thinks the central control is misdescribed and that only the hard-frozen results count, where trained SAEs do win on most metrics.

**Prerequisites not covered in weeks 1-4.** SAE basics and the TopK, BatchTopK and JumpReLU variants (week 9), linear probing, automated interpretability scoring, and causal editing.

**Sections to assign.** Sections 1 to 6 (pages 1 to 10), with appendix D and Table 3 required and the first half of appendix C recommended. Skip appendices H and I and the checklist.

**Open problem.** Which evaluation would a trained SAE pass and a random one clearly fail, on real activations?

**Discussion question.** Using only Table 3, rewrite the abstract's claim that the baselines "match" trained SAEs. Which control would you name as the null, and why?
