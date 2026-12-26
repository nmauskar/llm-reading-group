# Scalable Influence and Fact Tracing for Large Language Model Pretraining

Tyler A. Chang, Dheeraj Rajagopal, Tolga Bolukbasi, Lucas Dixon, Ian Tenney. arXiv preprint 2410.17413v3, 21 Dec 2024 (the version I read is marked "Preprint"). https://arxiv.org/abs/2410.17413
Week 6. Proposed role: optional.

## Reading record

- Source: arXiv PDF v3 (22 pages), converted with pdftotext. Equations 1-2 and Table 1 have broken layout in the text; values were still readable.
- Main text: read in full, sections 1 to 8, with Tables 1-4 (pp. 1-12).
- Appendix: all read (A.1 to A.5, pp. 16-22).
- Not read: references; the linked demo and code. Figures 2 and 3 were read from captions and surrounding text, not viewed.

## Reading notes

- **Section 1 (pp. 1-2).** Separates two questions. *Attribution*: which training examples state the fact? *Influence*: which training examples change the model's prediction?
- **Section 2 (pp. 2-3).** Gradient-based influence is a Hessian-corrected dot product between the gradients of a training example and a query. Methods that retrain on many data subsets work best but are not affordable for LLM pretraining.
- **Section 3, equations 1-3 (pp. 3-4).** TrackStar is the cosine similarity of corrected gradients: divide by the optimizer's second-moment estimate, project at random to 65,536 dimensions, whiten with a Hessian approximation that mixes training and evaluation gradients, then normalise.
- **Section 4.1-4.2 (pp. 4-5).** Models of 154M, 1B and 8B parameters trained on two epochs of C4 (160B tokens, 365M examples). Test set: 5,415 facts balanced by how often they occur in C4.
- **Section 4.3 (p. 5).** The influence metric, "tail-patch", takes one training step on one retrieved example from the final checkpoint and measures the change in probability of the target. The authors say leave-one-out retraining is not affordable.
- **Section 5.1, Table 1 (pp. 6-7).** BM25, a keyword search method, is better at finding passages that state the fact (MRR 0.592 versus 0.365). TrackStar's passages move the prediction more (+0.90% versus +0.41%). Even known fact-stating sentences give only +0.52%.
- **Section 5.1 (p. 6).** The earlier TRAK method scores MRR 0.401 with 300 candidates and 0.001 with 19.6M candidates.
- **Section 5.3, Figure 2 (pp. 7-8).** The two notions grow closer with model size and training tokens but do not meet.
- **Section 6, Table 2 (pp. 8-9).** Over all of C4: BM25 MRR 0.687, tail-patch +0.83%; TrackStar 0.338 and +2.11%. The gradient index takes 87 TB (p. 8).
- **Section 7, Tables 3-4 (pp. 9-12).** Many influential passages do not state the fact. They support a guess, such as a person's name suggesting a nationality. Some are noise: a comedy podcast is the top passage for "Cadillac was formed in the city of Detroit".
- **Section 7.1 (p. 10).** Of answers scored wrong, 28.5% have passages that support them, often because the "wrong" answer is also correct.
- **Appendix A.3-A.4 (pp. 18-21).** Results keep the same ordering for two other prompt wordings, for k = 1 to 10, and for correct versus incorrect predictions.

## Reviews

These five reviews are simulated. No real statistician wrote them.

### Reviewer 1: Biostatistician

**Summary.** A clear contrast between two estimands, with consistent results across several sensitivity analyses. The word "influence" is stronger than what was measured.

**Strengths.**
- Attribution and influence are measured separately on the same 5,415 facts, so the trade-off is visible in one table.
- Robustness is checked over prompt wording (Table A.3), depth k (Table A.4) and model correctness (Table A.5). The ordering holds each time.
- The entailment classifier was validated by blinded annotation: 13% false positives, 11% false negatives (footnote 4).

**Weaknesses.**
- No standard errors anywhere, though 5,415 queries would make them easy.
- The tail-patch asks what one more dose does to a finished model. It does not ask what would have happened had the example been absent, which is the usual meaning of influence.
- λ was picked from four values and "work[s] well empirically" (p. 18); the paper does not say this was done on held-out facts.

**Questions for the authors.** On the small model, does tail-patch agree with actual removal and retraining?

**What I gained.** A sharp example of two estimands that share a name in casual use.

**What I still did not understand.** Whether +0.90% is an absolute or relative change in probability.

**Scores.** Quality 3, Clarity 3, Significance 4, Value to this group 3, Overall 5, Confidence 4.

### Reviewer 2: Psychometrician

**Summary.** The paper shows that a plausible-looking criterion, "the passage states the fact", is not a valid measure of what moves the model. The replacement measure has a validity problem of its own.

**Strengths.**
- Gold sentences scoring only +0.52% is strong evidence of discriminant validity between the two constructs.
- Section 7 sorts retrieved passages into categories instead of leaving "influence" as a bare number.

**Weaknesses.**
- Method and criterion overlap. TrackStar scores approximate the effect of one gradient step, and tail-patch is one gradient step. TrackStar beating a keyword search on that criterion is partly built in.
- The ground truth is loose: "City is located in the following country" is a test item, with Finland as the correct answer (Table 3).

