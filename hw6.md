## Homework 6: Statistics, Recap

**Due:  Friday, April 17th**  

(Your answers are due at 11:59 PM on the date above. Your submission should be a <u>PDF file</u> via GradeScope. Please see Piazza for further instructions. These instructions will tell you how to create a Markdown document, and how to convert it into a PDF file.)

**Note.**  <u>As per course policy, discussing the concepts behind the problems is OK, but you must write up the answers entirely by yourself.</u> Please see the course policy document (available on Canvas) for details. The document also contains course policies on the use of LLMs.

### Problem 1. (20 points)

Candidates $A$ and $B$ running in an election. You know that $p$ fraction of the population supports $A$ and $(1-p)$ fraction supports $B$, but you don't know the value of $p$.

Suppose you choose a random person from the population and ask who they support. You set the random variable $X$ to be $1$ if they support $A$ and $0$ if they support $B$. 

(a) (4 points) What is $\mathbb{E}[X]$?

**Answer:**

$X$ is a Bernoulli random variable where $X = 1$ with probability $p$ and $X = 0$ with probability $(1-p)$.

$$\mathbb{E}[X] = 1 \cdot p + 0 \cdot (1-p) = p$$

(b) (8 points) Suppose you repeat this process $m$ times, obtaining $X_1, X_2, \dots, X_m$, where each $X_i$ is independent of all the other $X_j$'s. Define 
$$f = \frac{X_1 + X_2 + \dots + X_m}{m}.$$

Calculate the mean squared error, $\mathbb{E}[(f-p)^2]$ of the estimator. (Use the formula bias-square + variance, what is the bias? and what is the variance?) 

[*Hint.* You can use the fact that the variance of $Ber(p)$ is $p(1-p)$.]

**Answer:**

MSE = (bias)² + variance

**Bias:** 
$$\mathbb{E}[f] = \mathbb{E}\left[\frac{X_1 + X_2 + \dots + X_m}{m}\right] = \frac{1}{m}\sum_{i=1}^m \mathbb{E}[X_i] = \frac{m \cdot p}{m} = p$$

Bias = $p - p = 0$

**Variance:**
$$\text{Var}(f) = \text{Var}\left(\frac{X_1 + X_2 + \dots + X_m}{m}\right) = \frac{1}{m^2} \sum_{i=1}^m \text{Var}(X_i) = \frac{m \cdot p(1-p)}{m^2} = \frac{p(1-p)}{m}$$

**MSE:**
$$\mathbb{E}[(f-p)^2] = 0^2 + \frac{p(1-p)}{m} = \frac{p(1-p)}{m}$$

(c) (8 points) Suppose you want to conclude that $|f-p| \le 0.04$ with probabability $\ge 90\%$. How large would you need to pick $m$?  [*Hint.* You may want to use the fact that $p(1-p) \le 1/4$ for all $p$.]

**Answer:**

Using Chebyshev's inequality: $P(|f - p| \ge \epsilon) \le \frac{\text{Var}(f)}{\epsilon^2}$

We want $P(|f - p| \le 0.04) \ge 0.90$, so $P(|f - p| > 0.04) \le 0.10$.

$$P(|f - p| > 0.04) \le \frac{p(1-p)}{m \cdot (0.04)^2} \le 0.10$$

Using the hint that $p(1-p) \le 1/4$:
$$\frac{1/4}{m \cdot 0.0016} \le 0.10$$

$$\frac{0.25}{0.0016m} \le 0.10$$

$$m \ge \frac{0.25}{0.0016 \times 0.10} = \frac{0.25}{0.00016} = 156.25$$

So we need $m \ge 157$.

### Problem 2. (16 points)

In the first world war, back when tanks and soldiers defined a war, one of the problems was to figure out how many tanks the German army possessed. The textbook discusses this problem -- each tank was labeled with a "serial number", ranging from $1, \dots, M$, where $M$ is the number of tanks. By observing a *few* (say $n$) random tanks and their serial numbers, the goal is to estimate $M$.

For ease of calculations, let us make the problem continuous. We have $n$ samples $X_1, X_2, \dots, X_n$ drawn i.i.d. from $U(0, \theta)$ for some unknown $\theta$. The goal is to estimate $\theta$.

