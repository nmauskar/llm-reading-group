# A Pretrainer's Guide to Training Data: Measuring the Effects of Data Age, Domain Coverage, Quality, & Toxicity

Shayne Longpre, Gregory Yauney, Emily Reif, Katherine Lee, Adam Roberts, Barret Zoph, Denny Zhou, Jason Wei, Kevin Robinson, David Mimno, Daphne Ippolito. arXiv 2023 (v2, 13 Nov 2023); NAACL 2024 according to the task list (the PDF I read does not state a venue). https://arxiv.org/abs/2305.13169
Week 5. Proposed role: optional.

## Reading record

- Source: arXiv PDF v2 (41 pages), converted with pdftotext. I checked Tables 14-15 against page images because the converted columns were misaligned.
- Main text: read in full, sections 1 to 10 (pp. 1-19).
- Appendices: all read (A to E, pp. 28-41). I read the raw score tables 10-13 for pattern only and did not recompute the temporal degradation numbers.
- Not read: references. I checked Table 2 and Figure 4 against the page image; the other figures I read through their extracted values and captions.

## Reading notes

- **Section 1 (p. 3).** Trains 28 decoder-only models of 1.5B parameters, each on data changed along one dimension: age, quality filter, toxicity filter or domain mix.
- **Section 2 (pp. 4-7).** Data are C4 and the Pile, both deduplicated. "Quality" means the score of a classifier trained to recognise text like Wikipedia and books; "toxicity" is the Perspective API score. Page 5 says plainly that neither is ground truth. Each pretrained model is finetuned before most evaluations.
- **Section 3, Figure 2 (pp. 7-8).** Quality and toxicity are not opposites. Books are the most toxic domain (about 4 times the Pile average on profanity and toxicity) and also score high on quality.
- **Section 4, Table 2 (pp. 9-11).** Four snapshots (2013, 2016, 2019, 2022). One year of mismatch between pretraining and evaluation costs 0.41 points on average for the 1.5B model, against 2.84 for one year of finetuning mismatch. The mean correlation is 0.61 for the large model and 0.07 for the 20M model.
- **Section 5, Figure 6 (pp. 11-12).** Quality filtering at T = 0.975 keeps 91% of C4 and raises average QA by 2.5; keeping only 46% still gives +0.7. Books QA gets worse at every threshold (down to -6.7).
- **Section 5, Figures 5 and 7 (pp. 12-13).** Toxicity filtering at T = 0.3 cuts toxic generation by 52.1% but lowers QA by 2.7 and toxicity identification by 5.2. Quality filtering *raises* toxic generation, by 7 to 11%.
- **Section 6, Figure 8 (pp. 13-14).** Dropping one domain at a time from the Pile: removing Common Crawl costs 4.8 on average and Books 2.7. Removing Social or Academic gives small gains (+0.4, +0.2).
- **Section 8 (p. 16).** States these are single-shot experiments, English only, with finetuned rather than prompted evaluation.
- **Appendix C.1, Table 5 (p. 30).** All models train for the same 88,064 steps. So filtering changes which documents are seen and how often they repeat, not the amount of training.
- **Appendix E.2, Tables 14-15 (pp. 40-41).** The unfiltered C4 baseline appears twice with different scores: SBF 91.2 versus 93.1, DynaHate R3 89.0 versus 87.4, RepBias 3.9 versus 3.4. The paper does not explain this.

## Reviews

These five reviews are simulated. No real statistician wrote them.

### Reviewer 1: Biostatistician

**Summary.** A factor-at-a-time experiment on training data, with one unit per arm. The large effects are believable. Many of the small effects are not separable from noise, and the paper's own appendix hints at how large that noise is.

**Strengths.**
- These are real interventions. Changing the corpus and retraining supports a causal reading that observational comparisons of released models cannot.
- Dose-response is visible: toxic generation on C4 falls steadily from 0.0 to -52.1% as the threshold tightens (Table 14).

**Weaknesses.**
- One pretraining run per condition and no seed replicate. Section 8 calls this "single shot" but the findings boxes use words like "significantly".
- The same nominal C4 baseline differs by 1.9 points on SBF between Tables 14 and 15. The headline benefit of the inverse toxicity filter on identification is 1.4 points.
- Around 70 cells in Figures 6-8 are interpreted one by one with no multiplicity control.

**Questions for the authors.** Were the two C4 baselines separate pretraining runs, separate finetuning runs, or different test splits?

**What I gained.** A sense of what an actual experiment on pretraining data costs and looks like.

**What I still did not understand.** Whether a 2-point QA change matters in practice.

**Scores.** Quality 2, Clarity 4, Significance 3, Value to this group 3, Overall 4, Confidence 4.

### Reviewer 2: Psychometrician

**Summary.** The paper is about two constructs, quality and toxicity, each measured by one classifier. It is candid about that and then shows that a single quality score does not behave as one dimension.

**Strengths.**
- Page 5 defines "quality" operationally as similarity to reference corpora and disclaims human meaning.
- Figure 6 gives good evidence against unidimensionality: filtering on quality helps biomedical QA, which scores low on quality, and hurts Books QA, which scores high.

