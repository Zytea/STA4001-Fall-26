# Exercises: the 2022–2025 Midterms, Quizzes 1–2, HW 1–3, Tutorials 1–6 and the 2020–2025 Finals

## 2022 Midterm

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
> **Q. Let $\boldsymbol{N > 3}$ be a positive integer. Consider a Markov chain with states $\boldsymbol{\{1, \dots, N\}}$ and transition probabilities (non null ones) given by: for $\boldsymbol{1 \le i \le N - 1}$, $\boldsymbol{P(i, i) = 1 - \frac iN}$ and $\boldsymbol{P(i, i+1) = \frac iN}$; $\boldsymbol{P(N, N-1) = 1}$.** *(2022 midterm)*
>
> **(a) Find the communication classes of the chain.**
>
> The transition diagram:
>
> <img src="../lec/assets/chap2-chainN.svg" alt="transition diagram" />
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
> **Q. Suppose Amy plays a game, where in each round she succeeds with probability $\boldsymbol{p \in [0, 1]}$ and loses with probability $\boldsymbol{q = 1 - p}$ respectively.** *(2022 midterm)*
>
> **(a) Suppose the game ends if Amy has two consecutive successes or has two consecutive losses. Let $\boldsymbol{X}$ be the number of rounds, what is the distribution of $\boldsymbol{X}$?**
>
> The rounds alternate until round $X$ repeats round $X - 1$. With $S$ a success, $F$ a loss and $(SF)^j$ the pattern $SF$ repeated $j$ times, summing over the first round, for $n \ge 1$:
>
> $$
> \begin{aligned}
> P(X = 2n) &= P((SF)^{n-1}SS) + P((FS)^{n-1}FF)\\
> &= p^{n+1}q^{n-1} + q^{n+1}p^{n-1} = (pq)^{n-1}(p^2 + q^2)\\
> P(X = 2n + 1) &= P((SF)^nF) + P((FS)^nS)\\
> &= p^nq^{n+1} + q^np^{n+1} = (pq)^n(q + p) = (pq)^n
> \end{aligned}
> $$
>
> **(b) Let $\boldsymbol{C_1}$ be the number of rounds required until Amy has 2 consecutive successes, and $\boldsymbol{C_2}$ be the number of rounds required until Amy has 2 consecutive loses. What is the expected value of $\boldsymbol{C_i}$ ($\boldsymbol{i = 1, 2}$)?**
>
> Let state $k$ be the current run of successes ($k = 0, 1$) and $s$ the absorbing stop (two in a row). A success moves $k \to k + 1$, a loss $k \to 0$. In the order $0, 1, s$ ($3 \times 3$),
>
> $$
> P = \begin{pmatrix}q & p & 0\\ q & 0 & p\\ 0 & 0 & 1\end{pmatrix}
> $$
>
> With $v_k$ the expected further rounds from $k$ ($p$ symbolic), the first-step rows $v = \mathbf 1 + P_Tv$ over the transient states $0, 1$:
>
> $$
> \begin{aligned}
> v_1 &= 1 + qv_0 && \text{row } 1\\
> v_0 &= 1 + qv_0 + pv_1 && \text{row } 0\\
> &= 1 + qv_0 + p(1 + qv_0) && \text{substitute}\\
> \implies (1 - q - pq)\,v_0 &= 1 + p\\
> \implies p^2v_0 &= 1 + p && 1 - q - pq = p(1 - q) = p^2\\
> \implies E[C_1] = v_0 &= \frac{1 + p}{p^2}
> \end{aligned}
> $$
>
> Swapping $p$ and $q$,
>
> $$
> E[C_2] = \frac{1 + q}{q^2}
> $$
>
> **Now suppose that rounds of game are performed at the successive arrival times of a Poisson process with rate $\boldsymbol{\lambda = 2}$. Let $\boldsymbol{T_1}$ be the time waited for totally having 3 successes, and $\boldsymbol{T_2}$ be the time waited for totally having 3 loses.**
>
> **(c) Are $\boldsymbol{T_1}$ and $\boldsymbol{T_2}$ independent? Justify your answer.**
>
> ✅: by thinning, the successes and the losses form independent Poisson processes $N_1$, $N_2$ of rates $2p$, $2q$, and $T_i$ is the 3rd arrival of $N_i$.
>
> **(d) Find $\boldsymbol{P(T_i > t)}$ for $\boldsymbol{t > 0}$ and $\boldsymbol{i = 1, 2}$.**
>
> By (c), $T_i$ is the 3rd arrival of $N_i$, with $N_1(t) \sim \text{Poisson}(2pt)$ and $N_2(t) \sim \text{Poisson}(2qt)$:
>
> $$
> \begin{aligned}
> P(T_1 > t) &= P(N_1(t) < 3) && P(S_n > t) = P(N(t) < n)\\
> &= e^{-2pt}\sum_{k=0}^{2}\frac{(2pt)^k}{k!}\\
> &= e^{-2pt}\left(1 + 2pt + \frac{(2pt)^2}{2}\right) = e^{-2pt}(1 + 2pt + 2p^2t^2)\\
> P(T_2 > t) &= e^{-2qt}(1 + 2qt + 2q^2t^2) && p \text{ replaced by } q
> \end{aligned}
> $$

## 2023 Midterm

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

