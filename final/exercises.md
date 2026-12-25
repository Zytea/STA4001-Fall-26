# Exercises: the 2020–2025 Finals, Quiz 3–4, HW 3–4 and Tutorials 7–12

## Spring 2020 Final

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

## Fall 2020 Final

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

## Spring 2022 Final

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
> <img src="../lec/assets/chap4-spring2022.svg" alt="rate diagram" />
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

## Fall 2022 Final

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
> **Trap**:
>
> - this route without quoting the **strong memoryless property** got 3 of 5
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
> Alternatively, the $X_j$ are then i.i.d. and continuous (no ties), so all $3!$ orders are equally likely:
>
> $$
> P(X_1 < X_2 < X_3) = \frac{1}{3!} = \frac16
> $$

> [!NOTE]
>
> **Q. Let $\boldsymbol{\{N_t\}_{t \ge 0}}$ be a Poisson process with rate 3.** *(Fall 2022 final, Fall 2024 final)*
>
> **(a) Calculate $\boldsymbol{P(N_4 = 3)}$.**
>
> Since $N_4 \sim \text{Poisson}(3 \cdot 4) = \text{Poisson}(12)$,
>
> $$
> P(N_4 = 3) = e^{-12}\frac{12^3}{3!} = e^{-12}\frac{1728}{6} = 288e^{-12} \approx 0.00177
> $$
>
> **(b) Calculate $\boldsymbol{P(N_4 = 3, N_6 = 6, N_{10} = 12)}$.**
>
> Split into the disjoint windows $(0, 4]$, $(4, 6]$, $(6, 10]$, whose counts are independent $\text{Poisson}(12)$, $\text{Poisson}(6)$, $\text{Poisson}(12)$:
>
> $$
> \begin{aligned}
> &P(N_4 = 3, N_6 = 6, N_{10} = 12)\\
> &= P(N_4 = 3, N_6 - N_4 = 3, N_{10} - N_6 = 6)\\
> &= P(N_4 = 3)\,P(N_6 - N_4 = 3)\,P(N_{10} - N_6 = 6) && \text{independent increments}\\
> &= e^{-12}\frac{12^3}{3!} \cdot e^{-6}\frac{6^3}{3!} \cdot e^{-12}\frac{12^6}{6!}\\
> &= \frac{12^9 \cdot 6^3}{3!\,3!\,6!}e^{-30} = \frac{12^9 \cdot 216}{25920}e^{-30}\\
> &= \frac{12^9}{120}e^{-30} = \frac{12^8}{10}e^{-30} \approx 4.0 \times 10^{-6}
> \end{aligned}
> $$
>
> **Trap**:
>
> - (b)–(d) need the split into independent increments
> - Bayes' rule alone got 0
>
> **(c) Calculate $\boldsymbol{P(N_6 = 6 \mid N_4 = 3)}$.**
>
> Since $N_6 - N_4 \sim \text{Poisson}(6)$ is independent of $N_4$,
>
> $$
> \begin{aligned}
> P(N_6 = 6 \mid N_4 = 3) &= P(N_6 - N_4 = 3 \mid N_4 = 3)\\
> &= P(N_6 - N_4 = 3) && \text{independent increments}\\
> &= e^{-6}\frac{6^3}{3!} = e^{-6}\frac{216}{6} = 36e^{-6} \approx 0.0892
> \end{aligned}
> $$
>
> **(d) Calculate $\boldsymbol{P(N_6 = 6 \mid N_{10} = 12)}$.**
>
> Since $N_6 \sim \text{Poisson}(18)$ and $N_{10} - N_6 \sim \text{Poisson}(12)$ are independent, and $N_{10} \sim \text{Poisson}(30)$,
>
> $$
> \begin{aligned}
> P(N_6 = 6 \mid N_{10} = 12) &= \frac{P(N_6 = 6, \ N_{10} - N_6 = 6)}{P(N_{10} = 12)} && \text{definition}\\
> &= \frac{P(N_6 = 6)\,P(N_{10} - N_6 = 6)}{P(N_{10} = 12)} && \text{independent increments}\\
> &= \frac{e^{-18}18^6}{6!} \cdot \frac{e^{-12}12^6}{6!} \cdot \frac{12!}{e^{-30}30^{12}} && \text{Poisson pmfs}\\
> &= \binom{12}{6}\left(\frac35\right)^6\left(\frac25\right)^6\\
> &= 924\left(\frac{6}{25}\right)^6 \approx 0.1766
> \end{aligned}
> $$
>
> **(e) Determine $\boldsymbol{E[N_{10} \mid N_6]}$ and $\boldsymbol{E[N_{10} \mid N_4, N_6]}$.**
>
> Since $N_{10} - N_6 \sim \text{Poisson}(12)$ is independent of $(N_4, N_6)$,
>
> $$
> \begin{aligned}
> E[N_{10} \mid N_6] &= N_6 + 3(10 - 6) = N_6 + 12 && \text{fresh start}\\
> E[N_{10} \mid N_4, N_6] &= E[N_6 + (N_{10} - N_6) \mid N_4, N_6]\\
> &= N_6 + E[N_{10} - N_6] = N_6 + 12 && \text{independent increments}
> \end{aligned}
> $$
>
> **(f) Show that conditional on $\boldsymbol{N_{10} = n}$, $\boldsymbol{N_6}$ has the binomial distribution $\boldsymbol{\textbf{Bino}(n, \frac35)}$. Determine $\boldsymbol{E[N_6 \mid N_{10}]}$.**
>
> Since $N_6 \sim \text{Poisson}(18)$ and $N_{10} - N_6 \sim \text{Poisson}(12)$ are independent,
>
> $$
> \begin{aligned}
> P(N_6 = x \mid N_{10} = n) &= \frac{P(N_6 = x)\,P(N_{10} - N_6 = n - x)}{P(N_{10} = n)} && \text{independent increments}\\
> &= \frac{e^{-18}18^x}{x!} \cdot \frac{e^{-12}12^{n-x}}{(n-x)!} \cdot \frac{n!}{e^{-30}30^n} && \text{three pmfs}\\
> &= \frac{n!}{x!\,(n-x)!}\cdot\frac{18^x\,12^{n-x}}{30^x\,30^{n-x}} && e^{-30} \text{ cancels}\\
> &= \binom{n}{x}\left(\frac35\right)^x\left(\frac25\right)^{n-x}, \quad 0 \le x \le n
> \end{aligned}
> $$
>
> This is the $\text{Bino}(n, \frac35)$ pmf, with mean $\frac35n$:
>
> $$
> E[N_6 \mid N_{10} = n] = \frac35n \implies E[N_6 \mid N_{10}] = \frac35N_{10}
> $$

> [!NOTE]
>
> **Q. An insurance company has two insurance portfolios, namely $\boldsymbol{A}$ and $\boldsymbol{B}$.**
>
> **Claims in portfolio $\boldsymbol{A}$ occur in accordance with a Poisson process with mean 3 per year. Claims in portfolio $\boldsymbol{B}$ occur in accordance with a Poisson process with mean 5 per year.**
>
> **The two processes are independent.** *(Fall 2022 final, Fall 2023 final, Fall 2024 final, Quiz 3 Monday)*
>
> **(a) Calculate the probability that the 3rd claim in portfolio $\boldsymbol{A}$ occurs before the 3rd claim in portfolio $\boldsymbol{B}$ in a certain year.**
>
> By superposition, each merged claim is from $A$ w.p. $p = \frac{3}{3 + 5} = \frac38$, and the 3rd $A$ claim comes first iff at least 3 of the first $3 + 3 - 1 = 5$ claims are from $A$:
>
> $$
> \begin{aligned}
> P(S^A_3 < S^B_3) &= \sum_{k=3}^{5}\binom5k\left(\frac38\right)^k\left(\frac58\right)^{5-k}\\
> &= \frac{10 \cdot 3^3 \cdot 5^2 + 5 \cdot 3^4 \cdot 5 + 3^5}{8^5}\\
> &= \frac{6750 + 2025 + 243}{32768} = \frac{9018}{32768} = \frac{4509}{16384} \approx 0.2752
> \end{aligned}
> $$
>
> **Trap**:
>
> - $p = \frac38$ for $A$, not $\frac35$ or the swapped $\frac58$, else at most 3 of 5
> - $k = 3, 4, 5$, not $k = 3$ alone, else at most 3 of 5
> - "in a certain year" sets no deadline
> - answers with $e$ got at most 2 of 5
>
> **(b) Given that exactly eight claims had occurred in the first year, find the expected arrival time of the first claim.**
>
> By superposition, all claims form a Poisson process of rate $3 + 5 = 8$. Given $N(1) = 8$, the arrival times are the order statistics of 8 i.i.d. $U_i \sim \text{Unif}(0, 1)$, so $S_1$ is their minimum $U_{(1)}$:
>
> $$
> \begin{aligned}
> P(U_{(1)} > t) &= P(U_1 > t, \dots, U_8 > t) = (1 - t)^8, \quad 0 < t < 1 && \text{independence}\\
> E[S_1 \mid N(1) = 8] &= \int_0^1 P(U_{(1)} > t)\,dt && E[Y] = \int_0^\infty P(Y > t)\,dt\\
> &= \int_0^1 (1 - t)^8\,dt = \Big[-\frac{(1 - t)^9}{9}\Big]_0^1 = \frac19
> \end{aligned}
> $$
>
> **Trap**:
>
> - $S_1 \sim \text{Expo}(8)$, mean $\frac18$, ignores $N(1) = 8$ and got 0
> - $(1 - t)^7$ got 3 of 5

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

