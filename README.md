# When Is "Simulate Before You Decide" Worth It? Online Elevator Dispatching with EWT Greedy

**Jungbin Oh** · DCCS309 Algorithms, Korea University · Fall 2026
Portfolio for the Team B2 project *Elevator Dispatching: Exhaustive Search vs. Greedy-based Dispatching*

> **▶ Presentation video (mandatory):** https://www.youtube.com/watch?v=2ujhzcLB1ms
> **My part:** the three dispatching heuristics, Nearest-Car, EWT Greedy and Local Search ([`algorithms/`](algorithms/)), and their hand-calculated tests ([`tests/`](tests/))

---

## TL;DR

A building controller must assign each new elevator call **immediately**, without knowing future calls. I implemented three heuristics and compared them with the exact optimum on 480 generated inputs (30 seeds × 8 sizes × 2 traffic patterns):

- **Distance is a poor proxy for waiting time.** Nearest-Car is **115 % (normal) to 279 % (peak)** above the optimum at N = 10.
- **One simulation per candidate car fixes most of it.** EWT Greedy recovers **71 % (normal) to 82 % (peak)** of the gap between Nearest-Car and the optimum, in **1.7 ms** instead of the exact search's **4.4 s**.
- **The objective matters as much as the algorithm.** Scoring a car by the *average wait of all passengers* instead of *the new passenger's wait* lowers the mean wait by **21 %** and the worst wait by **17 %** at N = 50 (normal).
- **Hindsight helps the mean but can hurt the worst case.** Local Search never lost to EWT on average wait (0 of 480 inputs), but it **raised the maximum wait in 39 of 180** runs at N = 10, 20 and 50.

---

## 1. Problem

With destination control, a passenger enters the destination floor in the lobby and is told which car to take, so an assignment cannot be changed later.

> **Input:** M cars (floor, start position) and N requests `(time, origin, destination)` arriving over time.
> **Output:** one car per request.
> **Objective:** minimize the **average waiting time** (boarding time − request time). Maximum wait (fairness) and computation time are reported too.

Cars follow collective-control rules: keep direction, board only same-direction passengers, turn only when nothing is ahead. Defaults: 20 floors, 3 cars starting at floors 1, 10 and 20, 2 s per floor, 5 s per stop, no capacity limit.

**Why it is hard.** There are `M^N` assignments (59,049 for N = 10), and each one must be *simulated*, because one extra stop delays everyone already on board. Optimal car-call allocation is NP-hard (Bolat et al., 2013), and real controllers must answer within a fraction of a second (Sorsa, 2019).

## 2. My Solutions

All three functions share the team's interface `algorithm(config, elevators, requests) -> list[int]` and are scored by one shared simulator.

| Algorithm | Information | Decision rule | Cost |
|---|---|---|---|
| [Nearest-Car](algorithms/nearest_car.py) | Online | Closest car to the call floor | 1 simulation pass + N·M comparisons |
| [EWT Greedy](algorithms/ewt_greedy.py) | Online | Try every car, simulate, keep the best | N·M simulations ≈ O(N²M) |
| [Local Search](algorithms/local_search.py) | Offline | Start from EWT, move single requests while total wait drops | EWT + N(M−1) simulations per pass |

### 2.1 Nearest-Car: the traditional baseline
Implementation choices:
- **Incremental simulation.** The simulator advances to each call time, reads the car states and commits the assignment, so it runs once instead of once per request.
- **Moving cars.** A moving car is located at the last floor it left.
- **Ties.** A tie goes to the lower car id.

Its blind spot is that distance ignores direction and workload. In one of my tests, cars wait at floors 5 and 15 and P0 (5 → 20) boards car 0. When P1 calls from floor 6 one second later, Nearest-Car picks car 0, one floor away but busy until floor 20, and **P1 waits 67 s**. EWT picks the free car 9 floors away and **P1 waits 18 s**.

### 2.2 EWT Greedy: simulate before you decide
For each new request, EWT tries every car, simulates **only the requests seen so far plus this one**, and keeps the best car. Future requests are never passed in, so it is a genuine online algorithm; a test fixes this by checking that appending future requests never changes earlier assignments.

**Design decision: what should "best" mean?** The original proposal scored a car by the **new passenger's** estimated wait (`objective="new"`). I made the default the **average wait over all assigned passengers** (`objective="total"`), because adding a stop for the new passenger also delays everyone already assigned to that car. Ties go to the new passenger's wait, then to the car id.

I re-ran both objectives on the team's final inputs (30 seeds each):

| Scenario, N | Avg wait: total / new (s) | Max wait: total / new (s) | "total" better / worse (of 30) |
|---|---|---|---|
| normal, 10 | **15.44** / 16.41 | **41.00** / 52.83 | 17 / 3 |
| normal, 20 | **20.13** / 22.57 | **61.60** / 78.43 | 20 / 8 |
| normal, 50 | **25.84** / 32.54 | **95.27** / 114.77 | 25 / 5 |
| peak, 10 | **11.74** / 12.02 | **32.70** / 34.40 | 2 / 0 |
| peak, 50 | **16.01** / 17.21 | **48.97** / 60.40 | 14 / 1 |