## 2024 Midterm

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
> **Q. Each entering customer must be served first by server 1, then by server 2, and finally by server 3. The amount of time it takes to be served by server $\boldsymbol{i}$ is an exponential random variable with rate $\boldsymbol{\mu_i}$, $\boldsymbol{i = 1, 2, 3}$.**
>
> **Suppose you enter the system when it contains a single customer who is being served by server 3.** *(2024 midterm)*
>
> **(a) Find the probability that server 3 will still be busy when you move over to server 2.**
>
> Let $X_i \sim \text{Expo}(\mu_i)$, independent: $X_1$, $X_2$ your services at servers 1 and 2, and $X_3$ the other customer's remaining service, exponential by the **memoryless property** at your entry.
>
> You reach server 2 at time $X_1$:
>
> $$
> \begin{aligned}
> P(\text{server 3 still busy}) &= P(X_1 < X_3) = \frac{\mu_1}{\mu_1 + \mu_3} && \text{race}
> \end{aligned}
> $$
>
> **(b) Find the probability that server 3 will still be busy when you move over to server 3.**
>
> You reach server 3 at time $X_1 + X_2$. Given $X_1 < X_3$, the **strong memoryless property** at $T = X_1$, independent of $X_3$, restarts $X_3 - X_1$ as an $\text{Expo}(\mu_3)$, independent of $X_2$:
>
> $$
> \begin{aligned}
> P(X_1 + X_2 < X_3) &= P(X_1 < X_3)\,P(X_2 < X_3 - X_1 \mid X_1 < X_3) && \text{multiplication rule}\\
> &= P(X_1 < X_3)\,P(X_2 < X_3) && \text{strong memoryless}\\
> &= \frac{\mu_1}{\mu_1 + \mu_3}\cdot\frac{\mu_2}{\mu_2 + \mu_3} && \text{race, twice}
> \end{aligned}
> $$
>
> **(c) Find the expected amount of time that you spend in the system. (Whenever you encounter a busy server, you must wait for the service in progress to end before you can enter service.)**
>
> You can wait only at server 3, where the other customer is. If it is still busy when you get there, the **strong memoryless property** at $T = X_1 + X_2$, independent of $X_3$, restarts the remaining $X_3 - X_1 - X_2$:
>
> $$
> \begin{aligned}
> W &= \max(X_3 - X_1 - X_2, 0) && \text{your wait}\\
> W \mid W > 0 &\sim \text{Expo}(\mu_3) && \text{strong memoryless}\\
> E[W] &= P(W > 0)\,E[W \mid W > 0]\\
> &= \frac{\mu_1}{\mu_1 + \mu_3}\cdot\frac{\mu_2}{\mu_2 + \mu_3}\cdot\frac{1}{\mu_3} && P(W > 0) \text{ is (b)}\\
> E[\text{time in system}] &= \frac{1}{\mu_1} + \frac{1}{\mu_2} + E[W] + \frac{1}{\mu_3} && \text{linearity}\\
> &= \frac{1}{\mu_1} + \frac{1}{\mu_2} + \frac{1}{\mu_3} + \frac{\mu_1}{\mu_1 + \mu_3}\cdot\frac{\mu_2}{\mu_2 + \mu_3}\cdot\frac{1}{\mu_3}
> \end{aligned}
> $$

## 2025 Midterm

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
> <img src="../lec/assets/chap2-mid2025.svg" alt="transition diagram" />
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

## Quiz 1, Wednesday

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

## Quiz 1, Thursday

> [!NOTE]
>
> **Q. On the day before an exam, each student who visits the lecturer's office asks a question that will appear on the exam with probability $\boldsymbol{p}$, independently of the other students. The number of students who visit the office that day is Poisson distributed with mean $\boldsymbol{\lambda}$.**
>
> **What is the probability that the lecturer does not have to answer any question that will appear on the exam?** *(Quiz 1 Thursday)*
>
> Let $N \sim \text{Poisson}(\lambda)$ be the number of visitors and $A$ the event that no exam question is asked.
>
> $$
> \begin{aligned}
> P(A) &= \sum_{n=0}^{\infty}P(A \mid N = n)\,P(N = n) && \text{total probability}\\
> &= \sum_{n=0}^{\infty}(1 - p)^n\,e^{-\lambda}\frac{\lambda^n}{n!}\\
> &= e^{-\lambda}\sum_{n=0}^{\infty}\frac{[\lambda(1 - p)]^n}{n!} = e^{-\lambda}e^{\lambda(1 - p)} = e^{-\lambda p} && \sum_{n \ge 0}\tfrac{x^n}{n!} = e^x
> \end{aligned}
> $$
>
> inside, with $N = n$ fixed, each of the $n$ visitors asks no exam question, independently:
>
> $$
> P(A \mid N = n) = (1 - p)^n
> $$
>
> By thinning, the visitors with an exam question are $\text{Poisson}(\lambda p)$, which gives $e^{-\lambda p}$ at once.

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

## Quiz 2, Wednesday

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
> **Q. On $\boldsymbol{\{1, \dots, N\}}$, $\boldsymbol{N \ge 2}$, the chain stays at $\boldsymbol{i}$ with probability $\boldsymbol{\frac iN}$ and moves to $\boldsymbol{i + 1}$ with probability $\boldsymbol{\frac{N - i}{N}}$ for $\boldsymbol{1 \le i < N}$. From $\boldsymbol{N}$ it moves to $\boldsymbol{N - 1}$ with probability 1.** *(Quiz 2 Wednesday)*
>
> **(a) Determine the communication classes and which are closed.**
>
> The transition diagram:
>
> <img src="../lec/assets/chap2-chainN.svg" alt="transition diagram" />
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

## Quiz 2, Thursday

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

