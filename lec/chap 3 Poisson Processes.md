# Chap 3: Poisson Processes

## Exam Facts

### 1. Exponential: $X_i \sim \text{Expo}(\lambda_i)$ independent, $\Lambda = \sum_{i=1}^{n}\lambda_i$

**Stem**
$$
\begin{aligned}
\textbf{memoryless: } &P(X > s + t \mid X > s) = \frac{e^{-\lambda(s+t)}}{e^{-\lambda s}} = e^{-\lambda t} = P(X > t)\text{:}\\
&\text{given } X > s\text{, } X - s \sim \text{Expo}(\lambda) \text{ again}\\
\textbf{strong memoryless: } &T \ge 0, \ T \perp X\text{: given } X > T\text{, } X - T \sim \text{Expo}(\lambda), \ \perp T\\
\textbf{first time: } &\min_{i \le n}X_i \sim \text{Expo}(\Lambda)\text{: } \ P(\min_{i \le n}X_i > t) = e^{-\Lambda t}\\
\textbf{who is first: } &P(X_k = \min_{i \le n}X_i) = \frac{\lambda_k}{\Lambda}\text{, independent of the first time}\\
\textbf{after the first: } &\text{the others start afresh: independent Expo}(\lambda_j) \text{ again}
\end{aligned}
$$

**1.1 one clock: $E[X \mid X > s]$**
$$
\begin{aligned}
\boldsymbol{E[X \mid X > s]}\textbf{: } &s + 1/\lambda \quad \text{(memoryless)}\\
\boldsymbol{E[X \mid a < X < b]}\textbf{: } &\frac{\int_a^bx\,\lambda e^{-\lambda x}\,dx}{e^{-\lambda a} - e^{-\lambda b}} = \frac1\lambda + \frac{ae^{-\lambda a} - be^{-\lambda b}}{e^{-\lambda a} - e^{-\lambda b}}
\end{aligned}
$$

**1.2.1 race, first: prove $P(X_1 < X_2)$**
$$
\begin{aligned}
\textbf{prove it: } &P(X_1 < X_2) = \int_0^\infty P(X_2 > x \mid X_1 = x)\,\lambda_1e^{-\lambda_1x}\,dx \ \ \text{(condition)}\\
&= \int_0^\infty e^{-\lambda_2x}\,\lambda_1e^{-\lambda_1x}\,dx = \frac{\lambda_1}{\lambda_1 + \lambda_2} \quad \text{(independence)}\\
\textbf{same way: } &E[X_1\mathbf 1\{X_1 < X_2\}] = \int_0^\infty x\,e^{-\lambda_2x}\,\lambda_1e^{-\lambda_1x}\,dx = \frac{\lambda_1}{(\lambda_1 + \lambda_2)^2}\\
\textbf{sum: } &E[X_1\mathbf 1\{X_1 < X_2\}] + E[X_2\mathbf 1\{X_2 < X_1\}] = \frac{1}{\lambda_1 + \lambda_2} = E[\min_{i \le 2}X_i]
\end{aligned}
$$

**1.2.2 race, order: $X_1 < X_2 < X_3$**
$$
\begin{aligned}
\textbf{show it: } &A = \{X_1 = \min_{i \le 3}X_i\}\text{: } P(X_1 < X_2 < X_3) = P(A)P(X_2 < X_3 \mid A)\\
&= \frac{\lambda_1}{\lambda_1 + \lambda_2 + \lambda_3} \cdot \frac{\lambda_2}{\lambda_2 + \lambda_3} \quad \text{(who is first, twice)}\\
&\text{by the } \textbf{strong memoryless property} \text{ at } X_1 \text{ (quote the name):}\\
&\text{given } A\text{, } X_2 - X_1 \text{ and } X_3 - X_1 \text{ are independent Expo}(\lambda_2)\text{, Expo}(\lambda_3)\\
\boldsymbol{n} \textbf{ clocks: } &P(X_1 < \cdots < X_n) = \prod_{k=1}^{n-1}\frac{\lambda_k}{\lambda_k + \cdots + \lambda_n} \quad \text{(the same step again)}\\
\textbf{equal rates: } &\frac{1}{n!}\text{; other method: i.i.d. continuous} \implies \text{all } n! \text{ orders equally likely}
\end{aligned}
$$

**1.2.3 race, last: $\max_{i \le n}X_i$**
$$
\begin{aligned}
\textbf{last time: } &P(\max_{i \le n}X_i \le t) = \prod_{i=1}^{n}(1 - e^{-\lambda_it}) \quad (\text{not Expo: density 0 at } 0)\\
\textbf{mean: } &\max(X_1, X_2) = X_1 + X_2 - \min(X_1, X_2)\text{:}\\
&E[\max(X_1, X_2)] = \frac{1}{\lambda_1} + \frac{1}{\lambda_2} - \frac{1}{\lambda_1 + \lambda_2}
\end{aligned}
$$

**▸ 1.3 all servers busy: I am first in line**

