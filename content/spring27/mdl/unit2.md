# Unit 2: generalization, overfitting and bias–variance

Sources: Praveen's 2026 deck *Generalization and Goodness of Fit* (based on chapter 1 of Liu, *Python ML by Example*), the 2023 version of the same deck, 2026 Assignment 2 (bias–variance), and the 2025 and 2026 Quiz 1 papers.

## Data and generalization

**Generalization** is how well what a model learned carries over to data it has **not seen**. **Goodness of fit** is how well the model fits the observations it was trained on. A good model needs both.

Split the data three ways:

- **Training set**: used to fit the model's parameters.
- **Validation set**: used to choose hyperparameters (polynomial degree, $\lambda$, tree depth) and to compare models.
- **Test set**: touched **once**, at the end, to estimate the error on new data. If it is used to make choices, its error is optimistically biased.

The standard assumption is that the examples are **i.i.d.**: independent, and drawn from the same distribution for training and testing. Without it, training performance says nothing about the test.

- **Training error**: the average loss on the training set.
- **Generalization (test) error**: the expected loss on a new example from the same distribution, estimated by the test-set error.

## Underfitting and overfitting

| | Training error | Test error | Bias | Variance | Cause | Exam analogy in the slides |
|---|---|---|---|---|---|---|
| **Underfit** | high | high | **high** | low | model too simple, wrong model, too few features or too little data | "you prepared the wrong syllabus" |
| **Good fit** | low | low (close to training) | low | low | the right capacity | |
| **Overfit** | **very low** | high | low | **high** | model too complex, memorises noise | memorising the answers |

In the slides' words:

- **Overfitting** is extracting too much information from the training set (memorisation). The model does well on training data (**low bias**) but doesn't generalise (**high variance**).
- **Bias** is error from wrong assumptions in the learning algorithm.
- **Variance** is error from sensitivity to small fluctuations in the training set.
- **Underfitting** is doing badly on training data, and therefore also on test data. It has **high bias and low variance**: "consistent, but in a bad way". One fix is **more features**, which widens the hypothesis space.

The textbook picture: fit a degree-1, a degree-3 and a degree-15 polynomial to noisy points from a smooth curve. Degree 1 misses the curve (underfit). Degree 15 passes through every point but wiggles wildly between them (overfit). Degree 3 follows the curve.

## The bias–variance trade-off

- A model with **few parameters** tends to have **high bias and low variance**.
- A model with **many parameters** tends to have **low bias and high variance**.
- As parameters are added, bias falls steadily and variance becomes the main concern.

So test error against model complexity is **U-shaped**: it falls while bias drops, then rises once variance dominates. The best model sits at the bottom of the U, and that is what the validation set is used to find.

### The decomposition, with every step (2025 Quiz 1 Q5, 9 marks)

**Setup.** Training points $x_1,\dots,x_n$ with values $y_i$. The data come from $y = f(x) + \varepsilon$, where the noise $\varepsilon$ has $E[\varepsilon] = 0$ and $\text{Var}(\varepsilon) = \sigma^2$. The learner produces $\hat f$ from a random training set $D$, so $\hat f(x)$ is a random variable. Fix a test point $x$ and write $f = f(x)$, $\hat f = \hat f(x)$. The noise at the test point is independent of $D$, so it is independent of $\hat f$.

Define

$$\boxed{\text{Bias}[\hat f(x)] = E[\hat f(x)] - f(x),\qquad \text{Var}[\hat f(x)] = E\big[(\hat f(x) - E[\hat f(x)])^2\big]}$$

**Claim.**

$$\boxed{E\big[(y-\hat f(x))^2\big] = \text{Bias}[\hat f(x)]^2 + \text{Var}[\hat f(x)] + \sigma^2}$$

**Step 1: separate the noise.** Substitute $y = f + \varepsilon$:

$$E[(y-\hat f)^2] = E[(f - \hat f + \varepsilon)^2] = E[(f-\hat f)^2] + 2E[\varepsilon(f-\hat f)] + E[\varepsilon^2].$$

- $\varepsilon$ is independent of $\hat f$ (and $f$ is a constant), so $E[\varepsilon(f-\hat f)] = E[\varepsilon]\,E[f-\hat f] = 0$.
- $E[\varepsilon^2] = \text{Var}(\varepsilon) + (E[\varepsilon])^2 = \sigma^2$.

So $E[(y-\hat f)^2] = E[(f-\hat f)^2] + \sigma^2$.

**Step 2: split the remaining error around $E[\hat f]$.** Add and subtract $E[\hat f]$:

$$E[(f-\hat f)^2] = E\Big[\big((f - E[\hat f]) + (E[\hat f]-\hat f)\big)^2\Big]$$
$$= (f-E[\hat f])^2 + 2(f-E[\hat f])\,E\big[E[\hat f]-\hat f\big] + E\big[(E[\hat f]-\hat f)^2\big].$$

- $f - E[\hat f]$ is a constant, so it comes out of the expectation.
- $E\big[E[\hat f]-\hat f\big] = E[\hat f] - E[\hat f] = 0$, so the cross term vanishes.
- $(f - E[\hat f])^2 = (E[\hat f]-f)^2 = \text{Bias}^2$, since $(a-b)^2 = (b-a)^2$. This is the step the slides point out.
- $E[(E[\hat f]-\hat f)^2] = \text{Var}[\hat f]$ by definition.

**Step 3: combine.** $E[(y-\hat f)^2] = \text{Bias}^2 + \text{Var} + \sigma^2$. $\blacksquare$

All three terms are non-negative. $\sigma^2$ is the **irreducible error**: no model can remove it.

2026 Assignment 2 adds a caveat for averaging over test points: $E_x[\text{MSE}] = E_x[\text{Bias}^2] + E_x[\text{Var}] + \sigma^2$, which in general is **not** $(E_x[\text{Bias}])^2 + \dots$. Average the *squared* bias.

### How to estimate bias and variance in practice (2026 Assignment 2)

1. Split the training data into $m$ random subsets (resample).
2. Fit the same model class on each, giving $\hat f_1,\dots,\hat f_m$.
3. At each test point, the average prediction $\bar f(x) = \frac1m\sum_i\hat f_i(x)$ estimates $E[\hat f(x)]$.
4. $\text{Bias}^2(x) = (\bar f(x) - f(x))^2$ and $\text{Var}(x) = \frac1m\sum_i(\hat f_i(x)-\bar f(x))^2$.
5. Average both over the test points, and repeat for polynomial degrees $1, 2, \dots$. You should see bias fall and variance rise with degree.

### Learning curves

Plot training error and validation error against training-set size:

- **High bias**: both curves level off **close together at a high error**. More data won't help; a richer model will.
- **High variance**: training error is low, validation error is much higher, and the **gap** shrinks slowly as data grows. More data, or regularisation, helps.

## Avoiding overfitting

The slides list four remedies: **cross-validation, regularization, feature selection, dimensionality reduction**. More data and early stopping also help.

### Cross-validation

- **Holdout** (non-exhaustive): one split into train and validation.
- **$k$-fold** (non-exhaustive): split into $k$ folds. Train on $k-1$, validate on the one left out, rotate so each fold is the validation set once, and average the $k$ errors. $k = 5$ or $10$ is typical.
- **Leave-one-out** (exhaustive): $k = n$. Each point is left out once. Nearly unbiased, but expensive. **Leave-$p$-out** tries every subset of size $p$.