## HW1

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
> **Q. Buses arrive at a bus stop during a fixed time interval. Let $\boldsymbol{N}$ denote the number of buses arriving during this interval, and suppose $\boldsymbol{N \sim \textbf{Poisson}(\lambda)}$.**
>
> **Each bus has $\boldsymbol{n}$ seats. At the instant a bus arrives at the stop, the number of passengers on that bus is a Binomial$\boldsymbol{(n, p)}$ random variable. Assume that passenger counts on different buses are independent and are also independent of $\boldsymbol{N}$.**
>
> **Let $\boldsymbol{S}$ = total number of passengers on all buses arriving during the interval.** *(HW1)*
>
> **(a) Find $\boldsymbol{E[S \mid N]}$ and $\boldsymbol{\mathrm{Var}(S \mid N)}$ explicitly as random variables.**
>
> With $S = \sum_{i=1}^{N}X_i$, the $X_i \sim \text{Bino}(n, p)$ i.i.d. and independent of $N$: $\mu = E[X_i] = np$ and $\sigma^2 = \mathrm{Var}(X_i) = np(1-p)$. Fix $N = m$, so $S$ is a sum of $m$ independent terms:
>
> $$
> \begin{aligned}
> E[S \mid N = m] &= E\Big[\sum_{i=1}^{m}X_i\,\Big|\,N = m\Big] = \sum_{i=1}^{m}E[X_i] = m\mu = mnp && X_i \perp N\\
> \mathrm{Var}(S \mid N = m) &= \sum_{i=1}^{m}\mathrm{Var}(X_i) = m\sigma^2 = mnp(1-p) && X_i \perp N, \text{ independent}\\
> \implies E[S \mid N] &= Nnp, \qquad \mathrm{Var}(S \mid N) = Nnp(1-p)
> \end{aligned}
> $$
>
> **(b) Use conditioning to find $\boldsymbol{E[S]}$ and $\boldsymbol{\mathrm{Var}(S)}$.**
>
> With $E[N] = \mathrm{Var}(N) = \lambda$,
>
> $$
> \begin{aligned}
> E[S] &= E\big[E[S \mid N]\big] && \text{tower property}\\
> &= E[N\mu] = \mu E[N] = np\lambda\\
> \mathrm{Var}(S) &= E[\mathrm{Var}(S \mid N)] + \mathrm{Var}(E[S \mid N]) && \text{conditional variance}\\
> &= E[N\sigma^2] + \mathrm{Var}(N\mu)\\
> &= \sigma^2E[N] + \mu^2\mathrm{Var}(N) && \text{constants out}\\
> &= np(1-p)\lambda + (np)^2\lambda = \lambda np(1-p) + \lambda n^2p^2
> \end{aligned}
> $$
>
> **(c) A bus is called full if it has exactly $\boldsymbol{n}$ passengers upon arrival. Let $\boldsymbol{F}$ be the number of full buses and $\boldsymbol{G}$ the number of non-full buses arriving during the interval. Find the distributions of $\boldsymbol{F}$ and $\boldsymbol{G}$. Are $\boldsymbol{F}$ and $\boldsymbol{G}$ independent? Justify your answer.**
>
> Each bus is full w.p. $P(X_i = n) = p^n$, independently, so by thinning
>
> $$
> F \sim \text{Poisson}(\lambda p^n), \qquad G \sim \text{Poisson}(\lambda(1 - p^n))
> $$
>
> ✅: thinning splits a Poisson count into independent Poisson counts.
>
> **(d) Find $\boldsymbol{P(F = a, G = b)}$, $\boldsymbol{a, b = 0, 1, 2, \dots}$. Interpret your answer as the probability that exactly $\boldsymbol{a + b}$ buses arrive, of which $\boldsymbol{a}$ are full and $\boldsymbol{b}$ are not full.**
>
> Since $F \perp G$, with the two Poisson pmfs,
>
> $$
> \begin{aligned}
> P(F = a, G = b) &= e^{-\lambda p^n}\frac{(\lambda p^n)^a}{a!}\cdot e^{-\lambda(1-p^n)}\frac{(\lambda(1-p^n))^b}{b!}\\
> &= e^{-\lambda}\frac{\lambda^{a+b}}{a!\,b!}(p^n)^a(1-p^n)^b && e^{-\lambda p^n}e^{-\lambda(1-p^n)} = e^{-\lambda}\\
> &= e^{-\lambda}\frac{\lambda^{a+b}}{(a+b)!}\cdot\binom{a+b}{a}(p^n)^a(1-p^n)^b && \frac{1}{a!\,b!} = \frac{1}{(a+b)!}\binom{a+b}{a}
> \end{aligned}
> $$
>
> The first factor is $P(N = a + b)$, and the second is the $\text{Bino}(a + b, p^n)$ chance that $a$ of those buses are full.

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
> **Q. At time $\boldsymbol{t = 0}$, Fred and Gretchen arrive at a bus stop served by two routes, Route 1 and Route 2.**
>
> **For each route $\boldsymbol{i \in \{1, 2\}}$, the interarrival times between consecutive Route $\boldsymbol{i}$ buses are independent and identically distributed exponential random variables with rate $\boldsymbol{\lambda_i}$. The two routes are independent.**
>
> **Fred is initially waiting for a Route 1 bus, while Gretchen is waiting for a Route 2 bus.** *(HW1)*
>
> Let $X_i \sim \text{Expo}(\lambda_i)$ be the time of the first Route $i$ bus, $X_1 \perp X_2$, and $\Lambda = \lambda_1 + \lambda_2$.
>
> **(a) Fred has already waited for 20 minutes without seeing any Route 1 bus. What is his expected additional waiting time until the next Route 1 bus arrives?**
>
> His additional wait is $X_1 - 20$, given $X_1 > 20$:
>
> $$
> \begin{aligned}
> E[X_1 - 20 \mid X_1 > 20] &= E[X_1] && \text{memoryless property}\\
> &= \frac{1}{\lambda_1}
> \end{aligned}
> $$
>
> **(b) Suppose Fred changes his mind at time 0 and decides to take the first bus that arrives, regardless of route. Find his expected waiting time.**
>
> He waits $\min(X_1, X_2) \sim \text{Expo}(\Lambda)$:
>
> $$
> E[\min(X_1, X_2)] = \frac{1}{\Lambda} = \frac{1}{\lambda_1 + \lambda_2}
> $$
>
> **(c) Suppose that the first bus to arrive is a Route 1 bus. Find the conditional distribution of Gretchen's total waiting time for the first Route 2 bus, measured from time 0. Also find its conditional mean.**
>
> Let $A = \{X_1 < X_2\}$. Given $A$, Gretchen waits for $X_1$, then for Route 2's remaining wait $X_2 - X_1$, restarted at $T = X_1$, which is independent of $X_2$:
>
> $$
> \begin{aligned}
> P(A) &= \frac{\lambda_1}{\Lambda} && \text{race}\\
> X_1 \mid A &\sim \text{Expo}(\Lambda) && \text{winner} \perp \text{minimum}\\
> X_2 - X_1 \mid A &\sim \text{Expo}(\lambda_2), \text{ independent of } X_1 && \text{strong memoryless}\\
> E[X_2 \mid A] &= \frac{1}{\lambda_1 + \lambda_2} + \frac{1}{\lambda_2} && \text{linearity}
> \end{aligned}
> $$
>
> Its density by Bayes, with $X_2 = t$ fixed inside:
>
> $$
> \begin{aligned}
> P(A \mid X_2 = t) &= P(X_1 < t \mid X_2 = t) = P(X_1 < t) = 1 - e^{-\lambda_1t} && X_1 \perp X_2\\
> f_{X_2 \mid A}(t) &= \frac{f_{X_2}(t)\,P(A \mid X_2 = t)}{P(A)} && \text{Bayes}\\
> &= \frac{\Lambda}{\lambda_1}\,\lambda_2e^{-\lambda_2t}(1 - e^{-\lambda_1t})\\
> &= \frac{\Lambda\lambda_2}{\lambda_1}\left(e^{-\lambda_2t} - e^{-\Lambda t}\right), \quad t > 0
> \end{aligned}
> $$
>
> **(d) Let $\boldsymbol{K}$ be the number of Route 1 buses that arrive before the first Route 2 bus arrives. Find $\boldsymbol{P(K = k)}$, $\boldsymbol{k = 0, 1, 2, \dots}$, and identify the distribution of $\boldsymbol{K}$.**
>
> Each stage is a race between Route 1's next gap, a fresh $\text{Expo}(\lambda_1)$, and Route 2's remaining wait, an $\text{Expo}(\lambda_2)$ at time 0 and again after each Route 1 bus by the **strong memoryless property**.
>
> $K = k$ iff Route 1 wins $k$ stages, then loses one:
>
> $$
> \begin{aligned}
> P(K = k) &= \left(\frac{\lambda_1}{\lambda_1 + \lambda_2}\right)^k\frac{\lambda_2}{\lambda_1 + \lambda_2} && \text{independent races}\\
> \implies K + 1 &\sim \text{Geo}\left(\frac{\lambda_2}{\lambda_1 + \lambda_2}\right) && \text{Geo pmf } (1-p)^{x-1}p
> \end{aligned}
> $$

