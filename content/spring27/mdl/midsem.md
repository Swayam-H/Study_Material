# Midsem papers (2025 and 2026), solved

Both midsems examined **Units 1 and 2 only**: propositional logic, Apriori and association rules, AlphaFold, feature engineering, cross-validation, regularization and bias–variance. There was no search on either paper. Sit one as a timed paper (the 2026 paper is worth about 70 marks) before reading the solutions.

Marking notes come from the photos of the 2026 key on the board. Where a question was hard to read in the scan, or the official answer isn't known, the solution says so.

## Midsem 2026

**M26.1 [1 + 1].** "Alice works in Hyderabad during the week (Mon to Fri) and she stays with her parents in Karimnagar on weekends (Sat–Sun). Therefore, Alice spends her time either in Hyderabad or in Karimnagar." (a) Valid or fallacy? (b) If valid, which form: Modus Ponens, Modus Tollens, Hypothetical Syllogism, Resolution, or none of these?

*Solution.* Let $H$ = "Alice is in Hyderabad on weekdays" and $K$ = "Alice is in Karimnagar on weekends". The premises are $H$ and $K$, and the conclusion is $H\vee K$.

(a) **Valid**: whenever $H$ is true, $H\vee K$ is true.

(b) **None of these.** The conclusion follows by Or-Introduction (also called *addition*), which isn't one of the four listed forms. (The 2025 version used Erin in Europe and the US; a student who answered "Resolution" got 1 of 2, so check this one with the instructors.)

**M26.2 [1 + 2].** "If a person is a programmer, they know how to debug code. If a person is a designer, they do not debug code. Y is a designer. Therefore Y is not a programmer." (a) Translate into propositional logic using implications. (b) Is it valid?

*Solution.* (a) With $P$ = Y is a programmer, $D$ = Y debugs code and $G$ = Y is a designer: premises $P\to D$, $G\to\neg D$, $G$; conclusion $\neg P$.

(b) **Valid.**

1. $G\to\neg D$ — premise
2. $G$ — premise
3. $\neg D$ — 1, 2, Modus Ponens
4. $P\to D$ — premise
5. $\neg P$ — 4, 3, Modus Tollens

**M26.3 [2 + 2].** By truth table, is each a tautology? $S_1: ((p\to q)\wedge p)\to q$ and $S_2: q\to(p\to(p\wedge q))$.

*Solution.*

| $p$ | $q$ | $p\to q$ | $(p\to q)\wedge p$ | $S_1$ | $p\wedge q$ | $p\to(p\wedge q)$ | $S_2$ |
|---|---|---|---|---|---|---|---|
| T | T | T | T | T | T | T | T |
| T | F | F | F | T | F | F | T |
| F | T | T | F | T | F | T | T |
| F | F | T | F | T | F | T | T |

**Both are tautologies.** $S_1$ is Modus Ponens written as a single formula. In $S_2$, when $q$ is true, $p\to(p\wedge q)$ reduces to $p\to p$; when $q$ is false, the implication is vacuously true.

**M26.4 [4].** By truth table, which of these are equivalent to $(\neg p)\to q$? I. $p\to q$, II. $q\to\neg p$, III. $(\neg q)\vee\neg p$, IV. $p\wedge\neg q$.

*Solution.* $(\neg p)\to q\equiv p\vee q$.

| $p$ | $q$ | $p\vee q$ | I $p\to q$ | II $q\to\neg p$ | III $\neg q\vee\neg p$ | IV $p\wedge\neg q$ |
|---|---|---|---|---|---|---|
| T | T | T | T | F | F | F |
| T | F | T | F | T | T | T |
| F | T | T | T | T | T | F |
| F | F | F | T | T | T | F |

Compare each column with $p\vee q$ (T, T, T, F):

- I differs in rows 2 and 4.
- II and III differ in rows 1 and 4.
- IV differs in rows 1 and 3.

**None of the four is equivalent.** For each, name a row where it differs.

**M26.5 [1 + 2].** For a rule $X\to Y$: (a) write $\text{Lift}(X\to Y)$ using support and confidence; (b) show that $\text{Lift}(X\to Y) = \text{Lift}(Y\to X)$.

