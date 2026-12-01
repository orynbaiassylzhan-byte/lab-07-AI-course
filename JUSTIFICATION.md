# JUSTIFICATION: which route, and why

All numbers below come from my notebook run (also in `results.json`): gamma = 0.95, seeds 0 to 9
(ten seeds), Q-learning with 100,000 days unless a budget is stated, step size
alpha / (1 + n / 50) with alpha = 0.5, epsilon = 0.2. "Lecture shop" is the shop with no
delivery fee (K = 0); "fee shop" is the same shop with K = 200 tenge per day on which
anything is ordered.

## 1. What was held identical

**Written by me:** `bellman_backup` (value iteration), `epsilon_greedy` and `q_update`
(Q-learning). **Supplied:** the shop, the drivers (`run_value_iteration`, `run_q_learning`,
the sweep), the scoring function `score_policy` and `compare_strategies`.

Both checks passed (`check_bellman_backup: all three tests passed`,
`check_q_learning: all tests passed`). They test single steps: that the backup and one
Q-update give the expected numbers on small cases, and that epsilon = 0 picks the best order
that fits and epsilon = 1 picks random orders that fit. They do not test that value iteration
converges or that Q-learning learns a good policy. The only evidence for that is the runs
themselves. One consistency check I do have: on the lecture shop, value iteration scores
8,460.2 tenge, which equals the best order-up-to rule (level 4, 8,460.2 in the Part 1 table),
as it should when the optimal policy is of that form.

The same for all three routes: the shop (`SHOP`, or `SHOP_K` for the fee shop), `GAMMA = 0.95`,
the scoring rule (`score_policy`, the expected discounted profit in the endless shop from start
stock 5) and `SEEDS = range(10)` for the two randomised routes. It is visible in the first
cells of Part 1 and in the `compare_strategies` calls of Parts 3 and 4.

Not the same: the days each route used. On the lecture shop the sweep simulated 33,000 days,
value iteration 0 days (it read the table, 25,476 backups) and Q-learning 100,000 days. In
Part 4c the sweep has a minimum of two episodes, so at the 1,000 and 3,000 day budgets it
used 2,200 days, not the budget.

## 2. Why each route behaves as it does

**Order-up-to sweep: search inside a restricted family of policies.** It evaluates each
rule "order up to level L" by simulation and keeps the best, so it can be no better than the
best member of that family. I expected it to be optimal when the optimal policy has that form
and to lose when it does not. The run agrees: regret 0.0 on the lecture shop, where the
optimal policy is "order up to 4 when stock <= 3". With the fee at K = 200 the optimal policy
is "order up to 6 when stock <= 2", a rule with two thresholds, while the sweep still picked
level 4 in every seed and lost 983.3 tenge. It stops applying whenever the optimum lies
outside the family; more days do not help (983.3 regret at 99,000 days in Part 4c).

**Value iteration: the Bellman optimality backup is a contraction with factor gamma.**
Repeated backups on the exact table converge to the optimal values, and the greedy policy for
them is optimal. This explains the regret of 0.0 in both shops and the large number of sweeps
(386 on the lecture shop, with gamma = 0.95 each sweep shrinks the error only by a factor
0.95). It uses 0 days of experience, but it needs the true transition table. It stops applying
when the table is unknown or wrong, and when the state space is too large to store the table
(its size grows with states x actions x states).