## Fall 2022 Makeup Final

> [!NOTE]
>
> **Q. Assume that certain events (say, power surges) occur at a Poisson process with rate 3 per hour. A special protective unit has been designed to prevent damage of the system (say, a computer) that may be caused by those events.**
>
> **However, that protective unit now has to be removed from the system for 10 minutes for service.** *(Quiz 3 Tuesday, Fall 2022 makeup final)*
>
> Let $N(t)$ count the events in $t$ hours, so $N(t) \sim \text{Poisson}(3t)$ and 10 minutes give $N(\frac16) \sim \text{Poisson}(\frac12)$.
>
> **(a) Determine the probability that more than two events occur in the service period.**
>
> $$
> \begin{aligned}
> P\big(N(\tfrac16) > 2\big) &= 1 - \sum_{k=0}^{2}\frac{e^{-1/2}}{2^k\,k!} && \text{Poisson pmf}\\
> &= 1 - e^{-1/2}\Big(1 + \frac12 + \frac18\Big) = 1 - \frac{13}{8}e^{-1/2} \approx 0.0144
> \end{aligned}
> $$
>
> **(b) Assume that a crash will happen whenever there are two events occurring within 5 minutes of each other. Determine the probability that the system will crash.**
>
> $$
> \begin{aligned}
> P(\text{crash}) &= \sum_{n=0}^{\infty}P\big(\text{crash} \mid N(\tfrac16) = n\big)\,P\big(N(\tfrac16) = n\big) && \text{total probability}
> \end{aligned}
> $$
>
> Inside, fix $N(\frac16) = n$:
>
> - $n \le 1$: no two events, no crash
> - $n = 2$: the two times are the order statistics of two i.i.d. $\text{Unif}(0, \frac16)$
>   - as fractions of the window, $U_1, U_2$ are i.i.d. $\text{Unif}(0, 1)$
>   - the crash needs $\lvert U_1 - U_2\rvert < \frac12$
>   - $\lvert U_1 - U_2\rvert \ge \frac12$ is two corner triangles of the unit square with legs $\frac12$, each of area $\frac18$
> - $n \ge 3$: the two gaps between the first three events add up to less than 10 minutes
>   - so one gap is under 5 minutes: a crash
>
> $$
> P\big(\text{crash} \mid N(\tfrac16) = n\big) = \begin{cases}0, & n \le 1\\ 1 - 2 \cdot \frac18 = \frac34, & n = 2\\ 1, & n \ge 3\end{cases}
> $$
>
> Substituting the cases, with $P(N(\frac16) \ge 3)$ from (a):
>
> $$
> \begin{aligned}
> P(\text{crash}) &= \frac34\,P\big(N(\tfrac16) = 2\big) + P\big(N(\tfrac16) \ge 3\big)\\
> &= \frac34 \cdot \frac18e^{-1/2} + 1 - \frac{13}{8}e^{-1/2} && \text{Poisson pmf}\\
> &= 1 - \frac{49}{32}e^{-1/2} \approx 0.0712
> \end{aligned}
> $$
>
> **(c) The unit is out of service, and the time $\boldsymbol{D}$ until it resumes its service is exponential with rate 6 per hour, independent of the events. What is the probability that two events occur before the unit resumes its service?** *(Fall 2022 makeup final, statement reconstructed from its solution)*
>
> Let $T_1$, $T_2$ be the first two interarrival times, i.i.d. $\text{Expo}(3)$. Two events come first iff $T_1 < D$ and then $T_2 < D - T_1$. Given $T_1 < D$, the **strong memoryless property** at $T = T_1$, independent of $D$, restarts $D - T_1$ as an $\text{Expo}(6)$, independent of $T_2$:
>
> $$
> \begin{aligned}
> P(T_1 + T_2 < D) &= P(T_1 < D)\,P(T_2 < D - T_1 \mid T_1 < D) && \text{multiplication rule}\\
> &= P(T_1 < D)\,P(T_2 < D) && \text{strong memoryless}\\
> &= \frac{3}{3 + 6} \cdot \frac{3}{3 + 6} = \frac19 && \text{race, twice}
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

## Fall 2023 Final

> [!NOTE]
>
> **Q. An insurance company has two insurance portfolios, namely $\boldsymbol{A}$ and $\boldsymbol{B}$.**
>
> **Claims in portfolio $\boldsymbol{A}$ occur in accordance with a Poisson process with mean 3 per year. Claims in portfolio $\boldsymbol{B}$ occur in accordance with a Poisson process with mean 5 per year.**
>
> **The two processes are independent.** *(Fall 2022 final, Fall 2023 final, Fall 2024 final, Quiz 3 Monday)*
>
> **(a) Calculate the probability that the 3rd claim in portfolio $\boldsymbol{A}$ occurs before the 3rd claim in portfolio $\boldsymbol{B}$ in a certain year.**
>
> By superposition, each merged claim is from $A$ w.p. $p = \frac{3}{3 + 5} = \frac38$, and the 3rd $A$ claim comes first iff at least 3 of the first $3 + 3 - 1 = 5$ claims are from $A$:
>
> $$
> \begin{aligned}
> P(S^A_3 < S^B_3) &= \sum_{k=3}^{5}\binom5k\left(\frac38\right)^k\left(\frac58\right)^{5-k}\\
> &= \frac{10 \cdot 3^3 \cdot 5^2 + 5 \cdot 3^4 \cdot 5 + 3^5}{8^5}\\
> &= \frac{6750 + 2025 + 243}{32768} = \frac{9018}{32768} = \frac{4509}{16384} \approx 0.2752
> \end{aligned}
> $$
>
> **Trap**:
>
> - $p = \frac38$ for $A$, not $\frac35$ or the swapped $\frac58$, else at most 3 of 5
> - $k = 3, 4, 5$, not $k = 3$ alone, else at most 3 of 5
> - "in a certain year" sets no deadline
> - answers with $e$ got at most 2 of 5
>
> **(b) Given that exactly eight claims had occurred in the first year, find the expected arrival time of the first claim.**
>
> By superposition, all claims form a Poisson process of rate $3 + 5 = 8$. Given $N(1) = 8$, the arrival times are the order statistics of 8 i.i.d. $U_i \sim \text{Unif}(0, 1)$, so $S_1$ is their minimum $U_{(1)}$:
>
> $$
> \begin{aligned}
> P(U_{(1)} > t) &= P(U_1 > t, \dots, U_8 > t) = (1 - t)^8, \quad 0 < t < 1 && \text{independence}\\
> E[S_1 \mid N(1) = 8] &= \int_0^1 P(U_{(1)} > t)\,dt && E[Y] = \int_0^\infty P(Y > t)\,dt\\
> &= \int_0^1 (1 - t)^8\,dt = \Big[-\frac{(1 - t)^9}{9}\Big]_0^1 = \frac19
> \end{aligned}
> $$
>
> **Trap**:
>
> - $S_1 \sim \text{Expo}(8)$, mean $\frac18$, ignores $N(1) = 8$ and got 0
> - $(1 - t)^7$ got 3 of 5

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

## Fall 2024 Final (selected)

