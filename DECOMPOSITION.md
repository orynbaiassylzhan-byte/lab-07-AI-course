# DECOMPOSITION: the task in named parts, before any code

The task: given the shop, obtain an ordering policy by each of three routes (order-up-to
sweep, value iteration, Q-learning), score all three by one rule, see what changes when one
condition of the shop changes, and recommend one route in writing.

Notation: S = number of stock levels (0..capacity), A = number of possible orders
(0..capacity). A policy is a table pi[s, a] with shape (S, A); each row is a probability
distribution over orders. gamma is the discount factor.

## 1. The subproblems

| # | Subproblem | What it does |
|---|---|---|
| P1 | Shop model | Defines the shop (capacity, price, unit cost, holding and shortage costs, demand distribution, start stock, optional delivery fee K) and exposes it in two forms: a simulator (one day at a time) and an exact table (transition probabilities and expected rewards). |
| P2 | Scoring rule | Turns any policy into one number in tenge: its expected discounted profit in the endless shop from the start stock, with a fixed gamma. Used identically for every route. |
| P3 | Route A: order-up-to sweep | Tries every order-up-to level by simulating the shop, and keeps the level with the best simulated profit. Uses the simulator only. |
| P4 | Route B: value iteration | Repeats the Bellman backup on the exact table until the values stop changing, then reads off the greedy policy. Uses the table only, no days of experience. |
| P5 | Route C: Q-learning | Lives in the shop day by day with epsilon-greedy choices and updates one (state, action) entry per day. Uses experience only, never the table. |
| P6 | Changed-condition experiment | Changes one condition (a delivery fee K > 0 paid on every day with an order), reruns P3 to P5 on the new shop and scores them with P2. |
| P7 | Equal-days experiment | Gives Q-learning and the sweep the same number of simulated days, several budgets, and compares their results with P2. |
| P8 | Recommendation | Turns the measured numbers and the principles behind each route into a written choice for a named kind of shop manager, with reversal conditions and limits. |

**Completeness and overlap.** A reader can check completeness by going through the task
sentence: "obtain a policy by each of three routes" is P3, P4, P5; "score by one rule" is P2;
"see what changes when one condition changes" is P6 (and P7 for the days question);
"recommend in writing" is P8; and all of them need a shop, which is P1. Every verb of the
task is covered by exactly one subproblem. No two overlap: only P2 computes a score, only
P3 to P5 produce policies, only P1 knows the shop's parameters, so no work is done twice.

**Smaller set.** P3, P4 and P5 could be merged into one subproblem "find a policy". I kept
them apart because they differ in exactly the thing the task is about: what each one is
allowed to know about the shop (simulator, table, or only experience). P6 and P7 could be
merged into "experiments", but they answer different questions (what the answer does when a
condition changes, versus what it does when the days are limited), so they have different
inputs and different outputs.

## 2. Inputs, outputs and data flow

| Subproblem | Input | Output |
|---|---|---|
| P1 | parameters: ints and floats, demand probabilities (tuple of floats summing to 1), fee K (float, default 0) | simulator (reset/step interface); table P[a, s, s2] with shape (A, S, S); reward R[s, a] with shape (S, A); mask[s, a] (bool, True if the order fits on the shelf) |
| P2 | shop (P1), policy pi (S, A), gamma (float in [0, 1)) | one float: expected discounted profit in tenge |
| P3 | simulator, gamma, number of episodes, seed | policy (S, A) for the best level; chosen level (int); number of simulated days used |
| P4 | P, R, mask, gamma, backup function | policy (S, A); value vector v (S,); number of sweeps and of (state, action) backups; 0 days of experience |
| P5 | simulator, gamma, number of days, seed, choice rule, update rule | policy (S, A) from the learned Q table (S, A); days used |
| P6 | fee K, and P1 to P5 | a table of scores and regrets per route at K |
| P7 | list of day budgets, shop at K, P3, P5, P2 | for every budget: mean, sd and max regret for each route over the seeds |
| P8 | all numbers from P2, P6, P7 | text (JUSTIFICATION.md) |

