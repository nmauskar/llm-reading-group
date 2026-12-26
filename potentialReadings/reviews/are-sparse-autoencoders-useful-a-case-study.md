# Are Sparse Autoencoders Useful? A Case Study in Sparse Probing

Subhash Kantamneni, Joshua Engels, Senthooran Rajamanoharan, Max Tegmark, Neel Nanda. 2025, arXiv preprint 2502.16681v1 (23 Feb 2025); no venue is stated on this version, and I did not check for a later publication. https://arxiv.org/abs/2502.16681
Week 10, proposed role: optional.

## Reading record

- Source: PDF from arXiv (v1, the only version listed), 30 pages, converted with pdftotext (layout mode for pages 1 to 6, reading order for pages 5 to 9 and 13 to 30).
- Read: all main text (sections 1 to 8, pages 1 to 9) and all appendices (A to J, pages 15 to 30), including Tables 3 to 9.
- Figures looked at as images: 3 to 9. Figures 1, 2 and 10 to 22 were read from captions and extracted labels.
- Not read: references; code.

## Reading notes

- **1 Introduction (p. 1-2).** There is no ground truth for the concepts a model uses. The authors propose a different test: do SAEs improve a real task over strong baselines? The task is probing, which means training a small classifier on a model's hidden states.
- **2.1-2.3 Setup (p. 2-3).** 113 binary classification data sets; Gemma-2-9B, with core results repeated on Llama-3.1-8B. An SAE probe picks the k latents whose means differ most between classes, then fits L1 logistic regression. Baselines: logistic regression, PCA regression, nearest neighbours, XGBoost and a small neural network. Outcome: AUC on held-out data.
- **2.4 "Quiver of arrows" (p. 3-4, appendix C.4).** Choose the best method by validation AUC, report its test AUC, and ask whether adding SAE probes to the set of candidates raises it.
- **3.1 Standard conditions (p. 4, Figure 4).** SAE probes are chosen for 14 of 113 tasks. The mean change in test AUC is -0.003 ± 0.002. On Llama it is -0.000 ± 0.001 (Figure 18).
- **3.2 Hard conditions (p. 4-5, Figure 6).** Few examples (2 to 1,024), class imbalance (5% to 95%) and label noise (0 to 50%). No average gain anywhere; a clear loss under label noise.
- **3.3 Covariate shift (p. 5-6, Figure 7).** Eight shifted data sets. By eye mean AUC is about 0.82 for logistic regression and 0.72 for the SAE probe.
- **4.1 Pruning and generalization (p. 6, Figure 8).** Removing latents an LLM calls spurious helps a little (0.024 and 0.052 AUC on two tasks). A "living room" latent has AUC 0.99 in English and 0.64 on French prompts, where it does not fire at all.
- **4.2-4.3 Interpretability (p. 6-8, Figures 9-10).** SAE latents pointed to mislabelled CoLA sentences and to a punctuation artefact in an AI-versus-human data set. Plain logistic regression could find both.
- **5 Illusions (p. 8, Figure 11, Table 9).** SAE probes beat last-token baselines on 2.2% of data sets. Pooling SAE latents over tokens raises this to 19.6%, and adding a fair pooled baseline cuts it to 8.7%.
- **6 Architectures (p. 8-9, Figure 12).** Newer SAE designs show a slight upward trend that is not statistically significant.
- **7 Conclusion and limitations (p. 9).** Probing is itself a proxy. Even true features might give little advantage. "We do not consider this work to be a wholesale critique of the SAE paradigm."
- **Appendices.** C.1 admits that k and the SAE were chosen with test AUC. E.1: ties are broken in favour of the SAE at small sample sizes. J: turning latents into 0/1 values does not help.

## Reviews

These reviews are simulated. No real statistician wrote them.

### Reviewer 1: Biostatistician

**Summary.** A pragmatic trial of SAEs against standard care, across 113 sites. The answer is a well-supported null.

**Strengths**
- The estimand is right: the gain to a practitioner who already has five good methods (section 2.4).
- Method selection uses validation data only, and appendix C.1 admits the one place where test data leaked in.
- Section 5 shows how a favourable result (19.6%) shrinks to 8.7% once the control arm is given the same advantage.

**Weaknesses**
- The 113 data sets are not independent. Table 3 has three athlete sports, three cancers, four news classes and about twenty phrase-detection tasks. The interval of ± 0.002 treats them as separate evidence.
- Section 5 and Table 9 say 60 data sets. Table 9 lists 46, and 2.2%, 19.6% and 8.7% are 1, 9 and 4 out of 46. The denominator is misreported.

**Questions for the authors.** What does a hierarchical model by data set family give for the mean effect?

**What I gained.** Good language for a fair comparison: match the effort spent on the control.

**What I still did not understand.** What an "attention-pooled" probe is doing.

**Scores.** Quality 4, Clarity 4, Significance 3, Value to this group 4, Overall 5, Confidence 5.

### Reviewer 2: Psychometrician

**Summary.** This tests whether factor scores predict better than the raw items. They usually do not, in any field, so the null says less about whether the factors are real than readers may think.

**Strengths**
- Section 4.2 shows a label failing validity checks: a latent with AUC 0.989 for Italy is described as "names of researchers and scientific authors".
- In Table 5 the latent an LLM ranked least relevant to "living room" (scientific equipment) has the highest AUC on the shifted data. The authors print this against their own procedure.