> [!NOTE]
>
> **Q. An insurance company has two insurance portfolios, namely $\boldsymbol{A}$ and $\boldsymbol{B}$.**
>
> **Claims in portfolio $\boldsymbol{A}$ occur in accordance with a Poisson process with mean 3 per year. Claims in portfolio $\boldsymbol{B}$ occur in accordance with a Poisson process with mean 5 per year.**
>
> **The two processes are independent.** *(Fall 2022 final, Fall 2023 final, Fall 2024 final, Quiz 3 Monday)*
>
> **(a) Calculate the probability that the 3rd claim in portfolio $\boldsymbol{A}$ occurs before the 3rd claim in portfolio $\boldsymbol{B}$ in a certain year.**
>
> By superposition, each merged claim is from $A$ w.p. $p = \frac{3}{3 + 5} = \frac38$, and the 3rd $A$ claim comes first iff at least 3 of the first $3 + 3 - 1 = 5$ claims are from $A$:
>
> $$
> \begin{aligned}
> P(S^A_3 < S^B_3) &= \sum_{k=3}^{5}\binom5k\left(\frac38\right)^k\left(\frac58\right)^{5-k}\\
> &= \frac{10 \cdot 3^3 \cdot 5^2 + 5 \cdot 3^4 \cdot 5 + 3^5}{8^5}\\
> &= \frac{6750 + 2025 + 243}{32768} = \frac{9018}{32768} = \frac{4509}{16384} \approx 0.2752
> \end{aligned}
> $$
>
> **Trap**:
>
> - $p = \frac38$ for $A$, not $\frac35$ or the swapped $\frac58$, else at most 3 of 5
> - $k = 3, 4, 5$, not $k = 3$ alone, else at most 3 of 5
> - "in a certain year" sets no deadline
> - answers with $e$ got at most 2 of 5
>
> **(b) Given that exactly eight claims had occurred in the first year, find the expected arrival time of the first claim.**
>
> By superposition, all claims form a Poisson process of rate $3 + 5 = 8$. Given $N(1) = 8$, the arrival times are the order statistics of 8 i.i.d. $U_i \sim \text{Unif}(0, 1)$, so $S_1$ is their minimum $U_{(1)}$:
>
> $$
> \begin{aligned}
> P(U_{(1)} > t) &= P(U_1 > t, \dots, U_8 > t) = (1 - t)^8, \quad 0 < t < 1 && \text{independence}\\
> E[S_1 \mid N(1) = 8] &= \int_0^1 P(U_{(1)} > t)\,dt && E[Y] = \int_0^\infty P(Y > t)\,dt\\
> &= \int_0^1 (1 - t)^8\,dt = \Big[-\frac{(1 - t)^9}{9}\Big]_0^1 = \frac19
> \end{aligned}
> $$
>
> **Trap**:
>
> - $S_1 \sim \text{Expo}(8)$, mean $\frac18$, ignores $N(1) = 8$ and got 0
> - $(1 - t)^7$ got 3 of 5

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
> **Q. Let $\boldsymbol{\{M(t), t \ge 0\}}$ be a counting process with inter-arrival times of events independent and identically distributed as uniform from 0 to 1. Does the process $\boldsymbol{\{M(t), t \ge 0\}}$ have independent and stationary increment property? Give your reasons.** *(Fall 2024 final)*
>
> ❌ for both: the interarrival times are not memoryless.
>
> The two definitions, for all $s < t$ and all counts $i$, $j$:
>
> $$
> \begin{aligned}
> \text{independent: } & P(M(s) = i, \ M(t) - M(s) = j)\\
> &= P(M(s) = i)\,P(M(t) - M(s) = j)\\
> \text{stationary: } & P(M(t) - M(s) = j) = P(M(t - s) = j)
> \end{aligned}
> $$
>
> Plug in the times $0, 0.5, 1$ and the count $0$, with $T_1 \sim \text{Unif}(0, 1)$ the first interarrival time:
>
> $$
> \begin{aligned}
> P(M(0.5) = 0) &= P(T_1 > 0.5) = \tfrac12\\
> q = P(M(1) - M(0.5) = 0) &= P(T_1 \le 0.5)\,P(M(1) - M(0.5) = 0 \mid T_1 \le 0.5)
> \end{aligned}
> $$
>
> $T_1 > 0.5$ puts an event in $(0.5, 1]$, and after $T_1 \le 0.5$ the next event may or may not fall there, so $0 < q < \frac12$.
>
> Both definitions fail:
>
> $$
> \begin{aligned}
> \text{independent: } & P(M(0.5) = 0, \ M(1) - M(0.5) = 0) = P(M(1) = 0)\\
> &= P(T_1 > 1) = 0 \ne \tfrac12 \cdot q\\
> \text{stationary: } & P(M(1) - M(0.5) = 0) = q < \tfrac12 = P(M(0.5) = 0)
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. Let $\boldsymbol{\{N_t\}_{t \ge 0}}$ be a Poisson process with rate 3.** *(Fall 2022 final, Fall 2024 final)*
>
> **(a) Calculate $\boldsymbol{P(N_4 = 3)}$.**
>
> Since $N_4 \sim \text{Poisson}(3 \cdot 4) = \text{Poisson}(12)$,
>
> $$
> P(N_4 = 3) = e^{-12}\frac{12^3}{3!} = e^{-12}\frac{1728}{6} = 288e^{-12} \approx 0.00177
> $$
>
> **(b) Calculate $\boldsymbol{P(N_4 = 3, N_6 = 6, N_{10} = 12)}$.**
>
> Split into the disjoint windows $(0, 4]$, $(4, 6]$, $(6, 10]$, whose counts are independent $\text{Poisson}(12)$, $\text{Poisson}(6)$, $\text{Poisson}(12)$:
>
> $$
> \begin{aligned}
> &P(N_4 = 3, N_6 = 6, N_{10} = 12)\\
> &= P(N_4 = 3, N_6 - N_4 = 3, N_{10} - N_6 = 6)\\
> &= P(N_4 = 3)\,P(N_6 - N_4 = 3)\,P(N_{10} - N_6 = 6) && \text{independent increments}\\
> &= e^{-12}\frac{12^3}{3!} \cdot e^{-6}\frac{6^3}{3!} \cdot e^{-12}\frac{12^6}{6!}\\
> &= \frac{12^9 \cdot 6^3}{3!\,3!\,6!}e^{-30} = \frac{12^9 \cdot 216}{25920}e^{-30}\\
> &= \frac{12^9}{120}e^{-30} = \frac{12^8}{10}e^{-30} \approx 4.0 \times 10^{-6}
> \end{aligned}
> $$
>
> **Trap**:
>
> - (b)–(d) need the split into independent increments
> - Bayes' rule alone got 0
>
> **(c) Calculate $\boldsymbol{P(N_6 = 6 \mid N_4 = 3)}$.**
>
> Since $N_6 - N_4 \sim \text{Poisson}(6)$ is independent of $N_4$,
>
> $$
> \begin{aligned}
> P(N_6 = 6 \mid N_4 = 3) &= P(N_6 - N_4 = 3 \mid N_4 = 3)\\
> &= P(N_6 - N_4 = 3) && \text{independent increments}\\
> &= e^{-6}\frac{6^3}{3!} = e^{-6}\frac{216}{6} = 36e^{-6} \approx 0.0892
> \end{aligned}
> $$
>
> **(d) Calculate $\boldsymbol{P(N_6 = 6 \mid N_{10} = 12)}$.**
>
> Since $N_6 \sim \text{Poisson}(18)$ and $N_{10} - N_6 \sim \text{Poisson}(12)$ are independent, and $N_{10} \sim \text{Poisson}(30)$,
>
> $$
> \begin{aligned}
> P(N_6 = 6 \mid N_{10} = 12) &= \frac{P(N_6 = 6, \ N_{10} - N_6 = 6)}{P(N_{10} = 12)} && \text{definition}\\
> &= \frac{P(N_6 = 6)\,P(N_{10} - N_6 = 6)}{P(N_{10} = 12)} && \text{independent increments}\\
> &= \frac{e^{-18}18^6}{6!} \cdot \frac{e^{-12}12^6}{6!} \cdot \frac{12!}{e^{-30}30^{12}} && \text{Poisson pmfs}\\
> &= \binom{12}{6}\left(\frac35\right)^6\left(\frac25\right)^6\\
> &= 924\left(\frac{6}{25}\right)^6 \approx 0.1766
> \end{aligned}
> $$
>
> **(e) Determine $\boldsymbol{E[N_{10} \mid N_6]}$ and $\boldsymbol{E[N_{10} \mid N_4, N_6]}$.**
>
> Since $N_{10} - N_6 \sim \text{Poisson}(12)$ is independent of $(N_4, N_6)$,
>
> $$
> \begin{aligned}
> E[N_{10} \mid N_6] &= N_6 + 3(10 - 6) = N_6 + 12 && \text{fresh start}\\
> E[N_{10} \mid N_4, N_6] &= E[N_6 + (N_{10} - N_6) \mid N_4, N_6]\\
> &= N_6 + E[N_{10} - N_6] = N_6 + 12 && \text{independent increments}
> \end{aligned}
> $$
>
> **(f) Show that conditional on $\boldsymbol{N_{10} = n}$, $\boldsymbol{N_6}$ has the binomial distribution $\boldsymbol{\textbf{Bino}(n, \frac35)}$. Determine $\boldsymbol{E[N_6 \mid N_{10}]}$.**
>
> Since $N_6 \sim \text{Poisson}(18)$ and $N_{10} - N_6 \sim \text{Poisson}(12)$ are independent,
>
> $$
> \begin{aligned}
> P(N_6 = x \mid N_{10} = n) &= \frac{P(N_6 = x)\,P(N_{10} - N_6 = n - x)}{P(N_{10} = n)} && \text{independent increments}\\
> &= \frac{e^{-18}18^x}{x!} \cdot \frac{e^{-12}12^{n-x}}{(n-x)!} \cdot \frac{n!}{e^{-30}30^n} && \text{three pmfs}\\
> &= \frac{n!}{x!\,(n-x)!}\cdot\frac{18^x\,12^{n-x}}{30^x\,30^{n-x}} && e^{-30} \text{ cancels}\\
> &= \binom{n}{x}\left(\frac35\right)^x\left(\frac25\right)^{n-x}, \quad 0 \le x \le n
> \end{aligned}
> $$
>
> This is the $\text{Bino}(n, \frac35)$ pmf, with mean $\frac35n$:
>
> $$
> E[N_6 \mid N_{10} = n] = \frac35n \implies E[N_6 \mid N_{10}] = \frac35N_{10}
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
> <img src="../lec/assets/chap4-fall2024.svg" alt="rate diagram" />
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
> **Q. The election of the mayor of a city is held from 9:00am to 11:00am on Sunday.**
>
> **Voters arrive to the election center according to a Poisson process with rate 10 per minute.**
>
> **At the moment arriving to the center, each voter independently casts a valid vote for candidates C, J, W with respective probabilities 0.5, 0.35, 0.1. There is a chance of 0.05 that the voter casts a blank or spoilt vote.** *(Fall 2025 final)*
>
> By thinning, the votes for C, J, W and the blank votes form independent Poisson processes $N_C$, $N_J$, $N_W$, $N_B$ of rates $10 \times 0.5 = 5$, $3.5$, $1$ and $0.5$ per minute.
>
> **(a) Determine the probability that there are more than four voters casting blank or spoilt votes from 9:00am to 9:15am.**
>
> Since $N_B(15) \sim \text{Poisson}(0.5 \cdot 15) = \text{Poisson}(7.5)$,
>
> $$
> \begin{aligned}
> P(N_B(15) > 4) &= 1 - P(N_B(15) \le 4) = 1 - \sum_{k=0}^{4}e^{-7.5}\frac{7.5^k}{k!}\\
> &= 1 - e^{-7.5}\left(1 + 7.5 + \frac{7.5^2}{2!} + \frac{7.5^3}{3!} + \frac{7.5^4}{4!}\right)\\
> &= 1 - e^{-7.5}(1 + 7.5 + 28.125 + 70.3125 + 131.8359)\\
> &= 1 - 238.7734\,e^{-7.5} = 1 - 0.1321 = 0.8679
> \end{aligned}
> $$
>
> **(b) Determine the probability that candidate C receives more votes than the sum of the other two candidates at the end of the election and give a numerical value using normal approximation.**
>
> Let $D = N_J(120) + N_W(120) - N_C(120)$. Since its terms are independent Poisson with means 420, 120 and 600, each with variance equal to its mean,
>
> $$
> \begin{aligned}
> E[D] &= 420 + 120 - 600 = -60\\
> \mathrm{Var}(D) &= 420 + 120 + 600 = 1140 && \mathrm{Var}(-N_C) = \mathrm{Var}(N_C)
> \end{aligned}
> $$
>
> Approximating $D$ by $\text{N}(-60, 1140)$,
>
> $$
> \begin{aligned}
> &P(N_C(120) > N_J(120) + N_W(120))\\
> &= P(D < 0)\\
> &\approx \Phi\left(\frac{0 - (-60)}{\sqrt{1140}}\right) && \text{standardize}\\
> &= \Phi\left(\frac{60}{33.76}\right) = \Phi(1.78)\\
> &= 0.9625 && \text{table}
> \end{aligned}
> $$
>
> **(c) Determine the probability that the third vote of candidate J appears before the second vote of candidate W.**
>
> By superposition, each vote of the merged J and W stream is J w.p. $p = \frac{3.5}{3.5 + 1} = \frac79$, and the third J vote comes first iff at least 3 of the first $3 + 2 - 1 = 4$ votes are J:
>
> $$
> \begin{aligned}
> P(S^J_3 < S^W_2) &= \sum_{k=3}^{4}\binom4k\left(\frac79\right)^k\left(\frac29\right)^{4-k}\\
> &= \frac{4 \cdot 7^3 \cdot 2 + 7^4}{9^4}\\
> &= \frac{2744 + 2401}{6561} = \frac{5145}{6561} = \frac{1715}{2187} \approx 0.7842
> \end{aligned}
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
> <img src="../lec/assets/chap4-fall2025.svg" alt="rate diagram" />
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

