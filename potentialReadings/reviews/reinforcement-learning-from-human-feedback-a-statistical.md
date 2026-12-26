# Reinforcement Learning from Human Feedback: A Statistical Perspective
- Authors: Pangpang Liu (Yale Biostatistics), Chengchun Shi (LSE Statistics), Will Wei Sun (Purdue)
- Year: 2026 (version read: arXiv v2, 25 November 2026)
- Venue: arXiv preprint; no journal is named in the version read
- Link: https://arxiv.org/abs/2604.02507
- Week 6, proposed role: optional

## Reading record
- Status: read in full.
- Source: arXiv PDF, 37 pages, converted with pdftotext. Table 1 came out scrambled in the text, so I checked it on the page image.
- Read: sections 1 to 8 (pages 1 to 26), all of them.
- Appendices: there are none in this version.
- Not read: the reference list (pages 27 to 37) and the companion GitHub demo. Figure 1 (the pipeline) was read through its caption only.

## Reading notes
- **1 Introduction (p. 2-3).** Pairwise preferences are presented as the common structure behind reward modeling, policy optimization and model evaluation.
- **2.1 Transformer (p. 3-4).** A reward head is a linear map on the transformer's features: r(x,y) = η'φ(x,y). Feature dimensions run from 768 (GPT-2 small) to 12,288 (GPT-3 175B) (Table 1).
- **2.3 Reinforcement Learning (p. 5).** Gives a dictionary for statisticians: prompt = covariate, completion = structured outcome, preference label = comparison, reward = latent score, policy optimization = regularized risk maximization.
- **3.2 Reward Learning (p. 7-9).** Bradley-Terry-Luce model: P(y_w beats y_l) = σ(r_w - r_l). With a linear reward this is logistic regression on feature differences. Only reward differences are identified.
- **3.3 PPO (p. 9-10).** Maximize expected reward minus τ times KL divergence from a reference policy (Equation 2). PPO itself is described in words.
- **4.1 DPO (p. 11-12).** The KL-regularized optimum is π* ∝ π_ref exp(r/τ). Substituting this into the Bradley-Terry model makes the normalizer cancel, so DPO is maximum likelihood for a Bradley-Terry model whose latent score is a log ratio of policies (Equation 3).
- **4.2 Generalized methods (p. 12-13).** A general transformation Ψ covers PPO and DPO as special cases. DRPO is doubly robust.
- **5.1 Heterogeneous Feedback (p. 14-15).** Annotator reliability β; versions that vary by context or covariates; low-rank personal models. Asks which estimand is wanted: average, subgroup or personal utility.
- **5.2 Active Learning (p. 15-17).** Fisher information of a comparison is σ(1-σ)ΔφΔφ'. D-optimal choice of prompts, response pairs and annotators.
- **5.3 Uncertainty (p. 17-19).** Asymptotic normality for fixed items. Says valid inference under adaptive collection and generated responses is "largely open".
- **5.4 Reward Hacking (p. 19-20).** Error in the estimated reward is amplified, since the policy seeks out regions where the error is large and positive. Fixes: ensembles, or subtracting λ times an uncertainty score.
- **6 Extensions (p. 21-23).** AI feedback, best-of-N sampling, verifiable rewards. With verifiable rewards the problem changes from noisy labels to rare rewards.
- **7 Data and evaluation (p. 23-25).** PRISM: 1,500 participants, 75 countries, 21 models, with user characteristics. Arena leaderboards use the same comparison model.
- **8 Open problems (p. 25-26).** Privacy, fairness, safety guarantees, auditing.
- **Overall.** No experiment, no fitted example and almost no empirical numbers.

## Reviews
These five reviews are simulated. No real person wrote them.

### Reviewer 1: Biostatistician
**Summary.** A short, clear tutorial written for people like us. It states problems well and shows almost no evidence.

**Strengths**
- Section 5.1 asks for the estimand first: average, subgroup, personal or robust aggregate utility. That is the right order.
- Section 5.4 explains reward hacking as optimizing a noisy surrogate endpoint. We have a long history with exactly that failure.

**Weaknesses**
- Claims such as "RLAIF can match RLHF on tasks such as summarization" carry no effect sizes or uncertainty.
- PRISM is called a running example, but it is one row (Table 2). Nothing is ever fitted.

**Questions for the authors.** What is the between-annotator variance in PRISM, relative to the variance of the reward?

**What I gained.** I can restate week 3 as a surrogate-outcome problem.

**What I still did not understand.** How large reward hacking is in practice.

**Scores.** Quality 3, Clarity 4, Significance 3, Value to this group 4, Overall 5, Confidence 4.

### Reviewer 2: Psychometrician
**Summary.** Paired-comparison scaling, applied to language model output. I recognise every model, and the hard measurement questions are named but not answered.