**Nested cross-validation** (the slides' example) tunes a hyperparameter $X\in\{10,20,30,40,50\}$ with $k = 7$ folds:

1. Pick one fold as the **test** fold.
2. On the other 6 folds, run an inner 6-fold CV (one fold validates, the rest train) for every value of $X$, and pick the $X$ with the lowest average error.
3. Repeat with each of the 7 folds as the test fold, so 7 outer runs.
4. Choose the $X$ that won most often in the outer loop. The outer test errors estimate how well the whole procedure, tuning included, generalises.

### Regularization

Add a penalty on large weights to the training loss. For a model $\hat y = \theta_0 + \theta_1x + \theta_2x^2 + \theta_3x^3$ and $m$ training points:

$$\boxed{J(\theta) = \frac1m\sum_{i=1}^m(\hat y_i - y_i)^2 + \lambda\sum_j\theta_j^2 \ \ (\text{L2, ridge}),\qquad J(\theta) = \frac1m\sum_{i=1}^m(\hat y_i - y_i)^2 + \lambda\sum_j|\theta_j| \ \ (\text{L1, lasso})}$$

The slides' illustration: to stop the cubic overfitting, add $+1000\,\theta_2^2 + 1000\,\theta_3^2$. Minimising now forces $\theta_2, \theta_3$ close to 0, so the model behaves almost linearly.

- **Too much** penalty turns overfitting into **underfitting**. If every term except $\theta_0$ is penalised heavily, the model collapses to the constant $\hat y = \theta_0$.
- L1 tends to set weights **exactly** to 0, so it also does feature selection. L2 shrinks all weights smoothly.
- $\lambda$ is a hyperparameter: choose it by cross-validation.

### Feature selection and dimensionality reduction

- **Feature selection** keeps a subset of the original features. **Recursive Feature Elimination (RFE)**: train, drop the least important feature, repeat.
- **Dimensionality reduction** builds a few new features from all the old ones, for example PCA (project onto the directions of largest variance).

Fewer inputs means fewer parameters, and so lower variance.

## Data preparation

**CRISP-DM** (CRoss-Industry Standard Process for Data Mining) has six phases: business understanding, data understanding, **data preparation**, modelling, evaluation, deployment.

**One-hot encoding** (one-of-$K$): a categorical column with $K$ values becomes $K$ binary columns. Coding fruit as apple = 1, mango = 2, orange = 3 would wrongly suggest an order and a distance (mango "between" apple and orange), so instead:

| apple | mango | orange | price |
|---|---|---|---|
| 1 | 0 | 0 | 5 |
| 0 | 1 | 0 | 10 |
| 1 | 0 | 0 | 15 |
| 0 | 0 | 1 | 20 |

Other preparation steps: fill or drop missing values, scale features (standardise to mean 0, variance 1), and remove outliers.

## Combining classifiers

An **ensemble** combines several classifiers to cut variance and errors.

- **Majority voting**: each classifier votes; predict the most common label.
- **Weighted voting**: weight each classifier's vote by its accuracy, often $w_i = \log\frac{a_i}{1-a_i}$ for accuracy $a_i$, or simply $a_i$.

**Why it helps.** With 3 independent classifiers, each correct with probability $p = 0.7$, the majority is right when at least 2 are right:

$$3p^2(1-p) + p^3 = 3(0.49)(0.3) + 0.343 = 0.784 > 0.7.$$

This only works if the errors are not all the same: it needs **independent (diverse)** classifiers, each better than chance. Bagging and random forests build diversity by training on different bootstrap samples.

## Worked problems: Unit 2

**U2.1 (2026 Quiz 1 Q5, 1 + 2 + 3 marks).** What is underfitting? Give train data (10 numbers) and test data (7 numbers) and a function that underfits, and explain mathematically why it underfits.

*Solution.* **(a)** A model underfits when it does badly on the training data and also on the test data: **high bias, low variance**. It is consistent, but consistently wrong, because the model is too simple for the true pattern.

**(b)** Take the true function $f(x) = x^2$ with no noise.

- **Train** ($x = 1,\dots,10$): $y = 1, 4, 9, 16, 25, 36, 49, 64, 81, 100$.
- **Test** ($x = 1.5, 2.5,\dots,7.5$, same range): $y = 2.25, 6.25, 12.25, 20.25, 30.25, 42.25, 56.25$.

Fit a **straight line** by least squares on the training set. Here $\bar x = 5.5$, $\bar y = 38.5$, $\sum(x-\bar x)^2 = 82.5$ and $\sum(x-\bar x)(y-\bar y) = 907.5$, so the slope is $907.5/82.5 = 11$ and the intercept is $38.5 - 11(5.5) = -22$:

$$\hat f(x) = 11x - 22.$$

**(c)** *Bias on train.* The residuals $y-\hat f$ are $12, 4, -2, -6, -8, -8, -6, -2, 4, 12$. The training MSE is $528/10 = 52.8$. A quadratic $\hat f = x^2$ would have MSE 0, so a line is the wrong model: **high bias**.

*Bias on test.* The predictions are $-5.5, 5.5, 16.5, 27.5, 38.5, 49.5, 60.5$, with residuals $7.75, 0.75, -4.25, -7.25, -8.25, -7.25, -4.25$. The test MSE is $\approx38.6$, the **same order** as the training error. Training error is as bad as test error: the model hasn't even fit what it saw.

*Variance.* Refit the line on two halves of the training set. Odd $x$ gives $10x - 17$ and even $x$ gives $12x - 28$. At $x = 5.5$ both predict **38**: the variance there is 0, but the bias is $38 - 30.25 = 7.75$. Changing the training data barely moves the prediction, and both are wrong in the same direction: **high bias, low variance**, which is underfitting.

(Key note: a plot alone was capped at half marks. Give the numbers as above.)

**U2.2 (2025 Quiz 1 Q5, 9 marks).** Derive $E[(y-\hat f(x))^2] = \text{Bias}[\hat f(x)]^2 + \text{Var}[\hat f(x)] + \sigma^2$.

*Solution.* See the three-step derivation above. Write out the setup, then Step 1 (the cross term vanishes because $\varepsilon$ is independent of $\hat f$ and $E[\varepsilon] = 0$), then Step 2 (add and subtract $E[\hat f]$; the cross term vanishes because $E[E[\hat f]-\hat f] = 0$), and name each final term.

**U2.3.** A degree-12 polynomial has training MSE 0.01 and validation MSE 8.3. A degree-2 polynomial has 2.1 and 2.4. Which is which problem, and what would you do?

*Solution.* Degree 12 **overfits**: tiny training error and a huge gap means high variance. Regularise it (L2 with $\lambda$ chosen by cross-validation), lower the degree, or get more data. Degree 2 has close, moderate errors, so it is near a good fit. If 2.1 is still too high, try degree 3 or 4 and keep the one with the lowest validation error.

**U2.4.** With $k$-fold cross-validation on $n = 1000$ points and $k = 10$, how many models are trained, and how big is each training set? What about leave-one-out?

*Solution.* $k$-fold trains **10 models**, each on 900 points, each validated on 100. Leave-one-out trains **1000 models**, each on 999 points, each validated on 1.

**U2.5.** Five independent classifiers each have accuracy 0.6. What is the accuracy of their majority vote?

*Solution.* The majority is right when at least 3 of 5 are right:

$$\sum_{k=3}^{5}\binom5k0.6^k0.4^{5-k} = 10(0.216)(0.16) + 5(0.1296)(0.4) + 0.07776 = 0.3456 + 0.2592 + 0.07776 = 0.68256.$$

So about **68%**, better than each one's 60%.

**U2.6.** Why should the test set not be used to choose $\lambda$?

*Solution.* If $\lambda$ is chosen to minimise test error, the test error is no longer an estimate on *unseen* data: it has been optimised, so it is biased downward. Choose $\lambda$ on a validation set or by CV, and touch the test set once at the end (nested CV does this systematically).
