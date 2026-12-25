::: {.full}
| | pmf / pdf | mgf | $\text{E}$ | $\mathrm{Var}$ | links |
|--------|--------------------|----------------|-----|-------|----------------------|
| $\text{Bern}(p)$ | $p^x(1-p)^{1-x}$, $x = 0, 1$ | $1 - p + pe^t$ | $p$ | $p(1-p)$ | 1 trial |
| $\text{Bino}(n, p)$ | $\binom{n}{x}p^x(1-p)^{n-x}$ | $(1 - p + pe^t)^n$ | $np$ | $np(1-p)$ | sum of $n$ Bern; $\approx \text{Poisson}(np)$ |
| $\text{Geo}(p)$ | $(1-p)^{x-1}p$, $x \ge 1$ | $\frac{pe^t}{1 - (1-p)e^t}$ | $\frac1p$ | $\frac{1-p}{p^2}$ | $P(X > x) = (1-p)^x$ |
| $\text{NegBino}(r, p)$ | $\binom{x-1}{r-1}p^r(1-p)^{x-r}$, $x \ge r$ | $\big(\frac{pe^t}{1 - (1-p)e^t}\big)^r$ | $\frac rp$ | $\frac{r(1-p)}{p^2}$ | sum of $r$ Geo |
| $\text{Poisson}(\lambda)$ | $e^{-\lambda}\frac{\lambda^x}{x!}$ | $e^{\lambda(e^t - 1)}$ | $\lambda$ | $\lambda$ | |
| $\text{Unif}\{1, \dots, n\}$ | $\frac1n$ | $\frac{e^t(e^{nt} - 1)}{n(e^t - 1)}$ | $\frac{n+1}{2}$ | $\frac{n^2 - 1}{12}$ | |
| $\text{Unif}(a, b)$ | $\frac{1}{b-a}$ | $\frac{e^{tb} - e^{ta}}{t(b-a)}$ | $\frac{a+b}{2}$ | $\frac{(b-a)^2}{12}$ | $F(x) = \frac{x - a}{b - a}$ |
| $\text{Expo}(\lambda)$ | $\lambda e^{-\lambda x}$, $x > 0$ | $\frac{\lambda}{\lambda - t}$ | $\frac1\lambda$ | $\frac{1}{\lambda^2}$ | $P(X > x) = e^{-\lambda x}$ |
| $\text{Gamma}(\alpha, \lambda)$ | $\frac{\lambda e^{-\lambda x}(\lambda x)^{\alpha-1}}{\Gamma(\alpha)}$ | $\big(\frac{\lambda}{\lambda - t}\big)^\alpha$ | $\frac\alpha\lambda$ | $\frac{\alpha}{\lambda^2}$ | sum of $\alpha$ Expo |
| $\text{N}(\mu, \sigma^2)$ | $\frac{1}{\sqrt{2\pi}\sigma}e^{-\frac{(x-\mu)^2}{2\sigma^2}}$ | $e^{\mu t + \frac{\sigma^2t^2}{2}}$ | $\mu$ | $\sigma^2$ | $\frac{X - \mu}{\sigma} \sim \text{N}(0, 1)$ |

:::

### (I) *prob* tools

**1. *cond.* *prob*, Bayes**
$$
P(X_i \mid Y) = \frac{P(X_iY)}{P(Y)} = \frac{P(Y \mid X_i)P(X_i)}{\sum_{j=1}^{n}P(Y \mid X_j)P(X_j)}
$$

**2. Inclusion–exclusion**
$$
P\Big(\bigcup_{i=1}^{n}A_i\Big) = \sum_{k=1}^{n}(-1)^{k+1}\sum_{1 \le i_1 < \cdots < i_k \le n}P(A_{i_1}\cdots A_{i_k})
$$

- **Coupon Collector** ($X_i$: first draw of type $i$; $\min_{i \in S}X_i \sim \text{Geo}\big(\sum_{i \in S}p_i\big)$):

$$
\begin{aligned}
E[\max (X_{1},\dots ,X_{m})]
&= \sum_{k=1}^{m}(-1)^{k+1}\sum_{1 \le i_1 < \cdots < i_k \le m}E[\min(X_{i_1},\cdots, X_{i_k})] \\
&= \sum_{k=1}^{m}(-1)^{k+1}\sum_{1 \le i_1 < \cdots < i_k \le m}\frac{1}{p_{i_1} + \cdots + p_{i_k}}
\end{aligned}
$$