Server $i$ still needs $X_i \sim \text{Expo}(\mu_i)$ (memoryless): a race with $\Lambda = \sum_{i=1}^{n}\mu_i$.
$$
\begin{aligned}
\textbf{who serves me: } &\text{server } k \text{ w.p. } \frac{\mu_k}{\Lambda} \quad \text{(who is first)}\\
\textbf{my wait: } &\sim \text{Expo}(\Lambda)\text{, mean } 1/\Lambda \quad \text{(first time)}\\
\textbf{within } \boldsymbol{t}\textbf{: } &P(\text{answered within } t) = 1 - e^{-\Lambda t}\\
\textbf{my time: } &E[\text{wait}] + E[\text{service}] = \frac1\Lambda + \sum_{k=1}^{n}\frac{\mu_k}{\Lambda} \cdot \frac{1}{\mu_k} = \frac{n + 1}{\Lambda}\\
\textbf{own } \boldsymbol{S} \textbf{ given: } &\text{my service time is the paper's } S\text{: } \ E[\text{my time}] = \tfrac1\Lambda + E[S]\\
\boldsymbol{j}\textbf{-th in line: } &\text{all busy: the service ends merge into PP}(\Lambda)\text{; I am answered}\\
&\text{at the } j\text{-th: } P(\text{within } t) = P(N(t) \ge j) = 1 - \sum_{k=0}^{j-1}e^{-\Lambda t}\frac{(\Lambda t)^k}{k!}
\end{aligned}
$$

**▸ 1.4 servers in series, he is ahead**

- My services $X_i \sim \text{Expo}(\mu_i)$, one after the other
- he still needs $R \sim \text{Expo}(\nu)$

$$
\begin{aligned}
\textbf{still busy: } &\text{after my 1st: } P(X_1 < R) = \frac{\mu_1}{\mu_1 + \nu} \ \text{(who is first); after my 2nd}\\
&\text{(strong memoryless): } P(X_1 + X_2 < R) = \frac{\mu_1}{\mu_1 + \nu} \cdot \frac{\mu_2}{\mu_2 + \nu}\\
\textbf{my time: } &\text{mean } \sum_{i=1}^{n}\frac{1}{\mu_i} + \prod_{i=1}^{n-1}\frac{\mu_i}{\mu_i + \nu} \cdot \frac1\nu \quad (\text{he is at server } n\text{: } \nu = \mu_n)
\end{aligned}
$$

**▸ 1.5 one starts later**
$$
\begin{aligned}
\textbf{2 starts at } \boldsymbol{t}\textbf{: } &P(X_1 \text{ first}) = P(X_1 < t) + P(X_1 > t)\,\frac{\lambda_1}{\lambda_1 + \lambda_2} \quad \text{(memoryless at } t)\\
&= 1 - \frac{\lambda_2}{\lambda_1 + \lambda_2}e^{-\lambda_1t}\\
\textbf{2 starts at } \boldsymbol{T}\textbf{: } &T \sim \text{Expo}(\lambda)\text{, both last Expo}(\mu)\text{: } \ P(1 \text{ ends first}) = 1 - \frac{\lambda}{\lambda + \mu} \cdot \frac12\\
&\text{(2 must start before 1 ends, then win a fresh race: strong memoryless)}
\end{aligned}
$$

### 2. Poisson process: $N \sim \text{PP}(\lambda)$, $N(t) = N_t$ = number of events in $[0, t]$

**Stem**

Every time in $\lambda$'s unit (a rate per hour, 20 minutes: $t = \frac13$).

$$
\begin{aligned}
\textbf{count: } &\text{a window of length } t \text{ holds Poisson}(\lambda t) \text{ events: } P(k) = e^{-\lambda t}\frac{(\lambda t)^k}{k!}\\
\textbf{windows: } &\text{disjoint windows: independent counts (independent increments)}\\
&N_t - N_s \sim \text{Poisson}(\lambda(t - s))\text{: only the length (stationary increments)}
\end{aligned}
$$

**2.1 one window: length $t$**
$$
\begin{aligned}
\textbf{more than } \boldsymbol{k}\textbf{: } &1 - \sum_{j=0}^{k}e^{-\lambda t}\frac{(\lambda t)^j}{j!}\\
\textbf{at least one: } &1 - e^{-\lambda t}; \qquad \textbf{none: } e^{-\lambda t}\\
\textbf{large } \boldsymbol{\lambda t}\textbf{: } &P(N(t) \le x) \approx \Phi\Big(\frac{x - \lambda t}{\sqrt{\lambda t}}\Big) \quad \text{(continuity correction: } x + 0.5)
\end{aligned}
$$

**2.2 several times: $s < t < u$**
$$
\begin{aligned}
\textbf{method: } &\text{use the counts of the disjoint windows } (0, s], (s, t], (t, u]\\
\textbf{joint: } &P(N_s = i, N_t = j, N_u = k)\\
&= P(N_s = i)\,P(N_t - N_s = j - i)\,P(N_u - N_t = k - j)\\
\textbf{given the past: } &P(N_t = j \mid N_s = i) = P(N_t - N_s = j - i) \quad (N_t - N_s \perp N_s)\\
\boldsymbol{E[N_t \mid N_s]}\textbf{: } &N_s + E[N_t - N_s] = N_s + \lambda(t - s) \quad (N_t - N_s \perp N_s)\\
\boldsymbol{E[N_u \mid N_s, N_t]}\textbf{: } &N_t + E[N_u - N_t] = N_t + \lambda(u - t) \quad (N_u - N_t \perp N_s, N_t)\\
\textbf{given the future: } &P(N_s = i \mid N_t = n) = \frac{P(N_s = i)\,P(N_t - N_s = n - i)}{P(N_t = n)}\\
\textbf{show Bino: } &= \frac{e^{-\lambda s}\frac{(\lambda s)^i}{i!} \cdot e^{-\lambda(t-s)}\frac{(\lambda(t-s))^{n-i}}{(n-i)!}}{e^{-\lambda t}\frac{(\lambda t)^n}{n!}} = \binom ni\Big(\frac st\Big)^i\Big(1 - \frac st\Big)^{n-i}\\
\boldsymbol{E[N_s \mid N_t]}\textbf{: } &\frac st\,N_t\text{, since } N_s \mid N_t = n \sim \text{Bino}\big(n, \tfrac st\big)
\end{aligned}
$$

**▸ 2.3 bus window: the bus stays $\tau$**
$$
\begin{aligned}
\textbf{takes the bus: } &\text{comes at } \theta\text{, waits at most } \tau' \iff \text{a bus arrives in } (\theta - \tau, \theta + \tau']\text{:}\\
&P = 1 - e^{-\lambda(\tau + \tau')} \quad \text{(at least one in a window of length } \tau + \tau')
\end{aligned}
$$

**▸ 2.4 random rate: type $j$ has $\lambda_j$, w.p. $p_j$**

- The type is $j$ w.p. $p_j$
- given type $j$, the yearly counts $N_1$, $N_2$ are i.i.d. $\text{Poisson}(\lambda_j)$

$$
\begin{aligned}
\textbf{type: } &w_j = P(\text{type } j \mid N_1 = n) = \frac{p_je^{-\lambda_j}\lambda_j^n}{\sum_{i \ge 1}p_ie^{-\lambda_i}\lambda_i^n} \quad \text{(Bayes)}\\
\textbf{expected, year 2: } &E[N_2 \mid N_1 = n] = \sum_{j \ge 1}\lambda_jw_j \quad (\text{given the type: } N_2 \perp N_1)\\
\boldsymbol{m} \textbf{ in year 2: } &P(N_2 = m \mid N_1 = n) = \sum_{j \ge 1}e^{-\lambda_j}\frac{\lambda_j^m}{m!}\,w_j\\
\boldsymbol{N_1 \mid N_1 + N_2 = n}\textbf{: } &\text{Bino}\big(n, \tfrac12\big)\text{, also for a continuous random rate } Z\text{, since}\\
&P(N_1 = k \mid N_1 + N_2 = n, \text{rate } z) = \binom nk\Big(\frac12\Big)^n \text{ is free of } z
\end{aligned}
$$

**▸ 2.5 gaps not Expo: increments independent? stationary?**

Counting process $M$, inter-arrival times (gaps) i.i.d. $\text{Unif}(0, 1)$ (for $\text{PP}(\lambda)$: both ✅).
$$
\begin{aligned}
\textbf{independent: } &P(M(s) = i, \ M(t) - M(s) = j)\\
&= P(M(s) = i)\,P(M(t) - M(s) = j) \quad (\text{all } s < t\text{, all counts } i, j)\\
\textbf{stationary: } &P(M(t) - M(s) = j) = P(M(t - s) = j)\\
\textbf{plug in: } &\text{times } 0, 0.5, 1 \text{ and count 0; first gap } T_1 \sim \text{Unif}(0, 1)\text{:}\\
&P(M(0.5) = 0) = P(T_1 > 0.5) = \tfrac12\\
&q = P(M(1) - M(0.5) = 0)\text{: } \ 0 < q < P(T_1 \le 0.5) = \tfrac12\text{, since}\\
&T_1 > 0.5 \text{ puts an event in } (0.5, 1]\text{; after } T_1 \le 0.5 \text{ the next one may}\\
&(0.5 < T_1 + T_2 \le 1) \text{ or may not } (T_1 + T_2 > 1) \text{ fall there}\\
\textbf{independent? } &\text{✗: } \ P(M(0.5) = 0, \ M(1) - M(0.5) = 0) = P(M(1) = 0)\\
&= P(T_1 > 1) = 0 \ne \tfrac12 \cdot q \quad \text{(gaps not memoryless)}\\
\textbf{stationary? } &\text{✗: } \ q < \tfrac12 = P(M(0.5) = 0)\\
\textbf{other gaps: } &\text{both hold} \implies P(T_1 > s + t) = P(T_1 > s)\,P(T_1 > t) \implies \text{Expo}
\end{aligned}
$$

### 3. Times: inter-arrival (gap) $T_i$, $n$-th event $S_n = \sum_{i=1}^{n}T_i$

**Stem**
$$
\begin{aligned}
\textbf{gap: } &T_i \text{ i.i.d. Expo}(\lambda)\text{: } P(T_i > t) = e^{-\lambda t}\text{; also the wait from any fixed time}\\
\boldsymbol{n}\textbf{-th event: } &S_n \sim \text{Gamma}(n, \lambda), \quad E[S_n] = n/\lambda\\
\boldsymbol{P(S_n > t)}\textbf{: } &\{S_n > t\} = \{N(t) < n\}\text{: } \ P(S_n > t) = \sum_{k=0}^{n-1}e^{-\lambda t}\frac{(\lambda t)^k}{k!}
\end{aligned}
$$

**3.1 $S_n$ against a time: $c$, $D$**
$$
\begin{aligned}
\boldsymbol{m} \textbf{ items: } &\text{used one after the other: total life } S_m\text{; } \ E[S_m] \ge c \iff m \ge c\lambda\\
\boldsymbol{n} \textbf{ before } \boldsymbol{D}\textbf{: } &D \sim \text{Expo}(\mu) \perp N\text{: } \ P(S_n < D) = \Big(\frac{\lambda}{\lambda + \mu}\Big)^n\\
&\text{(each gap races } D\text{, which starts afresh after a win: } \textbf{strong memoryless})
\end{aligned}
$$

### 4. Given $N(t) = n$: where the $n$ events are

**Stem**
$$
\begin{aligned}
\textbf{law: } &\text{the } n \text{ event times are i.i.d. } U_i \sim \text{Unif}(0, t)\text{, put in order:}\\
&\text{joint density } \frac{n!}{t^n}\text{, } 0 < s_1 < \cdots < s_n < t\\
\textbf{count in a part: } &\text{each event is in a part of length } a \text{ w.p. } \frac at\text{, independently:}\\
&\text{the part holds Bino}\Big(n, \frac at\Big) \text{ of the } n \text{ events}
\end{aligned}
$$

**4.1 in order: first, $k$-th, last**
$$
\begin{aligned}
\textbf{first event: } &P(S_1 > x \mid N(t) = n) = \prod_{i=1}^{n}P(U_i > x) = \Big(1 - \frac xt\Big)^n\\
&E[S_1 \mid N(t) = n] = \int_0^t\Big(1 - \frac xt\Big)^n\,dx = \frac{t}{n + 1}\\
\boldsymbol{k}\textbf{-th event: } &E[S_k \mid N(t) = n] = \frac{kt}{n + 1}\\
\textbf{last event: } &P(S_n \le x \mid N(t) = n) = \prod_{i=1}^{n}P(U_i \le x) = \Big(\frac xt\Big)^n
\end{aligned}
$$

**▸ 4.2 crash: two events within $d$ of each other ($d \le t \le 2d$)**
$$
\begin{aligned}
\textbf{condition: } &P(\text{crash}) = \sum_{n \ge 0}P(\text{crash} \mid N(t) = n)\,P(N(t) = n)\\
\boldsymbol{n = 2}\textbf{: } &\text{the two times are i.i.d. Unif}(0, t)\text{: } \ P(\lvert U_1 - U_2 \rvert < d) = 1 - \Big(1 - \frac dt\Big)^2\\
&\text{(the square } [0, t]^2 \text{ without its two corner triangles of legs } t - d)\\
\boldsymbol{n \ge 3}\textbf{: } &1 \ \ (\text{two gaps add to} < t \le 2d\text{, so one is} < d)\text{; } \ \boldsymbol{n \le 1}\textbf{: } 0\\
\textbf{answer: } &P(\text{crash}) = 1 - P(N(t) \le 1) - \Big(1 - \frac dt\Big)^2P(N(t) = 2)\\
&= 1 - e^{-\lambda t}\Big(1 + \lambda t + \Big(1 - \frac dt\Big)^2\frac{(\lambda t)^2}{2}\Big)
\end{aligned}
$$

### 5. Types: split (thinning), merge (superposition)

**Stem**
$$
\begin{aligned}
\textbf{split: } &\text{events PP}(\lambda)\text{, each is type } j \text{ w.p. } p_j\text{, independently of everything else}\\
&\implies \text{the type-}j \text{ events form PP}(\lambda p_j)\text{, } \textbf{independent} \text{ for different } j\\
\textbf{merge: } &\text{A} \sim \text{PP}(\lambda_A)\text{, B} \sim \text{PP}(\lambda_B) \text{ independent} \implies \text{all events form}\\
&\text{PP}(\lambda_A + \lambda_B)\text{; each is A w.p. } p = \frac{\lambda_A}{\lambda_A + \lambda_B}\text{, independently of the others}
\end{aligned}
$$

**5.1 split: type $j$ w.p. $p_j$**
$$
\begin{aligned}
\textbf{type-}\boldsymbol{j} \textbf{ count: } &N_j(t) \sim \text{Poisson}(\lambda p_jt)\\
\textbf{show it: } &P(N_1(t) = a, N_2(t) = b) = e^{-\lambda t}\frac{(\lambda t)^{a+b}}{(a+b)!}\binom{a+b}{a}p_1^ap_2^b\\
&= e^{-\lambda p_1t}\frac{(\lambda p_1t)^a}{a!} \cdot e^{-\lambda p_2t}\frac{(\lambda p_2t)^b}{b!} \quad (\text{condition on } N(t))\\
\boldsymbol{n}\textbf{-th of type } \boldsymbol{j}\textbf{: } &\text{at a Gamma}(n, \lambda p_j) \text{ time, mean } \frac{n}{\lambda p_j}\\
\textbf{given } \boldsymbol{N(t) = n}\textbf{: } &\text{the type-}j \text{ count} \sim \text{Bino}(n, p_j)
\end{aligned}
$$

**5.2 merge: A & B**
$$
\begin{aligned}
\textbf{A before B: } &n\text{-th A before } m\text{-th B} \iff \text{at least } n \text{ of the first } n + m - 1\\
&\text{events are A: } \sum_{k=n}^{n+m-1}\binom{n+m-1}{k}p^k(1 - p)^{n+m-1-k}\\
&\text{(all } k \text{ from } n \text{ on; no } e^{-\lambda t}\text{: “in a certain year” sets no deadline)}\\
\boldsymbol{j} \textbf{ before } \boldsymbol{k}\textbf{: } &\text{types } j, k \text{ of a split: the same with } p = \frac{p_j}{p_j + p_k}\\
\textbf{A alone: } &\text{time between two consecutive A's} \sim \text{Expo}(\lambda_A)\text{: B plays no role}\\
\textbf{given } \boldsymbol{n} \textbf{ in all: } &\text{A and B together: one PP; given } n \text{ events by } t \text{ the times are}\\
&\text{i.i.d. Unif}(0, t)\text{: } \ P(\text{first} > x) = P(\text{all } n \text{ times} > x) = \Big(1 - \frac xt\Big)^n,\\
&E[\text{first}] = \int_0^tP(\text{first} > x)\,dx = \int_0^t\Big(1 - \frac xt\Big)^n dx = \frac{t}{n + 1}
\end{aligned}
$$

**▸ 5.3 split, given $N_1(t) = k$**
$$
\begin{aligned}
\textbf{all events by } \boldsymbol{t}\textbf{: } &E[N(t) \mid N_1(t) = k] = k + \lambda(1 - p_1)t \quad \text{(others} \perp \text{type 1)}\\
\textbf{next of type 1: } &\text{the } (k + 1)\text{-th comes at } t + \frac{1}{\lambda p_1} \text{ on average (memoryless at } t)\\
\textbf{all events by } \boldsymbol{s < t}\textbf{: } &N(s) = N_1(s) + N_2(s)\text{, independent: } N_1(s) \sim \text{Bino}\big(k, \tfrac st\big)\text{,}\\
&N_2(s) \sim \text{Poisson}(\lambda(1 - p_1)s) \ \text{(all other types):}\\
&P(N(s) = m) = \sum_{b=0}^{m}P(N_1(s) = b)\,P(N_2(s) = m - b)
\end{aligned}
$$

**▸ 5.4 compare counts: $N_1 > N_2 + N_3$**
$$
\begin{aligned}
\textbf{1 beats 2 + 3: } &V = N_2 + N_3 - N_1 < 0 \ \ (N_j = N_j(t)\text{: independent Poisson):}\\
&E[V] = E[N_2] + E[N_3] - E[N_1] \quad \text{(with the signs)}\\
&\mathrm{Var}(V) = E[N_2] + E[N_3] + E[N_1] \quad \text{(all add; Var = mean)}\\
\textbf{normal approx.: } &P(N_1 > N_2 + N_3) = P(V < 0) \approx \Phi\Big(\frac{0 - E[V]}{\sqrt{\mathrm{Var}(V)}}\Big)
\end{aligned}
$$

**▸ 5.5 which process: an event of size $c$**
$$
\begin{aligned}
\textbf{is it an A? } &\text{sizes with densities } f_A, f_B\text{; Bayes: } \ P(\text{A} \mid \text{size } c) = \frac{\lambda_Af_A(c)}{\lambda_Af_A(c) + \lambda_Bf_B(c)}
\end{aligned}
$$

**▸ 5.6 shocks: type 1 kills part 1, type 2 part 2, type 3 both**

$T_i \sim \text{Expo}(\lambda_i)$ independent: time of the first type-$i$ shock. Lifetimes: $X_1 = \min(T_1, T_3)$, $X_2 = \min(T_2, T_3)$.
$$
\begin{aligned}
\textbf{joint: } &P(X_1 > s, X_2 > t) = P(T_1 > s, T_3 > s, T_2 > t, T_3 > t)\\
&= P(T_1 > s)\,P(T_2 > t)\,P(T_3 > \max(s, t)) \quad \text{(independence)}\\
&= e^{-\lambda_1s - \lambda_2t - \lambda_3\max(s, t)}\\
\textbf{method 1: } &\text{put } t = 0 \text{ in the joint: } P(X_1 > s) = e^{-(\lambda_1 + \lambda_3)s}\\
&\text{put } s = 0\text{: } P(X_2 > t) = e^{-(\lambda_2 + \lambda_3)t}\\
\textbf{method 2: } &\text{first time of a race: } X_i \sim \text{Expo}(\lambda_i + \lambda_3), \ i = 1, 2\\
\textbf{due to type } \boldsymbol{i}\textbf{: } &P(T_i = \min_{j \le 3}T_j) = \frac{\lambda_i}{\lambda_1 + \lambda_2 + \lambda_3} \quad \text{(who is first)}
\end{aligned}
$$

### 6. Sum over the arrivals: $X(t) = \sum_{i \le N(t)}h(S_i, Y_i)$

**Stem**

Arrival $i$ comes at $S_i$ ($\text{PP}(\lambda)$) and brings its own $Y_i$ (an amount, the time it stays): i.i.d., independent of $N$. $h(S_i, Y_i)$ = what it adds to the total at time $t$.

$$
\begin{aligned}
\textbf{same law: } &\text{given } N(t) = n\text{: } \ X(t) \overset{d}{=} \sum_{i=1}^{n}h(U_i, Y_i), \ \ U_i \text{ i.i.d. Unif}(0, t) \perp Y_i, N\\
&\text{(a sum ignores the order); every } n \implies X(t) \overset{d}{=} \sum_{i \le N(t)}h(U_i, Y_i)\\
\textbf{mean: } &E[X(t)] = E[N(t)]E[h(U, Y)] = \lambda tE[h(U, Y)] = \lambda\int_0^tE[h(s, Y)]\,ds\\
&(h \text{ free of } s\text{: a constant, no integral: } \lambda t\,E[h(Y)])\\
\textbf{variance: } &\mathrm{Var}(X(t)) = \lambda t\,E[h(U, Y)^2] = \lambda\int_0^tE[h(s, Y)^2]\,ds\\
\textbf{0/1 terms: } &\text{given } N(t) = n\text{: Bino}(n, p), \ p = P(h(U, Y) = 1)\\
&\implies X(t) \sim \text{Poisson}(\lambda tp) \quad \text{(a split)}
\end{aligned}
$$

**6.1.1 amount: $h = Y_i$ (compound Poisson)**
$$
\begin{aligned}
\textbf{mean: } &E[X(t)] = \lambda t\,E[Y] \quad (\text{a day at a rate per hour: } t = 24)\\
\textbf{variance: } &\mathrm{Var}(X(t)) = \lambda t\,E[Y^2] = \lambda t\big(\mathrm{Var}(Y) + (E[Y])^2\big) \quad (\mathrm{Var}(Y) = \text{sd}^2)\\
\textbf{probability: } &P(X(t) \le x) \approx \Phi\Big(\frac{x - E[X(t)]}{\sqrt{\mathrm{Var}(X(t))}}\Big)
\end{aligned}
$$

**6.1.2 time: $h = g(S_i)$**
$$
\begin{aligned}
\textbf{mean: } &\lambda\int_0^tg(s)\,ds; \qquad \textbf{variance: } \lambda\int_0^tg(s)^2\,ds
\end{aligned}
$$

**6.2 amount & time: $h = Y_ig(S_i)$**
$$
\begin{aligned}
\textbf{mean: } &\lambda E[Y]\int_0^tg(s)\,ds; \qquad \textbf{variance: } \lambda E[Y^2]\int_0^tg(s)^2\,ds\\
\textbf{shocks: } &g(s) = e^{-\alpha(t - s)}\text{; given } N(t) = n \text{ (same law): mean}\\
&n\,E[Y]\,\frac1t\int_0^te^{-\alpha(t - s)}\,ds = n\,E[Y]\,\frac{1 - e^{-\alpha t}}{\alpha t}\\
&\implies E[X(t)] = \lambda t\,E[Y]\,\frac{1 - e^{-\alpha t}}{\alpha t} = \frac{\lambda E[Y]}{\alpha}\big(1 - e^{-\alpha t}\big)\\
\textbf{discounted: } &g(s) = e^{-\alpha s}\text{: same law as the shocks at each } t\text{: } t - U \sim \text{Unif}(0, t) \text{ too}
\end{aligned}
$$

**6.3 stay: $h = \mathbf 1\{S_i + Y_i > t\}$**

- $Y_i$ = the time arrival $i$ stays, with cdf $F$
- $X(t)$ = number still there (out of work) at $t$. One who came at $s$ is still there w.p. $1 - F(t - s)$

$$
\begin{aligned}
\textbf{still there at } \boldsymbol{t}\textbf{: } &p = P(U + Y > t) = \frac1t\int_0^t\big(1 - F(t - s)\big)\,ds\\
&\implies X(t) \sim \text{Poisson}(\lambda tp) = \text{Poisson}\Big(\lambda\int_0^t\big(1 - F(t - s)\big)\,ds\Big)\\
\boldsymbol{n} \textbf{ came by } \boldsymbol{t_1}\textbf{: } &\text{Bino}(n, p_1) \text{ still there at } t\text{, mean } np_1\text{; } \ U \sim \text{Unif}(0, t_1)\text{:}\\
&p_1 = P(U + Y > t) = \frac{1}{t_1}\int_0^{t_1}\big(1 - F(t - s)\big)\,ds\\
\textbf{came after } \boldsymbol{t_1}\textbf{: } &\text{still there at } t\text{: Poisson}\Big(\lambda\int_{t_1}^t\big(1 - F(t - s)\big)\,ds\Big)\text{,}\\
&\text{independent of } N(t_1) \quad \text{(disjoint windows)}\\
\textbf{arrival } \boldsymbol{n} \textbf{ leaves: } &\text{at } S_n + Y_n\text{: mean } n/\lambda + E[Y]
\end{aligned}
$$

### 7. Non-homogeneous: a constant varies with time

**Stem**

A constant that varies with time goes inside the integral over time.

$$
\begin{aligned}
\textbf{rate: } \boldsymbol{\lambda(t)}\textbf{: } &N(b) - N(a) \sim \text{Poisson}\Big(\int_a^b\lambda(s)\,ds\Big)\text{; disjoint: independent}\\
\textbf{type: } \boldsymbol{P_j(t)}\textbf{: } &\text{an event at time } s \text{ is type } j \text{ w.p. } P_j(s)\text{, independently:}\\
&N_j(t) \sim \text{Poisson}\Big(\lambda\int_0^tP_j(s)\,ds\Big)\text{, independent over } j\\
\textbf{both: } &N_j(t) \sim \text{Poisson}\Big(\int_0^t\lambda(s)P_j(s)\,ds\Big)\text{, independent over } j
\end{aligned}
$$

**7.1 counts: $m(t) = \int_0^t\lambda(s)\,ds$**
$$
\begin{aligned}
\textbf{mean value: } &m(t) = E[N(t)] \quad (\lambda(t)\text{: intensity; piecewise: piece by piece})\\
\textbf{mean in } \boldsymbol{[a, b]}\textbf{: } &\int_a^b\lambda(s)\,ds = m(b) - m(a)\\
\textbf{none in } \boldsymbol{[a, b]}\textbf{: } &\exp\Big(-\int_a^b\lambda(s)\,ds\Big)\\
\textbf{sketch: } &\text{plot } \lambda(t)\text{; say when arrivals are slow, rising, at the peak, zero}
\end{aligned}
$$

**7.2 times: density $\lambda(s) / m(t)$**
$$
\begin{aligned}
\textbf{given } \boldsymbol{N(t) = n}\textbf{: } &\text{the } n \text{ times are i.i.d. with density } \frac{\lambda(s)}{m(t)}, \ 0 < s < t\text{,}\\
&\text{cdf } m(s) / m(t) \ (\lambda = m')\text{; put in order} \ \ (\lambda \text{ constant: Unif}(0, t))\\
\textbf{show it: } &\text{disjoint } [s_i, s_i + \delta_i]\text{: } \ P(\text{one in each, none elsewhere} \mid N(t) = n)\\
&\approx \frac{e^{-m(t)}\prod_{i=1}^{n}\lambda(s_i)\delta_i}{e^{-m(t)}m(t)^n / n!} = n!\prod_{i=1}^{n}\frac{\lambda(s_i)}{m(t)}\,\delta_i \ \text{(indep. increments):}\\
&\text{the joint density of the order statistics of that i.i.d. sample}\\
\textbf{gaps: } &\text{✗ not Expo, not i.i.d.: } \ P(S_1 > t) = P(N(t) = 0) = e^{-m(t)}
\end{aligned}
$$

**7.3 sums: $X(t)$ with $\lambda(s)$**
$$
\begin{aligned}
\textbf{what changes: } &N(t) \sim \text{Poisson}(m(t))\text{, } U \text{ has density } \frac{\lambda(s)}{m(t)}\text{: every}\\
&\lambda\int_0^t(\cdots)\,ds \text{ of } \bbox[#1F3864,1pt]{\color{white}{\boldsymbol{\to}\,\textbf{6}}} \text{ becomes } \int_0^t\lambda(s)(\cdots)\,ds\\
\textbf{still there at } \boldsymbol{t}\textbf{: } &\text{given } N(t) = n\text{: Bino}(n, p), \ \ p = \frac{1}{m(t)}\int_0^t\lambda(s)\big(1 - F(t - s)\big)\,ds\\
&\implies X(t) \sim \text{Poisson}(m(t)\,p)\text{, mean } m(t)\,p \quad (F\text{: cdf of the stay})
\end{aligned}
$$

## 1. Exponential Distribution

- ==**Memoryless property**== of $X \sim \text{Expo}(\lambda)$: given $X > t$ at a **fixed** time $t$, the remaining life $X - t$ is again $\text{Expo}(\lambda)$ (the only continuous law with this property):

  $$
  P(X > s + t \mid X > t) = P(X > s)
  $$

- ==**Strong memoryless property**==: at a **random** time $T \ge 0$ independent of $X$, given $X > T$, $X - T$ is again $\text{Expo}(\lambda)$, **independent of $\boldsymbol{T}$**:

  $$
  P(X > T + s \mid X > T) = P(X > s)
  $$

- ==**Competing exponentials**==: independent $X_i \sim \text{Expo}(\lambda_i)$, $\Lambda = \lambda_1 + \cdots + \lambda_n$.
  - **Minimum** (it exceeds $t$ iff every $X_i$ does):

    $$
    P(\min_{1 \le i \le n}X_i > t) = \prod_{i=1}^{n}e^{-\lambda_it} = e^{-\Lambda t} \implies \min_{1 \le i \le n}X_i \sim \text{Expo}(\Lambda)
    $$

  - **Winner**, independent of the **winning time** $\min_{1 \le i \le n}X_i$:

    $$
    \begin{aligned}
    &P(X_k = \min_{1 \le i \le n}X_i) = \frac{\lambda_k}{\Lambda}\\
    &E[X_1\mathbf 1\{X_1 < X_2\}] = \frac{\lambda_1}{(\lambda_1 + \lambda_2)^2}
    \end{aligned}
    $$

  - **Order**: after each finish the others restart as $\text{Expo}(\lambda_j)$ by the **strong memoryless property**:

    $$
    P(X_1 < X_2 < \cdots < X_n) = \prod_{k=1}^{n-1}\frac{\lambda_k}{\lambda_k + \cdots + \lambda_n}
    $$

    - **equal rates**: the $X_i$ are i.i.d., so all $n!$ orders are equally likely, each w.p. $\frac{1}{n!}$

  - **Maximum** (it is at most $t$ iff every $X_i$ is), not exponential:

    $$
    P(\max_{1 \le i \le n}X_i \le t) = \prod_{i=1}^{n}(1 - e^{-\lambda_it})
    $$

> [!TIP]
>
> **Optional: proofs of the memoryless properties**
>
> **Memoryless**:
>
> $$
> \begin{aligned}
> P(X > s + t \mid X > t) &= \frac{P(X > s + t)}{P(X > t)} && \{X > s + t\} \subset \{X > t\}\\
> &= \frac{e^{-\lambda(s + t)}}{e^{-\lambda t}} = e^{-\lambda s} = P(X > s)
> \end{aligned}
> $$
>
> **Strong memoryless**: condition on $T$, and inside fix $T = t$:
>
> $$
> \begin{aligned}
> P(X > T + s) &= E\big[P(X > T + s \mid T)\big] = E\big[e^{-\lambda(T + s)}\big] && \text{tower property}\\
> P(X > T + s \mid T = t) &= P(X > t + s \mid T = t) && \text{substitute } T = t\\
> &= P(X > t + s) = e^{-\lambda(t + s)} && T \perp X
> \end{aligned}
> $$
>
> With $s = 0$, $P(X > T) = E[e^{-\lambda T}]$. Dividing,
>
> $$
> \begin{aligned}
> P(X > T + s \mid X > T) &= \frac{P(X > T + s)}{P(X > T)} && \{X > T + s\} \subset \{X > T\}\\
> &= \frac{e^{-\lambda s}E[e^{-\lambda T}]}{E[e^{-\lambda T}]} = e^{-\lambda s} = P(X > s)
> \end{aligned}
> $$
>
> The same steps on $\{T \in B\}$, for a set $B$, make $X - T$ independent of $T$ given $X > T$:
>
> $$
> P(X - T > s, \ T \in B \mid X > T) = P(X > s)\,P(T \in B \mid X > T)
> $$

> [!TIP]
>
> **Optional: proofs for competing exponentials**
>
> **Winner**: condition on $X_k$. On $\{X_k = \min_{1 \le i \le n}X_i\}$ the minimum is $X_k$, so $\min_{1 \le i \le n}X_i > t$ means $X_k > t$:
>
> $$
> \begin{aligned}
> &P(X_k = \min_{1 \le i \le n}X_i, \ \min_{1 \le i \le n}X_i > t)\\
> &= \int_t^\infty P(X_k = \min_{1 \le i \le n}X_i \mid X_k = x)\,\lambda_ke^{-\lambda_kx}\,dx && \text{conditioning on } X_k\\
> &= \int_t^\infty e^{-(\Lambda - \lambda_k)x}\,\lambda_ke^{-\lambda_kx}\,dx\\
> &= \lambda_k\int_t^\infty e^{-\Lambda x}\,dx = \frac{\lambda_k}{\Lambda}e^{-\Lambda t}
> \end{aligned}
> $$
>
> inside, with $X_k = x$ fixed, the others must all exceed $x$:
>
> $$
> \begin{aligned}
> P(X_k = \min_{1 \le i \le n}X_i \mid X_k = x) &= P(X_i > x \ \forall i \ne k \mid X_k = x)\\
> &= P(X_i > x \ \forall i \ne k) && X_k \perp X_i\\
> &= \prod_{i \ne k}e^{-\lambda_ix} = e^{-(\Lambda - \lambda_k)x} && \text{independence}
> \end{aligned}
> $$
>
> $t = 0$ gives the winner's probability, and the product form makes the winner independent of the winning time:
>
> $$
> P(X_k = \min_{1 \le i \le n}X_i) = \frac{\lambda_k}{\Lambda}, \qquad \{X_k = \min_{1 \le i \le n}X_i\} \perp \min_{1 \le i \le n}X_i
> $$
>
> **Winning time**: on $\{X_1 < X_2\}$, $X_1$ is the minimum:
>
> $$
> \begin{aligned}
> &E[X_1\mathbf 1\{X_1 < X_2\}]\\
> &= E[\min(X_1, X_2)\,\mathbf 1\{X_1 < X_2\}]\\
> &= E[\min(X_1, X_2)]\,P(X_1 < X_2) && \text{winner} \perp \text{minimum}\\
> &= \frac{1}{\lambda_1 + \lambda_2}\cdot\frac{\lambda_1}{\lambda_1 + \lambda_2} = \frac{\lambda_1}{(\lambda_1 + \lambda_2)^2}
> \end{aligned}
> $$
>
> **Order**: let $A = \{X_1 = \min_{1 \le i \le n}X_i\}$ and $R_j = X_j - X_1$, $j \ge 2$, the clocks left at time $X_1$. Condition on $X_1$, and inside fix $X_1 = x$:
>
> $$
> \begin{aligned}
> P(R_j > s_j \ \forall j) &= E\big[P(R_j > s_j \ \forall j \mid X_1)\big] = E\Big[\prod_{j=2}^{n}e^{-\lambda_j(X_1 + s_j)}\Big] && \text{tower property}\\
> P(R_j > s_j \ \forall j \mid X_1 = x) &= P(X_j > x + s_j \ \forall j \mid X_1 = x)\\
> &= P(X_j > x + s_j \ \forall j) && X_1 \perp X_j\\
> &= \prod_{j=2}^{n}e^{-\lambda_j(x + s_j)} && \text{independence}
> \end{aligned}
> $$
>
> With every $s_j = 0$, $P(A) = E\big[\prod_{j=2}^{n}e^{-\lambda_jX_1}\big]$. Dividing, the $R_j$ given $A$ are independent $\text{Expo}(\lambda_j)$ (the **strong memoryless property** at $T = X_1$ for all the clocks at once):
>
> $$
> P(R_j > s_j \ \forall j \mid A) = \prod_{j=2}^{n}e^{-\lambda_js_j}
> $$
>
> The rest of the race starts afresh, with rates $\lambda_2, \dots, \lambda_n$:
>
> $$
> \begin{aligned}
> P(X_1 < X_2 < \cdots < X_n) &= P(A)\,P(R_2 < \cdots < R_n \mid A) && \text{multiplication rule}\\
> &= P(A)\,P(X_2 < \cdots < X_n) && \text{strong memoryless}\\
> &= \prod_{k=1}^{n-1}\frac{\lambda_k}{\lambda_k + \cdots + \lambda_n} && \text{repeat, race}
> \end{aligned}
> $$
>
> **Rank order** $\perp$ **minimum**: given $\min_{1 \le i \le n}X_i > t$, every $X_i > t$, and the $X_i - t$ are independent $\text{Expo}(\lambda_i)$ by the memoryless property, just like the $X_i$. Shifting by $t$ keeps the order, so for any ordering $i_1, \dots, i_n$ of $1, \dots, n$ and every $t$
>
> $$
> P(X_{i_1} < \cdots < X_{i_n} \mid \min_{1 \le i \le n}X_i > t) = P(X_{i_1} < \cdots < X_{i_n})
> $$

> [!NOTE]
>
> **Q. Suppose that the amount of time that a lightbulb works before burning itself out is exponentially distributed with mean ten hours. Suppose that a person enters a room in which a lightbulb is burning.** *(course notes)*
>
> Let $X$ be the bulb's life, with cdf $F$, and $t$ its age when she enters.
>
> **(a) If this person desires to work for five hours, then what is the probability that she will be able to complete her work without the bulb burning out?**
>
> For $X \sim \text{Expo}(\frac{1}{10})$,
>
> $$
> \begin{aligned}
> P(X > t + 5 \mid X > t) &= P(X > 5) && \text{memoryless property}\\
> &= e^{-5/10} = e^{-1/2} \approx 0.607 && P(X > x) = e^{-x/10}
> \end{aligned}
> $$
>
> **(b) What can be said about this probability when the distribution is not exponential?**
>
> For other $F$ it depends on $t$:
>
> $$
> \begin{aligned}
> P(X > t + 5 \mid X > t) &= \frac{P(X > t + 5)}{P(X > t)} && \{X > t + 5\} \subset \{X > t\}\\
> &= \frac{1 - F(t + 5)}{1 - F(t)}
> \end{aligned}
> $$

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
> **Q. Figure out where the independence between $\boldsymbol{X_1}$ and $\boldsymbol{X_2}$ is used in the proof of Lemma 3.2 ($\boldsymbol{P\{X_1 < X_2\} = \frac{\lambda_1}{\lambda_1 + \lambda_2}}$).** *(course notes)*
>
> Given $X_1 = x$,
>
> $$
> \begin{aligned}
> P(X_1 < X_2 \mid X_1 = x) &= P(X_2 > x \mid X_1 = x) = P(X_2 > x) = e^{-\lambda_2x} && X_1 \perp X_2
> \end{aligned}
> $$
>
> Conditioning on $X_1 \sim \text{Expo}(\lambda_1)$,
>
> $$
> \begin{aligned}
> P(X_1 < X_2) &= \int_0^\infty P(X_1 < X_2 \mid X_1 = x)\,\lambda_1e^{-\lambda_1x}\,dx && \text{conditioning on } X_1\\
> &= \int_0^\infty e^{-\lambda_2x}\,\lambda_1e^{-\lambda_1x}\,dx\\
> &= \lambda_1\int_0^\infty e^{-(\lambda_1 + \lambda_2)x}\,dx = \frac{\lambda_1}{\lambda_1 + \lambda_2}
> \end{aligned}
> $$
>
> Independence is used only in the first display, to drop the condition $X_1 = x$ from the law of $X_2$.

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
> **Q. Let $\boldsymbol{X_1, \dots, X_n}$ be independent exponential r.v. with respective rate parameters $\boldsymbol{\lambda_1, \dots, \lambda_n}$.** *(course notes)*
>
> **(a) Derive the c.d.f. of $\boldsymbol{\max(X_1, \dots, X_n)}$.**
>
> The maximum is at most $t$ iff every $X_i$ is:
>
> $$
> \begin{aligned}
> P(\max_{1 \le i \le n}X_i \le t) &= P(X_1 \le t, \dots, X_n \le t)\\
> &= \prod_{i=1}^{n}P(X_i \le t) = \prod_{i=1}^{n}\left(1 - e^{-\lambda_it}\right), \qquad t \ge 0 && \text{independence}
> \end{aligned}
> $$
>
> **(b) Is this still an exponential distribution?**
>
> ❌: for $n \ge 2$ its density vanishes at $t = 0$, while an $\text{Expo}(a)$ density starts at $a > 0$:
>
> $$
> \begin{aligned}
> f(t) &= \sum_{k=1}^{n}\lambda_ke^{-\lambda_kt}\prod_{i \ne k}\left(1 - e^{-\lambda_it}\right) && \text{product rule}\\
> \implies f(0) &= 0 && 1 - e^{0} = 0
> \end{aligned}
> $$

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

> [!NOTE]
>
> **Q. A post office is run by two clerks whose service times are both $\boldsymbol{\textbf{Expo}(\lambda)}$-distributed. Smith enters the system when both Jones and Brown are being served by a clerk; the service to Smith will begin as soon as either Jones or Brown leaves.**
>
> **What is the probability that, of the three customers, Mr. Smith is the last to leave the post office?** *(slide example, course notes, Chen's slides)*
>
> At the first departure, Smith's service $X_1 \sim \text{Expo}(\lambda)$ starts, and the **strong memoryless property** restarts the other's remaining time $X_2$ as an $\text{Expo}(\lambda)$, independent of $X_1$. Smith is last iff $X_2$ finishes first:
>
> $$
> \begin{aligned}
> P(\text{Smith last}) &= P(X_2 < X_1) = \frac{\lambda}{\lambda + \lambda} = \frac12 && \text{race}
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. You arrive at a post office having two clerks; their service times are $\boldsymbol{\textbf{Expo}(\lambda_i)}$, $\boldsymbol{i = 1, 2}$. The clerks are busy but no one else is waiting in line, and you will enter service when either clerk becomes free.**
>
> **Find $\boldsymbol{E[T]}$, where $\boldsymbol{T}$ = amount of time that you spend in the office.** *(slide example, Chen's slides)*
>
> Let $X_i$ be clerk $i$'s remaining service. By the **memoryless property** at your arrival, the $X_i \sim \text{Expo}(\lambda_i)$ are independent. With $\Lambda = \lambda_1 + \lambda_2$, you wait for the first to finish, who then serves you:
>
> $$
> \begin{aligned}
> \min(X_1, X_2) &\sim \text{Expo}(\Lambda) && \text{your wait}\\
> E[\text{service} \mid X_k = \min(X_1, X_2)] &= \frac{1}{\lambda_k} && \text{clerk } k \text{ serves}\\
> E[\text{service}] &= \sum_{k=1}^{2}\frac{\lambda_k}{\Lambda}\cdot\frac{1}{\lambda_k} = \frac{2}{\Lambda} && \text{total expectation}\\
> E[T] &= E[\min(X_1, X_2)] + E[\text{service}] && \text{linearity}\\
> &= \frac{1}{\Lambda} + \frac{2}{\Lambda} = \frac{3}{\lambda_1 + \lambda_2}
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. Suppose that customers are in line to receive service that is provided sequentially by a server; whenever a service is completed, the next person in line enters the service facility.**
>
> **However, each waiting customer will only wait an exponentially distributed time with rate $\boldsymbol{\theta}$; if its service has not yet begun by this time then it will immediately depart the system. These exponential times, one for each waiting customer, are independent. In addition, the service times are independent exponential random variables with rate $\boldsymbol{\mu}$.**
>
> **Suppose that someone is presently being served and consider the person who is $\boldsymbol{n}$-th in line.** *(Chen's slides)*
>
> When she is $k$-th in line, $k = n, \dots, 1$, independent exponential clocks decide her next step:
>
> - the service in progress, $\text{Expo}(\mu)$
> - the patience of each of the $k - 1$ customers ahead of her, $\text{Expo}(\theta)$
> - her own patience, $\text{Expo}(\theta)$
>
> She moves up when one of the first two kinds rings first, at total rate $\mu + (k - 1)\theta$, and departs when her own rings first.
>
> After each step the **strong memoryless property** restarts the clocks, so the steps are independent races.
>
> **(a) Find $\boldsymbol{P_n}$, the probability that this customer is eventually served.**
>
> She is served iff she moves up at all $n$ steps:
>
> $$
> \begin{aligned}
> P(\text{moves up from } k) &= \frac{\mu + (k - 1)\theta}{\mu + k\theta} && \text{race}\\
> P_n &= \prod_{k=1}^{n}\frac{\mu + (k - 1)\theta}{\mu + k\theta} && \text{independent races}\\
> &= \frac{\mu}{\mu + \theta}\cdot\frac{\mu + \theta}{\mu + 2\theta}\cdots\frac{\mu + (n - 1)\theta}{\mu + n\theta}\\
> &= \frac{\mu}{\mu + n\theta} && \text{telescoping}
> \end{aligned}
> $$
>
> **(b) Find $\boldsymbol{W_n}$, the conditional expected amount of time this person spends waiting in line given that she is eventually served.**
>
> Step $k$ lasts the race's minimum, an $\text{Expo}(\mu + k\theta)$ independent of the winner, so moving up at every step keeps the step means:
>
> $$
> \begin{aligned}
> E[\text{step } k \text{ time} \mid \text{moves up}] &= \frac{1}{\mu + k\theta} && \text{winner} \perp \text{minimum}\\
> W_n &= \sum_{k=1}^{n}\frac{1}{\mu + k\theta} && \text{linearity}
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

## 2. Poisson Process

- ==**Poisson process**== with rate $\lambda$: $N(t)$ counts the events in $(0, t]$ (a ==**counting process**==), $N(0) = 0$, with
  - ==**independent increments**==: counts in disjoint intervals are independent
  - **Poisson increments**, whose law depends only on the length (==**stationary increments**==):

    $$
    N(s + t) - N(s) \sim \text{Poisson}(\lambda t), \qquad E[N(t)] = \mathrm{Var}(N(t)) = \lambda t
    $$

- ==**Fresh start**==: for fixed $s$, $\{N(s + t) - N(s)\}_{t \ge 0}$ is a Poisson process of rate $\lambda$, independent of $\{N(u)\}_{u \le s}$.
  
  - the future, given the past ($s \le t$):
  
    $$
    \begin{aligned}
    E[N(t) \mid N(u), u \le s] &= N(s) + E[N(t) - N(s) \mid N(u), u \le s]\\
    &= N(s) + E[N(t) - N(s)] && \text{independent increments}\\
    &= N(s) + \lambda(t - s)
    \end{aligned}
    $$
  
  - the wait $W$ from $s$ to the next event is $\text{Expo}(\lambda)$:
  
    $$
    P(W > u) = P(N(s + u) - N(s) = 0) = e^{-\lambda u}
    $$

- **Large $\boldsymbol{\lambda t}$**: by the CLT, $N(t) \approx \text{N}(\lambda t, \lambda t)$:

  $$
  P(N(t) \le x) \approx \Phi\Big(\frac{x - \lambda t}{\sqrt{\lambda t}}\Big)
  $$

  With the continuity correction for the integer count: $x + 0.5$ in place of $x$.

> [!TIP]
>
> **Optional: the 4 axioms**, an equivalent definition
>
> $o(h)$ means $\frac{o(h)}{h} \to 0$, so $o(h) \pm o(h) = o(h)$ and $a\,o(h) = o(h)$, e.g. $h^2 = o(h)$.
>
> 1. $N(0) = 0$
> 2. independent increments
> 3. $P(N(t + h) - N(t) = 1) = \lambda h + o(h)$
> 4. $P(N(t + h) - N(t) \ge 2) = o(h)$
>
> **Poisson process $\boldsymbol{\implies}$ axioms 3, 4**, with $N(h) \sim \text{Poisson}(\lambda h)$:
>
> $$
> \begin{aligned}
> P(N(h) = 0) &= e^{-\lambda h} = 1 - \lambda h + o(h) && e^x = 1 + x + o(x)\\
> P(N(h) = 1) &= \lambda he^{-\lambda h} = \lambda h(1 - \lambda h + o(h)) = \lambda h + o(h)\\
> P(N(h) \ge 2) &= 1 - P(N(h) = 0) - P(N(h) = 1) = o(h)
> \end{aligned}
> $$
>
> **4 axioms $\boldsymbol{\implies N(t) \sim \textbf{Poisson}(\lambda t)}$**, first for the first arrival $T_1$: $f(t) = P(T_1 > t) = P(N(t) = 0)$, with $f(0) = 1$:
>
> $$
> \begin{aligned}
> P(N(t + h) - N(t) = 0) &= 1 - (\lambda h + o(h)) - o(h) = 1 - \lambda h + o(h) && \text{axioms 3, 4}\\
> f(t + h) &= P(N(t) = 0, \ N(t + h) - N(t) = 0)\\
> &= P(N(t) = 0)\,P(N(t + h) - N(t) = 0) && \text{axiom 2}\\
> &= f(t)\,(1 - \lambda h + o(h))\\
> \implies \frac{f(t + h) - f(t)}{h} &= -\lambda f(t) + \frac{o(h)}{h}\\
> \implies f'(t) &= -\lambda f(t) \implies f(t) = e^{-\lambda t} && h \to 0, \ f(0) = 1
> \end{aligned}
> $$
>
> Then for the count, by induction on $k$. $T_1$ has density $\lambda e^{-\lambda s}$, and after it the process starts afresh:
>
> - $\{T_1 = s\}$ is determined by $N$ on $(0, s]$
> - $\{N(s + u) - N(s)\}_{u \ge 0}$ is independent of it and again satisfies the 4 axioms
>
> $$
> \begin{aligned}
> P(N(t) = k + 1) &= \int_0^tP(N(t) = k + 1 \mid T_1 = s)\,\lambda e^{-\lambda s}\,ds && \text{conditioning on } T_1\\
> &= \int_0^te^{-\lambda(t - s)}\frac{(\lambda(t - s))^k}{k!}\,\lambda e^{-\lambda s}\,ds\\
> &= e^{-\lambda t}\frac{\lambda^{k+1}}{k!}\int_0^t(t - s)^k\,ds\\
> &= e^{-\lambda t}\frac{(\lambda t)^{k+1}}{(k + 1)!} && \int_0^t(t - s)^k\,ds = \frac{t^{k+1}}{k + 1}
> \end{aligned}
> $$
>
> inside, with $T_1 = s$ fixed, one event is used up at $s$ and $k$ more must fall in $(s, t]$:
>
> $$
> \begin{aligned}
> P(N(t) = k + 1 \mid T_1 = s) &= P(N(t) - N(s) = k \mid T_1 = s)\\
> &= P(N(t) - N(s) = k) && \text{independent increments}\\
> &= e^{-\lambda(t - s)}\frac{(\lambda(t - s))^k}{k!} && \text{induction}
> \end{aligned}
> $$
>
> **Poisson approximation**: cutting $(0, t]$ into $k$ bins of width $h = \frac tk$ makes the bin counts nearly i.i.d. $\text{Bern}(\lambda h)$, so $N(t)$ is nearly $B_k \sim \text{Bino}\big(k, \frac{\lambda t}{k}\big)$, whose mgf tends to the $\text{Poisson}(\lambda t)$ one:
>
> $$
> E[e^{uB_k}] = \Big(1 + \frac{\lambda t}{k}(e^u - 1)\Big)^k \to e^{\lambda t(e^u - 1)} \qquad (k \to \infty)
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

## 3. Interarrival and Waiting Times

Let $T_1, T_2, \dots$ be the ==**interarrival times**== and $S_n = T_1 + \cdots + T_n$ the ==**arrival times**==.

- The $T_n$ are **i.i.d. $\boldsymbol{\textbf{Expo}(\lambda)}$**, so

  $$
  S_n \sim \text{Gamma}(n, \lambda), \qquad E[S_n] = \frac n\lambda
  $$

- **$\boldsymbol{S_n > t}$ iff fewer than $\boldsymbol{n}$ events occur by $\boldsymbol{t}$**:

  $$
  P(S_n > t) = P(N(t) < n) = \sum_{k=0}^{n-1}e^{-\lambda t}\frac{(\lambda t)^k}{k!}
  $$

> [!TIP]
>
> **Optional: proof that the $\boldsymbol{T_n}$ are i.i.d. $\boldsymbol{\textbf{Expo}(\lambda)}$**
>
> Fix $0 < s_1 < \cdots < s_n$ and small $h_i > 0$ with $s_i + h_i < s_{i+1}$. The event $\{s_i < S_i \le s_i + h_i \ \forall i\}$ asks for one event in each window $(s_i, s_i + h_i]$, $i < n$, at least one in the last, and none between. These counts are independent:
>
> | window | events | probability |
> |---|---|---|
> | $(0, s_1]$ | 0 | $e^{-\lambda s_1}$ |
> | $(s_i, s_i + h_i]$, $i = 1, \dots, n - 1$ | 1 | $\lambda h_ie^{-\lambda h_i}$ |
> | $(s_i + h_i, s_{i+1}]$, $i = 1, \dots, n - 1$ | 0 | $e^{-\lambda(s_{i+1} - s_i - h_i)}$ |
> | $(s_n, s_n + h_n]$ | $\ge 1$ | $1 - e^{-\lambda h_n}$ |
>
> The exponents of the first three rows add up to $s_n$, so the product is
>
> $$
> \begin{aligned}
> P(s_i < S_i \le s_i + h_i \ \forall i) &= \lambda^{n-1}e^{-\lambda s_n}h_1\cdots h_{n-1}(1 - e^{-\lambda h_n})\\
> &\approx \lambda^ne^{-\lambda s_n}h_1\cdots h_n && 1 - e^{-\lambda h_n} \approx \lambda h_n
> \end{aligned}
> $$
>
> and the joint density of $(S_1, \dots, S_n)$ is $f(s_1, \dots, s_n) = \lambda^ne^{-\lambda s_n}$, $0 < s_1 < \cdots < s_n$.
>
> Substitute $t_1 = s_1$, $t_i = s_i - s_{i-1}$ (Jacobian 1), so that $t_1 + \cdots + t_n = s_n$:
>
> $$
> f(t_1, \dots, t_n) = \lambda^ne^{-\lambda(t_1 + \cdots + t_n)} = \prod_{i=1}^{n}\lambda e^{-\lambda t_i}
> $$
>
> a product of $\text{Expo}(\lambda)$ densities, so the $T_i$ are i.i.d. $\text{Expo}(\lambda)$.

> [!NOTE]
>
> **Q. Suppose that people immigrate into a territory at a Poisson rate $\boldsymbol{\lambda = 0.4}$ per day.** *(course notes, slide example)*
>
> **(i) What is the expected time until the tenth immigrant arrives?**
>
> Since $S_{10} \sim \text{Gamma}(10, \lambda)$,
>
> $$
> E[S_{10}] = \frac{10}{\lambda} = \frac{10}{0.4} = 25 \text{ days}
> $$
>
> The course notes print 10 days, the answer of the slide version, which has $\lambda = 1$: $E[S_{10}] = 10$ days and $P(T_{11} > 2) = e^{-2} \approx 0.1353$.
>
> **(ii) What is the probability that the elapsed time between the tenth and the eleventh arrival exceeds two days?**
>
> Since $T_{11} \sim \text{Expo}(\lambda)$,
>
> $$
> P(T_{11} > 2) = e^{-2\lambda} = e^{-0.8} \approx 0.4493
> $$
>
> **(iii) What is the probability that the number of arrivals is 2 between day 1 and day 4 and the number of arrivals is 3 between day 3 and day 5?**
>
> Days 1–4 are $(0, 4]$ and days 3–5 are $(2, 5]$, overlapping in $(2, 4]$.
>
> Let $K = N(4) - N(2) \sim \text{Poisson}(2\lambda)$ count the overlap. Given $K = k$, the disjoint windows $(0, 2]$ and $(4, 5]$ need $2 - k$ and $3 - k$:
>
> $$
> \begin{aligned}
> &P(N(4) = 2, N(5) - N(2) = 3)\\
> &= \sum_{k=0}^{2}P(N(2) = 2 - k, K = k, N(5) - N(4) = 3 - k) && \text{total probability}\\
> &= \sum_{k=0}^{2}P(N(2) = 2 - k)\,P(K = k)\,P(N(5) - N(4) = 3 - k) && \text{independent increments}\\
> &= \sum_{k=0}^{2}e^{-2\lambda}\frac{(2\lambda)^{2-k}}{(2-k)!}\cdot e^{-2\lambda}\frac{(2\lambda)^k}{k!}\cdot e^{-\lambda}\frac{\lambda^{3-k}}{(3-k)!} && \text{three pmfs}\\
> &= e^{-5\lambda}\left[\frac{(2\lambda)^2}{2!}\cdot\frac{\lambda^3}{3!} + 2\lambda\cdot 2\lambda\cdot\frac{\lambda^2}{2!} + \frac{(2\lambda)^2}{2!}\cdot\lambda\right] && k = 0, 1, 2\\
> &= e^{-5\lambda}\left(\frac{\lambda^5}{3} + 2\lambda^4 + 2\lambda^3\right)\\
> &= e^{-2}(0.00341 + 0.0512 + 0.128) \approx 0.0247 && \lambda = 0.4
> \end{aligned}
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

> [!NOTE]
>
> **Q. i.i.d. exponential interarrival times $\boldsymbol{\implies}$ independent & stationary increments.** *(Chen's slides)*
>
> Let $T_1, T_2, \dots$ be i.i.d. $\text{Expo}(\lambda)$, $S_n = \sum_{i=1}^{n}T_i$ and $N(t) = \max\{n : S_n \le t\}$.
>
> Fix $s$. Given the past $N(s) = n$, $S_1 = s_1, \dots, S_n = s_n \le s$, the next gap $T_{n+1}$ must exceed $s - s_n$ (no event in $(s_n, s]$), and it is independent of $S_1, \dots, S_n$:
>
> $$
> \begin{aligned}
> &P(S_{n+1} - s > u \mid N(s) = n, S_1 = s_1, \dots, S_n = s_n)\\
> &= P(T_{n+1} > s - s_n + u \mid T_{n+1} > s - s_n) && T_{n+1} \perp S_1, \dots, S_n\\
> &= P(T_{n+1} > u) = e^{-\lambda u} && \text{memoryless property}
> \end{aligned}
> $$
>
> So the wait to the next event after $s$ is $\text{Expo}(\lambda)$ whatever the past, and $T_{n+2}, T_{n+3}, \dots$ are i.i.d. $\text{Expo}(\lambda)$, independent of $T_1, \dots, T_{n+1}$.
>
> So $\{N(s + t) - N(s)\}_{t \ge 0}$ is a copy of $\{N(t)\}_{t \ge 0}$, independent of the past:
>
> - the same gaps → $N(s + t) - N(s) \overset{d}{=} N(t)$: **stationary increments**
> - independent of $\{N(u)\}_{u \le s}$ → each increment is independent of all earlier ones: **independent increments**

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
> **Q. Suppose that people immigrate into a territory according to a Poisson process with rate $\boldsymbol{\lambda = 2}$ per day.** *(Chen's slides)*
>
> **(a) Find the probability there are 10 arrivals in the following week (of 7 days).**
>
> Since $N(7) \sim \text{Poisson}(2 \cdot 7) = \text{Poisson}(14)$,
>
> $$
> P(N(7) = 10) = e^{-14}\frac{14^{10}}{10!} \approx 0.0663
> $$
>
> **(b) Find the expected number of days until there have been 20 arrivals.**
>
> Since $S_{20} \sim \text{Gamma}(20, 2)$,
>
> $$
> E[S_{20}] = \frac{20}{2} = 10 \text{ days}
> $$
>
> **(c) Find the probability that, in the following week, there are 8 arrivals in the weekdays and 2 arrivals on the weekend.**
>
> Take the 5 weekdays as $(0, 5]$ and the weekend as $(5, 7]$: disjoint windows with counts $\text{Poisson}(10)$ and $\text{Poisson}(4)$.
>
> $$
> \begin{aligned}
> &P(N(5) = 8,\ N(7) - N(5) = 2)\\
> &= P(N(5) = 8)\,P(N(7) - N(5) = 2) && \text{independent increments}\\
> &= e^{-10}\frac{10^8}{8!}\cdot e^{-4}\frac{4^2}{2!}\\
> &\approx 0.1126 \cdot 0.1465 \approx 0.0165
> \end{aligned}
> $$
>
> **(d) $\boldsymbol{P(}$ 8 arrivals in weekdays and 2 arrivals on weekend $\boldsymbol{\mid}$ 10 arrivals in the week $\boldsymbol{)}$**
>
> The event in (c) implies $N(7) = 10$, so divide (c) by (a):
>
> $$
> \begin{aligned}
> &P(N(5) = 8,\ N(7) - N(5) = 2 \mid N(7) = 10)\\
> &= \frac{10!}{8!\,2!}\cdot\frac{10^8\,4^2}{14^{10}} && e^{-14} \text{ cancels}\\
> &= \binom{10}{8}\Big(\frac57\Big)^8\Big(\frac27\Big)^2 \approx 0.2489 && \frac{10}{14} = \frac57, \ \frac{4}{14} = \frac27
> \end{aligned}
> $$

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

## 4. Arrival Times Given the Count

- ==**Order statistics property**==: given $N(t) = n$, $(S_1, \dots, S_n)$ are the order statistics of $n$ i.i.d. $U_1, \dots, U_n \sim \text{Unif}(0, t)$.
  - order statistics of $n$ i.i.d. variables with density $f$: joint density $n!\,f(x_1)\cdots f(x_n)$, $x_1 < \cdots < x_n$
  - here $f = \frac1t$:

    $$
    f(s_1, \dots, s_n \mid N(t) = n) = n! \cdot \frac1t \cdots \frac1t = \frac{n!}{t^n}, \qquad 0 < s_1 < \cdots < s_n < t
    $$

- **One arrival time**: the $i$-th smallest of $n$ uniforms.

  $$
  P(S_1 > s \mid N(t) = n) = \Big(1 - \frac st\Big)^n, \qquad E[S_i \mid N(t) = n] = \frac{it}{n + 1}
  $$

- **Count in $\boldsymbol{(0, s]}$**: each of the $n$ uniforms falls there w.p. $\frac st$, independently.

  $$
  N(s) \mid N(t) = n \sim \text{Bino}\Big(n, \frac st\Big)
  $$

- **Sums over the arrivals** ignore the order, so the $S_i$ become unordered uniforms $U_i$:

  $$
  \sum_{i=1}^{N(t)}f(S_i) \overset{d}{=} \sum_{i=1}^{N(t)}f(U_i) \implies E\Big[\sum_{i=1}^{N(t)}f(S_i)\Big] = \lambda\int_0^tf(s)\,ds
  $$

> [!TIP]
>
> **Optional: proofs about the arrival times**
>
> **One event**: given $N(t) = 1$, the event time is uniform on $(0, t)$. For $0 < s < t$, $\{S_1 \le s, N(t) = 1\}$ is one event in $(0, s]$ and none in $(s, t]$:
>
> $$
> \begin{aligned}
> P(S_1 \le s \mid N(t) = 1) &= \frac{P(S_1 \le s, \ N(t) = 1)}{P(N(t) = 1)} && \text{definition}\\
> &= \frac{P(N(s) = 1)\,P(N(t) - N(s) = 0)}{P(N(t) = 1)} && \text{independent increments}\\
> &= \frac{\lambda se^{-\lambda s}\cdot e^{-\lambda(t - s)}}{\lambda te^{-\lambda t}} = \frac st
> \end{aligned}
> $$
>
> **Order statistics**: the joint density of $(S_1, \dots, S_n)$ is $\lambda^ne^{-\lambda s_n}$. Given these times, $N(t) = n$ iff the next gap is longer than $t - s_n$:
>
> $$
> \begin{aligned}
> P(N(t) = n \mid S_1 = s_1, \dots, S_n = s_n) &= P(T_{n+1} > t - s_n) && T_{n+1} \perp S_1, \dots, S_n\\
> &= e^{-\lambda(t - s_n)}\\
> f(s_1, \dots, s_n \mid N(t) = n) &= \frac{\lambda^ne^{-\lambda s_n}\cdot e^{-\lambda(t - s_n)}}{P(N(t) = n)} && \text{Bayes}\\
> &= \frac{n!\,\lambda^ne^{-\lambda t}}{e^{-\lambda t}(\lambda t)^n} = \frac{n!}{t^n}
> \end{aligned}
> $$
>
> **One arrival time**: $S_1 > s$ iff all $n$ uniforms exceed $s$, and the $n$ points cut $(0, t)$ into $n + 1$ gaps of equal mean (symmetry), the first $i$ of which add up to $S_i$:
>
> $$
> \begin{aligned}
> P(S_1 > s \mid N(t) = n) &= P(U_1 > s, \dots, U_n > s) = \Big(1 - \frac st\Big)^n && \text{independence}\\
> E[S_i \mid N(t) = n] &= i\cdot\frac{t}{n + 1} && \text{equal gaps}
> \end{aligned}
> $$
>
> **Sums over the arrivals**: condition on $N(t)$:
>
> $$
> \begin{aligned}
> E\Big[\sum_{i=1}^{N(t)}f(S_i)\Big] &= E\Big[E\Big[\sum_{i=1}^{N(t)}f(S_i)\,\Big|\,N(t)\Big]\Big] && \text{tower property}\\
> &= E\Big[\frac{N(t)}{t}\int_0^tf(s)\,ds\Big] = \lambda\int_0^tf(s)\,ds && E[N(t)] = \lambda t
> \end{aligned}
> $$
>
> inside, with $N(t) = n$ fixed:
>
> $$
> \begin{aligned}
> E\Big[\sum_{i=1}^{N(t)}f(S_i)\,\Big|\,N(t) = n\Big] &= E\Big[\sum_{i=1}^{n}f(U_i)\Big] && \text{unordered uniforms}\\
> &= n\,E[f(U_1)] = \frac nt\int_0^tf(s)\,ds && U_1 \sim \text{Unif}(0, t)
> \end{aligned}
> $$

> [!TIP]
>
> **Optional: given $\boldsymbol{S_n = t}$, and sampling**
>
> **Given $\boldsymbol{S_n = t}$**: $S_1, \dots, S_{n-1}$ are the order statistics of $n - 1$ i.i.d. $\text{Unif}(0, t)$. With $f_{S_n}(t) = \lambda e^{-\lambda t}\frac{(\lambda t)^{n-1}}{(n - 1)!}$,
>
> $$
> f(s_1, \dots, s_{n-1} \mid S_n = t) = \frac{f(s_1, \dots, s_{n-1}, t)}{f_{S_n}(t)} = \frac{\lambda^ne^{-\lambda t}}{f_{S_n}(t)} = \frac{(n - 1)!}{t^{n-1}}
> $$
>
> **Sampling** $N$ on $[0, t]$, two ways:
>
> 1. draw $T_1, T_2, \dots$ i.i.d. $\text{Expo}(\lambda)$ until $S_n > t$, and output $S_1, \dots, S_{n-1}$
> 2. draw $N(t) \sim \text{Poisson}(\lambda t)$, then $N(t)$ i.i.d. $\text{Unif}(0, t)$, and output them sorted

> [!NOTE]
>
> **Q. Suppose that the number of goals in a soccer match follows the Poisson process with rate 2.7 per 90 mins match. If at the end the outcome of the match is 3:2. What is the probability that the majority of these goals were scored in the first half of the match?** *(course notes)*
>
> Given $N(90) = 5$, $N(45) \sim \text{Bino}\left(5, \frac{45}{90}\right) = \text{Bino}\left(5, \frac12\right)$, and a first-half majority is $N(45) \ge 3$:
>
> $$
> \begin{aligned}
> P(N(45) \ge 3 \mid N(90) = 5) &= \sum_{k=3}^{5}\binom5k\left(\frac12\right)^k\left(\frac12\right)^{5-k} && \text{Bino pmf}\\
> &= \frac{\binom53 + \binom54 + \binom55}{2^5} = \frac{10 + 5 + 1}{32} = \frac12
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. Insurance claims arrive at P.P. times with rate $\boldsymbol{\lambda}$; the successive claim amounts are independent r.v. having distribution $\boldsymbol{G}$ with mean $\boldsymbol{\mu}$, and are independent of the claim arrival times.**
>
> **Let $\boldsymbol{S_i}$ and $\boldsymbol{C_i}$ denote, respectively, the time and the amount of the $\boldsymbol{i}$th claim; the total discounted cost of all claims made up to time $\boldsymbol{t}$, call it $\boldsymbol{D(t)}$, is defined by $\boldsymbol{D_t = \sum_{i=1}^{N_t}e^{-\alpha S_i}C_i}$, where $\boldsymbol{\alpha}$ is the discount rate and $\boldsymbol{N_t}$ is the number of claims made by time $\boldsymbol{t}$.**
>
> **Find $\boldsymbol{E[D_t]}$.** *(slide example, course notes)*
>
> Given $N_t = n$, the claim times are the order statistics of $n$ i.i.d. $U_i \sim \text{Unif}(0, t)$, independent of the $C_i$:
>
> $$
> \begin{aligned}
> E[D_t \mid N_t = n] &= \sum_{i=1}^{n}E[e^{-\alpha S_i}C_i \mid N_t = n] && \text{linearity}\\
> &= \sum_{i=1}^{n}E[e^{-\alpha S_i} \mid N_t = n]\,E[C_i] && C_i \perp (S_i, N_t)\\
> &= \mu\sum_{i=1}^{n}E[e^{-\alpha S_i} \mid N_t = n] && E[C_i] = \mu\\
> &= \mu\,E\Big[\sum_{i=1}^{n}e^{-\alpha U_i}\Big] && \text{unordered uniforms}\\
> &= \mu n\cdot\frac1t\int_0^t e^{-\alpha s}\,ds && U_i \sim \text{Unif}(0, t)\\
> &= \mu n\,\frac{1 - e^{-\alpha t}}{\alpha t}
> \end{aligned}
> $$
>
> Conditioning on $N_t$, with $E[N_t] = \lambda t$,
>
> $$
> \begin{aligned}
> E[D_t] &= E\big[E[D_t \mid N_t]\big] = \mu\,\frac{1 - e^{-\alpha t}}{\alpha t}\,E[N_t] && \text{tower property}\\
> &= \mu\,\frac{1 - e^{-\alpha t}}{\alpha t}\,\lambda t = \frac{\lambda\mu}{\alpha}\left(1 - e^{-\alpha t}\right)
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. (Total Passenger Waiting Time) Suppose that passengers arrive at a station according to a Poisson process with rate $\boldsymbol{\lambda}$. A bus departs at a fixed deterministic time $\boldsymbol{T}$.** *(course notes, Chen's slides)*
>
> **(i) Find the expected total waiting time of all the passengers who get on the bus.**
>
> Let $W = \sum_{i=1}^{N(T)}(T - S_i)$ be the total waiting time. Given $N(T) = n$, the arrival times are the order statistics of $n$ i.i.d. $U_i \sim \text{Unif}(0, T)$:
>
> $$
> \begin{aligned}
> E[W \mid N(T) = n] &= E\Big[\sum_{i=1}^{n}(T - U_i)\Big] && \text{unordered uniforms}\\
> &= n\left(T - \frac T2\right) = \frac{nT}{2} && E[U_i] = \frac T2
> \end{aligned}
> $$
>
> Conditioning on $N(T)$, with $E[N(T)] = \lambda T$,
>
> $$
> \begin{aligned}
> E[W] &= E\big[E[W \mid N(T)]\big] = \frac T2\,E[N(T)] && \text{tower property}\\
> &= \frac T2\cdot\lambda T = \frac{\lambda T^2}{2}
> \end{aligned}
> $$
>
> **(ii) Suppose that an additional bus is scheduled to depart at time $\boldsymbol{t \in (0, T)}$. When should this bus depart so that the total passenger waiting time can be minimized?**
>
> The passengers of $(0, t]$ wait for the bus at $t$. By the **fresh start** at $t$, those of $(t, T]$ form a Poisson process of rate $\lambda$ on a window of length $T - t$ and wait for the bus at $T$. Applying (i) to the two windows,
>
> $$
> \begin{aligned}
> E[W] &= \frac{\lambda t^2}{2} + \frac{\lambda(T - t)^2}{2}\\
> &= \lambda\left(t^2 - Tt + \frac{T^2}{2}\right) && \text{expand}\\
> &= \lambda\left[\left(t - \frac T2\right)^2 + \frac{T^2}{4}\right] && \text{completed square}\\
> &\implies \min_{0 \le t \le T}E[W] = \frac{\lambda T^2}{4} \text{ at } t = \frac T2 && \left(t - \tfrac T2\right)^2 \ge 0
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

## 5. Thinning and Superposition

- ==**Thinning a Poisson variable**== (colouring theorem): $N \sim \text{Poisson}(\lambda)$ objects, each independently of type $i$ w.p. $p_i$, $i = 1, \dots, k$:

  $$
  N_i \sim \text{Poisson}(\lambda p_i), \qquad N_1, \dots, N_k \text{ independent}
  $$

- ==**Thinning a Poisson process**==, each event of type $i$ w.p. $p_i$, independently: the type-$i$ events form **independent** Poisson processes of rates $\lambda p_i$.
- ==**Superposition**==: independent Poisson processes of rates $\lambda_1$, $\lambda_2$ merge into one of rate **$\boldsymbol{\lambda_1 + \lambda_2}$**.
  - each merged event is from process 1 w.p. $p$, independently of the past:

    $$
    p = \frac{\lambda_1}{\lambda_1 + \lambda_2}
    $$

  - **race of two processes**: with $S^j_k$ the $k$-th event of process $j$, $S^1_n < S^2_m$ iff at least $n$ of the first $n + m - 1$ merged events are from process 1:

    $$
    P(S^1_n < S^2_m) = \sum_{k=n}^{n+m-1}\binom{n+m-1}{k}p^k(1-p)^{n+m-1-k}
    $$

> [!TIP]
>
> **Optional: proofs of thinning and superposition**
>
> **Thinning a process**, 2 types w.p. $p$ and $1 - p$: the type-1 counts satisfy the 4 axioms with rate $\lambda p$.
>
> - axiom 1: $N_1(0) \le N(0) = 0$
> - axiom 2: disjoint windows hold disjoint events of $N$, typed independently
> - axioms 3, 4: let $\Delta$ and $\Delta_1$ count the events, and the type-1 events, in $(t, t + h]$. Given $\Delta = i$, exactly 1 is of type 1 w.p. $ip(1 - p)^{i-1} \le 1$. Condition on $\Delta$:
>
> $$
> \begin{aligned}
> P(\Delta_1 = 1) &= \sum_{i=1}^{\infty}P(\Delta_1 = 1 \mid \Delta = i)\,P(\Delta = i) && \text{total probability}\\
> &= \sum_{i=1}^{\infty}ip(1 - p)^{i-1}\,P(\Delta = i)\\
> &= p(\lambda h + o(h)) + o(h) = \lambda ph + o(h) && i \ge 2 \text{ terms} \le P(\Delta \ge 2)\\
> P(\Delta_1 \ge 2) &\le P(\Delta \ge 2) = o(h)
> \end{aligned}
> $$
>
> $N_1 \perp N_2$: thinning a Poisson variable makes their counts in one window independent, and disjoint windows are independent.
>
> **Superposition**: $N = N_1 + N_2$ has $N(0) = 0$, independent increments because $N_1$ and $N_2$ do and are independent, and increments that are sums of independent Poissons:
>
> $$
> N(t + s) - N(s) = [N_1(t + s) - N_1(s)] + [N_2(t + s) - N_2(s)] \sim \text{Poisson}((\lambda_1 + \lambda_2)t)
> $$
>
> By the fresh start the next events of the two processes race as independent exponentials, so process 1 wins w.p. $p$.
>
> **Race**: let $K \sim \text{Bino}(n + m - 1, p)$ count the process-1 events among the first $n + m - 1$ merged ones.
>
> - $K \ge n$: at most $m - 1$ of them are from process 2, so its $m$-th event comes later and $S^1_n < S^2_m$
> - $K \le n - 1$: at least $m$ of them are from process 2, so $S^2_m < S^1_n$

> [!TIP]
>
> **Optional: coupon collecting by Poissonization** ($m$ types, type $j$ w.p. $p_j$, $N$ coupons for a full set)
>
> Collect the coupons at the events of a rate-1 Poisson process. By thinning, the type-$j$ coupons arrive as independent Poisson processes of rates $p_j$, so the first type-$j$ coupon comes at $T_j \sim \text{Expo}(p_j)$, the $T_j$ independent, and the set is complete at $T = \max_{1 \le j \le m}T_j$:
>
> $$
> E[T] = \int_0^\infty P(T > t)\,dt = \int_0^\infty\Big[1 - \prod_{j=1}^{m}\big(1 - e^{-p_jt}\big)\Big]\,dt
> $$
>
> $T$ is the sum of the first $N$ gaps, i.i.d. $\text{Expo}(1)$ and independent of the types, so $E[T] = E[N] \cdot 1$:
>
> $$
> E[N] = \int_0^\infty\Big[1 - \prod_{j=1}^{m}\big(1 - e^{-p_jt}\big)\Big]\,dt
> $$

> [!NOTE]
>
> **Q. Each customer who enters Rebecca's clothing store will purchase a suit with probability $\boldsymbol{p}$.** *(slide example, course notes)*
>
> Let $N \sim \text{Poisson}(\lambda)$ be the number of customers, each buying a suit w.p. $p$, independently. By thinning, the number of suits sold is $N_1 \sim \text{Poisson}(\lambda p)$.
>
> **(a) If the number of customers entering the store is Poisson distributed with parameter $\boldsymbol{\lambda}$, what is the probability that Rebecca does not sell any suits?**
>
> $$
> P(N_1 = 0) = e^{-\lambda p}
> $$
>
> **(b) What is the probability that Rebecca sells $\boldsymbol{k}$ suits?**
>
> $$
> P(N_1 = k) = e^{-\lambda p}\frac{(\lambda p)^k}{k!}, \quad k = 0, 1, \dots
> $$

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
> **Q. If immigrants to area A arrive at a Poisson rate of ten per week, and if each immigrant is of English descent with probability $\boldsymbol{\frac{1}{12}}$, then what is the probability that no people of English descent will emigrate to area A during the month of February?** *(slide example, course notes)*
>
> By thinning, the English immigrants form a Poisson process $N_E$ of rate $10 \cdot \frac{1}{12} = \frac56$ per week. Over the 4 weeks of February, $N_E(4) \sim \text{Poisson}(\frac56 \cdot 4)$:
>
> $$
> P(N_E(4) = 0) = e^{-(5/6) \cdot 4} = e^{-10/3} \approx 0.0357
> $$

> [!NOTE]
>
> **Q. Boyfriends appear to Sarah as a Poisson process with rate $\boldsymbol{\frac{1}{10}}$ (one per ten month). However only $\boldsymbol{\frac14}$ of the boyfriends are willing to marry her. Assume that Sarah accepts the first marriage proposal she receives.** *(slide example)*
>
> By thinning, the proposals form a Poisson process of rate $\frac{1}{10} \cdot \frac14 = \frac{1}{40}$ per month, and $T$ is its first event time.
>
> **(a) What is the distribution of $\boldsymbol{T}$, the waiting time for the marriage of Sarah?**
>
> $$
> T \sim \text{Expo}\left(\frac{1}{40}\right)
> $$
>
> **(b) And $\boldsymbol{E[T]}$?**
>
> $$
> E[T] = 40 \text{ months}
> $$

> [!NOTE]
>
> **Q. Customers arrive at a department store according to a Poisson process with rate 20 per hour. Suppose that the probability that a customer buys something is $\boldsymbol{p = 0.3}$.** *(course notes)*
>
> By thinning, the sales form a Poisson process $N_1$ of rate $20 \times 0.3 = 6$ per hour.
>
> **Determine (i) the expected number of sales made during an eight-hour business day;**
>
> Since $N_1(8) \sim \text{Poisson}(48)$,
>
> $$
> E[N_1(8)] = 8 \times 6 = 48
> $$
>
> **(ii) the probability that 10 or more sales are made in a period of one hour.**
>
> Since $N_1(1) \sim \text{Poisson}(6)$,
>
> $$
> \begin{aligned}
> P(N_1(1) \ge 10) &= 1 - \sum_{k=0}^{9}e^{-6}\frac{6^k}{k!}\\
> &= 1 - e^{-6}(1 + 6 + 18 + 36 + 54 + 64.8 + 64.8 + 55.54 + 41.66 + 27.77)\\
> &= 1 - 369.57\,e^{-6} \approx 1 - 0.9161 = 0.0839
> \end{aligned}
> $$
>
> The course notes' 0.0426 is $P(N_1(1) \ge 11)$.

> [!NOTE]
>
> **Q. Travelers visit the gift store at a Poisson rate of 10 per minute. Suppose that 20 percent of travelers who visit the store are Chinese.**
>
> **Suppose Amy arrives at this point at 10:00am and observes no travellers at that moment.**
>
> **(remark: it is ok to leave expressions like $\boldsymbol{e^x}$ in your answers).** *(2022 midterm)*
>
> By thinning, the Chinese and other travelers form independent Poisson processes $N_C$, $N_O$ of rates $10 \times 0.2 = 2$ and $10 \times 0.8 = 8$ per minute. Time is in minutes after 10:00.
>
> **(a) What is the probability that at least one traveler visits the store in 1 minute? What's the probability that at least one Chinese traveler visit the store in 3 minutes?**
>
> Since $N(1) \sim \text{Poisson}(10)$ and $N_C(3) \sim \text{Poisson}(2 \cdot 3)$,
>
> $$
> \begin{aligned}
> P(N(1) \ge 1) &= 1 - P(N(1) = 0) = 1 - e^{-10}\\
> P(N_C(3) \ge 1) &= 1 - P(N_C(3) = 0) = 1 - e^{-6}
> \end{aligned}
> $$
>
> **(b) What is the mean time until the 5th traveler visits the store? What is the mean time until the 10th Chinese traveler visit the store?**
>
> Since $S_n \sim \text{Gamma}(n, 10)$ for all travelers and $S^C_n \sim \text{Gamma}(n, 2)$ for the Chinese ones,
>
> $$
> \begin{aligned}
> E[S_5] &= \frac{5}{10} = \frac12 \text{ minute}\\
> E[S^C_{10}] &= \frac{10}{2} = 5 \text{ minutes}
> \end{aligned}
> $$
>
> **(c) Given that 5 Chinese travelers have visited the store before 10:05am, what is the expected number of travelers who visit the store in that time?**
>
> Since $N(5) = N_C(5) + N_O(5)$ and $N_O$ is independent of $N_C$,
>
> $$
> \begin{aligned}
> E[N(5) \mid N_C(5) = 5] &= 5 + E[N_O(5) \mid N_C(5) = 5]\\
> &= 5 + E[N_O(5)] && N_O \perp N_C\\
> &= 5 + 8 \cdot 5 = 45
> \end{aligned}
> $$
>
> **(d) Given that 3 Chinese travelers have visited the store before 10:05am, what is the (conditional) probability that by 10:02am, only one traveler visit the store?**
>
> Given $N_C(5) = 3$, $N_C(2) \sim \text{Bino}(3, \frac25)$, independent of $N_O(2) \sim \text{Poisson}(16)$. One traveler by 10:02 is one Chinese and no other, or no Chinese and one other:
>
> $$
> \begin{aligned}
> &P(N(2) = 1 \mid N_C(5) = 3)\\
> &= P(N_C(2) = 1 \mid N_C(5) = 3)\,P(N_O(2) = 0)\\
> &\quad + P(N_C(2) = 0 \mid N_C(5) = 3)\,P(N_O(2) = 1) && N_O \perp N_C\\
> &= 3 \cdot \tfrac25\left(\tfrac35\right)^2e^{-16} + \left(\tfrac35\right)^3 \cdot 16e^{-16} && \text{the pmfs}\\
> &= \tfrac{54}{125}e^{-16} + \tfrac{432}{125}e^{-16} = \tfrac{486}{125}e^{-16}
> \end{aligned}
> $$
>
> **(e) Given that 5 Chinese travelers have visited the store before 10:05am, what is the expected time until the 6th Chinese traveler visit the store?**
>
> By the **fresh start** at time 5, the wait for the next Chinese traveler is $\text{Expo}(2)$, independent of $N_C(5)$:
>
> $$
> \begin{aligned}
> P(S^C_6 - 5 > u \mid N_C(5) = 5) &= P(N_C(5 + u) - N_C(5) = 0) = e^{-2u} && \text{independent increments}\\
> E[S^C_6 \mid N_C(5) = 5] &= 5 + \frac12 = \frac{11}{2} \text{ minutes} && E[\text{Expo}(2)] = \frac12
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. Assume that:**
>
> - **nonnegative offers to buy an item that you want to sell arrive according to a P.P. with rate $\boldsymbol{\lambda}$;**
> - **each offer is the value of a continuous r.v. $\boldsymbol{X}$ having density function $\boldsymbol{f(x)}$;**
> - **once the offer is presented to you, you must either accept it or reject it and wait for the next offer;**
> - **you incur costs at a rate $\boldsymbol{c}$ per unit time until the item is sold;**
> - **your objective is to maximise your expected total return, where the total return is equal to the amount received minus the total cost incurred;**
> - **you employ the policy of accepting the first offer that is greater than some specified value $\boldsymbol{y}$. (Such a type of policy, which we call a $\boldsymbol{y}$-policy, can be shown to be optimal.)**
>
> **What is the best value of $\boldsymbol{y}$?** *(slide example, Chen's slides)*
>
> By thinning, the offers above $y$ form a Poisson process of rate $\lambda\bar F(y)$, $\bar F(y) = P(X > y)$. Let $T_1$ be the wait for the first of them, and $g(y)$ the expected total return.
>
> The amount received is distributed as $X \mid X > y$, with density $\frac{f(x)}{\bar F(y)}$ for $x > y$, and $T_1 \sim \text{Expo}(\lambda\bar F(y))$:
>
> $$
> \begin{aligned}
> g(y) &= E[X \mid X > y] - c\,E[T_1] && \text{return} = X - cT_1\\
> &= \frac{1}{\bar F(y)}\int_y^\infty xf(x)\,dx - \frac{c}{\lambda\bar F(y)} && \text{two means}\\
> &= \frac{1}{\bar F(y)}\left[\int_y^\infty xf(x)\,dx - \frac c\lambda\right]
> \end{aligned}
> $$
>
> Differentiating by the quotient rule, with $\frac{d}{dy}\int_y^\infty xf(x)\,dx = -yf(y)$, $\bar F' = -f$ and $a^+ = \max(a, 0)$,
>
> $$
> \begin{aligned}
> g'(y) &= \frac{-yf(y)\,\bar F(y) + f(y)\left[\int_y^\infty xf(x)\,dx - \frac c\lambda\right]}{\bar F(y)^2} && \text{quotient rule}\\
> &= \frac{f(y)}{\bar F(y)^2}\left[\int_y^\infty xf(x)\,dx - y\int_y^\infty f(x)\,dx - \frac c\lambda\right] && \bar F(y) = \int_y^\infty f(x)\,dx\\
> &= \frac{f(y)}{\bar F(y)^2}\left[\int_y^\infty (x - y)f(x)\,dx - \frac c\lambda\right]\\
> &= \frac{f(y)}{\bar F(y)^2}\,\varphi(y) && \varphi(y) = E[(X - y)^+] - \tfrac c\lambda
> \end{aligned}
> $$
>
> Since $\varphi'(y) = -\bar F(y) \le 0$, $\varphi$ decreases from $\varphi(0) = E[X] - \frac c\lambda$ to $-\frac c\lambda$, so $g$ increases while $\varphi > 0$ and then decreases:
>
> $$
> y^* = \begin{cases}0 \text{ (accept any offer)}, & E[X] < \frac c\lambda\\ \text{the root of } E[(X - y)^+] = \frac c\lambda, & E[X] \ge \frac c\lambda\end{cases}
> $$
>
> In the second case, the best expected return equals the threshold:
>
> $$
> \begin{aligned}
> \int_{y^*}^\infty (x - y^*)f(x)\,dx = \frac c\lambda &\iff \int_{y^*}^\infty xf(x)\,dx - \frac c\lambda = y^*\bar F(y^*) && \text{expand}\\
> &\iff g(y^*) = y^* && {} \mathbin{÷} \bar F(y^*)
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. Consider two types of insurance claims: car and home. Suppose that (i) # of car insurance claims: Poisson process with rate 20 per day; (ii) # of home insurance claims: Poisson process with rate 5 per day; (iii) The two processes are independent. Calculate $\boldsymbol{P(\textbf{more than 800 claims in a 30-day period})}$.** *(course notes)*
>
> By superposition, all claims form a Poisson process of rate $20 + 5 = 25$ per day, so $N(30) \sim \text{Poisson}(750)$. Approximating $N(30)$ by $\text{N}(750, 750)$,
>
> $$
> \begin{aligned}
> P(N(30) > 800) &= 1 - P(N(30) \le 800)\\
> &\approx 1 - \Phi\left(\frac{800.5 - 750}{\sqrt{750}}\right) && \text{continuity correction}\\
> &= 1 - \Phi\left(\frac{50.5}{27.39}\right) = 1 - \Phi(1.84) && \text{standardize}\\
> &= 1 - 0.9671 = 0.0329 && \text{table}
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

> [!NOTE]
>
> **Q. Patients arrive at a clinic according to a Poisson process with rate $\boldsymbol{\lambda}$ per hour. Independently, each patient is either male with probability $\boldsymbol{p}$ or female with probability $\boldsymbol{1 - p}$.** *(Tut 6)*
>
> **(a) Let $\boldsymbol{N(t)}$ be the total number of arrivals by time $\boldsymbol{t}$. Write the distribution of $\boldsymbol{N(t)}$ and its mean and variance.**
>
> $$
> N(t) \sim \text{Poisson}(\lambda t), \qquad E[N(t)] = \mathrm{Var}(N(t)) = \lambda t
> $$
>
> **(b) Let $\boldsymbol{M(t)}$ and $\boldsymbol{F(t)}$ be the numbers of male and female arrivals by time $\boldsymbol{t}$. Show that $\boldsymbol{M(t)}$ and $\boldsymbol{F(t)}$ are independent Poisson random variables with means $\boldsymbol{\lambda pt}$ and $\boldsymbol{\lambda(1 - p)t}$, respectively.**
>
> Let $n = a + b$. Since $\{M(t) = a, F(t) = b\} = \{N(t) = n, M(t) = a\}$ and $M(t) \mid N(t) = n \sim \text{Bino}(n, p)$,
>
> $$
> \begin{aligned}
> P(M(t) = a, F(t) = b) &= P(N(t) = n)\,P(M(t) = a \mid N(t) = n) && \text{multiplication rule}\\
> &= e^{-\lambda t}\frac{(\lambda t)^n}{n!}\cdot\frac{n!}{a!\,b!}p^a(1-p)^b && \text{two pmfs}\\
> &= e^{-\lambda pt}e^{-\lambda(1-p)t}\frac{(\lambda t)^a(\lambda t)^b}{a!\,b!}p^a(1-p)^b && \text{regroup}\\
> &= e^{-\lambda pt}\frac{(\lambda pt)^a}{a!} \cdot e^{-\lambda(1-p)t}\frac{(\lambda(1-p)t)^b}{b!}
> \end{aligned}
> $$
>
> This is the product of the $\text{Poisson}(\lambda pt)$ and $\text{Poisson}(\lambda(1-p)t)$ pmfs, so $M(t)$ and $F(t)$ are independent with these laws.
>
> **(c) Let $\boldsymbol{T_1}$ be the arrival time of the first patient. Find $\boldsymbol{P(T_1 > t)}$ and identify the distribution of $\boldsymbol{T_1}$.**
>
> The first arrival comes after $t$ iff there is none by $t$:
>
> $$
> P(T_1 > t) = P(N(t) = 0) = e^{-\lambda t} \implies T_1 \sim \text{Expo}(\lambda)
> $$
>
> **(d) Given that the first patient is male, what is the conditional distribution of his arrival time? Explain.**
>
> Let $X_M \sim \text{Expo}(\lambda p)$ and $X_F \sim \text{Expo}(\lambda(1 - p))$ be the first male and female arrival times, independent by thinning, so that $T_1 = \min(X_M, X_F)$ and the first patient is male iff $X_M < X_F$:
>
> $$
> \begin{aligned}
> P(T_1 > t \mid X_M < X_F) &= P(T_1 > t) && \text{winner} \perp \text{minimum}\\
> &= e^{-\lambda t} && T_1 \sim \text{Expo}(\lambda p + \lambda(1 - p))\\
> \implies T_1 \mid X_M < X_F &\sim \text{Expo}(\lambda)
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

## 6. Compound Poisson Process

- ==**Compound Poisson process**==, with $Y_i$ i.i.d. and independent of $N$ (fans arriving by bus, money spent by customers, total claims):

  $$
  X(t) = \sum_{i=1}^{N(t)}Y_i \implies E[X(t)] = \lambda t\,E[Y], \qquad \mathrm{Var}(X(t)) = \lambda t\,E[Y^2]
  $$

- **Large $\boldsymbol{t}$**: by the CLT,

  $$
  X(t) \approx \text{N}(\lambda t\,E[Y], \ \lambda t\,E[Y^2])
  $$

  With the continuity correction for integer values: $x \pm 0.5$ in place of $x$.

> [!TIP]
>
> **Optional: proof of the moments**
>
> Condition on $N(t)$, with $E[N(t)] = \mathrm{Var}(N(t)) = \lambda t$. Given $N(t) = n$, $X(t) = Y_1 + \cdots + Y_n$, and the $Y_i$ are i.i.d. and independent of $N(t)$:
>
> $$
> \begin{aligned}
> E[X(t) \mid N(t) = n] &= n\,E[Y] && Y_i \perp N(t)\\
> \mathrm{Var}(X(t) \mid N(t) = n) &= n\,\mathrm{Var}(Y) && Y_i \perp N(t), \text{ i.i.d.}\\
> E[X(t)] &= E\big[N(t)\,E[Y]\big] = \lambda t\,E[Y] && \text{tower property}\\
> \mathrm{Var}(X(t)) &= E\big[N(t)\,\mathrm{Var}(Y)\big] + \mathrm{Var}\big(N(t)\,E[Y]\big) && \text{conditional variance}\\
> &= \lambda t\,\mathrm{Var}(Y) + \lambda t\,(E[Y])^2 = \lambda t\,E[Y^2] && \mathrm{Var}(Y) = E[Y^2] - (E[Y])^2
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. Suppose that families migrate to an area at a Poisson rate $\boldsymbol{\lambda = 2}$ per week; the number of people in each family is independent and takes on the values of 1, 2, 3, 4 with respective probabilities $\boldsymbol{\frac16, \frac13, \frac13, \frac16}$.** *(slide example, course notes, Chen's slides)*
>
> **1. What is the expected value and variance of the number of individuals migrating to this area during a fixed five-week period?**
>
> For the size $Y$ of a family,
>
> $$
> \begin{aligned}
> E[Y] &= 1\cdot\frac16 + 2\cdot\frac13 + 3\cdot\frac13 + 4\cdot\frac16 = \frac{1 + 4 + 6 + 4}{6} = \frac{15}{6} = \frac52\\
> E[Y^2] &= 1\cdot\frac16 + 4\cdot\frac13 + 9\cdot\frac13 + 16\cdot\frac16 = \frac{1 + 8 + 18 + 16}{6} = \frac{43}{6}
> \end{aligned}
> $$
>
> For the compound Poisson process $X$ of individuals, with $\lambda t = 2 \cdot 5 = 10$,
>
> $$
> \begin{aligned}
> E[X(5)] &= \lambda t\,E[Y] = 10 \cdot \frac52 = 25\\
> \mathrm{Var}(X(5)) &= \lambda t\,E[Y^2] = 10 \cdot \frac{43}{6} = \frac{430}{6} = \frac{215}{3}
> \end{aligned}
> $$
>
> **2. Find the approximate probability that at least 240 people migrate to the area within the next 50 weeks.**
>
> As in 1, now with $\lambda t = 2 \cdot 50 = 100$,
>
> $$
> \begin{aligned}
> E[X(50)] &= \lambda t\,E[Y] = 100 \cdot \frac52 = 250\\
> \mathrm{Var}(X(50)) &= \lambda t\,E[Y^2] = 100 \cdot \frac{43}{6} = \frac{2150}{3}, \qquad \sqrt{\tfrac{2150}{3}} = 26.77
> \end{aligned}
> $$
>
> Approximating $X(50)$ by $\text{N}(250, \frac{2150}{3})$,
>
> $$
> \begin{aligned}
> P(X(50) \ge 240) &\approx 1 - \Phi\Big(\frac{240 - 250}{26.77}\Big) && \text{standardize}\\
> &= 1 - \Phi(-0.3735) = \Phi(0.3735) && \Phi(-z) = 1 - \Phi(z)\\
> &\approx 0.6456 && \text{table}
> \end{aligned}
> $$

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

## 7. Non-homogeneous Poisson Process

### 7.1 Intensity Function

- ==**Non-homogeneous Poisson process**== with intensity $\lambda(t)$, ==**mean value function**== $m(t) = \int_0^t\lambda(u)\,du$: $N(0) = 0$, independent increments, and

  $$
  N(t) - N(s) \sim \text{Poisson}(m(t) - m(s)) = \text{Poisson}\Big(\int_s^t\lambda(u)\,du\Big)
  $$

- **Given $\boldsymbol{N(t) = n}$**: the event times are the order statistics of $n$ i.i.d. variables with density

  $$
  \frac{\lambda(x)}{m(t)}, \qquad 0 < x < t
  $$

> [!TIP]
>
> **Optional: the small-window definition**
>
> $$
> \begin{aligned}
> P(N(t + h) - N(t) = 1) &= \lambda(t)h + o(h)\\
> P(N(t + h) - N(t) \ge 2) &= o(h)
> \end{aligned}
> $$
>
> with $N(0) = 0$ and independent increments. The increments are non-stationary: their law depends on $s$ and $t$, not only on $t - s$.
>
> **It implies the Poisson law.** Cut $(s, t]$ into $n$ bins of width $h = \frac{t - s}{n}$, with left ends $a_i = s + (i - 1)h$, $i = 1, \dots, n$. The bin counts are independent, and bin $i$ holds 1 event w.p. $\lambda(a_i)h + o(h)$, more w.p. $o(h)$: nearly $\text{Bern}(p_i)$, $p_i = \lambda(a_i)h$. As $n \to \infty$, $\max_{1 \le i \le n}p_i \to 0$ and
>
> $$
> \sum_{i=1}^{n}p_i = \sum_{i=1}^{n}\lambda(a_i)h \to \int_s^t\lambda(u)\,du
> $$
>
> A sum of independent $\text{Bern}(p_i)$ with $\max_{1 \le i \le n}p_i \to 0$ and $\sum_{i=1}^{n}p_i \to \mu$ tends to $\text{Poisson}(\mu)$, so $N(t) - N(s) \sim \text{Poisson}\big(\int_s^t\lambda(u)\,du\big)$.

> [!NOTE]
>
> **Q. Siegbert runs a hot dog stand that opens at 8 a.m.:**
>
> - **From 8 until 11 a.m. customers seem to arrive, on the average, at a steadily increasing rate that starts with an initial rate of 5 customers per hour at 8 a.m. and reaches a maximum of 20 customers per hour at 11 a.m.**
> - **From 11 a.m. until 1 p.m. the (average) rate seems to remain constant at 20 customers per hour.**
> - **However, the (average) arrival rate then drops steadily from 1 p.m. until closing time at 5 p.m. at which time it has the value of 12 customers per hour.** *(slide example, Chen's slides)*
>
> **(a) If we assume that the numbers of customers arriving at Siegbert's stand during disjoint time periods are independent, then what is a good probability model for the preceding?**
>
> A non-homogeneous Poisson process with intensity, for $t$ in hours after 8 a.m.,
>
> $$
> \lambda(t) = \begin{cases}5 + 5t, & 0 \le t \le 3\\ 20, & 3 < t \le 5\\ 20 - 2(t - 5), & 5 < t \le 9\end{cases}
> $$
>
> **(b) What is the probability that no customers arrive between 8:30 a.m. and 9:30 a.m. on Monday morning?**
>
> The count $N(1.5) - N(0.5)$ is $\text{Poisson}(m(1.5) - m(0.5))$, with
>
> $$
> \begin{aligned}
> m(1.5) - m(0.5) &= \int_{0.5}^{1.5}(5 + 5u)\,du = \left[5u + \frac52u^2\right]_{0.5}^{1.5}\\
> &= (7.5 + 5.625) - (2.5 + 0.625) = 10\\
> P(N(1.5) - N(0.5) = 0) &= e^{-10}
> \end{aligned}
> $$
>
> **(c) What is the expected number of arrivals in this period?**
>
> Since $N(1.5) - N(0.5) \sim \text{Poisson}(10)$,
>
> $$
> E[N(1.5) - N(0.5)] = m(1.5) - m(0.5) = 10
> $$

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
> **Q. Customers arrive at a coffee shop according to a non-homogeneous Poisson process. The shop opens at 7 AM. The arrival rate (per hour) is a function of time $\boldsymbol{t}$ (in hours after 7 AM):** *(Tut 12)*
>
> $$
> \lambda(t) = \begin{cases}10, & 0 \le t < 1\\ 10 + 5(t - 1), & 1 \le t < 3\\ 20, & 3 \le t < 4\\ 0, & t \ge 4 \ \text{(shop closes at 11 AM)}\end{cases}
> $$
>
> **(a) Sketch the intensity function $\boldsymbol{\lambda(t)}$ for $\boldsymbol{0 \le t \le 4}$. Explain in words what this model represents about customer arrivals.**
>
> <img src="assets/chap3-tut12-rate.svg" alt="intensity function" />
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

### 7.2 Time-Dependent Types

- **An event at time $\boldsymbol{s}$ is of type $\boldsymbol{i}$ w.p. $\boldsymbol{P_i(s)}$**, independently of the other events: $N_1(t), \dots, N_k(t)$ are **independent**, with

  $$
  N_i(t) \sim \text{Poisson}\Big(\lambda\int_0^tP_i(s)\,ds\Big)
  $$

  - the type-$i$ events form a non-homogeneous Poisson process with intensity $\lambda P_i(s)$
  - for a non-homogeneous $N$ with intensity $\lambda(s)$:

    $$
    N_i(t) \sim \text{Poisson}\Big(\int_0^t\lambda(s)P_i(s)\,ds\Big), \text{ independent}
    $$

> [!TIP]
>
> **Optional: proof of the time-dependent types**
>
> Given $N(t) = n$, the unordered event times are i.i.d. $U \sim \text{Unif}(0, t)$. Condition on one event's time $U$:
>
> $$
> p_i = P(\text{type } i) = \int_0^tP(\text{type } i \mid U = s)\,\frac1t\,ds = \frac1t\int_0^tP_i(s)\,ds
> $$
>
> where, inside, $P(\text{type } i \mid U = s) = P_i(s)$. The types of different events are independent, so thinning $N(t) \sim \text{Poisson}(\lambda t)$ makes $N_1(t), \dots, N_k(t)$ independent with
>
> $$
> N_i(t) \sim \text{Poisson}(\lambda tp_i) = \text{Poisson}\Big(\lambda\int_0^tP_i(s)\,ds\Big)
> $$
>
> For a non-homogeneous $N$, an event time given $N(t)$ has density $\frac{\lambda(s)}{m(t)}$ instead of $\frac1t$:
>
> $$
> \begin{aligned}
> p_i &= \frac{1}{m(t)}\int_0^t\lambda(s)P_i(s)\,ds\\
> \implies N_i(t) &\sim \text{Poisson}(m(t)\,p_i) = \text{Poisson}\Big(\int_0^t\lambda(s)P_i(s)\,ds\Big)
> \end{aligned}
> $$

> [!TIP]
>
> **Optional: sampling** a non-homogeneous Poisson process on $[0, T]$, two ways
>
> 1. **thinning**: with $\lambda(t) \le \lambda$ on $[0, T]$, draw a rate-$\lambda$ Poisson process and keep each arrival $S_i$ w.p. $\frac{\lambda(S_i)}{\lambda}$
>
>    → the kept events have intensity $\lambda\cdot\frac{\lambda(s)}{\lambda} = \lambda(s)$
>
> 2. draw $N \sim \text{Poisson}(m(T))$, then $N$ i.i.d. times with density $\frac{\lambda(t)}{m(T)}$ on $(0, T)$, and output them sorted

> [!NOTE]
>
> **Q. The capital of a bank grows proportionally with time $\boldsymbol{t}$: at time $\boldsymbol{t}$, the bank holds $\boldsymbol{ct}$ units of capital, where $\boldsymbol{c}$ is a positive constant.**
>
> **The bank has to undergo stress tests, which occur according to a Poisson process with rate $\boldsymbol{\lambda}$. The bank passes a stress test if it holds at least a certain amount of capital at the moment of the test.**
>
> **The required amounts of capitals are independently distributed as Pareto distribution, with probability density function given by $\boldsymbol{f(y) = \frac{24}{(2 + y)^4}}$, $\boldsymbol{y > 0}$.** *(slide example)*
>
> **(a) Suppose that a stress test occurs at time $\boldsymbol{s}$. Determine the probability that the bank fails this stress test.**
>
> Let $Y$ be the required amount, with density $f$. A test at time $s$ is failed, type 1, iff $Y > cs$:
>
> $$
> \begin{aligned}
> P_1(s) = P(Y > cs) &= \int_{cs}^\infty \frac{24}{(2 + y)^4}\,dy\\
> &= \left[-\frac{8}{(2 + y)^3}\right]_{cs}^{\infty} = \frac{8}{(2 + cs)^3}
> \end{aligned}
> $$
>
> **(b) Let $\boldsymbol{N(t)}$ denote the number of stress tests the bank fails before time $\boldsymbol{t}$. Find the distribution of $\boldsymbol{N(t)}$.**
>
> By time-dependent types, $N(t) \sim \text{Poisson}(m(t))$, with
>
> $$
> \begin{aligned}
> m(t) &= \lambda\int_0^tP_1(s)\,ds = \int_0^t \frac{8\lambda}{(2 + cs)^3}\,ds\\
> &= \frac{8\lambda}{c}\int_2^{2 + ct}\frac{du}{u^3} && u = 2 + cs, \ du = c\,ds\\
> &= \frac{8\lambda}{c}\left[-\frac{1}{2u^2}\right]_2^{2 + ct} = \frac{8\lambda}{c}\left(\frac18 - \frac{1}{2(2 + ct)^2}\right)\\
> &= \frac{\lambda}{c}\left[1 - \frac{4}{(2 + ct)^2}\right]
> \end{aligned}
> $$
>
> **(c) Determine the probability that the bank can pass all the stress tests which have ever occurred.**
>
> The events $\{N(t) = 0\}$ shrink as $t$ grows, so
>
> $$
> \begin{aligned}
> P(N(t) = 0 \text{ for all } t) &= \lim_{t\to\infty}P(N(t) = 0) = \lim_{t\to\infty}e^{-m(t)}\\
> &= e^{-\lambda/c} && \frac{4}{(2 + ct)^2} \to 0
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. (Tracking the Number of HIV Infections) Let us suppose that individuals contract the HIV virus in accordance with a Poisson process whose rate $\boldsymbol{\lambda}$ is unknown. Suppose that an individual who becomes infected at time $\boldsymbol{s}$ will show AIDS symptoms by time $\boldsymbol{t}$ with a probability $\boldsymbol{G(t - s)}$, where $\boldsymbol{G(\cdot)}$ is known.**
>
> **Let $\boldsymbol{N_1(t)}$ denote the number of individuals who have shown symptoms of the disease by time $\boldsymbol{t}$. Also, let $\boldsymbol{N_2(t)}$ denote the number who are HIV positive but have not yet shown any symptoms by time $\boldsymbol{t}$.** *(course notes)*
>
> **(a) Estimate $\boldsymbol{N_2(t)}$, the number of individuals infected but without any outward symptoms at time $\boldsymbol{t}$, from the number $\boldsymbol{n_1}$ who have exhibited symptoms by time $\boldsymbol{t}$.**
>
> An infection at $s$ is of type 1 w.p. $P_1(s) = G(t - s)$, else of type 2, so by time-dependent types $N_1(t)$ and $N_2(t)$ are independent Poisson:
>
> $$
> \begin{aligned}
> E[N_1(t)] &= \lambda\int_0^t G(t - s)\,ds\\
> &= \lambda\int_t^0 G(u)\,(-du) = \lambda\int_0^t G(u)\,du && u = t - s, \ du = -ds\\
> E[N_2(t)] &= \lambda\int_0^t [1 - G(t - s)]\,ds = \lambda\int_0^t [1 - G(u)]\,du && \text{the same } u
> \end{aligned}
> $$
>
> Setting the observed count $n_1$ equal to $E[N_1(t)]$,
>
> $$
> \begin{aligned}
> \hat\lambda &= \frac{n_1}{\int_0^t G(u)\,du}\\
> \hat N_2(t) &= \hat\lambda\int_0^t [1 - G(u)]\,du = n_1\frac{\int_0^t [1 - G(u)]\,du}{\int_0^t G(u)\,du}
> \end{aligned}
> $$
>
> **(b) Suppose that $\boldsymbol{G}$ is exponential with mean $\boldsymbol{\mu}$. If $\boldsymbol{t = 16}$ years, $\boldsymbol{\mu = 10}$ years, and $\boldsymbol{n_1 = 2200}$ thousand, estimate the number of infected but symptomless individuals at time 16.**
>
> With $1 - G(u) = e^{-u/\mu}$:
>
> $$
> \begin{aligned}
> \int_0^t [1 - G(u)]\,du &= \int_0^t e^{-u/\mu}\,du = \left[-\mu e^{-u/\mu}\right]_0^t = \mu(1 - e^{-t/\mu})\\
> \int_0^t G(u)\,du &= t - \int_0^t [1 - G(u)]\,du = t - \mu(1 - e^{-t/\mu})\\
> \hat N_2(t) &= \frac{n_1\mu(1 - e^{-t/\mu})}{t - \mu(1 - e^{-t/\mu})}
> \end{aligned}
> $$
>
> With $t = 16$, $\mu = 10$, $n_1 = 2200$ (thousand) and $1 - e^{-1.6} = 0.79810$:
>
> $$
> \hat N_2(16) = \frac{2200 \cdot 10 \cdot 0.79810}{16 - 10 \cdot 0.79810} = \frac{17558.2}{8.0190} \approx 2189.6 \text{ thousand}
> $$
>
> The course notes' 218.96 thousand is the estimate for Ross's $n_1 = 220$ thousand.

> [!NOTE]
>
> **Q. Suppose cars enter a one-way infinite-lane highway with Poisson rate $\boldsymbol{\lambda = 1}$.**
>
> **The time spent by each car on the highway is independent of each other and satisfies an exponential distribution with rate $\boldsymbol{\mu = 1}$.** *(2023 midterm)*
>
> Car $i$ enters at $S_i$ and stays $Y_i$. The gap $T_2 = S_2 - S_1$ and the $Y_i$ are i.i.d. $\text{Expo}(1)$.
>
> **(a) Calculate the probability that the first car to enter the highway will leave the highway earlier than the second car to enter the highway.**
>
> Given $Y_1 > T_2$, the **strong memoryless property** at $T = T_2$, independent of $Y_1$, restarts $Y_1 - T_2$ as an $\text{Expo}(1)$, independent of $Y_2$:
>
> $$
> \begin{aligned}
> &P(S_1 + Y_1 < S_2 + Y_2)\\
> &= 1 - P(Y_1 > T_2 + Y_2) && S_2 = S_1 + T_2\\
> &= 1 - P(Y_1 > T_2)\,P(Y_1 - T_2 > Y_2 \mid Y_1 > T_2) && \text{multiplication rule}\\
> &= 1 - P(Y_1 > T_2)\,P(Y_1 > Y_2) && \text{strong memoryless}\\
> &= 1 - \tfrac12 \cdot \tfrac12 = \tfrac34 && \text{race, twice}
> \end{aligned}
> $$
>
> The detailed solution also accepts $P(Y_1 < T_2) = \frac12$, read as leaving before the second car enters.
>
> **(b) Let car A be the $\boldsymbol{i}$-th car entering the highway. Calculate the expectation of the time at which car A leaves the highway.**
>
> Since $S_i \sim \text{Gamma}(i, \lambda)$ and $Y_i \sim \text{Expo}(\mu)$,
>
> $$
> E[S_i + Y_i] = \frac{i}{\lambda} + \frac{1}{\mu} = i + 1
> $$
>
> **Now suppose there are two cars having entered the highway by time $\boldsymbol{t = 1}$.**
>
> **(c) What's the expected number of cars that enter the highway before time $\boldsymbol{t = 1}$ but on the highway at time $\boldsymbol{t = 2}$.**
>
> Given $N(1) = 2$, the entry times are the order statistics of $U_1, U_2$ i.i.d. $\text{Unif}(0, 1)$, independent of the $Y_i$. The count still on at time 2 ignores the order:
>
> $$
> \begin{aligned}
> K &\overset{d}{=} \sum_{i=1}^{2}\mathbf 1\{U_i + Y_i > 2\}\\
> E[K \mid N(1) = 2] &= 2P(U_1 + Y_1 > 2) && \text{linearity}\\
> P(U_1 + Y_1 > 2 \mid U_1 = u) &= P(Y_1 > 2 - u \mid U_1 = u)\\
> &= P(Y_1 > 2 - u) = e^{-(2 - u)} && Y_1 \perp U_1\\
> \implies E[K \mid N(1) = 2] &= 2\int_0^1 e^{-(2 - u)}\,du = 2e^{-2}\left[e^u\right]_0^1 && \text{conditioning on } U_1\\
> &= 2e^{-2}(e - 1) = 2\left(e^{-1} - e^{-2}\right) \approx 0.465
> \end{aligned}
> $$
>
> **(d) What's the expected number of cars that enter the highway after time $\boldsymbol{t = 1}$ but on the highway at time $\boldsymbol{t = 2}$.**
>
> Entries in $(1, 2]$ are independent of $N(1)$, by disjoint windows. Given $N(2) - N(1) = n$, their entry times are i.i.d. $U_i \sim \text{Unif}(1, 2)$, so the count $K'$ still on at time 2 is the sum of (c) with $n$ terms:
>
> $$
> \begin{aligned}
> E[K' \mid N(2) - N(1) = n] &= n\,P(U_1 + Y_1 > 2) && \text{linearity}\\
> P(U_1 + Y_1 > 2) &= \int_1^2 e^{-(2 - u)}\,du && \text{conditioning on } U_1\\
> &= e^{-2}\left[e^u\right]_1^2 = 1 - e^{-1}\\
> \implies E[K'] &= E[N(2) - N(1)]\left(1 - e^{-1}\right) && \text{tower property}\\
> &= 1 - e^{-1} \approx 0.632 && \lambda = 1
> \end{aligned}
> $$
>
> **(e) What's the expected number of cars on the highway at time $\boldsymbol{t = 2}$.**
>
> Adding (c) and (d),
>
> $$
> \begin{aligned}
> 2\left(e^{-1} - e^{-2}\right) + 1 - e^{-1} &= 1 + 2e^{-1} - e^{-1} - 2e^{-2}\\
> &= 1 + e^{-1} - 2e^{-2} \approx 1.097
> \end{aligned}
> $$
>
> The short key's (c)–(e), $2 + 2e^{-2} - 2e^{-1}$, $e^{-1}$ and $2 + 2e^{-2} - e^{-1}$, count the cars that have left by time 2, not those still on it. The detailed solution derives the answers above.

> [!NOTE]
>
> **Q. (An Infinite Server Queue) Suppose that customers arrive at a service station in accordance with a Poisson process with rate $\boldsymbol{\lambda}$. Upon arrival the customer is immediately served by one of an infinite number of possible servers, and the service times are assumed to be independent with a common distribution $\boldsymbol{G}$.** *(Chen's slides)*
>
> Classify each customer by its arrival time $y$, and let $\bar G = 1 - G$.
>
> **(a) What is the distribution of $\boldsymbol{X(t)}$, the number of customers that have completed service by time $\boldsymbol{t}$?**
>
> A customer arriving at $y \le t$ has completed service by $t$ iff its service time is at most $t - y$, w.p. $G(t - y)$:
>
> $$
> \begin{aligned}
> X(t) &\sim \text{Poisson}\Big(\lambda\int_0^tG(t - y)\,dy\Big) && \text{time-dependent types}\\
> &= \text{Poisson}\Big(\lambda\int_0^tG(u)\,du\Big) && u = t - y
> \end{aligned}
> $$
>
> **(b) What is the distribution of $\boldsymbol{Y(t)}$, the number of customers that are being served at time $\boldsymbol{t}$?**
>
> A customer arriving at $y \le t$ is still in service at $t$ w.p. $\bar G(t - y)$:
>
> $$
> \begin{aligned}
> Y(t) &\sim \text{Poisson}\Big(\lambda\int_0^t\bar G(t - y)\,dy\Big) && \text{time-dependent types}\\
> &= \text{Poisson}\Big(\lambda\int_0^t\bar G(u)\,du\Big) && u = t - y
> \end{aligned}
> $$
>
> $X(t)$ and $Y(t)$ are two types of one classification, so they are independent.
>
> **(c) What is the joint distribution of $\boldsymbol{(Y(t), Y(t + s))}$?**
>
> **Write $\boldsymbol{Y(t) = N_1 + N_2}$ and $\boldsymbol{Y(t + s) = N_1 + N_3}$, where $\boldsymbol{N_1}$ is the number of customers that stay at $\boldsymbol{t + s}$ and are present at time $\boldsymbol{t}$, $\boldsymbol{N_2}$ the number that leave by $\boldsymbol{t + s}$ and are present at $\boldsymbol{t}$, and $\boldsymbol{N_3}$ the number that stay at $\boldsymbol{t + s}$ and arrive after $\boldsymbol{t}$.**
>
> **(i) Specify the classification probability function for $\boldsymbol{N_1}$, $\boldsymbol{N_2}$, $\boldsymbol{N_3}$.**
>
> For an arrival at $y \in (0, t + s]$:
>
> $$
> \begin{aligned}
> P_1(y) &= \bar G(t + s - y)\,\mathbf 1\{y \le t\} && y \le t\text{, stays}\\
> P_2(y) &= \big[G(t + s - y) - G(t - y)\big]\,\mathbf 1\{y \le t\} && y \le t\text{, leaves}\\
> P_3(y) &= \bar G(t + s - y)\,\mathbf 1\{t < y \le t + s\} && y > t\text{, stays}
> \end{aligned}
> $$
>
> **(ii) Show that $\boldsymbol{N_1}$, $\boldsymbol{N_2}$, $\boldsymbol{N_3}$ are independent.**
>
> Each arrival in $(0, t + s]$ is of type 1, 2, 3 or none of them, w.p. $P_1(y)$, $P_2(y)$, $P_3(y)$ and $1 - \sum_{j=1}^{3}P_j(y)$, independently of the others.
>
> By time-dependent types up to time $t + s$, $N_1$, $N_2$, $N_3$ are independent Poisson, with means
>
> $$
> \begin{aligned}
> \mu_1 &= \lambda\int_0^t\bar G(t + s - y)\,dy = \lambda\int_s^{t+s}\bar G(u)\,du && u = t + s - y\\
> \mu_2 &= \lambda\int_0^t\big[\bar G(t - y) - \bar G(t + s - y)\big]\,dy = \lambda\int_0^t\bar G(u)\,du - \mu_1\\
> \mu_3 &= \lambda\int_t^{t+s}\bar G(t + s - y)\,dy = \lambda\int_0^s\bar G(u)\,du && u = t + s - y
> \end{aligned}
> $$
>
> So, for (c), $Y(t) = i$ and $Y(t + s) = j$ iff $N_1 = k$, $N_2 = i - k$, $N_3 = j - k$ for some $k$:
>
> $$
> \begin{aligned}
> &P(Y(t) = i, Y(t + s) = j)\\
> &= \sum_{k=0}^{\min(i,j)}P(N_1 = k)\,P(N_2 = i - k)\,P(N_3 = j - k) && \text{independence}\\
> &= \sum_{k=0}^{\min(i,j)}e^{-\mu_1}\frac{\mu_1^k}{k!}\cdot e^{-\mu_2}\frac{\mu_2^{i-k}}{(i-k)!}\cdot e^{-\mu_3}\frac{\mu_3^{j-k}}{(j-k)!}
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. (The Output Process of an Infinite Server Poisson Queue) It turns out that the output process of the $\boldsymbol{M/G/\infty}$ queue, that is, of the infinite server queue having Poisson arrivals and general service distribution $\boldsymbol{G}$, is a non-homogeneous Poisson process having intensity function $\boldsymbol{\lambda(t) = \lambda G(t)}$.**
>
> **Show that $\boldsymbol{X(t)}$, the number of customers that have completed service by time $\boldsymbol{t}$, has independent increments. (Hint: Poisson thinning theorem.)** *(Chen's slides)*
>
> $X(0) = 0$.
>
> Take disjoint windows $(a_j, b_j]$, $j = 1, \dots, k$. An arrival at $y$ is of type $j$ iff it departs in $(a_j, b_j]$, w.p.
>
> $$
> P_j(y) = G(b_j - y) - G(a_j - y), \qquad G(x) = 0 \text{ for } x < 0
> $$
>
> By time-dependent types up to $\max_{1 \le j \le k}b_j$, the counts $X(b_j) - X(a_j)$ are independent Poisson, with means
>
> $$
> \begin{aligned}
> &\lambda\int_0^{b_j}\big[G(b_j - y) - G(a_j - y)\big]\,dy\\
> &= \lambda\int_0^{b_j}G(u)\,du - \lambda\int_0^{a_j}G(u)\,du && u = b_j - y, \ u = a_j - y\\
> &= \int_{a_j}^{b_j}\lambda G(u)\,du
> \end{aligned}
> $$
>
> So $X$ has independent increments with
>
> $$
> X(b) - X(a) \sim \text{Poisson}\Big(\int_a^b\lambda G(u)\,du\Big)
> $$
>
> which makes it a non-homogeneous Poisson process with intensity $\lambda G(t)$.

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
