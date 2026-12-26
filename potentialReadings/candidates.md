# Candidate readings, ranked

## Method and limits

Each of the 28 papers and posts below was read in full by one agent. That agent then wrote five NeurIPS-style reviews, each in the role of a different applied Bayesian statistician. A second agent (the verifier) read all 28 review files, checked at least three claims per paper against the source text or page images, checked titles, authors, years and links on the canonical pages, and made this ranking.

- **The reviewers are simulated.** The five reviews of a paper come from one model playing five roles, so they are correlated. They are not five independent opinions. The ranking does not use average scores.
- **Scores** are listed in this order: biostatistician, psychometrician, ecologist, computational Bayesian, student. The scale is 1 to 6.
- **What was not read.** Nobody read the reference lists, linked code or cited papers. For the two surveys on data selection, the SAE survey and the mediation survey, the descriptions of other papers were therefore not checked. Some figures were read only through captions. Each review file has a reading record.
- **The verifier did not read the papers in full again.** It searched the texts for specific claims and viewed selected pages.
- **Retraction checks are partial.** LibKey resolved 5 of the 28 records, with no alerts. For the other 23, retraction status was not checked. All 23 exist on arXiv or the authors' site, and the arXiv records show no withdrawal notice.
- **Not reviewed here:** the readings for weeks 1 to 4 and week 7. No new candidates were proposed for those weeks.

### Main recommendations

| Week | Main reading 1 | Main reading 2 | Change from the plan |
|---|---|---|---|
| 5 | Survey on Data Selection for Language Models | A Pretrainer's Guide to Training Data | Pretrainer's Guide moves up from optional. Removing Noise moves down to optional. |
| 6 | Large-Scale Data Selection for Instruction Tuning | RLHF: A Statistical Perspective | The RLHF paper moves up. The instruction-tuning survey is rejected. |
| 8 | A Mathematical Framework for Transformer Circuits | Toy Models of Superposition | Both stay. Two optional papers move here from week 10. |
| 9 | Towards Monosemanticity | From Directions to Regions | As proposed. |
| 10 | Sparse Autoencoders Trained on the Same Data | Sanity Checks for Sparse Autoencoders | **Sanity Checks should replace Toward Identifiable SAEs**, which becomes optional. |

The four existing readings were judged on the same terms as the new ones. Three stay as main readings and one moves to optional.

## Week 5. Pretraining data selection

