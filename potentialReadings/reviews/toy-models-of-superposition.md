# Toy Models of Superposition

Elhage, Hume, Olsson, Schiefer, Henighan, and others (last author Olah), 2022. Transformer Circuits Thread (Anthropic web article, posted to arXiv; not a peer-reviewed venue). https://arxiv.org/abs/2209.10652. Week 8. Proposed role: main.

## Reading record

- Source: arXiv PDF (62 pages), text extracted with pdftotext -layout.
- Read: all main text (pp. 1-55), all 27 footnotes, the external comments and replications (pp. 51-52), and both appendices in the PDF ("Nonlinear Compression" and "Connection between compressed sensing lower bounds and the toy model").
- Figures: I looked at rendered images of the figures on pp. 2, 10, 11, 15, 19 and 20. Other figures were read only through the surrounding text, because their labels are images.
- Not read: the reference list in detail, the companion notebooks. The text points to an appendix called "What about Multidimensional Features?" that is not in the arXiv PDF.
- Some displayed equations extracted badly. I checked the model and loss on the page image of p. 10. I did not check the expanded ReLU loss on p. 13 against an image.

## Reading notes

- **Introduction (pp. 1-3).** Superposition means representing more features than there are dimensions. Five features in two dimensions: at 0% sparsity the model keeps two orthogonal features, at 80% it stores four as two antipodal pairs, at 90% it stores all five as a pentagon (figure, p. 2). The authors say it is "very unclear what to generalize to real networks" (p. 3).
- **Definitions (pp. 3-9).** Three candidate definitions of "feature" are given. The authors work with "properties of the input which a sufficiently large neural network will reliably dedicate a neuron to", and admit it is "slightly circular" (p. 4-5). Four properties are listed: decomposability, linearity, superposition versus not, basis alignment. Superposition is defined as W^T W not being invertible (p. 8).
- **Demonstrating superposition (pp. 9-14).** Synthetic x has each coordinate zero with probability S, otherwise Uniform[0,1]. Model: h = Wx, x' = ReLU(W^T h + b), loss = importance-weighted squared error (p. 10). With n = 20, m = 5, I_i = 0.7^i, the linear model keeps the top five features at every sparsity, as PCA would. The ReLU model keeps more as sparsity rises (p. 11). The loss is a trade between "feature benefit" and "interference" (pp. 12-13).
- **Phase change (pp. 14-16).** For n = 2, m = 1, ten models per grid point are trained, the highest-loss one is dropped and the rest averaged (p. 14). The empirical diagram resembles a theoretical one that compares three fixed weight configurations, W = [1,0], [0,1], [1,-1] (p. 15). "Phase change" is meant as "discontinuous change", not a large-system limit (footnote 13).
- **Geometry (pp. 16-26).** With n = 400, m = 30, a feature's dimensionality is D_i = ||W_i||^2 / sum_j (W_i-hat . W_j)^2. Values cluster at 3/4, 2/3, 1/2, 2/5, 3/8 and 0 (p. 19). Correlated features tend to be orthogonal or side by side; perfectly co-occurring pairs collapse to their principal component when features are dense (pp. 25-26). The authors think the geometry is "at least partly idiosyncratic to the toy model" (p. 16).
- **Learning dynamics (pp. 26-28).** Feature dimensionalities jump between discrete values and the loss drops at the same time. Shown for one selected model.
- **Adversarial robustness (pp. 29-30).** Vulnerability rises more than 3x as superposition forms and tracks features per dimension.
- **Privileged basis (pp. 31-34).** Adding a ReLU to the hidden layer aligns features with neurons. For n = 10, m = 5, the authors trained 1000 models per setting and show the lowest-loss one (p. 32). They state a "significant weakness": the model avoids using the ReLU whenever it can.
- **Computation in superposition (pp. 34-39).** Learning y = |x| with n = 100, m = 40 gives a mix of monosemantic and polysemantic neurons at intermediate sparsity. Footnote 17: losses at different sparsities cannot be compared because the task changes.
- **Strategic picture (pp. 40-45).** Three ways out: train models without superposition, find an overcomplete basis afterwards by sparse coding, or a hybrid. The second is the idea behind sparse autoencoders. Listed problems include not knowing how many features to look for (p. 43).
- **Discussion, open questions, related work (pp. 45-50).** The validation for real networks is a list of four qualitative consistencies (p. 45). The first open question is "Is there a statistical test for catching superposition?" (p. 46). A compressed sensing bound suggests the number of features is linear in m, scaled by sparsity (p. 48).
- **Replications (pp. 51-52).** Redwood, McGrath (DeepMind) and Wu and Mossing (OpenAI) reproduced parts independently. Redwood found the phase diagrams depend on the activation function. McGrath solved the n = 2, m = 1 loss exactly without bias and found a "confused feature" solution (W1 near W2) that the theoretical diagram leaves out.

