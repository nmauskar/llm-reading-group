# Hypothesis Testing the Circuit Hypothesis in LLMs

Claudia Shi, Nicolas Beltran-Velez, Achille Nazaret, Carolina Zheng, Adrià Garriga-Alonso, Andrew Jesson, Maggie Makar, David M. Blei, 2024. NeurIPS 2024 according to the PDF footer; I read arXiv v1, dated 16 October 2024. https://arxiv.org/abs/2410.13032. Week 10. Proposed role: optional.

## Reading record

- Source: arXiv PDF v1, 29 pages, text extracted with pdftotext.
- Read: all main text (pp. 1-10), appendices A-F (pp. 14-23) and the authors' answers in the NeurIPS checklist (pp. 24-29).
- Figures: viewed as images for Figures 2, 3 and 5 and Tables 1 and 2. Figures 1 and 4 were read through captions and text.
- Not read: reference list; the `circuitry` code.

## Reading notes

- **Introduction (pp. 1-2).** The circuit hypothesis says LLM capabilities are implemented by small subnetworks. Three ideal properties: the circuit alone matches the model, removing it destroys the ability, and it has no redundant edges. Six published circuits are tested: two synthetic (Tracr-P, Tracr-R) and four discovered (Induction, IOI, Greater-Than, Docstring).
- **Setup (Section 2, pp. 2-4).** The model is a directed graph. Nodes are attention heads and MLPs; edges are residual connections. A circuit is a subgraph. A removed edge still needs an input value: either zero (zero ablation) or the value from a corrupted prompt (Symmetric Token Replacement, STR). Faithfulness is the average distance between the model's score and the circuit's score; lower is better (Eq. 1).
- **Idealized tests (Section 3.1, pp. 5-6).** In all three, the null hypothesis is that the circuit is ideal.
  - Equivalence: H0 is |P(circuit beats model) - 1/2| < 0.1 (Eq. 2).
  - Independence: H0 is that the score of the model without the circuit is independent of the full model's score (Eq. 3). Tested by permutation with a kernel dependence measure (HSIC).
  - Minimality: H0 is that removing a circuit edge matters more than removing an irrelevant edge, for more than 90% of irrelevant edges (Eq. 5). Irrelevant edges come from random paths added to the circuit. Bonferroni correction across edges.
- **Flexible tests (Section 3.2, pp. 6-7).** Here the null is that the circuit is not special. Sufficiency: more faithful than 90% of random circuits (Eq. 6). Partial necessity: more harmful to remove than 90% of random circuits (Eq. 7). Both use a binomial test.
- **Experiments (Section 4.1, p. 8).** IOI and Greater-Than use GPT-2 small; the rest use very small transformers. 100 random circuits for the flexible tests; 1,000 or 10,000 random edges for minimality.
- **Idealized results (Table 1, p. 7).** Synthetic circuits pass everything. Induction passes independence and minimality. Docstring passes minimality only. IOI and Greater-Than pass nothing.
  - The caption says a tick means the null is rejected. The text (pp. 5-6, 8-10) and Appendix E.2 treat passing as retaining the null. The caption looks reversed.
- **Sufficiency (Figure 2, pp. 8-9).** IOI and Greater-Than beat random circuits containing 90% of the model's edges. Docstring and Induction beat random circuits of 30%.
- **Partial necessity (Table 2, p. 9).** Against random circuits taken from outside the candidate, all four are significant. Against random circuits from the whole model, Docstring is not. Under STR, removing the whole model hurts less than removing the IOI or Greater-Than circuit. This does not happen with zero ablation. The authors conclude that the knockdown metric "alone is insufficient".
- **Pruning (Figure 3, pp. 9-10).** About 50% of Greater-Than edges and 20% of IOI edges can go with little loss of faithfulness.
- **Limitations (p. 10).** The authors did not study Type II error for the equivalence and independence tests. They say circuits are not robust to changes in the experimental setup.
- **Appendix D (pp. 19-20).** Induction uses 40 sequences of 300 tokens. Tracr-R uses the permutations of "1 2 3", which is six inputs.
- **Appendix E.1 (p. 21; Table 3).** Share of inputs where the circuit beats the model: Induction 0.03, IOI 0.24, Greater-Than 0.07, Docstring 0.10. For the synthetic circuits "the sign test can't be applied", because scores tie, yet Table 1 shows a tick.
- **Appendix E.2 (p. 21; Table 4).** HSIC is 0.001 for Induction, IOI and Docstring alike, but the p-values are 0.669, 0.01 and 0.01.
- **Appendix E.3 (p. 21; Figure 5).** The text says only Induction and the synthetic circuits pass minimality, and that fewer than half of Docstring's edges are significant. Figure 5, Table 1 and pp. 8-10 all say Docstring passes. The paper contradicts itself here.