**3. Distributions**: table above.
$$
\Gamma(\alpha) = \int_0^\infty x^{\alpha-1}e^{-x}\,dx, \qquad \Gamma(n) = (n-1)!, \qquad \Gamma(\tfrac12) = \sqrt\pi
$$

**4. $\text{E}$**
$$
\begin{alignedat}{2}
\textbf{Def: } &E[g(X)] = \sum_xg(x)p(x) &&\quad \text{or } \int g(x)f(x)\,dx\\
&\rlap{\mathrm{Var}(X) = E[X^2] - (E[X])^2}\\
\textbf{Indicators: } &\rlap{X = \sum_{i=1}^{n}1_{A_i} \implies E[X] = \sum_{i=1}^{n}P(A_i)}\\
\textbf{Tail Sum: } &E[X] = \sum_{i \ge 0}P(X > i) &&\quad \text{or } \int_0^\infty P(X > x)\,dx
\end{alignedat}
$$

**5. Joint, Cov, indi. & MGF**
$$
\begin{aligned}
\textbf{Marginal: } &p_X(x) = \sum_yp(x, y), \quad \text{or } f_X(x) = \int_y f(x, y)\,dy\\
\textbf{Cov: } &\mathrm{Cov}(X, Y) = E[XY] - E[X]\,E[Y]\\
&\rho = \mathrm{Cov}(X, Y)/(\sigma_X\sigma_Y) \in [-1, 1], \quad \rho = 0 \not\Rightarrow X \perp Y\\
\implies &\mathrm{Var}\Big(\sum_{i=1}^{n}X_i\Big) = \sum_{i=1}^{n}\mathrm{Var}(X_i) + 2\sum_{1 \le i<j \le n}\mathrm{Cov}(X_i, X_j)\\
\textbf{MGF: } &m(t) = E[e^{tX}], \quad m^{(n)}(0) = E[X^n]
\end{aligned}
$$

$$
\begin{alignedat}{3}
\boldsymbol{X \perp Y}\textbf{: } &p(x, y) \rlap{{}= p_X(x)p_Y(y) \quad \forall (x, y)}\\
\implies &E[g(X)h(Y)] \rlap{{}= E[g(X)]\,E[h(Y)] \implies \mathrm{Cov}(X, Y) = 0}\\
\implies &E[X \mid Y] \rlap{{}= E[X]}\\
&P(X < Y) \rlap{{}= \int P(X < y)f_Y(y)\,dy = \int F_X(y)f_Y(y)\,dy}\\
&\rlap{P(X = k \mid X + Y = n) = \frac{P(X = k)P(Y = n - k)}{P(X + Y = n)}}\\
&F_{X+Y}(a) \rlap{{}= \int F_X(a - y)f_Y(y)\,dy}\\
\implies &f_{X+Y}(a) \rlap{{}= \int f_X(a - y)f_Y(y)\,dy}\\
\implies &m_{X+Y} \rlap{{}= m_Xm_Y}\\
\implies &\text{Bino}(n_1, p) &&{}+ \text{Bino}(n_2, p) &&{}= \text{Bino}(n_1 + n_2, p)\\
&\text{Poisson}(\lambda_1) &&{}+ \text{Poisson}(\lambda_2) &&{}= \text{Poisson}(\lambda_1 + \lambda_2)\\
&\text{Gamma}(\alpha_1, \lambda) &&{}+ \text{Gamma}(\alpha_2, \lambda) &&{}= \text{Gamma}(\alpha_1 + \alpha_2, \lambda)\\
&\text{N}(\mu_1, \sigma_1^2) &&{}+ \text{N}(\mu_2, \sigma_2^2) &&{}= \text{N}(\mu_1 + \mu_2, \sigma_1^2 + \sigma_2^2)
\end{alignedat}
$$

