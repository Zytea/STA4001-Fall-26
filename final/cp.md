::: {.full}
### Chap 1 · reminder

| | pmf / pdf | $\text{E}$ | $\mathrm{Var}$ | links | | pmf / pdf | $\text{E}$ | $\mathrm{Var}$ | links |
|-------|---------|---|-----|-----------------|-------|----------|---|---|-------------------|
| $\text{Bino}(n, p)$ | $\binom{n}{x}p^x(1-p)^{n-x}$ | $np$ | $np(1-p)$ | $\approx \text{Poisson}(np)$: $n$ large, $p$ small | $\text{Expo}(\lambda)$ | $\lambda e^{-\lambda x}$, $x > 0$ | $\frac1\lambda$ | $\frac{1}{\lambda^2}$ | $P(X > x) = e^{-\lambda x}$, $E[e^{-aX}] = \frac{\lambda}{\lambda + a}$ |
| $\text{Poisson}(\lambda)$ | $e^{-\lambda}\frac{\lambda^x}{x!}$ | $\lambda$ | $\lambda$ | indep. sum: $\text{Poisson}(\lambda_1 + \lambda_2)$; $\approx \text{N}(\lambda, \lambda)$, $\lambda$ large | $\text{Gamma}(n, \lambda)$ | $\frac{\lambda e^{-\lambda x}(\lambda x)^{n-1}}{(n-1)!}$ | $\frac n\lambda$ | $\frac{n}{\lambda^2}$ | sum of $n$ i.i.d. $\text{Expo}(\lambda)$; $P(X > x) = \sum_{k=0}^{n-1}e^{-\lambda x}\frac{(\lambda x)^k}{k!}$ |
| $\text{Unif}(a, b)$ | $\frac{1}{b-a}$ | $\frac{a+b}{2}$ | $\frac{(b-a)^2}{12}$ | $F(x) = \frac{x - a}{b - a}$ | $\text{N}(\mu, \sigma^2)$ | $\frac{1}{\sqrt{2\pi}\sigma}e^{-\frac{(x-\mu)^2}{2\sigma^2}}$ | $\mu$ | $\sigma^2$ | $\frac{X - \mu}{\sigma} \sim \text{N}(0, 1)$, cdf $\Phi$: $\Phi(-z) = 1 - \Phi(z)$ |

$$
\begin{aligned}
\textbf{integrals: } &\int_0^\infty x^ne^{-ax}\,dx = \frac{n!}{a^{n+1}}, \qquad \int_0^1(1 - x)^n\,dx = \frac{1}{n + 1}, \qquad E[Y] = \int_0^\infty P(Y > t)\,dt \ \ (Y \ge 0)\\
\textbf{sums: } &\sum\nolimits_{n \ge 0}\frac{\theta^n}{n!} = e^\theta, \qquad \sum\nolimits_{n \ge 0}\theta^n = \frac{1}{1 - \theta}, \qquad \sum\nolimits_{n=0}^{K}\theta^n = \frac{1 - \theta^{K+1}}{1 - \theta}, \qquad \sum\nolimits_{n \ge 0}n\theta^n = \frac{\theta}{(1 - \theta)^2}\\
\textbf{condition on } \boldsymbol{Y}\textbf{: } &E[X] = E\big[E[X \mid Y]\big], \qquad \mathrm{Var}(X) = E[\mathrm{Var}(X \mid Y)] + \mathrm{Var}(E[X \mid Y]) = E[X^2] - (E[X])^2
\end{aligned}
$$

:::

### Chap 3 · Poisson processes <span class="lg">▌ stem · ▸ application</span>

#### 1. Exponential: $X_i \sim \text{Expo}(\lambda_i)$ independent, $\Lambda = \sum_{i=1}^{n}\lambda_i$

> $$
> \begin{aligned}
> \textbf{memoryless: } &P(X > s + t \mid X > s) = \frac{e^{-\lambda(s+t)}}{e^{-\lambda s}} = e^{-\lambda t} = P(X > t)\text{:}\\
> &\text{given } X > s\text{, } X - s \sim \text{Expo}(\lambda) \text{ again}\\
> \textbf{strong memoryless: } &T \ge 0, \ T \perp X\text{: given } X > T\text{, } X - T \sim \text{Expo}(\lambda), \ \perp T\\
> \textbf{first time: } &\min\nolimits_{i \le n}X_i \sim \text{Expo}(\Lambda)\text{: } \ P(\min\nolimits_{i \le n}X_i > t) = e^{-\Lambda t}\\
> \textbf{who is first: } &P(X_k = \min\nolimits_{i \le n}X_i) = \frac{\lambda_k}{\Lambda}\text{, independent of the first time}\\
> \textbf{after the first: } &\text{the others start afresh: independent Expo}(\lambda_j) \text{ again}
> \end{aligned}
> $$

##### 1.1 one clock: $E[X \mid X > s]$

$$
\begin{aligned}
\boldsymbol{E[X \mid X > s]}\textbf{: } &s + 1/\lambda \quad \text{(memoryless)}\\
\boldsymbol{E[X \mid a < X < b]}\textbf{: } &\frac{\int_a^bx\,\lambda e^{-\lambda x}\,dx}{e^{-\lambda a} - e^{-\lambda b}} = \frac1\lambda + \frac{ae^{-\lambda a} - be^{-\lambda b}}{e^{-\lambda a} - e^{-\lambda b}}
\end{aligned}
$$

##### 1.2.1 race, first: prove $P(X_1 < X_2)$

$$
\begin{aligned}
\textbf{prove it: } &P(X_1 < X_2) = \int_0^\infty P(X_2 > x \mid X_1 = x)\,\lambda_1e^{-\lambda_1x}\,dx \ \ \text{(condition)}\\
&= \int_0^\infty e^{-\lambda_2x}\,\lambda_1e^{-\lambda_1x}\,dx = \frac{\lambda_1}{\lambda_1 + \lambda_2} \quad \text{(independence)}\\
\textbf{same way: } &E[X_1\mathbf 1\{X_1 < X_2\}] = \int_0^\infty x\,e^{-\lambda_2x}\,\lambda_1e^{-\lambda_1x}\,dx = \frac{\lambda_1}{(\lambda_1 + \lambda_2)^2}\\
\textbf{sum: } &E[X_1\mathbf 1\{X_1 < X_2\}] + E[X_2\mathbf 1\{X_2 < X_1\}] = \frac{1}{\lambda_1 + \lambda_2} = E[\min_{i \le 2}X_i]
\end{aligned}
$$

##### 1.2.2 race, order: $X_1 < X_2 < X_3$

$$
\begin{aligned}
\textbf{show it: } &A = \{X_1 = \min\nolimits_{i \le 3}X_i\}\text{: } P(X_1 < X_2 < X_3) = P(A)P(X_2 < X_3 \mid A)\\
&= \frac{\lambda_1}{\lambda_1 + \lambda_2 + \lambda_3} \cdot \frac{\lambda_2}{\lambda_2 + \lambda_3} \quad \text{(who is first, twice)}\\
&\text{by the } \textbf{strong memoryless property} \text{ at } X_1 \text{ (quote the name):}\\
&\text{given } A\text{, } X_2 - X_1 \text{ and } X_3 - X_1 \text{ are independent Expo}(\lambda_2)\text{, Expo}(\lambda_3)\\
\boldsymbol{n} \textbf{ clocks: } &P(X_1 < \cdots < X_n) = \prod_{k=1}^{n-1}\frac{\lambda_k}{\lambda_k + \cdots + \lambda_n} \quad \text{(the same step again)}\\
\textbf{equal rates: } &\frac{1}{n!}\text{; other method: i.i.d. continuous} \implies \text{all } n! \text{ orders equally likely}
\end{aligned}
$$

##### 1.2.3 race, last: $\max_{i \le n}X_i$