## Reviews

These reviews are simulated. No real statistician wrote them.

### Reviewer 1: Biostatistician

**Summary.** A simulation study showing that a small ReLU autoencoder packs more sparse inputs into its hidden layer than it has dimensions. The existence claim is well supported. The step to real language models is not.

**Strengths**
- The data-generating process is fully known, so the central claim is checked against truth (p. 9-10).
- Three outside groups reproduced key figures from a draft description, not from the authors' code (pp. 51-54). I rarely see that.
- The authors limit their claims: geometry and dynamics results are "much more uncertain" (p. 45).

**Weaknesses**
- Selection is baked into the displays. One figure shows the best of 1000 fits (p. 32), another drops the worst of ten (p. 14). The spread across seeds is not reported.
- The case for real networks is four bullet points that agree with the theory (p. 45). No observation is named that would have counted against it.
- "Increasing by >3x" for adversarial vulnerability (p. 30) has no interval or number of runs in the text.

**Questions for the authors.** What share of the 1000 fits reach the displayed configuration? What finding in a real model would make you give up the hypothesis?

**What I gained.** A precise picture of why one neuron need not mean one thing.

**What I still did not understand.** Why squared error on recovering the inputs is the right stand-in for next-token prediction.

**Scores.** Quality 3, Clarity 3, Significance 3, Value to this group 3, Overall 4, Confidence 4.

### Reviewer 2: Psychometrician

**Summary.** This is a factor model with more factors than indicators, made workable by sparsity and a nonlinearity. It is the clearest statement I have seen of the identification problem in interpretability, though the authors do not call it that.

**Strengths**
- Section "Privileged vs Non-privileged Bases" (pp. 6-7) is rotational indeterminacy, explained without jargon. The later remark that W and OW give the same model (p. 31) is exactly our textbook result.
- The correlated-feature experiment (pp. 25-26) shows two factors being replaced by their principal component. That is a validity warning in one picture.
- The three definitions of "feature" (pp. 4-5) show the construct is unsettled, and the authors say so.

**Weaknesses**
- The working definition refers to a hypothetical larger model. It cannot be tested for any feature seen only in superposition, as footnote 3 concedes.
- The formal definition fails. With n > m, W^T W is singular even when W keeps m features orthogonally and drops the rest (p. 8). By that definition the linear PCA-like model on p. 11 is in superposition, which contradicts the text.
- Features are independent and equally sparse in the main experiments. Real constructs are correlated and nested.

**Questions for the authors.** Under what conditions on S and n/m is W recoverable, up to permutation, from the hidden activations alone?

**What I gained.** A map from factor rotation to neuron interpretation that I can teach.

**What I still did not understand.** Whether importance and sparsity can be separated from data, or only their product.

**Scores.** Quality 3, Clarity 4, Significance 4, Value to this group 4, Overall 6, Confidence 4.

### Reviewer 3: Ecologist

**Summary.** An elegant laboratory system. My concern is that readers will treat it as field evidence.

**Strengths**
- It names the three assumptions about the world that drive everything: sparsity, more features than neurons, unequal importance (p. 9-10).
- "Can we estimate the feature importance curve or feature sparsity curve of real models?" (p. 46) is the right next question. It resembles estimating a species abundance curve.

**Weaknesses**
- There is no language model and no text anywhere in the experiments. The transfer argument rests partly on "our experience" with early MLP neurons (p. 45).
- All features share one sparsity level and one Uniform[0,1] amplitude, and footnote 8 calls that choice arbitrary. Rare features are heavy-tailed in any text corpus I would expect.
- Redwood's comment that the phase diagram changes with the activation function (p. 51) suggests the picture is not robust, and the main text does not explore it.

**Questions for the authors.** Does the pattern hold when sparsity follows a power law across features?

**What I gained.** A mechanism that explains why rare concepts would be the hardest to read off a network.

**What I still did not understand.** What fraction of real neurons this story accounts for.

**Scores.** Quality 2, Clarity 3, Significance 3, Value to this group 3, Overall 3, Confidence 3.

### Reviewer 4: Computational Bayesian