**Weaknesses**
- Predictive validity is a weak test of the construct. The SAE is a lossy function of the activations, so a good classifier on the raw activations should be hard to beat. The authors concede part of this in the limitations.
- Taking the top k latents by mean difference (equation 1) ignores redundancy among them, so the SAE probe may be a poor use of the latents.

**Questions for the authors.** With known true features, how large an advantage would this test detect?

**What I gained.** Examples of mislabelled factors that I can use in class.

**What I still did not understand.** Why higher L0 SAEs, which are less sparse, give better probes.

**Scores.** Quality 3, Clarity 4, Significance 3, Value to this group 3, Overall 4, Confidence 4.

### Reviewer 3: Ecologist

**Summary.** The paper for people who work with bad data. Scarcity, imbalance, wrong labels and shifted domains are my daily problems, and all four are tested.

**Strengths**
- Four realistic regimes, each varied over a grid (section 3.2).
- Section 4.3 finds actual data faults: suspect labels in a benchmark, and text class confounded with the final punctuation mark.
- Covariate shift is included and is where SAE probes lose most (Figure 7).

**Weaknesses**
- The explanation of the French failure does not fit Figure 8. The text proposes that the latent fires in English and not in other languages, but it fires strongly for Spanish and German and moderately for most others. French is nearly alone at zero, and French is the language used for the shift.
- Only eight shifted data sets, three of them translations.
- The claim that about 25% of CoLA labels are wrong rests on a vote of three LLMs. Human annotators disagreed on 13%.

**Questions for the authors.** What happens if the living-room prompts are translated to Spanish instead?

**What I gained.** A checklist of stress tests for any derived feature.

**What I still did not understand.** Whether the living-room latent is typical.

**Scores.** Quality 3, Clarity 4, Significance 4, Value to this group 4, Overall 5, Confidence 4.

### Reviewer 4: Computational Bayesian

**Summary.** Sound benchmarking with familiar tools. There is little here about how SAEs work, and I kept waiting for a model.

**Strengths**
- Appendix C gives search ranges for every method and the validation rule by sample size (Table 4), and the code is public.
- Core results are repeated on a second model and a second family of SAEs (appendix F).

**Weaknesses**
- Ties are broken in favour of the SAE at small n (appendix E.1), exactly where the prior-like benefit of SAEs was expected. That adds noise to the key test.
- There is a ceiling. In Table 9, 21 of 46 last-token baselines already have AUC of 0.99 or more, so many tasks cannot show a gain. Averages over all tasks dilute any effect.
- An error in section 4.1: pruning is said to increase AUC by 0.077 for one task, but the next sentence and Figure 20's caption imply a decrease.

**Questions for the authors.** What is the mean change among tasks with baseline AUC below 0.9?

**What I gained.** A set of 113 tasks I might reuse.

**What I still did not understand.** Whether a sparsity prior on the raw activations would do the same job as the SAE.

**Scores.** Quality 3, Clarity 3, Significance 3, Value to this group 2, Overall 3, Confidence 4.

### Reviewer 5: First-year PhD student

**Summary.** I could read this without help. It is logistic regression, AUC and held-out data, with an SAE as one of the inputs.

**Strengths**
- Table 1 shows real prompts with their targets.
- Figure 2 explains both the SAE probe and the "quiver" on one page.
- Section 5 is a story about nearly fooling yourself, told with numbers.

**Weaknesses**
- I needed week 9 for "L0", "width", "JumpReLU", "Gemma Scope" and "Neuronpedia". Appendix A.3 defines the first two, but only after page 14.
- Data sets are called by codes such as "87 glue cola", and there are many of them.
- Latent 122774 is printed as 12274 on page 6, so I looked for a second latent.

**Questions for the authors.** Is there a task where you would still use an SAE?

**What I gained.** What a probe is, and that an interpretable input does not have to be a better one.

**What I still did not understand.** Why the last token holds information about the whole prompt.

**Scores.** Quality 3, Clarity 4, Significance 3, Value to this group 4, Overall 5, Confidence 3.

## Synthesis

**Pros.** The most accessible paper of the week 10 set, with familiar methods, a well-defined estimand and a broad sample of tasks. Section 5 is an excellent case on fair baselines. The authors disclose leakage and awkward results.

**Cons.** It tests usefulness for prediction, not whether features are real, stable or causal. Data sets are clustered and many are at ceiling. There are several slips: 46 rows for 60 data sets, a reversed sign, and a language explanation that its own figure weakens.

**Where the reviewers disagree.** The biostatistician and the ecologist would assign it for the design and the messy-data regimes. The psychometrician doubts that predictive gain speaks to construct validity. The computational Bayesian finds it routine for this group.

**Prerequisites not covered in weeks 1-4.** What a linear probe is, and SAE width and L0 (week 9). Little else.

**Sections to assign (as optional).** Sections 1, 2, 3 and 5, then the limitations on page 9. Add section 4.1 with Figure 8 for the group to critique. Skip section 6 and most appendices, but look at Table 9.

**Open problem.** If SAE features do not improve prediction, what task would show that they capture something simpler methods miss?

**Discussion question.** The SAE is computed from the same activations the baseline sees. Before reading section 3, in which regimes would you have expected it to help, and what prior does that expectation encode?