**6. Change of variables**: $(x, y) \mapsto (u, v)$ 1-to-1, inverse $x(u, v)$, $y(u, v)$
$$
f_{U,V}(u, v) = f_{X,Y}\big(x(u, v), y(u, v)\big)\,|J|, \qquad J = \det\frac{\partial(x, y)}{\partial(u, v)}
$$

**7. $n$ *i.i.d.* variables**:  $N \perp X_i$, $S_n = \sum_{i=1}^{n}X_i,\ (n-1)S^2 = \sum_{i=1}^{n}(X_i - \mu)^2 - n(\overline X - \mu)^2$
$$
\begin{alignedat}{2}
\textbf{Sample: } &E[\overline X] = \mu, \ E[S^2] = \sigma^2, &&\quad S^2 = \frac{1}{n-1}\sum_{i=1}^{n}(X_i - \overline X)^2\\
\textbf{Sum: } &E[S_n] = n\mu, &&\quad \mathrm{Var}(S_n) = n\sigma^2\\
\textbf{Cond: } &E[S_n \mid X_1] = X_1 + (n-1)\mu, &&\quad E[X_1 \mid S_n] = \frac{S_n}{n}\\
&\mathrm{Var}(S_n \mid X_1) = (n-1)\sigma^2, &&\quad E[\mathrm{Var}(X_1 \mid S_n)] = \frac{n-1}{n}\sigma^2
\end{alignedat}
$$

$$
\begin{alignedat}{2}
\textbf{Random } \boldsymbol{N}\textbf{: } &E[S_N \mid N] = N\mu, &&\quad \mathrm{Var}(S_N \mid N) = N\sigma^2\\
\implies &E[S_N] = \mu E[N], &&\quad \mathrm{Var}(S_N) = \sigma^2E[N] + \mu^2\mathrm{Var}(N)
\end{alignedat}
$$

$$
\textbf{SLLN: } \overline X \to \mu, \qquad \textbf{CLT: } \sqrt n\,\frac{\overline X - \mu}{\sigma} \to \text{N}(0, 1)
$$

- **Order statistics**: $X_i$ *i.i.d.*

$$
\begin{aligned}
\textbf{Min: } &P(\min_iX_i > x) = \prod_{i=1}^{n}(1 - F_i(x))\\
\textbf{Max: } &P(\max_iX_i \le x) = \prod_{i=1}^{n}F_i(x)\\
\boldsymbol{i}\textbf{-th: } &f_{(i)}(x) = \frac{n!}{(i-1)!\,(n-i)!}f(x)F(x)^{i-1}(1 - F(x))^{n-i}\\
\textbf{Joint: } &f_{(1), \dots, (n)}(x_1, \dots, x_n) = n!\,f(x_1)\cdots f(x_n), \quad x_1 < \cdots < x_n
\end{aligned}
$$

**8. *cond.* $\text{E}$**: $E[X \mid Y]$: $y \mapsto E[X \mid Y = y]$ at $Y$
$$
\begin{alignedat}{2}
\textbf{Def: } &p_{X \mid Y}(x \mid y) = \frac{p(x, y)}{p_Y(y)}, &&\quad E[X \mid Y = y] = \sum_xx\,p_{X \mid Y}(x \mid y)\\
&f_{X \mid Y}(x \mid y) = \frac{f(x, y)}{f_Y(y)}, &&\quad E[X \mid Y = y] = \int x\,f_{X \mid Y}(x \mid y)\,dx\\
\textbf{Total: } &\rlap{E[X] = E[E[X \mid Y]] = \sum_yE[X \mid Y = y]P(Y = y)}\\
\textbf{Known: } &\rlap{E[h(Y)X \mid Y] = h(Y)E[X \mid Y]}
\end{alignedat}
$$

* **Hidden Type** $T \in \{1, \dots, k\}$, $N_1 \perp N_2$ given

$$
\begin{aligned}\textbf{Total:\ }&P(A)=E[P(A\mid Y)]=\sum _{y}P(A\mid Y=y)P(Y=y)\\ 
\textbf{Hidden\ }\mathbfit{T}\textbf{:\ }&P(T=j\mid N_{1}=n)=\frac{P(N_{1}=n\mid T=j)P(T=j)}{\sum _{i=1}^{k}P(N_{1}=n\mid T=i)P(T=i)}\\ 
&E[N_{2}\mid N_{1}=n]=\sum _{j=1}^{k}E[N_{2}\mid T=j]\,P(T=j\mid N_{1}=n)\end{aligned}
$$

