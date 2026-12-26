# Priors in Time: Missing Inductive Biases for Language Model Interpretability

Ekdeep Singh Lubana, Can Rager, Sai Sumedh R. Hindupur, Valérie Costa, Greta Tuckute, Oam Patel, Sonia Krishna Murthy, Thomas Fel, Daniel Wurgaft, Eric J. Bigelow, Johnny Lin, Demba Ba, Martin Wattenberg, Fernanda Viegas, Melanie Weber, Aaron Mueller. arXiv preprint 2511.01836v3, 24 Nov 2025 (marked "Preprint"). https://arxiv.org/abs/2511.01836
Week 9. Proposed role: optional.

## Reading record

- Source: arXiv PDF v3 (66 pages), converted with pdftotext. Parts of pp. 10-11 converted to scrambled overlapping text, so I read pp. 7, 10 and 11 as page images.
- Main text: read in full, sections 1 to 8 (pp. 1-17).
- Appendices read: A (methods), B (training), F and G (ablation, split dictionary), H (proofs), I (priors for each SAE type).
- Appendices C, D and E are almost entirely figures. I read all captions and text but did not view the images.
- Not read: references; the code and the interactive demo.

## Reading notes

- **Section 1 (pp. 1-3).** Claim: SAEs treat each token position as independent, while model activations are strongly correlated across positions.
- **Section 3, Figure 2 (pp. 3-4).** In Gemma-2-2B and Llama-3.1-8B, estimated intrinsic dimension rises with position, similarity between positions depends on position, and up to 80% of the variance at a position lies in the span of the previous 500 tokens.
- **Section 4, Proposition 4.1 (p. 5; proof H.1).** The SAE objective is a sum over tokens. Read as a log posterior, squared error is the log likelihood and the sparsity penalty is a log prior that factorizes over time. So the prior is i.i.d. across tokens.
- **Section 4, Proposition 4.2 (p. 5; proof H.2).** If the sparsity budget K is below the local dimension of the data manifold, nearby points must use different sets of latents.
- **Appendix I, Table 6 (p. 64).** Gives a prior for each SAE type: Laplace for ReLU with an L1 penalty; uniform over supports of size K for TopK; random support size for JumpReLU and BatchTopK.
- **Section 5, equations 3-4 (pp. 6-7).** Temporal Feature Analysis splits an activation into a predictable part, formed by attention over earlier tokens, and a sparse "novel" part from a standard SAE on the remainder. The residual is still assumed i.i.d., as the authors say.
- **Section 5, Tables 1-3 (p. 7).** Reconstruction matches SAEs (NMSE 0.139 on web text for both BatchTopK and Temporal). The predictable part has about 80% of the norm but explains only 11-17% of the variance.
- **Section 6.1, Figure 7c (p. 10).** On 50 GPT-5-written stories, similarity of predictable codes is 0.56 within an event and -0.04 across events. For TopK it is 0.13 and 0.02.
- **Section 6.2, Figure 8 (p. 11).** On 50 garden-path sentences, verb-to-subject similarity of predictable codes is 0.47, against 0.44 in controls. TopK moves from 0.09 to 0.38.
- **Section 6.3 (pp. 12-13).** Editing the predictable code changes next-token predictions as expected for 4 of 9 graph nodes. The text says no other representation can do this. Appendix D.5 says 2 of those 4 also respond to editing the novel code.
- **Section 8.1 (pp. 15-17).** Training can fail, often on Llama with TopK. The predictable part does not dominate at 81% depth. The authors compare the method to a Kalman filter.
- **Appendix E (p. 46).** The Llama SAEs "are not finished training", so those results are described as impressions only.

## Reviews

These five reviews are simulated. No real statistician wrote them.

### Reviewer 1: Biostatistician

**Summary.** A clear hypothesis with a set of demonstrations chosen to display it. Most of the evidence is pictures and point averages on small synthetic test sets.

**Strengths.**
- Figure 2 establishes the problem before proposing a method, and compares with a stationary surrogate.
- A prediction-only ablation is reported (Table 1, Appendix F), and it does worse, as it should.

**Weaknesses.**
- The stories, their event labels and the garden-path sentences were all written by GPT-5. Fifty items each, no intervals, and no independent human annotation beyond a qualitative look.
- The causal test succeeds on 4 of 9 nodes in one displayed setup, and the main text overstates the contrast with the novel code (Appendix D.5).
- Section 6 says the Gemma SAEs come from layer 15; Appendix B says layer 12.

**Questions for the authors.** What is the between-story variance of the within-versus-across contrast?

**What I gained.** A good example of checking model assumptions against data first.

**What I still did not understand.** What decision would change if I used this instead of an SAE.

**Scores.** Quality 2, Clarity 3, Significance 3, Value to this group 3, Overall 3, Confidence 3.

### Reviewer 2: Psychometrician

**Summary.** This is the move from exploratory factor analysis on pooled occasions to dynamic factor analysis. I liked it a great deal, though naming a component "predictable" does not validate it as meaning.

**Strengths.**
- Appendix I states the implied prior for each SAE variant in a table. That is the most useful page in the paper for us.
- The two components show convergent and discriminant patterns: CKA with slow activity is 0.75 for predictable and 0.19 for novel codes; with fast activity 0.18 and 0.75 (Table 4).

