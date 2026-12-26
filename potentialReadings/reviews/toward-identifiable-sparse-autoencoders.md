# Toward Identifiable Sparse Autoencoders

Walter Nelson, Theofanis Karaletsos, Francesco Locatello. ICML 2026 (PMLR 306). arXiv:2605.31245v2, dated 3 Nov 2026. https://arxiv.org/abs/2605.31245
Week 10. Proposed role: main.

## Reading record

- Source: arXiv PDF (24 pages), converted with pdftotext. Tables 1 and 2 came out scrambled, so I read them from page images.
- Main text: read in full, sections 1 to 5 (pp. 1-10).
- Appendices: all read. A (error found after acceptance), B (proofs), C (guide to the Lean statements).
- Not read: references; the linked code and Lean repository. I followed the proofs but did not check every inequality.
- Version note: v2 replaces an assumption that was too weak in the accepted version. Assign v2, not the proceedings version.

## Reading notes

- **Section 1 and Figure 1 (pp. 1-2).** Treats an SAE as a statistical estimator for dictionary learning, not as something interpretable by assumption. Four ingredients for identifiability: low reconstruction error, dense sampling, distinct co-occurring concepts, diverse co-occurrence patterns.
- **Section 3.1, Definition 3.1 (p. 3).** "Nearly identifiable" means two independent trainings, given infinite data, yield codes within ε_z and dictionaries within ε_D of each other, up to order and sign. The authors call this a prerequisite for recovering true concepts, not proof of it.
- **Section 3.1, the "dark triad" (pp. 3-4).** Three obstacles: non-negative codes force opposite concepts to use two atoms; dictionaries may be ill-conditioned; near-linear encoders may be too weak to solve sparse coding.
- **Section 3.3, Theorem 3.2 (p. 4; proof B.1).** There exists a dictionary for which a second encoder gives the same reconstruction error with different supports. So a stable dictionary does not imply stable codes. The proof builds the dictionary by hand, placing all atoms in one k-dimensional subspace.
- **Section 3.3, Definition 3.3 and equation 7 (p. 5).** Approximate RIP (aRIP): any union of two *observed* supports must give a near-orthogonal sub-dictionary. The regularizer estimates the average squared deviation of Gram eigenvalues from 1. The definition itself concerns the worst deviation.
- **Theorem 3.6 (pp. 5-6; formal version p. 18).** With aRIP, rich and diverse supports, and small enough error, both dictionary and codes are near-identifiable, with bounds that go to zero with ε. Assumption A3 caps ε by a constant that shrinks with k and with the diversity constant ζ.
- **Section 3.4, equation 10 (p. 6).** A five-step encoder adapted from Gregor and LeCun (2010) replaces the near-linear one (iSAE-ME).
- **Table 1, synthetic (p. 6).** In the i.i.d. case, support overlap (IoU) between runs rises from 0.113 (TopK) to 0.997 (iSAE-ME); in the mixture case from 0.149 to 0.873.
- **Table 2, real activations (p. 7).** On Pythia-160M, IoU is 0.398 TopK, **0.631 AbsTopK**, 0.526 iSAE, 0.375 iSAE-ME. The best is the ablation with neither the regularizer nor the new encoder. On DINOv2, iSAE is best at 0.585 versus 0.519 for TopK. iSAE-ME has the lowest error and the worst stability in both.
- **Table 3, SAEBench (p. 8).** Downstream differences are small: sparse probing 0.906-0.909 for all models. TopK is best on probing and on spurious correlation removal.
- **Section 5 (pp. 9-10).** Admits stability on real data is "far from perfect", tests one LLM layer at one dictionary size (4096, k = 40), and blames optimization without testing that.
- **Appendix A (p. 13).** While formalizing the proof in Lean, the authors found assumption A4 too weak and replaced it. **Appendix C (pp. 21-24)** says what the formal proof does not cover: the probabilistic step from A4′ is argued on paper only.

## Reviews

These five reviews are simulated. No real statistician wrote them.

### Reviewer 1: Biostatistician

**Summary.** The paper defines run-to-run identifiability for SAEs, proves it holds under conditions, and tests three modifications. The theory is honest about its limits. The real-data evidence does not support the headline as cleanly as the abstract suggests.

**Strengths.**
- The additive ablation (TopK, AbsTopK, iSAE, iSAE-ME) works like a component trial, so each change can be judged separately.
- Unfavourable results are printed: iSAE-ME is less stable than plain TopK on Pythia (IoU 0.375 versus 0.398).

**Weaknesses.**
- "We fit multiple SAEs" with different seeds (p. 6), but the number of runs is never given, and Tables 1-3 have no standard errors. This is a paper about between-run variation that does not report between-run variation.
- The abstract says the changes together yield "improved stability". On Pythia the regularizer lowers IoU from 0.631 to 0.526 and the encoder lowers it again to 0.375.
- Differences such as 0.907 versus 0.906 in Table 3 are discussed as if meaningful.

**Questions for the authors.** How many seeds and pairs? What is the between-pair spread of IoU?

**What I gained.** A clear endpoint for reproducibility, separate for dictionary and codes.

**What I still did not understand.** What IoU two unrelated dictionaries would give by chance.

**Scores.** Quality 2, Clarity 3, Significance 3, Value to this group 3, Overall 4, Confidence 4.

### Reviewer 2: Psychometrician

**Summary.** This is factor-analysis identifiability restated for sparse, overcomplete loadings, and it is the week's most natural paper for me. It separates agreement between runs from correctness of the construct and says so plainly.

**Strengths.**
- Definition 3.1 handles sign and order indeterminacy exactly as we handle rotation and reflection of factors.
- Theorem 3.2 and Table 2 make a point I will reuse: loadings can agree (DCS 0.813) while scores do not (IoU 0.398).
- Page 9 states that satisfying aRIP does not show recovery of a true data-generating process.

