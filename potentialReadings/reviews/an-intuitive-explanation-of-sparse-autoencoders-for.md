# An Intuitive Explanation of Sparse Autoencoders for LLM Interpretability

Adam Karvonen, 11 June 2024, with an update dated 29 November 2024. Personal blog post, not peer reviewed. https://adamkarvonen.github.io/machine_learning/2024/06/11/sae-intuitions.html. Week 9. Proposed role: optional.

## Reading record

- Source: the HTML page, text extracted with a short script. About 2,800 words, including code.
- Read: the whole post, all three code blocks and all five footnotes.
- Figures: all five images were downloaded and viewed.
- Not read: linked papers, the linked Colab notebook and the author's other post on board-game evaluations.

## Reading notes

- **Introduction and "Challenges with interpretability".** One neuron can respond to unrelated things (the example is academic citations, English dialogue, HTTP requests and Korean text). The post calls this superposition and suggests it arises because there are more facts than neurons. It then reviews an ordinary autoencoder: 100 numbers in, 50 in the middle, 100 out.
- **"How Sparse Autoencoders Work".** A sparse autoencoder (SAE) is matrix, ReLU, matrix. The middle vector is wider than the input, so a sparsity penalty is needed to stop the trivial identity solution. For a hypothetical GPT-3 SAE: 12,288-dimensional activations, expansion factor 4, usually fewer than 100 non-zero values. (The post says 49,512 dimensions; 12,288 x 4 is 49,152, the number in the code comment.)
- **Loss.** Squared reconstruction error plus an L1 penalty on the encoded values, with a coefficient that sets the trade-off. "Note that we aren't optimizing for interpretability."
- **Update of 29 November 2024.** The author now calls the ReLU version "fairly outdated" and prefers BatchTopK, where sparsity is set directly.
- **"A Hypothetical SAE Feature Walkthrough".** Each feature is an encoder vector plus a decoder vector. If decoder vector 317 matches the model's "Golden Retriever" vector, activation 317 adds a scaled copy of it. Median cosine similarity between encoder and decoder vectors is given as 0.5. Adding a decoder vector to the activations is presented as a causal intervention.
- **"Challenges with Sparse Autoencoder Evaluations".** There is no ground truth. Evaluation "basically correspond[s] to" a "gut reaction" on top-activating inputs. The proxies are L0 (number of non-zero values) and Loss Recovered (how much the language model's loss suffers when the reconstruction is used). Three gaps are named: training loss against proxies, proxies against interpretability, interpretability against how the model works.
- **Footnote 4.** An infinitely wide SAE could have perfect Loss Recovered with an L0 of 1 and be useless.
- **Conclusion.** Argues that finding interpretable features without optimising for them "suggests that they are uncovering something meaningful".

## Reviews

These reviews are simulated. No real statistician wrote them.

### Reviewer 1: Biostatistician

**Summary.** A teaching note, not a study. Judged as that, it is good, and the evaluation section is more candid than most papers.

**Strengths**
- It separates training loss, proxy metric, subjective judgement and true goal, and says each is a stand-in for the next. That is surrogate endpoint thinking.
- Footnote 4 gives a concrete case where optimising the proxy produces nonsense.

**Weaknesses**
- The conclusion that interpretable features suggest "something meaningful" has no control. The post does not ask what an SAE would find in a random network or in shuffled activations.
- Labelling a feature from its top-activating examples ignores all the examples where it fires weakly. The post reports the practice without noting this selection.

**Questions for the author.** What would a negative control look like?

**What I gained.** A one-page understanding of the method before I read a full paper.

**What I still did not understand.** How large Loss Recovered must be before the reconstruction can be trusted.

**Scores.** Quality 3, Clarity 4, Significance 2, Value to this group 4, Overall 4, Confidence 4.

### Reviewer 2: Psychometrician

**Summary.** It explains the arithmetic of an overcomplete factor model and leaves out the questions I would ask first.

**Strengths**
- The diagram pairing one encoder column, one activation and one decoder row as "a feature" is the clearest definition of the unit I have seen.
- It says that evaluation is subjective, and that some important concepts may not be interpretable to us.

**Weaknesses**
- Nothing on whether the solution is unique, or whether two training runs give the same features. This is the whole of week 10.
- "Superposition" is used for the fact that one neuron responds to many concepts. In week 8 that is polysemanticity, and superposition is the proposed cause.
- The Golden Retriever example assumes that the model has one vector for the concept and that the SAE found it. Readers may take the assumption as a result.

**Questions for the author.** How would we know that feature 317 is one concept and not three?

**What I gained.** A picture I can use in teaching.

**What I still did not understand.** Why encoder and decoder vectors differ so much (cosine similarity 0.5).

**Scores.** Quality 2, Clarity 4, Significance 2, Value to this group 3, Overall 3, Confidence 4.

### Reviewer 3: Ecologist

**Summary.** Quick, useful, and a little out of date by its own account.

**Strengths**
- The author returned five months later to say the main method he explains should be used only as a baseline. I trust writers who do that.
- It tells you where the training data come from: activations collected while running varied text through the model.

**Weaknesses**
- One sentence on "a diverse range of text" is all we get about the sample. Which text is used decides which features can be found.
- Examples are famous successes: Golden Gate Bridge, neuroscience, tourist attractions. No failed or meaningless feature is shown.

**Questions for the author.** What share of features have no clear meaning?

**What I gained.** Enough vocabulary to read the week's papers.

**What I still did not understand.** How sensitive the features are to the text used.

**Scores.** Quality 3, Clarity 4, Significance 2, Value to this group 4, Overall 4, Confidence 3.

### Reviewer 4: Computational Bayesian

**Summary.** I wanted the objective function on one line. It is in the code, not in mathematics, and the code has mistakes.

**Strengths**
- The model and loss fit in about 30 lines of PyTorch, with shapes written in the variable names.
- It explains why training uses L1 and not L0: L0 is not differentiable.

**Weaknesses**
- The loss function takes an argument spelled `l1_coeffient` but uses `l1_coefficient`, so it fails as written. The reconstruction term is averaged over the batch and the L1 term is summed, so the penalty's strength depends on batch size.
- The shape comment is transposed for `nn.Linear`, whose weight is stored as output by input. Indexing row 317 of the decoder weight would then select the wrong thing.
- Without a constraint on decoder norms the L1 penalty can be avoided by shrinking activations and growing the decoder. The post mentions such constraints but not why they matter.
- No link to the obvious reading: L1 is a Laplace or exponential prior, and the encoder is an amortised approximation to the MAP estimate.

**Questions for the author.** How far is the encoder's output from the true sparse-coding optimum for the same decoder?

**What I gained.** Less than from a paper, but in 15 minutes.

**What I still did not understand.** How BatchTopK differs from TopK. The post's description fits TopK.

**Scores.** Quality 2, Clarity 3, Significance 2, Value to this group 3, Overall 3, Confidence 5.

### Reviewer 5: First-year PhD student

**Summary.** The first text on this topic where I never had to stop. Please assign it before anything else in week 9.

**Strengths**
- It starts from an ordinary autoencoder, which I know, and changes one thing at a time.
- The same small example (4 inputs, 8 features, 2 active) runs through three diagrams.
- The "matrix, ReLU, matrix" summary and the row-weighting explanation of decoding made it click.
- It explains steering with five lines of code.

**Weaknesses**
- "Residual stream space" and "linear representations" appear once in a quoted phrase with no explanation. I knew them only from weeks 1 and 8.
- "Gated SAE", "TopK" and "JumpReLU" are named with links only.
- The number 49,512 confused me until I multiplied it out myself.

**Questions for the author.** Could you show the top activating examples for one real feature?

**What I gained.** I can explain an SAE to someone else.

**What I still did not understand.** Whether anyone has a better test than "gut reaction".

**Scores.** Quality 3, Clarity 4, Significance 3, Value to this group 4, Overall 6, Confidence 4.

## Synthesis

**Pros**
- Short (about 15 minutes) and needs only basic neural networks.
- The diagrams define what a feature is.
- It is frank that evaluation is weak and lists the layers of proxies.

**Cons**
- No evidence, no uniqueness or stability, and no statistical reading of the objective.
- Small errors: 49,512 for 49,152, a code typo, inconsistent averaging, loose use of "superposition".
- The architecture it explains is described as outdated in its own update.

**Where the reviewers disagree.** Reviewer 5 (6) sees it as the ideal entry point. Reviewers 2 and 4 (3) find it too loose on identification and on the objective. Reviewers 1 and 3 (4) accept it as preparation. Nobody thinks it can be a main reading.

**Prerequisites not covered in weeks 1-4.** None beyond weeks 1-3. Week 8 helps with superposition.

**Exact sections to assign.** All of it, as a pre-read for week 9. The code can be skipped. Tell readers about the 49,152 correction and that "superposition" here means what week 8 calls polysemanticity.

**Open problem.** How can an unsupervised feature dictionary be evaluated when there is no ground truth and the proxies can be gamed?

**Discussion question.** Write the SAE loss as a negative log posterior. What are the likelihood and the prior, and what does the encoder correspond to?