$$
\begin{aligned}
\textbf{last time: } &P(\max\nolimits_{i \le n}X_i \le t) = \prod\nolimits_{i=1}^{n}(1 - e^{-\lambda_it}) \quad (\text{not Expo: density 0 at } 0)\\
\textbf{mean: } &\max(X_1, X_2) = X_1 + X_2 - \min(X_1, X_2)\text{:}\\
&E[\max(X_1, X_2)] = \frac{1}{\lambda_1} + \frac{1}{\lambda_2} - \frac{1}{\lambda_1 + \lambda_2}
\end{aligned}
$$

##### ▸ 1.3 all servers busy: I am first in line

Server $i$ still needs $X_i \sim \text{Expo}(\mu_i)$ (memoryless): a race with $\Lambda = \sum_{i=1}^{n}\mu_i$.
$$
\begin{aligned}
\textbf{who serves me: } &\text{server } k \text{ w.p. } \frac{\mu_k}{\Lambda} \quad \text{(who is first)}\\
\textbf{my wait: } &\sim \text{Expo}(\Lambda)\text{, mean } 1/\Lambda \quad \text{(first time)}\\
\textbf{within } \boldsymbol{t}\textbf{: } &P(\text{answered within } t) = 1 - e^{-\Lambda t}\\
\textbf{my time: } &E[\text{wait}] + E[\text{service}] = \frac1\Lambda + \sum\nolimits_{k=1}^{n}\frac{\mu_k}{\Lambda} \cdot \frac{1}{\mu_k} = \frac{n + 1}{\Lambda}\\
\textbf{own } \boldsymbol{S} \textbf{ given: } &\text{my service time is the paper's } S\text{: } \ E[\text{my time}] = \tfrac1\Lambda + E[S]\\
\boldsymbol{j}\textbf{-th in line: } &\text{all busy: the service ends merge into PP}(\Lambda)\text{; I am answered}\\
&\text{at the } j\text{-th: } P(\text{within } t) = P(N(t) \ge j) = 1 - \sum_{k=0}^{j-1}e^{-\Lambda t}\frac{(\Lambda t)^k}{k!}
\end{aligned}
$$

##### ▸ 1.4 servers in series, he is ahead

My services $X_i \sim \text{Expo}(\mu_i)$, one after the other; he still needs $R \sim \text{Expo}(\nu)$.
$$
\begin{aligned}
\textbf{still busy: } &\text{after my 1st: } P(X_1 < R) = \frac{\mu_1}{\mu_1 + \nu} \ \text{(who is first); after my 2nd}\\
&\text{(strong memoryless): } P(X_1 + X_2 < R) = \frac{\mu_1}{\mu_1 + \nu} \cdot \frac{\mu_2}{\mu_2 + \nu}\\
\textbf{my time: } &\text{mean } \sum\nolimits_{i=1}^{n}\frac{1}{\mu_i} + \prod\nolimits_{i=1}^{n-1}\frac{\mu_i}{\mu_i + \nu} \cdot \frac1\nu \quad (\text{he is at server } n\text{: } \nu = \mu_n)
\end{aligned}
$$

##### ▸ 1.5 one starts later

$$
\begin{aligned}
\textbf{2 starts at } \boldsymbol{t}\textbf{: } &P(X_1 \text{ first}) = P(X_1 < t) + P(X_1 > t)\,\frac{\lambda_1}{\lambda_1 + \lambda_2} \quad \text{(memoryless at } t)\\
&= 1 - \frac{\lambda_2}{\lambda_1 + \lambda_2}e^{-\lambda_1t}\\
\textbf{2 starts at } \boldsymbol{T}\textbf{: } &T \sim \text{Expo}(\lambda)\text{, both last Expo}(\mu)\text{: } \ P(1 \text{ ends first}) = 1 - \frac{\lambda}{\lambda + \mu} \cdot \frac12\\
&\text{(2 must start before 1 ends, then win a fresh race: strong memoryless)}
\end{aligned}
$$

#### 2. Poisson process: $N \sim \text{PP}(\lambda)$, $N(t) = N_t$ = number of events in $[0, t]$

> Every time in $\lambda$'s unit (a rate per hour, 20 minutes: $t = \frac13$).
> $$
> \begin{aligned}
> \textbf{count: } &\text{a window of length } t \text{ holds Poisson}(\lambda t) \text{ events: } P(k) = e^{-\lambda t}\frac{(\lambda t)^k}{k!}\\
> \textbf{windows: } &\text{disjoint windows: independent counts (independent increments)}\\
> &N_t - N_s \sim \text{Poisson}(\lambda(t - s))\text{: only the length (stationary increments)}
> \end{aligned}
> $$

##### 2.1 one window: length $t$

$$
\begin{aligned}
\textbf{more than } \boldsymbol{k}\textbf{: } &1 - \sum\nolimits_{j=0}^{k}e^{-\lambda t}\frac{(\lambda t)^j}{j!}\\
\textbf{at least one: } &1 - e^{-\lambda t}; \qquad \textbf{none: } e^{-\lambda t}\\
\textbf{large } \boldsymbol{\lambda t}\textbf{: } &P(N(t) \le x) \approx \Phi\Big(\frac{x - \lambda t}{\sqrt{\lambda t}}\Big) \quad \text{(continuity correction: } x + 0.5)
\end{aligned}
$$

##### 2.2 several times: $s < t < u$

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

##### ▸ 2.3 bus window: the bus stays $\tau$

$$
\begin{aligned}
\textbf{takes the bus: } &\text{comes at } \theta\text{, waits at most } \tau' \iff \text{a bus arrives in } (\theta - \tau, \theta + \tau']\text{:}\\
&P = 1 - e^{-\lambda(\tau + \tau')} \quad \text{(at least one in a window of length } \tau + \tau')
\end{aligned}
$$

##### ▸ 2.4 random rate: type $j$ has $\lambda_j$, w.p. $p_j$

The type is $j$ w.p. $p_j$; given type $j$, the yearly counts $N_1$, $N_2$ are i.i.d. $\text{Poisson}(\lambda_j)$.
$$
\begin{aligned}
\textbf{type: } &w_j = P(\text{type } j \mid N_1 = n) = \frac{p_je^{-\lambda_j}\lambda_j^n}{\sum_{i \ge 1}p_ie^{-\lambda_i}\lambda_i^n} \quad \text{(Bayes)}\\
\textbf{expected, year 2: } &E[N_2 \mid N_1 = n] = \sum\nolimits_{j \ge 1}\lambda_jw_j \quad (\text{given the type: } N_2 \perp N_1)\\
\boldsymbol{m} \textbf{ in year 2: } &P(N_2 = m \mid N_1 = n) = \sum\nolimits_{j \ge 1}e^{-\lambda_j}\frac{\lambda_j^m}{m!}\,w_j\\
\boldsymbol{N_1 \mid N_1 + N_2 = n}\textbf{: } &\text{Bino}\big(n, \tfrac12\big)\text{, also for a continuous random rate } Z\text{, since}\\
&P(N_1 = k \mid N_1 + N_2 = n, \text{rate } z) = \binom nk\Big(\frac12\Big)^n \text{ is free of } z
\end{aligned}
$$

##### ▸ 2.5 gaps not Expo: increments independent? stationary?

Counting process $M$, inter-arrival times (gaps) i.i.d. $\text{Unif}(0, 1)$ (for $\text{PP}(\lambda)$: both ✓).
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

#### 3. Times: inter-arrival (gap) $T_i$, $n$-th event $S_n = \sum_{i=1}^{n}T_i$

> $$
> \begin{aligned}
> \textbf{gap: } &T_i \text{ i.i.d. Expo}(\lambda)\text{: } P(T_i > t) = e^{-\lambda t}\text{; also the wait from any fixed time}\\
> \boldsymbol{n}\textbf{-th event: } &S_n \sim \text{Gamma}(n, \lambda), \quad E[S_n] = n/\lambda\\
> \boldsymbol{P(S_n > t)}\textbf{: } &\{S_n > t\} = \{N(t) < n\}\text{: } \ P(S_n > t) = \sum_{k=0}^{n-1}e^{-\lambda t}\frac{(\lambda t)^k}{k!}
> \end{aligned}
> $$

##### 3.1 $S_n$ against a time: $c$, $D$

$$
\begin{aligned}
\boldsymbol{m} \textbf{ items: } &\text{used one after the other: total life } S_m\text{; } \ E[S_m] \ge c \iff m \ge c\lambda\\
\boldsymbol{n} \textbf{ before } \boldsymbol{D}\textbf{: } &D \sim \text{Expo}(\mu) \perp N\text{: } \ P(S_n < D) = \Big(\frac{\lambda}{\lambda + \mu}\Big)^n\\
&\text{(each gap races } D\text{, which starts afresh after a win: } \textbf{strong memoryless})
\end{aligned}
$$

#### 4. Given $N(t) = n$: where the $n$ events are

> $$
> \begin{aligned}
> \textbf{law: } &\text{the } n \text{ event times are i.i.d. } U_i \sim \text{Unif}(0, t)\text{, put in order:}\\
> &\text{joint density } \frac{n!}{t^n}\text{, } 0 < s_1 < \cdots < s_n < t\\
> \textbf{count in a part: } &\text{each event is in a part of length } a \text{ w.p. } \frac at\text{, independently:}\\
> &\text{the part holds Bino}\Big(n, \frac at\Big) \text{ of the } n \text{ events}
> \end{aligned}
> $$

##### 4.1 in order: first, $k$-th, last

$$
\begin{aligned}
\textbf{first event: } &P(S_1 > x \mid N(t) = n) = \prod\nolimits_{i=1}^{n}P(U_i > x) = \Big(1 - \frac xt\Big)^n\\
&E[S_1 \mid N(t) = n] = \int_0^t\Big(1 - \frac xt\Big)^n\,dx = \frac{t}{n + 1}\\
\boldsymbol{k}\textbf{-th event: } &E[S_k \mid N(t) = n] = \frac{kt}{n + 1}\\
\textbf{last event: } &P(S_n \le x \mid N(t) = n) = \prod\nolimits_{i=1}^{n}P(U_i \le x) = \Big(\frac xt\Big)^n
\end{aligned}
$$

##### ▸ 4.2 crash: two events within $d$ of each other ($d \le t \le 2d$)

$$
\begin{aligned}
\textbf{condition: } &P(\text{crash}) = \sum\nolimits_{n \ge 0}P(\text{crash} \mid N(t) = n)\,P(N(t) = n)\\
\boldsymbol{n = 2}\textbf{: } &\text{the two times are i.i.d. Unif}(0, t)\text{: } \ P(\lvert U_1 - U_2 \rvert < d) = 1 - \Big(1 - \frac dt\Big)^2\\
&\text{(the square } [0, t]^2 \text{ without its two corner triangles of legs } t - d)\\
\boldsymbol{n \ge 3}\textbf{: } &1 \ \ (\text{two gaps add to} < t \le 2d\text{, so one is} < d)\text{; } \ \boldsymbol{n \le 1}\textbf{: } 0\\
\textbf{answer: } &P(\text{crash}) = 1 - P(N(t) \le 1) - \Big(1 - \frac dt\Big)^2P(N(t) = 2)\\
&= 1 - e^{-\lambda t}\Big(1 + \lambda t + \Big(1 - \frac dt\Big)^2\frac{(\lambda t)^2}{2}\Big)
\end{aligned}
$$

#### 5. Types: split (thinning), merge (superposition)

> $$
> \begin{aligned}
> \textbf{split: } &\text{events PP}(\lambda)\text{, each is type } j \text{ w.p. } p_j\text{, independently of everything else}\\
> &\implies \text{the type-}j \text{ events form PP}(\lambda p_j)\text{, } \textbf{independent} \text{ for different } j\\
> \textbf{merge: } &\text{A} \sim \text{PP}(\lambda_A)\text{, B} \sim \text{PP}(\lambda_B) \text{ independent} \implies \text{all events form}\\
> &\text{PP}(\lambda_A + \lambda_B)\text{; each is A w.p. } p = \frac{\lambda_A}{\lambda_A + \lambda_B}\text{, independently of the others}
> \end{aligned}
> $$

##### 5.1 split: type $j$ w.p. $p_j$

$$
\begin{aligned}
\textbf{type-}\boldsymbol{j} \textbf{ count: } &N_j(t) \sim \text{Poisson}(\lambda p_jt)\\
\textbf{show it: } &P(N_1(t) = a, N_2(t) = b) = e^{-\lambda t}\frac{(\lambda t)^{a+b}}{(a+b)!}\binom{a+b}{a}p_1^ap_2^b\\
&= e^{-\lambda p_1t}\frac{(\lambda p_1t)^a}{a!} \cdot e^{-\lambda p_2t}\frac{(\lambda p_2t)^b}{b!} \quad (\text{condition on } N(t))\\
\boldsymbol{n}\textbf{-th of type } \boldsymbol{j}\textbf{: } &\text{at a Gamma}(n, \lambda p_j) \text{ time, mean } \frac{n}{\lambda p_j}\\
\textbf{given } \boldsymbol{N(t) = n}\textbf{: } &\text{the type-}j \text{ count} \sim \text{Bino}(n, p_j)
\end{aligned}
$$

##### 5.2 merge: A & B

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

##### ▸ 5.3 split, given $N_1(t) = k$

$$
\begin{aligned}
\textbf{all events by } \boldsymbol{t}\textbf{: } &E[N(t) \mid N_1(t) = k] = k + \lambda(1 - p_1)t \quad \text{(others} \perp \text{type 1)}\\
\textbf{next of type 1: } &\text{the } (k + 1)\text{-th comes at } t + \frac{1}{\lambda p_1} \text{ on average (memoryless at } t)\\
\textbf{all events by } \boldsymbol{s < t}\textbf{: } &N(s) = N_1(s) + N_2(s)\text{, independent: } N_1(s) \sim \text{Bino}\big(k, \tfrac st\big)\text{,}\\
&N_2(s) \sim \text{Poisson}(\lambda(1 - p_1)s) \ \text{(all other types):}\\
&P(N(s) = m) = \sum\nolimits_{b=0}^{m}P(N_1(s) = b)\,P(N_2(s) = m - b)
\end{aligned}
$$

##### ▸ 5.4 compare counts: $N_1 > N_2 + N_3$

$$
\begin{aligned}
\textbf{1 beats 2 + 3: } &V = N_2 + N_3 - N_1 < 0 \ \ (N_j = N_j(t)\text{: independent Poisson):}\\
&E[V] = E[N_2] + E[N_3] - E[N_1] \quad \text{(with the signs)}\\
&\mathrm{Var}(V) = E[N_2] + E[N_3] + E[N_1] \quad \text{(all add; Var = mean)}\\
\textbf{normal approx.: } &P(N_1 > N_2 + N_3) = P(V < 0) \approx \Phi\Big(\frac{0 - E[V]}{\sqrt{\mathrm{Var}(V)}}\Big)
\end{aligned}
$$

##### ▸ 5.5 which process: an event of size $c$

$$
\begin{aligned}
\textbf{is it an A? } &\text{sizes with densities } f_A, f_B\text{; Bayes: } \ P(\text{A} \mid \text{size } c) = \frac{\lambda_Af_A(c)}{\lambda_Af_A(c) + \lambda_Bf_B(c)}
\end{aligned}
$$

##### ▸ 5.6 shocks: type 1 kills part 1, type 2 part 2, type 3 both

$T_i \sim \text{Expo}(\lambda_i)$ independent: time of the first type-$i$ shock. Lifetimes: $X_1 = \min(T_1, T_3)$, $X_2 = \min(T_2, T_3)$.
$$
\begin{aligned}
\textbf{joint: } &P(X_1 > s, X_2 > t) = P(T_1 > s, T_3 > s, T_2 > t, T_3 > t)\\
&= P(T_1 > s)\,P(T_2 > t)\,P(T_3 > \max(s, t)) \quad \text{(independence)}\\
&= e^{-\lambda_1s - \lambda_2t - \lambda_3\max(s, t)}\\
\textbf{method 1: } &\text{put } t = 0 \text{ in the joint: } P(X_1 > s) = e^{-(\lambda_1 + \lambda_3)s}\\
&\text{put } s = 0\text{: } P(X_2 > t) = e^{-(\lambda_2 + \lambda_3)t}\\
\textbf{method 2: } &\text{first time of a race: } X_i \sim \text{Expo}(\lambda_i + \lambda_3), \ i = 1, 2\\
\textbf{due to type } \boldsymbol{i}\textbf{: } &P(T_i = \min\nolimits_{j \le 3}T_j) = \frac{\lambda_i}{\lambda_1 + \lambda_2 + \lambda_3} \quad \text{(who is first)}
\end{aligned}
$$

#### 6. Sum over the arrivals: $X(t) = \sum_{i \le N(t)}h(S_i, Y_i)$

> Arrival $i$ comes at $S_i$ ($\text{PP}(\lambda)$) and brings its own $Y_i$ (an amount, the time it stays): i.i.d., independent of $N$. $h(S_i, Y_i)$ = what it adds to the total at time $t$.
> $$
> \begin{aligned}
> \textbf{same law: } &\text{given } N(t) = n\text{: } \ X(t) \overset{d}{=} \sum\nolimits_{i=1}^{n}h(U_i, Y_i), \ \ U_i \text{ i.i.d. Unif}(0, t) \perp Y_i, N\\
> &\text{(a sum ignores the order); every } n \implies X(t) \overset{d}{=} \sum\nolimits_{i \le N(t)}h(U_i, Y_i)\\
> \textbf{mean: } &E[X(t)] = E[N(t)]E[h(U, Y)] = \lambda tE[h(U, Y)] = \lambda\int_0^tE[h(s, Y)]\,ds\\
> &(h \text{ free of } s\text{: a constant, no integral: } \lambda t\,E[h(Y)])\\
> \textbf{variance: } &\mathrm{Var}(X(t)) = \lambda t\,E[h(U, Y)^2] = \lambda\int_0^tE[h(s, Y)^2]\,ds\\
> \textbf{0/1 terms: } &\text{given } N(t) = n\text{: Bino}(n, p), \ p = P(h(U, Y) = 1)\\
> &\implies X(t) \sim \text{Poisson}(\lambda tp) \quad \text{(a split)}
> \end{aligned}
> $$

##### 6.1.1 amount: $h = Y_i$ (compound Poisson)

$$
\begin{aligned}
\textbf{mean: } &E[X(t)] = \lambda t\,E[Y] \quad (\text{a day at a rate per hour: } t = 24)\\
\textbf{variance: } &\mathrm{Var}(X(t)) = \lambda t\,E[Y^2] = \lambda t\big(\mathrm{Var}(Y) + (E[Y])^2\big) \quad (\mathrm{Var}(Y) = \text{sd}^2)\\
\textbf{probability: } &P(X(t) \le x) \approx \Phi\Big(\frac{x - E[X(t)]}{\sqrt{\mathrm{Var}(X(t))}}\Big)
\end{aligned}
$$

##### 6.1.2 time: $h = g(S_i)$

$$
\begin{aligned}
\textbf{mean: } &\lambda\int_0^tg(s)\,ds; \qquad \textbf{variance: } \lambda\int_0^tg(s)^2\,ds
\end{aligned}
$$

##### 6.2 amount & time: $h = Y_ig(S_i)$

$$
\begin{aligned}
\textbf{mean: } &\lambda E[Y]\int_0^tg(s)\,ds; \qquad \textbf{variance: } \lambda E[Y^2]\int_0^tg(s)^2\,ds\\
\textbf{shocks: } &g(s) = e^{-\alpha(t - s)}\text{; given } N(t) = n \text{ (same law): mean}\\
&n\,E[Y]\,\frac1t\int_0^te^{-\alpha(t - s)}\,ds = n\,E[Y]\,\frac{1 - e^{-\alpha t}}{\alpha t}\\
&\implies E[X(t)] = \lambda t\,E[Y]\,\frac{1 - e^{-\alpha t}}{\alpha t} = \frac{\lambda E[Y]}{\alpha}\big(1 - e^{-\alpha t}\big)\\
\textbf{discounted: } &g(s) = e^{-\alpha s}\text{: same law as the shocks at each } t\text{: } t - U \sim \text{Unif}(0, t) \text{ too}
\end{aligned}
$$

##### 6.3 stay: $h = \mathbf 1\{S_i + Y_i > t\}$

$Y_i$ = the time arrival $i$ stays, with cdf $F$; $X(t)$ = number still there (out of work) at $t$. One who came at $s$ is still there w.p. $1 - F(t - s)$.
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

#### 7. Non-homogeneous: a constant varies with time

> A constant that varies with time goes inside the integral over time.
> $$
> \begin{aligned}
> \textbf{rate: } \boldsymbol{\lambda(t)}\textbf{: } &N(b) - N(a) \sim \text{Poisson}\Big(\int_a^b\lambda(s)\,ds\Big)\text{; disjoint: independent}\\
> \textbf{type: } \boldsymbol{P_j(t)}\textbf{: } &\text{an event at time } s \text{ is type } j \text{ w.p. } P_j(s)\text{, independently:}\\
> &N_j(t) \sim \text{Poisson}\Big(\lambda\int_0^tP_j(s)\,ds\Big)\text{, independent over } j\\
> \textbf{both: } &N_j(t) \sim \text{Poisson}\Big(\int_0^t\lambda(s)P_j(s)\,ds\Big)\text{, independent over } j
> \end{aligned}
> $$

##### 7.1 counts: $m(t) = \int_0^t\lambda(s)\,ds$

$$
\begin{aligned}
\textbf{mean value: } &m(t) = E[N(t)] \quad (\lambda(t)\text{: intensity; piecewise: piece by piece})\\
\textbf{mean in } \boldsymbol{[a, b]}\textbf{: } &\int_a^b\lambda(s)\,ds = m(b) - m(a)\\
\textbf{none in } \boldsymbol{[a, b]}\textbf{: } &\exp\Big(-\int_a^b\lambda(s)\,ds\Big)\\
\textbf{sketch: } &\text{plot } \lambda(t)\text{; say when arrivals are slow, rising, at the peak, zero}
\end{aligned}
$$

##### 7.2 times: density $\lambda(s) / m(t)$

$$
\begin{aligned}
\textbf{given } \boldsymbol{N(t) = n}\textbf{: } &\text{the } n \text{ times are i.i.d. with density } \frac{\lambda(s)}{m(t)}, \ 0 < s < t\text{,}\\
&\text{cdf } m(s) / m(t) \ (\lambda = m')\text{; put in order} \ \ (\lambda \text{ constant: Unif}(0, t))\\
\textbf{show it: } &\text{disjoint } [s_i, s_i + \delta_i]\text{: } \ P(\text{one in each, none elsewhere} \mid N(t) = n)\\
&\approx \frac{e^{-m(t)}\prod_{i=1}^{n}\lambda(s_i)\delta_i}{e^{-m(t)}m(t)^n / n!} = n!\prod\nolimits_{i=1}^{n}\frac{\lambda(s_i)}{m(t)}\,\delta_i \ \text{(indep. increments):}\\
&\text{the joint density of the order statistics of that i.i.d. sample}\\
\textbf{gaps: } &\text{✗ not Expo, not i.i.d.: } \ P(S_1 > t) = P(N(t) = 0) = e^{-m(t)}
\end{aligned}
$$

##### 7.3 sums: $X(t)$ with $\lambda(s)$

$$
\begin{aligned}
\textbf{what changes: } &N(t) \sim \text{Poisson}(m(t))\text{, } U \text{ has density } \frac{\lambda(s)}{m(t)}\text{: every}\\
&\lambda\int_0^t(\cdots)\,ds \text{ of } \bbox[#1F3864,1pt]{\color{white}{\boldsymbol{\to}\,\textbf{6}}} \text{ becomes } \int_0^t\lambda(s)(\cdots)\,ds\\
\textbf{still there at } \boldsymbol{t}\textbf{: } &\text{given } N(t) = n\text{: Bino}(n, p), \ \ p = \frac{1}{m(t)}\int_0^t\lambda(s)\big(1 - F(t - s)\big)\,ds\\
&\implies X(t) \sim \text{Poisson}(m(t)\,p)\text{, mean } m(t)\,p \quad (F\text{: cdf of the stay})
\end{aligned}
$$

### Chap 4 · CTMC <span class="lg">▌ stem · ▸ application</span>

**On the paper**: $Q = G$; infinitesimal (transition) rates $q_{ij} = \nu_{ij} = \lambda_{ij} = G_{ij}$; holding rates $\nu_i = q_i = \lambda(i) = \lambda_i = -G_{ii}$; time spent in $i$: $T_i = H_i$; embedded (jump) chain: matrix $J$; $P(t) = P_t$, $P_{ij}(t) = P_t(i, j)$; birth and death rates $\lambda_n$, $\mu_n$: $G_{n,n+1}$, $G_{n,n-1}$; utilization $\rho_r = \theta_r$ unless the paper defines $\rho$; $n \wedge s = \min(n, s)$.

#### 1. CTMC: states $E$, generator $G$

> In state $i$ independent Expo clocks run, one per possible event; the first to ring moves the chain (a race: first time, who is first).
> $$
> \begin{aligned}
> \textbf{rates: } &G_{ij} = \text{total rate of the clocks that take } i \text{ to } j \quad (j \ne i)\\
> \textbf{holding rate: } &\lambda_i = \sum\nolimits_{j \ne i}G_{ij} = -G_{ii}\text{; time in } i\text{: } H_i \sim \text{Expo}(\lambda_i)\text{, mean } 1/\lambda_i\\
> \textbf{jump matrix: } &\text{next state } j \text{ w.p. } J_{ij} = G_{ij} / \lambda_i\text{, independent of } H_i\text{; } \ J_{ii} = 0\\
> \textbf{generator: } &G = (G_{ij}), \quad G_{ij} = \lambda_iJ_{ij} \ (j \ne i), \quad G_{ii} = -\lambda_i \quad \text{(rows sum to 0)}
> \end{aligned}
> $$

##### 1.1 $G$ given: diagram, absorbing $i$, $\hat J$, $P'(0+)$

$$
\begin{aligned}
\textbf{rate diagram: } &\text{arrow } i \to j \text{ labelled } G_{ij} \text{ for each } G_{ij} > 0\\
\textbf{absorbing } \boldsymbol{i}\textbf{: } &\lambda_i = 0\text{: row } i \text{ of } G \text{ is } 0, \ J_{ii} = 1\\
\textbf{uniformization: } &\hat\lambda = \max\nolimits_{i \in E}\lambda_i \text{ for every state}, \quad \hat J = I + G / \hat\lambda\\
\boldsymbol{P'_{i,j}(0+)}\textbf{: } &= G_{ij}\text{: row } i \text{ of } G\text{, the diagonal entry too} \quad (G = P'_0)
\end{aligned}
$$

##### 1.2 story given: states, clocks

$$
\begin{aligned}
\textbf{states: } &\text{enough to tell which clocks run (number in the system; who is busy)}\\
\textbf{equal clocks: } &k \text{ equal Expo clocks running: } k \times \text{the rate of one}\\
\textbf{CTMC? } &\text{✓: Expo clocks, memoryless} \implies \text{Expo}(\lambda_i) \text{ in } i\text{, then } j \text{ w.p. } J_{ij}\\
\textbf{define a chain: } &\text{give } X(t)\text{, the state space } E \text{ and the rates (or } G\text{, or the diagram)}
\end{aligned}
$$

#### 2. Transition probabilities: $P_t(i, j) = P(X_{s+t} = j \mid X_s = i)$

> $$
> \begin{aligned}
> \boldsymbol{P_t}\textbf{: } &P_0 = I\text{; each row of } P_t \text{ sums to 1; } \ P_{t+s} = P_tP_s \ \text{(C–K)}\\
> \textbf{Kolmogorov: } &P'_t = P_tG \ \text{(forward)} = GP_t \ \text{(backward)}; \quad \text{at } t = 0\text{: } \ G = P'_0\\
> \textbf{long run: } &P_t(i, j) \to \pi_j \text{ for every } i \quad \text{(every row of } P_t \to \pi)
> \end{aligned}
> $$

##### 2.1 $P_t$ given: $K$, $L$, $h(t)$

$$
\begin{aligned}
\boldsymbol{K}\textbf{, } \boldsymbol{L}\textbf{: } &\text{put } t = 0\text{: diagonal entries} = 1\text{, the others} = 0 \quad (P_0 = I)\\
\boldsymbol{h(t)}\textbf{: } &h(t) = 1 - \text{(the rest of its row)}\\
\boldsymbol{P(X_{t+s} = j)}\textbf{: } &\text{entry } j \text{ of the row vector } \big(P(X_t = i)\big)_{i \in E}\,P_s \ \ (\text{C–K; } s = \text{time gap})\\
\textbf{stationary: } &\text{let } t \to \infty \text{ in any row: } \ \pi_j = \lim\nolimits_{t \to \infty}P_t(i, j)\\
\textbf{in between: } &P(X_s = k \mid X_0 = i, X_t = j) = \frac{P_s(i, k)\,P_{t-s}(k, j)}{P_t(i, j)} \ \text{(Markov)}\\
\boldsymbol{G}\textbf{: } &G = P'_0\text{: differentiate each entry of } P_t\text{, put } t = 0\\
\textbf{mean time in } \boldsymbol{i}\textbf{: } &H_i \sim \text{Expo}(\lambda_i)\text{: } \ E[H_i] = 1/\lambda_i, \quad \lambda_i = -G_{ii} = -P'_0(i, i)
\end{aligned}
$$

##### 2.2 $G$ given, 2 states: $P_t$, $\pi$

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

#### 3. Stationary $\pi$: the long run

> $$
> \begin{aligned}
> \textbf{exists: } &\text{finite + irreducible} \implies \text{positive recurrent} \implies \pi \text{ exists, unique}\\
> \textbf{equations: } &\pi G = 0, \quad \sum\nolimits_{i \in E}\pi_i = 1\\
> \textbf{balance at } \boldsymbol{i}\textbf{: } &\pi_i\lambda_i = \sum\nolimits_{j \ne i}\pi_jG_{ji} \quad \text{(rate out = rate in)}\\
> \textbf{time in } \boldsymbol{j}\textbf{: } &\text{long-run proportion (fraction) of time} = \pi_j = \lim\nolimits_{t \to \infty}P_t(i, j)\\
> &\text{(the limiting = steady-state = stationary probability of } j)\\
> \textbf{PASTA: } &\text{Poisson arrivals see time averages: one finds the chain in } j \text{ w.p. } \pi_j\\
> \textbf{Little: } &L = \lambda_{\text{eff}}W\text{: average number} = \text{rate who enter} \times \text{average time}
> \end{aligned}
> $$

##### 3.1 find $\pi$: answer in this order

$$
\begin{aligned}
\textbf{1. exists: } &\text{finite + irreducible: name a loop, e.g. } 1 \to 2 \to 3 \to 2 \to 1\\
\textbf{2. balance: } &\text{one equation per state; drop one, write every } \pi_i \text{ in terms of}\\
&\text{one } \pi_k\text{, normalize}\\
\textbf{infinite } \boldsymbol{E}\textbf{: } &\text{irreducible + non-explosive (rates bounded) + a probability solution}\\
&\text{of } \pi G = 0 \implies \text{positive recurrent; that solution is the unique } \pi
\end{aligned}
$$

##### 3.2 use $\pi$: rates, average value

$$
\begin{aligned}
\textbf{leaves } \boldsymbol{i}\textbf{: } &\pi_i\lambda_i \text{ times per unit time}\\
\textbf{rate } \boldsymbol{i \to j}\textbf{: } &\pi_iG_{ij} \text{ transitions per unit time}\\
\textbf{average value: } &\pi r = \sum\nolimits_{k \in E}\pi_k\,r(k), \quad r(k) = \text{value in state } k\\
\textbf{embedded chain: } &\pi^JJ = \pi^J\text{: } \ \pi_i = \frac{\pi^J_i / \lambda_i}{\sum_{k \in E}\pi^J_k / \lambda_k}, \quad \pi^J_i = \frac{\pi_i\lambda_i}{\sum_{k \in E}\pi_k\lambda_k}
\end{aligned}
$$

##### ▸ 3.3 priority repair: machine 1 first

$$
\begin{aligned}
\textbf{states: } &\text{1 repairperson, machine 1 first; fail } \lambda_i\text{, repair } \mu_i\text{; 0: both up;}\\
&\text{1, 2: only that one down; 3: both down (2 waits; memoryless)}\\
\textbf{rates: } &G_{01} = G_{23} = \lambda_1, \ G_{02} = G_{13} = \lambda_2, \ G_{10} = G_{32} = \mu_1, \ G_{20} = \mu_2\\
\textbf{stationary } \boldsymbol{\pi}\textbf{: } &\text{exists: finite + irreducible } (0 \to 1 \to 3 \to 2 \to 0)\\
\textbf{solve in order: } &\pi_1 = \frac{\lambda_1\pi_0}{\mu_1 + \lambda_2} \ \text{(at 1)}, \quad \pi_2 = \frac{(\lambda_1 + \lambda_2)\pi_0 - \mu_1\pi_1}{\mu_2} \ \text{(at 0)},\\
&\pi_3 = \frac{\lambda_2\pi_1 + \lambda_1\pi_2}{\mu_1} \ \text{(at 3)}\text{; then } \sum\nolimits_{k=0}^{3}\pi_k = 1\\
\textbf{machine 2 down: } &\pi_2 + \pi_3 \quad \text{(exact: write this)}\\
\textbf{tutorial's key: } &\frac{\lambda_2(\lambda_1 + \mu_1)}{\lambda_2(\lambda_1 + \mu_1) + \mu_1\mu_2} \ \ \text{(not exact: add it as a remark)}
\end{aligned}
$$

##### ▸ 3.4 repair in $k$ phases

$$
\begin{aligned}
\textbf{chain: } &W \xrightarrow{\lambda} R_1 \xrightarrow{\mu_1} \cdots R_k \xrightarrow{\mu_k} W \quad (W\text{: working, } R_i\text{: in repair phase } i)\\
\textbf{stationary } \boldsymbol{\pi}\textbf{: } &\text{exists: finite + irreducible (the cycle). Balance at } R_i\text{:}\\
&\mu_i\pi_{R_i} = \mu_{i-1}\pi_{R_{i-1}} = \cdots = \mu_1\pi_{R_1} = \lambda\pi_W \implies \pi_{R_i} = \frac{\lambda}{\mu_i}\pi_W\\
\textbf{time working: } &\pi_W = \Big(1 + \sum\nolimits_{j=1}^{k}\frac{\lambda}{\mu_j}\Big)^{-1}; \qquad \textbf{in phase } \boldsymbol{i}\textbf{: } \pi_{R_i}
\end{aligned}
$$

##### ▸ 3.5 service in 2 phases, each $\text{Expo}(\mu)$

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
\textbf{if and only if: } &\sum\nolimits_{k \ge 0}\pi_k < \infty \Leftrightarrow x_+ < 1 \Leftrightarrow f(1) = \mu - 2\lambda > 0 \Leftrightarrow \frac\lambda\mu < \frac12
\end{aligned}
$$

##### ▸ 3.6.1 agents $\mu_A \ne \mu_B$: states, $G$, $\lambda_i$, $J$

Calls $\text{PP}(\lambda)$, $A$ takes one that finds both free; rates $\mu_A$, $\mu_B$, $\sigma = \mu_A + \mu_B$; 3 lines: 1 caller waits, abandons at rate $\gamma$ (none: 0); both busy when I call: $\bbox[#1F3864,1pt]{\color{white}{\boldsymbol{\to}\,\textbf{chap 3 · 1.3}}}$.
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

##### ▸ 3.6.2 agents $\mu_A \ne \mu_B$: $\pi$, rejected, $L$, $W$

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

#### 4. Time reversible: detailed balance

> $$
> \begin{aligned}
> \textbf{test: } &\text{time reversible} \iff \pi_iG_{ij} = \pi_jG_{ji} \text{ for all } i \ne j\\
> \textbf{so: } &\text{a probability } \pi \text{ that solves detailed balance is the stationary } \pi
> \end{aligned}
> $$

##### 4.1 at once: ✓, ✗, still reversible

$$
\begin{aligned}
\textbf{✓, ✗ at once: } &\text{birth–death: ✓; } \ G_{ij} > 0 = G_{ji} \text{ for one pair: ✗}\\
\textbf{embedded chain: } &\text{the CTMC is reversible} \iff \text{its embedded chain is}\\
\textbf{independent parts: } &\text{each reversible} \implies \text{the vector chain is, } \pi(x) = \prod\nolimits_{i=1}^{n}\pi^i(x_i)\\
\textbf{states cut off: } &\text{kept inside } A\text{: still reversible, } \ \pi^A_x = \frac{\pi_x}{\sum_{y \in A}\pi_y}, \ x \in A
\end{aligned}
$$

##### ▸ 4.2 workers & phones

$$
\begin{aligned}
\textbf{model: } &\text{worker } i\text{: working} \xrightarrow{\lambda_i} \text{on the phone} \xrightarrow{\mu_i} \text{working} \ \ \text{(a phone each)}\\
\textbf{all working: } &\text{independent two-state chains: } \ \prod\nolimits_{i=1}^{n}\frac{\mu_i}{\lambda_i + \mu_i}\\
\textbf{CTMC? } &\text{✓: independent Expo clocks, one per worker; the first to ring}\\
&\text{flips its } x_i\text{: rate } \lambda_i \ (x_i = 1\text{: working) or } \mu_i \ (x_i = 0)\\
\textbf{reversible? } &\text{✓: independent parts, each a two-state birth–death chain (✓)}\\
\textbf{a phone broken: } &\text{still reversible, cut off to } A = \text{not all on the phone:}\\
&P(\text{all working}) = \prod\nolimits_{i=1}^{n}\frac{\mu_i}{\lambda_i + \mu_i} \Big/ \Big(1 - \prod\nolimits_{i=1}^{n}\frac{\lambda_i}{\lambda_i + \mu_i}\Big)
\end{aligned}
$$

##### ▸ 4.3 hospital: type $i$ needs $w_i$ of the capacity $C$

Type $i$: $\text{PP}(\lambda_i)$, stays $\text{Expo}(\mu_i)$; $\theta_i = \frac{\lambda_i}{\mu_i}$.
$$
\begin{aligned}
\textbf{states: } &n = (n_1, \dots, n_k) \text{ with } \sum\nolimits_{i=1}^{k}n_iw_i \le C \ \ (\text{the set } S)\\
\textbf{rates: } &G_{n,n+e_i} = \lambda_i \ (n + e_i \in S), \quad G_{n,n-e_i} = n_i\mu_i \quad (e_i\text{: one of type } i)\\
\boldsymbol{C = \infty}\textbf{: } &\text{independent M/M/}\infty \text{ (✓ reversible): } \pi(n) = \prod\nolimits_{i=1}^{k}e^{-\theta_i}\frac{\theta_i^{n_i}}{n_i!}\\
\boldsymbol{C < \infty}\textbf{: } &\text{cut off to } S \text{ (still reversible): } \ \pi(n) = c\prod\nolimits_{i=1}^{k}\frac{\theta_i^{n_i}}{n_i!}, \ \ n \in S \ \ (c\text{: sum 1})\\
\textbf{admitted: } &\text{type } i \text{ at rate } \lambda_i\sum\nolimits_{n:\,n + e_i \in S}\pi(n) \ \text{(PASTA)}\\
\textbf{overall: } &\text{fraction admitted} = \text{(sum of these rates)} \,/\, \sum\nolimits_{i=1}^{k}\lambda_i
\end{aligned}
$$

##### ▸ 4.4 $n$ servers $\mu_i$: an arrival takes an idle one at random

$$
\begin{aligned}
\textbf{state: } &S = \text{set of busy servers (the } \mu_i \text{ differ: their number is not enough)}\\
\textbf{rates: } &G_{S,S \cup \{j\}} = \frac{\lambda}{n - \lvert S \rvert}, \quad G_{S,S \setminus \{j\}} = \mu_j \quad \text{(finite, irreducible via } \emptyset)\\
\textbf{reversible? } &\text{✓: } \pi(S) = c\,(n - \lvert S \rvert)!\prod\nolimits_{i \in S}\frac{\lambda}{\mu_i} \text{ solves}\\
&\pi(S)\frac{\lambda}{n - \lvert S \rvert} = \pi(S \cup \{j\})\mu_j\text{; } \ c\text{: } \sum\nolimits_{S \subseteq \{1, \dots, n\}}\pi(S) = 1 \ \ (2^n \text{ sets})
\end{aligned}
$$

#### 5. Birth–death queue: $X(t)$ = number in the system

> Arrivals $\text{PP}(\lambda)$; $s$ servers $\text{Expo}(\mu)$, $\mu = 1 /$ (mean service time) in $\lambda$'s unit (10 min: 6 per hour); $\theta = \lambda / \mu$; only $n \to n \pm 1$ (birth–death); no limit: $K = \infty$.
> $$
> \begin{aligned}
> \textbf{rates: } &\text{up } G_{n,n+1} \text{ (one enters), down } G_{n,n-1} \text{ (one leaves)}\\
> \boldsymbol{\pi_n}\textbf{: } &\text{detailed balance: } \ \pi_nG_{n,n+1} = \pi_{n+1}G_{n+1,n} \implies\\
> &\pi_n = \pi_0\prod_{k=0}^{n-1}\frac{G_{k,k+1}}{G_{k+1,k}}, \qquad \sum\nolimits_{n=0}^{K}\pi_n = 1\\
> \textbf{average number: } &L = \sum\nolimits_{n=0}^{K}n\,\pi_n \quad \text{(long-run average, the steady number)}\\
> \textbf{rate who enter: } &\lambda_{\text{eff}} = \sum\nolimits_{n=0}^{K}\pi_nG_{n,n+1} \quad \text{(throughput; those who stay)}\\
> \textbf{average time: } &\text{in the system, per customer who enters: } \ W = L / \lambda_{\text{eff}} \ \text{(Little)}
> \end{aligned}
> $$

##### 5.1 rates: which queue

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

##### 5.2 chain: $E$, diagram, $\lambda_n$, $J$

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

##### 5.3.1 $\pi_n$: at most $K$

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

##### 5.3.2 $\pi_n$: no limit

$$
\begin{aligned}
\textbf{exists: } &\iff \sum\nolimits_{n \ge 0}\prod\nolimits_{k=0}^{n-1}\frac{G_{k,k+1}}{G_{k+1,k}} < \infty \quad \text{(irreducible, non-explosive:}\\
&\text{rates bounded, or } \sum\nolimits_{n \ge 0}1/G_{n,n+1} = \infty \text{ (e.g. births } (n + 1)\lambda))\\
\textbf{classify M/M/1: } &\theta < 1 \text{ positive recurrent, } \theta = 1 \text{ null recurrent, } \theta > 1 \text{ transient}\\
\textbf{show Poisson: } &\pi_{n+1} = \frac{\theta}{n + 1}\pi_n \Rightarrow \pi_n = \pi_0\frac{\theta^n}{n!}; \ \sum\nolimits_{n \ge 0}\frac{\theta^n}{n!} = e^\theta \Rightarrow \pi_0 = e^{-\theta}\\
\textbf{M/M/}\boldsymbol{\infty}\textbf{: } &\text{number in the system} \sim \text{Poisson}(\theta)\text{: mean} = \text{variance} = \theta
\end{aligned}
$$

##### 5.4 averages: enter, rejected, wait

$$
\begin{aligned}
\textbf{rate who enter: } &\lambda_{\text{eff}} = \lambda\sum\nolimits_{n=0}^{K}\pi_nb_n\text{; } \ \text{only if all enter unless full: } \lambda(1 - \pi_K)\\
\textbf{proportion enter: } &\frac{\lambda_{\text{eff}}}{\lambda} = \sum\nolimits_{n=0}^{K}\pi_nb_n \ \ \text{of potential customers (PASTA)}\\
\textbf{rejected: } &\text{(lost, blocked, who leave): proportion } 1 - \lambda_{\text{eff}} / \lambda\\
\textbf{average wait: } &\text{in the queue: } W_q = W - 1/\mu \quad \text{("waiting time": give both)}\\
\textbf{arrival sees } \boldsymbol{n}\textbf{: } &\text{w.p. } \pi_n \quad \text{(PASTA)}\\
\textbf{busy, full: } &\text{all servers busy: } \sum\nolimits_{n \ge s}\pi_n\text{; full: } \pi_K\text{; empty: } \pi_0\\
\textbf{M/M/1: } &L = \frac{\theta}{1 - \theta} = \frac{\lambda}{\mu - \lambda}, \ \ W = \frac L\lambda = \frac{1}{\mu - \lambda}, \ \ P(X \ge k) = \theta^k
\end{aligned}
$$

##### 5.5 time to go up: $E[T_{i \to j}]$

$$
\begin{aligned}
\textbf{one step up: } &T_{i \to i+1} = \text{time from } i \text{ to } i + 1\text{; condition on the first jump:}\\
&E[T_{i \to i+1}] = \frac{1}{G_{i,i+1}} + \frac{G_{i,i-1}}{G_{i,i+1}}E[T_{i-1 \to i}], \quad E[T_{0 \to 1}] = \frac{1}{G_{01}}\\
\boldsymbol{i} \textbf{ to } \boldsymbol{j}\textbf{: } &E[T_{i \to j}] = E[T_{i \to i+1}] + E[T_{i+1 \to i+2}] + \cdots + E[T_{j-1 \to j}]\\
\textbf{linear rates: } &\text{births } (i + 1)\lambda\text{, deaths } i\mu\text{: } \ E[T_{i \to i+1}] = \frac{1}{(i + 1)\lambda}\sum\nolimits_{k=0}^{i}\Big(\frac\mu\lambda\Big)^k\\
\textbf{Yule: } &\text{births } i\lambda\text{, no deaths: } T_{i \to i+1} = H_i = \text{first of } i \text{ Expo}(\lambda) \sim \text{Expo}(i\lambda)
\end{aligned}
$$

##### ▸ 5.6 machines: working, failed, busy

$M$ machines, each works $\text{Expo}(\lambda)$ (machines that differ: $\bbox[#1F3864,1pt]{\color{white}{\boldsymbol{\to}\,\textbf{3.3}}}$); $s$ repairpersons (repairmen, servicemen), a repair takes $\text{Expo}(\mu)$; failed = down = not in use.
$$
\begin{aligned}
\textbf{chain: } &X(t) = \text{number failed: finite + irreducible, } \pi \text{ exists, unique;}\\
&E = \{0, \dots, M\}, \ \ G_{n,n+1} = (M - n)\lambda, \ \ G_{n,n-1} = \min(n, s)\,\mu\\
\boldsymbol{X} = \textbf{number up: } &G_{n,n-1} = n\lambda, \ \ G_{n,n+1} = \min(M - n, s)\,\mu \ \ (n \text{ up: } M - n \text{ failed})\\
\boldsymbol{\pi}\textbf{: } &\pi(n \text{ failed}) \propto \prod\nolimits_{k=0}^{n-1}\frac{(M - k)\lambda}{\min(k + 1, s)\,\mu} \quad \text{(detailed balance)}\\
\boldsymbol{M = 2, s = 1}\textbf{: } &\pi \propto \Big(1, \frac{2\lambda}{\mu}, \frac{2\lambda^2}{\mu^2}\Big) \ \text{ for } 0, 1, 2 \text{ failed } (= 2, 1, 0 \text{ up})\\
\textbf{all working: } &\pi(\text{no machine failed}) = \pi_0 \quad (X = \text{number up: } \pi_M)\\
\textbf{average failed: } &L = \sum\nolimits_{n=0}^{M}(\text{number failed in state } n)\,\pi_n; \ \ \textbf{average up: } M - L\\
\textbf{availability: } &\text{by symmetry, each machine works (average up)} / M \text{ of the time}\\
\textbf{repairpersons: } &\ge 1 \text{ busy: } 1 - \pi(\text{none failed})\text{; all } s \text{ busy: } \sum\nolimits_{n=s}^{M}\pi(n \text{ failed})
\end{aligned}
$$

#### 6. Several queues: station $r$ has effective arrival rate $\lambda_r$

> $$
> \begin{aligned}
> \textbf{traffic equations: } &\lambda_r = \alpha_r + \sum\nolimits_{k=1}^{R}\lambda_kp_{kr} \quad (\alpha_r\text{: from outside; } p_{kr}\text{: } k \text{ to } r)\\
> \textbf{each station: } &\text{a queue } \bbox[#1F3864,1pt]{\color{white}{\boldsymbol{\to}\,\textbf{5}}} \text{ with arrival rate } \lambda_r\text{: } \ \theta_r = \lambda_r / \mu_r\text{, own } \pi^{(r)}\\
> \textbf{together: } &\pi(n_1, \dots, n_R) = \prod\nolimits_{r=1}^{R}\pi^{(r)}_{n_r} \quad \text{(product form)}\\
> \textbf{averages: } &L = \sum\nolimits_{r=1}^{R}L_r, \quad W = L \,/\, (\text{rate from outside}) \ \ \text{(Little)}
> \end{aligned}
> $$

##### 6.1 parallel: one queue per server

Jobs $\text{PP}(\lambda)$, each sent to server $r$ w.p. $p_r$; servers $r = 1, \dots, R$: $\text{Expo}(\mu_r)$, each fits $K$ jobs (1 in service, $K - 1$ waiting); a job sent to a full server is rejected and leaves.
$$
\begin{aligned}
\textbf{independent? } &\text{✓: a split (thinning): server } r \text{ gets its own PP}(\lambda p_r)\text{, independent}\\
&\text{of the others} \implies \text{independent M/M/1/}K \text{ queues, } \theta_r = \frac{\lambda p_r}{\mu_r}\\
\textbf{each queue: } &\text{finite + irreducible} \implies \pi^{(r)} \text{ exists; detailed balance:}\\
&\lambda p_r\pi^{(r)}_{n-1} = \mu_r\pi^{(r)}_n \implies \pi^{(r)}_n = \pi^{(r)}_0\theta_r^n \ \ (n \le K),\\
&\pi^{(r)}_0 = \frac{1 - \theta_r}{1 - \theta_r^{K+1}} \quad \Big(\theta_r = 1\text{: } \pi^{(r)}_n = \frac{1}{K + 1}\Big)\\
\textbf{rejected: } &\text{proportion} = \sum\nolimits_{r=1}^{R}p_r\,\pi^{(r)}_K \quad \text{(PASTA at each server)}\\
\textbf{throughput: } &\lambda_{\text{eff}} = \sum\nolimits_{r=1}^{R}\lambda p_r\big(1 - \pi^{(r)}_K\big) = \lambda\,(1 - \text{proportion rejected})\\
\textbf{average number: } &L = \sum\nolimits_{r=1}^{R}L_r, \qquad L_r = \sum\nolimits_{n=0}^{K}n\,\pi^{(r)}_n\\
\textbf{average time: } &\text{in the system, per job that enters: } \ W = L / \lambda_{\text{eff}} \ \text{(Little)}\\
\textbf{sees } \boldsymbol{n_r} \textbf{ at } \boldsymbol{r}\textbf{: } &\text{his time } T\text{: } \ E[T] = \sum\nolimits_{r=1}^{R}p_r\,E[T \mid \text{sent to } r],\\
&E[T \mid \text{sent to } r] = \begin{cases}\frac{n_r + 1}{\mu_r}, & n_r < K \ \textbf{(memoryless)}\\ 0, & n_r = K \ \text{(rejected)}\end{cases}
\end{aligned}
$$

##### 6.2 series: tandem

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

##### 6.3.1 feedback: $\lambda_r$, $\pi$, $L$, $W$

$\text{PP}(\alpha) \to$ station 1 ($\mu_1$) $\to$ station 2 ($\mu_2$) $\to$ back to station 1 w.p. $p$, leaves w.p. $q = 1 - p$. $X = (X_1, X_2)$: numbers at the stations.
$$
\begin{aligned}
\textbf{arrival rates: } &\lambda_1 = \alpha + p\lambda_2, \ \lambda_2 = \lambda_1 \implies \lambda_1 = \lambda_2 = \frac\alpha q\\
\textbf{utilization: } &\theta_r = \frac{\lambda_r}{\mu_r} = \frac{\alpha}{q\mu_r} \qquad (\text{need } \theta_r < 1)\\
\textbf{stationary: } &\pi(n_1, n_2) = (1 - \theta_1)\theta_1^{n_1}(1 - \theta_2)\theta_2^{n_2} \quad (\text{product of M/M/1 forms})\\
\textbf{average number: } &L = \sum\nolimits_{r=1}^{2}\frac{\theta_r}{1 - \theta_r}; \quad \textbf{average time: } W = \frac L\alpha \ \ (\alpha\text{: from outside})
\end{aligned}
$$

##### 6.3.2 feedback: irreducible, balance, verify $\pi$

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
&(0, n_2)\text{: } \ \mu_2 + \alpha = \alpha + \mu_2 \ ✓ \qquad \sum\nolimits_{n_1, n_2 \ge 0}\pi(n_1, n_2) = 1 \ ✓
\end{aligned}
$$

$$
\begin{aligned}
\textbf{pos. recurrent: } &\text{✓: irreducible, rates} \le \alpha + \mu_1 + \mu_2\text{, this } \pi \text{ solves } \pi G = 0
\end{aligned}
$$

##### 6.4 closed (CONWIP): $N$ jobs

A job that leaves from the last station $e$ is at once replaced by a new job at station 1 (stations $r = 1, \dots, R$ with service means $m_r$, so $p_{e1} = 1$).
$$
\begin{aligned}
\textbf{visit ratios: } &\text{traffic equations with } \alpha_r = 0\text{: } \ \lambda_r = \sum\nolimits_{k=1}^{R}\lambda_kp_{kr}\text{; set one } \lambda_r = 1\\
\textbf{loads: } &\theta_r = \lambda_rm_r\\
\textbf{stationary: } &\text{finite + irreducible (every job cycles)} \implies \pi \text{ exists, unique;}\\
&\pi(n) = C\prod\nolimits_{r=1}^{R}\theta_r^{n_r}, \quad n = (n_r), \ \sum\nolimits_{r=1}^{R}n_r = N\\
&\text{list all states with their weights } \prod\nolimits_{r=1}^{R}\theta_r^{n_r}\text{; } \ C = \frac{1}{\text{sum of weights}}\\
\textbf{throughput: } &\text{of station } r\text{: } \ \text{TH}_r = \frac{P(n_r > 0)}{m_r}\text{; system: TH} = \text{TH}_e\\
\textbf{average time: } &\text{per job: } W = N / \text{TH} \quad (\text{Little: } L = N\text{, rate that enters} = \text{TH})\\
\textbf{double it? } &\text{TH}_r = \frac{\lambda_r}{\lambda_e}\text{TH} = \frac{P(n_r > 0)}{m_r}\text{, and } P(n_r > 0) \le 1 \text{ for every } N\\
&\implies 2\,\text{TH needs every } P(n_r > 0) \le \tfrac12 \text{ now; else impossible}
\end{aligned}
$$
