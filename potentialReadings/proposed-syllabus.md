# Proposed syllabus

**Goal.** Understand what LLMs are and how they are trained, then look closely at two open problems: what a model has learned (interpretability), and which data it should learn from (data selection).

**Audience.** Applied Bayesian statisticians who have trained a neural network but never worked with an LLM. Reading only.

`index.html` now follows this syllabus. The evidence behind each choice is in [candidates.md](candidates.md) and the [reviews](reviews/). The reviews are simulated by a model, so treat them as reading notes, not as independent opinions. The readings for weeks 1 to 4 and week 7 come from the current page and were not reviewed.

| Week | Topic | Main readings | Change from the original page |
|---|---|---|---|
| 1 | Transformer architecture | Turner; Ferrando et al. | None |
| 2 | Pretraining | Brown et al.; Baptista, Stuart and Tran | None |
| 3 | Post-training | Ouyang et al.; DeepSeek-AI | None |
| 4 | Scaling laws | Hoffmann et al.; Besiroglu et al. | None |
| 5 | Pretraining data selection | Albalak et al.; Longpre et al. | **New** |
| 6 | Post-training data selection | Ivison et al.; Liu, Shi and Sun | **New** |
| 7 | In-context learning | Xie et al.; Olsson et al. | Was week 6 |
| 8 | Circuits and superposition | Elhage et al. (2021 and 2022) | Was week 9, with tighter sections |
| 9 | Sparse autoencoders | Karvonen; Bricken et al. | **New** |
| 10 | Are the features real? | Paulo and Belrose; Korznikov et al. | Korznikov et al. replaces Nelson et al. |

Removed from the main schedule: the logit matrix, low-rank adaptation, and measuring capabilities.

## Week 5. Pretraining data selection