**Deduction.** The gap between the two objectives widens with N: −6 % at N = 10 and −21 % at N = 50 (normal). Larger N means more passengers already on each car, so the delay a new stop imposes on them, which `"new"` ignores, grows. The worst-case wait improves as well, so the `"total"` objective is not trading fairness for the mean here.

### 2.3 Local Search: fixing greedy's regrets
EWT must commit when a request arrives. Local Search sees the whole list and revisits those commitments:
1. Start from the complete EWT assignment.
2. For each request, try every other car and re-simulate the full input.
3. Keep a move as soon as the total wait drops (first improvement).
4. Stop after a pass with no improvement, or after 50 passes.

Because it only accepts improvements, **it can never be worse than EWT on average wait**, and a property test checks this on random inputs. In my 3-request unit test, moving R0 from car 1 to car 2 lowers the mean from **13.0 s to 9.3 s**. EWT could not make that move because R1 and R2 had not arrived when R0 was assigned.

## 3. Experimental Setup

The team's experiment pipeline (part C) ran every algorithm on the same inputs.

| Item | Setting |
|---|---|
| Sizes | N = 2, 4, 6, 8, 10, 20, 30, 50 |
| Traffic | **normal**: uniform origin/destination · **peak**: each request lobby → up with probability 0.8 |
| Arrivals | inter-arrival time uniform over 0–10 s |
| Repetitions | 30 seeds per (scenario, N) → 480 inputs |
| Exact baseline | Exhaustive search over all 3^N assignments for N ≤ 10 |
| Timing | assignment function only, 1-second-tick simulator, Apple M3, Python 3.12.4 |

All 1,740 valid assignments were re-scored and all 480 inputs regenerated from their seeds ([`verification.json`](results/final_30seeds/verification.json)).

## 4. Results

### 4.1 Waiting time
| Normal traffic | Peak traffic |
|---|---|
| ![normal average wait](results/final_30seeds/plots/normal_avg_wait.png) | ![peak average wait](results/final_30seeds/plots/peak_avg_wait.png) |

| N = 10 | Normal avg (s) | Gap to optimum | Peak avg (s) | Gap to optimum |
|---|---:|---:|---:|---:|
| Nearest-Car | 24.66 | 115.4 % | 28.35 | 279.3 % |
| EWT Greedy | 15.44 | 33.6 % | 11.74 | 53.9 % |
| Local Search | 14.01 | 20.4 % | 10.68 | 39.1 % |
| Exhaustive (optimum) | 11.74 | 0 % | 8.02 | 0 % |

The ranking Nearest-Car ≫ EWT ≥ Local Search ≥ Exhaustive holds at every N. At N = 50 (normal), Nearest-Car's mean wait is 49.04 s against 25.84 s for EWT and 22.40 s for Local Search.

### 4.2 Optimality gap
| Normal traffic | Peak traffic |
|---|---|
| ![normal gap](results/final_30seeds/plots/normal_optimality_gap.png) | ![peak gap](results/final_30seeds/plots/peak_optimality_gap.png) |

Peak traffic hurts Nearest-Car most. When most calls come from the lobby, the nearest car is usually the one already carrying people upward, and its gap peaks above 400 % at N = 6. EWT sees each car's planned stops and stays between 44 % and 68 % for N = 4–10.

### 4.3 Computation time
| Normal traffic (log scale) | Peak traffic (log scale) |
|---|---|
| ![normal runtime](results/final_30seeds/plots/normal_runtime_sec.png) | ![peak runtime](results/final_30seeds/plots/peak_runtime_sec.png) |

| Normal traffic | N = 10 | N = 50 |
|---|---:|---:|
| Nearest-Car | 0.06 ms | 0.26 ms |
| EWT Greedy | 1.70 ms | 20.5 ms |
| Local Search | 3.66 ms | 83.1 ms |
| Exhaustive | 4,437 ms | — |

**The measurements match the analysis.**
- **EWT:** 5× the requests cost **12×** the time (1.70 → 20.5 ms). That lies between linear and quadratic, as expected from N·M simulations whose length grows with N.
- **Exhaustive:** N = 8 → 10 costs **10.7×**, close to the 3² = 9× growth in candidates.
- **Speed ratio:** EWT is about **2,600×** faster than the exact search at N = 10.

## 5. Trade-offs and Discussion

### 5.1 How much of the optimum does a cheap online rule recover?
Take the waiting time Nearest-Car leaves above the optimum (N = 10) as the room for improvement.

| | Room (s) | EWT recovers | Local Search recovers |
|---|---:|---:|---:|
| Normal | 24.66 − 11.74 = 12.92 | **71 %** | **82 %** |
| Peak | 28.35 − 8.02 = 20.33 | **82 %** | **87 %** |

N·M simulations buy most of the achievable gain. The remaining 13–29 % costs either exponential time or knowledge of the future, and a real controller has neither. This is consistent with industry practice: Mitsubishi's DOAS controller allocates calls by predicted waiting and travel time.

