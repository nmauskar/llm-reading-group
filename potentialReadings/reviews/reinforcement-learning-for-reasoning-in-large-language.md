# Reinforcement Learning for Reasoning in Large Language Models with One Training Example

Yiping Wang, Qing Yang, Zhiyuan Zeng, Liliang Ren, Liyuan Liu, and others (last author Yelong Shen; University of Washington, Microsoft and others). arXiv v3, October 2025; NeurIPS 2025 according to the PDF footer. https://arxiv.org/abs/2504.20571. Week 6. Proposed role: optional.

## Reading record

- Source: arXiv PDF v3, 37 pages, text extracted with pdftotext -layout.
- Read: all main text (pp. 1-10) and appendices A-E (pp. 17-37), including the listed example problems.
- Not read: reference list; the axis-label fragments of Figures 7-11 (pp. 23-24), which are test curves whose labels extracted as noise.
- Figures were read through captions and the surrounding text only. I did not view them as images. All numbers below come from tables or text.

## Reading notes

- **Introduction (pp. 1-3).** RLVR is reinforcement learning with a verifiable reward: 1 if the final answer matches, 0 otherwise. Training Qwen2.5-Math-1.5B on one maths problem moves MATH500 accuracy from 36.0% to 73.6%, the same as training on 1,209 problems that include it. The abstract states that only 8.6 points of that are "beyond format correction".
- **Preliminaries (Section 2, pp. 3-4).** Loss = policy gradient (GRPO) + KL to a reference model + entropy bonus. Examples are ranked by the variance of their training accuracy over epochs, after first training on the full set (Eq. 1-2). The authors stress that this criterion is "not necessarily optimal".
- **Setup (Section 3.1, p. 4).** The single example is copied 128 times to fill a batch, with 8 responses per copy, so 1,024 samples per step. AIME sets have 30 questions and AMC has 40; these are repeated 8 times.
- **Dissecting the example (Section 3.2.1, p. 5; Table 2).** Problem pi_1 is a wind-pressure word problem. The base model already gives 12.7 or 12.70 in 57.8% of samples. The training label, 12.8, is slightly wrong (footnote 4).
- **Post-saturation generalisation (Section 3.2.2, p. 5).** Training accuracy saturates before step 100, yet average test accuracy rises 3.4 points from step 100 to 1540 for pi_1. Late in training the response to the training problem becomes multilingual gibberish while test responses stay readable (Figure 3).
- **Many examples work (Section 3.2.3; Table 3, p. 7).** MATH500 for single examples ranges from 45.0% (pi_1208, too hard) to 74.4% (pi_13). The format-reward baseline gets 65.6%. Problem category does not predict which category improves.
- **Other models (Section 3.3; Table 4, p. 8).** On Qwen2.5-Math-7B one example averages 40.2, the full set 42.8 and 16 random examples 40.2. Gains on Llama-3.2-3B are small (17.5 to 19.0).
- **Ablation (Section 4.1; Table 5, p. 9).** Policy gradient alone gives 71.8% on MATH500; adding the entropy term to the full loss gives 74.8%.
- **Entropy only and wrong labels (Section 4.2, p. 10).** Entropy loss alone, with no reward, reaches 63.4%. A wrong but guessable label ("4") gives 57.0%, worse than an unguessable one (64.4%).
- **Evaluation (Appendix B.5, p. 20).** "By default, we report the performance of the checkpoint that obtains the best average performance on 6 benchmarks." Checkpoints are saved every 20 steps for up to 2,000 steps. Evaluation seed is 0.
- **Format correction (Appendix C.2.3, pp. 27-31).** The base model often repeats itself at the end of a response (about 40% of the time on MATH500). Using pi_1 as an in-context example, with no training, gives 59.0% (1.5B) and 75.4% (7B) on MATH500, against 72.8% and 79.2% for training (Table 16).
- **Label noise (Appendix C.2.4; Table 17, p. 31).** With 90% random wrong labels, full-set training still reaches 67.8% on MATH500.
- **Limitations and mechanism (Appendix D, pp. 32-34).** One-example training does not save compute. The authors read the results as evidence that ability is already in the base model, since one example adds "almost no additional knowledge". They offer implicit regularisation as a hypothesis, untested.