## Quiz 3, Monday

> [!NOTE]
>
> **Q. Two types of consultations occur at a teacher's office according to two independent Poisson processes:**
>
> - **type L consultations (questions on lectures) arrive at rate $\boldsymbol{\lambda = 3}$ per week and**
> - **type A consultations (questions on assignments) at rate $\boldsymbol{\mu = 1}$ per week.**
>
> **What is the probability that the time interval between two consecutive L consultations is larger than $\boldsymbol{t}$?** *(Quiz 3 Monday)*
>
> The time between two consecutive L consultations is an interarrival time $T$ of the L process, so $T \sim \text{Expo}(\lambda)$:
>
> $$
> P(T > t) = e^{-\lambda t} = e^{-3t}, \quad t \ge 0
> $$
>
> The A process is independent of the L process, so $\mu$ plays no role.

> [!NOTE]
>
> **Q. An insurance company has two insurance portfolios, namely $\boldsymbol{A}$ and $\boldsymbol{B}$.**
>
> **Claims in portfolio $\boldsymbol{A}$ occur in accordance with a Poisson process with mean 3 per year. Claims in portfolio $\boldsymbol{B}$ occur in accordance with a Poisson process with mean 5 per year.**
>
> **The two processes are independent.** *(Fall 2022 final, Fall 2023 final, Fall 2024 final, Quiz 3 Monday)*
>
> **(a) Calculate the probability that the 3rd claim in portfolio $\boldsymbol{A}$ occurs before the 3rd claim in portfolio $\boldsymbol{B}$ in a certain year.**
>
> By superposition, each merged claim is from $A$ w.p. $p = \frac{3}{3 + 5} = \frac38$, and the 3rd $A$ claim comes first iff at least 3 of the first $3 + 3 - 1 = 5$ claims are from $A$:
>
> $$
> \begin{aligned}
> P(S^A_3 < S^B_3) &= \sum_{k=3}^{5}\binom5k\left(\frac38\right)^k\left(\frac58\right)^{5-k}\\
> &= \frac{10 \cdot 3^3 \cdot 5^2 + 5 \cdot 3^4 \cdot 5 + 3^5}{8^5}\\
> &= \frac{6750 + 2025 + 243}{32768} = \frac{9018}{32768} = \frac{4509}{16384} \approx 0.2752
> \end{aligned}
> $$
>
> **Trap**:
>
> - $p = \frac38$ for $A$, not $\frac35$ or the swapped $\frac58$, else at most 3 of 5
> - $k = 3, 4, 5$, not $k = 3$ alone, else at most 3 of 5
> - "in a certain year" sets no deadline
> - answers with $e$ got at most 2 of 5
>
> **(b) Given that exactly eight claims had occurred in the first year, find the expected arrival time of the first claim.**
>
> By superposition, all claims form a Poisson process of rate $3 + 5 = 8$. Given $N(1) = 8$, the arrival times are the order statistics of 8 i.i.d. $U_i \sim \text{Unif}(0, 1)$, so $S_1$ is their minimum $U_{(1)}$:
>
> $$
> \begin{aligned}
> P(U_{(1)} > t) &= P(U_1 > t, \dots, U_8 > t) = (1 - t)^8, \quad 0 < t < 1 && \text{independence}\\
> E[S_1 \mid N(1) = 8] &= \int_0^1 P(U_{(1)} > t)\,dt && E[Y] = \int_0^\infty P(Y > t)\,dt\\
> &= \int_0^1 (1 - t)^8\,dt = \Big[-\frac{(1 - t)^9}{9}\Big]_0^1 = \frac19
> \end{aligned}
> $$
>
> **Trap**:
>
> - $S_1 \sim \text{Expo}(8)$, mean $\frac18$, ignores $N(1) = 8$ and got 0
> - $(1 - t)^7$ got 3 of 5

