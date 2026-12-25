# Chap 1: Review of Probability Tools

## Exam Facts

**1. Conditional probability, Bayes** ($F_1, \dots, F_n$ a partition)

$$
P(F_i \mid E) = \frac{P(F_iE)}{P(E)} = \frac{P(E \mid F_i)P(F_i)}{\sum_{j=1}^{n}P(E \mid F_j)P(F_j)}
$$

**2. Inclusion–exclusion**

$$
P\Big(\bigcup_{i=1}^{n}A_i\Big) = \sum_{k=1}^{n}(-1)^{k+1}\sum_{1 \le i_1 < \cdots < i_k \le n}P(A_{i_1}\cdots A_{i_k})
$$

**3. Distributions**

| | pmf / pdf | mgf | $\boldsymbol{E}$ | $\boldsymbol{\mathrm{Var}}$ | links |
|---|---|---|---|---|---|
| $\text{Bern}(p)$ | $p^x(1-p)^{1-x}$, $x = 0, 1$ | $1 - p + pe^t$ | $p$ | $p(1-p)$ | one trial |
| $\text{Bino}(n, p)$ | $\binom{n}{x}p^x(1-p)^{n-x}$, $x = 0, \dots, n$ | $(1 - p + pe^t)^n$ | $np$ | $np(1-p)$ | sum of $n$ Bern<br>$\approx \text{Poisson}(np)$: $n$ large, $p$ small |
| $\text{Geo}(p)$ | $(1-p)^{x-1}p$, $x \ge 1$ | $\frac{pe^t}{1 - (1-p)e^t}$ | $\frac1p$ | $\frac{1-p}{p^2}$ | $P(X > x) = (1-p)^x$ |
| $\text{NegBino}(r, p)$ | $\binom{x-1}{r-1}p^r(1-p)^{x-r}$, $x \ge r$ | $\big(\frac{pe^t}{1 - (1-p)e^t}\big)^r$ | $\frac rp$ | $\frac{r(1-p)}{p^2}$ | sum of $r$ Geo |
| $\text{Poisson}(\lambda)$ | $e^{-\lambda}\frac{\lambda^x}{x!}$, $x = 0, 1, \dots$ | $e^{\lambda(e^t - 1)}$ | $\lambda$ | $\lambda$ | |
| $\text{Unif}\{1, \dots, n\}$ | $\frac1n$ | $\frac{e^t(e^{nt} - 1)}{n(e^t - 1)}$ | $\frac{n+1}{2}$ | $\frac{n^2 - 1}{12}$ | |
| $\text{Unif}(a, b)$ | $\frac{1}{b-a}$, $a < x < b$ | $\frac{e^{tb} - e^{ta}}{t(b-a)}$ | $\frac{a+b}{2}$ | $\frac{(b-a)^2}{12}$ | $F(x) = \frac{x - a}{b - a}$ |
| $\text{Expo}(\lambda)$ | $\lambda e^{-\lambda x}$, $x > 0$ | $\frac{\lambda}{\lambda - t}$ | $\frac1\lambda$ | $\frac{1}{\lambda^2}$ | $P(X > x) = e^{-\lambda x}$ |
| $\text{Gamma}(\alpha, \lambda)$ | $\frac{\lambda e^{-\lambda x}(\lambda x)^{\alpha-1}}{\Gamma(\alpha)}$, $x > 0$ | $\big(\frac{\lambda}{\lambda - t}\big)^\alpha$ | $\frac\alpha\lambda$ | $\frac{\alpha}{\lambda^2}$ | $\alpha = n$: sum of $n$ Expo |
| $\text{N}(\mu, \sigma^2)$ | $\frac{1}{\sqrt{2\pi}\sigma}e^{-\frac{(x-\mu)^2}{2\sigma^2}}$ | $e^{\mu t + \frac{\sigma^2t^2}{2}}$ | $\mu$ | $\sigma^2$ | $\frac{X - \mu}{\sigma} \sim \text{N}(0, 1)$ |

$$
\Gamma(\alpha) = \int_0^\infty x^{\alpha-1}e^{-x}\,dx, \qquad \Gamma(n) = (n-1)!, \qquad \Gamma(\tfrac12) = \sqrt\pi
$$

> The slides and papers write $b(p)$, $B(n, p)$, $G(p)$, $P(\lambda)$, $U(a, b)$, $E(\lambda)$, $\gamma(\alpha, \lambda)$, $H(m; n_1, n_2)$ for Bern, Bino, Geo (trials), Poisson, Unif, Expo (rate), Gamma (shape, rate), Hypergeo.

**4. Expectation** (linear under any dependence)

$$
\begin{aligned}
&E[g(X)] = \sum_xg(x)p(x) \quad \text{or} \quad \int g(x)f(x)\,dx\\
&\mathrm{Var}(X) = E[X^2] - (E[X])^2, \qquad \mathrm{Var}(aX + b) = a^2\mathrm{Var}(X)\\
&X = \sum_{i=1}^{n}\mathbf 1_{A_i} \implies E[X] = \sum_{i=1}^{n}P(A_i)\\
&E[X] = \sum_{i \ge 0}P(X > i) && X \in \{0, 1, \dots\}\\
&E[X] = \int_0^\infty P(X > x)\,dx && X \ge 0
\end{aligned}
$$

**Coupons** ($m$ types w.p. $p_i$; $X_i \sim \text{Geo}(p_i)$: the first draw of type $i$; $N = \max_{1 \le i \le m}X_i$; $T_i$: the draws after the $(i-1)$-th new type up to the $i$-th)

$$
\begin{aligned}
E\Big[\max_{1 \le i \le m}X_i\Big] &= \sum_{k=1}^{m}(-1)^{k+1}\sum_{1 \le i_1 < \cdots < i_k \le m}E[\min(X_{i_1}, \dots, X_{i_k})]\\
\implies E[N] &= \sum_{k=1}^{m}(-1)^{k+1}\sum_{1 \le i_1 < \cdots < i_k \le m}\frac{1}{p_{i_1} + \cdots + p_{i_k}}\\
N &= \sum_{i=1}^{m}T_i, \qquad T_i \sim \text{Geo}\Big(\frac{m - i + 1}{m}\Big) \text{ independent} && p_i = \tfrac1m\\
\implies E[N] &= \sum_{i=1}^{m}\frac{m}{m - i + 1}, \qquad \mathrm{Var}(N) = \sum_{i=1}^{m}\frac{m(i - 1)}{(m - i + 1)^2}
\end{aligned}
$$

**5. Covariance, independence**

$$
\begin{aligned}
&p_X(x) = \sum_yp(x, y), \qquad f_X(x) = \int f(x, y)\,dy\\
&\mathrm{Cov}(X, Y) = E[XY] - E[X]\,E[Y], \qquad \rho = \frac{\mathrm{Cov}(X, Y)}{\sqrt{\mathrm{Var}(X)\mathrm{Var}(Y)}} \in [-1, 1]\\
&\mathrm{Cov}(X, X) = \mathrm{Var}(X), \qquad \mathrm{Cov}(aX + bY, Z) = a\,\mathrm{Cov}(X, Z) + b\,\mathrm{Cov}(Y, Z)\\
\implies& \mathrm{Var}\Big(\sum_{i=1}^{n}a_iX_i\Big) = \sum_{i=1}^{n}a_i^2\mathrm{Var}(X_i) + 2\sum_{1 \le i<j \le n}a_ia_j\mathrm{Cov}(X_i, X_j)
\end{aligned}
$$

$$
\begin{aligned}
X \perp Y \iff& p(x, y) = p_X(x)p_Y(y) \ \text{or}\\
& f(x, y) = f_X(x)f_Y(y) \quad \forall (x, y)\\
\implies& E[g(X)h(Y)] = E[g(X)]\,E[h(Y)]\\
\implies& \mathrm{Cov}(X, Y) = 0, \qquad m_{X+Y} = m_Xm_Y\\
&\mathrm{Cov}(X, Y) = 0 \not\Rightarrow X \perp Y && Y = X^2,\ X \sim \text{Unif}\{-1, 0, 1\}
\end{aligned}
$$

**6. Moment generating function, sums of independent variables** (multiply the mgfs)

$$
\begin{aligned}
m(t) = E[e^{tX}], &\qquad m^{(n)}(0) = E[X^n]\\
\text{Bino}(n_1, p) + \text{Bino}(n_2, p) &= \text{Bino}(n_1 + n_2, p)\\
\text{Poisson}(\lambda_1) + \text{Poisson}(\lambda_2) &= \text{Poisson}(\lambda_1 + \lambda_2)\\
\text{Gamma}(\alpha_1, \lambda) + \text{Gamma}(\alpha_2, \lambda) &= \text{Gamma}(\alpha_1 + \alpha_2, \lambda)\\
\text{N}(\mu_1, \sigma_1^2) + \text{N}(\mu_2, \sigma_2^2) &= \text{N}(\mu_1 + \mu_2, \sigma_1^2 + \sigma_2^2)
\end{aligned}
$$

**7. Change of variables** ($x(u, v)$, $y(u, v)$: the inverse of a one-to-one map)

$$
f_{U,V}(u, v) = f_{X,Y}\big(x(u, v), y(u, v)\big)\,|J|, \qquad J = \det\frac{\partial(x, y)}{\partial(u, v)}
$$

**8. $\boldsymbol{n}$ i.i.d. variables** (mean $\mu$, variance $\sigma^2$, cdf $F$, pdf $f$, mgf $m$; $S_n = \sum_{i=1}^{n}X_i$, $\overline X = \frac{S_n}{n}$, $S^2 = \frac{1}{n-1}\sum_{i=1}^{n}(X_i - \overline X)^2$)

$$
\begin{aligned}
&E[S_n] = n\mu, \qquad \mathrm{Var}(S_n) = n\sigma^2, \qquad m_{S_n}(t) = m(t)^n\\
&E[\overline X] = \mu, \qquad \mathrm{Var}(\overline X) = \frac{\sigma^2}{n}, \qquad E[S^2] = \sigma^2\\
&E[S_n \mid X_1] = X_1 + (n-1)\mu, \qquad E[X_1 \mid S_n] = \frac{S_n}{n}\\
&\mathrm{Var}(S_n \mid X_1) = (n-1)\sigma^2, \qquad E[\mathrm{Var}(X_1 \mid S_n)] = \frac{n-1}{n}\sigma^2
\end{aligned}
$$

**Random sum** ($S_N = \sum_{i=1}^{N}X_i$, $N \perp (X_i)$)

$$
\begin{aligned}
&E[S_N \mid N] = N\mu, \qquad \mathrm{Var}(S_N \mid N) = N\sigma^2\\
\implies& E[S_N] = \mu E[N], \qquad \mathrm{Var}(S_N) = \sigma^2E[N] + \mu^2\mathrm{Var}(N)
\end{aligned}
$$

$$
\text{SLLN: } \overline X \to \mu \ \text{ w.p. } 1, \qquad \text{CLT: } \sqrt n\,\frac{\overline X - \mu}{\sigma} \to \text{N}(0, 1)
$$

**Min, max, order statistics** (independent $X_i$ with cdfs $F_i$; i.i.d. with pdf $f$ for $f_{(i)}$ and the joint density)

$$
\begin{aligned}
&P\Big(\min_{1 \le i \le n}X_i > x\Big) = \prod_{i=1}^{n}(1 - F_i(x)), \qquad P\Big(\max_{1 \le i \le n}X_i \le x\Big) = \prod_{i=1}^{n}F_i(x)\\
&f_{(i)}(x) = \frac{n!}{(i-1)!\,(n-i)!}f(x)F(x)^{i-1}(1 - F(x))^{n-i}\\
&f_{(1), \dots, (n)}(x_1, \dots, x_n) = n!\,f(x_1)\cdots f(x_n), \quad x_1 < \cdots < x_n
\end{aligned}
$$

**9. Conditional expectation** ($E[X \mid Y]$: $y \mapsto E[X \mid Y = y]$ at $Y$)

$$
\begin{aligned}
&p_{X \mid Y}(x \mid y) = \frac{p(x, y)}{p_Y(y)}, \qquad E[g(X) \mid Y = y] = \sum_xg(x)\,p_{X \mid Y}(x \mid y)\\
&f_{X \mid Y}(x \mid y) = \frac{f(x, y)}{f_Y(y)}, \qquad E[g(X) \mid Y = y] = \int g(x)\,f_{X \mid Y}(x \mid y)\,dx\\
\implies& E[X] = E[E[X \mid Y]] = \sum_yE[X \mid Y = y]P(Y = y) \quad \text{or} \quad \int E[X \mid Y = y]f_Y(y)\,dy\\
&E[X] = E[X \mid A]P(A) + E[X \mid A^c]P(A^c), \qquad E[X \mid A] = \frac{E[X\mathbf 1_A]}{P(A)}\\
&E[aX + bZ \mid Y] = aE[X \mid Y] + bE[Z \mid Y], \qquad E[h(Y)X \mid Y] = h(Y)E[X \mid Y]\\
&X \perp Y \implies E[X \mid Y] = E[X]
\end{aligned}
$$

**Law given a sum** ($X \perp Y$; $X_i$ i.i.d., $S_n = \sum_{i=1}^{n}X_i$)

$$
\begin{aligned}
&P(X = k \mid X + Y = n) = \frac{P(X = k)P(Y = n - k)}{P(X + Y = n)}, \qquad f_{X \mid X+Y}(x \mid t) = \frac{f_X(x)f_Y(t - x)}{f_{X+Y}(t)}\\
&\text{Poisson}(\lambda_1),\ \text{Poisson}(\lambda_2) \implies X \mid X + Y = n \sim \text{Bino}\Big(n, \frac{\lambda_1}{\lambda_1 + \lambda_2}\Big)\\
&\text{Bino}(n_1, p),\ \text{Bino}(n_2, p) \implies X \mid X + Y = m \sim \text{Hypergeo}(m; n_1, n_2)\\
&\qquad P(X = k \mid X + Y = m) = \frac{\binom{n_1}{k}\binom{n_2}{m-k}}{\binom{n_1+n_2}{m}}, \quad \max\{0, m - n_2\} \le k \le \min\{n_1, m\}\\
&\text{Expo}(\lambda),\ \text{Expo}(\lambda) \implies X \mid X + Y = t \sim \text{Unif}(0, t)\\
&X_i \sim \text{Poisson}(\lambda): \ P(X_1 = x_1, \dots, X_n = x_n \mid S_n = s) = \frac{s!}{x_1!\cdots x_n!}\cdot\frac{1}{n^s}\\
&\text{on } D = \Big\{x_j \in \{0, 1, \dots\},\ \sum_{j=1}^{n}x_j = s\Big\}
\end{aligned}
$$

**10. Probabilities** (hidden type $T \in \{1, \dots, k\}$, $P(T = j) = p_j$; $N_1 \perp N_2$ given $T$)

$$
\begin{aligned}
&P(A) = E[P(A \mid Y)] = \sum_yP(A \mid Y = y)P(Y = y)\\
&P(A) = \int P(A \mid Y = y)f_Y(y)\,dy && Y \text{ continuous}\\
\implies& P(X < Y) = \int F_X(y)f_Y(y)\,dy, \qquad f_{X+Y}(a) = \int f_X(a - y)f_Y(y)\,dy && X \perp Y\\
&P(T = j \mid N_1 = n) = \frac{P(N_1 = n \mid T = j)\,p_j}{\sum_{i=1}^{k}P(N_1 = n \mid T = i)\,p_i} && \text{Bayes}\\
&E[N_2 \mid N_1 = n] = \sum_{j=1}^{k}E[N_2 \mid T = j]\,P(T = j \mid N_1 = n)\\
&P(N_2 = m \mid N_1 = n) = \sum_{j=1}^{k}P(N_2 = m \mid T = j)\,P(T = j \mid N_1 = n)
\end{aligned}
$$

**11. Conditional variance**

$$
\begin{aligned}
&\mathrm{Var}(X \mid Y) = E[X^2 \mid Y] - (E[X \mid Y])^2\\
&\mathrm{Var}(X) = E[\mathrm{Var}(X \mid Y)] + \mathrm{Var}(E[X \mid Y])
\end{aligned}
$$

**12. Ballot** ($n$ votes for $A$, $m < n$ for $B$, all orders equally likely)

$$
P(A \text{ always ahead}) = \frac{\underbrace{\binom{n+m-1}{n-1}}_{(1,1) \to (n+m,\, n-m)} - \underbrace{\binom{n+m-1}{n}}_{(1,-1) \to (n+m,\, n-m)}}{\binom{n+m}{n}} = \frac{n - m}{n + m}
$$

**13. Series and integrals**

$$
\begin{aligned}
&\sum_{k \ge 0}x^k = \frac{1}{1 - x}\ \ (|x| < 1), \qquad \sum_{k \ge 0}\frac{x^k}{k!} = e^x\\
&\int_0^\infty y^{a-1}e^{-cy}\,dy = \frac{\Gamma(a)}{c^a} = \frac{(a-1)!}{c^a} && a \in \{1, 2, \dots\},\ c > 0\\
&\int_0^1 p^a(1 - p)^b\,dp = \frac{a!\,b!}{(a + b + 1)!} && a, b \in \{0, 1, \dots\}
\end{aligned}
$$

**14. Question | Method**