**9. *cond.* $\text{Var}$**
$$
\begin{aligned}
\textbf{Def: } &\mathrm{Var}(X \mid Y) = E[X^2 \mid Y] - (E[X \mid Y])^2\\
\textbf{Total: } &\mathrm{Var}(X) = E[\mathrm{Var}(X \mid Y)] + \mathrm{Var}(E[X \mid Y])
\end{aligned}
$$

**10. Ballot**: $n > m$
$$
P(N \text{ always ahead}) =
(\underbrace{{n+m-1 \choose n-1}}_{(1,1) \to   (n+m, n-m)}-\underbrace{{n+m-1 \choose n})}_{(1,-1) \to   (n+m, n-m)}/ \sim
= \frac{n - m}{n + m}
$$

### (II) Markov chains

**1. Markov chain** ($\mu_n(j) = P(X_n = j)$: $1 \times |E|$; $g$: $|E| \times 1$)
$$
\begin{aligned}
\textbf{Def: } &P(X_{n+1} = j \mid X_n = i, X_{n-1}, \dots, X_0) = p_{ij}, \quad \sum_{j \in E}p_{ij} = 1\\
&X_{n+1} = f(X_n, \xi_{n+1}), \ \xi_n \text{ i.i.d.} \implies \text{an MC}\\
\textbf{Path: } &P(X_0 = i_0, \dots, X_n = i_n) = \mu_0(i_0)\,p_{i_0i_1}\cdots p_{i_{n-1}i_n}\\
\boldsymbol{n}\textbf{ steps: } &P^{(n)} = P^n, \quad \mu_n = \mu_0P^n, \quad E[g(X_n)] = \mu_ng\\
\textbf{Gaps: } &P(X_1 = i, X_3 = j) = \mu_1(i)P^{(2)}_{ij}
\end{aligned}
$$

**2. Classes**

| class | graph | matrix | $\pi$ |
|---|---|---|---|
| closed $\iff$ <font color="red">positive recurrent</font> | no arrow leaves | a stochastic block $P_C$ | $\pi^C_i = \frac{1}{m_i} > 0$ |
| can be left $\iff$ <font color="blue">transient</font> | an arrow leaves for good | rows of $P_T$, $P_T^n \to 0$ | $\pi_i = 0$ |

$$
T \ne \emptyset: \quad P = \begin{pmatrix}\underset{|T| \times |T|}{P_T} & \underset{|T| \times |R|}{P_{TR}}\\ \underset{|R| \times |T|}{0} & \underset{|R| \times |R|}{P_R}\end{pmatrix}, \qquad P_R = \begin{pmatrix}P_{C_1} & & \\ & \ddots & \\ & & P_{C_k}\end{pmatrix}
$$

**3. Recurrence** ($\tau_i = \inf\{n \ge 1 : X_n = i\}$; $N_i$: the returns to $i$)
$$
\begin{aligned}
\textbf{Def: } &f_i = P(\tau_i < \infty \mid X_0 = i), \quad P(N_i \ge k \mid X_0 = i) = f_i^k\\
\implies &E[N_i \mid X_0 = i] = \frac{f_i}{1 - f_i} = \sum_{n \ge 1}P^{(n)}_{ii}\\
\textbf{\textcolor{red}{Recurrent: }} &f_i = 1,\ N_i = \infty \iff \sum_{n \ge 1}P^{(n)}_{ii} = \infty\\
\textbf{\textcolor{blue}{Transient: }} &f_i < 1 \iff \sum_{n \ge 1}P^{(n)}_{ii} < \infty \implies P^{(n)}_{ji} \to 0
\end{aligned}
$$