## HW2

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
> **Q. Professor Bob has been teaching a statistics course for years. He gives final examinations with difficulty levels changing randomly from year to year as a Markov chain.**
>
> **The transition probability matrix is given below (level 1 = easiest; level 4 = hardest): $\boldsymbol{P =} \begin{pmatrix}\boldsymbol{0} & \boldsymbol{0.8} & \boldsymbol{0.2} & \boldsymbol{0}\\ \boldsymbol{0.5} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0.5}\\ \boldsymbol{0.7} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0.3}\\ \boldsymbol{0} & \boldsymbol{0.8} & \boldsymbol{0.2} & \boldsymbol{0}\end{pmatrix}$.** *(HW2, Fall 2025 final)*
>
> **(a) Write down the transient and recurrent classes of this Markov chain.**
>
> The transition diagram:
>
> <img src="../lec/assets/chap2-profbob.svg" alt="transition diagram" />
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

## HW3

> [!NOTE]
>
> **Q. Let $\boldsymbol{X}$ be an exponential random variable with parameter $\boldsymbol{\lambda}$, i.e., its density is $\boldsymbol{f(x) = \lambda e^{-\lambda x}}$, $\boldsymbol{0 < x < \infty}$. Calculate $\boldsymbol{E[X \mid X > 1]}$ and $\boldsymbol{E[X \mid 1 < X < 2]}$.** *(HW3)*
>
> Writing $X = 1 + (X - 1)$ on $\{X > 1\}$,
>
> $$
> \begin{aligned}
> E[X \mid X > 1] &= 1 + E[X - 1 \mid X > 1]\\
> &= 1 + E[X] && \text{memoryless property}\\
> &= 1 + \frac1\lambda
> \end{aligned}
> $$
>
> By the definition of conditional expectation,
>
> $$
> \begin{aligned}
> P(1 < X < 2) &= P(X > 1) - P(X > 2) = e^{-\lambda} - e^{-2\lambda}\\
> \int_1^2 x\lambda e^{-\lambda x}\,dx &= \Big[-\Big(x + \frac1\lambda\Big)e^{-\lambda x}\Big]_1^2 && \text{by parts}\\
> &= \Big(1 + \frac1\lambda\Big)e^{-\lambda} - \Big(2 + \frac1\lambda\Big)e^{-2\lambda}\\
> &= \Big(1 + \frac1\lambda\Big)\left(e^{-\lambda} - e^{-2\lambda}\right) - e^{-2\lambda}\\
> E[X \mid 1 < X < 2] &= \frac{\int_1^2 x\lambda e^{-\lambda x}\,dx}{P(1 < X < 2)}\\
> &= 1 + \frac1\lambda - \frac{e^{-2\lambda}}{e^{-\lambda} - e^{-2\lambda}} = 1 + \frac1\lambda - \frac{1}{e^{\lambda} - 1}
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. Let $\boldsymbol{Z}$ follow an exponential distribution with parameter $\boldsymbol{\theta > 0}$. Conditional on $\boldsymbol{Z}$, suppose that $\boldsymbol{X}$ and $\boldsymbol{Y}$ are independent Poisson random variables with parameter $\boldsymbol{Z}$.**
>
> **Find the conditional distribution of $\boldsymbol{X \mid (X + Y = n)}$, where $\boldsymbol{n \ge 1}$ is a given integer.** *(HW3)*
>
> Let $A = \{X = k\}$ and $B = \{X + Y = n\}$, so $AB = \{X = k, Y = n - k\}$. Given $Z = z$, $X \perp Y$ with $X, Y \sim \text{Poisson}(z)$, so $X + Y \sim \text{Poisson}(2z)$:
>
> $$
> \begin{aligned}
> P(AB) &= \int_0^\infty P(AB \mid Z = z)\,f_Z(z)\,dz && \text{total probability}\\
> P(AB \mid Z = z) &= P(X = k \mid Z = z)\,P(Y = n - k \mid Z = z) && X \perp Y \text{ given } Z\\
> &= e^{-z}\frac{z^k}{k!}\cdot e^{-z}\frac{z^{n-k}}{(n-k)!} = \binom{n}{k}\left(\frac12\right)^n e^{-2z}\frac{(2z)^n}{n!}\\
> &= \binom{n}{k}\left(\frac12\right)^n P(B \mid Z = z), \quad 0 \le k \le n && \text{Poisson}(2z) \text{ pmf}\\
> \implies P(AB) &= \binom{n}{k}\left(\frac12\right)^n\int_0^\infty P(B \mid Z = z)\,f_Z(z)\,dz = \binom{n}{k}\left(\frac12\right)^n P(B)\\
> \implies P(A \mid B) &= \frac{P(AB)}{P(B)} = \binom{n}{k}\left(\frac12\right)^n
> \end{aligned}
> $$
>
> $$
> X \mid X + Y = n \sim \text{Bino}\left(n, \frac12\right)
> $$