| Question | Method |
|---|---|
| cause given an outcome | $P(F_i \mid E) = \frac{P(E \mid F_i)P(F_i)}{\sum_{j=1}^{n}P(E \mid F_j)P(F_j)}$ |
| draws to see all $m$ types | equal $p_i$: $N = \sum_{i=1}^{m}T_i$, $T_i \sim \text{Geo}\big(\frac{m - i + 1}{m}\big)$ independent<br>any $p_i$: $E[N] = \sum_{k=1}^{m}(-1)^{k+1}\sum_{1 \le i_1 < \cdots < i_k \le m}\frac{1}{p_{i_1} + \cdots + p_{i_k}}$ |
| independent or not | ✅ $p(x, y) = p_X(x)p_Y(y)$ or $f(x, y) = f_X(x)f_Y(y)$ for all $(x, y)$<br>❌ one cell $p(x, y) \ne p_X(x)p_Y(y)$, or $\mathrm{Cov}(X, Y) \ne 0$ |
| law of a sum of independent variables | $m_{X+Y}(t) = m_X(t)\,m_Y(t)$, then match the mgf table<br>$f_{X+Y}(a) = \int f_X(a - y)f_Y(y)\,dy$ |
| joint pdf of $(U, V)$ from $(X, Y)$ | $f_{U,V}(u, v) = f_{X,Y}\big(x(u, v), y(u, v)\big)\lvert J\rvert$, $J = \det\frac{\partial(x, y)}{\partial(u, v)}$<br>$f_{U,V}(u, v) = f_U(u)f_V(v) \implies U \perp V$ |
| min, max of independent $X_i$ | $P\big(\min_{1 \le i \le n}X_i > x\big) = \prod_{i=1}^{n}(1 - F_i(x))$<br>$P\big(\max_{1 \le i \le n}X_i \le x\big) = \prod_{i=1}^{n}F_i(x)$ |
| law of $X$ given $X + Y$, $X \perp Y$ | $P(X = k \mid X + Y = n) = \frac{P(X = k)P(Y = n - k)}{P(X + Y = n)}$<br>$f_{X \mid X+Y}(x \mid t) = \frac{f_X(x)f_Y(t - x)}{f_{X+Y}(t)}$<br>$\text{Poisson}(\lambda_1)$, $\text{Poisson}(\lambda_2)$: $\text{Bino}\big(n, \frac{\lambda_1}{\lambda_1 + \lambda_2}\big)$<br>i.i.d. $\text{Expo}(\lambda)$: $\text{Unif}(0, t)$ |
| law of independent $X_1, \dots, X_n$ given $S_n = s$ | $P(X_j = x_j \ \forall j \mid S_n = s) = \frac{\prod_{j=1}^{n}P(X_j = x_j)}{P(S_n = s)}$, $\sum_{j=1}^{n}x_j = s$<br>i.i.d. Poisson: $\frac{s!}{x_1!\cdots x_n!}\,n^{-s}$ |
| face counts $X_1$, $X_2$ of $n$ rolls, face probabilities $p_1$, $p_2$ | $X_1 \mid X_2 = k \sim \text{Bino}\big(n - k, \frac{p_1}{1 - p_2}\big)$ |
| $E[X \mid Y]$ from a joint pmf or pdf | $E[X \mid Y = y] = \sum_xx\,\frac{p(x, y)}{p_Y(y)}$ or $\int x\,\frac{f(x, y)}{f_Y(y)}\,dx$<br>$E[X \mid Y] = g(Y)$, $g(y) = E[X \mid Y = y]$ |
| $E[S_n \mid X_1]$, $E[X_1 \mid S_n]$, i.i.d. $X_i$ | $E[S_n \mid X_1] = X_1 + (n - 1)\mu$<br>$S_n = \sum_{i=1}^{n}E[X_i \mid S_n] = nE[X_1 \mid S_n] \implies E[X_1 \mid S_n] = \frac{S_n}{n}$<br>$n \to \infty$: $\frac{S_n}{n} \to \mu$ w.p. 1 (SLLN) |
| mean given an event | $E[X] = E[X \mid A]P(A) + E[X \mid A^c]P(A^c)$, solved for the unknown |
| random index $X_K$, $K \perp (X_i)$ | $E[g(X_K)] = \sum_{k=1}^{n}E[g(X_k)]\,P(K = k)$ |
| mean, variance over a random type $Y$ | $E[X] = \sum_yE[X \mid Y = y]P(Y = y)$<br>$\mathrm{Var}(X) = E[\mathrm{Var}(X \mid Y)] + \mathrm{Var}(E[X \mid Y])$<br>Poisson? ❌ if $\mathrm{Var}(X) \ne E[X]$ |
| probability by conditioning | $P(A) = \sum_yP(A \mid Y = y)P(Y = y)$ or $\int P(A \mid Y = y)f_Y(y)\,dy$<br>$X \perp Y$: $P(X < Y) = \int F_X(y)f_Y(y)\,dy$<br>$N \mid Y \sim \text{Poisson}(Y)$, $Y \sim \text{Gamma}(r, \lambda)$, $r$ an integer: $N + r \sim \text{NegBino}\big(r, \frac{\lambda}{1 + \lambda}\big)$<br>$X \mid Y \sim \text{Bino}(n, Y)$, $Y \sim \text{Unif}(0, 1)$: $P(X = k) = \frac{1}{n + 1}$ |
| next count given the first, hidden type $T$, $N_1 \perp N_2$ given $T$ | $P(T = j \mid N_1 = n) = \frac{P(N_1 = n \mid T = j)\,p_j}{\sum_{i=1}^{k}P(N_1 = n \mid T = i)\,p_i}$<br>$E[g(N_2) \mid N_1 = n] = \sum_{j=1}^{k}E[g(N_2) \mid T = j]\,P(T = j \mid N_1 = n)$ |
| random sum $S_N$, i.i.d. $X_i$, $N \perp (X_i)$ | $E[S_N] = \mu E[N]$, $\mathrm{Var}(S_N) = \sigma^2E[N] + \mu^2\mathrm{Var}(N)$<br>$P(S_N = k) = \sum_{n \ge 0}P(S_n = k)\,P(N = n)$<br>$N \sim \text{Poisson}(\lambda)$, $X_i \sim \text{Bern}(p)$: $S_N \sim \text{Poisson}(\lambda p)$ |
| no match, $k$ matches among $n$ hats | $P_n = \sum_{j=0}^{n}\frac{(-1)^j}{j!}$, $P(\text{exactly } k) = \frac{P_{n-k}}{k!}$ |
| always ahead, first tie | $P(A \text{ always ahead}) = \frac{n - m}{n + m}$<br>$P(\text{first tie at } 2n) = \frac{\binom{2n}{n}p^n(1 - p)^n}{2n - 1}$ |

## 1. Probability and Independence

### 1.1 Probability Function

A probability assigns to each event $E \subseteq S$ a number with

$$
0 \le P(E) \le 1, \qquad P(S) = 1, \qquad P\Big(\bigcup_{n=1}^{\infty}E_n\Big) = \sum_{n=1}^{\infty}P(E_n) \ \text{ for disjoint } E_n
$$

> [!NOTE]
>
> **Q. Prove that this implies the same property for a finite number of mutually exclusive events, say $\boldsymbol{E_1, \dots, E_m}$, i.e. $\boldsymbol{P\left(\bigcup_{i=1}^{m} E_i\right) = \sum_{i=1}^{m} P(E_i)}$.** *(slide exercise)*
>
> By countable additivity for the mutually exclusive events $\emptyset, \emptyset, \dots$:
>
> $$
> \begin{aligned}
> P(\emptyset) &= \sum_{n=1}^{\infty} P(\emptyset)\\
> \implies P(\emptyset) &= 0 && P(\emptyset) \le 1
> \end{aligned}
> $$
>
> Setting $E_n = \emptyset$ for $n > m$, the $E_n$ stay mutually exclusive:
>
> $$
> \begin{aligned}
> P\left(\bigcup_{i=1}^{m} E_i\right) &= P\left(\bigcup_{n=1}^{\infty} E_n\right) && E_n = \emptyset \text{ for } n > m\\
> &= \sum_{n=1}^{\infty} P(E_n) && \text{countable additivity}\\
> &= \sum_{i=1}^{m} P(E_i) + \sum_{n=m+1}^{\infty} P(\emptyset)\\
> &= \sum_{i=1}^{m} P(E_i) && P(\emptyset) = 0
> \end{aligned}
> $$

### 1.2 Conditional Probability and Independence

$$
P(E \mid F) = \frac{P(EF)}{P(F)}, \qquad P(F) > 0
$$

Multiplying out the definition gives the ==**multiplication rule**==:

$$
P(E_1E_2\cdots E_n) = P(E_1)\,P(E_2 \mid E_1)\cdots P(E_n \mid E_1\cdots E_{n-1})
$$

$$
E \perp F \iff P(EF) = P(E)P(F) \iff P(E \mid F) = P(E), \qquad P(F) > 0
$$

$E_1, \dots, E_n$ are independent if every subcollection factorises:

$$
P(E_{i_1}\cdots E_{i_r}) = P(E_{i_1})\cdots P(E_{i_r})
$$

Pairwise independence (pairs only) is weaker: the example below has it for three events that are not independent.

> [!NOTE]
>
> **Q. One can find 3 events $\boldsymbol{A, B, C}$ (just using two dice) such that $\boldsymbol{P(AB) = P(A)P(B)}$, $\boldsymbol{P(BC) = P(B)P(C)}$, $\boldsymbol{P(CA) = P(C)P(A)}$, but $\boldsymbol{P(ABC) \ne P(A)P(B)P(C)}$. Work out such an example.** *(slide exercise)*
>
> Let $A = \{\text{1st die odd}\}$, $B = \{\text{2nd die odd}\}$, $C = \{\text{sum odd}\}$. The sum is odd when exactly one die is odd, so
>
> $$
> P(A) = P(B) = \tfrac36 = \tfrac12, \qquad P(C) = P(\text{odd, even}) + P(\text{even, odd}) = \tfrac{9}{36} + \tfrac{9}{36} = \tfrac12
> $$
>
> The pairs are independent, the triple is not:
>
> $$
> \begin{aligned}
> P(AB) &= P(\text{odd, odd}) = \tfrac{9}{36} = \tfrac14 = P(A)P(B)\\
> P(AC) &= P(\text{odd, even}) = \tfrac{9}{36} = \tfrac14 = P(A)P(C)\\
> P(BC) &= P(\text{even, odd}) = \tfrac{9}{36} = \tfrac14 = P(B)P(C)\\
> P(ABC) &= P(\emptyset) = 0 \ne \tfrac18 = P(A)P(B)P(C) && \text{sum even}
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. Suppose that $\boldsymbol{A}$ and $\boldsymbol{B}$ are independent, and $\boldsymbol{B}$ and $\boldsymbol{C}$ are independent.** *(course notes)*
>
> **(a) Are $\boldsymbol{A}$ and $\boldsymbol{C}$ independent in general?**
>
> ❌ For two fair coins, take $A = C = \{\text{1st coin H}\}$ and $B = \{\text{2nd coin H}\}$, so that $A \perp B$ and $B \perp C$ by independent tosses:
>
> $$
> P(AC) = P(A) = \frac12 \ne \frac14 = P(A)P(C)
> $$
>
> **(b) Is $\boldsymbol{B}$ independent of $\boldsymbol{A \cup C}$?**
>
> ❌ Take $A = \{\text{1st H}\}$, $C = \{\text{2nd H}\}$ and $B = \{\text{exactly one H}\}$, so that $A \perp B$ and $B \perp C$:
>
> $$
> \begin{aligned}
> P(AB) &= P(HT) = \frac14 = P(A)P(B)\\
> P(BC) &= P(TH) = \frac14 = P(B)P(C)\\
> P(A \cup C) &= 1 - P(TT) = \frac34\\
> P(B(A \cup C)) &= P(B) = \frac12 \ne \frac12 \cdot \frac34 = P(B)P(A \cup C) && B \subset A \cup C
> \end{aligned}
> $$
>
> **(c) Is $\boldsymbol{B}$ independent of $\boldsymbol{A \cap C}$?**
>
> ❌ With the same events,
>
> $$
> P(B(A \cap C)) = P(B \cap \{HH\}) = 0 \ne \frac12 \cdot \frac14 = P(B)P(A \cap C)
> $$