> [!NOTE]
>
> **Q. Some components of a two-component system fail after receiving a shock. Shocks of three types arrive independently and in accordance with Poisson processes.**
>
> **Shocks of the first type arrive at a Poisson rate $\boldsymbol{\lambda_1}$ and cause the first component to fail. Those of the second type arrive at a Poisson rate $\boldsymbol{\lambda_2}$ and cause the second component to fail. The third type of shock arrives at a Poisson rate $\boldsymbol{\lambda_3}$ and causes both components to fail.**
>
> **Let $\boldsymbol{X_1}$ and $\boldsymbol{X_2}$ denote the survival times for the two components.** *(Quiz 3 Monday)*
>
> Let $T_i \sim \text{Expo}(\lambda_i)$ be the time of the first type-$i$ shock, $T_1, T_2, T_3$ independent, so that $X_1 = \min(T_1, T_3)$ and $X_2 = \min(T_2, T_3)$.
>
> **(a) Show that the joint survival distribution of $\boldsymbol{X_1}$ and $\boldsymbol{X_2}$ is given by $\boldsymbol{P(X_1 > s, X_2 > t) = \exp(-\lambda_1s - \lambda_2t - \lambda_3\max(s, t))}$.**
>
> $$
> \begin{aligned}
> P(X_1 > s, X_2 > t) &= P(T_1 > s, T_3 > s, T_2 > t, T_3 > t)\\
> &= P(T_1 > s, \ T_2 > t, \ T_3 > \max(s, t))\\
> &= e^{-\lambda_1s}e^{-\lambda_2t}e^{-\lambda_3\max(s, t)} && \text{independence}
> \end{aligned}
> $$
>
> **(b) Find the marginal distributions of $\boldsymbol{X_1}$ and $\boldsymbol{X_2}$ using two different methods: method 1 by using (a) and method 2 by using the definition of the variables $\boldsymbol{X_1}$ and $\boldsymbol{X_2}$.**
>
> **Method 1**: by (a), set the other argument to 0:
>
> $$
> \begin{aligned}
> P(X_1 > s) &= P(X_1 > s, X_2 > 0) = e^{-(\lambda_1 + \lambda_3)s} && \max(s, 0) = s\\
> P(X_2 > t) &= P(X_1 > 0, X_2 > t) = e^{-(\lambda_2 + \lambda_3)t} && \max(0, t) = t\\
> \implies X_1 &\sim \text{Expo}(\lambda_1 + \lambda_3), \quad X_2 \sim \text{Expo}(\lambda_2 + \lambda_3)
> \end{aligned}
> $$
>
> **Method 2**: by definition, each is a minimum of independent exponentials:
>
> $$
> X_1 = \min(T_1, T_3) \sim \text{Expo}(\lambda_1 + \lambda_3), \qquad X_2 = \min(T_2, T_3) \sim \text{Expo}(\lambda_2 + \lambda_3)
> $$
>
> **(c) The system breaks if one of the components fails. In this case, find the probability that the failure is due to a shock of type $\boldsymbol{i}$, $\boldsymbol{i = 1, 2, 3}$.**
>
> The system breaks at the first shock of any type, $\min(X_1, X_2) = \min_{1 \le j \le 3}T_j$, and the failure is due to type $i$ iff $T_i$ is that minimum (ties have probability 0):
>
> $$
> P(T_i = \min_{1 \le j \le 3}T_j) = \frac{\lambda_i}{\lambda_1 + \lambda_2 + \lambda_3}
> $$

## Quiz 3, Tuesday

> [!NOTE]
>
> **Q. Customers arrive at an automatic teller machine according to a Poisson process with rate 10 per hour. The amount of money withdrawn by each customer is independently distributed with mean \$300 and standard deviation \$400. (A negative withdrawal represents a deposit.)**
>
> **Determine the mean and variance of the daily withdrawal.** *(Quiz 3 Tuesday)*
>
> A day is 24 hours: the total $X(24) = \sum_{i=1}^{N(24)}Y_i$ is compound Poisson with $\lambda t = 10 \cdot 24 = 240$:
>
> $$
> \begin{aligned}
> E[Y^2] &= \mathrm{Var}(Y) + (E[Y])^2 = 400^2 + 300^2 = 250000\\
> E[X(24)] &= \lambda t\,E[Y] = 240 \cdot 300 = 72000\\
> \mathrm{Var}(X(24)) &= \lambda t\,E[Y^2] = 240 \cdot 250000 = 6 \times 10^7
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. Assume that certain events (say, power surges) occur at a Poisson process with rate 3 per hour. A special protective unit has been designed to prevent damage of the system (say, a computer) that may be caused by those events.**
>
> **However, that protective unit now has to be removed from the system for 10 minutes for service.** *(Quiz 3 Tuesday, Fall 2022 makeup final)*
>
> Let $N(t)$ count the events in $t$ hours, so $N(t) \sim \text{Poisson}(3t)$ and 10 minutes give $N(\frac16) \sim \text{Poisson}(\frac12)$.
>
> **(a) Determine the probability that more than two events occur in the service period.**
>
> $$
> \begin{aligned}
> P\big(N(\tfrac16) > 2\big) &= 1 - \sum_{k=0}^{2}\frac{e^{-1/2}}{2^k\,k!} && \text{Poisson pmf}\\
> &= 1 - e^{-1/2}\Big(1 + \frac12 + \frac18\Big) = 1 - \frac{13}{8}e^{-1/2} \approx 0.0144
> \end{aligned}
> $$
>
> **(b) Assume that a crash will happen whenever there are two events occurring within 5 minutes of each other. Determine the probability that the system will crash.**
>$$
> \begin{aligned}
> P(\text{crash}) &= \sum_{n=0}^{\infty}P\big(\text{crash} \mid N(\tfrac16) = n\big)\,P\big(N(\tfrac16) = n\big) && \text{total probability}
> \end{aligned}
> $$
> 
>Inside, fix $N(\frac16) = n$:
> 
>- $n \le 1$: no two events, no crash
> - $n = 2$: the two times are the order statistics of two i.i.d. $\text{Unif}(0, \frac16)$
>   - as fractions of the window, $U_1, U_2$ are i.i.d. $\text{Unif}(0, 1)$
>   - the crash needs $\lvert U_1 - U_2\rvert < \frac12$
>   - $\lvert U_1 - U_2\rvert \ge \frac12$ is two corner triangles of the unit square with legs $\frac12$, each of area $\frac18$
> - $n \ge 3$: the two gaps between the first three events add up to less than 10 minutes
>   - so one gap is under 5 minutes: a crash
> 
>$$
> P\big(\text{crash} \mid N(\tfrac16) = n\big) = \begin{cases}0, & n \le 1\\ 1 - 2 \cdot \frac18 = \frac34, & n = 2\\ 1, & n \ge 3\end{cases}
> $$
> 
>Substituting the cases, with $P(N(\frac16) \ge 3)$ from (a):
> 
>$$
> \begin{aligned}
> P(\text{crash}) &= \frac34\,P\big(N(\tfrac16) = 2\big) + P\big(N(\tfrac16) \ge 3\big)\\
> &= \frac34 \cdot \frac18e^{-1/2} + 1 - \frac{13}{8}e^{-1/2} && \text{Poisson pmf}\\
> &= 1 - \frac{49}{32}e^{-1/2} \approx 0.0712
> \end{aligned}
> $$
> 
>**(c) The unit is out of service, and the time $\boldsymbol{D}$ until it resumes its service is exponential with rate 6 per hour, independent of the events. What is the probability that two events occur before the unit resumes its service?** *(Fall 2022 makeup final, statement reconstructed from its solution)*
> 
>Let $T_1$, $T_2$ be the first two interarrival times, i.i.d. $\text{Expo}(3)$. Two events come first iff $T_1 < D$ and then $T_2 < D - T_1$. Given $T_1 < D$, the **strong memoryless property** at $T = T_1$, independent of $D$, restarts $D - T_1$ as an $\text{Expo}(6)$, independent of $T_2$:
> 
>$$
> \begin{aligned}
> P(T_1 + T_2 < D) &= P(T_1 < D)\,P(T_2 < D - T_1 \mid T_1 < D) && \text{multiplication rule}\\
> &= P(T_1 < D)\,P(T_2 < D) && \text{strong memoryless}\\
> &= \frac{3}{3 + 6} \cdot \frac{3}{3 + 6} = \frac19 && \text{race, twice}
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. Bus arrivals at a stop form a Poisson process with rate $\boldsymbol{\lambda = 4}$ buses per hour.** *(Quiz 3 Tuesday)*
>
> **(a) In this question only, each bus stops a fixed time $\boldsymbol{\tau = 1}$ minute at the station. A passenger who arrives at a moment $\boldsymbol{\theta}$ gets on the bus if it is there, or otherwise waits for a time $\boldsymbol{\tau' = 5}$ minutes and then, if the bus did not arrive during the time $\boldsymbol{\tau'}$, leaves the station.**
>
> **Determine the probability of the passenger taking the bus.**
>
> A bus is at the stop at $\theta$ iff it arrived in $(\theta - \tau, \theta]$, and one comes during the wait iff it arrives in $(\theta, \theta + \tau']$. So he leaves without a bus iff no bus arrives in $(\theta - \tau, \theta + \tau']$, a window of length $\tau + \tau' = 6$ min $= \frac{1}{10}$ h:
>
> $$
> \begin{aligned}
> P(\text{no bus}) &= P\big(N(\theta + \tau') - N(\theta - \tau) = 0\big) = e^{-\lambda(\tau + \tau')} = e^{-0.4} && \text{Poisson increments}\\
> P(\text{takes the bus}) &= 1 - e^{-0.4} \approx 0.330
> \end{aligned}
> $$