*Solution.* (a) With empirical probabilities $P(X) = \text{supp}(X)$, $\text{conf}(X\to Y) = \text{supp}(X\cup Y)/\text{supp}(X) = P(Y\mid X)$:
$$\boxed{\text{Lift}(X\to Y) = \frac{\text{conf}(X\to Y)}{\text{supp}(Y)} = \frac{\text{supp}(X\cup Y)}{\text{supp}(X)\,\text{supp}(Y)}}$$

(b)
$$\text{Lift}(X\to Y) = \frac{\text{supp}(X\cup Y)}{\text{supp}(X)}\cdot\frac{1}{\text{supp}(Y)} = \frac{\text{supp}(X\cup Y)}{\text{supp}(X)\,\text{supp}(Y)} = \frac{\text{supp}(Y\cup X)}{\text{supp}(Y)}\cdot\frac{1}{\text{supp}(X)} = \frac{\text{conf}(Y\to X)}{\text{supp}(X)} = \text{Lift}(Y\to X),$$
because $X\cup Y = Y\cup X$ and multiplication commutes. In probability terms, $\text{Lift} = \frac{P(X,Y)}{P(X)P(Y)}$, which is symmetric. Lift $> 1$ means $X$ and $Y$ occur together more often than if they were independent.

**M26.6 [3 + 1].** Apriori with minimum support 2 on: T1 {1,2,3}, T2 {1,3,4}, T3 {2,3,4}, T4 {1,2,4}, T5 {1,2,3,4}. (a) Show the frequent 1-, 2- and 3-itemsets with generate and prune. (b) List all frequent itemsets with counts.

*Solution.* (a)

- $C_1$: {1} 4, {2} 4, {3} 4, {4} 4. All frequent, so $F_1 = \{1\},\{2\},\{3\},\{4\}$.
- $C_2$ (join $F_1$; nothing to prune): {1,2} 3, {1,3} 3, {1,4} 3, {2,3} 3, {2,4} 3, {3,4} 3. All frequent.
- $C_3$ (join pairs sharing their first item): {1,2,3}, {1,2,4}, {1,3,4}, {2,3,4}. Every 2-subset is in $F_2$, so none are pruned. Counts: 2, 2, 2, 2. All frequent.
- $C_4$ = {1,2,3,4} (all 3-subsets frequent, so not pruned). Count 1 (only T5), so **not frequent**. Stop.

(b) 14 frequent itemsets: {1}:4, {2}:4, {3}:4, {4}:4; {1,2}:3, {1,3}:3, {1,4}:3, {2,3}:3, {2,4}:3, {3,4}:3; {1,2,3}:2, {1,2,4}:2, {1,3,4}:2, {2,3,4}:2.

**M26.7.** (a) [2 + 1] What is Levinthal's paradox, and how does AlphaFold help? (b) [1 + 2] Name two feature-selection methods, with 3–4 lines each. (c) [1.5 + 1.5] What is the goal of a power transformation? Give a diagram with a description. (d) [1 + 2] What is dimensionality reduction, and how does it reduce overfitting?

*Solution.* (a) A protein could fold into an astronomical number of shapes: Levinthal estimated about $10^{300}$ conformations. Trying them one by one would take longer than the age of the universe [1], yet real proteins fold in milliseconds [1]. That is the paradox. AlphaFold learns patterns from known structures, using deep learning on sequence and physical/evolutionary data, and predicts the folded structure directly, which narrows the search space enormously [1].

(b) Any two of these three ([0.5] for each name, [1] for each description):

- **Filter methods** score each feature independently of any model, using a statistic such as correlation with the target, chi-squared or mutual information, and keep the top $k$. They are fast but ignore interactions between features.
- **Wrapper methods** search over feature subsets and score each subset by training a model on it. Examples are forward selection, backward elimination and **Recursive Feature Elimination** (fit, drop the weakest feature, repeat). They are accurate but expensive.
- **Embedded methods** do selection as part of training. **L1 (lasso)** regularization drives some weights to exactly zero, and decision trees rank features by importance.

(c) A **power transformation** ($x\mapsto x^\lambda$ or $\log x$, chosen automatically by Box–Cox or Yeo–Johnson) makes a **skewed** feature closer to **normal (Gaussian)** and stabilizes its variance [1.5], which helps models that assume normality or linearity. *Diagram:* draw a right-skewed histogram with a long tail to the right, an arrow labelled "log / Box–Cox", then a symmetric bell curve [1.5]. The key gave 1 mark for "skewed to normal" and 0.5 for showing the change in distribution.