> [!NOTE]
>
> **Q. Let $\boldsymbol{X_1}$, $\boldsymbol{X_2}$, $\boldsymbol{X_3}$, and $\boldsymbol{X_4}$ be independent exponential random variables with respective rates $\boldsymbol{\lambda_1, \lambda_2, \lambda_3, \lambda_4}$.** *(HW3)*
>
> **(a) Find $\boldsymbol{P(X_1 < X_2 < X_3 < X_4)}$.**
>
> Let $A = \{X_1 = \min_{1 \le i \le 4}X_i\}$ and $B = \{X_2 = \min_{2 \le i \le 4}X_i\}$. The **strong memoryless property** restarts the later $X_j$ given $A$, at $T = X_1$, and given $B$, at $T = X_2$, as independent exponentials with the same rates, since the $X_i$ are independent:
>
> $$
> \begin{aligned}
> &P(X_1 < X_2 < X_3 < X_4)\\
> &= P(A)\,P(X_2 - X_1 < X_3 - X_1 < X_4 - X_1 \mid A) && \text{multiplication rule}\\
> &= P(A)\,P(X_2 < X_3 < X_4) && \text{strong memoryless}\\
> &= P(A)\,P(B)\,P(X_3 - X_2 < X_4 - X_2 \mid B) && \text{multiplication rule}\\
> &= P(A)\,P(B)\,P(X_3 < X_4) && \text{strong memoryless}\\
> &= \frac{\lambda_1}{\lambda_1 + \lambda_2 + \lambda_3 + \lambda_4}\cdot\frac{\lambda_2}{\lambda_2 + \lambda_3 + \lambda_4}\cdot\frac{\lambda_3}{\lambda_3 + \lambda_4} && \text{race, 3 times}
> \end{aligned}
> $$
>
> **(b) What is the value of this probability when $\boldsymbol{\lambda_1 = \lambda_2 = \lambda_3 = \lambda_4}$? Can you obtain this value using a different argument?**
>
> With all $\lambda_i = \lambda$ in (a),
>
> $$
> P(X_1 < X_2 < X_3 < X_4) = \frac{\lambda}{4\lambda}\cdot\frac{\lambda}{3\lambda}\cdot\frac{\lambda}{2\lambda} = \frac14 \cdot \frac13 \cdot \frac12 = \frac{1}{24}
> $$
>
> Alternatively, the $X_i$ are then i.i.d., so all $4!$ orders are equally likely:
>
> $$
> P(X_1 < X_2 < X_3 < X_4) = \frac{1}{4!} = \frac{1}{24}
> $$

