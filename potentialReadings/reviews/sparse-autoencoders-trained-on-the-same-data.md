# Sparse Autoencoders Trained on the Same Data Learn Different Features

Gonçalo Paulo and Nora Belrose (EleutherAI), 2025. arXiv preprint 2501.16615v2 (29 Jan 2025); no venue is stated on the paper. https://arxiv.org/abs/2501.16615
Week 10, proposed role: main.

## Reading record

- Source: PDF from arXiv, 10 pages, converted with pdftotext.
- Read: all main text (sections 1 to 8, impact statement, pages 1 to 7) and all of the appendix, which is three figures with captions (A1 to A3, pages 9 to 10).
- Figures looked at as images: 1 to 6 and A1. Figures A2 and A3 were read by caption only.
- Not read: references; the linked code repository.

## Reading notes

- **1 Introduction (p. 1-2).** Many people hope sparse autoencoders (SAEs) can "identify and enumerate" all features in a model, which presupposes a unique decomposition. The paper tests this by changing only the random seed. In the largest model, Llama 3 8B, only 30% of features are shared between two seeds.
- **2 Related work (p. 2-3).** Earlier work found ReLU SAEs with an L1 penalty stable across seeds. A positive result on matching features across Gemma 2 layers may have depended on every Gemma Scope SAE sharing one initialization seed (from personal communication).
- **3 Methods (p. 3-4).** Latents are matched one-to-one with the Hungarian algorithm, once on encoder vectors and once on decoder vectors. A latent is "shared" if both matchings pick the same partner and both cosine similarities are at least 0.7. By this rule 42% of 32K latents are shared between two SAEs on the sixth MLP of Pythia 160M. Both SAEs see the same data in the same order.
- **3, continued (Figure A1, p. 9).** The fraction called shared falls almost in a straight line as the threshold rises: by eye about 0.6 at a threshold of 0.5 and about 0.3 at 0.8. There is no flat region near 0.7. The three matching rules agree with each other above about 0.6.
- **4 Asymptotic trend (p. 4-5, Figures 2-3).** With nine seeds, about 35% of latents still appear in only one SAE. The authors say a power law with an offset fits better than one without, but give no parameters, fit statistic or intervals.
- **5 Are orphans interpretable? (p. 5-6, Figure 6, Table 1).** Explanations are scored by how well they predict where a latent fires (100 active and 100 inactive sequences). The mean score is 0.72. Latents shared by more seeds score higher on average, but many found in only one SAE also score well. Table 1 picks examples by maximizing the seed 1 score and minimizing the seed 2 score.
- **6 Ablations (p. 6, Figures 4-5).** Overlap falls with more latents and with more active latents (k), and rises with training. By eye from Figure 4, overlap goes from under 0.1 at 0.8B tokens to about 0.4 at 8B and about 0.6 at 80B. On GPT-2, Gated and L1 SAEs overlap more than TopK (by eye about 0.86, 0.83 and 0.75).
- **7 Conclusion (p. 7).** Features are "useful ways of cutting up the activation space", not a universal set. The cause given is the nonconvex loss and its many local optima.

## Reviews

These reviews are simulated. No real statistician wrote them.

### Reviewer 1: Biostatistician

**Summary.** Two SAEs that differ only in their random seed agree on a minority of features. The design is clean, but the reported numbers have almost no uncertainty attached.

**Strengths**
- A controlled comparison: same model, same data, same order, only the seed varies (section 3).
- All 36 pairs from nine seeds are analysed, not a chosen pair (section 4).
- Dose-response style ablations for dictionary size, k and training length (Figure 4).

**Weaknesses**
- The headline 30% for Llama 3 8B comes from one pair of seeds, with no interval and no repeat.
- The power law "with an offset" fits "significantly better" (p. 4-5), but no test, parameter or fit statistic is shown. The offset is an extrapolation from eight points.
- Table 1 is selected on the outcome: the authors maximize one score and minimize the other. It shows that such cases exist, not how common they are.

**Questions for the authors.** How variable is the 42% across the 36 pairs? Does the offset survive if you train for 80B tokens?

**What I gained.** A template for a reproducibility check on a fitted representation, and a reason not to trust one training run.

**What I still did not understand.** Whether a feature that goes missing in one seed changes any downstream conclusion.

**Scores.** Quality 3, Clarity 3, Significance 3, Value to this group 4, Overall 5, Confidence 4.

### Reviewer 2: Psychometrician

**Summary.** This is the factor-replication problem. The authors align two loading matrices and count the columns that replicate.

**Strengths**
- It handles the trivial indeterminacies properly: permutation by matching, scale by unit-norm decoder vectors (footnote 1).
- It requires agreement in both encoder and decoder, a stricter rule than matching loadings alone.
- It says plainly that orphan features can still be interpretable (section 5), so interpretability is not evidence of uniqueness.

**Weaknesses**
- The 0.7 cut-off drives the headline number. In Figure A1 the shared fraction falls steadily with the threshold and shows no natural break. The text's claim that the number is "essentially unchanged" is about the matching method, not the threshold.
- One-to-one matching cannot represent a feature in one SAE that splits into three in another. Split features are counted as orphans, although the two solutions may span the same subspace.
- Non-replication across local optima is not the same as non-identification of the model. The conclusion attributes everything to nonconvexity without testing whether the solutions have equal loss.