(d) **Dimensionality reduction** maps data from $d$ features to $k < d$ new features that keep most of the information. **PCA**, for example, projects onto the $k$ directions of largest variance [1]. It reduces overfitting because a model on $k$ inputs has fewer parameters, so less variance, and because the dropped low-variance directions are often mostly noise. It also eases the curse of dimensionality: with fewer dimensions, the same data covers the space more densely [2].

**M26.8.** (a) [2] What is supervised learning, and how does it differ from unsupervised? (b) [2] Give two methods for each. (c) [4] Does MSE apply to both? If not, how would a method that falls under that model learn?

*Solution.* (a) **Supervised** learning trains on inputs paired with their correct outputs (labels) and learns to predict the output for new inputs [1]. **Unsupervised** learning has inputs only and finds structure in them, such as groups or low-dimensional patterns, with no right answer to compare against [1].

(b) Supervised: linear regression, logistic regression, decision trees, $k$-NN, SVMs. Unsupervised: $k$-means, hierarchical clustering, PCA, Apriori. [0.5 per example]

(c) **Supervised: yes** [0.5]. There is a target $y$ for each $x$, so $\text{MSE} = \frac1n\sum(y_i-\hat y_i)^2$ can be computed and minimized (for regression) [1].

**Unsupervised: no** [0.5]. There is no $y$, so there is no prediction error to measure [1]. Instead, unsupervised methods optimise an internal objective. $k$-means minimizes the within-cluster sum of squared distances to the centroids, $\sum_i\lVert x_i-\mu_{c(i)}\rVert^2$. That looks like an MSE, but it is measured against centroids the algorithm chose itself, not against true answers. PCA minimizes reconstruction error, and Apriori counts support [1].

**M26.9.** You meant to train a model to sort in **ascending** order, but your program sorts in **descending** order. Test vectors: ⟨8,4,9,1,2⟩, ⟨4,3,7,2,9⟩, ⟨1,6,3,9,7⟩, ⟨8,5,3,6,9⟩. (a) [2 + 2] Assuming the model is accurate for descending order, compute its bias and variance. (b) [2 + 2] What are the bias and variance if the order actually needed is descending? (c) [4] Gaussian noise with mean 0 and variance 2 is added to the vectors. What is the MSE if the needed order is descending?

*Solution.* (a) Treat each output position as a prediction. The truth $f$ is the ascending sort and the model's output $\hat f$ is the descending sort. Position by position, $\hat f - f$ is:

| Vector | Ascending (truth) | Descending (output) | $\hat f - f$ |
|---|---|---|---|
| ⟨8,4,9,1,2⟩ | 1,2,4,8,9 | 9,8,4,2,1 | 8, 6, 0, −6, −8 |
| ⟨4,3,7,2,9⟩ | 2,3,4,7,9 | 9,7,4,3,2 | 7, 4, 0, −4, −7 |
| ⟨1,6,3,9,7⟩ | 1,3,6,7,9 | 9,7,6,3,1 | 8, 4, 0, −4, −8 |
| ⟨8,5,3,6,9⟩ | 3,5,6,8,9 | 9,8,6,5,3 | 6, 3, 0, −3, −6 |

$\text{Bias} = E[\hat f - f]$ per position, averaged over the four vectors [0.5 for the formula, 0.5 for the calculation]:

$$\text{Bias} = \big(7.25,\ 4.25,\ 0,\ -4.25,\ -7.25\big)$$

[1 for the answer]. The middle position is unbiased, and the ends are badly wrong.

**Variance = 0.** The program is **deterministic**: the same input always gives the same output, so there is no spread of predictions around their mean for a given input [1 for the reason]. The key gave **no marks** for computing the spread of values across data points and calling it variance.

(b) If descending is what's needed, the model is exactly right. **Bias = 0** (accurate model, reason [1]), and **variance = 0** (deterministic, same reason as (a)).

(c) $\text{MSE} = \text{Bias}^2 + \text{Var} + \sigma^2$ [1] $= 0 + 0 + 2$ (substitution [1]) $= \mathbf{2}$ [2]. The noise is irreducible: even a perfect model sees the noisy values and pays $\sigma^2$.

**M26.10.** Training and validation MSE at each step $X$:

