# Sparse Autoencoders are Topic Models
- Authors: Leander Girrbach, Zeynep Akata (TU Munich, MCML, Helmholtz Munich)
- Year: first posted 2025; version read: arXiv v2, 18 May 2026
- Venue: ICML 2026 (PMLR 306), according to the notice on page 1
- Link: https://arxiv.org/abs/2511.16309
- Week 9, proposed role: optional

## Reading record
- Status: read in full.
- Source: arXiv PDF, 22 pages, two columns. Extracted with pdftotext in reading order, since the -layout version mixed the columns. I read pages 3 to 7 (all the mathematics and main tables) again as page images.
- Read: sections 1 to 7 and the impact statement (pages 1 to 9).
- Appendices read: all, A to H (pages 14 to 22), including the TopK derivation, the merging algorithm, the ablation, the relevance results, the prompts and the full tables.
- Not read: the reference list (pages 10 to 13). Figures 4 and 5 were read through their captions and the text.

## Reading notes
- **1 Introduction (p. 1-2).** Two questions: what are sparse autoencoders (SAEs), and what are they good for? Claims that the features are "thematic components rather than steerable directions".
- **3.2 Continuous Topic Model (p. 3, Table 1).** An embedding is a sum of N ~ Poisson contributions. Each picks a topic z ~ Cat(θ), a direction w ~ N(μ_z, Σ_z) and a Gamma strength λ. Plus Gaussian noise. The mean is Wθ, as in LDA.
- **3.3 Link to L1 SAEs (p. 4).** Assumptions: many small contributions (A1), directions with no spread (A2), independent topic strengths (A3). Then D = sWθ + ε with s ~ Ga(κ, β) and θ ~ Dir(α) (Equation 7). With κ = 1 and α = 1 the negative log posterior is squared error plus β times the L1 norm (Equation 10).
- **4 Method (p. 5-6).** After training: (i) learn a word distribution for each feature with 30% background weight, (ii) cluster features by word embeddings with k-means and merge them into K' topics.
- **5.1 Text results (p. 6-7, Table 2).** Five datasets. At 50 topics: intruder detection 54.3 against 44.6 for the best baseline; coherence rating 77.3 against 70.2. At 500 topics: 40.5 and 71.2 against 31.8 and 59.6. The judge is an LLM (Phi-4). No uncertainty is given.
- **5.2 Image results (p. 7-8, Table 3).** Best coherence at all sizes; diversity below several baselines.
- **6 Applications (p. 7-9).** Topic differences between four image datasets; change over time in 177,897 Japanese woodblock prints.
- **7 Limitations (p. 9).** Activation strength does not always match topic importance. Embeddings also encode length, style and sentiment.
- **Appendix A (p. 14-15).** For TopK SAEs the exact prior is compound Poisson-Gamma with a point mass at zero. Fixing the number of active features replaces it with a hard constraint.
- **Appendix D (p. 17, Table 4).** With the share of unique words as the diversity measure, SAE-TM is fourth of nine at 50 topics and fifth at 500.
- **Appendix F (p. 17-18, Tables 6-7).** An LLM judges a topic that is active for a document as relevant 38.3% of the time on average (best baseline 29.0%).
- **A gap I noticed.** The step from θ̃ to θ on page 4 is justified "when κ is large". The L1 result then sets κ = 1. The paper does not discuss this.
- **Scope.** All SAEs here are trained on document or image embeddings, not on activations inside a language model.

## Reviews
These five reviews are simulated. No real person wrote them.

### Reviewer 1: Biostatistician
**Summary.** A model-based reading of SAEs, plus a benchmark. The theory is stated with its assumptions. The benchmark reports many means and no variation.

**Strengths**
- Eight datasets, five topic counts and eight baselines, with every single result in Tables 8 and 9.
- Appendix F tests whether a topic fits its document, not just whether the word list looks tidy.

**Weaknesses**
- No seeds, intervals or tests anywhere. The text still says "significantly more coherent".
- An active topic is judged relevant 38% of the time. That is shown as a win over 29%. I read it as a warning, and it sits in the appendix.
- Some baselines collapse on some datasets (CombinedTM scores near 4 on IMDB at 300 topics). That suggests poor tuning, not a poor method.

**Questions for the authors.** How do scores vary across five SAE seeds on News-20K?

**What I gained.** A generative story for a method I had only seen as an optimization trick.

**What I still did not understand.** How the LLM judge was checked for these topics in particular.

**Scores.** Quality 2, Clarity 3, Significance 3, Value to this group 3, Overall 3, Confidence 4.

### Reviewer 2: Psychometrician
**Summary.** At last a paper that says these are latent variable models. It then leaves out the question I care about most: is the solution unique?

**Strengths**
- Table 1 lines up LDA and the new model step by step. The rotation problem of factor analysis is replaced by a sparse non-negative one, and you can see where.
- It gives up the word "monosemantic" for "thematic components", which is an easier construct to defend.