> [!NOTE]
>
> **Q. Suppose that the lifetimes $\boldsymbol{X_1}$ and $\boldsymbol{X_2}$ of machine 1 and machine 2 are exponentially distributed with rates $\boldsymbol{\mu_1}$ and $\boldsymbol{\mu_2}$, respectively. Assume that the two lifetimes are independent.** *(HW3)*
>
> **(a) Suppose the two machines are working now. Let $\boldsymbol{T_1}$ and $\boldsymbol{T_2}$ denote the times of the first and second failures, respectively. Determine the distributions of $\boldsymbol{T_1}$ and $\boldsymbol{T_2}$.**
>
> With $T_1 = \min(X_1, X_2)$ and $T_2 = \max(X_1, X_2)$: the minimum exceeds $t$ iff both $X_i$ do, and the maximum is at most $t$ iff both are:
>
> $$
> \begin{aligned}
> P(T_1 > t) &= P(X_1 > t, X_2 > t) = e^{-\mu_1t}e^{-\mu_2t} = e^{-(\mu_1 + \mu_2)t} && \text{independence}\\
> \implies T_1 &\sim \text{Expo}(\mu_1 + \mu_2)\\
> F_{T_2}(t) &= P(X_1 \le t, X_2 \le t) = (1 - e^{-\mu_1t})(1 - e^{-\mu_2t}) && \text{independence}\\
> &= 1 - e^{-\mu_1t} - e^{-\mu_2t} + e^{-(\mu_1 + \mu_2)t}, \quad t \ge 0\\
> f_{T_2}(t) &= F_{T_2}'(t) = \mu_1e^{-\mu_1t} + \mu_2e^{-\mu_2t} - (\mu_1 + \mu_2)e^{-(\mu_1 + \mu_2)t}
> \end{aligned}
> $$
>
> Since $f_{T_2}(0) = \mu_1 + \mu_2 - (\mu_1 + \mu_2) = 0$, while an $\text{Expo}(a)$ density starts at $a > 0$, $T_2$ is not exponential.
>
> **(b) Suppose machine 1 is currently working, while machine 2 will be put into use at time $\boldsymbol{t}$ from now. What is the probability that machine 1 is the first machine to fail?**
>
> Machine 2 fails at $t + X_2$. Machine 1 fails first iff it fails by $t$, or survives to $t$ and then, by the **memoryless property**, wins a fresh race against $X_2$:
>
> $$
> \begin{aligned}
> P(\text{1 fails first}) &= P(X_1 < t + X_2)\\
> &= P(X_1 \le t) + P(X_1 > t)\,P(X_1 - t < X_2 \mid X_1 > t) && \text{total probability}\\
> &= (1 - e^{-\mu_1t}) + e^{-\mu_1t}\,P(X_1 < X_2) && \text{memoryless property}\\
> &= (1 - e^{-\mu_1t}) + e^{-\mu_1t}\frac{\mu_1}{\mu_1 + \mu_2} && \text{race}\\
> &= 1 - e^{-\mu_1t}\left(1 - \frac{\mu_1}{\mu_1 + \mu_2}\right) = 1 - \frac{\mu_2}{\mu_1 + \mu_2}e^{-\mu_1t}
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. Let $\boldsymbol{X}$ and $\boldsymbol{Y}$ be independent exponential random variables with respective rates $\boldsymbol{\lambda}$ and $\boldsymbol{\mu}$.** *(HW3)*
>
> **(a) Prove, using conditioning, that $\boldsymbol{P(X < Y) = \frac{\lambda}{\lambda + \mu}}$ and $\boldsymbol{E[X1_{\{X<Y\}}] = \frac{\lambda}{(\lambda + \mu)^2}}$.**
>
> Given $X = x$,
>
> $$
> \begin{aligned}
> P(X < Y \mid X = x) &= P(Y > x \mid X = x) = P(Y > x) = e^{-\mu x} && X \perp Y\\
> E[X\mathbf 1\{X < Y\} \mid X = x] &= x\,P(Y > x \mid X = x) = xe^{-\mu x} && X \perp Y
> \end{aligned}
> $$
>
> Conditioning on $X \sim \text{Expo}(\lambda)$,
>
> $$
> \begin{aligned}
> P(X < Y) &= \int_0^\infty P(X < Y \mid X = x)\,\lambda e^{-\lambda x}\,dx && \text{conditioning on } X\\
> &= \int_0^\infty e^{-\mu x}\,\lambda e^{-\lambda x}\,dx\\
> &= \lambda\int_0^\infty e^{-(\lambda + \mu)x}\,dx = \frac{\lambda}{\lambda + \mu}\\
> E[X\mathbf 1\{X < Y\}] &= \int_0^\infty E[X\mathbf 1\{X < Y\} \mid X = x]\,\lambda e^{-\lambda x}\,dx && \text{conditioning on } X\\
> &= \int_0^\infty xe^{-\mu x}\,\lambda e^{-\lambda x}\,dx\\
> &= \frac{\lambda}{\lambda + \mu}\int_0^\infty x\,(\lambda + \mu)e^{-(\lambda + \mu)x}\,dx\\
> &= \frac{\lambda}{\lambda + \mu}\cdot\frac{1}{\lambda + \mu} = \frac{\lambda}{(\lambda + \mu)^2} && \text{Expo}(\lambda + \mu) \text{ mean}
> \end{aligned}
> $$
>
> **(b) Find $\boldsymbol{E[X1_{\{X<Y\}} + Y1_{\{Y \le X\}}]}$. Is the result surprising? Explain briefly.**
>
> By linearity and (a), applied also with $X$ and $Y$ swapped,
>
> $$
> \begin{aligned}
> E[Y\mathbf 1\{Y \le X\}] &= E[Y\mathbf 1\{Y < X\}] = \frac{\mu}{(\lambda + \mu)^2} && P(X = Y) = 0\\
> E[X\mathbf 1\{X < Y\} + Y\mathbf 1\{Y \le X\}] &= \frac{\lambda}{(\lambda + \mu)^2} + \frac{\mu}{(\lambda + \mu)^2}\\
> &= \frac{\lambda + \mu}{(\lambda + \mu)^2} = \frac{1}{\lambda + \mu}
> \end{aligned}
> $$
>
> ❌: the sum is the minimum, an $\text{Expo}(\lambda + \mu)$ variable:
>
> $$
> X\mathbf 1\{X < Y\} + Y\mathbf 1\{Y \le X\} = \min(X, Y) \sim \text{Expo}(\lambda + \mu)
> $$

## Tutorial 1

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