### 5.2 Online vs. offline is a difference in information
Local Search and Exhaustive see the full request list, so part of the gap between EWT and the optimum is the **value of knowing the future**, not just "greedy vs. optimal". I therefore treat Local Search as a measuring tool, not a deployable controller: it shows how much hindsight would add on top of EWT.

### 5.3 Lower mean, higher worst case
Local Search minimizes total wait, so it may move one passenger to a much later pickup if that helps several others.

| Scenario, N | LS improved the mean over EWT | LS raised the maximum wait |
|---|---:|---:|
| normal, 10 / 20 / 50 | 12 / 26 / 25 of 30 | 3 / 6 / 7 of 30 |
| peak, 10 / 20 / 50 | 14 / 17 / 22 of 30 | 4 / 7 / 12 of 30 |

At peak traffic with N = 50, Local Search's mean maximum wait (54.83 s) is **higher** than EWT's (48.97 s). If fairness matters, the objective has to say so, for example with a max-wait penalty or a cap.

### 5.4 Why not reassign?
In the Q&A a classmate asked why assignments are fixed. Fixed assignment is a property of destination control: the passenger has already been told which car to take. It is also what lets the exhaustive search define a clean optimum. Allowing reassignment relaxes a constraint, so it can only match or improve the results. Here the EWT–Local Search difference is a rough indicator of what revisiting decisions can buy: 15.44 → 14.01 s at N = 10 and 25.84 → 22.40 s at N = 50 (normal traffic).

## 6. Verification of My Part
I wrote the tests before relying on any number. They live in [`tests/`](tests/) and all 27 pass.

- **Simulator rules (16 tests):** every collective-control rule and team clarification C1–C9 is a hand-calculated case, for example "join an ongoing stop without extending it" (C1) and "no decision between floors" (C8).
- **Nearest-Car:**
  - ties go to the lower id
  - a moving car counts as its last departed floor
  - the workload blind spot is reproduced
- **EWT:**
  - the prefix of an assignment is unchanged by future requests (online property)
  - the default objective is the total average, not the new passenger's wait
- **Local Search:**
  - it revises an earlier EWT assignment
  - it is never worse than EWT
- **Against brute force:** on small inputs, Exhaustive ≤ Local Search ≤ EWT.

```bash
python3 -m unittest discover -s tests -v
```

## 7. Limitations and Future Work
- **Simplified model:** 3 cars, 20 floors, integer seconds, no capacity, door or boarding time.
- **Synthetic traffic:** the 0.8 peak probability and 0–10 s arrivals are assumptions, not measured statistics.
- **Next steps:**
  - **Hall-button mode:** hide destinations until boarding and measure how much EWT loses.
  - **Fairness-aware objective:** add a max-wait penalty to EWT and Local Search.
  - **Energy:** add a second objective (Siikonen, 2024).
  - **Exact search beyond N ≈ 10:** use branch and bound with the assignment formulation of Ruokokoski et al. (2016).

## 8. Repository Structure and Credits
```
simulator.py          shared collective-control simulator          (teammate, part A)
algorithms/
  nearest_car.py      Nearest-Car                                  (me, part B)
  ewt_greedy.py       EWT Greedy                                   (me, part B)
  local_search.py     Local Search                                 (me, part B)
  exhaustive.py       exact baseline                               (teammate, part C)
  round_robin.py      interface example                            (teammate, part A)
tests/                hand-calculated simulator and algorithm tests (me, part B)
experiment/           input generation, runner, plots              (teammate, part C)
results/final_30seeds team's final 30-seed data and plots
```
This was a three-person team project (Team B2). The simulator and the experiment pipeline were written by my teammates, and the full team repository is [dlwngml123/elevator-dispatching](https://github.com/dlwngml123/elevator-dispatching). The objective comparison in §2.2 and the per-input Local Search counts in §5.3 are my own analysis for this portfolio.

```bash
python3 -m experiment.run --n 2 4 6 8 10 20 30 50 --seeds $(seq 0 29) \
  --max-assignments 59049 --output results/reproduced/results.csv
python3 -m experiment.plot results/reproduced/results.csv --output-dir results/reproduced/plots
```
Waiting times reproduce exactly from the seeds; timings depend on the machine.

## References
- Bolat, B., Altun, O., & Cortés, P. (2013). A particle swarm optimization algorithm for optimal car-call allocation in elevator group control systems. *Applied Soft Computing, 13*(5), 2633–2642.
- Ruokokoski, M., Sorsa, J., Siikonen, M.-L., & Ehtamo, H. (2016). Assignment formulation for the Elevator Dispatching Problem with destination control and its performance analysis. *European Journal of Operational Research, 252*(2), 397–406.
- Siikonen, M.-L. (1997). Customer service in an elevator system during up-peak. *Transportation Research Part B, 31*(2), 127–139.
- Siikonen, M.-L. (2024). Current and future trends in vertical transportation. *European Journal of Operational Research, 319*(2), 361–372.
- Sorsa, J. (2019). Real-time algorithms for the bilevel double-deck elevator dispatching problem. *EURO Journal on Computational Optimization, 7*(1), 79–122.
- Mitsubishi Electric. *AI-2200C elevator group control system with destination oriented allocation (DOAS)*, product catalog.
