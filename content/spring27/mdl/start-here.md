# Start here: the 7-day plan and the papers

MDL (CS7.301, Spring 2027) is taught by Naresh Manwani and Praveen Paruchuri. Marks: **assignments 35, quizzes 15, midsem 20, endsem 30**. The textbooks are Russell and Norvig, *AI: A Modern Approach* (AIMA), and Yuxi Liu, *Python Machine Learning by Example*.

These notes are for finishing the course **before the semester starts**, in seven days (Thursday 10 to Wednesday 16 December). Each page is written a day ahead of the plan. The study blocks for each day are also in your desk planner (`mdl-study-plan.ics`).

> **How to use these pages.** Read a unit's theory once. Then close it and do the worked problems at the end without looking. The quiz and exam pages are meant to be done as timed papers.

## The plan

| Day | Units | Page |
|---|---|---|
| Thu 10 Dec | 1 (AI, logic, ML overview), 2 (generalization, bias–variance) | Unit 1, Unit 2, Quiz 1 papers |
| Fri 11 Dec | 3 (local search, genetic algorithms); past quiz 1 and midsem | Unit 3, midsem papers |
| Sat 12 Dec | 5 (probability, utility), 6.1 (decision networks, value of information) | Unit 5 |
| Sun 13 Dec | 6 (MDPs, value and policy iteration, LP for MDPs, POMDPs) | Unit 6 |
| Mon 14 Dec | 7 (decision trees), 8 (Bayesian networks) | Units 7 and 8 |
| Tue 15 Dec | 8 (inference); timed endsem mock | Endsem papers |
| Wed 16 Dec | Weak spots, formula sheet, final self-test | Cheat sheet |

## What the papers look like

**Quiz 1 has been almost the same paper two years running.** In 2025 and 2026 it asked:

| Question | 2025 | 2026 |
|---|---|---|
| Propositional logic: prove with inference rules | $S1\to S4$ where $S4 = S2\to S3$ (6 marks) | the same question (6 marks) |
| Convert to CNF | $\neg(P\to(Q\wedge R))$ (6 marks) | the same formula (6 marks) |
| Valid argument? | "Either John isn't stupid and he is lazy, or he's stupid…" by truth table and by inference rules (3 + 3) | "When is a logic decidable? Is zeroth-order logic decidable?" (2 + 6) |
| AlphaGo | What was it built for and why is Go hard? (1 + 2) | Which search does it use (MCTS), and how does it differ from BFS/DFS? (1 + 3) |
| Bias–variance | Derive $E[(y-\hat f)^2] = \text{Bias}^2 + \text{Var} + \sigma^2$ (9 marks) | Define underfitting, give 10 train and 7 test points and an underfitting function, and show mathematically why (1 + 2 + 3) |

So for Quiz 1, the things to be able to do cold are: an inference-rule proof, a CNF conversion, a truth-table validity check, the decidability argument, the AlphaGo/MCTS answer, and the bias–variance derivation with a numerical example. All six are worked on the [Quiz 1 page](quiz1.html).

Propositional logic isn't named in the 2027 syllabus, but it was examined in 2025 and 2026 (and set as 2026 Assignment 1), so it is covered in full here.

**The midsems (2025 and 2026) were Units 1 and 2 only.** No search question appeared on either. They repeated Quiz 1's ideas at more length: validity and the argument's form, tautology and equivalence by truth table, lift and its symmetry, Apriori with generate-and-prune, feature selection and dimensionality reduction, and bias–variance with numbers (the sorting-program question, early stopping, choosing the best step from a train/validation table). Both papers are solved on the [midsem page](midsem.html).

The Quiz 2 and endsem pages come with the units they test.

## How the 2026 key gives marks

These rules come from the 2026 Quiz 1 key.

- **Inference-rule proofs: name the rule on every line** (Modus Tollens, Hypothetical Syllogism…). Each step carries its own mark.
- **"Prove using inference rules" means no truth tables.** A truth-table answer scored 0.
- **CNF: show each rewrite** (remove $\to$, De Morgan, double negation). Leaving a double negation in the final answer cost 1 mark.
- **"Decidable" with no argument scores 0.** Give the finite-truth-table reason.
- **Compare like with like.** For MCTS vs BFS/DFS, the marks were for *random/probabilistic vs fixed order*, plus one more reasoned difference (exhaustive vs selective, cost). Saying only "MCTS is faster" earned half.
- **Show it numerically, not with a sketch.** An underfitting example "shown only with a plot" was capped at half marks. Compute the bias (and variance) on train and test.
