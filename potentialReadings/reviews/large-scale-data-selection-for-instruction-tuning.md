# Large-Scale Data Selection for Instruction Tuning

Hamish Ivison, Muru Zhang, Faeze Brahman, Pang Wei Koh, Pradeep Dasigi. 2025, arXiv preprint 2503.01807v2 (19 Jun 2025); no venue is stated on the paper. https://arxiv.org/abs/2503.01807
Week 6, proposed role: main.

## Reading record

- Source: PDF from arXiv, 21 pages, converted with pdftotext.
- Read: all main text (sections 1 to 6 and Limitations, pages 1 to 9) and all appendices (A to I, pages 13 to 21).
- Figures looked at as images: 1, 3 and 4, and Table 2. Figures 2, 5, 6, 7 and 8 were read from captions and extracted labels. Table 5 and parts of Tables 10 and 11 were misaligned in the extracted text, so I quote only values I could place with confidence.
- Not read: references; code.

## Reading notes

- **1 Introduction (p. 1-2).** Selection methods are usually tested by picking about 10k examples from about 200k. Deployed models use hundreds of thousands to millions. The paper scales up to 2.5M examples from a pool of 5.8M.
- **2 Related work (p. 2-3).** Earlier comparisons used pools up to 200k and one task or fewer data sources.
- **3 Methods (p. 3-4).** Each example gets a score: random, length, perplexity (loss under the base model), IFD (loss of the answer given the question, divided by loss of the answer alone), LESS (gradient influence), an embedding model, or RDS+. RDS+ is the cosine similarity between the model's own last-layer hidden states for an example and for a "query" example from the target task, with later tokens weighted more.
- **3.1 Aggregation (p. 4, Algorithm 1).** Go round the query points in turn, each time taking the highest-scoring example not yet chosen.
- **3.2-3.3 Design (p. 4-5).** Pools: 5,817,792 examples (Tülu 2) and 4,783,043 (Tülu 3), deduplicated by exact match only. Random baselines are means of three runs. All other settings are single runs.
- **4.1 Single task (p. 5-6, Table 1).** Selecting 10k from 5.8M, RDS+ averages 50.5 and unbalanced random 40.7. With the 200k pool the figures are 46.4 and 40.9. Several methods get worse with the larger pool, and Length falls from 43.5 to 17.8.
- **4.2 Multi-task (p. 6-8, Tables 2-3).** Selecting 326k: RDS+ 50.9, human-curated Tülu 2 mix 49.5, balanced random 47.5. With Arena Hard as an out-of-domain query set RDS+ gets 50.4 on Tülu 2, but on Tülu 3 it gets 67.3 against 74.6 for random. The text does not comment on that second result.
- **4.3 Scaling (p. 7-8, Figures 3-4).** By eye RDS+ peaks near 52.4 at about 1.2M examples (20.6% of the pool) and falls to about 51 when all data are used. Counting selection cost, it pays off only from about 326k examples.
- **5 Analysis (p. 8).** RDS+ picks more chain-of-thought data for maths and more code data for coding. The text says perplexity favours ShareGPT and IFD favours FLAN; the caption of Figure 8 says the reverse.
- **Limitations (p. 9).** Two pools only; cost grows with pool size.
- **Appendix A, D, F, G.** Query sets have 8 (GSM8k) to 500 (SQuAD) examples (Table 4). Averaging task scores lets GSM8k dominate, and round-robin wins 50.9 to 47.9 (Table 7). A 1.5B model selects almost as well as larger ones (Table 8). The RDS+ variant was chosen by average performance in the same 200k setting reported in Table 1 (Table 9: 45.4 to 46.4 for the pooling choices).

## Reviews

These reviews are simulated. No real statistician wrote them.

### Reviewer 1: Biostatistician

**Summary.** A nine-arm comparison in which the authors' arm wins almost everywhere. The arms are mostly unreplicated and the winning arm was tuned on the outcome.

**Strengths**
- A real negative control: balanced and unbalanced random selection, three runs each, beats many published methods (Tables 1 and 2).
- It includes selection cost in the comparison (Figure 3), which is like counting the cost of screening.

**Weaknesses**
- Every non-random result is a single run (section 3.3), and no table has a standard error. The "two points" advantage claimed on p. 2 cannot be judged.
- RDS+ was picked among variants by the average score in the 200k setting (Table 9), then compared with others in that same setting and on the same tests. That favours it.
- In the multi-task Table 2, Length scores 47.6 against 47.5 for balanced random, but the text says everything except RDS+ and Embed (GTR) underperforms random.

**Questions for the authors.** What is the seed-to-seed spread for RDS+ at 326k?

**What I gained.** The finding I trust is the negative one: many clever selection rules lose to a random sample.

**What I still did not understand.** How large a difference in these averages matters in practice.

**Scores.** Quality 2, Clarity 3, Significance 3, Value to this group 4, Overall 4, Confidence 4.

### Reviewer 2: Psychometrician

**Summary.** "Quality" here means "similar to the test". That is a clear operational definition, but it is not what the introduction means by quality.

**Strengths**
- The score is explicit: cosine similarity of weighted hidden states (appendix G.2).
- Appendix D shows why averaging scores across tasks fails: GSM8k scores sit on a higher scale and dominate. This is a scale equating problem, handled sensibly.

