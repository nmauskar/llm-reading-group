# The Quest for the Right Mediator: Surveying Mechanistic Interpretability Through the Lens of Causal Mediation Analysis

Aaron Mueller, Jannik Brinkmann, Millicent Li, Samuel Marks, Koyena Pal, Nikhil Prakash, Can Rager, Aruna Sankaranarayanan, Arnab Sen Sharma, Jiuding Sun, Eric Todd, David Bau, Yonatan Belinkov. Computational Linguistics, accepted 8 September 2025 (the PDF calls itself a preprint of an upcoming MIT Press article). arXiv:2408.01416v3, 29 Sep 2025 (first posted 2024). https://arxiv.org/abs/2408.01416
Week 10. Proposed role: optional.

## Reading record

- Source: arXiv PDF v3 (48 pages), converted with pdftotext. I viewed Figures 2, 3 and C.1 and Table 2 as page images. Figure 4 was read from its caption only. Table 1 (notation) came out partly misaligned in the text.
- Main text: read in full, sections 1 to 8 (pp. 1-31).
- Appendices: all read (A to D, pp. 31-36).
- Not read: references (pp. 37-48). I did not check the survey's descriptions against the studies it cites.
- Version note: a LibKey lookup lists the published version as Computational Linguistics 52(1), pp. 331-378, March 2026, doi 10.1162/COLI.a.572, with "for NLP" added to the title. I read arXiv v3, not the published copy, so page numbers here are those of the arXiv PDF.

## Reading notes

- **Section 1 (pp. 2-3).** Defines mechanistic interpretability as extracting causal graphs that explain how internal computations mediate outputs. Organizes the field by the unit studied (the mediator), not by the method.
- **Section 2, equation 1, Figure 2 (pp. 3-6).** The indirect effect of a component is the change in an output metric when the component is set to a counterfactual value and the input is held fixed. Figure 2 defines it as counterfactual minus natural. Equation 1 has natural minus counterfactual, so the sign is reversed. The text says sparse autoencoders (SAEs) are "correlational" (p. 5).
- **Section 2.1 (pp. 6-8).** Three goals: explain behavior, verify a hypothesis, localize and edit. Criteria: sparsity, generality, selectivity, faithfulness, plus human understandability for the first goal. The authors say understandability may not be reliably measurable, and that selectivity is usually assumed, not measured.
- **Section 3 (pp. 8-9).** Other surveys and software. Skippable.
- **Section 4 (pp. 10-13).** History from 1986 to now: rule extraction, visualization, probes, then causal interventions from about 2017-2020. Probes "lack consistent baselines" and their claims were often not causally checked (p. 12).
- **Section 5, Table 2, Figure 3 (pp. 13-20).** Four kinds of unit: full layers; neurons and attention heads; directions or subspaces that do not line up with neurons; non-linear features. Finer units are more selective but harder to search and may be unfaithful, because they are fitted by an added model. Footnote 22 (p. 18): when one head is removed, others can compensate.
- **Section 6.1 (pp. 20-22).** Exhaustive search over a finite set, with one forward pass per component. Gradient attribution is a fast linear approximation that the authors call "technically not causal".
- **Section 6.2 (pp. 22-26).** Supervised search (probes, learned masks, alignment search) needs labels or a hypothesis. Unsupervised search (SAEs, clustering) does not, but gives no guarantee of a faithful, complete or non-redundant set. "An ideal or identifiable solution may not exist" (p. 26, citing Méloux et al. 2025).
- **Section 7.1 (pp. 26-28).** Recommendations: SAE-type directions to explain behavior, alignment search to verify a hypothesis, layers or neurons to localize. Also reports conflicting evidence: one study finds SAE directions better than neurons for debiasing; another finds supervised directions better than SAEs. Footnote 29: where an effect is localized is not always the best place to edit.
- **Section 7.2 (pp. 28-31).** Future work: non-linear features, models built to be interpretable, faster search, shared benchmarks. The authors' own benchmark measures only faithfulness and sparsity.
- **Appendix A (pp. 31-33).** How to choose the counterfactual value: a matched input, added noise, zero, the mean, or a resampled value. Matched inputs are precise but miss components; ablations catch more but are less specific. Zero may be a value the model never produces. A cross-reference to "§1.3" on p. 33 appears to mean A.3.
- **Appendix B (p. 34).** Table of forward-pass counts, excluding training time.
- **Appendices C and D (pp. 35-36).** Worked picture of alignment search on 12 + 9 with a carry variable; three scenarios matching goals to units.

