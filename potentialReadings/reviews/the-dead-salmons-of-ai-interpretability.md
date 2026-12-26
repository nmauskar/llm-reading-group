# The Dead Salmons of AI Interpretability

Maxime Méloux, Giada Dirupo, François Portet, Maxime Peyrard. NeurIPS 2026, Position Paper Track. arXiv:2512.18792v2, 23 Nov 2026 (first posted December 2025). https://arxiv.org/abs/2512.18792
Week 10. Proposed role: main.

## Reading record

- Source: arXiv PDF v2 (28 pages), converted with pdftotext. I viewed Figure 1 and an enlarged Figure 4 as images.
- Main text: read in full, sections 1 to 7 (pp. 1-10).
- Appendices: all read (A to E and Table 1, pp. 22-28).
- Not read: references. I did not read the cited studies, so I cannot confirm the paper's summaries of them.
- Version note: v2 is the accepted version. Earlier copies may differ.

## Reading notes

- **Position statement (p. 1).** Claims about what a model does should be treated as statistical and causal inference, with uncertainty, meaningful null models, robustness checks and identifiability analysis.
- **Section 1, Figure 1 (pp. 1-2).** A randomly initialized BERT still yields principal components "correlated" with sentiment at p < 0.05, and a probe that beats guessing. The authors say correction for multiple comparisons would remove the first effect. The harder cases beat chance but not a random network.
- **Section 2 (pp. 3-4).** Reviews reports of the same problem in saliency maps, probes, SAEs, circuits, causal abstraction and written rationales.
- **Section 3 (p. 4).** Four failure modes: F1 estimation error, F2 misspecification, F3 non-identifiability, F4 the quantity measured is not the one claimed. Separates underspecification (many predictive models fit) from overdetermination (several pathways each suffice).
- **Section 4.1, equation 1 (pp. 5-6).** An interpretability task is a triple: a distribution over questions μ, a class of explanations E, an error measure D. The task is identifiable if expected error has a unique minimizer in E, up to accepted symmetries.
- **Section 5 (pp. 7-8).** Workflow: declare the task, report residual risk, report the whole equivalence class if there is one, quantify uncertainty, test against computational nulls, state scope. Many nulls cost one forward pass or less.
- **Section 6 (pp. 8-9).** Answers five opposing views and says where the framework does not apply, including exploratory work.
- **Section 7.2 (p. 10).** Sketches a Bayesian version: prior over explanations, posterior given traces, and active choice of the next query.
- **Appendix A, equation 2, Figure 4 (pp. 22-23).** Test against 100 random re-initializations. Text: no sentiment layer in BERT beats the random models; only middle layers do for part of speech; spatial coordinates are readable from raw embeddings (R² about 0.45) and later layers improve on random blocks.
- **Figure 4, checked by eye (p. 23).** In panel A the pretrained curve reaches about 0.89 at layer 12, above every plotted random run (roughly 0.73-0.77), yet is marked "ns". By equation 2 that pattern would give a p-value near 0.01. In panel C the bars carry "***", but with B = 100 the smallest possible p-value is 0.0099. The stars are not defined.
- **Appendix B (pp. 23-24).** Worked example Y = A or B, both copies of X. Ablation faithfulness accepts {A}, {B} and {A, B} equally. Adding do(A) and do(B) questions leaves only {A, B}.

## Reviews

These five reviews are simulated. No real statistician wrote them.

### Reviewer 1: Biostatistician

**Summary.** The position is right and written in my language: estimand, null, uncertainty, scope. The one empirical section does not meet the paper's own standard.

**Strengths.**
- F4, the mismatch between estimand and claim, is named separately from noise. "Decodable" being reported as "used" is a case I can teach.
- Different nulls answer different questions (p. 5), and the paper lists six with their purpose.

**Weaknesses.**
- Figure 4A marks layer 12 "ns" although it sits above all plotted random runs. That contradicts the test in equation 2 as described, and the text draws a headline from it.
- "None are statistically distinguishable" is treated as a finding. Absence of significance is not equivalence, and the panel shows a gap of about 0.15.
- About 38 layer-wise tests across three tasks, with no multiplicity correction, in a paper named after a multiplicity failure.

**Questions for the authors.** What test produced the labels in Figure 4?

**What I gained.** A reporting checklist I would hand to a collaborator.

**What I still did not understand.** What power these tests have.

**Scores.** Quality 2, Clarity 4, Significance 4, Value to this group 4, Overall 5, Confidence 5.

### Reviewer 2: Psychometrician

**Summary.** The best statement I have read of why interpretability is a measurement problem. It defines identifiability for an explanation and gives a counterexample small enough to do on a board.

**Strengths.**
- Appendix B is excellent: three circuits fit equally, minimality does not help, and richer questions do. It is the interpretability version of a factor model that needs more indicators.
- Recommends reporting the equivalence class, as we should for rotationally equivalent solutions.
- Separates underspecification from overdetermination and gives each its own remedy (p. 4).