## Quiz 4, Wednesday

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
> <img src="../lec/assets/chap4-quiz4-callcenter.svg" alt="rate diagram" />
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
> <img src="../lec/assets/chap4-quiz4-barber.svg" alt="rate diagram" />

## Quiz 4, Thursday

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
> <img src="../lec/assets/chap4-quiz4-machines.svg" alt="rate diagram" />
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
> <img src="../lec/assets/chap4-quiz4-carwash.svg" alt="rate diagram" />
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
> Alternatively, the $X_i$ are then i.i.d. and continuous (no ties), so all $4!$ orders are equally likely:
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
> **(a) Prove, using conditioning, that $\boldsymbol{P(X < Y) = \frac{\lambda}{\lambda + \mu}}$ and $\boldsymbol{E[X\mathbf 1\{X < Y\}] = \frac{\lambda}{(\lambda + \mu)^2}}$.**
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
> **(b) Find $\boldsymbol{E[X\mathbf 1\{X < Y\} + Y\mathbf 1\{Y \le X\}]}$. Is the result surprising? Explain briefly.**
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

> [!NOTE]
>
> **Q. An item has a random lifetime that follows an exponential distribution with rate parameter $\boldsymbol{\lambda = 0.25}$, and hence has mean lifetime 4 hours.**
>
> **Suppose a piece of equipment contains $\boldsymbol{m}$ identical and independent items. The items are connected sequentially: the second item starts functioning as soon as the first item fails, the third item starts functioning as soon as the second item fails, and so on, until the last item fails.** *(HW3)*
>
> **(a) Find the smallest value of $\boldsymbol{m}$ such that the expected lifetime of the equipment is at least 16 hours.**
>
> The item lifetimes $T_n$, i.i.d. $\text{Expo}(0.25)$, are the gaps of a Poisson process $N$ of failures with rate $0.25$, and the equipment lasts until the $m$-th failure:
>
> $$
> \begin{aligned}
> S_m &= \sum_{n=1}^{m}T_n \sim \text{Gamma}(m, 0.25)\\
> E[S_m] &= \frac{m}{0.25} = 4m \ge 16 \iff m \ge 4\\
> \implies m &= 4 \text{ is the smallest}
> \end{aligned}
> $$
>
> **(b) For the value of $\boldsymbol{m}$ obtained in part (a), calculate the probability that the equipment can be used for more than 20 hours.**
>
> With $m = 4$ and $N(20) \sim \text{Poisson}(0.25 \cdot 20) = \text{Poisson}(5)$,
>
> $$
> \begin{aligned}
> P(S_4 > 20) &= P(N(20) < 4) && P(S_n > t) = P(N(t) < n)\\
> &= \sum_{k=0}^{3}e^{-5}\frac{5^k}{k!}\\
> &= e^{-5}\left(1 + 5 + \frac{25}{2} + \frac{125}{6}\right)\\
> &= e^{-5}\cdot\frac{6 + 30 + 75 + 125}{6} = \frac{118}{3}e^{-5} \approx 0.265
> \end{aligned}
> $$

## HW4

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

## Tutorial 7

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
> <img src="../lec/assets/chap4-tut7.svg" alt="rate diagram" />

> [!NOTE]
>
> **Q. An ice cream shop opens at 10:00 A.M. (set as $\boldsymbol{t = 0}$). Customers arrive according to an inhomogeneous Poisson process with intensity function $\boldsymbol{\lambda(t)}$ (customers per hour):** *(Tut 7)*
>
> $$
> \lambda(t) = \begin{cases}10 + 10t, & 0 \le t \le 2\\ 30, & 2 < t \le 4\end{cases}
> $$
>
> **1. Find the expected number of customers who arrive during the first 3 hours of operation (10:00 A.M. to 1:00 P.M.).**
>
> Since $N(3) \sim \text{Poisson}(m(3))$, integrating $\lambda$ piece by piece,
>
> $$
> \begin{aligned}
> E[N(3)] = m(3) &= \int_0^2 (10 + 10u)\,du + \int_2^3 30\,du\\
> &= \left[10u + 5u^2\right]_0^2 + 30 \cdot (3 - 2)\\
> &= 40 + 30 = 70
> \end{aligned}
> $$
>
> **2. What is the probability that no customers arrive between 12:00 P.M. and 1:00 P.M. ($\boldsymbol{t \in [2, 3]}$)?**
>
> $$
> \begin{aligned}
> N(3) - N(2) &\sim \text{Poisson}(m(3) - m(2)) = \text{Poisson}\Big(\int_2^3 30\,du\Big) = \text{Poisson}(30)\\
> P(N(3) - N(2) = 0) &= e^{-30}
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. Two tellers, A and B, are serving customers in a bank. Their remaining service times are independent exponential random variables: $\boldsymbol{T_A \sim \textbf{Expo}(4)}$, $\boldsymbol{T_B \sim \textbf{Expo}(6)}$, where time is measured in hours.**
>
> **You arrive when both tellers are busy, and there is no one else waiting. You will be served by the first teller who becomes free. Assume that your own service time is independent and follows $\boldsymbol{S \sim \textbf{Expo}(5)}$.** *(Tut 7)*
>
> **1. What is the probability that you are served by Teller A?**
>
> You are served by A iff A finishes first:
>
> $$
> \begin{aligned}
> P(T_A < T_B) &= \frac{4}{4 + 6} = 0.4 && \text{race}
> \end{aligned}
> $$
>
> **2. Find the distribution and expected value of your waiting time.**
>
> You wait for the first teller to finish:
>
> $$
> W = \min(T_A, T_B) \sim \text{Expo}(4 + 6) = \text{Expo}(10), \qquad E[W] = \frac{1}{10} \text{ h} = 6 \text{ min}
> $$
>
> **3. What is your expected total time in the bank?**
>
> Your total time is $W + S$, with $S \sim \text{Expo}(5)$ whichever teller serves you:
>
> $$
> \begin{aligned}
> E[W + S] &= E[W] + E[S] && \text{linearity}\\
> &= \frac{1}{10} + \frac15 = 0.3 \text{ h} = 18 \text{ min}
> \end{aligned}
> $$

