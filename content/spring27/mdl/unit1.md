# Unit 1: AI, logic and an overview of ML

Sources: Praveen's 2026 deck *ML Introduction*, the 2023 decks *ML Intro and Generalization* and *Data Science Overview* (Vikram Pudi), Pudi's *Propositional Logic* deck, 2026 Assignment 1, and AIMA chapters 1, 2 and 7.

## What AI is: rational agents

AIMA's working definition: AI is the study of **rational agents**. An **agent** perceives its environment through **sensors** and acts on it through **actuators**. Its behaviour is an **agent function** from the percept sequence (everything it has perceived so far) to an action.

A **rational agent** picks, for each percept sequence, the action expected to maximise its **performance measure**, given the percepts so far and whatever built-in knowledge it has. Rational means *expected* best, not omniscient: an agent that makes the best bet and loses was still rational.

A task is specified by **PEAS**: Performance measure, Environment, Actuators, Sensors. For example, a self-driving taxi has: performance = safe, fast, legal, comfortable trips; environment = roads, traffic, pedestrians; actuators = steering, accelerator, brake, horn; sensors = cameras, lidar, GPS, speedometer.

### Kinds of environment

| Property | One end | Other end |
|---|---|---|
| Observability | **Fully observable**: sensors see the whole relevant state (chess) | **Partially observable** (poker, driving) |
| Agents | **Single-agent** (crossword) | **Multi-agent**: competitive (chess) or cooperative (taxis avoiding collisions) |
| Determinism | **Deterministic**: next state fixed by state and action | **Stochastic**: outcomes have probabilities (dice, driving) |
| Episodes | **Episodic**: each decision independent (spotting defective parts) | **Sequential**: decisions affect later ones (chess) |
| Change | **Static**: world waits while agent thinks | **Dynamic** (driving); *semi-dynamic* if only the score changes with time (timed chess) |
| State and time | **Discrete** (chess) | **Continuous** (driving) |
| Knowledge | **Known**: the rules/outcomes are given | **Unknown**: agent must learn how the world works |

The hardest case is partially observable, multi-agent, stochastic, sequential, dynamic, continuous and unknown: that is real driving. Units 5 and 6 of this course are about the *stochastic* and *partially observable* cases (MDPs and POMDPs).

### Kinds of agent program

1. **Simple reflex**: condition–action rules on the current percept only.
2. **Model-based reflex**: keeps an internal state to handle partial observability.
3. **Goal-based**: chooses actions that reach a goal (search and planning, Unit 3).
4. **Utility-based**: chooses actions that maximise expected utility (Units 5 and 6).
5. **Learning agents**: any of the above, with a part that improves from experience (the ML part of the course).

## Knowledge-based agents

A **knowledge base (KB)** is a set of sentences in a formal **knowledge representation language**. The agent **TELL**s the KB what it perceives and **ASK**s it what to do. Answering an ASK means **inference**: deriving new sentences that follow from the KB.

A logic has three parts:

- **Syntax**: which sentences are well formed.
- **Semantics**: what a sentence means, i.e. in which **models** (possible worlds) it is true.
- **Proof theory**: rules for deriving conclusions.

Why a formal language and not English? English is ambiguous ("the boy saw a girl with a telescope"), and formal languages remove hidden assumptions and make reasoning mechanical.

**Validity is about form, not truth.** "All humans have 4 eyes; Kishore is human; so Kishore has 4 eyes" is a *valid* argument with a false premise. "All humans have 2 eyes; Kishore has 2 eyes; so Kishore is human" is *invalid*, even though every statement may be true.

## Propositional logic

### Syntax

Atomic sentences are propositional symbols $P, Q, R, \dots$ (each true or false). Complex sentences use the connectives

$$\neg \text{ (not)},\quad \wedge \text{ (and)},\quad \vee \text{ (or)},\quad \to \text{ (implies)},\quad \leftrightarrow \text{ (iff)}.$$