## Reviews

These reviews are simulated. No real statistician wrote them.

### Reviewer 1: Biostatistician

**Summary.** A striking result with a serious reporting flaw. The checkpoint is chosen on the same test sets that are then reported.

**Strengths**
- There is an active control. The format-reward arm (65.0%, Table 8) shows that most of the 37-point gain is not about reasoning, and the abstract says so.
- The ablation (Table 5) removes components one at a time and includes wrong-label controls.

**Weaknesses**
- Best-of-many selection on the test set: up to 100 checkpoints per run, maximum reported (Appendix B.5). Every arm is biased upward, and the bias is larger for unstable arms. Table 9 goes further and picks a separate best step for each benchmark.
- One training run per arm as far as I can tell, one evaluation seed, no intervals. The claim that two examples "slightly exceed" the full set rests on 36.6 versus 35.9.
- AIME has 30 questions. Repeating them 8 times reduces sampling noise from the model, not from the questions.

**Questions for the authors.** What are the results at a fixed final step, or at a step chosen on held-out problems?

**What I gained.** A sharp lesson: a "training effect" can be mostly the model learning to end its answer properly.

**What I still did not understand.** How much the 8.6-point non-format gain varies across runs.

**Scores.** Quality 2, Clarity 3, Significance 3, Value to this group 3, Overall 3, Confidence 4.

### Reviewer 2: Psychometrician

**Summary.** Is this a gain in maths ability, or in test-taking behaviour? The paper takes the question seriously, which I did not expect.

**Strengths**
- Appendix C.2.3 separates format from ability in three ways: format-only reward, tracking the answer-box ratio, and a second model as judge (Table 15).
- The in-context comparison (Table 16) is telling. Showing the 7B model one worked example gets 75.4%, close to 79.2% from training. That fits elicitation, not learning.

**Weaknesses**
- "Reasoning capability" is never defined. It is equated with benchmark accuracy.
- "Self-reflection" is counted from three words: "rethink", "recheck", "recalculate" (p. 7). This is a poor indicator with no validity check.
- The "non-format gain" assumes that format and reasoning effects add. The format arm could itself improve or harm reasoning.

**Questions for the authors.** Do the same test items flip from wrong to right under pi_1 training and under in-context pi_1?

**What I gained.** A case study in construct validity that I would teach.

**What I still did not understand.** Whether any of these benchmarks measures one dimension.

**Scores.** Quality 3, Clarity 3, Significance 4, Value to this group 4, Overall 5, Confidence 4.

### Reviewer 3: Ecologist

**Summary.** The result is local to one model family, and the paper's own tables show it. I would not generalise from it to data needs in post-training.

**Strengths**
- It reports the weaker cases: Llama-3.2-3B gains 1.5 points on average, DeepSeek-R1-Distill 1.4 (Table 4), Qwen2.5-1.5B lags the full set by 7 points (Table 10).
- Limitations name the domain: maths only, small models only (p. 32).

**Weaknesses**
- The dramatic numbers come from Qwen2.5-Math models, which were pretrained on maths and have a known template quirk. The base accuracy of 36% is partly an artefact of that.
- The choice of pi_1 needed 500 steps of training on all 1,209 examples (p. 4). "One example" leaves out the cost of finding it.
- Whether test problems or near copies were in the base model's pretraining data is not discussed.

**Questions for the authors.** What is the distribution of gains over a random sample of single examples?

**What I gained.** A reason to be careful with any claim about "how much data is needed".

**What I still did not understand.** What would happen outside mathematics.

**Scores.** Quality 2, Clarity 3, Significance 2, Value to this group 3, Overall 3, Confidence 3.

