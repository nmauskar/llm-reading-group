# A Survey on Data Selection for Language Models
- Authors: Alon Albalak, Yanai Elazar, Sang Michael Xie, Shayne Longpre, Nathan Lambert, ... William Yang Wang (14 authors)
- Year: 2024 (version read: arXiv v3, 2 August 2024)
- Venue: Transactions on Machine Learning Research, July 2024
- Link: https://arxiv.org/abs/2402.16827
- Week 5, proposed role: main (sections 4 and 5 also bear on week 6)

## Reading record
- Status: read in full.
- Source: arXiv PDF, 81 pages, converted with pdftotext.
- Read: sections 1 to 12 (pages 1 to 49), all of them, including the sections outside our weeks (6, 7, 8, 9).
- Appendix read: Appendix A, Heuristic Filtering Details (pages 77 to 81), the only appendix.
- Not read: the reference list (pages 50 to 77). Figures 1 to 8 were read through captions and extracted labels, not as images.

## Reading notes
- **1 Introduction (p. 4-5).** Takes "the probabilistic viewpoint": the best dataset is the one that most closely matches the distribution the model will be evaluated on. Common Crawl is put at about 250 billion pages and 11 petabytes.
- **2 Taxonomy (p. 5-8).** Every method is a utility function (a score for each data point) plus a selection mechanism (a rule that turns scores into counts). Methods vary along three axes: matching or diversifying; changing the dataset or the data point; keep/drop or integer counts. Table 1 (p. 9) places the eight pretraining methods on these axes.
- **3.1 Language Filtering (p. 9-11).** C4 needed probability 0.99 of English; Dolma used 0.5 and still removed 61.7% of web pages. High thresholds also remove dialects such as African-American Vernacular English.
- **3.2 Heuristics (p. 12-14).** Counts, repetition, ratios. The authors know of no systematic comparison of the many heuristics in use.
- **3.3 Data Quality (p. 15-16).** "High-quality" is "not a well-defined term". GPT-3 trained a classifier with curated corpora as positives and kept pages if a Pareto(α = 0.9) draw exceeded 1 minus the score. A replica of this filter preferred school newspapers from wealthier, more educated, urban areas (Gururangan et al. 2022). MassiveText, RefinedWeb and Dolma used no quality filter at all.
- **3.4 Domain-Specific Selection (p. 17-18).** Moore-Lewis selection is a Bayes-rule density ratio: P(in-domain | x) is proportional to P(x|I)/P(x|N). DSIR resamples with such weights.
- **3.5 Deduplication (p. 19-21).** Exact (URL, hash, suffix array with a 50-token match) and approximate (MinHash; MassiveText used 450 hashes and Jaccard 0.8). Memorization grows with the number of copies.
- **3.6 Toxic Content (p. 21-22).** Filtering lowers toxic output but also lowers the model's ability to detect toxicity.
- **3.8 Data Mixing (p. 24-26).** Choose domain weights on a simplex. DoReMi minimizes worst-case excess loss with a small proxy model; ODM is a bandit. Weights did not transfer to a different tokenizer.
- **3.9 Best Practices (p. 26-27).** Cheap filters first. "No clear best practices for automated methods for data mixing."
- **4 Instruction-Tuning (p. 28-30).** Capping each sub-dataset at 512 examples worked best in one study. LIMA used 1,000 curated examples. No mixture is best on all evaluations.
- **5 Preference Fine-tuning (p. 31-32).** Methods are "very nascent": manual filtering, model scoring, reward-model reweighting. Vendor filtering is not documented or reproducible.
- **6-8 (p. 33-40).** In-context demonstrations, task-specific fine-tuning, other domains. DataComp's filtering track is praised as a shared benchmark.
- **9 Related Topics (p. 41-42).** Coresets, data attribution (Data Shapley, datamodels, TRAK), curriculum and active learning, one paragraph each.
- **10 Discussion (p. 43-46).** Test-set contamination; memorization can be good or bad; a blocklist disproportionately removed text by and about minorities.
- **11 Future Directions (p. 47-48).** Wants metrics that score data without training a model, and shared benchmarks.
- **Small errors found.** On p. 8 "oversampled" is defined as a count above 0 (should be above 1). The C4 sentence rule is "fewer than five" on p. 12 but "fewer than 3" on p. 26 and p. 77. The MassiveText word limit is 100,000 on p. 12 and p. 77; p. 26 gives 10,000 as an example.

## Reviews
These five reviews are simulated. No real person wrote them.

### Reviewer 1: Biostatistician
**Summary.** A wide catalogue of how text is filtered before training. It is useful as a map and weak as an evidence review.

**Strengths**
- The authors admit the main gap: "there have not been studies specifically comparing the many possible heuristics in a systematic study" (p. 14).
- Test-set contamination (10.1) is treated as a required step at every stage, which is the right instinct.

**Weaknesses**
- It is a narrative review. No search strategy, inclusion rule or grading of evidence. Claims such as "leads to improved performance" come without effect sizes or model sizes.
- There is no summary table of results. After 49 pages I cannot say how much deduplication is worth.
- Many comparisons are confounded, since each filter was tested while building a different dataset. The authors say this only on p. 47.

**Questions for the authors.** Which single filter has the best controlled evidence, and what is its effect?

**What I gained.** The order of the pipeline, and how little of it has been tested by experiment.

**What I still did not understand.** How anyone decides a threshold such as 0.5 or 0.99 other than by the amount of data they want left.

**Scores.** Quality 2, Clarity 3, Significance 3, Value to this group 3, Overall 3, Confidence 4.

