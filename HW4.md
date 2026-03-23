Sawyer Evans  
u1537804  

---

### Problem 1. (10 points)

Let $X, Y$ be random variables with distributions $\text{Unif}[-2,2]$ and $\text{Unif}[10,12]$ respectively.

**Work:**

For $X \sim \text{Unif}[-2,2]$:

$$
\mathbb{E}[X]=\frac{-2+2}{2}=0
$$

$$
\mathrm{Var}(X)=\frac{(2-(-2))^2}{12}=\frac{16}{12}=\frac{4}{3}
$$

$$
\mathbb{E}[X^2]=\frac{4}{3}
$$

For $Y \sim \text{Unif}[10,12]$:

$$
\mathbb{E}[Y]=\frac{10+12}{2}=11
$$

$$
\mathrm{Var}(Y)=\frac{(12-10)^2}{12}=\frac{4}{12}=\frac{1}{3}
$$

$$
\mathbb{E}[Y^2]=\frac{1}{3}+121=\frac{364}{3}
$$


---

### Problem 2. (6 points)

**Work:**

Let $\mu = \mathbb{E}[X]$

$$
\mathrm{Var}(X)=\mathbb{E}[(X-\mu)^2]
$$

$$
(X-\mu)^2 = X^2 - 2\mu X + \mu^2
$$

$$
\mathrm{Var}(X)=\mathbb{E}[X^2]-2\mu \mathbb{E}[X]+\mu^2
$$

$$
\mathrm{Var}(X)=\mathbb{E}[X^2]-2\mu^2+\mu^2
$$

$$
\mathrm{Var}(X)=\mathbb{E}[X^2]-\mu^2
$$

---

### Problem 3. (12 points)

Define $X$ such that $P(X=a_i)=\frac{1}{n}$.

#### (a)

$$
\mathbb{E}[X]=\frac{a_1+\cdots+a_n}{n}
$$

#### (b)

$$
\mathbb{E}[X^2]=\frac{a_1^2+\cdots+a_n^2}{n}
$$

#### (c)

$$
\mathrm{Var}(X)\ge 0
$$

$$
\mathbb{E}[X^2]-(\mathbb{E}[X])^2 \ge 0
$$

$$
(\mathbb{E}[X])^2 \le \mathbb{E}[X^2]
$$

$$
\left(\frac{a_1+\cdots+a_n}{n}\right)^2 \le \frac{a_1^2+\cdots+a_n^2}{n}
$$

---

### Problem 4. (12 points)

#### (a)

$$
F_X(u)=
\begin{cases}
0, & u < -1 \\
\frac{u+1}{2}, & -1 \le u \le 1 \\
1, & u > 1
\end{cases}
$$

#### (b)

Points:
$$
(-1,0),\quad (1,1)
$$

Line:
$$
y=\frac{u+1}{2}
$$

#### (c)

$$
F_Z(u)=P(\max(X,Y)\le u)
$$

$$
= P(X\le u \wedge Y\le u)
$$

$$
= P(X\le u)\cdot P(Y\le u)
$$

$$
F_Z(u)=F_X(u)F_Y(u)
$$

Since both are $\text{Unif}(-1,1)$:

$$
F_Z(u)=
\begin{cases}
0, & u < -1 \\
\left(\frac{u+1}{2}\right)^2, & -1 \le u \le 1 \\
1, & u > 1
\end{cases}
$$

---

### Problem 5. (10 points)

#### (a)

$$
P(X=0 \wedge Y=1)=\frac{1}{2}\cdot 0.1=0.05
$$

#### (b)

$$
P(X=1 \wedge Y=1)=\frac{1}{2}\cdot 0.9=0.45
$$

#### (c)

$$
P(Y=1)=P(Y=1|X=0)P(X=0)+P(Y=1|X=1)P(X=1)
$$

$$
= 0.2\cdot \frac{1}{2} + 0.9\cdot \frac{1}{2}
$$

$$
= \frac{1.1}{2}=0.55
$$