**Questions for the authors.** Is there any criterion for influence not based on gradients that you could afford?

**What I gained.** A new example of criterion contamination to teach with.

**What I still did not understand.** What the "semantic dimensions" removed by the mixed Hessian are.

**Scores.** Quality 3, Clarity 3, Significance 3, Value to this group 3, Overall 4, Confidence 4.

### Reviewer 3: Ecologist

**Summary.** The authors search the whole population of 365M training passages instead of a subsample. The passages they print teach more than the metrics do.

**Strengths.**
- The TRAK result (0.401 with 300 candidates, 0.001 with 19.6M) is a memorable warning that methods tested on small candidate pools can fail at full scale.
- Facts are stratified by frequency in C4 (section A.3), so rare and common facts can be compared.
- Table 4 shows randomly sampled queries, not chosen successes.

**Weaknesses.**
- One corpus, one model family, and short factual completions. Arithmetic and stories get retrievals but no evaluation (A.5).
- Very frequent facts show fewer supporting passages, explained loosely as data artifacts or saturation (p. 10).

**Questions for the authors.** Do influential passages come from a few unusual web domains?

**What I gained.** The idea that a model leans on base rates when it lacks the specific record, as I do.

**What I still did not understand.** Whether scores from the final checkpoint say anything about when a fact was learned.

**Scores.** Quality 3, Clarity 3, Significance 3, Value to this group 3, Overall 4, Confidence 3.

### Reviewer 4: Computational Bayesian

**Summary.** The best-specified method in this batch. Equation 2 can be read as a whitened score vector, so TrackStar is close to a Fisher kernel, and case-deletion diagnostics are the obvious ancestor.

**Strengths.**
- Each correction is ablated and matched to the prior method it reproduces (Table 1, experiments 1-5).
- Costs are stated plainly: linear compute, 87 TB index, dimension limited by memory.
- Figure 2 shows the 8B model has not plateaued in projection dimension, and the authors say so.

**Weaknesses.**
- The influence function assumes a converged optimum and a usable Hessian. Neither holds, and the paper does not discuss how wrong the approximation is.
- Unit normalization improves tail-patch scores, which the authors call "somewhat surprising" (p. 7) and label denoising without a test.
- Pretraining an 8B model and indexing it cannot be reproduced by most groups.

**Questions for the authors.** What does the score rank correlate with on the 154M model under true deletion?

**What I gained.** A working bridge from Cook's distance to LLMs.

**What I still did not understand.** The two-sided projection's error for a given query.

**Scores.** Quality 4, Clarity 3, Significance 3, Value to this group 4, Overall 5, Confidence 4.

### Reviewer 5: First-year PhD student

**Summary.** I understood the introduction, Table 3 and the conclusion. Section 3 was too hard, because it assumes I already know influence functions.

**Strengths.**
- Figure 1 and Table 3 make the question concrete. The Alemayehu Shumye example, where a first name leads to Addis Ababa, stayed with me.
- "Attribution" and "influence" are defined in the first two pages.

**Weaknesses.**
- Section 2 gives the Hessian-corrected dot product in one line with no derivation.
- Lost me: "Gauss-Newton Hessian approximation", "gradient autocorrelation", "optimizer state correction", "multi-class margin function", "saturation", "BM25", "MRR".
- It is about pretraining data, but the week is about post-training data, and nothing here tells me how to choose examples.

**Questions for the authors.** How would I use this to pick better training data?

**What I gained.** Models can give correct answers for reasons that are only statistical associations.

**What I still did not understand.** Why normalising the gradient matters so much (MRR 0.064 to 0.266).

**Scores.** Quality 3, Clarity 2, Significance 3, Value to this group 2, Overall 3, Confidence 2.

## Synthesis

**Pros.** Clean separation of "states the fact" from "moves the model". Full-corpus scale. Good ablations and robustness checks. Direct line from regression influence diagnostics to LLMs. Excellent printed examples.

**Cons.** The influence criterion resembles the method being tested. No uncertainty. Not about selecting data, and about pretraining rather than post-training. Section 3 needs background that weeks 1-4 do not supply.

**Where the reviewers disagree.** The computational reviewer and biostatistician (5 each) value the estimand distinction and ablations. The psychometrician and ecologist (4 each) worry about criterion overlap and scope. The student (3) thinks it is in the wrong week.

**Prerequisites not covered in weeks 1-4.** Influence functions (Koh and Liang 2017), Gauss-Newton approximation, random projection, retrieval metrics (MRR, recall at 10), entailment.

**Exact sections to assign.** Sections 1, 2, 4.3, 5.1 with Table 1, 6.1, and 7 with Table 3 (about 8 pages). Equation 2 can be read with one sentence of explanation: cosine similarity of whitened gradients.

**Role.** Keep as optional. It would fit week 5 as well as week 6, since the attributed data are pretraining data.

**One open problem.** How can we validate an influence estimate for a model too expensive to retrain, without using a criterion built from the same gradients?

**One discussion question.** If a correct answer is driven mostly by passages that never state the fact, has the model "learned" the fact?