| Rank | Reading | Recommendation | Scores | Main pro | Main con | Reviews |
|---|---|---|---|---|---|---|
| 1 | [A Survey on Data Selection for Language Models](https://arxiv.org/abs/2402.16827) (Albalak et al., 2024) | Main | 3, 5, 6, 3, 4 | Covers filtering, deduplication and mixing in one framework, and post-training too | No effect sizes; 81 pages, so it must be cut | [reviews](reviews/a-survey-on-data-selection-for-language.md) |
| 2 | [A Pretrainer's Guide to Training Data](https://arxiv.org/abs/2305.13169) (Longpre et al., 2023) | Main | 4, 4, 6, 3, 5 | 28 models trained on deliberately varied data | One run per condition; an unexplained gap between baselines | [reviews](reviews/a-pretrainer-s-guide-to-training-data.md) |
| 3 | [Removing Noise, not Finding Gold](https://arxiv.org/abs/2510.00866) (Nait Saada et al., 2025) | Optional | 3, 5, 5, 3, 4 | Explains quality filtering as a likelihood ratio | The headline comparison is confounded | [reviews](reviews/removing-noise-not-finding-gold-quality-filtering.md) |
| 4 | [DataDecide](https://arxiv.org/abs/2504.11393) (Magnusson et al., 2025) | Optional | 5, 4, 3, 5, 3 | 1,050 models, with seeds at the target scale | Never says which data recipes are best | [reviews](reviews/datadecide-how-to-predict-best-pretraining-data.md) |
| 5 | [Improving Pretraining Data Using Perplexity Correlations](https://arxiv.org/abs/2409.05816) (Thrush et al., 2024) | Optional | 5, 3, 4, 5, 2 | Data selection as estimation, with a preregistered test | Mean loss predicts almost as well; heavy notation | [reviews](reviews/improving-pretraining-data-using-perplexity-correlations.md) |
| 6 | [ADMIRE-BayesOpt](https://arxiv.org/abs/2508.11551) (Chen et al., 2025) | Optional | 3, 3, 2, 5, 3 | Gaussian processes applied to data mixing | Tiny gains with no between-seed noise | [reviews](reviews/admire-bayesopt-accelerated-data-mixture-re-weighting.md) |

**1. A Survey on Data Selection for Language Models.** This is the only candidate that covers all three topics of the week. It also has five pages on instruction and preference data (sections 4 and 5), which makes it the survey for both halves of the data selection block. It says openly that evidence is missing. It stops in mid-2024 and has no mention of FineWeb, DataComp-LM or DeepSeek. Assign 2.1 to 2.3, 3.2 to 3.5, 3.8, 3.9.1 and 10.3 (about 20 pages).

**2. A Pretrainer's Guide to Training Data.** The survey has no experiments, and this paper has the most readable ones. It varies age, quality, toxicity and domain, and shows that "quality" and "toxicity" are different axes. The models are small and from 2023, and deduplication is applied but never varied. The same unfiltered baseline scores differently in Tables 14 and 15 (for example 91.2 against 93.1), which makes a good exercise. The Table 15 caption also says quality filtering lowers toxicity identification, while its own scores mostly rise. Assign sections 1, 2.2, 3, 5, 6 and 8, plus Tables 14 and 15.

**3. Removing Noise, not Finding Gold.** This is the first alternate for a main slot. The density-ratio account of filtering suits this group well, and it is more current than Longpre et al. It ranks lower for two reasons. It covers filtering only, and its main comparison sets a 20% cut against a 1% cut. Its description of importance sampling is also wrong as stated. Swap it in if the group prefers a critique session. Assign sections 1 to 6 and Appendix C.

**4. DataDecide.** The best experimental design in the week, and a direct follow-on from scaling laws in week 4. It invites a hierarchical model. It asks how to test a data choice, not what makes data good, so it cannot open the topic. Assign sections 1, 2.1 to 2.3, 3.1, 3.2 and 3.4.

**5. Perplexity Correlations.** Preregistration and a reported null are rare in this literature. The clustered models and correlated predictors are familiar problems. The overall gain over mean loss is significant (p = 0.035), but no single comparison is, and there is no gain on data that were already filtered. It is too technical for a main reading. Assign sections 1, 3, 4.1 and 5, and Figure 6.

**6. ADMIRE-BayesOpt.** Included because members will know the tools. The main gain is 59.35 against 59.19, with no estimate of noise between seeds. Read it only if the group wants a Gaussian process example. Assign sections 1, 3, 4.1, 5.1 and 6.1.

## Week 6. Post-training data selection

| Rank | Reading | Recommendation | Scores | Main pro | Main con | Reviews |
|---|---|---|---|---|---|---|
| 1 | [Large-Scale Data Selection for Instruction Tuning](https://arxiv.org/abs/2503.01807) (Ivison et al., 2025) | Main | 4, 4, 5, 4, 5 | Tests selection methods at realistic scale against random selection | Mostly single runs; tuned on the reported tasks | [reviews](reviews/large-scale-data-selection-for-instruction-tuning.md) |
| 2 | [Reinforcement Learning from Human Feedback: A Statistical Perspective](https://arxiv.org/abs/2604.02507) (Liu, Shi and Sun, 2026) | Main | 5, 6, 3, 4, 5 | Preference data as Bradley-Terry models and optimal design | No new experiments; selection is only part of it | [reviews](reviews/reinforcement-learning-from-human-feedback-a-statistical.md) |
| 3 | [RL for Reasoning with One Training Example](https://arxiv.org/abs/2504.20571) (Wang et al., 2025) | Optional | 3, 5, 3, 4, 5 | Quality against quantity at its extreme, for RL problems | Checkpoint chosen on the test sets; one seed | [reviews](reviews/reinforcement-learning-for-reasoning-in-large-language.md) |
| 4 | [Scalable Influence and Fact Tracing](https://arxiv.org/abs/2410.17413) (Chang et al., 2024) | Optional (attribution) | 5, 4, 4, 5, 3 | Separates "states the fact" from "moves the model" | About pretraining data; criterion resembles the method | [reviews](reviews/scalable-influence-and-fact-tracing-for-large.md) |
| 5 | [Bayesian Influence Functions](https://arxiv.org/abs/2509.26544) (Kreer et al., 2025) | Optional (attribution) | 3, 4, 2, 5, 4 | Influence as a posterior covariance, sampled with SGLD | Scores half as well as EK-FAC in its one language retraining test | [reviews](reviews/bayesian-influence-functions-for-hessian-free-data.md) |
| - | [A Survey on Data Selection for LLM Instruction Tuning](https://arxiv.org/abs/2402.05123) (Zhang et al., 2024) | Reject | 2, 3, 4, 1, 3 | Short map of methods | Reverses the meaning of a key score | [reviews](reviews/a-survey-on-data-selection-for-llm.md) |

**1. Large-Scale Data Selection for Instruction Tuning.** The question is the one the week asks: does careful selection beat a random sample of the same size? Several methods do not beat random selection when the pool is large. That negative result is more secure than the positive claim for the winning method, which was tuned on the same seven benchmarks. Assign sections 1, 3, 4 and 5, with Appendix D and Table 9.

**2. RLHF: A Statistical Perspective.** This fills the preference-pair half of the week, which Ivison et al. leave out. It explains that only reward differences are identified, and treats the choice of pairs as experimental design. The psychometrician gave it 6 and the ecologist 3, because it says more about modelling labels than choosing data. The arXiv record says it was accepted by the Annual Review of Statistics and Its Application. Assign sections 3.2, 4.1, 5.1, 5.2 and 5.4. Ask members to skim Albalak et al. sections 4 and 5 as background.

**3. One Training Example.** The only candidate on choosing RL problems. One example takes a 1.5B model from 36.0 to 73.6 on MATH500, but only 8.6 points of that gain is beyond format correction, and training with 90% wrong labels still gives 67.8. The paper is better read as evidence that RL draws out existing ability. Selection on the test sets keeps it out of a main slot. Assign sections 1 to 3.2.3 and 4, and Appendix B.5.

**4. Scalable Influence and Fact Tracing.** The stronger of the two attribution papers. The passages that most change the model often do not state the fact, and simple text search finds the stated fact better. It would also fit week 5. Assign sections 1, 2, 4.3, 5.1, 6.1 and 7.

**5. Bayesian Influence Functions.** Closest to the group's own methods and open to real improvement, for example in sampler diagnostics. The abstract is stronger than the evidence: in the language retraining test it scores 0.110, against 0.221 for EK-FAC and 0.198 for a simple gradient similarity. Figure 5's caption claims a speed-up of two orders of magnitude, but the plot shows less than 20 times. Assign sections 1, 2, 3.1, 3.2, 4.2 and 6, and Appendix C.3 with Table 5.

**Gap in this week.** No candidate runs an experiment that varies which preference pairs are used. No candidate is a strong main reading on choosing RL problems.

## Week 7. In-context learning

No candidates were reviewed. One change is worth making. Olsson et al. (2022) depends on induction heads, and the week 8 framework paper is where they are explained. Move the "Induction Heads" section of [A Mathematical Framework](https://transformer-circuits.pub/2021/framework/index.html) to week 7 as a short pre-read.

## Week 8. Circuits and superposition

| Rank | Reading | Recommendation | Scores | Main pro | Main con | Reviews |
|---|---|---|---|---|---|---|
| 1 | [Toy Models of Superposition](https://arxiv.org/abs/2209.10652) (Elhage et al., 2022) | Main (existing) | 4, 6, 3, 5, 5 | Known truth, minimal model; motivates SAEs | No real network; shows selected best fits | [reviews](reviews/toy-models-of-superposition.md) |
| 2 | [A Mathematical Framework for Transformer Circuits](https://transformer-circuits.pub/2021/framework/index.html) (Elhage et al., 2021) | Main (existing) | 4, 6, 3, 5, 4 | Supplies the vocabulary of weeks 8 to 10 | One attention-only model; a corrected figure contradicts the text | [reviews](reviews/a-mathematical-framework-for-transformer-circuits.md) |
| 3 | [The Quest for the Right Mediator](https://arxiv.org/abs/2408.01416) (Mueller et al., 2024) | Optional (moved from week 10) | 3, 4, 5, 2, 5 | Separates "information is present" from "information is used" | Few numbers; little on identifiability | [reviews](reviews/the-quest-for-the-right-mediator-surveying.md) |
| 4 | [Mechanistic Interpretability as Statistical Estimation](https://arxiv.org/abs/2510.00845) (Méloux et al., 2025) | Optional (moved from week 10) | 3, 5, 4, 2, 4 | Treats a circuit as an estimate with variance | Mixes variation between inputs with estimation error | [reviews](reviews/mechanistic-interpretability-as-statistical-estimation-a-variance.md) |

**1. Toy Models of Superposition.** Keep. Weeks 9 and 10 depend on it, and it states the identification problem in a form statisticians can argue with. It ends by asking for a statistical test of superposition. Assign pages 1 to 16, 25 to 26, 42 to 43, 45 to 46 and 51 to 52 of the PDF (about 25 pages).

**2. A Mathematical Framework for Transformer Circuits.** Keep, but cut it hard. The two readings together are long. No candidate replaces its definitions of the residual stream and of QK and OV circuits. Members must read the Correction beside the composition diagram, because the main text was not updated. Assign the Summary, Transformer Overview, Zero-Layer, One-Layer up to copying behaviour, Three Kinds of Composition, Term Importance Analysis and the Correction.

**3. The Quest for the Right Mediator.** Moved here because it defines terms and says little about whether features are real. Its account of interventions prepares members for week 10. Equation 1 and Figure 2 define the effect with opposite signs, so warn readers. Assign section 2, Table 2, section 7.1 and Appendix A.

**4. Mechanistic Interpretability as Statistical Estimation.** Moved here because it is about circuits, not features. The framing is right for this group: changing only the method settings can give circuits that share under 10% of their edges with similar error. The analysis is weaker than the framing, and the text and figure captions disagree about which task was used. Assign sections 1, 3.1, 3.2, 5.1 to 5.3, 6.1 and 6.2.

## Week 9. Sparse autoencoders

| Rank | Reading | Recommendation | Scores | Main pro | Main con | Reviews |
|---|---|---|---|---|---|---|
| 1 | [Towards Monosemanticity](https://transformer-circuits.pub/2023/monosemantic-features) (Bricken et al., 2023) | Main | 5, 6, 4, 5, 5 | Defines the topic, with controls and causal checks | Very long; one-layer model; an author rated the features | [reviews](reviews/towards-monosemanticity-decomposing-language-models-with-dictionary.md) |
| 2 | [From Directions to Regions](https://arxiv.org/abs/2602.02464) (Shafran et al., 2026) | Main, read second | 3, 5, 3, 5, 2 | Fits a mixture of factor analysers to activations | A single factor model often does as well, shown only in an appendix | [reviews](reviews/from-directions-to-regions-decomposing-activations-in.md) |
| 3 | [An Intuitive Explanation of Sparse Autoencoders](https://adamkarvonen.github.io/machine_learning/2024/06/11/sae-intuitions.html) (Karvonen, 2024) | Optional, pre-read | 4, 3, 4, 3, 6 | 15 minutes, no background needed | Blog post; small errors; older SAE design | [reviews](reviews/an-intuitive-explanation-of-sparse-autoencoders-for.md) |
| 4 | [Priors in Time](https://arxiv.org/abs/2511.01836) (Lubana et al., 2025) | Optional | 3, 5, 5, 4, 3 | States the prior each SAE type implies | Thin evidence; appendix disagrees with the main text | [reviews](reviews/priors-in-time-missing-inductive-biases-for.md) |
| 5 | [Sparse Autoencoders are Topic Models](https://arxiv.org/abs/2511.16309) (Girrbach and Akata, 2025) | Optional | 3, 5, 4, 5, 3 | Writes the SAE as a hierarchical Bayesian model | Gap in the derivation; nothing on stability | [reviews](reviews/sparse-autoencoders-are-topic-models.md) |
| 6 | [A Survey on Sparse Autoencoders](https://arxiv.org/abs/2503.05613) (Shu et al., 2025) | Optional, reference | 3, 4, 4, 2, 4 | Broad index of variants and metrics | Uncritical; negative evidence is in an appendix | [reviews](reviews/a-survey-on-sparse-autoencoders-interpreting-the.md) |

**1. Towards Monosemanticity.** The clear first choice, and the paper later work argues with. It has a comparison with random transformers and it raises the problems that week 10 takes up. It ran no stability comparison of SAE seeds on one model. Assign the selected sections listed in the review file, because the full page is over 25,000 words.

**2. From Directions to Regions.** This complements the first reading: sparse sums of directions against local low-dimensional regions. The model is one the group already knows. Members can compare it with SAEs as priors and likelihoods. It cannot be read first, and the student reviewer could not follow the evaluation. In Appendix E, one global factor model matches the mixture on the RAVEL tasks. The authors take this to mean that those tasks need only low rank. If week 9 looks too heavy, make this optional and use Karvonen's post as the second reading. Assign sections 1 to 5, Table 2, Appendix A and the factor analysis paragraph of Appendix E.

**3. An Intuitive Explanation of Sparse Autoencoders.** Ask everyone to read this first. It has no evidence, so it is not a main reading. Two warnings: 49,512 should be 49,152, and "superposition" there means what week 8 calls polysemanticity.

**4. Priors in Time.** The most directly Bayesian reading about SAEs. Table 6 lists the prior behind each variant. The argument treats an independent prior as if it ruled out correlated posteriors, which members should challenge. Assign sections 1 to 5 up to equation 4, Table 6 and Figure 7.

**5. Sparse Autoencoders are Topic Models.** A useful derivation to take apart: it needs a parameter to be large and then sets it to 1. It works with document embeddings, not LLM activations. It ranks below Priors in Time because it is further from the week's question. Assign section 3, Table 1, Appendix A and section 6.1.

**6. A Survey on Sparse Autoencoders.** Use it to look things up. It gives two definitions of feature absorption and does not mention instability across seeds. Assign sections 1, 2.1 and 3, then Appendices F and G.

## Week 10. Are the features real?

| Rank | Reading | Recommendation | Scores | Main pro | Main con | Reviews |
|---|---|---|---|---|---|---|
| 1 | [Sparse Autoencoders Trained on the Same Data Learn Different Features](https://arxiv.org/abs/2501.16615) (Paulo and Belrose, 2025) | Main (existing) | 5, 6, 4, 4, 5 | Changes only the seed and measures what survives | Depends on a 0.7 threshold; losses by seed not reported | [reviews](reviews/sparse-autoencoders-trained-on-the-same-data.md) |
| 2 | [Sanity Checks for Sparse Autoencoders](https://arxiv.org/abs/2602.14111) (Korznikov et al., 2026) | Main (new) | 5, 6, 4, 4, 5 | A null model for SAE metrics | "Match" overstates its own tables | [reviews](reviews/sanity-checks-for-sparse-autoencoders-do-saes.md) |
| 3 | [Toward Identifiable Sparse Autoencoders](https://arxiv.org/abs/2605.31245) (Nelson et al., 2026) | Optional (existing main) | 4, 6, 3, 5, 3 | Defines identifiability for SAEs | New components do not help stability on LLM activations | [reviews](reviews/toward-identifiable-sparse-autoencoders.md) |
| 4 | [The Dead Salmons of AI Interpretability](https://arxiv.org/abs/2512.18792) (Méloux et al., 2025) | Optional | 5, 6, 4, 4, 5 | Names the statistical failure modes of the whole field | Position paper; little on SAEs | [reviews](reviews/the-dead-salmons-of-ai-interpretability.md) |
| 5 | [Hypothesis Testing the Circuit Hypothesis in LLMs](https://arxiv.org/abs/2410.13032) (Shi et al., 2024) | Optional | 4, 6, 3, 4, 5 | Turns causal claims into tests | Passing means failing to reject; no power analysis | [reviews](reviews/hypothesis-testing-the-circuit-hypothesis-in-llms.md) |
| 6 | [Are Sparse Autoencoders Useful?](https://arxiv.org/abs/2502.16681) (Kantamneni et al., 2025) | Optional | 5, 4, 5, 3, 5 | Fair baselines over 113 data sets | Tests usefulness, not whether features are real | [reviews](reviews/are-sparse-autoencoders-useful-a-case-study.md) |

**1. Sparse Autoencoders Trained on the Same Data Learn Different Features.** Keep as a main reading. It is seven pages with one question, and it maps onto factor indeterminacy and multi-start checks. Only about 30% of features are shared across seeds in the large Llama SAE. Overlap is still rising with training, so undertraining is a live explanation. The labels in the Figure 1 legend look swapped. Assign all of it, with Figure A1.

**2. Sanity Checks for Sparse Autoencoders.** This should replace Nelson et al. as the second main reading. Paulo and Belrose ask whether features replicate. This paper asks whether the usual metrics could tell real features from random ones. It needs less mathematics, it works on LLM activations and it includes a causal metric. Its claims can be checked against its own Table 3, where trained SAEs score higher than the fully frozen decoder control on all four BatchTopK metrics. Assign sections 1 to 6, Appendix D and Table 3.

**3. Toward Identifiable Sparse Autoencoders.** It asks the right question and is honest about an error in its own proof. It moves to optional on three grounds. On Pythia, code overlap is 0.526 for its iSAE and 0.375 for its iSAE-ME, against 0.631 for the earlier AbsTopK model. The theorem needs restricted isometry, which most members will not know. The error condition in the theorem is not checked on real data. Ask everyone to read Definition 3.1 and section 5 even if the paper is optional. Use arXiv v2, which corrects Theorem 3.6. If the group wants theory more than a null-model exercise, keeping it as a main reading is defensible.

**4. The Dead Salmons of AI Interpretability.** The first alternate for a main slot, and a good closing essay. It ranks below Nelson et al. because it says little about SAEs, which are the topic here. Figure 4A marks the layer 12 result "ns" although the pretrained model sits above every plotted random run. The stars are not defined. Appendix B works as a short exercise. Assign sections 1, 3, 4, 5 and 7.2, and Appendices A and B.

**5. Hypothesis Testing the Circuit Hypothesis.** The main source on causal evidence among the optional readings, and clear for newcomers. The Table 1 caption and the appendix disagree about what a tick means, so warn readers. It is about circuits, which keeps it below the SAE papers. Assign sections 1 to 5 and Appendix E.

**6. Are Sparse Autoencoders Useful?** The easiest paper of the week, with a strong lesson on baselines: SAE probes appear to win on 19.6% of data sets until a fair baseline cuts that to 8.7%. The paper says those figures come from 60 data sets, but Table 9 lists 46. It ranks last because prediction is a side question for this week. Assign sections 1, 2, 3 and 5.

## Rejected

- **[A Survey on Data Selection for LLM Instruction Tuning](https://arxiv.org/abs/2402.05123)** (Zhang et al.). Its statement about IFD, a widely used difficulty score, contradicts the formula it gives. Newcomers would not spot this. It points to the wrong tables, and it says its tables "prove" a benefit when random selection scores 5.84 against 5.89 to 5.91 for some methods. It has nothing on preference pairs or RL problems. Albalak et al. sections 4 and 5 do the same job better.

## Unread

None. All 28 candidates have a review file that records a full reading.

## Prerequisite gaps

These are concepts that the recommended readings use and that weeks 1 to 4 do not introduce, going by the reading lists for those weeks. A one-page glossary per week would cover most of them.

**Week 5**
- Perplexity used as a score for a document.
- Quality classifiers, and their scores as density ratios.
- Hashing and near-duplicate detection (MinHash).
- What Common Crawl, C4 and the Pile are.
- What common benchmarks measure, and their chance levels.
- Finetuning on a benchmark as a way to evaluate a pretrained model.
- Group DRO and bandits, for the section on mixing only.

**Week 6**
- Embeddings made by pooling hidden states.
- Instruction-following difficulty (IFD) and perplexity as selection scores.
- LoRA. It is no longer a reading in the revised plan, but Ivison et al. use it.
- Gradient-based influence, needed for one method in Ivison et al. and for both attribution papers.
- Bradley-Terry models, Fisher information and D-optimal design. Many members will know these.
- Evaluation by an LLM judge.
- For the optional RL paper: GRPO details, sampling temperature and pass@k.

**Week 7**
- Induction heads. They are explained in a week 8 reading, which is one week too late.

**Week 8**
- Kronecker products and the eigenvalues of non-symmetric matrices.
- Ablation as an experiment on a network.
- Sparse coding, compressed sensing and overcomplete bases, at the level of one paragraph.

**Week 9**
- The SAE objective, dictionary size and L0. The Karvonen pre-read covers these.
- Steering a model by changing its activations.
- Localisation benchmarks (RAVEL, MCQA), for the second main reading.
- Automated interpretability scoring.

**Week 10**
- The TopK, BatchTopK and JumpReLU variants. The week 9 main readings do not explain them, so add a short note.
- Linear probes.
- Activation patching and interchange interventions.
- Feature splitting and absorption.
- For the optional Nelson et al. paper: restricted isometry, mutual coherence and orthogonal matching pursuit.