| Step | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Train | 18.0 | 14.5 | 11.0 | 8.7 | 7.0 | 6.0 | 5.3 | 4.8 | 4.2 | 3.9 | 3.6 |
| Validation | 20.0 | 15.8 | 12.4 | 9.8 | 8.5 | 8.0 | 7.8 | **7.7** | 7.9 | 8.2 | 8.6 |

(a) [2] Which step gives the best model? (b) [2] Can you compute the model's bias? (c) [2] What is the final validation MSE of the selected model? (d) [2] Why does training MSE keep falling while validation MSE rises?

*Solution.* (a) **Step 8** [1]: it has the minimum validation error, 7.7 [1]. Choose models on validation error, not training error.

(b) **No** [0.5]. $\text{MSE} = \text{Bias}^2 + \text{Var} + \sigma^2$, and we only see the total. Separating bias needs the variance (several models trained on different training sets) and the noise level $\sigma^2$, and neither is given [1.5].

(c) **7.7** [1]. Early stopping keeps the step-8 model, and its validation MSE is the reported value [1].

(d) After step 8 the model is **overfitting** [1]. Extra steps keep fitting the training set more closely, including its noise, so training error keeps falling. But the fitted noise isn't present in new data, so validation error rises. Bias keeps dropping while variance grows: the right side of the U-curve [1].

## Midsem 2025

**M25.1 [1 + 1].** "Erin spends the summer in Europe but she spends the school year (fall, winter and spring) in the United States to go to school. Therefore, Erin spends the year in Europe or in the United States." Valid or fallacy, and which form (MP, MT, Resolution, HS, none)?

*Solution.* The same shape as M26.1: from $E$ (summer in Europe) and $U$ (school year in the US), conclude $E\vee U$. It is **valid** by And-Elimination and then Or-Introduction (addition), so the form is **none of these**. (The marked script answered "Resolution" and got 1 of 2.)

**M25.2 [3].** "If a person is a wizard, they can do magic. If a person is a muggle, they cannot do magic. X is a muggle. Hence X is not a wizard." Valid?

*Solution.* $W\to M$, $U\to\neg M$, $U$ $\vdash\neg W$:

1. $\neg M$ — from $U\to\neg M$ and $U$, by Modus Ponens
2. $\neg W$ — from $W\to M$ and $\neg M$, by Modus Tollens

**Valid.** It is the same structure as M26.2.

**M25.3 [2 + 2].** By truth table, is each a tautology? $S_1: (\neg p\wedge(p\vee q))\to q$ and $S_2: q\to(\neg p\wedge(p\vee q))$.

*Solution.*

| $p$ | $q$ | $\neg p\wedge(p\vee q)$ | $S_1$ | $S_2$ |
|---|---|---|---|---|
| T | T | F | T | **F** |
| T | F | F | T | T |
| F | T | T | T | T |
| F | F | F | T | T |

$S_1$ is a **tautology** (it is the disjunctive syllogism). $S_2$ is **not**: it is false at $p = q = $ T.

**M25.4 [4].** By truth table, which are equivalent to $(\neg p)\to(\neg q)$? I. $p\to q$, II. $q\to p$, III. $(\neg q)\vee p$, IV. $(\neg p)\vee q$.

*Solution.* $(\neg p)\to(\neg q)\equiv p\vee\neg q$, which is T, T, F, T over the rows TT, TF, FT, FF.

| $p$ | $q$ | target | I $p\to q$ | II $q\to p$ | III $\neg q\vee p$ | IV $\neg p\vee q$ |
|---|---|---|---|---|---|---|
| T | T | T | T | T | T | T |
| T | F | T | F | T | T | F |
| F | T | F | T | F | F | T |
| F | F | T | T | T | T | T |

**II and III are equivalent** (identical columns). I and IV (which are the same formula) are not: they differ in rows 2 and 3. Note that II is the contrapositive of the target.

**M25.5 [2].** Prove $\text{Lift}(X\to Y) = \text{Lift}(Y\to X)$ using the empirical-probability definitions.

*Solution.* See M26.5(b).

**M25.6 [5].** Apriori with threshold 2 on: 1 {1,2,3}, 2 {2,3,4}, 3 {4,5}, 4 {1,2,4}, 5 {1,2,3,5}, 6 {1,2,3,4}. Write down all frequent itemsets.

*Solution.*

