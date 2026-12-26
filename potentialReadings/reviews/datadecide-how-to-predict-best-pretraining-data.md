# DataDecide: How to Predict Best Pretraining Data with Small Experiments

Ian Magnusson, Nguyen Tai, Ben Bogin, David Heineman, Jena Hwang, Luca Soldaini, Akshita Bhagia, Jiacheng Liu, Dirk Groeneveld, Oyvind Tafjord, Noah A. Smith, Pang Wei Koh, Jesse Dodge. 2025, ICML 2025 (PMLR 267). arXiv 2504.11393v2 (13 Jul 2025). https://arxiv.org/abs/2504.11393
Week 5, proposed role: optional.

## Reading record

- Source: PDF from arXiv, 16 pages, converted with pdftotext.
- Read: all main text (sections 1 to 5, impact statement, pages 1 to 10) and all appendices (A hyperparameters, B metric definitions, C scaling law variants, Tables 2 to 4, pages 14 to 16).
- Figures looked at as images: 1 to 5. Figure 6 was read from its caption and extracted labels only.
- Not read: references; released models and data.

## Reading notes

- **1 Introduction (p. 1-3).** Data decisions are made at small scale and rarely checked against the counterfactual. The authors train models on 25 "data recipes" at 14 sizes (4M to 1B parameters) to check them. By ranking recipes with one small model, about 80% of pairwise comparisons at 1B come out right.
- **2.1 Suite (p. 3-4, Table 1, Table 2).** 1,050 models: 25 recipes, 14 sizes, 3 seeds. Recipes ablate domains, mix Dolma with DCLM, or vary quality filters. All use 100 tokens per parameter (5 times the Chinchilla ratio). Seed-to-seed standard deviation at 1B can reach 2 accuracy points for some recipes on most tasks. Smaller models' second and third seeds stop at 25% of the 1B compute.
- **2.2 Prediction methods (p. 4).** Either rank recipes at one small size, or fit a scaling law per recipe: loss from compute, L(C) = A/C^α + E, then a sigmoid from loss to accuracy.
- **2.3 Prediction metrics (p. 4, equation 3).** Decision accuracy is the share of recipe pairs whose predicted order matches the order of the 3-seed means at 1B. The authors call it nearly equivalent to Kendall's tau.
- **2.4-2.5 Evaluation and proxies (p. 4-5, Table 3).** Ten multiple-choice benchmarks. Proxies replace right-or-wrong scoring with the probability of the correct answer (Correct Prob), all listed answers (Total Prob), or a margin.
- **3.1 Compute (p. 5, Figures 1-2).** Decision accuracy rises roughly linearly in log compute. ARC and MMLU are cheap to predict. BoolQ is close to chance until the target runs themselves. By eye, even a single 1B run only reaches about 0.94.
- **3.2 Scaling laws (p. 5-7, Figure 3, Table 4).** None of 8 scaling-law variants beats single-size ranking. Average relative error is about 6% for the better variants and 230.8% for the 5-parameter fit.
- **3.3 Proxies (p. 7, Figure 4).** At small scale Correct Prob or Total Prob is at least as good as accuracy for most tasks. Near the target scale they are overtaken, and sometimes get worse with more compute.
- **3.4 Why some tasks are predictable (p. 7-8, Figure 5).** Low noise across seeds and wide spread across recipes both help. Switching to Correct Prob takes two code tasks from trivial to 80% decision accuracy; two math tasks do not improve.
- **5 Limitations (p. 9).** One token-to-parameter ratio, a 1B ceiling, multiple-choice tasks, and 25 recipes that may not represent future ones.

## Reviews

These reviews are simulated. No real statistician wrote them.

### Reviewer 1: Biostatistician

**Summary.** A surrogate-endpoint study: does the winner of a small, cheap trial match the winner of the large one? The design is the best I have seen in this literature.

**Strengths**
- The target outcome is observed for all 25 recipes with three seeds each, so predictions are checked against real counterfactuals (section 2.1).
- It scores the decision, not only the prediction error (section 2.3, equation 3).
- Figure 5 separates between-recipe spread from within-recipe noise, which is a signal-to-noise analysis I recognise.

**Weaknesses**
- The 300 pairs share recipes, so they are not independent. Shading shows only the spread over three seeds, not uncertainty over recipes.
- Every pair counts equally. Getting a tie wrong costs the same as missing the best recipe, and expected loss from the decision is never reported.
- Some targets are not separable from noise at 2 points of seed variation, yet a "correct winner" is still declared.

**Questions for the authors.** What is decision accuracy among pairs whose 1B difference exceeds its standard error? What is the average regret of picking the predicted best?

**What I gained.** A clear picture of how data choices are actually made, and proof that the evidence is noisy.

**What I still did not understand.** Whether 80% is good enough in practice, given that near-ties are included.

**Scores.** Quality 4, Clarity 3, Significance 4, Value to this group 4, Overall 5, Confidence 4.

### Reviewer 2: Psychometrician

**Summary.** The best parts are about measurement: which test items and scoring rules can rank data at small scale. The construct "best data" is never examined.

**Strengths**
- It treats scoring as a choice and compares five metrics with formal definitions (Table 3).
- It shows that sensitivity is range-specific: HellaSwag is flat and then climbs, ARC Easy is informative almost everywhere (Figure 2). This is test information by ability level.