### Reviewer 4: Computational Bayesian

**Summary.** Training on one input 1,024 samples at a time is still a lot of signal, because the randomness is in the model's own outputs. That view helped me understand reinforcement learning better than week 3 did.

**Strengths**
- Appendix B.1 writes out the full loss: clipped ratios, KL approximation, normalised advantage, entropy.
- Appendix D.3 answers my first objection. At 100% training accuracy the advantage is zero, but entropy keeps producing occasional errors, so gradients persist (Figure 16).
- Code, models and data are linked in the abstract.

**Weaknesses**
- The variance score has the look of a principled criterion, but low-variance examples such as pi_1209 do nearly as well (72.2% against 74.0%, Table 3). It is not shown to be better than random on the 1.5B model.
- "Implicit regularisation" (p. 34) is a label, not a mechanism. No experiment tests it.
- Table 5, row 7 (no weight decay or KL) scores 75.6, above the full loss at 74.8. Differences this small are being interpreted elsewhere.

**Questions for the authors.** Does the policy move towards a tempered version of the base model? A comparison with sampling at lower temperature would tell us.

**What I gained.** The data in RL are prompts and rewards; the sampled text comes from the model.

**What I still did not understand.** Why the training response turns into gibberish without harming test responses.

**Scores.** Quality 3, Clarity 3, Significance 3, Value to this group 3, Overall 4, Confidence 4.

### Reviewer 5: First-year PhD student

**Summary.** The most surprising paper in the set, and the main text is easy after week 3. It made me question what I thought I learned from the DeepSeek-R1 paper.

**Strengths**
- The research question is one sentence (p. 2), and Figure 1 is meant to answer it at a glance.
- Table 2 shows the actual training example. I could solve it myself and see that the label is slightly off.
- Figure 3 shows model outputs at several training steps.

**Weaknesses**
- GRPO is explained in words in Section 2, but "group-normalized advantage" only made sense after I read Eq. 6 in the appendix.
- "Rollout", "temperature", "pass@8" and "avg@8" are used without definitions.
- "Grokking" (p. 9) and "Double Descent" (p. 34) are comparisons to things I have not read.
- Table 3 has 17 rows and 11 columns. I needed help to see which rows matter.

**Questions for the authors.** If one example is enough, why do labs collect thousands?

**What I gained.** The idea that post-training can bring out ability that pretraining already put there.

**What I still did not understand.** What "format correction" fixes, until I reached page 30.

**Scores.** Quality 3, Clarity 4, Significance 4, Value to this group 4, Overall 5, Confidence 3.

## Synthesis

**Pros**
- It puts the quality-versus-quantity question in its most extreme form.
- Honest controls for format, wrong labels and in-context use of the same example.
- It follows directly from week 3 and links to week 7 (in-context learning).

**Cons**
- Test-set checkpoint selection, no replicate runs and no uncertainty.
- The largest effects are specific to one model family with a known formatting problem.
- It is a paper about RL behaviour more than about how to select data. The selection rule is an aside.

**Where the reviewers disagree.** Reviewers 2 and 5 (5) value the contrast between elicitation and learning. Reviewers 1 and 3 (3) distrust the reported numbers and the scope. Reviewer 4 (4) likes the loss derivation but not the explanation offered.

**Prerequisites not covered in weeks 1-4.** GRPO in some detail (partly in week 3); sampling temperature; pass@k; what a benchmark with 30 items can resolve.

**Exact sections to assign.** Sections 1-3.2.3 (pp. 1-7), Section 4 (pp. 9-10), Appendix B.5 on checkpoint choice (p. 20), Appendix C.2.3 (pp. 27-31). Skip Appendix E.

**Open problem.** When reinforcement learning improves scores, how can we separate new ability from ability the base model already had?

**Discussion question.** Showing the 7B model one example in its prompt gives 75.4% on MATH500, and training on it gives 79.2%. What experiment would tell you whether the data taught the model anything?