**Q-learning: stochastic approximation of the same optimality equation from samples.**
The update moves Q[s, a] towards r + gamma * max Q[s', a'] one observed day at a time. It is
off-policy (the max is over the next state's orders, not the order actually chosen), and it
converges to the optimal Q only if every (state, action) pair is visited enough and the step
size shrinks suitably. From this I expected a result close to the optimum with random
variation between seeds, and that is what the run shows: regret 39.2 (sd 41.5) on the
lecture shop and 86.2 (sd 108.2) on the fee shop. It stops applying when days are scarce
(too few visits), when the shop changes over time (the averages go stale), and when the number
of states is too large for a table.

## 3. What was measured

Conditions: ten seeds, the scoring rule above, gamma = 0.95, Q-learning with the step rule
and epsilon stated above. The notebook is supplied with fixed settings and is reproducible by
running it top to bottom.

Lecture shop (K = 0), score in tenge, mean over seeds:

| route | score mean | sd | regret mean | days |
|---|---|---|---|---|
| order-up-to sweep | 8,460.2 | 0.0 | 0.0 | 33,000 |
| value iteration | 8,460.2 | 0.0 | 0.0 | 0 |
| Q-learning | 8,421.0 | 41.5 | 39.2 | 100,000 |

Fee shop (K = 200):

| route | score mean | sd | min | max | regret mean | days |
|---|---|---|---|---|---|---|
| order-up-to sweep | 5,082.2 | 0.0 | 5,082.2 | 5,082.2 | 983.3 | 33,000 |
| value iteration | 6,065.5 | 0.0 | 6,065.5 | 6,065.5 | 0.0 | 0 |
| Q-learning | 5,979.3 | 108.2 | 5,691.6 | 6,044.3 | 86.2 | 100,000 |

**Why K = 200.** In the Part 4a table the best order-up-to rule loses only 54.3 tenge at
K = 50 (7,615.7 against 7,670.1), 352.1 at K = 100, 983.3 at K = 200, 1,896.2 at K = 300 and
2,864.5 at K = 400. At K = 50 the comparison would show almost nothing; K = 200 gives a loss
that is clearly visible without going to the extremes of the table. (Part 4a compares only
the best order-up-to rule with value iteration; Q-learning was run at K = 200 only.)

**Equal days (Part 4c, fee shop, mean regret, ten seeds):**

| days | Q-learning mean (sd) | sweep mean |
|---|---|---|
| 1,000 | 641.8 (355.3) | 1,004.2 |
| 3,000 | 351.4 (221.3) | 1,004.2 |
| 10,000 | 204.6 (203.2) | 1,004.2 |
| 30,000 | 46.2 (40.5) | 983.3 |
| 100,000 | 86.2 (108.2) | 983.3 |

**Why regret and the same seeds.** The score depends on the shop (8,460.2 at K = 0 against
6,065.5 at K = 200), so scores cannot be compared across conditions; regret is the loss against
the optimum and can. Using the same ten seeds for the two randomised routes means they are
not compared on different random draws, which would add noise to the comparison.

## 4. The choice, and what would reverse it

**Recommendation: value iteration**, for a shop manager who knows the demand distribution (or can estimate it reliably from sales records), which means they hold the transition table. For that manager one day of experience is a real day of trading, and value iteration uses none: it reached the exact optimum in both shops (regret 0.0) with 25,476 and 24,882 backups. Against the sweep it wins by 983.3 tenge on the fee shop. Against Q-learning it wins by 86.2 tenge on average at 100,000 days (up to 373.9 in the worst seed), and by 46.2 tenge at 30,000 days. Those budgets are about 274 and 82 years of daily trading (100,000 / 365 and 30,000 / 365, my own arithmetic, not a notebook number).

**What would reverse it:**

* *Model unknown or unreliable, but days are cheap* (for example a simulator, or many
  identical shops): choose Q-learning. At 1,000 days it already had lower mean regret than the
  sweep (641.8 against 1,004.2), and at 30,000 days it was at 46.2.
* *No delivery fee and a manager who wants one number to apply by hand:* the sweep is enough.
  At K = 0 it matched the optimum (regret 0.0), and at K = 50 it lost only 54.3 tenge.
* *A fee of 100 or more:* the sweep should be dropped, because its family cannot express the
  optimal rule (regret 352.1 at K = 100 and larger at higher fees (983.3 at K = 200)).
* *Demand that changes over time:* the table of value iteration would be wrong, and a
  learner that keeps learning would be preferred. I did not test this.

## 5. What this comparison cannot settle

* **Seeds and shops.** Ten seeds, one shop, one full three-route comparison at one fee.
  The sweep's sd of 0.0 only says it picked level 4 in all ten seeds.
* **Differences smaller than the spread.** Q-learning's mean regret is 46.2 at 30,000 days and
  86.2 at 100,000, but their sds are 40.5 and 108.2, so I cannot say that more days made it
  worse. At 10,000 days the sd (203.2) is as large as the mean (204.6).
* **Learner settings not varied.** I kept alpha = 0.5, half-life 50 and epsilon = 0.2 as
  supplied. A different step rule could change the Q-learning numbers.
* **The model is assumed true.** Value iteration scored best because the table is exactly the
  shop that the scoring rule uses. I did not test it with a wrong demand distribution, which
  is where its advantage could shrink.
* **Unequal days.** The sweep used 2,200 days instead of 1,000 and 3,000 in the first two
  budgets.
* **Next runs:** more seeds, several fees with all three routes, variations of alpha and
  epsilon, and value iteration on a deliberately misestimated demand distribution. These
  would show how much of the recommendation depends on the assumption that the model is
  correct, so I state the recommendation as conditional on that.

## 6. AI-use declaration

I used an AI assistant (Claude) in this assignment, and it helped me a lot.

- **Code.** I did not know how to start, so Claude wrote the first versions of
  `bellman_backup`, `epsilon_greedy` and `q_update`. The first versions had wrong
  arguments and were in the wrong cell order, so the checks failed. I sent Claude the
  error messages and screenshots, and it corrected the code. I ran every cell myself, and
  both checks (`check_bellman_backup` and `check_q_learning`) now pass in my notebook.
- **Choice of the fee** - I looked at the table in Part 4a, and Claude suggested K = 200
  and wrote the reasons. I checked these numbers against my notebook output. I agree with
  K = 200 because the regret is already large there (983.3 tenge), but the fee is not as
  extreme as K = 400.
- **Documents.** Claude wrote the first drafts of `DECOMPOSITION.md` and
  `JUSTIFICATION.md`, including the recommendation. I read them, compared every number with
  my notebook.
- **Explanations.** Claude explained the three routes and the ideas behind them: the Bellman
  backup, why Q-learning is off-policy, and why the order-up-to rule cannot express the best
  policy when the fee is 200. I understand the Q-learning update and why order-up-to cannot express the best policy at
  K = 200. I am less sure about why the backup is a contraction and why Q-learning converges
  (the conditions on the step size and on visiting every state and order). I took these
  explanations from Claude and did not verify them independently.

Every number in this document is one my notebook printed. The only exceptions are the remarks that 100,000 and 30,000 days are about 274 and 82 years of daily trading, which I calculated myself (100,000 / 365 and 30,000 / 365).