(a) (4 points) Consider the estimator 
$$f = \frac{2(X_1 + X_2 + \dots + X_n)}{n}.$$

Is $f$ an unbiased estimator for $\theta$?

**Answer:**

For $X_i \sim U(0, \theta)$, we have $\mathbb{E}[X_i] = \frac{\theta}{2}$.

$$\mathbb{E}[f] = \mathbb{E}\left[\frac{2(X_1 + X_2 + \dots + X_n)}{n}\right] = \frac{2}{n} \sum_{i=1}^n \mathbb{E}[X_i] = \frac{2}{n} \cdot n \cdot \frac{\theta}{2} = \theta$$

Yes, $f$ is an unbiased estimator for $\theta$.

(b) (6 points) I mentioned in class that $g = \max(X_1, X_2, \dots, X_n)$ is NOT an unbiased estimator, with some intuition why. But it turns out that a rescaling of it works.

First, compute the _cumulative_ density function of $g$. I.e., for any $t \in (0, \theta)$, compute the probability that $\max(X_1, X_2, \dots, X_n) \le t$.

[*Hint.* Follow the idea from HW 4: if the max is $\le t$ then _all_ the $X_i$ must be $\le t$, and these are independent!]

**Answer:**

For the max to be $\le t$, all the samples must be $\le t$:

$$P(g \le t) = P(X_1 \le t \text{ and } X_2 \le t \text{ and } \dots \text{ and } X_n \le t)$$

Since they're independent:
$$= P(X_1 \le t) \cdot P(X_2 \le t) \cdots P(X_n \le t)$$

For $X_i \sim U(0, \theta)$: $P(X_i \le t) = \frac{t}{\theta}$

So:
$$F_g(t) = \left(\frac{t}{\theta}\right)^n$$

(c) (6 points) Using this (and one more idea relating the CDF to the expected value), one can prove that $h$, defined to be equal to $\frac{n+1}{n} \cdot g$ is actually an unbiased estimator for $\theta$.

Now compare the two estimators $h$ and $f$ (both unbiased estimators of $\theta$) empirically. Take $n=20$ and take $\theta = 10$. By doing $k = 10,000$ trials, compute the average mean squared error $(f-\theta)^2$ and $(h-\theta)^2$. Repeat with $n=30, 40, 50, 100$ and report your results.

**Answer:**

Both estimators are unbiased, so MSE = Variance.

**For $f$:**
$$\text{Var}(f) = \frac{4}{n^2} \cdot n \cdot \text{Var}(X_i) = \frac{4n}{n^2} \cdot \frac{\theta^2}{12} = \frac{\theta^2}{3n}$$

**For $h$:**

The PDF of $g$ is $f_g(t) = \frac{nt^{n-1}}{\theta^n}$.

We can calculate $\mathbb{E}[g] = \frac{n\theta}{n+1}$ and $\mathbb{E}[g^2] = \frac{n\theta^2}{n+2}$, so:

$$\text{Var}(g) = \frac{n\theta^2}{n+2} - \left(\frac{n\theta}{n+1}\right)^2 = \frac{n\theta^2}{(n+1)^2(n+2)}$$

Then:
$$\text{Var}(h) = \left(\frac{n+1}{n}\right)^2 \text{Var}(g) = \frac{\theta^2}{n(n+2)}$$

**Computing the MSEs with $\theta = 10$:**

| n   | MSE(f) = 100/(3n) | MSE(h) = 100/(n(n+2)) |
|-----|-------------------|-----------------------|
| 20  | 1.6667           | 0.2273                |
| 30  | 1.1111           | 0.1042                |
| 40  | 0.8333           | 0.0595                |
| 50  | 0.6667           | 0.0385                |
| 100 | 0.3333           | 0.0098                |

Clearly $h$ performs way better than $f$ - the MSE is much smaller for all values of $n$.

### Problem 3. (8 points)

In class, we saw the main idea behind "maximum likelihood" estimation. This is a way of estimating parameters without "guessing" an estimator (as we have essentially done). 

Given data points $X_1, X_2, \dots, X_n$, that are generated from a distribution with parameter(s) $\theta$, for any given $\theta$, we can write down the _likelihood_ of "seeing" the data points $X_1, \dots, X_n$, _given_ that the true parameter is $\theta$. (The likelihood is defined as the product of the p.d.f. at the observed data points $X_1, \dots, X_n$.) We then find the $\theta$ that maximizes this likelihood.

