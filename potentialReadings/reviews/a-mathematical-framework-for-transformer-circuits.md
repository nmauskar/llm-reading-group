# A Mathematical Framework for Transformer Circuits
- Authors: Elhage, Nanda, Olsson, Henighan, Joseph, Mann, ... Olah (Anthropic)
- Year: 2021 (22 December 2021), with author comments and a correction added later (follow-up summary dated February 2023)
- Venue: Transformer Circuits Thread (Anthropic's own web series; no outside peer review is mentioned)
- Link: https://transformer-circuits.pub/2021/framework/index.html
- Week 8, proposed role: main

## Reading record
- Status: read in full.
- Source: the HTML page, extracted to text (about 19,400 words including appendices).
- Read: every section of the main text, including Related Work, the Comments and Replications section, and the Correction.
- Appendices read: Additional Intuition and Observations, Notation, Technical Details (all of them).
- Figures: some equations and results exist only as images. I opened the two term-importance tables, the QK/OV eigenvalue scatter, and the original-versus-corrected composition plot. I did not open the other 24 figures.
- Not read: the interactive attention diagrams, the linked pages of "Large QK/OV entries", the videos, the companion exercises, the reference list.

## Reading notes
- **Summary of Results.** Zero-layer models give bigram statistics; one-layer attention-only models are "an ensemble of bigram and skip-trigram" models; two-layer models compose heads into induction heads.
- **Model Simplifications.** MLP layers are removed, which the authors call "a major weakness of our work". Biases and layer norm are ignored in the algebra.
- **Virtual Weights and the Residual Stream.** Each layer adds its output to a running sum, so any two layers are linked by "virtual weights" W_I^2 W_O^1. The stream has no privileged basis: rotating it and all weights that touch it leaves the model unchanged.
- **Attention Heads as Information Movement.** A head is h(x) = (A ⊗ W_O W_V) x with A = softmax(x^T W_Q^T W_K x). A says where to move information, W_OV says what to move. Only the products W_OV and W_QK matter; keys, queries and values are "superficial".
- **Zero-Layer Transformers.** T = W_U W_E, best used to approximate bigram log-likelihoods.
- **One-Layer Models.** Path expansion gives a direct term plus one term per head, A^h ⊗ (W_U W_OV^h W_E). The QK and OV circuits are vocabulary-by-vocabulary matrices with about 2.5 billion entries each, but rank only 64 or 128. The authors warn about the "usual issues" of correlated variables and "fungibility" between heads.
- **Skip-Trigram "Bugs".** One head factors f(a,b,c) as f1(a,b) f2(a,c), so raising "keep ... in mind" and "keep ... at bay" also raises "keep ... in bay".
- **Detecting Copying Behavior.** Positive eigenvalues of W_U W_OV W_E are used as a copying score; 10 of 12 heads score as copying. The authors say this is not "dispositive proof", because eigenvectors need not be orthogonal.
- **Do We "Fully Understand" One-Layer Models?** They compare it to understanding "the weights of a giant linear regression".
- **Three Kinds of Composition.** Q-, K- and V-composition. The first two change where a head looks, the third creates "virtual heads".
- **Induction Heads.** A previous-token head feeds the key of a second-layer head, giving [a][b] ... [a] -> [b]. It also works on repeated random tokens. In the eigenvalue scatter the induction heads sit near (1, 1).
- **Term Importance Analysis (tables, viewed as images).** Direct path 1.8 nats; 24 individual heads 5.2 nats; 144 virtual heads 0.3 nats. Layer 1 heads are worth 0.05 nats if layer 2 is already in, but 1.3 nats if it is not.
- **Where Does This Leave Us?** MLP layers hold about two thirds of a standard transformer's parameters, so less than a third is within reach of this method.
- **Correction.** A library bug computed the wrong Frobenius norm. The corrected plot shows visibly more Q- and K-composition than the one the text discusses. The body text was not rewritten.
- **Technical Details.** Usually 12 heads with d_head = 64, 2048-token context. No confidence intervals or repeated training runs are reported.

## Reviews
These five reviews are simulated. No real person wrote them.

### Reviewer 1: Biostatistician
**Summary.** The paper rewrites attention-only transformers as sums of paths and then explains one two-layer model by hand. The algebra is sound. The empirical part is a case report.

**Strengths**
- The Term Importance tables report effects in nats, with the reference condition stated for each. The order dependence (layer 1 heads: 0.05 versus 1.3 nats) is shown, not hidden.
- The repeated random token test for induction heads is a proper attempt to break the hypothesis.
- The authors ask whether their scatter plot is circular, and answer the objection.

**Weaknesses**
- "We'll reverse engineer a single two-layer model." That is n = 1. No other seeds, no spread.
- The headline diagram was wrong and the correction shows more composition. The text still says composition comes from "only with one layer 0 head". [Corrected by verifier: word order of the quotation.]
- The skip-trigram examples are the largest entries among billions, picked by people. The "bugs" are described as "slightly cherry-picked".

**Questions for the authors.** How often does this structure appear over 20 training seeds? What would the random-token test show for heads you did not label as induction heads?

**What I gained.** A clear picture of what an "effect" of a model component means, and why it depends on what else is switched on.

**What I still did not understand.** How the baseline "for random matrices of the same shapes" was computed, and how variable it is.

**Scores.** Quality 2, Clarity 3, Significance 3, Value to this group 3, Overall 4, Confidence 3.

### Reviewer 2: Psychometrician
**Summary.** This is an identifiability paper in disguise. It says keys, queries and values are arbitrary, and only certain matrix products have meaning.

**Strengths**
- "Keys, queries and value vectors are, in some sense, superficial" is exactly rotational indeterminacy of factor loadings, and they respond correctly by working with W_OV and W_QK.
- The privileged-basis discussion (Activation Properties) tells you which quantities it even makes sense to interpret.
- The "copying" section treats a construct seriously: it lists eigenvalues, the diagonal, and top-k self-increase as rival indicators, and gives a case where the main one fails.

**Weaknesses**
- After admitting that no formalization of copying is robust, they use the eigenvalue score anyway to declare 10 of 12 heads copying. The rival indicators are described but not tabulated.
- "Fungibility" between heads is mentioned in one sentence. That is non-identification between heads, and it undermines reading any single head's weights.

**Questions for the authors.** What is the agreement between your three copying measures over heads? If two heads can trade roles, what is the unit of interpretation?

**What I gained.** The best single statement I have seen of what is and is not identified in a transformer. It sets up week 10 perfectly.

**What I still did not understand.** Whether the QK scores have any comparable scale between queries. They say there is no clear answer.

**Scores.** Quality 3, Clarity 3, Significance 4, Value to this group 4, Overall 6, Confidence 4.

### Reviewer 3: Ecologist
**Summary.** A careful study of an organism that does not exist in the wild. Real models have MLP layers, and these do not.

**Strengths**
- The limits are stated openly: MLP layers are two thirds of parameters, and even the remaining third is partly out of reach.
- The skip-trigram lists (LaTeX, HTML, Python indentation) show how the training data and the tokenizer leave marks in the weights.

**Weaknesses**
- Claims about large models ("we actually see some analogous attention heads") carry no data here. They point to a later paper.
- The training data is described in one line, by citing Kaplan et al. Since what is found is mostly corpus statistics, that matters.
- The visible behaviour is shown on one paragraph of Harry Potter plus random tokens.

**Questions for the authors.** Would the same heads appear with a different corpus or tokenizer? How much of the taxonomy is a product of code-heavy web text?

**What I gained.** Weights can be read as a compressed table of the corpus.

**What I still did not understand.** Why I should expect the attention-only result to carry over once MLPs are present.

**Scores.** Quality 2, Clarity 2, Significance 3, Value to this group 2, Overall 3, Confidence 3.

### Reviewer 4: Computational Bayesian
**Summary.** Linear algebra done well: expand a product, name the terms, freeze the nonlinearity. This is the reading that finally made the architecture simple for me.

**Strengths**
- The head equation h(x) = (A ⊗ W_O W_V) x and the mixed-product rule let you do every later derivation with pencil and paper. The Notation appendix gives shapes for every object.
- The term-ablation algorithm (steps 1 to n, replaying stored activations) is given exactly and can be reimplemented.
- The low-rank tricks (eigenvalues of AB equal those of BA) are practical, and the Correction explains precisely how misusing one caused the bug.

**Weaknesses**
- The QK circuit for layer two needs a 6-dimensional tensor and is explained in one paragraph and one image.
- Freezing attention patterns removes the only nonlinearity. That is a definition of "linear effect", not an approximation with a stated error.
- No code for the trained models or loss values for the full model are given on the page.

**Questions for the authors.** What is the reconstruction gap when layer norm scaling is dropped?

**What I gained.** I can now derive a two-layer model's logits on a whiteboard.

**What I still did not understand.** Nothing major; the (4,2)-tensor notation took three attempts.

**Scores.** Quality 3, Clarity 4, Significance 4, Value to this group 4, Overall 5, Confidence 4.

### Reviewer 5: First-year PhD student
**Summary.** The first half is demanding but teachable. I got lost in the two-layer part, and the page is far too long for one week.

**Strengths**
- The build-up from zero to one to two layers. Zero layers being a bigram table is a great first step.
- The comparison [b] ... [a] -> [b] against [a][b] ... [a] -> [b] tells you in one line what depth buys.

**Weaknesses**
- Lost at: "Mathematicians call such linear maps (2,2)-tensors"; "Each term will be of the form A_q ⊗ A_k ⊗ W"; "the term Id ⊗ A^{h-1} ⊗ W".
- "In superposition" is used in the bandwidth section without a definition.
- The erratum comes hundreds of lines after the wrong diagram. On first read I learned the wrong conclusion.
- Olsson et al. on induction heads is in week 7, one week before the paper that defines them.

**Questions for the authors.** Could the K-composition example be worked through with three tokens and real numbers?

**What I gained.** What an attention head does, in words I can repeat.

**What I still did not understand.** How the logit and QK expansions fit together in the two-layer case.

**Scores.** Quality 3, Clarity 2, Significance 3, Value to this group 3, Overall 4, Confidence 3.

## Synthesis
**Pros.** Gives the vocabulary (residual stream, QK and OV circuits, composition, privileged basis) that weeks 8 to 10 assume. Turns a hard identification question into clear algebra. Honest about its limits.

**Cons.** One two-layer model, no seeds or uncertainty. No MLPs. A corrected figure contradicts part of the uncorrected text. Long, and the tensor notation gets hard at two layers.

**Where the reviewers disagree.** The psychometrician and the computational Bayesian value the algebra and see the toy setting as a strength. The ecologist thinks results about attention-only models say little about real ones. The biostatistician accepts the framework but not the evidence.

**Prerequisites not covered in weeks 1 to 4.** Kronecker products and the mixed-product rule; SVD and eigenvalues of non-symmetric matrices; ablation. Ferrando et al. section 2 (week 1) already introduces some of this vocabulary.

**Sections to assign.** Summary of Results; Transformer Overview; Zero-Layer; One-Layer up to and including Skip-Trigram "Bugs" and Detecting Copying Behavior; Three Kinds of Composition; Induction Heads; Term Importance Analysis; and the Correction, read next to the composition diagram. Optional: Path Expansion of Attention Scores, Notation appendix. Skip Related Work and the MLP appendix. Consider moving the Induction Heads section to week 7, before Olsson et al.

**Open problem.** How to extend the path expansion through MLP layers, where the nonlinearity cannot be frozen away.

**Discussion question.** Layer 1 heads are worth 0.05 nats or 1.3 nats depending on what is already in the model. What would a principled definition of "the importance of a component" look like?
