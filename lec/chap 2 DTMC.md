# Chap 2: Markov Chains

## Exam Facts

**1. Markov chain**

$$
\begin{aligned}
&P(X_{n+1} = j \mid X_n = i, X_{n-1}, \dots, X_0) = p_{ij}, \qquad \sum_{j \in E}p_{ij} = 1\\
&X_{n+1} = f(X_n, \xi_{n+1}), \ \xi_n \text{ i.i.d., independent of } X_0 \implies \text{an MC}\\
\text{not an MC: } & P(X_{n+1} = j \mid X_n = i, \text{past}_1) \ne P(X_{n+1} = j \mid X_n = i, \text{past}_2)\\
&P(X_0 = i_0, \dots, X_n = i_n) = \mu_0(i_0)\,p_{i_0i_1}\cdots p_{i_{n-1}i_n}\\
&P^{(n)} = P^n, \qquad \mu_n = \mu_0P^n\\
\text{reward } r\text{: } & E[r(X_n) \mid X_0 = i] = (P^nr)_i, \qquad E[r(X_n)] = \mu_nr\\
\text{discounted: } & E\Big[\sum_{n=0}^{\infty}\beta^nr(X_n) \,\Big|\, X_0 = i\Big] = \big((I - \beta P)^{-1}r\big)_i, \quad 0 < \beta < 1\\
\text{gaps: } & P(X_1 = i, X_3 = j) = \mu_1(i)P^{(2)}_{ij}\\
\text{avoid } A\text{: } & P(X_3 = j, X_2 \notin A \mid X_1 = i) = \sum_{k \notin A}p_{ik}p_{kj}
\end{aligned}
$$

**2. Structure**, finite chain:

- arrow $i \to j$: $p_{ij} > 0$
- class: states that reach each other
- irreducible: one class

| class | graph | matrix | $\boldsymbol{\pi}$ |
|---|---|---|---|
| closed $\iff$ positive recurrent | no arrow leaves | a stochastic block $P_C$ | $\pi^C_i = \frac{1}{m_i} > 0$ |
| can be left $\iff$ transient | an arrow leaves for good | rows of $P_T$, $P_T^n \to 0$ | $\pi_i = 0$ |

$$
T \ne \emptyset: \quad P = \begin{pmatrix}P_T & P_{TR}\\ 0 & P_R\end{pmatrix}, \qquad P_R = \begin{pmatrix}P_{C_1} & & \\ & \ddots & \\ & & P_{C_k}\end{pmatrix}
$$

- $P_T$: $|T| \times |T|$, $P_{TR}$: $|T| \times |R|$, $P_{C_l}$: $|C_l| \times |C_l|$

**3. Recurrence**, a class property:

- $\tau_i = \inf\{n \ge 1 : X_n = i\}$: the first return to $i$
- $N_i$: the number of returns to $i$

$$
\begin{aligned}
&f_i = P(\tau_i < \infty \mid X_0 = i) = 1 - \lim_nP(\tau_i > n \mid X_0 = i)\\
&P(N_i \ge k \mid X_0 = i) = f_i^k\\
\implies& E[N_i \mid X_0 = i] = \frac{f_i}{1 - f_i} = \sum_{n \ge 1}P^{(n)}_{ii}\\
\implies& \text{recurrent: } f_i = 1,\ N_i = \infty \iff \sum_{n \ge 1}P^{(n)}_{ii} = \infty\\
& \text{transient: } f_i < 1 \iff \sum_{n \ge 1}P^{(n)}_{ii} < \infty \implies P^{(n)}_{ji} \to 0
\end{aligned}
$$

$$
\begin{aligned}
&f^{(n)}_{ij} = P(\tau_j = n \mid X_0 = i), \qquad f_{ij} = \sum_{n \ge 1}f^{(n)}_{ij} = F_{ij}(1)\\
&U_{ij}(s) = \sum_{n \ge 0}P^{(n)}_{ij}s^n, \qquad F_{ij}(s) = \sum_{n \ge 1}f^{(n)}_{ij}s^n\\
&P^{(n)}_{ij} = \sum_{k=1}^{n}f^{(k)}_{ij}P^{(n-k)}_{jj} \implies U_{ij}(s) - \mathbf 1\{i = j\} = F_{ij}(s)\,U_{jj}(s)\\
\implies& U_{ii}(s) = \frac{1}{1 - F_{ii}(s)}
\end{aligned}
$$

Random walk on $\mathbb{Z}$ ($+1$ w.p. $p$, $-1$ w.p. $q$), by Stirling:

$$
P^{(2n)}_{00} = \binom{2n}{n}(pq)^n \sim \frac{(4pq)^n}{\sqrt{\pi n}} \implies \text{recurrent} \iff p = \frac12, \qquad p = \frac12\text{: null recurrent}
$$

**4. Stationary distribution, limits**

$$
\begin{aligned}
&m_j = E[\tau_j \mid X_0 = j] = \sum_{n \ge 0}P(\tau_j > n \mid X_0 = j)\\
&\begin{cases}m_j < \infty & \text{positive recurrent}\\ m_j = \infty & \text{null recurrent} \text{ or transient}\end{cases}
\end{aligned}
$$

$$
\begin{aligned}
&\pi = \pi P \iff \sum_{i \in E}\pi_ip_{ij} = \pi_j\sum_{k \in E}p_{jk} \ \ \forall j, \qquad \sum_{j \in E}\pi_j = 1\\
\text{first: } & \text{finite, irreducible} \implies \text{positive recurrent} \implies \pi \text{ exists, unique}\\
\text{solve: } & \text{drop one balance, all } \pi_j \text{ in terms of one, normalize}\\
&\begin{pmatrix}1-a & a\\ b & 1-b\end{pmatrix} \implies \pi = \Big(\frac{b}{a+b}, \frac{a}{a+b}\Big)\\
&\text{columns of a finite } P \text{ also sum to } 1 \implies \text{uniform } \pi \text{ is stationary}\\
&d(i) = \gcd\{n \ge 1 : P^{(n)}_{ii} > 0\} \ \text{(class property)}, \qquad d(i) = \infty \text{ if no return}\\
&d(i) = 1 \impliedby p_{ii} > 0 \text{ or loops of coprime lengths}\\
&d(i) = d \impliedby d \text{ groups in a fixed cycle} + \text{a loop of length } d
\end{aligned}
$$

- **finite chain** $\implies$ $\pi$ exists; transient $j$: $\pi_j = 0$, $\lim_nP^{(n)}_{ij} = 0$
  - one closed class $C$, $\ge 0$ transient states (none: irreducible) $\implies$ $C$ positive recurrent
    - $\pi$ unique, $\pi_j = \frac{1}{m_j}$ = time fraction in $j \in C$
    - $+$ $C$ aperiodic $\implies$ $\lim_nP^{(n)}_{ij} = \pi_j$ for every $i$
    - $+$ $C$ periodic, period $d$, $i, j \in C$ $\implies$
      - $P^{(n)}_{ij}$ oscillates, no limit
      - $P^{(nd)}_{jj} \to d\pi_j$
    - transient $i$ into a periodic $C$: no limit when $C$ is entered at a fixed phase
  - $k \ge 2$ closed classes $C_l$ $\implies$ $\pi = \sum_{l=1}^{k}\alpha_l\pi^{C_l}$ ($\alpha_l \ge 0$, $\sum_{l=1}^{k}\alpha_l = 1$), not unique
    - absorbed in $C$ $\implies$ time fraction in $j \in C$ is $\pi^C_j$
    - $+$ $C$ aperiodic, $j \in C$ $\implies$ $\lim_nP^{(n)}_{ij} = P(\text{absorbed in } C \mid X_0 = i)\,\pi^C_j$
    - $+$ $C$ periodic, $j \in C$ $\implies$ no limit from $i \in C$, nor from a transient $i$ entering $C$ at a fixed phase
- **infinite chain**, irreducible
  - positive recurrent $\iff$ $\pi$ exists $\implies$ as one closed class with $C = E$
  - null recurrent or transient $\implies$ no $\pi$, $\lim_nP^{(n)}_{ij} = 0$ = time fraction in $j$

$$
\begin{aligned}
\text{long run: } & \pi \text{ unique, any period}\\
\implies & \frac1n\sum_{k=1}^{n}r(X_k) \to \pi r = \sum_{j \in E}\pi_jr(j)\\
& \text{fraction of steps } i \to j = \pi_ip_{ij}
\end{aligned}
$$

**5. Absorption**

- $T$: the transient states
- $R$: the absorbing states, each closed class merged into one, a target made absorbing
- sizes: $P_T, S$: $|T| \times |T|$, $\quad P_{TR}, B$: $|T| \times |R|$, $\quad v$: $|T| \times 1$

$$
\begin{aligned}
&s_{ij} = E\Big[\sum_{n=0}^{\infty}\mathbf 1\{X_n = j\} \,\Big|\, X_0 = i\Big] = \sum_{n=0}^{\infty}P^{(n)}_{ij} \quad \text{(time 0 counted)}\\
&S = I + P_TS \iff S = (I - P_T)^{-1}, \qquad f_{ij} = \frac{s_{ij} - \mathbf 1\{i = j\}}{s_{jj}} \quad (i, j \in T)\\
&B = SP_{TR}: \ b_{ij} = P(\text{absorbed at } j \mid X_0 = i) = \sum_{k \in T}s_{ik}p_{kj} \quad (j \in R)\\
&v = S\mathbf 1: \ v_i = E[\text{steps to absorption} \mid X_0 = i] = \sum_{j \in T}s_{ij}
\end{aligned}
$$

Numeric with $|T| \le 3$: $S$ by the inverse, then $B$, $v$ ($M_{ij}$: the determinant of $A$ without row $i$ and column $j$):

$$
\begin{aligned}
2 \times 2: \ & \begin{pmatrix}a & b\\ c & d\end{pmatrix}^{-1} = \frac{1}{ad - bc}\begin{pmatrix}d & -b\\ -c & a\end{pmatrix}\\
3 \times 3: \ & C_{ij} = (-1)^{i+j}M_{ij}, \qquad \det A = \sum_{j=1}^{3}a_{1j}C_{1j}, \qquad A^{-1} = \frac{C^\top}{\det A}
\end{aligned}
$$

