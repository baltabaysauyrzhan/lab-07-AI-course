# DECOMPOSITION — the task in named parts, before any code

## 1. The subproblems

I divide the whole task into 6 simple parts:

1. **Shop Model and Simulator:** It creates the synthetic shop with daily demand, prices, and optional delivery fee. It gives two things: a step-by-step simulator for testing and full tables of transitions and rewards.
2. **Order-up-to Sweep:** It tests different "order up to level S" rules using the shop simulator and picks the best level S within the allowed number of days.
3. **Value Iteration:** It uses the full transition and reward tables to calculate the exact best value for every stock level and finds the best ordering policy.
4. **Q-Learning:** It learns the best order for each stock level only by playing many days in the simulator, without seeing the shop tables.
5. **Evaluation and Experiments:** It scores all three policies with the same exact formula ($\gamma = 0.95$, start stock = 5), runs them on 10 seeds, adds a delivery fee, and tests different day limits.
6. **Final Recommendation:** It compares all numbers from the experiments and explains in writing which method a shop manager should use.

* **Overlap and completeness:** Each part has only one job. Part 1 makes the shop, Parts 2–4 find policies in three different ways, Part 5 tests and scores them, and Part 6 writes the final answer. Nothing is repeated, and all parts of the task are covered.
* **Why not fewer parts:** I did not put Parts 2, 3, and 4 together into one "find policy" part because each method uses different information (only simulator vs. full tables vs. daily experience). Keeping them separate makes the rules clear.

## 2. Inputs, outputs and data flow

| Part | Inputs | Outputs | If input is wrong or fails |
| :--- | :--- | :--- | :--- |
| **1. Shop Model** | Max stock, demand probabilities, prices, costs, delivery fee $K$, seed | Simulator `step(s, a)` -> `(next_s, reward)`, transition table `P`, reward table `R`, legal actions mask | Stop with an error if probabilities do not sum to 1, $K < 0$, or an order exceeds max stock. |
| **2. Order-up-to Sweep** | Shop simulator, day budget, $\gamma$, seed | Policy array `pi_sweep` (size: number of states), steps used, time | If the day budget is too small, return the best level S found within the budget and do not use extra days. |
| **3. Value Iteration** | Tables `P` and `R`, legal actions mask, $\gamma$, tolerance, max steps | Value array `V`, best policy `pi_VI`, backups count, time | Ignore illegal actions (set them to $-\infty$). If it does not finish before max steps, print a warning and return the current policy. |
| **4. Q-Learning** | Shop simulator, day budget, $\gamma$, $\alpha = 0.5$, $\varepsilon = 0.2$, seed | Q-table `Q` (states $\times$ actions), policy `pi_QL`, steps used, time | Only pick legal actions. Do not treat the last day of a run as game over, because the shop continues forever. |
| **5. Evaluation** | Policies from Parts 2–4, tables `P` and `R`, $\gamma = 0.95$, start stock = 5, 10 seeds, fee list, day budgets | Exact scores, regret (best score minus route score), mean/sd/min/max across 10 seeds, `results.json` | Check that every policy only uses legal actions before scoring. Reject any illegal policy. |
| **6. Recommendation** | Numbers from `results.json` and rules of each method | Written report in `JUSTIFICATION.md` | Only use numbers printed by my notebook, and do not trust small differences that are smaller than the seed spread (`sd`). |

### Data flow

1. Part 1 sends the full tables `P` and `R` to Part 3 (Value Iteration).
2. Part 1 sends only the simulator (without `P` and `R`) to Part 2 (Sweep) and Part 4 (Q-Learning).
3. Parts 2, 3, and 4 send their finished policies (`pi_sweep`, `pi_VI`, `pi_QL`) to Part 5.
4. Part 1 also sends `P` and `R` to Part 5 so every policy gets an exact score without random noise.
5. Part 5 saves all results to `results.json`, and Part 6 uses these numbers for the final text.

Anyone can write one part alone using this table, because every part only needs the inputs listed in its row and produces a simple array of actions as output.

## 3. Constraints, assumptions and the reason for the split

### Constraints
* **Information limits:** Parts 2 and 4 cannot look at tables `P` and `R`. Only Part 3 (for planning) and Part 5 (for scoring) can use them.
* **Fair testing:** All three methods use the same shop, $\gamma = 0.95$, start stock = 5, the same scoring rule, and the same 10 random seeds.
* **Legal orders:** A policy can never order more items than the shelf can hold. Also, the shop never ends, so cutting off a run after N days is only a time limit, not a terminal state.
* **Tools:** Use only Python and `numpy`.

### Assumptions
* **Same demand every day (Parts 1, 3, 4, 5):** Customer demand follows the same random distribution every day and does not change by season.
* **True tables are known (Parts 3, 5):** We know the exact `P` and `R` tables in this synthetic shop, so Value Iteration gives the true best score.
* **Good default settings for Q-learning (Parts 4, 5):** Starting with $\alpha = 0.5$ and $\varepsilon = 0.2$ works well enough without tuning every seed.
* **Fast simulator (Parts 2, 4, 6):** We can simulate 100,000 days in seconds, even though 100,000 days is about 274 years in a real shop.

### Why this split and rejected alternative
* **Why I chose this split:** Dividing by method (table-based vs. simulator sweep vs. experience learning) keeps the rules clean and shows what each method is allowed to know.
* **Rejected alternative:** I thought about splitting the task by experiment instead: (1) normal shop experiment, (2) delivery fee experiment, and (3) day budget experiment. I rejected this because I would have to repeat the same algorithm code in three places, and it would mix the algorithm logic with the test setup.

### Most important assumption
* **What hurts most if wrong:** Assuming that customer demand never changes and tables `P` and `R` are exact. If real demand changes over time or the tables are wrong, Value Iteration will trust bad numbers and give a poor policy, while Q-learning can adapt from new days.