## Tutorial 8

> [!NOTE]
>
> **Q. Let $\boldsymbol{\{N(t), t \ge 0\}}$ be a nonhomogeneous Poisson process with mean value function $\boldsymbol{m(t)}$.** *(Tut 8)*
>
> **(a) Given $\boldsymbol{N(t) = n}$, show that the unordered set of arrival times has the same distribution as $\boldsymbol{n}$ independent and identically distributed random variables having distribution function**
>
> $$
> F(x) = \begin{cases}\dfrac{m(x)}{m(t)}, & x \le t\\ 1, & x \ge t\end{cases}
> $$
>
> With $\lambda = m'$, take tiny disjoint windows $(s_i, s_i + h_i]$, $0 < s_1 < \cdots < s_n < t$, and $\Delta m_i = m(s_i + h_i) - m(s_i) \approx \lambda(s_i)h_i$.
>
> Given $N(t) = n$, the arrival times fall one in each window iff each window holds 1 event and the rest of $(0, t]$ none:
>
> $$
> \begin{aligned}
> &P(s_i < S_i \le s_i + h_i,\ i = 1, \dots, n \mid N(t) = n)\\
> &= \frac{\prod_{i=1}^{n}\Delta m_ie^{-\Delta m_i}\cdot e^{-(m(t) - \sum_{i=1}^{n}\Delta m_i)}}{P(N(t) = n)} && \text{independent increments}\\
> &= \frac{n!\,e^{-m(t)}\prod_{i=1}^{n}\Delta m_i}{e^{-m(t)}m(t)^n} && P(N(t) = n) = e^{-m(t)}\tfrac{m(t)^n}{n!}\\
> &= n!\prod_{i=1}^{n}\frac{\Delta m_i}{m(t)} \approx n!\prod_{i=1}^{n}\frac{\lambda(s_i)}{m(t)}\,h_i
> \end{aligned}
> $$
>
> So the ordered times have joint density
>
> $$
> f(s_1, \dots, s_n \mid N(t) = n) = n!\prod_{i=1}^{n}\frac{\lambda(s_i)}{m(t)}, \qquad 0 < s_1 < \cdots < s_n < t
> $$
>
> This is the joint density of the order statistics of $n$ i.i.d. variables with density $\frac{\lambda(x)}{m(t)}$ on $(0, t)$, whose cdf is $F$:
>
> $$
> \int_0^x\frac{\lambda(u)}{m(t)}\,du = \frac{m(x)}{m(t)}, \qquad 0 \le x \le t
> $$
>
> So the unordered set of arrival times has the law of $n$ i.i.d. variables with cdf $F$.
>
> **(b) Suppose that workmen incur accidents in accordance with a nonhomogeneous Poisson process with mean value function $\boldsymbol{m(t)}$. Suppose further that each injured man is out of work for a random amount of time having distribution $\boldsymbol{F}$.**
>
> **Let $\boldsymbol{X(t)}$ be the number of workers who are out of work at time $\boldsymbol{t}$. By using part (a), find $\boldsymbol{E[X(t)]}$.**
>
> Let $Y_i$ be the time the $i$-th injured man is out of work, i.i.d. with cdf $F$, independent of the accidents. The man injured at $S_i$ is still out at $t$ iff $S_i + Y_i > t$:
>
> $$
> X(t) = \sum_{i=1}^{N(t)}\mathbf 1\{S_i + Y_i > t\}
> $$
>
> By (a), given $N(t) = n$, the unordered injury times $U_1, \dots, U_n$ are i.i.d. with density $\frac{\lambda(s)}{m(t)}$ on $(0, t)$, independent of the $Y_i$:
>
> $$
> \begin{aligned}
> E[X(t) \mid N(t) = n] &= nP(U_1 + Y_1 > t) && \text{unordered times}\\
> P(U_1 + Y_1 > t \mid U_1 = s) &= P(Y_1 > t - s) = 1 - F(t - s) && Y_1 \perp U_1\\
> \implies E[X(t) \mid N(t) = n] &= n\int_0^t[1 - F(t - s)]\frac{\lambda(s)}{m(t)}\,ds && \text{conditioning on } U_1\\
> E[X(t)] &= \frac{E[N(t)]}{m(t)}\int_0^t\lambda(s)[1 - F(t - s)]\,ds && \text{tower property}\\
> &= \int_0^t\lambda(s)[1 - F(t - s)]\,ds && E[N(t)] = m(t)
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. There are two types of claims that are made to an insurance company. Let $\boldsymbol{N_i(t)}$ denote the number of type-$\boldsymbol{i}$ claims made by time $\boldsymbol{t}$, and suppose that $\boldsymbol{\{N_1(t), t \ge 0\}}$ and $\boldsymbol{\{N_2(t), t \ge 0\}}$ are independent Poisson processes with rates $\boldsymbol{\lambda_1 = 10}$ and $\boldsymbol{\lambda_2 = 1}$.**
>
> **The amounts of successive type 1 claims are independent exponential random variables with mean \$1000, whereas the amounts from type 2 claims are independent exponential random variables with mean \$5000.**
>
> **A claim for \$4000 has just been received; what is the probability it is a type 1 claim?** *(Tut 8)*
>
> Let $T$ be the type of the received claim and $C$ its amount.
>
> By superposition, a claim is of type 1 w.p.
>
> $$
> P(T = 1) = \frac{\lambda_1}{\lambda_1 + \lambda_2} = \frac{10}{11}, \qquad P(T = 2) = \frac{1}{11}
> $$
>
> Given its type, the amount has density
>
> $$
> f_1(c) = \frac{1}{1000}e^{-c/1000}, \qquad f_2(c) = \frac{1}{5000}e^{-c/5000}, \qquad c > 0
> $$
>
> By Bayes with these densities,
>
> $$
> \begin{aligned}
> P(T = 1 \mid C = 4000) &= \frac{P(T = 1)\,f_1(4000)}{P(T = 1)\,f_1(4000) + P(T = 2)\,f_2(4000)} && \text{Bayes}\\
> &= \frac{50e^{-4}}{50e^{-4} + e^{-0.8}} && \times 11 \cdot 5000\\
> &= \frac{50}{50 + e^{3.2}} && \times e^4\\
> &\approx \frac{50}{50 + 24.533} \approx 0.67085
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. Let $\boldsymbol{S_n}$ denote the time of the $\boldsymbol{n}$th event of the Poisson process $\boldsymbol{\{N(t), t \ge 0\}}$ having rate $\boldsymbol{\lambda}$.** *(Tut 8)*
>
> **(a) Show that, for an arbitrary function $\boldsymbol{g}$, the random variable $\boldsymbol{\sum_{i=1}^{N(t)}g(S_i)}$ has the same distribution as the compound Poisson random variable $\boldsymbol{\sum_{i=1}^{N(t)}g(U_i)}$, where $\boldsymbol{U_1, U_2, \dots}$ are i.i.d. $\boldsymbol{\textbf{Uniform}(0, t)}$ random variables, independent of $\boldsymbol{N(t)}$.**
>
> Given $N(t) = n$, $(S_1, \dots, S_n)$ has the law of the order statistics $(U_{(1)}, \dots, U_{(n)})$ of $U_1, \dots, U_n$, and a sum ignores the order, so $\sum_{i=1}^{n}g(U_{(i)}) = \sum_{i=1}^{n}g(U_i)$. Condition on $N(t)$:
>
> $$
> \begin{aligned}
> P\Big(\sum_{i=1}^{N(t)}g(S_i) \le x\Big) &= \sum_{n=0}^{\infty}P\Big(\sum_{i=1}^{n}g(S_i) \le x\,\Big|\,N(t) = n\Big)\,P(N(t) = n) && \text{total probability}\\
> &= \sum_{n=0}^{\infty}P\Big(\sum_{i=1}^{n}g(U_i) \le x\Big)\,P(N(t) = n) && \text{order statistics}\\
> &= P\Big(\sum_{i=1}^{N(t)}g(U_i) \le x\Big) && U_i \perp N(t)
> \end{aligned}
> $$
>
> **(b) Consequently, conclude that**
>
> $$
> E\Big[\sum_{i=1}^{N(t)}g(S_i)\Big] = \lambda\int_0^tg(x)\,dx, \qquad \mathrm{Var}\Big(\sum_{i=1}^{N(t)}g(S_i)\Big) = \lambda\int_0^tg^2(x)\,dx
> $$
>
> By (a), the sum is a compound Poisson variable with $Y_i = g(U_i)$ i.i.d., independent of $N(t) \sim \text{Poisson}(\lambda t)$:
>
> $$
> \begin{aligned}
> E[Y] &= \frac1t\int_0^tg(x)\,dx && U_1 \sim \text{Unif}(0, t)\\
> E[Y^2] &= \frac1t\int_0^tg^2(x)\,dx\\
> E\Big[\sum_{i=1}^{N(t)}g(S_i)\Big] &= \lambda t\,E[Y] = \lambda\int_0^tg(x)\,dx && \text{compound mean}\\
> \mathrm{Var}\Big(\sum_{i=1}^{N(t)}g(S_i)\Big) &= \lambda t\,E[Y^2] = \lambda\int_0^tg^2(x)\,dx && \text{compound variance}
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. Suppose that electrical shocks having random amplitudes occur at times distributed according to a Poisson process $\boldsymbol{\{N(t), t \ge 0\}}$ with rate $\boldsymbol{\lambda}$. Suppose that the amplitudes of the successive shocks are independent both of other amplitudes and of the arrival times of shocks, and also that the amplitudes have distribution $\boldsymbol{F}$ with mean $\boldsymbol{\mu}$.**
>
> **Suppose also that the amplitude of a shock decreases with time at an exponential rate $\boldsymbol{\alpha}$, meaning that an initial amplitude $\boldsymbol{A}$ will have value $\boldsymbol{Ae^{-\alpha x}}$ after an additional time $\boldsymbol{x}$ has elapsed.**
>
> **Let $\boldsymbol{A(t)}$ denote the sum of all amplitudes at time $\boldsymbol{t}$. That is, $\boldsymbol{A(t) = \sum_{i=1}^{N(t)}A_ie^{-\alpha(t - S_i)}}$, where $\boldsymbol{A_i}$ and $\boldsymbol{S_i}$ are the initial amplitude and the arrival time of shock $\boldsymbol{i}$.** *(Tut 8)*
>
> **(a) Compute $\boldsymbol{E[A(t)]}$ by conditioning on $\boldsymbol{N(t)}$.**
>
> Given $N(t) = n$, the arrival times are the order statistics of $n$ i.i.d. $U_i \sim \text{Unif}(0, t)$, independent of the $A_i$:
>
> $$
> \begin{aligned}
> E[A(t) \mid N(t) = n] &= \sum_{i=1}^{n}E[A_ie^{-\alpha(t - S_i)} \mid N(t) = n] && \text{linearity}\\
> &= \sum_{i=1}^{n}E[A_i]\,E[e^{-\alpha(t - S_i)} \mid N(t) = n] && A_i \perp (S_i, N(t))\\
> &= \mu\sum_{i=1}^{n}E[e^{-\alpha(t - S_i)} \mid N(t) = n] && E[A_i] = \mu\\
> &= \mu\,E\Big[\sum_{i=1}^{n}e^{-\alpha(t - U_i)}\Big] && \text{unordered uniforms}\\
> &= \mu n\cdot\frac1t\int_0^te^{-\alpha(t - s)}\,ds && U_i \sim \text{Unif}(0, t)\\
> &= \mu n\,\frac{1 - e^{-\alpha t}}{\alpha t}
> \end{aligned}
> $$
>
> Conditioning on $N(t)$, with $E[N(t)] = \lambda t$,
>
> $$
> \begin{aligned}
> E[A(t)] &= E\big[E[A(t) \mid N(t)]\big] = \mu\,\frac{1 - e^{-\alpha t}}{\alpha t}\,E[N(t)] && \text{tower property}\\
> &= \frac{\lambda\mu}{\alpha}\left(1 - e^{-\alpha t}\right)
> \end{aligned}
> $$
>
> **(b) Explain why $\boldsymbol{A(t)}$ has the same distribution as the total discounted claims process: $\boldsymbol{D(t) = \sum_{i=1}^{N(t)}e^{-\alpha S_i}A_i}$**
>
> Given $N(t) = n$, $(S_1, \dots, S_n)$ has the law of the sorted $(U_{(1)}, \dots, U_{(n)})$. The $A_i$ are i.i.d. and independent of the $U_i$, so attaching them to the sorted or to the unsorted uniforms gives the same law of the sum:
>
> $$
> \begin{aligned}
> A(t) \mid N(t) = n &\overset{d}{=} \sum_{i=1}^{n}A_ie^{-\alpha(t - U_i)} && \text{unordered uniforms}\\
> &\overset{d}{=} \sum_{i=1}^{n}A_ie^{-\alpha U_i} && t - U_i \text{ i.i.d. } \text{Unif}(0, t)\\
> &\overset{d}{=} D(t) \mid N(t) = n && \text{unordered uniforms}
> \end{aligned}
> $$
>
> The conditional laws agree for every $n$, so $A(t) \overset{d}{=} D(t)$.
>
> This holds at each fixed $t$ only: between arrivals $A(t)$ decays while $D(t)$ stays constant.

