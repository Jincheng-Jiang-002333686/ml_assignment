## Why this assignment

The purpose of this project is to explore several techniques in supervised
learning. Understanding an algorithm means understanding how it behaves under a
variety of circumstances. You will **"implement"** a set of learning algorithms
(for a very loose definition of "implement" — you are encouraged to use existing
public packages such as scikit-learn) and, more importantly, **compare and analyze
their behavior**.

## The algorithms (six)

Implement / use the following **six** learning algorithms:

1. **Linear Regression** — *(added to this assignment)* fit a linear model to a
   continuous target; you are encouraged to also look at its regularized variants
   (Ridge / Lasso).
2. **Decision Trees** — with some form of pruning (pre-pruning such as `max_depth`,
   and/or post-pruning such as cost-complexity `ccp_alpha`). Describe how you split
   (e.g. Gini vs entropy).
3. **Neural Networks** — a feed-forward network of your choice (any number of layers
   / activation functions).
4. **Boosting** — a boosted version of your decision trees. Because you are boosting,
   you can afford to prune the base trees much more aggressively.
5. **Support Vector Machines** — set things up so you can **swap kernels**; show at
   least **two** (e.g. linear and RBF).
6. **k-Nearest Neighbors** — try **different values of k**.

## The datasets (two)

Use **two datasets**: **one classification problem and one regression problem.**

- Run the five **classification** algorithms (Decision Tree, Neural Network,
  Boosting, SVM, k-NN) on the **classification** dataset.
- Run **Linear Regression** on the **regression** dataset (its target must be
  continuous).
- *(Optional, for a stronger analysis)* most of these algorithms also have a
  regression variant (e.g. `DecisionTreeRegressor`, `KNeighborsRegressor`,
  `MLPRegressor`, `SVR`, `GradientBoostingRegressor`) — applying several algorithms
  to the regression dataset gives you a richer comparison.

Choose datasets that are **interesting and non-trivial**: large enough to draw learning curves, and rich enough to let the algorithms behave differently. You'll have to **explain why they are interesting**.

## What to produce and analyze

At a minimum, for each algorithm on the appropriate dataset:

- **Training and test error.**
- **Learning curves** — performance on training and test data as a function of the amount of training data.
- **Hyperparameter exploration** — e.g. pruning strength (Decision Tree), number of
  estimators / learning rate (Boosting), kernel & `C` / `gamma` (SVM), `k` and
  distance weighting (k-NN), network size / regularization (Neural Network),
  regularization strength (Linear/Ridge/Lasso).

Then **analyze** your results. Some questions to address (be creative and add your
own):

- Why did you get the results you did? Compare and contrast the algorithms.
- How fast were they (wall-clock time, iterations)?
- How much of the performance was due to the dataset vs. the chosen hyperparameters
  (learning rate, stopping criteria, pruning, k, kernel, …)?
- Which algorithm performed **best**, and how do you **define** "best"?

## The provided example

To show the expected workflow, this repository includes a worked example for **one** of the six algorithms:

- [`DT.ipynb`](DT.ipynb) — a Decision Tree (with pruning) on the diabetes dataset:
  loading, exploratory analysis, train/test split, training, evaluation, and pruning.
