# Towards Monosemanticity: Decomposing Language Models With Dictionary Learning
- Authors: Bricken, Templeton, Batson, Chen, Jermyn (core), and others including Olah (Anthropic)
- Year: 2023 (4 October 2023)
- Venue: Transformer Circuits Thread (Anthropic's own web series). Includes a short outside replication by Neel Nanda.
- Link: https://transformer-circuits.pub/2023/monosemantic-features
- Week 9, proposed role: main

## Reading record
- Status: read in full.
- Source: the HTML page, extracted to text (about 25,600 words with appendices).
- Read: all of the main text, the outside comment by Nanda, and every appendix (Feature Proxies, Ablations, Rubric, Density Histograms, Training Advice, Automated Interpretability).
- Not read: the reference list; the figures as images (I relied on the text and captions); the interactive feature browser and run tables.

## Reading notes
- **Introduction and Summary.** Splits the activations of a 512-neuron layer into 512 to 131,072 "features" with sparse autoencoders trained on 8 billion activation vectors. Most of the analysis uses one run, A/1, with 4,096 features.
- **Features as a Decomposition.** x ≈ b + Σ f_i(x) d_i, with f = ReLU(W_e(x - b_d) + b_e). They call it "just a linear matrix factorization" of the dictionary-learning kind.
- **Why not architectural approaches?** A one-neuron example: cross-entropy is ln 2 ≈ 0.7 if the neuron mixes two features and (3/4) ln 3 ≈ 0.8 if it represents one. So models prefer mixed neurons even without superposition.
- **Using Sparse Autoencoders.** They avoid stronger dictionary-learning methods on purpose, since those might recover features "which the model itself cannot access".
- **How can we tell if the autoencoder is working?** No satisfactory metric was found. Total information did not track interpretability.
- **Arabic Script Feature.** Arabic is 0.13% of tokens but 81% of the tokens where the feature fires, and 98% at high activation. Correlation with the proxy is 0.74. The best match in a second model has correlation 0.91. Correlations with proxies elsewhere: DNA 0.8, Hebrew 0.55, base64 0.38. The authors say these cases are cherry-picked.
- **Manual Human Analysis.** One annotator, an author, described as blinded, scored 412 intervals from 162 features and neurons. Median 12 of 14 for features, 0 for neurons.
- **Automated Interpretability.** A language model explains a feature and then predicts its activations. For logits, accuracy is 74% for features and 58% for neurons (chance 50%).
- **How much is explained?** 79% of the loss reduction due to the layer is recovered by A/1; 94.5% by the largest run. "A significant grain of salt." The appendix calls the percentage an overestimate, since the baseline is weak.
- **Model or data?** They train the same autoencoder on a model with shuffled weights. It finds many single-token features. In the appendix, the random model gets a higher median automated score than the real one.
- **Feature Splitting.** One base64 feature at 512 becomes three at 4,096 and "many more" at 16,384. The refinement is not a tree. They conclude the number of features may not be well-posed.
- **Universality.** Median best-match correlation between two seeds is 0.72 for features and 0.46 for neurons.
- **Finite State Automata.** Features that trigger one another through generated tokens, for example a four-node HTML loop.
- **Discussion.** The L1 penalty may favour "local codes" (a separate "the in physics" feature) over compositional ones.
- **Density Histograms.** 168 dead and 292 ultra-low-density features in A/1 are excluded. The latter are called "an artifact of the autoencoder training process".
- **Training Advice.** Full loss, dead-neuron resampling steps, and hyperparameter advice. Target of fewer than 10 or 20 active features. No rigorous ablations.

## Reviews
These five reviews are simulated. No real person wrote them.

### Reviewer 1: Biostatistician
**Summary.** Rich, honest case series with a real negative control. The headline comparison rests on one annotator.

**Strengths**
- The shuffled-weights model is a proper control for "this is only in the data", and they report that it beats the real model on median automated score.
- They sample over the whole range of activations, not only the top examples, and say why.
- Pinning a feature on and ablating it are interventions, not correlations.

**Weaknesses**
- The human scores come from one rater who is an author. Calling this "blinded" is generous when features and neurons look so different. No second rater, no agreement statistic.
- 412 intervals are nested in 162 units. The median is given without uncertainty or any nod to clustering.
- 460 of 4,096 features are excluded before analysis. The reason is sensible, but it follows inspection.

**Questions for the authors.** What does a rater from outside the team give on 50 random features?

**What I gained.** How to set up a control for interpretability claims.

**What I still did not understand.** How "79% of loss" should be read when the appendix says a small network trained from scratch can match it.

**Scores.** Quality 3, Clarity 3, Significance 4, Value to this group 4, Overall 5, Confidence 4.

### Reviewer 2: Psychometrician
**Summary.** An exploratory factor analysis with more factors than items and an L1 penalty. The authors sense every classic problem and solve none.

**Strengths**
- Feature splitting is the number-of-factors problem in plain view. They say the correct number "may not be well-posed".
- Their five claims for each feature (specific, sensitive, causal, not a neuron, universal) are a validity argument: convergent, discriminant and predictive.
- Match across two seeds is a replication study of the factors themselves.

**Weaknesses**
- Median best-match correlation of 0.72 is the maximum over about 4,000 candidates, and half of the features do worse. "Relatively universal" is generous.
- No uniqueness or identifiability condition is stated for the decomposition. Two seeds of the autoencoder on the same model are not compared.
- The rubric gives points for the rater's own confidence.

**Questions for the authors.** Holding the model fixed, how many features survive a new autoencoder seed?

**What I gained.** The best bridge from factor analysis to LLMs I know.

**What I still did not understand.** Whether three base64 features are three constructs or one construct cut in three.

**Scores.** Quality 3, Clarity 4, Significance 4, Value to this group 4, Overall 6, Confidence 5.

### Reviewer 3: Ecologist
**Summary.** Wonderful natural history of one small creature. I am less sure what it says about the ecosystem.

**Strengths**
- The features reveal the corpus: PLOS ONE citations, IRC logs about Linux, licence text. They notice that at least 1 in 10,000 tokens is a PLoS abbreviation.
- They ask directly whether features tell us about the model or the data.
- Density histograms show that rarer features keep appearing as the dictionary grows. That is a species accumulation curve that has not levelled off.

**Weaknesses**
- One layer, one architecture, one corpus. They admit that linearity is more likely here than in deeper models.
- The four showcase features are the easiest possible: scripts and character sets with sharp borders.

**Questions for the authors.** Could one estimate the number of unseen features from the density curve?

**What I gained.** A view of features as species, with detection limits.

**What I still did not understand.** What happens to rare concepts that never get a feature.

**Scores.** Quality 3, Clarity 4, Significance 3, Value to this group 3, Overall 4, Confidence 3.

### Reviewer 4: Computational Bayesian
**Summary.** The method is sparse coding with an amortized encoder. The objective is clear, the tuning is craft.

**Strengths**
- Loss, constraints, biases, optimizer details and the resampling algorithm are all in the appendix. I could implement it.
- The amortization is called what it is: "a linear, amortized approximation to more powerful sparse coding algorithms".
- They say they chose a weak inference method on purpose and explain the reason.

**Weaknesses**
- The L1 penalty is a Laplace prior at its mode, with the usual shrinkage of large values. Shrinkage bias is never mentioned.
- No criterion for choosing the penalty or width. "We don't yet know of a principled way."
- "We do not provide rigorous ablation experiments." Dead-unit resampling is a heuristic that causes loss spikes.

**Questions for the authors.** How far are the encoder's codes from the optimum of the same objective for a fixed dictionary?

**What I gained.** The exact link between sparse autoencoders and models I already fit.

**What I still did not understand.** Why uninterpretable ultra-low-density units line up in one direction (Nanda's comment).

**Scores.** Quality 3, Clarity 4, Significance 4, Value to this group 4, Overall 5, Confidence 5.

### Reviewer 5: First-year PhD student
**Summary.** The Arabic feature section is the clearest explanation of an LLM's insides I have read. The whole page is about the length of a short thesis.

**Strengths**
- Each concept is shown on real text before it is measured.
- The one-neuron cross-entropy example can be checked by hand.
- The question titles tell you what each section is for.

**Weaknesses**
- 25,000 words. I would not finish in a week.
- Lost at: the logit weight formula d_i W_down π L W_unembed, "path expansion", "local code against compositional code", and "attribution similarity".
- The key negative result (the random model scores higher) is in an appendix that most of us would skip.

**Questions for the authors.** Which ten pages would you give a newcomer?

**What I gained.** What a feature is, and how you would test one.

**What I still did not understand.** Superposition, without week 8's toy models reading.

**Scores.** Quality 4, Clarity 3, Significance 4, Value to this group 4, Overall 5, Confidence 3.

## Synthesis
**Pros.** Defines the whole topic of week 9. Clear objective. Real control experiment. Causal checks. Openly discusses the problems that week 10 takes up. Maps directly to factor analysis and sparse coding.

**Cons.** Very long. One-layer model. One author as rater. Weak evidence on stability (no comparison of autoencoder seeds on one model). Showcase features are easy cases.

**Where the reviewers disagree.** The psychometrician calls it the ideal reading, because its unsolved problems are ours. The biostatistician trusts the design but not the ratings. The ecologist doubts that it transfers to real models.

**Prerequisites not covered in weeks 1 to 4.** Superposition (week 8, Elhage et al. 2022), the residual stream and logit effects (week 8, Elhage et al. 2021), sparse coding.

**Sections to assign.** Summary of Results; Features as a Decomposition; What makes a good decomposition?; Using Sparse Autoencoders; Sparse Autoencoder Setup; the Arabic Script Feature; Global Analysis (all); Feature Splitting (up to the mathematics example); Universality (first subsection); Discussion; and the appendix part "Randomized Transformer". Skip DNA, base64, Hebrew and Finite State Automata, and leave the training advice as optional.

**Open problem.** How to tell whether a learned feature belongs to the model, the data or the autoencoder.

**Discussion question.** As the dictionary grows, one feature becomes three, then many. Is there a true number of features, and what would count as evidence for it?