**Weaknesses**
- The average over seven tests is not a scale. Moving from the 200k to the 5.8M pool, RDS+ gains 4.1 points, and by my arithmetic about 3.5 of those come from GSM8k and AlpacaEval alone (Table 1).
- AlpacaEval ranges from 2.5 to 59.4 and rewards GPT-like text, as the authors note in section 5. It has a strong pull on every average.
- Query items come from the same distribution as the test, so the method is teaching to the test. The Tülu 3 Arena Hard row (67.3 against 74.6 for random) suggests what happens when they do not.

**Questions for the authors.** What does the ranking look like if each test is standardised first?

**What I gained.** A good example for discussing validity: better for what?

**What I still did not understand.** What direction in hidden-state space the similarity is picking up.

**Scores.** Quality 2, Clarity 3, Significance 3, Value to this group 4, Overall 4, Confidence 4.

### Reviewer 3: Ecologist

**Summary.** The best data selection paper I could hope for in one respect: it looks at the pool, and it shows that rules tuned on small tidy samples break in large messy ones.

**Strengths**
- The pool is described by source with counts (Tables 5 and 6). It is dominated by Open Orca (4.1M of 5.8M), an imbalance I recognise from survey data.
- Balanced versus unbalanced random sampling is stratified versus simple sampling, and the difference is large on AlpacaEval (33.2 against 18.4, Table 1).
- Length is respectable in the small pool (43.5) and collapses in the big one (17.8). Extreme-value rules pick up junk as the pool grows.
- Table 10 shows what is selected for each task.

**Weaknesses**
- Only exact-match deduplication is used, and overlap between the pool and the test sets is not checked. Similarity search is the method most likely to find such overlap.
- The perplexity and IFD biases are described one way in section 5 and the opposite way in the Figure 8 caption.

**Questions for the authors.** How many of the top-scoring GSM8k examples are near-copies of test problems?

**What I gained.** A picture of an instruction-tuning pool and of why the sampling frame matters.

**What I still did not understand.** How the pool sources were originally written, and by whom.

**Scores.** Quality 3, Clarity 4, Significance 4, Value to this group 4, Overall 5, Confidence 4.

### Reviewer 4: Computational Bayesian

**Summary.** The algorithm is a nearest-neighbour search with a turn-taking rule. It is simple, cheap and fully specified. There is little theory.

**Strengths**
- Algorithm 1, the pooling formula and per-method cost formulas (appendix E) are enough to re-implement it.
- The crossover in Figure 3 follows from the formulas: scoring the pool is a fixed cost that is repaid only at large selection sizes.
- Table 8 crosses eight selector models with eight training models, and a 1.5B selector does about as well as a 70B one.

**Weaknesses**
- There is no objective function. Nothing says what the selected set optimises, and redundancy among selected points is ignored.
- LESS, the principled competitor, was not run at 5.8M (section 4.1), so "outperforms more complex methods across all settings" excludes the setting that matters.
- The abstract says RDS+ is "more compute-efficient", but section 4.3 says the cost does not pay off below about 326k examples.

**Questions for the authors.** Would a diversity term change the 1.2M peak in Figure 4?

**What I gained.** A baseline I could code in an afternoon.

**What I still did not understand.** Why more data eventually hurts, since RDS+ falls after about 1.2M.

**Scores.** Quality 3, Clarity 3, Significance 3, Value to this group 3, Overall 4, Confidence 4.

### Reviewer 5: First-year PhD student

**Summary.** After InstructGPT in week 3 this was readable. It told me what instruction data looks like and that choosing it is not solved.

**Strengths**
- Section 3 describes each method in one paragraph.
- Figure 1 tells the story: most lines go down as the pool grows and one goes up.
- Figure 4 is a direct answer to "is more data better?".

**Weaknesses**
- Undefined terms: "LoRA", "FLAN", "Open Orca", "EOS token", "few-shot", "SFT", "gradient accumulation", "MTEB".
- LESS is described in one sentence ("training LoRAs on a random subset ... computing the gradient-based influence"), and I could not follow it.
- "Balanced" and "unbalanced" random are defined in one passing sentence (section 3), but the whole argument depends on them.

**Questions for the authors.** What should I do if I have no query set?

**What I gained.** A mental model: embed everything, pick what looks like the target, take turns.

**What I still did not understand.** Why gradient influence should tell you which examples help.

**Scores.** Quality 3, Clarity 3, Significance 3, Value to this group 4, Overall 5, Confidence 3.

## Synthesis

**Pros.** Realistic scale, a strong random baseline, simple methods, and an explicit cost comparison. Figure 4 speaks directly to quality versus quantity. It also introduces influence-based selection by name, which leads to the optional attribution reading.

**Cons.** Single runs without uncertainty. The winning variant was tuned in the setting where it is reported. "Quality" means similarity to the test. A failed out-of-domain result in Table 3 goes unremarked. No contamination check is described. It covers instruction data only, not preference pairs or RL problems.

**Where the reviewers disagree.** The ecologist and the student value the realistic pool and the plain answer. The biostatistician and the psychometrician think the positive claim for RDS+ is not established, and would keep the paper mainly for its negative result.

**Prerequisites not covered in weeks 1-4.** Embeddings by pooling hidden states, perplexity as a data score, LoRA, gradient influence, and the seven benchmarks.

**Sections to assign.** Sections 1, 3, 4 and 5, with Figures 1, 3 and 4 and Tables 1 to 3. Add appendix D and Table 9 for the tuning question. Skip appendices B, E and I.

**Open problem.** How do you select training data when you cannot describe the target task in advance?

**Discussion question.** RDS+ is chosen and tested on the same seven benchmarks, with one run each. What is the smallest extra experiment that would convince you it beats random selection?