**Precedence**, highest first: $\neg, \wedge, \vee, \to, \leftrightarrow$. Pudi's slides take binary operators as left-associative, so $P\to Q\to R$ means $(P\to Q)\to R$. When in doubt, use brackets. ($\vee$ is associative, so $(P\vee Q)\vee R = P\vee(Q\vee R)$; $\to$ is not: $(P\to Q)\to R \ne P\to(Q\to R)$, try $P = Q = R = $ false.)

Translating English (from the slides), with $D$ = "the lectures are dull", $R$ = "the text is readable", $P$ = "Kishore will pass":

- "if the lectures are dull, then the text is not readable": $D\to\neg R$
- "the lectures are dull iff the text is readable": $D\leftrightarrow R$
- "if the lectures are dull, then if the text is not readable, Kishore will not pass": $D\to(\neg R\to\neg P)$

### Semantics: truth tables

| $P$ | $Q$ | $\neg P$ | $P\wedge Q$ | $P\vee Q$ | $P\to Q$ | $P\leftrightarrow Q$ |
|---|---|---|---|---|---|---|
| T | T | F | T | T | T | T |
| T | F | F | F | T | **F** | F |
| F | T | T | F | T | T | F |
| F | F | T | F | F | T | T |

**Material implication**: $P\to Q$ is false only when $P$ is true and $Q$ is false. If $P\to Q$ holds, $P$ is **sufficient** for $Q$ and $Q$ is **necessary** for $P$.

A table for $n$ symbols has $2^n$ rows.

### Validity, satisfiability, entailment

- **Valid** (a **tautology**): true in every row. Example: $P\vee\neg P$.
- **Satisfiable**: true in at least one row.
- **Unsatisfiable** (a contradiction): true in no row. Example: $P\wedge\neg P$.

$\alpha$ is valid iff $\neg\alpha$ is unsatisfiable.

**Entailment**: $S \models \alpha$ (the slides write $S\Rightarrow\alpha$) when $\alpha$ is true in **every row where all sentences of $S$ are true**. To check it by truth table: find the rows where every premise is true, and check the conclusion in each. One such row with a false conclusion is a counterexample, and the argument is invalid.

$$\boxed{S \models \alpha \iff (S_1\wedge\dots\wedge S_k)\to\alpha \text{ is valid} \iff S\cup\{\neg\alpha\} \text{ is unsatisfiable}}$$

A tautology is the special case $S = \emptyset$.

### Useful equivalences

| Name | Equivalence |
|---|---|
| Implication | $P\to Q \equiv \neg P\vee Q$ |
| Contrapositive | $P\to Q \equiv \neg Q\to\neg P$ |
| Biconditional | $P\leftrightarrow Q \equiv (P\to Q)\wedge(Q\to P)$ |
| De Morgan | $\neg(P\wedge Q)\equiv\neg P\vee\neg Q$, $\quad\neg(P\vee Q)\equiv\neg P\wedge\neg Q$ |
| Double negation | $\neg\neg P\equiv P$ |
| Distributivity | $P\vee(Q\wedge R)\equiv(P\vee Q)\wedge(P\vee R)$, $\quad P\wedge(Q\vee R)\equiv(P\wedge Q)\vee(P\wedge R)$ |
| Exportation | $(P\wedge Q)\to R \equiv P\to(Q\to R)$ |

### Proofs with inference rules

A **formal proof** of a conclusion from premises is a numbered list of lines, each of which is a premise or follows from earlier lines by an inference rule. The last line is the conclusion. **Write the rule and the line numbers on every line**: the key gives marks per line.

The nine rules on the slides:

| # | Rule | Form |
|---|---|---|
| 1 | Modus Ponens (MP) | $P,\ P\to Q \ \vdash\ Q$ |
| 2 | Modus Tollens (MT) | $P\to Q,\ \neg Q\ \vdash\ \neg P$ |
| 3 | Hypothetical Syllogism (HS) | $P\to Q,\ Q\to R\ \vdash\ P\to R$ |
| 4 | And-Elimination | $P_1\wedge\dots\wedge P_n\ \vdash\ P_i$ |
| 5 | And-Introduction | $P_1,\dots,P_n\ \vdash\ P_1\wedge\dots\wedge P_n$ |
| 6 | Or-Introduction | $P_i\ \vdash\ P_1\vee\dots\vee P_n$ |
| 7 | Double-Negation Elimination | $\neg\neg P\ \vdash\ P$ |
| 8 | Unit Resolution | $P\vee Q,\ \neg Q\ \vdash\ P$ |
| 9 | Resolution | $P\vee Q,\ \neg Q\vee R\ \vdash\ P\vee R$ |

You may also replace any sub-formula by an equivalent one (the table above), and use **conditional proof**: to prove $A\to B$, assume $A$, derive $B$, then conclude $A\to B$. The Quiz 1 question needs it.

**Example from the slides.** Premises: (1) $A\vee(B\to D)$, (2) $\neg C\to(D\to E)$, (3) $A\to C$, (4) $\neg C$. Prove $B\to E$.

5. $\neg A$ — 3, 4, MT
6. $B\to D$ — 1, 5, Unit Resolution
7. $D\to E$ — 2, 4, MP
8. $B\to E$ — 6, 7, HS

### Soundness, completeness, decidability

- A proof system is **sound** if everything it proves is entailed: it never derives a false conclusion from true premises.
- It is **complete** if it can prove everything that is entailed.
- A logic is **decidable** if there is a mechanical procedure (a program) that always **terminates** and correctly says whether a given consequence holds.

**Propositional (zeroth-order) logic is decidable.** A consequence mentions finitely many symbols, say $n$. Its truth table has $2^n$ rows, so checking every row is a finite procedure that always stops with the right answer. It is exponential, but it always terminates. (First-order logic, with quantifiers over infinite domains, is only *semi*-decidable: no table to enumerate.)

### Normal forms

- A **literal** is a symbol or its negation: $P$, $\neg Q$.
- A **clause** is a disjunction of literals: $P\vee\neg Q\vee R$.
- **CNF** (conjunctive normal form): an AND of clauses, e.g. $(P\vee Q\vee\neg R)\wedge(\neg S\vee\neg R)$.
- **DNF** (disjunctive normal form): an OR of ANDs of literals, e.g. $(P\wedge Q\wedge\neg R)\vee(\neg S\wedge\neg R)$.

Every formula has a CNF and a DNF.

**Conversion to CNF**, in this order:

1. Remove $\leftrightarrow$: $P\leftrightarrow Q \Rightarrow (P\to Q)\wedge(Q\to P)$.
2. Remove $\to$: $P\to Q\Rightarrow\neg P\vee Q$.
3. Push $\neg$ inwards with De Morgan.
4. Remove double negations.
5. Distribute $\vee$ over $\wedge$: $(P\wedge Q)\vee R\Rightarrow(P\vee R)\wedge(Q\vee R)$.

### Resolution refutation

Resolution is one rule that is complete for refutation, and it is what Prolog runs on. To show $S\models\alpha$:

1. Add $\neg\alpha$ to $S$.
2. Convert everything to CNF and list the clauses.
3. Resolve pairs of clauses with a complementary literal, adding the resolvent.
4. If the **empty clause** $\square$ appears, $S\cup\{\neg\alpha\}$ is unsatisfiable, so $S\models\alpha$. If nothing new can be derived, $S\not\models\alpha$.

**Example.** "If I study I get good grades. If I don't study I enjoy myself. So I get good grades or enjoy myself." Clauses: $\neg S\vee G$, $S\vee E$, and the negated goal $\neg(G\vee E)$, which gives $\neg G$ and $\neg E$. Resolve $\neg S\vee G$ with $\neg G$: $\neg S$. Resolve $S\vee E$ with $\neg E$: $S$. Resolve $S$ with $\neg S$: $\square$. So the argument is valid.

## What machine learning is

ML is the study of algorithms and statistical models that perform a task **without explicit instructions**, relying on patterns and inference from **training data** instead.

**Why learn instead of hand-coding rules?** From the slides:

- there are too many patterns for one activity to write down;
- events change over time (the rules would go stale);
- data is growing exponentially and is cheap to store;
- data comes in many formats (text, audio, video).

### The three kinds of learning

| Kind | Data | Goal | Examples from the slides |
|---|---|---|---|
| **Supervised** | inputs **and** desired outputs | learn the input → output map | classification (spam or not), regression (a price) |
| **Unsupervised** | inputs only | find structure | clustering customers, plant/animal taxonomies, earthquake epicentres, weblog access patterns |
| **Reinforcement** | rewards from acting in an environment | a policy maximising cumulative reward | self-driving, game playing |

Notation for supervised learning: an example is $\mathbf{x} = (x_1,\dots,x_d)$, a vector of $d$ **features**, with a **label** $y$.

- **Classification**: $y\in\{1,\dots,K\}$; **binary** when $K = 2$, **multi-class** when $K > 2$.
- **Regression**: $y\in\mathbb{R}$.

### AlphaGo and friends

- **AlphaGo** (DeepMind) was built to play the board game **Go**. In 2016 it became the first program to beat a 9-dan professional (Lee Sedol), and in 2017 it beat the world number 1, Ke Jie.
- **Why Go is hard.** Each position has about 250 legal moves and a game lasts about 150 moves, so the game tree has around $250^{150}\approx10^{360}$ nodes (about $10^{170}$ legal positions). That is far too many to search by brute force. And a position is hard to evaluate: unlike chess, there is no simple material count.
- **How it works.** AlphaGo uses **Monte Carlo Tree Search (MCTS)**, guided by deep neural networks learned first from human expert games and then from self-play. A **policy network** suggests promising moves and a **value network** estimates who is winning.
- **AlphaGo Zero** learned with no human data and beat AlphaGo 100–0. **AlphaZero** generalised it, learning chess in about 4 hours. **MuZero** (2019) plays without even being told the rules.
- **AlphaFold** solved protein structure prediction, which earned Hassabis and Jumper the 2024 Chemistry Nobel. Hopfield and Hinton won the 2024 Physics Nobel for neural networks, and Barto and Sutton won the 2024 Turing Award for reinforcement learning.

### MCTS vs BFS and DFS (a 2026 Quiz 1 question)

Each MCTS iteration has four steps:

1. **Selection**: from the root, follow children that balance high average reward against few visits (UCB1/UCT: pick the child maximising $\bar X_j + c\sqrt{\ln N/n_j}$).
2. **Expansion**: add one new child node.
3. **Simulation (rollout)**: play random moves (or moves from a fast policy) to the end of the game.
4. **Backpropagation**: send the result back up the path, updating visit counts and win rates.

After a budget of iterations, play the most visited move at the root.

The differences that earned marks in the 2026 key:

| | BFS / DFS | MCTS |
|---|---|---|
| Order of exploration | **fixed and deterministic**: BFS layer by layer, DFS one branch down to a leaf | **randomised/probabilistic**: random rollouts |
| Coverage | **exhaustive**: every node, until the goal is found | **selective**: grows the tree towards moves that look good, guided by earlier simulations |
| Node evaluation | needs a goal test (or a full game tree) | estimates a node's value by the average result of rollouts |
| Cost | time $O(b^d)$; BFS also needs $O(b^d)$ memory | **anytime**: stop at any budget and take the best move so far; cost grows with iterations, not $b^d$ |

## Data science and data mining

**Data mining** is the automated extraction of interesting patterns from large databases. The **data science pipeline** goes from raw data, through processing and modelling, to insights and decisions. The three main kinds of pattern are:

- **Associations**: coffee buyers usually also buy sugar.
- **Clustering**: segments of customers that need different promotions.
- **Classification**: which customers are likely to stay loyal.

### Association rules

Take a database $D$ of transactions. Pudi's example:

| TID | Items |
|---|---|
| 1 | Tomato, Potato, Onion |
| 2 | Tomato, Potato, Brinjal, Pumpkin |
| 3 | Tomato, Potato, Onion, Chilly |
| 4 | Lemon, Tamarind |