**Summary.** A model I could write in ten lines, with a stated generative process, a stated objective and a loss that can be partly solved by hand.

**Strengths**
- Everything needed is on p. 10: two equations and a weighted squared error. I could refit this the same day.
- The loss decomposition by number of active features (p. 13) explains why ReLU changes the answer: negative interference costs nothing in the one-active case.
- McGrath's exact n = 2, m = 1 loss surface (p. 52) shows multiple minima. This is a multimodality problem that I recognise from mixture models.

**Weaknesses**
- "Phase change" mixes two things: a jump in the global optimum and a jump in where gradient descent lands. McGrath's comment shows the transition is continuous in places, which the main text does not absorb.
- The theoretical diagram compares three hand-picked configurations (p. 15), so its boundaries are upper bounds on the optimal loss, not a solution.
- Optimiser, learning rate and stopping rule are not in the article. The "note for reimplementations" (p. 23) admits the 2D case is hard to fit.
- The bound in the appendix assumes W has the restricted isometry property. Nothing shows the trained W has it.

**Questions for the authors.** How often do random restarts reach the best known loss as n and m grow?

**What I gained.** A test problem with known truth for any method that claims to recover features.

**What I still did not understand.** Whether the clustering of D_i at fractions is a property of the optimum or of the optimiser.

**Scores.** Quality 3, Clarity 3, Significance 4, Value to this group 4, Overall 5, Confidence 5.

### Reviewer 5: First-year PhD student

**Summary.** The first 16 pages were the best explanation I have read in this group. After that I was lost for about ten pages, and it is 62 pages long.

**Strengths**
- The pentagon figure (p. 2) and the grid of W^T W heatmaps (p. 11) carry the idea with no equations.
- The setup needs only linear algebra, ReLU and squared error. Nothing about attention is required.
- Terms are defined as they appear: "privileged basis", "polysemantic", "neuron".

**Weaknesses**
- I lost the thread at "Thomson problem" (p. 13), "tegum products" (p. 20), "square antiprism" (p. 19) and "fractional quantum Hall effect" (p. 17). None is explained enough to use.
- "Restricted isometry property" and the Omega(k log(n/k)) bound (p. 48) assume compressed sensing.
- "Mixture of experts" (p. 42) and "grokking" (p. 27) are used as if known.
- There is no summary of which sections are optional, so I read the polytope aside for nothing.

**Questions for the authors.** What is the shortest path through this for someone who only wants to understand sparse autoencoders?

**What I gained.** I can now say why we would want an overcomplete basis, which sets up week 9.

**What I still did not understand.** How a "feature direction" in the toy model corresponds to something in the residual stream of a transformer.

**Scores.** Quality 3, Clarity 2, Significance 4, Value to this group 4, Overall 5, Confidence 3.

## Synthesis

**Pros**
- Known ground truth, minimal model, stated objective. Statisticians can criticise it on their own terms.
- Independent replications are printed with the paper.
- It gives the direct motivation for sparse autoencoders (Approach 2, pp. 42-43) and for the identifiability debate in week 10.

**Cons**
- No real network is studied. The link to LLMs is argued by analogy.
- Long. Pages 16-30 add geometry that the group does not need.
- The formal definition of superposition (non-invertible W^T W) does not match how the word is used.
- Displays show selected best fits, with little about variation across runs.

**Where the reviewers disagree.** Reviewer 2 (6) values it as an identification problem laid bare. Reviewer 3 (3) thinks a synthetic system with identical, independent features says little about language. Reviewer 1 sits between: existence shown, relevance not. Reviewer 4 would keep the mathematics that Reviewer 5 would cut.

**Prerequisites not covered in weeks 1-4.** Sparse coding or compressed sensing at the level of one paragraph; the idea of an overcomplete basis. PCA is assumed, which this group has.

**Exact sections to assign.** Introduction through "Superposition as a Phase Change" (pp. 1-16); "Collapsing of Correlated Features" (pp. 25-26); "Approach 2: Finding an Overcomplete Basis" (pp. 42-43); "Discussion" and "Open Questions" (pp. 45-46); McGrath's comment (pp. 51-52). About 25 pages. Skip the geometry, dynamics and adversarial sections.

**Open problem.** Is there a statistical test for superposition in a trained network where the true features are unknown (p. 46)?

**Discussion question.** The model with weights W and the rotated model OW behave identically. What extra assumption makes a "feature direction" identifiable, and is that assumption about the network, the data or the analyst?