## Reviews

These five reviews are simulated. No real statistician wrote them.

### Reviewer 1: Biostatistician

**Summary.** The title promises causal mediation analysis. The paper takes one quantity from it, the indirect effect, and leaves most of the theory behind. The taxonomy is useful, but the causal framing is thinner than it looks.

**Strengths.**
- Appendix A treats the choice of counterfactual value as part of the question asked. Zero, mean and matched-input interventions are different estimands, and the paper says what each will find.
- It says plainly that probes can return many false positives (p. 23) and that gradient attribution is not a causal test (p. 21).

**Weaknesses.**
- Equation 1 and Figure 2 give the indirect effect opposite signs, on the same page.
- The assumptions I would expect in a mediation paper are never discussed. In a deterministic network that we can fully intervene on, many of the usual confounding worries go away. That is the most interesting contrast with my field, and it is missing.
- Interaction between mediators appears only in footnote 22 and a table note. If other heads compensate, one-at-a-time indirect effects can miss important components.

**Questions for the authors.** Over what distribution of inputs is the indirect effect averaged, and how should its uncertainty be reported?

**What I gained.** A translation table: "activation patching" is setting a mediator to its value under another exposure.

**What I still did not understand.** Whether anyone decomposes the total effect in practice, or only ranks components.

**Scores.** Quality 2, Clarity 3, Significance 3, Value to this group 3, Overall 3, Confidence 5.

### Reviewer 2: Psychometrician

**Summary.** Asking what the unit of analysis should be is the right question. The paper gives sensible criteria for a good unit, then judges the units by argument instead of by measurement.

**Strengths.**
- Section 2.1 ties the criteria to the purpose of the study, much as validity depends on the use of a score.
- It admits that selectivity is assumed and that human understandability has no reliable measure (p. 7).
- It warns that a fitted probe or subspace may learn the concept itself instead of finding it in the model (pp. 19, 27).

**Weaknesses.**
- Identifiability gets one sentence (p. 26). For week 10 it is the central issue.
- The ratings in section 5 ("more selective", "faithfulness is likely to be worse") have no scale or common data behind them.
- Sensitivity of directions to "random variance" is a phrase in Table 2, with no discussion of what follows if two runs find different features.

**Questions for the authors.** If two sets of directions meet your four criteria equally well, are both explanations?

**What I gained.** Selectivity and generality as separate properties. I had been treating them as one.

**What I still did not understand.** How the Pareto trade-off is to be judged when only two of the criteria have usable measures.

**Scores.** Quality 3, Clarity 3, Significance 3, Value to this group 3, Overall 4, Confidence 4.

### Reviewer 3: Ecologist

**Summary.** A well-organized field guide. After nine weeks of separate papers, this would show me where each one sits and why people moved from neurons to directions.

**Strengths.**
- Table 2 puts units, strengths, weaknesses, methods and examples on half a page. I would keep it beside me for weeks 8 to 10.
- Section 4 explains the changes in method as responses to scale: small networks were read by hand, large ones could not be.
- Appendix D takes one task, multiple-choice questions, and shows how three different aims lead to three different designs.

**Weaknesses.**
- It never says how the literature was searched or what was left out.
- Few results are reported with numbers, so I cannot see how large any advantage is.

**Questions for the authors.** Which of the recommendations in section 7.1 would you drop first if a new benchmark went against them?

**What I gained.** The scale argument: the right unit depends on the question, as grain size does in landscape ecology.

**What I still did not understand.** Why layers are called both a basic unit of study (p. 13) and rare mediators (p. 16).

**Scores.** Quality 3, Clarity 4, Significance 3, Value to this group 4, Overall 5, Confidence 3.

### Reviewer 4: Computational Bayesian

