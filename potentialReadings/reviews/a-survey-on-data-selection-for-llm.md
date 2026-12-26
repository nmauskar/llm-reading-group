# A Survey on Data Selection for LLM Instruction Tuning

Bolin Zhang, Jiahao Wang, Qianlong Du, Jiajun Zhang, Zhiying Tu, Dianhui Chu. Journal of Artificial Intelligence Research 83, Article 32, August 2025. arXiv:2402.05123v3. https://arxiv.org/abs/2402.05123
Week 6. Proposed role: main.

## Reading record

- Source: arXiv PDF v3, which is the JAIR version (14 pages), converted with pdftotext. Tables 2-4 checked against page images.
- Main text: read in full, sections 1 to 5 (pp. 1-13).
- Appendices: none exist. References were looked through for dates only.
- I did not check the survey's descriptions against the original papers it cites. Errors reported below are visible inside the survey itself.

## Reading notes

- **Section 1 (pp. 1-3).** Motivates the field with LIMA: 1,000 curated examples match or beat models tuned on much larger generated sets. States that quality "can significantly outweigh" quantity.
- **Section 2 (p. 3).** Describes six instruction datasets, from LIMA (1,000 examples) to WizardLM (250,000).
- **Section 3, equations 1-2 (p. 4).** Selection is choosing the subset of size m that maximises an evaluation metric. Methods are sorted into four groups by what does the scoring.
- **Section 3.1 (pp. 4-5).** Indicator methods. InstructMining fits a least-squares equation that predicts test loss from length, perplexity, reward score and similar features. DQ builds diverse subsets with a gain function (equation 5).
- **Section 3.2, equations 7-8 (pp. 5-6).** IFD is the ratio of the average log-probability of the answer given the instruction to that of the answer alone. The survey says a high score means the instruction "significantly influences the output". From the formula the reverse holds: a ratio near 1 means the instruction barely helped.
- **Section 3.3 (pp. 6-7).** AlpaGasus asks ChatGPT to grade each example and drops low grades. DEITA multiplies complexity and quality scores, then adds only examples far from those already chosen.
- **Section 3.4 (pp. 7-8).** MoDS uses a reward model for quality, k-center-greedy for coverage, then adds examples the tuned model does badly on.
- **Section 3.5, Table 1 (p. 8).** Rates the four groups High, Medium or Low on five dimensions. No evidence or citation is attached to the ratings.
- **Section 4.1, equation 10, Table 2 (pp. 9-10).** Win rate = (wins − losses)/all + 1, so 1 means parity. GPT-4 usually judges. IFD with 5% of Alpaca scores 1.04 against the full set; a random 5% scores 0.9.
- **Section 4.2, Table 3 (p. 10).** Selection does not always win. activeIT with 2k examples scores 1.107 against 1.293 for the full set, and DQ averages 27.1 against 27.7.
- **Section 4.3, Table 4 (p. 11).** On MT-bench with 6k examples: random 5.84, instruction length 5.89, IFD 5.91, Instruction Node 5.65, InsTag 6.44. The text says this table shows IFD transferring from Llama-7B to Llama2-7B. It does not contain those rows.
- **Section 5 (pp. 12-13).** Open challenges: no shared evaluation standard, cost, English-only and general-purpose data.

## Reviews

These five reviews are simulated. No real statistician wrote them.

### Reviewer 1: Biostatistician

**Summary.** The survey concludes that selection "proves" its value, but its own tables show small and mixed effects, mostly without uncertainty. As evidence synthesis it falls well short.

**Strengths.**
- Results are collected in three tables, so a reader can check the conclusions.
- Equation 10 gives the win rate explicitly, including how ties across judge orderings are handled.

**Weaknesses.**
- Section 4.4 says selection methods outperform regular selection. In Table 4, Instruction Node (5.65) is worse than random (5.84), and IFD (5.91) is ahead by 0.07 with no interval.
- Only the InsTag rows carry any ± value. Everything else is a point estimate.
- No search strategy, inclusion criteria or discussion of publication bias. All numbers come from papers proposing the method.

**Questions for the authors.** How were the papers found and chosen?

**What I gained.** Suspicion of the phrase "less is more" when random subsets are rarely the comparator.

**What I still did not understand.** How variable random subsets of the same size are.

**Scores.** Quality 1, Clarity 2, Significance 3, Value to this group 2, Overall 2, Confidence 4.

### Reviewer 2: Psychometrician

**Summary.** The interesting object is "instruction quality", which gets a different definition in every method. The survey lists the definitions but never asks whether they measure the same thing.

**Strengths.**
- Complexity, quality and diversity recur across DEITA, LIFT and InsTag, which gives a starting list of candidate dimensions.
- Section 5 points out that indicators score single items and miss properties of the whole set. That distinction is right and important.

**Weaknesses.**
- IFD is misinterpreted on p. 5. A construct described with its sign reversed cannot be taught from this text.
- GPT-4 both scores training items (AlpaGasus, section 3.3) and judges outcomes (section 4.1). The survey never mentions the circularity.
- No correlation between any two quality scores is reported.