**Weaknesses.**
- Stability is reliability, not validity. Table 3 is the only validity evidence, and stability does not track it: AbsTopK is most stable on Pythia yet scores worse than TopK on all four measures.
- The support for the "four ingredients" is a sufficiency proof. Nothing shows they are necessary.

**Questions for the authors.** Would a stable but wrong dictionary be detected by any metric here?

**What I gained.** The right vocabulary for asking whether SAE features are constructs.

**What I still did not understand.** How to choose the number of atoms K, which is fixed at 4096 throughout.

**Scores.** Quality 3, Clarity 3, Significance 4, Value to this group 4, Overall 6, Confidence 4.

### Reviewer 3: Ecologist

**Summary.** Results on simulated data are nearly perfect and results on real activations are not. The paper reports this gap but does not explain it.

**Strengths.**
- aRIP is stated relative to the observed distribution P(x), so the guarantee is explicitly local to the sample. Page 5 says so.
- Testing a language model and a vision model with the same settings is a modest check on transfer.

**Weaknesses.**
- Synthetic data are noiseless, with i.i.d. codes and the correct K and k supplied to the model. Real activations have none of these. The method ranking reverses between Tables 1 and 2.
- One small LLM (160M parameters), one layer, one corpus.
- The assumption that every atom can be isolated by two supports sharing only it (A2) looks doubtful for rare or strongly co-occurring features. It is not checked on real data.

**Questions for the authors.** Which features are unstable: the rare ones?

**What I gained.** A caution about validating methods on simulations that match their assumptions.

**What I still did not understand.** Whether stability would survive a change of corpus.

**Scores.** Quality 2, Clarity 2, Significance 2, Value to this group 2, Overall 3, Confidence 3.

### Reviewer 4: Computational Bayesian

**Summary.** A precise objective, a precise definition, an explicit finite-ε bound and a partly machine-checked proof. The gap between the bound and the experiments is the main defect.

**Strengths.**
- The oracle comparison is excellent design. Running orthogonal matching pursuit on the learned dictionary separates a bad dictionary from a bad encoder.
- Appendix A discloses an error in the accepted proof, repairs it, and lists what Lean does not verify.
- The regularizer (equation 7) is a one-sample trace estimate, cheap and easy to implement.

**Weaknesses.**
- The bound is never evaluated numerically. A3 needs ε at most ζ√(1−δ)α(δ) / (8√k(α(δ)+2)). With k = 40 and unit-norm inputs whose MSE is about 0.15-0.24, the condition almost certainly fails, so Theorem 3.6 probably says nothing about Table 2.
- The regularizer controls an average eigenvalue deviation; the theorem needs the worst case δ < 1. The reported R_S is not δ.
- "Optimization" is offered as the cause of iSAE-ME's instability (p. 8) with no diagnostic.

**Questions for the authors.** What are δ, ζ and the resulting bound for the Pythia SAEs?

**What I gained.** A template for separating amortization error from model non-identifiability, which I know from variational autoencoders.

**What I still did not understand.** How the auxiliary loss for dead concepts interacts with stability.

**Scores.** Quality 3, Clarity 3, Significance 3, Value to this group 4, Overall 5, Confidence 4.

### Reviewer 5: First-year PhD student

**Summary.** I followed the question and Figure 1. I lost the argument in section 3.3 and recovered it at the tables.

**Strengths.**
- The three-item "dark triad" list (pp. 3-4) tells me what each later section fixes.
- The paragraph after Definition 3.1 gives the definition again in words.

**Weaknesses.**
- Terms used without enough explanation: "mutual coherence", "restricted isometry property", "pushforward", "amortized inference", "left inverse of the decoder", "residual streams", "dead concepts".
- The paragraph on choosing the 2k largest coefficients to find "maximally interactive" supports (p. 5) lost me completely.
- SCR and TPP are explained only in a table caption.

**Questions for the authors.** Can you show one feature that is stable and one that is not? No feature is ever shown.

**What I gained.** The idea that retraining is a test any interpretation should pass.

**What I still did not understand.** Why absolute-value TopK helps stability on Pythia while the theory-based penalty hurts it.

**Scores.** Quality 3, Clarity 2, Significance 3, Value to this group 3, Overall 3, Confidence 2.

## Synthesis

**Pros.** Asks the group's own question in its own language. Separates dictionary stability from code stability. Definition 3.1 and the oracle comparison are reusable. Unusually honest about its proof error and about stability not being truth.

**Cons.** The proposed components do not improve stability on LLM activations beyond AbsTopK, which is prior work. No seed counts or uncertainty. The theorem's error condition is not checked and probably fails on real data. No example features.

**Where the reviewers disagree.** The psychometrician (6) values the framing and accepts sufficiency proofs. The ecologist (3) sees a method validated on matching simulations. The computational reviewer (5) forgives the empirical gap because of the oracle design. The student (3) cannot get through section 3.3 alone.

**Prerequisites not covered in weeks 1-4.** What a TopK SAE is (week 9), restricted isometry and mutual coherence, orthogonal matching pursuit, amortized inference.

**Exact sections to assign.** Sections 1, 3.1, 3.2, Theorem 3.2 with its discussion, Definition 3.3, the statement of Theorem 3.6, section 4 with Tables 1-2, section 5, Appendix A. About 10 pages. Skip B and C, and tell readers they may skip "Measuring aRIP".

**One open problem.** Why does the more expressive encoder give near-perfect stability on synthetic data but the worst stability on real activations? Is that optimization, wrong K, or real features that are not sparse linear directions?

**One discussion question.** If two runs agree on a dictionary but not on codes, which of our usual claims about a "feature" survive?