**Summary.** A list of methods sorted by what they act on. There is no result, no comparison run by the authors, and little I can compute. I would spend the hour on something else.

**Strengths.**
- Appendix B gives the cost of each search in forward passes, which shows why gradient approximations exist.
- Section 6.1 explains attribution patching clearly as slope times change.

**Weaknesses.**
- It says stochastic optimization "will introduce confounds" (p. 19). Run-to-run variation is variance or multimodality, not confounding. The wrong word points to the wrong remedy.
- Table B.1 leaves out training time, which the text says can exceed a day for one SAE. That is the main cost for the method it recommends first.
- The advice to start with SAEs rests mainly on one cited study (p. 27). A page later, another study finds supervised directions "significantly more effective" for steering.
- Searching over sets of components is a variable selection problem. The paper offers greedy or top-k search and mentions no probabilistic approach.

**Questions for the authors.** How far off is the linear approximation in practice, and when does it reorder the top components?

**What I gained.** The cost table, and little else.

**What I still did not understand.** What the causal graph adds once the output is a ranked list of components.

**Scores.** Quality 2, Clarity 3, Significance 2, Value to this group 2, Overall 2, Confidence 4.

### Reviewer 5: First-year PhD student

**Summary.** This is the paper I wish I had read before week 8. It defines the words other papers assume: neuron, head, direction, subspace, probe, ablation.

**Strengths.**
- Figure 2 made the indirect effect clear in one look, and Figure 3 shows where each unit sits in a Transformer.
- The addition example in Appendix C (12 + 9 becomes 11 if the carry is switched off) is the first explanation of alignment search I could follow.
- The Othello example (p. 24) shows why a researcher's own hypothesis can be wrong.

**Weaknesses.**
- Sections 5 and 6 pack many citations into each paragraph, and I often lost the main point.
- Section 3 on software tools is no use to a group that only reads.
- The SAE description is two equations and a paragraph, with no training loss written out.

**Questions for the authors.** Which five of the cited papers should a newcomer read first?

**What I gained.** A vocabulary, and the difference between information being present and being used.

**What I still did not understand.** What a non-linear feature would look like, beyond the days-of-the-week circle.

**Scores.** Quality 3, Clarity 3, Significance 3, Value to this group 4, Overall 5, Confidence 2.

## Synthesis

**Pros.**
- Organizes interpretability by unit of analysis and by goal, in causal language statisticians partly know.
- Separates "information is present" (probes, SAEs) from "information is used" (interventions).
- Table 2, Appendix A and Appendix C are short, clear and reusable.
- Accepted at a journal and revised in 2025.

**Cons.**
- Verbal comparisons with few numbers, no stated search method, and heavy citation.
- The mediation theory is thin: equation 1 and Figure 2 disagree on sign, and interactions are left to notes.
- Identifiability and run-to-run stability, the topics of week 10, get about a sentence each.
- The advice to start with SAEs sits beside cited evidence that supervised directions work better for steering.

**Where reviewers disagree.** The student and the ecologist (5) want a map and find one. The computational Bayesian (2) sees a catalog with no evidence of its own. The biostatistician (3) is the hardest on the causal framing, because that is the part they know. The psychometrician (4) likes the criteria and misses the measurements.

**Prerequisites not covered in weeks 1-4.** Counterfactuals and indirect effects (many in the group will have these); probing classifiers; the residual stream; superposition and SAEs, which weeks 8 and 9 cover.

**Exact sections to assign.** Section 2 with Figure 2 and section 2.1 (pp. 3-8), Table 2 and Figure 3 (pp. 13-14), section 7.1 (pp. 26-28), Appendix A (pp. 31-33). About 12 pages. Skip sections 3, 4 and 7.2 and Appendix B. Keep it optional for week 10. It would serve better as background for week 8, since it defines terms and says little on whether features are real.

**One open problem.** How to attribute an effect to groups of components that interact or compensate for each other, when the number of groups is exponential and one-at-a-time effects can mislead.

**One discussion question.** In a clinical mediation study we cannot set the mediator at will, and here we can. Which of our usual assumptions become unnecessary, and which problems remain?