## Reviews

These reviews are simulated. No real statistician wrote them.

### Reviewer 1: Biostatistician

**Summary.** The paper asks for proper tests of interpretability claims, which the field needs. The idealized tests are set up backwards: a circuit passes when the data fail to reject.

**Strengths**
- The synthetic circuits act as positive controls (Table 1). Random circuits give a reference distribution (Eq. 6), so a faithfulness score finally has a scale.
- Minimality tests every edge and corrects for it (p. 6).
- The authors state that Type II error was not studied (p. 10).

**Weaknesses**
- In clinical equivalence testing, non-equivalence is the null and you must show equivalence. Here equivalence is the null (Eq. 2), so little data makes passing easy. Section 3.1 nevertheless says passing gives "strong evidence" for the circuit.
- The one discovered circuit that passes independence is Induction, with 40 sequences. Its HSIC equals that of IOI and Docstring to three decimals (Table 4), and those two fail. That may be a difference in power, not in circuits.
- Bonferroni makes it harder to reject, so here it helps a circuit pass. More edges to test means a more lenient test per edge.
- Results are ticks and crosses. Table 3's proportions are more informative and sit in the appendix with no intervals.

**Questions for the authors.** What is the power of the independence test at each task's sample size? Would Induction still pass with 1,000 sequences?

**What I gained.** A clear picture of what a circuit claim asserts, and how far IOI is from it.

**What I still did not understand.** How the tolerance of 0.1 and the 90% quantile were chosen.

**Scores.** Quality 2, Clarity 3, Significance 4, Value to this group 4, Overall 4, Confidence 5.

### Reviewer 2: Psychometrician

**Summary.** This is construct validation for circuits. It turns a loose word into three properties that can fail, and shows that well-known examples do fail.

**Strengths**
- Each criterion gets its own test, and circuits show different profiles (Table 1). That is more useful than one score.
- The tests are tried first on compiled models where the right answer is known.
- It shows that one popular measure is not valid alone: removing the whole model can hurt less than removing the circuit (p. 9).

**Weaknesses**
- Uniqueness is never tested. A circuit could pass everything while a different circuit passes too. The same non-identifiability worry applies to SAE features.
- The independence criterion is doubtful. Hard prompts are hard for both the full and the reduced model, so their scores can be dependent even if the circuit does all the special work.

**Questions for the authors.** Do two different circuits for the same task ever both pass?

**What I gained.** A vocabulary for week 10: sufficiency, necessity and minimality as separate claims.

**What I still did not understand.** Whether a circuit that is 50% prunable (Greater-Than) is wrong or only untidy.

**Scores.** Quality 3, Clarity 4, Significance 4, Value to this group 4, Overall 6, Confidence 4.

### Reviewer 3: Ecologist

**Summary.** Careful tests on a very narrow sample. The conclusions concern six circuits, a few templates and small models, and they move when the ablation method changes.

**Strengths**
- The reference distribution is varied and not fixed: circuit size runs from small to the full model in Figure 2.
- The impact statement says openly that inferences "can differ significantly" across setups (p. 23).

**Weaknesses**
- The input populations are templates such as "The noun lasted from the year XXYY to the year XX" (p. 3). Nothing shows that the circuit is used in ordinary text.
- The null model is a random walk through the graph (p. 8). As in ecological null models, that choice drives the result, and no alternative sampler is tried.
- The knockdown pattern appears under STR and disappears under zero ablation (p. 9). The two methods are not compared for the main results in Table 1.
- Tasks differ in model, dataset, score and ablation method, so comparing circuits across columns of Table 1 is confounded.

**Questions for the authors.** Does Table 1 change if every circuit is tested under both ablation methods?

**What I gained.** Caution about any circuit claim that names only one ablation method.

**What I still did not understand.** Whether any of this says much about current large models.

**Scores.** Quality 3, Clarity 3, Significance 2, Value to this group 3, Overall 3, Confidence 4.

### Reviewer 4: Computational Bayesian