**Questions for the authors.** Do the two SAEs reach the same reconstruction loss? Do the orphans of one lie in the span of a few latents of the other?

**What I gained.** The clearest bridge from my field to this one. I could teach factor congruence with it.

**What I still did not understand.** Whether the authors think there is a true set of features that is poorly estimated, or no true set.

**Scores.** Quality 3, Clarity 3, Significance 4, Value to this group 4, Overall 6, Confidence 5.

### Reviewer 3: Ecologist

**Summary.** I read this as a species-inventory problem: nine surveys of one site, and a third of the species recorded in only one. The reading is attractive, but the paper does not test the "undersampled" explanation hard enough.

**Strengths**
- Several models, layers and positions are tested (Figure 5), so this is not one odd site.
- Figure 3 plots similarity against how often a latent fires, the first covariate I would ask for.
- The accumulation curve over seeds (Figure 2) is a good idea.

**Weaknesses**
- Survey effort matters a lot: overlap is about 0.6 at 80B tokens against 0.4 at 8B (Figure 4, right). Most results are at 8B, so part of the instability may be undertraining. The paper reports the trend and does not draw this conclusion.
- The text on firing rate contradicts itself. It says the most frequent latents are shared and the least frequent are not, then says many orphans fire more on average than fully shared latents (p. 5).
- Everything uses the Pile or one other dataset, and different data orders are never tested. Real replication would vary the sample too.

**Questions for the authors.** How much does overlap fall when the data also differ?

**What I gained.** A feature list is a sample, and its size says little about how complete it is.

**What I still did not understand.** What a "residual stream" SAE and an "MLP" SAE see differently, and why the ordering flips in Pythia.

**Scores.** Quality 2, Clarity 3, Significance 3, Value to this group 3, Overall 4, Confidence 3.

### Reviewer 4: Computational Bayesian

**Summary.** Multiple chains from dispersed starts land in different modes. That is a convergence diagnostic, and the paper is useful as one, but the algorithmic detail is thin.

**Strengths**
- The matching objective is standard and exact, and Figure A2 checks it against the simpler maximum-similarity rule.
- Code for the alignment is linked (section 8), and the SAE library is named.
- The setup is easy to restate in label-switching terms.

**Weaknesses**
- The SAE loss is never written down. There is no equation for TopK, the L1 penalty or the Gated variant, so the paper cannot be read without week 9.
- No loss values are reported for the seeds. Without them I cannot tell equally good modes from bad optimization.
- The abstract claims TopK is more seed-dependent "even when controlling for the level of sparsity", but section 6 gives no matched sparsity values.
- The legend of Figure 1 has "Equal" and "Different" the wrong way round compared with the text.

**Questions for the authors.** What are the final losses by seed? Would averaging or merging seeds give a better dictionary?

**What I gained.** I would now ask for several seeds before believing any feature.

**What I still did not understand.** Why k increasing should lower the overlap.

**Scores.** Quality 2, Clarity 2, Significance 3, Value to this group 3, Overall 4, Confidence 4.

### Reviewer 5: First-year PhD student

**Summary.** A short paper with one idea that I could follow almost to the end once I knew what an SAE was.

**Strengths**
- Seven pages, one question, and the answer is in the abstract.
- The shuffling argument on page 1 explains why matching is needed before anything else happens.
- Table 1 shows real explanations next to their similarity, which made "orphan" concrete.

**Weaknesses**
- Terms used without a definition: "TopK activation function", "JumpReLU", "expansion factor", "feature absorption", "detection scoring", "Gated SAE", "residual stream".
- The orange and blue labels in Figure 1 contradict the paragraph that describes them, and I lost time thinking I was wrong.
- The Figure 5 caption says "on the right" for both the left and the right panel.

**Questions for the authors.** If orphans are interpretable, are they errors or discoveries?

**What I gained.** I now see why "the model has a feature for X" is a stronger claim than it sounds.

**What I still did not understand.** The feature absorption argument in section 6.

**Scores.** Quality 3, Clarity 3, Significance 3, Value to this group 4, Overall 5, Confidence 3.

## Synthesis

**Pros.** Short, one clear question, and a direct match to factor indeterminacy, label switching and multi-start diagnostics. The design changes one thing at a time.

**Cons.** The headline number depends on a 0.7 threshold with no natural break (Figure A1). There is little uncertainty reporting. Losses are not compared across seeds. Overlap is still rising with training, so undertraining is a live alternative. Two figures have labelling mistakes.

**Where the reviewers disagree.** The psychometrician sees a replication failure that settles the identifiability question for practice. The ecologist and the computational Bayesian think undertraining and unreported losses leave the cause open.

**Prerequisites not covered in weeks 1-4.** SAE objective, L1 versus TopK sparsity, dictionary size and expansion factor, automated explanation scoring, feature splitting and absorption. Week 9 must cover the first three.

**Sections to assign.** All of it (pages 1 to 7), plus Figure A1. Warn readers that the Figure 1 legend labels appear to be swapped.

**Open problem.** Is there a true feature set that current training estimates badly, or are there many equally good decompositions?

**Discussion question.** Figure A1 shows the shared fraction falling smoothly with the threshold. What would you report in place of one percentage, and what would you need to see before calling a feature "real"?