> [!NOTE]
>
> **Q. (Murphy's law) A fair coin is tossed repeatedly. Let $\boldsymbol{S}$ denote any fixed sequence of heads and tails of length $\boldsymbol{r}$. Show that with probability one the sequence $\boldsymbol{S}$ will eventually appear in $\boldsymbol{r}$ consecutive tosses of the coin.** *(course notes)*
>
> Let $C_n = \{S \text{ nowhere in the first } n \text{ tosses}\}$ and $B_j = \{\text{tosses } (j-1)r + 1, \dots, jr \text{ give } S\}$. With $m = \lfloor \frac{n}{r} \rfloor$, the $B_j$ cover disjoint tosses, so they are independent with $P(B_j) = 2^{-r}$:
>
> $$
> \begin{aligned}
> P(C_n) &\le P\Big(\bigcap_{j=1}^{m} B_j^c\Big) && C_n \subset B_j^c \text{ for } j \le m\\
> &= \prod_{j=1}^{m} P(B_j^c) && \text{independence}\\
> &= \left(1 - 2^{-r}\right)^m \to 0 && m \to \infty \text{ as } n \to \infty
> \end{aligned}
> $$
>
> As $C_n^c$ increases to $\{S \text{ eventually appears}\}$, by continuity of $P$,
>
> $$
> P(S \text{ eventually appears}) = \lim_{n \to \infty} P(C_n^c) = 1 - \lim_{n \to \infty} P(C_n) = 1
> $$

### 1.3 Bayes' Formula

For a partition $F_1, \dots, F_n$, write $E = \bigcup_{i=1}^{n}EF_i$ (disjoint) and use $P(EF_i) = P(E \mid F_i)P(F_i)$ to get ==**total probability**==, then ==**Bayes' formula**==:

$$
\begin{aligned}
&P(E) = \sum_{i=1}^{n}P(E \mid F_i)P(F_i)\\
\implies& P(F_i \mid E) = \frac{P(EF_i)}{P(E)} = \frac{P(E \mid F_i)P(F_i)}{\sum_{j=1}^{n}P(E \mid F_j)P(F_j)}
\end{aligned}
$$

> [!NOTE]
>
> **Q. Suppose we have ten coins which are such that if the $\boldsymbol{i}$th one is flipped then heads will appear with probability $\boldsymbol{\frac{i}{10}}$, $\boldsymbol{i = 1, 2, \dots, 10}$.**
>
> **When one of the coins is randomly selected and flipped, it shows heads. What is the conditional probability that it was the fifth coin?** *(slide example, slide exercise)*
>
> With the partition $\{\text{coin } i\}_{i=1}^{10}$, $P(\text{coin } i) = \frac{1}{10}$ and $P(H \mid \text{coin } i) = \frac{i}{10}$,
>
> $$
> \begin{aligned}
> P(H) &= \sum_{i=1}^{10} P(H \mid \text{coin } i)\,P(\text{coin } i) = \sum_{i=1}^{10} \frac{i}{10} \cdot \frac{1}{10} && \text{total probability}\\
> &= \frac{1 + 2 + \cdots + 10}{100} = \frac{55}{100}\\
> P(\text{coin } i \mid H) &= \frac{P(H \mid \text{coin } i)\,P(\text{coin } i)}{P(H)} = \frac{i}{100} \cdot \frac{100}{55} = \frac{i}{55} && \text{Bayes}\\
> P(\text{coin } 5 \mid H) &= \frac{5}{55} = \frac{1}{11}
> \end{aligned}
> $$
>
> **What if we ask for the seventh coin?**
>
> $$
> P(\text{coin } 7 \mid H) = \frac{7}{55}
> $$

> [!NOTE]
>
> **Q. Stores $\boldsymbol{A}$, $\boldsymbol{B}$ and $\boldsymbol{C}$ have 50, 75 and 100 employees, and, respectively, 50, 60 and 70 percent of these are women.**
>
> **Resignations are equally likely among all employees, regardless of sex. One employee resigns and this is a woman. What is the probability that she works in store $\boldsymbol{C}$?** *(Quiz 1 Wednesday)*
>
> Let $A$, $B$, $C$ be the events that the resigning employee works in store $A$, $B$, $C$, a partition with $P(A) = \frac{50}{225}$, $P(B) = \frac{75}{225}$, $P(C) = \frac{100}{225}$, and $W = \{\text{woman}\}$, with $P(W \mid A) = 0.5$, $P(W \mid B) = 0.6$, $P(W \mid C) = 0.7$:
>
> $$
> \begin{aligned}
> P(W) &= P(W \mid A)P(A) + P(W \mid B)P(B) + P(W \mid C)P(C) && \text{total probability}\\
> &= 0.5 \cdot \tfrac{50}{225} + 0.6 \cdot \tfrac{75}{225} + 0.7 \cdot \tfrac{100}{225}\\
> &= \tfrac{25 + 45 + 70}{225} = \tfrac{140}{225}\\
> P(C \mid W) &= \frac{P(W \mid C)P(C)}{P(W)} = 0.7 \cdot \frac{100}{225} \cdot \frac{225}{140} = \frac{70}{140} = \frac12 && \text{Bayes}
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. In answering a question on a multiple-choice test a student either knows the answer or guesses. Let $\boldsymbol{p}$ be the probability that she knows the answer and $\boldsymbol{m}$ be the number of multiple-choice alternatives. Calculate:** *(course notes)*
>
> **(1) $\boldsymbol{P(\textbf{answers it correctly given she knows the answer})}$;**
>
> With $C = \{\text{correct}\}$ and $K = \{\text{knows}\}$,
>
> $$
> P(C \mid K) = 1
> $$
>
> **(2) $\boldsymbol{P(\textbf{answers it correctly given she guesses})}$;**
>
> $$
> P(C \mid K^c) = \frac1m
> $$
>
> **(3) $\boldsymbol{P(\textbf{knows the answer given she answers correctly})}$.**
>
> With the partition $\{K, K^c\}$, $P(K) = p$, and (1), (2),
>
> $$
> \begin{aligned}
> P(C) &= P(C \mid K)P(K) + P(C \mid K^c)P(K^c) = 1 \cdot p + \frac1m(1 - p) && \text{total probability}\\
> P(K \mid C) &= \frac{P(C \mid K)P(K)}{P(C)} = \frac{p}{p + \frac{1 - p}{m}} && \text{Bayes}\\
> &= \frac{mp}{mp + 1 - p} = \frac{mp}{1 + (m-1)p} && \times\, m
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. You have a blood test for some rare disease which occurs by chance in 1 in every 100,000 people.**
>
> **The test is fairly reliable; if you have the disease it will correctly say so with probability 0.95; if you do not have the disease, the test will wrongly say you do with probability 0.005.**
>
> **If the test says you do have the disease, what is the probability that this is a correct diagnosis?** *(course notes)*
>
> With the partition $\{D, D^c\}$, $D = \{\text{disease}\}$, $P(D) = 0.00001$, and $E = \{\text{test positive}\}$, with $P(E \mid D) = 0.95$, $P(E \mid D^c) = 0.005$,
>
> $$
> \begin{aligned}
> P(E) &= P(E \mid D)P(D) + P(E \mid D^c)P(D^c) && \text{total probability}\\
> &= 0.95 \cdot 0.00001 + 0.005 \cdot 0.99999\\
> &= 0.0000095 + 0.00499995 = 0.00500945\\
> P(D \mid E) &= \frac{P(E \mid D)P(D)}{P(E)} = \frac{0.0000095}{0.00500945} \approx 0.0019 && \text{Bayes}
> \end{aligned}
> $$

### 1.4 Inclusion–Exclusion Principle

$$
P\Big(\bigcup_{i=1}^{n}A_i\Big) = \sum_{k=1}^{n}(-1)^{k+1}\sum_{1 \le i_1 < \cdots < i_k \le n}P(A_{i_1}\cdots A_{i_k})
$$

For $n = 3$:

$$
\begin{aligned}
P(A \cup B \cup C) = {}&P(A) + P(B) + P(C)\\
&- P(AB) - P(AC) - P(BC) + P(ABC)
\end{aligned}
$$

<img src="assets/chap1-venn.png" alt="Venn diagram of three overlapping events A, B, C" style="zoom:60%;" />

## 2. Random Variables

### 2.1 Random Variables and the cdf

- ==**Random variable**==: a function $X : S \to \mathbb{R}$.
- ==**cdf**== $F(x) = P(X \le x)$: non-decreasing, right-continuous, $F(-\infty) = 0$, $F(\infty) = 1$.

### 2.2 Discrete Distributions

Independent trials, each a success w.p. $p$: Bino counts the successes in $n$ trials, Geo the trials up to the first success.

### 2.3 Poisson as a Limit of Binomials

If $np_n \to \lambda$,

$$
\begin{aligned}
\binom ni p_n^i(1 - p_n)^{n-i} &= \frac{n(n-1)\cdots(n-i+1)}{n^i}\cdot\frac{(np_n)^i}{i!}\cdot\Big(1 - \frac{np_n}{n}\Big)^{n-i}\\
&\to 1 \cdot \frac{\lambda^i}{i!} \cdot e^{-\lambda} = e^{-\lambda}\frac{\lambda^i}{i!}
\end{aligned}
$$

### 2.4 Continuous Distributions

A pdf $f = F'$ satisfies, for small $h$,

$$
P(x < X \le x + h) \approx hf(x)
$$

$$
\text{Gamma}(1, \lambda) = \text{Expo}(\lambda)
$$

$$
X \sim \text{N}(\mu, \sigma^2) \implies aX + b \sim \text{N}(a\mu + b, a^2\sigma^2)
$$

### 2.5 Expectation

$$
E[g(X)] = \sum_xg(x)p(x) \ \text{ or } \int g(x)f(x)\,dx, \qquad \mathrm{Var}(X) = E[X^2] - (E[X])^2
$$

Writing $X = \sum_{i \ge 0}\mathbf 1\{X > i\}$ for integer $X \ge 0$, or $X = \int_0^\infty \mathbf 1\{X > x\}\,dx$ for $X \ge 0$, and taking expectations gives the tail sums:

$$
\begin{aligned}
E[X] &= \sum_{i \ge 0}P(X > i) && X \in \{0, 1, \dots\}\\
E[X] &= \int_0^\infty P(X > x)\,dx && X \ge 0
\end{aligned}
$$

> [!NOTE]
>
> **Q. Check $\boldsymbol{E(X) = \int_0^\infty P\{X > x\}\,dx}$ for $\boldsymbol{X \sim E(\lambda)}$.** *(slide exercise)*
>
> $$
> \int_0^\infty P(X > x)\,dx = \int_0^\infty e^{-\lambda x}\,dx = \frac1\lambda = E[X], \qquad X \sim \text{Expo}(\lambda)
> $$

- ==**Max–min identity**==: $\{\max_{1 \le i \le m}X_i > t\} = \bigcup_{i=1}^{m}\{X_i > t\}$, so inclusion–exclusion and the tail sum give

  $$
  E\Big[\max_{1 \le i \le m}X_i\Big] = \sum_{k=1}^{m}(-1)^{k+1}\sum_{1 \le i_1 < \cdots < i_k \le m}E[\min(X_{i_1}, \dots, X_{i_k})]
  $$

> [!NOTE]
>
> **Q. (The Coupon Collecting Problem) There are $\boldsymbol{m}$ different types of coupons. Each time a person collects a coupon it is, independently of ones previously obtained, a type $\boldsymbol{j}$ coupon with probability $\boldsymbol{p_j}$, $\boldsymbol{\sum_{j=1}^{m} p_j = 1}$.**
>
> **Let $\boldsymbol{N}$ denote the number of coupons one needs to collect in order to have a complete collection of at least one of each type. Find $\boldsymbol{E[N]}$.** *(slide example, course notes, Chen's slides)*
>
> Let $X_i$ be the draw at which type $i$ first appears ($i = 1, \dots, m$). Each draw is of type $i$ w.p. $p_i$, independently, so $X_i \sim \text{Geo}(p_i)$, and the collection is complete at the last of these draws:
>
> $$
> N = \max(X_1, \dots, X_m)
> $$
>
> A set of types $\{i_1, \dots, i_k\}$ first shows up at the first draw of one of them, which happens w.p. $p_{i_1} + \cdots + p_{i_k}$ at each draw:
>
> $$
> \min(X_{i_1}, \dots, X_{i_k}) \sim \text{Geo}(p_{i_1} + \cdots + p_{i_k})
> $$
>
> By the max–min identity and $E[\text{Geo}(p)] = \frac1p$:
>
> $$
> \begin{aligned}
> E[N] &= \sum_{k=1}^{m}(-1)^{k+1}\sum_{1 \le i_1 < \cdots < i_k \le m}E[\min(X_{i_1}, \dots, X_{i_k})] && \text{max–min identity}\\
> &= \sum_{k=1}^{m}(-1)^{k+1}\sum_{1 \le i_1 < \cdots < i_k \le m}\frac{1}{p_{i_1} + \cdots + p_{i_k}} && E[\text{Geo}(p)] = \tfrac1p
> \end{aligned}
> $$

## 3. Several Random Variables

### 3.1 Joint Distributions

$$
p_X(x) = \sum_yp(x, y), \qquad f_X(x) = \int f(x, y)\,dy
$$

$$
E[g(X, Y)] = \sum_{x,y}g(x, y)p(x, y)
$$

Linearity holds whatever the dependence. With indicators, this counts:

$$
X = \sum_{i=1}^{n}\mathbf 1_{A_i} \implies E[X] = \sum_{i=1}^{n}P(A_i)
$$

### 3.2 Covariance

$$
\begin{aligned}
&\mathrm{Cov}(X, Y) = E[XY] - E[X]\,E[Y], \qquad \mathrm{Cov}(X, X) = \mathrm{Var}(X)\\
&\mathrm{Cov}(aX + bY, Z) = a\,\mathrm{Cov}(X, Z) + b\,\mathrm{Cov}(Y, Z)
\end{aligned}
$$

Expanding both slots of $\mathrm{Cov}\big(\sum_{i=1}^{n}a_iX_i, \sum_{j=1}^{n}a_jX_j\big)$:

$$
\begin{aligned}
\mathrm{Var}\Big(\sum_{i=1}^{n}a_iX_i\Big) &= \sum_{i=1}^{n}\sum_{j=1}^{n}a_ia_j\mathrm{Cov}(X_i, X_j) && \text{linearity}\\
&= \sum_{i=1}^{n}a_i^2\mathrm{Var}(X_i) + 2\sum_{1 \le i<j \le n}a_ia_j\mathrm{Cov}(X_i, X_j) && i = j \text{ terms}
\end{aligned}
$$

### 3.3 Independence

$$
\begin{aligned}
X \perp Y \iff& p(x, y) = p_X(x)p_Y(y) \ \text{or}\\
& f(x, y) = f_X(x)f_Y(y) \quad \forall (x, y)\\
\iff& E[g(X)h(Y)] = E[g(X)]\,E[h(Y)] \quad \forall \text{ bounded } g, h\\
\implies& \mathrm{Cov}(X, Y) = 0, \qquad \mathrm{Var}(X + Y) = \mathrm{Var}(X) + \mathrm{Var}(Y)
\end{aligned}
$$

One cell with $p(x, y) \ne p_X(x)p_Y(y)$ proves dependence. Independence gives $\mathrm{Cov}(X, Y) = 0$, one way only (example below).

$$
\rho = \frac{\mathrm{Cov}(X, Y)}{\sqrt{\mathrm{Var}(X)\mathrm{Var}(Y)}} \in [-1, 1]
$$

> [!NOTE]
>
> **Q. Independent r.v.'s are uncorrelated, but the converse is untrue: try to construct such an example.** *(slide exercise)*
>
> Take $X \sim \text{Unif}\{-1, 0, 1\}$ and $Y = X^2$:
>
> $$
> \begin{aligned}
> \mathrm{Cov}(X, Y) &= E[XY] - E[X]\,E[Y] = E[X^3] - E[X]\,E[X^2] && Y = X^2\\
> &= \frac{-1 + 0 + 1}{3} - 0 \cdot \frac23 = 0 && \text{uncorrelated}\\
> p(0, 0) &= P(X = 0) = \frac13 && Y = 0 \iff X = 0\\
> &\ne \frac13 \cdot \frac13 = p_X(0)\,p_Y(0) && \text{dependent}
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. Let $\boldsymbol{X}$ and $\boldsymbol{Y}$ be two independent geometric random variables having respective p.m.f. $\boldsymbol{f_X(x) = (1 - \lambda)\lambda^x}$ and $\boldsymbol{f_Y(y) = (1 - \mu)\mu^y}$ for $\boldsymbol{x \ge 0}$ and $\boldsymbol{y \ge 0}$. What is the p.m.f. of $\boldsymbol{Z = \min(X, Y)}$?** *(course notes)*
>
> Since $Z > z$ exactly when $X > z$ and $Y > z$, with $X \perp Y$:
>
> $$
> \begin{aligned}
> 1 - F_X(z) &= P(X > z) = \sum_{x = z+1}^{\infty}(1 - \lambda)\lambda^x\\
> &= (1 - \lambda)\frac{\lambda^{z+1}}{1 - \lambda} = \lambda^{z+1} && \text{geometric series}\\
> P(Z > z) &= (1 - F_X(z))(1 - F_Y(z)) = \lambda^{z+1}\mu^{z+1} && 1 - F_Y(z) = \mu^{z+1} \text{ likewise}\\
> P(Z = z) &= P(Z > z - 1) - P(Z > z) = (\lambda\mu)^z - (\lambda\mu)^{z+1}\\
> &= (1 - \lambda\mu)(\lambda\mu)^z, \quad z \ge 0\\
> \implies Z + 1 &\sim \text{Geo}(1 - \lambda\mu) && \text{Geo pmf } (1-p)^{x-1}p
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. A fair six-sided die with faces $\boldsymbol{\{1, 2, 3, 4, 5, 6\}}$ is rolled repeatedly and independently. The experiment stops once each face has appeared at least once. Let $\boldsymbol{T}$ be the total number of rolls required.**
>
> **Suppose that $\boldsymbol{T = T_1 + T_2 + T_3 + T_4 + T_5 + T_6}$, where:**
>
> - **$\boldsymbol{T_1 = 1}$,**
> - **for $\boldsymbol{i = 2, 3, \dots, 6}$, $\boldsymbol{T_i}$ is the number of additional rolls needed to observe a new face, given that $\boldsymbol{i - 1}$ distinct faces have already appeared.** *(Tut 1)*
>
> **1. Explain why each $\boldsymbol{T_i}$ is a geometric random variable.**
>
> After $i - 1$ distinct faces, the rolls are independent trials with a fixed chance of a new face, and $T_i$ counts them up to the first success.
>
> **2. Determine the parameter of $\boldsymbol{T_i}$.**
>
> With $i - 1$ faces seen, $6 - (i - 1)$ are still unseen:
>
> $$
> \begin{aligned}
> p_i &= \frac{6 - (i-1)}{6} = \frac{7 - i}{6} && p_1 = 1 \text{ matches } T_1 = 1\\
> T_i &\sim \text{Geo}\left(\frac{7-i}{6}\right)
> \end{aligned}
> $$
>
> **3. Use linearity of expectation to compute $\boldsymbol{E[T]}$.**
>
> By linearity and $E[\text{Geo}(p)] = \frac1p$,
>
> $$
> \begin{aligned}
> E[T] &= \sum_{i=1}^{6} E[T_i] = \sum_{i=1}^{6}\frac{1}{p_i} = \sum_{i=1}^{6}\frac{6}{7 - i}\\
> &= 6\left(1 + \frac12 + \frac13 + \frac14 + \frac15 + \frac16\right)\\
> &= 6 \cdot \frac{60 + 30 + 20 + 15 + 12 + 10}{60} = 6 \cdot \frac{147}{60} = 14.7
> \end{aligned}
> $$
>
> **4. Compute $\boldsymbol{\mathrm{Var}(T)}$.**
>
> The rolls start afresh after each new face, so the $T_i$ count disjoint runs of independent rolls and are independent. With $\mathrm{Var}(\text{Geo}(p)) = \frac{1 - p}{p^2}$,
>
> $$
> \begin{aligned}
> \mathrm{Var}(T) &= \sum_{i=1}^{6}\mathrm{Var}(T_i) = \sum_{i=1}^{6}\frac{1 - p_i}{p_i^2}\\
> &= \sum_{i=1}^{6}\frac{i - 1}{6} \cdot \frac{36}{(7 - i)^2} = \sum_{i=1}^{6}\frac{6(i - 1)}{(7 - i)^2} && 1 - p_i = \tfrac{i - 1}{6}\\
> &= 0 + \frac{6}{25} + \frac{12}{16} + \frac{18}{9} + \frac{24}{4} + \frac{30}{1}\\
> &= 0 + 0.24 + 0.75 + 2 + 6 + 30 = 38.99
> \end{aligned}
> $$

### 3.4 Moment Generating Function

$$
m(t) = E[e^{tX}], \qquad m^{(n)}(0) = E[X^n]
$$

$$
X \perp Y \implies m_{X+Y}(t) = E[e^{tX}e^{tY}] = m_X(t)m_Y(t)
$$

The mgf determines the distribution, so multiplying mgfs identifies sums of independent variables:

$$
m_{\text{Poisson}(\lambda)}(t) = e^{\lambda(e^t - 1)} \implies \text{Poisson}(\lambda_1) + \text{Poisson}(\lambda_2) = \text{Poisson}(\lambda_1 + \lambda_2)
$$

$$
\begin{aligned}
\text{Bino}(n_1, p) + \text{Bino}(n_2, p) &= \text{Bino}(n_1 + n_2, p)\\
\text{Gamma}(\alpha_1, \lambda) + \text{Gamma}(\alpha_2, \lambda) &= \text{Gamma}(\alpha_1 + \alpha_2, \lambda)\\
\text{N}(\mu_1, \sigma_1^2) + \text{N}(\mu_2, \sigma_2^2) &= \text{N}(\mu_1 + \mu_2, \sigma_1^2 + \sigma_2^2)\\
\underbrace{\text{Expo}(\lambda) + \cdots + \text{Expo}(\lambda)}_{n} &= \text{Gamma}(n, \lambda)
\end{aligned}
$$

Gamma rates never add:

$$
\text{Gamma}(\alpha, \lambda_1) + \text{Gamma}(\alpha, \lambda_2) \ne \text{Gamma}(\alpha, \lambda_1 + \lambda_2)
$$

> [!NOTE]
>
> **Q. Use the mgf to prove that if $\boldsymbol{X \sim \textbf{N}(\mu_1, \sigma_1^2)}$, $\boldsymbol{Y \sim \textbf{N}(\mu_2, \sigma_2^2)}$ are independent, then $\boldsymbol{X + Y \sim \textbf{N}(\mu_1 + \mu_2, \sigma_1^2 + \sigma_2^2)}$.** *(slide exercise)*
>
> By independence and the $\text{N}(\mu, \sigma^2)$ mgf $m(t) = e^{\mu t + \frac{\sigma^2t^2}{2}}$:
>
> $$
> \begin{aligned}
> m_{X+Y}(t) &= m_X(t)\,m_Y(t) && X \perp Y\\
> &= e^{\mu_1t + \frac{\sigma_1^2t^2}{2}}\,e^{\mu_2t + \frac{\sigma_2^2t^2}{2}}\\
> &= e^{(\mu_1+\mu_2)t + \frac{(\sigma_1^2+\sigma_2^2)t^2}{2}}\\
> \implies X + Y &\sim \text{N}(\mu_1 + \mu_2, \sigma_1^2 + \sigma_2^2) && \text{uniqueness}
> \end{aligned}
> $$

### 3.5 Sample Mean and Sample Variance

For i.i.d. $X_i$ with mean $\mu$ and variance $\sigma^2$,

$$
\overline X = \frac1n\sum_{i=1}^{n}X_i, \qquad S^2 = \frac{1}{n-1}\sum_{i=1}^{n}(X_i - \overline X)^2
$$

$$
\begin{aligned}
&E[\overline X] = \mu, \qquad \mathrm{Var}(\overline X) = \frac{\sigma^2}{n}\\
&\sum_{i=1}^{n}(X_i - \overline X)^2 = \sum_{i=1}^{n}(X_i - \mu)^2 - n(\overline X - \mu)^2\\
\implies& E[S^2] = \frac{n\sigma^2 - \sigma^2}{n - 1} = \sigma^2
\end{aligned}
$$

For normal samples, $\overline X$ and $S^2$ are independent and, with $\chi^2_k$ the law of a sum of $k$ squared independent $\text{N}(0, 1)$,

$$
\overline X \sim \text{N}\Big(\mu, \frac{\sigma^2}{n}\Big), \qquad \frac{(n-1)S^2}{\sigma^2} \sim \chi^2_{n-1}
$$

### 3.6 Multivariate Change of Variables

If $(U, V)$ is a one-to-one function of $(X, Y)$, with inverse $x(u, v)$, $y(u, v)$:

$$
f_{U,V}(u, v) = f_{X,Y}\big(x(u, v), y(u, v)\big)\,|J|
$$

$$
J = \det\frac{\partial(x, y)}{\partial(u, v)} = \det\begin{pmatrix}\frac{\partial x}{\partial u} & \frac{\partial x}{\partial v}\\ \frac{\partial y}{\partial u} & \frac{\partial y}{\partial v}\end{pmatrix}
$$

> [!NOTE]
>
> **Q. Let $\boldsymbol{X \sim \gamma(\alpha, \lambda)}$ and $\boldsymbol{Y \sim \gamma(\beta, \lambda)}$ be independent. Find the joint density (distribution) of $\boldsymbol{(U, V)}$ where $\boldsymbol{U = X + Y}$ and $\boldsymbol{V = \frac{X}{X + Y}}$.** *(slide example)*
>
> With the inverse map $x = uv$, $y = u(1 - v)$,
>
> $$
> \begin{aligned}
> f_{X,Y}(x, y) &= \frac{\lambda e^{-\lambda x}(\lambda x)^{\alpha-1}}{\Gamma(\alpha)}\cdot\frac{\lambda e^{-\lambda y}(\lambda y)^{\beta-1}}{\Gamma(\beta)} && X \perp Y,\ \text{Gamma pdfs}\\
> &= \frac{\lambda^{\alpha+\beta}e^{-\lambda(x+y)}}{\Gamma(\alpha)\Gamma(\beta)}x^{\alpha-1}y^{\beta-1}, \quad x, y > 0\\
> J &= \det\frac{\partial(x, y)}{\partial(u, v)} = \begin{vmatrix} v & u\\ 1 - v & -u\end{vmatrix} = -uv - u(1 - v) = -u\\
> f_{U,V}(u, v) &= f_{X,Y}\big(uv, u(1 - v)\big)\,|J|, \quad u > 0,\ 0 < v < 1 && |J| = u\\
> &= \frac{\lambda^{\alpha+\beta}e^{-\lambda u}}{\Gamma(\alpha)\Gamma(\beta)}(uv)^{\alpha-1}\big(u(1 - v)\big)^{\beta-1}u && x + y = u\\
> &= \frac{\lambda^{\alpha+\beta}u^{\alpha+\beta-1}e^{-\lambda u}}{\Gamma(\alpha)\Gamma(\beta)}v^{\alpha-1}(1 - v)^{\beta-1}
> \end{aligned}
> $$
>
> Writing $\lambda^{\alpha+\beta}u^{\alpha+\beta-1} = \lambda(\lambda u)^{\alpha+\beta-1}$ and multiplying and dividing by $\Gamma(\alpha+\beta)$,
>
> $$
> \begin{aligned}
> f_{U,V}(u, v) &= \frac{\lambda e^{-\lambda u}(\lambda u)^{\alpha+\beta-1}}{\Gamma(\alpha+\beta)} && \text{Gamma}(\alpha + \beta, \lambda) \text{ pdf}\\
> &\quad \cdot \frac{\Gamma(\alpha+\beta)}{\Gamma(\alpha)\Gamma(\beta)}v^{\alpha-1}(1 - v)^{\beta-1} && \text{Beta}(\alpha, \beta) \text{ pdf}\\
> \implies U &\sim \text{Gamma}(\alpha + \beta, \lambda),\ V \sim \text{Beta}(\alpha, \beta),\ U \perp V && \text{factorises}
> \end{aligned}
> $$

### 3.7 Order Statistics

For i.i.d. $X_1, \dots, X_n$ with cdf $F$ and pdf $f$, $X_{(i)} \in (x, x + dx]$ needs $i - 1$ values below $x$, one in $(x, x + dx]$ and $n - i$ above:

$$
f_{(i)}(x) = \frac{n!}{(i-1)!\,(n-i)!}f(x)F(x)^{i-1}(1 - F(x))^{n-i}
$$

and jointly

$$
f_{(1), \dots, (n)}(x_1, \dots, x_n) = n!\,f(x_1)\cdots f(x_n), \qquad x_1 < \cdots < x_n
$$

For independent variables with cdfs $F_i$, $\min_{1 \le i \le n}X_i > x$ iff every $X_i > x$, and $\max_{1 \le i \le n}X_i \le x$ iff every $X_i \le x$:

$$
P\Big(\min_{1 \le i \le n}X_i > x\Big) = \prod_{i=1}^{n}(1 - F_i(x)), \qquad P\Big(\max_{1 \le i \le n}X_i \le x\Big) = \prod_{i=1}^{n}F_i(x)
$$

## 4. Limit Theorems

For i.i.d. $X_i$ with mean $\mu$ (and variance $\sigma^2$ for the CLT):

- ==**SLLN**==: $\overline X \to \mu$ with probability 1.
- ==**CLT**==:

  $$
  \sqrt n\,\frac{\overline X - \mu}{\sigma} \to \text{N}(0, 1)
  $$

Stirling's formula follows, heuristically, from the CLT for $S_n \sim \text{Poisson}(n)$, a sum of $n$ i.i.d. $\text{Poisson}(1)$ with $\mu = \sigma^2 = 1$:

$$
\begin{aligned}
e^{-n}\frac{n^n}{n!} = P(S_n = n) &= P\Big({-\frac{1}{\sqrt n}} < \sqrt n\,(\overline X - 1) \le 0\Big) && n - 1 < S_n \le n\\
&\approx \int_{-\frac{1}{\sqrt n}}^{0}\frac{1}{\sqrt{2\pi}}e^{-x^2/2}\,dx \approx \frac{1}{\sqrt n}\cdot\frac{1}{\sqrt{2\pi}} && \text{CLT}\\
\implies n! &\sim \sqrt{2\pi n}\Big(\frac ne\Big)^n
\end{aligned}
$$

## 5. Stochastic Processes

A ==**stochastic process**== $\{X_t : t \in T\}$ is a family of random variables indexed by time. Its values form the state space.

| State space \ Time | Discrete | Continuous |
|---|---|---|
| Discrete | random walk, Markov chains | Poisson processes, continuous-time Markov chains |
| Continuous | time series | Brownian motion |

> [!NOTE]
>
> **Q. What are the index set and state space of the stochastic process?** *(Chen's slides)*
>
> **Outcomes of flipping a coin.**
>
> $$
> \text{index set } \{1, 2, 3, \dots\} \text{ (discrete)}, \qquad \text{state space } \{H, T\} \text{ (discrete)}
> $$
>
> **Number of students in Pandora from 10 am to 2 pm.**
>
> $$
> \text{index set } [10, 14] \text{ hours (continuous)}, \qquad \text{state space } \{0, 1, 2, \dots\} \text{ (discrete)}
> $$

## 6. Conditional Distributions and Conditional Expectation

### 6.1 Conditional pmf

$$
p_{X \mid Y}(x \mid y) = \frac{p(x, y)}{p_Y(y)}, \qquad E[X \mid Y = y] = \sum_xx\,p_{X \mid Y}(x \mid y)
$$

For independent $X$, $Y$ the conditional law is the unconditional one:

$$
p_{X \mid Y}(x \mid y) = \frac{p_X(x)p_Y(y)}{p_Y(y)} = p_X(x)
$$

> [!NOTE]
>
> **Q. Suppose that $\boldsymbol{p(x, y)}$, the joint pmf of $\boldsymbol{(X, Y)}$, is given by $\boldsymbol{p(1,1) = 0.5}$, $\boldsymbol{p(1,2) = 0.1}$, $\boldsymbol{p(2,1) = 0.1}$, $\boldsymbol{p(2,2) = 0.3}$. Calculate the conditional distribution $\boldsymbol{p_{X|Y}(\cdot \mid Y = 1)}$.** *(slide example, course notes)*
>
> $$
> \begin{aligned}
> p_Y(1) &= p(1,1) + p(2,1) = 0.5 + 0.1 = 0.6 && p_Y(y) = \textstyle\sum_{x=1}^{2} p(x, y)\\
> p_{X \mid Y}(1 \mid 1) &= \frac{p(1, 1)}{p_Y(1)} = \frac{0.5}{0.6} = \frac56 && p_{X \mid Y}(x \mid y) = \tfrac{p(x, y)}{p_Y(y)}\\
> p_{X \mid Y}(2 \mid 1) &= \frac{p(2, 1)}{p_Y(1)} = \frac{0.1}{0.6} = \frac16
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. Let $\boldsymbol{X \sim \textbf{Poisson}(\lambda_1)}$ and $\boldsymbol{Y \sim \textbf{Poisson}(\lambda_2)}$ be independent Poisson r.v.'s. Calculate the conditional expectation $\boldsymbol{E[X \mid X + Y = n]}$ where $\boldsymbol{n \in \mathbb{N}}$.** *(slide example, course notes, Chen's slides)*
>
> Since $\{X = k, X + Y = n\} = \{X = k, Y = n - k\}$, $X \perp Y$ and $X + Y \sim \text{Poisson}(\lambda_1 + \lambda_2)$,
>
> $$
> \begin{aligned}
> P(X = k \mid X + Y = n) &= \frac{P(X = k, Y = n - k)}{P(X + Y = n)} && \text{same event}\\
> &= \frac{P(X = k)\,P(Y = n - k)}{P(X + Y = n)} && X \perp Y\\
> &= \frac{e^{-\lambda_1}\frac{\lambda_1^k}{k!}\cdot e^{-\lambda_2}\frac{\lambda_2^{n-k}}{(n-k)!}}{e^{-(\lambda_1 + \lambda_2)}\frac{(\lambda_1 + \lambda_2)^n}{n!}} && \text{Poisson pmfs}\\
> &= \frac{n!}{k!\,(n-k)!}\cdot\frac{\lambda_1^k\,\lambda_2^{n-k}}{(\lambda_1 + \lambda_2)^n} && \text{cancel } e^{-(\lambda_1 + \lambda_2)}\\
> &= \binom{n}{k}\left(\frac{\lambda_1}{\lambda_1 + \lambda_2}\right)^k\left(\frac{\lambda_2}{\lambda_1 + \lambda_2}\right)^{n-k}\\
> &= \binom{n}{k}p^k(1 - p)^{n-k}, \quad 0 \le k \le n && p = \tfrac{\lambda_1}{\lambda_1 + \lambda_2}\\
> \implies X \mid X + Y = n &\sim \text{Bino}(n, p) && \text{Bino pmf}\\
> E[X \mid X + Y = n] &= np = \frac{n\lambda_1}{\lambda_1 + \lambda_2} && \text{Bino mean}
> \end{aligned}
> $$
>
> **Question: what is the conditional variance of $\boldsymbol{X}$ given $\boldsymbol{X + Y = n}$?**
>
> By the $\text{Bino}(n, p)$ variance:
>
> $$
> \mathrm{Var}(X \mid X + Y = n) = np(1 - p) = \frac{n\lambda_1\lambda_2}{(\lambda_1 + \lambda_2)^2}
> $$

> [!NOTE]
>
> **Q. Let $\boldsymbol{X \sim \textbf{Bino}(n_1, p)}$ and $\boldsymbol{Y \sim \textbf{Bino}(n_2, p)}$ be independent binomial r.v.'s. Determine the conditional distribution of $\boldsymbol{X}$ given that $\boldsymbol{X + Y = m}$ where $\boldsymbol{m \le n_1 + n_2}$ is a given nonnegative integer.** *(slide example)*
>
> Since $X \perp Y$ and $X + Y \sim \text{Bino}(n_1 + n_2, p)$,
>
> $$
> \begin{aligned}
> P(X = k \mid X + Y = m) &= \frac{P(X = k)\,P(Y = m - k)}{P(X + Y = m)}\\
> &= \frac{\binom{n_1}{k}p^k(1-p)^{n_1-k}\,\binom{n_2}{m-k}p^{m-k}(1-p)^{n_2-m+k}}{\binom{n_1+n_2}{m}\,p^m(1-p)^{n_1+n_2-m}} && \text{binomial pmfs}\\
> &= \frac{\binom{n_1}{k}\binom{n_2}{m-k}\,p^m(1-p)^{n_1+n_2-m}}{\binom{n_1+n_2}{m}\,p^m(1-p)^{n_1+n_2-m}} && p^kp^{m-k} = p^m\\
> &= \frac{\binom{n_1}{k}\binom{n_2}{m-k}}{\binom{n_1+n_2}{m}} && \text{cancel}
> \end{aligned}
> $$
>
> for $\max\{0, m - n_2\} \le k \le \min\{n_1, m\}$. This is the hypergeometric pmf, the law of the number of black balls among $m$ drawn from $n_1$ black and $n_2$ white:
>
> $$
> X \mid X + Y = m \sim \text{Hypergeo}(m; n_1, n_2)
> $$

### 6.2 Conditional pdf

$$
f_{X \mid Y}(x \mid y) = \frac{f(x, y)}{f_Y(y)}, \qquad E[X \mid Y = y] = \int x\,f_{X \mid Y}(x \mid y)\,dx
$$

> [!NOTE]
>
> **Q. Suppose $\boldsymbol{X}$ and $\boldsymbol{Y}$ have joint density function $\boldsymbol{f(x, y) = \frac12 ye^{-xy}}$, $\boldsymbol{0 < x < \infty}$, $\boldsymbol{0 < y < \infty}$, and 0 otherwise. Compute $\boldsymbol{E[e^{X/2} \mid Y = 1]}$.** *(slide example, course notes)*
>
> $$
> \begin{aligned}
> f_Y(1) &= \int_0^\infty f(x, 1)\,dx = \int_0^\infty \frac12e^{-x}\,dx = \frac12 && \text{marginal}\\
> f_{X \mid Y}(x \mid 1) &= \frac{f(x, 1)}{f_Y(1)} = \frac{\frac12e^{-x}}{\frac12} = e^{-x}, \quad x > 0 && X \mid Y = 1 \sim \text{Expo}(1)\\
> E[e^{X/2} \mid Y = 1] &= \int_0^\infty e^{x/2}\,f_{X \mid Y}(x \mid 1)\,dx = \int_0^\infty e^{x/2}e^{-x}\,dx\\
> &= \int_0^\infty e^{-x/2}\,dx = 2 && \textstyle\int_0^\infty e^{-cx}\,dx = \frac1c
> \end{aligned}
> $$
>
> The slides print $0 < y < \infty$ and the course notes $0 < y \le 1$. Neither makes $f$ integrate to 1, and $0 < y < 2$ does. The answer uses only $f(x, 1)$, so it is 2 in every version.

> [!NOTE]
>
> **Q. Let $\boldsymbol{X_1}$ and $\boldsymbol{X_2}$ be independent exponential random variables with rates $\boldsymbol{\mu_1}$ and $\boldsymbol{\mu_2}$. Find the conditional density of $\boldsymbol{X_1}$ given that $\boldsymbol{X_1 + X_2 = t}$.** *(Chen's slides)*
>
> By the law given a sum, with $X_1 \perp X_2$ and the convolution for $f_{X_1+X_2}$:
>
> $$
> f_{X_1 \mid X_1+X_2}(x \mid t) = \frac{f_{X_1}(x)\,f_{X_2}(t - x)}{f_{X_1+X_2}(t)}, \qquad f_{X_1+X_2}(t) = \int_0^t f_{X_1}(x)\,f_{X_2}(t - x)\,dx
> $$
>
> **Case $\boldsymbol{\mu_1 \ne \mu_2}$**
>
> $$
> \begin{aligned}
> f_{X_1}(x)\,f_{X_2}(t - x) &= \mu_1e^{-\mu_1x}\,\mu_2e^{-\mu_2(t - x)} && \text{Expo pdfs}\\
> &= \mu_1\mu_2e^{-\mu_2t}e^{-(\mu_1 - \mu_2)x}, \quad 0 < x < t\\
> f_{X_1+X_2}(t) &= \mu_1\mu_2e^{-\mu_2t}\int_0^t e^{-(\mu_1 - \mu_2)x}\,dx\\
> &= \mu_1\mu_2e^{-\mu_2t}\,\frac{1 - e^{-(\mu_1 - \mu_2)t}}{\mu_1 - \mu_2} && \textstyle\int_0^t e^{-cx}\,dx = \frac{1 - e^{-ct}}{c}\\
> f_{X_1 \mid X_1+X_2}(x \mid t) &= \frac{(\mu_1 - \mu_2)\mu_1\mu_2e^{-\mu_2t}e^{-(\mu_1 - \mu_2)x}}{\mu_1\mu_2e^{-\mu_2t}\big(1 - e^{-(\mu_1 - \mu_2)t}\big)}\\
> &= \frac{(\mu_1 - \mu_2)e^{-(\mu_1 - \mu_2)x}}{1 - e^{-(\mu_1 - \mu_2)t}}, \quad 0 < x < t && \text{cancel } \mu_1\mu_2e^{-\mu_2t}
> \end{aligned}
> $$
>
> **Case $\boldsymbol{\mu_1 = \mu_2 = \mu}$**
>
> $$
> \begin{aligned}
> f_{X_1}(x)\,f_{X_2}(t - x) &= \mu^2e^{-\mu t}, \quad 0 < x < t && \text{constant in } x\\
> f_{X_1+X_2}(t) &= \int_0^t \mu^2e^{-\mu t}\,dx = t\mu^2e^{-\mu t}\\
> f_{X_1 \mid X_1+X_2}(x \mid t) &= \frac{\mu^2e^{-\mu t}}{t\mu^2e^{-\mu t}} = \frac1t, \quad 0 < x < t\\
> \implies X_1 \mid X_1 + X_2 = t &\sim \text{Unif}(0, t)
> \end{aligned}
> $$

## 7. Computing Expectations by Conditioning

### 7.1 Conditional Expectation as a Random Variable

==**Conditional expectation**== $E[X \mid Y] = g(Y)$ with $g(y) = E[X \mid Y = y]$ is a random variable. ==**Tower property**==: averaging the conditional means gives the mean:

$$
\begin{aligned}
E[X] = E[E[X \mid Y]] &= \begin{cases}\sum_yE[X \mid Y = y]P(Y = y) & Y \text{ discrete}\\ \int E[X \mid Y = y]f_Y(y)\,dy & Y \text{ continuous}\end{cases}
\end{aligned}
$$

Proof (discrete):

$$
\sum_y\Big(\sum_xx\frac{p(x, y)}{p_Y(y)}\Big)p_Y(y) = \sum_xx\sum_yp(x, y) = \sum_xxp_X(x) = E[X]
$$

$$
\begin{aligned}
&E[aX + bZ \mid Y] = aE[X \mid Y] + bE[Z \mid Y]\\
&X \perp Y \implies E[X \mid Y] = E[X]\\
&E[h(Y)X \mid Y] = h(Y)E[X \mid Y]
\end{aligned}
$$

> [!NOTE]
>
> **Q. Let $\boldsymbol{X}$ be the output of throwing a dice and $\boldsymbol{Y = \mathbf{1}(X \textbf{ is odd})}$. Write $\boldsymbol{Z = E[X \mid Y]}$ as a random variable, and check $\boldsymbol{E[E[X \mid Y]] = E[X]}$.** *(Chen's slides)*
>
> $$
> \begin{aligned}
> X \mid Y &\sim \begin{cases}\text{Unif}\{1, 3, 5\} & Y = 1\\ \text{Unif}\{2, 4, 6\} & Y = 0\end{cases}\\
> E[X \mid Y = 1] &= \frac{1 + 3 + 5}{3} = 3, \qquad E[X \mid Y = 0] = \frac{2 + 4 + 6}{3} = 4\\
> Z = E[X \mid Y] &= \begin{cases}3 & Y = 1\\ 4 & Y = 0\end{cases} = 3 + \mathbf 1\{Y = 0\}, \qquad P(Z = 3) = P(Z = 4) = \frac12\\
> E[E[X \mid Y]] &= 3 \cdot \frac12 + 4 \cdot \frac12 = \frac72 = \frac{1 + 2 + \cdots + 6}{6} = E[X] && \text{tower property}
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. $\boldsymbol{(X, Y)}$ has the joint pdf $\boldsymbol{f(x, y) = 6xy(2 - x - y)}$, $\boldsymbol{0 < x < 1}$, $\boldsymbol{0 < y < 1}$, and 0 otherwise.** *(slide example, course notes)*
>
> **Compute the conditional expectation of $\boldsymbol{X}$ given that $\boldsymbol{Y = y}$, where $\boldsymbol{0 < y < 1}$.**
>
> $$
> \begin{aligned}
> f_Y(y) &= \int_0^1 6xy(2 - x - y)\,dx = 6y\int_0^1 (2x - x^2 - xy)\,dx && \text{marginal}\\
> &= 6y\left(1 - \frac13 - \frac y2\right) = 4y - 3y^2 = y(4 - 3y)\\
> f_{X \mid Y}(x \mid y) &= \frac{f(x, y)}{f_Y(y)} = \frac{6xy(2 - x - y)}{y(4 - 3y)}\\
> &= \frac{6x(2 - x - y)}{4 - 3y}, \quad 0 < x < 1\\
> E[X \mid Y = y] &= \int_0^1 x\,f_{X \mid Y}(x \mid y)\,dx = \frac{6}{4 - 3y}\int_0^1 (2x^2 - x^3 - x^2y)\,dx\\
> &= \frac{6}{4 - 3y}\left(\frac23 - \frac14 - \frac y3\right) = \frac{6}{4 - 3y}\cdot\frac{5 - 4y}{12}\\
> &= \frac{5 - 4y}{8 - 6y}
> \end{aligned}
> $$
>
> **Find $\boldsymbol{E[X \mid Y]}$, $\boldsymbol{E[E[X \mid Y]]}$, $\boldsymbol{E[X]}$.**
>
> $$
> \begin{aligned}
> E[X \mid Y] &= \frac{5 - 4Y}{8 - 6Y}\\
> E[E[X \mid Y]] &= \int_0^1 E[X \mid Y = y]\,f_Y(y)\,dy && \text{tower property}\\
> &= \int_0^1 \frac{5 - 4y}{2(4 - 3y)}\,y(4 - 3y)\,dy = \int_0^1 \frac{5y - 4y^2}{2}\,dy\\
> &= \frac12\left(\frac52 - \frac43\right) = \frac12 \cdot \frac76 = \frac{7}{12}
> \end{aligned}
> $$
>
> Since $f_X(x) = 4x - 3x^2 = f_Y(x)$ by symmetry,
>
> $$
> E[X] = \int_0^1 x(4x - 3x^2)\,dx = \frac43 - \frac34 = \frac{7}{12}
> $$

> [!NOTE]
>
> **Q. The joint probability mass function of $\boldsymbol{X}$ and $\boldsymbol{Y}$ is given by** *(Quiz 1 Thursday)*
>
> | | $\boldsymbol{X = 1}$ | $\boldsymbol{X = 2}$ | $\boldsymbol{X = 3}$ |
> |---|---|---|---|
> | $Y = 1$ | $\frac19$ | $\frac13$ | $\frac19$ |
> | $Y = 2$ | $\frac19$ | $0$ | $\frac1{18}$ |
> | $Y = 3$ | $0$ | $\frac16$ | $\frac19$ |
>
> **(a) Compute $\boldsymbol{E[X \mid Y = i]}$ for $\boldsymbol{i = 1, 2, 3}$.**
>
> Row sums give $p_Y$, and each row divided by its sum gives $p_{X \mid Y}$, listed for $x = 1, 2, 3$:
>
> $$
> \begin{aligned}
> p_Y(1) &= \tfrac19 + \tfrac13 + \tfrac19 = \tfrac59 && p_Y(i) = \textstyle\sum_{x=1}^{3} p(x, i)\\
> p_Y(2) &= \tfrac19 + 0 + \tfrac1{18} = \tfrac16\\
> p_Y(3) &= 0 + \tfrac16 + \tfrac19 = \tfrac{5}{18}\\
> p_{X \mid Y}(\cdot \mid 1) &= \tfrac95\big(\tfrac19, \tfrac13, \tfrac19\big) = \big(\tfrac15, \tfrac35, \tfrac15\big) && p_{X \mid Y}(x \mid i) = \tfrac{p(x, i)}{p_Y(i)}\\
> p_{X \mid Y}(\cdot \mid 2) &= 6\big(\tfrac19, 0, \tfrac1{18}\big) = \big(\tfrac23, 0, \tfrac13\big)\\
> p_{X \mid Y}(\cdot \mid 3) &= \tfrac{18}{5}\big(0, \tfrac16, \tfrac19\big) = \big(0, \tfrac35, \tfrac25\big)\\
> E[X \mid Y = 1] &= 1 \cdot \tfrac15 + 2 \cdot \tfrac35 + 3 \cdot \tfrac15 = 2 && E[X \mid Y = i] = \textstyle\sum_{x=1}^{3} x\,p_{X \mid Y}(x \mid i)\\
> E[X \mid Y = 2] &= 1 \cdot \tfrac23 + 2 \cdot 0 + 3 \cdot \tfrac13 = \tfrac53\\
> E[X \mid Y = 3] &= 1 \cdot 0 + 2 \cdot \tfrac35 + 3 \cdot \tfrac25 = \tfrac{12}{5}
> \end{aligned}
> $$
>
> **(b) Hence, write $\boldsymbol{E[X \mid Y]}$ explicitly as a random variable.**
>
> $$
> E[X \mid Y] = \begin{cases}2 & Y = 1\\ \dfrac53 & Y = 2\\ \dfrac{12}{5} & Y = 3\end{cases}
> $$

> [!NOTE]
>
> **Q. Consider $\boldsymbol{n}$ tosses of a fair die and let $\boldsymbol{X_1}$ and $\boldsymbol{X_2}$ be the number of tosses the die shows the numbers 1 and 2, respectively.** *(2023 midterm)*
>
> **(a) Find $\boldsymbol{E[X_1^2]}$.**
>
> Since $X_1 \sim \text{Bino}(n, \frac16)$, with mean $np$ and variance $np(1-p)$,
>
> $$
> \begin{aligned}
> E[X_1^2] &= \mathrm{Var}(X_1) + (E[X_1])^2 && \mathrm{Var}(X_1) = E[X_1^2] - (E[X_1])^2\\
> &= n \cdot \frac16 \cdot \frac56 + \Big(\frac n6\Big)^2 = \frac{5n + n^2}{36} = \frac{n(n+5)}{36}
> \end{aligned}
> $$
>
> **(b) Find $\boldsymbol{E[X_1^2 \mid X_2 = 0]}$.**
>
> Given $X_2 = 0$, the tosses are independent and uniform on $\{1, 3, 4, 5, 6\}$, so, as in (a),
>
> $$
> \begin{aligned}
> X_1 \mid X_2 = 0 &\sim \text{Bino}(n, \tfrac15)\\
> E[X_1^2 \mid X_2 = 0] &= \mathrm{Var}(X_1 \mid X_2 = 0) + (E[X_1 \mid X_2 = 0])^2\\
> &= n \cdot \frac15 \cdot \frac45 + \Big(\frac n5\Big)^2 = \frac{4n + n^2}{25} = \frac{n(n+4)}{25}
> \end{aligned}
> $$
>
> **(c) Find $\boldsymbol{E[X_1^2 \mid X_2 > 0]}$.**
>
> Let $q = P(X_2 = 0) = \left(\frac56\right)^n$. Conditioning on $\{X_2 = 0\}$ and $\{X_2 > 0\}$, with (a) and (b),
>
> $$
> \begin{aligned}
> E[X_1^2] &= E[X_1^2 \mid X_2 = 0]\,q + E[X_1^2 \mid X_2 > 0]\,(1 - q) && \text{tower property}\\
> \implies E[X_1^2 \mid X_2 > 0] &= \frac{E[X_1^2] - q\,E[X_1^2 \mid X_2 = 0]}{1 - q}\\
> &= \frac{\frac{n(n+5)}{36} - \frac{n(n+4)}{25}\left(\frac56\right)^n}{1 - \left(\frac56\right)^n}
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. Let $\boldsymbol{X_1, \dots, X_n}$ be independent and identically distributed random variables with mean $\boldsymbol{\mu}$. Define $\boldsymbol{S_n = X_1 + \cdots + X_n}$. Calculate:** *(Quiz 1 Wednesday)*
>
> **(a) $\boldsymbol{E[S_n \mid X_1]}$;**
>
> Since $X_i \perp X_1$ for $i \ge 2$, each with mean $\mu$,
>
> $$
> \begin{aligned}
> E[S_n \mid X_1] &= E[X_1 \mid X_1] + \sum_{i=2}^{n}E[X_i \mid X_1] && \text{linearity}\\
> &= X_1 + \sum_{i=2}^{n}E[X_i] && X_1 \text{ known},\ X_i \perp X_1\\
> &= X_1 + (n-1)\mu
> \end{aligned}
> $$
>
> **(b) $\boldsymbol{E[X_1 \mid S_n]}$.**
>
> Since the $X_i$ are i.i.d., the $E[X_i \mid S_n]$ are all equal by symmetry, so
>
> $$
> \begin{aligned}
> S_n = E[S_n \mid S_n] &= \sum_{i=1}^{n}E[X_i \mid S_n] && \text{linearity}\\
> &= nE[X_1 \mid S_n] && \text{symmetry}\\
> \implies E[X_1 \mid S_n] &= \frac{S_n}{n}
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. Let $\boldsymbol{(X_k)_{k \ge 1}}$ be i.i.d. with $\boldsymbol{\Pr(X_k = 1) = \Pr(X_k = -1) = \frac12}$, and define the simple symmetric random walk $\boldsymbol{S_n = \sum_{k=1}^{n}X_k}$.** *(2025 midterm)*
>
> **(a) Compute $\boldsymbol{E[X_1 \mid S_n = 0]}$ and $\boldsymbol{E[S_n \mid X_1 = 1]}$.**
>
> For odd $n$, $S_n$ is odd, so $S_n = 0$ is impossible.
>
> For even $n$, since the $X_k$ are i.i.d., the $E[X_k \mid S_n = 0]$ are all equal by symmetry, so
>
> $$
> \begin{aligned}
> 0 = E[S_n \mid S_n = 0] &= \sum_{k=1}^{n}E[X_k \mid S_n = 0] && \text{linearity}\\
> &= nE[X_1 \mid S_n = 0] && \text{symmetry}\\
> \implies E[X_1 \mid S_n = 0] &= 0
> \end{aligned}
> $$
>
> and, since $X_k \perp X_1$ for $k \ge 2$, each with mean $\mu = 1 \cdot \frac12 + (-1) \cdot \frac12 = 0$,
>
> $$
> \begin{aligned}
> E[S_n \mid X_1 = 1] &= 1 + \sum_{k=2}^{n}E[X_k \mid X_1 = 1] && \text{linearity}\\
> &= 1 + \sum_{k=2}^{n}E[X_k] && \text{independence}\\
> &= 1 + (n-1)\mu = 1
> \end{aligned}
> $$
>
> **(b) Show that $\boldsymbol{E[X_1 \mid S_n] = \frac{S_n}{n}}$ and $\boldsymbol{E[S_n \mid X_1] = X_1}$.**
>
> As in (a), the $E[X_k \mid S_n]$ are all equal by symmetry, so
>
> $$
> \begin{aligned}
> S_n = E[S_n \mid S_n] &= \sum_{k=1}^{n}E[X_k \mid S_n] && \text{linearity}\\
> &= nE[X_1 \mid S_n] && \text{symmetry}\\
> \implies E[X_1 \mid S_n] &= \frac{S_n}{n}
> \end{aligned}
> $$
>
> and, since $X_k \perp X_1$ for $k \ge 2$, each with mean $\mu = 0$,
>
> $$
> \begin{aligned}
> E[S_n \mid X_1] &= E[X_1 \mid X_1] + \sum_{k=2}^{n}E[X_k \mid X_1] && \text{linearity}\\
> &= X_1 + \sum_{k=2}^{n}E[X_k] && X_1 \text{ known},\ X_k \perp X_1\\
> &= X_1 + (n-1)\mu = X_1
> \end{aligned}
> $$
>
> **(c) Find the limits $\boldsymbol{\lim_{n\to\infty}E[X_1 \mid S_n]}$ and $\boldsymbol{\lim_{n\to\infty}E[S_n \mid X_1]}$ (as random variables, if relevant).**
>
> With (b), the first limit holding with probability 1:
>
> $$
> \begin{aligned}
> E[X_1 \mid S_n] &= \frac{S_n}{n} = \overline X \to \mu = 0 && \text{SLLN}\\
> E[S_n \mid X_1] &= X_1 \to X_1 && \text{free of } n
> \end{aligned}
> $$
>
> **(d) Are $\boldsymbol{E[X_1 \mid S_n]}$ and $\boldsymbol{X_2}$ independent? How about $\boldsymbol{E[S_n \mid X_1]}$ and $\boldsymbol{X_2}$? And $\boldsymbol{E[X_1 \mid S_n]}$ and $\boldsymbol{E[S_n \mid X_1]}$? Justify your answers.**
>
> For $n = 1$, both conditional means equal $X_1$: ✅ each is independent of $X_2$, ❌ not of each other.
>
> ❌ For $n \ge 2$, $E[X_1 \mid S_n] = \frac{S_n}{n}$ and $X_2$ are correlated, hence dependent:
>
> $$
> \begin{aligned}
> \mathrm{Cov}\left(\frac{S_n}{n}, X_2\right) &= \frac1n\sum_{k=1}^{n}\mathrm{Cov}(X_k, X_2) && \text{linearity}\\
> &= \frac1n\mathrm{Var}(X_2) && X_k \perp X_2,\ k \ne 2\\
> &= \frac1n \ne 0 && \mathrm{Var}(X_2) = E[X_2^2] - 0 = 1
> \end{aligned}
> $$
>
> ✅ $E[S_n \mid X_1] = X_1$ and $X_2$ are independent by assumption.
>
> ❌ $E[X_1 \mid S_n] = \frac{S_n}{n}$ and $E[S_n \mid X_1] = X_1$ are correlated in the same way:
>
> $$
> \mathrm{Cov}\left(\frac{S_n}{n}, X_1\right) = \frac1n\sum_{k=1}^{n}\mathrm{Cov}(X_k, X_1) = \frac1n\mathrm{Var}(X_1) = \frac1n \ne 0
> $$

> [!NOTE]
>
> **Q. Let $\boldsymbol{X_1, \dots, X_n}$ be $\boldsymbol{n}$ independent random variables with a same Poisson distribution with rate parameter $\boldsymbol{\lambda > 0}$. Define $\boldsymbol{S_n = X_1 + \cdots + X_n}$.** *(Fall 2022 final)*
>
> **(a) Find $\boldsymbol{E[S_n \mid X_1]}$.**
>
> Since $X_i \perp X_1$ for $i \ge 2$, each with mean $\lambda$,
>
> $$
> \begin{aligned}
> E[S_n \mid X_1] &= E[X_1 \mid X_1] + \sum_{i=2}^{n}E[X_i \mid X_1] && \text{linearity}\\
> &= X_1 + \sum_{i=2}^{n}E[X_i] && X_1 \text{ known},\ X_i \perp X_1\\
> &= X_1 + (n-1)\lambda
> \end{aligned}
> $$
>
> **(b) Find $\boldsymbol{E[X_1 \mid S_n]}$.**
>
> Since the $X_i$ are i.i.d., the $E[X_i \mid S_n]$ are all equal by symmetry, so
>
> $$
> \begin{aligned}
> S_n = E[S_n \mid S_n] &= \sum_{i=1}^{n}E[X_i \mid S_n] && \text{linearity}\\
> &= nE[X_1 \mid S_n] && \text{symmetry}\\
> \implies E[X_1 \mid S_n] &= \frac{S_n}{n}
> \end{aligned}
> $$
>
> **(c) Let $\boldsymbol{s}$ be a non-negative integer and consider the conditional distribution of $\boldsymbol{(X_1, \dots, X_n)}$ given $\boldsymbol{S_n = s}$.**
>
> **(c1) What is the domain of definition of this conditional distribution?**
>
> $$
> D = \{(x_1, \dots, x_n) : x_j \in \{0, 1, 2, \dots\},\ x_1 + \cdots + x_n = s\}
> $$
>
> **(c2) Determine the p.m.f. of the conditional distribution.**
>
> Let $X = (X_1, \dots, X_n)$ and $x = (x_1, \dots, x_n) \in D$. Since $\{X = x\} \subset \{S_n = s\}$ and $S_n \sim \text{Poisson}(n\lambda)$,
>
> $$
> \begin{aligned}
> P(X = x \mid S_n = s) &= \frac{P(X = x)}{P(S_n = s)} = \frac{\prod_{j=1}^{n}P(X_j = x_j)}{P(S_n = s)} && \text{independence}\\
> &= \frac{\prod_{j=1}^{n} e^{-\lambda}\frac{\lambda^{x_j}}{x_j!}}{e^{-n\lambda}\frac{(n\lambda)^s}{s!}} && \text{Poisson pmfs}\\
> &= \frac{e^{-n\lambda}\lambda^{s}}{x_1!\cdots x_n!}\cdot\frac{s!}{e^{-n\lambda}n^s\lambda^s} && \textstyle\sum_{j=1}^{n} x_j = s\\
> &= \frac{s!}{x_1!\cdots x_n!}\,\frac{1}{n^s} && \text{cancel } e^{-n\lambda}\lambda^s
> \end{aligned}
> $$
>
> This is the $\text{multinomial}\big(s; \frac1n, \dots, \frac1n\big)$ pmf
>
> $$
> \frac{s!}{x_1!\cdots x_n!}p_1^{x_1}\cdots p_n^{x_n}
> $$
>
> with every $p_j = \frac1n$: given $S_n = s$, each of the $s$ events falls in one of $X_1, \dots, X_n$, independently and each w.p. $\frac1n$.

> [!NOTE]
>
> **Q. Let $\boldsymbol{X_1, X_2, \dots, X_n}$ be random variables with finite means and variances. No independence assumption is made unless explicitly stated.**
>
> **Let $\boldsymbol{K}$ be a random variable uniformly distributed on $\boldsymbol{\{1, 2, \dots, n\}}$, independent of $\boldsymbol{X_1, \dots, X_n}$. Define $\boldsymbol{S = \sum_{i=1}^{n}X_i}$, $\boldsymbol{S_{-K} = S - X_K}$, that is, $\boldsymbol{S_{-K}}$ is the sum after randomly deleting exactly one term.** *(Tut 1)*
>
> **1. Find $\boldsymbol{E[S_{-K}]}$ in terms of $\boldsymbol{E[X_1], \dots, E[X_n]}$.**
>
> By linearity,
>
> $$
> E[S_{-K}] = \sum_{i=1}^{n}E[X_i] - E[X_K]
> $$
>
> where
>
> $$
> \begin{aligned}
> E[X_K] &= \sum_{k=1}^{n}E[X_K \mid K = k]\,P(K = k) && \text{tower property}\\
> E[X_K \mid K = k] &= E[X_k \mid K = k] && \text{substitute } K = k\\
> &= E[X_k] && K \perp (X_i)\\
> \implies E[X_K] &= \frac1n\sum_{k=1}^{n}E[X_k] && P(K = k) = \tfrac1n\\
> \implies E[S_{-K}] &= \sum_{i=1}^{n}E[X_i] - \frac1n\sum_{i=1}^{n}E[X_i]
> \end{aligned}
> $$
>
> **2. Show that $\boldsymbol{E[S_{-K}] = \left(1 - \frac1n\right)\sum_{i=1}^{n}E[X_i]}$.**
>
> By part 1:
>
> $$
> E[S_{-K}] = \sum_{i=1}^{n} E[X_i] - \frac1n\sum_{i=1}^{n} E[X_i] = \left(1 - \frac1n\right)\sum_{i=1}^{n}E[X_i]
> $$
>
> **3. Express $\boldsymbol{\mathrm{Var}(S_{-K})}$ in terms of $\boldsymbol{\mathrm{Var}(S)}$ and $\boldsymbol{E[X_K^2]}$.**
>
> $$
> \begin{aligned}
> E[S_{-K}^2] &= \sum_{k=1}^{n}E[S_{-K}^2 \mid K = k]\,P(K = k) && \text{tower property}\\
> E[S_{-K}^2 \mid K = k] &= E[(S - X_k)^2 \mid K = k] = E[(S - X_k)^2] && K \perp (X_i)\\
> \implies E[S_{-K}^2] &= \frac1n\sum_{k=1}^{n}\big(E[S^2] - 2E[SX_k] + E[X_k^2]\big)\\
> &= E[S^2] - \frac2nE\Big[S\sum_{k=1}^{n}X_k\Big] + \frac1n\sum_{k=1}^{n}E[X_k^2]\\
> &= \Big(1 - \frac2n\Big)E[S^2] + E[X_K^2] && \textstyle\sum_{k=1}^{n}X_k = S,\ \text{part 1}
> \end{aligned}
> $$
>
> Using part 2 and $E[X_K] = \frac{E[S]}{n}$,
>
> $$
> \begin{aligned}
> \mathrm{Var}(S_{-K}) &= E[S_{-K}^2] - (E[S_{-K}])^2\\
> &= \Big(1 - \frac2n\Big)E[S^2] + E[X_K^2] - \Big(1 - \frac1n\Big)^2(E[S])^2\\
> &= \Big(1 - \frac2n\Big)E[S^2] + E[X_K^2] - \Big(1 - \frac2n + \frac{1}{n^2}\Big)(E[S])^2\\
> &= \Big(1 - \frac2n\Big)\big(E[S^2] - (E[S])^2\big) + E[X_K^2] - \frac{(E[S])^2}{n^2}\\
> &= \Big(1 - \frac2n\Big)\mathrm{Var}(S) + E[X_K^2] - (E[X_K])^2
> \end{aligned}
> $$
>
> The answer also needs $E[X_K] = \frac1nE[S]$: $\mathrm{Var}(S)$ and $E[X_K^2]$ alone do not fix $\mathrm{Var}(S_{-K})$. For $n = 2$, $(X_1, X_2) = (1, 1)$ and $(1, -1)$ give the same two values but variances 0 and 1.
>
> **4. Suppose in addition that $\boldsymbol{X_1, \dots, X_n}$ are independent and identically distributed with $\boldsymbol{E[X_i] = \mu}$, $\boldsymbol{\mathrm{Var}(X_i) = \sigma^2}$. Simplify $\boldsymbol{\mathrm{Var}(S_{-K})}$.**
>
> With independence and part 3:
>
> $$
> \begin{aligned}
> \mathrm{Var}(S) &= \sum_{i=1}^{n}\mathrm{Var}(X_i) = n\sigma^2 && \text{independence}\\
> E[X_K] &= \mu, \qquad E[X_K^2] = \frac1n\sum_{k=1}^{n}E[X_k^2] = \sigma^2 + \mu^2 && \text{part 1},\ E[X_k^2] = \sigma^2 + \mu^2\\
> \mathrm{Var}(S_{-K}) &= \left(1 - \frac2n\right)\mathrm{Var}(S) + E[X_K^2] - (E[X_K])^2 && \text{part 3}\\
> &= \left(1 - \frac2n\right)n\sigma^2 + \sigma^2 + \mu^2 - \mu^2\\
> &= n\sigma^2 - 2\sigma^2 + \sigma^2 = (n-1)\sigma^2
> \end{aligned}
> $$

### 7.2 Instrumental Variables

- ==**Instrumental variable**==: a $Y$ for which $E[X \mid Y]$ is easy, so that $E[X] = E[E[X \mid Y]]$.

> [!NOTE]
>
> **Q. An AI platform routes each query to either ChatGPT or DeepSeek. Suppose a query is sent to ChatGPT with probability 0.6 and to DeepSeek with probability 0.4.**
>
> **Let $\boldsymbol{X}$ denote the number of factual errors in the generated response. Assume that, conditional on the model used, $\boldsymbol{X \mid (\textbf{ChatGPT}) \sim \textbf{Poisson}(1)}$, $\boldsymbol{X \mid (\textbf{DeepSeek}) \sim \textbf{Poisson}(3)}$.**
>
> **Define $\boldsymbol{Y = 0}$ if ChatGPT is used, $\boldsymbol{Y = 1}$ if DeepSeek is used.** *(Quiz 1 Wednesday, slide example)*
>
> **(a) Find $\boldsymbol{E[X \mid Y = 0]}$ and $\boldsymbol{E[X \mid Y = 1]}$.**
>
> Since a $\text{Poisson}(\lambda)$ variable has mean $\lambda$,
>
> $$
> E[X \mid Y = 0] = 1, \qquad E[X \mid Y = 1] = 3
> $$
>
> **(b) Find $\boldsymbol{E[X]}$.**
>
> With $P(Y = 0) = 0.6$ and $P(Y = 1) = 0.4$,
>
> $$
> \begin{aligned}
> E[X] &= E[E[X \mid Y]] = \sum_{y=0}^{1}E[X \mid Y = y]\,P(Y = y) && \text{tower property}\\
> &= 1 \cdot 0.6 + 3 \cdot 0.4 = 1.8
> \end{aligned}
> $$
>
> The slide's version (Sam reads a probability chapter, misprints $\text{Poisson}(2)$, or a history chapter, $\text{Poisson}(5)$, each w.p. $\frac12$):
>
> $$
> E[X] = 2 \cdot \frac12 + 5 \cdot \frac12 = \frac72
> $$

## 8. Computing Probabilities by Conditioning

$P(A) = E[\mathbf 1_A]$, so

$$
\begin{aligned}
P(A) = E[P(A \mid Y)] &= \begin{cases}\sum_yP(A \mid Y = y)P(Y = y) & Y \text{ discrete}\\ \int P(A \mid Y = y)f_Y(y)\,dy & Y \text{ continuous}\end{cases}
\end{aligned}
$$

With a hidden type $T$, use Bayes for $T$ given the data, then average over $T$.

> [!NOTE]
>
> **Q. Suppose that $\boldsymbol{X}$ and $\boldsymbol{Y}$ are independent continuous random variables having densities $\boldsymbol{f_X(x)}$ and $\boldsymbol{f_Y(y)}$ respectively. Compute $\boldsymbol{P\{X < Y\}}$.** *(slide example, course notes)*
>
> $$
> \begin{aligned}
> P(X < Y) &= \int_{-\infty}^{\infty} P(X < Y \mid Y = y)\,f_Y(y)\,dy && \text{total probability}\\
> P(X < Y \mid Y = y) &= P(X < y \mid Y = y) && \text{substitute } Y = y\\
> &= P(X < y) = F_X(y) && X \perp Y\\
> \implies P(X < Y) &= \int_{-\infty}^{\infty} F_X(y)\,f_Y(y)\,dy = \int_{-\infty}^{\infty}\left[\int_{-\infty}^{y} f_X(x)\,dx\right] f_Y(y)\,dy
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. Suppose that $\boldsymbol{X}$ and $\boldsymbol{Y}$ are independent continuous r.v.'s. Find the cdf and pdf of $\boldsymbol{X + Y}$.** *(slide example, course notes)*
>
> $$
> \begin{aligned}
> P(X + Y \le a) &= \int_{-\infty}^{\infty} P(X + Y \le a \mid Y = y)\,f_Y(y)\,dy && \text{total probability}\\
> P(X + Y \le a \mid Y = y) &= P(X \le a - y \mid Y = y) && \text{substitute } Y = y\\
> &= P(X \le a - y) = F_X(a - y) && X \perp Y\\
> \implies P(X + Y \le a) &= \int_{-\infty}^{\infty} F_X(a - y)\,f_Y(y)\,dy
> \end{aligned}
> $$
>
> Differentiating in $a$, with $\frac{d}{da}F_X(a - y) = f_X(a - y)$,
>
> $$
> f_{X+Y}(a) = \int_{-\infty}^{\infty} f_X(a - y)\,f_Y(y)\,dy
> $$
>
> the convolution of $f_X$ and $f_Y$.

> [!NOTE]
>
> **Q. A total of $\boldsymbol{n}$ people have been invited to a party honoring an important official. The party begins at time 0. The arrival times of the $\boldsymbol{n}$ guests are independent exponential random variables with mean 1, and the arrival time of the official is uniformly distributed between 0 and 1.** *(slide example)*
>
> **1. Find the probability that exactly $\boldsymbol{k}$ of the guests arrive before the official.**
>
> Let $U \sim \text{Unif}(0, 1)$ be the official's arrival time, $X_1, \dots, X_n$ i.i.d. $\text{Expo}(1)$ the guests' arrival times, independent of $U$, and $K$ the number of guests who arrive before the official.
>
> $$
> \begin{aligned}
> P(K = k) &= \int_0^1 P(K = k \mid U = u)\,f_U(u)\,du && \text{total probability}\\
> P(K = k \mid U = u) &= P\Big(\sum_{i=1}^{n}\mathbf{1}\{X_i < u\} = k \;\Big|\; U = u\Big) && \text{substitute } U = u\\
> &= P\Big(\sum_{i=1}^{n}\mathbf{1}\{X_i < u\} = k\Big) && U \perp (X_i)\\
> &= \binom{n}{k}(1 - e^{-u})^k(e^{-u})^{n-k} && P(X_i < u) = 1 - e^{-u}
> \end{aligned}
> $$
>
> so $K \mid U = u \sim \text{Bino}(n, 1 - e^{-u})$. With $f_U = 1$ on $(0, 1)$ and $y = e^{-u}$, $du = -\frac{dy}{y}$:
>
> $$
> \begin{aligned}
> P(K = k) &= \binom{n}{k}\int_0^1 (1 - e^{-u})^k(e^{-u})^{n-k}\,du\\
> &= \binom{n}{k}\int_1^{e^{-1}}(1 - y)^k y^{n-k}\Big(-\frac{dy}{y}\Big) && u = -\ln y\\
> &= \binom{n}{k}\int_{e^{-1}}^{1}(1 - y)^k y^{n-k-1}\,dy && \text{flip bounds}
> \end{aligned}
> $$
>
> **2. Find the expected number of guests who arrive before the official.**
>
> $$
> \begin{aligned}
> E[K] &= E\big[E[K \mid U]\big] && \text{tower property}\\
> &= E\big[n(1 - e^{-U})\big] && \text{binomial mean}\\
> &= n\Big(1 - \int_0^1 e^{-u}\,du\Big) && f_U = 1 \text{ on } (0, 1)\\
> &= n\big(1 - (1 - e^{-1})\big) = ne^{-1}
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. (Uniform Priors) Suppose that $\boldsymbol{n}$ independent trials, each of which is a success with probability $\boldsymbol{Y}$, are performed. Further assume that $\boldsymbol{Y}$ is uniformly distributed on $\boldsymbol{[0, 1]}$. Let $\boldsymbol{X}$ be the number of successes. What is $\boldsymbol{P(X = k)}$?** *(course notes)*
>
> With $X \mid Y = p \sim \text{Bino}(n, p)$, conditioning on $Y = p$:
>
> $$
> \begin{aligned}
> P(X = k) &= \int_0^1 P(X = k \mid Y = p)\,f_Y(p)\,dp && f_Y = 1 \text{ on } [0, 1]\\
> &= \binom{n}{k}\int_0^1 p^k(1 - p)^{n-k}\,dp && \text{binomial pmf}\\
> &= \frac{n!}{k!\,(n - k)!}\cdot\frac{k!\,(n - k)!}{(n + 1)!} && \textstyle\int_0^1 p^a(1 - p)^b\,dp = \frac{a!\,b!}{(a + b + 1)!}\\
> &= \frac{n!}{(n + 1)!} = \frac{1}{n + 1}, \quad k = 0, 1, \dots, n
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. An automobile insurance company classifies each of its policyholders as being of one of the types $\boldsymbol{i = 1, \dots, k}$. It assumes that the number of accidents that a type $\boldsymbol{i}$ policyholder has in successive years are independent Poisson random variables with mean $\boldsymbol{\lambda_i}$, for $\boldsymbol{i = 1, \dots, k}$.**
>
> **The probability that a newly insured policyholder is of type $\boldsymbol{i}$ is given by $\boldsymbol{p_i}$, where $\boldsymbol{\sum_{i=1}^{k}p_i = 1}$. Given that a policyholder had $\boldsymbol{n}$ accidents in his first year, determine**
>
> **Hint. Let $\boldsymbol{N_1}$ and $\boldsymbol{N_2}$ be the numbers of accidents the policyholder has in years 1 and 2, respectively. Consider conditioning on his risk type $\boldsymbol{T}$.** *(Fall 2025 final)*
>
> **(a) the expected number of accidents he has in his second year;**
>
> $$
> \begin{aligned}
> E[N_2 \mid N_1 = n] &= \sum_{j=1}^{k}E[N_2 \mid T = j, N_1 = n]\,P(T = j \mid N_1 = n) && \text{tower property}\\
> &= \sum_{j=1}^{k}E[N_2 \mid T = j]\,P(T = j \mid N_1 = n) && N_1 \perp N_2 \text{ given } T\\
> &= \sum_{j=1}^{k}\lambda_j\,P(T = j \mid N_1 = n) && \text{Poisson}(\lambda_j) \text{ mean}
> \end{aligned}
> $$
>
> With $P(T = j) = p_j$ and $N_1 \mid T = j \sim \text{Poisson}(\lambda_j)$:
>
> $$
> \begin{aligned}
> P(T = j \mid N_1 = n) &= \frac{P(N_1 = n \mid T = j)\,P(T = j)}{\sum_{i=1}^{k}P(N_1 = n \mid T = i)\,P(T = i)} && \text{Bayes}\\
> &= \frac{p_je^{-\lambda_j}\frac{\lambda_j^n}{n!}}{\sum_{i=1}^{k}p_ie^{-\lambda_i}\frac{\lambda_i^n}{n!}} = \frac{p_je^{-\lambda_j}\lambda_j^n}{\sum_{i=1}^{k}p_ie^{-\lambda_i}\lambda_i^n} && \text{cancel } n!\\
> \implies E[N_2 \mid N_1 = n] &= \frac{\sum_{j=1}^{k} p_je^{-\lambda_j}\lambda_j^{n+1}}{\sum_{j=1}^{k} p_je^{-\lambda_j}\lambda_j^{n}}
> \end{aligned}
> $$
>
> **(b) the conditional probability that he has $\boldsymbol{m}$ accidents in his second year.**
>
> $$
> \begin{aligned}
> P(N_2 = m \mid N_1 = n) &= \sum_{j=1}^{k}P(N_2 = m \mid T = j, N_1 = n)\,P(T = j \mid N_1 = n) && \text{total probability}\\
> &= \sum_{j=1}^{k}P(N_2 = m \mid T = j)\,P(T = j \mid N_1 = n) && N_1 \perp N_2 \text{ given } T\\
> &= \sum_{j=1}^{k}e^{-\lambda_j}\frac{\lambda_j^m}{m!} \cdot \frac{p_je^{-\lambda_j}\lambda_j^n}{\sum_{i=1}^{k}p_ie^{-\lambda_i}\lambda_i^n}\\
> &= \frac{\sum_{j=1}^{k} p_je^{-2\lambda_j}\lambda_j^{m+n}}{m!\,\sum_{j=1}^{k} p_je^{-\lambda_j}\lambda_j^{n}}
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. Let $\boldsymbol{Z}$ follow an exponential distribution with parameter $\boldsymbol{\theta > 0}$. Conditional on $\boldsymbol{Z}$, suppose that $\boldsymbol{X}$ and $\boldsymbol{Y}$ are independent Poisson random variables with parameter $\boldsymbol{Z}$.**
>
> **Find the conditional distribution of $\boldsymbol{X \mid (X + Y = n)}$, where $\boldsymbol{n \ge 1}$ is a given integer.** *(HW3)*
>
> Given $Z = z$, $X \perp Y$ with $X, Y \sim \text{Poisson}(z)$, so $X + Y \sim \text{Poisson}(2z)$. For $0 \le k \le n$:
>
> $$
> \begin{aligned}
> P(X = k \mid X + Y = n, Z = z) &= \frac{P(X = k, Y = n - k \mid Z = z)}{P(X + Y = n \mid Z = z)} && \text{same event}\\
> &= \frac{e^{-z}\frac{z^k}{k!}\cdot e^{-z}\frac{z^{n-k}}{(n-k)!}}{e^{-2z}\frac{(2z)^n}{n!}} && X \perp Y \text{ given } Z\\
> &= \binom{n}{k}\left(\frac12\right)^n
> \end{aligned}
> $$
>
> The result is free of $z$, so it is also the pmf given $X + Y = n$ alone (tower property):
>
> $$
> X \mid X + Y = n \sim \text{Bino}\left(n, \frac12\right)
> $$

## 9. Computing Variances by Conditioning

==**Conditional variance**== and the ==**conditional variance formula**==:

$$
\begin{aligned}
&\mathrm{Var}(X \mid Y) = E[X^2 \mid Y] - (E[X \mid Y])^2\\
\implies& \mathrm{Var}(X) = E[\mathrm{Var}(X \mid Y)] + \mathrm{Var}(E[X \mid Y])
\end{aligned}
$$

Proof, by the tower property:

$$
\begin{aligned}
E[\mathrm{Var}(X \mid Y)] &= E[X^2] - E[(E[X \mid Y])^2]\\
\mathrm{Var}(E[X \mid Y]) &= E[(E[X \mid Y])^2] - (E[X])^2
\end{aligned}
$$

and the two add up to $E[X^2] - (E[X])^2$.

For i.i.d. $X_i$ with variance $\sigma^2$ and $S_n = X_1 + \cdots + X_n$:

$$
\begin{aligned}
\mathrm{Var}(S_n \mid X_1 = x) &= \mathrm{Var}\Big(x + \sum_{i=2}^{n}X_i \;\Big|\; X_1 = x\Big) && \text{substitute } X_1 = x\\
&= \mathrm{Var}\Big(x + \sum_{i=2}^{n}X_i\Big) && X_i \perp X_1\\
&= \mathrm{Var}\Big(\sum_{i=2}^{n}X_i\Big) = (n-1)\sigma^2 && \mathrm{Var}(x + Z) = \mathrm{Var}(Z)\\
E[\mathrm{Var}(X_1 \mid S_n)] &= \mathrm{Var}(X_1) - \mathrm{Var}(E[X_1 \mid S_n]) && \text{variance formula}\\
&= \sigma^2 - \mathrm{Var}\Big(\frac{S_n}{n}\Big) = \sigma^2 - \frac{\sigma^2}{n} = \frac{n-1}{n}\sigma^2 && E[X_1 \mid S_n] = \tfrac{S_n}{n}
\end{aligned}
$$

> [!NOTE]
>
> **Q. Let $\boldsymbol{X_1, X_2, \dots}$ be i.i.d. random variables with mean $\boldsymbol{\mu}$ and variance $\boldsymbol{\sigma^2}$. Let $\boldsymbol{N}$ be a random variable independent of the $\boldsymbol{X_i}$'s, taking values in $\boldsymbol{\{0, 1, 2, \dots\}}$ with $\boldsymbol{E[N] = \lambda}$ and $\boldsymbol{\mathrm{Var}(N) = \tau^2}$. Define the random sum $\boldsymbol{S_N = \sum_{i=1}^{N}X_i}$ (with $\boldsymbol{S_0 = 0}$).** *(Tut 6, slide example, Chen's slides, course notes)*
>
> **(a) Show that $\boldsymbol{E[S_N] = \mu\lambda}$.**
>
> $$
> \begin{aligned}
> E[S_N] &= E\big[E[S_N \mid N]\big] && \text{tower property}\\
> E[S_N \mid N = n] &= E[X_1 + \cdots + X_n \mid N = n] && \text{substitute } N = n\\
> &= E[X_1 + \cdots + X_n] = n\mu && N \perp (X_i)\\
> \implies E[S_N] &= E[N\mu] = \mu E[N] = \mu\lambda
> \end{aligned}
> $$
>
> Chen's version (accidents per week with mean $E[N] = 4$, the workers injured in each accident with mean $\mu = 2$, independent of $N$):
>
> $$
> E[S_N] = \mu E[N] = 2 \cdot 4 = 8 \text{ injuries}
> $$
>
> **(b) Show that $\boldsymbol{\mathrm{Var}(S_N) = \sigma^2\lambda + \mu^2\tau^2}$.**
>
> $$
> \begin{aligned}
> \mathrm{Var}(S_N) &= E[\mathrm{Var}(S_N \mid N)] + \mathrm{Var}(E[S_N \mid N]) && \text{variance formula}\\
> \mathrm{Var}(S_N \mid N = n) &= \mathrm{Var}(X_1 + \cdots + X_n \mid N = n) && \text{substitute } N = n\\
> &= \mathrm{Var}(X_1 + \cdots + X_n) && N \perp (X_i)\\
> &= n\sigma^2 && \text{i.i.d.}\\
> \implies \mathrm{Var}(S_N) &= E[N\sigma^2] + \mathrm{Var}(N\mu) && E[S_N \mid N] = N\mu\\
> &= \sigma^2E[N] + \mu^2\mathrm{Var}(N) = \sigma^2\lambda + \mu^2\tau^2
> \end{aligned}
> $$
>
> **(c) Suppose $\boldsymbol{N \sim \textbf{Poisson}(\lambda)}$ and $\boldsymbol{X_i \sim \textbf{Bernoulli}(p)}$ independently. Find the distribution of $\boldsymbol{S_N}$ and compute its mean and variance directly.**
>
> $$
> \begin{aligned}
> P(S_N = k) &= \sum_{n \ge k}P(S_N = k \mid N = n)\,P(N = n) && \text{total probability}\\
> P(S_N = k \mid N = n) &= P(X_1 + \cdots + X_n = k \mid N = n) && \text{substitute } N = n\\
> &= P(X_1 + \cdots + X_n = k) = \binom{n}{k}p^k(1-p)^{n-k} && N \perp (X_i)
> \end{aligned}
> $$
>
> which is 0 for $n < k$. So
>
> $$
> \begin{aligned}
> P(S_N = k) &= \sum_{n \ge k}\frac{n!}{k!\,(n-k)!}p^k(1-p)^{n-k}\cdot e^{-\lambda}\frac{\lambda^n}{n!} && \text{Bino, Poisson}\\
> &= e^{-\lambda}\frac{(\lambda p)^k}{k!}\sum_{m=0}^{\infty}\frac{(\lambda(1-p))^m}{m!} && m = n - k\\
> &= e^{-\lambda}\frac{(\lambda p)^k}{k!}\,e^{\lambda(1-p)} = e^{-\lambda p}\frac{(\lambda p)^k}{k!}, \quad k = 0, 1, \dots && \textstyle\sum_{m \ge 0}\frac{x^m}{m!} = e^x
> \end{aligned}
> $$
>
> This is the $\text{Poisson}(\lambda p)$ pmf, so
>
> $$
> S_N \sim \text{Poisson}(\lambda p), \qquad E[S_N] = \mathrm{Var}(S_N) = \lambda p
> $$

> [!NOTE]
>
> **Q. We throw a fair die, then we throw a coin as many times as the die indicates points. Let $\boldsymbol{X}$ be the number of Tails obtained. Determine $\boldsymbol{E[X]}$ and $\boldsymbol{\mathrm{var}(X)}$.** *(2023 midterm)*
>
> Let $N \sim \text{Unif}\{1, \dots, 6\}$ be the number the die shows and $Y_i \sim \text{Bern}(\frac12)$ i.i.d. the coin tosses ($1$ = Tails), independent of $N$, so $X = S_N = Y_1 + \cdots + Y_N$:
>
> $$
> \begin{aligned}
> \mu &= \frac12, \qquad \sigma^2 = \frac12 \cdot \frac12 = \frac14 && \text{Bern}(p):\ p,\ p(1-p)\\
> E[N] &= \frac{6 + 1}{2} = \frac72, \qquad \mathrm{Var}(N) = \frac{6^2 - 1}{12} = \frac{35}{12} && \text{Unif}\{1, \dots, n\}:\ \tfrac{n+1}{2},\ \tfrac{n^2-1}{12}
> \end{aligned}
> $$
>
> By the random-sum formulas:
>
> $$
> \begin{aligned}
> E[S_N \mid N] &= N\mu, \qquad \mathrm{Var}(S_N \mid N) = N\sigma^2\\
> \implies E[X] &= \mu E[N] = \frac12 \cdot \frac72 = \frac74\\
> \mathrm{Var}(X) &= \sigma^2E[N] + \mu^2\mathrm{Var}(N)\\
> &= \frac14 \cdot \frac72 + \frac14 \cdot \frac{35}{12} = \frac78 + \frac{35}{48} = \frac{42 + 35}{48} = \frac{77}{48}
> \end{aligned}
> $$
>
> The official solution plugs in $\mathrm{var}(N) = \frac{35}{6}$, but a fair die has $\mathrm{Var}(N) = \frac{6^2 - 1}{12} = \frac{35}{12}$, the value its $\frac{77}{48}$ uses.

> [!NOTE]
>
> **Q. A machine operates in one of two modes:**
>
> - **Mode A, selected with probability $\boldsymbol{\frac12}$;**
> - **Mode B, selected with probability $\boldsymbol{\frac12}$.**
>
> **Once the mode is selected, the machine produces items sequentially until the first defective item appears.**
>
> - **In Mode A, each item is defective with probability $\boldsymbol{\frac14}$, independently of others.**
> - **In Mode B, each item is defective with probability $\boldsymbol{\frac12}$, independently of others.**
>
> **Let $\boldsymbol{X}$ denote the number of items produced until the first defective item appears.** *(Tut 1)*
>
> **1. Define a random variable representing the operating mode of the machine.**
>
> The mode is a hidden type $T$, and $X$ counts the defective item too:
>
> $$
> \begin{aligned}
> T &\in \{A, B\}, \qquad P(T = A) = P(T = B) = \frac12\\
> X \mid T = A &\sim \text{Geo}\left(\frac14\right), \qquad X \mid T = B \sim \text{Geo}\left(\frac12\right)
> \end{aligned}
> $$
>
> **2. Compute $\boldsymbol{E[X \mid \textbf{operating mode}]}$.**
>
> Since a $\text{Geo}(p)$ variable has mean $\frac1p$,
>
> $$
> E[X \mid T] = \begin{cases}\dfrac{1}{\frac14} = 4 & T = A\\ \dfrac{1}{\frac12} = 2 & T = B\end{cases}
> $$
>
> **3. Use conditional expectation to compute $\boldsymbol{E[X]}$.**
>
> With part 2 and $P(T = A) = P(T = B) = \frac12$,
>
> $$
> \begin{aligned}
> E[X] &= E[E[X \mid T]] = \sum_{t \in \{A, B\}}E[X \mid T = t]\,P(T = t) && \text{tower property}\\
> &= 4 \cdot \frac12 + 2 \cdot \frac12 = 3
> \end{aligned}
> $$
>
> **4. Compute $\boldsymbol{\mathrm{Var}(X \mid \textbf{operating mode})}$.**
>
> Since a $\text{Geo}(p)$ variable has variance $\frac{1 - p}{p^2}$,
>
> $$
> \mathrm{Var}(X \mid T) = \begin{cases}\dfrac{\frac34}{(\frac14)^2} = 12 & T = A\\ \dfrac{\frac12}{(\frac12)^2} = 2 & T = B\end{cases}
> $$
>
> **5. Use conditional variance to compute $\boldsymbol{\mathrm{Var}(X)}$.**
>
> With parts 2 to 4:
>
> $$
> \begin{aligned}
> E[\mathrm{Var}(X \mid T)] &= 12 \cdot \frac12 + 2 \cdot \frac12 = 7\\
> \mathrm{Var}(E[X \mid T]) &= E\big[(E[X \mid T])^2\big] - (E[E[X \mid T]])^2\\
> &= 4^2 \cdot \frac12 + 2^2 \cdot \frac12 - 3^2 = 1 && E[E[X \mid T]] = E[X] = 3\\
> \mathrm{Var}(X) &= E[\mathrm{Var}(X \mid T)] + \mathrm{Var}(E[X \mid T]) && \text{variance formula}\\
> &= 7 + 1 = 8
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. A hypothetical AI platform routes each query to one of three language models. Let $\boldsymbol{M \in \{1, 2, 3\}}$ denote the model selected, and suppose that $\boldsymbol{P(M = 1) = P(M = 2) = P(M = 3) = \frac13}$.**
>
> **Let $\boldsymbol{X}$ denote the number of factual errors in the generated response. Conditional on the selected model, assume that $\boldsymbol{X \mid (M = 1) \sim \textbf{Poisson}(1)}$, $\boldsymbol{X \mid (M = 2) \sim \textbf{Poisson}(2)}$, $\boldsymbol{X \mid (M = 3) \sim \textbf{Poisson}(4)}$.** *(HW1)*
>
> **(a) Find $\boldsymbol{E[X \mid M = i]}$ for $\boldsymbol{i = 1, 2, 3}$.**
>
> Since a $\text{Poisson}(\lambda)$ variable has mean $\lambda$,
>
> $$
> E[X \mid M = 1] = 1, \qquad E[X \mid M = 2] = 2, \qquad E[X \mid M = 3] = 4
> $$
>
> **(b) Write $\boldsymbol{E[X \mid M]}$ explicitly as a random variable; that is, express it as a function of $\boldsymbol{M}$.**
>
> $$
> E[X \mid M] = \begin{cases}1 & M = 1\\ 2 & M = 2\\ 4 & M = 3\end{cases}
> $$
>
> **(c) Use the tower property $\boldsymbol{E[X] = E[E[X \mid M]]}$ to compute $\boldsymbol{E[X]}$.**
>
> With (a) and $P(M = i) = \frac13$,
>
> $$
> \begin{aligned}
> E[X] &= E[E[X \mid M]] = \sum_{i=1}^{3}E[X \mid M = i]\,P(M = i) && \text{tower property}\\
> &= 1 \cdot \frac13 + 2 \cdot \frac13 + 4 \cdot \frac13 = \frac73
> \end{aligned}
> $$
>
> **(d) Find $\boldsymbol{\mathrm{Var}(X \mid M)}$ explicitly as a random variable. Then use the conditional variance formula $\boldsymbol{\mathrm{Var}(X) = E[\mathrm{Var}(X \mid M)] + \mathrm{Var}(E[X \mid M])}$ to compute $\boldsymbol{\mathrm{Var}(X)}$.**
>
> Since a Poisson variable has variance equal to its mean,
>
> $$
> \mathrm{Var}(X \mid M) = E[X \mid M] = \begin{cases}1 & M = 1\\ 2 & M = 2\\ 4 & M = 3\end{cases}
> $$
>
> so, with $P(M = i) = \frac13$ and $E[X] = \frac73$ from (c):
>
> $$
> \begin{aligned}
> E[\mathrm{Var}(X \mid M)] &= 1 \cdot \frac13 + 2 \cdot \frac13 + 4 \cdot \frac13 = \frac73\\
> \mathrm{Var}(E[X \mid M]) &= E\big[(E[X \mid M])^2\big] - (E[E[X \mid M]])^2\\
> &= 1^2 \cdot \frac13 + 2^2 \cdot \frac13 + 4^2 \cdot \frac13 - \Big(\frac73\Big)^2 && E[E[X \mid M]] = E[X] = \frac73\\
> &= 7 - \frac{49}{9} = \frac{14}{9}\\
> \mathrm{Var}(X) &= E[\mathrm{Var}(X \mid M)] + \mathrm{Var}(E[X \mid M]) && \text{variance formula}\\
> &= \frac73 + \frac{14}{9} = \frac{21 + 14}{9} = \frac{35}{9}
> \end{aligned}
> $$
>
> **(e) Find the unconditional probability mass function $\boldsymbol{P(X = k)}$, $\boldsymbol{k = 0, 1, 2, \dots}$. Is $\boldsymbol{X}$ itself Poisson distributed? Justify your answer.**
>
> $$
> \begin{aligned}
> P(X = k) &= \sum_{i=1}^{3}P(X = k \mid M = i)\,P(M = i) && \text{total probability}\\
> &= \Big(e^{-1}\frac{1^k}{k!} + e^{-2}\frac{2^k}{k!} + e^{-4}\frac{4^k}{k!}\Big)\cdot\frac13 && \text{Poisson pmfs}\\
> &= \frac{e^{-1} + 2^ke^{-2} + 4^ke^{-4}}{3 \cdot k!}
> \end{aligned}
> $$
>
> Poisson ❌, since a Poisson variable has $\mathrm{Var}(X) = E[X]$:
>
> $$
> \mathrm{Var}(X) = \frac{35}{9} \ne \frac73 = E[X]
> $$

> [!NOTE]
>
> **Q. Let $\boldsymbol{Y}$ have a gamma distribution with positive integer shape parameter $\boldsymbol{r}$ and rate parameter $\boldsymbol{\lambda > 0}$: $\boldsymbol{f_Y(y) = \frac{\lambda^r}{(r-1)!}y^{r-1}e^{-\lambda y}}$, $\boldsymbol{y > 0}$.**
>
> **Conditional on $\boldsymbol{Y = y}$, let the random variable $\boldsymbol{N}$ have a Poisson distribution with mean $\boldsymbol{y}$: $\boldsymbol{N \mid (Y = y) \sim \textbf{Poisson}(y)}$.** *(HW1, slide example)*
>
> **(a) Find $\boldsymbol{E[N \mid Y]}$ and $\boldsymbol{\mathrm{Var}(N \mid Y)}$ explicitly as random variables.**
>
> Since $N \mid Y \sim \text{Poisson}(Y)$, whose variance equals its mean,
>
> $$
> E[N \mid Y] = \mathrm{Var}(N \mid Y) = Y
> $$
>
> **(b) Use conditioning to find $\boldsymbol{E[N]}$.**
>
> With $E[N \mid Y = y] = y$ from (a),
>
> $$
> \begin{aligned}
> E[N] &= E[E[N \mid Y]] = E[Y] = \frac{r}{\lambda} && \text{Gamma mean}
> \end{aligned}
> $$
>
> **(c) Use the conditional variance formula to find $\boldsymbol{\mathrm{Var}(N)}$.**
>
> With (a), and $E[Y] = \frac{r}{\lambda}$, $\mathrm{Var}(Y) = \frac{r}{\lambda^2}$ for $Y \sim \text{Gamma}(r, \lambda)$,
>
> $$
> \begin{aligned}
> \mathrm{Var}(N) &= E[\mathrm{Var}(N \mid Y)] + \mathrm{Var}(E[N \mid Y]) && \text{variance formula}\\
> &= E[Y] + \mathrm{Var}(Y) && \mathrm{Var}(N \mid Y) = E[N \mid Y] = Y\\
> &= \frac{r}{\lambda} + \frac{r}{\lambda^2} = \frac{r\lambda + r}{\lambda^2} = \frac{r(\lambda + 1)}{\lambda^2}
> \end{aligned}
> $$
>
> **(d) Derive the unconditional probability mass function $\boldsymbol{P(N = n)}$, $\boldsymbol{n = 0, 1, 2, \dots}$. Show that this is the same distribution as the number of failures before the $\boldsymbol{r}$th success in a sequence of independent Bernoulli trials having success probability $\boldsymbol{p = \frac{\lambda}{1 + \lambda}}$.**
>
> Conditioning on $Y$, with $N \mid Y = y \sim \text{Poisson}(y)$,
>
> $$
> \begin{aligned}
> P(N = n) &= \int_0^\infty P(N = n \mid Y = y)\,f_Y(y)\,dy && \text{total probability}\\
> &= \int_0^\infty e^{-y}\frac{y^n}{n!}\cdot\frac{\lambda^r}{(r-1)!}y^{r-1}e^{-\lambda y}\,dy && \text{Poisson, Gamma}\\
> &= \frac{\lambda^r}{n!\,(r-1)!}\int_0^\infty y^{n+r-1}e^{-(1+\lambda)y}\,dy\\
> &= \frac{\lambda^r}{n!\,(r-1)!}\cdot\frac{(n+r-1)!}{(1+\lambda)^{n+r}} && \textstyle\int_0^\infty y^{a-1}e^{-cy}\,dy = \frac{(a-1)!}{c^a}\\
> &= \frac{(n+r-1)!}{n!\,(r-1)!}\Big(\frac{\lambda}{1+\lambda}\Big)^r\Big(\frac{1}{1+\lambda}\Big)^n\\
> &= \binom{n+r-1}{r-1}p^r(1-p)^n, \quad n = 0, 1, 2, \dots && p = \tfrac{\lambda}{1 + \lambda}\\
> \implies N + r &\sim \text{NegBino}(r, p) && \text{NegBino pmf}, \ x = n + r
> \end{aligned}
> $$
>
> so $N$, the trials up to the $r$th success minus its $r$ successes, counts the failures before the $r$th success.
>
> The slide's version (the Poisson mean of a random policyholder has density $g(m) = me^{-m}$, i.e. $r = 2$, $\lambda = 1$, $p = \frac12$):
>
> $$
> P(N = n) = \binom{n+1}{1}\Big(\frac12\Big)^2\Big(\frac12\Big)^n = \frac{n + 1}{2^{n+2}}, \quad n = 0, 1, 2, \dots
> $$

## 10. Matches and the Ballot Problem

> [!NOTE]
>
> **Q. (The hats problem revisited) At a party $\boldsymbol{n}$ men take off their hats. The hats are then mixed up and each man randomly selects one. We say that a match occurs if a man selects his own hat.** *(slide example)*
>
> **1. What is the probability of no matches? (One solution was provided by employing the principle of inclusion and exclusion.)**
>
> Let $A_i = \{\text{man } i \text{ gets his own hat}\}$. Any $j$ given men all match w.p. $\frac{(n-j)!}{n!}$, as the other $n - j$ hats can go in any order:
>
> $$
> \begin{aligned}
> P(\text{no match}) &= 1 - P\Big(\bigcup_{i=1}^{n}A_i\Big)\\
> &= 1 - \sum_{j=1}^{n}(-1)^{j+1}\sum_{1 \le i_1 < \cdots < i_j \le n}P(A_{i_1}\cdots A_{i_j}) && \text{inclusion–exclusion}\\
> &= 1 - \sum_{j=1}^{n}(-1)^{j+1}\binom{n}{j}\frac{(n-j)!}{n!} && \tbinom{n}{j} \text{ index sets}\\
> &= 1 - \sum_{j=1}^{n}(-1)^{j+1}\frac{n!}{j!\,(n-j)!}\cdot\frac{(n-j)!}{n!}\\
> &= 1 - \sum_{j=1}^{n}\frac{(-1)^{j+1}}{j!} = \sum_{j=0}^{n}\frac{(-1)^j}{j!} && j = 0 \text{ term}\\
> &\xrightarrow[n \to \infty]{} e^{-1} && \textstyle\sum_{j \ge 0}\frac{x^j}{j!} = e^x
> \end{aligned}
> $$
>
> By conditioning: let $P_n$ be the probability of no match among $n$ men, and condition on man 1's pick. If he takes man $i$'s hat, $i \ne 1$, the other $n - 1$ men share the $n - 1$ hats left, hat 1 standing in for man $i$'s:
>
> $$
> \begin{aligned}
> P_n &= \frac1n \cdot 0 && \text{own hat}\\
> &\quad + \frac{n-1}{n}P_{n-1} && i \text{ avoids hat } 1\\
> &\quad + \frac{n-1}{n}\cdot\frac{1}{n-1}P_{n-2} && i \text{ takes hat } 1\\
> &= \frac{n-1}{n}P_{n-1} + \frac1nP_{n-2}\\
> \implies P_n - P_{n-1} &= -\frac1nP_{n-1} + \frac1nP_{n-2} = -\frac1n(P_{n-1} - P_{n-2})
> \end{aligned}
> $$
>
> so, from $P_1 = 0$ and $P_2 = \frac12$,
>
> $$
> \begin{aligned}
> P_2 - P_1 &= \frac12 - 0 = \frac{(-1)^2}{2!}\\
> P_n - P_{n-1} &= -\frac1n\cdot\frac{(-1)^{n-1}}{(n-1)!} = \frac{(-1)^n}{n!} && \text{induction}\\
> P_n &= P_1 + \sum_{j=2}^{n}(P_j - P_{j-1}) = \sum_{j=2}^{n}\frac{(-1)^j}{j!} && \text{telescoping, } P_1 = 0\\
> &= \sum_{j=0}^{n}\frac{(-1)^j}{j!} && \tfrac{1}{0!} - \tfrac{1}{1!} = 0
> \end{aligned}
> $$
>
> **2. What is the probability of exactly $\boldsymbol{k}$ matches?**
>
> The $k$ matching men can be chosen in $\binom{n}{k}$ ways, all $k$ match w.p. $\frac{(n-k)!}{n!}$, and the other $n - k$ then have none w.p. $P_{n-k}$:
>
> $$
> \begin{aligned}
> P(\text{exactly } k \text{ matches}) &= \binom{n}{k}\cdot\frac{(n-k)!}{n!}\cdot P_{n-k}\\
> &= \frac{n!}{k!\,(n-k)!}\cdot\frac{(n-k)!}{n!}\,P_{n-k} = \frac{P_{n-k}}{k!}\\
> &= \frac{1}{k!}\sum_{j=0}^{n-k}\frac{(-1)^j}{j!} && \text{part 1}
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. (The Ballot problem) In an election, candidate $\boldsymbol{A}$ receives $\boldsymbol{n}$ votes, and candidate $\boldsymbol{B}$ receives $\boldsymbol{m}$ votes, where $\boldsymbol{n > m}$.**
>
> **Assume that all orderings are equally likely, show that the probability that $\boldsymbol{A}$ is always ahead in the count of votes is $\boldsymbol{\frac{n - m}{n + m}}$.** *(slide example, course notes)*
>
> Let $P_{n,m}$ be the probability that $A$ is always ahead, with $n$ votes for $A$ and $m$ for $B$. The last vote is $A$'s w.p. $\frac{n}{n+m}$. Given it, the first $n + m - 1$ votes are a uniform order of $n - 1$ votes for $A$ and $m$ for $B$, and $A$ leads at the end anyway, so
>
> $$
> P(A \text{ always ahead} \mid \text{last vote } A) = P_{n-1,m}, \qquad P(A \text{ always ahead} \mid \text{last vote } B) = P_{n,m-1}
> $$
>
> By induction on $n + m$ from $P_{n,0} = 1$ and $P_{m,m} = 0$:
>
> $$
> \begin{aligned}
> P_{n,m} &= \frac{n}{n+m}P_{n-1,m} + \frac{m}{n+m}P_{n,m-1} && \text{total probability}\\
> &= \frac{n}{n+m}\cdot\frac{n-1-m}{n-1+m} + \frac{m}{n+m}\cdot\frac{n-m+1}{n+m-1} && \text{induction}\\
> &= \frac{n(n-1-m) + m(n-m+1)}{(n+m)(n+m-1)}\\
> &= \frac{n^2 - m^2 - n + m}{(n+m)(n+m-1)} = \frac{(n-m)(n+m-1)}{(n+m)(n+m-1)} = \frac{n-m}{n+m}
> \end{aligned}
> $$
>
> By counting paths: the lead of $A$ after each vote is a path of $\pm1$ steps from $(0, 0)$ to $(n + m, n - m)$, and the $\binom{n+m}{n}$ paths are equally likely.
>
> - $A$ always ahead $\iff$ the path goes through $(1, 1)$ and never returns to 0
> - reflection: flipping a path from $(1, 1)$ that touches 0 up to its first touch gives a path from $(1, -1)$, one to one (every path from $(1, -1)$ crosses 0)
>
> $$
> P(A \text{ always ahead}) = \frac{\binom{n+m-1}{n-1} - \binom{n+m-1}{n}}{\binom{n+m}{n}} = \frac{n}{n+m} - \frac{m}{n+m} = \frac{n-m}{n+m}
> $$

> [!NOTE]
>
> **Q. Consider successive flips of a coin that always lands on "heads" with probability $\boldsymbol{p}$, and let us determine the probability distribution of the first time (denoted by $\boldsymbol{X}$), after beginning, that the total number of heads is equal to the total number of tails. (Using result of the ballot problem)** *(slide example)*
>
> $X$ is even, and given $n$ heads in the first $2n$ flips, all orderings are equally likely. Whichever flip $2n$ is, no earlier tie means the side holding $n$ of the first $2n - 1$ flips leads throughout them, so, by the ballot problem with $n$ votes against $n - 1$,
>
> $$
> P(\text{no tie before } 2n \mid n \text{ heads in } 2n) = \frac{n - (n-1)}{n + (n-1)} = \frac{1}{2n - 1}
> $$
>
> so
>
> $$
> \begin{aligned}
> P(X = 2n) &= P(n \text{ heads in } 2n)\,P(\text{no tie before } 2n \mid n \text{ heads in } 2n)\\
> &= \frac{\binom{2n}{n}p^n(1-p)^n}{2n - 1}, \quad n \ge 1 && \text{Bino}(2n, p)
> \end{aligned}
> $$
>
> No tie by time $m$, given $H_m = h$ heads in the first $m$ flips, means the leader led throughout, so by the ballot problem
>
> $$
> \begin{aligned}
> P(X > m \mid H_m = h) &= \frac{\lvert 2h - m\rvert}{m} && \text{ballot}\\
> P(X = \infty) &= \lim_{m \to \infty}E\Big[\Big\lvert\frac{2H_m}{m} - 1\Big\rvert\Big] = \lvert 2p - 1\rvert && \text{SLLN}
> \end{aligned}
> $$
>
> A tie never comes w.p. $\lvert 2p - 1\rvert$, which is 0 only for $p = \frac12$.