**Summary.** Simple, well-specified procedures with released software. The reporting has errors that should have been caught, and estimation would have served better than testing.

**Strengths**
- Algorithms 1 and 2 (pp. 16-17) are short enough to implement directly. The `circuitry` package is public and is said to evaluate hundreds of circuits in minutes on one GPU (p. 20).
- The inflated-circuit idea (p. 6) is a neat way to get a reference distribution for edges when the irrelevant ones are unknown.

**Weaknesses**
- Appendix E.3 says Docstring fails minimality; Table 1, Figure 5 and the main text say it passes. The caption of Table 1 also appears to reverse the meaning of the ticks.
- Synthetic circuits get a tick for equivalence although Appendix E.1 says the test cannot be applied to them. With ties, P(circuit beats model) is 0, so Eq. 2 as written is false for a perfect copy.
- In Figure 5, IOI edges with changes near 1e-4 count as significant, because the reference changes are smaller still. Significance here is not importance.
- 100 random circuits is few for a claim about a 90% quantile, and no Monte Carlo error is shown.

**Questions for the authors.** Why not report posterior or interval estimates of the faithfulness difference, with a stated region of practical equivalence?

**What I gained.** A concrete template I could rewrite as a hierarchical model over edges and prompts.

**What I still did not understand.** How the kernel bandwidth was set, and how much HSIC p-values depend on it.

**Scores.** Quality 2, Clarity 3, Significance 3, Value to this group 4, Overall 4, Confidence 4.

### Reviewer 5: First-year PhD student

**Summary.** The easiest interpretability paper for me to enter, because I know hypothesis tests. Section 2 rebuilds the machine learning side from the start.

**Strengths**
- Section 2 defines task, circuit, ablation and faithfulness in order, with one running example (Greater-Than).
- Section 3 restates what a hypothesis test is, and each test ends in a boxed plain-English claim.

**Weaknesses**
- The direction of the null flips between Sections 3.1 and 3.2. With the Table 1 caption also saying the opposite of the text, I had to work out what a tick meant.
- With only weeks 1-3 I would be lost at "each incoming edge to an attention head splits into three: query, key, and value" (Figure 1) as a graph, at "negative mover heads" (p. 10), and at "compiled RASP programs" (p. 8). None is explained.
- HSIC is defined in Appendix B.3 through kernels and a trace; I took it as a black box.

**Questions for the authors.** Could you show the IOI circuit once, with what each part does?

**What I gained.** What people mean by a circuit, and that famous ones are only partly right.

**What I still did not understand.** Why corrupting a prompt is better or worse than setting activations to zero.

**Scores.** Quality 3, Clarity 3, Significance 3, Value to this group 4, Overall 5, Confidence 3.

## Synthesis

**Pros**
- Interpretability claims stated as hypotheses a statistician can read and criticise at once.
- Self-contained: ten pages, with circuits, ablation and faithfulness defined from scratch.
- Mixed results on well-known circuits, checked against synthetic ones.
- Its flaws are ones this group is well placed to find.

**Cons**
- Passing an idealized test means not rejecting, with no power analysis.
- Internal contradictions: the Table 1 caption, Docstring minimality in Appendix E.3, and equivalence for synthetic circuits.
- Small models and template prompts only. Results depend on the ablation method.
- It concerns circuits, not SAE features, so it covers only part of week 10.

**Where the reviewers disagree.** Reviewer 2 (6) values making the construct falsifiable. Reviewers 1 and 4 (4) like the aim but object to the direction of the nulls and the reporting errors. Reviewer 3 (3) thinks the scope is too narrow to matter. Reviewer 5 (5) found it the most approachable way in.

**Prerequisites not covered in weeks 1-4.** Activation patching and ablation (defined in Section 2.3); circuits (week 8); induction heads (week 7); HSIC and Tracr/RASP, which can be taken as black boxes.

**Exact sections to assign.** Sections 1-5 (pp. 1-10) and Appendix E (pp. 21-22). Appendix D.1 (pp. 19-20) helps with the tasks. Skip B. Tell readers in advance about the Table 1 caption. It is strong enough to be considered as a second main reading for week 10, not only optional.

**Open problem.** How can we gain positive evidence that a circuit explains a behaviour, when passing means failing to reject and the answer depends on the ablation method?

**Discussion question.** Rewrite one of the idealized tests as an estimation problem. What is the estimand, what would you put a prior on, and what region of practical equivalence would you defend?