**Main reading**
1. [A Survey on Data Selection for Language Models](https://arxiv.org/abs/2402.16827), Albalak et al., 2024. Sections 2.1-2.3, 3.2-3.5, 3.8, 3.9.1 and 10.3 (about 20 pages). Covers filtering, deduplication and mixing in one framework. It gives no effect sizes and stops in mid-2024.
2. [A Pretrainer's Guide to Training Data](https://arxiv.org/abs/2305.13169), Longpre et al., 2023. Sections 1, 2.2, 3, 5, 6 and 8, with Tables 14 and 15. Trains 28 models on deliberately varied data. There is one run per condition.

**Optional reading**
- [Removing Noise, not Finding Gold](https://arxiv.org/abs/2510.00866), Nait Saada et al., 2025. Quality filtering as a density ratio. The first alternate for a main slot.
- [DataDecide](https://arxiv.org/abs/2504.11393), Magnusson et al., 2025. Can small experiments predict the best data for a large model? Follows on from week 4.
- [Improving Pretraining Data Using Perplexity Correlations](https://arxiv.org/abs/2409.05816), Thrush et al., 2024. Data selection as an estimation problem, with a preregistered test. Technical.

**Discuss.** The same unfiltered baseline scores differently in Tables 14 and 15 of Longpre et al. Which of their findings would you still report?

**Open problem.** Can a dataset be scored without training a model on it?

**Explain first.** Perplexity as a document score; quality classifiers; near-duplicate detection; what Common Crawl, C4 and the Pile are.

## Week 6. Post-training data selection

**Main reading**
1. [Large-Scale Data Selection for Instruction Tuning](https://arxiv.org/abs/2503.01807), Ivison et al., 2025. Sections 1, 3, 4 and 5, with Appendix D and Table 9. Tests whether selection methods beat a random sample of the same size. Several do not.
2. [Reinforcement Learning from Human Feedback: A Statistical Perspective](https://arxiv.org/abs/2604.02507), Liu, Shi and Sun, 2026. Sections 3.2, 4.1, 5.1, 5.2 and 5.4. Preference data as Bradley-Terry models, and the choice of pairs as experimental design. It has no new experiments.

Background: Albalak et al., sections 4 and 5 (5 pages).

**Optional reading**
- [Reinforcement Learning for Reasoning with One Training Example](https://arxiv.org/abs/2504.20571), Wang et al., 2025. Quality against quantity at its extreme.
- [Scalable Influence and Fact Tracing](https://arxiv.org/abs/2410.17413), Chang et al., 2024. Attribution: the passages that most change a model are often not the ones that state the fact.
- [Bayesian Influence Functions](https://arxiv.org/abs/2509.26544), Kreer et al., 2025. Attribution as a posterior covariance. The method is close to home, but the language evidence is weak.

**Discuss.** The winning method in Ivison et al. is chosen and tested on the same seven benchmarks, mostly with one run each. What is the smallest extra experiment that would convince you it beats random selection?

**Open problem.** How do you select training data when you cannot describe the target task in advance?

**Explain first.** LoRA; embeddings from pooled hidden states; gradient-based influence; evaluation by an LLM judge.

## Week 7. In-context learning

Main readings as on the current page. Add the "Induction Heads" section of [A Mathematical Framework for Transformer Circuits](https://transformer-circuits.pub/2021/framework/index.html) as a short pre-read, because Olsson et al. depend on it.

## Week 8. Circuits and superposition

**Main reading**
1. [A Mathematical Framework for Transformer Circuits](https://transformer-circuits.pub/2021/framework/index.html), Elhage et al., 2021. Summary; Transformer Overview; Zero-Layer; One-Layer up to copying behaviour; Three Kinds of Composition; Term Importance Analysis; and the Correction, read beside the composition diagram.
2. [Toy Models of Superposition](https://arxiv.org/abs/2209.10652), Elhage et al., 2022. PDF pages 1-16, 25-26, 42-43, 45-46 and 51-52.

**Optional reading**
- [The Quest for the Right Mediator](https://arxiv.org/abs/2408.01416), Mueller et al., 2024. Interventions on a model as causal mediation analysis.
- [Hypothesis Testing the Circuit Hypothesis in LLMs](https://arxiv.org/abs/2410.13032), Shi et al., 2024. Turns claims about circuits into statistical tests.
- [Tracing the thoughts of a large language model](https://www.anthropic.com/research/tracing-thoughts-language-model), Anthropic, 2025. From the original page; not reviewed.
- [A Primer on the Inner Workings of Transformer-based Language Models](https://arxiv.org/abs/2405.00208), Ferrando et al., 2024. Sections 3 to 5. From the original page; not reviewed.

**Discuss.** In the toy model, the weights W and a rotated version OW behave identically. What extra assumption makes a feature direction identifiable, and is it about the network, the data or the analyst?

**Open problem.** Is there a statistical test for superposition when the true features are unknown?

**Explain first.** Ablation; Kronecker products; sparse coding, in one paragraph.

## Week 9. Sparse autoencoders

**Main reading**
1. [An Intuitive Explanation of Sparse Autoencoders for LLM Interpretability](https://adamkarvonen.github.io/machine_learning/2024/06/11/sae-intuitions.html), Karvonen, 2024. All of it (about 2,800 words). Two warnings: 49,512 should be 49,152, and "superposition" here means what week 8 calls polysemanticity.
2. [Towards Monosemanticity](https://transformer-circuits.pub/2023/monosemantic-features), Bricken et al., 2023. The full page is over 25,000 words, so assign only: Summary; Features as a Decomposition; What makes a good decomposition?; Using Sparse Autoencoders; Setup; Arabic Script Feature; Global Analysis; the first part of Feature Splitting; the first subsection of Universality; Discussion; and "Randomized Transformer" in the appendix.

**Optional reading**
- [From Directions to Regions](https://arxiv.org/abs/2602.02464), Shafran et al., 2026. Fits a mixture of factor analysers to LLM activations.
- [Priors in Time](https://arxiv.org/abs/2511.01836), Lubana et al., 2025. The prior that each type of autoencoder implies.
- [Sparse Autoencoders are Topic Models](https://arxiv.org/abs/2511.16309), Girrbach and Akata, 2025. Writes the autoencoder as a hierarchical Bayesian model, using document embeddings.
- [Mapping the Mind of a Large Language Model](https://www.anthropic.com/research/mapping-mind-language-model), Anthropic, 2024. From the original page; not reviewed.
- [Constructing Interpretable Features from Compositional Neuron Groups](https://arxiv.org/abs/2506.10920), Shafran et al., 2025. From the original page; not reviewed.

**Discuss.** Write the autoencoder's loss as a negative log posterior. What are the likelihood and the prior, and what does the encoder correspond to?

**Open problem.** Does a learned feature belong to the model, the data or the autoencoder?

**Explain first.** Steering; automated interpretability scoring.

## Week 10. Are the features real?

**Main reading**
1. [Sparse Autoencoders Trained on the Same Data Learn Different Features](https://arxiv.org/abs/2501.16615), Paulo and Belrose, 2025. All of it (7 pages), with Figure A1. Do features replicate across random seeds?
2. [Sanity Checks for Sparse Autoencoders](https://arxiv.org/abs/2602.14111), Korznikov et al., 2026. Sections 1-6, with Appendix D and Table 3. Can the usual metrics tell trained features from partly random ones?

**Optional reading**
- [Toward Identifiable Sparse Autoencoders](https://arxiv.org/abs/2605.31245), Nelson et al., 2026. Use arXiv v2. Definition 3.1 and section 5 are worth everyone's time.
- [Are Sparse Autoencoders Useful?](https://arxiv.org/abs/2502.16681), Kantamneni et al., 2025. Compares autoencoder probes with simple baselines.
- [The Dead Salmons of AI Interpretability](https://arxiv.org/abs/2512.18792), Méloux et al., 2025. A position paper on statistical failures across the field. A good closing essay.
- [Quantifying Feature Space Universality Across Large Language Models via Sparse Autoencoders](https://arxiv.org/abs/2410.06981), Lan et al., 2024. From the original page; not reviewed.

**Discuss.** Using only Table 3 of Korznikov et al., rewrite the abstract's claim that the baselines "match" trained autoencoders. Which control is the right null, and why?

**Open problem.** Which evaluation would a trained autoencoder pass and a random one clearly fail, on real activations?

**Explain first.** TopK, BatchTopK and JumpReLU autoencoders; linear probes; causal editing.

## Decisions made

1. **Week 9.** *From Directions to Regions* is optional. The verifier preferred it as a main reading, with Karvonen as a pre-read. Bricken et al. is already long, and the simulated student could not follow the evaluation. Karvonen's post explains the method but offers little evidence.
2. **Week 10.** Nelson et al. is optional. Korznikov et al. needs less mathematics and works as a null-model exercise.

Still worth a second look: in week 6, Liu, Shi and Sun say more about modelling preferences than about choosing data. No paper in the search experimentally varied which preference pairs are used.

## Known gaps

- Deduplication (week 5) is covered only by the survey.
- There is no strong main reading on choosing reinforcement learning problems (week 6).
- LibKey resolved 5 of the 28 reviewed readings and showed no alerts for them. Retraction status is unchecked for the other 23. They all exist at the links given, and the arXiv records show no withdrawal notices.
