# Unit 3: search, local search and genetic algorithms

Sources: Praveen's 2026 decks *Search* and *Informed Search* (AIMA chapter 3), and the 2022 AIMA deck *Heuristic and Local Search, GA* (AIMA chapter 4). The 2027 syllabus names local search and genetic algorithms; the 2026 lectures also taught uninformed search and A*, so both are here.

Search did not come up on the 2025 or 2026 midsems (both are on the [midsem page](midsem.html)), which were about Units 1 and 2.

## Search problems

When the environment is **fully observable, deterministic, discrete and known**, a solution is a fixed sequence of actions, and the agent can work it out before acting. Example: driving from Arad to Bucharest on the AIMA map of Romania. Because each action has a single known outcome, the agent can ignore its percepts while it executes the plan.

A problem is defined by:

- an **initial state**,
- the **actions** available in each state,
- a **transition model** $\text{Result}(s, a)$,
- a **goal test**,
- a **step cost** $c(s, a, s')$; a path's cost is the sum of its step costs.

**Search tree.** The root is the start state, the branches are actions, and the nodes are states. **Expanding** a node generates its children. The set of generated-but-unexpanded leaves is the **frontier**.

**Tree search vs graph search.** Tree search can revisit states (Arad → Sibiu → Arad, a *loopy path*) and follow *redundant paths* (two routes to the same state). **Graph search** keeps an **explored set** (a hash table of expanded states) and doesn't add a child whose state is already explored or on the frontier. The frontier **separates** the explored region from the unexplored one.

**A node** stores its state, its parent, the action that produced it, and its path cost $g$: $\text{child.g} = \text{parent.g} + c(\text{parent.state}, a)$. A *node* is a data structure in the tree; a *state* is a configuration of the world.

### Measuring performance

- **Complete**: does it always find a solution if one exists?
- **Optimal**: does it find a least-cost solution?
- **Time**: nodes generated. **Space**: most nodes stored at once.

These are measured with $b$ = branching factor, $d$ = depth of the shallowest goal, and $m$ = maximum depth of the state space.

## Uninformed search

These strategies use nothing but the problem definition. They differ only in **which frontier node to expand next**.

| Strategy | Frontier | Complete? | Optimal? | Time | Space |
|---|---|---|---|---|---|
| Breadth-first (BFS) | FIFO queue | yes (finite $b$) | yes if step costs are equal | $O(b^d)$ | $O(b^d)$ |
| Uniform-cost (UCS) | priority queue on $g$ | yes if costs $\ge\epsilon>0$ | **yes** | $O(b^{1+\lfloor C^*/\epsilon\rfloor})$ | same |
| Depth-first (DFS) | LIFO stack | graph search in a finite space: yes; tree search: no (loops) | no | $O(b^m)$ | $O(bm)$ (tree search) |
| Depth-limited (limit $\ell$) | stack, cut at depth $\ell$ | no if $\ell<d$ | no if $\ell>d$ | $O(b^\ell)$ | $O(b\ell)$ |
| Iterative deepening (IDS) | DFS with $\ell = 0, 1, 2, \dots$ | yes | yes if step costs are equal | $O(b^d)$ | $O(bd)$ |
| Bidirectional | two BFS frontiers | yes | yes (with extra checks) | $O(b^{d/2})$ | $O(b^{d/2})$ |

Points the slides stress:

- **BFS** applies the goal test when a node is **generated**: the shallowest goal is found first. Memory is the real problem, not time.
- **UCS** applies the goal test when a node is **selected for expansion**, not when it is generated. A goal generated early might be reached later by a cheaper path, and only when it comes off the queue is its path known to be cheapest. UCS assumes non-negative step costs (at least some $\epsilon > 0$, or zero-cost loops never end). With equal step costs it behaves like BFS.
- **DFS** is popular because it needs so little memory, but it can return a deep, non-optimal goal first.
- **Depth limits** can come from the problem. Romania has 20 cities, so no path needs more than 19 steps; in fact every city is within 9 steps of every other (the map's *diameter*).
- **IDS** combines DFS's memory with BFS's completeness and optimality. Regenerating the shallow levels costs little:
$$N(\text{IDS}) = d\,b + (d-1)\,b^2 + \dots + 1\cdot b^d = O(b^d).$$
For $b = 10$, $d = 5$: $50 + 400 + 3000 + 20{,}000 + 100{,}000 = 123{,}450$ nodes, against $111{,}110$ for BFS. IDS is the method of choice for large spaces with unknown depth.
- **Bidirectional** search runs forward from the start and backward from the goal, because $b^{d/2} + b^{d/2} \ll b^d$. It needs predecessors to search backward, and it struggles when the goal is described abstractly ("no queen attacks another"). With several goals, add a dummy goal whose predecessors are the real goals.

## Informed (heuristic) search

**Best-first search** expands the frontier node with the lowest **evaluation function** $f(n)$. Most use a **heuristic** $h(n)$: an estimate of the cheapest cost from $n$ to a goal, with $h(\text{goal}) = 0$. For Romania, $h_{SLD}(n)$ is the straight-line distance to Bucharest; $h_{SLD}(\text{Arad}) = 366$.

### Greedy best-first: $f(n) = h(n)$

Greedy best-first expands whichever node *looks* closest to the goal. It is **not optimal**: from Arad it goes Sibiu (253) → Fagaras (176) → Bucharest (0), cost $140 + 99 + 211 = 450$, while the best route costs 418. Tree search is **incomplete** (it can loop Iasi → Neamt → Iasi …); graph search is complete in finite spaces. Time and space are $O(b^m)$ in the worst case, but a good heuristic cuts this down dramatically.

### A*: $f(n) = g(n) + h(n)$

$$\boxed{f(n) = g(n) + h(n)}$$

$f(n)$ estimates the cost of the cheapest solution **through** $n$. A* is UCS with $g$ replaced by $g + h$.

**Admissible**: $h(n)\le h^*(n)$ for every $n$, where $h^*$ is the true cost to the goal. It never overestimates (it is optimistic). $h_{SLD}$ is admissible, since no road is shorter than a straight line.

**Consistent (monotone)**: for every node $n$, action $a$ and successor $n'$,
$$\boxed{h(n)\le c(n,a,n') + h(n')}$$
This is a triangle inequality. Every consistent heuristic is admissible. Most natural admissible heuristics are also consistent.

**Optimality.**

- Tree search A* is optimal if $h$ is **admissible**.
- Graph search A* is optimal if $h$ is **consistent**.

**Proof (graph search, consistent $h$).**

1. *$f$ never decreases along a path.* If $n'$ is a successor of $n$: $f(n') = g(n) + c(n,a,n') + h(n')\ge g(n) + h(n) = f(n)$, by consistency.
2. *When A* selects $n$ for expansion, the optimal path to $n$ has been found.* If not, some frontier node $n''$ would lie on the optimal path to $n$ (the frontier separates explored from unexplored). By step 1, $f(n'') < f(n)$, so $n''$ would have been chosen first.
3. So nodes are expanded in non-decreasing order of $f$. The first goal selected has $f = g$ (because $h = 0$ at a goal) and is optimal; any later goal costs at least as much.

**Proof (tree search, admissible $h$).** Suppose a suboptimal goal $G_2$ is on the frontier, and $n$ is a frontier node on an optimal path to the optimal goal $G$. Then $f(G_2) = g(G_2) > g(G) = C^*$. Since $h$ is admissible, $f(n) = g(n) + h(n)\le g(n) + h^*(n) = C^*$. So $f(n) < f(G_2)$, and A* expands $n$ before $G_2$. It never selects $G_2$.

**Properties.** A* expands every node with $f(n) < C^*$, some with $f(n) = C^*$, and none with $f(n) > C^*$. It is complete, optimal, and **optimally efficient**: for a given consistent heuristic, no other optimal algorithm is guaranteed to expand fewer nodes. Any algorithm that skips a node with $f < C^*$ risks missing the optimum. Still, the number of nodes with $f < C^*$ is usually exponential (with relative error $\epsilon = (h^*-h)/h^*$ and constant step costs, about $O(b^{\epsilon d})$), and A* usually runs out of **memory** before time. Hence IDA*, RBFS and SMA*.

### Designing heuristics

8-puzzle, AIMA start state (7 2 4 / 5 _ 6 / 8 3 1):

- $h_1$ = number of misplaced tiles $= 8$.
- $h_2$ = total Manhattan distance of tiles from their goal squares $= 3+1+2+2+2+3+3+2 = 18$.

Both are admissible. $h_2(n)\ge h_1(n)$ everywhere, so $h_2$ **dominates** $h_1$ and expands fewer nodes. At depth 12: IDS 3,644,035 nodes, A*($h_1$) 227, A*($h_2$) 73. At depth 24: IDS too many, A*($h_1$) 39,135, A*($h_2$) 1,641.

**Relaxed problems.** The exact cost of a problem with fewer restrictions is an admissible heuristic for the original. If a tile could jump anywhere, $h_1$ would be the exact cost. If it could slide to any adjacent square, occupied or not, $h_2$ would be.

## Local search

In many optimisation problems the **path doesn't matter**: the goal state itself is the answer (8-queens, VLSI layout, timetables). **Local search** keeps one (or a few) **complete configurations** and repeatedly moves to a neighbour. It uses almost no memory and works in huge or continuous spaces.

**State-space landscape.** Picture states laid out with the objective as height. We want the **global maximum** (or the global minimum, if the objective is a cost). The obstacles:

- **Local maximum**: a peak lower than the global one.
- **Ridge**: a sequence of local maxima that are hard to move along with single steps.
- **Plateau** (or **shoulder**): a flat region, where there is no uphill direction to follow.

### Hill climbing

"An absent-minded blind man climbing a hill": move to the best neighbour, and stop when no neighbour is better.

```
current = initial state
loop:
  neighbour = highest-valued successor of current
  if value(neighbour) <= value(current): return current
  current = neighbour
```

**8-queens.** Put one queen in each column. A neighbour moves one queen within its column, giving $8\times7 = 56$ neighbours. The cost is $h$ = number of attacking pairs; minimise it. A random start in AIMA has $h = 17$; hill climbing can get stuck at a local minimum like $h = 1$. From random starts, steepest-ascent hill climbing solves only **14%** of instances, but those take about 4 steps (about 3 to get stuck).

Variants:

- **Steepest ascent**: take the best neighbour (above).
- **Stochastic**: pick randomly among the uphill moves, with probability proportional to how steep they are.
- **First-choice**: generate random neighbours until one is better. Good when there are thousands of neighbours.
- **Sideways moves**: allow a limited number of equal-value moves, to cross shoulders. This raises 8-queens success to 94%.
- **Random-restart**: run from new random starts until a solution is found. It is complete with probability 1. If each run succeeds with probability $p$, the expected number of restarts is $1/p$ (about 7 for 8-queens).

### Simulated annealing

Escape local optima by sometimes accepting **bad** moves, less often as time goes on.

```
for t = 1, 2, ...:
  T = schedule(t);  if T == 0: return current
  next = a random successor of current
  ΔE = value(next) - value(current)
  if ΔE > 0: current = next
  else: current = next with probability e^(ΔE / T)
```

$$\boxed{P(\text{accept a worse move}) = e^{\Delta E/T},\quad \Delta E<0}$$

- At high **temperature** $T$, almost any move is accepted (a random walk). As $T\to0$, it becomes hill climbing.
- A bigger drop $|\Delta E|$ means a smaller chance of acceptance.
- If $T$ is lowered **slowly enough**, simulated annealing finds a global optimum with probability approaching 1. It is used in VLSI layout and airline scheduling.

### Local beam search

Keep $k$ states instead of one. Start with $k$ random states. Each round, generate all successors of all $k$ states; stop if one is a goal, otherwise keep the **best $k$ of the whole pool**.

This is **not** $k$ independent restarts: information is shared, because good states attract the search. The risk is that the $k$ states crowd into one region. **Stochastic beam search** instead picks $k$ successors at random, with probability increasing with their value, which keeps diversity. It is natural selection with asexual reproduction.

## Genetic algorithms

A GA is stochastic beam search where successors come from **combining two parents** (sexual reproduction).

1. **Encoding**: each individual is a string over a finite alphabet (a **chromosome**). For 8-queens, 8 digits give each column's queen row, e.g. `24748552`.
2. **Population**: start with $k$ random individuals.
3. **Fitness function**: higher means better. For 8-queens, the number of **non-attacking** pairs of queens: the minimum is 0 and the maximum is $\binom82 = 28$, which is a solution.
4. **Selection**: choose parents with probability increasing with fitness.
   - **Roulette wheel** (fitness-proportionate): $P(i) = f_i/\sum_j f_j$.
   - **Tournament**: pick $t$ at random and keep the fittest.
5. **Crossover**: choose a crossover point at random; the child takes the first part from one parent and the rest from the other. Single-point, two-point and uniform crossover are all common.
6. **Mutation**: with small probability, change each position at random. This keeps diversity and lets the search reach values that are missing from the whole population.
7. **Elitism** (optional): copy the best few individuals unchanged into the next generation, so the best fitness never drops.

Repeat until an individual is fit enough, or until a set number of generations has passed.

**AIMA's 8-queens example.** Four individuals with fitness 24, 23, 20 and 11 (total 78) are selected with probability $24/78 = 31\%$, $23/78 = 29\%$, $20/78 = 26\%$ and $11/78 = 14\%$.

**Why crossover helps.** Early on, the population is diverse, so crossover makes big jumps. Later, when individuals are similar, the steps get smaller, like annealing. Crossover helps most when blocks of the string (**schemas**) are meaningful on their own: for 8-queens, a few queens in good positions. It works best when the encoding keeps related genes close together.

**Parameters to tune**: population size, crossover rate (typically 0.6–0.9), mutation rate (typically about $1/L$ for strings of length $L$), selection pressure, number of elite individuals, and when to stop. Too little mutation leads to **premature convergence** (everyone becomes the same). Too much turns the GA into random search.

**Function optimisation.** To maximise $f(x)$ on $x\in[0, 31]$, encode $x$ as a 5-bit string with fitness $f(x)$. Run selection, crossover and mutation on the bit strings.

## Worked problems: Unit 3

**U3.1.** Run A* (graph search, $h_{SLD}$) from Arad to Bucharest. Show the frontier after each expansion. Romania roads: Arad–Sibiu 140, Arad–Timisoara 118, Arad–Zerind 75, Sibiu–Fagaras 99, Sibiu–Rimnicu Vilcea 80, Sibiu–Oradea 151, Rimnicu Vilcea–Pitesti 97, Rimnicu Vilcea–Craiova 146, Fagaras–Bucharest 211, Pitesti–Bucharest 101, Pitesti–Craiova 138. $h_{SLD}$: Arad 366, Sibiu 253, Timisoara 329, Zerind 374, Fagaras 176, Rimnicu Vilcea 193, Oradea 380, Pitesti 100, Craiova 160, Bucharest 0.

*Solution.* Each entry is $f = g + h$.

1. Expand Arad. Frontier: Sibiu $140+253 = 393$, Timisoara $118+329 = 447$, Zerind $75+374 = 449$.
2. Expand Sibiu (393). Add Rimnicu Vilcea $220+193 = 413$, Fagaras $239+176 = 415$, Oradea $291+380 = 671$. Arad is explored, so skip it.
3. Expand Rimnicu Vilcea (413). Add Pitesti $317+100 = 417$, Craiova $366+160 = 526$.
4. Expand Fagaras (415). Add Bucharest $450+0 = 450$.
5. Expand Pitesti (417). Bucharest via Pitesti costs $418$, which is better than 450, so replace it. Craiova via Pitesti is $455+160 = 615$, worse than 526, so ignore it.
6. The lowest $f$ is now Bucharest at 418. **Expand it: it's the goal**, so stop.

Path: Arad → Sibiu → Rimnicu Vilcea → Pitesti → Bucharest, cost **418**. Bucharest was *generated* at step 4 with cost 450, but A* only stops when the goal is *selected* for expansion. That is why it finds the cheaper route.

**U3.2.** Run greedy best-first search on the same problem. Is the answer optimal?

*Solution.* Arad → Sibiu (lowest $h$ among Sibiu 253, Timisoara 329, Zerind 374) → Fagaras (176, lower than Rimnicu Vilcea 193 and Oradea 380) → Bucharest (0). Cost $140+99+211 = 450 > 418$: **not optimal**. Greedy search ignores the cost already paid, $g$.

**U3.3.** Why does UCS test for the goal on expansion, while BFS tests on generation?

*Solution.* With unequal step costs, the first path that *generates* the goal may not be the cheapest. A cheaper path through a node still on the queue may reach it later. When the goal is popped from the priority queue, every cheaper path has already been considered, so its cost is optimal. With equal costs (BFS), the shallowest goal is the cheapest, so testing on generation is safe and saves a level of expansion.

**U3.4.** Show that every consistent heuristic is admissible.

*Solution.* Induct on $k$, the number of steps on an optimal path from $n$ to a goal. If $k = 0$, $n$ is a goal and $h(n) = 0 = h^*(n)$. Otherwise let $n'$ be the next node on that optimal path, so $h^*(n) = c(n,a,n') + h^*(n')$. By consistency and then the induction hypothesis, $h(n)\le c(n,a,n') + h(n')\le c(n,a,n') + h^*(n') = h^*(n)$.

**U3.5.** In simulated annealing, a move makes the objective worse by 4. What is the probability of accepting it at $T = 10$, $T = 2$ and $T = 0.5$?

*Solution.* $P = e^{\Delta E/T}$ with $\Delta E = -4$:

- $T = 10$: $e^{-0.4}\approx0.670$
- $T = 2$: $e^{-2}\approx0.135$
- $T = 0.5$: $e^{-8}\approx0.0003$

Early on (hot), bad moves are common; late (cold), almost never.

**U3.6.** A GA population for 8-queens has fitness values 24, 23, 20, 11. (a) Find each individual's roulette-wheel selection probability. (b) Parents `32752411` and `24748552` cross over after position 3. Give the children. (c) Why is mutation needed?

*Solution.* (a) Total $= 78$: $24/78\approx0.31$, $23/78\approx0.29$, $20/78\approx0.26$, $11/78\approx0.14$.

(b) Children: `327` + `48552` = `32748552`, and `247` + `52411` = `24752411`.

(c) Crossover only recombines values that some parent already has. If every individual has, say, a 1 in position 5, no crossover can produce anything else there. Mutation reintroduces lost values, keeps diversity and prevents premature convergence.

**U3.7.** Compare local beam search with $k$ states against $k$ random restarts of hill climbing.

*Solution.* Restarts are independent: each run knows nothing about the others. In beam search, the $k$ states share one pool of successors and only the best $k$ survive, so the search moves to wherever progress is being made. The drawback is that the beam can collapse into one small region; stochastic beam search counters this by sampling successors in proportion to their value.

**U3.8.** With $b = 10$, $d = 6$, at roughly 1 KB per node, how much memory do BFS and IDS need?

*Solution.* BFS stores $O(b^d)\approx10^6$ nodes, about **1 GB**. IDS stores $O(bd) = 60$ nodes, about **60 KB**. This is why memory, not time, is what limits BFS.