### Reviewer 2: Psychometrician
**Summary.** The field measures a construct called "quality" without defining it. This survey says so, then moves on.

**Strengths**
- Section 3.3 is candid: quality is "not a well-defined term", and is narrowed to "written by humans and has likely gone through an editing process".
- The school-newspaper finding is a textbook case of a biased measure: the "quality" score tracks wealth and education.
- Splitting every method into score and decision rule separates measurement from use. That is how test theory works too.

**Weaknesses**
- Classifier score, perplexity and GPT-4 ratings are all presented as measures of quality. Nobody asks whether they agree with each other.
- The utility function is defined on one data point at a time (Definition 2.5 and following), but diversity depends on the whole set. The framework stretches to cover it.

**Questions for the authors.** Do quality scores from different filters correlate? If not, what do they share?

**What I gained.** A ready-made validity discussion.

**What I still did not understand.** How the GPT-4 ratings in Wettig et al. were validated.

**Scores.** Quality 3, Clarity 3, Significance 4, Value to this group 4, Overall 5, Confidence 4.

### Reviewer 3: Ecologist
**Summary.** This is the sampling-design chapter for language models. Every filter changes who is represented in the sample.

**Strengths**
- Concrete selection bias, with sources: dialect loss from language filters (p. 11), wealth bias in quality filters (p. 16), minority text removed by blocklists (p. 44), at least 15 multilingual corpora with no usable text (p. 23).
- Deterministic against stochastic filters (p. 13) is truncation against weighted sampling, and they see that truncation hurts long tails.
- The matching-versus-diversifying axis is exactly targeted against space-filling sampling.

**Weaknesses**
- The "optimal dataset matches the evaluation distribution" premise begs the question for pretraining, where that distribution is unknown.
- It stops in mid 2024.

**Questions for the authors.** Could inclusion probabilities be kept with each document, so that bias could be corrected later?

**What I gained.** I finally know what "trained on the internet" means in practice.

**What I still did not understand.** How much is removed at each step. Figure 4 shows a few percentages but no counts.

**Scores.** Quality 3, Clarity 4, Significance 4, Value to this group 4, Overall 6, Confidence 4.

### Reviewer 4: Computational Bayesian
**Summary.** A long list with a thin formal layer. The two sections with real mathematics, 3.4 and 3.8, are good and too short.

**Strengths**
- Moore-Lewis is derived from Bayes' rule in five lines, and leads to DSIR as importance resampling with the Gumbel top-k trick.
- Section 3.8 names the algorithm families properly: group DRO, mirror descent, EXP3.

**Weaknesses**
- Definition 2.5 (a function that optimizes f_obj of the trained model) is so general that it rules nothing out.
- No algorithm is written out. DoReMi's update is described in words, so I cannot implement it from this paper.
- Slips in definitions: "oversampled" means a count above 0 (p. 8), and the C4 rule is five sentences on one page and three on another.

**Questions for the authors.** What is the variance of importance weights from a hashed n-gram model? Is any effective sample size reported?

**What I gained.** Density ratios are at the centre of data selection. I can teach that.

**What I still did not understand.** Why excess loss is the right objective for mixing.

**Scores.** Quality 2, Clarity 3, Significance 3, Value to this group 2, Overall 3, Confidence 4.

### Reviewer 5: First-year PhD student
**Summary.** Easy to read and very hard to finish. The summary boxes saved me.

**Strengths**
- Sections 2 and 3 need almost no background. Tokens, documents, thresholds: fine.
- Each pretraining subsection ends with a summary box that separates findings from open questions.
- Table 2 shows real filter rules, such as dropping pages with fewer than five words.

**Weaknesses**
- Whole paragraphs are lists of citations, especially in sections 4, 6 and 7.
- Lost at: "exponentiated gradient/Hedge algorithm update", "online mirror descent" (p. 25), "locality sensitive hashing" (p. 19), "Kneser-Ney" (p. 15), and the Best-of-N sentence about KL distance on p. 32.
- 49 pages of main text is not one week's reading.

**Questions for the authors.** Can you follow one web page through the whole pipeline?

**What I gained.** I can now explain what happens between a web crawl and a training set.

**What I still did not understand.** Group DRO and why it is "pessimistic".

**Scores.** Quality 3, Clarity 3, Significance 3, Value to this group 4, Overall 4, Confidence 3.

## Synthesis
**Pros.** One survey covers both pretraining and post-training selection. Clean two-part framework. Open about bias and missing evidence. Peer reviewed at TMLR. Needs little background.

**Cons.** No effect sizes or evidence grading. Too long. Post-training coverage (5 pages) predates reasoning models and RL problem selection. A text search found no mention of FineWeb, DataComp-LM or DeepSeek. Minor internal inconsistencies.

**Where the reviewers disagree.** The ecologist and psychometrician see their own core problems (selection bias, construct validity) and rate it high. The biostatistician and computational Bayesian find it a catalogue: one wants effect sizes, the other wants algorithms.

**Prerequisites not covered in weeks 1 to 4.** Perplexity as a score, n-gram models, hashing, group DRO and bandits (only for 3.8). Instruction tuning and RLHF come from week 3.

**Sections to assign.** Week 5: sections 2.1 to 2.3, 3.2, 3.3, 3.4, 3.5, 3.8, 3.9.1, and 10.3 (about 20 pages). Week 6, as background: sections 4 and 5 (5 pages). Optional: 10.1 on contamination. Skip 6 to 9 and Appendix A. Pair it with one paper that has controlled experiments.

**Open problem.** Can we score a dataset without training a model on it (section 11.1)?

**Discussion question.** If "quality" is measured by similarity to Wikipedia and books, what population does the resulting model describe?