**Weaknesses**
- No identifiability result. The model fixes the prior and then nothing is said about whether W can be recovered.
- Coherence is face validity of the top 20 words. The topics are built by clustering on word embeddings, which directly favours coherent lists.
- "Topic" is measured by an LLM given a list of words, with no human check in this paper.

**Questions for the authors.** Do two runs give the same atoms?

**What I gained.** A one-page translation I can use with colleagues.

**What I still did not understand.** What α = 1 for all topics means for sparsity, since a uniform Dirichlet is not sparse.

**Scores.** Quality 3, Clarity 3, Significance 3, Value to this group 4, Overall 5, Confidence 5.

### Reviewer 3: Ecologist
**Summary.** This is the reading that shows what I could do with an SAE. Community composition for text and images.

**Strengths**
- Section 6 compares four image collections by topic prevalence: ImageNet has more animals and plants and fewer people. That links directly to data selection in weeks 5 and 6.
- The woodblock prints example is a real trend analysis on historical data.
- Topics can be merged to any resolution, like choosing a taxonomic level.

**Weaknesses**
- The words come from captions written by another model. The authors admit that caption bias could propagate.
- Figures 4 and 5 show the ten topics with the highest variance. That is selection on the outcome, with no intervals.
- It is about embeddings of documents. It teaches nothing about what goes on inside an LLM.

**Questions for the authors.** Do prevalence differences hold when a different caption model is used?

**What I gained.** A practical use for SAEs that does not need the "real features" debate.

**What I still did not understand.** Why weak activation counts as "topic present".

**Scores.** Quality 3, Clarity 3, Significance 3, Value to this group 3, Overall 4, Confidence 3.

### Reviewer 4: Computational Bayesian
**Summary.** Section 3 is three pages I would happily teach, and then criticise. Finding the holes in the derivation is a good exercise.

**Strengths**
- The whole argument is explicit: compound Poisson-Gamma, the limit, the reparameterization a = sθ, the posterior.
- Appendix A is better than the main text. It names the true prior as spike-and-slab-like and calls TopK a fixed-support approximation.

**Weaknesses**
- θ̃ is replaced by θ when κ is large, and then κ is set to 1 to get L1. Both cannot hold.
- The mode is taken in (θ, s). In terms of a, the change of variables adds a term in log s, so the "MAP estimator" depends on the coordinates. Not mentioned.
- Squared error plus L1 with a ≥ 0 is already known as the posterior mode under exponential priors. The topic-model layer adds interpretation, not new inference.
- The encoder (amortization) and the learning of W play no part in the theory.
- "This view implies" that features are not steerable. A re-derivation of a loss cannot imply that, and no steering experiment is run.

**Questions for the authors.** Why not fit the compound Poisson-Gamma prior directly and compare?

**What I gained.** A clean target for a better Bayesian SAE.

**What I still did not understand.** Why a mode is a good summary with 3,072 latent variables per document.

**Scores.** Quality 2, Clarity 3, Significance 3, Value to this group 4, Overall 5, Confidence 5.

### Reviewer 5: First-year PhD student
**Summary.** I knew LDA from a course, so Table 1 was a gift. After Equation 2, I was holding on.

**Strengths**
- Figure 3 shows few large against many small contributions, which explains assumption A1.
- The method is three steps, drawn in Figure 2.

**Weaknesses**
- Lost at: "converges in distribution" to a Gamma in Equation 4 (no proof or hint), "collapsed representation", "BatchTopK", and "word mover distance".
- "Embedding" here means a vector for a whole document. In weeks 1 to 8 it meant a token. This is not pointed out.
- The baselines are eight acronyms I do not know.

**Questions for the authors.** Can you show one document with its active atoms?

**What I gained.** L1 penalties as priors, with an example.

**What I still did not understand.** Whether this applies to the SAEs in the Anthropic paper.

**Scores.** Quality 3, Clarity 2, Significance 3, Value to this group 3, Overall 3, Confidence 3.

## Synthesis
**Pros.** Short (9 pages). Writes the SAE as a hierarchical Bayesian model that members can read and attack. Offers a practical use, dataset auditing, that ties back to data selection. Peer reviewed at ICML 2026.

**Cons.** The derivation has a gap at κ. No identifiability or stability analysis. No uncertainty in the results. Applied to document embeddings, not to LLM activations. The claim about steering is not tested.

**Where the reviewers disagree.** The computational Bayesian and psychometrician want it for the model even though they find faults in it. The biostatistician and the student would leave it out: one for weak evidence, the other because the step from tokens to documents is confusing.

**Prerequisites not covered in weeks 1 to 4.** SAEs (the main week 9 reading must come first), LDA, compound Poisson processes, document embeddings.

**Sections to assign.** Section 3 (pages 3 to 5), Table 1, Appendix A, and section 6.1 as an application. About 7 pages. Skip the benchmark tables.

**Open problem.** What prior would make SAE features both sparse and identifiable, and can its posterior be computed at this scale?

**Discussion question.** The authors say the topic-model view implies that single features should not be steerable. Does a likelihood and a prior ever imply that?