**Questions for the authors.** Do IFD, ChatGPT grades and reward scores rank the same examples highly?

**What I gained.** A list of proxies to argue about.

**What I still did not understand.** What is lost by multiplying complexity and quality, as DEITA does.

**Scores.** Quality 2, Clarity 2, Significance 3, Value to this group 2, Overall 3, Confidence 4.

### Reviewer 3: Ecologist

**Summary.** Good as a field guide. In 13 pages I learned what instruction datasets look like and four ways people sample from them. I would use it for that and not for its conclusions.

**Strengths.**
- Section 2 says how each dataset was collected: generated by a model, written by employees, or converted from benchmarks. That provenance is what I would ask first.
- Coverage-based selection (k-center-greedy in MoDS and DIVERSEEVOL) is a space-filling design, which I recognise.
- Section 5 admits the English-only, general-purpose scope.

**Weaknesses.**
- Most results use Alpaca-style data and 7B or 13B LLaMA models. Generalization to current models is not discussed.
- Selection can narrow the range of the data; the survey does not ask which users or tasks lose out.

**Questions for the authors.** Which kinds of instruction do these filters remove most?

**What I gained.** A usable map of methods and datasets.

**What I still did not understand.** Whether any of this holds outside chat benchmarks.

**Scores.** Quality 2, Clarity 3, Significance 3, Value to this group 3, Overall 4, Confidence 3.

### Reviewer 4: Computational Bayesian

**Summary.** The formal framing is one line (equation 2) and is not used again. Method descriptions are too thin to implement and in places wrong.

**Strengths.**
- InstructMining is presented as a regression of loss on data features, which is a workable statistical starting point.
- The active-learning flavour of Prompt Uncertainty (p. 6) is easy to connect to expected-information designs.

**Weaknesses.**
- Equation 2 maximises over a method, with no cost, no noise and no statement that the metric is estimated on a test set.
- Table references are wrong: section 4.4 cites Tables 2 and 3 for InsTag results that are in Table 4, and section 4.3 cites Table 4 for IFD transfer results that are in Table 2.
- The AlpaGasus dose-response claim on p. 12 is weak: the 9k model beats the 6k model (1.082) by more than it beats the 3k model (1.074).
- Nothing on influence functions or gradient-based selection.

**Questions for the authors.** Why no gradient-based methods?

**What I gained.** Names of methods to read in the original.

**What I still did not understand.** The DQ algorithm; equation 5 does not say how partitions are formed in practice.

**Scores.** Quality 1, Clarity 2, Significance 2, Value to this group 1, Overall 1, Confidence 4.

### Reviewer 5: First-year PhD student

**Summary.** Short, organised and mostly readable after week 3. I could retell the four categories, but I could not have told you that some statements were wrong.

**Strengths.**
- Figure 1 is a one-page map of the area.
- Each method gets one paragraph, so I can look things up quickly.

**Weaknesses.**
- Undefined terms: "perplexity", "KNN-i", "CLIP Score", "k-center-greedy", "MT-bench", "RS/WTR", "total WS".
- Tables 2-4 stack different metrics under one header reading "win rate", including accuracies such as 41.6. I misread Table 3 at first.
- Nothing on preference pairs or RL problems, which I expected from week 3's InstructGPT and DeepSeek-R1.

**Questions for the authors.** What does a removed example look like? None is shown.

**What I gained.** A vocabulary for the topic.

**What I still did not understand.** Whether I should prefer a high or a low IFD score.

**Scores.** Quality 2, Clarity 3, Significance 3, Value to this group 3, Overall 3, Confidence 2.

## Synthesis

**Pros.** Short, peer reviewed, clear four-way map, collects results in one place, names the evaluation problem.

**Cons.** Covers instruction examples only; preference pairs, RL problems and attribution are absent. Methods reviewed are mostly from 2023. Contains an inverted reading of IFD, wrong table references, and a conclusion ("proves") its tables do not support. Descriptive, with almost no critical analysis.

**Where the reviewers disagree.** The ecologist (4) would use it as a map. The computational reviewer (1) thinks an error-containing survey is worse than none for readers who cannot spot the errors. The student (3) shows that this worry is real.

**Prerequisites not covered in weeks 1-4.** Perplexity, embedding-based clustering, k-center-greedy, MT-bench and LLM-as-judge evaluation.

**Exact sections to assign.** If used at all: section 3 introduction and 3.1-3.3 (pp. 4-7), and section 4 with Tables 2-4 (pp. 9-12). Tell readers about the IFD error first.

**Recommendation on role.** Not suitable as a main reading. At most an optional map next to one or two strong primary papers.

**One open problem.** Is there a measure of a single example's value that predicts its marginal effect given the rest of the set, across models and tasks?

**One discussion question.** Using only Tables 2-4, write the most defensible one-sentence claim about whether selection beats a random subset of equal size.
