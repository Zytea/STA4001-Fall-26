# Chap 4: Continuous-Time Markov Chains

## Exam Facts

> **On the paper**:
>
> - $Q = G$
> - infinitesimal (transition) rates $q_{ij} = \nu_{ij} = \lambda_{ij} = G_{ij}$
> - holding rates $\nu_i = q_i = \lambda(i) = \lambda_i = -G_{ii}$
> - time spent in $i$: $T_i = H_i$
> - embedded (jump) chain: matrix $J$
> - $P(t) = P_t$, $P_{ij}(t) = P_t(i, j)$
> - birth and death rates $\lambda_n$, $\mu_n$: $G_{n,n+1}$, $G_{n,n-1}$
> - utilization $\rho_r = \theta_r$ unless the paper defines $\rho$
> - $n \wedge s = \min(n, s)$

### 1. CTMC: states $E$, generator $G$

**Stem**

- In state $i$ independent Expo clocks run, one per possible event
- the first to ring moves the chain (a race: first time, who is first)

$$
\begin{aligned}
\textbf{rates: } &G_{ij} = \text{total rate of the clocks that take } i \text{ to } j \quad (j \ne i)\\
\textbf{holding rate: } &\lambda_i = \sum_{j \ne i}G_{ij} = -G_{ii}\text{; time in } i\text{: } H_i \sim \text{Expo}(\lambda_i)\text{, mean } 1/\lambda_i\\
\textbf{jump matrix: } &\text{next state } j \text{ w.p. } J_{ij} = G_{ij} / \lambda_i\text{, independent of } H_i\text{; } \ J_{ii} = 0\\
\textbf{generator: } &G = (G_{ij}), \quad G_{ij} = \lambda_iJ_{ij} \ (j \ne i), \quad G_{ii} = -\lambda_i \quad \text{(rows sum to 0)}
\end{aligned}
$$

**1.1 $G$ given: diagram, absorbing $i$, $\hat J$, $P'(0+)$**
$$
\begin{aligned}
\textbf{rate diagram: } &\text{arrow } i \to j \text{ labelled } G_{ij} \text{ for each } G_{ij} > 0\\
\textbf{absorbing } \boldsymbol{i}\textbf{: } &\lambda_i = 0\text{: row } i \text{ of } G \text{ is } 0, \ J_{ii} = 1\\
\textbf{uniformization: } &\hat\lambda = \max_{i \in E}\lambda_i \text{ for every state}, \quad \hat J = I + G / \hat\lambda\\
\boldsymbol{P'_{i,j}(0+)}\textbf{: } &= G_{ij}\text{: row } i \text{ of } G\text{, the diagonal entry too} \quad (G = P'_0)
\end{aligned}
$$

**1.2 story given: states, clocks**
$$
\begin{aligned}
\textbf{states: } &\text{enough to tell which clocks run (number in the system; who is busy)}\\
\textbf{equal clocks: } &k \text{ equal Expo clocks running: } k \times \text{the rate of one}\\
\textbf{CTMC? } &\text{✓: Expo clocks, memoryless} \implies \text{Expo}(\lambda_i) \text{ in } i\text{, then } j \text{ w.p. } J_{ij}\\
\textbf{define a chain: } &\text{give } X(t)\text{, the state space } E \text{ and the rates (or } G\text{, or the diagram)}
\end{aligned}
$$

### 2. Transition probabilities: $P_t(i, j) = P(X_{s+t} = j \mid X_s = i)$

**Stem**
$$
\begin{aligned}
\boldsymbol{P_t}\textbf{: } &P_0 = I\text{; each row of } P_t \text{ sums to 1; } \ P_{t+s} = P_tP_s \ \text{(C–K)}\\
\textbf{Kolmogorov: } &P'_t = P_tG \ \text{(forward)} = GP_t \ \text{(backward)}; \quad \text{at } t = 0\text{: } \ G = P'_0\\
\textbf{long run: } &P_t(i, j) \to \pi_j \text{ for every } i \quad \text{(every row of } P_t \to \pi)
\end{aligned}
$$

**2.1 $P_t$ given: $K$, $L$, $h(t)$**
$$
\begin{aligned}
\boldsymbol{K}\textbf{, } \boldsymbol{L}\textbf{: } &\text{put } t = 0\text{: diagonal entries} = 1\text{, the others} = 0 \quad (P_0 = I)\\
\boldsymbol{h(t)}\textbf{: } &h(t) = 1 - \text{(the rest of its row)}\\
\boldsymbol{P(X_{t+s} = j)}\textbf{: } &\text{entry } j \text{ of the row vector } \big(P(X_t = i)\big)_{i \in E}\,P_s \ \ (\text{C–K; } s = \text{time gap})\\
\textbf{stationary: } &\text{let } t \to \infty \text{ in any row: } \ \pi_j = \lim_{t \to \infty}P_t(i, j)\\
\textbf{in between: } &P(X_s = k \mid X_0 = i, X_t = j) = \frac{P_s(i, k)\,P_{t-s}(k, j)}{P_t(i, j)} \ \text{(Markov)}\\
\boldsymbol{G}\textbf{: } &G = P'_0\text{: differentiate each entry of } P_t\text{, put } t = 0\\
\textbf{mean time in } \boldsymbol{i}\textbf{: } &H_i \sim \text{Expo}(\lambda_i)\text{: } \ E[H_i] = 1/\lambda_i, \quad \lambda_i = -G_{ii} = -P'_0(i, i)
\end{aligned}
$$

**2.2 $G$ given, 2 states: $P_t$, $\pi$**
$$
\begin{aligned}
\textbf{generator: } &G = \begin{pmatrix}-\lambda & \lambda\\ \mu & -\mu\end{pmatrix} \quad \text{(state 0: working, state 1: failed)}\\
\textbf{forward: } &P'_t = P_tG\text{, column 0; } \ P_t(i, 1) = 1 - P_t(i, 0)\text{:}\\
&P'_t(i, 0) = -\lambda P_t(i, 0) + \mu P_t(i, 1) = \mu - (\lambda + \mu)P_t(i, 0)\\
\textbf{solve: } &y' = b - ay \implies y(t) = \frac ba + \Big(y(0) - \frac ba\Big)e^{-at}; \ \ y(0) = P_0(i, 0)\\
\boldsymbol{P_t(0, 0)}\textbf{: } &\text{working at } t\text{, from working: } \ \frac{\mu}{\lambda + \mu} + \frac{\lambda}{\lambda + \mu}e^{-(\lambda + \mu)t}\\
\boldsymbol{P_t(1, 0)}\textbf{: } &\text{working at } t\text{, from failed: } \ \frac{\mu}{\lambda + \mu}\big(1 - e^{-(\lambda + \mu)t}\big)\\
\textbf{long run: } &t \to \infty\text{: } \ \pi_0 = \frac{\mu}{\lambda + \mu} \ \text{(working)}, \ \ \pi_1 = \frac{\lambda}{\lambda + \mu} \quad (\text{balance: } \lambda\pi_0 = \mu\pi_1)\\
\textbf{up, down: } &H_0 \sim \text{Expo}(\lambda)\text{, } H_1 \sim \text{Expo}(\mu)\text{: mean up } 1/\lambda\text{, down } 1/\mu
\end{aligned}
$$

### 3. Stationary $\pi$: the long run

**Stem**
$$
\begin{aligned}
\textbf{exists: } &\text{finite + irreducible} \implies \text{positive recurrent} \implies \pi \text{ exists, unique}\\
\textbf{equations: } &\pi G = 0, \quad \sum_{i \in E}\pi_i = 1\\
\textbf{balance at } \boldsymbol{i}\textbf{: } &\pi_i\lambda_i = \sum_{j \ne i}\pi_jG_{ji} \quad \text{(rate out = rate in)}\\
\textbf{time in } \boldsymbol{j}\textbf{: } &\text{long-run proportion (fraction) of time} = \pi_j = \lim_{t \to \infty}P_t(i, j)\\
&\text{(the limiting = steady-state = stationary probability of } j)\\
\textbf{PASTA: } &\text{Poisson arrivals see time averages: one finds the chain in } j \text{ w.p. } \pi_j\\
\textbf{Little: } &L = \lambda_{\text{eff}}W\text{: average number} = \text{rate who enter} \times \text{average time}
\end{aligned}
$$

**3.1 find $\pi$: answer in this order**
$$
\begin{aligned}
\textbf{1. exists: } &\text{finite + irreducible: name a loop, e.g. } 1 \to 2 \to 3 \to 2 \to 1\\
\textbf{2. balance: } &\text{one equation per state; drop one, write every } \pi_i \text{ in terms of}\\
&\text{one } \pi_k\text{, normalize}\\
\textbf{infinite } \boldsymbol{E}\textbf{: } &\text{irreducible + non-explosive (rates bounded) + a probability solution}\\
&\text{of } \pi G = 0 \implies \text{positive recurrent; that solution is the unique } \pi
\end{aligned}
$$

**3.2 use $\pi$: rates, average value**
$$
\begin{aligned}
\textbf{leaves } \boldsymbol{i}\textbf{: } &\pi_i\lambda_i \text{ times per unit time}\\
\textbf{rate } \boldsymbol{i \to j}\textbf{: } &\pi_iG_{ij} \text{ transitions per unit time}\\
\textbf{average value: } &\pi r = \sum_{k \in E}\pi_k\,r(k), \quad r(k) = \text{value in state } k\\
\textbf{embedded chain: } &\pi^JJ = \pi^J\text{: } \ \pi_i = \frac{\pi^J_i / \lambda_i}{\sum_{k \in E}\pi^J_k / \lambda_k}, \quad \pi^J_i = \frac{\pi_i\lambda_i}{\sum_{k \in E}\pi_k\lambda_k}
\end{aligned}
$$

