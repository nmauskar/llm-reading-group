# A Survey on Sparse Autoencoders: Interpreting the Internal Mechanisms of Large Language Models

Dong Shu, Xuansheng Wu, Haiyan Zhao, Daking Rai, Ziyu Yao, Ninghao Liu, Mengnan Du. 2025, EMNLP 2025 Findings according to the arXiv comment field. arXiv 2503.05613v3 (23 Sep 2025). https://arxiv.org/abs/2503.05613
Week 9, proposed role: optional.

## Reading record

- Source: PDF from arXiv (v3), 23 pages, converted with pdftotext.
- Read: all main text (sections 1 to 6 and Limitations) and all appendices (A to G).
- Figures looked at as images: 2, and Table 2. Figures 1 and 3 were read from captions and extracted labels.
- Not read: references. I did not check the survey's summaries against the papers it cites.

## Reading notes

- **1 Introduction.** Neurons respond to several unrelated concepts, probably because models store more features than they have neurons (superposition). SAEs learn an overcomplete, sparse code for activations to pull these apart.
- **2.1 Basic framework (equations 1-3).** Encoder h(z) = σ(zW_enc + b), decoder ẑ = hW_dec + b, with many more latents than input dimensions (m ≫ d). Loss: squared reconstruction error plus α times the L1 norm of h. A larger α gives sparser codes and worse reconstruction.
- **2.2 Variants (Table 1).** Six architectures and seven training strategies are listed, with details moved to appendix C.
- **3 Explaining features (equations 4-8, Figure 2).** Input-based: list the texts that most activate a feature (MaxAct). Output-based: list the words whose output embeddings align best with the feature (VocabProj), or correct this for frequent words (MutInfo). The authors cite work finding output-based explanations better for control.
- **4 Evaluation.** There is no ground truth. Structural metrics cover reconstruction and sparsity. Functional metrics cover interpretability, probing, absorption, robustness and unlearning.
- **5 Applications (Figure 3).** Steering outputs by adding a feature vector, and studies of hallucination, in-context learning, refusal and sycophancy.
- **6 and Limitations.** SAEs are "a promising approach". The authors state that they do not cover the history of sparse coding.
- **Appendix C.** The L1 penalty shrinks activations. Gated, TopK and JumpReLU designs address this. Gemma Scope used 4 billion tokens for 16.4K features and 16 billion for 1M.
- **Appendix D (Table 2).** For five Gemma SAEs, explained variance rises from 0.824 to 0.941 as average active latents go from 22 to 472. Sparse probing accuracy is 0.952 to 0.958 against 0.958 for the raw activations.
- **Appendix F.** Simple probes beat SAEs in AxBench, and SAEs show no consistent advantage over 113 probing data sets (Kantamneni et al.).
- **Appendix G.** Open challenges: incomplete dictionaries, weak theory, reconstruction error (cited as comparable to a model with 10% of the pretraining compute) and cost.

## Reviews

These reviews are simulated. No real statistician wrote them.

### Reviewer 1: Biostatistician

**Summary.** A catalogue of methods with little weighing of evidence. The most important negative findings are in the second-to-last appendix.

**Strengths**
- Section 4 says plainly that there is no ground truth and separates fit measures from usefulness measures.
- Appendix F reports two negative studies fairly.

**Weaknesses**
- There is no search strategy or inclusion rule, and no assessment of the quality of the cited studies. By the standards of a systematic review this is a narrative overview.
- The conclusion says SAEs "effectively address" polysemanticity. The evidence against practical benefit (appendix F) is not mentioned in the main text at all.
- Table 2 has one run per cell and an unexplained "-1" for the KL value of the Pythia SAE.

**Questions for the authors.** Why is appendix F not in section 4 or 5?

**What I gained.** A vocabulary list and pointers to the skeptical papers.

**What I still did not understand.** Which applications in section 5 were checked against a baseline.

**Scores.** Quality 2, Clarity 3, Significance 2, Value to this group 2, Overall 3, Confidence 4.

### Reviewer 2: Psychometrician

**Summary.** The survey sets out the model in terms I know: loadings, scores and a sparsity penalty. It never asks whether the solution is unique.

**Strengths**
- Equations 1 to 3 give the model and objective in half a page. That is all I need to see it as penalised overcomplete factor analysis.
- Section 3 distinguishes naming a factor by what activates it from naming it by what it affects. That is close to content against consequential validity.

**Weaknesses**
- Identifiability is absent. Seed-to-seed instability is not listed among the challenges in appendix G, although appendix C.2 describes a method (Feature Aligned SAE) whose premise is that features found by several SAEs are more trustworthy.
- "Feature absorption" gets two definitions. Section 4.2 says it is a feature capturing several independent concepts. Appendix D says it is the correct latent failing to fire while a similar one fires. Only one can be the metric in Table 2.

**Questions for the authors.** Do two SAEs with the same explained variance contain the same features?