$$
\begin{alignedat}{2}
\textbf{Def: } &f^{(n)}_{ij} = P(\tau_j = n \mid X_0 = i), &&\quad f_{ij} = \sum_{n \ge 1}f^{(n)}_{ij} = F_{ij}(1)\\
\textbf{GF: } &U_{ij}(s) = \sum_{n \ge 0}P^{(n)}_{ij}s^n, &&\quad F_{ij}(s) = \sum_{n \ge 1}f^{(n)}_{ij}s^n\\
&\rlap{P^{(n)}_{ij} = \sum_{k=1}^{n}f^{(k)}_{ij}P^{(n-k)}_{jj} \implies U_{ij}(s) - 1_{\{i = j\}} = F_{ij}(s)\,U_{jj}(s)}\\
\implies &U_{ii}(s) = \frac{1}{1 - F_{ii}(s)}
\end{alignedat}
$$

- **Random walk** on $\mathbb{Z}$ ($+1$ w.p. $p$, $-1$ w.p. $q$; Stirling; $\binom{-1/2}{n} = (-\frac14)^n\binom{2n}{n}$):

$$
\begin{aligned}
&P^{(2n)}_{00} = \binom{2n}{n}(pq)^n \sim \frac{(4pq)^n}{\sqrt{\pi n}} \implies \text{recurrent} \iff p = \frac12\\
\implies&U(s) = \sum_{n \ge 0}\binom{2n}{n}(pqs^2)^n = \frac{1}{\sqrt{1 - 4pqs^2}}\\
\implies&F(s) = 1 - \sqrt{1 - 4pqs^2}, \quad f_0 = F(1) = 1 - |p - q|
\end{aligned}
$$

**4. Stationary distribution** ($m_j = E[\tau_j \mid X_0 = j]$: $< \infty$ <font color="red">positive</font>, $\infty$ null)
$$
\begin{aligned}
\textbf{Balance: } &\underset{1 \times |E|}{\pi} = \pi P \iff \sum_{i \in E}\pi_ip_{ij} = \pi_j\sum_{k \in E}p_{jk} \ \ \forall j, \quad \sum_{j \in E}\pi_j = 1\\
\textbf{Solve: } &\text{drop one balance, all } \pi_j \text{ in terms of one, normalize}\\
&\begin{pmatrix}1-a & a\\ b & 1-b\end{pmatrix} \implies \pi = \Big(\frac{b}{a+b}, \frac{a}{a+b}\Big)\\
&\text{columns of } P \text{ also sum to 1} \implies \pi \text{ uniform}\\
\textbf{Period: } &d(i) = \gcd\{n \ge 1 : P^{(n)}_{ii} > 0\} \ \text{(class property)}\\
&d(i) = 1 \impliedby p_{ii} > 0 \text{ or loops of coprime lengths}
\end{aligned}
$$

- **finite chain** $\implies$ $\pi$ exists; <font color="blue">transient</font> $j$: $\pi_j = 0$, $\lim_nP^{(n)}_{ij} = 0$
  - **1 closed class $C$** (==irreducible==), $\ge 0$ <font color="blue">transient</font> states $\implies$ $C$ <font color="red">positive recurrent</font>, $\pi$ unique, $\pi_j = \frac{1}{m_j}$ = time fraction in $j \in C$
    - $+$ $C$ aperiodic $\implies$ ==$\lim_nP^{(n)}_{ij} = \pi_j$== for every $i$
    - $+$ $C$ periodic $\implies$ $P^{(n)}_{ij}$ oscillates, no limit
  - **$k \ge 2$ closed classes** $\implies$ $\pi = \sum_l\alpha_l\pi^{C_l}$ ($\alpha$: a pmf), not unique
    - absorbed in $C$ $\implies$ time fraction in $j \in C$ is $\pi^C_j$
    - $+$ $C$ aperiodic $\implies$ $\lim_nP^{(n)}_{ij} = P(\text{absorbed in } C \mid X_0 = i)\,\pi^C_j$
- **infinite chain**, ==irreducible==
  - <font color="red">positive recurrent</font> $\iff$ $\pi$ exists $\implies$ as **1 closed class** with $C = E$
  - <font color="green">null recurrent</font> or <font color="blue">transient</font> $\implies$ no $\pi$, $\lim_nP^{(n)}_{ij} = 0$ = time fraction

$$
\begin{aligned}
\textbf{Long run: } &\pi \text{ unique, any period}\\
\implies &\frac1n\sum_{k=1}^{n}r(X_k) \to \pi r = \sum_{j \in E}\pi_jr(j) \quad (r\text{: } |E| \times 1 \text{ rewards})\\
&\text{fraction of steps } i \to j = \pi_ip_{ij}
\end{aligned}
$$