**Data flow.**
1. P1 builds the shop.
2. P1 feeds the simulator to P3 and P5, and the table (P, R, mask) to P4.
3. P3, P4, P5 each return a policy (S, A).
4. Every policy goes to P2 with the same shop and the same gamma; P2 returns a score.
5. Regret = (best score among the routes, which is the exact optimum by value iteration) minus
   the route's score.
6. P6 repeats steps 1 to 5 with the fee K; P7 repeats step 3 for P3 and P5 with limited days.
7. P8 reads only the numbers produced in steps 4 to 6.

**Implementable alone, and failure behaviour.** Each subproblem is specified by its inputs and
outputs above, so it can be written without seeing the others. Failure behaviour:

* P4 may not converge: it stops after a maximum number of sweeps and reports that, instead
  of silently returning an unfinished policy.
* A policy must only order what fits on the shelf: P4 and P5 take the maximum and the random
  choice over orders allowed by mask only; a policy that gives probability to a forbidden order
  is rejected before scoring.
* P5 may not have visited some (state, action) pairs: unvisited entries stay at their initial
  value and the run is still scored; the result is reported, not hidden.
* P3 with too few episodes may pick the wrong level: the number of days used is reported so
  that its quality can be judged against its cost.
* - P2 needs gamma < 1 for the endless shop: with gamma >= 1 it raises an error instead of returning a number.

## 3. Constraints, assumptions and the reason for the split

**Constraints.**

* P2, P3, P4, P5: same shop, same gamma, same scoring rule, same ten seeds for the routes that
  use randomness. Nothing but the route may differ.
* P4 may use the table but no simulated days; P5 may use experience only and must not read
  the table; P3 may use the simulator only. This is what makes the comparison about
  knowledge, not about access.
* P5 and P3 must respect the order-fits mask.
* P7: budgets are counted in days of the shop, because a day is the real cost in a real shop.
* P6: only one condition changes (the fee K); everything else stays equal.
* P8: every number quoted must come from the notebook's own output.

**Assumptions.**

* The demand distribution is known exactly and does not change over time (matters for P1, P4
  and P2).
* Lead time is zero: an order arrives at once (matters for P1; it keeps the state to the
  stock level alone).
* Prices and costs are synthetic, not calibrated to a real shop (matters for P8: conclusions
  are about the method, not about real tenge).
* The endless-shop discounted score is a fair measure of a policy (matters for P2 and for every
  comparison).
* Ten seeds are enough to see the average behaviour of the randomised routes (matters for P3,
  P5, P7).

**Why this split.** I split by what each route may know about the shop, because the task is
about that difference: the sweep needs only a simulator, value iteration needs the table,
Q-learning needs only experience. Scoring is separate from the routes so that no route can
score itself by its own rule. The experiments are separate from the routes because they
vary the conditions, not the algorithms.

**Alternative rejected: split by pipeline stage** (collect data, train, evaluate, report).
I rejected it for three reasons. First, the three routes have no common "collect data" stage:
value iteration collects none, the sweep collects simulated days, Q-learning collects days as it
learns, so a shared stage would hide the very difference the task is about. Second, "train"
would contain three unrelated algorithms with different inputs, which is one big subproblem
with unclear boundaries. Third, evaluation would be split from the routes' resource counts
(days, backups), and those counts are needed for the equal-days comparison.

**Single assumption that would hurt most.** That the demand distribution used by the table (and by the scoring rule) is the true demand of the shop and stays the same. If real demand differed or drifted, value iteration and the exact score would both be computed on a wrong model and could look better than they are, while Q-learning, which learns from the real days, would not be misled in the same way. The whole ranking of the routes could then change. In this lab the simulator and the table use the same demand, so this risk is not visible in my numbers; it concerns a real shop.
