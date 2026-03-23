Sawyer Evans
u1537804

### Problem 1. (10 points)

Let $X, Y$ be random variables with distributions $\text{Unif}[-2,2]$ and $\text{Unif}[10,12]$ respectively. Answer the following questions, **by computing the corresponding values**.

a. Which is larger, $\text{Var}(X)$ or $\text{Var}(Y)$?
b. Which is larger, $\mathbb{E}[X^2]$ or $\mathbb{E}[Y^2]$?

### Problem 2. (6 points)

We saw in class that if $X$ is a random variable and if $\mu$ denotes $\mathbb{E}[X]$, then the variance is defined to be $\text{Var}(X) = \mathbb{E}[(X-\mu)^2]$. By expanding this term (using the formula for $(a-b)^2$ and using linearity of Expectation), prove that $\text{Var}(X) = \mathbb{E}[X^2] - \mu^2$.

### Problem 3. (12 points)

The famous "Cauchy-Schwartz" inequality says that for any $n$ real numbers $a_1, a_2, \dots, a_n$ , we have
$$ \left( \frac{a_1+a_2+ \dots + a_n}{n}\right)^2 \le \frac{a_1^2 + a_2^2 + \dots + a_n^2}{n}. $$

The goal of this problem is to give a proof of this inequality "via probability". Suppose for a moment that $a_i$ are all distinct. Define a (discrete) random variable $X$ that takes value $a_i$ with probability $1/n$, for all $1\le i \le n$.

[E.g., if $n=3$ and $(a_1, a_2, a_3)$ are $(-1, 0, 2)$, then $X$ takes each of the values $\{-1,0,2\}$ with prob. $1/3$ each.]

(a) (3 points) What is $\mathbb{E}[X]$?

(b) (3 points) What is $\mathbb{E}[X^2]$? 

(c) (6 points) Can you now use Problem 2 to deduce the Cauchy-Schwartz inequality?  (*Hint.*  Use the observations that squares are always non-negative, and that if $Z$ is a random variable and we always have $Z\ge 0$, then $\mathbb{E}[Z] \ge 0$.)

### Problem 4. (12 points)

We didn't get a chance to cover *cumulative density/distribution functions* (CDFs) much in class. They have a nice property that's worth knowing.

Recall the definition from class: for a random variable $X$, the CDF is defined as the function: $$ F_X (u) := P( X \le u). $$  (We obtain the CDF either by summing or integrating the p.d.f., depending on whether we are dealing with discrete or continuous r.v.s)

(a) (4 points) Consider the random variable $X = \text{Unif}(-1,1)$. Write down the CDF of $X$.

(b) (2 points) Plot the CDF of $X$ above. (Hand-drawing scanned is OK)

(c) (6 points) Suppose you have two _independent_ random variables $X, Y$ both distributed as $\text{Unif}(-1,1)$. Let $Z$ be the random variable defined as $Z = \max(X, Y)$.  (We saw sums and products of random variables in class; this is a simple extension.) Let $F_X(u), F_Y(u), F_Z(u)$ be the CDFs of the three random variables. Argue that for any $u$, $F_Z(u) = F_X(u) \cdot F_Y(u)$.   (I.e., the CDF of the max is the _product_ of the CDF.)   [*Hint.* Use the simple fact that the max of two numbers is $\le u$ if and only if both the numbers are $\le u$.]

### Problem 5. (10 points)

Consider the example of the noisy communication channel that we discussed in class. Alice creates a bit $X$ uniformly at random (0 or 1 with probability 1/2 each), and sends it across to Bob. The channel *flips* the bit with probability $p=0.1$, and let $Y$ be the value that Bob receives. (If $X=1$, then $Y$ will be $0$ with prob. $0.1$, and it will be $1$ with prob. 0.9.)

(a) (2 points) Find the value of $P(X=0 \wedge Y=1)$ 

(b) (2 points) Find the value $P(X=1 \wedge Y=1)$

(c) (6 points) Suppose now that the channel has a higher chance of causing a flip if $X=0$. Specifically, suppose that if $X=0$, the bit gets flipped with probability $0.2$, and if $X=1$, the bit gets flipped with probability $0.1$. Now compute $P(Y=1)$.   [*Hint:* Use the law of total probability -- blast from the past!]

---