**Weaknesses.**
- SAEs get two or three sentences and one worked row at most. A group arriving from week 9 will want more.
- "Up to predefined acceptable symmetries" carries a lot of weight with no guidance on which symmetries are acceptable.

**Questions for the authors.** What are μ, E and D for an SAE? Table 1 has no SAE row.

**What I gained.** A triple I can apply to every paper we have read.

**What I still did not understand.** How to tell in practice that a task is not identifiable, short of finding two answers.

**Scores.** Quality 3, Clarity 4, Significance 4, Value to this group 4, Overall 6, Confidence 5.

### Reviewer 3: Ecologist

**Summary.** I agree with most of it and learned less than I hoped. It is a call for null models, which my field argued about for decades, and it does not mention how hard choosing a null turned out to be.

**Strengths.**
- The random network as a null is concrete and cheap (p. 8), and it exposes how much structure is already in the inputs.
- Appendix A.1 states carefully that the result does not mean other layers lack part-of-speech information.

**Weaknesses.**
- Nobody believes a trained network equals a random one. Rejecting that null says little about which mechanism is present, though section 4 does call it "a low bar".
- Section 2 is a catalogue of failures. It does not say how often the methods succeed, so I cannot judge prevalence.
- Evidence comes from BERT and a 160M-parameter Pythia; no current LLM.

**Questions for the authors.** Which null would have caught a real published false claim about a large model?

**What I gained.** Confirmation that my instincts transfer.

**What I still did not understand.** What a good positive result looks like under this framework.

**Scores.** Quality 3, Clarity 4, Significance 3, Value to this group 3, Overall 4, Confidence 4.

### Reviewer 4: Computational Bayesian

**Summary.** Good framing, little machinery. The formal part is risk minimization with new labels, and the Bayesian part is one paragraph.

**Strengths.**
- Monotonicity (Appendix B, remark iii) is a clean and usable fact: more queries can only shrink the set of exact minimizers.
- Interchange-intervention accuracy is recovered as 1 minus the risk for a particular μ, so the framework connects to an existing metric.

**Weaknesses.**
- "By design ... no dead salmon artifacts can remain" (p. 22) is false for a level-α test repeated over layers.
- The prior over circuits and the likelihood of traces (p. 10) are never specified even for the two-node example, where it would take five lines.
- Identifiability is defined through a unique minimizer, which ignores near-ties. With finite traces, near-ties are the practical problem.
- I found no code link.

**Questions for the authors.** What is P(traces | explanation) when the network is deterministic?

**What I gained.** A project idea: posterior over circuits with sequential design.

**What I still did not understand.** How to compute anything over E at realistic size.

**Scores.** Quality 2, Clarity 3, Significance 3, Value to this group 4, Overall 4, Confidence 4.

### Reviewer 5: First-year PhD student

**Summary.** I could read nearly all of it. The dead salmon story gave me a hook, and Appendix B made the point I had missed in the main text.

**Strengths.**
- Appendix D defines statistical models, estimators and structural causal models from scratch.
- The F1 to F4 list gives me words for criticising earlier weeks' papers.

**Weaknesses.**
- Lost me: "interchange intervention", "causal abstraction", "amnesic probing", "hydra effect", "subspace patching", "alignment map". Section 4.1 leans on several of them.
- The dense citation strings in sections 2 and 3 are tiring.
- Section 3 opens by saying the same sentence twice.

**Questions for the authors.** Can you take one real circuit paper and fill in the workflow from section 5?

**What I gained.** Beating chance is not the right bar.

**What I still did not understand.** How the framework applies to an SAE feature.

**Scores.** Quality 3, Clarity 3, Significance 4, Value to this group 4, Overall 5, Confidence 3.

## Synthesis

**Pros.** Written in the group's own vocabulary. Names failure modes that apply to every earlier interpretability reading. Appendix B is a ten-minute board exercise. Short main text (10 pages). Argues with opposing views.

**Cons.** A position paper with thin evidence. Figure 4 disagrees with the test described. No multiplicity control. SAEs are barely treated. The Bayesian section is a sketch.

**Where the reviewers disagree.** The psychometrician (6) sees the missing definition for the field. The ecologist (4) sees a familiar null-model argument that stops early. The computational reviewer (4) wants a worked posterior. The biostatistician (5) likes the position and dislikes the experiment.

**Prerequisites not covered in weeks 1-4.** Probing, ablation and activation patching, interchange interventions. Weeks 8 and 9 cover part of this.

**Exact sections to assign.** Sections 1, 3, 4, 5 and 7.2 (about 7 pages), Appendix A with Figure 4, and Appendix B. Skip sections 2 and E except as reference lists.

**One open problem.** Which interpretability tasks are identifiable, and what is the cheapest extra set of interventions that makes a given one so?

**One discussion question.** Using equation 2 and Figure 4A, would you call the sentiment result at layer 12 significant? What does your answer say about the paper's claim?