$$\boxed{\text{support}(X) = \frac{|\{t\in D : X\subseteq t\}|}{|D|},\qquad \text{confidence}(X\Rightarrow Y) = \frac{\text{support}(X\cup Y)}{\text{support}(X)}}$$

For the rule Tomato, Potato $\Rightarrow$ Onion: support $= 2/4 = 50\%$, and confidence $= (2/4)/(3/4) = 66.7\%$.

**The problem:** find every rule with support $\ge$ minsup and confidence $\ge$ minconf. The hard part is finding the **frequent itemsets**. Once you have those, the rules follow by splitting each one.

### The Apriori algorithm

**Apriori property:** every subset of a frequent itemset is frequent. Equivalently, if any subset is infrequent, the set can't be frequent, so it can be pruned without counting it.

```
Apriori(DB, minsup):
  C = all 1-itemsets
  while C is not empty:
    scan DB and count each candidate in C
    F = candidates with count >= minsup * |DB|;  output F
    C = AprioriGen(F)

AprioriGen(F):           # candidates of size k+1 from frequent sets of size k
  for each pair X, Y in F that agree on all but their last item:
    Z = X ∪ Y
    if some k-subset of Z is not in F: prune Z
    else add Z to the candidates
```

**Worked run** on the table above, minsup = 50% (count $\ge 2$):

- $C_1$ counts: Tomato 3, Potato 3, Onion 2, all others 1. So $F_1 = \{T\}, \{P\}, \{O\}$.
- $C_2 = \{TP, TO, PO\}$ with counts 3, 2, 2, so $F_2 = \{TP, TO, PO\}$.
- $C_3 = \{TPO\}$: its subsets TP, TO, PO are all in $F_2$, so it isn't pruned. Count 2, so $F_3 = \{TPO\}$.
- $C_4 = \emptyset$. Stop.

Rules from TPO: $TP\Rightarrow O$ (conf 2/3), $TO\Rightarrow P$ (2/2 = 100%), $PO\Rightarrow T$ (100%), $T\Rightarrow PO$ (2/3), and so on.

Other kinds of rules mentioned in the slides: hierarchical (a Reynolds pen $\Rightarrow$ pencils), quantitative (Age 30–39, Married $\Rightarrow$ 2 cars), cyclic (Sunday $\Rightarrow$ vegetables), constrained, and sequential (Star Wars, Empire Strikes Back $\Rightarrow$ Return of the Jedi).

### Clustering basics

**Clustering** groups unlabelled points so that points in the same cluster are similar to each other and different from other clusters. It is unsupervised.

- **Hard clustering**: each point belongs to exactly one cluster (k-means).
- **Soft (fuzzy) clustering**: each point has a degree or probability of belonging to every cluster (Gaussian mixtures).

Applications: customer segmentation, document grouping, image segmentation, finding dangerous earthquake zones. (2026 Assignment 3 was k-means, so it gets its own section with Unit 7.)

## Worked problems: Unit 1

**U1.1 (2026 A1 Q1).** Use a truth table to decide whether $(p\to\neg q)\vee(\neg p\to q)$ is a tautology.

*Solution.*

| $p$ | $q$ | $p\to\neg q$ | $\neg p\to q$ | result |
|---|---|---|---|---|
| T | T | F | T | T |
| T | F | T | T | T |
| F | T | T | T | T |
| F | F | T | F | T |

It is true in all four rows, so it is a **tautology**. (Algebraically: $(\neg p\vee\neg q)\vee(p\vee q)$ contains $p\vee\neg p$.)

**U1.2 (2026 A1 Q2).** Let $\psi = (q\vee\neg p)\to(q\vee p)$ and $\varphi = q$. (a) Show $\varphi\models\psi$ by truth table. (b) Show it with inference rules.

*Solution.* (a) The rows where $\varphi$ is true are $q = $ T, for both values of $p$. In both, $q\vee p$ is true, so $\psi$ (an implication with a true consequent) is true. So $\varphi\models\psi$.

