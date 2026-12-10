# Quiz 1 papers (2025 and 2026), solved

Both papers are worth about 30 marks and cover Unit 1 (logic, AlphaGo) and Unit 2 (bias–variance). Do one as a timed paper (about 45 minutes) before reading the solutions. The marks in brackets are from the papers, and the marking notes are from the 2026 key.

## Quiz 1, 2026

**Q26.1 [6].** $S1: P\to Q$, $S2: R\to\neg Q$, $S3: P\to\neg R$, $S4: S2\to S3$. Prove $S1\to S4$ using inference rules.

*Solution.* Use conditional proof twice: assume $S1$, then assume $S2$, derive $S3$.

1. $P\to Q$ — assumption ($S1$ is true) [0.5]
2. $R\to\neg Q$ — assumption ($S2$ is true) [0.5]
3. $Q\to\neg R$ — 2, contrapositive ($A\to B\equiv\neg B\to\neg A$ gives $\neg\neg Q\to\neg R$), then double negation; the key calls this step Modus Tollens [1]
4. $P\to\neg R$ — 1, 3, Hypothetical Syllogism [2]
5. Line 4 is $S3$, so $S3$ is true [1]
6. $S2\to S3$ — from 2 to 5, conditional proof (whenever $S2$ is true, $S3$ is true) [0.5]
7. $S1\to S4$ — from 1 to 6, conditional proof (line 6 is $S4$, derived under assumption $S1$) [0.5]

**Marking:** a truth-table answer gets **0**. Any other logically sound derivation (for example rewriting with $\neg/\vee$ and De Morgan) earns marks.

**Q26.2 [6].** Convert $\neg(P\to(Q\wedge R))$ to CNF.

*Solution.*

1. Remove the implication: $\neg(\neg P\vee(Q\wedge R))$ [2]
2. De Morgan: $\neg\neg P\wedge\neg(Q\wedge R)$ [2]
3. Double negation and De Morgan: $P\wedge(\neg Q\vee\neg R)$ [2]

This is CNF with two clauses, $P$ and $\neg Q\vee\neg R$. Leaving $\neg\neg P$ in the answer cost 1 mark.

**Q26.3 [2 + 6].** (a) When is a logic called decidable? (b) Is zeroth-order logic decidable?

*Solution.* (a) A logic is **decidable** if there is a mechanical procedure (a program, a decision procedure) that **always terminates** and correctly decides whether any given consequence is provable. [2]

(b) **Yes.**

- Zeroth-order (propositional) logic has only propositional constants, each true or false, joined by Boolean connectives; there are no variables or quantifiers. [2]
- So any consequence can be written as a truth table over the finitely many constants it mentions. [1]
- With $n$ constants the table has at most $2^n$ rows, so checking every row decides validity in finite time. [1]
- Hence the procedure always terminates, and the logic is decidable. [1]

"Decidable" with no explanation got 0.

**Q26.4 [1 + 3].** Which search algorithm does AlphaGo use? Give two key differences from basic search algorithms like DFS and BFS.

*Solution.* **Monte Carlo Tree Search (MCTS)**. [1; only 0.5 for "Monte Carlo" without "Tree Search"]

1. **Random vs fixed order.** MCTS explores by random (probabilistic) simulations, whereas BFS and DFS expand nodes in a fixed, deterministic order: BFS layer by layer, DFS down one branch to a leaf. [1.5]
2. **Selective vs exhaustive.** MCTS uses the results of earlier simulations to grow the tree only towards promising moves, and can stop at any time with its best guess. BFS and DFS explore every branch, which costs $O(b^d)$ time (and $O(b^d)$ memory for BFS). That is hopeless for Go, with $b\approx250$ and $d\approx150$. [1]

Say *how* BFS and DFS traverse to earn the last 0.5. "MCTS is faster" with no reason earned only 0.5.

**Q26.5 [1 + 2 + 3].** Underfitting, with 10 training points, 7 test points, an underfitting function and a mathematical explanation.

*Solution.* Worked in full as [U2.1 on the Unit 2 page](unit2.html): $f(x) = x^2$, train on $x = 1..10$, the least-squares line $\hat f = 11x - 22$, training MSE 52.8 and test MSE 38.6 (high bias, similar on both), and refits on two halves that agree at $x = 5.5$ (low variance).

The key gave 1 mark each for: the bias calculation, the variance calculation (or bias on train and on test), and the explanation. A plot alone was capped at half marks.

## Quiz 1, 2025

**Q25.1 [3 + 3].** "Either John isn't stupid and he is lazy, or he's stupid. John is stupid. Therefore John isn't lazy." (Read "either X or Y" as X xor Y.) (a) Decide by truth table whether the argument is valid. (b) Decide using inference rules.

*Solution.* Let $S$ = John is stupid and $L$ = John is lazy. The premises are $A_1 = (\neg S\wedge L)\oplus S$ and $A_2 = S$. The conclusion is $C = \neg L$.

(a)

| $S$ | $L$ | $\neg S\wedge L$ | $A_1$ | $A_2$ | $C = \neg L$ |
|---|---|---|---|---|---|
| T | T | F | **T** | **T** | **F** |
| T | F | F | T | T | T |
| F | T | T | T | F | F |
| F | F | F | F | F | T |

In row 1 both premises are true and the conclusion is false. So the argument is **invalid**.

(b) From $A_2 = S$, the first disjunct $\neg S\wedge L$ is false (And-Elimination would give $\neg S$, contradicting $S$), so $A_1$ holds by its second part alone and says nothing about $L$. Nothing in the premises mentions $\neg L$ except inside a disjunct that is already false. Inference rules are **sound**, so they can only derive what is entailed. The assignment $S = $ T, $L = $ T makes every premise true and $\neg L$ false, so $\neg L$ is not entailed and **cannot be derived**. The argument is invalid.

**Q25.2 [6].** The same $S1\to S4$ proof as Q26.1.

**Q25.3 [6].** The same CNF conversion as Q26.2.

**Q25.4 [1 + 2].** What was AlphaGo developed for? Explain the AI problem it tackles and why it is hard.

*Solution.* AlphaGo was developed to play the board game **Go** at the level of top human professionals, which it did against Lee Sedol in 2016 and Ke Jie in 2017. [1]

Go is a two-player, perfect-information game, so the AI problem is game-tree search: choose the move that leads to a win against an opponent. [1] It is hard because the search space is astronomically large. There are about 250 legal moves per position and games run about 150 moves, so roughly $10^{170}$ legal positions, and brute-force search is impossible. Positions are also hard to evaluate, because there is no simple score like material in chess. AlphaGo addressed both with Monte Carlo Tree Search, guided by a policy network that suggests moves and a value network that evaluates positions. [1]

(A sample answer that said only "large number of computations, not solvable by brute force" got 2.5 of 3.)

**Q25.5 [9].** Derive $E[(y-\hat f(x))^2] = \text{Bias}[\hat f(x)]^2 + \text{Var}[\hat f(x)] + \sigma^2$ for $y = f(x) + \varepsilon$, with $E[\varepsilon] = 0$ and $\text{Var}(\varepsilon) = \sigma^2$.

*Solution.* See the step-by-step derivation on the [Unit 2 page](unit2.html). Write out the setup and the definitions of bias and variance, separate the noise (the cross term is 0 by independence and $E[\varepsilon] = 0$), add and subtract $E[\hat f]$ (the cross term is 0 because $E[\hat f - E\hat f] = 0$), and name the three terms.