## Tutorial 2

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
> **Q. Suppose a coin shows "heads" with probability $\boldsymbol{p}$ each time it is flipped. The coin is flipped $\boldsymbol{N}$ times, where $\boldsymbol{N}$ is a Poisson random variable with parameter $\boldsymbol{\mu > 0}$. Let $\boldsymbol{N_1}$ denote the number of times "heads" shows up, and $\boldsymbol{N_2}$ denote the number of times "tails" shows up.** *(Tut 2, Chen's slides)*
>
> **(a) Find $\boldsymbol{P(N_1 = n_1 \mid N = n)}$ for $\boldsymbol{0 \le n_1 \le n}$.**
>
> Since $N_1 \mid N = n \sim \text{Bino}(n, p)$,
>
> $$
> P(N_1 = n_1 \mid N = n) = \binom{n}{n_1}p^{n_1}(1-p)^{n - n_1}
> $$
>
> **(b) Find $\boldsymbol{P(N_1 = n_1, N_2 = n_2)}$. (Note: $\boldsymbol{N_1}$ and $\boldsymbol{N_2}$ are not conditionally independent given $\boldsymbol{N = n}$.)**
>
> Let $n = n_1 + n_2$. Since $\{N_1 = n_1, N_2 = n_2\} = \{N = n, N_1 = n_1\}$ and $N_1 \mid N = n \sim \text{Bino}(n, p)$,
>
> $$
> \begin{aligned}
> P(N_1 = n_1, N_2 = n_2) &= P(N = n)\,P(N_1 = n_1 \mid N = n) && \text{multiplication rule}\\
> &= e^{-\mu}\frac{\mu^n}{n!}\cdot\frac{n!}{n_1!\,n_2!}p^{n_1}(1-p)^{n_2} && \text{two pmfs}\\
> &= e^{-\mu p}e^{-\mu(1-p)}\frac{\mu^{n_1}\mu^{n_2}}{n_1!\,n_2!}p^{n_1}(1-p)^{n_2} && \text{regroup}\\
> &= e^{-\mu p}\frac{(\mu p)^{n_1}}{n_1!}\cdot e^{-\mu(1-p)}\frac{(\mu(1-p))^{n_2}}{n_2!}
> \end{aligned}
> $$
>
> This is the product of the $\text{Poisson}(\mu p)$ and $\text{Poisson}(\mu(1-p))$ pmfs, so $N_1$ and $N_2$ are independent with these laws.

> [!NOTE]
>
> **Q. A data center relies on $\boldsymbol{m}$ independent subsystems, labeled $\boldsymbol{1, 2, \dots, m}$. The lifetime of subsystem $\boldsymbol{i}$ is an exponential random variable with rate $\boldsymbol{\lambda_i}$.**
>
> **The system stops functioning as soon as any subsystem fails. Suppose that at time $\boldsymbol{t > 0}$ the system is still functioning.** *(Tut 2)*
>
> **(a) Compute the probability that subsystem 1 fails first.**
>
> Let $X_i \sim \text{Expo}(\lambda_i)$, independent, be the lifetime of subsystem $i$, and $\Lambda = \sum_{i=1}^{m}\lambda_i$, so the system fails at $\min_{1 \le i \le m}X_i \sim \text{Expo}(\Lambda)$.
>
> Given $\min_{1 \le i \le m}X_i > t$, the **memoryless property** at the fixed time $t$ restarts every $X_i - t$ as an independent $\text{Expo}(\lambda_i)$:
>
> $$
> \begin{aligned}
> &P(X_1 = \min_{1 \le i \le m}X_i \mid \min_{1 \le i \le m}X_i > t)\\
> &= P(X_1 - t = \min_{1 \le i \le m}(X_i - t) \mid \min_{1 \le i \le m}X_i > t)\\
> &= P(X_1 = \min_{1 \le i \le m}X_i) && \text{memoryless property}\\
> &= \frac{\lambda_1}{\Lambda} = \frac{\lambda_1}{\sum_{i=1}^{m}\lambda_i} && \text{race}
> \end{aligned}
> $$
>
> **(b) Compute the expected remaining time until the system stops functioning.**
>
> The remaining time is $\min_{1 \le i \le m}X_i - t$, given $\min_{1 \le i \le m}X_i > t$:
>
> $$
> \begin{aligned}
> E[\min_{1 \le i \le m}X_i - t \mid \min_{1 \le i \le m}X_i > t] &= E[\min_{1 \le i \le m}X_i] && \text{memoryless property}\\
> &= \frac{1}{\Lambda} = \frac{1}{\sum_{i=1}^{m}\lambda_i} && \min_{1 \le i \le m}X_i \sim \text{Expo}(\Lambda)
> \end{aligned}
> $$

## Tutorial 3

> [!NOTE]
>
> **Q. Consider a Markov chain with state space $\boldsymbol{S = \{1, 2, 3\}}$ and transition matrix $\boldsymbol{P =} \begin{pmatrix}\boldsymbol{0.2} & \boldsymbol{0.3} & \boldsymbol{0.5}\\ \boldsymbol{0.4} & \boldsymbol{0.2} & \boldsymbol{0.4}\\ \boldsymbol{0.5} & \boldsymbol{0.5} & \boldsymbol{0}\end{pmatrix}$.** *(Tut 3)*
>
> **1. Draw the state transition diagram for this chain.**
>
> <img src="../lec/assets/chap2-tut3.svg" alt="transition diagram" />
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

## Tutorial 4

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
> **Q. Consider a call center modeled as a DTMC on states $\boldsymbol{S = \{1, 2, 3\}}$ representing customer loyalty tiers (Casual, Regular, Loyal).**
>
> **The transition matrix is $\boldsymbol{P =} \begin{pmatrix}\boldsymbol{0.7} & \boldsymbol{0.2} & \boldsymbol{0.1}\\ \boldsymbol{0.2} & \boldsymbol{0.6} & \boldsymbol{0.2}\\ \boldsymbol{0.1} & \boldsymbol{0.4} & \boldsymbol{0.5}\end{pmatrix}$.** *(Tut 4)*
>
> **1. Show that this chain is irreducible.**
>
> The transition diagram:
>
> <img src="../lec/assets/chap2-callcenter.svg" alt="transition diagram" />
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

## Tutorial 5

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

## Tutorial 6

> [!NOTE]
>
> **Q. Consider a Markov chain on state space $\boldsymbol{S = \{1, 2, 3, 4, 5\}}$ with transition probability matrix $\boldsymbol{P =} \begin{pmatrix}\boldsymbol{1} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0}\\ \boldsymbol{0.2} & \boldsymbol{0} & \boldsymbol{0.8} & \boldsymbol{0} & \boldsymbol{0}\\ \boldsymbol{0} & \boldsymbol{0.4} & \boldsymbol{0} & \boldsymbol{0.6} & \boldsymbol{0}\\ \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0.3} & \boldsymbol{0} & \boldsymbol{0.7}\\ \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{1}\end{pmatrix}$. (States are ordered 1, 2, 3, 4, 5.)** *(Tut 6)*
>
> **(a) Draw the state transition diagram (or describe it in words).**
>
> <img src="../lec/assets/chap2-tut6.svg" alt="transition diagram" />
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

## Spring 2020 Final

> [!NOTE]
>
> **Q. Consider a discrete-time Markov chain $\boldsymbol{X = \{X_n : n = 0, 1, 2, \dots\}}$ with state space $\boldsymbol{S = \{0, 1, 2\}}$ and transition matrix given by $\boldsymbol{P =} \begin{pmatrix}\boldsymbol{0} & \boldsymbol{\frac13} & \boldsymbol{\frac23}\\ \boldsymbol{\frac23} & \boldsymbol{\frac13} & \boldsymbol{0}\\ \boldsymbol{0} & \boldsymbol{1} & \boldsymbol{0}\end{pmatrix}$.** *(Spring 2020 final)*
>
> **(a) Draw the transition diagram. For each state, determine whether it is transient, null recurrent, or positive recurrent.**
>
> <img src="../lec/assets/chap2-spring2020.svg" alt="transition diagram" />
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