Let us work this out for the simple case of Gaussians with _known_ variance. Suppose we know that data comes from $\mathcal{N}(\mu, 1)$ (i.e., variance is $1$), with an unknown $\mu$. Recall that the p.d.f. of such a Gaussian at point $z$ is
$$p_{\mu} (z) = \frac{1}{\sqrt{2\pi}} e^{-\frac{(z-\mu)^2}{2}}. $$

For a given set of data $X_1, X_2, \dots, X_n$, the _likelihood_ function:

$$L(X_1, X_2, \dots, X_n ~|~ \mu) = p_{\mu} (X_1) \times p_{\mu} (X_2) \times \dots \times p_{\mu} (X_n). $$

The nice thing about Gaussians is that this expression simplifies:

$$L(X_1, X_2, \dots, X_n ~|~ \mu) = \frac{1}{(2\pi)^{n/2}} \exp \left( - \frac{1}{2} \sum_i  (X_i - \mu)^2  \right) $$

Can you find the $\mu$ that *maximizes* this quantity?

[*Hint.* To maximize $\exp(-x)$, we must minimize $x$. Remember that $X_i$'s are given, and so you must find the $\mu$ that minimizes $\sum_i (X_i - \mu)^2$. ]

**Answer:**

To maximize $L(\mu)$, I need to maximize:
$$\exp \left( - \frac{1}{2} \sum_i  (X_i - \mu)^2  \right)$$

This means minimizing $S(\mu) = \sum_i (X_i - \mu)^2$.

Expanding:
$$S(\mu) = \sum_i X_i^2 - 2\mu\sum_i X_i + n\mu^2$$

Taking the derivative and setting equal to zero:
$$\frac{dS}{d\mu} = -2\sum_i X_i + 2n\mu = 0$$

$$\mu = \frac{1}{n}\sum_i X_i$$

Checking the second derivative: $\frac{d^2S}{d\mu^2} = 2n > 0$, so this is a minimum.

The MLE is $\hat{\mu} = \frac{1}{n}\sum_{i=1}^n X_i$ (just the sample mean).

### Problem 4. (6 points)

Now we'll step back from statistical estimation, and consider a simple puzzle. (This one is attributed to John von Neumann, one of the early pioneers in CS.)

Suppose you are given a biased coin with an _unknown_ bias. You have no time to really figure out the bias $p$, etc. Can you create a "fair coin" out of it? 

(a) (6 points) Consider the following procedure: toss the coin twice. If you get the sequence "HT", you call this outcome "heads". If you get the sequence "TH", you call the outcome "tails". If you get "HH" or "TT", you try again. 

Can you argue (at least informally) that the outcome is heads or tails with equal probability?

**Answer:**

Let $p$ be the probability of heads. For two tosses:
- $P(\text{HT}) = p(1-p)$
- $P(\text{TH}) = (1-p)p = p(1-p)$
- $P(\text{HH}) = p^2$
- $P(\text{TT}) = (1-p)^2$

Notice that $P(\text{HT}) = P(\text{TH})$ no matter what $p$ is!

When we only count HT or TH outcomes (and ignore HH/TT):
$$P(\text{"heads"} | \text{HT or TH}) = \frac{P(\text{HT})}{P(\text{HT}) + P(\text{TH})} = \frac{p(1-p)}{2p(1-p)} = \frac{1}{2}$$

$$P(\text{"tails"} | \text{HT or TH}) = \frac{P(\text{TH})}{P(\text{HT}) + P(\text{TH})} = \frac{p(1-p)}{2p(1-p)} = \frac{1}{2}$$

So even though the coin is biased, this procedure gives us a fair outcome.

(b) (4 points -- BONUS)  How many "trials" (pairs of tosses) do you expect to make, as a function of $p$, the bias of the coin?

**Answer:**

Each trial succeeds with probability:
$$P(\text{success}) = P(\text{HT or TH}) = p(1-p) + p(1-p) = 2p(1-p)$$

The number of trials follows a geometric distribution, so:
$$\mathbb{E}[\text{number of trials}] = \frac{1}{P(\text{success})} = \frac{1}{2p(1-p)}$$

---