**5. Absorption** ($T$ <font color="blue">transient</font>, $R$ absorbing; ==$s_{ij}$: expected visits $i \to j$==)
$$
\begin{aligned}
&\underset{|T| \times |T|}{S} = I + P_TS: \ s_{ij} = 1_{\{i = j\}} + \sum_{k \in T}p_{ik}s_{kj} \implies S = (I - P_T)^{-1}\\
&f_{ij} = \frac{s_{ij} - 1_{\{i = j\}}}{s_{jj}}\\
&\underset{|T| \times |R|}{B} = SP_{TR}: \ b_{ir} = P(\text{absorbed at } r \mid X_0 = i) = \sum_{k \in T}s_{ik}p_{kr}\\
&\underset{|T| \times 1}{v} = S\mathbf 1: \ v_i = E[\text{steps to absorption} \mid X_0 = i] = \sum_{j \in T}s_{ij}
\end{aligned}
$$

- Numeric with $|T| \le 3$: $S$ by the inverse (toolkit), then $B$, $v$. 

- Else: first-step rows ($h$: column of $B$, target $1$, rest of $R$ $0$):

$$
\begin{alignedat}{3}
\textbf{Matrix: } &B = P_{TR} + P_TB, &&\quad v = \mathbf 1 + P_Tv\\
\textbf{Rows: } &h_i = \sum_{j \in E}p_{ij}h_j, &&\quad v_i = 1 + \sum_{j \in T}p_{ij}v_j &&\quad (i \in T)
\end{alignedat}
$$

**6. Reversibility** (balance on every edge; stationary: on every node; birth–death: $i \to i + 1$ w.p. $\lambda_i$, $i \to i - 1$ w.p. $\mu_i$)
$$
\begin{aligned}
\textbf{Def: } &\pi_ip_{ij} = \pi_jp_{ji} \ \ \forall i, j \implies \pi P = \pi\\
\textbf{Reversed: } &q_{ij} = \frac{\pi_jp_{ji}}{\pi_i}\\
\textbf{Birth–death: } &\pi_i\lambda_i = \pi_{i+1}\mu_{i+1} \implies \pi_j = \pi_0\prod_{k=0}^{j-1}\frac{\lambda_k}{\mu_{k+1}}, \quad \sum_{j \ge 0}\pi_j = 1\\
\textbf{Gas (i, M-i): } &\lambda_i = \frac{M - i}{M}, \ \mu_i = \frac iM \implies \pi = \text{Bino}\Big(M, \frac12\Big)
\end{aligned}
$$

**7. Gambler's ruin** ($r = \frac qp$; $h_i$: reach $N$ before 0 from $i$; $\alpha_i$: win *prob* at $i$)
$$
\begin{aligned}
\textbf{Fixed } \boldsymbol{r=\frac{q}{p}}\textbf{: } &h_i = ph_{i+1} + qh_{i-1} \implies h_{i+1} - h_i = r(h_i - h_{i-1})\\
\implies &h_i = h_1(1 + r + \cdots + r^{i-1}), \quad h_N = 1\\
\implies &h_i = \begin{cases}\dfrac{1 - r^i}{1 - r^N} & p \ne \frac12\\[1mm] \dfrac iN & p = \frac12\end{cases}\\
\boldsymbol{N \to \infty}\textbf{: } &P(\text{ruin} \mid X_0 = i) = 1-h_i=\begin{cases}r^i & p > \frac12\\ 1 & p \le \frac12\end{cases}\\
\textbf{Varying } \boldsymbol{\alpha_i}\textbf{: } &h_i = \frac{c_0 + \cdots + c_{i-1}}{c_0 + \cdots + c_{N-1}}, \quad c_0 = 1, \quad c_k = \prod_{l=1}^{k}\frac{1 - \alpha_l}{\alpha_l}
\end{aligned}
$$