(b)
1. $q$ — premise
2. $q\vee p$ — 1, Or-Introduction
3. $\neg(q\vee\neg p)\vee(q\vee p)$ — 2, Or-Introduction
4. $(q\vee\neg p)\to(q\vee p)$ — 3, Implication equivalence ($\neg A\vee B\equiv A\to B$)

**U1.3 (2026 A1 Q4).** Convert $(\neg p\to q)\to r$ to CNF and DNF.

*Solution.*
$$(\neg p\to q)\to r \equiv \neg(\neg\neg p\vee q)\vee r \equiv \neg(p\vee q)\vee r \equiv (\neg p\wedge\neg q)\vee r.$$
That is already **DNF**: $(\neg p\wedge\neg q)\vee r$. Distributing $\vee r$ gives the **CNF**: $(\neg p\vee r)\wedge(\neg q\vee r)$.

**U1.4 (2026 A1 Q3).** $x_{ijk}$ is true iff cell $(i, j)$ of a $9\times9$ grid holds $k$. Write axioms for a valid Sudoku solution.

*Solution.* With $i, j, k$ ranging over $1..9$:

1. Every cell holds a number: $\bigwedge_{i,j}\bigvee_{k} x_{ijk}$.
2. No cell holds two numbers: $\bigwedge_{i,j}\bigwedge_{k<k'}(\neg x_{ijk}\vee\neg x_{ijk'})$.
3. Every row contains every number: $\bigwedge_{i,k}\bigvee_{j} x_{ijk}$.
4. Every column contains every number: $\bigwedge_{j,k}\bigvee_{i} x_{ijk}$.
5. Every $3\times3$ box contains every number: $\bigwedge_{r,s=0}^{2}\bigwedge_{k}\bigvee_{a=1}^{3}\bigvee_{b=1}^{3} x_{3r+a,\,3s+b,\,k}$.

Since there are 9 cells and 9 numbers in each row, (3) together with (2) means each number appears exactly once per row (similarly for columns and boxes). All five are already in CNF.

**U1.5 (2026 A1 Q5).** "All horses are the same colour" by induction: true for $n = 1$; if any $k$ horses are the same colour, take $k+1$ horses: horses $1..k$ match, horses $2..k+1$ match, and horses $2..k$ are in both groups, so all $k+1$ match. Valid or fallacy?

*Solution.* **Fallacy.** The inductive step needs the two groups to overlap, i.e. horses $2..k$ must be non-empty, which needs $k\ge2$. From $k = 1$ to $k+1 = 2$, the groups $\{1\}$ and $\{2\}$ share no horse, so nothing links their colours. The chain breaks at the first step, so the conclusion is not a tautology. Each step "$P(k)\to P(k+1)$" is not valid for every $k$.

**U1.6 (slides exercise).** "If it rains, Raju carries an umbrella. Raju is carrying an umbrella. Therefore it will rain." Valid?

*Solution.* $R\to U,\ U\ \models\ R$? Look at the row $R = $ F, $U = $ T: both premises are true and the conclusion is false. So it is **invalid**: this is the fallacy of *affirming the consequent*.

**U1.7 (slides exercise).** Prove: $C\to N$, $N\to I$, $I\to S$, $(C\to S)\to(N\to C)$, $\neg C$ $\vdash$ $\neg N$.

*Solution.*
6. $C\to I$ — 1, 2, HS
7. $C\to S$ — 6, 3, HS
8. $N\to C$ — 7, 4, MP
9. $\neg N$ — 8, 5, MT

**U1.8 (2023 Data Science deck).** In the four-transaction table, find support and confidence of Potato $\Rightarrow$ Tomato and of Onion $\Rightarrow$ Tomato, Potato.

*Solution.* Potato is in 3 transactions, all of which also have Tomato: support $= 3/4 = 75\%$, confidence $= 3/3 = 100\%$. Onion is in 2 transactions, both with Tomato and Potato: support $= 2/4 = 50\%$, confidence $= 2/2 = 100\%$.
