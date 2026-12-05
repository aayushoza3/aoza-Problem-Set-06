# CMPS 6610 Problem Set 6
## Answers

**Name:** Aayush Oza


Place all written answers from this assignment here for easier grading.




- **1a. (7 pts)**

Let $X$ be the number of comparisons Quicksort makes. The expected value is the standard $E[X] = 2n\ln n \approx 1.39\, n\log_2 n$.

Markov's inequality needs $X \ge 0$, which holds since a comparison count is never negative. Setting $\alpha = cn^2$ for a constant $c > 0$:

$$P[X \ge cn^2] \le \frac{E[X]}{cn^2} = \frac{2n\ln n}{cn^2} = \frac{2\ln n}{cn} = O\!\left(\frac{\log n}{n}\right)$$

So the probability of quadratic behavior vanishes as $n$ grows, at roughly $\log n / n$. For $n = 10^6$ that is on the order of $10^{-5}$.

Quadratic Quicksort is possible, since a run of terrible pivots is never ruled out, but it is vanishingly unlikely on a random pivot choice.




- **1b. (8 pts)**

Same inequality, with $\alpha = 10cn\ln n$:

$$P[X \ge 10cn\ln n] \le \frac{E[X]}{10cn\ln n} = \frac{2n\ln n}{10cn\ln n} = \frac{1}{5c}$$

The $n$ and $\ln n$ terms cancel completely, which is the interesting part. The bound depends only on $c$ and not on the input size at all.

At $c = 1$ the chance of exceeding $10n\ln n$ comparisons is at most $20\%$; at $c = 10$ it is at most $2\%$.

On concentration: the work is tightly concentrated around its expectation in the sense that exceeding a constant multiple of $n\ln n$ becomes arbitrarily unlikely as that multiple grows, and the bound holds uniformly in $n$. Quicksort does not merely average out to $n\log n$, it is $n\log n$ on essentially every run.

That said, Markov is a weak tool here. It uses only the mean, so it gives a $1/c$ decay. The true concentration is far sharper, exponential in $c$, which Chernoff bounds or a direct analysis of the recursion depth would show. Markov is enough to establish that the tail is thin, not enough to say how thin.




- **2a. (10 pts)**

Run $A$ repeatedly and use the checker $C$ to recognise a correct answer when one appears.

```
A'(I, delta):
  t = ceil( ln(1 - delta) / ln(1 - epsilon) )
  repeat t times:
      out = A(I)
      if C(out) says correct:
          return out
  return out        # best effort after t failures
```

The runs are independent, so all $t$ failing has probability $(1-\epsilon)^t$. For a success probability of at least $\delta$:

$$1 - (1-\epsilon)^t \ge \delta \quad\Longleftrightarrow\quad t \ge \frac{\ln(1-\delta)}{\ln(1-\epsilon)}$$

Each iteration costs one run of $A$ plus one check, both $O(W(n))$, so