**▸ 3.3 priority repair: machine 1 first**
$$
\begin{aligned}
\textbf{states: } &\text{1 repairperson, machine 1 first; fail } \lambda_i\text{, repair } \mu_i\text{; 0: both up;}\\
&\text{1, 2: only that one down; 3: both down (2 waits; memoryless)}\\
\textbf{rates: } &G_{01} = G_{23} = \lambda_1, \ G_{02} = G_{13} = \lambda_2, \ G_{10} = G_{32} = \mu_1, \ G_{20} = \mu_2\\
\textbf{stationary } \boldsymbol{\pi}\textbf{: } &\text{exists: finite + irreducible } (0 \to 1 \to 3 \to 2 \to 0)\\
\textbf{solve in order: } &\pi_1 = \frac{\lambda_1\pi_0}{\mu_1 + \lambda_2} \ \text{(at 1)}, \quad \pi_2 = \frac{(\lambda_1 + \lambda_2)\pi_0 - \mu_1\pi_1}{\mu_2} \ \text{(at 0)},\\
&\pi_3 = \frac{\lambda_2\pi_1 + \lambda_1\pi_2}{\mu_1} \ \text{(at 3)}\text{; then } \sum_{k=0}^{3}\pi_k = 1\\
\textbf{machine 2 down: } &\pi_2 + \pi_3 \quad \text{(exact: write this)}\\
\textbf{tutorial's key: } &\frac{\lambda_2(\lambda_1 + \mu_1)}{\lambda_2(\lambda_1 + \mu_1) + \mu_1\mu_2} \ \ \text{(not exact: add it as a remark)}
\end{aligned}
$$

**▸ 3.4 repair in $k$ phases**
$$
\begin{aligned}
\textbf{chain: } &W \xrightarrow{\lambda} R_1 \xrightarrow{\mu_1} \cdots R_k \xrightarrow{\mu_k} W \quad (W\text{: working, } R_i\text{: in repair phase } i)\\
\textbf{stationary } \boldsymbol{\pi}\textbf{: } &\text{exists: finite + irreducible (the cycle). Balance at } R_i\text{:}\\
&\mu_i\pi_{R_i} = \mu_{i-1}\pi_{R_{i-1}} = \cdots = \mu_1\pi_{R_1} = \lambda\pi_W \implies \pi_{R_i} = \frac{\lambda}{\mu_i}\pi_W\\
\textbf{time working: } &\pi_W = \Big(1 + \sum_{j=1}^{k}\frac{\lambda}{\mu_j}\Big)^{-1}; \qquad \textbf{in phase } \boldsymbol{i}\textbf{: } \pi_{R_i}
\end{aligned}
$$

**▸ 3.5 service in 2 phases, each $\text{Expo}(\mu)$**
$$
\begin{aligned}
\textbf{model: } &\text{state } k = \text{number of service phases left in the system, } k \ge 0\text{:}\\
&\lceil k/2 \rceil \text{ customers, the one in service with 2 phases left } (k \text{ even) or 1}\\
\textbf{rates: } &G_{k,k+2} = \lambda \ (\text{an arrival brings 2 phases}), \quad G_{k,k-1} = \mu \ (k \ge 1)\\
&G_{00} = -\lambda, \quad G_{kk} = -(\lambda + \mu) \ (k \ge 1)\\
\textbf{rate diagram: } &k - 1 \xleftarrow{\ \mu\ } k \xrightarrow{\ \lambda\ } k + 2 \ \text{ at every } k \ \ (\text{no } \mu \text{ arrow out of 0})\\
\textbf{criterion: } &\text{irreducible } (k \to k + 2 \to k + 1 \to k)\text{, non-explosive (rates} \le \lambda + \mu)\\
&\text{so positive recurrent} \iff \pi G = 0 \text{ has a probability solution}\\
\textbf{cuts: } &\text{cut } k \mid k + 1\text{: up } (k - 1 \to k + 1, \ k \to k + 2) = \text{down } (k + 1 \to k)\\
&\lambda(\pi_{k-1} + \pi_k) = \mu\pi_{k+1}, \ \ \pi_{-1} = 0 \ \ (\text{cut } k - \text{cut } (k{-}1)\text{: balance at } k)\\
\textbf{guess } \boldsymbol{x^k}\textbf{: } &f(x) = \mu x^2 - \lambda x - \lambda = 0\text{: } x_- < 0 < x_+ \ (f(0) < 0, \ x_+ + x_- > 0)\\
&\text{all solutions } Ax_+^k + Bx_-^k\text{; } \pi_{-1} = 0\text{: } \pi_k = c\big(x_+^{k+1} - x_-^{k+1}\big) > 0\\
\textbf{if and only if: } &\sum_{k \ge 0}\pi_k < \infty \Leftrightarrow x_+ < 1 \Leftrightarrow f(1) = \mu - 2\lambda > 0 \Leftrightarrow \frac\lambda\mu < \frac12
\end{aligned}
$$

**▸ 3.6.1 agents $\mu_A \ne \mu_B$: states, $G$, $\lambda_i$, $J$**

- Calls $\text{PP}(\lambda)$, $A$ takes one that finds both free
- rates $\mu_A$, $\mu_B$, $\sigma = \mu_A + \mu_B$
- 3 lines: 1 caller waits, abandons at rate $\gamma$ (none: 0)
- both busy when I call: $\bbox[#1F3864,1pt]{\color{white}{\boldsymbol{\to}\,\textbf{chap 3 · 1.3}}}$

$$
\begin{aligned}
\textbf{states: } &0\text{; } A, B\text{: only that agent busy; 2: both busy; 3: both + one waiting}\\
\textbf{generator: } &\text{order } (0, A, B, 2, 3)\text{; diagram: one arrow per positive } G_{ij}
\end{aligned}
$$

$$
G = \begin{pmatrix}-\lambda & \lambda & 0 & 0 & 0\\ \mu_A & -(\mu_A + \lambda) & 0 & \lambda & 0\\ \mu_B & 0 & -(\mu_B + \lambda) & \lambda & 0\\ 0 & \mu_B & \mu_A & -(\sigma + \lambda) & \lambda\\ 0 & 0 & 0 & \sigma + \gamma & -(\sigma + \gamma)\end{pmatrix}
$$

$$
\begin{aligned}
\textbf{holding, jump: } &\lambda_i = -G_{ii}\text{: } \ (\lambda, \ \mu_A + \lambda, \ \mu_B + \lambda, \ \sigma + \lambda, \ \sigma + \gamma)\text{; } \ J_{ij} = G_{ij}/\lambda_i
\end{aligned}
$$

**▸ 3.6.2 agents $\mu_A \ne \mu_B$: $\pi$, rejected, $L$, $W$**
$$
\begin{aligned}
\textbf{stationary } \boldsymbol{\pi}\textbf{: } &\text{exists: finite + irreducible } (0 \to A \to 2 \to 3 \to 2 \to B \to 0)\text{:}\\
&\text{at 3: } (\sigma + \gamma)\pi_3 = \lambda\pi_2; \qquad \text{at } B\text{: } (\mu_B + \lambda)\pi_B = \mu_A\pi_2\\
&\text{at } A\text{: } (\mu_A + \lambda)\pi_A = \lambda\pi_0 + \mu_B\pi_2; \quad \text{at 0: } \lambda\pi_0 = \mu_A\pi_A + \mu_B\pi_B\\
\textbf{solve in order: } &\pi_3 = \frac{\lambda}{\sigma + \gamma}\pi_2, \quad \pi_B = \frac{\mu_A}{\mu_B + \lambda}\pi_2, \quad \pi_A = \frac{\mu_B}{\lambda}(\pi_B + \pi_2),\\
&\pi_0 = \frac{\mu_A\pi_A + \mu_B\pi_B}{\lambda}\text{; then } \pi_0 + \pi_A + \pi_B + \pi_2 + \pi_3 = 1\\
\textbf{rejected: } &\pi_3 \quad \text{(PASTA)}\\
\textbf{average number: } &L = \pi_A + \pi_B + 2\pi_2 + 3\pi_3 \quad \text{(number in the system} \times \pi)\\
\textbf{average time: } &\lambda_{\text{eff}} = \lambda(1 - \pi_3), \ \ W = L / \lambda_{\text{eff}} \quad \text{(Little, per accepted call)}
\end{aligned}
$$

### 4. Time reversible: detailed balance

**Stem**
$$
\begin{aligned}
\textbf{test: } &\text{time reversible} \iff \pi_iG_{ij} = \pi_jG_{ji} \text{ for all } i \ne j\\
\textbf{so: } &\text{a probability } \pi \text{ that solves detailed balance is the stationary } \pi
\end{aligned}
$$

**4.1 at once: ✅, ❌, still reversible**
$$
\begin{aligned}
\textbf{✓, ✗ at once: } &\text{birth–death: ✓; } \ G_{ij} > 0 = G_{ji} \text{ for one pair: ✗}\\
\textbf{embedded chain: } &\text{the CTMC is reversible} \iff \text{its embedded chain is}\\
\textbf{independent parts: } &\text{each reversible} \implies \text{the vector chain is, } \pi(x) = \prod_{i=1}^{n}\pi^i(x_i)\\
\textbf{states cut off: } &\text{kept inside } A\text{: still reversible, } \ \pi^A_x = \frac{\pi_x}{\sum_{y \in A}\pi_y}, \ x \in A
\end{aligned}
$$

**▸ 4.2 workers & phones**
$$
\begin{aligned}
\textbf{model: } &\text{worker } i\text{: working} \xrightarrow{\lambda_i} \text{on the phone} \xrightarrow{\mu_i} \text{working} \ \ \text{(a phone each)}\\
\textbf{all working: } &\text{independent two-state chains: } \ \prod_{i=1}^{n}\frac{\mu_i}{\lambda_i + \mu_i}\\
\textbf{CTMC? } &\text{✓: independent Expo clocks, one per worker; the first to ring}\\
&\text{flips its } x_i\text{: rate } \lambda_i \ (x_i = 1\text{: working) or } \mu_i \ (x_i = 0)\\
\textbf{reversible? } &\text{✓: independent parts, each a two-state birth–death chain (✓)}\\
\textbf{a phone broken: } &\text{still reversible, cut off to } A = \text{not all on the phone:}\\
&P(\text{all working}) = \prod_{i=1}^{n}\frac{\mu_i}{\lambda_i + \mu_i} \Big/ \Big(1 - \prod_{i=1}^{n}\frac{\lambda_i}{\lambda_i + \mu_i}\Big)
\end{aligned}
$$

**▸ 4.3 hospital: type $i$ needs $w_i$ of the capacity $C$**

- Type $i$: $\text{PP}(\lambda_i)$, stays $\text{Expo}(\mu_i)$
- $\theta_i = \frac{\lambda_i}{\mu_i}$

$$
\begin{aligned}
\textbf{states: } &n = (n_1, \dots, n_k) \text{ with } \sum_{i=1}^{k}n_iw_i \le C \ \ (\text{the set } S)\\
\textbf{rates: } &G_{n,n+e_i} = \lambda_i \ (n + e_i \in S), \quad G_{n,n-e_i} = n_i\mu_i \quad (e_i\text{: one of type } i)\\
\boldsymbol{C = \infty}\textbf{: } &\text{independent M/M/}\infty \text{ (✓ reversible): } \pi(n) = \prod_{i=1}^{k}e^{-\theta_i}\frac{\theta_i^{n_i}}{n_i!}\\
\boldsymbol{C < \infty}\textbf{: } &\text{cut off to } S \text{ (still reversible): } \ \pi(n) = c\prod_{i=1}^{k}\frac{\theta_i^{n_i}}{n_i!}, \ \ n \in S \ \ (c\text{: sum 1})\\
\textbf{admitted: } &\text{type } i \text{ at rate } \lambda_i\sum_{n:\,n + e_i \in S}\pi(n) \ \text{(PASTA)}\\
\textbf{overall: } &\text{fraction admitted} = \text{(sum of these rates)} \,/\, \sum_{i=1}^{k}\lambda_i
\end{aligned}
$$

**▸ 4.4 $n$ servers $\mu_i$: an arrival takes an idle one at random**
$$
\begin{aligned}
\textbf{state: } &S = \text{set of busy servers (the } \mu_i \text{ differ: their number is not enough)}\\
\textbf{rates: } &G_{S,S \cup \{j\}} = \frac{\lambda}{n - \lvert S \rvert}, \quad G_{S,S \setminus \{j\}} = \mu_j \quad \text{(finite, irreducible via } \emptyset)\\
\textbf{reversible? } &\text{✓: } \pi(S) = c\,(n - \lvert S \rvert)!\prod_{i \in S}\frac{\lambda}{\mu_i} \text{ solves}\\
&\pi(S)\frac{\lambda}{n - \lvert S \rvert} = \pi(S \cup \{j\})\mu_j\text{; } \ c\text{: } \sum_{S \subseteq \{1, \dots, n\}}\pi(S) = 1 \ \ (2^n \text{ sets})
\end{aligned}
$$

### 5. Birth–death queue: $X(t)$ = number in the system

**Stem**

- Arrivals $\text{PP}(\lambda)$
- $s$ servers $\text{Expo}(\mu)$, $\mu = 1 /$ (mean service time) in $\lambda$'s unit (10 min: 6 per hour)
- $\theta = \lambda / \mu$
- only $n \to n \pm 1$ (birth–death)
- no limit: $K = \infty$

$$
\begin{aligned}
\textbf{rates: } &\text{up } G_{n,n+1} \text{ (one enters), down } G_{n,n-1} \text{ (one leaves)}\\
\boldsymbol{\pi_n}\textbf{: } &\text{detailed balance: } \ \pi_nG_{n,n+1} = \pi_{n+1}G_{n+1,n} \implies\\
&\pi_n = \pi_0\prod_{k=0}^{n-1}\frac{G_{k,k+1}}{G_{k+1,k}}, \qquad \sum_{n=0}^{K}\pi_n = 1\\
\textbf{average number: } &L = \sum_{n=0}^{K}n\,\pi_n \quad \text{(long-run average, the steady number)}\\
\textbf{rate who enter: } &\lambda_{\text{eff}} = \sum_{n=0}^{K}\pi_nG_{n,n+1} \quad \text{(throughput; those who stay)}\\
\textbf{average time: } &\text{in the system, per customer who enters: } \ W = L / \lambda_{\text{eff}} \ \text{(Little)}
\end{aligned}
$$

**5.1 rates: which queue**

One who sees $n$ enters w.p. $b_n = 1 - P(\text{he leaves})$: entries at rate $\lambda b_n$ (thinning).

| queue | up $G_{n,n+1}$ | down $G_{n,n-1}$ | exists | $\pi_n$ |
|-----------------------|--------|----------|------|---------|
| M/M/1 | $\lambda$ | $\mu$ | $\theta < 1$ | $(1 - \theta)\theta^n$ |
| M/M/$s$ | $\lambda$ | $\min(n, s)\mu$ | $\theta < s$ | $\bbox[#1F3864,1pt]{\color{white}{\boldsymbol{\to}\,\textbf{5.3.1}}}$ |
| M/M/$\infty$ | $\lambda$ | $n\mu$ | always | $e^{-\theta}\frac{\theta^n}{n!}$ |
| M/M/$s$/$K$: $K$ lines = $s$ + waiting | $\lambda$ ($n < K$) | $\min(n, s)\mu$ | always | $\bbox[#1F3864,1pt]{\color{white}{\boldsymbol{\to}\,\textbf{5.3.1}}}$ |
| enters w.p. $b_n$ (full: $b_K = 0$) | $\lambda b_n$ | $\min(n, s)\mu$ | always | $\bbox[#1F3864,1pt]{\color{white}{\boldsymbol{\to}\,\textbf{5.3.1}}}$ |
| joins w.p. $\frac{1}{n+1}$ | $\frac{\lambda}{n+1}$ | $\mu$ | always | $e^{-\theta}\frac{\theta^n}{n!}$ |
| $M$ machines, $s$ repairpersons | $(M - n)\lambda$ | $\min(n, s)\mu$ | always | $\bbox[#1F3864,1pt]{\color{white}{\boldsymbol{\to}\,\textbf{5.6}}}$ |
| births $(n + 1)\lambda$, deaths $n\mu$ | $(n + 1)\lambda$ | $n\mu$ | $\theta < 1$ | $(1 - \theta)\theta^n$ |

**5.2 chain: $E$, diagram, $\lambda_n$, $J$**
$$
\begin{aligned}
\textbf{birth–death? } &\text{✓: independent Expo clocks} \implies \text{CTMC; one arrival or one}\\
&\text{service end (failure, repair) at a time} \implies \text{only } n \to n \pm 1\\
\textbf{state space: } &E = \{0, 1, \dots, K\} \quad (\text{no room given: } K = \text{first } n \text{ with } b_n = 0)\\
\textbf{rate diagram: } &0 \underset{G_{10}}{\overset{G_{01}}{\rightleftarrows}} 1 \underset{G_{21}}{\overset{G_{12}}{\rightleftarrows}} 2 \ \cdots \ K \quad \text{(every arrow with its rate)}\\
\textbf{holding, jump: } &\lambda_n = G_{n,n+1} + G_{n,n-1} = -G_{nn}\text{: time in } n \sim \text{Expo}(\lambda_n)\text{;}\\
&J_{n,n\pm1} = G_{n,n\pm1} / \lambda_n\text{, others } 0 \quad (J_{01} = J_{K,K-1} = 1)
\end{aligned}
$$

**5.3.1 $\pi_n$: at most $K$**
$$
\begin{aligned}
\textbf{exists: } &\text{finite + irreducible } (0 \rightleftarrows \cdots \rightleftarrows K)\text{: positive recurrent, } \pi \text{ exists, unique}\\
\textbf{balance: } &\text{rate out = rate in, at } n\text{:}\\
&(G_{n,n+1} + G_{n,n-1})\pi_n = G_{n-1,n}\pi_{n-1} + G_{n+1,n}\pi_{n+1}\\
&\text{at 0: } G_{01}\pi_0 = G_{10}\pi_1; \qquad \text{at } K\text{: } G_{K,K-1}\pi_K = G_{K-1,K}\pi_{K-1}\\
\textbf{1 server: } &\pi_n = \pi_0\,\theta^n\,b_0b_1\cdots b_{n-1} \quad (\text{all enter: } \pi_n = \pi_0\theta^n)\\
\boldsymbol{s} \textbf{ servers: } &\text{all enter: } \ \pi_n = \pi_0\begin{cases}\frac{\theta^n}{n!}, & n < s\\ \frac{\theta^n}{s!\,s^{n-s}}, & s \le n \le K\end{cases}
\end{aligned}
$$

**5.3.2 $\pi_n$: no limit**
$$
\begin{aligned}
\textbf{exists: } &\iff \sum_{n \ge 0}\prod_{k=0}^{n-1}\frac{G_{k,k+1}}{G_{k+1,k}} < \infty \quad \text{(irreducible, non-explosive:}\\
&\text{rates bounded, or } \sum_{n \ge 0}1/G_{n,n+1} = \infty \text{ (e.g. births } (n + 1)\lambda))\\
\textbf{classify M/M/1: } &\theta < 1 \text{ positive recurrent, } \theta = 1 \text{ null recurrent, } \theta > 1 \text{ transient}\\
\textbf{show Poisson: } &\pi_{n+1} = \frac{\theta}{n + 1}\pi_n \Rightarrow \pi_n = \pi_0\frac{\theta^n}{n!}; \ \sum_{n \ge 0}\frac{\theta^n}{n!} = e^\theta \Rightarrow \pi_0 = e^{-\theta}\\
\textbf{M/M/}\boldsymbol{\infty}\textbf{: } &\text{number in the system} \sim \text{Poisson}(\theta)\text{: mean} = \text{variance} = \theta
\end{aligned}
$$

**5.4 averages: enter, rejected, wait**
$$
\begin{aligned}
\textbf{rate who enter: } &\lambda_{\text{eff}} = \lambda\sum_{n=0}^{K}\pi_nb_n\text{; } \ \text{only if all enter unless full: } \lambda(1 - \pi_K)\\
\textbf{proportion enter: } &\frac{\lambda_{\text{eff}}}{\lambda} = \sum_{n=0}^{K}\pi_nb_n \ \ \text{of potential customers (PASTA)}\\
\textbf{rejected: } &\text{(lost, blocked, who leave): proportion } 1 - \lambda_{\text{eff}} / \lambda\\
\textbf{average wait: } &\text{in the queue: } W_q = W - 1/\mu \quad \text{("waiting time": give both)}\\
\textbf{arrival sees } \boldsymbol{n}\textbf{: } &\text{w.p. } \pi_n \quad \text{(PASTA)}\\
\textbf{busy, full: } &\text{all servers busy: } \sum_{n \ge s}\pi_n\text{; full: } \pi_K\text{; empty: } \pi_0\\
\textbf{M/M/1: } &L = \frac{\theta}{1 - \theta} = \frac{\lambda}{\mu - \lambda}, \ \ W = \frac L\lambda = \frac{1}{\mu - \lambda}, \ \ P(X \ge k) = \theta^k
\end{aligned}
$$

**5.5 time to go up: $E[T_{i \to j}]$**
$$
\begin{aligned}
\textbf{one step up: } &T_{i \to i+1} = \text{time from } i \text{ to } i + 1\text{; condition on the first jump:}\\
&E[T_{i \to i+1}] = \frac{1}{G_{i,i+1}} + \frac{G_{i,i-1}}{G_{i,i+1}}E[T_{i-1 \to i}], \quad E[T_{0 \to 1}] = \frac{1}{G_{01}}\\
\boldsymbol{i} \textbf{ to } \boldsymbol{j}\textbf{: } &E[T_{i \to j}] = E[T_{i \to i+1}] + E[T_{i+1 \to i+2}] + \cdots + E[T_{j-1 \to j}]\\
\textbf{linear rates: } &\text{births } (i + 1)\lambda\text{, deaths } i\mu\text{: } \ E[T_{i \to i+1}] = \frac{1}{(i + 1)\lambda}\sum_{k=0}^{i}\Big(\frac\mu\lambda\Big)^k\\
\textbf{Yule: } &\text{births } i\lambda\text{, no deaths: } T_{i \to i+1} = H_i = \text{first of } i \text{ Expo}(\lambda) \sim \text{Expo}(i\lambda)
\end{aligned}
$$

**▸ 5.6 machines: working, failed, busy**

- $M$ machines, each works $\text{Expo}(\lambda)$ (machines that differ: $\bbox[#1F3864,1pt]{\color{white}{\boldsymbol{\to}\,\textbf{3.3}}}$)
- $s$ repairpersons (repairmen, servicemen), a repair takes $\text{Expo}(\mu)$
- failed = down = not in use

$$
\begin{aligned}
\textbf{chain: } &X(t) = \text{number failed: finite + irreducible, } \pi \text{ exists, unique;}\\
&E = \{0, \dots, M\}, \ \ G_{n,n+1} = (M - n)\lambda, \ \ G_{n,n-1} = \min(n, s)\,\mu\\
\boldsymbol{X} = \textbf{number up: } &G_{n,n-1} = n\lambda, \ \ G_{n,n+1} = \min(M - n, s)\,\mu \ \ (n \text{ up: } M - n \text{ failed})\\
\boldsymbol{\pi}\textbf{: } &\pi(n \text{ failed}) \propto \prod_{k=0}^{n-1}\frac{(M - k)\lambda}{\min(k + 1, s)\,\mu} \quad \text{(detailed balance)}\\
\boldsymbol{M = 2, s = 1}\textbf{: } &\pi \propto \Big(1, \frac{2\lambda}{\mu}, \frac{2\lambda^2}{\mu^2}\Big) \ \text{ for } 0, 1, 2 \text{ failed } (= 2, 1, 0 \text{ up})\\
\textbf{all working: } &\pi(\text{no machine failed}) = \pi_0 \quad (X = \text{number up: } \pi_M)\\
\textbf{average failed: } &L = \sum_{n=0}^{M}(\text{number failed in state } n)\,\pi_n; \ \ \textbf{average up: } M - L\\
\textbf{availability: } &\text{by symmetry, each machine works (average up)} / M \text{ of the time}\\
\textbf{repairpersons: } &\ge 1 \text{ busy: } 1 - \pi(\text{none failed})\text{; all } s \text{ busy: } \sum_{n=s}^{M}\pi(n \text{ failed})
\end{aligned}
$$

### 6. Several queues: station $r$ has effective arrival rate $\lambda_r$

**Stem**
$$
\begin{aligned}
\textbf{traffic equations: } &\lambda_r = \alpha_r + \sum_{k=1}^{R}\lambda_kp_{kr} \quad (\alpha_r\text{: from outside; } p_{kr}\text{: } k \text{ to } r)\\
\textbf{each station: } &\text{a queue } \bbox[#1F3864,1pt]{\color{white}{\boldsymbol{\to}\,\textbf{5}}} \text{ with arrival rate } \lambda_r\text{: } \ \theta_r = \lambda_r / \mu_r\text{, own } \pi^{(r)}\\
\textbf{together: } &\pi(n_1, \dots, n_R) = \prod_{r=1}^{R}\pi^{(r)}_{n_r} \quad \text{(product form)}\\
\textbf{averages: } &L = \sum_{r=1}^{R}L_r, \quad W = L \,/\, (\text{rate from outside}) \ \ \text{(Little)}
\end{aligned}
$$

**6.1 parallel: one queue per server**

- Jobs $\text{PP}(\lambda)$, each sent to server $r$ w.p. $p_r$
- servers $r = 1, \dots, R$: $\text{Expo}(\mu_r)$, each fits $K$ jobs (1 in service, $K - 1$ waiting)
- a job sent to a full server is rejected and leaves

$$
\begin{aligned}
\textbf{independent? } &\text{✓: a split (thinning): server } r \text{ gets its own PP}(\lambda p_r)\text{, independent}\\
&\text{of the others} \implies \text{independent M/M/1/}K \text{ queues, } \theta_r = \frac{\lambda p_r}{\mu_r}\\
\textbf{each queue: } &\text{finite + irreducible} \implies \pi^{(r)} \text{ exists; detailed balance:}\\
&\lambda p_r\pi^{(r)}_{n-1} = \mu_r\pi^{(r)}_n \implies \pi^{(r)}_n = \pi^{(r)}_0\theta_r^n \ \ (n \le K),\\
&\pi^{(r)}_0 = \frac{1 - \theta_r}{1 - \theta_r^{K+1}} \quad \Big(\theta_r = 1\text{: } \pi^{(r)}_n = \frac{1}{K + 1}\Big)\\
\textbf{rejected: } &\text{proportion} = \sum_{r=1}^{R}p_r\,\pi^{(r)}_K \quad \text{(PASTA at each server)}\\
\textbf{throughput: } &\lambda_{\text{eff}} = \sum_{r=1}^{R}\lambda p_r\big(1 - \pi^{(r)}_K\big) = \lambda\,(1 - \text{proportion rejected})\\
\textbf{average number: } &L = \sum_{r=1}^{R}L_r, \qquad L_r = \sum_{n=0}^{K}n\,\pi^{(r)}_n\\
\textbf{average time: } &\text{in the system, per job that enters: } \ W = L / \lambda_{\text{eff}} \ \text{(Little)}\\
\textbf{sees } \boldsymbol{n_r} \textbf{ at } \boldsymbol{r}\textbf{: } &\text{his time } T\text{: } \ E[T] = \sum_{r=1}^{R}p_r\,E[T \mid \text{sent to } r],\\
&E[T \mid \text{sent to } r] = \begin{cases}\frac{n_r + 1}{\mu_r}, & n_r < K \ \textbf{(memoryless)}\\ 0, & n_r = K \ \text{(rejected)}\end{cases}
\end{aligned}
$$

**6.2 series: tandem**

$\text{PP}(\lambda) \to$ station 1 ($\mu_1$) $\to$ station 2 ($\mu_2$) $\to$ out.
$$
\begin{aligned}
\textbf{arrival rates: } &\lambda_1 = \lambda_2 = \lambda\text{: station 1 is a stable M/M/1 } (\lambda < \mu_1) \text{ in steady state}\\
&\implies \text{its departure process is PP}(\lambda) \ \text{(Burke's theorem)}\\
&\implies \text{station 2 is an M/M/1 with arrivals PP}(\lambda); \ \ \theta_r = \frac{\lambda}{\mu_r} < 1\\
\textbf{stationary: } &\pi(n_1, n_2) = (1 - \theta_1)\theta_1^{n_1}(1 - \theta_2)\theta_2^{n_2} \ \ \text{(event: sum over its states)}\\
\textbf{average number: } &L = \frac{\lambda}{\mu_1 - \lambda} + \frac{\lambda}{\mu_2 - \lambda}; \quad \textbf{average time: } W = L / \lambda \ \text{(all enter)}\\
\textbf{station 1 empty, } &\text{one in service at 2: } \ E[\text{my time}] = \frac{1}{\mu_1} + \frac{\mu_1}{\mu_1 + \mu_2} \cdot \frac{1}{\mu_2} + \frac{1}{\mu_2}\\
&\text{(who is first: he is still at 2 when I come w.p. } \tfrac{\mu_1}{\mu_1 + \mu_2}\text{;}\\
&\text{strong memoryless: he then still needs Expo}(\mu_2))
\end{aligned}
$$

**6.3.1 feedback: $\lambda_r$, $\pi$, $L$, $W$**

$\text{PP}(\alpha) \to$ station 1 ($\mu_1$) $\to$ station 2 ($\mu_2$) $\to$ back to station 1 w.p. $p$, leaves w.p. $q = 1 - p$. $X = (X_1, X_2)$: numbers at the stations.
$$
\begin{aligned}
\textbf{arrival rates: } &\lambda_1 = \alpha + p\lambda_2, \ \lambda_2 = \lambda_1 \implies \lambda_1 = \lambda_2 = \frac\alpha q\\
\textbf{utilization: } &\theta_r = \frac{\lambda_r}{\mu_r} = \frac{\alpha}{q\mu_r} \qquad (\text{need } \theta_r < 1)\\
\textbf{stationary: } &\pi(n_1, n_2) = (1 - \theta_1)\theta_1^{n_1}(1 - \theta_2)\theta_2^{n_2} \quad (\text{product of M/M/1 forms})\\
\textbf{average number: } &L = \sum_{r=1}^{2}\frac{\theta_r}{1 - \theta_r}; \quad \textbf{average time: } W = \frac L\alpha \ \ (\alpha\text{: from outside})
\end{aligned}
$$

**6.3.2 feedback: irreducible, balance, verify $\pi$**
$$
\begin{aligned}
\textbf{irreducible: } &(n_1, n_2) \xrightarrow{\mu_1} \cdots \xrightarrow{\mu_1} (0, n_1 + n_2) \xrightarrow{q\mu_2} \cdots \xrightarrow{q\mu_2} (0, 0)\\
&(0, 0) \xrightarrow{\alpha} \cdots \xrightarrow{\alpha} (m_1 + m_2, 0) \xrightarrow{\mu_1} \cdots \xrightarrow{\mu_1} (m_1, m_2)\\
\textbf{flow balance: } &\text{at each state, rate out = rate in; four cases } (n_1, n_2 > 0)\text{:}
\end{aligned}
$$

$$
\begin{aligned}
\alpha\pi(0, 0) &= q\mu_2\pi(0, 1)\\
(\alpha + \mu_1)\pi(n_1, 0) &= \alpha\pi(n_1 - 1, 0) + q\mu_2\pi(n_1, 1) + p\mu_2\pi(n_1 - 1, 1)\\
(\alpha + \mu_2)\pi(0, n_2) &= \mu_1\pi(1, n_2 - 1) + q\mu_2\pi(0, n_2 + 1)\\
(\alpha + \mu_1 + \mu_2)\pi(n_1, n_2) &= \alpha\pi(n_1 - 1, n_2) + \mu_1\pi(n_1 + 1, n_2 - 1)\\
&\quad + q\mu_2\pi(n_1, n_2 + 1) + p\mu_2\pi(n_1 - 1, n_2 + 1)
\end{aligned}
$$

$$
\begin{aligned}
\textbf{guess: } &\pi(n_1, n_2) = (1 - \theta_1)\theta_1^{n_1}(1 - \theta_2)\theta_2^{n_2}, \ \ \theta_r = \frac{\lambda_r}{\mu_r} < 1, \ \lambda_r = \frac\alpha q\\
\textbf{verify: } &\text{divide each equation by } \pi(n_1, n_2) \text{ and use}\\
&\frac{\alpha}{\theta_1} = q\mu_1, \quad \frac{\mu_1\theta_1}{\theta_2} = \mu_2, \quad q\mu_2\theta_2 = \alpha, \quad \frac{p\mu_2\theta_2}{\theta_1} = p\mu_1\text{:}\\
&(n_1, n_2)\text{: } \ q\mu_1 + \mu_2 + \alpha + p\mu_1 = \alpha + \mu_1 + \mu_2 \ ✓\\
&(n_1, 0)\text{: } \ q\mu_1 + \alpha + p\mu_1 = \alpha + \mu_1 \ ✓ \qquad (0, 0)\text{: } \ q\mu_2\theta_2 = \alpha \ ✓\\
&(0, n_2)\text{: } \ \mu_2 + \alpha = \alpha + \mu_2 \ ✓ \qquad \sum_{n_1, n_2 \ge 0}\pi(n_1, n_2) = 1 \ ✓
\end{aligned}
$$

$$
\begin{aligned}
\textbf{pos. recurrent: } &\text{✓: irreducible, rates} \le \alpha + \mu_1 + \mu_2\text{, this } \pi \text{ solves } \pi G = 0
\end{aligned}
$$

**6.4 closed (CONWIP): $N$ jobs**

A job that leaves from the last station $e$ is at once replaced by a new job at station 1 (stations $r = 1, \dots, R$ with service means $m_r$, so $p_{e1} = 1$).
$$
\begin{aligned}
\textbf{visit ratios: } &\text{traffic equations with } \alpha_r = 0\text{: } \ \lambda_r = \sum_{k=1}^{R}\lambda_kp_{kr}\text{; set one } \lambda_r = 1\\
\textbf{loads: } &\theta_r = \lambda_rm_r\\
\textbf{stationary: } &\text{finite + irreducible (every job cycles)} \implies \pi \text{ exists, unique;}\\
&\pi(n) = C\prod_{r=1}^{R}\theta_r^{n_r}, \quad n = (n_r), \ \sum_{r=1}^{R}n_r = N\\
&\text{list all states with their weights } \prod_{r=1}^{R}\theta_r^{n_r}\text{; } \ C = \frac{1}{\text{sum of weights}}\\
\textbf{throughput: } &\text{of station } r\text{: } \ \text{TH}_r = \frac{P(n_r > 0)}{m_r}\text{; system: TH} = \text{TH}_e\\
\textbf{average time: } &\text{per job: } W = N / \text{TH} \quad (\text{Little: } L = N\text{, rate that enters} = \text{TH})\\
\textbf{double it? } &\text{TH}_r = \frac{\lambda_r}{\lambda_e}\text{TH} = \frac{P(n_r > 0)}{m_r}\text{, and } P(n_r > 0) \le 1 \text{ for every } N\\
&\implies 2\,\text{TH needs every } P(n_r > 0) \le \tfrac12 \text{ now; else impossible}
\end{aligned}
$$

## 1. From the Poisson Process to a CTMC

- ==**CTMC**== $(X_t)_{t \ge 0}$ on a countable $E$, started at $X_0$:
  1. at $i$ it stays a ==**holding time**== $H_i \sim \text{Expo}(\lambda_i)$
  2. then it jumps to $j \ne i$ w.p. $J_{ij}$, by the ==**jump matrix**== $J$ ($J_{ii} = 0$, rows sum to 1)
     - an ==**absorbing**== state ($\lambda_i = 0$) never jumps, and by convention its row of $J$ has $J_{ii} = 1$
- ==**Embedded chain**==: the DTMC of the visited states, with transition matrix $J$.
- **Markov property**: given the observed past, only the latest state matters, and all chains here are ==**time-homogeneous**==.

  $$
  \begin{aligned}
  P(X_{s+t} = j \mid X_s = i, X_{a_1}, \dots, X_{a_m}) &= P(X_{s+t} = j \mid X_s = i) && a_1 < \cdots < a_m < s\\
  &= P(X_t = j \mid X_0 = i) && \text{time-homogeneous}
  \end{aligned}
  $$

> [!TIP]
>
> **Optional: why the holding time is exponential**
>
> $$
> \begin{aligned}
> &P(H_i > s + t \mid H_i > s)\\
> &= P(X_u = i \ \forall u \le s + t \mid X_u = i \ \forall u \le s) && \text{definition}\\
> &= P(X_u = i, \ s \le u \le s + t \mid X_u = i \ \forall u \le s) && \text{drop } u \le s\\
> &= P(X_u = i, \ s \le u \le s + t \mid X_s = i) && \text{Markov property}\\
> &= P(X_u = i, \ 0 \le u \le t \mid X_0 = i) && \text{time-homogeneous}\\
> &= P(H_i > t)
> \end{aligned}
> $$
>
> so $H_i$ is memoryless, and the only continuous memoryless law is the exponential.
>
> The Poisson process is the CTMC with $\lambda_i = \lambda$ and $J_{i,i+1} = 1$.

> [!NOTE]
>
> **Q. A machine goes up and down over time. When it is down, it takes $\boldsymbol{d_i}$ amount of time to be repaired, where $\boldsymbol{d_i}$ is exponentially distributed with mean 1 hour. $\boldsymbol{\{d_i, i = 1, 2, 3, \dots\}}$ is an iid sequence.**
>
> **When it is up, it will stay up $\boldsymbol{u_i}$ amount of time that is exponentially distributed with mean 10 hours. $\boldsymbol{\{u_i, i = 1, 2, 3, \dots\}}$ is an iid sequence. Assume that up times and repair times are independent. Can the problem be modeled by a CTMC?** *(slide example, course notes)*
>
> ✅: $X_t$ = number of machines up, $E = \{0, 1\}$, $X_0 = 1$. Each state has one exponential clock, and $J$ is $2 \times 2$:
>
> $$
> \begin{aligned}
> \lambda_0 &= 1 && d_k \sim \text{Expo}(1)\\
> \lambda_1 &= \tfrac{1}{10} && u_k \sim \text{Expo}(\tfrac{1}{10})\\
> J &= \begin{pmatrix}0 & 1\\ 1 & 0\end{pmatrix} && J_{ii} = 0
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. We have two machines each of which has the same characteristics as before, and there is only one repair person. What is $\boldsymbol{X_t}$? Let $\boldsymbol{X_t}$ be the number of machines that are up at time $\boldsymbol{t}$. State space $\boldsymbol{E = \{0, 1, 2\}}$.** *(slide example, course notes)*
>
> **(a) Is $\boldsymbol{X = \{X_t\}_{t \ge 0}}$ a CTMC?**
>
> ✅: in every state the running clocks are independent exponentials, so the holding time is exponential and the next state depends only on the current one.
>
> **(b) What is the holding time of state 2? How about the holding time for state 1?**
>
> The holding time is the first of the competing clocks:
>
> $$
> \begin{aligned}
> \text{state 2: } & \min(u_1, u_2) \sim \text{Expo}(\tfrac{1}{10} + \tfrac{1}{10}) = \text{Expo}(\tfrac15) && \text{2 failures}\\
> \text{state 1: } & \min(u_1, d_1) \sim \text{Expo}(\tfrac{1}{10} + 1) = \text{Expo}(\tfrac{11}{10}) && \text{failure, repair}\\
> \text{state 0: } & d_1 \sim \text{Expo}(1) && \text{repair}
> \end{aligned}
> $$
>
> **(c) At the end of state 2, what would be the next state?**
>
> State 1: a failure takes 2 to 1. The jump probabilities, with $J$ $3 \times 3$ in state order $(0, 1, 2)$:
>
> $$
> \begin{aligned}
> J_{12} &= P(d_1 < u_1) = \frac{10}{10 + 1} = \tfrac{10}{11}, \qquad J_{10} = \tfrac{1}{11} && \text{rates } 1 : \tfrac{1}{10}\\
> J &= \begin{pmatrix}0 & 1 & 0\\ \frac{1}{11} & 0 & \frac{10}{11}\\ 0 & 1 & 0\end{pmatrix}
> \end{aligned}
> $$

## 2. Competing Clocks

- **A system of independent exponential events is a CTMC**: each event is a clock, and its rate goes into $G$.
- At $i$, each destination $j \ne i$ has its own clock $T_{ij} \sim \text{Expo}(G_{ij})$, $G_{ij} = \lambda_iJ_{ij}$ (rate 0: no clock).
- **The first clock to ring sets the holding time and the next state**:

  $$
  \begin{aligned}
  H_i = \min_{j \ne i}T_{ij} &\sim \text{Expo}\Big(\sum_{j \ne i}G_{ij}\Big) = \text{Expo}(\lambda_i) && \text{exponential min}\\
  P\Big(T_{ij} = \min_{k \ne i}T_{ik}\Big) &= \frac{G_{ij}}{\sum_{k \ne i}G_{ik}} = \frac{G_{ij}}{\lambda_i} = J_{ij} && \text{the winner}
  \end{aligned}
  $$

## 3. Generator and Rate Diagram

- ==**Generator**== $G$ ($|E| \times |E|$), **every row sums to 0**:

  $$
  G_{ij} = \lambda_iJ_{ij} \ (j \ne i), \qquad G_{ii} = -\lambda_i
  $$

  - $G_{ij}$, $j \ne i$: the ==**transition rate**== $i \to j$
- **Back to $\boldsymbol{(\lambda_i, J)}$**, at $\lambda_i > 0$:

  $$
  \lambda_i = -G_{ii} = \sum_{j \ne i}G_{ij}, \qquad J_{ij} = \frac{G_{ij}}{\lambda_i}
  $$

- ==**Rate diagram**==: an edge $i \to j$ labelled $G_{ij}$ for each $G_{ij} > 0$.
- **The machine questions above** ($X_t$ = number of machines up):
  - one machine: repair $0 \to 1$ at rate 1, failure $1 \to 0$ at rate $\frac{1}{10}$

    $$
    G = \begin{pmatrix}-1 & 1\\ \frac{1}{10} & -\frac{1}{10}\end{pmatrix}
    $$

    <img src="assets/chap4-onemachine.svg" alt="rate diagram" />

  - two machines, one repair person: one repair at a time, each machine up fails at rate $\frac{1}{10}$

    $$
    G = \begin{pmatrix}-1 & 1 & 0\\ \frac{1}{10} & -\frac{11}{10} & 1\\ 0 & \frac15 & -\frac15\end{pmatrix}
    $$

    <img src="assets/chap4-twomachines.svg" alt="rate diagram" />

> [!NOTE]
>
> **Q. (CTMC Fundamentals (Holding Rates and Jumps)) Consider a Continuous-Time Markov Chain (CTMC) on the state space $\boldsymbol{S = \{1, 2, 3\}}$ with the following characteristics:**
>
> - **From state 1, the transition rate to state 2 is 4, and the transition rate to state 3 is 2.**
> - **The mean holding time in state 2 is $\boldsymbol{\frac{1}{10}}$ hours.**
> - **Upon leaving state 2, the process transitions to state 3 with probability 0.7.**
> - **State 3 is an absorbing state ($\boldsymbol{\nu_3 = 0}$).** *(Tut 7)*
>
> **1. Determine the holding rates $\boldsymbol{\nu_1, \nu_2, \nu_3}$ for each state.**
>
> $$
> \begin{aligned}
> \lambda_1 &= G_{12} + G_{13} = 4 + 2 = 6 && \text{row sum}\\
> \lambda_2 &= \frac{1}{E[H_2]} = 10 && E[H_2] = \tfrac{1}{10}\\
> \lambda_3 &= 0 && \text{absorbing}
> \end{aligned}
> $$
>
> **2. Construct the jump matrix $\boldsymbol{J}$ for this process.**
>
> Row 1 is $J_{1j} = \frac{G_{1j}}{\lambda_1}$. Row 2 has $J_{23} = 0.7$ and $J_{21} = 1 - 0.7 = 0.3$. The absorbing state 3 never leaves, so by convention its row is $(0, 0, 1)$. In the order $(1, 2, 3)$, $J$ is $3 \times 3$:
>
> $$
> J = \begin{pmatrix}0 & \frac23 & \frac13\\ 0.3 & 0 & 0.7\\ 0 & 0 & 1\end{pmatrix}
> $$
>
> **3. Draw the transition rate diagram and label the edges with the transition rates $\boldsymbol{\nu_{ij}}$.**
>
> $$
> G_{12} = 4, \qquad G_{13} = 2, \qquad G_{21} = \lambda_2J_{21} = 3, \qquad G_{23} = \lambda_2J_{23} = 7
> $$
>
> <img src="assets/chap4-tut7.svg" alt="rate diagram" />

### 3.1 Birth–Death Processes

- ==**Birth–death process**==: a CTMC that moves only $i \to i \pm 1$.
  - up-rates $G_{i,i+1}$, down-rates $G_{i,i-1}$:

    <img src="assets/chap4-bd.svg" alt="rate diagram" />

  - holding rate $\lambda_i = G_{i,i+1} + G_{i,i-1}$
- ==**Passage time**== $T_{i \to j}$: the time to reach $j$ from $X_0 = i$. Upward, a birth–death process passes every state in between:

  $$
  \begin{aligned}
  E[T_{i \to i+1}] &= \frac{1}{G_{i,i+1}} + \frac{G_{i,i-1}}{G_{i,i+1}}E[T_{i-1 \to i}], \qquad E[T_{0 \to 1}] = \frac{1}{G_{0,1}}\\
  E[T_{i \to j}] &= \sum_{k=i}^{j-1}E[T_{k \to k+1}], \quad i < j
  \end{aligned}
  $$

> [!TIP]
>
> **Optional: standard birth–death processes**
>
> | process | $\boldsymbol{G_{n,n+1}}$ | $\boldsymbol{G_{n,n-1}}$ |
> |---|---|---|
> | Poisson process | $\lambda$ | $0$ |
> | linear growth with immigration | $n\lambda + \alpha$ | $n\mu$ |
> | Yule (pure birth) | $n\lambda$ | $0$ |
> | M/M/1 queue | $\lambda$ | $\mu$ |
> | M/M/$s$ queue | $\lambda$ | $\min(n, s)\,\mu$ |
>
> Linear growth: each individual gives birth at rate $\lambda$ and dies at rate $\mu$, and immigrants arrive at rate $\alpha$.

> [!TIP]
>
> **Optional: proof of the passage-time recursion**
>
> From $i$ the first jump goes up w.p. $J_{i,i+1}$, else down to $i - 1$, from where the chain must first come back to $i$ (a fresh $T_{i-1 \to i}$, then a fresh $T_{i \to i+1}$, by the Markov property):
>
> $$
> \begin{aligned}
> E[T_{i \to i+1}] &= J_{i,i+1}E[T_{i \to i+1} \mid \text{up}]\\
> &\quad + J_{i,i-1}E[T_{i \to i+1} \mid \text{down}] && \text{total expectation}\\
> E[T_{i \to i+1} \mid \text{up}] &= E[H_i] = \frac{1}{\lambda_i} && H_i \perp \text{jump}\\
> E[T_{i \to i+1} \mid \text{down}] &= \frac{1}{\lambda_i} + E[T_{i-1 \to i}] + E[T_{i \to i+1}] && \text{Markov restart}\\
> \implies E[T_{i \to i+1}] &= \frac{1}{\lambda_i} + \frac{G_{i,i-1}}{\lambda_i}\big(E[T_{i-1 \to i}] + E[T_{i \to i+1}]\big) && J_{i,i-1} = \tfrac{G_{i,i-1}}{\lambda_i}\\
> \implies G_{i,i+1}E[T_{i \to i+1}] &= 1 + G_{i,i-1}E[T_{i-1 \to i}] && \times\lambda_i
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. A birth-death (BD) process is a CTMC such that the chain can only move from state $\boldsymbol{i}$ to state $\boldsymbol{i + 1}$ or $\boldsymbol{i - 1}$ in one transition.**
>
> **Question: what is the distribution of $\boldsymbol{T_i}$?** *(Chen's slides)*
>
> $T_i$, the holding time $H_i$ in $i$, is the first ring of the birth clock $\text{Expo}(G_{i,i+1})$ and the death clock $\text{Expo}(G_{i,i-1})$:
>
> $$
> T_i \sim \text{Expo}(G_{i,i+1} + G_{i,i-1}) = \text{Expo}(\lambda_i), \qquad J_{i,i+1} = \frac{G_{i,i+1}}{G_{i,i+1} + G_{i,i-1}} \qquad (G_{0,-1} = 0)
> $$

> [!NOTE]
>
> **Q. (The Birth-Death Path (Yule Process)) A Yule process is a pure birth process where $\boldsymbol{\lambda_n = n\lambda}$ and $\boldsymbol{\mu_n = 0}$.** *(Tut 11)*
>
> **1. Prove that the time $\boldsymbol{T_i}$ it takes for the population to grow from size $\boldsymbol{i}$ to $\boldsymbol{i + 1}$ is exponential with rate $\boldsymbol{i\lambda}$.**
>
> At size $i$ each individual $k$ gives birth after its own clock $B_k \sim \text{Expo}(\lambda)$, independent, and nobody dies ($G_{i,i-1} = 0$), so $T_i = T_{i \to i+1}$ is the first birth:
>
> $$
> \begin{aligned}
> T_i &= \min_{1 \le k \le i}B_k\\
> &\sim \text{Expo}(i\lambda) && \text{exponential minimum}
> \end{aligned}
> $$
>
> **2. Calculate the expected time to grow from population size 1 to size 3.**
>
> $$
> \begin{aligned}
> E[T_{1 \to 3}] &= E[T_{1 \to 2}] + E[T_{2 \to 3}] && \text{passes } 2\\
> &= \frac{1}{\lambda} + \frac{1}{2\lambda} = \frac{3}{2\lambda} && E[T_i] = \tfrac{1}{i\lambda}
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. We have two operators and three phone lines. Calls arrival follows a Poisson process with rate $\boldsymbol{\lambda = 2}$ calls/minute. Each call processing time is exponentially distributed with mean 5 minutes.**
>
> **Let $\boldsymbol{X(t)}$ be the number of calls in the system at time $\boldsymbol{t}$. In this example, we assume that calls arriving when no phone lines are available are lost.** *(slide example, course notes)*
>
> $E = \{0, 1, 2, 3\}$: up-rate 2 below 3 lines, down-rate $\frac15$ per busy operator (at most 2). $G$ and $J$ are $4 \times 4$:
>
> $$
> \begin{aligned}
> G &= \begin{pmatrix}-2 & 2 & 0 & 0\\ \frac15 & -\frac{11}{5} & 2 & 0\\ 0 & \frac25 & -\frac{12}{5} & 2\\ 0 & 0 & \frac25 & -\frac25\end{pmatrix}\\
> (\lambda_0, \lambda_1, \lambda_2, \lambda_3) &= \left(2, \tfrac{11}{5}, \tfrac{12}{5}, \tfrac25\right) && \lambda_i = -G_{ii}\\
> J &= \begin{pmatrix}0 & 1 & 0 & 0\\ \frac{1}{11} & 0 & \frac{10}{11} & 0\\ 0 & \frac16 & 0 & \frac56\\ 0 & 0 & 1 & 0\end{pmatrix} && J_{ij} = \frac{G_{ij}}{\lambda_i}
> \end{aligned}
> $$
>
> <img src="assets/chap4-phonelines.svg" alt="rate diagram" />

> [!NOTE]
>
> **Q. (A Shoe Shine Shop) Consider a shoe shine establishment consisting of two chairs-chair 1 and chair 2. A customer upon arrival goes initially to chair 1 where his shoes are cleaned and polish is applied. After this is done the customer moves on to chair 2 where the polish is buffed.**
>
> **The service times at the two chairs are assumed to be independent random variables that are exponentially distributed with respective rates $\boldsymbol{\mu_1}$ and $\boldsymbol{\mu_2}$. Suppose that potential customers arrive in accordance with a Poisson process having rate $\boldsymbol{\lambda}$, and that a potential customer will enter the system only if both chairs are empty.** *(Chen's slides)*
>
> At most one customer is inside: state 0 = empty, 1 = in chair 1, 2 = in chair 2. In this order $G$ is $3 \times 3$:
>
> $$
> \begin{aligned}
> (\lambda_0, \lambda_1, \lambda_2) &= (\lambda, \mu_1, \mu_2), \qquad J_{01} = J_{12} = J_{20} = 1\\
> G &= \begin{pmatrix}-\lambda & \lambda & 0\\ 0 & -\mu_1 & \mu_1\\ \mu_2 & 0 & -\mu_2\end{pmatrix}
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. (A Rat in Maze) Consider a rat in the closed maze, in which at each transition, the rat is equally likely to move to one of the neighboring two cells, but where now we assume that the holding time, $\boldsymbol{H_i}$, in cell $\boldsymbol{i}$ is exponential at rate $\boldsymbol{a_i}$, $\boldsymbol{i = 1, 2, 3, 4}$. Time is in minutes. Let $\boldsymbol{X(t)}$ denote the cell that the rat is in at time $\boldsymbol{t}$. $\boldsymbol{\{X(t)\}}$ forms a CTMC.**
>
> **Write down the $\boldsymbol{Q}$-matrix for the rat in the maze.** *(Chen's slides)*
>
> The maze is a $2 \times 2$ grid, cells 1 2 on top and 4 3 below, so a cell's neighbors are the ones before and after it in the cycle $1, 2, 3, 4, 1$. $J$ is $\frac12$ to each neighbor, so $G_{ij} = \lambda_iJ_{ij} = \frac{a_i}{2}$ ($G$ is $4 \times 4$):
>
> $$
> G = \begin{pmatrix}-a_1 & \frac{a_1}{2} & 0 & \frac{a_1}{2}\\ \frac{a_2}{2} & -a_2 & \frac{a_2}{2} & 0\\ 0 & \frac{a_3}{2} & -a_3 & \frac{a_3}{2}\\ \frac{a_4}{2} & 0 & \frac{a_4}{2} & -a_4\end{pmatrix}
> $$

## 4. Transition Probabilities

### 4.1 Short Times and Chapman–Kolmogorov

- ==**Transition matrix**== $P_t$ ($|E| \times |E|$): $P_t(i, j) = P(X_t = j \mid X_0 = i)$, $P_0 = I$.
- **Short times**: the derivative at 0 is the generator.

  $$
  P_h(i, j) = \begin{cases}hG_{ij} + o(h) & j \ne i\\ 1 - h\lambda_i + o(h) & j = i\end{cases} \implies P'_0 = G
  $$

- ==**Chapman–Kolmogorov**==:

  $$
  P_{s+t} = P_sP_t
  $$

- **Distribution at a later time** (rows $1 \times |E|$):

  $$
  P(X_{s+t} = \cdot\,) = P(X_s = \cdot\,)\,P_t
  $$

- **Path probability** ($0 = t_0 < t_1 < \cdots < t_n$, by the Markov property and time-homogeneity):

  $$
  P(X_{t_1} = i_1, \dots, X_{t_n} = i_n \mid X_0 = i_0) = \prod_{k=1}^{n}P_{t_k - t_{k-1}}(i_{k-1}, i_k)
  $$

  - a middle state given both ends, $0 < s < t$:

    $$
    P(X_s = k \mid X_0 = i, X_t = j) = \frac{P_s(i, k)P_{t-s}(k, j)}{P_t(i, j)}
    $$

> [!TIP]
>
> **Optional: proofs of short times and Chapman–Kolmogorov**
>
> **Short times**: within $h$ the chain leaves $i$ w.p. $P(H_i \le h) = 1 - e^{-\lambda_ih} = \lambda_ih + o(h)$, then goes to $j$ w.p. $J_{ij}$, and two or more jumps have probability $o(h)$:
>
> $$
> \begin{aligned}
> P_h(i, j) &= \lambda_ih\,J_{ij} + o(h) = hG_{ij} + o(h), \qquad j \ne i\\
> P_h(i, i) &= P(H_i > h) + o(h) = 1 - h\lambda_i + o(h)\\
> \implies P'_0 &= \lim_{h \downarrow 0}\frac{P_h - I}{h} = G
> \end{aligned}
> $$
>
> **Chapman–Kolmogorov**: condition on the state at time $s$:
>
> $$
> \begin{aligned}
> P_{s+t}(i, j) &= \sum_{k \in E}P_s(i, k)\,P(X_{s+t} = j \mid X_s = k, X_0 = i) && \text{total probability}\\
> &= \sum_{k \in E}P_s(i, k)\,P(X_{s+t} = j \mid X_s = k) && \text{Markov property}\\
> &= \sum_{k \in E}P_s(i, k)P_t(k, j) && \text{time-homogeneous}
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. Suppose**
>
> $$
> P_{0.1} = \begin{pmatrix}0.7486327 & 0.1607327 & 0.0906346\\ 0.0783127 & 0.8310527 & 0.0906346\\ 0.0041073 & 0.0865273 & 0.9093654\end{pmatrix}
> $$
>
> **Compute $\boldsymbol{P\{X_{0.4} = 3, X_{0.2} = 1, X_{0.1} = 3 \mid X_0 = 2\}}$.** *(course notes)*
>
> $P_{0.1}$ is $3 \times 3$ on $E = \{1, 2, 3\}$. Write $p$ for the asked probability, a path probability over the gaps $0.1, 0.1, 0.2$. By C–K $P_{0.2} = P_{0.1}P_{0.1}$, whose entry $(1, 3)$ is row 1 times column 3:
>
> $$
> \begin{aligned}
> p &= P_{0.1}(2, 3)\,P_{0.1}(3, 1)\,P_{0.2}(1, 3) && \text{path}\\
> P_{0.2}(1, 3) &= (0.7486327,\ 0.1607327,\ 0.0906346)\begin{pmatrix}0.0906346\\ 0.0906346\\ 0.9093654\end{pmatrix} \approx 0.164840 && \text{C–K}\\
> p &= 0.0906346 \cdot 0.0041073 \cdot 0.164840 \approx 6.14 \times 10^{-5}
> \end{aligned}
> $$

### 4.2 Kolmogorov Equations

- ==**Backward equation**==: $P'_t = GP_t$, entry by entry
  $$
  P'_t(i, j) = \sum_{k \ne i}G_{ik}P_t(k, j) - \lambda_iP_t(i, j)
  $$
  
- ==**Forward equation**== (finite $E$): $P'_t = P_tG$, entry by entry

  $$
  P'_t(i, j) = \sum_{k \ne j}P_t(i, k)G_{kj} - \lambda_jP_t(i, j)
  $$

> [!TIP]
>
> **Optional: proofs of the Kolmogorov equations**
>
> **Backward**: condition on the state after the first $h$ of $[0, t + h]$:
>
> $$
> \begin{aligned}
> P_{t+h}(i, j) &= \sum_{k \in E}P_h(i, k)P_t(k, j) && \text{C–K}\\
> &= (1 - h\lambda_i)P_t(i, j) + \sum_{k \ne i}hG_{ik}P_t(k, j) + o(h) && \text{short times}\\
> \implies P'_t(i, j) &= \sum_{k \ne i}G_{ik}P_t(k, j) - \lambda_iP_t(i, j) && \text{divide by } h, \ h \downarrow 0
> \end{aligned}
> $$
>
> **Forward**: condition on the state before the last $h$:
>
> $$
> \begin{aligned}
> P_{t+h}(i, j) &= \sum_{k \in E}P_t(i, k)P_h(k, j) && \text{C–K}\\
> &= P_t(i, j)(1 - h\lambda_j) + \sum_{k \ne j}P_t(i, k)\,hG_{kj} + o(h) && \text{short times}\\
> \implies P'_t(i, j) &= \sum_{k \ne j}P_t(i, k)G_{kj} - \lambda_jP_t(i, j) && \text{divide by } h, \ h \downarrow 0
> \end{aligned}
> $$

### 4.3 The Matrix Exponential

- For finite $E$, the backward equation with $P_0 = I$ has the unique solution

  $$
  P_t = e^{tG} = \sum_{k=0}^{\infty}\frac{t^kG^k}{k!}
  $$

- **By hand**: $G$ with distinct eigenvalues $\gamma_1, \dots, \gamma_n$, eigenvectors $u_1, \dots, u_n$, $U = [u_1 \cdots u_n]$ ($n \times n$):

  $$
  G = U\,\text{diag}(\gamma_1, \dots, \gamma_n)\,U^{-1} \implies P_t = U\,\text{diag}(e^{t\gamma_1}, \dots, e^{t\gamma_n})\,U^{-1}
  $$

  - $\gamma = 0$ always, with eigenvector $\mathbf 1$ (rows sum to 0)
  - irreducible: the other $\gamma_k$ have negative real part and die out → every row of $P_t$ tends to the same row $\pi$
  - ==**spectral gap**== $-\mathrm{Re}(\gamma_2)$, $\gamma_2$ the nonzero eigenvalue with the largest real part: the speed of convergence

> [!TIP]
>
> **Optional: why $\boldsymbol{e^{tG}}$**
>
> - the scalar case: $f(0) = 1$, $f(s + t) = f(s)f(t)$ and $f'(0^+) = \alpha$ $\implies$ $f(t) = e^{\alpha t}$
> - the series converges: $\sum_{k=0}^{\infty}\frac{\lVert A^k \rVert}{k!} \le \sum_{k=0}^{\infty}\frac{\lVert A \rVert^k}{k!} = e^{\lVert A \rVert}$, by $\lVert AB \rVert \le \lVert A \rVert\lVert B \rVert$
> - by hand: $G^k = U\,\text{diag}(\gamma_1^k, \dots, \gamma_n^k)\,U^{-1}$, put into the series

> [!NOTE]
>
> **Q. Consider a CTMC $\boldsymbol{X}$ on $\boldsymbol{E = \{1, 2, 3\}}$ with the generator: $\boldsymbol{G =} \begin{pmatrix}\boldsymbol{-2} & \boldsymbol{1} & \boldsymbol{1}\\ \boldsymbol{2} & \boldsymbol{-5} & \boldsymbol{3}\\ \boldsymbol{2} & \boldsymbol{2} & \boldsymbol{-4}\end{pmatrix}$.** *(slide example, course notes)*
>
> Finite and irreducible (every $G_{ij} > 0$, $j \ne i$), hence positive recurrent: $\pi$ exists and is unique, and every row of $P_t$ tends to it. The eigenvalues are $0, -4, -7$, with eigenvectors the columns of $U$ ($3 \times 3$):
>
> $$
> \begin{aligned}
> U &= \begin{pmatrix}1 & -1 & \frac18\\ 1 & 1 & -\frac{13}{8}\\ 1 & 1 & 1\end{pmatrix}, \qquad G = U\,\text{diag}(0, -4, -7)\,U^{-1}\\
> P_t &= U\,\text{diag}(1, e^{-4t}, e^{-7t})\,U^{-1}\\
> P_t &\to \begin{pmatrix}\pi\\ \pi\\ \pi\end{pmatrix}, \qquad \pi = \left(\tfrac12, \tfrac{3}{14}, \tfrac27\right) && \pi G = 0
> \end{aligned}
> $$
>
> The spectral gap is $0 - (-4) = 4$.

> [!NOTE]
>
> **Q. Assume $\boldsymbol{X = \{X_t, t \ge 0\}}$ is a CTMC on state space $\boldsymbol{E = \{1, 2, 3\}}$ with generator $\boldsymbol{G =} \begin{pmatrix}\boldsymbol{-3} & \boldsymbol{2} & \boldsymbol{1}\\ \boldsymbol{1} & \boldsymbol{-2} & \boldsymbol{1}\\ \boldsymbol{0} & \boldsymbol{1} & \boldsymbol{-1}\end{pmatrix}$. Find $\boldsymbol{P\{X_{5.4} = 3, X_{2.7} = 1 \mid X_0 = 2\}}$.** *(course notes)*
>
> Path probability over the gaps $2.7, 2.7$:
>
> $$
> P\{X_{5.4} = 3, X_{2.7} = 1 \mid X_0 = 2\} = P_{2.7}(2, 1)\,P_{2.7}(1, 3)
> $$
>
> $G$ ($3 \times 3$) has eigenvalues $0, -2, -4$, with eigenvectors the columns of $U$ ($3 \times 3$):
>
> $$
> \begin{aligned}
> U &= \begin{pmatrix}1 & -1 & 5\\ 1 & -1 & -3\\ 1 & 1 & 1\end{pmatrix}, \qquad U^{-1} = \begin{pmatrix}\frac18 & \frac38 & \frac12\\ -\frac14 & -\frac14 & \frac12\\ \frac18 & -\frac18 & 0\end{pmatrix}\\
> P_t &= U\,\text{diag}(1, e^{-2t}, e^{-4t})\,U^{-1}
> \end{aligned}
> $$
>
> Each entry is a row of $U$ times the diagonal times a column of $U^{-1}$:
>
> $$
> \begin{aligned}
> P_t(2, 1) &= (1, -1, -3)\,\text{diag}(1, e^{-2t}, e^{-4t})\begin{pmatrix}\frac18\\ -\frac14\\ \frac18\end{pmatrix} = \tfrac18 + \tfrac14e^{-2t} - \tfrac38e^{-4t}\\
> P_t(1, 3) &= (1, -1, 5)\,\text{diag}(1, e^{-2t}, e^{-4t})\begin{pmatrix}\frac12\\ \frac12\\ 0\end{pmatrix} = \tfrac12 - \tfrac12e^{-2t}\\
> P_{2.7}(2, 1)\,P_{2.7}(1, 3) &\approx 0.12612 \cdot 0.49774 \approx 0.0628 && t = 2.7
> \end{aligned}
> $$

### 4.4 Uniformization

- Pick $\hat\lambda \ge \max_{i \in E}\lambda_i$ and let every state ring at the same rate $\hat\lambda$, allowing self-jumps:

  $$
  \hat J = I + \frac{1}{\hat\lambda}G, \qquad \hat J_{ii} = 1 - \frac{\lambda_i}{\hat\lambda}
  $$

- Then **$\boldsymbol{X_t = Y_{N(t)}}$**: a DTMC $Y$ with matrix $\hat J$, run at the jumps of an independent Poisson process $N$ of rate $\hat\lambda$.

> [!TIP]
>
> **Optional: $\boldsymbol{P_t}$ from uniformization**, conditioning on $N(t) = n$ jumps
>
> $$
> P_t = \sum_{n=0}^{\infty}e^{-\hat\lambda t}\frac{(\hat\lambda t)^n}{n!}\hat J^n
> $$

## 5. Limiting Behavior

### 5.1 Classification

- Accessibility, classes, irreducibility, recurrence and transience are those of the **embedded chain** $J$.
- **finite + irreducible $\boldsymbol{\implies}$ positive recurrent**
- ==**Non-explosive**==: finitely many jumps in any finite time, i.e. the jump times $\sigma_n \to \infty$ w.p. 1.
  - enough: bounded rates, $\sup_{i \in E}\lambda_i < \infty$ (every finite $E$, M/M/1, M/M/$s$, Jackson networks)
  - enough for a birth–death process: $\sum_{n \ge 0}\frac{1}{G_{n,n+1}} = \infty$ (M/M/$\infty$, up-rates linear in $n$)
- **No periodicity**: irreducible $\implies$ $P_t(i, j) > 0$ for all $t > 0$ and all $i, j$, so limits need no aperiodicity.

> [!TIP]
>
> **Optional: the definitions behind it**
>
> **Accessible**: $P_t(i, j) > 0$ for some $t > 0$.
>
> **Return time** $\tau_i = \inf\{t \ge H_i : X_t = i\}$ given $X_0 = i$ (holding time included). An absorbing state ($\lambda_i = 0$) is positive recurrent. A state $i$ with $\lambda_i > 0$ is
>
> - **recurrent** if $P(\tau_i < \infty \mid X_0 = i) = 1$, else **transient**
> - **positive recurrent** if recurrent and $E[\tau_i \mid X_0 = i] < \infty$
> - **null recurrent** if recurrent and $E[\tau_i \mid X_0 = i] = \infty$
>
> Recurrence in terms of $P_t$:
>
> $$
> i \text{ recurrent} \iff \int_0^\infty P_t(i, i)\,dt = \infty
> $$
>
> Positive recurrence of $J$ and of the CTMC can differ, but for finite $E$, $J$ positive recurrent $\implies$ the CTMC positive recurrent.
>
> **No periodicity**: $P_t(i, i) \ge e^{-\lambda_it} > 0$ for all $t$, and along a path $i \to \cdots \to j$ of positive rates every jump can happen inside any time window.

### 5.2 Long-Run Proportions and the Ergodic Theorem

- ==**Ergodic theorem**==: irreducible + non-explosive + positive recurrent $\implies$
  1. the limit exists and forgets the start, $P_t(i, j) \to \pi_j > 0$ for every $i$, with $\pi$ stationary
  2. long-run averages: for every reward column $r = (r(k))_{k \in E}$ with $\sum_{k \in E}\pi_k\lvert r(k) \rvert < \infty$, w.p. 1, from any start,

     $$
     \frac1T\int_0^Tr(X_t)\,dt \to \pi r = \sum_{k \in E}\pi_kr(k)
     $$

- **$\boldsymbol{\pi_k}$ = long-run fraction of time in $\boldsymbol{k}$** ($r = \mathbf 1\{\cdot = k\}$).
- **$\boldsymbol{\pi r}$ = long-run mean** of $X_t$ for $r(k) = k$.
- **Per cycle**, from one entry into $j$ to the next (mean length $E[\tau_j \mid X_0 = j]$), the mean share of $j$:

  $$
  \pi_j = \frac{E[H_j]}{E[\tau_j \mid X_0 = j]} = \frac{1}{\lambda_jE[\tau_j \mid X_0 = j]}
  $$

  - irreducible: positive recurrent $\iff$ every $\pi_j > 0$

### 5.3 Stationary Distribution and Rate Balance

- ==**Stationary**== $\pi$ (a row): $\pi P_t = \pi$ for all $t \ge 0$, and for finite $E$,

  $$
  \pi P_t = \pi \ \ \forall t \iff \pi G = 0
  $$

- ==**Rate balance**== at $i$: entry $i$ of $\pi G = 0$, with $\lambda_i = \sum_{j \ne i}G_{ij}$:

  $$
  \underbrace{\pi_i\sum_{j \ne i}G_{ij}}_{\text{out-rate}} = \underbrace{\sum_{j \ne i}\pi_jG_{ji}}_{\text{in-rate}}
  $$

> [!IMPORTANT]
>
> **Prove before solving $\boldsymbol{\pi G = 0}$**: an answer that skips the justification loses points.
>
> - finite + irreducible (every $\lambda_i > 0$) $\implies$ non-explosive and positive recurrent $\implies$ $\pi$ exists and is unique
> - irreducible + non-explosive: positive recurrent $\iff$ $\pi G = 0$ has a probability solution $\iff$ $P_t(i, j) \to \pi_j > 0$
> - that solution is then the unique $\pi$

- **Cut**: for any finite set $A$ of states, the flow out of $A$ equals the flow into $A$:

  $$
  \sum_{i \in A}\sum_{j \notin A}\pi_iG_{ij} = \sum_{i \in A}\sum_{j \notin A}\pi_jG_{ji}
  $$

- **Birth–death**: the cut between $\{0, \dots, k\}$ and the states above balances the flows between neighbouring states (**detailed balance**):

  $$
  \begin{aligned}
  \pi_kG_{k,k+1} &= \pi_{k+1}G_{k+1,k} \implies \pi_n = \pi_0\prod_{k=0}^{n-1}\frac{G_{k,k+1}}{G_{k+1,k}}\\
  \pi_0 &= \Big[\sum_{n \in E}\prod_{k=0}^{n-1}\frac{G_{k,k+1}}{G_{k+1,k}}\Big]^{-1}
  \end{aligned}
  $$

  - infinite $E$ (non-explosive): $\pi$ exists, i.e. positive recurrent, iff

    $$
    \sum_{n \ge 0}\prod_{k=0}^{n-1}\frac{G_{k,k+1}}{G_{k+1,k}} < \infty
    $$

- ==**Time reversible**==: balance on every edge (a stationary birth–death process is reversible).

  $$
  \pi_iG_{ij} = \pi_jG_{ji} \quad \forall i, j
  $$

  - a probability $\pi$ that solves these is stationary (sum over $j$: the balance at $i$), and the chain is reversible
- ==**Truncation**==: a reversible chain kept inside a set $A$ (jumps out of $A$ blocked), still irreducible, is reversible with

  $$
  \pi^A_i = \frac{\pi_i}{\sum_{j \in A}\pi_j}, \quad i \in A
  $$

- **Independent components**: independent CTMCs $X^1, \dots, X^m$ form a CTMC $(X^1, \dots, X^m)$, reversible if every $X^l$ is, with

  $$
  \pi(x_1, \dots, x_m) = \prod_{l=1}^{m}\pi^l(x_l)
  $$

- **Long-run rates**: jumps out of $i$ happen at rate $\pi_i\lambda_i$, jumps $i \to j$ at rate $\pi_iG_{ij}$.

> [!TIP]
>
> **Optional: proofs of the balance facts**
>
> **$\boldsymbol{\pi P_t = \pi \ \forall t \iff \pi G = 0}$**:
>
> - $\Leftarrow$: $\pi G^n = 0$ for $n \ge 1$, so $\pi e^{tG} = \pi$
> - $\Rightarrow$: $\pi G = \lim_{t \downarrow 0}\frac{\pi P_t - \pi}{t} = 0$
>
> **Cut**: add the balance equations of the states in $A$. The flows between two states of $A$ cancel, and those across the cut are left. For a birth–death process and $A = \{0, \dots, k\}$, only $k \to k + 1$ and $k + 1 \to k$ cross.
>
> **Reversible**: for finite $E$, the CTMC is time reversible iff its embedded chain is, since backwards in time a visit to $i$ still lasts $\text{Expo}(\lambda_i)$. The cut equations of a birth–death process are exactly $\pi_iG_{ij} = \pi_jG_{ji}$.
>
> **Truncation**: $\pi^A$ satisfies every detailed-balance equation between two states of $A$ (both sides divided by $\sum_{j \in A}\pi_j$), and a blocked jump has rate 0, so $\pi^A$ is stationary for the truncated chain.
>
> **Independent components**: one coordinate jumps at a time, at that coordinate's own rate. So the balance of the product at $x$ is the sum over $l$ of the balance of $X^l$ at $x_l$ times the other coordinates' factors, and detailed balance on an edge that moves coordinate $l$ is that of $X^l$ times the other factors.
>
> **Embedded chain**: with $\pi^J$ stationary for $J$ (both normalized to sum to 1),
>
> $$
> \pi_i \propto \frac{\pi^J_i}{\lambda_i}, \qquad \pi^J_i \propto \pi_i\lambda_i
> $$
>
> since $\pi^J_i$ counts the visits to $i$ and each visit lasts $\frac{1}{\lambda_i}$ on average.

> [!NOTE]
>
> **Q. (A Continuous-Time Markov Chain Consisting of Two States) Consider a machine that works for an exponential amount of time having mean $\boldsymbol{1/\lambda}$ before breaking down; and suppose that it takes an exponential amount of time having mean $\boldsymbol{1/\mu}$ to repair the machine.** *(Chen's slides)*
>
> **Consider a time-homogeneous CTMC with state space $\boldsymbol{\{0, 1\}}$ and given transition rates:**
>
> - **From state 0 to state 1: rate $\boldsymbol{\lambda}$ ($\boldsymbol{q_{01} = \lambda}$)**
> - **From state 1 to state 0: rate $\boldsymbol{\mu}$ ($\boldsymbol{q_{10} = \mu}$)**
>
> **Find the long-run proportion of time the process spends in state 0 (denoted $\boldsymbol{\pi_0}$) and state 1 (denoted $\boldsymbol{\pi_1}$).** *(Tut 9)*
>
> **A machine works for an exponential time with rate $\boldsymbol{\lambda}$ (failing) and is repaired with rate $\boldsymbol{\mu}$.**
>
> **1. Define state 0 as "working" and state 1 as "broken." Write the $\boldsymbol{Q}$ matrix**
>
> **2. Solve $\boldsymbol{\pi Q = 0}$ to find the long-run proportion of time the machine is broken ($\boldsymbol{\pi_1}$)** *(Tut 11)*
>
> The same chain in all three. State 0 = working, 1 = broken: $G = \begin{pmatrix}-\lambda & \lambda\\ \mu & -\mu\end{pmatrix}$ ($2 \times 2$).
>
> **(a) If the machine is in working condition at time 0, then what is the probability that it will be working at time $\boldsymbol{t = 10}$?**
>
> Forward equation for $P_t(0, 0)$, with $P_t(0, 1) = 1 - P_t(0, 0)$:
>
> $$
> \begin{aligned}
> P'_t(0, 0) &= -\lambda P_t(0, 0) + \mu P_t(0, 1) = \mu - (\lambda + \mu)P_t(0, 0) && P'_t = P_tG\\
> \implies \Big(P_t(0, 0) - \frac{\mu}{\lambda + \mu}\Big)' &= -(\lambda + \mu)\Big(P_t(0, 0) - \frac{\mu}{\lambda + \mu}\Big) && \text{linear ODE}\\
> \implies P_t(0, 0) &= \frac{\mu}{\lambda + \mu} + \frac{\lambda}{\lambda + \mu}e^{-(\lambda + \mu)t} && P_0(0, 0) = 1\\
> P(X_{10} = 0 \mid X_0 = 0) &= \frac{\mu}{\lambda + \mu} + \frac{\lambda}{\lambda + \mu}e^{-10(\lambda + \mu)} && t = 10
> \end{aligned}
> $$
>
> **(b) What is the limiting probability that the machine works?**
>
> Finite and irreducible ($0 \rightleftarrows 1$), hence positive recurrent: $\pi$ exists and is unique. Balance at 0:
>
> $$
> \pi_0\lambda = \pi_1\mu, \quad \pi_0 + \pi_1 = 1 \implies \pi = \left(\frac{\mu}{\lambda + \mu}, \frac{\lambda}{\lambda + \mu}\right)
> $$
>
> The machine works a fraction $\frac{\mu}{\lambda + \mu}$ of the time.
>
> Tut 9: $\pi_0 = \frac{\mu}{\lambda + \mu}$, $\pi_1 = \frac{\lambda}{\lambda + \mu}$. Tut 11: the machine is broken a fraction $\pi_1 = \frac{\lambda}{\lambda + \mu}$ of the time.

> [!NOTE]
>
> **Q. A machine alternates between a working state (state 0) and a failed state (state 1). The machine works for an exponentially distributed time with rate $\boldsymbol{\lambda = 2}$ per hour, and then fails. Once failed, it is repaired in an exponentially distributed time with rate $\boldsymbol{\mu = 3}$ per hour. The machine is initially working.** *(Tut 12)*
>
> **(a) Write down the generator matrix $\boldsymbol{Q}$ of this continuous-time Markov chain.**
>
> In state order $(0, 1)$:
>
> $$
> G = \begin{pmatrix}-\lambda & \lambda\\ \mu & -\mu\end{pmatrix} = \begin{pmatrix}-2 & 2\\ 3 & -3\end{pmatrix}
> $$
>
> **(b) Using the forward or backward Kolmogorov equations, find $\boldsymbol{P_{00}(t)}$, the probability that the machine is working at time $\boldsymbol{t}$.**
>
> Forward equation $P'_t = P_tG$, entry $(0, 0)$, with $P_t(0, 1) = 1 - P_t(0, 0)$:
>
> $$
> \begin{aligned}
> P'_t(0, 0) &= -2P_t(0, 0) + 3P_t(0, 1) = 3 - 5P_t(0, 0) && \text{entry } (0, 0) \text{ of } P_tG\\
> \implies \big(P_t(0, 0) - \tfrac35\big)' &= -5\big(P_t(0, 0) - \tfrac35\big) && \text{linear ODE}\\
> \implies P_t(0, 0) &= \tfrac35 + \tfrac25e^{-5t} = 0.6 + 0.4e^{-5t} && P_0(0, 0) = 1
> \end{aligned}
> $$
>
> **(c) Determine the limiting probabilities $\boldsymbol{\pi_0}$ and $\boldsymbol{\pi_1}$.**
>
> Finite and irreducible, hence positive recurrent: $\pi$ exists, is unique, and is the limit. Balance at 0:
>
> $$
> 2\pi_0 = 3\pi_1, \quad \pi_0 + \pi_1 = 1 \implies \pi = \left(\tfrac35, \tfrac25\right) = (0.6, 0.4)
> $$
>
> **(d) In the long run, what fraction of time is the machine working? What is the mean up-time (mean time between failures) and the mean down-time (mean repair time)?**
>
> The machine works a fraction $\pi_0 = 0.6$ of the time. The up-time and the down-time are the holding times of states 0 and 1:
>
> $$
> \begin{aligned}
> \text{mean up-time} &= E[H_0] = \tfrac12 \text{ h} = 30 \text{ min} && H_0 \sim \text{Expo}(2)\\
> \text{mean down-time} &= E[H_1] = \tfrac13 \text{ h} = 20 \text{ min} && H_1 \sim \text{Expo}(3)
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. After being repaired, a machine functions for an exponential time with rate $\boldsymbol{\lambda}$ and then fails. Upon failure, a repair process begins. The repair process proceeds sequentially through $\boldsymbol{k}$ distinct phases. First a phase 1 repair must be performed, then a phase 2, and so on. The times to complete these phases are independent, with phase $\boldsymbol{i}$ taking an exponential time with rate $\boldsymbol{\mu_i}$, $\boldsymbol{i = 1, \dots, k}$.** *(HW4)*
>
> States $W$ (working) and $R_1, \dots, R_k$ (phase $i$ repair), one clock each. $G$ is $(k + 1) \times (k + 1)$, with nonzero off-diagonal entries
>
> $$
> G_{W,R_1} = \lambda, \qquad G_{R_i,R_{i+1}} = \mu_i \ \ (1 \le i \le k - 1), \qquad G_{R_k,W} = \mu_k
> $$
>
> Finite and irreducible ($W \to R_1 \to \cdots \to R_k \to W$), hence positive recurrent: $\pi$ exists and is unique. Balance at $R_1, \dots, R_k$:
>
> $$
> \begin{aligned}
> \mu_1\pi_{R_1} &= \lambda\pi_W && \text{balance at } R_1\\
> \mu_i\pi_{R_i} &= \mu_{i-1}\pi_{R_{i-1}} = \lambda\pi_W, \quad 2 \le i \le k && \text{balance at } R_i\\
> \pi_W\Big(1 + \sum_{j=1}^{k}\frac{\lambda}{\mu_j}\Big) &= 1 && \text{normalize}
> \end{aligned}
> $$
>
> **(a) What proportion of time is the machine undergoing a phase $\boldsymbol{i}$ repair?**
>
> $$
> \pi_{R_i} = \frac{\lambda}{\mu_i}\pi_W = \frac{\lambda}{\mu_i}\Big(1 + \sum_{j=1}^{k}\frac{\lambda}{\mu_j}\Big)^{-1}
> $$
>
> **(b) What proportion of time is the machine working?**
>
> $$
> \pi_W = \Big(1 + \sum_{j=1}^{k}\frac{\lambda}{\mu_j}\Big)^{-1}
> $$

> [!NOTE]
>
> **Q. (CTMC.) A single repairperson looks after both machines 1 and 2. Each time it is repaired, machine $\boldsymbol{i}$ stays up for an exponential time with rate $\boldsymbol{\lambda_i}$, $\boldsymbol{i = 1, 2}$. When machine $\boldsymbol{i}$ fails, it requires an exponentially distributed amount of work with rate $\boldsymbol{\mu_i}$ to complete its repair.**
>
> **The repairperson will always service machine 1 when it is down. For instance, if machine 1 fails while 2 is being repaired, then the repairperson will immediately stop work on machine 2 and start on 1. What proportion of time is machine 2 down?** *(Tut 10)*
>
> States $0$ (both up), $1$ (only machine 1 down), $2$ (only machine 2 down), $3$ (both down, 2 waits). Machine 2's remaining work is again $\text{Expo}(\mu_2)$ when its repair resumes (memoryless). In the order $(0, 1, 2, 3)$, $G$ is $4 \times 4$:
>
> $$
> G = \begin{pmatrix}-(\lambda_1 + \lambda_2) & \lambda_1 & \lambda_2 & 0\\ \mu_1 & -(\mu_1 + \lambda_2) & 0 & \lambda_2\\ \mu_2 & 0 & -(\lambda_1 + \mu_2) & \lambda_1\\ 0 & 0 & \mu_1 & -\mu_1\end{pmatrix}
> $$
>
> Finite and irreducible ($0 \to 1 \to 3 \to 2 \to 0$), hence positive recurrent: $\pi$ exists and is unique. Solve the balance equations in order:
>
> $$
> \begin{aligned}
> (\mu_1 + \lambda_2)\pi_1 &= \lambda_1\pi_0 && \text{balance at } 1\\
> \implies \pi_1 &= \frac{\lambda_1}{\mu_1 + \lambda_2}\pi_0\\
> (\lambda_1 + \lambda_2)\pi_0 &= \mu_1\pi_1 + \mu_2\pi_2 && \text{balance at } 0\\
> \implies \pi_2 &= \frac{(\lambda_1 + \lambda_2)\pi_0 - \mu_1\pi_1}{\mu_2} = \frac{\lambda_2(\lambda_1 + \lambda_2 + \mu_1)}{\mu_2(\mu_1 + \lambda_2)}\pi_0\\
> \mu_1\pi_3 &= \lambda_2\pi_1 + \lambda_1\pi_2 && \text{balance at } 3\\
> \implies \pi_3 &= \frac{\lambda_2\pi_1 + \lambda_1\pi_2}{\mu_1} = \frac{\lambda_1\lambda_2(\lambda_1 + \lambda_2 + \mu_1 + \mu_2)}{\mu_1\mu_2(\mu_1 + \lambda_2)}\pi_0
> \end{aligned}
> $$
>
> Machine 2 is down in states 2 and 3, and the four probabilities sum to 1:
>
> $$
> \begin{aligned}
> P(\text{2 down}) &= \pi_2 + \pi_3 = \frac{\pi_2 + \pi_3}{\pi_0 + \pi_1 + \pi_2 + \pi_3}\\
> &= \frac{\lambda_2\big((\lambda_1 + \mu_1)(\lambda_1 + \lambda_2 + \mu_1) + \lambda_1\mu_2\big)}{\lambda_2\big((\lambda_1 + \mu_1)(\lambda_1 + \lambda_2 + \mu_1) + \lambda_1\mu_2\big) + \mu_1\mu_2(\lambda_1 + \lambda_2 + \mu_1)}
> \end{aligned}
> $$
>
> With all rates 1, $\pi = (0.2, 0.1, 0.3, 0.4)$ and $P(\text{2 down}) = \frac{7}{10}$.
>
> The official solution balances machine 2 alone, repaired only while machine 1 is up, as if "2 down" and "1 up" were independent:
>
> $$
> \lambda_2P(\text{2 up}) = \mu_2\frac{\mu_1}{\lambda_1 + \mu_1}P(\text{2 down}) \implies P(\text{2 down}) = \frac{\lambda_2(\lambda_1 + \mu_1)}{\lambda_2(\lambda_1 + \mu_1) + \mu_1\mu_2}
> $$
>
> They are dependent, since 2's repair stalls while 1 is down: with all rates 1 this gives $\frac23$ instead of $\frac{7}{10}$.

> [!NOTE]
>
> **Q. (Proportion of time.) Four workers share an office that contains four telephones. At any time, each worker is either "working" or "on the phone." Each "working" period of worker $\boldsymbol{i}$ lasts for an exponentially distributed time with rate $\boldsymbol{\lambda_i}$, and each "on the phone" period lasts for an exponentially distributed time with rate $\boldsymbol{\mu_i}$, $\boldsymbol{i = 1, 2, 3, 4}$.** *(Tut 10)*
>
> **(a) What proportion of time are all workers "working"?**
>
> Four phones for four workers, so nobody waits. Worker $i$ alone is the two-state chain working $\xrightarrow{\lambda_i}$ phone $\xrightarrow{\mu_i}$ working, independent of the others, and works a fraction $\frac{\mu_i}{\lambda_i + \mu_i}$ of the time. Independent components multiply:
>
> $$
> P(\text{all working}) = \prod_{i=1}^{4}\frac{\mu_i}{\lambda_i + \mu_i}
> $$
>
> **Let $\boldsymbol{X_i(t)}$ equal 1 if worker $\boldsymbol{i}$ is working at time $\boldsymbol{t}$, and let it be 0 otherwise. Let $\boldsymbol{X(t) = (X_1(t), X_2(t), X_3(t), X_4(t))}$.**
>
> **(b) Argue that $\boldsymbol{\{X(t), t \ge 0\}}$ is a continuous-time Markov chain and give its infinitesimal rates.**
>
> In state $x \in \{0, 1\}^4$ (16 states) each worker runs an independent exponential clock, $\text{Expo}(\lambda_i)$ if $x_i = 1$ and $\text{Expo}(\mu_i)$ if $x_i = 0$. The holding time is their minimum, exponential, and the first ring sets the next state, so $X$ is a CTMC. Only one coordinate flips at a time. With $x^{(i)}$ = $x$ with coordinate $i$ flipped, $G$ is $16 \times 16$ with
>
> $$
> G_{x,x^{(i)}} = \begin{cases}\lambda_i & x_i = 1\\ \mu_i & x_i = 0\end{cases}, \qquad G_{xy} = 0 \text{ for every other } y \ne x
> $$
>
> **(c) Is $\boldsymbol{\{X(t)\}}$ time reversible? Why or why not?**
>
> ✅. Finite and irreducible, hence positive recurrent: $\pi$ exists and is unique. The product of (a),
>
> $$
> \pi(x) = \prod_{i=1}^{4}\Big(\frac{\mu_i}{\lambda_i + \mu_i}\Big)^{x_i}\Big(\frac{\lambda_i}{\lambda_i + \mu_i}\Big)^{1 - x_i}
> $$
>
> solves detailed balance on every edge: for $x_i = 1$, both sides of $\pi(x)\lambda_i = \pi(x^{(i)})\mu_i$ equal the other workers' factors times $\frac{\lambda_i\mu_i}{\lambda_i + \mu_i}$. So $\pi$ is stationary and $X$ is reversible.
>
> **Suppose now that one of the phones has broken down. Suppose that a worker who is about to use a phone but finds them all being used begins a new "working" period.**
>
> **(d) What proportion of time are all workers "working"?**
>
> With 3 phones, $(0, 0, 0, 0)$ is never entered: a worker who finds all 3 phones busy starts a new $\text{Expo}(\lambda_i)$ working period, the same as staying (memoryless). So the chain is the reversible chain of (c) truncated to $A = \{0, 1\}^4 \setminus \{(0, 0, 0, 0)\}$, finite and irreducible, hence positive recurrent: $\pi^A$ exists and is unique.
>
> $$
> \begin{aligned}
> P(\text{all working}) &= \frac{\pi(1, 1, 1, 1)}{1 - \pi(0, 0, 0, 0)} && \text{truncation}\\
> \pi(1, 1, 1, 1) &= \prod_{i=1}^{4}\frac{\mu_i}{\lambda_i + \mu_i}, \qquad \pi(0, 0, 0, 0) = \prod_{i=1}^{4}\frac{\lambda_i}{\lambda_i + \mu_i} && \text{(c)}
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. A chemical reaction is modeled as an irreducible, positive recurrent CTMC with state space $\boldsymbol{\{A, B, C\}}$. We assign numerical values to the states for the expected value calculation: let $\boldsymbol{A = 1}$, $\boldsymbol{B = 2}$, $\boldsymbol{C = 3}$.**
>
> **The only non-zero transition rates (per minute) are:**
>
> - **From $\boldsymbol{A}$ to $\boldsymbol{B}$: rate 2**
> - **From $\boldsymbol{B}$ to $\boldsymbol{A}$: rate 1; From $\boldsymbol{B}$ to $\boldsymbol{C}$: rate 1**
> - **From $\boldsymbol{C}$ to $\boldsymbol{A}$: rate 3** *(Tut 9)*
>
> **1. Find the long-run proportions $\boldsymbol{\pi_A, \pi_B, \pi_C}$.**
>
> Irreducible and positive recurrent (given, and also finite with $A \to B \to C \to A$): $\pi$ exists and is unique. Balance at $B$ and $C$ (the one at $A$ is dropped):
>
> $$
> \begin{aligned}
> 2\pi_B &= 2\pi_A \implies \pi_B = \pi_A && \text{balance at } B\\
> 3\pi_C &= \pi_B \implies \pi_C = \tfrac13\pi_A && \text{balance at } C\\
> \pi_A\left(1 + 1 + \tfrac13\right) &= 1 \implies \pi = \left(\tfrac37, \tfrac37, \tfrac17\right)
> \end{aligned}
> $$
>
> **2. What is the long-run average number of times the process leaves state $\boldsymbol{B}$ per minute?**
>
> $$
> \pi_B\lambda_B = \tfrac37 \cdot (1 + 1) = \tfrac67
> $$
>
> **3. What is the long-run average transition rate from $\boldsymbol{B}$ to $\boldsymbol{A}$?**
>$$
> \pi_BG_{BA} = \tfrac37 \cdot 1 = \tfrac37
> $$
> 
>**4. Calculate the long-run expected state value of the CTMC.**
> 
>$$
> \pi r = \left(\tfrac37, \tfrac37, \tfrac17\right)\begin{pmatrix}1\\ 2\\ 3\end{pmatrix} = \tfrac{12}{7}, \qquad r = (1, 2, 3)^\top
> $$

> [!NOTE]
>
> **Q. Let $\boldsymbol{X = \{X(t), t \ge 0\}}$ be a continuous time Markov chain on $\boldsymbol{S = \{1, 2, 3\}}$. The generator matrx is $\boldsymbol{G =} \begin{pmatrix}\boldsymbol{-2} & \boldsymbol{2} & \boldsymbol{0}\\ \boldsymbol{1} & \boldsymbol{-3} & \boldsymbol{2}\\ \boldsymbol{0} & \boldsymbol{4} & \boldsymbol{-4}\end{pmatrix}$.** *(Spring 2020 final)*
>
> **(a) If we start from state 1, compute $\boldsymbol{P'_{1,i}(0+)}$ for all $\boldsymbol{i \in S}$, where $\boldsymbol{P'_{1,i}(t) = \frac{d}{dt}P[X(t) = i \mid X(0) = 1]}$.**
>
> $P'_0 = G$, so the derivatives $P'_{1,i}(0+)$ are row 1 of $G$:
>
> $$
> (G_{11}, G_{12}, G_{13}) = (-2, 2, 0)
> $$
>
> **(b) Find a stationary distribution of the CTMC $\boldsymbol{X}$.**
>
> Finite and irreducible ($1 \rightleftarrows 2 \rightleftarrows 3$), hence positive recurrent: $\pi$ exists and is unique. Balance at 1 and 3 (the one at 2 is dropped):
>
> $$
> \begin{aligned}
> 2\pi_1 &= \pi_2 && \text{balance at 1}\\
> 4\pi_3 &= 2\pi_2 \implies \pi_3 = \pi_1 && \text{balance at 3}\\
> \pi_1(1 + 2 + 1) &= 1 \implies \pi = \left(\tfrac14, \tfrac12, \tfrac14\right)
> \end{aligned}
> $$
>
> **(c) Compute the jump matrix $\boldsymbol{J}$ and holding time rates $\boldsymbol{\{\lambda(i), i \in S\}}$. Is the CTMC positive recurrent?**
>
> $\lambda_i = -G_{ii}$ and $J_{ij} = \frac{G_{ij}}{\lambda_i}$, with $J$ $3 \times 3$:
>
> $$
> (\lambda_1, \lambda_2, \lambda_3) = (2, 3, 4), \qquad J = \begin{pmatrix}0 & 1 & 0\\ \frac13 & 0 & \frac23\\ 0 & 1 & 0\end{pmatrix}
> $$
>
> ✅ positive recurrent: finite and irreducible.
>
> **(d) Specify the inputs for a uniformization Markov chain by specifying a jump matrix $\boldsymbol{\hat J}$ and holding time rates $\boldsymbol{\{\hat\lambda(i), i \in S\}}$.**
>
> One rate for every state, and $\hat J$ is $3 \times 3$:
>
> $$
> \hat\lambda = \max_{i \in S}\lambda_i = 4, \qquad \hat J = I + \tfrac14G = \begin{pmatrix}\frac12 & \frac12 & 0\\ \frac14 & \frac14 & \frac12\\ 0 & 1 & 0\end{pmatrix}
> $$
>
> Then $X(t) = Y_{N(t)}$, with $Y$ a DTMC with matrix $\hat J$ and $N$ an independent Poisson process of rate 4.

> [!NOTE]
>
> **Q. Let $\boldsymbol{\{X_t\}}$ be a CTMC with state space $\boldsymbol{\{0, 1, 2\}}$ and transition matrix**
>
> $$
> P(t) = \begin{pmatrix}\frac{3}{16} + \frac{3}{16}e^{-8t} + Ke^{-4t} & \frac38 - \frac38e^{-8t} & \frac{7}{16} + \frac{3}{16}e^{-8t} - \frac58e^{-4t}\\ \frac{3}{16} - \frac{5}{16}e^{-8t} + \frac18e^{-4t} & h(t) & \frac{7}{16} - \frac{5}{16}e^{-8t} + Le^{-4t}\\ \frac{3}{16} + \frac{3}{16}e^{-8t} - \frac38e^{-4t} & \frac38 - \frac38e^{-8t} & \frac{7}{16} + \frac{3}{16}e^{-8t} + \frac38e^{-4t}\end{pmatrix}
> $$
>
> **where $\boldsymbol{K}$ and $\boldsymbol{L}$ are constants and $\boldsymbol{h(t)}$ is an unknown function.** *(Fall 2023 final, Fall 2024 final)*
>
> **(a) Determine the values of $\boldsymbol{K}$ and $\boldsymbol{L}$.**
>
> $P_0 = I$ ($3 \times 3$):
>
> $$
> \begin{aligned}
> P_0(0, 0) &= \tfrac{3}{16} + \tfrac{3}{16} + K = 1 \implies K = \tfrac58\\
> P_0(1, 2) &= \tfrac{7}{16} - \tfrac{5}{16} + L = 0 \implies L = -\tfrac18
> \end{aligned}
> $$
>
> **(b) Determine the functional form of $\boldsymbol{h(t)}$.**
>
> Row 1 sums to 1:
>
> $$
> h(t) = 1 - P_t(1, 0) - P_t(1, 2) = \tfrac38 + \tfrac58e^{-8t}
> $$
>
> **(c) Given $\boldsymbol{P(X_{1.5} = 1) = P(X_{1.5} = 2) = 1/2}$, determine the probability that $\boldsymbol{X_{2.5} = 0}$.**
>
> One time unit later, with the row $P(X_{1.5} = \cdot\,) = \left(0, \frac12, \frac12\right)$ ($1 \times 3$) and $P_1$ ($3 \times 3$), entry 0 is the row times column 0 of $P_1$:
>
> $$
> \begin{aligned}
> P(X_{2.5} = \cdot\,) &= P(X_{1.5} = \cdot\,)\,P_1 && \text{C–K}\\
> P(X_{2.5} = 0) &= \left(0, \tfrac12, \tfrac12\right)\begin{pmatrix}P_1(0, 0)\\ P_1(1, 0)\\ P_1(2, 0)\end{pmatrix} = \tfrac{3}{16} - \tfrac{1}{16}e^{-8} - \tfrac18e^{-4}
> \end{aligned}
> $$
>
> **(d) Find the stationary distribution of this CTMC.**
>
> Letting $t \to \infty$, the exponentials die out and every row of $P_t$ tends to the same row, the stationary distribution:
>
> $$
> \pi = \lim_{t\to\infty}P_t(i, \cdot) = \left(\tfrac{3}{16}, \tfrac38, \tfrac{7}{16}\right)
> $$
>
> **(e) Suppose $\boldsymbol{X_0 = 0}$ and $\boldsymbol{X_2 = 2}$. Given this, determine the probability that $\boldsymbol{X_1 = 1}$.**
>
> Read $P_1(0, 1)$, $P_1(1, 2)$ and $P_2(0, 2)$ off the matrix:
>
> $$
> \begin{aligned}
> P(X_1 = 1 \mid X_0 = 0, X_2 = 2) &= \frac{P(X_0 = 0, X_1 = 1, X_2 = 2)}{P(X_0 = 0, X_2 = 2)} && \text{definition}\\
> &= \frac{P_1(0, 1)\,P_1(1, 2)}{P_2(0, 2)} && \text{Markov property}\\
> &= \frac38 \cdot \frac{(1 - e^{-8})(7 - 2e^{-4} - 5e^{-8})}{7 - 10e^{-8} + 3e^{-16}} \approx 0.373
> \end{aligned}
> $$
>
> **(f) Assuming that the current state is $\boldsymbol{i \in \{0, 1, 2\}}$, how long does it take on average for the system to transition to other states? In other words, if we denote $\boldsymbol{T_i = \min\{t : X_t \ne i \mid X_0 = i\}}$, what's the expectation of $\boldsymbol{E[T_i]}$?**
>
> $T_i$ is the holding time $H_i \sim \text{Expo}(\lambda_i)$, with $\lambda_i = -G_{ii}$ and $G = P'_0$:
>
> $$
> \begin{aligned}
> G_{00} &= P'_0(0, 0) = -\tfrac{24}{16} - \tfrac{20}{8} = -4 \implies E[T_0] = \tfrac14\\
> G_{11} &= P'_0(1, 1) = -5 \implies E[T_1] = \tfrac15\\
> G_{22} &= P'_0(2, 2) = -\tfrac{24}{16} - \tfrac{12}{8} = -3 \implies E[T_2] = \tfrac13
> \end{aligned}
> $$
>
> The official solution numbers the states 1, 2, 3: its $E[T_1] = \frac14$, $E[T_2] = \frac15$, $E[T_3] = \frac13$ are $E[T_0]$, $E[T_1]$, $E[T_2]$ here.

> [!NOTE]
>
> **Q. Consider a birth and death process with birth rates $\boldsymbol{\lambda_i = (i + 1)\lambda}$, $\boldsymbol{i \ge 0}$, and death rates $\boldsymbol{\mu_i = i\mu}$, $\boldsymbol{i \ge 0}$. Let $\boldsymbol{\rho = \frac{\mu}{\lambda}}$.** *(HW4)*
>
> **(a) Determine the expected time to go from state 0 to state 4.**
>
> Up-rate $G_{i,i+1} = (i + 1)\lambda$, down-rate $G_{i,i-1} = i\mu$. The passage-time recursion from $E[T_{0 \to 1}] = \frac1\lambda$, by induction on $i$:
>
> $$
> \begin{aligned}
> E[T_{i \to i+1}] &= \frac{1}{(i + 1)\lambda} + \frac{i\mu}{(i + 1)\lambda}E[T_{i-1 \to i}] && \text{recursion}\\
> &= \frac{1}{(i + 1)\lambda}\Big(1 + \rho\sum_{k=0}^{i-1}\rho^k\Big) = \frac{1}{(i + 1)\lambda}\sum_{k=0}^{i}\rho^k && \text{induction}\\
> E[T_{0 \to 4}] &= \sum_{i=0}^{3}E[T_{i \to i+1}]\\
> &= \frac1\lambda\Big(1 + \frac{1 + \rho}{2} + \frac{1 + \rho + \rho^2}{3} + \frac{1 + \rho + \rho^2 + \rho^3}{4}\Big)\\
> &= \frac{25 + 13\rho + 7\rho^2 + 3\rho^3}{12\lambda}
> \end{aligned}
> $$
>
> At $\rho = 1$ this is $\frac{4}{\lambda}$.
>
> **(b) Find the stationary distribution of this birth and death process. Under what condition does it exist?**
>
> Irreducible (every up-rate, and every down-rate from $i \ge 1$, is positive) and non-explosive ($\sum_{n \ge 0}\frac{1}{(n + 1)\lambda} = \infty$), so $\pi$ exists iff the birth–death sum converges, and is then unique:
>
> $$
> \begin{aligned}
> \pi_nG_{n,n+1} &= \pi_{n+1}G_{n+1,n} \implies \pi_{n+1} = \frac{(n + 1)\lambda}{(n + 1)\mu}\pi_n = \frac1\rho\,\pi_n && \text{detailed balance}\\
> \implies \pi_n &= \pi_0\rho^{-n}\\
> \sum_{n \ge 0}\rho^{-n} < \infty &\iff \rho > 1, \text{ i.e. } \mu > \lambda\\
> \pi_n &= \Big(1 - \frac1\rho\Big)\rho^{-n}, \quad n \ge 0
> \end{aligned}
> $$

## 6. Queueing Models

### 6.1 Kendall's Notation and Little's Law

- ==**$\boldsymbol{F_A/F_B/s}$**==: interarrival law / service law / number of servers.
  - ==**M**== = exponential, ==**G**== = general
  - M/M/$s$: arrival rate $\lambda$, service rate $\mu$ per server, $\theta = \frac{\lambda}{\mu}$
  - M/M/$s$/$K$: at most $K$ in the system, so an arrival that finds $K$ is lost
- ==**Little's law**==: $L$ = long-run mean number in the system, $W$ = mean time in the system per customer that enters:

  $$
  L = \lambda_{\text{eff}}W, \qquad \lambda_{\text{eff}} = \sum_{n \in E}G_{n,n+1}\pi_n
  $$

  - capacity $K$, constant $\lambda$: $\lambda_{\text{eff}} = \lambda(1 - \pi_K)$
- ==**PASTA**== (Poisson arrivals see time averages): an arrival finds $n$ in the system w.p. $\pi_n$ → the blocked fraction is $\pi_K$.

### 6.2 M/M/1

- Up-rate $\lambda$, down-rate $\mu$, holding rates $\lambda_0 = \lambda$, $\lambda_i = \lambda + \mu$ ($i \ge 1$).

  <img src="assets/chap4-mm1.svg" alt="rate diagram" />

- Irreducible, and

  $$
  \begin{cases}\text{positive recurrent} & \lambda < \mu\\ \text{null recurrent} & \lambda = \mu\\ \text{transient} & \lambda > \mu\end{cases}
  $$

- $\lambda < \mu$: the birth–death formula gives a shifted geometric law, $X + 1 \sim \text{Geo}(1 - \theta)$ on $\{1, 2, \dots\}$ for $X \sim \pi$:

  $$
  \begin{aligned}
  \pi_k &= (1 - \theta)\theta^k, \quad k \ge 0, \qquad P(X > 100) = \theta^{101}\\
  L &= E[X] = \frac{1}{1 - \theta} - 1 = \frac{\theta}{1 - \theta}\\
  W &= \frac{L}{\lambda} = \frac{1}{\mu - \lambda} && \text{Little's law}
  \end{aligned}
  $$

- **Time in system** (one exponential server, FCFS): an arrival that finds $N = n$ waits for the $n$ services ahead (the one in progress restarts by memorylessness), then its own:

  $$
  T \mid N = n \sim \text{Gamma}(n + 1, \mu), \qquad E[T \mid N = n] = \frac{n + 1}{\mu}
  $$

> [!TIP]
>
> **Optional: $\boldsymbol{G}$ and $\boldsymbol{J}$ written out** (infinite, rows and columns $0, 1, 2, \dots$)
>
> $$
> \begin{aligned}
> G &= \begin{pmatrix}-\lambda & \lambda & 0 & \cdots\\ \mu & -(\lambda + \mu) & \lambda & \cdots\\ 0 & \mu & -(\lambda + \mu) & \cdots\\ \vdots & & \ddots & \ddots\end{pmatrix}\\
> J_{01} &= 1, \qquad J_{i,i+1} = \frac{\lambda}{\lambda + \mu}, \quad J_{i,i-1} = \frac{\mu}{\lambda + \mu} \ \ (i \ge 1)
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. (Queueing Analysis and Little's Law) In an M/M/1 queue, arrivals follow a Poisson process (rate $\boldsymbol{\lambda}$) and service is exponential (rate $\boldsymbol{\mu}$).**
>
> **1. Given the long-run average number of customers in the system is $\boldsymbol{L = \frac{\lambda}{\mu - \lambda}}$** *(Tut 11)*
>
> **2. Use Little's Law ($\boldsymbol{L = \lambda W}$) to derive the average time $\boldsymbol{W}$ a customer spends in the system**
>
> The given $L$ needs $\lambda < \mu$ (positive recurrent). Nobody is blocked, so $\lambda_{\text{eff}} = \lambda$:
>
> $$
> W = \frac{L}{\lambda} = \frac{1}{\mu - \lambda}
> $$
>
> **3. According to PASTA, what is the probability that an arriving customer finds $\boldsymbol{n}$ people already in the system?**
>
> Poisson arrivals see the stationary law of M/M/1, with $\theta = \frac{\lambda}{\mu} < 1$:
>
> $$
> P(\text{finds } n) = \pi_n = (1 - \theta)\theta^n, \quad n \ge 0
> $$

> [!NOTE]
>
> **Q. Consider a first come first serve M/M/1 queue, with arrival rate $\boldsymbol{\lambda}$ and service rate $\boldsymbol{\mu}$, where $\boldsymbol{\lambda < \mu}$, that is in steady state. Given that customer $\boldsymbol{C}$ spends a total of $\boldsymbol{t}$ time units in the system, what is the conditional distribution of the number of others that were present when $\boldsymbol{C}$ arrived?** *(Chen's slides)*
>
> Let $N$ be the number $C$ finds, so $N \sim \pi$ by PASTA, and $T \mid N = n \sim \text{Gamma}(n + 1, \mu)$ (time in system). By Bayes, with $t$ fixed, the factors without $n$ only normalise:
>
> $$
> \begin{aligned}
> P(N = n) &= (1 - \theta)\theta^n\\
> f_{T \mid N}(t \mid n) &= \mu e^{-\mu t}\frac{(\mu t)^n}{n!} && \text{Gamma density}\\
> P(N = n \mid T = t) &= \frac{P(N = n)\,f_{T \mid N}(t \mid n)}{f_T(t)} \propto \theta^n\frac{(\mu t)^n}{n!} = \frac{(\lambda t)^n}{n!} && \theta\mu = \lambda\\
> \implies N \mid T = t &\sim \text{Poisson}(\lambda t)
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. Customers arrive at a single-server queue in a Poisson stream of rate $\boldsymbol{\lambda}$. Each customer has a service requirement distributed as the sum of two independent exponential random variables of parameter $\boldsymbol{\mu}$. Service requirements are independent of one another and of the arrival process.** *(Fall 2020 final)*
>
> **(a) Model the system as a CTMC by writing down the states of the system and transition rate diagram (or the generator matrix $\boldsymbol{Q}$).**
>
> State $k$ = number of service phases left in the system ($k \ge 0$): an arrival adds 2 phases, a finished phase removes 1. So $k$ means $\lceil k/2 \rceil$ customers, the one in service with 2 phases left ($k$ even) or 1 ($k$ odd).
>
> $$
> G_{k,k+2} = \lambda \ (k \ge 0), \qquad G_{k,k-1} = \mu \ (k \ge 1)
> $$
>
> $G$ is infinite, rows and columns $k = 0, 1, 2, \dots$:
>
> $$
> G = \begin{pmatrix}-\lambda & 0 & \lambda & 0 & \cdots\\ \mu & -(\lambda + \mu) & 0 & \lambda & \cdots\\ 0 & \mu & -(\lambda + \mu) & 0 & \cdots\\ \vdots & & \ddots & \ddots & \ddots\end{pmatrix}
> $$
>
> **(b) Prove that the system is positive recurrent if and only if $\boldsymbol{\lambda/\mu < 1/2}$.**
>
> Irreducible ($k \to k + 2 \to k + 1$ and $k \to k - 1$) and non-explosive (rates $\le \lambda + \mu$), so positive recurrent $\iff$ $\pi G = 0$ has a probability solution. Cut between $\{0, \dots, k\}$ and the states above: $k - 1 \to k + 1$ and $k \to k + 2$ cross up, only $k + 1 \to k$ crosses down:
>
> $$
> \mu\pi_{k+1} = \lambda(\pi_{k-1} + \pi_k), \quad k \ge 0, \ \pi_{-1} = 0
> $$
>
> The cut at 0 is the balance at 0, and the cut at $k$ minus the cut at $k - 1$ is the balance at $k$, so these equations are $\pi G = 0$. Try $\pi_k = x^k$ in them:
>
> $$
> \begin{aligned}
> \pi_k = x^k &\implies f(x) = \mu x^2 - \lambda x - \lambda = 0 && \text{cut equation}\\
> f(0) = -\lambda < 0 &\implies x_- < 0 < x_+, \quad x_+ + x_- = \frac{\lambda}{\mu} > 0 && \text{roots}\\
> &\implies \lvert x_- \rvert < x_+\\
> \pi_{-1} = 0 &\implies \pi_k = c\left(x_+^{k+1} - x_-^{k+1}\right) > 0 && \text{all solutions}\\
> \sum_{k \ge 0}\pi_k < \infty &\iff x_+ < 1 \iff f(1) = \mu - 2\lambda > 0 \iff \frac{\lambda}{\mu} < \frac12
> \end{aligned}
> $$
>
> The cuts are a two-term recursion, so every solution is $Ax_+^k + Bx_-^k$, and $\pi_{-1} = 0$ leaves this one family. A suitable $c$ makes it a probability exactly when it is summable.
>
> Each customer brings mean work $\frac{2}{\mu}$, so this is load $\frac{2\lambda}{\mu} < 1$.
>
> The official solution plugs in a single $x^n$, which meets neither $\lambda\pi_0 = \mu\pi_1$ nor the equation at state 1, so both roots are needed.

### 6.3 M/M/$s$ and M/M/$\infty$

- **M/M/$\boldsymbol{s}$**: up-rate $\lambda$, down-rate $\min(i, s)\,\mu$, holding rate $\lambda_i = \lambda + \min(i, s)\,\mu$.

  <img src="assets/chap4-mms.svg" alt="rate diagram" />

  - irreducible
  - positive recurrent iff $\lambda < s\mu$ (null iff $\lambda = s\mu$, transient iff $\lambda > s\mu$)
  - the birth–death formula:

    $$
    \begin{aligned}
    \pi_n &= \begin{cases}\pi_0\frac{\theta^n}{n!} & n < s\\ \pi_0\frac{\theta^n}{s!\,s^{n-s}} & n \ge s\end{cases}\\
    \pi_0 &= \Big[\sum_{n=0}^{s-1}\frac{\theta^n}{n!} + \frac{\theta^s}{s!}\cdot\frac{s}{s - \theta}\Big]^{-1}
    \end{aligned}
    $$

- **M/M/$\boldsymbol{\infty}$**: up-rate $\lambda$, down-rate $n\mu$.

  <img src="assets/chap4-mminf.svg" alt="rate diagram" />

  - irreducible and positive recurrent for all $\lambda, \mu > 0$:

    $$
    \pi_n = \pi_0\prod_{k=0}^{n-1}\frac{\lambda}{(k + 1)\mu} = \pi_0\frac{\theta^n}{n!} \implies \pi_n = e^{-\theta}\frac{\theta^n}{n!}, \ \text{i.e. } \text{Poisson}(\theta)
    $$

> [!NOTE]
>
> **Q. M/M/1 queue, M/M/$\boldsymbol{\infty}$ queue, M/M/$\boldsymbol{c}$ queue: arrival rate $\boldsymbol{\lambda}$, service rate $\boldsymbol{\mu}$.**
>
> **In order to have stationary distribution, what condition should $\boldsymbol{\lambda}$ and $\boldsymbol{\mu}$ satisfy?** *(Chen's slides)*
>
> Each is an irreducible birth–death process, non-explosive (up-rate $\lambda$), so $\pi$ exists iff $\sum_{n \ge 0}\prod_{k=0}^{n-1}\frac{G_{k,k+1}}{G_{k+1,k}} < \infty$:
>
> $$
> \begin{aligned}
> \text{M/M/1: } & \sum_{n \ge 0}\theta^n < \infty \iff \lambda < \mu\\
> \text{M/M/}\infty\text{: } & \sum_{n \ge 0}\frac{\theta^n}{n!} = e^\theta < \infty \ \text{ always}\\
> \text{M/M/}c\text{: } & \text{tail } \sum_{n \ge c}\frac{\theta^n}{c!\,c^{n-c}} < \infty \iff \lambda < c\mu
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. Consider an M/M/$\boldsymbol{\infty}$ queue where customers arrive according to a Poisson process with rate $\boldsymbol{\lambda = 5}$ per minute. Each customer requires an exponentially distributed service time with mean $\boldsymbol{\frac{1}{\mu} = \frac13}$ minutes.** *(HW4)*
>
> M/M/$\infty$ is irreducible and positive recurrent for all $\lambda, \mu > 0$. With $\theta = \frac{\lambda}{\mu} = \frac53$, the number $N$ in the system at a random time in steady state is $\text{Poisson}\big(\frac53\big)$.
>
> **(a) What is the probability that exactly $\boldsymbol{n = 4}$ customers are in the system at a random point in time?**
>
> $$
> P(N = 4) = e^{-5/3}\frac{\theta^4}{4!} = e^{-5/3}\frac{5^4}{3^4 \cdot 4!} = \frac{625}{1944}e^{-5/3} \approx 0.0607
> $$
>
> **(b) What is the expected number of customers in the system?**
>
> $$
> E[N] = \theta = \frac53
> $$
>
> **(c) What is the variance of the number of customers in the system?**
>
> A Poisson variance equals its mean:
>
> $$
> \mathrm{Var}(N) = \theta = \frac53
> $$

### 6.4 Finite Capacity and Balking

- A finite birth–death queue with all its rates positive is positive recurrent (finite + irreducible): solve it by the birth–death formula.
- ==**M/M/1/$\boldsymbol{K}$**==: $\pi_n = \pi_0\theta^n$, $n = 0, \dots, K$:

  $$
  \pi_0 = \frac{1 - \theta}{1 - \theta^{K+1}} \ (\theta \ne 1), \qquad L = \sum_{n=0}^{K}n\pi_n, \qquad \lambda_{\text{eff}} = \lambda(1 - \pi_K)
  $$

- ==**Balking**==: an arrival that finds $n$ joins w.p. $b_n$ → up-rate $\lambda b_n$.
- **Independent routing**: Poisson arrivals sent to server $r$ w.p. $p_r$ form independent Poisson streams of rates $\lambda p_r$ (thinning) → separate queues are independent.

> [!NOTE]
>
> **Q. A service center has a maximum capacity of 3 customers (state space $\boldsymbol{\{0, 1, 2, 3\}}$, where $\boldsymbol{X(t)}$ = number of customers in the system at time $\boldsymbol{t}$). The CTMC is a birth-death process (only adjacent state transitions) with:**
>
> - **Birth rate (customer arrival): $\boldsymbol{\lambda = 3}$ (arrivals follow a Poisson process; no arrivals when the system is full, $\boldsymbol{\lambda_3 = 0}$)**
> - **Death rate (customer service): 2 servers, each with service rate $\boldsymbol{\mu = 2}$ (1 server active for 1 customer, 2 servers active for $\boldsymbol{\ge 2}$ customers)** *(Tut 9)*
>
> **1. Identify the birth rates $\boldsymbol{\lambda_i}$ ($\boldsymbol{i}$ to $\boldsymbol{i + 1}$) and death rates $\boldsymbol{\mu_i}$ ($\boldsymbol{i}$ to $\boldsymbol{i - 1}$) for all states $\boldsymbol{i = 0, 1, 2, 3}$.**
>
> $$
> \begin{aligned}
> (G_{i,i+1})_{i=0}^{3} &= (3, 3, 3, 0) && \lambda\mathbf 1\{i < 3\}\\
> (G_{i,i-1})_{i=0}^{3} &= (0, \mu, 2\mu, 2\mu) = (0, 2, 4, 4) && \min(i, 2)\,\mu
> \end{aligned}
> $$
>
> **2. Find the long-run proportions $\boldsymbol{\pi_0, \pi_1, \pi_2, \pi_3}$ (stationary distribution) for the CTMC.**
>
> Finite and irreducible, hence positive recurrent: $\pi$ exists and is unique. Balancing the flows between neighbouring states, $\pi_nG_{n,n+1} = \pi_{n+1}G_{n+1,n}$ (detailed balance):
>
> $$
> \begin{aligned}
> 3\pi_0 &= 2\pi_1, \qquad 3\pi_1 = 4\pi_2, \qquad 3\pi_2 = 4\pi_3\\
> \implies \pi_1 &= \tfrac32\pi_0, \qquad \pi_2 = \tfrac98\pi_0, \qquad \pi_3 = \tfrac{27}{32}\pi_0\\
> \pi_0\left(1 + \tfrac32 + \tfrac98 + \tfrac{27}{32}\right) &= \pi_0\cdot\tfrac{143}{32} = 1 \implies \pi = \tfrac{1}{143}(32, 48, 36, 27)
> \end{aligned}
> $$
>
> **3. What is the long-run proportion of time the system is full (state 3)?**
>
> $$
> \pi_3 = \tfrac{27}{143} \approx 0.189
> $$

> [!NOTE]
>
> **Q. A small call center has 2 homogeneous agents and 3 phone lines (i.e., an M/M/2/3 system). Calls arrive according to a Poisson process with rate $\boldsymbol{\lambda = 2}$ calls per minute, and processing times are i.i.d. exponentially distributed with a mean of 4 minutes. If all 3 lines are busy, arriving calls are lost. Let $\boldsymbol{X(t)}$ be the number of calls in the system, with state space $\boldsymbol{E = \{0, 1, 2, 3\}}$.** *(Quiz 4 Wednesday)*
>
> **(a) Draw the rate diagram and write down the balance equations ("flow in = flow out") for all states.**
>
> Each busy agent serves at rate $\mu = \frac14$ per minute, and at most 2 agents are busy:
>
> $$
> \begin{aligned}
> G_{n,n+1} &= \lambda = 2 \ \ (n = 0, 1, 2)\\
> G_{n,n-1} &= \min(n, 2)\,\mu = \tfrac14, \tfrac12, \tfrac12 \ \ (n = 1, 2, 3)
> \end{aligned}
> $$
>
> <img src="assets/chap4-quiz4-callcenter.svg" alt="rate diagram" />
>
> Flow out of each state = flow into it:
>
> $$
> \begin{aligned}
> \text{state 0: } & 2\pi_0 = \tfrac14\pi_1\\
> \text{state 1: } & \left(2 + \tfrac14\right)\pi_1 = 2\pi_0 + \tfrac12\pi_2\\
> \text{state 2: } & \left(2 + \tfrac12\right)\pi_2 = 2\pi_1 + \tfrac12\pi_3\\
> \text{state 3: } & \tfrac12\pi_3 = 2\pi_2
> \end{aligned}
> $$
>
> **(b) Solve the equations from (a), along with $\boldsymbol{\sum_i \pi_i = 1}$, to find the stationary distribution $\boldsymbol{\pi = (\pi_0, \pi_1, \pi_2, \pi_3)}$.**
>
> Finite and irreducible, hence positive recurrent: $\pi$ exists and is unique. Solving in order:
>
> $$
> \begin{aligned}
> \pi_1 &= 8\pi_0 && \text{state 0}\\
> \pi_2 &= 2\left(\tfrac94\pi_1 - 2\pi_0\right) = 32\pi_0 && \text{state 1}\\
> \pi_3 &= 4\pi_2 = 128\pi_0 && \text{state 3}\\
> (1 + 8 + 32 + 128)\pi_0 &= 1 \implies \pi = \tfrac{1}{169}(1, 8, 32, 128) && \text{normalize}
> \end{aligned}
> $$
>
> **(c) Using $\boldsymbol{\pi}$, calculate the long-run fraction of time both agents are busy and the long-run average number of calls in the system.**
>
> Both agents are busy in states 2 and 3. With $\pi$ a $1 \times 4$ row:
>
> $$
> \begin{aligned}
> \pi\begin{pmatrix}0\\ 0\\ 1\\ 1\end{pmatrix} &= \tfrac{32 + 128}{169} = \tfrac{160}{169} \approx 0.947 && \text{states } 2, 3\\
> L = \pi\begin{pmatrix}0\\ 1\\ 2\\ 3\end{pmatrix} &= \tfrac{8 + 2 \cdot 32 + 3 \cdot 128}{169} = \tfrac{456}{169} \approx 2.70 && r = (n)_{n \in E}
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. A small barbershop, operated by a single barber, has room for at most two waiting customers, excluding the one being served. That is, the maximum number of customers in the shop is 3. Potential customers arrive according to a Poisson process with rate of 9 per hour, and the service times are exponentially distributed with mean 10 minutes.**
>
> **When a customer arrives and observes $\boldsymbol{x}$ customer in the shop, he/she will enter with probability $\boldsymbol{(2/3)^x}$, $\boldsymbol{x = 0, 1}$, and 2. When a customer arrives and observes the barbershop full (with three customers inside), he/she leaves.** *(Fall 2024 final)*
>
> **(a) Let $\boldsymbol{X(t)}$ be the number of customers at the barbershop at time $\boldsymbol{t}$. Write down the state space and calculate the jump matrix for this CTMC.**
>
> $E = \{0, 1, 2, 3\}$. By thinning, customers enter at rate $9\left(\frac23\right)^x$ in state $x$, and the barber serves at rate $\mu = \frac{60}{10} = 6$ per hour:
>
> $$
> \begin{aligned}
> G_{x,x+1} &= 9\left(\tfrac23\right)^x = 9, 6, 4 \ \ (x = 0, 1, 2)\\
> G_{x,x-1} &= \mu = 6 \ \ (x = 1, 2, 3)
> \end{aligned}
> $$
>
> <img src="assets/chap4-fall2024.svg" alt="rate diagram" />
>
> $G$ and $J$ are $4 \times 4$, in state order $(0, 1, 2, 3)$:
>
> $$
> \begin{aligned}
> G &= \begin{pmatrix}-9 & 9 & 0 & 0\\ 6 & -12 & 6 & 0\\ 0 & 6 & -10 & 4\\ 0 & 0 & 6 & -6\end{pmatrix}\\
> (\lambda_0, \lambda_1, \lambda_2, \lambda_3) &= (9, 12, 10, 6) && \lambda_x = -G_{xx}\\
> J &= \begin{pmatrix}0 & 1 & 0 & 0\\ \frac12 & 0 & \frac12 & 0\\ 0 & \frac35 & 0 & \frac25\\ 0 & 0 & 1 & 0\end{pmatrix} && J_{xy} = \frac{G_{xy}}{\lambda_x}
> \end{aligned}
> $$
>
> **(b) Find out the long run proportion of time for all the states. Compute the average number of customers in the shop and the average waiting time for each admitted customer.**
>
> Finite and irreducible, hence positive recurrent: $\pi$ exists and is unique, and $\pi_x$ is the long-run proportion of time in state $x$. Balancing the flows between neighbouring states, $\pi_xG_{x,x+1} = \pi_{x+1}G_{x+1,x}$ (detailed balance):
>
> $$
> \begin{aligned}
> 9\pi_0 &= 6\pi_1, \qquad 6\pi_1 = 6\pi_2, \qquad 4\pi_2 = 6\pi_3\\
> \implies \pi_1 &= \tfrac32\pi_0, \qquad \pi_2 = \tfrac32\pi_0, \qquad \pi_3 = \pi_0\\
> \pi_0\left(1 + \tfrac32 + \tfrac32 + 1\right) &= 5\pi_0 = 1 \implies \pi = (0.2, 0.3, 0.3, 0.2)
> \end{aligned}
> $$
>
> With $\pi$ a $1 \times 4$ row:
>
> $$
> \begin{aligned}
> L &= \pi r = (0.2, 0.3, 0.3, 0.2)\begin{pmatrix}0\\ 1\\ 2\\ 3\end{pmatrix} = 1.5 && r = (x)_{x \in E}\\
> \lambda_{\text{eff}} &= (0.2, 0.3, 0.3, 0.2)\begin{pmatrix}9\\ 6\\ 4\\ 0\end{pmatrix} = 4.8 \text{ per hour} && \text{column } G_{x,x+1}\\
> W &= \frac{L}{\lambda_{\text{eff}}} = \frac{1.5}{4.8} \text{ h} = 18.75 \text{ min} && \text{Little's law}\\
> W_q &= W - \frac1\mu = 18.75 - 10 = 8.75 \text{ min} && \tfrac1\mu = 10 \text{ min}
> \end{aligned}
> $$
>
> An admitted customer spends $W = 18.75$ minutes in the shop on average, of which $W_q = 8.75$ minutes are spent waiting for the barber.
>
> **(c) Compute the proportion of potential customers that enter the shop.**
>
> By PASTA a potential customer sees $x$ customers w.p. $\pi_x$, and then enters w.p. $\left(\frac23\right)^x$ ($0$ at $x = 3$):
>
> $$
> (0.2, 0.3, 0.3, 0.2)\begin{pmatrix}1\\ \frac23\\ \frac49\\ 0\end{pmatrix} = 0.2 + 0.2 + \tfrac{2}{15} = \tfrac{8}{15} \approx 0.533
> $$

> [!NOTE]
>
> **Q. A service station features a single gasoline pump. Cars arrive for gasoline according to a Poisson process at an average rate of 15 per hour. If the pump is already in use, incoming customers will leave based on the following probabilities: if there are $\boldsymbol{n}$ cars currently at the station, the probability that a new potential customer will leave is $\boldsymbol{n/3}$ for $\boldsymbol{n = 1, 2}$, or 3. The time required to service a car follows an exponential distribution with a mean of 4 minutes.** *(Fall 2025 final)*
>
> **(a) Define an appropriate Markov chain for this queuing system.**
>
> $X_t$ = number of cars at the station, $E = \{0, 1, 2, 3\}$: an arrival at $n = 3$ leaves w.p. 1.
>
> **(b) Construct the rate diagram for the system.**
>
> $$
> \begin{aligned}
> G_{n,n+1} &= 15\left(1 - \tfrac n3\right) = 15, 10, 5 \ \ (n = 0, 1, 2)\\
> G_{n,n-1} &= \mu = \tfrac{60}{4} = 15 \text{ per hour}
> \end{aligned}
> $$
>
> <img src="assets/chap4-fall2025.svg" alt="rate diagram" />
>
> **(c) Determine the stationary distribution $\boldsymbol{(\pi_j)}$ of the system.**
>
> Finite and irreducible, hence positive recurrent: $\pi$ exists and is unique. Balancing the flows between neighbouring states, $\pi_nG_{n,n+1} = \pi_{n+1}G_{n+1,n}$ (detailed balance):
>
> $$
> \begin{aligned}
> 15\pi_0 &= 15\pi_1, \qquad 10\pi_1 = 15\pi_2, \qquad 5\pi_2 = 15\pi_3\\
> \implies \pi_1 &= \pi_0, \qquad \pi_2 = \tfrac23\pi_0, \qquad \pi_3 = \tfrac29\pi_0\\
> \pi_0\left(1 + 1 + \tfrac23 + \tfrac29\right) &= \pi_0\cdot\tfrac{26}{9} = 1 \implies \pi = \tfrac{1}{26}(9, 9, 6, 2)
> \end{aligned}
> $$
>
> **(d) Find the steady number $\boldsymbol{L}$ of cars in the system and the average rate of car arrivals for those cars that stay.**
>
> $$
> \begin{aligned}
> L &= \pi r = \tfrac{1}{26}(9, 9, 6, 2)\begin{pmatrix}0\\ 1\\ 2\\ 3\end{pmatrix} = \tfrac{27}{26} && r = (n)_{n \in E}\\
> \lambda_{\text{eff}} &= \tfrac{1}{26}(9, 9, 6, 2)\begin{pmatrix}15\\ 10\\ 5\\ 0\end{pmatrix} = \tfrac{255}{26} \text{ per hour} && \text{column } G_{n,n+1}
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. A barbershop has a single barber. Potential customers arrive according to a Poisson process at an average rate of 12 per hour. If there are $\boldsymbol{n}$ customers currently in the shop, a new potential customer will leave without joining with probability $\boldsymbol{n/3}$, for $\boldsymbol{n = 0, 1, 2, 3}$. The time required to serve a customer is exponentially distributed with a mean of 5 minutes.** *(Quiz 4 Wednesday)*
>
> **(a) Define an appropriate Markov chain for this queueing system.**
>
> $X(t)$ = number of customers in the shop at time $t$. $\{X(t), t \ge 0\}$ is a CTMC, a birth–death process, with $E = \{0, 1, 2, 3\}$: an arrival at $n = 3$ leaves w.p. 1.
>
> **(b) Construct the rate diagram for the system.**
>
> A potential customer joins w.p. $1 - \frac n3$, so by thinning:
>
> $$
> \begin{aligned}
> G_{n,n+1} &= 12\left(1 - \tfrac n3\right) = 12, 8, 4 \ \ (n = 0, 1, 2)\\
> G_{n,n-1} &= \mu = \tfrac{60}{5} = 12 \text{ per hour} \ \ (n = 1, 2, 3)
> \end{aligned}
> $$
>
> <img src="assets/chap4-quiz4-barber.svg" alt="rate diagram" />

> [!NOTE]
>
> **Q. A car wash has a single washing bay. Potential customers arrive according to a Poisson process at an average rate of 16 per hour. An arriving driver who finds the bay empty always stays. A driver who finds 1 car at the car wash stays with probability $\boldsymbol{1/2}$, and one who finds 2 cars stays with probability $\boldsymbol{1/4}$. A driver who finds 3 cars always leaves. Washing times are exponentially distributed with a mean of 7.5 minutes.** *(Quiz 4 Thursday)*
>
> **(a) Construct the rate diagram for the system.**
>
> $X(t)$ = number of cars at the car wash, $E = \{0, 1, 2, 3\}$. By thinning, with stay probabilities $1, \frac12, \frac14$ at $n = 0, 1, 2$:
>
> $$
> \begin{aligned}
> G_{n,n+1} &= 16 \cdot 1, \ 16 \cdot \tfrac12, \ 16 \cdot \tfrac14 = 16, 8, 4 \ \ (n = 0, 1, 2)\\
> G_{n,n-1} &= \mu = \tfrac{60}{7.5} = 8 \text{ per hour} \ \ (n = 1, 2, 3)
> \end{aligned}
> $$
>
> <img src="assets/chap4-quiz4-carwash.svg" alt="rate diagram" />
>
> **(b) Determine the stationary distribution $\boldsymbol{(\pi_j)}$ of the system.**
>
> Finite and irreducible, hence positive recurrent: $\pi$ exists and is unique. Balancing the flows between neighbouring states, $\pi_nG_{n,n+1} = \pi_{n+1}G_{n+1,n}$ (detailed balance):
>
> $$
> \begin{aligned}
> 16\pi_0 &= 8\pi_1, \qquad 8\pi_1 = 8\pi_2, \qquad 4\pi_2 = 8\pi_3\\
> \implies \pi_1 &= 2\pi_0, \qquad \pi_2 = 2\pi_0, \qquad \pi_3 = \pi_0\\
> \pi_0(1 + 2 + 2 + 1) &= 6\pi_0 = 1 \implies \pi = \tfrac16(1, 2, 2, 1)
> \end{aligned}
> $$
>
> **(c) In the long-run, what is the average arrival rate of those cars that stay?**
>
> With $\pi$ a $1 \times 4$ row and the column of the rates $G_{n,n+1}$:
>
> $$
> \lambda_{\text{eff}} = \tfrac16(1, 2, 2, 1)\begin{pmatrix}16\\ 8\\ 4\\ 0\end{pmatrix} = \tfrac{16 + 16 + 8}{6} = \tfrac{20}{3} \approx 6.67 \text{ per hour}
> $$

> [!NOTE]
>
> **Q. Customers arrive at a single-server queue in accordance with a Poisson process having rate $\boldsymbol{\lambda}$. However, an arrival that finds $\boldsymbol{n}$ customers already in the system will only join the system with probability $\boldsymbol{\frac{1}{n + 1}}$. That is, with probability $\boldsymbol{\frac{n}{n + 1}}$ such an arrival will not join the system.**
>
> **Show that the limiting distribution of the number of customers in the system is Poisson with mean $\boldsymbol{\frac{\lambda}{\mu}}$. Assume that the service distribution is exponential with rate $\boldsymbol{\mu}$.** *(HW4)*
>
> Balking with $b_n = \frac{1}{n + 1}$ gives a birth–death process:
>
> $$
> G_{n,n+1} = \frac{\lambda}{n + 1}, \qquad G_{n,n-1} = \mu \ \ (n \ge 1)
> $$
>
> Irreducible and non-explosive (rates $\le \lambda + \mu$), so a probability solution of the detailed balance equations is the unique $\pi$ and the limit:
>
> $$
> \begin{aligned}
> \pi_n\frac{\lambda}{n + 1} &= \pi_{n+1}\mu \implies \pi_{n+1} = \frac{\lambda}{(n + 1)\mu}\pi_n && \text{detailed balance}\\
> \implies \pi_n &= \frac{\pi_0}{n!}\Big(\frac{\lambda}{\mu}\Big)^n\\
> \sum_{n \ge 0}\pi_n &= \pi_0e^{\lambda/\mu} = 1 \implies \pi_n = \frac{e^{-\lambda/\mu}}{n!}\Big(\frac{\lambda}{\mu}\Big)^n, \quad n \ge 0
> \end{aligned}
> $$
>
> This is $\text{Poisson}\big(\frac{\lambda}{\mu}\big)$, for all $\lambda, \mu > 0$.

> [!NOTE]
>
> **Q. (A Machine Repair Model) Consider a job shop that consists of $\boldsymbol{M}$ machines and one serviceman. Suppose that the amount of time each machine runs before breaking down is exponentially distributed with mean $\boldsymbol{1/\lambda}$, and suppose that the amount of time that it takes for the serviceman to fix a machine is exponentially distributed with mean $\boldsymbol{1/\mu}$.** *(Chen's slides)*
>
> $n$ = machines not in use (broken), $E = \{0, \dots, M\}$: the $M - n$ running machines break at total rate $(M - n)\lambda$, and one serviceman repairs at rate $\mu$. Finite and irreducible, hence positive recurrent: $\pi$ exists and is unique. Balancing the flows between neighbouring states, $\pi_nG_{n,n+1} = \pi_{n+1}G_{n+1,n}$ (detailed balance):
>
> $$
> \pi_n = \pi_0\prod_{k=0}^{n-1}\frac{(M - k)\lambda}{\mu} = \pi_0\frac{M!}{(M - n)!}\left(\frac\lambda\mu\right)^n, \qquad \pi_0 = \Big[\sum_{n=0}^{M}\frac{M!}{(M - n)!}\left(\frac\lambda\mu\right)^n\Big]^{-1}
> $$
>
> **(a) What is the average number of machines not in use?**
>
> $$
> E[\text{not in use}] = \sum_{n=0}^{M}n\pi_n
> $$
>
> **(b) What proportion of time is each machine in use?**
>
> In state $n$, a given machine is running w.p. $\frac{M - n}{M}$:
>
> $$
> \sum_{n=0}^{M}\frac{M - n}{M}\pi_n = 1 - \frac{1}{M}\sum_{n=0}^{M}n\pi_n
> $$

> [!NOTE]
>
> **Q. A job shop consists of three machines and two repairmen. The amount of time a machine works before breaking down is exponentially distributed with mean 10. If the amount of time it takes a single repairman to fix a machine is exponentially distributed with mean 8, then** *(HW4)*
>
> $n$ = machines not in use (broken), $E = \{0, 1, 2, 3\}$. The $3 - n$ running machines break at total rate $(3 - n)\lambda$, and $\min(n, 2)$ repairmen work at rate $\mu$ each:
>
> $$
> G_{n,n+1} = (3 - n)\lambda, \qquad G_{n,n-1} = \min(n, 2)\,\mu, \qquad \lambda = \tfrac{1}{10}, \quad \mu = \tfrac18
> $$
>
> Finite and irreducible, hence positive recurrent: $\pi$ exists and is unique. Balancing the flows between neighbouring states, $\pi_nG_{n,n+1} = \pi_{n+1}G_{n+1,n}$ (detailed balance), with $\frac{\lambda}{\mu} = \frac45$:
>
> $$
> \begin{aligned}
> 3\lambda\pi_0 &= \mu\pi_1 \implies \pi_1 = \tfrac{12}{5}\pi_0\\
> 2\lambda\pi_1 &= 2\mu\pi_2 \implies \pi_2 = \tfrac45\pi_1 = \tfrac{48}{25}\pi_0\\
> \lambda\pi_2 &= 2\mu\pi_3 \implies \pi_3 = \tfrac25\pi_2 = \tfrac{96}{125}\pi_0\\
> \pi_0\Big(1 + \tfrac{12}{5} + \tfrac{48}{25} + \tfrac{96}{125}\Big) &= \pi_0 \cdot \tfrac{761}{125} = 1\\
> \implies \pi &= \tfrac{1}{761}(125, 300, 240, 96)
> \end{aligned}
> $$
>
> **(a) what is the average number of machines not in use?**
>
> With $\pi$ a $1 \times 4$ row and $r$ the $4 \times 1$ column of machines not in use:
>
> $$
> L = \pi r = \tfrac{1}{761}(125, 300, 240, 96)\begin{pmatrix}0\\ 1\\ 2\\ 3\end{pmatrix} = \tfrac{1068}{761} \approx 1.403
> $$
>
> **(b) what proportion of time are both repairmen busy?**
>
> Both are busy iff $n \ge 2$, so $r$ is the indicator column of $\{2, 3\}$:
>
> $$
> \pi r = \tfrac{1}{761}(125, 300, 240, 96)\begin{pmatrix}0\\ 0\\ 1\\ 1\end{pmatrix} = \tfrac{336}{761} \approx 0.442
> $$

> [!NOTE]
>
> **Q. A workshop has 2 identical machines and 1 repairman. Each machine works for an exponentially distributed time with rate $\boldsymbol{\lambda = 0.1}$ per hour, and then fails. The repair time of a machine is exponentially distributed with rate $\boldsymbol{\mu = 0.2}$ per hour. When a machine fails, if the repairman is free, repair starts immediately; otherwise the machine waits in a queue to be repaired. Let $\boldsymbol{X(t)}$ be the number of failed machines at time $\boldsymbol{t}$.** *(Tut 12)*
>
> **(a) Explain why $\boldsymbol{\{X(t)\}}$ is a birth-death process. Give the state space and the transition rate diagram (or the birth and death rates).**
>
> $E = \{0, 1, 2\}$. All the clocks are independent exponentials, so $X$ is a CTMC, and one failure or one repair happens at a time, so it only moves between neighbouring states: a birth–death process.
>
> In state $n$ the $2 - n$ working machines fail at total rate $(2 - n)\lambda$ (births), and the one repairman repairs at rate $\mu$ (deaths):
>
> $$
> G_{01} = 2\lambda = 0.2, \qquad G_{12} = \lambda = 0.1, \qquad G_{10} = G_{21} = \mu = 0.2
> $$
>
> <img src="assets/chap4-tut12-repair.svg" alt="rate diagram" />
>
> **(b) Find the stationary distribution $\boldsymbol{(\pi_0, \pi_1, \pi_2)}$ of the number of failed machines.**
>
> Finite and irreducible, hence positive recurrent: $\pi$ exists and is unique. Balancing the flows between neighbouring states, $\pi_nG_{n,n+1} = \pi_{n+1}G_{n+1,n}$ (detailed balance):
>
> $$
> \begin{aligned}
> 0.2\pi_0 &= 0.2\pi_1, \qquad 0.1\pi_1 = 0.2\pi_2 \implies \pi_1 = \pi_0, \qquad \pi_2 = \tfrac12\pi_0\\
> \pi_0\left(1 + 1 + \tfrac12\right) &= \tfrac52\pi_0 = 1 \implies \pi = (0.4, 0.4, 0.2)
> \end{aligned}
> $$
>
> **(c) What proportion of time are both machines working?**
>
> Both work iff no machine has failed:
>
> $$
> \pi_0 = 0.4
> $$
>
> **(d) Determine the long-run average number of failed machines.**
>
> With $\pi$ a $1 \times 3$ row:
>
> $$
> L = \pi r = (0.4, 0.4, 0.2)\begin{pmatrix}0\\ 1\\ 2\end{pmatrix} = 0.8
> $$
>
> **(e) Compute the long-run availability of a single machine (fraction of time it is working).**
>
> On average $2 - L = 1.2$ machines work, and the two machines are identical, so each works the same fraction of the time:
>
> $$
> \frac{2 - L}{2} = \frac{1.2}{2} = 0.6
> $$

> [!NOTE]
>
> **Q. Consider a workshop with two identical machines and one repairperson. When a machine is "up" (working), its time to failure is exponentially distributed with rate $\boldsymbol{\lambda = 1/10}$ per hour. When a machine is "down" (broken), its repair time is exponentially distributed with rate $\boldsymbol{\mu = 1}$ per hour. The repairperson can only repair one machine at a time, so if both are down, one waits for the repairperson to be free. Let $\boldsymbol{X(t)}$ be the number of machines that are up at time $\boldsymbol{t}$, with state space $\boldsymbol{E = \{0, 1, 2\}}$.** *(Quiz 4 Thursday)*
>
> **(a) Draw the rate diagram for this CTMC and write down the generator matrix $\boldsymbol{G}$.**
>
> A move up is a repair, one at a time. A move down is a failure, at rate $\lambda$ per machine that is up:
>
> $$
> G_{01} = G_{12} = \mu = 1, \qquad G_{10} = \lambda = 0.1, \qquad G_{21} = 2\lambda = 0.2
> $$
>
> <img src="assets/chap4-quiz4-machines.svg" alt="rate diagram" />
>
> In state order $(0, 1, 2)$:
>
> $$
> G = \begin{pmatrix}-1 & 1 & 0\\ 0.1 & -1.1 & 1\\ 0 & 0.2 & -0.2\end{pmatrix}
> $$
>
> **(b) Find the stationary distribution $\boldsymbol{\pi = (\pi_0, \pi_1, \pi_2)}$ and calculate the long-run fraction of time that the repairperson is busy.**
>
> Finite and irreducible, hence positive recurrent: $\pi$ exists and is unique. Balancing the flows between neighbouring states, $\pi_nG_{n,n+1} = \pi_{n+1}G_{n+1,n}$ (detailed balance):
>
> $$
> \begin{aligned}
> \pi_0 &= 0.1\pi_1, \qquad \pi_1 = 0.2\pi_2 \implies \pi_1 = 10\pi_0, \qquad \pi_2 = 50\pi_0\\
> \pi_0(1 + 10 + 50) &= 61\pi_0 = 1 \implies \pi = \tfrac{1}{61}(1, 10, 50)
> \end{aligned}
> $$
>
> The repairperson is busy iff a machine is down, in states 0 and 1:
>
> $$
> \pi\begin{pmatrix}1\\ 1\\ 0\end{pmatrix} = \tfrac{1 + 10}{61} = \tfrac{11}{61} \approx 0.180
> $$
>
> **(c) Find the long-run average number of machines that are up.**
>
> $$
> \pi r = \tfrac{1}{61}(1, 10, 50)\begin{pmatrix}0\\ 1\\ 2\end{pmatrix} = \tfrac{110}{61} \approx 1.80
> $$

> [!NOTE]
>
> **Q. A call center is staffed by two agents, Mary and John.**
>
> **Mary's processing times are iid, exponentially distributed with mean 2 minutes and John's processing times are iid, exponentially distributed with mean 4 minutes.** *(Fall 2020 final)*
>
> **(a) Suppose that when you arrive, both Mary and John are busy, and you are the only one waiting in the waiting line. What is the probability that John will serve you? What is your expected time in the system (waiting plus service)?**
>
> $T_M \sim \text{Expo}(\frac12)$ and $T_J \sim \text{Expo}(\frac14)$ are independent. You wait for the first to finish and get that agent, whose service of your call is a fresh $S_J \sim \text{Expo}(\frac14)$ or $S_M \sim \text{Expo}(\frac12)$, independent of the race:
>
> $$
> \begin{aligned}
> P(\text{John}) &= P(T_J < T_M) = \frac{1}{1 + 2} = \tfrac13 && \text{rates } \tfrac14 : \tfrac12\\
> E[\text{wait}] &= E[\min(T_M, T_J)] = \tfrac43 && \min(T_M, T_J) \sim \text{Expo}(\tfrac34)\\
> E[\text{service}] &= P(\text{John})\,E[S_J] + P(\text{Mary})\,E[S_M] && \text{total expectation}\\
> &= \tfrac13 \cdot 4 + \tfrac23 \cdot 2 = \tfrac83 && S_J, S_M \perp \text{race}\\
> E[T] &= \tfrac43 + \tfrac83 = 4
> \end{aligned}
> $$
>
> **(b) What is the probability that you will be answered in 2 minutes?**
>
> $$
> P(\min(T_M, T_J) \le 2) = 1 - e^{-2 \cdot 3/4} = 1 - e^{-3/2}
> $$
>
> **(c) Suppose that when you arrive, you are the 2nd one in the waiting line. What is the probability that you will be answered in 2 minutes?**
>
> While both agents stay busy, completions form a Poisson process of rate $\frac12 + \frac14 = \frac34$ (superposition), and you are answered at the 2nd completion:
>
> $$
> P(N(2) \ge 2) = 1 - e^{-3/2}\left(1 + \tfrac32\right) = 1 - \tfrac52e^{-3/2}, \qquad N(2) \sim \text{Poisson}(\tfrac32)
> $$
>
> **(d) Suppose the arrival process is Poisson process with rate $\boldsymbol{\lambda = 1/4}$ per minute, and a call is always served by Mary if the system is empty upon arrival. Moreover, there are only three lines so that the number of calls in the system cannot exceed three. Find the long-run-average time in the system of each customer that enters the system.**
>
> States $0$, $M$ (only Mary busy), $J$ (only John busy), $2$ (both busy), $3$ (both busy, one waiting), in this order ($5 \times 5$):
>
> $$
> G = \begin{pmatrix}-\frac14 & \frac14 & 0 & 0 & 0\\ \frac12 & -\frac34 & 0 & \frac14 & 0\\ \frac14 & 0 & -\frac12 & \frac14 & 0\\ 0 & \frac14 & \frac12 & -1 & \frac14\\ 0 & 0 & 0 & \frac34 & -\frac34\end{pmatrix}
> $$
>
> Finite and irreducible ($0 \to M \to 2 \to J \to 0$, $2 \rightleftarrows 3$), hence positive recurrent: $\pi$ exists and is unique. Balance at $3$, $J$, $0$:
>
> $$
> \begin{aligned}
> \tfrac34\pi_3 &= \tfrac14\pi_2 \implies \pi_3 = \tfrac13\pi_2 && \text{balance at } 3\\
> \tfrac12\pi_J &= \tfrac12\pi_2 \implies \pi_J = \pi_2 && \text{balance at } J\\
> \tfrac34\pi_M &= \tfrac14\pi_0 + \tfrac14\pi_2, \quad \tfrac14\pi_0 = \tfrac12\pi_M + \tfrac14\pi_J && \text{balance at } M, 0\\
> \implies \pi &= (\pi_0, \pi_M, \pi_J, \pi_2, \pi_3) = \tfrac{1}{28}(15, 6, 3, 3, 1)
> \end{aligned}
> $$
>
> $$
> \begin{aligned}
> L &= \pi r = \tfrac{1}{28}(15, 6, 3, 3, 1)\begin{pmatrix}0\\ 1\\ 1\\ 2\\ 3\end{pmatrix} = \tfrac{9}{14} && r = \text{calls}\\
> \lambda_{\text{eff}} &= \lambda(1 - \pi_3) = \tfrac14 \cdot \tfrac{27}{28} = \tfrac{27}{112} && \text{blocked: } \pi_3\\
> W &= \frac{L}{\lambda_{\text{eff}}} = \tfrac{9}{14} \cdot \tfrac{112}{27} = \tfrac83 \text{ minutes} && \text{Little's law}
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. A call center has two agents, John and Mary. It has three phone lines. An incoming call that finds all lines are occupied receives a busy signal and is rejected. An accepted call finds all agents busy waits in the queue. While waiting (listening to music), the caller may abandon without service. When a caller's waiting time exceeds her patience time, the caller abandons without service.**
>
> **The patience times are i.i.d exponentially distributed with mean 2 minutes. John's processing times of calls are i.i.d exponentially distributed with mean 2 minutes. Mary's processing times of calls are iid exponentially distributed with mean 1 minute. The arrival process is Poisson with rate $\boldsymbol{\lambda = 1}$ call per minute. An arrival to an empty system is always processed by John.** *(Spring 2022 final)*
>
> **(a) Formulate a CTMC to describe the system by specifying all three inputs (holding rates + jump matrix, generator matrix, transition rate diagram) for this CTMC.**
>
> States $0$, $J$ (only John busy), $M$ (only Mary busy), $2$ (both busy), $3$ (both busy, one waiting). John serves at rate $\frac12$, Mary at 1, a waiting caller abandons at $\frac12$:
>
> | from | to | rate | event |
> |---|---|---|---|
> | $0$ | $J$ | $1$ | arrival, to John |
> | $J$ | $0$, $2$ | $\frac12$, $1$ | John done, arrival |
> | $M$ | $0$, $2$ | $1$, $1$ | Mary done, arrival |
> | $2$ | $M$, $J$, $3$ | $\frac12$, $1$, $1$ | John done, Mary done, arrival |
> | $3$ | $2$ | $\frac12 + 1 + \frac12 = 2$ | John done, Mary done, abandonment |
>
> In the order $(0, J, M, 2, 3)$, both $5 \times 5$:
>
> $$
> \begin{aligned}
> G &= \begin{pmatrix}-1 & 1 & 0 & 0 & 0\\ \frac12 & -\frac32 & 0 & 1 & 0\\ 1 & 0 & -2 & 1 & 0\\ 0 & 1 & \frac12 & -\frac52 & 1\\ 0 & 0 & 0 & 2 & -2\end{pmatrix}, \qquad (\lambda_i) = \left(1, \tfrac32, 2, \tfrac52, 2\right)\\
> J &= \begin{pmatrix}0 & 1 & 0 & 0 & 0\\ \frac13 & 0 & 0 & \frac23 & 0\\ \frac12 & 0 & 0 & \frac12 & 0\\ 0 & \frac25 & \frac15 & 0 & \frac25\\ 0 & 0 & 0 & 1 & 0\end{pmatrix} && J_{ij} = \frac{G_{ij}}{\lambda_i}
> \end{aligned}
> $$
>
> <img src="assets/chap4-spring2022.svg" alt="rate diagram" />
>
> **(b) Find the long-run proportion of customers that get rejected by the system and explain why.**
>
> Finite and irreducible ($0 \to J \to 2 \to M \to 0$, $2 \rightleftarrows 3$), hence positive recurrent: $\pi$ exists and is unique. Balance at $M$, $3$, $J$, $0$, in terms of $\pi_2$:
>
> $$
> \begin{aligned}
> 2\pi_M &= \tfrac12\pi_2 \implies \pi_M = \tfrac14\pi_2 && \text{balance at } M\\
> 2\pi_3 &= \pi_2 \implies \pi_3 = \tfrac12\pi_2 && \text{balance at } 3\\
> \tfrac32\pi_J &= \pi_0 + \pi_2, \quad \pi_0 = \tfrac12\pi_J + \pi_M && \text{balance at } J, 0\\
> \implies \pi_0 &= \tfrac78\pi_2, \quad \pi_J = \tfrac54\pi_2, \quad \pi_2 = \tfrac{8}{31} && \textstyle\sum_{i \in E}\pi_i = 1\\
> \pi &= (\pi_0, \pi_J, \pi_M, \pi_2, \pi_3) = \tfrac{1}{31}(7, 10, 2, 8, 4)
> \end{aligned}
> $$
>
> By PASTA, a Poisson arrival finds all 3 lines busy w.p. $\pi_3$:
>
> $$
> P(\text{rejected}) = \pi_3 = \tfrac{4}{31} \approx 0.129
> $$
>
> **(c) Find the long-run average time in the system for each accepted call.**
>
> $$
> \begin{aligned}
> L &= \pi r = \tfrac{1}{31}(7, 10, 2, 8, 4)\begin{pmatrix}0\\ 1\\ 1\\ 2\\ 3\end{pmatrix} = \tfrac{40}{31} && r = \text{calls}\\
> \lambda_{\text{eff}} &= \lambda(1 - \pi_3) = \tfrac{27}{31}\\
> W &= \frac{L}{\lambda_{\text{eff}}} = \tfrac{40}{27} \approx 1.48 \text{ minutes} && \text{Little's law}
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. Jobs arrive into a system consisting of two servers, according to a Poisson process with rate $\boldsymbol{\lambda = 10}$ (jobs per second). Service times are exponentially distributed. A job arriving is sent to server 1 with probability $\boldsymbol{p = 40\%}$, which can serve jobs with rate $\boldsymbol{\mu_1 = 5}$ (jobs per second). Otherwise, it is sent to server 2, which can serve jobs with rate $\boldsymbol{\mu_2 = 10}$ (jobs per second).**
>
> **Each server has its own queue, and can fit up to $\boldsymbol{K = 3}$ total jobs (i.e. 1 in service and $\boldsymbol{K - 1}$ waiting). Jobs arriving to a full server get rejected. Suppose the sytem is empty intially.** *(Spring 2020 final)*
>
> **(a) Let $\boldsymbol{(X_1(t), X_2(t))}$ be the queue size (including jobs in service) of two servers, respectively, at time $\boldsymbol{t}$. Are $\boldsymbol{X_1(t)}$ and $\boldsymbol{X_2(t)}$ independent?**
>
> ✅: thinning splits the arrivals into independent Poisson streams of rates $p\lambda = 4$ and $(1 - p)\lambda = 6$, so the servers are two independent M/M/1/3 queues, $\theta_1 = \frac45$, $\theta_2 = \frac35$.
>
> **(b) Find the long-run-average number of jobs in the system.**
>
> Each finite queue is irreducible, hence positive recurrent: its $\pi$ exists and is unique. Queue $r$ is M/M/1/3. Balancing the flows between neighbouring states (detailed balance), $4\pi^{(1)}_{n-1} = 5\pi^{(1)}_n$ and $6\pi^{(2)}_{n-1} = 10\pi^{(2)}_n$, so $\pi^{(r)}_n = \pi^{(r)}_0\theta_r^n$, $n = 0, \dots, 3$, with $\pi^{(r)}$ a $1 \times 4$ row:
>
> $$
> \begin{aligned}
> \pi^{(1)}_0 &= \frac{1 - 0.8}{1 - 0.8^4} = \tfrac{125}{369} \implies \pi^{(1)} = \tfrac{1}{369}(125, 100, 80, 64)\\
> \pi^{(2)}_0 &= \frac{1 - 0.6}{1 - 0.6^4} = \tfrac{125}{272} \implies \pi^{(2)} = \tfrac{1}{272}(125, 75, 45, 27)\\
> L_1 &= \tfrac{1}{369}(125, 100, 80, 64)\begin{pmatrix}0\\ 1\\ 2\\ 3\end{pmatrix} = \tfrac{452}{369}\\
> L_2 &= \tfrac{1}{272}(125, 75, 45, 27)\begin{pmatrix}0\\ 1\\ 2\\ 3\end{pmatrix} = \tfrac{123}{136}\\
> L &= L_1 + L_2 \approx 1.225 + 0.904 = 2.129
> \end{aligned}
> $$
>
> The official $\frac{1103}{518}$ matches this to 6 digits, and the exact sum is $\frac{106859}{50184}$.
>
> **(c) What is the throughput of this system (i.e. jobs served per second)?**
>
> Blocked arrivals are lost, with $\pi^{(1)}_3 = \frac{64}{369}$, $\pi^{(2)}_3 = \frac{27}{272}$:
>
> $$
> \lambda_{\text{eff}} = 4\left(1 - \tfrac{64}{369}\right) + 6\left(1 - \tfrac{27}{272}\right) \approx 3.306 + 5.404 = 8.71
> $$
>
> **(d) Find the long-run-average time in the system of each customer that enters the system.**
>
> $$
> \begin{aligned}
> W &= \frac{L}{\lambda_{\text{eff}}} \approx \frac{2.129}{8.71} \approx 0.24 \text{ seconds} && \text{Little's law}
> \end{aligned}
> $$
>
> **(e) If a job sees 2 jobs at server 1 and 3 jobs at server 2 upon arrival, what is the expected amount of time the job spends in the system (waiting time + service time)?**
>
> Server 2 is full, so a job sent there is rejected and spends no time. One sent to server 1 finds 2 jobs. By the **memoryless property** the job in service still needs an $\text{Expo}(\mu_1)$ time, so its mean time in system is $\frac{2 + 1}{\mu_1}$:
>
> $$
> \begin{aligned}
> E[T] &= p\,E[T \mid \text{server 1}] + (1 - p)\,E[T \mid \text{server 2}] && \text{total expectation}\\
> &= 0.4 \cdot \frac{3}{\mu_1} + 0.6 \cdot 0 = 0.24 && \text{routing} \perp \text{queues}
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. Customers arrive into a 3-server hair salon according to a Poisson process with rate $\boldsymbol{\lambda = 9}$ (customers per hour). Service times of servers are exponentially distributed with rate $\boldsymbol{\mu_1 = 4}$, $\boldsymbol{\mu_2 = 5}$ and $\boldsymbol{\mu_3 = 6}$ (customers per hour), respectively. All servers have the same probability to be chosen by customers upon arrival.**
>
> **Each server has its own queue, and can fit up to $\boldsymbol{K = 2}$ total customers (i.e. 1 in service and $\boldsymbol{K - 1}$ waiting). Customers arriving to a full server get rejected and leave the hair salon. Suppose the sytem is empty intially.** *(Fall 2022 makeup final)*
>
> **(a) Let $\boldsymbol{(X_1(t), X_2(t), X_3(t))}$ be the queue size (including customers in service) of three servers, respectively, at time $\boldsymbol{t}$. Are $\boldsymbol{X_1(t)}$, $\boldsymbol{X_2(t)}$ and $\boldsymbol{X_3(t)}$ independent?**
>
> ✅: thinning gives each server an independent Poisson stream of rate $\frac93 = 3$, so three independent M/M/1/2 queues, $\theta_r = \frac{3}{\mu_r}$: $\theta = \left(\frac34, \frac35, \frac12\right)$.
>
> **(b) Find the long-run-average number of customers in the system.**
>
> Each finite queue is irreducible, hence positive recurrent: its $\pi$ exists and is unique. Queue $r$ is M/M/1/2, $\pi^{(r)}_n = \pi^{(r)}_0\theta_r^n$, $n = 0, 1, 2$, with $\pi^{(r)}$ a $1 \times 3$ row:
>
> $$
> \begin{aligned}
> \pi^{(1)}_0 &= \frac{1 - 0.75}{1 - 0.75^3} = \tfrac{16}{37} \implies \pi^{(1)} = \tfrac{1}{37}(16, 12, 9)\\
> \pi^{(2)}_0 &= \frac{1 - 0.6}{1 - 0.6^3} = \tfrac{25}{49} \implies \pi^{(2)} = \tfrac{1}{49}(25, 15, 9)\\
> \pi^{(3)}_0 &= \frac{1 - 0.5}{1 - 0.5^3} = \tfrac47 \implies \pi^{(3)} = \tfrac17(4, 2, 1)\\
> L_1 &= \tfrac{1}{37}(16, 12, 9)\begin{pmatrix}0\\ 1\\ 2\end{pmatrix} = \tfrac{30}{37}\\
> L_2 &= \tfrac{1}{49}(25, 15, 9)\begin{pmatrix}0\\ 1\\ 2\end{pmatrix} = \tfrac{33}{49}\\
> L_3 &= \tfrac17(4, 2, 1)\begin{pmatrix}0\\ 1\\ 2\end{pmatrix} = \tfrac47\\
> L &= L_1 + L_2 + L_3 = \tfrac{3727}{1813} \approx 2.056
> \end{aligned}
> $$
>
> **(c) What is the long-run-average proportion of potential customers that get rejected?**
>
> The pick is independent of the queues, and by PASTA a customer sees server $r$ full w.p. $\pi^{(r)}_2$, the last entry of $\pi^{(r)}$ in (b):
>
> $$
> \begin{aligned}
> P(\text{rejected}) &= \sum_{r=1}^{3}P(\text{picks } r)\,P(X_r = 2 \mid \text{picks } r) && \text{total probability}\\
> &= \tfrac13\left(\tfrac{9}{37} + \tfrac{9}{49} + \tfrac17\right) = \tfrac{1033}{5439} \approx 0.190 && \text{pick} \perp X_r
> \end{aligned}
> $$
>
> **(d) Find the long-run-average time in the system of each customer that enters the system.**
>
> $$
> \begin{aligned}
> \lambda_{\text{eff}} &= 9\left(1 - \tfrac{1033}{5439}\right) = \tfrac{13218}{1813} \approx 7.291\\
> W &= \frac{L}{\lambda_{\text{eff}}} = \tfrac{3727}{13218} \approx 0.282 \text{ hours} \approx 16.9 \text{ minutes} && \text{Little's law}
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. Consider an $\boldsymbol{n}$ server system where the service times of server $\boldsymbol{i}$ are exponentially distributed with rate $\boldsymbol{\mu_i}$, $\boldsymbol{i = 1, \dots, n}$. Suppose customers arrive in accordance with a Poisson process with rate $\boldsymbol{\lambda}$, and that an arrival who finds all servers busy does not enter but goes elsewhere.**
>
> **Suppose that an arriving customer who finds at least one idle server is served by a randomly chosen one of that group; that is, an arrival finding $\boldsymbol{k}$ idle servers is equally likely to be served by any of these $\boldsymbol{k}$ servers.** *(HW4)*
>
> **(a) Define states so as to analyze the preceding as a continuous-time Markov chain.**
>
> State $S \subseteq \{1, \dots, n\}$, the set of busy servers. The servers differ, so their number is not enough, and there are $2^n$ states. An arrival finds $n - \lvert S \rvert$ idle servers and picks each w.p. $\frac{1}{n - \lvert S \rvert}$. $G$ is $2^n \times 2^n$ with
>
> $$
> G_{S,S \cup \{j\}} = \frac{\lambda}{n - \lvert S \rvert} \ \ (j \notin S), \qquad G_{S,S \setminus \{j\}} = \mu_j \ \ (j \in S)
> $$
>
> **(b) Show that this chain is time reversible.**
>
> Finite and irreducible ($S \to \emptyset$ by services, $\emptyset \to S$ by arrivals), hence positive recurrent: $\pi$ exists and is unique. Guess
>
> $$
> \pi(S) = C\,(n - \lvert S \rvert)!\prod_{i \in S}\frac{\lambda}{\mu_i}
> $$
>
> and check detailed balance on every edge between $S$ and $S \cup \{j\}$, $j \notin S$:
>
> $$
> \frac{\pi(S \cup \{j\})}{\pi(S)} = \frac{\lambda}{\mu_j} \cdot \frac{(n - \lvert S \rvert - 1)!}{(n - \lvert S \rvert)!} = \frac{\lambda}{\mu_j(n - \lvert S \rvert)} = \frac{G_{S,S \cup \{j\}}}{G_{S \cup \{j\},S}} \ ✅
> $$
>
> A probability solution of detailed balance is stationary, so it is $\pi$, and the chain is time reversible.
>
> **(c) Find the limiting probabilities.**
>
> $$
> \begin{aligned}
> \pi(S) &= C\,(n - \lvert S \rvert)!\prod_{i \in S}\frac{\lambda}{\mu_i}, \qquad S \subseteq \{1, \dots, n\}\\
> C &= \Big[\sum_{T \subseteq \{1, \dots, n\}}(n - \lvert T \rvert)!\prod_{i \in T}\frac{\lambda}{\mu_i}\Big]^{-1}
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. (PASTA.) A hospital accepts $\boldsymbol{k}$ different types of patients, where type $\boldsymbol{i}$ patients arrive according to a Poisson process with rate $\boldsymbol{\lambda_i}$, with these $\boldsymbol{k}$ Poisson processes being independent. Type $\boldsymbol{i}$ patients spend an exponentially distributed length of time with rate $\boldsymbol{\mu_i}$ in the hospital, $\boldsymbol{i = 1, \dots, k}$.**
>
> **Suppose that each type $\boldsymbol{i}$ patient in the hospital requires $\boldsymbol{w_i}$ units of resources, and that the hospital will not accept a new patient if it would result in the total of all patients' resource needs exceeding the amount $\boldsymbol{C}$. Consequently, it is possible to have $\boldsymbol{n_1}$ type 1 patients, $\boldsymbol{n_2}$ type 2 patients, $\boldsymbol{\dots}$, and $\boldsymbol{n_k}$ type $\boldsymbol{k}$ patients in the hospital at the same time if and only if $\boldsymbol{\sum_{i=1}^{k}n_iw_i \le C}$.** *(Tut 10)*
>
> **(a) Define a continuous-time Markov chain to analyze the preceding system.**
>
> State $n = (n_1, \dots, n_k) \in S = \big\{n : \sum_{i=1}^{k}n_iw_i \le C\big\}$, with $e_i$ the unit vector of type $i$. $G$ is $\lvert S \rvert \times \lvert S \rvert$ with
>
> $$
> G_{n,n+e_i} = \lambda_i \ \ (n + e_i \in S), \qquad G_{n,n-e_i} = n_i\mu_i \ \ (n_i > 0)
> $$
>
> **For parts (b), (c), and (d) suppose that $\boldsymbol{C = \infty}$.**
>
> **(b) If $\boldsymbol{N_i(t)}$ is the number of type $\boldsymbol{i}$ customers in the system at time $\boldsymbol{t}$, what type of process is $\boldsymbol{\{N_i(t), t \ge 0\}}$? Is it time reversible?**
>
> A birth–death process with up-rate $\lambda_i$ and down-rate $n\mu_i$: an M/M/$\infty$ queue. ✅: a stationary birth–death process is reversible.
>
> **(c) What can be said about the vector process $\boldsymbol{\{(N_1(t), \dots, N_k(t)), t \ge 0\}}$?**
>
> The types arrive and leave independently, so $N_1, \dots, N_k$ are independent M/M/$\infty$ queues. The vector is a CTMC whose $\pi$ is the product of theirs, reversible as a product of independent reversible chains.
>
> **(d) What are the limiting probabilities of the process of part (c)?**
>
> Each M/M/$\infty$ is positive recurrent with a $\text{Poisson}\big(\frac{\lambda_i}{\mu_i}\big)$ limit, and independent components multiply:
>
> $$
> \pi(n) = \prod_{i=1}^{k}e^{-\lambda_i/\mu_i}\frac{1}{n_i!}\Big(\frac{\lambda_i}{\mu_i}\Big)^{n_i}, \qquad n \in \mathbb N^k
> $$
>
> **For the remaining parts assume that $\boldsymbol{C < \infty}$.**
>
> **(e) Find the limiting probabilities for the Markov chain of part (a).**
>
> The chain of (a) is the reversible chain of (c) truncated to $S$. It is finite and irreducible (every state reaches $0$ by departures, and $0$ reaches it by arrivals inside $S$), hence positive recurrent: $\pi$ exists and is unique.
>
> $$
> \begin{aligned}
> \pi(n) &= c\prod_{i=1}^{k}\frac{1}{n_i!}\Big(\frac{\lambda_i}{\mu_i}\Big)^{n_i}, \qquad n \in S && \text{truncation}\\
> c &= \Big[\sum_{m \in S}\prod_{i=1}^{k}\frac{1}{m_i!}\Big(\frac{\lambda_i}{\mu_i}\Big)^{m_i}\Big]^{-1}
> \end{aligned}
> $$
>
> **(f) At what rate are type $\boldsymbol{i}$ patients admitted?**
>
> A type $i$ arrival is admitted iff $n + e_i \in S$. Type $i$ arrivals are Poisson, so by PASTA they see $\pi$:
>
> $$
> \begin{aligned}
> P(\text{admitted} \mid \text{type } i) &= \sum_{n \in S}P(\text{sees } n)\,\mathbf 1\{n + e_i \in S\} && \text{total probability}\\
> &= \sum_{n \in S:\ n + e_i \in S}\pi(n) && \text{PASTA}\\
> \text{rate admitted} &= \lambda_i\sum_{n \in S:\ n + e_i \in S}\pi(n)
> \end{aligned}
> $$
>
> **(g) What fraction of patients are admitted?**
>
> The admitted rate over the arrival rate, all types together, with the rates of (f):
>
> $$
> \text{fraction admitted} = \frac{\sum_{i=1}^{k}\lambda_i\sum_{n \in S:\ n + e_i \in S}\pi(n)}{\sum_{i=1}^{k}\lambda_i}
> $$

### 6.5 Tandem Queues and Jackson Networks

- ==**Tandem**==: $\xrightarrow{\lambda}$ Q1 $\xrightarrow{\mu_1}$ Q2 $\xrightarrow{\mu_2}$, state $(X^1_t, X^2_t) \in \mathbb N^2$.
- With each $\theta_r = \frac{\lambda}{\mu_r} < 1$, irreducible and positive recurrent:

  $$
  \pi_{i_1,i_2} = (1 - \theta_1)\theta_1^{i_1}(1 - \theta_2)\theta_2^{i_2}
  $$

  → in the limit the queues are **independent**, each the M/M/1 law of its own $\mu_r$
- ==**Burke's theorem**==: in steady state, the departure process of an M/M/1 (or M/M/$s$) queue is a **Poisson process of rate $\boldsymbol{\lambda}$**, the arrival rate.
  - so Q2 of the tandem has Poisson arrivals of rate $\lambda$: an M/M/1 queue with $\theta_2 = \frac{\lambda}{\mu_2}$
- ==**Open Jackson network**==: single-server stations $r = 1, \dots, R$ with exponential rates $\mu_r$, external Poisson arrivals $\alpha_r$, routing $r \to q$ w.p. $p_{rq}$ after service.
  - ==**traffic equations**==: the total arrival rate to each station,

    $$
    \lambda_r = \alpha_r + \sum_{q=1}^{R}\lambda_qp_{qr}
    $$

  - every $\theta_r = \frac{\lambda_r}{\mu_r} < 1$ $\implies$ product form:

    $$
    \pi(n) = \prod_{r=1}^{R}(1 - \theta_r)\theta_r^{n_r}
    $$

  - ==**utilization**== of station $r$: its busy fraction (departures $\mu_r\rho_r$ = arrivals $\lambda_r$)

    $$
    \rho_r = P(n_r > 0) = \theta_r
    $$

- ==**Closed network**== ($N$ jobs circulating, e.g. CONWIP): visit ratios $\lambda_r$ from the traffic equations without $\alpha$ (one of them set to 1), $\theta_r = \lambda_rm_r$ ($m_r$: mean service time), no condition on $\theta_r$:

  $$
  \pi(n) = C\prod_{r=1}^{R}\theta_r^{n_r}, \quad \sum_{r=1}^{R}n_r = N, \qquad C \text{ from } \sum_{n_1 + \cdots + n_R = N}\pi(n) = 1
  $$

  - ==**throughput**== $\text{TH}_r$ of station $r$: the rate it finishes services, its busy fraction $\rho_r$ over $m_r$

    $$
    \text{TH}_r = \frac{\rho_r}{m_r} = \frac{P(n_r > 0)}{m_r}
    $$

  - the throughputs solve the traffic equations $\implies$ $\text{TH}_r = \frac{\lambda_r}{\lambda_e}\text{TH}$, with $\text{TH} = \text{TH}_e$ the system throughput, $e$: the station jobs leave from
  - time per job, by Little's law:

    $$
    W = \frac{N}{\text{TH}}
    $$

> [!TIP]
>
> **Optional: balance equations of the tandem**
>
> Interior, $i_1, i_2 > 0$:
>
> $$
> \pi_{i_1,i_2}(\lambda + \mu_1 + \mu_2) = \pi_{i_1,i_2+1}\mu_2 + \pi_{i_1-1,i_2}\lambda + \pi_{i_1+1,i_2-1}\mu_1
> $$
>
> On the boundary ($i_1 = 0$ or $i_2 = 0$), drop the terms that would need index $-1$ and the rates of empty servers.
>
> Check: dividing the interior equation by $\pi_{i_1,i_2}$, $\theta_2\mu_2 + \theta_1^{-1}\lambda + \theta_1\theta_2^{-1}\mu_1 = \lambda + \mu_1 + \mu_2$.

> [!NOTE]
>
> **Q. (Two tandem queue) Customers arrive at a service station, manned by a single server who serves at an exponential rate $\boldsymbol{\mu_1}$, at a Poisson rate $\boldsymbol{\lambda}$. After completion of service the customer then joins a second system where the server serves at an exponential rate $\boldsymbol{\mu_2}$. Assuming $\boldsymbol{\lambda < \mu_i}$, $\boldsymbol{i = 1, 2}$, determine the limiting probabilities.** *(Chen's slides, slide example, course notes)*
>
> Irreducible and non-explosive (rates $\le \lambda + \mu_1 + \mu_2$), and the product form solves every balance equation, so positive recurrent:
>
> $$
> \pi_{i_1,i_2} = (1 - \theta_1)\theta_1^{i_1}(1 - \theta_2)\theta_2^{i_2}, \qquad \theta_r = \frac{\lambda}{\mu_r}
> $$
>
> **Tandem queue with $\boldsymbol{\lambda = 1}$, $\boldsymbol{\mu_1 = 2}$, $\boldsymbol{\mu_2 = 3}$. What is the distribution after a long run?**
>
> The product form with $\theta_1 = \frac12$, $\theta_2 = \frac13$.
>
> **1. The probability that there are 20 people in Q2 and 10 people in Q1**
>
> $$
> \begin{aligned}
> P(X^1_\infty = 10, X^2_\infty = 20) &= \left(1 - \tfrac12\right)\left(\tfrac12\right)^{10}\left(1 - \tfrac13\right)\left(\tfrac13\right)^{20}\\
> &= \frac{1}{2^{10} \cdot 3^{21}} \approx 9.3 \times 10^{-14}
> \end{aligned}
> $$
>
> **2. The probability that the load of Q2 is double that of Q1**
>
> $$
> \begin{aligned}
> P(X^2_\infty = 2X^1_\infty) &= \sum_{k \ge 0}P(X^1_\infty = k, X^2_\infty = 2k)\\
> &= (1 - \theta_1)(1 - \theta_2)\sum_{k \ge 0}\left(\theta_1\theta_2^2\right)^k\\
> &= \tfrac12 \cdot \tfrac23 \cdot \tfrac{18}{17} = \tfrac{6}{17} && \theta_1\theta_2^2 = \tfrac{1}{18}
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. Customers arrive at a two-station tandem queue. Arrivals follow a Poisson process with rate $\boldsymbol{\lambda = 4}$ per hour. Station 1 has a single server with exponential service times at rate $\boldsymbol{\mu_1 = 5}$ per hour; station 2 has a single server with exponential service times at rate $\boldsymbol{\mu_2 = 6}$ per hour. All service times are independent, and there is unlimited waiting space. Assume that the system is in steady state.** *(Tut 12)*
>
> **(a) What is the probability distribution of the output process of station 1? Justify your answer.**
>
> A Poisson process of rate 4. Station 1 is an M/M/1 queue, stable since $\theta_1 = \frac45 < 1$, and by **Burke's theorem** the departure process of an M/M/1 queue in steady state is a Poisson process with the arrival rate.
>
> So the arrivals to station 2 are a Poisson process of rate 4, and station 2 is an M/M/1 queue with $\theta_2 = \frac46 = \frac23$.
>
> **(b) Find the expected total number of customers in the system (sum of the numbers at the two stations).**
>
> In steady state the two stations are independent M/M/1 queues (product form), each with $L_r = \frac{\theta_r}{1 - \theta_r}$:
>
> $$
> L = L_1 + L_2 = \frac{4/5}{1/5} + \frac{2/3}{1/3} = 4 + 2 = 6
> $$
>
> **(c) Compute the average time a customer spends in the system.**
>
> Every arrival enters, so $\lambda_{\text{eff}} = \lambda = 4$. By Little's law:
>
> $$
> W = \frac{L}{\lambda} = \frac64 = 1.5 \text{ h} = 90 \text{ min}
> $$
>
> **(d) Suppose an arriving customer finds station 1 empty and station 2 busy with one customer in service. Determine the expected total time this customer spends in the system. (Hint: use the memoryless property of the exponential distribution.)**
>
> Let $S_1 \sim \text{Expo}(5)$ and $S_2 \sim \text{Expo}(6)$ be the arrival's own service times, and $R$ the remaining service time of the customer at station 2: $R \sim \text{Expo}(6)$ by the memoryless property, independent of $S_1$.
>
> The arrival waits at station 2 for $D = \max(R - S_1, 0)$, the time that customer still needs after $S_1$:
>
> $$
> \begin{aligned}
> T &= S_1 + D + S_2\\
> E[D] &= E[D \mid R > S_1]\,P(R > S_1) + 0 \cdot P(R \le S_1) && \text{total expectation}\\
> &= \frac16 \cdot \frac{5}{5 + 6} = \frac{5}{66} && \text{strong memoryless}\\
> E[T] &= \frac15 + \frac{5}{66} + \frac16 = \frac{73}{165} \approx 0.442 \text{ h} \approx 26.5 \text{ min}
> \end{aligned}
> $$
>
> Given $R > S_1$, the rest $R - S_1$ is again $\text{Expo}(6)$, and $P(R > S_1) = \frac{\mu_1}{\mu_1 + \mu_2}$: the service at station 1 ends first.

> [!NOTE]
>
> **Q. Consider a special two-station open Jackson network. Each station has a single server and an infinite capacity waiting area. External arrivals to station 1 follow a Poisson process with rate $\boldsymbol{\alpha}$, and service times at station $\boldsymbol{i}$ are i.i.d, following exponential distribution with rate $\boldsymbol{\mu_i}$, $\boldsymbol{i = 1, 2}$.**
>
> **After being served at station 1, each customer goes to station 2, and after being served at station 2, the customer goes back to station 1 with probability 20% and leaves the system with probability 80%. Assume that $\boldsymbol{(1.25)\alpha < \mu_1}$ and $\boldsymbol{(1.25)\alpha < \mu_2}$.**
>
> **Let $\boldsymbol{X_i(t)}$ be the number of customers at station $\boldsymbol{i}$ at time $\boldsymbol{t}$, $\boldsymbol{i = 1, 2}$. Then $\boldsymbol{X = \{(X_1(t), X_2(t)), t \ge 0\}}$ is a continuous time Markov chain.** *(Fall 2020 final, Fall 2022 final, Spring 2022 final)*
>
> Fall 2020 and Fall 2022 print 20%, 80% and $(1.25)\alpha$, as above. Spring 2022 prints 60% back to station 1, 40% leaving, and $(2.5)\alpha < \mu_1$, $(2.5)\alpha < \mu_2$. Fall 2020 and Spring 2022 ask (a) and (b) as one task, **Show that $\boldsymbol{X}$ is positive recurrent by proving that (a) $\boldsymbol{X}$ is irreducible, (b) $\boldsymbol{X}$ has a stationary distribution**, with steps (i)-(iii) and no list of cases in (i). Write $p$ for the return probability: $p = 0.2$ (Fall 2020, Fall 2022) or $p = 0.6$ (Spring 2022). Every step below holds for both.
>
> **(a) Prove that $\boldsymbol{X}$ is irreducible.**
>
> Every state reaches $(0, 0)$ (serve station 1 into 2, then empty 2), and $(0, 0)$ reaches every $(m_1, m_2)$ ($m_1 + m_2$ arrivals, then $m_2$ services at 1):
>
> $$
> \begin{aligned}
> (n_1, n_2) &\xrightarrow{\mu_1} \cdots \xrightarrow{\mu_1} (0, n_1 + n_2) \xrightarrow{(1 - p)\mu_2} \cdots \xrightarrow{(1 - p)\mu_2} (0, 0)\\
> (0, 0) &\xrightarrow{\alpha} \cdots \xrightarrow{\alpha} (m_1 + m_2, 0) \xrightarrow{\mu_1} \cdots \xrightarrow{\mu_1} (m_1, m_2)
> \end{aligned}
> $$
>
> **(b) Prove that $\boldsymbol{X}$ has a stationary distribution by the following three steps:**
>
> **(i) write the flow balance equation for each state according to the four cases: $\boldsymbol{(0, 0)}$, $\boldsymbol{(n_1, 0)}$, $\boldsymbol{(0, n_2)}$ and $\boldsymbol{(n_1, n_2)}$ where $\boldsymbol{n_1 > 0}$ and $\boldsymbol{n_2 > 0}$;**
>
> Out-rate = in-rate, $n_1, n_2 > 0$:
>
> $$
> \begin{aligned}
> \alpha\pi(0, 0) &= (1 - p)\mu_2\pi(0, 1)\\
> (\alpha + \mu_1)\pi(n_1, 0) &= \alpha\pi(n_1 - 1, 0) + (1 - p)\mu_2\pi(n_1, 1) + p\mu_2\pi(n_1 - 1, 1)\\
> (\alpha + \mu_2)\pi(0, n_2) &= \mu_1\pi(1, n_2 - 1) + (1 - p)\mu_2\pi(0, n_2 + 1)\\
> (\alpha + \mu_1 + \mu_2)\pi(n_1, n_2) &= \alpha\pi(n_1 - 1, n_2) + \mu_1\pi(n_1 + 1, n_2 - 1)\\
> &\quad + (1 - p)\mu_2\pi(n_1, n_2 + 1) + p\mu_2\pi(n_1 - 1, n_2 + 1)
> \end{aligned}
> $$
>
> **(ii) guess a form of the stationary distribution, and**
>
> Traffic equations, then the product form:
>
> $$
> \begin{aligned}
> \lambda_1 &= \alpha + p\lambda_2, \quad \lambda_2 = \lambda_1 \implies \lambda_1 = \lambda_2 = \frac{\alpha}{1 - p}\\
> &= 1.25\alpha \ \ (p = 0.2), \qquad 2.5\alpha \ \ (p = 0.6)\\
> \pi(n_1, n_2) &= (1 - \theta_1)\theta_1^{n_1}(1 - \theta_2)\theta_2^{n_2}, \qquad \theta_r = \frac{\lambda_r}{\mu_r} < 1 && \text{assumption}
> \end{aligned}
> $$
>
> **(iii) verify that the guessed stationary distribution does satisfy the flow balance equation for each state.**
>
> Divide each equation by $\pi(n_1, n_2)$, with $\lambda = \frac{\alpha}{1 - p}$:
>
> $$
> \begin{aligned}
> \frac{\alpha}{\theta_1} &= (1 - p)\mu_1, \qquad \frac{\mu_1\theta_1}{\theta_2} = \mu_2, \qquad (1 - p)\mu_2\theta_2 = \alpha, \qquad \frac{p\mu_2\theta_2}{\theta_1} = p\mu_1\\
> \text{interior: } & (1 - p)\mu_1 + \mu_2 + \alpha + p\mu_1 = \alpha + \mu_1 + \mu_2 \ ✅\\
> (n_1, 0)\text{: } & (1 - p)\mu_1 + \alpha + p\mu_1 = \alpha + \mu_1 \ ✅\\
> (0, n_2)\text{: } & \mu_2 + \alpha = \alpha + \mu_2 \ ✅\\
> (0, 0)\text{: } & (1 - p)\mu_2\theta_2 = \alpha \ ✅
> \end{aligned}
> $$
>
> $\pi$ sums to 1, so $X$ is irreducible, non-explosive (rates $\le \alpha + \mu_1 + \mu_2$) and has a stationary distribution, hence positive recurrent.
>
> The Fall 2020 official solution's guess prints $(-\rho_2)$ for the factor $(1 - \rho_2)$.

> [!NOTE]
>
> **Q. (Tandem Queues with Feedback) Consider two stations. External jobs arrive at Station 1 at rate $\boldsymbol{\alpha = 1}$. Every job from Station 1 goes to Station 2. Jobs leaving Station 2 have a 50% probability of returning to Station 1 for re-processing** *(Tut 11)*
>
> **1. Set up the flow balance equations for the effective arrival rates $\boldsymbol{\lambda_1}$ and $\boldsymbol{\lambda_2}$**
>
> Traffic equations:
>
> $$
> \lambda_1 = 1 + 0.5\lambda_2, \quad \lambda_2 = \lambda_1 \implies \lambda_1 = \lambda_2 = 2
> $$
>
> **2. If $\boldsymbol{\frac{1}{\mu_1} = 0.45}$, calculate the server utilization $\boldsymbol{\rho_1}$**
>
> $$
> \rho_1 = \frac{\lambda_1}{\mu_1} = 2 \times 0.45 = 0.9
> $$

> [!NOTE]
>
> **Q. Consider a production system consisting of three single-server stations in series. A job needs to be processed at station 1 first, and then at station 2. After being processed at station 2, a job has $\boldsymbol{p_1 = 10\%}$ probability going back to station 1 for rework and $\boldsymbol{1 - p_1}$ probability continuing onto station 3. After being processed at station 3, the job leaves the production system as a finished product.**
>
> **Assume that the processing times of jobs at each station are i.i.d, having exponential distribution, regardless of the history of the jobs. The average processing times at stations 1, 2 and 3 are $\boldsymbol{m_1 = 0.8}$, $\boldsymbol{m_2 = 0.9}$ and $\boldsymbol{m_3 = 1}$ hours, respectively.**
>
> **The Management decides to adopt the make-to-stock policy, using the CONWIP job release policy. Recall that when the system is operating CONWIP policy only a job leaving the system triggers a new job to be released to station 1. Let $\boldsymbol{N}$ be the CONWIP level.** *(Spring 2020 final)*
>
> **(a) For $\boldsymbol{N = 2}$, compute the throughput of the production system. What is the average time in system per job?**
>
> A closed network with 2 jobs: its 6 states form a finite irreducible chain (each job cycles $1 \to 2 \to 3 \to 1$), hence positive recurrent: $\pi$ exists and is unique, and the product form gives it. Visit ratios (traffic equations, $\lambda_2 = 1$), then $\theta_r = \lambda_rm_r$:
>
> $$
> \begin{aligned}
> \lambda_1 &= 0.1\lambda_2 + \lambda_3, \quad \lambda_2 = \lambda_1, \quad \lambda_3 = 0.9\lambda_2 \implies (\lambda_1, \lambda_2, \lambda_3) = (1, 1, 0.9)\\
> (\theta_1, \theta_2, \theta_3) &= (0.8, 0.9, 0.9)
> \end{aligned}
> $$
>
> The 6 states with $n_1 + n_2 + n_3 = 2$, weight $\prod_{r=1}^{3}\theta_r^{n_r}$:
>
> | $\boldsymbol{(n_1, n_2, n_3)}$ | $\boldsymbol{(2,0,0)}$ | $\boldsymbol{(0,2,0)}$ | $\boldsymbol{(0,0,2)}$ | $\boldsymbol{(1,1,0)}$ | $\boldsymbol{(1,0,1)}$ | $\boldsymbol{(0,1,1)}$ |
> |---|---|---|---|---|---|---|
> | weight | $0.64$ | $0.81$ | $0.81$ | $0.72$ | $0.72$ | $0.81$ |
>
> Jobs leave the system only after station 3, so the system's throughput is that of station 3, its busy fraction over $m_3$, and $n_3 > 0$ in $(0, 0, 2)$, $(1, 0, 1)$, $(0, 1, 1)$:
>
> $$
> \begin{aligned}
> C &= \frac{1}{4.51} && \textstyle\sum_{n_1 + n_2 + n_3 = 2}\prod_{r=1}^{3}\theta_r^{n_r} = 4.51\\
> P(n_3 > 0) &= C\,(0.81 + 0.72 + 0.81) = \tfrac{234}{451}\\
> \text{TH} &= \text{TH}_3 = \frac{P(n_3 > 0)}{m_3} = \tfrac{234}{451} \approx 0.519 \text{ per hour} && m_3 = 1\\
> W &= \frac{N}{\text{TH}} = \frac{2 \cdot 451}{234} = \tfrac{451}{117} \approx 3.85 \text{ hours} && \text{Little's law}
> \end{aligned}
> $$
>
> **(b) Is it possible to double the throughput? If so, what $\boldsymbol{N}$ is needed to achieve it? What is the corresponding average time in system per job?**
>
> ❌: a station's throughput is its busy fraction over $m_r$, and the busy fraction is at most 1 for every $N$. Station 2 is busy in $(0, 2, 0)$, $(1, 1, 0)$, $(0, 1, 1)$:
>
> $$
> \begin{aligned}
> P(n_2 > 0) &= C\,(0.81 + 0.72 + 0.81) = \tfrac{234}{451} > \tfrac12\\
> \text{TH}_2 &= \frac{\lambda_2}{\lambda_3}\,\text{TH} = \frac{P(n_2 > 0)}{m_2} && \text{station 2}\\
> 2\,\text{TH} &\text{ would need } P(n_2 > 0) = 2 \cdot \tfrac{234}{451} = \tfrac{468}{451} > 1 && \text{impossible}
> \end{aligned}
> $$