- $C_1$: {1} 4, {2} 5, {3} 4, {4} 4, {5} 2. All frequent.
- $C_2$: {1,2} 4, {1,3} 3, {1,4} 2, {1,5} 1, {2,3} 4, {2,4} 3, {2,5} 1, {3,4} 2, {3,5} 1, {4,5} 1. So $F_2$ = {1,2}, {1,3}, {1,4}, {2,3}, {2,4}, {3,4}. Every pair containing 5 is infrequent.
- $C_3$ (from $F_2$; no candidate contains 5, because {x,5} pairs aren't frequent): {1,2,3} 3, {1,2,4} 2, {1,3,4} 1, {2,3,4} 2. So $F_3$ = {1,2,3}, {1,2,4}, {2,3,4}.
- $C_4$: joining {1,2,3} and {1,2,4} gives {1,2,3,4}, but its subset {1,3,4} is not in $F_3$, so it is **pruned** without counting. Stop.

Frequent itemsets: {1}:4, {2}:5, {3}:4, {4}:4, {5}:2, {1,2}:4, {1,3}:3, {1,4}:2, {2,3}:4, {2,4}:3, {3,4}:2, {1,2,3}:3, {1,2,4}:2, {2,3,4}:2.

**M25.7.** Temperatures DT = ⟨7, 8, 6, 10, 9⟩. (a) [1 + 2] Find the mean and variance. (b) [3 + 1 + 2] Add Gaussian-like noise with mean 0 and variance 2, by hand: no single noise value may exceed 9 in size. Write DT′ with its new mean and variance, and argue why they are right.

*Solution.* (a) Mean $= 40/5 = 8$. Variance $= \frac{1+0+4+4+1}{5} = 2$ (population variance, dividing by $n$, as the slides do).

(b) Pick noise $N$ with mean 0 and variance 2, for example the values $\{-2,-1,0,1,2\}$: mean 0, variance $(4+1+0+1+4)/5 = 2$. The order matters. Noise is supposed to be **independent** of the data, so match the values so that the noise is **uncorrelated** with DT. With deviations of DT from its mean $(-1, 0, -2, 2, 1)$, choose $N = (-2, 0, 1, -1, 2)$. Then $\sum(\text{deviation}\times N) = 2+0-2-2+2 = 0$.

$$\text{DT}' = \text{DT} + N = \langle5,\ 8,\ 7,\ 9,\ 11\rangle.$$

- **New mean** $= 40/5 = 8$. This is right, because $E[\text{DT}+N] = E[\text{DT}] + E[N] = 8 + 0$.
- **New variance**: deviations $(-3, 0, -1, 1, 3)$ give $(9+0+1+1+9)/5 = 4$. This is right, because for independent (uncorrelated) data and noise, $\text{Var}(\text{DT}+N) = \text{Var}(\text{DT}) + \text{Var}(N) = 2 + 2 = 4$.

The marked script used the same noise values in a different order, getting DT′ = ⟨5,7,6,12,10⟩ with variance 6.8. That ordering makes the noise **correlated** with the data, so $2 + 2 + 2\,\text{Cov} \ne 4$. Saying "the variance is still correct" was wrong, even though that answer got full marks.

**M25.8 [5].** Nested cross-validation with 5 folds $\langle f1,\dots,f5\rangle$ (validation and test folds included). $X$ is tuned over $\{x_1,x_2,x_3\}$ and $Y$ over $\{y_1,y_2\}$. A model trained on folds 1, 2, 3 with $X = x_1$, $Y = y_2$ is named $M123(x_1y_2)$. (a) How many models are built? Give the steps and enumerate them.

*Solution.* The hyperparameter grid has $3\times2 = 6$ combinations.

1. **Outer loop**: each fold in turn is the **test** fold, so 5 choices.
2. **Inner loop**: of the remaining 4 folds, each in turn is the **validation** fold, so 4 choices, and the other 3 folds train the model.
3. For every (test, validation) pair, train one model per combination, so 6 models.

$$5\times4\times6 = \mathbf{120}\text{ models}.$$

Enumeration: the training set is any 3 of the 5 folds, and each 3-fold set arises from exactly 2 (test, validation) orderings of the other two folds. So the models are $M_{ijk}(x_ay_b)$ for each of the $\binom53 = 10$ training sets ({1,2,3}, {1,2,4}, {1,2,5}, {1,3,4}, {1,3,5}, {1,4,5}, {2,3,4}, {2,3,5}, {2,4,5}, {3,4,5}) and the 6 settings $x_1y_1,\dots,x_3y_2$. That is $10\times6 = 60$ *distinct* models, each **built twice**, once for each way the two left-out folds split into validation and test, for 120 constructions.

If the question means distinct models, answer 60, and say which reading you used. (Some versions also retrain the winning setting on all 4 non-test folds of each outer split, which adds 5 models named like $M1234(\cdot)$.) Part (b), on a dependency between $X$ and $Y$, isn't legible in the scan. The marked script's point there was that fixing $X$ cuts the grid, and so the number of models, by the same factor.

**M25.9.** House prices by Location (Good/Bad) and Size (Big/Medium/Small): ⟨G,B⟩ 400, ⟨G,M⟩ 300, ⟨G,S⟩ 200, ⟨B,B⟩ 400, ⟨B,M⟩ 250, ⟨B,S⟩ 150. (a) [6] Find the value of each feature, the constant, and any interaction terms (at most two combinations may have an interaction term). (b) [4] There are no Big houses in Bad locations in reality. Recompute. (c) [3] Give the one-hot encoded table.

*Solution.* (a) Use ⟨Bad, Small⟩ as the baseline and build an additive model:
$$\text{price} = c + g\,[L = G] + \beta\,[S = B] + \mu\,[S = M] + \text{interactions}.$$

- Baseline ⟨B,S⟩: $c = 150$.
- ⟨G,S⟩ 200: $g = 50$.
- ⟨B,M⟩ 250: $\mu = 100$.
- ⟨B,B⟩ 400: $\beta = 250$.
- Check ⟨G,M⟩: $150+50+100 = 300$. ✓
- Check ⟨G,B⟩: $150+50+250 = 450$, but the actual price is 400. So add an **interaction term** $\iota_{G,B} = -50$.

Answer: constant 150, Good 50, Big 250, Medium 100, interaction (Good, Big) $-50$. One interaction is enough.

(b) Drop the impossible row ⟨B,B⟩. Then $c = 150$, $g = 50$ and $\mu = 100$ as before, and ⟨G,B⟩ 400 gives $\beta = 400-150-50 = 200$. All five real combinations now fit with **no interaction term**: constant 150, Good 50, Medium 100, Big 200.

(c)

| Loc_G | Loc_B | Size_B | Size_M | Size_S | Price |
|---|---|---|---|---|---|
| 1 | 0 | 1 | 0 | 0 | 400 |
| 1 | 0 | 0 | 1 | 0 | 300 |
| 1 | 0 | 0 | 0 | 1 | 200 |
| 0 | 1 | 1 | 0 | 0 | 400 |
| 0 | 1 | 0 | 1 | 0 | 250 |
| 0 | 1 | 0 | 0 | 1 | 150 |

(In a linear model, drop one column per feature, e.g. Loc_B and Size_S, to avoid the dummy-variable trap. Those dropped columns are the baseline in (a).)

**M25.10.** Early stopping as regularization. The bias error is $4/X$, where $X$ is the iteration number, and the validation error is $|X-7| + 4$. (a) [3 + 2] At which iteration does early stopping stop? Why is that better than stopping 3 steps later? Show the numbers. (b) [3] With Gaussian noise of mean 0 and variance $\sigma^2$, can the MSE at the stopping point be computed? If not, what data is missing, and why can't it be derived?

*Solution.* (a) Early stopping halts where the validation error is smallest: $|X-7|+4$ is minimized at $X = 7$, with **validation error 4**. Three steps later, at $X = 10$, the validation error is $|10-7|+4 = 7$: **75% worse** ($7/4 = 1.75$). Meanwhile the bias error only improves from $4/7\approx0.57$ to $4/10 = 0.40$. Continuing makes the model fit the training data a little better and generalize much worse, which is overfitting.

(b) $\text{MSE} = \text{Bias}^2 + \text{Var} + \sigma^2$. At $X = 7$, $\text{Bias}^2 = (4/7)^2\approx0.33$ is known, but we need **the variance of the model's predictions** (from models trained on different samples of the data) and **the value of $\sigma^2$**. The given functions describe only the bias and the total validation error, and one equation can't be split into two unknowns. So the MSE can't be computed without more data. (If you take the validation error 4 *as* the MSE, then $\text{Var} + \sigma^2 = 4 - 0.33 = 3.67$, but the two still can't be separated.)