**Weaknesses**
- "Best data" means the average over ten multiple-choice tests. BoolQ is close to chance in most of the range but still enters the macro average (section 2.4).
- Total Prob rises for wrong answers too. The authors read it as "exposure to the domain" (p. 7), which is a different construct from ability.
- For math tasks they get above 80% only by changing the target metric to match the predictor (p. 7-8). They flag this, but it is a validity problem.

**Questions for the authors.** Do the ten tasks rank recipes consistently with each other?

**What I gained.** A concrete case where changing the scoring rule changes the scientific conclusion.

**What I still did not understand.** What "cloze formulation" and "curated normalization" do to the scores.

**Scores.** Quality 3, Clarity 3, Significance 3, Value to this group 3, Overall 4, Confidence 4.

### Reviewer 3: Ecologist

**Summary.** The paper promises to help choose data and then never says which data won. For a week on data selection that is a serious gap.

**Strengths**
- Table 1 is a compact list of real interventions: dropping a domain, mixing two corpora, and tightening a quality filter.
- Section 5 is honest that 25 recipes may not represent future ones.

**Weaknesses**
- No table or figure ranks the 25 recipes. I looked for the effect of filtering harder (DCLM at 3%, 7%, 10%, 20%) and it is not reported.
- The recipes are heavily related: many are variants of DCLM, Dolma or Falcon. This is a clustered convenience sample, and the 80% may not carry over to new sources.
- "Large" is 1B parameters. Extrapolation to the models people use is assumed.

**Questions for the authors.** What is decision accuracy within a family (DCLM variants only) compared with between families?

**What I gained.** A method for pilot studies, but nothing about which text is good for a model.

**What I still did not understand.** Why any of the recipes would differ in the first place.

**Scores.** Quality 3, Clarity 3, Significance 3, Value to this group 2, Overall 3, Confidence 4.

### Reviewer 4: Computational Bayesian

**Summary.** A careful benchmark of simple predictors with equations, a full configuration table and released checkpoints. The statistical models it tests are weak ones.

**Strengths**
- Reproducible: all 1,050 models, corpora and evaluations are promised, and Table 2 lists each configuration.
- Equations 1 to 7 define each variant, and Table 4 gives their errors.
- It is a natural follow-up to week 4: the scaling law loses to the constant prediction.

**Weaknesses**
- Each recipe's curve is fitted separately from as few as three sizes. Partial pooling across 25 recipes is the obvious model and is absent, so "scaling laws do not help" is really "unpooled least-squares fits do not help".
- The 230.8% error for the 5-parameter fit looks like weak identification with a fixed token-to-parameter ratio (N and D move together). The paper only calls the variant worse.
- Notation is inconsistent: N is parameters in section 2.3 and tokens in appendix C.

**Questions for the authors.** Were fits regularised or started from several points?

**What I gained.** A dataset I would like to model hierarchically, and a reason to expect gains.

**What I still did not understand.** How the scaling-law points were averaged over size combinations.

**Scores.** Quality 3, Clarity 3, Significance 4, Value to this group 4, Overall 5, Confidence 4.

### Reviewer 5: First-year PhD student

**Summary.** I followed the question and Figure 1, then drowned in benchmark names.

**Strengths**
- Each results section opens with a boxed takeaway.
- Figure 1 (right) carries the whole argument in one plot.

**Weaknesses**
- Unexplained names: MMLU, ARC, HellaSwag, SocialIQA, BoolQ, WinoGrande, "OLMES", "cloze formulation", "model ladder", "DCLM classifier", "Flan".
- The x-axis says "%C" but shows proportions, so 10^-2 means 1%. The abstract's 0.01% is 10^-4 on the plot. It took me several tries.
- Section 3.3 describes Figure 4 as "very distinct types of trends" and leaves me to sort ten small panels.

**Questions for the authors.** What does a point on BoolQ or HellaSwag actually test?

**What I gained.** I now understand that even the experts' data choices are pilot studies with error bars.

**What I still did not understand.** What makes a "quality filter" good.

**Scores.** Quality 3, Clarity 2, Significance 3, Value to this group 2, Overall 3, Confidence 3.

## Synthesis

**Pros.** Strong experimental design with observed counterfactuals and seeds at the target scale. It continues week 4 directly and invites a hierarchical model. Definitions and configurations are complete.

**Cons.** It never reports which data recipes are best, so it teaches how to test data choices, not what makes data good. Pairs are dependent and equally weighted. The target scale is 1B. It is heavy on benchmark names.

**Where the reviewers disagree.** The biostatistician and the computational Bayesian value the design and the modelling opportunity. The ecologist and the student find it off-target for a data selection week, because the data themselves stay in the background.

**Prerequisites not covered in weeks 1-4.** What the common benchmarks measure, multiple-choice scoring by answer likelihood, and what a quality classifier does. It needs another week 5 reading on filtering first.

**Sections to assign (as optional).** Sections 1, 2.1 to 2.3, 3.1, 3.2 and 3.4, with Figures 1, 3 and 5 and Table 1. Skip section 3.3 and the proxy definitions on a first read.

**Open problem.** How should small experiments be combined, with uncertainty, to choose data for a model too expensive to train twice?

**Discussion question.** The scaling-law fits treat each recipe alone. What would you pool, and would you expect it to beat ranking at one size?