## Fall 2020 Final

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
> <img src="../lec/assets/chap2-fall2020.svg" alt="transition diagram" />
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

## Spring 2022 Final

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
> **Q. Assume the DTMC has state space $\boldsymbol{S = \{1, 2, 3, 4, 5, 6, 7\}}$ and transition probability matrix $\boldsymbol{P =} \begin{pmatrix}\boldsymbol{0.2} & \boldsymbol{0.8} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0}\\ \boldsymbol{0.5} & \boldsymbol{0.5} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0}\\ \boldsymbol{0.5} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0.5} & \boldsymbol{0}\\ \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0.8} & \boldsymbol{0} & \boldsymbol{0.2} & \boldsymbol{0} & \boldsymbol{0}\\ \boldsymbol{0} & \boldsymbol{1} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0}\\ \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{1}\\ \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{1} & \boldsymbol{0}\end{pmatrix}$.** *(Spring 2022 final)*
>
> **(a) Draw the transition diagram.**
>
> <img src="../lec/assets/chap2-spring2022.svg" alt="transition diagram" />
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

## Fall 2022 Final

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
> **Q. Let $\boldsymbol{X_1}$, $\boldsymbol{X_2}$ and $\boldsymbol{X_3}$ be independent exponential random variables with respective rates $\boldsymbol{\lambda_j}$, $\boldsymbol{j = 1, \dots, 3}$.** *(slide example, Fall 2022 final)*
>
> **(a) Show that $\boldsymbol{P(X_1 < X_2 < X_3) = \dfrac{\lambda_1\lambda_2}{(\lambda_2 + \lambda_3)(\lambda_1 + \lambda_2 + \lambda_3)}}$.**
>
> Let $A = \{X_1 = \min_{1 \le i \le 3}X_i\}$. Given $A$, the **strong memoryless property** at $T = X_1$, independent of $X_2$ and $X_3$, restarts $X_2 - X_1$ and $X_3 - X_1$ as independent $\text{Expo}(\lambda_2)$ and $\text{Expo}(\lambda_3)$:
>
> $$
> \begin{aligned}
> P(X_1 < X_2 < X_3) &= P(A)\,P(X_2 - X_1 < X_3 - X_1 \mid A) && \text{multiplication rule}\\
> &= P(A)\,P(X_2 < X_3) && \text{strong memoryless}\\
> &= \frac{\lambda_1}{\lambda_1 + \lambda_2 + \lambda_3}\cdot\frac{\lambda_2}{\lambda_2 + \lambda_3} && \text{race, twice}\\
> &= \frac{\lambda_1\lambda_2}{(\lambda_2 + \lambda_3)(\lambda_1 + \lambda_2 + \lambda_3)}
> \end{aligned}
> $$
>
> Or condition on $X_2$, the middle one:
>
> $$
> \begin{aligned}
> P(X_1 < X_2 < X_3) &= E\big[P(X_1 < X_2 < X_3 \mid X_2)\big] && \text{tower property}\\
> &= E\big[(1 - e^{-\lambda_1X_2})\,e^{-\lambda_3X_2}\big]\\
> &= E\big[e^{-\lambda_3X_2}\big] - E\big[e^{-(\lambda_1 + \lambda_3)X_2}\big] && \text{linearity}\\
> &= \frac{\lambda_2}{\lambda_2 + \lambda_3} - \frac{\lambda_2}{\lambda_1 + \lambda_2 + \lambda_3} && E[e^{-aX_2}] = \tfrac{\lambda_2}{\lambda_2 + a}\\
> &= \frac{\lambda_1\lambda_2}{(\lambda_2 + \lambda_3)(\lambda_1 + \lambda_2 + \lambda_3)}
> \end{aligned}
> $$
>
> inside, with $X_2 = x$ fixed:
>
> $$
> \begin{aligned}
> P(X_1 < X_2 < X_3 \mid X_2 = x) &= P(X_1 < x, \ X_3 > x \mid X_2 = x) && \text{substitute}\\
> &= P(X_1 < x)\,P(X_3 > x) && \text{independence}\\
> &= (1 - e^{-\lambda_1x})\,e^{-\lambda_3x}
> \end{aligned}
> $$
>
> **Trap**:
>
> - the first route without quoting the **strong memoryless property** got 3 of 5
> - $P(X_1 < \min\{X_2, X_3\})\,P(X_2 < X_3)$ without proving independence got 0
>
> **(b) What is the value of this probability when all the $\boldsymbol{\lambda_j}$'s are equal? Can you find this value by a different method?**
>
> With all $\lambda_j = \lambda$ in (a),
>
> $$
> P(X_1 < X_2 < X_3) = \frac{\lambda}{3\lambda}\cdot\frac{\lambda}{2\lambda} = \frac13 \cdot \frac12 = \frac16
> $$
>
> Alternatively, the $X_j$ are then i.i.d., so all $3!$ orders are equally likely:
>
> $$
> P(X_1 < X_2 < X_3) = \frac{1}{3!} = \frac16
> $$

## Fall 2022 Makeup Final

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

## Fall 2023 Final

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

## Fall 2025 Final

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
> **Q. Professor Bob has been teaching a statistics course for years. He gives final examinations with difficulty levels changing randomly from year to year as a Markov chain.**
>
> **The transition probability matrix is given below (level 1 = easiest; level 4 = hardest): $\boldsymbol{P =} \begin{pmatrix}\boldsymbol{0} & \boldsymbol{0.8} & \boldsymbol{0.2} & \boldsymbol{0}\\ \boldsymbol{0.5} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0.5}\\ \boldsymbol{0.7} & \boldsymbol{0} & \boldsymbol{0} & \boldsymbol{0.3}\\ \boldsymbol{0} & \boldsymbol{0.8} & \boldsymbol{0.2} & \boldsymbol{0}\end{pmatrix}$.** *(HW2, Fall 2025 final)*
>
> **(a) Write down the transient and recurrent classes of this Markov chain.**
>
> The transition diagram:
>
> <img src="../lec/assets/chap2-profbob.svg" alt="transition diagram" />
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