## Tutorial 9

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

## Tutorial 10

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

## Tutorial 11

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

## Tutorial 12

> [!NOTE]
>
> **Q. Customers arrive at a coffee shop according to a non-homogeneous Poisson process. The shop opens at 7 AM. The arrival rate (per hour) is a function of time $\boldsymbol{t}$ (in hours after 7 AM):** *(Tut 12)*
>
> $$
> \lambda(t) = \begin{cases}10, & 0 \le t < 1\\ 10 + 5(t - 1), & 1 \le t < 3\\ 20, & 3 \le t < 4\\ 0, & t \ge 4 \ \text{(shop closes at 11 AM)}\end{cases}
> $$
>
> **(a) Sketch the intensity function $\boldsymbol{\lambda(t)}$ for $\boldsymbol{0 \le t \le 4}$. Explain in words what this model represents about customer arrivals.**
>
> <img src="../lec/assets/chap3-tut12-rate.svg" alt="intensity function" />
>
> A morning rush:
>
> | $t$ | clock | $\lambda(t)$ | arrivals |
> |---|---|---|---|
> | $[0, 1)$ | 7–8 AM | constant 10 | moderate start |
> | $[1, 3)$ | 8–10 AM | linear, from 10 up to 20 | rising through the busy period |
> | $[3, 4)$ | 10–11 AM | constant 20 | steady peak until closing |
> | $t \ge 4$ | after 11 AM | 0 | closed |
>
> **(b) Compute the mean number of arrivals in the interval $\boldsymbol{[1.5, 2.5]}$ (i.e., between 8:30 and 9:30 AM).**
>
> $N(2.5) - N(1.5) \sim \text{Poisson}(m(2.5) - m(1.5))$, and on $[1.5, 2.5] \subset [1, 3)$, $\lambda(t) = 10 + 5(t - 1) = 5 + 5t$:
>
> $$
> \begin{aligned}
> E[N(2.5) - N(1.5)] &= \int_{1.5}^{2.5}(5 + 5t)\,dt = \left[5t + \tfrac52t^2\right]_{1.5}^{2.5}\\
> &= 28.125 - 13.125 = 15
> \end{aligned}
> $$
>
> **(c) What is the probability that no customers arrive during the first 30 minutes after opening (i.e., $\boldsymbol{t \in [0, 0.5]}$)?**
>
> $$
> \begin{aligned}
> N(0.5) &\sim \text{Poisson}(m(0.5)) = \text{Poisson}\Big(\int_0^{0.5}10\,dt\Big) = \text{Poisson}(5)\\
> P(N(0.5) = 0) &= e^{-5} \approx 0.0067
> \end{aligned}
> $$
>
> **(d) Given that exactly 15 customers arrive between 7 AM and 8 AM, what is the conditional distribution of their arrival times? (Describe in words or give the density.)**
>
> Given $N(1) = 15$, the 15 arrival times are the order statistics of 15 i.i.d. variables with density
>
> $$
> f(s) = \frac{\lambda(s)}{m(1)} = \frac{10}{\int_0^1 10\,du} = \frac{10}{10} = 1, \qquad 0 < s < 1
> $$
>
> So, unordered, the 15 times are i.i.d. $\text{Unif}(0, 1)$: independent and uniform over 7–8 AM.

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
> <img src="../lec/assets/chap4-tut12-repair.svg" alt="rate diagram" />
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