$$W_{A'} = O\!\left(W(n)\cdot\frac{\ln(1-\delta)}{\ln(1-\epsilon)}\right) = O\!\left(\frac{W(n)}{\epsilon}\ln\frac{1}{1-\delta}\right)$$

using $\ln(1-\epsilon) \approx -\epsilon$ for small $\epsilon$. The cost is linear in $1/\epsilon$ and only logarithmic in how close to certainty you want to get, so pushing $\delta$ from $0.99$ to $0.999$ costs one extra factor of $\ln 10$. This is still a Monte Carlo algorithm: the worst-case work is bounded but correctness is not guaranteed.




- **2b. (10 pts)**

Drop the cap on iterations and just keep going until the checker passes.

```
A''(I):
  loop forever:
      out = A(I)
      if C(out) says correct:
          return out
```

This always returns a correct answer, because nothing is returned until $C$ confirms it. The trade is that the work is now a random variable rather than bounded.

The number of iterations is geometric with success probability $\epsilon$, so the expected count is $1/\epsilon$. Each iteration is $O(W(n))$:

$$E[W_{A''}] = O\!\left(\frac{W(n)}{\epsilon}\right)$$

This converts a Monte Carlo algorithm into a Las Vegas one: always right, with the uncertainty moved from the output into the runtime. The conversion needs the efficient checker. Without $C$ there would be no way to tell a correct run from a wrong one, and the whole approach collapses.




- **3b. (5 pts)**

Times in milliseconds, best of one run each, on random permutations and then on already sorted input. `ssort` is skipped past $20{,}000$ because it was already taking seconds.

**Random permutations**

| n | qsort-fixed-pivot | qsort-random-pivot | ssort |
|---|---|---|---|
| 100 | 0.067 | 0.079 | 0.095 |
| 200 | 0.159 | 0.149 | 0.310 |
| 500 | 0.435 | 0.456 | 2.450 |
| 1000 | 0.897 | 0.990 | 8.604 |
| 2000 | 1.977 | 2.233 | 33.902 |
| 5000 | 5.547 | 6.159 | 214.628 |
| 10000 | 12.176 | 13.006 | 1070.508 |
| 20000 | 36.054 | 35.812 | 3764.615 |
| 50000 | 67.536 | 76.429 | skipped |
| 100000 | 155.979 | 176.456 | skipped |

**Already sorted**

| n | qsort-fixed-pivot | qsort-random-pivot | ssort |
|---|---|---|---|
| 100 | 0.730 | 0.092 | 0.084 |
| 200 | 1.224 | 0.158 | 0.291 |
| 500 | 6.977 | 0.464 | 1.672 |
| 1000 | 27.794 | 1.066 | 6.925 |
| 2000 | 123.742 | 2.059 | 31.548 |
| 5000 | 816.563 | 6.348 | 184.849 |
| 10000 | 3234.615 | 11.427 | 685.893 |
| 20000 | 12878.278 | 24.389 | 3077.246 |
| 50000 | too slow | 78.097 | skipped |
| 100000 | too slow | 150.559 | skipped |

On random input both Quicksort variants behave identically and match $O(n\log n)$: doubling $n$ a bit more than doubles the time, and the fixed pivot is no worse than the random one because a random permutation already gives a random pivot. `ssort` is clearly quadratic, going $214 \to 1070 \to 3764$ for successive doublings, roughly $4\times$ each time, and it is three orders of magnitude slower by $n = 20{,}000$.

Sorted input is where the two variants separate. The fixed pivot always picks the minimum, so every partition peels off exactly one element and the recursion becomes $n$ levels deep doing $O(n)$ work each. The measurements confirm $\Theta(n^2)$: $123.7 \to 816.6 \to 3234.6 \to 12878.3$, almost exactly $4\times$ per doubling. At $n = 50{,}000$ it stopped being worth waiting for. The random pivot is essentially unchanged from the random-input table, $150.6$ ms against $176.5$ ms at $n = 100{,}000$, because its pivot quality has nothing to do with the input order.

So the input distribution matters only for the deterministic variant. Randomizing the pivot removes the dependence on input order entirely, which is the whole point: the worst case stops being a property of the input and becomes a property of the coin flips.

One practical note, the fixed-pivot variant also hits Python's recursion limit on sorted input past about $n = 1000$, since the recursion depth equals $n$ there rather than $O(\log n)$.




- **3c. (5 pts)**
Against Python's built-in `sorted`, which is Timsort:

| n | qsort-random (random input) | Timsort (random input) | qsort-random (sorted input) | Timsort (sorted input) |
|---|---|---|---|---|
| 1000 | 0.990 | 0.079 | 1.066 | 0.008 |
| 5000 | 6.159 | 0.497 | 6.348 | 0.033 |
| 10000 | 13.006 | 1.382 | 11.427 | 0.063 |
| 20000 | 35.812 | 2.264 | 24.389 | 0.108 |
| 50000 | 76.429 | 6.671 | 78.097 | 0.365 |
| 100000 | 176.456 | 18.464 | 150.559 | 0.919 |

On random input Timsort is about $10\times$ faster. Both are $O(n\log n)$, so this is a constant factor, and most of it is that Timsort is C running on a contiguous array while my Quicksort is interpreted Python building three new lists at every level. The gap stays roughly flat as $n$ grows, which is what a constant-factor difference looks like.

Sorted input is a different story. Timsort takes $0.919$ ms on $100{,}000$ sorted elements against $150.6$ ms for random-pivot Quicksort, about $160\times$ faster. That is not a constant factor, it is a different asymptotic. Timsort scans for already ordered runs first, finds the whole array is one run, and finishes in $O(n)$. Quicksort has no such shortcut and does its full $O(n\log n)$ regardless.

The takeaway is that random pivoting buys protection against adversarial input but nothing on favorable input, whereas an adaptive algorithm like Timsort exploits existing order and gets faster. Real data is often partly sorted, which is a large part of why Timsort is the library default.