**What I gained.** The objective function and the two ways of labelling a factor.

**What I still did not understand.** Why such overcomplete codes should be interpretable at all.

**Scores.** Quality 2, Clarity 3, Significance 3, Value to this group 3, Overall 4, Confidence 4.

### Reviewer 3: Ecologist

**Summary.** Good for orientation. I would hand it out as a glossary and not discuss it.

**Strengths**
- Figure 2 shows a complete feature report for one feature (food words, a starch passage, two histograms), which finally made "feature" concrete.
- Appendix C.3 gives real amounts of data, from 4 to 16 billion tokens.
- Specialized SAEs for rare concepts are described (appendix C.2), which is the rare species problem.

**Weaknesses**
- What data the SAEs were trained on, and how that shapes the features, gets almost no attention beyond volume and shuffling.
- Section 4.2 treats generalisation in two sentences: longer sequences and finetuned models.

**Questions for the authors.** Which features disappear if the SAE is trained on a different corpus?

**What I gained.** A map of the topic and the names I need for searching.

**What I still did not understand.** How often a typical feature looks as clean as the one in Figure 2.

**Scores.** Quality 3, Clarity 3, Significance 2, Value to this group 4, Overall 4, Confidence 3.

### Reviewer 4: Computational Bayesian

**Summary.** The equations look useful at first and are unreliable in detail. I would not learn the algorithms from this.

**Strengths**
- Appendix C puts Gated, TopK, BatchTopK, JumpReLU and Switch SAEs side by side with losses.
- It explains why L1 causes shrinkage and how gating separates selection from magnitude. Anyone who knows the lasso or spike-and-slab priors will see the parallel.

**Weaknesses**
- Shapes are inconsistent. Equation 1 multiplies z on the left of a d × m matrix; equation 10 puts the same d × m matrix on the left of z.
- Equation 4 scores a text by its inner product with the decoder row. What people call feature activation is the encoder output from equation 1.
- Appendix G.4 claims the overall SAE training compute exceeds that of the original model, with no citation or calculation.
- Appendix D says Gemma L0:445 probing accuracy exceeds the baseline. Table 2 shows 0.958 for both.
- Nothing says how JumpReLU or an L0 penalty is optimised, although neither gives useful gradients at the threshold.

**Questions for the authors.** Which of these claims were rerun and which were taken from the cited papers?

**What I gained.** A list of variants to look up elsewhere.

**What I still did not understand.** How training actually works for the discontinuous ones.

**Scores.** Quality 1, Clarity 2, Significance 2, Value to this group 2, Overall 2, Confidence 4.

### Reviewer 5: First-year PhD student

**Summary.** This was my first page on SAEs and sections 1 to 3.1 worked. After that it became lists of names.

**Strengths**
- Figure 1a and equations 1 to 3 follow on from the superposition reading in week 8.
- It explains in words what happens when α is too high or too low (section 2.1).
- The steering example in Figure 3 (one prompt, three steered replies) is memorable.

**Weaknesses**
- Section 4 names more than fifteen metrics in about two pages. I lost it at "RAVEL", "Targeted Probe Perturbation", "Delta LM Loss" and "Spurious Correlation Removal".
- "Dead latents", "feature splitting" and "residual stream" appear before or without a definition.
- In Table 2 the KL and cross-entropy values go up toward 1 when things improve. They are evidently rescaled, but the paper does not say so.

**Questions for the authors.** Which two metrics should a newcomer learn first?

**What I gained.** I can write down what an SAE is and what it is trained to do.

**What I still did not understand.** Section 3.2 on mutual information.

**Scores.** Quality 3, Clarity 3, Significance 3, Value to this group 4, Overall 4, Confidence 2.

## Synthesis

**Pros.** A quick definition of the SAE and its loss, a clear split between input-based and output-based explanations, and a broad index of variants, metrics and applications.

**Cons.** Uncritical in the main text. Negative evidence is in appendix F, and seed instability is missing from the challenges. Several technical slips: two definitions of absorption, inconsistent matrix shapes, and an unsupported cost claim. Section 4 is a list.

**Where the reviewers disagree.** The student, the ecologist and the psychometrician would keep it as a reference for vocabulary. The computational Bayesian would not trust its equations, and the biostatistician objects to where it puts the bad news.

**Prerequisites not covered in weeks 1-4.** Little for sections 1 to 3.1, if week 8 has covered superposition. Section 4 assumes probing, ablation and unlearning.

**Sections to assign (as optional).** Sections 1, 2.1 and 3, with Figures 1 and 2, then appendices F and G. Use section 4 and appendix C as reference only. It should not replace a primary SAE paper.

**Open problem.** With no ground truth, what would count as evidence that an SAE has found the right features?

**Discussion question.** Compare the loss in equation 3 with a sparse factor model you have fitted. What prior does the L1 term imply, and what does the survey leave out that you would report?