Symbolic or $|T| \ge 4$: the first-step rows ($h$: one target's column of $B$, $1$ there, $0$ on the rest of $R$):

$$
\begin{aligned}
&B = P_{TR} + P_TB, \qquad v = \mathbf 1 + P_Tv\\
&h_i = \sum_{j \in E}p_{ij}h_j, \qquad v_i = 1 + \sum_{j \in T}p_{ij}v_j \qquad (i \in T)
\end{aligned}
$$

**6. Reversibility**

- reversible: flow balance on every edge
- stationary: flow balance on every node
- birth–death: $i \to i + 1$ w.p. $\lambda_i$, $i \to i - 1$ w.p. $\mu_i$

$$
\begin{aligned}
&\pi_ip_{ij} = \pi_jp_{ji} \ \ \forall i, j \implies \pi P = \pi, \qquad q_{ij} = \frac{\pi_jp_{ji}}{\pi_i}\\
&\pi_ip_{ij} = \pi_jq_{ji} \ \ \forall i, j, \ Q \text{ stochastic} \implies \pi P = \pi, \ Q \text{ reversed}\\
&\pi_i\lambda_i = \pi_{i+1}\mu_{i+1} \implies \pi_j = \pi_0\prod_{k=0}^{j-1}\frac{\lambda_k}{\mu_{k+1}}, \qquad \sum_{j \ge 0}\pi_j = 1\\
&\text{Ehrenfest: } \lambda_i = \frac{M - i}{M}, \ \mu_i = \frac iM \implies \pi = \text{Bino}\Big(M, \frac12\Big)
\end{aligned}
$$

**7. Gambler's ruin**

- $h_i$: reach $N$ before 0 from $i$, with $r = \frac qp$
- $\alpha_i$: the win probability at fortune $i$

$$
\begin{aligned}
&h_i = ph_{i+1} + qh_{i-1} \implies h_i = \begin{cases}\dfrac{1 - r^i}{1 - r^N} & p \ne \frac12\\[1mm] \dfrac iN & p = \frac12\end{cases}\\
&N \to \infty: \ P(\text{ruin} \mid X_0 = i) = \begin{cases}r^i & p > \frac12\\ 1 & p \le \frac12\end{cases}\\
&\alpha_i: \ h_i = \frac{c_0 + \cdots + c_{i-1}}{c_0 + \cdots + c_{N-1}}, \qquad c_0 = 1, \quad c_k = \prod_{l=1}^{k}\frac{1 - \alpha_l}{\alpha_l}
\end{aligned}
$$

**8. PageRank**

- $p_{ij} = \frac{1}{\text{links of } i}$ per link $i \to j$
- ranks $= \pi$

**9. Branching**, $X_0 = 1$:

- offspring: $j$ w.p. $P_j$, mean $\mu$, variance $\sigma^2$
- $G(s) = \sum_{j=0}^{\infty}P_js^j$

$$
\begin{aligned}
&E[X_n] = \mu^n, \qquad \mathrm{Var}(X_n) = \begin{cases}\sigma^2\mu^{n-1}\dfrac{1 - \mu^n}{1 - \mu} & \mu \ne 1\\[1mm] n\sigma^2 & \mu = 1\end{cases}\\
&X_0 = k \text{ (independent lines)}: \ E[X_n] = k\mu^n, \qquad \mathrm{Var}(X_n) = k \times \text{the } X_0 = 1 \text{ variance}\\
&P(\text{extinction} \mid X_0 = k) = \pi_0^k, \qquad \pi_0 = G(\pi_0) = \sum_{j=0}^{\infty}P_j\pi_0^j\\
&\pi_0 = \text{smallest root in } [0, 1], \qquad P_0 > 0: \ \pi_0 = 1 \iff \mu \le 1
\end{aligned}
$$

**10. Question | Method**

| Question | Method |
|---|---|
| is it an MC? | ✅ $X_{n+1} = f(X_n, \xi_{n+1})$, $\xi_n$ i.i.d., independent of $X_0$<br>❌ $P(X_{n+1} = j \mid X_n = i, \text{past})$ differs for two pasts |
| transition matrix from a story | row $i$: the law of $f(i, \xi_{n+1})$, $p_{ij} = P(f(i, \xi) = j)$<br>rows sum to 1 |
| path, $n$ steps, gaps | path: $\mu_0(i_0)\,p_{i_0i_1}\cdots p_{i_{n-1}i_n}$<br>$n$ steps: $P^{(n)} = P^n$<br>gaps: $P(X_1 = i, X_3 = j) = \mu_1(i)P^{(2)}_{ij}$<br>avoid $A$: $P(X_3 = j, X_2 \notin A \mid X_1 = i) = \sum_{k \notin A}p_{ik}p_{kj}$ |
| law, reward at time $n$ | $\mu_n = \mu_0P^n$<br>$E[r(X_n) \mid X_0 = i] = (P^nr)_i$<br>discounted: $\big((I - \beta P)^{-1}r\big)_i$ |
| visit or avoid a set $A$ | merge $A$ into one absorbing state<br>visit $A$ by time $m$: $\tilde P^{(m)}_{iA}$<br>at $j \notin A$ at time $m$, $A$ avoided: $\tilde P^{(m)}_{ij}$ |
| classes, recurrence | closed $\iff$ positive recurrent (finite)<br>can be left $\iff$ transient |
| $\pi$, long-run fraction, reward | finite + irreducible $\implies$ positive recurrent: $\pi$ exists, unique<br>solve $\pi = \pi P$ (one balance dropped), $\sum_{j \in E}\pi_j = 1$<br>long run: $\frac1n\sum_{k=1}^{n}r(X_k) \to \pi r$ |
| period | $d(i) = \gcd\{\text{loop lengths through } i\}$<br>$p_{ii} > 0 \implies d(i) = 1$<br>$d$ groups in a fixed cycle + a loop of length $d$ $\implies$ $d(i) = d$<br>no return: $d(i) = \infty$ |
| mean return time | $m_i = \frac{1}{\pi^C_i}$, $C$: the closed class of $i$<br>transient or null: $m_i = \infty$ |
| transient, null or positive (infinite chain) | $f_j = 1 - \lim_nP(\tau_j > n \mid X_0 = j)$: $< 1$ transient<br>$m_j = \sum_{n \ge 0}P(\tau_j > n \mid X_0 = j)$: $\begin{cases}< \infty & \text{positive}\\ = \infty & \text{null}\end{cases}$ |
| $\lim_nP^{(n)}_{ij}$ | $\begin{cases}0 & j \text{ transient or null}\\ P(\text{absorbed in } C \mid X_0 = i)\,\pi^C_j & j \in C \text{ aperiodic}\end{cases}$<br>$j \in C$ periodic: none from $i \in C$ or a fixed-phase entry |
| visits, ever reach $j$ | $S = (I - P_T)^{-1}$<br>$f_{ij} = \frac{s_{ij} - \mathbf 1\{i = j\}}{s_{jj}}$ |
| absorption probability, steps | $\lvert T\rvert \le 3$: $B = SP_{TR}$, $v = S\mathbf 1$<br>symbolic or $\lvert T\rvert \ge 4$: $B = P_{TR} + P_TB$, $v = \mathbf 1 + P_Tv$ |
| reversible? | $\pi_ip_{ij} = \pi_jp_{ji}$ for all $i, j$ |
| reach $N$ before 0 | $h_i = \begin{cases}\frac{1 - r^i}{1 - r^N} & p \ne \frac12\\ \frac iN & p = \frac12\end{cases}$, $\ r = \frac qp$ |
| extinction | $\pi_0 = G(\pi_0)$, the smallest root in $[0, 1]$<br>$P(\text{extinction} \mid X_0 = k) = \pi_0^k$ |
| branching $E[X_n]$, $\mathrm{Var}(X_n)$, $X_0 = k$ | $k\mu^n$<br>$\begin{cases}k\sigma^2\mu^{n-1}\frac{1 - \mu^n}{1 - \mu} & \mu \ne 1\\ kn\sigma^2 & \mu = 1\end{cases}$ |

## 1. Definition and Transition Matrix

### 1.1 Random Walk and the Markov Property

- ==**Random walk**==: a drunkard walks one block per step, forward w.p. $p$, back w.p. $1 - p$. The next position depends on the present one only:

  $$
  X_n = X_0 + Y_1 + \cdots + Y_n, \qquad Y_i \text{ i.i.d.}, \quad P(Y_i = 1) = p = 1 - P(Y_i = -1)
  $$

- ==**Markov chain**== $\{X_n\}$ on a discrete state space $E$: given the present, the past does not matter,

  $$
  \begin{aligned}
  P(X_{n+1} = j \mid X_n = i, X_{n-1} = i_{n-1}, \dots, X_0 = i_0) &= P(X_{n+1} = j \mid X_n = i)\\
  &= p_{ij}
  \end{aligned}
  $$

  with $p_{ij}$ free of $n$ (==**homogeneous**==).
- **Recognising one**: $X_{n+1} = f(X_n, \xi_{n+1})$ with $\xi_n$ i.i.d. and independent of $X_0$ is a Markov chain, e.g.

  $$
  X_{n+1} = X_n + Y_{n+1}, \qquad X_{n+1} = \min(X_n, Z_{n+1})
  $$

### 1.2 Transition Matrix

- ==**Transition matrix**==: row $i$ is the law of the next state given the present state $i$:

  $$
  P = (p_{ij}), \qquad p_{ij} \ge 0, \qquad \sum_{j \in E}p_{ij} = 1
  $$

- ==**Absorbing**== state $i$: $p_{ii} = 1$.

### 1.3 Building a Markov Chain

| Chain | States | $\boldsymbol{P}$ |
|---|---|---|
| weather: rain after rain w.p. $\alpha$, after dry w.p. $\beta$ | 0 = rain, 1 = dry | $\begin{pmatrix}\alpha & 1-\alpha\\ \beta & 1-\beta\end{pmatrix}$ |
| channel: digit kept w.p. $p$ per stage | 0, 1 | $\begin{pmatrix}p & 1-p\\ 1-p & p\end{pmatrix}$ |
| random walk | $\mathbb{Z}$ | $p_{i,i+1} = p$, $p_{i,i-1} = 1 - p$ |
| gambler, stops at 0 or $N$ | $0, \dots, N$ | $p_{i,i+1} = p$, $p_{i,i-1} = 1 - p$, $p_{00} = p_{NN} = 1$ |

- **Enlarging the state**: if tomorrow's rain depends on today and yesterday, rain/dry alone is not a Markov chain, but the pair (today, yesterday) is. With rain probabilities 0.7, 0.5, 0.4, 0.2 after RR, RD, DR, DD, in that state order (bold):
  $$
  P = \begin{pmatrix}\mathbf{0.7} & 0 & 0.3 & 0\\ \mathbf{0.5} & 0 & 0.5 & 0\\ 0 & \mathbf{0.4} & 0 & 0.6\\ 0 & \mathbf{0.2} & 0 & 0.8\end{pmatrix}
  $$

**Bonus Malus**: a policyholder in state $i$ with $k$ claims moves to $s_i(k)$. With $\text{Poisson}(\lambda)$ claims and $a_k = e^{-\lambda}\frac{\lambda^k}{k!}$,
$$
p_{ij} = \sum_{k : s_i(k) = j}a_k
$$

| State | Premium | 0 claims | 1 | 2 | $\boldsymbol{\ge 3}$ |
|---|---|---|---|---|---|
| 1 | 200 | 1 | 2 | 3 | 4 |
| 2 | 250 | 1 | 3 | 4 | 4 |
| 3 | 400 | 2 | 4 | 4 | 4 |
| 4 | 600 | 3 | 4 | 4 | 4 |

$$
P = \begin{pmatrix}a_0 & a_1 & a_2 & 1 - a_0 - a_1 - a_2\\ a_0 & 0 & a_1 & 1 - a_0 - a_1\\ 0 & a_0 & 0 & 1 - a_0\\ 0 & 0 & a_0 & 1 - a_0\end{pmatrix}
$$


### 1.4 Joint Distribution and Conditional Probabilities

- **Path probability**: multiply the one-step probabilities along the path:

  $$
  P(X_0 = i_0, X_1 = i_1, \dots, X_n = i_n) = P(X_0 = i_0)\,p_{i_0i_1}p_{i_1i_2}\cdots p_{i_{n-1}i_n}
  $$

- **Several past times**: only the latest one matters. For $n > k_1 > \cdots > k_m$,

  $$
  P(X_n = i_n \mid X_{k_1} = i_{k_1}, \dots, X_{k_m} = i_{k_m}) = P(X_n = i_n \mid X_{k_1} = i_{k_1})
  $$

## 2. Chapman–Kolmogorov Equation

- ==**$\boldsymbol{n}$-step probabilities**== $P^{(n)}_{ij} = P(X_n = j \mid X_0 = i)$. Condition on the state at time $n$:

  $$
  \begin{aligned}
  P^{(n+m)}_{ij} &= \sum_{k \in E}P(X_n = k \mid X_0 = i)\,P(X_{n+m} = j \mid X_n = k, X_0 = i) && \text{total probability}\\
  &= \sum_{k \in E}P(X_n = k \mid X_0 = i)\,P(X_{n+m} = j \mid X_n = k) && \text{Markov property}\\
  &= \sum_{k \in E}P^{(n)}_{ik}P^{(m)}_{kj} && \text{time-homogeneous}
  \end{aligned}
  $$

  In matrix form $P^{(n+m)} = P^{(n)}P^{(m)}$, so $P^{(n)} = P^n$.

- **Law and rewards at time $\boldsymbol{n}$**, with $\mu_n$ the law of $X_n$ as a row vector and $r$ a reward column:
  $$
  \mu_n = \mu_{n-1}P = \mu_0P^n, \qquad E[r(X_n) \mid X_0 = i] = (P^nr)_i
  $$

- **Total and discounted rewards**, by linearity and the geometric series ($0 < \beta < 1$ for the infinite sum):

  $$
  \begin{gathered}
  E\Big[\sum_{n=0}^{N}\beta^nr(X_n) \,\Big|\, X_0 = i\Big] = \Big(\sum_{n=0}^{N}\beta^nP^nr\Big)_i\\
  E\Big[\sum_{n=0}^{\infty}\beta^nr(X_n) \,\Big|\, X_0 = i\Big] = \big((I - \beta P)^{-1}r\big)_i
  \end{gathered}
  $$

- **Visiting a set $\boldsymbol{A}$ within $\boldsymbol{m}$ steps**: merge $A$ into one absorbing state,

  $$
  \tilde p_{iA} = \sum_{j \in A}p_{ij}, \qquad \tilde p_{AA} = 1
  $$

  so that

  $$
  P(\text{visit } A \text{ by time } m \mid X_0 = i) = \tilde P^{(m)}_{iA}
  $$

> [!NOTE]
>
> **Q. If $\boldsymbol{\{X_n; n \ge 0\}}$ is a MC, then** *(course notes)*
>
> **(i) $\boldsymbol{\{X_{2n}; n \ge 0\}}$ is also a MC;**
>
> Only the latest time matters, and the chain is homogeneous:
>
> $$
> \begin{aligned}
> &P(X_{2n+2} = j \mid X_{2n} = i, X_{2n-2}, \dots, X_0)\\
> &= P(X_{2n+2} = j \mid X_{2n} = i) && \text{Markov property}\\
> &= P^{(2)}_{ij} && \text{homogeneous}\\
> &\implies \text{MC with matrix } P^2, \text{ rows summing to } 1
> \end{aligned}
> $$
>
> **(ii) $\boldsymbol{\{Y_n; n \ge 0\}}$ is also a MC, where $\boldsymbol{Y_n = (X_n, X_{n+1})}$.**
>
> By the Markov property, the transition depends on $Y_n$ only:
>
> $$
> \begin{aligned}
> &P(Y_{n+1} = (k, l) \mid Y_n = (i, j), Y_{n-1}, \dots, Y_0)\\
> &= \mathbf 1\{k = j\}\,P(X_{n+2} = l \mid X_{n+1} = j, X_n = i, \dots, X_0) && Y_{n+1} = (X_{n+1}, X_{n+2})\\
> &= \mathbf 1\{k = j\}\,p_{jl} && \text{Markov property}\\
> &\implies \text{MC on } \{(i, j) : p_{ij} > 0\}, \text{ rows summing to } \textstyle\sum_{l \in E}p_{jl} = 1
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. (The weather chain: rain tomorrow w.p. $\boldsymbol{\alpha}$ after rain, $\boldsymbol{\beta}$ after no rain) If $\boldsymbol{\alpha = 0.7}$ and $\boldsymbol{\beta = 0.4}$, then calculate the probability that it will rain four days from today given that it is raining today.** *(slide example, course notes)*
>
> With state 0 = rain, $P^4 = (P^2)^2$:
>
> $$
> \begin{aligned}
> P^2 &= \begin{pmatrix}0.7 & 0.3\\ 0.4 & 0.6\end{pmatrix}\begin{pmatrix}0.7 & 0.3\\ 0.4 & 0.6\end{pmatrix} = \begin{pmatrix}0.61 & 0.39\\ 0.52 & 0.48\end{pmatrix}\\
> P^4 &= \begin{pmatrix}0.61 & 0.39\\ 0.52 & 0.48\end{pmatrix}\begin{pmatrix}0.61 & 0.39\\ 0.52 & 0.48\end{pmatrix} = \begin{pmatrix}0.5749 & 0.4251\\ 0.5668 & 0.4332\end{pmatrix}\\
> P(X_4 = 0 \mid X_0 = 0) &= P^{(4)}_{00} = 0.5749
> \end{aligned}
> $$
>
> Chen's slides take rain after rain w.p. 0.8: $P^2 = \begin{pmatrix}0.72 & 0.28\\ 0.56 & 0.44\end{pmatrix}$, $P^{(4)}_{00} = 0.6752$.

> [!NOTE]
>
> **Q. (Rain depending on the last two days) Given that it rained on Monday and Tuesday, what is the probability that it will rain on Thursday.**
>
> **Suppose that whether or not it rains today depends on previous weather conditions through the last two days. Specifically, suppose that if it has rained for the past two days, then it will rain tomorrow with probability 0.7; if it rained today but not yesterday, then it will rain tomorrow with probability 0.5; if it rained yesterday but not today, then it will rain tomorrow with probability 0.4; if it has not rained in the past two days, then it will rain tomorrow with probability 0.2.** *(slide example, course notes)*
>
> - states (today, yesterday): $0 = (Y, Y)$, $1 = (Y, N)$, $2 = (N, Y)$, $3 = (N, N)$
> - Tuesday: state 0
> - rain on Thursday, two steps later: $X_{\text{Thu}} \in \{0, 1\}$
>
> Row 0 of $P^{(2)}$ is row 0 of $P$ times $P$:
>
> $$
> \begin{aligned}
> P^{(2)}_{0\cdot} &= (0.7, 0, 0.3, 0)\begin{pmatrix}0.7 & 0 & 0.3 & 0\\ 0.5 & 0 & 0.5 & 0\\ 0 & 0.4 & 0 & 0.6\\ 0 & 0.2 & 0 & 0.8\end{pmatrix} = (0.49, 0.12, 0.21, 0.18)\\
> P(\text{rain Thu}) &= P^{(2)}_{00} + P^{(2)}_{01} = 0.49 + 0.12 = 0.61
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. (The weather chain with $\boldsymbol{\alpha = 0.7}$, $\boldsymbol{\beta = 0.4}$) If $\boldsymbol{\mu_0 = (0.4\ \ 0.6)}$, i.e. tomorrow it will rain with probability 0.4, what will be this probability 4 days after?** *(slide example)*
>
> With $P^4$ from the 4-day question above:
>
> $$
> \begin{aligned}
> \mu_4 = \mu_0P^4 &= (0.4, 0.6)\begin{pmatrix}0.5749 & 0.4251\\ 0.5668 & 0.4332\end{pmatrix} = (0.57004, 0.42996)\\
> P(\text{rain}) &= \mu_4(0) = 0.57004 \approx 0.57
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. Consider a Markov chain with state space $\boldsymbol{S = \{1, 2, 3\}}$ and transition matrix $\boldsymbol{P =} \begin{pmatrix}\boldsymbol{0.2} & \boldsymbol{0.3} & \boldsymbol{0.5}\\ \boldsymbol{0.4} & \boldsymbol{0.2} & \boldsymbol{0.4}\\ \boldsymbol{0.5} & \boldsymbol{0.5} & \boldsymbol{0}\end{pmatrix}$.** *(Tut 3)*
>
> **1. Draw the state transition diagram for this chain.**
>
> <img src="assets/chap2-tut3.svg" alt="transition diagram" />
>
> **2. Calculate the probability $\boldsymbol{P(X_2 = 3 \mid X_0 = 1)}$.**
>
> $P^{(2)}_{13}$ is row 1 of $P$ times column 3 of $P$:
>
> $$
> P(X_2 = 3 \mid X_0 = 1) = P^{(2)}_{13} = (0.2, 0.3, 0.5)\begin{pmatrix}0.5\\ 0.4\\ 0\end{pmatrix} = 0.22
> $$
>
> **3. Find the probability $\boldsymbol{P(X_2 = 2, X_1 = 3 \mid X_0 = 1)}$.**
>
> Along the path $1 \to 3 \to 2$:
>
> $$
> P(X_2 = 2, X_1 = 3 \mid X_0 = 1) = p_{13}p_{32} = 0.5 \cdot 0.5 = 0.25
> $$

> [!NOTE]
>
> **Q. Consider a Markov chain with state space $\boldsymbol{S = \{1, 2, 3\}}$ and transition matrix $\boldsymbol{P =} \begin{pmatrix}\boldsymbol{0.6} & \boldsymbol{0.2} & \boldsymbol{0.2}\\ \boldsymbol{0.1} & \boldsymbol{0.8} & \boldsymbol{0.1}\\ \boldsymbol{0.3} & \boldsymbol{0.3} & \boldsymbol{0.4}\end{pmatrix}$.**
>
> **Suppose the process starts with initial distribution $\boldsymbol{\alpha = [0.5, 0.3, 0.2]}$ (i.e., $\boldsymbol{P(X_0 = 1) = 0.5}$, etc.).** *(Tut 3)*
>
> **1. Forward Calculation: Calculate the probability $\boldsymbol{P(X_2 = 2)}$.**
>
> With $\mu_0 = \alpha$, the law of $X_1$ is $\mu_1 = \mu_0P$, and $P(X_2 = 2)$ is entry 2 of $\mu_2 = \mu_1P$, i.e. $\mu_1$ times column 2 of $P$:
>
> $$
> \begin{aligned}
> \mu_1 = \mu_0P &= (0.5, 0.3, 0.2)\begin{pmatrix}0.6 & 0.2 & 0.2\\ 0.1 & 0.8 & 0.1\\ 0.3 & 0.3 & 0.4\end{pmatrix} = (0.39, 0.40, 0.21)\\
> P(X_2 = 2) = \mu_2(2) &= (0.39, 0.40, 0.21)\begin{pmatrix}0.2\\ 0.8\\ 0.3\end{pmatrix} = 0.461
> \end{aligned}
> $$
>
> **2. Conditioning on Future (Reverse Probability): Suppose we observe that the process is in state 2 at time $\boldsymbol{n = 1}$ (i.e., $\boldsymbol{X_1 = 2}$). What is the probability that it started in state 1? Find $\boldsymbol{P(X_0 = 1 \mid X_1 = 2)}$.**
>
> By Bayes, with $P(X_1 = 2) = \mu_1(2) = 0.40$ from 1:
>
> $$
> \begin{aligned}
> P(X_0 = 1 \mid X_1 = 2) &= \frac{P(X_1 = 2 \mid X_0 = 1)\,P(X_0 = 1)}{P(X_1 = 2)} && \text{Bayes}\\
> &= \frac{p_{12}\,\mu_0(1)}{\mu_1(2)} = \frac{0.2 \cdot 0.5}{0.40} = 0.25
> \end{aligned}
> $$
>
> **3. Multi-step Conditional: Calculate the probability that the chain visits state 1 at time $\boldsymbol{n = 2}$, given that it visits state 2 at time $\boldsymbol{n = 1}$: $\boldsymbol{P(X_2 = 1 \mid X_1 = 2)}$. Does this result depend on the initial distribution $\boldsymbol{\alpha}$?**
>
> $$
> P(X_2 = 1 \mid X_1 = 2) = p_{21} = 0.1
> $$
>
> ❌: given the present $X_1 = 2$, the past (and $\alpha$) is irrelevant by the Markov property.

> [!NOTE]
>
> **Q. Consider a Markov chain with states 1, 2, 3, 4, 5, and suppose that we want to compute $\boldsymbol{P(X_4 = 2, X_3 \le 2, X_2 \le 2, X_1 \le 2 \mid X_0 = 1)}$.**
>
> **All we know about the transition probabilities are: $\boldsymbol{P_{11} = 0.3}$, $\boldsymbol{P_{12} = 0.3}$, $\boldsymbol{P_{21} = 0.1}$, $\boldsymbol{P_{22} = 0.2}$.** *(Chen's slides)*
>
> - merged chain: $A = \{3, 4, 5\}$ merged into one absorbing state, states $1, 2, A$
> - $\tilde p_{iA} = 1 - p_{i1} - p_{i2}$, $\tilde p_{AA} = 1$
> - $A$ absorbing: the event $\iff$ the merged chain is at 2 at time 4
>
> $$
> \tilde{P} = \begin{pmatrix}0.3 & 0.3 & 0.4\\ 0.1 & 0.2 & 0.7\\ 0 & 0 & 1\end{pmatrix}
> $$
>
> $\tilde{P}^{(4)}_{12}$ is row 1 of $\tilde{P}^2$ times column 2 of $\tilde{P}^2$:
>
> $$
> \begin{aligned}
> \tilde{P}^2 &= \begin{pmatrix}0.3 & 0.3 & 0.4\\ 0.1 & 0.2 & 0.7\\ 0 & 0 & 1\end{pmatrix}\begin{pmatrix}0.3 & 0.3 & 0.4\\ 0.1 & 0.2 & 0.7\\ 0 & 0 & 1\end{pmatrix} = \begin{pmatrix}0.12 & 0.15 & 0.73\\ 0.05 & 0.07 & 0.88\\ 0 & 0 & 1\end{pmatrix}\\
> \tilde{P}^{(4)}_{12} &= (0.12, 0.15, 0.73)\begin{pmatrix}0.15\\ 0.07\\ 0\end{pmatrix} = 0.0285
> \end{aligned}
> $$
>
> $$
> P(X_4 = 2, X_3 \le 2, X_2 \le 2, X_1 \le 2 \mid X_0 = 1) = \tilde{P}^{(4)}_{12} = 0.0285
> $$

> [!NOTE]
>
> **Q. Consider a Markov chain with state space $\boldsymbol{S = \{a, b, c, d\}}$. Its one-step transition probability matrix is $\boldsymbol{P =} \begin{pmatrix}\boldsymbol{0.2} & \boldsymbol{x} & \boldsymbol{0.5} & \boldsymbol{y}\\ \boldsymbol{0} & \boldsymbol{0.5} & \boldsymbol{0.2} & \boldsymbol{0.3}\\ \boldsymbol{2x} & \boldsymbol{0.4} & \boldsymbol{0} & \boldsymbol{0.5y}\\ \boldsymbol{0.4} & \boldsymbol{0.2} & \boldsymbol{0.1} & \boldsymbol{0.3}\end{pmatrix}$.**
>
> **Each time the chain visits state $\boldsymbol{a}$, a profit of \$5 is made; each visit to state $\boldsymbol{b}$ yields \$15; and each visit to state $\boldsymbol{c}$ yields \$10. However, each visit to state $\boldsymbol{d}$ incurs a cost of \$20.** *(HW2)*
>
> **(a) Find $\boldsymbol{x}$ and $\boldsymbol{y}$.**
>
> Rows $a$ and $c$ sum to 1:
>
> $$
> \begin{aligned}
> 0.2 + x + 0.5 + y = 1 &\implies y = 0.3 - x && \text{row } a\\
> 2x + 0.4 + 0.5y = 1 &\implies 2x + 0.5(0.3 - x) = 0.6 && \text{row } c\\
> &\implies 1.5x = 0.45 \implies x = 0.3,\ y = 0
> \end{aligned}
> $$
>
> **(b) Compute the expected profit at the second move when the initial state is $\boldsymbol{i}$, for each $\boldsymbol{i \in \{a, b, c, d\}}$.**
>
> - $x = 0.3$, $y = 0$ by (a)
> - profit column $r = (5, 15, 10, -20)^\top$ over $a, b, c, d$
> - $E[r(X_2) \mid X_0 = i] = (P^2r)_i$, computed as $P^2r = P(Pr)$
>
> $$
> \begin{aligned}
> Pr &= \begin{pmatrix}0.2 & 0.3 & 0.5 & 0\\ 0 & 0.5 & 0.2 & 0.3\\ 0.6 & 0.4 & 0 & 0\\ 0.4 & 0.2 & 0.1 & 0.3\end{pmatrix}\begin{pmatrix}5\\ 15\\ 10\\ -20\end{pmatrix} = \begin{pmatrix}10.5\\ 3.5\\ 9\\ 0\end{pmatrix}\\
> P^2r &= \begin{pmatrix}0.2 & 0.3 & 0.5 & 0\\ 0 & 0.5 & 0.2 & 0.3\\ 0.6 & 0.4 & 0 & 0\\ 0.4 & 0.2 & 0.1 & 0.3\end{pmatrix}\begin{pmatrix}10.5\\ 3.5\\ 9\\ 0\end{pmatrix} = \begin{pmatrix}7.65\\ 3.55\\ 7.70\\ 5.80\end{pmatrix}
> \end{aligned}
> $$
>
> The expected profits at the second move are \$7.65, \$3.55, \$7.70, \$5.80 from $a, b, c, d$.
>
> **(c) Suppose that the initial state is distributed as $\boldsymbol{P(X_0 = a) = 0.4}$, $\boldsymbol{P(X_0 = b) = 0.3}$, $\boldsymbol{P(X_0 = c) = 0.2}$, $\boldsymbol{P(X_0 = d) = 0.1}$. Compute the expected profit at the second move.**
>
> Conditioning on $X_0 \sim \mu_0$ (tower property), $E[r(X_2)] = \mu_0(P^2r)$ with $P^2r$ from (b):
>
> $$
> E[r(X_2)] = (0.4, 0.3, 0.2, 0.1)\begin{pmatrix}7.65\\ 3.55\\ 7.70\\ 5.80\end{pmatrix} = \$6.245
> $$

> [!NOTE]
>
> **Q. Consider a DTMC $\boldsymbol{X = \{X_n : n = 0, 1, 2, \dots\}}$ on state space $\boldsymbol{S = \{a, b\}}$. The transition probability matrix is $\boldsymbol{P =} \begin{pmatrix}\boldsymbol{.2} & \boldsymbol{.8}\\ \boldsymbol{.5} & \boldsymbol{.5}\end{pmatrix}$.**
>
> **Each time the DTMC visits state $\boldsymbol{a}$, the system loses \$10. Each time the DTMC visits state $\boldsymbol{b}$, the system wins \$20. Denote $\boldsymbol{g(a) = -\$10}$ and $\boldsymbol{g(b) = \$20}$.** *(Spring 2022 final)*
>
> **(a) Compute $\boldsymbol{P\{X_2 = b, X_1 = a \mid X_0 = a\}}$ and $\boldsymbol{P\{X_2 = b \mid X_0 = a\}}$.**
>
> The first is the path $a \to a \to b$, and the second is $P^{(2)}_{ab}$:
>
> $$
> \begin{aligned}
> P\{X_2 = b, X_1 = a \mid X_0 = a\} &= p_{aa}p_{ab} = 0.2 \cdot 0.8 = 0.16\\
> P^2 &= \begin{pmatrix}0.2 & 0.8\\ 0.5 & 0.5\end{pmatrix}\begin{pmatrix}0.2 & 0.8\\ 0.5 & 0.5\end{pmatrix} = \begin{pmatrix}0.44 & 0.56\\ 0.35 & 0.65\end{pmatrix}\\
> P\{X_2 = b \mid X_0 = a\} &= P^{(2)}_{ab} = 0.56
> \end{aligned}
> $$
>
> **(b) Let $\boldsymbol{\beta = 1.0}$. Compute the expected total discounted profit in the first three timeslots, including timeslot 0. Namely, $\boldsymbol{E\left[\sum_{n=0}^{2}\beta^ng(X_n) \mid X_0 = a\right]}$.**
>
> With $E[g(X_n) \mid X_0 = i] = (P^ng)_i$, $g = (-10, 20)^\top$ and $P^2$ from (a):
>
> $$
> \begin{aligned}
> E\Big[\sum_{n=0}^{2}g(X_n) \,\Big|\, X_0 = a\Big] &= \big((I + P + P^2)g\big)_a && \text{linearity}\\
> (I + P + P^2)g &= \begin{pmatrix}1.64 & 1.36\\ 0.85 & 2.15\end{pmatrix}\begin{pmatrix}-10\\ 20\end{pmatrix} = \begin{pmatrix}10.8\\ 34.5\end{pmatrix}
> \end{aligned}
> $$
>
> The answer is the $a$ entry, \$10.8.
>
> **(c) Let $\boldsymbol{\beta = 0.5}$. Compute $\boldsymbol{E\left[\sum_{n=0}^{\infty}\beta^ng(X_n) \mid X_0 = a\right]}$. (You may leave the final answer in a simplified matrix expression. No need to compute the inverse of matrix.)**
>
> With $E[g(X_n) \mid X_0 = i] = (P^ng)_i$ as in (b):
>
> $$
> \begin{aligned}
> E\Big[\sum_{n=0}^{\infty}\beta^ng(X_n) \,\Big|\, X_0 = i\Big] &= \Big(\sum_{n=0}^{\infty}\beta^nP^ng\Big)_i = \big((I - \beta P)^{-1}g\big)_i && \text{geometric series}\\
> I - 0.5P &= \begin{pmatrix}1 - 0.1 & -0.4\\ -0.25 & 1 - 0.25\end{pmatrix} = \begin{pmatrix}0.9 & -0.4\\ -0.25 & 0.75\end{pmatrix}\\
> \det(I - 0.5P) &= 0.9 \cdot 0.75 - 0.4 \cdot 0.25 = \tfrac{23}{40}\\
> (I - 0.5P)^{-1} &= \tfrac{40}{23}\begin{pmatrix}0.75 & 0.4\\ 0.25 & 0.9\end{pmatrix} && \text{adjugate formula}\\
> (I - 0.5P)^{-1}g &= \tfrac{40}{23}\begin{pmatrix}0.75 & 0.4\\ 0.25 & 0.9\end{pmatrix}\begin{pmatrix}-10\\ 20\end{pmatrix} = \tfrac{40}{23}\begin{pmatrix}0.5\\ 15.5\end{pmatrix}
> \end{aligned}
> $$
>
> The answer is the $a$ entry, $\frac{20}{23} \approx \$0.87$.

## 3. Classification of States

### 3.1 Communication Classes

- **Graph**: draw $i \to j$ whenever $p_{ij} > 0$.
  - $i$ ==**leads to**== $j$: a path of arrows goes from $i$ to $j$, i.e. $P^{(n)}_{ij} > 0$ for some $n \ge 0$
    - $n = 0$: every state leads to itself, so a state that never returns is a class of its own
  - $i$, $j$ ==**communicate**==: each leads to the other
  - ==**class**==: states that all communicate
    - the classes partition $E$
  - ==**irreducible**==: one class
  - ==**closed**== class: no arrow leaves it
- **Class graph**: collapsing each class to a point leaves arrows that never come back. So the chain moves downhill from class to class and, if finite, ends in a closed class.
- **Block matrix**: order the states transient first, then one closed class after another ($P_T$: $|T| \times |T|$, $P_{TR}$: $|T| \times |R|$, $P_{C_l}$: $|C_l| \times |C_l|$):

  $$
  P = \begin{pmatrix}P_T & P_{TR}\\ 0 & P_R\end{pmatrix}, \qquad P_R = \begin{pmatrix}P_{C_1} & & \\ & \ddots & \\ & & P_{C_k}\end{pmatrix}
  $$

  Each $P_C$ is the transition matrix of an irreducible chain on the closed class $C$.

> [!NOTE]
>
> **Q. Consider a Markov chain consisting of the four states 0, 1, 2, 3 and having transition probability matrix $\boldsymbol{P =} \begin{pmatrix}\boldsymbol{\frac12} & \boldsymbol{\frac12} & \boldsymbol{0} & \boldsymbol{0}\\ \boldsymbol{\frac12} & \boldsymbol{\frac12} & \boldsymbol{0} & \boldsymbol{0}\\ \boldsymbol{\frac14} & \boldsymbol{\frac14} & \boldsymbol{\frac14} & \boldsymbol{\frac14}\\ \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{1}\end{pmatrix}$.** *(slide example, course notes, Chen's slides)*
>
> The transition diagram:
>
> <img src="assets/chap2-fourstate.svg" alt="transition diagram" />
>
> $$
> \begin{aligned}
> 0 \rightleftarrows 1,\ \text{no arrow out} &\implies \{0, 1\} \text{ a closed class}\\
> 2 \to 0, 1, 3,\ \{0, 1, 3\} \not\to 2 &\implies \{2\} \text{ not closed}\\
> p_{33} = 1 &\implies \{3\} \text{ a closed class}, \ 3 \text{ absorbing}
> \end{aligned}
> $$
>
> Three classes, $\{0, 1\}$, $\{2\}$ and $\{3\}$: 0 and 1 are accessible from 2, not the reverse.

### 3.2 Recurrent and Transient States

- **First return** $\tau_i = \inf\{n \ge 1 : X_n = i\}$:
  $$
  f_i = P(\tau_i < \infty \mid X_0 = i) = \sum_{n \ge 1}f^{(n)}_{ii}, \qquad f^{(n)}_{ii} = P(\tau_i = n \mid X_0 = i)
  $$
  
- ==**Recurrent**==: $f_i = 1$. ==**Transient**==: $f_i < 1$.
- **Number of returns** $N_i$: each return starts the chain afresh, so $N_i$ is geometric:

  $$
  P(N_i = n \mid X_0 = i) = f_i^n(1 - f_i), \qquad E[N_i \mid X_0 = i] = \frac{f_i}{1 - f_i}
  $$

  A recurrent state is visited infinitely often, a transient one finitely often.

### 3.3 Criterion for Recurrence

- **Criterion**: $N_i = \sum_{n \ge 1}\mathbf 1\{X_n = i\}$, so

  $$
  \begin{aligned}
  &E[N_i \mid X_0 = i] = \sum_{n \ge 1}P^{(n)}_{ii} = \frac{f_i}{1 - f_i}\\
  \implies& i \text{ recurrent} \iff \sum_{n=1}^{\infty}P^{(n)}_{ii} = \infty
  \end{aligned}
  $$

- **First passage decomposition**: split at the first visit to $j$,

  $$
  P^{(n)}_{ij} = \sum_{k=1}^{n}f^{(k)}_{ij}P^{(n-k)}_{jj}
  $$

  With the generating functions

  $$
  U_{ij}(s) = \sum_{n \ge 0}P^{(n)}_{ij}s^n, \qquad F_{ij}(s) = \sum_{n \ge 1}f^{(n)}_{ij}s^n
  $$

  this becomes a product, and $s \to 1$ gives the criterion again:

  $$
  U_{ij}(s) - \mathbf 1\{i = j\} = F_{ij}(s)\,U_{jj}(s), \qquad U_{ii}(s) = \frac{1}{1 - F_{ii}(s)}
  $$

  Here $f_{ij} = F_{ij}(1) = P(\text{ever reach } j \mid X_0 = i)$.

### 3.4 Class Properties

- **Recurrence is a class property**: if $P^{(k)}_{ji} > 0$ and $P^{(m)}_{ij} > 0$, the loops $j \to i \to \cdots \to i \to j$ give
  $$
  \sum_{s=1}^{\infty}P^{(s)}_{jj} \ge P^{(k)}_{ji}P^{(m)}_{ij}\sum_{n=1}^{\infty}P^{(n)}_{ii}
  $$

  so $j$ is recurrent whenever $i$ is.

**Graph and matrix, the same classification** (finite chain):

| class | graph | matrix |
|---|---|---|
| closed $\iff$ recurrent | no arrow leaves it | a stochastic diagonal block $P_C$ |
| can be left $\iff$ transient | an arrow leaves it for good | rows in $P_T$, and $P_T^n \to 0$ |

- **Can be left $\boldsymbol{\implies}$ transient**: once left, the class is never re-entered, and this happens with positive probability on each visit.
- **Transient $\boldsymbol{j}$**: the expected visits are finite, so
  $$
  \sum_{n=1}^{\infty}P^{(n)}_{ij} < \infty \implies P^{(n)}_{ij} \to 0
  $$
  
- **Finite and closed $\boldsymbol{\implies}$ recurrent**: if every state of a finite closed class $C$ were transient, then, since the chain never leaves $C$,

  $$
  1 = \lim_n\sum_{j \in C}P^{(n)}_{ij} = \sum_{j \in C}\lim_nP^{(n)}_{ij} = 0
  $$

  a contradiction. Hence a finite irreducible chain is recurrent.

> [!NOTE]
>
> **Q. Figure out why the proof above breaks if the state space $\boldsymbol{E}$ is infinite (countable).** *(course notes)*
>
> The proof swaps a limit and a sum, which needs a finite $E$:
>
> $$
> 1 = \lim_n\sum_{j \in E}P^{(n)}_{ij} \overset{?}{=} \sum_{j \in E}\lim_n P^{(n)}_{ij} = 0
> $$
>
> For example, with $p_{i,i+1} = 1$ on $E = \{0, 1, 2, \dots\}$ every state is transient, and the mass escapes to $\infty$:
>
> $$
> \begin{aligned}
> P^{(n)}_{ij} &= \mathbf 1\{j = i + n\} \to 0 \quad \forall j\\
> \sum_{j=0}^{\infty}P^{(n)}_{ij} &= 1 \not\to 0
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. Let the Markov chain have the transition matrix $\boldsymbol{P =} \begin{pmatrix}\boldsymbol{0} & \boldsymbol{0} & \boldsymbol{\frac12} & \boldsymbol{\frac12}\\ \boldsymbol{1} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0}\\ \boldsymbol{0} & \boldsymbol{1} & \boldsymbol{0} & \boldsymbol{0}\\ \boldsymbol{0} & \boldsymbol{1} & \boldsymbol{0} & \boldsymbol{0}\end{pmatrix}$. Determine which states are transient and which are recurrent.** *(slide example)*
>
> The transition diagram:
>
> <img src="assets/chap2-slide4.svg" alt="transition diagram" />
>
> $$
> \begin{aligned}
> 0 \to 2 \to 1 \to 0,\ 0 \to 3 \to 1 \to 0 &\implies \{0, 1, 2, 3\} \text{ one class} && \text{irreducible}\\
> &\implies \text{closed} \implies \text{all states recurrent} && \text{finite chain}
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. Consider the Markov chain having states $\boldsymbol{E = \{0, 1, 2, 3, 4\}}$ with $\boldsymbol{P =} \begin{pmatrix}\boldsymbol{\frac12} & \boldsymbol{\frac12} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0}\\ \boldsymbol{\frac12} & \boldsymbol{\frac12} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0}\\ \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{\frac12} & \boldsymbol{\frac12} & \boldsymbol{0}\\ \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{\frac12} & \boldsymbol{\frac12} & \boldsymbol{0}\\ \boldsymbol{\frac14} & \boldsymbol{\frac14} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{\frac12}\end{pmatrix}$.**
>
> **Determine the recurrent and transient states.** *(slide example, Chen's slides)*
>
> The transition diagram:
>
> <img src="assets/chap2-slide5.svg" alt="transition diagram" />
>
> $$
> \begin{aligned}
> 0 \rightleftarrows 1, \text{ no arrow out} &\implies \{0, 1\} \text{ closed} \implies \text{recurrent} && \text{finite chain}\\
> 2 \rightleftarrows 3, \text{ no arrow out} &\implies \{2, 3\} \text{ closed} \implies \text{recurrent} && \text{finite chain}\\
> 4 \to 0,\ 0 \not\to 4 &\implies \{4\} \text{ not closed} \implies \text{transient} && \text{finite chain}
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. (A Random Walk) Determine the recurrent or transient states of the random walk on the integers, $\boldsymbol{p_{i,i+1} = p = 1 - p_{i,i-1}}$, $\boldsymbol{0 < p < 1}$.** *(slide example, Chen's slides)*
>
> All states communicate, so state 0 decides (class property). With $q = 1 - p$:
>
> - a return takes as many steps up as down: $P^{(2n+1)}_{00} = 0$, $P^{(2n)}_{00} = \binom{2n}{n}(pq)^n$
> - Stirling: $n! \sim \left(\frac ne\right)^n\sqrt{2\pi n}$
> - $4pq = 1 - (1 - 2p)^2 \le 1$, with equality only at $p = \frac12$
>
> $$
> \begin{aligned}
> P^{(2n)}_{00} &= \frac{(2n)!}{(n!)^2}(pq)^n \sim \frac{\left(\frac{2n}{e}\right)^{2n}\sqrt{4\pi n}}{\left(\frac ne\right)^{2n}2\pi n}(pq)^n = \frac{(4pq)^n}{\sqrt{\pi n}} && \text{Stirling}\\
> \sum_{n=1}^{\infty}P^{(2n)}_{00} < \infty &\iff \sum_{n=1}^{\infty}\frac{(4pq)^n}{\sqrt{\pi n}} < \infty && \text{limit comparison}\\
> p = \tfrac12\text{: } \sum_{n=1}^{\infty}\frac{1}{\sqrt{\pi n}} = \infty &\implies \text{all states recurrent} && \textstyle\sum_{n=1}^{\infty}n^{-1/2} = \infty\\
> p \ne \tfrac12\text{: } \sum_{n=1}^{\infty}\frac{(4pq)^n}{\sqrt{\pi n}} < \infty &\implies \text{all states transient} && \text{ratio test}
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. Consider a simple random walk on the integers $\boldsymbol{\mathbb{Z}}$ where the particle moves to the right ($\boldsymbol{i \to i + 1}$) with probability $\boldsymbol{p}$ and to the left ($\boldsymbol{i \to i - 1}$) with probability $\boldsymbol{1 - p}$.** *(Tut 3, Chen's slides)*
>
> **1. Explain why this Markov chain is irreducible.**
>
> Since $0 < p < 1$,
>
> $$
> P^{(|j-i|)}_{ij} = \begin{cases}p^{\,j-i} > 0, & j > i\\ (1 - p)^{i-j} > 0, & j < i\end{cases} \implies i \leftrightarrow j \quad \forall i, j
> $$
>
> **2. If $\boldsymbol{p \ne \frac12}$, the states are known to be transient. Explain intuitively what this means for the particle's movement.**
>
> The drift makes the particle wander off,
>
> $$
> X_n \to +\infty \ (p > \tfrac12), \qquad X_n \to -\infty \ (p < \tfrac12)
> $$
>
> visiting each state only finitely often:
>
> $$
> f_0 < 1, \qquad N_i < \infty \ \ \forall i
> $$

> [!NOTE]
>
> **Q. Prove that the symmetric 2-d random walk is recurrent. (Hint: $\boldsymbol{\sum_{n=1}^{\infty}P^n_{00,00} \approx \sum_{k=1}^{\infty}\frac1k = \infty}$)** *(Chen's slides)*
>
> - each move: one of the 4 directions w.p. $\frac14$
> - a return in $2n$ steps: $i$ steps right, $i$ left, $n - i$ up, $n - i$ down, $0 \le i \le n$
> - Stirling: $\binom{2n}{n} \sim \frac{4^n}{\sqrt{\pi n}}$
>
> $$
> \begin{aligned}
> P^{(2n)}_{00,00} &= \sum_{i=0}^{n}\frac{(2n)!}{i!\,i!\,(n-i)!\,(n-i)!}\left(\frac14\right)^{2n} && \text{multinomial}\\
> &= \binom{2n}{n}\left(\frac14\right)^{2n}\sum_{i=0}^{n}\binom{n}{i}^2 && \textstyle\frac{(2n)!}{(n!)^2}\left(\frac{n!}{i!(n-i)!}\right)^2\\
> &= \binom{2n}{n}^2\left(\frac14\right)^{2n} && \textstyle\sum_{i=0}^{n}\binom{n}{i}^2 = \binom{2n}{n}\\
> &\sim \frac{16^n}{\pi n} \cdot \frac{1}{16^n} = \frac{1}{\pi n} && \text{Stirling}\\
> &\implies \sum_{n=1}^{\infty} P^{(2n)}_{00,00} = \infty \implies \text{recurrent} && \text{harmonic series}
> \end{aligned}
> $$
>
> In general, the symmetric random walk on $\mathbb{Z}^d$ is recurrent for $d \le 2$ and transient for $d \ge 3$.

> [!NOTE]
>
> **Q. Consider a Markov chain with state space $\boldsymbol{S = \{0, 1, 2, 3, 4\}}$ and the following transition diagram properties:**
>
> - **State 0 goes to 1 with probability 1.**
> - **State 1 goes to 0 and 2 with probability 0.5 each.**
> - **State 2 goes to 1 and 3 with probability 0.5 each.**
> - **State 3 goes to 3 with probability 1 (absorbing state).**
> - **State 4 goes to 2 with probability 1.** *(Tut 3)*
>
> **1. Write down the transition matrix $\boldsymbol{P}$.**
>
> Row $i$ lists the moves out of $i$:
>
> $$
> P = \begin{pmatrix}0 & 1 & 0 & 0 & 0\\ 0.5 & 0 & 0.5 & 0 & 0\\ 0 & 0.5 & 0 & 0.5 & 0\\ 0 & 0 & 0 & 1 & 0\\ 0 & 0 & 1 & 0 & 0\end{pmatrix}
> $$
>
> **2. Identify all communication classes.**
>
> The transition diagram:
>
> <img src="assets/chap2-tut3five.svg" alt="transition diagram" />
>
> $$
> \begin{aligned}
> 0 \rightleftarrows 1 \rightleftarrows 2 &\implies \{0, 1, 2\} \text{ one class}\\
> 2 \to 3,\ 3 \not\to 2 &\implies \{3\} \text{ its own class}\\
> 4 \to 2,\ j \not\to 4 \ (j \ne 4) &\implies \{4\} \text{ its own class}
> \end{aligned}
> $$
>
> **3. Determine whether each class is recurrent or transient.**
>
> $$
> \begin{aligned}
> p_{33} = 1 &\implies \{3\} \text{ closed} \implies \text{recurrent} && \text{finite chain}\\
> 2 \to 3 &\implies \{0, 1, 2\} \text{ not closed} \implies \text{transient} && \text{finite chain}\\
> 4 \to 2 &\implies \{4\} \text{ not closed} \implies \text{transient} && \text{finite chain}
> \end{aligned}
> $$
>
> **4. Is the Markov chain irreducible? Explain.**
>
> ❌: there are three classes, e.g. 3 cannot reach 0.

> [!NOTE]
>
> **Q. (The gambling model)** *(Chen's slides)*
>
> **(a) Is the Markov chain in the gambling model irreducible?**
>
> ❌: three classes, $\{0\}$, $\{1, \dots, N - 1\}$ and $\{N\}$, e.g. 0 cannot reach 1.
>
> **(b) What about the Markov chain in the gambling model?** *(after "Are the states of a random walk recurrent or transient?")*
>
> The transition diagram:
>
> <img src="assets/chap2-gambling.svg" alt="transition diagram" />
>
> $$
> \begin{aligned}
> p_{00} = p_{NN} = 1 &\implies \{0\},\ \{N\} \text{ closed} \implies \text{recurrent} && \text{finite chain}\\
> i \rightleftarrows i + 1 \ (1 \le i \le N - 2) &\implies \{1, \dots, N - 1\} \text{ one class}\\
> 1 \to 0 &\implies \{1, \dots, N - 1\} \text{ not closed} \implies \text{transient} && \text{finite chain}
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. Consider a Markov chain on the infinite state space $\boldsymbol{S = \{0, 1, 2, \dots\}}$.**
>
> **From state $\boldsymbol{i}$, the chain moves to $\boldsymbol{i + 1}$ with probability $\boldsymbol{p_i}$ ($\boldsymbol{0 < p_i < 1}$) or resets to 0 with probability $\boldsymbol{1 - p_i}$: $\boldsymbol{P_{i,i+1} = p_i}$, $\boldsymbol{P_{i,0} = 1 - p_i}$.**
>
> **This chain models the length of a run of successes, where the probability of success may change as the run gets longer.** *(Tut 3)*
>
> **1. Show that this chain is irreducible.**
>
> Every state is reached from 0 along $0 \to 1 \to \cdots \to i$ and returns by a reset:
>
> $$
> P^{(i)}_{0i} = p_0p_1\cdots p_{i-1} > 0, \qquad p_{i,0} = 1 - p_i > 0 \implies i \leftrightarrow 0 \quad \forall i
> $$
>
> **2. Prove that the chain is recurrent if and only if $\boldsymbol{\lim_{n\to\infty}\prod_{k=0}^{n}p_k = 0}$.**
>
> From $X_0 = 0$, never returning to 0 means never resetting:
>
> $$
> \begin{aligned}
> 1 - f_0 &= P(\tau_0 = \infty \mid X_0 = 0)\\
> &= P(X_n = n\ \ \forall n \ge 1 \mid X_0 = 0) && \text{no reset}\\
> &= \lim_{N\to\infty}P(X_1 = 1, \dots, X_N = N \mid X_0 = 0) && \text{continuity}\\
> &= \lim_{N\to\infty}\prod_{k=0}^{N-1}p_k && \text{path}\\
> \implies \text{recurrent} &\iff f_0 = 1 \iff \lim_{n\to\infty}\prod_{k=0}^{n}p_k = 0 && \text{class property}
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. Consider a Markov chain with state space $\boldsymbol{E = \{0, 1, 2, 3, 4\}}$, initial distribution uniform over all states, and transition matrix $\boldsymbol{P =} \begin{pmatrix}\boldsymbol{\frac12} & \boldsymbol{\frac12} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0}\\ \boldsymbol{\frac14} & \boldsymbol{\frac12} & \boldsymbol{\frac14} & \boldsymbol{0} & \boldsymbol{0}\\ \boldsymbol{0} & \boldsymbol{\frac12} & \boldsymbol{\frac12} & \boldsymbol{0} & \boldsymbol{0}\\ \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{\frac12} & \boldsymbol{\frac12}\\ \boldsymbol{\frac12} & \boldsymbol{0} & \boldsymbol{\frac12} & \boldsymbol{0} & \boldsymbol{0}\end{pmatrix}$.** *(2025 midterm)*
>
> **(a) Compute $\boldsymbol{P(X_2 = 1)}$ under the uniform starting distribution.**
>
> With $\mu_0 = \frac15(1, 1, 1, 1, 1)$, $\mu_1 = \mu_0P$ is $\frac15$ times the column sums of $P$, and $P(X_2 = 1)$ is $\mu_1$ times column 1 of $P$:
>
> $$
> \begin{aligned}
> \mu_1 = \mu_0P &= \tfrac15(1, 1, 1, 1, 1)\begin{pmatrix}\frac12 & \frac12 & 0 & 0 & 0\\ \frac14 & \frac12 & \frac14 & 0 & 0\\ 0 & \frac12 & \frac12 & 0 & 0\\ 0 & 0 & 0 & \frac12 & \frac12\\ \frac12 & 0 & \frac12 & 0 & 0\end{pmatrix}\\
> &= \tfrac15\left(\tfrac54, \tfrac32, \tfrac54, \tfrac12, \tfrac12\right) = \left(\tfrac14, \tfrac{3}{10}, \tfrac14, \tfrac{1}{10}, \tfrac{1}{10}\right)\\
> P(X_2 = 1) = \mu_2(1) &= \left(\tfrac14, \tfrac{3}{10}, \tfrac14, \tfrac{1}{10}, \tfrac{1}{10}\right)\begin{pmatrix}\frac12\\ \frac12\\ \frac12\\ 0\\ 0\end{pmatrix} = \tfrac25
> \end{aligned}
> $$
>
> **(b) Compute $\boldsymbol{P(X_3 = 4, X_2 \ne 3 \mid X_1 = 1)}$.**
>
> Summing over $X_2 = k \ne 3$, where $p_{k4} = 0$:
>
> $$
> P(X_3 = 4, X_2 \ne 3 \mid X_1 = 1) = \sum_{k \ne 3}p_{1k}p_{k4} = 0
> $$
>
> **(c) Identify the communication classes of the chain. Then, starting from state 3, compute the limits $\boldsymbol{\lim_{n\to\infty}P^n_{3,4}}$ and $\boldsymbol{\lim_{n\to\infty}P^n_{3,3}}$. Justify your answer.**
>
> The transition diagram:
>
> <img src="assets/chap2-mid2025.svg" alt="transition diagram" />
>
> $$
> \begin{aligned}
> 0 \rightleftarrows 1 \rightleftarrows 2, \text{ no arrow out} &\implies \{0, 1, 2\} \text{ closed} \implies \text{recurrent} && \text{finite chain}\\
> 3 \to 4,\ 4 \not\to 3 &\implies \{3\} \text{ not closed} \implies \text{transient} && \text{finite chain}\\
> 4 \to 0, 2 &\implies \{4\} \text{ not closed} \implies \text{transient} && \text{finite chain}
> \end{aligned}
> $$
>
> A transient $j$ has $\lim_nP^{(n)}_{ij} = 0$, and 3, 4 are transient:
>
> $$
> \lim_{n\to\infty}P^{(n)}_{34} = \lim_{n\to\infty}P^{(n)}_{33} = 0
> $$

## 4. Limiting Probabilities

### 4.1 Stationary Distribution

- ==**Stationary distribution**== $\pi$: $X_0 \sim \pi$ gives $X_n \sim \pi$ for all $n$.

  $$
  \pi = \pi P, \qquad \sum_{j \in E}\pi_j = 1
  $$

- **Balance**: the flow into $j$ equals the flow out of $j$:

  $$
  \sum_{i \in E}\pi_ip_{ij} = \pi_j = \pi_j\sum_{k \in E}p_{jk}
  $$

> [!IMPORTANT]
>
> **Prove before solving $\boldsymbol{\pi = \pi P}$**: an answer that skips the justification loses points.
>
> - finite + irreducible $\implies$ positive recurrent $\implies$ $\pi$ exists and is unique
> - or: irreducible + a solution of $\pi = \pi P$ with $\sum_{j \in E}\pi_j = 1$, $\pi_j \ge 0$ $\implies$ positive recurrent

- **Solving**: an irreducible chain has at most one $\pi$.
  - drop one balance equation and add $\sum_{j \in E}\pi_j = 1$
  - for two states,

    $$
    \begin{pmatrix}1-a & a\\ b & 1-b\end{pmatrix} \implies \pi_0a = \pi_1b \implies \pi = \Big(\frac{b}{a+b}, \frac{a}{a+b}\Big)
    $$

- **Doubly stochastic** (the columns of a finite $P$ also sum to 1): the uniform $\pi$ is stationary, the only one if the chain is irreducible.
- ==**Ergodic theorem**==: for an irreducible chain with stationary $\pi$ and bounded $r$, with probability 1,

  $$
  \frac1n\sum_{k=1}^{n}r(X_k) \to \sum_{j \in E}\pi_jr(j)
  $$

  - $\pi_j$: the long-run fraction of time in $j$
  - $\sum_{j \in E}\pi_jr(j)$: the long-run average reward
  - $\pi_ip_{ij}$: the long-run fraction of steps $i \to j$

> [!NOTE]
>
> **Q. A two-state Markov chain (states 0 and 1) has the transition matrix $\boldsymbol{P =} \begin{pmatrix}\boldsymbol{1 - \alpha} & \boldsymbol{\alpha}\\ \boldsymbol{\beta} & \boldsymbol{1 - \beta}\end{pmatrix}$ where $\boldsymbol{0 < \alpha, \beta < 1}$.** *(Tut 4)*
>
> **1. Solve the stationary equations $\boldsymbol{\mu = \mu P}$ and $\boldsymbol{\mu_0 + \mu_1 = 1}$.**
>
> The chain is finite and irreducible ($0 \rightleftarrows 1$, as $0 < \alpha, \beta < 1$), hence positive recurrent: $\pi$ exists and is unique. With $\mu = \pi$, balance at 0 (the one at 1 is dropped), in terms of $\pi_0$:
>
> $$
> \begin{aligned}
> \pi_0 &= \pi_0(1 - \alpha) + \pi_1\beta \implies \pi_1 = \tfrac{\alpha}{\beta}\pi_0 && \text{balance at 0}\\
> \pi_0 + \pi_1 &= \pi_0\left(1 + \tfrac{\alpha}{\beta}\right) = 1 \implies \pi_0 = \frac{\beta}{\alpha + \beta}\\
> \mu = \pi &= \left(\frac{\beta}{\alpha + \beta}, \frac{\alpha}{\alpha + \beta}\right)
> \end{aligned}
> $$
>
> **2. Under what conditions for $\boldsymbol{\alpha}$ and $\boldsymbol{\beta}$ would this chain be doubly stochastic, and what would the resulting stationary distribution be?**
>
> The columns must also sum to 1. The chain stays finite and irreducible ($0 < \alpha = \beta < 1$), hence positive recurrent with a unique $\pi$, and the uniform $\pi$ solves $\pi = \pi P$:
>
> $$
> (1 - \alpha) + \beta = 1 \iff \alpha = \beta \implies \mu = \pi = \left(\tfrac12, \tfrac12\right)
> $$

### 4.2 Existence of Limiting Probabilities

- ==**Limiting probabilities**==: the limit exists and forgets the start,

  $$
  \lim_nP^{(n)}_{ij} = \pi_j \ \ \forall i \implies \pi = \pi P, \qquad P(X_n = j) \to \pi_j
  $$

- Three things prevent this:
  - **periodicity**, although $\pi = (\frac12, \frac12)$ is stationary:

    $$
    P = \begin{pmatrix}0 & 1\\ 1 & 0\end{pmatrix}, \qquad P^{2k} = I, \qquad P^{2k+1} = P
    $$

  - **two or more closed classes**: the limit depends on which class the chain falls into

  - **no positive recurrent state** (an infinite chain, null recurrent or transient): every limit is 0, not a distribution

### 4.3 Period

- ==**Period**==, a class property:

  $$
  d(i) = \gcd\{n \ge 1 : P^{(n)}_{ii} > 0\} = \gcd\{\text{lengths of loops through } i\}
  $$

  - no return, $P^{(n)}_{ii} = 0$ for all $n \ge 1$: $d(i) = \infty$ by convention
  - ==**aperiodic**==: $d(i) = 1$, e.g. a self-loop, or two loops of coprime lengths (2 and 3)
  - period $d$: the class splits into $d$ groups visited in a fixed cycle ($d = 2$: every step alternates between two sets of states)
    - conversely, $d$ groups in a fixed cycle only give $d \mid d(i)$, and a loop of length $d$ makes it $d(i) = d$
    - e.g. $0 \to 1 \to 2 \to 3 \to 0$ alternates between $\{0, 2\}$ and $\{1, 3\}$, but $d = 4$

> [!NOTE]
>
> **Q. Suppose $\boldsymbol{P =} \begin{pmatrix}\boldsymbol{0} & \boldsymbol{1} & \boldsymbol{0} & \boldsymbol{0}\\ \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{1} & \boldsymbol{0}\\ \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{1}\\ \boldsymbol{\frac12} & \boldsymbol{0} & \boldsymbol{\frac12} & \boldsymbol{0}\end{pmatrix}$. Determine the periods of all the states.** *(course notes)*
>
> Number the states 0–3. The transition diagram:
>
> <img src="assets/chap2-periods.svg" alt="transition diagram" />
>
> $$
> \begin{aligned}
> &0 \to 1 \to 2 \to 3 \to 0 \implies \text{one class} && \text{irreducible}\\
> &\text{loops through 2: } 2 \to 3 \to 2,\ 2 \to 3 \to 0 \to 1 \to 2 && \text{lengths 2 and 4}\\
> &\implies d(2) = \gcd(2, 4) = 2 && \text{lengths } 2a + 4b\\
> &\implies d(i) = 2 \ \text{ for all } i && \text{class property}
> \end{aligned}
> $$

### 4.4 Positive and Null Recurrence

- ==**Mean return time**== of a recurrent state $i$ in the closed class $C$ ($\pi^C$: the $\pi$ of $P_C$). Visits to $i$ are $m_i$ steps apart on average, so

  $$
  m_i = E[\tau_i \mid X_0 = i] = \sum_{k \ge 1}kf^{(k)}_{ii}, \qquad \pi^C_i = \frac{1}{m_i}
  $$

- ==**Positive recurrent**==: $m_i < \infty$. ==**Null recurrent**==: $m_i = \infty$. Both are class properties.
- **Transient $\boldsymbol{i}$**: $P(\tau_i = \infty \mid X_0 = i) = 1 - f_i > 0$, so $m_i = \infty$.

> [!NOTE]
>
> **Q. An irreducible Markov chain has a stationary distribution $\boldsymbol{\pi = (0.2, 0.5, 0.3)}$.** *(Tut 4)*
>
> **1. What is the long-run proportion of time spent in state 1?**
>
> With states 0, 1, 2, the ergodic theorem gives
>
> $$
> \pi_1 = 0.5
> $$
>
> **2. Calculate the expected return time $\boldsymbol{m_1}$ for state 1.**
>
> A stationary distribution exists, so the chain is positive recurrent and
>
> $$
> m_1 = \frac{1}{\pi_1} = \frac{1}{0.5} = 2
> $$

> [!NOTE]
>
> **Q. Consider a Reset-or-Increase Chain on $\boldsymbol{S = \{0, 1, 2, \dots\}}$ where for every $\boldsymbol{i \in S}$: $\boldsymbol{P_{i,0} = 0.5}$ and $\boldsymbol{P_{i,i+1} = 0.5}$.** *(Tut 4, course notes)*
>
> **1. Given $\boldsymbol{X_0 = 0}$, the first return time $\boldsymbol{\tau_{00}}$ follows a Geometric distribution with success probability $\boldsymbol{p = \frac12}$. Calculate the expected return time $\boldsymbol{m_0 = E[\tau_{00}]}$.**
>
> Since $\tau_{00} \sim \text{Geo}(\tfrac12)$,
>
> $$
> m_0 = E[\tau_{00}] = \frac1p = 2
> $$
>
> **2. Based on $\boldsymbol{m_0}$, is state 0 positive recurrent or null recurrent?**
>
> $$
> f_0 = P(\tau_{00} < \infty) = 1, \quad m_0 = 2 < \infty \implies \text{positive recurrent}
> $$

> [!NOTE]
>
> **Q. On $\boldsymbol{\{1, \dots, N\}}$, $\boldsymbol{N \ge 2}$, the chain stays at $\boldsymbol{i}$ with probability $\boldsymbol{\frac iN}$ and moves to $\boldsymbol{i + 1}$ with probability $\boldsymbol{\frac{N - i}{N}}$ for $\boldsymbol{1 \le i < N}$. From $\boldsymbol{N}$ it moves to $\boldsymbol{N - 1}$ with probability 1.** *(Quiz 2 Wednesday)*
>
> **(a) Determine the communication classes and which are closed.**
>
> The transition diagram:
>
> <img src="assets/chap2-chainN.svg" alt="transition diagram" />
>
> $$
> \begin{aligned}
> i \to i + 1,\ i + 1 \not\to i \ (i \le N - 2) &\implies \{1\}, \dots, \{N - 2\} \text{ not closed}\\
> N - 1 \rightleftarrows N, \text{ no arrow out} &\implies \{N - 1, N\} \text{ closed}
> \end{aligned}
> $$
> 
> **(b) Determine the period of every state.**
> 
> Each $i < N$ has a self-loop, and $N$ returns in 2 or 3 steps:
> 
> $$
> \begin{aligned}
> p_{ii} = \tfrac iN > 0 &\implies d(i) = 1, \quad i < N\\
> N \to N - 1 \to N,\ N \to N - 1 \to N - 1 \to N &\implies d(N) = \gcd(2, 3) = 1
> \end{aligned}
> $$
> 
> and all states are aperiodic.
> 
> **(c) Classify the states as transient or recurrent.**
> 
> By (a):
> 
> $$
> \begin{aligned}
> \{1\}, \dots, \{N - 2\} \text{ not closed} &\implies \text{transient} && \text{finite chain}\\
> \{N - 1, N\} \text{ closed} &\implies \text{positive recurrent} && \text{finite chain}
> \end{aligned}
> $$
> 
> **(d) Find the stationary distribution.**
> 
> One closed class $C = \{N - 1, N\}$, finite and irreducible, hence positive recurrent, the rest transient: $\pi$ exists, is unique, $\pi^C$ on $C$ and 0 on $T$. On $C$, two states with $a = p_{N-1,N} = \frac1N$, $b = p_{N,N-1} = 1$, $a + b = \frac{N + 1}{N}$:
> 
> $$
> \begin{aligned}
> \pi^C &= \Big(\frac{b}{a + b}, \frac{a}{a + b}\Big) = \Big(\frac{N}{N + 1}, \frac{1}{N + 1}\Big) && \text{2 states}\\
> \pi &= \Big(\underbrace{0, \dots, 0}_{N - 2}, \frac{N}{N + 1}, \frac{1}{N + 1}\Big)
> \end{aligned}
> $$

### 4.5 Basic Limit Theorem

- ==**Basic Limit Theorem**== (irreducible and aperiodic), one of two cases:

  $$
  \lim_nP^{(n)}_{ij} = \begin{cases}\pi_j = \dfrac{1}{m_j} > 0 & \text{positive recurrent } (\pi \text{ unique})\\[1mm] 0 & \text{null recurrent or transient (no } \pi)\end{cases}
  $$

- ==**Ergodic**== chain: irreducible, aperiodic and positive recurrent, so $\lim_nP^{(n)}_{ij} = \pi_j$.
  - finite, irreducible and aperiodic $\implies$ ergodic

- **Periodic positive recurrent $\boldsymbol{j}$**, period $d \ge 2$: returns only at multiples of $d$, so $P^{(n)}_{jj}$ has no limit, but

  $$
  P^{(nd)}_{jj} \to \frac{d}{m_j} = d\pi_j
  $$

- **Which case**, finite chains first (nearly every question is finite): the chain leaves the transient states for good, falls into a closed class $C$, and then runs as the irreducible chain $P_C$:
  - transient $j$: finitely many visits $\implies$ $\pi_j = 0$, $P^{(n)}_{ij} \to 0$
  - inside $C$: the Basic Limit Theorem for $P_C$ $\implies$ $P^{(n)}_{ij} \to \pi^C_j$ when $C$ is aperiodic
  - several closed classes: first the class, w.p. $P(\text{absorbed in } C \mid X_0 = i)$, then the theorem inside it $\implies$ the product of the two
  - periodic $C$: returns to $j$ only at multiples of $d$ $\implies$ no limit inside $C$, nor from a transient $i$ that enters $C$ at a fixed phase
    - fixed phase: from the entry on, the group of $C$ the chain is in at time $n$ is set by $n \bmod d$ ($d = 2$: a fixed parity)
  - infinite irreducible chain: the theorem itself, positive recurrent or not

> [!NOTE]
>
> **Q. Find the limiting probabilities in weather forecasting problem.**
>
> **Two states "raining" and "not raining" and $\boldsymbol{P =} \begin{pmatrix}\boldsymbol{\alpha} & \boldsymbol{1-\alpha}\\ \boldsymbol{\beta} & \boldsymbol{1-\beta}\end{pmatrix}$, where $\boldsymbol{\alpha, \beta \in (0, 1)}$.**
>
> **Clearly, the chain is irreducible and aperiodic (why?)** *(slide example)*
>
> $$
> \begin{aligned}
> p_{01} = 1 - \alpha > 0,\ p_{10} = \beta > 0 &\implies \text{irreducible}\\
> p_{00} = \alpha > 0 &\implies \text{aperiodic}\\
> \text{finite, irreducible, aperiodic} &\implies \lim_{n\to\infty}P^{(n)}_{ij} = \pi_j \ \text{ for every } i
> \end{aligned}
> $$
>
> Two states with $a = p_{01} = 1 - \alpha$, $b = p_{10} = \beta$:
>
> $$
> (\pi_0, \pi_1) = \Big(\frac{b}{a + b}, \frac{a}{a + b}\Big) = \left(\frac{\beta}{1 - \alpha + \beta}, \frac{1 - \alpha}{1 - \alpha + \beta}\right)
> $$
>
> With $\alpha = 0.7$, $\beta = 0.4$ (the four-day example, where both rows of $P^4$ are already close):
>
> $$
> (\pi_0, \pi_1) = \Big(\frac{0.4}{0.7}, \frac{0.3}{0.7}\Big) = \Big(\frac47, \frac37\Big) \approx (0.5714, 0.4286)
> $$

> [!NOTE]
>
> **Q. Find the limiting probabilities.**
>
> **There are three states "0 = cheerful", "1 = so-so", and "2 = glum", and $\boldsymbol{P =} \begin{pmatrix}\boldsymbol{0.5} & \boldsymbol{0.4} & \boldsymbol{0.1}\\ \boldsymbol{0.3} & \boldsymbol{0.4} & \boldsymbol{0.3}\\ \boldsymbol{0.2} & \boldsymbol{0.3} & \boldsymbol{0.5}\end{pmatrix}$.**
>
> **In the long run, what proportion of time is the process in each of the three states?** *(slide example, Chen's slides)*
>
> All $p_{ij} > 0$, so the finite chain is irreducible, hence positive recurrent, and aperiodic: $\lim_{n\to\infty}P^{(n)}_{ij} = \pi_j$, the long-run proportions. Balance at 0 and 2 (the one at 1 is dropped), in terms of $\pi_1$:
>
> $$
> \begin{aligned}
> \pi_0 &= 0.5\pi_0 + 0.3\pi_1 + 0.2\pi_2 \implies 5\pi_0 - 2\pi_2 = 3\pi_1 && \text{balance at 0}\\
> \pi_2 &= 0.1\pi_0 + 0.3\pi_1 + 0.5\pi_2 \implies -\pi_0 + 5\pi_2 = 3\pi_1 && \text{balance at 2}\\
> \begin{pmatrix}\pi_0\\ \pi_2\end{pmatrix} &= \begin{pmatrix}5 & -2\\ -1 & 5\end{pmatrix}^{-1}\begin{pmatrix}3\\ 3\end{pmatrix}\pi_1\\
> &= \frac{1}{25 - 2}\begin{pmatrix}5 & 2\\ 1 & 5\end{pmatrix}\begin{pmatrix}3\\ 3\end{pmatrix}\pi_1 && \text{adjugate formula}\\
> &= \frac{1}{23}\begin{pmatrix}21\\ 18\end{pmatrix}\pi_1\\
> \pi_0 + \pi_1 + \pi_2 &= \pi_1\left(\tfrac{21}{23} + 1 + \tfrac{18}{23}\right) = 1 \implies \pi_1 = \tfrac{23}{62}\\
> (\pi_0, \pi_1, \pi_2) &= \left(\tfrac{21}{62}, \tfrac{23}{62}, \tfrac{18}{62}\right)
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. (A Model of Class Mobility) A problem of interest to sociologists is to determine the proportion of society that has an upper- or lower-class occupation.**
>
> **One possible mathematical model would be to assume that transitions between social classes of the successive generations in a family can be regarded as transitions of a Markov chain. That is, we assume that the occupation of a child depends only on his or her parent's occupation.**
>
> **Let us suppose that such a model is appropriate and that the transition probability matrix is given by $\boldsymbol{P =} \begin{pmatrix}\boldsymbol{0.45} & \boldsymbol{0.48} & \boldsymbol{0.07}\\ \boldsymbol{0.05} & \boldsymbol{0.70} & \boldsymbol{0.25}\\ \boldsymbol{0.01} & \boldsymbol{0.50} & \boldsymbol{0.49}\end{pmatrix}$.**
>
> **That is, for instance, we suppose that the child of a middle-class worker will attain an upper-, middle-, or lower-class occupation with respective probabilities 0.05, 0.70, 0.25.** *(course notes)*
>
> Number the upper, middle and lower class 0, 1, 2.
>
> All $p_{ij} > 0$, so the finite chain is irreducible, hence positive recurrent, and aperiodic: $\lim_{n\to\infty}P^{(n)}_{ij} = \pi_j$, the long-run proportions. Balance at 0 and 2 (the one at 1 is dropped), in terms of $\pi_0$:
>
> $$
> \begin{aligned}
> \pi_0 &= 0.45\pi_0 + 0.05\pi_1 + 0.01\pi_2 \implies 5\pi_1 + \pi_2 = 55\pi_0 && \text{balance at 0}\\
> \pi_2 &= 0.07\pi_0 + 0.25\pi_1 + 0.49\pi_2 \implies -25\pi_1 + 51\pi_2 = 7\pi_0 && \text{balance at 2}\\
> \begin{pmatrix}\pi_1\\ \pi_2\end{pmatrix} &= \begin{pmatrix}5 & 1\\ -25 & 51\end{pmatrix}^{-1}\begin{pmatrix}55\\ 7\end{pmatrix}\pi_0\\
> &= \frac{1}{255 + 25}\begin{pmatrix}51 & -1\\ 25 & 5\end{pmatrix}\begin{pmatrix}55\\ 7\end{pmatrix}\pi_0 && \text{adjugate formula}\\
> &= \frac{1}{280}\begin{pmatrix}2798\\ 1410\end{pmatrix}\pi_0\\
> \pi_0 + \pi_1 + \pi_2 &= \pi_0 \cdot \tfrac{280 + 2798 + 1410}{280} = \tfrac{4488}{280}\pi_0 = 1 \implies \pi_0 = \tfrac{35}{561}\\
> (\pi_0, \pi_1, \pi_2) &= \left(\tfrac{35}{561}, \tfrac{1399}{2244}, \tfrac{235}{748}\right) \approx (0.062,\ 0.623,\ 0.314)
> \end{aligned}
> $$
>
> The course notes round $\pi_0$ to 0.07, but it is $\frac{35}{561} \approx 0.062$.

> [!NOTE]
>
> **Q. Consider a two-state Markov chain with transition matrix $\boldsymbol{P =} \begin{pmatrix}\boldsymbol{0} & \boldsymbol{1}\\ \boldsymbol{1} & \boldsymbol{0}\end{pmatrix}$.** *(Tut 4)*
>
> **1. Identify the communication class and determine if the chain is irreducible.**
>
> ✅ $0 \to 1 \to 0$, so there is one class, $\{0, 1\}$.
>
> **2. Use the fact that the state space is finite to determine if the states are positive recurrent or null recurrent.**
>
> $$
> \text{finite, irreducible} \implies \text{positive recurrent}
> $$
>
> **3. Verify your answer by calculating the expected return time $\boldsymbol{m_0}$ to state 0.**
>
> The chain goes $0 \to 1 \to 0$ surely, so
>
> $$
> \tau_0 = 2 \ \text{ given } X_0 = 0 \implies m_0 = E[\tau_0 \mid X_0 = 0] = 2 < \infty
> $$

> [!NOTE]
>
> **Q. Consider a Markov chain on the state space $\boldsymbol{S = \{1, 2, 3\}}$ with transition probability matrix $\boldsymbol{P =} \begin{pmatrix}\boldsymbol{0} & \boldsymbol{0} & \boldsymbol{1}\\ \boldsymbol{1} & \boldsymbol{0} & \boldsymbol{0}\\ \boldsymbol{\frac12} & \boldsymbol{\frac12} & \boldsymbol{0}\end{pmatrix}$.** *(HW2)*
>
> **(a) Is this Markov chain irreducible? Justify your answer.**
>
> ✅ the cycle $1 \to 3 \to 2 \to 1$ passes through every state.
>
> **(b) Find the period of each state.**
>
> $$
> \begin{aligned}
> 1 \to 3 \to 1,\ 1 \to 3 \to 2 \to 1 &\implies d(1) = \gcd(2, 3) = 1 && \text{loop lengths } 2, 3\\
> &\implies d(i) = 1 \ \text{ for all } i && \text{class property}
> \end{aligned}
> $$
>
> **(c) Does this Markov chain possess a limiting distribution? Justify your answer. If your answer is affirmative, find the limiting distribution.**
>
> ✅ the chain is finite and irreducible, hence positive recurrent, and aperiodic, so by the basic limit theorem $\lim_n P^{(n)}_{ij} = \pi_j$ for every $i$.
>
> Balance at 3 and 2 (the one at 1 is dropped), in terms of $\pi_1$:
>
> $$
> \begin{aligned}
> \pi_3 &= \pi_1 && \text{balance at 3}\\
> \pi_2 &= \tfrac12\pi_3 = \tfrac12\pi_1 && \text{balance at 2}\\
> \pi_1 + \pi_2 + \pi_3 &= \pi_1\left(1 + \tfrac12 + 1\right) = 1 \implies \pi_1 = \tfrac25\\
> \pi &= \left(\tfrac25, \tfrac15, \tfrac25\right)
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. Suppose that $\boldsymbol{P}$ is the transition probability matrix of an irreducible finite Markov chain. Define $\boldsymbol{Q = \frac{I + P}{2}}$, where $\boldsymbol{I}$ is the identity matrix.** *(HW2, Quiz 2 Wednesday)*
>
> **(a) Show that $\boldsymbol{Q}$ is also a transition probability matrix.**
>
> $$
> \begin{aligned}
> Q_{ij} &= \tfrac12\left(\mathbf 1\{i=j\} + p_{ij}\right) \ge 0\\
> \textstyle\sum_{j \in E}Q_{ij} &= \tfrac12(1 + 1) = 1
> \end{aligned}
> $$
>
> **(b) Show that the Markov chains with transition matrices $\boldsymbol{P}$ and $\boldsymbol{Q}$ have the same stationary distribution.**
>
> Since $\pi Q = \frac12(\pi + \pi P)$,
>
> $$
> \pi Q = \pi \iff \pi P = \pi
> $$
>
> Both chains are finite and irreducible ($Q_{ij} \ge \frac12p_{ij}$), hence positive recurrent, so this $\pi$ is the unique stationary distribution of each.
>
> **(c) Briefly describe how the two chains based on $\boldsymbol{P}$ and $\boldsymbol{Q}$ are related.**
>
> $$
> Q = \tfrac12 I + \tfrac12 P
> $$
>
> The $Q$-chain is the lazy $P$-chain: at each step it stays put w.p. $\frac12$, else it makes a $P$-move.
>
> It follows the same path, with the same classes and $\pi$, but slower: each $P$-move takes a $\text{Geo}(\frac12)$ number of $Q$-steps, with mean 2.
>
> **(d) What effect does replacing $\boldsymbol{P}$ by $\boldsymbol{Q}$ have on the periodicity of the chain? Explain.**
>
> $$
> Q_{ii} \ge \tfrac12 > 0 \implies d = 1
> $$
>
> even if $P$ is periodic.
>
> The $Q$-chain is then finite, irreducible and aperiodic, so
>
> $$
> \lim_n Q^{(n)}_{ij} = \pi_j
> $$

> [!NOTE]
>
> **Q. Consider a discrete time Markov chain (DTMC) $\boldsymbol{\{X_n, n \ge 0\}}$ on the state space $\boldsymbol{E = \{0, 1, 2\}}$ with transition probability matrix given by $\boldsymbol{P =} \begin{pmatrix}\boldsymbol{0} & \boldsymbol{1} & \boldsymbol{0}\\ \boldsymbol{\frac12} & \boldsymbol{0} & \boldsymbol{\frac12}\\ \boldsymbol{\frac13} & \boldsymbol{\frac13} & \boldsymbol{\frac13}\end{pmatrix}$.**
>
> **Assume that the (initial) distribution of $\boldsymbol{X_0}$ is the uniform distribution on $\boldsymbol{E}$.** *(2022 midterm)*
>
> **(a) Calculate $\boldsymbol{P(X_2 = 2)}$.**
>
> With $\mu_0 = \frac13(1, 1, 1)$, $\mu_1 = \mu_0P$ is $\frac13$ times the column sums of $P$, and $P(X_2 = 2)$ is $\mu_1$ times column 2 of $P$:
>
> $$
> \begin{aligned}
> \mu_1 = \mu_0P &= \tfrac13(1, 1, 1)\begin{pmatrix}0 & 1 & 0\\ \frac12 & 0 & \frac12\\ \frac13 & \frac13 & \frac13\end{pmatrix} = \tfrac13\left(\tfrac56, \tfrac43, \tfrac56\right) = \left(\tfrac{5}{18}, \tfrac49, \tfrac{5}{18}\right)\\
> P(X_2 = 2) = \mu_2(2) &= \left(\tfrac{5}{18}, \tfrac49, \tfrac{5}{18}\right)\begin{pmatrix}0\\ \frac12\\ \frac13\end{pmatrix} = \tfrac{17}{54}
> \end{aligned}
> $$
>
> **(b) Calculate $\boldsymbol{P(X_4 = 2, X_3 \ne 0 \mid X_1 = 1)}$.**
>
> Row 1 of $P^{(2)}$ is row 1 of $P$ times $P$:
>
> $$
> \begin{aligned}
> P(X_4 = 2, X_3 \ne 0 \mid X_1 = 1) &= \sum_{k=1}^{2}P^{(2)}_{1k}\,p_{k2} && \text{Markov property}\\
> P^{(2)}_{1\cdot} &= \left(\tfrac12, 0, \tfrac12\right)\begin{pmatrix}0 & 1 & 0\\ \frac12 & 0 & \frac12\\ \frac13 & \frac13 & \frac13\end{pmatrix} = \left(\tfrac16, \tfrac23, \tfrac16\right)\\
> \sum_{k=1}^{2}P^{(2)}_{1k}\,p_{k2} &= \big(P^{(2)}_{11}, P^{(2)}_{12}\big)\begin{pmatrix}p_{12}\\ p_{22}\end{pmatrix} = \left(\tfrac23, \tfrac16\right)\begin{pmatrix}\frac12\\ \frac13\end{pmatrix} = \tfrac{7}{18}
> \end{aligned}
> $$
>
> **(c) Is there a limiting distribution for this DTMC? Prove your claims.**
>
> ✅ the chain is finite and irreducible ($0 \to 1 \to 2 \to 0$), hence positive recurrent, and aperiodic ($p_{22} > 0$), so by the basic limit theorem $\lim_{n\to\infty}P^{(n)}_{ij} = \pi_j$ for every $i$.
>
> Balance at 2 and 0 (the one at 1 is dropped), in terms of $\pi_1$:
>
> $$
> \begin{aligned}
> \pi_2 &= \tfrac12\pi_1 + \tfrac13\pi_2 \implies \pi_2 = \tfrac34\pi_1 && \text{balance at 2}\\
> \pi_0 &= \tfrac12\pi_1 + \tfrac13\pi_2 = \tfrac12\pi_1 + \tfrac14\pi_1 = \tfrac34\pi_1 && \text{balance at 0}\\
> \pi_0 + \pi_1 + \pi_2 &= \pi_1\left(\tfrac34 + 1 + \tfrac34\right) = 1 \implies \pi_1 = \tfrac25\\
> \pi &= \left(\tfrac{3}{10}, \tfrac25, \tfrac{3}{10}\right) = \lim_n P^{(n)}_{i\cdot}
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. A Markov chain $\boldsymbol{\{X_n, n \ge 0\}}$ with states 0, 1, 2 has the transition probability matrix $\boldsymbol{P =} \begin{pmatrix}\boldsymbol{\frac12} & \boldsymbol{\frac13} & \boldsymbol{\frac16}\\ \boldsymbol{0} & \boldsymbol{\frac13} & \boldsymbol{\frac23}\\ \boldsymbol{\frac12} & \boldsymbol{0} & \boldsymbol{\frac12}\end{pmatrix}$.** *(2023 midterm, Quiz 2 Thursday)*
>
> **(a) Find $\boldsymbol{P(X_2 = 2, X_1 = 1 \mid X_0 = 0)}$ and $\boldsymbol{P(X_2 = 1 \mid X_0 = 0)}$.**
>
> The first is the path $0 \to 1 \to 2$, and the second is row 0 of $P$ times column 1 of $P$:
>
> $$
> \begin{aligned}
> P(X_2 = 2, X_1 = 1 \mid X_0 = 0) &= p_{01}p_{12} = \tfrac13 \cdot \tfrac23 = \tfrac29\\
> P(X_2 = 1 \mid X_0 = 0) = P^{(2)}_{01} &= \left(\tfrac12, \tfrac13, \tfrac16\right)\begin{pmatrix}\frac13\\ \frac13\\ 0\end{pmatrix} = \tfrac{5}{18}
> \end{aligned}
> $$
>
> **(b) If $\boldsymbol{P(X_0 = 0) = P(X_0 = 1) = \frac14}$, find $\boldsymbol{E[X_2]}$.**
>
> With $\mu_0 = \left(\frac14, \frac14, \frac12\right)$ and the state values $g = (0, 1, 2)^\top$, $E[X_2] = \mu_2g$, $\mu_2 = \mu_0P^2$:
>
> $$
> \begin{aligned}
> \mu_1 = \mu_0P &= \left(\tfrac14, \tfrac14, \tfrac12\right)\begin{pmatrix}\frac12 & \frac13 & \frac16\\ 0 & \frac13 & \frac23\\ \frac12 & 0 & \frac12\end{pmatrix} = \left(\tfrac38, \tfrac16, \tfrac{11}{24}\right)\\
> \mu_2 = \mu_1P &= \left(\tfrac38, \tfrac16, \tfrac{11}{24}\right)\begin{pmatrix}\frac12 & \frac13 & \frac16\\ 0 & \frac13 & \frac23\\ \frac12 & 0 & \frac12\end{pmatrix} = \left(\tfrac{5}{12}, \tfrac{13}{72}, \tfrac{29}{72}\right)\\
> E[X_2] = \mu_2g &= \left(\tfrac{5}{12}, \tfrac{13}{72}, \tfrac{29}{72}\right)\begin{pmatrix}0\\ 1\\ 2\end{pmatrix} = \tfrac{71}{72}
> \end{aligned}
> $$
>
> **(c) Is this Markov chain irreducible? Why?**
>
> ✅ $0 \to 1 \to 2 \to 0$, so all states communicate.
>
> **(d) In the long run, what proportion of time is the process in each of the three states?**
>
> By (c) the finite chain is irreducible, hence positive recurrent: $\pi$ exists, is unique, and gives the proportions by the ergodic theorem. Balance at 0 and 1 (the one at 2 is dropped), in terms of $\pi_0$:
>
> $$
> \begin{aligned}
> \pi_0 &= \tfrac12\pi_0 + \tfrac12\pi_2 \implies \pi_2 = \pi_0 && \text{balance at 0}\\
> \pi_1 &= \tfrac13\pi_0 + \tfrac13\pi_1 \implies \pi_1 = \tfrac12\pi_0 && \text{balance at 1}\\
> \pi_0 + \pi_1 + \pi_2 &= \pi_0\left(1 + \tfrac12 + 1\right) = 1 \implies \pi_0 = \tfrac25\\
> \pi &= \left(\tfrac25, \tfrac15, \tfrac25\right)
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. Consider a discrete-time Markov chain $\boldsymbol{X = \{X_n : n = 0, 1, 2, \dots\}}$ with state space $\boldsymbol{S = \{0, 1, 2\}}$ and transition matrix given by $\boldsymbol{P =} \begin{pmatrix}\boldsymbol{0} & \boldsymbol{\frac13} & \boldsymbol{\frac23}\\ \boldsymbol{\frac23} & \boldsymbol{\frac13} & \boldsymbol{0}\\ \boldsymbol{0} & \boldsymbol{1} & \boldsymbol{0}\end{pmatrix}$.** *(Spring 2020 final)*
>
> **(a) Draw the transition diagram. For each state, determine whether it is transient, null recurrent, or positive recurrent.**
>
> <img src="assets/chap2-spring2020.svg" alt="transition diagram" />
>
> $$
> \begin{aligned}
> 0 \to 2 \to 1 \to 0 &\implies \{0, 1, 2\} \text{ one class} && \text{irreducible}\\
> &\implies \text{closed} \implies \text{all states positive recurrent} && \text{finite chain}
> \end{aligned}
> $$
>
> **(b) Suppose the initial distribution is given by $\boldsymbol{P(X_0 = 0) = P(X_0 = 1) = \frac12}$. Find the distribution of $\boldsymbol{X_2}$.**
>
> With $\mu_0 = \left(\frac12, \frac12, 0\right)$, $\mu_2 = \mu_0P^2$:
>
> $$
> \begin{aligned}
> \mu_1 = \mu_0P &= \left(\tfrac12, \tfrac12, 0\right)\begin{pmatrix}0 & \frac13 & \frac23\\ \frac23 & \frac13 & 0\\ 0 & 1 & 0\end{pmatrix} = \left(\tfrac13, \tfrac13, \tfrac13\right)\\
> \mu_2 = \mu_1P &= \left(\tfrac13, \tfrac13, \tfrac13\right)\begin{pmatrix}0 & \frac13 & \frac23\\ \frac23 & \frac13 & 0\\ 0 & 1 & 0\end{pmatrix} = \left(\tfrac29, \tfrac59, \tfrac29\right)
> \end{aligned}
> $$
>
> **(c) Show that all states of this Markov chain communicate with each other.**
>
> A cycle through all states:
>
> $$
> 0 \xrightarrow{\frac23} 2 \xrightarrow{1} 1 \xrightarrow{\frac23} 0
> $$
>
> **(d) Suppose the process is now in state 2. Find the expected number of transitions until the process is in state 2 again.**
>
> The finite chain is irreducible by (c), so positive recurrent with $m_2 = \frac{1}{\pi_2}$. Balance at 0 and 2 (the one at 1 is dropped), in terms of $\pi_1$:
>
> $$
> \begin{aligned}
> \pi_0 &= \tfrac23\pi_1 && \text{balance at 0}\\
> \pi_2 &= \tfrac23\pi_0 = \tfrac49\pi_1 && \text{balance at 2}\\
> \pi_0 + \pi_1 + \pi_2 &= \pi_1\left(\tfrac23 + 1 + \tfrac49\right) = 1 \implies \pi_1 = \tfrac{9}{19}\\
> \pi &= \left(\tfrac{6}{19}, \tfrac{9}{19}, \tfrac{4}{19}\right)\\
> m_2 &= \frac{1}{\pi_2} = \frac{19}{4}
> \end{aligned}
> $$
>
> **(e) Find $\boldsymbol{P(X_3 = 2, X_2 \ne 0, X_1 \ne 0 \mid X_0 = 1)}$.**
>
> Only state 0 has an arrow to 2 ($p_{12} = p_{22} = 0$), and $X_2 \ne 0$, so
>
> $$
> P(X_3 = 2, X_2 \ne 0, X_1 \ne 0 \mid X_0 = 1) = 0
> $$

> [!NOTE]
>
> **Q. Consider a call center modeled as a DTMC on states $\boldsymbol{S = \{1, 2, 3\}}$ representing customer loyalty tiers (Casual, Regular, Loyal).**
>
> **The transition matrix is $\boldsymbol{P =} \begin{pmatrix}\boldsymbol{0.7} & \boldsymbol{0.2} & \boldsymbol{0.1}\\ \boldsymbol{0.2} & \boldsymbol{0.6} & \boldsymbol{0.2}\\ \boldsymbol{0.1} & \boldsymbol{0.4} & \boldsymbol{0.5}\end{pmatrix}$.** *(Tut 4)*
>
> **1. Show that this chain is irreducible.**
>
> The transition diagram:
>
> <img src="assets/chap2-callcenter.svg" alt="transition diagram" />
>
> $$
> p_{ij} > 0 \ \text{ for all } i \ne j \implies i \to j \text{ in one step} \implies \text{one class}
> $$
>
> **2. Based on the properties of finite irreducible chains, classify the states as positive recurrent, null recurrent, or transient.**
>
> $$
> \text{finite, irreducible} \implies \text{all positive recurrent}
> $$
> 
> **3. Check if the matrix is symmetric ($\boldsymbol{P_{ij} = P_{ji}}$). If so, determine the stationary distribution $\boldsymbol{\pi}$ using the property of symmetric (doubly stochastic) matrices.**
> 
> ❌ $p_{23} = 0.2 \ne 0.4 = p_{32}$.
> 
> The column sums are $1.0, 1.2, 0.8$, so $P$ is not doubly stochastic and $\pi$ is not uniform. By 1 and 2 the chain is irreducible and positive recurrent, so $\pi$ exists and is unique. Balance at 1 and 3 (the one at 2 is dropped), in terms of $\pi_1$:
> 
> $$
> \begin{aligned}
> \pi_1 &= 0.7\pi_1 + 0.2\pi_2 + 0.1\pi_3 \implies 2\pi_2 + \pi_3 = 3\pi_1 && \text{balance at 1}\\
> \pi_3 &= 0.1\pi_1 + 0.2\pi_2 + 0.5\pi_3 \implies -2\pi_2 + 5\pi_3 = \pi_1 && \text{balance at 3}\\
> \begin{pmatrix}\pi_2\\ \pi_3\end{pmatrix} &= \begin{pmatrix}2 & 1\\ -2 & 5\end{pmatrix}^{-1}\begin{pmatrix}3\\ 1\end{pmatrix}\pi_1\\
> &= \frac{1}{10 + 2}\begin{pmatrix}5 & -1\\ 2 & 2\end{pmatrix}\begin{pmatrix}3\\ 1\end{pmatrix}\pi_1 && \text{adjugate formula}\\
> &= \frac{1}{12}\begin{pmatrix}14\\ 8\end{pmatrix}\pi_1 = \begin{pmatrix}\frac76\\ \frac23\end{pmatrix}\pi_1\\
> \pi_1 + \pi_2 + \pi_3 &= \pi_1\left(1 + \tfrac76 + \tfrac23\right) = 1 \implies \pi_1 = \tfrac{6}{17}\\
> \pi &= \left(\tfrac{6}{17}, \tfrac{7}{17}, \tfrac{4}{17}\right)
> \end{aligned}
> $$
> 
> **4. What is the long-run proportion of customers in the "Regular" tier (state 2), and does this value depend on whether a customer started as "Casual" or "Loyal"?**
> 
> $$
> \pi_2 = \frac{7}{17} \approx 0.41
> $$
> 
> ❌ the chain is irreducible and positive recurrent, so the long-run proportions do not depend on $X_0$.

> [!NOTE]
>
> **Q. Let $\boldsymbol{Z_0, Z_1, Z_2, \dots}$ be independent, identically distributed random variables with common p.m.f.: $\boldsymbol{p_0 = 0.1}$, $\boldsymbol{p_1 = 0.3}$, $\boldsymbol{p_2 = 0.2}$, $\boldsymbol{p_3 = 0.4}$. For $\boldsymbol{n \ge 0}$, define $\boldsymbol{X_n = \min(Z_0, Z_1, \dots, Z_n)}$.** *(2024 midterm, Fall 2022 final)*
>
> **(a) Give the transition matrix $\boldsymbol{P}$ of the Markov chain $\boldsymbol{(X_n)}$.**
>
> With $Z_{n+1}$ i.i.d. and independent of $X_0, \dots, X_n$:
>
> $$
> \begin{aligned}
> X_{n+1} &= \min(X_n, Z_{n+1})\\
> \implies p_{ij} &= \begin{cases} p_j, & j < i\\ P(Z \ge i), & j = i\\ 0, & j > i\end{cases}\\
> P(Z \ge 1) &= 0.9, \quad P(Z \ge 2) = 0.6, \quad P(Z \ge 3) = 0.4\\
> P &= \begin{pmatrix}1 & 0 & 0 & 0\\ 0.1 & 0.9 & 0 & 0\\ 0.1 & 0.3 & 0.6 & 0\\ 0.1 & 0.3 & 0.2 & 0.4\end{pmatrix}
> \end{aligned}
> $$
>
> **(b) Calculate $\boldsymbol{P(X_3 = 2, X_2 = 1, X_1 = 2 \mid X_0 = 3)}$.**
>
> Along the path $3 \to 2 \to 1 \to 2$, where $p_{12} = 0$ (the chain never moves up):
>
> $$
> P(X_3 = 2, X_2 = 1, X_1 = 2 \mid X_0 = 3) = p_{32}p_{21}p_{12} = 0
> $$
>
> **(c) Calculate $\boldsymbol{P(X_3 = 0, X_2 = 1, X_1 = 2 \mid X_0 = 3)}$.**
>
> Along the path $3 \to 2 \to 1 \to 0$:
>
> $$
> P(X_3 = 0, X_2 = 1, X_1 = 2 \mid X_0 = 3) = p_{32}p_{21}p_{10} = 0.2 \cdot 0.3 \cdot 0.1 = 0.006
> $$
>
> **(d) Find the communication classes of the chain.**
>
> The chain never moves up:
>
> $$
> p_{ij} = 0 \ (j > i) \implies \text{no two states communicate} \implies \{0\}, \{1\}, \{2\}, \{3\}
> $$
>
> **(e) Find the recurrent and transient states of the chain.**
>
> $$
> \begin{aligned}
> p_{00} = 1 &\implies \{0\} \text{ closed} \implies \text{positive recurrent} && \text{finite chain}\\
> p_{i0} = 0.1 > 0 \ (i = 1, 2, 3) &\implies \{1\}, \{2\}, \{3\} \text{ not closed} \implies \text{transient} && \text{finite chain}
> \end{aligned}
> $$
>
> The Fall 2022 grading criteria say 0 transient and 1, 2, 3 recurrent, the reverse of the official worked solution.
>
> **(f) What are the periods of the states?**
>
> $$
> p_{ii} > 0 \ \text{ for all } i \implies d(i) = 1 \ \text{ for all } i
> $$
>
> **(g) Does the chain have a stationary (invariant) distribution?**
>
> ✅ unique: the finite chain has one closed class $\{0\}$, positive recurrent, and the rest transient by (e). Balance at 3, 2 and 1 (the one at 0 is dropped):
>
> $$
> \begin{aligned}
> \pi_3 &= 0.4\pi_3 \implies \pi_3 = 0 && \text{balance at 3}\\
> \pi_2 &= 0.6\pi_2 + 0.2\pi_3 \implies \pi_2 = 0 && \text{balance at 2}\\
> \pi_1 &= 0.9\pi_1 + 0.3\pi_2 + 0.3\pi_3 \implies \pi_1 = 0 && \text{balance at 1}\\
> \pi_0 + \pi_1 + \pi_2 + \pi_3 &= \pi_0 = 1\\
> \pi &= (1, 0, 0, 0)
> \end{aligned}
> $$
>
> **(h) Find the limiting probabilities of the chain (if any).**
>
> One closed class $\{0\}$, aperiodic by (f), the rest transient, with $\pi$ from (g):
>
> $$
> \lim_nP^{(n)}_{ij} = \pi_j \ \text{ for every } i \implies \lim_nP^{(n)}_{i\cdot} = (1, 0, 0, 0)
> $$

> [!NOTE]
>
> **Q. Joe, together with $\boldsymbol{N}$ friends, will play the game pass the parcel on Saturday. In the game, they all sit face to face in a circle, and are marked clockwise as $\boldsymbol{0, 1, \dots, N}$ (where Joe is marked as 0).**
>
> **And for each step, each kid who has the parcel will give it to the kid on the right with the same probability $\boldsymbol{p}$, and give it to the kid on the left with the same probability $\boldsymbol{1 - p}$.**
>
> **Let $\boldsymbol{X_n}$ be the state in which the parcel is at the step $\boldsymbol{n}$.** *(Fall 2022 makeup final)*
>
> **(a) Write down the transition matrix.**
>
> Taking the kid on the right to be the next label up and $0 < p < 1$, $P$ is $(N + 1) \times (N + 1)$ on the states $0, \dots, N$, with $p_{i,\,i+1 \bmod (N+1)} = p$, $p_{i,\,i-1 \bmod (N+1)} = 1 - p$ and all other entries 0:
>
> $$
> P = \begin{pmatrix}0 & p & 0 & \cdots & 0 & 1 - p\\ 1 - p & 0 & p & \cdots & 0 & 0\\ \vdots & \ddots & \ddots & \ddots & & \vdots\\ 0 & 0 & \cdots & 1 - p & 0 & p\\ p & 0 & \cdots & 0 & 1 - p & 0\end{pmatrix}
> $$
>
> **(b) What is the stationary distribution? Explain your answer.**
>
> The finite chain is irreducible ($0 \to 1 \to \cdots \to N \to 0$), hence positive recurrent: $\pi$ exists and is unique. Every column of $P$ sums to 1 (indices mod $N + 1$), so $\pi$ is uniform:
>
> $$
> \begin{aligned}
> \sum_{i=0}^{N}p_{ij} &= p_{j-1,j} + p_{j+1,j} = p + (1 - p) = 1 && \text{column } j\\
> \implies \pi_j &= \sum_{i=0}^{N}\frac{1}{N + 1}p_{ij} = \frac{1}{N + 1} && \text{balance at } j
> \end{aligned}
> $$
>
> **(c) If $\boldsymbol{N \ge 3}$, does $\boldsymbol{\lim_{n\to\infty}P^n_{1,3}}$ exist? Explain your answer.**
>
> ✅ for $N$ even, ❌ for $N$ odd.
>
> - loops through 1: $1 \to 2 \to 1$ (length 2) and one lap (length $N + 1$)
> - every return: $l$ steps left and $l + k(N + 1)$ right, $2l + k(N + 1)$ in all
>
> $$
> \begin{aligned}
> d &= \gcd(2, N + 1) = \begin{cases}1 & N \text{ even}\\ 2 & N \text{ odd}\end{cases}\\
> N \text{ even} &\implies \lim_nP^{(n)}_{13} = \pi_3 = \frac{1}{N + 1} && \text{aperiodic}\\
> N \text{ odd} &\implies P^{(2n+1)}_{13} = 0, \quad P^{(2n)}_{13} \ge p^2P^{(2n-2)}_{33} \to \tfrac{2p^2}{N + 1} && P^{(nd)}_{jj} \to d\pi_j\\
> &\implies \text{no limit} && \text{oscillates}
> \end{aligned}
> $$
>
> **On Sunday, Joe will play the game Super Mario Bros. Suppose the game has infinite levels from $\boldsymbol{1, 2, \dots}$. If Joe wins in the level $\boldsymbol{k}$, he will go to next level $\boldsymbol{k + 1}$, otherwise he will go to the level 1 again.**
>
> **Now we know that Joe wins level 1 with probability 1, and level $\boldsymbol{k}$ with probability $\boldsymbol{1 - \frac1k}$ for each $\boldsymbol{k \ge 2}$. Let $\boldsymbol{\{X_n, n = 0, 1, \dots\}}$ be the level Joe is in at the $\boldsymbol{n}$-th try.**
>
> **(d) Write down the transition matrix.**
>
> A win moves up a level, a loss resets to level 1. Rows and columns are the levels $1, 2, \dots$ (an infinite matrix):
>
> $$
> p_{12} = 1, \qquad p_{k,k+1} = \frac{k-1}{k}, \quad p_{k,1} = \frac1k \quad \text{for } k \ge 2
> $$
>
> $$
> P = \begin{pmatrix}0 & 1 & 0 & 0 & \cdots\\ \frac12 & 0 & \frac12 & 0 & \cdots\\ \frac13 & 0 & 0 & \frac23 & \cdots\\ \vdots & & & & \ddots\end{pmatrix}
> $$
>
> **(e) Is the DTMC irreducible? Prove your answer.**
>
> ✅ $k \to 1 \to m$ for all levels $k, m$, the second leg along $1 \to 2 \to \cdots \to m$:
>
> $$
> \begin{aligned}
> p_{k,1} &= \tfrac1k > 0, \quad k \ge 2\\
> P^{(m-1)}_{1,m} &= p_{12}p_{23}\cdots p_{m-1,m} = 1 \cdot \tfrac12 \cdot \tfrac23 \cdots \tfrac{m-2}{m-1} = \tfrac{1}{m-1} > 0 && \text{telescoping}
> \end{aligned}
> $$
>
> **(f) What is the type for each state, that is, transient, positive recurrent or null recurrent? Prove your answer.**
>
> From $X_0 = 1$, the chain avoids 1 for $n$ steps only along $1 \to 2 \to \cdots \to n + 1$:
>
> $$
> \begin{aligned}
> P(\tau_1 > n \mid X_0 = 1) &= \prod_{j=1}^{n}p_{j,j+1} = 1 \cdot \tfrac12 \cdot \tfrac23 \cdots \tfrac{n-1}{n}\\
> &= \frac1n && \text{telescoping}\\
> f_1 = P(\tau_1 < \infty \mid X_0 = 1) &= 1 - \lim_{n\to\infty}\frac1n = 1 \implies \text{recurrent}\\
> m_1 = E[\tau_1 \mid X_0 = 1] &= \sum_{n=0}^{\infty}P(\tau_1 > n \mid X_0 = 1) && \text{tail sum}\\
> &= 1 + \sum_{n=1}^{\infty}\frac1n = \infty && \text{harmonic series}
> \end{aligned}
> $$
>
> so state 1 is null recurrent, and by the class property so are all states.

> [!NOTE]
>
> **Q. The symmetric random walk is null recurrent.** *(Chen's slides)*
>
> A return in $2n$ steps takes $n$ steps up and $n$ down, and by Stirling $\binom{2n}{n} \sim \frac{4^n}{\sqrt{\pi n}}$:
>
> $$
> \begin{aligned}
> P^{(2n)}_{00} &= \binom{2n}{n}\frac{1}{4^n} \sim \frac{1}{\sqrt{\pi n}} && \text{Stirling}\\
> \sum_{n=1}^{\infty}P^{(2n)}_{00} &= \infty \implies \text{recurrent} && \textstyle\sum_{n=1}^{\infty}n^{-1/2} = \infty
> \end{aligned}
> $$
>
> A stationary $\pi$ would balance every $j \in \mathbb{Z}$ and stay $\ge 0$:
>
> $$
> \begin{aligned}
> \pi_j &= \tfrac12\pi_{j-1} + \tfrac12\pi_{j+1}, \quad j \in \mathbb{Z} && \text{balance at } j\\
> \iff \pi_{j+1} - \pi_j &= \pi_j - \pi_{j-1} && \text{equal differences}\\
> \implies \pi_j &= a + bj\\
> \implies b &= 0 && \pi_j \ge 0 \text{ as } j \to \pm\infty\\
> \implies \textstyle\sum_{j \in \mathbb{Z}}\pi_j &= \textstyle\sum_{j \in \mathbb{Z}} a = 0 \text{ or } \infty \ne 1
> \end{aligned}
> $$
>
> So no stationary distribution exists: the walk is not positive recurrent, hence null recurrent.

> [!NOTE]
>
> **Q. Suppose the numbers of families that check into a hotel on successive days are independent Poisson random variables with mean $\boldsymbol{\lambda}$.**
>
> **Also suppose that the number of days that a family stays in the hotel is a geometric random variable with parameter $\boldsymbol{p}$, $\boldsymbol{0 < p < 1}$. Also suppose that all families act independently of each other.**
>
> **Under these conditions it is easy to see that if $\boldsymbol{X_n}$ denotes the number of families that are checked in the hotel at the beginning of day $\boldsymbol{n}$, then $\boldsymbol{\{X_n, n \ge 0\}}$ is a Markov chain. Find** *(Chen's slides)*
>
> **(a) the transition probabilities of this Markov chain;**
>
> - geometric stays, memoryless: each of the $i$ families stays another day w.p. $q = 1 - p$, independently
> - staying: $R_i \sim \text{Bino}(i, q)$
> - arrivals: $N \sim \text{Poisson}(\lambda)$, independent of $R_i$
> - $X_{n+1} = R_i + N$ given $X_n = i$
>
> $$
> \begin{aligned}
> p_{ij} &= P(R_i + N = j) = \sum_{k=0}^{\min(i,j)}P(R_i = k)\,P(N = j - k)\\
> &= \sum_{k=0}^{\min(i,j)}\binom{i}{k}q^kp^{i-k}e^{-\lambda}\frac{\lambda^{j-k}}{(j-k)!}
> \end{aligned}
> $$
>
> **(b) $\boldsymbol{E[X_n \mid X_0 = i]}$;**
>
> With $E[R_i] = qi$ and $E[N] = \lambda$:
>
> $$
> \begin{aligned}
> E[X_{n+1} \mid X_n] &= qX_n + \lambda\\
> E[X_n \mid X_0 = i] &= qE[X_{n-1} \mid X_0 = i] + \lambda && \text{tower property}\\
> &= q^ni + \lambda(1 + q + \cdots + q^{n-1}) && \text{iterating } n \text{ times}\\
> &= q^ni + \frac{\lambda(1 - q^n)}{p} && \text{geometric sum}
> \end{aligned}
> $$
>
> **(c) the stationary probabilities of this Markov chain.**
>
> By Poisson thinning, and as $R \perp N$:
>
> $$
> \begin{aligned}
> X_0 \sim \text{Poisson}(\alpha) &\implies R \sim \text{Poisson}(\alpha q) && \text{thinning}\\
> &\implies X_1 = R + N \sim \text{Poisson}(\alpha q + \lambda) && \text{independent sum}\\
> \alpha = \alpha q + \lambda &\iff \alpha = \frac{\lambda}{p} && 1 - q = p
> \end{aligned}
> $$
>
> The chain is irreducible, so the unique stationary distribution is
>
> $$
> \pi = \text{Poisson}\left(\tfrac{\lambda}{p}\right)
> $$

> [!NOTE]
>
> **Q. (The Hardy–Weinberg Law and a Markov Chain in Genetics) Consider a large population of individuals, each of whom possesses a particular pair of genes, of which each individual gene is classified as being of type A or type a.**
>
> **Assume that the proportions of individuals whose gene pairs are AA, aa, or Aa are, respectively, $\boldsymbol{p_0}$, $\boldsymbol{q_0}$, and $\boldsymbol{r_0}$ ($\boldsymbol{p_0 + q_0 + r_0 = 1}$). When two individuals mate, each contributes one of his or her genes, chosen at random, to the resultant offspring.**
>
> **Assuming that the mating occurs at random, in that each individual is equally likely to mate with any other individual, we are interested in determining the proportions of individuals in the next generation whose genes are AA, aa, or Aa.** *(Chen's slides)*
>
> Conditioning on a random parent's pair, it passes A w.p. $p$. The two parents pass genes independently:
>
> $$
> \begin{aligned}
> p &= 1 \cdot p_0 + \tfrac12 \cdot r_0 + 0 \cdot q_0 = p_0 + \tfrac{r_0}{2}, \quad q = 1 - p && \text{parent's pair}\\
> (\text{AA}, \text{aa}, \text{Aa}) &= (p^2, q^2, 2pq) && \text{parents independent}\\
> p^2 + \tfrac12 \cdot 2pq &= p(p + q) = p && \text{new A-frequency}
> \end{aligned}
> $$
>
> So the proportions stay $(p^2, q^2, 2pq)$ from generation 1 on, the stationary distribution for a lineage.

> [!NOTE]
>
> **Q. Let $\boldsymbol{\{X_n\}}$ be a Markov chain on $\boldsymbol{S = \{0, 1, 2\}}$ with transition matrix $\boldsymbol{P =} \begin{pmatrix}\boldsymbol{0.3} & \boldsymbol{0.4} & \boldsymbol{0.3}\\ \boldsymbol{0.2} & \boldsymbol{0.6} & \boldsymbol{0.2}\\ \boldsymbol{0.1} & \boldsymbol{0.1} & \boldsymbol{0.8}\end{pmatrix}$.** *(Tut 6)*
>
> **(a) Show that the chain is irreducible and aperiodic.**
>
> $$
> \begin{aligned}
> p_{ij} > 0 \ \ \forall i, j &\implies \text{irreducible}\\
> p_{00} = 0.3 > 0 &\implies d(0) = 1 \implies \text{aperiodic} && \text{class property}
> \end{aligned}
> $$
>
> **(b) Find the stationary distribution $\boldsymbol{\pi = (\pi_0, \pi_1, \pi_2)}$.**
>
> Finite and irreducible by (a), hence positive recurrent: $\pi$ exists and is unique. Balance at 0 and 2 (the one at 1 is dropped), in terms of $\pi_0$:
>
> $$
> \begin{aligned}
> \pi_0 &= 0.3\pi_0 + 0.2\pi_1 + 0.1\pi_2 \implies 2\pi_1 + \pi_2 = 7\pi_0 && \text{balance at 0}\\
> \pi_2 &= 0.3\pi_0 + 0.2\pi_1 + 0.8\pi_2 \implies -2\pi_1 + 2\pi_2 = 3\pi_0 && \text{balance at 2}\\
> \begin{pmatrix}\pi_1\\ \pi_2\end{pmatrix} &= \begin{pmatrix}2 & 1\\ -2 & 2\end{pmatrix}^{-1}\begin{pmatrix}7\\ 3\end{pmatrix}\pi_0\\
> &= \frac{1}{4 + 2}\begin{pmatrix}2 & -1\\ 2 & 2\end{pmatrix}\begin{pmatrix}7\\ 3\end{pmatrix}\pi_0 && \text{adjugate formula}\\
> &= \frac16\begin{pmatrix}11\\ 20\end{pmatrix}\pi_0 = \begin{pmatrix}\frac{11}{6}\\ \frac{10}{3}\end{pmatrix}\pi_0\\
> \pi_0 + \pi_1 + \pi_2 &= \pi_0\left(1 + \tfrac{11}{6} + \tfrac{10}{3}\right) = 1 \implies \pi_0 = \tfrac{6}{37}\\
> \pi &= \left(\tfrac{6}{37}, \tfrac{11}{37}, \tfrac{20}{37}\right)
> \end{aligned}
> $$
>
> **(c) Compute $\boldsymbol{\lim_{n\to\infty}P^{(n)}}$, the matrix of limiting probabilities.**
>
> Finite, irreducible and aperiodic by (a), so $\lim_nP^{(n)}_{ij} = \pi_j$ for every $i$: every row is $\pi$:
>
> $$
> \lim_{n\to\infty}P^{(n)} = \begin{pmatrix}\frac{6}{37} & \frac{11}{37} & \frac{20}{37}\\ \frac{6}{37} & \frac{11}{37} & \frac{20}{37}\\ \frac{6}{37} & \frac{11}{37} & \frac{20}{37}\end{pmatrix}
> $$
>
> **(d) If $\boldsymbol{P(X_0 = 0) = 0.5}$, $\boldsymbol{P(X_0 = 1) = 0.3}$, $\boldsymbol{P(X_0 = 2) = 0.2}$, find $\boldsymbol{P(X_3 = 1)}$.**
>
> With $\mu_0 = (0.5, 0.3, 0.2)$ and $\mu_{n+1} = \mu_nP$, $P(X_3 = 1)$ is $\mu_2$ times column 1 of $P$:
>
> $$
> \begin{aligned}
> \mu_1 = \mu_0P &= (0.5, 0.3, 0.2)\begin{pmatrix}0.3 & 0.4 & 0.3\\ 0.2 & 0.6 & 0.2\\ 0.1 & 0.1 & 0.8\end{pmatrix} = (0.23, 0.40, 0.37)\\
> \mu_2 = \mu_1P &= (0.23, 0.40, 0.37)\begin{pmatrix}0.3 & 0.4 & 0.3\\ 0.2 & 0.6 & 0.2\\ 0.1 & 0.1 & 0.8\end{pmatrix} = (0.186, 0.369, 0.445)\\
> P(X_3 = 1) = \mu_3(1) &= (0.186, 0.369, 0.445)\begin{pmatrix}0.4\\ 0.6\\ 0.1\end{pmatrix} = 0.3403
> \end{aligned}
> $$

### 4.6 Long-Run Averages and Rewards

- **Payoff of the next step** (a raise, a win, next week's profit): it depends on the step out of $i$, so its expected value from $i$ is the reward, and the long-run average is still $\pi r$:

  $$
  r(i) = E[\text{payoff of } X_n \to X_{n+1} \mid X_n = i], \qquad \text{e.g. a raise: } r(i) = \sum_{j > i}p_{ij}
  $$

> [!NOTE]
>
> **Q. For the four-state Bonus Malus automobile system, find the average annual premium paid by a policyholder whose yearly number of claims is a Poisson random variable with mean $\boldsymbol{\frac12}$.** *(slide example, Chen's slides)*
>
> Let $a_k = P(k \text{ claims in a year})$, the number of claims being $\text{Poisson}(\frac12)$:
>
> $$
> \begin{aligned}
> a_0 &= .6065, \quad a_1 = .3033, \quad a_2 = .0758, \quad 1 - a_0 = .3935\\
> P &= \begin{pmatrix}.6065 & .3033 & .0758 & .0144\\ .6065 & 0 & .3033 & .0902\\ 0 & .6065 & 0 & .3935\\ 0 & 0 & .6065 & .3935\end{pmatrix}
> \end{aligned}
> $$
>
> The chain is finite and irreducible ($1 \to 4 \to 3 \to 2 \to 1$), hence positive recurrent: $\pi$ exists and is unique. Balance at 1, 2 and 4 (the one at 3 is dropped), each solved in terms of $\pi_1$ (ratios from the unrounded $a_k$):
>
> $$
> \begin{aligned}
> \pi_1 &= .6065\pi_1 + .6065\pi_2 \implies \pi_2 = \tfrac{.3935}{.6065}\pi_1 = .6487\pi_1 && \text{balance at 1}\\
> \pi_2 &= .3033\pi_1 + .6065\pi_3 \implies \pi_3 = \tfrac{.6487 - .3033}{.6065}\pi_1 = .5696\pi_1 && \text{balance at 2}\\
> \pi_4 &= .0144\pi_1 + .0902\pi_2 + .3935\pi_3 + .3935\pi_4 && \text{balance at 4}\\
> &\implies .6065\pi_4 = (.0144 + .0902 \cdot .6487 + .3935 \cdot .5696)\pi_1\\
> &\implies \pi_4 = .4897\pi_1\\
> \pi_1 + \pi_2 + \pi_3 + \pi_4 &= \pi_1(1 + .6487 + .5696 + .4897) = 1 \implies \pi_1 = .3693\\
> \pi &= (.3693,\ .2396,\ .2103,\ .1808)
> \end{aligned}
> $$
>
> By the ergodic theorem, the average premium is $\pi r$ with the premium column $r = (200, 250, 400, 600)^\top$:
>
> $$
> \pi r = (.3693,\ .2396,\ .2103,\ .1808)\begin{pmatrix}200\\ 250\\ 400\\ 600\end{pmatrix} \approx 326.4
> $$

> [!NOTE]
>
> **Q. Trials are performed in sequence. If the last two trials were successes, then the next trial is a success with probability 0.8; otherwise, the next trial is a success with probability 0.5.** *(HW2)*
>
> **(a) Find an appropriate Markov chain to model the outcomes from two successive trials and give its transition matrix.**
>
> Let $Y_n$ be the outcome of trial $n$ and $X_n = (Y_{n-1}, Y_n)$, on the states $SS, SF, FS, FF$:
>
> $$
> P = \begin{pmatrix}0.8 & 0.2 & 0 & 0\\ 0 & 0 & 0.5 & 0.5\\ 0.5 & 0.5 & 0 & 0\\ 0 & 0 & 0.5 & 0.5\end{pmatrix}
> $$
>
> **(b) In the long run, what are the proportions of these outcomes? Justify your answer.**
>
> The chain is finite and irreducible ($SS \to SF \to FS \to SS$, $SF \to FF \to FS$), hence positive recurrent: $\pi$ exists, is unique, and gives the long-run proportions by the ergodic theorem. Balance at $SS$, $SF$ and $FF$ (the one at $FS$ is dropped), in terms of $\pi_{SS}$:
>
> $$
> \begin{aligned}
> \pi_{SS} &= 0.8\pi_{SS} + 0.5\pi_{FS} \implies \pi_{FS} = 0.4\pi_{SS} && \text{balance at } SS\\
> \pi_{SF} &= 0.2\pi_{SS} + 0.5\pi_{FS} = 0.4\pi_{SS} && \text{balance at } SF\\
> \pi_{FF} &= 0.5\pi_{SF} + 0.5\pi_{FF} \implies \pi_{FF} = \pi_{SF} = 0.4\pi_{SS} && \text{balance at } FF\\
> \pi_{SS} + \pi_{SF} + \pi_{FS} + \pi_{FF} &= \pi_{SS}(1 + 0.4 + 0.4 + 0.4) = 1 \implies \pi_{SS} = \tfrac{5}{11}\\
> (\pi_{SS}, \pi_{SF}, \pi_{FS}, \pi_{FF}) &= \left(\tfrac{5}{11}, \tfrac{2}{11}, \tfrac{2}{11}, \tfrac{2}{11}\right)
> \end{aligned}
> $$
>
> **(c) In the long run, what proportion of trials are successes?**
>
> By the ergodic theorem, with the reward column $r = (1, 0, 1, 0)^\top$ marking the pairs ending in $S$:
>
> $$
> \pi r = \left(\tfrac{5}{11}, \tfrac{2}{11}, \tfrac{2}{11}, \tfrac{2}{11}\right)\begin{pmatrix}1\\ 0\\ 1\\ 0\end{pmatrix} = \frac{7}{11}
> $$

> [!NOTE]
>
> **Q. A mathematician owns $\boldsymbol{r}$ bicycles, which she sometimes uses for her journey from the station to College in the morning and for the return journey in the evening.**
>
> **If it is fine weather when she starts a journey, and if there is a bicycle available at the current location, she cycles; otherwise she takes the bus. Assume that with probability $\boldsymbol{p}$, $\boldsymbol{0 < p < 1}$, it is fine when she starts a journey, independently of all other journeys.**
>
> **Let $\boldsymbol{X_n}$ denote the number of bicycles at the current location, just before the mathematician starts the $\boldsymbol{n}$th journey.** *(Tut 5)*
>
> **(a) Show that $\boldsymbol{\{X_n\}_{n \ge 0}}$ is a Markov chain and write down its transition matrix.**
>
> - $W_n \sim \text{Bern}(p)$, i.i.d.: fine weather at journey $n$
> - the other location holds $r - X_n$ bikes
>
> $$
> X_{n+1} = \begin{cases}r - X_n + 1 & X_n \ge 1,\ W_n = 1\\ r - X_n & \text{otherwise}\end{cases}
> $$
>
> As $W_n$ is independent of the past, $\{X_n\}$ is a Markov chain on $\{0, \dots, r\}$, so $P$ is $(r + 1) \times (r + 1)$, with
>
> $$
> p_{i,r-i+1} = p, \quad p_{i,r-i} = 1 - p \quad (1 \le i \le r), \qquad p_{0,r} = 1
> $$
>
> and all other entries 0.
>
> **(b) Find the invariant (stationary) distribution of the Markov chain.**
>
> The chain is finite and irreducible ($0 \to r \to 1 \to r - 1 \to 2 \to \cdots$ and $r \to 0$, as $0 < p < 1$), hence positive recurrent: $\pi$ exists and is unique.
>
> Try $\pi_i = c$ for $1 \le i \le r$, with balance at $0, 1, \dots, r - 1$ (the one at $r$ is dropped), in terms of $c$:
>
> $$
> \begin{aligned}
> \pi_0 &= (1 - p)\pi_r = (1 - p)c && \text{balance at 0}\\
> \pi_j &= p\,\pi_{r-j+1} + (1 - p)\pi_{r-j} = pc + (1 - p)c = c && \text{balance at } j = 1, \dots, r - 1\\
> \textstyle\sum_{i=0}^{r}\pi_i &= c(1 - p) + rc = 1 \implies c = \frac{1}{r + 1 - p}\\
> \pi_0 &= \frac{1 - p}{r + 1 - p}, \qquad \pi_i = \frac{1}{r + 1 - p}, \quad i = 1, \dots, r
> \end{aligned}
> $$
>
> **(c) Show that the Markov chain satisfies the necessary conditions for the convergence theorem for Markov chains, and find the limiting probability that the mathematician's $\boldsymbol{n}$th journey is by bicycle.**
>
> The chain is irreducible by (b). It is aperiodic, as some $p_{ii} > 0$:
>
> $$
> p_{ii} = \begin{cases}p & i = \frac{r+1}{2},\ r \text{ odd}\\ 1 - p & i = \frac r2,\ r \text{ even}\end{cases}
> $$
>
> Finite, irreducible and aperiodic, so $\lim_n P(X_n = i) = \pi_i$. As $W_n$ is independent of $X_n$:
>
> $$
> \begin{aligned}
> \lim_n P(\text{cycle}) &= \lim_n P(W_n = 1,\ X_n > 0) = p(1 - \pi_0) && W_n \perp X_n\\
> &= p\left(1 - \frac{1 - p}{r + 1 - p}\right) = \frac{pr}{r + 1 - p}
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. Professor Bob has been teaching a statistics course for years. He gives final examinations with difficulty levels changing randomly from year to year as a Markov chain.**
>
> **The transition probability matrix is given below (level 1 = easiest; level 4 = hardest): $\boldsymbol{P =} \begin{pmatrix}\boldsymbol{0} & \boldsymbol{0.8} & \boldsymbol{0.2} & \boldsymbol{0}\\ \boldsymbol{0.5} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0.5}\\ \boldsymbol{0.7} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0.3}\\ \boldsymbol{0} & \boldsymbol{0.8} & \boldsymbol{0.2} & \boldsymbol{0}\end{pmatrix}$.** *(HW2, Fall 2025 final)*
>
> **(a) Write down the transient and recurrent classes of this Markov chain.**
>
> The transition diagram:
>
> <img src="assets/chap2-profbob.svg" alt="transition diagram" />
>
> $$
> \begin{aligned}
> 1 \to 2 \to 4 \to 3 \to 1 &\implies \{1, 2, 3, 4\} \text{ one class} && \text{irreducible}\\
> &\implies \text{closed} \implies \text{all positive recurrent, none transient} && \text{finite chain}
> \end{aligned}
> $$
>
> **(b) Does this Markov have limiting probabilities? Explain briefly.**
>
> ❌: the chain alternates between $\{1, 4\}$ and $\{2, 3\}$:
>
> $$
> \begin{aligned}
> \{1, 4\} \to \{2, 3\} \to \{1, 4\},\ 1 \to 2 \to 1 &\implies d = 2, \quad P^{(n)}_{11} = 0 \ (n \text{ odd})\\
> \text{finite, irreducible, periodic} &\implies P^{(n)}_{ij} \text{ oscillates, no limit}
> \end{aligned}
> $$
>
> **(c) We admit that the ergodic theorem applies to this Markov chain. In the long run, how often does Professor Bob raise the difficulty level of the final examination?**
>
> The chain is finite and irreducible, hence positive recurrent: $\pi$ exists and is unique. Balance at 2, 3 and 1 (the one at 4 is dropped), in terms of $\pi_2$:
>
> $$
> \begin{aligned}
> \pi_2 &= 0.8\pi_1 + 0.8\pi_4 \implies \pi_1 + \pi_4 = \tfrac54\pi_2 && \text{balance at 2}\\
> \pi_3 &= 0.2\pi_1 + 0.2\pi_4 = 0.2 \cdot \tfrac54\pi_2 = \tfrac14\pi_2 && \text{balance at 3}\\
> \pi_1 &= 0.5\pi_2 + 0.7\pi_3 = \left(0.5 + \tfrac{0.7}{4}\right)\pi_2 = \tfrac{27}{40}\pi_2 && \text{balance at 1}\\
> \pi_4 &= \tfrac54\pi_2 - \pi_1 = \tfrac{23}{40}\pi_2 && \text{balance at 2}\\
> \pi_1 + \pi_2 + \pi_3 + \pi_4 &= \pi_2 \cdot \tfrac{27 + 40 + 10 + 23}{40} = \tfrac52\pi_2 = 1 \implies \pi_2 = \tfrac25\\
> \pi &= \left(\tfrac{27}{100}, \tfrac25, \tfrac{1}{10}, \tfrac{23}{100}\right)
> \end{aligned}
> $$
>
> By the ergodic theorem, which holds for any period, the raise rate is $\pi r$ with $r(i) = \sum_{j=i+1}^{4}p_{ij}$, the probability of a raise from level $i$:
>
> $$
> \begin{aligned}
> r &= \left(0.8 + 0.2,\ \tfrac12,\ \tfrac{3}{10},\ 0\right)^\top = \left(1, \tfrac12, \tfrac{3}{10}, 0\right)^\top\\
> \pi r &= \left(\tfrac{27}{100}, \tfrac25, \tfrac{1}{10}, \tfrac{23}{100}\right)\begin{pmatrix}1\\ \frac12\\ \frac{3}{10}\\ 0\end{pmatrix} = \tfrac{27 + 20 + 3}{100} = \frac12
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. The No Claims Discount scale operated by a motor insurer has three levels of discount: 0%, 30%, 50%. The rules for moving between discount levels are as follows:**
>
> - **If a driver makes no claims in a year, the driver moves in the following year to the next higher rate of discount (or stays at 50% if already at that level).**
> - **If a driver makes one claim in a year, the driver moves in the following year to the next lower rate of discount (or stays at 0% if already at that level).**
> - **If a driver makes two or more claims in a year, the driver moves in the following year to the 0% discount level (or stays at 0% if already at that level).**
>
> **For a certain risk group, the probability of exactly one claim in a year is 0.14, and the probability of two or more claims is 0.01.** *(HW2, 2024 midterm)*
>
> **(a) Construct the transition probability matrix for the discount level of a driver.**
>
> A driver makes no claim w.p. $0.85$. Ordering the states 0%, 30%, 50%,
>
> $$
> P = \begin{pmatrix}0.15 & 0.85 & 0\\ 0.15 & 0 & 0.85\\ 0.01 & 0.14 & 0.85\end{pmatrix}
> $$
>
> **(b) Calculate the proportion of this risk group at each discount level once a stationary state is reached.**
>
> The chain is finite and irreducible ($0\% \to 30\% \to 50\% \to 0\%$), hence positive recurrent: $\pi$ exists and is unique. It is aperiodic ($p_{0,0} > 0$), so the group's distribution converges to $\pi$. Balance at 50% and 30% (the one at 0% is dropped), in terms of $\pi_0$:
>
> $$
> \begin{aligned}
> \pi_{50} &= 0.85\pi_{30} + 0.85\pi_{50} \implies \pi_{50} = \tfrac{17}{3}\pi_{30} && \text{balance at 50\%}\\
> \pi_{30} &= 0.85\pi_0 + 0.14 \cdot \tfrac{17}{3}\pi_{30} \implies \tfrac{0.62}{3}\pi_{30} = 0.85\pi_0 && \text{balance at 30\%}\\
> &\implies \pi_{30} = \tfrac{255}{62}\pi_0, \quad \pi_{50} = \tfrac{17}{3} \cdot \tfrac{255}{62}\pi_0 = \tfrac{1445}{62}\pi_0\\
> \pi_0 + \pi_{30} + \pi_{50} &= \pi_0\left(1 + \tfrac{255}{62} + \tfrac{1445}{62}\right) = \tfrac{1762}{62}\pi_0 = 1 \implies \pi_0 = \tfrac{31}{881}\\
> (\pi_0, \pi_{30}, \pi_{50}) &= \left(\tfrac{31}{881}, \tfrac{255}{1762}, \tfrac{1445}{1762}\right) \approx (0.0352,\ 0.1447,\ 0.8201)
> \end{aligned}
> $$
>
> **(c) Calculate the expected premium per customer in this risk group if the base (undiscounted) premium is \$1,000.**
>
> In the stationary state the expected premium is $\pi r$, with the premium column $r = (1000, 700, 500)^\top$ and $\pi = \frac{1}{1762}(62, 255, 1445)$:
>
> $$
> \pi r = \tfrac{1}{1762}(62, 255, 1445)\begin{pmatrix}1000\\ 700\\ 500\end{pmatrix} = \frac{963000}{1762} \approx \$546.54
> $$

> [!NOTE]
>
> **Q. A player's shooting form is modeled by a 3-state Markov chain: Hot (H), Normal (N), Cold (C), with transition matrix $\boldsymbol{P =} \begin{pmatrix}\boldsymbol{\frac12} & \boldsymbol{\frac12} & \boldsymbol{0}\\ \boldsymbol{\frac14} & \boldsymbol{\frac12} & \boldsymbol{\frac14}\\ \boldsymbol{0} & \boldsymbol{\frac12} & \boldsymbol{\frac12}\end{pmatrix}$.**
>
> **His field-goal percentages (FG%) by state are: Hot: $\boldsymbol{\frac35}$, Normal: $\boldsymbol{\frac{5}{12}}$, Cold: $\boldsymbol{\frac13}$.** *(2025 midterm)*
>
> **(a) Prove the chain is irreducible and aperiodic. Then find the invariant probability distribution $\boldsymbol{\pi}$.**
>
> $$
> \begin{aligned}
> H \rightleftarrows N \rightleftarrows C &\implies \text{irreducible}\\
> p_{HH} = p_{NN} = p_{CC} = \tfrac12 > 0 &\implies d = 1, \text{ aperiodic}
> \end{aligned}
> $$
>
> Finite and irreducible, hence positive recurrent: $\pi$ exists and is unique. Balance at $H$ and $N$ (the one at $C$ is dropped), in terms of $\pi_H$:
>
> $$
> \begin{aligned}
> \pi_H &= \tfrac12\pi_H + \tfrac14\pi_N \implies \pi_N = 2\pi_H && \text{balance at } H\\
> \pi_N &= \tfrac12\pi_H + \tfrac12\pi_N + \tfrac12\pi_C \implies \pi_C = \pi_N - \pi_H = \pi_H && \text{balance at } N\\
> \pi_H + \pi_N + \pi_C &= \pi_H(1 + 2 + 1) = 1 \implies \pi_H = \tfrac14\\
> (\pi_H, \pi_N, \pi_C) &= \left(\frac14, \frac12, \frac14\right)
> \end{aligned}
> $$
>
> **(b) Determine his career field-goal percentage as the number of games $\boldsymbol{\to \infty}$ (limit of long-run average FG%).**
>
> By the ergodic theorem, the career FG% is $\pi r$, with the FG% column $r = \left(\frac35, \frac{5}{12}, \frac13\right)^\top$ over $H, N, C$:
>
> $$
> \pi r = \left(\tfrac14, \tfrac12, \tfrac14\right)\begin{pmatrix}\frac35\\ \frac{5}{12}\\ \frac13\end{pmatrix} = \frac{18 + 25 + 10}{120} = \frac{53}{120} \approx 44.17\%
> $$

> [!NOTE]
>
> **Q. A store sells a perishable product $\boldsymbol{B}$ with two week lifetime. Suppose that the weekly demand $\boldsymbol{D}$ for product $\boldsymbol{B}$ is i.i.d with $\boldsymbol{P\{D = 5\} = \frac12}$, $\boldsymbol{P\{D = 10\} = P\{D = 15\} = P\{D = 20\} = \frac16}$.**
>
> **At the end of the sales day on Friday, unsold items are sorted. If the "age" of an item is one (sales) week, i.e. it arrived on Monday morning 4 days ago, then it is used in the following week selling at a price of \$150. Otherwise, it is discarded without any salvage value.**
>
> **Consider the following ordering policy. Each Friday evening, if the number of one-week old items is strictly less than 10, order enough to bring the following Monday morning's (total) inventory to 20. Otherwise, do not order.**
>
> **Each item costs \$100 to order, with no fixed ordering cost.**
>
> **Each week, customer demand is first fulfilled by new items. When the new items run out, additional demand is fulfilled by old items. Unsatisfied demand is lost. New items sell at \$200 per item. There is no holding cost.** *(Spring 2022 final)*
>
> **(a) Let $\boldsymbol{X_n}$ be the number of items on Monday morning of week $\boldsymbol{n}$, regardless of the age of items. Is $\boldsymbol{X = \{X_n : n = 0, 1, \dots\}}$ a DTMC? If so, specify its state space and the transition matrix. Show your work to support your claims.**
>
> ❌: the state 20 lumps 20 new with 15 new + 5 old, and the past tells them apart.
>
> - $Y_{n-1}$: one-week-old items left on Friday of week $n - 1$
>
> $$
> X_n = \begin{cases}20 \ (20 - Y_{n-1} \text{ new}, \ Y_{n-1} \text{ old}) & Y_{n-1} < 10\\ Y_{n-1} \ (\text{all old}) & Y_{n-1} \ge 10\end{cases}
> $$
>
> - 15 items are left unsold only from 20 new ones with $D_n = 5$
>
> $$
> \begin{aligned}
> &P(X_{n+1} = 15 \mid X_n = 20, X_{n-1} = 10)\\
> &= P(D_n = 5) = \tfrac12 && X_{n-1} = 10 \text{ old: } Y_{n-1} = 0\\
> &P(X_{n+1} = 15 \mid X_n = 20, X_{n-1} = 20, X_{n-2} = 10)\\
> &= P(Y_{n-1} = 0 \mid Y_{n-1} < 10)\,P(D_n = 5) && X_{n-1}\text{: 20 new}\\
> &= P(D_{n-1} = 20 \mid D_{n-1} \ge 15) \cdot \tfrac12 && Y_{n-1} = (20 - D_{n-1})^+\\
> &= \frac{\frac16}{\frac13} \cdot \tfrac12 = \tfrac14
> \end{aligned}
> $$
>
> **(b) Let $\boldsymbol{Y_n}$ be the number of one-week old items at the end of week $\boldsymbol{n}$ Friday. Is $\boldsymbol{Y = \{Y_n : n = 0, 1, \dots\}}$ a DTMC? If so please specify its state space and the transition matrix.**
>
> ✅: with $D_n$ independent of $Y_0, \dots, Y_{n-1}$, the recursion below makes $Y$ a Markov chain on the states $0, 5, 10, 15$.
>
> For $D_n = 5, 10, 15, 20$ (w.p. $\frac12, \frac16, \frac16, \frac16$):
>
> $$
> \begin{aligned}
> Y_n &= \begin{cases}(20 - Y_{n-1} - D_n)^+ & Y_{n-1} < 10\\ 0 & Y_{n-1} \ge 10\end{cases}\\
> &= 15, 10, 5, 0 \ \text{ from } Y_{n-1} = 0\\
> &= 10, 5, 0, 0 \ \text{ from } Y_{n-1} = 5\\
> P_Y &= \begin{pmatrix}\frac16 & \frac16 & \frac16 & \frac12\\ \frac13 & \frac16 & \frac12 & 0\\ 1 & 0 & 0 & 0\\ 1 & 0 & 0 & 0\end{pmatrix}
> \end{aligned}
> $$
>
> **(c) Assume you are given the stationary distribution of some appropriate Markov chain. In other words, if you said that $\boldsymbol{\{X_n\}}$ or $\boldsymbol{\{Y_n\}}$ (or both) is a Markov chain, its stationary distribution is assumed to be given to you.**
>
> **Find the long-run average profit week per week in terms of the stationary distribution. (You do not need to actually compute the stationary distribution, just use the dummy variables $\boldsymbol{\pi_i}$, where $\boldsymbol{i}$ ranges across all possible values in the state space of your Markov chain. You do need to compute the numerical values of other quantities.)**
>
> Let $r(y)$ be the expected profit (sales minus order cost) of the week after $Y = y$. From the demand distribution:
>
> $$
> \begin{aligned}
> E[D] &= 5 \cdot \tfrac12 + (10 + 15 + 20)\tfrac16 = 10\\
> E[\min(D, 15)] &= 5 \cdot \tfrac12 + (10 + 15 + 15)\tfrac16 = \tfrac{55}{6}\\
> E[\min(D, 10)] &= 5 \cdot \tfrac12 + (10 + 10 + 10)\tfrac16 = 7.5
> \end{aligned}
> $$
>
> - after $Y = 0$: order 20, so 20 new items
> - after $Y = 5$: order 15, so 15 new and 5 old
>   - the old ones sell only when $D = 20$
> - after $Y = 10, 15$: no order, only the $Y$ old items
>
> $$
> \begin{aligned}
> r(0) &= 200\,E[D] - 2000 = 0 && \text{order } 20\\
> r(5) &= 200\,E[\min(D, 15)] + 150 \cdot 5P(D = 20) - 1500 && \text{order } 15\\
> &= \tfrac{5500}{3} + 125 - 1500 = \tfrac{1375}{3}\\
> r(10) &= 150\,E[\min(D, 10)] = 1125 && \text{no order}\\
> r(15) &= 150\,E[\min(D, 15)] = 1375 && \text{no order}
> \end{aligned}
> $$
>
> By the ergodic theorem, the long-run average weekly profit is $\pi r$ over the states $0, 5, 10, 15$:
>
> $$
> \pi r = (\pi_0, \pi_5, \pi_{10}, \pi_{15})\begin{pmatrix}0\\ \frac{1375}{3}\\ 1125\\ 1375\end{pmatrix} = \tfrac{1375}{3}\pi_5 + 1125\pi_{10} + 1375\pi_{15}
> $$

> [!NOTE]
>
> **Q. Consider a Markov chain on $\boldsymbol{E = \{1, 2, 3\}}$ with transition matrix $\boldsymbol{P =} \begin{pmatrix}\boldsymbol{\frac13} & \boldsymbol{\frac12} & \boldsymbol{\frac16}\\ \boldsymbol{\frac16} & \boldsymbol{\frac16} & \boldsymbol{\frac23}\\ \boldsymbol{\frac23} & \boldsymbol{\frac13} & \boldsymbol{0}\end{pmatrix}$, $\boldsymbol{P(X_0 = i) = \frac13}$ ($\boldsymbol{i = 1, 2, 3}$).** *(Quiz 2 Wednesday)*
>
> **(a) Calculate $\boldsymbol{P(X_3 = 2, X_1 = 3)}$.**
>
> $\mu_1(3)$ is $\mu_0$ times column 3 of $P$, and $P^{(2)}_{32}$ is row 3 of $P$ times column 2 of $P$:
>
> $$
> \begin{aligned}
> \mu_1(3) &= \tfrac13(1, 1, 1)\begin{pmatrix}\frac16\\ \frac23\\ 0\end{pmatrix} = \tfrac{5}{18}\\
> P^{(2)}_{32} &= \left(\tfrac23, \tfrac13, 0\right)\begin{pmatrix}\frac12\\ \frac16\\ \frac13\end{pmatrix} = \tfrac{7}{18}\\
> P(X_3 = 2, X_1 = 3) &= \mu_1(3)P^{(2)}_{32} = \tfrac{5}{18} \cdot \tfrac{7}{18} = \tfrac{35}{324} && \text{gaps}
> \end{aligned}
> $$
>
> **(b) Determine whether a stationary distribution exists, justifying your answer. If so, find it.**
>
> ✅: the chain is finite and irreducible ($1 \to 3 \to 2 \to 1$), hence positive recurrent: $\pi$ exists and is unique. Balance at 1 and 2 (the one at 3 is dropped), in terms of $\pi_3$:
>
> $$
> \begin{aligned}
> \pi_1 &= \tfrac13\pi_1 + \tfrac16\pi_2 + \tfrac23\pi_3 \implies 4\pi_1 - \pi_2 = 4\pi_3 && \text{balance at 1}, \times 6\\
> \pi_2 &= \tfrac12\pi_1 + \tfrac16\pi_2 + \tfrac13\pi_3 \implies -3\pi_1 + 5\pi_2 = 2\pi_3 && \text{balance at 2}, \times 6\\
> \begin{pmatrix}\pi_1\\ \pi_2\end{pmatrix} &= \begin{pmatrix}4 & -1\\ -3 & 5\end{pmatrix}^{-1}\begin{pmatrix}4\\ 2\end{pmatrix}\pi_3\\
> &= \frac{1}{20 - 3}\begin{pmatrix}5 & 1\\ 3 & 4\end{pmatrix}\begin{pmatrix}4\\ 2\end{pmatrix}\pi_3 && \text{adjugate formula}\\
> &= \frac{1}{17}\begin{pmatrix}22\\ 20\end{pmatrix}\pi_3\\
> \pi_1 + \pi_2 + \pi_3 &= \pi_3\left(\tfrac{22}{17} + \tfrac{20}{17} + 1\right) = 1 \implies \pi_3 = \tfrac{17}{59}\\
> \pi &= \left(\tfrac{22}{59}, \tfrac{20}{59}, \tfrac{17}{59}\right)
> \end{aligned}
> $$
>
> **(c) Determine the limit of $\boldsymbol{N_n = \frac1n\sum_{k=1}^{n}\mathbf 1\{X_k = 3\}}$ as $\boldsymbol{n \to \infty}$.**
>
> By the ergodic theorem,
>
> $$
> N_n \to \pi_3 = \frac{17}{59} \quad \text{w.p. } 1
> $$

> [!NOTE]
>
> **Q. Consider a Markov chain on $\boldsymbol{\{1, 2, 3\}}$ with transition matrix $\boldsymbol{P =} \begin{pmatrix}\boldsymbol{\frac12} & \boldsymbol{\frac12} & \boldsymbol{0}\\ \boldsymbol{0} & \boldsymbol{\frac12} & \boldsymbol{\frac12}\\ \boldsymbol{\frac13} & \boldsymbol{\frac13} & \boldsymbol{\frac13}\end{pmatrix}$.** *(Quiz 2 Thursday)*
>
> **(a) Determine the stationary distribution $\boldsymbol{\pi}$.**
>
> The finite chain is irreducible ($1 \to 2 \to 3 \to 1$), hence positive recurrent: $\pi$ exists and is unique. Balance at 1 and 3 (the one at 2 is dropped), in terms of $\pi_3$:
>
> $$
> \begin{aligned}
> \pi_1 &= \tfrac12\pi_1 + \tfrac13\pi_3 \implies \pi_1 = \tfrac23\pi_3 && \text{balance at 1}\\
> \pi_3 &= \tfrac12\pi_2 + \tfrac13\pi_3 \implies \pi_2 = \tfrac43\pi_3 && \text{balance at 3}\\
> \pi_1 + \pi_2 + \pi_3 &= \pi_3\left(\tfrac23 + \tfrac43 + 1\right) = 3\pi_3 = 1 \implies \pi_3 = \tfrac13\\
> \pi &= \left(\tfrac29, \tfrac49, \tfrac13\right)
> \end{aligned}
> $$
>
> **(b) Determine the limit of $\boldsymbol{N_n = \frac1n\sum_{k=1}^{n}\mathbf 1\{X_k = 3\}}$ as $\boldsymbol{n \to \infty}$.**
>
> By (a) the finite chain is irreducible, so by the ergodic theorem
>
> $$
> N_n \to \pi_3 = \frac13 \quad \text{w.p. } 1
> $$
>
> **(c) The chain starts in state 1 ($\boldsymbol{X_0 = 1}$). Compute the probability that the first three states of the chain are all different.**
>
> From $X_0 = 1$, the first three states differ along $1 \to 2 \to 3$ or $1 \to 3 \to 2$:
>
> $$
> P(1 \to 2 \to 3) + P(1 \to 3 \to 2) = p_{12}p_{23} + p_{13}p_{32} = \tfrac12 \cdot \tfrac12 + 0 \cdot \tfrac13 = \tfrac14
> $$
>
> The marking guide also accepts $X_1, X_2, X_3$: paths $1 \to 1 \to 2 \to 3$ and $1 \to 2 \to 3 \to 1$, $\frac18 + \frac{1}{12} = \frac{5}{24}$.

> [!NOTE]
>
> **Q. Capa plays either one or two chess games every day, with the number of games that she plays on successive days being a Markov chain with transition probabilities $\boldsymbol{P_{1,1} = 0.2}$, $\boldsymbol{P_{1,2} = 0.8}$, $\boldsymbol{P_{2,1} = 0.4}$, $\boldsymbol{P_{2,2} = 0.6}$.**
>
> **Capa wins each game independently with probability $\boldsymbol{p}$. Suppose she plays two games on Monday.** *(Tut 6)*
>
> **(a) What is the probability that she wins all the games she plays on Tuesday?**
>
> - she wins all $k$ games of a day w.p. $p^k$ (independent games): the column $r = (p, p^2)^\top$ over $k = 1, 2$
> - Monday's 2 games: Tuesday's number of games follows row 2 of $P$
>
> $$
> P(\text{win all on Tuesday}) = (Pr)_2 = (0.4, 0.6)\begin{pmatrix}p\\ p^2\end{pmatrix} = 0.4p + 0.6p^2
> $$
>
> **(b) What is the expected number of games that she plays on Wednesday?**
>
> Wednesday is two steps from Monday: row 2 of $P^{(2)}$ is row 2 of $P$ times $P$, and the mean is that row times the game counts $g = (1, 2)^\top$:
>
> $$
> \begin{aligned}
> P^{(2)}_{2\cdot} &= (0.4, 0.6)\begin{pmatrix}0.2 & 0.8\\ 0.4 & 0.6\end{pmatrix} = (0.32, 0.68)\\
> E[X_{\text{Wed}} \mid X_{\text{Mon}} = 2] &= P^{(2)}_{2\cdot}\,g = (0.32, 0.68)\begin{pmatrix}1\\ 2\end{pmatrix} = 1.68
> \end{aligned}
> $$
>
> **(c) In the long run, on what proportion of days does Capa win all her games?**
>
> The finite chain is irreducible ($1 \rightleftarrows 2$), hence positive recurrent: $\pi$ exists and is unique. Two states with $a = p_{12} = 0.8$, $b = p_{21} = 0.4$:
>
> $$
> \pi = \Big(\frac{b}{a + b}, \frac{a}{a + b}\Big) = \Big(\frac{0.4}{1.2}, \frac{0.8}{1.2}\Big) = \left(\tfrac13, \tfrac23\right)
> $$
>
> By the ergodic theorem, the proportion is $\pi r$ with $r$ from (a):
>
> $$
> \pi r = \left(\tfrac13, \tfrac23\right)\begin{pmatrix}p\\ p^2\end{pmatrix} = \frac13p + \frac23p^2
> $$

> [!NOTE]
>
> **Q. An urn always contains 2 balls. Ball colors are red and blue.**
>
> **At each stage a ball is randomly chosen and then replaced by a new ball, which with probability 0.8 is the same color, and with probability 0.2 is the opposite color, as the ball it replaces.** *(Chen's slides)*
>
> **(a) If initially both balls are red, find the probability that the fifth ball selected is red.**
>
> - $X_n$: the urn's content after $n$ replacements, states $RR$, $RB$, $BB$
> - from $RB$ the chosen ball is red or blue w.p. $\frac12$ and changes color w.p. 0.2: $p_{RB,RR} = p_{RB,BB} = \frac12 \cdot 0.2 = 0.1$
>
> $$
> P = \begin{pmatrix}0.8 & 0.2 & 0\\ 0.1 & 0.8 & 0.1\\ 0 & 0.2 & 0.8\end{pmatrix}
> $$
>
> - the 5th ball is drawn from $X_4 \sim \mu_4 = \mu_0P^4$, $\mu_0 = (1, 0, 0)$
> - a ball drawn from each state is red w.p. $r = (1, \frac12, 0)^\top$
>
> With $P^4 = (P^2)^2$, $\mu_0P^2$ is row $RR$ of $P^2$:
>
> $$
> \begin{aligned}
> P^2 &= \begin{pmatrix}0.8 & 0.2 & 0\\ 0.1 & 0.8 & 0.1\\ 0 & 0.2 & 0.8\end{pmatrix}\begin{pmatrix}0.8 & 0.2 & 0\\ 0.1 & 0.8 & 0.1\\ 0 & 0.2 & 0.8\end{pmatrix} = \begin{pmatrix}0.66 & 0.32 & 0.02\\ 0.16 & 0.68 & 0.16\\ 0.02 & 0.32 & 0.66\end{pmatrix}\\
> \mu_4 = (\mu_0P^2)P^2 &= (0.66, 0.32, 0.02)\begin{pmatrix}0.66 & 0.32 & 0.02\\ 0.16 & 0.68 & 0.16\\ 0.02 & 0.32 & 0.66\end{pmatrix} = (0.4872, 0.4352, 0.0776)\\
> P(\text{5th red}) = \mu_4r &= (0.4872, 0.4352, 0.0776)\begin{pmatrix}1\\ \frac12\\ 0\end{pmatrix} = 0.7048
> \end{aligned}
> $$
>
> **(b) What is the long-run probability that a selected ball is red.**
>
> The finite chain is irreducible ($RR \rightleftarrows RB \rightleftarrows BB$), hence positive recurrent, and aperiodic ($p_{RR,RR} = 0.8 > 0$), so the answer is $\pi r$, as a limit and as a long-run fraction (ergodic theorem). Balance at $RR$ and $BB$ (the one at $RB$ is dropped), in terms of $\pi_{RR}$:
>
> $$
> \begin{aligned}
> \pi_{RR} &= 0.8\pi_{RR} + 0.1\pi_{RB} \implies \pi_{RB} = 2\pi_{RR} && \text{balance at } RR\\
> \pi_{BB} &= 0.1\pi_{RB} + 0.8\pi_{BB} \implies \pi_{BB} = \tfrac12\pi_{RB} = \pi_{RR} && \text{balance at } BB\\
> \pi_{RR} + \pi_{RB} + \pi_{BB} &= \pi_{RR}(1 + 2 + 1) = 1 \implies \pi_{RR} = \tfrac14\\
> \pi &= \left(\tfrac14, \tfrac12, \tfrac14\right)\\
> P(\text{red}) = \pi r &= \left(\tfrac14, \tfrac12, \tfrac14\right)\begin{pmatrix}1\\ \frac12\\ 0\end{pmatrix} = \tfrac12 && \text{ergodic theorem}
> \end{aligned}
> $$

## 5. Mean Time Spent in Transient States

- **Expected visits** $s_{ij}$: to $j \in T$ from $i \in T$, time 0 counted
  - $S = (s_{ij})$: $|T| \times |T|$
  - $V$: the visits to $j$ from time 1 on
  - outside: condition on the first step, $X_1 = k$
  - inside: with $X_1 = k$ fixed, the chain restarts from $k$ (Markov property), and from $k \notin T$ it never returns to $T$:

    $$
    E[V \mid X_0 = i, X_1 = k] = \begin{cases}s_{kj} & k \in T\\ 0 & k \notin T\end{cases}
    $$

  $$
  \begin{aligned}
  s_{ij} &= \mathbf 1\{i = j\} + E[V \mid X_0 = i] && \text{time } 0\\
  &= \mathbf 1\{i = j\} + \sum_{k \in E}p_{ik}\,E[V \mid X_0 = i, X_1 = k] && \text{first step}\\
  &= \mathbf 1\{i = j\} + \sum_{k \in T}p_{ik}s_{kj}, \quad \text{i.e. } S = I + P_TS\\
  \implies S &= (I - P_T)^{-1} = \sum_{n \ge 0}P_T^n
  \end{aligned}
  $$
  
- **Three uses**, for $i \in T$:

  $$
  \begin{aligned}
  f_{ij} &= \frac{s_{ij} - \mathbf 1\{i = j\}}{s_{jj}} && j \in T\\
  P(\text{absorbed at } j \mid X_0 = i) &= (SP_{TR})_{ij} && j \in R\\
  E[\text{steps in } T \mid X_0 = i] &= \sum_{j \in T}s_{ij}
  \end{aligned}
  $$

  - $f_{ij}$: the visits to $j$ are the start (if $i = j$) plus, if $j$ is ever reached, the $s_{jj}$ visits from then on:

    $$
    s_{ij} = \mathbf 1\{i = j\} + f_{ij}s_{jj}
    $$

  - absorption: sum over the last transient state $k$ before the jump to $j \in R$:

    $$
    P(\text{absorbed at } j \mid X_0 = i) = \sum_{k \in T}s_{ik}p_{kj}
    $$

- **First-step equations** give the same numbers without inverting $I - P_T$: the route when $P$ is symbolic or $|T| \ge 4$. With $h_i$ the probability of ending in a target set ($h = 1$ on the target, $0$ on the other absorbing states) and $v_i$ the expected steps to absorption, for $i \in T$:

  $$
  h_i = \sum_{j \in E}p_{ij}h_j, \qquad v_i = 1 + \sum_{j \in T}p_{ij}v_j
  $$

- a stopping problem (a run of heads, two wins in a row) is such a chain: the states are the histories with the same future, the stop is absorbing, one equation per transient row

> [!NOTE]
>
> **Q. (The mean of a Geometric distribution) (Use the method of conditioning) A coin, having probability $\boldsymbol{p}$ of coming up heads, is to be successively flipped until the first head appears.**
>
> **What is the expected number of flips required?** *(slide example)*
>
> - $N$: the flips needed
> - $Y = 1$ if the first flip is heads, $Y = 0$ if tails
> - $E[N \mid Y = 1] = 1$
> - a tail means a fresh start: $E[N \mid Y = 0] = 1 + E[N]$
>
> $$
> \begin{aligned}
> E[N] &= E[N \mid Y = 1]\,p + E[N \mid Y = 0](1 - p) && \text{tower}\\
> &= 1 \cdot p + \big(1 + E[N]\big)(1 - p)\\
> &= 1 + (1 - p)E[N]\\
> &\implies pE[N] = 1 \implies E[N] = \frac1p
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. A miner is trapped in a mine containing three doors.**
>
> - **The first door leads to a tunnel which takes him to safety after two hours of travel.**
> - **The second door leads to a tunnel which returns him to the mine after three hours of travel.**
> - **The third door leads to a tunnel which returns him to the mine after five hours of travel.**
>
> **Assuming that the miner is at all times (having amnesia!) equally likely to choose any one of the doors, what is the expected length of time until the miner reaches safety?** *(slide example, Chen's slides)*
>
> - $W$: the time to safety
> - each door w.p. $\frac13$
> - $E[W \mid \text{door 1}] = 2$
> - doors 2 and 3 bring him back to the start after 3 or 5 hours: $E[W \mid \text{door 2}] = 3 + E[W]$, $E[W \mid \text{door 3}] = 5 + E[W]$
>
> $$
> \begin{aligned}
> E[W] &= \tfrac13 \cdot 2 + \tfrac13\big(3 + E[W]\big) + \tfrac13\big(5 + E[W]\big) && \text{first door}\\
> &= \tfrac{10}{3} + \tfrac23E[W]\\
> &\implies \tfrac13E[W] = \tfrac{10}{3} \implies E[W] = 10 \text{ hours}
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. A coin lands heads with probability $\boldsymbol{p}$ on each flip, independently. Let $\boldsymbol{T}$ be the number of flips required to obtain 4 consecutive heads.** *(Tut 1)*
>
> **1. Clearly define appropriate random variables to describe this experiment.**
>
> With $X_k = \mathbf 1\{\text{flip } k \text{ is heads}\}$ i.i.d. $\text{Bern}(p)$, and $N_k$ the number of flips until $k$ consecutive heads first appear,
>
> $$
> T = \min\{n \ge 4 : X_{n-3} = \cdots = X_n = 1\} = N_4
> $$
>
> **2. Find $\boldsymbol{E[T]}$ as a function of $\boldsymbol{p}$.**
>
> - state $k$: the current run of heads, $k = 0, \dots, 3$
> - state 4: the absorbing stop
> - a head (w.p. $p$) moves $k \to k + 1$, a tail (w.p. $q = 1 - p$) $k \to 0$
>
> In the order $0, 1, 2, 3, 4$:
>
> $$
> P = \begin{pmatrix}q & p & 0 & 0 & 0\\ q & 0 & p & 0 & 0\\ q & 0 & 0 & p & 0\\ q & 0 & 0 & 0 & p\\ 0 & 0 & 0 & 0 & 1\end{pmatrix}
> $$
>
> With $v_k$ the expected further flips from $k$ ($p$ symbolic), the first-step rows $v = \mathbf 1 + P_Tv$, with $v_4 = 0$:
>
> $$
> \begin{aligned}
> v_3 &= 1 + pv_4 + qv_0 = 1 + qv_0 && \text{row } 3,\ v_4 = 0\\
> v_2 &= 1 + pv_3 + qv_0 = 1 + p + q(1 + p)v_0 && \text{row } 2\\
> v_1 &= 1 + pv_2 + qv_0 = 1 + p + p^2 + q(1 + p + p^2)v_0 && \text{row } 1\\
> v_0 &= 1 + pv_1 + qv_0\\
> &= 1 + p + p^2 + p^3 + q(1 + p + p^2 + p^3)v_0 && \text{row } 0\\
> &= 1 + p + p^2 + p^3 + (1 - p^4)v_0 && \text{geometric sum}\\
> \implies E[T] = v_0 &= \frac{1 + p + p^2 + p^3}{p^4} = \frac1p + \frac{1}{p^2} + \frac{1}{p^3} + \frac{1}{p^4}
> \end{aligned}
> $$
>
> **3. Evaluate $\boldsymbol{E[T]}$ for a fair coin.**
>
> With $p = \frac12$,
>
> $$
> E[T] = 2 + 4 + 8 + 16 = 30
> $$

> [!NOTE]
>
> **Q. You play an infinite sequence of games against two opponents, $\boldsymbol{A}$ and $\boldsymbol{B}$. When you play against $\boldsymbol{A}$, you win with probability $\boldsymbol{p_A = \frac13}$. When you play against $\boldsymbol{B}$, you win with probability $\boldsymbol{p_B = \frac12}$. Assume that the outcomes of different games are independent.**
>
> **You must alternate opponents: the opponent in game $\boldsymbol{n+1}$ must be different from the opponent in game $\boldsymbol{n}$.**
>
> **Your goal is to obtain two consecutive wins; that is, to win both game $\boldsymbol{n}$ and game $\boldsymbol{n+1}$ for some $\boldsymbol{n \ge 1}$. You may choose which opponent to play in the first game.** *(HW1)*
>
> **(a) Suppose you start by playing against $\boldsymbol{A}$, so that the sequence of opponents is $\boldsymbol{A, B, A, B, \dots}$. Find the expected number of games required to obtain two consecutive wins.**
>
> Let $a_j$, $b_j$ be the states with next opponent $A$, $B$ and the last game won ($j = 1$) or not ($j = 0$), and $s$ the absorbing state of two wins in a row. In the order $a_0, a_1, b_0, b_1, s$,
>
> $$
> P = \begin{pmatrix}0 & 0 & \frac23 & \frac13 & 0\\ 0 & 0 & \frac23 & 0 & \frac13\\ \frac12 & \frac12 & 0 & 0 & 0\\ \frac12 & 0 & 0 & 0 & \frac12\\ 0 & 0 & 0 & 0 & 1\end{pmatrix}
> $$
>
> With $|T| = 4$, the first-step rows $v = \mathbf 1 + P_Tv$ ($v_s = 0$), then $v_{b_1}$ and $v_{a_1}$ eliminated:
>
> $$
> \begin{aligned}
> v_{a_0} &= 1 + \tfrac23v_{b_0} + \tfrac13v_{b_1} && \text{row } a_0\\
> v_{a_1} &= 1 + \tfrac23v_{b_0} && \text{row } a_1\\
> v_{b_0} &= 1 + \tfrac12v_{a_0} + \tfrac12v_{a_1} && \text{row } b_0\\
> v_{b_1} &= 1 + \tfrac12v_{a_0} && \text{row } b_1\\
> v_{a_0} &= 1 + \tfrac23v_{b_0} + \tfrac13\left(1 + \tfrac12v_{a_0}\right) \implies 5v_{a_0} - 4v_{b_0} = 8 && v_{b_1} \text{ into row } a_0\\
> v_{b_0} &= 1 + \tfrac12v_{a_0} + \tfrac12\left(1 + \tfrac23v_{b_0}\right) \implies -3v_{a_0} + 4v_{b_0} = 9 && v_{a_1} \text{ into row } b_0\\
> 2v_{a_0} &= 17 \implies v_{a_0} = \tfrac{17}{2} && \text{adding}
> \end{aligned}
> $$
>
> **(b) Suppose instead that you start by playing against $\boldsymbol{B}$, so that the sequence is $\boldsymbol{B, A, B, A, \dots}$. Find the expected number of games required to obtain two consecutive wins.**
>
> From the second eliminated equation, with $v_{a_0} = \frac{17}{2}$:
>
> $$
> v_{b_0} = \frac{9 + 3v_{a_0}}{4} = \frac{9 + \frac{51}{2}}{4} = \frac{69}{8}
> $$
>
> **(c) Which opponent should you play in the first game in order to minimize the expected number of games needed to obtain two consecutive wins?**
>
> $$
> v_{a_0} = \frac{17}{2} = \frac{68}{8} < \frac{69}{8} = v_{b_0}
> $$
>
> so start against $A$.

> [!NOTE]
>
> **Q. A coin comes up heads with probability $\boldsymbol{p}$ and tails with probability $\boldsymbol{q = 1 - p}$. Successive flips are independent.**
>
> **The coin is repeatedly flipped until at least two of the most recent three flips are heads. If the first two flips are both heads, the experiment stops after the second flip. Let $\boldsymbol{N}$ denote the total number of flips made.** *(HW1)*
>
> **(a) Explain what information about the recent history of flips is needed in order to determine the expected additional number of flips until stopping. Define a suitable collection of states for the problem.**
>
> We need to know which of the last two flips are heads, since the next flip stops the experiment iff it is a head and one of them is. The states are then $a$ (no head in the last two flips), $b$ (the last flip a head), $c$ (the only head two flips back) and the absorbing $s$ (stopped):
>
> $$
> a = \{\varnothing, T, TT\}, \qquad b = \{H, TH\}, \qquad c = \{HT\}
> $$
>
> In the order $a, b, c, s$,
>
> $$
> P = \begin{pmatrix}q & p & 0 & 0\\ 0 & 0 & q & p\\ q & 0 & 0 & p\\ 0 & 0 & 0 & 1\end{pmatrix}
> $$
>
> **(b) For each state defined in part (a), let the corresponding variable denote the expected number of additional flips required until stopping. By conditioning on the next flip, derive a system of recursive equations satisfied by these expectations.**
>
> The first-step rows $v = \mathbf 1 + P_Tv$ ($p$ symbolic):
>
> $$
> \begin{aligned}
> v_a &= 1 + qv_a + pv_b && \text{row } a\\
> v_b &= 1 + qv_c + pv_s && \text{row } b\\
> v_c &= 1 + qv_a + pv_s && \text{row } c\\
> v_s &= 0
> \end{aligned}
> $$
>
> **(c) Solve the system and obtain $\boldsymbol{E[N]}$ as a function of $\boldsymbol{p}$.**
>
> Row $a$ gives $pv_a = 1 + pv_b$, then rows $b$ and $c$ in turn:
>
> $$
> \begin{aligned}
> v_a &= \tfrac1p + v_b && \text{row } a\\
> &= \tfrac1p + 1 + qv_c && \text{row } b\\
> &= \tfrac1p + 1 + q + q^2v_a && \text{row } c\\
> \implies (1 - q^2)v_a &= \tfrac1p + 1 + q
> \end{aligned}
> $$
>
> so, with $1 - q^2 = p(1 + q)$ and $q = 1 - p$,
>
> $$
> \begin{aligned}
> E[N] = v_a &= \frac{\frac1p + 1 + q}{p(1 + q)} = \frac{1 + p + pq}{p^2(1 + q)}\\
> &= \frac{1 + p + p(1 - p)}{p^2(2 - p)} = \frac{1 + 2p - p^2}{p^2(2 - p)}, \quad 0 < p \le 1
> \end{aligned}
> $$
>
> **(d) Evaluate your answer when $\boldsymbol{p = \frac12}$. Also describe what happens to $\boldsymbol{E[N]}$ as $\boldsymbol{p \to 1}$ and $\boldsymbol{p \to 0}$. Explain whether these limiting behaviors are reasonable.**
>
> At $p = \frac12$,
>
> $$
> E[N] = \frac{1 + 1 - \frac14}{\frac14 \cdot \frac32} = \frac{\frac74}{\frac38} = \frac{14}{3}
> $$
>
> and as $p \to 1$ and $p \to 0$ respectively,
>
> $$
> \begin{aligned}
> p \to 1: \quad E[N] &\to \frac{1 + 2 - 1}{1 \cdot 1} = 2\\
> p \to 0: \quad E[N] &\sim \frac{1}{2p^2} \to \infty && \text{numerator} \to 1,\ p^2(2 - p) \sim 2p^2
> \end{aligned}
> $$
>
> Reasonable ✅: at $p = 1$ the first two flips are $HH$, and as $p \to 0$, two heads close together become very rare.

> [!NOTE]
>
> **Q. Assume $\boldsymbol{N = 7}$, $\boldsymbol{p = 0.4}$ in the gambling model. Starting with 3 units, determine** *(slide example, Chen's slides)*
>
> With the transient states $T = \{1, \dots, 6\}$, $S = (I - P_T)^{-1}$ is found by row-reducing $[\,I - P_T \mid I\,]$ to $[\,I \mid S\,]$, a $6 \times 6$ computation done numerically:
>
> $$
> P_T = \begin{pmatrix}0 & .4 & 0 & 0 & 0 & 0\\ .6 & 0 & .4 & 0 & 0 & 0\\ 0 & .6 & 0 & .4 & 0 & 0\\ 0 & 0 & .6 & 0 & .4 & 0\\ 0 & 0 & 0 & .6 & 0 & .4\\ 0 & 0 & 0 & 0 & .6 & 0\end{pmatrix}
> $$
>
> Its rows 1 and 3, the ones used below:
>
> $$
> \begin{aligned}
> (s_{1,1}, \dots, s_{1,6}) &= (1.6149,\ 1.0248,\ 0.6314,\ 0.3691,\ 0.1943,\ 0.0777)\\
> (s_{3,1}, \dots, s_{3,6}) &= (1.4206,\ 2.3677,\ 2.9990,\ 1.7533,\ 0.9228,\ 0.3691)
> \end{aligned}
> $$
>
> **1. the expected amount of time the gambler has 5 units,**
>
> From $X_0 = 3$, row 3 of $S$:
>
> $$
> s_{3,5} = 0.9228
> $$
>
> **2. the expected amount of time the gambler has 2 units,**
>
> From $X_0 = 3$, row 3 of $S$:
>
> $$
> s_{3,2} = 2.3677
> $$
>
> **3. the probability that the gambler ever has a fortune of 1.**
>
> By $f_{ij} = \frac{s_{ij} - \mathbf 1\{i = j\}}{s_{jj}}$ with $i = 3 \ne j = 1$, from rows 3 and 1 of $S$:
>
> $$
> f_{3,1} = \frac{s_{3,1}}{s_{1,1}} = \frac{1.4206}{1.6149} = 0.8797
> $$

> [!NOTE]
>
> **Q. Consider the DTMC on $\boldsymbol{E = \{0, 1, 2, 3\}}$ with transition matrix $\boldsymbol{P =} \begin{pmatrix}\boldsymbol{\frac12} & \boldsymbol{\frac{3}{10}} & \boldsymbol{\frac15} & \boldsymbol{0}\\ \boldsymbol{\frac15} & \boldsymbol{\frac12} & \boldsymbol{0} & \boldsymbol{\frac{3}{10}}\\ \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{1} & \boldsymbol{0}\\ \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{1}\end{pmatrix}$. Let $\boldsymbol{T = \{0, 1\}}$ and $\boldsymbol{R = \{2, 3\}}$.** *(2025 midterm)*
>
> **(a) Write $\boldsymbol{P_T}$ and $\boldsymbol{P_{TR}}$, compute $\boldsymbol{S = (I - P_T)^{-1}}$. Interpret $\boldsymbol{S_{i,j}}$.**
>
> Reading off the rows of $T = \{0, 1\}$, then inverting the $2 \times 2$ matrix $I - P_T$ by its adjugate:
>
> $$
> \begin{aligned}
> P_T &= \begin{pmatrix}\frac12 & \frac{3}{10}\\ \frac15 & \frac12\end{pmatrix}, \qquad P_{TR} = \begin{pmatrix}\frac15 & 0\\ 0 & \frac{3}{10}\end{pmatrix}\\
> I - P_T &= \begin{pmatrix}\frac12 & -\frac{3}{10}\\ -\frac15 & \frac12\end{pmatrix}\\
> \det(I - P_T) &= \tfrac12 \cdot \tfrac12 - \tfrac{3}{10} \cdot \tfrac15 = \tfrac14 - \tfrac{3}{50} = \tfrac{19}{100}\\
> S = (I - P_T)^{-1} &= \frac{100}{19}\begin{pmatrix}\frac12 & \frac{3}{10}\\ \frac15 & \frac12\end{pmatrix} = \begin{pmatrix}\frac{50}{19} & \frac{30}{19}\\ \frac{20}{19} & \frac{50}{19}\end{pmatrix} && \text{adjugate formula}
> \end{aligned}
> $$
>
> Here $s_{ij}$ is the expected number of visits to $j$ from $i$:
>
> $$
> s_{ij} = E\Big[\sum_{n=0}^{\infty}\mathbf 1\{X_n = j\} \,\Big|\, X_0 = i\Big]
> $$
>
> **(b) Compute $\boldsymbol{S_{0,1}}$.**
>
> Row 0, column 1 of $S$:
>
> $$
> s_{0,1} = \frac{30}{19}
> $$
>
> **(c) Using $\boldsymbol{B = S \cdot P_{TR}}$, compute absorption probabilities from state 0.**
>
> With $S$ from (a):
>
> $$
> B = SP_{TR} = \begin{pmatrix}\frac{50}{19} & \frac{30}{19}\\ \frac{20}{19} & \frac{50}{19}\end{pmatrix}\begin{pmatrix}\frac15 & 0\\ 0 & \frac{3}{10}\end{pmatrix} = \begin{pmatrix}\frac{10}{19} & \frac{9}{19}\\ \frac{4}{19} & \frac{15}{19}\end{pmatrix}
> $$
>
> Row 0 gives the probabilities of absorption at 2 and at 3:
>
> $$
> b_{0,2} = \frac{10}{19}, \qquad b_{0,3} = \frac{9}{19}
> $$

> [!NOTE]
>
> **Q. An online education platform tracks the daily engagement of its users. Users are classified into the following states:**
>
> - **High engagement (H): uses the platform daily,**
> - **Medium engagement (M): occasionally uses the platform,**
> - **Low engagement (L): rarely uses the platform,**
> - **Churned (C): permanently stopped using the platform.**
>
> **Each day, a user may transition between states according to the following probabilities: $\boldsymbol{P =} \begin{pmatrix}\boldsymbol{0.6} & \boldsymbol{0.3} & \boldsymbol{0.1} & \boldsymbol{0}\\ \boldsymbol{0.2} & \boldsymbol{0.5} & \boldsymbol{0.2} & \boldsymbol{0.1}\\ \boldsymbol{0} & \boldsymbol{0.3} & \boldsymbol{0.4} & \boldsymbol{0.3}\\ \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{1}\end{pmatrix}$.** *(Tut 5)*
>
> **(a) Estimate the expected time a user remains active on the platform before eventually churning, depending on whether they start as a high, medium, or low engagement user.**
>
> With $T = \{H, M, L\}$ and $R = \{C\}$, the expected days before churning are $v = S\mathbf 1$, $S = (I - P_T)^{-1}$. With $|T| = 3$, $S$ by cofactors:
>
> $$
> \begin{aligned}
> P_T &= \begin{pmatrix}0.6 & 0.3 & 0.1\\ 0.2 & 0.5 & 0.2\\ 0 & 0.3 & 0.4\end{pmatrix}, \qquad I - P_T = \frac{1}{10}A, \quad A = \begin{pmatrix}4 & -3 & -1\\ -2 & 5 & -2\\ 0 & -3 & 6\end{pmatrix}\\
> C &= \begin{pmatrix}30 - 6 & -(-12 - 0) & 6 - 0\\ -(-18 - 3) & 24 - 0 & -(-12 - 0)\\ 6 + 5 & -(-8 - 2) & 20 - 6\end{pmatrix} = \begin{pmatrix}24 & 12 & 6\\ 21 & 24 & 12\\ 11 & 10 & 14\end{pmatrix} && C_{ij} = (-1)^{i+j}M_{ij}\\
> \det A &= 4 \cdot 24 + (-3) \cdot 12 + (-1) \cdot 6 = 54 && \text{row 1 expansion}\\
> S &= 10A^{-1} = \frac{10}{54}C^\top = \frac{5}{27}\begin{pmatrix}24 & 21 & 11\\ 12 & 24 & 10\\ 6 & 12 & 14\end{pmatrix} && A^{-1} = \frac{C^\top}{\det A}\\
> v &= S\mathbf 1 = \frac{5}{27}\begin{pmatrix}56\\ 46\\ 32\end{pmatrix} = \begin{pmatrix}\frac{280}{27}\\ \frac{230}{27}\\ \frac{160}{27}\end{pmatrix} \approx \begin{pmatrix}10.37\\ 8.52\\ 5.93\end{pmatrix}
> \end{aligned}
> $$
>
> The tutorial solution is wrong: its $\det(I - P_T)$ (0.06, not 0.054) and five entries of its adjugate are off, so it gets $v = (12, 8, 6.5)$, which fails row $H$ of $v = \mathbf 1 + P_Tv$ ($11.25 \ne 12$).
>
> **(b) Interpret the results:**
>
> **(1) Which type of user is most likely to churn quickly?**
>
> $$
> \text{Low (L)}: \quad v_L = \frac{160}{27} = \min_{i \in T}v_i
> $$
>
> **(2) Which type of user stays engaged the longest on average?**
>
> $$
> \text{High (H)}: \quad v_H = \frac{280}{27} = \max_{i \in T}v_i
> $$

> [!NOTE]
>
> **Q. Let $\boldsymbol{N > 3}$ be a positive integer. Consider a Markov chain with states $\boldsymbol{\{1, \dots, N\}}$ and transition probabilities (non null ones) given by: for $\boldsymbol{1 \le i \le N - 1}$, $\boldsymbol{P(i, i) = 1 - \frac iN}$ and $\boldsymbol{P(i, i+1) = \frac iN}$; $\boldsymbol{P(N, N-1) = 1}$.** *(2022 midterm)*
>
> **(a) Find the communication classes of the chain.**
>
> The transition diagram:
>
> <img src="assets/chap2-chainN.svg" alt="transition diagram" />
>
> $$
> \begin{aligned}
> N - 1 \rightleftarrows N &\implies \{N - 1, N\} \text{ one class}\\
> i \to i + 1,\ i + 1 \not\to i \ (i \le N - 2) &\implies \{i\} \text{ its own class}, \quad i = 1, \dots, N - 2
> \end{aligned}
> $$
>
> **(b) Find the period of states 1 and $\boldsymbol{N - 1}$.**
>
> Both states have self-loops:
>
> $$
> p_{11} = 1 - \tfrac1N > 0, \quad p_{N-1,N-1} = \tfrac1N > 0 \implies d(1) = d(N - 1) = 1
> $$
>
> **(c) Find the transient and recurrent states.**
>
> $$
> \begin{aligned}
> N - 1 \rightleftarrows N, \text{ no arrow out} &\implies \{N - 1, N\} \text{ closed} \implies \text{positive recurrent} && \text{finite chain}\\
> i \to i + 1 \ (i \le N - 2) &\implies \{i\} \text{ not closed} \implies \text{transient} && \text{finite chain}
> \end{aligned}
> $$
>
> **(d) Find a stationary distribution of the chain.**
>
> One closed class $C = \{N - 1, N\}$, finite and irreducible, hence positive recurrent, the rest transient: $\pi$ exists, is unique, $\pi^C$ on $C$ and 0 on $T$. On $C$, two states with $a = p_{N-1,N} = \frac{N-1}{N}$, $b = p_{N,N-1} = 1$, $a + b = \frac{2N - 1}{N}$:
>
> $$
> \begin{aligned}
> \pi^C &= \Big(\frac{b}{a + b}, \frac{a}{a + b}\Big) = \Big(\frac{N}{2N - 1}, \frac{N - 1}{2N - 1}\Big) && \text{2 states}\\
> \pi &= \Big(\underbrace{0, \dots, 0}_{N - 2}, \frac{N}{2N - 1}, \frac{N - 1}{2N - 1}\Big)
> \end{aligned}
> $$
>
> **(e) Consider two states $\boldsymbol{i}$ and $\boldsymbol{j}$ where $\boldsymbol{1 \le i < j \le N - 2}$. Assume that the chain start at the state $\boldsymbol{j}$. Find the expected amount of time the chain is in the state $\boldsymbol{i}$.**
>
> From $j \le N - 2$ the chain only moves up, so
>
> $$
> s_{ji} = 0
> $$
>
> **(f) Consider two states $\boldsymbol{i}$ and $\boldsymbol{j}$ where $\boldsymbol{1 \le i < j \le N - 2}$. Assume that the chain start at the state $\boldsymbol{i}$. Find the expected amount of time the chain is in the state $\boldsymbol{j}$.**
>
> - symbolic: the first-step rows of $S = I + P_TS$, $s_{ij} = \mathbf 1\{i = j\} + \sum_{k \in T}p_{ik}s_{kj}$
> - from $i$: stay w.p. $1 - \frac iN$, up w.p. $\frac iN$
> - $\mathbf 1\{i = j\} = 0$ for $i < j$
> - $s_{j+1,j} = 0$ (no way down)
>
> $$
> \begin{aligned}
> s_{ij} &= \left(1 - \tfrac iN\right)s_{ij} + \tfrac iN s_{i+1,j} \implies s_{ij} = s_{i+1,j} && \text{first step}\\
> &\implies s_{ij} = s_{i+1,j} = \cdots = s_{jj}\\
> s_{jj} &= 1 + \left(1 - \tfrac jN\right)s_{jj} + \tfrac jN s_{j+1,j} && \text{first step}\\
> &= 1 + \left(1 - \tfrac jN\right)s_{jj} && s_{j+1,j} = 0\\
> &\implies \tfrac jN s_{jj} = 1 \implies s_{ij} = s_{jj} = \frac{N}{j}
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. Consider a reservoir with a total capacity of $\boldsymbol{h}$ units of water. Let $\boldsymbol{X_n}$ represent the amount of water in the reservoir at the end of the $\boldsymbol{n}$-th day. You are given the following information.**
>
> - **The daily inputs to the reservoir are independent and discrete random variables. On a given day, $\boldsymbol{P(\textbf{input is } j \textbf{ units}) = \frac{1}{2^{j+1}}}$, $\boldsymbol{j = 0, 1, 2, \dots}$.**
> - **Any overflow (when the total amount of water exceeds the capacity of $\boldsymbol{h}$ units) is regarded as a loss.**
> - **Provided the reservoir is not empty, one unit is released at the end of the day.**
> - **The value of $\boldsymbol{X_n}$ for day $\boldsymbol{n}$ is the content of the reservoir after the release at the end of the day.**
>
> **Therefore, the stochastic process $\boldsymbol{\{X_n, n = 1, 2, \dots\}}$ is a Markov chain with state space $\boldsymbol{\{0, 1, 2, \dots, h - 1\}}$.** *(2023 midterm)*
>
> **(a) Explain why the stochastic process is a Markov Chain.**
>
> Let $Z_{n+1}$ be the input on day $n + 1$, i.i.d. and independent of $X_0, \dots, X_n$. Then
>
> $$
> X_{n+1} = \max\{\min(X_n + Z_{n+1}, h) - 1,\ 0\} = f(X_n, Z_{n+1})
> $$
>
> so $\{X_n\}$ is a Markov chain.
>
> **(b) Show that it is irreducible, aperiodic and positive recurrent.**
>
> $$
> \begin{aligned}
> i \to i - 1 \ (Z = 0),\quad i \to i + 1 \ (Z = 2) &\implies \text{irreducible}\\
> p_{00} = P(Z \le 1) = \tfrac34 > 0 &\implies \text{aperiodic}\\
> \text{finite, irreducible} &\implies \text{positive recurrent}
> \end{aligned}
> $$
>
> **For the remaining part of this question, assume $\boldsymbol{h = 3}$.**
>
> **(c) Determine the one-step transition matrix.**
>
> On the states 0, 1, 2, row $i$ follows the update rule of (a) with $X_n = i$:
>
> $$
> \begin{aligned}
> P(Z = j) &= 2^{-(j+1)} \implies P(Z = 0) = \tfrac12, \quad P(Z = 1) = \tfrac14, \quad P(Z = 2) = \tfrac18\\
> P(Z \ge j) &= \sum_{k=j}^{\infty}2^{-(k+1)} = 2^{-j} && \text{geometric series}\\
> &\implies P(Z \ge 1) = \tfrac12, \quad P(Z \ge 2) = \tfrac14, \quad P(Z \ge 3) = \tfrac18\\
> P &= \begin{pmatrix}P(Z \le 1) & P(Z = 2) & P(Z \ge 3)\\ P(Z = 0) & P(Z = 1) & P(Z \ge 2)\\ 0 & P(Z = 0) & P(Z \ge 1)\end{pmatrix}\\
> &= \begin{pmatrix}0.75 & 0.125 & 0.125\\ 0.5 & 0.25 & 0.25\\ 0 & 0.5 & 0.5\end{pmatrix}
> \end{aligned}
> $$
>
> **(d) Find the limiting probability $\boldsymbol{\lim_{n\to\infty}P(X_n = 0)}$.**
>
> Irreducible, aperiodic and positive recurrent by (b), so $\lim_n P(X_n = 0) = \pi_0$. Balance at 0 and 2 (the one at 1 is dropped), in terms of $\pi_0$:
>
> $$
> \begin{aligned}
> \pi_0 &= 0.75\pi_0 + 0.5\pi_1 \implies \pi_1 = \tfrac12\pi_0 && \text{balance at 0}\\
> \pi_2 &= 0.125\pi_0 + 0.25\pi_1 + 0.5\pi_2 \implies \pi_2 = 0.25\pi_0 + 0.5\pi_1 = \tfrac12\pi_0 && \text{balance at 2}\\
> \pi_0 + \pi_1 + \pi_2 &= \pi_0\left(1 + \tfrac12 + \tfrac12\right) = 1 \implies \pi_0 = \tfrac12\\
> \pi &= \left(\tfrac12, \tfrac14, \tfrac14\right) \implies \lim_n P(X_n = 0) = \pi_0 = \frac12
> \end{aligned}
> $$
>
> **(e) The reservoir is initially having 2 units of water. Find the expected number of days until the reservoir is empty.**
>
> Making 0 absorbing gives $T = \{1, 2\}$, $R = \{0\}$, and the expected days to empty are $v = S\mathbf 1$:
>
> $$
> \begin{aligned}
> P_T &= \begin{pmatrix}0.25 & 0.25\\ 0.5 & 0.5\end{pmatrix}, \qquad I - P_T = \begin{pmatrix}0.75 & -0.25\\ -0.5 & 0.5\end{pmatrix}\\
> \det(I - P_T) &= 0.75 \cdot 0.5 - (-0.25)(-0.5) = 0.25\\
> S = (I - P_T)^{-1} &= \frac{1}{0.25}\begin{pmatrix}0.5 & 0.25\\ 0.5 & 0.75\end{pmatrix} = \begin{pmatrix}2 & 1\\ 2 & 3\end{pmatrix} && \text{adjugate formula}\\
> v = S\mathbf 1 &= \begin{pmatrix}2 & 1\\ 2 & 3\end{pmatrix}\begin{pmatrix}1\\ 1\end{pmatrix} = \begin{pmatrix}3\\ 5\end{pmatrix}
> \end{aligned}
> $$
>
> From 2 units:
>
> $$
> v_2 = 5 \text{ days}
> $$

> [!NOTE]
>
> **Q. Consider a discrete time Markov Chain with state space $\boldsymbol{\{a, b, c, d, e\}}$ and transition matrix $\boldsymbol{P =} \begin{pmatrix}\boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0.8} & \boldsymbol{0.2} & \boldsymbol{0}\\ \boldsymbol{0} & \boldsymbol{0.4} & \boldsymbol{0.6} & \boldsymbol{0} & \boldsymbol{0}\\ \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{1}\\ \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{1} & \boldsymbol{0}\\ \boldsymbol{0} & \boldsymbol{0.8} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0.2}\end{pmatrix}$.** *(Fall 2020 final)*
>
> **(a) What is $\boldsymbol{P\{X_{2022} = b \mid X_{2020} = e\}}$?**
>
> Two steps: row $e$ of $P$ times column $b$ of $P$, in the state order $a, b, c, d, e$:
>
> $$
> P\{X_{2022} = b \mid X_{2020} = e\} = P^{(2)}_{eb} = (0, 0.8, 0, 0, 0.2)\begin{pmatrix}0\\ 0.4\\ 0\\ 0\\ 0.8\end{pmatrix} = 0.48
> $$
>
> **(b) What is $\boldsymbol{P\{X_2 = c, X_4 = e \mid X_1 = b\}}$?**
>
> By the Markov property it is $p_{bc}P^{(2)}_{ce}$, with $P^{(2)}_{ce}$ row $c$ of $P$ times column $e$ of $P$:
>
> $$
> \begin{aligned}
> P^{(2)}_{ce} &= (0, 0, 0, 0, 1)\begin{pmatrix}0\\ 0\\ 1\\ 0\\ 0.2\end{pmatrix} = 0.2\\
> P\{X_2 = c, X_4 = e \mid X_1 = b\} &= p_{bc}P^{(2)}_{ce} = 0.6 \cdot 0.2 = 0.12
> \end{aligned}
> $$
>
> **(c) What is the period for state $\boldsymbol{c}$?**
>
> The transition diagram:
>
> <img src="assets/chap2-fall2020.svg" alt="transition diagram" />
>
> $$
> \begin{aligned}
> b \to c \to e \to b, \text{ no arrow out} &\implies \{b, c, e\} \text{ closed}\\
> p_{dd} = 1 &\implies \{d\} \text{ closed}\\
> a \to c, d,\ \text{no arrow into } a &\implies \{a\} \text{ not closed} \implies \text{transient} && \text{finite chain}\\
> c \to e \to b \to c,\ c \to e \to e \to b \to c &\implies d(c) = \gcd(3, 4) = 1 && \text{loop lengths } 3, 4
> \end{aligned}
> $$
>
> **(d) Find approximately $\boldsymbol{P\{X_{100} = b \mid X_0 = c\}}$.**
>
> $C = \{b, c, e\}$ is finite, closed and irreducible, hence positive recurrent: $\pi^C$ exists and is unique. $C$ is aperiodic by (c), so $P^{(n)}_{cb} \to \pi^C_b$. Balance of $\pi^C$ at $c$ and $e$ (the one at $b$ is dropped), in terms of $\pi^C_b$:
>
> $$
> \begin{aligned}
> \pi^C_c &= 0.6\pi^C_b && \text{balance at } c\\
> \pi^C_e &= \pi^C_c + 0.2\pi^C_e \implies \pi^C_e = \tfrac{\pi^C_c}{0.8} = \tfrac34\pi^C_b && \text{balance at } e\\
> \pi^C_b + \pi^C_c + \pi^C_e &= \pi^C_b(1 + 0.6 + 0.75) = 1 \implies \pi^C_b = \tfrac{20}{47}\\
> \pi^C &= \left(\tfrac{20}{47}, \tfrac{12}{47}, \tfrac{15}{47}\right) && \text{on } b, c, e
> \end{aligned}
> $$
>
> so
>
> $$
> P\{X_{100} = b \mid X_0 = c\} \approx \pi^C_b = \frac{20}{47}
> $$
>
> **(e) Find approximately $\boldsymbol{P\{X_{100} = e \mid X_0 = a\}}$.**
>
> - $T = \{a\}$, $p_{aa} = 0$: from $a$ the chain enters $C$ at $c$ w.p. $p_{ac}$, or is absorbed at $d$
> - $S = 1$, $B = P_{TR}$, so $h_a = P(\text{absorbed in } C \mid X_0 = a) = p_{ac} = 0.8$
> - $C$ is aperiodic by (c)
>
> $$
> P\{X_{100} = e \mid X_0 = a\} \approx h_a\,\pi^C_e = 0.8 \cdot \frac{15}{47} = \frac{12}{47}
> $$
>
> **(f) Find approximately $\boldsymbol{P\{X_{100} = d \mid X_0 = b\}}$.**
>
> As $\{b, c, e\}$ is closed and $d \notin \{b, c, e\}$,
>
> $$
> P\{X_{100} = d \mid X_0 = b\} = 0
> $$
>
> **(g) Compute $\boldsymbol{E[T_b]}$, the expected time for the Markov chain to first return to state $\boldsymbol{b}$.**
>
> $$
> E[T_b] = m_b = \frac{1}{\pi^C_b} = \frac{47}{20}
> $$
>
> **(h) Compute $\boldsymbol{E[T_a]}$, the expected time for the Markov chain to first return to state $\boldsymbol{a}$.**
>
> As $p_{ia} = 0$ for all $i$, the chain never returns to $a$:
>
> $$
> E[T_a] = \infty
> $$

> [!NOTE]
>
> **Q. Assume the DTMC has state space $\boldsymbol{S = \{1, 2, 3, 4, 5, 6, 7\}}$ and transition probability matrix $\boldsymbol{P =} \begin{pmatrix}\boldsymbol{0.2} & \boldsymbol{0.8} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0}\\ \boldsymbol{0.5} & \boldsymbol{0.5} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0}\\ \boldsymbol{0.5} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0.5} & \boldsymbol{0}\\ \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0.8} & \boldsymbol{0} & \boldsymbol{0.2} & \boldsymbol{0} & \boldsymbol{0}\\ \boldsymbol{0} & \boldsymbol{1} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0}\\ \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{1}\\ \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{1} & \boldsymbol{0}\end{pmatrix}$.** *(Spring 2022 final)*
>
> **(a) Draw the transition diagram.**
>
> <img src="assets/chap2-spring2022.svg" alt="transition diagram" />
>
> **(b) Is the DTMC irreducible? If not, specify all communicating classes.**
>
> ❌: from the diagram in (a),
>
> $$
> \begin{aligned}
> 1 \rightleftarrows 2,\ 6 \rightleftarrows 7, \text{ no arrow out} &\implies \{1, 2\},\ \{6, 7\} \text{ closed classes}\\
> \text{no path returns to } 3, 4, 5 &\implies \{3\},\ \{4\},\ \{5\} \text{ not closed (transient)}
> \end{aligned}
> $$
>
> **(c) For each state $\boldsymbol{i \in S}$, find its period.**
>
> $$
> \begin{aligned}
> p_{11} = 0.2,\ p_{22} = 0.5 > 0 &\implies d(1) = d(2) = 1\\
> 6 \to 7 \to 6 \text{ only} &\implies d(6) = d(7) = 2\\
> P^{(n)}_{ii} = 0 \ \forall n \ge 1,\ i = 3, 4, 5 &\implies d(3) = d(4) = d(5) = \infty && \text{no return}
> \end{aligned}
> $$
>
> **(d) For each state $\boldsymbol{i \in S}$, find $\boldsymbol{E[T_{i,i}]}$, the expected time for the DTMC to return state $\boldsymbol{i}$, starting from $\boldsymbol{i}$. Adopt the convention that $\boldsymbol{E[T_{i,i}] = \infty}$ if state $\boldsymbol{i}$ is transient.**
>
> The closed class $\{1, 2\}$ is finite and irreducible, hence positive recurrent: $\pi$ on it exists, is unique, and $E[T_{i,i}] = m_i = \frac{1}{\pi_i}$. With two states, $a = p_{12} = 0.8$, $b = p_{21} = 0.5$:
>
> $$
> \begin{aligned}
> (\pi_1, \pi_2) &= \Big(\frac{b}{a + b}, \frac{a}{a + b}\Big) = \Big(\frac{0.5}{1.3}, \frac{0.8}{1.3}\Big) = \left(\tfrac{5}{13}, \tfrac{8}{13}\right) && \text{2 states}\\
> &\implies E[T_{11}] = \tfrac{13}{5}, \quad E[T_{22}] = \tfrac{13}{8}
> \end{aligned}
> $$
>
> The chain alternates $6 \to 7 \to 6$, and 3, 4, 5 are transient, so
>
> $$
> E[T_{66}] = E[T_{77}] = 2, \qquad E[T_{33}] = E[T_{44}] = E[T_{55}] = \infty
> $$
>
> **(e) Find two stationary distributions of the DTMC.**
>
> The finite chain has two closed classes, each positive recurrent, so $\pi$ exists but is not unique: $\pi$ of (d) on $\{1, 2\}$, or $\left(\frac12, \frac12\right)$ on $\{6, 7\}$ (doubly stochastic), 0 elsewhere:
>
> $$
> \left(\frac{5}{13}, \frac{8}{13}, 0, 0, 0, 0, 0\right) \quad \text{and} \quad \left(0, 0, 0, 0, 0, \frac12, \frac12\right)
> $$
>
> **(f) Find the $\boldsymbol{7 \times 7}$ matrix $\boldsymbol{\lim_{n\to\infty}P^n}$. When an entry $\boldsymbol{\lim_{n\to\infty}P^n_{ij}}$ does not exist, use "n" to mark that entry and explain why the entry does not exist.**
>
> With $T = \{3, 4, 5\}$ and each closed class made absorbing, $B = SP_{TR}$, $S = (I - P_T)^{-1}$. With $|T| = 3$, $S$ by cofactors:
>
> $$
> \begin{aligned}
> P_T &= \begin{pmatrix}0 & 0 & 0\\ 0.8 & 0 & 0.2\\ 0 & 0 & 0\end{pmatrix}, \qquad P_{TR} = \begin{pmatrix}0.5 & 0.5\\ 0 & 0\\ 1 & 0\end{pmatrix} && \text{into } \{1, 2\},\ \{6, 7\}\\
> I - P_T &= \frac{1}{10}A, \qquad A = \begin{pmatrix}10 & 0 & 0\\ -8 & 10 & -2\\ 0 & 0 & 10\end{pmatrix}\\
> C &= \begin{pmatrix}100 - 0 & -(-80 - 0) & 0 - 0\\ -(0 - 0) & 100 - 0 & -(0 - 0)\\ 0 - 0 & -(-20 - 0) & 100 - 0\end{pmatrix} = \begin{pmatrix}100 & 80 & 0\\ 0 & 100 & 0\\ 0 & 20 & 100\end{pmatrix} && C_{ij} = (-1)^{i+j}M_{ij}\\
> \det A &= 10 \cdot 100 + 0 \cdot 80 + 0 \cdot 0 = 1000 && \text{row 1 expansion}\\
> S &= 10A^{-1} = \frac{10}{1000}C^\top = \begin{pmatrix}1 & 0 & 0\\ 0.8 & 1 & 0.2\\ 0 & 0 & 1\end{pmatrix} && A^{-1} = \frac{C^\top}{\det A}\\
> B &= SP_{TR} = \begin{pmatrix}1 & 0 & 0\\ 0.8 & 1 & 0.2\\ 0 & 0 & 1\end{pmatrix}\begin{pmatrix}0.5 & 0.5\\ 0 & 0\\ 1 & 0\end{pmatrix} = \begin{pmatrix}0.5 & 0.5\\ 0.6 & 0.4\\ 1 & 0\end{pmatrix}
> \end{aligned}
> $$
>
> Column $\{1, 2\}$ of $B$ is $h = (h_3, h_4, h_5)^\top = (0.5, 0.6, 1)^\top$. As $\{1, 2\}$ is aperiodic, $\lim_nP^{(n)}_{ij} = h_i\pi_j$ for $j = 1, 2$, with $\pi$ from (d), and 0 for transient $j$:
>
> $$
> \begin{aligned}
> h_3(\pi_1, \pi_2) &= \tfrac12\left(\tfrac{5}{13}, \tfrac{8}{13}\right) = \left(\tfrac{5}{26}, \tfrac{4}{13}\right) && \text{row 3}\\
> h_4(\pi_1, \pi_2) &= \tfrac35\left(\tfrac{5}{13}, \tfrac{8}{13}\right) = \left(\tfrac{3}{13}, \tfrac{24}{65}\right) && \text{row 4}
> \end{aligned}
> $$
>
> $$
> \lim_nP^{(n)} = \begin{pmatrix}\frac{5}{13} & \frac{8}{13} & 0 & 0 & 0 & 0 & 0\\ \frac{5}{13} & \frac{8}{13} & 0 & 0 & 0 & 0 & 0\\ \frac{5}{26} & \frac{4}{13} & 0 & 0 & 0 & \text{n} & \text{n}\\ \frac{3}{13} & \frac{24}{65} & 0 & 0 & 0 & \text{n} & \text{n}\\ \frac{5}{13} & \frac{8}{13} & 0 & 0 & 0 & 0 & 0\\ 0 & 0 & 0 & 0 & 0 & \text{n} & \text{n}\\ 0 & 0 & 0 & 0 & 0 & \text{n} & \text{n}\end{pmatrix}
> $$
>
> The limits marked n do not exist, as $\{6, 7\}$ has period 2 and the chain enters 6 at a fixed parity:
>
> $$
> \begin{aligned}
> P^{(2k)}_{66} &= 1 \ne 0 = P^{(2k+1)}_{66}\\
> P^{(2k+1)}_{36} &= \tfrac12 \ne 0 = P^{(2k)}_{36} && 3 \to 6\\
> P^{(2k)}_{46} &= 0.8 \cdot 0.5 = 0.4 \ne 0 = P^{(2k+1)}_{46} && 4 \to 3 \to 6
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. Consider a Markov chain on state space $\boldsymbol{S = \{1, 2, 3, 4, 5\}}$ with transition probability matrix $\boldsymbol{P =} \begin{pmatrix}\boldsymbol{1} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0}\\ \boldsymbol{0.2} & \boldsymbol{0} & \boldsymbol{0.8} & \boldsymbol{0} & \boldsymbol{0}\\ \boldsymbol{0} & \boldsymbol{0.4} & \boldsymbol{0} & \boldsymbol{0.6} & \boldsymbol{0}\\ \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0.3} & \boldsymbol{0} & \boldsymbol{0.7}\\ \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{1}\end{pmatrix}$. (States are ordered 1, 2, 3, 4, 5.)** *(Tut 6)*
>
> **(a) Draw the state transition diagram (or describe it in words).**
>
> <img src="assets/chap2-tut6.svg" alt="transition diagram" />
>
> **(b) Identify all communication classes. For each class, determine whether it is transient or recurrent.**
>
> From the diagram in (a):
>
> $$
> \begin{aligned}
> p_{11} = p_{55} = 1 &\implies \{1\},\ \{5\} \text{ closed} \implies \text{positive recurrent} && \text{finite chain}\\
> 2 \rightleftarrows 3 \rightleftarrows 4 &\implies \{2, 3, 4\} \text{ one class}\\
> 2 \to 1,\ 4 \to 5 &\implies \{2, 3, 4\} \text{ not closed} \implies \text{transient} && \text{finite chain}
> \end{aligned}
> $$
>
> **(c) Compute the probability that, starting from state 3, the chain is eventually absorbed in state 5.**
>
> With $T = \{2, 3, 4\}$ and $R = \{1, 5\}$, the absorption probabilities are $B = SP_{TR}$, $S = (I - P_T)^{-1}$. With $|T| = 3$, $S$ by cofactors:
>
> $$
> \begin{aligned}
> P_T &= \begin{pmatrix}0 & 0.8 & 0\\ 0.4 & 0 & 0.6\\ 0 & 0.3 & 0\end{pmatrix}, \qquad P_{TR} = \begin{pmatrix}0.2 & 0\\ 0 & 0\\ 0 & 0.7\end{pmatrix}\\
> I - P_T &= \frac{1}{10}A, \qquad A = \begin{pmatrix}10 & -8 & 0\\ -4 & 10 & -6\\ 0 & -3 & 10\end{pmatrix}\\
> C &= \begin{pmatrix}100 - 18 & -(-40 - 0) & 12 - 0\\ -(-80 - 0) & 100 - 0 & -(-30 - 0)\\ 48 - 0 & -(-60 - 0) & 100 - 32\end{pmatrix} = \begin{pmatrix}82 & 40 & 12\\ 80 & 100 & 30\\ 48 & 60 & 68\end{pmatrix}\\
> \det A &= 10 \cdot 82 + (-8) \cdot 40 + 0 \cdot 12 = 500 && \text{row 1 expansion}\\
> S &= 10A^{-1} = \frac{10}{500}C^\top = \frac{1}{50}\begin{pmatrix}82 & 80 & 48\\ 40 & 100 & 60\\ 12 & 30 & 68\end{pmatrix} && A^{-1} = \frac{C^\top}{\det A}\\
> B &= SP_{TR} = \frac{1}{50}\begin{pmatrix}82 & 80 & 48\\ 40 & 100 & 60\\ 12 & 30 & 68\end{pmatrix}\begin{pmatrix}0.2 & 0\\ 0 & 0\\ 0 & 0.7\end{pmatrix}\\
> &= \frac{1}{50}\begin{pmatrix}16.4 & 33.6\\ 8 & 42\\ 2.4 & 47.6\end{pmatrix} = \begin{pmatrix}0.328 & 0.672\\ 0.16 & 0.84\\ 0.048 & 0.952\end{pmatrix}
> \end{aligned}
> $$
>
> From 3 (the row of state 3, the column of state 5):
>
> $$
> b_{3,5} = 0.84
> $$
>
> **(d) Find the expected number of steps until absorption starting from state 3.**
>
> With $S$ from (c):
>
> $$
> v = S\mathbf 1 = \frac{1}{50}\begin{pmatrix}82 & 80 & 48\\ 40 & 100 & 60\\ 12 & 30 & 68\end{pmatrix}\begin{pmatrix}1\\ 1\\ 1\end{pmatrix} = \frac{1}{50}\begin{pmatrix}210\\ 200\\ 110\end{pmatrix} = \begin{pmatrix}4.2\\ 4\\ 2.2\end{pmatrix}, \qquad v_3 = 4
> $$

## 6. Time Reversible Markov Chains

- **Reversed chain**: a positive recurrent chain started from $\pi$ and run backward is again a Markov chain, with

  $$
  \begin{aligned}
  q_{ij} = P(X_{n-1} = j \mid X_n = i) &= \frac{P(X_{n-1} = j)\,P(X_n = i \mid X_{n-1} = j)}{P(X_n = i)}\\
  &= \frac{\pi_jp_{ji}}{\pi_i}
  \end{aligned}
  $$

- ==**Time reversible**==: $q_{ij} = p_{ij}$, i.e. the flow balances on every edge (==**detailed balance**==). Summing over $i$ gives stationarity:

  $$
  \pi_ip_{ij} = \pi_jp_{ji} \ \ \forall i, j \implies \sum_{i \in E}\pi_ip_{ij} = \pi_j\sum_{i \in E}p_{ji} = \pi_j
  $$

  - often the quickest way to find $\pi$: solve the balance edge by edge
  - a guessed distribution $\pi$ and transition matrix $Q$ with $\pi_ip_{ij} = \pi_jq_{ji}$ for all $i, j$ $\implies$ $\pi$ is stationary and $Q$ is the reversed chain
- ==**Birth–death chain**== ($\pm 1$ moves: $i \to i + 1$ w.p. $\lambda_i$, $i \to i - 1$ w.p. $\mu_i$), positive recurrent: reversible, since between two moves $i \to i + 1$ there is exactly one move $i + 1 \to i$:

  $$
  \pi_i\lambda_i = \pi_{i+1}\mu_{i+1} \implies \pi_j = \pi_0\prod_{k=0}^{j-1}\frac{\lambda_k}{\mu_{k+1}}, \qquad \sum_{j \ge 0}\pi_j = 1
  $$

- ==**Ehrenfest model**== ($M$ molecules, $i$ of them in the first urn, one moves at a time):

  $$
  \lambda_i = \frac{M - i}{M}, \quad \mu_i = \frac iM \implies \pi = \text{Bino}\Big(M, \frac12\Big)
  $$

> [!NOTE]
>
> **Q. (A reversible random walk) Consider the random walk on $\boldsymbol{\{0, 1, \dots, M\}}$ with $\boldsymbol{p_{0,1} = \alpha_0 = 1 - p_{0,0}}$, $\boldsymbol{p_{i,i+1} = \alpha_i = 1 - p_{i,i-1}}$ for $\boldsymbol{1 \le i \le M - 1}$, $\boldsymbol{p_{M,M} = \alpha_M = 1 - p_{M,M-1}}$ (all the $\boldsymbol{\alpha_i}$'s are in $\boldsymbol{(0, 1)}$).**
>
> **Calculate the limiting probabilities.** *(slide example, Chen's slides)*
>
> - finite and irreducible (every $0 < \alpha_i < 1$), hence positive recurrent: $\pi$ exists and is unique
> - birth–death: $\lambda_i = \alpha_i$ up, $\mu_i = 1 - \alpha_i$ down, hence reversible
> - detailed balance on each edge $(i, i + 1)$: $\pi_i\lambda_i = \pi_{i+1}\mu_{i+1}$
>
> $$
> \begin{aligned}
> \pi_j &= \pi_0\prod_{k=0}^{j-1}\frac{\lambda_k}{\mu_{k+1}} = \pi_0\prod_{k=0}^{j-1}\frac{\alpha_k}{1 - \alpha_{k+1}}, \quad j = 1, \dots, M && \text{detailed balance}\\
> \pi_0 &= \Big[1 + \sum_{j=1}^{M}\prod_{k=0}^{j-1}\frac{\alpha_k}{1 - \alpha_{k+1}}\Big]^{-1} && \textstyle\sum_{j=0}^{M}\pi_j = 1
> \end{aligned}
> $$
>
> The chain is also aperiodic ($p_{00} = 1 - \alpha_0 > 0$), so these are the limiting probabilities:
>
> $$
> \lim_nP^{(n)}_{ij} = \pi_j \ \text{ for every } i
> $$

> [!NOTE]
>
> **Q. Consider two boxes, labelled $\boldsymbol{A}$ and $\boldsymbol{B}$. Initially, there are no balls in box $\boldsymbol{A}$ and $\boldsymbol{k}$ balls in box $\boldsymbol{B}$.**
>
> **Each minute, one of the $\boldsymbol{k}$ balls is chosen uniformly at random and moved to the opposite box. Let $\boldsymbol{X_n}$ denote the number of balls in box $\boldsymbol{A}$ at time $\boldsymbol{n}$.** *(Tut 5, slide example)*
>
> **(a) Find the transition probabilities of the Markov chain $\boldsymbol{(X_n)_{n \ge 0}}$ and show that it is reversible in equilibrium.**
>
> The chosen ball is in $B$, which holds $k - i$ balls, or in $A$, which holds $i$:
>
> $$
> p_{i,i+1} = \lambda_i = \frac{k-i}{k}, \qquad p_{i,i-1} = \mu_i = \frac ik
> $$
>
> A finite irreducible birth–death chain (Ehrenfest with $M = k$), hence positive recurrent with a unique $\pi$.
>
> Detailed balance $\pi_i\lambda_i = \pi_{i+1}\mu_{i+1}$ on each edge $(i, i + 1)$:
>
> $$
> \begin{aligned}
> \pi_j &= \pi_0\prod_{l=0}^{j-1}\frac{\lambda_l}{\mu_{l+1}} = \pi_0\prod_{l=0}^{j-1}\frac{k - l}{l + 1} = \binom kj\pi_0 && \text{detailed balance}\\
> \implies \pi &= \text{Bino}\left(k, \tfrac12\right) && \textstyle\pi_j \propto \binom kj,\ \sum_{j=0}^{k}\binom kj = 2^k
> \end{aligned}
> $$
>
> This $\pi$ satisfies detailed balance on every edge, so the chain is reversible in equilibrium.
>
> **(b) Let $\boldsymbol{T = \inf\{n \ge 1 : X_n = 0\}}$ be the next time that all $\boldsymbol{k}$ balls are again in box $\boldsymbol{B}$. Find $\boldsymbol{E[T]}$.**
>
> The finite irreducible chain is positive recurrent, and $\pi_0 = 2^{-k}$ is the $\text{Bino}(k, \frac12)$ pmf at 0:
>
> $$
> E[T] = m_0 = \frac{1}{\pi_0} = 2^k
> $$

> [!NOTE]
>
> **Q. A gang of thieves decides to commit a robbery every week. The gang only robs one of three possible targets: Art museums, Banks, or Casinos, which they conveniently denote by $\boldsymbol{\{A, B, C\}}$.**
>
> **The places they rob follow a Markov chain with the following transition probability matrix: $\boldsymbol{P =} \begin{pmatrix}\boldsymbol{\frac12} & \boldsymbol{\frac14} & \boldsymbol{\frac14}\\ \boldsymbol{\frac34} & \boldsymbol{0} & \boldsymbol{\frac14}\\ \boldsymbol{\frac38} & \boldsymbol{\frac18} & \boldsymbol{\frac12}\end{pmatrix}$.** *(Tut 5)*
>
> **(a) Find the stationary distribution of this Markov chain.**
>
> The chain is finite and irreducible ($A \to B \to C \to A$), hence positive recurrent: $\pi$ exists and is unique. Balance at $B$ and $C$ (the one at $A$ is dropped), in terms of $\pi_A$:
>
> $$
> \begin{aligned}
> \pi_B &= \tfrac14\pi_A + \tfrac18\pi_C \implies 8\pi_B - \pi_C = 2\pi_A && \text{balance at } B\\
> \pi_C &= \tfrac14\pi_A + \tfrac14\pi_B + \tfrac12\pi_C \implies -\pi_B + 2\pi_C = \pi_A && \text{balance at } C\\
> \begin{pmatrix}\pi_B\\ \pi_C\end{pmatrix} &= \begin{pmatrix}8 & -1\\ -1 & 2\end{pmatrix}^{-1}\begin{pmatrix}2\\ 1\end{pmatrix}\pi_A\\
> &= \frac{1}{16 - 1}\begin{pmatrix}2 & 1\\ 1 & 8\end{pmatrix}\begin{pmatrix}2\\ 1\end{pmatrix}\pi_A && \text{adjugate formula}\\
> &= \frac{1}{15}\begin{pmatrix}5\\ 10\end{pmatrix}\pi_A = \begin{pmatrix}\frac13\\ \frac23\end{pmatrix}\pi_A\\
> \pi_A + \pi_B + \pi_C &= \pi_A\left(1 + \tfrac13 + \tfrac23\right) = 1 \implies \pi_A = \tfrac12\\
> (\pi_A, \pi_B, \pi_C) &= \left(\frac12, \frac16, \frac13\right)
> \end{aligned}
> $$
>
> **(b) Is the Markov chain reversible?**
>
> ✅: detailed balance holds for every pair:
>
> $$
> \begin{aligned}
> \pi_Ap_{AB} &= \tfrac12 \cdot \tfrac14 = \tfrac18 = \tfrac16 \cdot \tfrac34 = \pi_Bp_{BA}\\
> \pi_Bp_{BC} &= \tfrac16 \cdot \tfrac14 = \tfrac{1}{24} = \tfrac13 \cdot \tfrac18 = \pi_Cp_{CB}\\
> \pi_Ap_{AC} &= \tfrac12 \cdot \tfrac14 = \tfrac18 = \tfrac13 \cdot \tfrac38 = \pi_Cp_{CA}
> \end{aligned}
> $$
>
> **(c) Assuming the Markov chain is in stationarity, suppose the current robbery is at a bank. What is the probability that the robbery two weeks ago was also at a bank?**
>
> By Bayes' rule, with $X_{n-2} \sim \pi$ and $P(X_n = B) = \pi_B$ (stationarity):
>
> $$
> \begin{aligned}
> P(X_{n-2} = B \mid X_n = B) &= \frac{\pi_BP^{(2)}_{BB}}{\pi_B} = P^{(2)}_{BB} && \text{Bayes}\\
> &= \left(\tfrac34, 0, \tfrac14\right)\begin{pmatrix}\frac14\\ 0\\ \frac18\end{pmatrix} = \frac{7}{32} && \text{C-K}
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. A single bulb is necessary to light a given room. When the bulb in use fails, it is replaced by a new one at the beginning of the next day.**
>
> **Let $\boldsymbol{X_n}$ equal $\boldsymbol{i}$ if the bulb in use at the beginning of day $\boldsymbol{n}$ is in its $\boldsymbol{i}$th day of use (that is, if its present age is $\boldsymbol{i}$). For instance, if a bulb fails on day $\boldsymbol{n - 1}$, then a new bulb will be put in use at the beginning of day $\boldsymbol{n}$ and so $\boldsymbol{X_n = 1}$.**
>
> **If we suppose that each bulb, independently, fails on its $\boldsymbol{i}$th day of use with probability $\boldsymbol{p_i}$, $\boldsymbol{i \ge 1}$, then it is easy to see that $\boldsymbol{\{X_n, n \ge 1\}}$ is a Markov chain.** *(Chen's slides)*
>
> - $L$: a bulb's lifetime, $P(L = i) = p_i$
> - a bulb of age $i$ fails that day w.p. $P(L = i \mid L \ge i) = \frac{p_i}{P(L \ge i)}$
>
> $$
> p_{i,1} = \frac{p_i}{P(L \ge i)}, \qquad p_{i,i+1} = 1 - \frac{p_i}{P(L \ge i)}
> $$
>
> Guess that in the reversed chain the age counts down:
>
> $$
> q_{1,i} = p_i, \qquad q_{i,i-1} = 1
> $$
>
> Checking $\pi_ip_{ij} = \pi_jq_{ji}$ on both kinds of moves:
>
> $$
> \begin{aligned}
> \pi_ip_{i,1} &= \pi_1q_{1,i} \implies \pi_i\frac{p_i}{P(L \ge i)} = \pi_1p_i && \text{move } i \to 1\\
> &\implies \pi_i = \pi_1P(L \ge i)\\
> \pi_ip_{i,i+1} &= \pi_1P(L \ge i)\Big(1 - \frac{p_i}{P(L \ge i)}\Big) = \pi_1\big(P(L \ge i) - p_i\big) && \text{move } i \to i + 1\\
> &= \pi_1P(L \ge i + 1) = \pi_{i+1}q_{i+1,i}\\
> \textstyle\sum_{i=1}^{\infty}\pi_i &= \pi_1\textstyle\sum_{i=1}^{\infty}P(L \ge i) = \pi_1E[L] = 1 && \text{tail sum}
> \end{aligned}
> $$
>
> so the guess is consistent, and
>
> $$
> \pi_i = \frac{P(L \ge i)}{E[L]}, \quad i \ge 1
> $$

> [!NOTE]
>
> **Q. (Inspection paradox) For the bulb chain in stationarity, the lifetime of the bulb in use is $\boldsymbol{\textbf{age} + \textbf{residual} - 1}$. Show that $\boldsymbol{E_\pi[\textbf{age}] + E_\pi[\textbf{residual}] - 1 = \frac{E[L^2]}{E[L]} \ge E[L]}$.** *(Chen's slides)*
>
> - age $\sim \pi$, with $\pi_i = \frac{P(L \ge i)}{E[L]}$ from the bulb question
> - by time reversal the residual life has the law of the age (the reversed chain counts down), so residual $\sim \pi$ too
>
> $$
> \begin{aligned}
> \sum_{i=1}^{\infty}iP(L \ge i) &= \sum_{j=1}^{\infty}p_j\sum_{i=1}^{j}i && \text{swap sums}\\
> &= \sum_{j=1}^{\infty}p_j\frac{j(j + 1)}{2} = \frac{E[L^2] + E[L]}{2}\\
> E_\pi[\text{age}] + E_\pi[\text{residual}] - 1 &= 2\sum_{i=1}^{\infty}i\,\frac{P(L \ge i)}{E[L]} - 1 && \text{both} \sim \pi\\
> &= \frac{E[L^2] + E[L]}{E[L]} - 1 = \frac{E[L^2]}{E[L]}\\
> &\ge \frac{(E[L])^2}{E[L]} = E[L] && \mathrm{Var}(L) \ge 0
> \end{aligned}
> $$
>
> The bulb found in use is longer than a typical bulb on average: long bulbs cover more days.

## 7. Applications

### 7.1 Gambler's Ruin

- **Reaching $\boldsymbol{N}$ before 0**: $h_i = P(\text{reach } N \text{ before } 0 \mid X_0 = i)$, $q = 1 - p$, $r = \frac qp$, $h_0 = 0$, $h_N = 1$. Total probability over the first play. With $X_1 = k$ fixed, the chain restarts from $k$:

  $$
  \begin{aligned}
  h_i &= \sum_{k = i \pm 1}p_{ik}\,P(\text{reach } N \text{ before } 0 \mid X_1 = k, X_0 = i) && \text{first play}\\
  &= ph_{i+1} + qh_{i-1} && \text{Markov property}\\
  \iff p(h_{i+1} - h_i) &= q(h_i - h_{i-1}) && p + q = 1\\
  \implies h_{i+1} - h_i &= r^ih_1 && h_0 = 0\\
  \implies h_i &= h_1\sum_{k=0}^{i-1}r^k && \text{summing}
  \end{aligned}
  $$

  and $h_N = 1$ fixes $h_1$:

  $$
  h_i = \begin{cases}\dfrac{1 - r^i}{1 - r^N} & p \ne \frac12\\[1mm] \dfrac iN & p = \frac12\end{cases}, \qquad P(\text{ruin}) = 1 - h_i
  $$

- **Infinitely rich adversary**:

  $$
  \lim_{N \to \infty}P(\text{ruin}) = \begin{cases}r^i & p > \frac12\\ 1 & p \le \frac12\end{cases}
  $$

- **Shifting the scale** gives hitting probabilities between transient states. With $N = 7$ and $p = 0.4$, hitting 1 before 7 from 3 is hitting 0 before 6 from 2:

  $$
  f_{3,1} = 1 - \frac{1 - 1.5^2}{1 - 1.5^6} = 0.8797 = \frac{s_{3,1}}{s_{1,1}}
  $$

> [!NOTE]
>
> **Q. (Gambler's Ruin) At each play, a gambler wins \$1 with probability 0.4 and loses \$1 with probability 0.6. The gambler stops when his fortune reaches either \$0 or \$10. Suppose his initial fortune is \$5.**
>
> **Calculate the probability that his fortune reaches \$10 before it reaches \$0.**
>
> **Hint: Recall that, in class, for the symmetric case $\boldsymbol{p = 0.5}$, we defined $\boldsymbol{P_i = P(\textbf{reach \$10 before \$0} \mid \textbf{starting from \$}i)}$ and used $\boldsymbol{P_i = 0.5P_{i+1} + 0.5P_{i-1}}$, $\boldsymbol{P_0 = 0}$, $\boldsymbol{P_{10} = 1}$. Use the analogous recursion for the present asymmetric case.** *(Quiz 1 Thursday)*
>
> Conditioning on the first play: a gambler's ruin with $p = 0.4$, $q = 0.6$, $N = 10$, $r = \frac qp = \frac32$, and $P_i = h_i$:
>
> $$
> \begin{aligned}
> P_i &= 0.4P_{i+1} + 0.6P_{i-1}, \quad 1 \le i \le 9, \quad P_0 = 0,\ P_{10} = 1 && \text{first play}\\
> P_i = h_i &= \frac{1 - r^i}{1 - r^{10}} && \text{gambler's ruin}\\
> P_5 &= \frac{1 - r^5}{(1 - r^5)(1 + r^5)} = \frac{1}{1 + \left(\frac32\right)^5} && 1 - r^{10} = (1 - r^5)(1 + r^5)\\
> &= \frac{1}{1 + \frac{243}{32}} = \frac{32}{275} \approx 0.116
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. (Gambler's ruin problem) Suppose a gambler has 1 dollar in pocket at time 0. Each time, he is equally likely to win or lose 1 dollar.** *(Chen's slides)*
>
> **(a) What is the probability that the gambler wins $\boldsymbol{n}$ dollars before ruin (lose all his money)?**
>
> The wealth $X(t) \in \{0, \dots, n\}$ is absorbed at 0 and $n$. Conditioning on the first step, with $p = \frac12$:
>
> $$
> \begin{aligned}
> h_i &= \tfrac12h_{i-1} + \tfrac12h_{i+1}, \quad h_0 = 0,\ h_n = 1 && \text{first step}\\
> h_i &= \frac in && \text{equal differences}\\
> h_1 &= \frac1n
> \end{aligned}
> $$
>
> **(b) Exercise: the same with $\boldsymbol{P(X(t+1) = i + 1 \mid X(t) = i) = 0.4}$.**
>
> With $r = \frac qp = \frac{0.6}{0.4} = \frac32$:
>
> $$
> \begin{aligned}
> h_1 &= \frac{1 - r}{1 - r^n} = \frac{1 - \frac32}{1 - \left(\frac32\right)^n} && h_i = \tfrac{1 - r^i}{1 - r^n}\\
> &= \frac{-\frac12}{\frac{2^n - 3^n}{2^n}} = \frac{2^{n-1}}{3^n - 2^n}
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. Suppose in the gambler's ruin problem that the probability of winning a bet depends on the gambler's present fortune. Specifically, suppose that $\boldsymbol{\alpha_i}$ is the probability that the gambler wins a bet when his or her fortune is $\boldsymbol{i}$.**
>
> **Given that the gambler's initial fortune is $\boldsymbol{i}$ ($\boldsymbol{0 \le i \le N}$), let $\boldsymbol{P_i}$ denote the probability that the gambler's fortune reaches $\boldsymbol{N}$ before 0.** *(2024 midterm)*
>
> **(a) i. Derive a formula that relates $\boldsymbol{P_i}$ to $\boldsymbol{P_{i-1}}$ and $\boldsymbol{P_{i+1}}$.**
>
> With $A = \{\text{reach } N \text{ before } 0\}$, $p_{i,i+1} = \alpha_i$, $p_{i,i-1} = 1 - \alpha_i$: total probability over the first bet. With $X_1 = k$ fixed, the chain restarts from $k$:
>
> $$
> \begin{aligned}
> P_i &= \sum_{k = i \pm 1}p_{ik}\,P(A \mid X_1 = k, X_0 = i) && \text{first bet}\\
> &= \alpha_iP_{i+1} + (1 - \alpha_i)P_{i-1}, \quad 1 \le i \le N - 1 && \text{Markov property}\\
> P_0 &= 0, \quad P_N = 1 && \text{boundaries}
> \end{aligned}
> $$
>
> **ii. Using the same approach as in the gambler's ruin problem, solve the equation of part (i) for $\boldsymbol{P_i}$.**
>
> Let $\beta_i = \frac{1 - \alpha_i}{\alpha_i}$, $c_0 = 1$ and $c_k = \prod_{l=1}^{k}\beta_l$:
>
> $$
> \begin{aligned}
> \alpha_i(P_{i+1} - P_i) &= (1 - \alpha_i)(P_i - P_{i-1}) && P_i = \alpha_iP_i + (1 - \alpha_i)P_i \text{ in (i)}\\
> P_{i+1} - P_i &= \beta_i(P_i - P_{i-1})\\
> P_i - P_{i-1} &= \beta_{i-1}\cdots\beta_1(P_1 - P_0) = c_{i-1}P_1 && \text{iterating}\\
> P_i &= (c_0 + \cdots + c_{i-1})P_1 && \text{summing, } P_0 = 0\\
> 1 = P_N &= (c_0 + \cdots + c_{N-1})P_1\\
> \implies P_i &= \frac{c_0 + c_1 + \cdots + c_{i-1}}{c_0 + c_1 + \cdots + c_{N-1}}
> \end{aligned}
> $$
>
> **iii. Suppose that $\boldsymbol{i}$ balls are initially in urn 1 and $\boldsymbol{N - i}$ are in urn 2, and suppose that at each stage one of the $\boldsymbol{N}$ balls is randomly chosen, taken from whichever urn it is in, and placed in the other urn. Find the probability that the first urn becomes empty before the second.**
>
> - $k$: the balls in urn 2, starting at $N - i$
> - urn 1 empties first $\iff$ $k$ reaches $N$ before 0: the $\alpha_k$ gambler's ruin of (ii) from $N - i$
> - $k \to k + 1$ when the chosen ball is in urn 1
>
> $$
> \begin{aligned}
> \alpha_k = \frac{N-k}{N} &\implies \beta_k = \frac{k}{N-k}\\
> c_k = \frac{1 \cdot 2 \cdots k}{(N-1)(N-2)\cdots(N-k)} &= \frac{k!\,(N-1-k)!}{(N-1)!} = \binom{N-1}{k}^{-1}\\
> \implies P_{N-i} &= \frac{\sum_{k=0}^{N-i-1}\binom{N-1}{k}^{-1}}{\sum_{k=0}^{N-1}\binom{N-1}{k}^{-1}}
> \end{aligned}
> $$
>
> **(b) Consider $\boldsymbol{n + 1}$ vertices on a circle numbered as $\boldsymbol{0, 1, \dots, n}$ clockwise. A particle moves among these vertices as follows. At each step it moves one step either in the clockwise direction with probability $\boldsymbol{0 < p < 1}$ or the counterclockwise direction with probability $\boldsymbol{q = 1 - p}$.**
>
> **Starting at a specified vertex, say vertex 0, let $\boldsymbol{T}$ be the time of the first return to vertex 0. Find the probability that all vertices have been visited by time $\boldsymbol{T}$. (Hint: use a first-step analysis.)**
>
> - $A$: all vertices visited by $T$
> - $\tau_j$: the hitting time of $j$
> - $r = \frac qp$
> - first step to 1: then $A \iff$ $n$ before 0, a gambler's ruin with $N = n$ from fortune 1
> - first step to $n$: then $A \iff$ 1 before $0 \equiv n + 1$
>   - with fortune $=$ vertex $- 1$: a gambler's ruin with $N = n$ from fortune $n - 1$, ruined
>
> $$
> \begin{aligned}
> P(A) &= p\,P(\tau_n < \tau_0 \mid X_0 = 1) + q\,P(\tau_1 < \tau_0 \mid X_0 = n) && \text{first step}\\
> &= p\,h_1 + q\,(1 - h_{n-1}) && \text{gambler's ruin, } N = n\\
> &= p\,\frac{1 - r}{1 - r^n} + q\left(1 - \frac{1 - r^{n-1}}{1 - r^n}\right) && h_i = \tfrac{1 - r^i}{1 - r^n}\\
> &= p\,\frac{1 - r}{1 - r^n} + q\,\frac{r^{n-1}(1 - r)}{1 - r^n} && r^{n-1} - r^n = r^{n-1}(1 - r)\\
> &= \frac{1 - r}{1 - r^n}\left(p + qr^{n-1}\right), \quad r \ne 1\\
> P(A) &= \tfrac12 \cdot \tfrac1n + \tfrac12\left(1 - \tfrac{n-1}{n}\right) = \frac1n, \quad p = \frac12 && h_i = \tfrac in
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. Consider four equidistant points marked on a circle with numbers 0, 1, 2 and 3. A wolf is laid at point 0. A sheep is going to occupy one of the remaining points and stay there forever.**
>
> **The wolf takes a random walk on the circle. This means that it goes in each step with probability $\boldsymbol{\frac12}$ to one of the two neighbouring points. If this is its first visit at a point where there is the sheep, the wolf eats the poor sheep.**
>
> **For $\boldsymbol{n \ge 0}$, let $\boldsymbol{X_n}$ be the position of the wolf after $\boldsymbol{n}$ moves.** *(Fall 2023 final)*
>
> **(a) Explain briefly that $\boldsymbol{\{X_n, n \ge 0\}}$ is a discrete time Markov chain.**
>
> With $\xi_n = \pm1$ w.p. $\frac12$, i.i.d. and independent of $X_0, \dots, X_{n-1}$,
>
> $$
> X_n = X_{n-1} + \xi_n \pmod 4
> $$
>
> is a function $f(X_{n-1}, \xi_n)$, so $\{X_n\}$ is a DTMC.
>
> **(b) Give the transition matrix of the chain.**
>
> From (a), $p_{i,\, i \pm 1 \bmod 4} = \frac12$:
>
> $$
> P = \begin{pmatrix}0 & \frac12 & 0 & \frac12\\ \frac12 & 0 & \frac12 & 0\\ 0 & \frac12 & 0 & \frac12\\ \frac12 & 0 & \frac12 & 0\end{pmatrix}
> $$
>
> **(c) Calculate $\boldsymbol{P(X_3 = 1, X_1 = 3)}$.**
>
> From $X_0 = 0$, $\mu_1(3) = p_{03}$, and $P^{(2)}_{31}$ is row 3 of $P$ times column 1 of $P$:
>
> $$
> \begin{aligned}
> P^{(2)}_{31} &= \left(\tfrac12, 0, \tfrac12, 0\right)\begin{pmatrix}\frac12\\ 0\\ \frac12\\ 0\end{pmatrix} = \tfrac12\\
> P(X_3 = 1, X_1 = 3) &= \mu_1(3)P^{(2)}_{31} = p_{03}P^{(2)}_{31} = \tfrac12 \cdot \tfrac12 = \tfrac14 && \text{gaps}
> \end{aligned}
> $$
>
> **(d) Calculate $\boldsymbol{P(X_3 = 1, X_2 \ne 1, X_1 \ne 1)}$.**
>
> Since $X_1 \in \{1, 3\}$ and $X_2 \in \{0, 2\}$:
>
> $$
> \begin{aligned}
> P(X_3 = 1, X_2 \ne 1, X_1 \ne 1) &= P(X_3 = 1, X_1 = 3) && X_1 \ne 1 \iff X_1 = 3\\
> &= \tfrac14 && \text{by (c)}
> \end{aligned}
> $$
>
> **(e) Find the best point for the sheep to occupy, that is the point which has the largest probability that the wolf visits it last. If the best point does not exist, explain the reason.**
>
> **Hint. Let $\boldsymbol{p_k}$ be the probability that the wolf visits point $\boldsymbol{k}$ last ($\boldsymbol{k = 1, 2, 3}$). Find a system of equations for the $\boldsymbol{p_k}$s.**
>
> - 1 is last $\iff$ the wolf reaches 2 before 1
> - first move $0 \to 1$ (w.p. $\frac12$): 1 is not last
> - first move $0 \to 3$ (w.p. $\frac12$), then:
>   - $3 \to 2$ (w.p. $\frac12$): 1 is last
>   - $3 \to 0$ (w.p. $\frac12$): back at 0, so 1 is last w.p. $p_1$ again
>
> The system for the $p_k$:
>
> $$
> \begin{aligned}
> p_1 &= \tfrac12 \cdot 0 + \tfrac12\left(\tfrac12 \cdot 1 + \tfrac12p_1\right) \implies p_1 = \tfrac13 && \text{two moves}\\
> p_3 &= p_1 && \text{symmetry } 1 \leftrightarrow 3\\
> p_1 + p_2 + p_3 &= 1 && \text{exhaustive}
> \end{aligned}
> $$
>
> The first is the fair gambler's ruin on the path $1 - 0 - 3 - 2$, $N = 3$, from fortune 1 (point 0): $h_1 = \frac1N = \frac13$.
>
> $$
> p_1 = p_3 = \tfrac13, \qquad p_2 = 1 - \tfrac23 = \tfrac13
> $$
>
> ❌ No best point: each point is visited last w.p. $\frac13$.

### 7.2 PageRank

- ==**PageRank**==: a random surfer follows a uniformly chosen link on each page, and a page's PageRank is its stationary probability.

> [!NOTE]
>
> **Q. Suppose that you type "healthy food store" into a search engine. Each of the five web pages, A, B, C, D, E, contains the relevant information on the subject.**
>
> **Suppose that A has links to B and C, B has links to A and D, C has link to D and E, D has link to A, B, and C, E has link to B.**
>
> **Compute the "PageRank" of these five web pages.** *(slide example, course notes)*
>
> The random surfer follows a uniformly chosen link at each click, $p_{ij} = \frac{1}{\text{links of } i}$, so on the states A–E
>
> $$
> P = \begin{pmatrix}0 & \frac12 & \frac12 & 0 & 0\\ \frac12 & 0 & 0 & \frac12 & 0\\ 0 & 0 & 0 & \frac12 & \frac12\\ \frac13 & \frac13 & \frac13 & 0 & 0\\ 0 & 1 & 0 & 0 & 0\end{pmatrix}
> $$
>
> The ranks are the stationary $\pi$ (the long-run proportion of clicks on each page), unique as the finite chain is irreducible ($A \to B \to D \to C \to E \to B$, $D \to A$), hence positive recurrent. Balance at D, A, C and E (the one at B is dropped), in terms of $\pi_D$:
>
> $$
> \begin{aligned}
> \pi_D &= \tfrac12\pi_B + \tfrac12\pi_C \implies \pi_B = 2\pi_D - \pi_C && \text{balance at } D\\
> \pi_A &= \tfrac12\pi_B + \tfrac13\pi_D = \tfrac43\pi_D - \tfrac12\pi_C && \text{balance at } A\\
> \pi_C &= \tfrac12\pi_A + \tfrac13\pi_D = \pi_D - \tfrac14\pi_C \implies \pi_C = \tfrac45\pi_D && \text{balance at } C\\
> &\implies \pi_A = \tfrac43\pi_D - \tfrac25\pi_D = \tfrac{14}{15}\pi_D, \quad \pi_B = \tfrac65\pi_D\\
> \pi_E &= \tfrac12\pi_C = \tfrac25\pi_D && \text{balance at } E\\
> \pi_A + \cdots + \pi_E &= \pi_D \cdot \tfrac{14 + 18 + 12 + 15 + 6}{15} = 1 \implies \pi_D = \tfrac{15}{65}\\
> \pi &= \tfrac{1}{65}(14, 18, 12, 15, 6) = (0.215,\ 0.277,\ 0.185,\ 0.231,\ 0.092)
> \end{aligned}
> $$
>
> which ranks the pages $B > D > A > C > E$.

### 7.3 Branching Processes

- ==**Branching process**==: each individual independently has $j$ offspring w.p. $P_j$ (mean $\mu$, variance $\sigma^2$). The generation sizes form a Markov chain on $\{0, 1, 2, \dots\}$ with 0 absorbing, each a random sum of the previous one:

  $$
  X_n = \sum_{i=1}^{X_{n-1}}Z_i, \qquad X_0 = 1
  $$

- **Moments**: conditioning on $X_{n-1}$,

  $$
  E[X_n \mid X_{n-1}] = \mu X_{n-1}, \qquad \mathrm{Var}(X_n \mid X_{n-1}) = \sigma^2X_{n-1}
  $$

  so by the tower property and the conditional variance formula

  $$
  E[X_n] = \mu^n, \qquad \mathrm{Var}(X_n) = \sigma^2\mu^{n-1} + \mu^2\mathrm{Var}(X_{n-1})
  $$

  $$
  \mathrm{Var}(X_n) = \begin{cases}\sigma^2\mu^{n-1}\dfrac{1 - \mu^n}{1 - \mu} & \mu \ne 1\\[1mm] n\sigma^2 & \mu = 1\end{cases}
  $$

- **Extinction**: conditioning on $X_1 = j$, all $j$ lines must die out, each independently w.p. $\pi_0$:

  $$
  \pi_0 = \sum_{j=0}^{\infty}P_j\pi_0^j = G(\pi_0)
  $$

  The extinction probability $\pi_0$ is the smallest root in $[0, 1]$, and

  $$
  P(\text{extinction} \mid X_0 = k) = \pi_0^k, \qquad P_0 > 0: \ \pi_0 = 1 \iff \mu \le 1
  $$

  > $P_0 = 0$, $P_1 = 1$: every individual has exactly one child, $X_n \equiv X_0$, so $\pi_0 = 0$ although $\mu = 1$.

> [!NOTE]
>
> **Q. Bacteria reproduce by cell division. In a unit of time, a bacterium will either die (with probability 0.25), stay the same (with probability 0.25), or split into 2 parts (with probability 0.5). The population starts with 100 bacteria at time $\boldsymbol{n = 0}$.** *(Tut 2, Chen's slides)*
>
> **(a) Compute the Expectation and Variance of $\boldsymbol{X_n}$.**
>
> With $P_0 = P_1 = \frac14$ and $P_2 = \frac12$,
>
> $$
> \begin{aligned}
> \mu &= 0 \cdot \frac14 + 1 \cdot \frac14 + 2 \cdot \frac12 = \frac54\\
> \sigma^2 &= E[Z^2] - \mu^2 = \frac14 + 4 \cdot \frac12 - \frac{25}{16} = \frac94 - \frac{25}{16} = \frac{11}{16}
> \end{aligned}
> $$
>
> and, as the $X_0 = 100$ bacteria start 100 independent lines,
>
> $$
> \begin{aligned}
> E[X_n] &= 100\,\mu^n = 100\left(\frac54\right)^n\\
> \mathrm{Var}(X_n) &= 100\,\sigma^2\mu^{n-1}\frac{1 - \mu^n}{1 - \mu} && \text{independent lines}\\
> &= 100 \cdot \frac{11}{16}\left(\frac54\right)^{n-1}\frac{1 - \left(\frac54\right)^n}{1 - \frac54}\\
> &= 275\left(\frac54\right)^{n-1}\left[\left(\frac54\right)^n - 1\right] && 100 \cdot \tfrac{11}{16} \cdot 4 = 275\\
> &= 220\left[\left(\frac54\right)^{2n} - \left(\frac54\right)^n\right] && 275\left(\tfrac54\right)^{n-1} = 220\left(\tfrac54\right)^n
> \end{aligned}
> $$
>
> **(b) Compute the extinction probability for the population.**
>
> With $G(s) = \frac14 + \frac14s + \frac12s^2$ and $\mu = \frac54 > 1$:
>
> $$
> \begin{aligned}
> s = G(s) &\iff s = \tfrac14 + \tfrac14s + \tfrac12s^2\\
> &\iff 2s^2 - 3s + 1 = 0 && \times 4\\
> &\iff (2s - 1)(s - 1) = 0\\
> \pi_0 &= \tfrac12 && \text{smallest root}\\
> P(\text{extinction}) &= \pi_0^{100} = 2^{-100} && X_0 = 100 \text{ independent lines}
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. If $\boldsymbol{P_0 = \frac12}$, $\boldsymbol{P_1 = \frac14}$, $\boldsymbol{P_2 = \frac14}$, then determine $\boldsymbol{\pi_0}$.** *(Chen's slides)*
>
> With $G(s) = \frac12 + \frac14s + \frac14s^2$ and $\mu = \frac14 + 2 \cdot \frac14 = \frac34 \le 1$:
>
> $$
> \begin{aligned}
> s = G(s) &\iff s = \tfrac12 + \tfrac14s + \tfrac14s^2\\
> &\iff s^2 - 3s + 2 = 0 && \times 4\\
> &\iff (s - 1)(s - 2) = 0\\
> \pi_0 &= 1 && \text{smallest root}
> \end{aligned}
> $$