**9. Branching** ($X_0 = 1$, PGF $G(s) = \sum_{j=0}^{\infty}p_js^j$)
$$
\begin{aligned}
\textbf{Size: } &E[X_n] = \mu^n, \quad \mathrm{Var}(X_n) = \begin{cases}\sigma^2\mu^{n-1}\dfrac{1 - \mu^n}{1 - \mu} & \mu \ne 1\\[1mm] n\sigma^2 & \mu = 1\end{cases}\\
\textbf{Extinction: } &P(\text{extinction} \mid X_0 = k) = \pi_0^k, \quad \pi_0 = G(\pi_0) = \sum_{j=0}^{\infty}p_j\pi_0^j\\
&\pi_0 = \text{the smallest root in } [0, 1], \quad \pi_0 = 1 \iff \mu \le 1
\end{aligned}
$$

### (III) Exponential and Poisson variables

**1. Exponential** ($X \sim \text{Expo}(\lambda)$, $T \ge 0$ *indi.* of $X$)
$$
\begin{aligned}
\textbf{Memoryless: } &P(X > s + t \mid X > t) = \frac{e^{-\lambda(s+t)}}{e^{-\lambda t}} = P(X > s)\\
\textbf{Strong memoryless: } &P(X > T + s \mid X > T) = P(X > s)
\end{aligned}
$$

**2. Competing exponentials** ($X_i \sim \text{Expo}(\lambda_i)$ *indi.*, $\Lambda = \sum_{i=1}^{n}\lambda_i$)
$$
\begin{aligned}
\textbf{Min: } &P(\min_iX_i > t) = \prod_{i=1}^{n}e^{-\lambda_it} \implies \min_iX_i \sim \text{Expo}(\Lambda)\\
\textbf{Winner: } &P(X_1 < X_2) = \int_0^\infty P(X_1 < X_2 \mid X_1 = x)\,\lambda_1e^{-\lambda_1x}\,dx\\
&\quad = \int_0^\infty e^{-\lambda_2x}\,\lambda_1e^{-\lambda_1x}\,dx = \frac{\lambda_1}{\lambda_1 + \lambda_2}\\
\implies &P(X_k = \min_iX_i) = \frac{\lambda_k}{\Lambda}, \quad \text{winner} \perp \min_iX_i\\
&E[X_1\mathbf 1\{X_1 < X_2\}] = \frac{\lambda_1}{(\lambda_1 + \lambda_2)^2}\\
\textbf{Order: } &P(X_1 < X_2 < X_3) = \frac{\lambda_1}{\lambda_1 + \lambda_2 + \lambda_3}\cdot\frac{\lambda_2}{\lambda_2 + \lambda_3}\\
&P(X_1 < \cdots < X_n) = \prod_{k=1}^{n-1}\frac{\lambda_k}{\lambda_k + \cdots + \lambda_n}\\
\textbf{Restart: } &\text{strong memoryless} \implies \text{the others restart as } \text{Expo}(\lambda_j)
\end{aligned}
$$

**3. Poisson thinning**
$$
\begin{aligned}
&N \sim \text{Poisson}(\lambda), \ i \text{ types, indi.} \implies N_i \sim \text{Poisson}(\lambda p_i), \text{ indi.}\\
&\text{Poissons } X \perp Y \implies X \mid X + Y = n \sim \text{Bino}\Big(n, \frac{\lambda_1}{\lambda_1 + \lambda_2}\Big)
\end{aligned}
$$

### Toolkit

$$
\sum_{k \ge 0}x^k = \frac{1}{1 - x}, \qquad \sum_{k \ge 1}kx^{k-1} = \frac{1}{(1 - x)^2}, \qquad \sum_{k \ge 0}\frac{x^k}{k!} = e^x
$$

$$
\Big(1 + \frac an\Big)^n \to e^a, \qquad \int_0^\infty x^ne^{-ax}\,dx = \frac{n!}{a^{n+1}}
$$

$$
\sum_{k=0}^{n-1}x^k = \frac{1 - x^n}{1 - x}, \qquad \textbf{Stirling: } n! \sim \sqrt{2\pi n}\,(n/e)^n
$$

$$
\begin{pmatrix}a & b\\ c & d\end{pmatrix}^{-1} = \frac{1}{ad - bc}\begin{pmatrix}d & -b\\ -c & a\end{pmatrix}, \qquad (A^{-1})_{ij} = \frac{(-1)^{i+j}M_{ji}}{\det A}
$$