**Weaknesses.**
- Those patterns are close to guaranteed, since the predictable part is an average over earlier tokens and must be smooth.
- Intrinsic dimension is the effective rank *across sequences* at a position (A.3). It is read as the number of concepts needed *within* one activation. Those are different quantities.
- No check that the split is stable over retraining, although section 8.1 reports a competition between components.

**Questions for the authors.** Do two runs assign the same information to the predictable part?

**What I gained.** The link between an SAE penalty and a prior, written out.

**What I still did not understand.** How to label a predictable code, which has no feature cards.

**Scores.** Quality 3, Clarity 3, Significance 4, Value to this group 4, Overall 5, Confidence 4.

### Reviewer 3: Ecologist

**Summary.** Tokens in a document are repeated measures, and SAEs treat them as independent samples. Any ecologist who has been told off for pseudoreplication will see the point at once.

**Strengths.**
- The autocorrelation plots (Figure 2b, f) are what I would draw first for any time series.
- Results are repeated on code (D.2) and on chat from an instruction-tuned model that the tool was not trained on (section 7.1).

**Weaknesses.**
- Test material is very simple: children's stories under 100 tokens and nine-node graphs.
- The method fails to give a dominant predictable part in deeper layers (Figure 14). The authors call this "a feature, not a bug" without evidence.

**Questions for the authors.** Does it find structure in long natural documents with unclear boundaries?

**What I gained.** A ready analogy to first-order dependence in monitoring data.

**What I still did not understand.** Whether ignoring dependence biases SAE features or only makes them inefficient.

**Scores.** Quality 3, Clarity 3, Significance 3, Value to this group 4, Overall 5, Confidence 3.

### Reviewer 4: Computational Bayesian

**Summary.** The title promises priors and the paper does deliver a MAP reading of SAEs. The argument then overreaches: an i.i.d. prior does not stop the estimates from being correlated.

**Strengths.**
- The likelihood and prior are written down (equations 13-15), so the claims can be checked.
- The conditional structure is honest: the residual is still i.i.d., and p. 7 says one can reasonably doubt that.

**Weaknesses.**
- A factorized prior is weak against an informative likelihood. SAEs reconstruct as well as the temporal model (Table 1), so the prior does not prevent fit. What it changes is which of many codes is chosen, and the paper does not separate those effects.
- MAP under a penalty is not posterior inference, and the encoder constraint is dropped from the prior argument (H.1). BatchTopK couples tokens through a shared budget; the proof removes this with a Lagrange multiplier.
- There is no simple baseline. A moving average or a linear state-space model of the activations would also produce smooth paths and block structure.
- UMAP path length (tortuosity) is measured in an embedding that distorts distance.

**Questions for the authors.** How much of Figure 7 does an exponential moving average reproduce?

**What I gained.** A useful exercise: write the generative model behind each SAE.

**What I still did not understand.** Why attention was chosen over a Kalman-style model the authors themselves mention.

**Scores.** Quality 2, Clarity 3, Significance 3, Value to this group 4, Overall 4, Confidence 5.

### Reviewer 5: First-year PhD student

**Summary.** I understood the Harry Potter figure and the garden-path example. The rest moves through many ideas from neuroscience that I do not have.

**Strengths.**
- Figure 1 states the whole argument in one sentence of text.
- "The old man the boat" is a perfect example of why context matters.

**Weaknesses.**
- Lost me: "tangent space", "C¹ manifold", "CKA", "tortuosity", "UMAP", "temporal straightening", "direct logit attribution", "rank sparsity", "percolation".
- Assumes I know TopK, BatchTopK and JumpReLU SAEs before it starts.
- Table 3's explanation of why one part wins on NMSE and the other on variance explained did not make sense to me.

**Questions for the authors.** What does one predictable feature look like in words?

**What I gained.** SAEs make assumptions, even though they are presented as assumption-free.

**What I still did not understand.** What to do with the predictable part once I have it.

**Scores.** Quality 3, Clarity 2, Significance 3, Value to this group 2, Overall 3, Confidence 2.

## Synthesis

**Pros.** The only reading in this batch that speaks directly in Bayesian terms about SAEs. Prior-by-prior table for SAE variants. Shows dependence in activations before modelling it. Fits a familiar idea: dynamic versus static factor models.

**Cons.** Treats an i.i.d. prior as if it ruled out correlated estimates. No smoothing baseline. Evaluation is small, synthetic and largely visual. Main text and appendix disagree on the causal test and on the layer. Not usable as an introduction to SAEs.

**Where the reviewers disagree.** The psychometrician and ecologist (5 each) value the framing. The computational Bayesian (4) finds the central inference loose, yet rates it highly for discussion. The biostatistician and student (3 each) see thin evidence and heavy jargon.

**Prerequisites not covered in weeks 1-4.** What an SAE is and its variants (needs a week 9 main reading first), MAP estimation of sparse coding, attention as smoothing (week 1 helps), CKA.

**Exact sections to assign.** Sections 1, 2, 3, 4 and 5 through equation 4 (pp. 1-7), Table 6 in Appendix I (p. 64), and Figure 7 with its caption. Skip Proposition 4.2, section 7 and Appendices C-G.

**One open problem.** Can we write a proper generative model for a sequence of activations, with dependence across tokens, and do inference in it at the scale SAEs reach?

**One discussion question.** If an i.i.d. prior and a temporal prior reconstruct the activations equally well, what evidence should decide between them?