**Strengths**
- Identification is explicit: "only reward differences are statistically identifiable" (p. 8).
- The reliability parameter β is a discrimination parameter, and the survey follows its extension to contexts and covariates.
- It connects the same model to arena leaderboards (7.3).

**Weaknesses**
- With β in the model the scale of r and β trade off. The text sets no scale constraint.
- The Bradley-Terry assumption of one scalar utility is called "restrictive", but no test of fit is described: no check of transitivity, no dimension test.
- Agreement between annotators is never quantified.

**Questions for the authors.** Has anyone tested unidimensionality on PRISM or hh-rlhf?

**What I gained.** A direct route for my field into this one.

**What I still did not understand.** Whether the constant that cancels in DPO, which depends on the prompt, has any meaning.

**Scores.** Quality 3, Clarity 4, Significance 4, Value to this group 4, Overall 6, Confidence 5.

### Reviewer 3: Ecologist
**Summary.** Good on models for labels, weak on where the labels come from. As a reading on data selection it mostly misses the topic.

**Strengths**
- Section 5.4 describes distribution shift clearly: the reward is learned under P0 and used under Pπ.
- Section 7.1 presents PRISM as a dataset where variation between people is the signal.

**Weaknesses**
- Week 6 asks which examples to train on, and quality against quantity. Only section 5.2 touches this. Instruction data gets one paragraph (p. 6). Choice of RL problems gets nothing.
- Who the annotators are, how they are recruited and paid, and what is left out: not discussed, beyond "expertise, attention, values, and consistency".

**Questions for the authors.** How would you reweight preference data to a target population?

**What I gained.** The idea that optimization actively seeks out the unsampled region.

**What I still did not understand.** How filtering of preference pairs is done in practice.

**Scores.** Quality 3, Clarity 3, Significance 3, Value to this group 2, Overall 3, Confidence 3.

### Reviewer 4: Computational Bayesian
**Summary.** The DPO derivation alone justifies assigning part of this. The rest is a guided bibliography.

**Strengths**
- Section 4.1 takes one page to go from the KL-regularized objective to a tilted reference distribution to a likelihood. That tilted form is a posterior with exp(r/τ) as the likelihood term.
- Section 5.2 gives the Fisher information of one comparison in closed form, so D-optimal selection is concrete.

**Weaknesses**
- It is almost entirely frequentist. Posterior variance appears once, as an acquisition score. Hierarchical models get one phrase.
- PPO and GRPO are described without their objective functions.
- For DPO the gap between the ideal π* and a neural network trained on Equation 3 is left to citations.

**Questions for the authors.** Why not a Laplace or ensemble posterior on η, given that the model is logistic regression?

**What I gained.** A clean statement that alignment is exponential tilting.

**What I still did not understand.** What statistical guarantees survive when φ is trained too.

**Scores.** Quality 3, Clarity 4, Significance 3, Value to this group 3, Overall 4, Confidence 4.

### Reviewer 5: First-year PhD student
**Summary.** The easiest technical paper in this set for me. It is what I wanted to have in week 3.

**Strengths**
- The translation paragraph on page 5 (prompt = covariate, and so on).
- Logistic regression on feature differences: I could code that.
- 26 pages, wide spacing, no appendix.

**Weaknesses**
- Lost at: "clipped importance ratios" and "value function used to reduce variance" (p. 10), "doubly robust" and "second-order product of estimation errors" (p. 13), "D-optimality" (p. 16).
- Several passages are lists of 2025 and 2026 papers with one clause each.

**Questions for the authors.** Could the PRISM row be carried through to an actual reward difference?

**What I gained.** What DPO does, and why there is no separate reward model.

**What I still did not understand.** How PPO updates the model.

**Scores.** Quality 3, Clarity 4, Significance 3, Value to this group 4, Overall 5, Confidence 3.

## Synthesis
**Pros.** Written by statisticians for statisticians. Short. Correct and clear link between preference data, Bradley-Terry models and DPO. Good list of open statistical problems. Current to 2026.

**Cons.** No empirical content. Little on the selection question of week 6, apart from active learning. Heavy citation lists. Hardly any Bayesian treatment. Overlaps with week 3.

**Where the reviewers disagree.** The psychometrician sees a perfect entry point. The ecologist says it is in the wrong week, since it models labels and does not discuss which data to choose. The computational Bayesian would assign only the DPO and design sections.

**Prerequisites not covered in weeks 1 to 4.** Bradley-Terry models and Fisher information (most members know these). PPO is assumed from Ouyang et al. in week 3.

**Sections to assign.** Sections 2.3, 3.2, 4.1, 5.1, 5.2 and 5.4 (about 13 pages). It could also serve as optional reading in week 3, with only 5.1 and 5.2 used in week 6.

**Open problem.** Valid uncertainty for a reward model when comparisons are chosen adaptively and the policy then moves away from the data.

**Discussion question.** Whose preferences should the reward represent: an average person, a subgroup, or each user? What data would each choice need?