**Weaknesses.**
- Toxicity is filtered by Perspective and toxic generation is scored by Perspective. Shared method variance could inflate the filter's apparent effect.
- The composite scores average percent changes across benchmarks of unequal reliability. RepBias moves from 3.4 to 4.3 with intervals of ±0.6 to ±0.7, and this drives much of the "+11.1".

**Questions for the authors.** Does the toxicity result hold under a second, independently built classifier?

**What I gained.** A clear case where a proxy measure becomes a training decision.

**What I still did not understand.** What features the bag-of-words quality classifier relies on.

**Scores.** Quality 3, Clarity 3, Significance 3, Value to this group 3, Overall 4, Confidence 4.

### Reviewer 3: Ecologist

**Summary.** This is the reading I wanted for week 5. It treats a corpus as a sample with a date, a source and a selection process, and asks what each does to the result.

**Strengths.**
- Figure 2 describes the population before and after filtering, which most papers skip.
- Time is treated as covariate shift, with asymmetry reported: models do worse on data after their collection year than before it (Figure 4).
- Page 18 cites evidence that quality filters favour text from wealthier zip codes, so the filter has a sampling bias of its own.

**Weaknesses.**
- Page dates are unknown, so a "2016" snapshot includes older pages. Appendix D.1 uses mentions of years as a rough proxy.
- Domain and size are confounded in Figure 8. Common Crawl is 27% of the Pile and Wikipedia about 2%, and the authors keep that imbalance on purpose.

**Questions for the authors.** What happens if each removed domain is the same number of tokens?

**What I gained.** Selection on a proxy has side effects you find only by measuring other outcomes.

**What I still did not understand.** Whether results transfer outside English.

**Scores.** Quality 3, Clarity 4, Significance 4, Value to this group 4, Overall 6, Confidence 4.

### Reviewer 4: Computational Bayesian

**Summary.** Useful measurements, no model. I learned what happened in 28 runs but not how to predict the twenty-ninth.

**Strengths.**
- Hyperparameters, step counts and full score tables are given (Tables 5-7 and 10-15).
- The conclusion on p. 15 admits that better tools for modelling data-to-capability relationships are needed.

**Weaknesses.**
- No objective is stated for data selection. Filters are thresholds on a score, with no link to the loss being minimised.
- Training steps are fixed at 88,064, so a 46% subset is repeated about twice as often. The paper describes this as "removing training data" and does not separate content from repetition.
- The Wald test for temporal degradation treats related cells of one grid, from four pretrained models, as the sample.
- I found no link to the C4 snapshots or the trained models.

**Questions for the authors.** Would a hierarchical regression over domains and thresholds predict held-out mixtures?

**What I gained.** The scale of the design space, and why nobody searches it exhaustively.

**What I still did not understand.** How many passes over the data each model made.

**Scores.** Quality 2, Clarity 3, Significance 2, Value to this group 2, Overall 3, Confidence 4.

### Reviewer 5: First-year PhD student

**Summary.** The easiest paper on this list to follow. Every section opens with a box of findings, and the experiments need no new mathematics.

**Strengths.**
- Figure 1 shows the entire design in one picture.
- Table 1 shows what BERT, GPT-3, PaLM and LLaMA were trained on, which connects directly to week 2.
- Section 2.2 explains positively and negatively defined filters in plain words.

**Weaknesses.**
- "Contrast sets", "Rouge-L", "Prefix Language Modeling" and "n-gram" are used with little or no explanation.
- The temporal degradation formula in Appendix C.4 is unreadable to me, with nested arrows and primes.
- I was unsure why models are finetuned before testing when week 2 stressed prompting.

**Questions for the authors.** What would you do differently for a model used only through prompts?

**What I gained.** A concrete picture of what "choosing the data" means.

**What I still did not understand.** Why quality filtering makes a model more toxic. The authors do not know either.

**Scores.** Quality 3, Clarity 4, Significance 3, Value to this group 4, Overall 5, Confidence 3.

## Synthesis

**Pros.** Randomization-like interventions on pretraining data. Very readable. Covers filtering and source mixing, two of the three topics in week 5. Shows that proxies for quality are not one-dimensional.

**Cons.** One run per condition, no between-run variance, and an unexplained baseline discrepancy larger than some claimed effects. Models are small and from 2023, evaluated by finetuning. Deduplication is applied but never varied.

**Where the reviewers disagree.** The ecologist (6) and student (5) value the descriptive breadth. The computational reviewer (3) wants an objective or a predictive model. The biostatistician and psychometrician (4 each) accept the big effects and distrust the small ones.

**Prerequisites not covered in weeks 1-4.** Finetuning on a supervised benchmark as an evaluation method, AUC and F1 for QA, what Common Crawl and the Pile are.

**Exact sections to assign.** Sections 1, 2.2, 3, 5, 6 and 8 (about 11 pages), plus Tables 14-15 on pp. 40-41 for the baseline exercise. Section 4 is optional.

**One open problem.** How can the effect of a data mixture be predicted without a full pretraining run, and with honest uncertainty when only one run per condition is affordable?

**One discussion question.** The unfiltered C4 baseline differs between Tables 14 and 15. Which findings in section 5 would you still report?

**Role.** Stronger than optional if week 5 lacks an experimental paper, but it should be paired with something that covers deduplication.
