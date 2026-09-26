RFC 9002, Section 7.7, describes pacing at a rate proportional to the congestion window and gives $N=1.25$ as an example multiplier [1]:

$$
p(t)=N\frac{C(t)}{R},
$$

Here $C(t)$ is the current congestion window and $R$ is the smoothed RTT.

$N=1.25$ is a sensible choice during congestion avoidance. However, it is insufficient to sustain slow start's intended doubling every RTT, even under ideal conditions. Therefore, during slow start, a larger multiplier, $N=2$, is used in practice. For example, Linux TCP defaults to a slow-start pacing ratio of 200% [2]. Why 2, and how small could this multiplier be?

During slow start, each acknowledged byte increases the congestion window by one byte. An ACK therefore makes room for twice the amount it acknowledges: once by removing data from flight, and once by increasing the window.

Assume a constant RTT, unlimited application data, no losses, and enough bottleneck capacity that sending does not increase the RTT. ACKs return exactly one RTT after transmission. We distinguish two goals: **sending twice as much at an even rate over the same time interval**, and **doubling the amount sent in each RTT while allowing the rate to vary within that RTT**.

## 1. The starting point: evenly paced doubling

Suppose a window of $W$ bytes was sent evenly over one RTT. Its ACKs return at rate $W/R$. To send twice as much evenly over the following RTT, the sender needs a rate of $2W/R$ from the start of that ACK train.

At that point, the congestion window is still approximately $W$. Thus, $N=2$ gives the pacer enough headroom to follow the ACKs at twice their rate. As ACKs arrive, the window increases and the pacing limit rises further.

This argument uses a reference flight spread over a full RTT; it does not require subsequent flights to have identical shapes.

### Why a one-packet example can hide the problem

Packet granularity matters when the window is very small. Let the initial window be $M$ equal-sized packets, sent at times $0,R/M,\ldots,(M-1)R/M$. Assume one ACK per packet, immediate window updates, and a pacer that permits the first packet immediately and spaces subsequent packets according to its rate, without an extra burst allowance.

With $M=1$, the ACK at time $R$ increases the window directly from 1 to 2 packets. Even with $N=1$, the sender can send at times $R$ and $1.5R$, achieving the first doubling.

With $M=2$, the initial packets are sent at times 0 and $0.5R$. The first ACK, at time $R$, increases the window only to 3 packets. With $N=1$, the pacing rate is then $3/R$, whereas evenly paced doubling requires $4/R$. After sending a packet at $R$, the sender cannot send the next one at the desired time $1.25R$.

More generally, immediately after the first ACK, the rate requirement is

$$
N\frac{M+1}{R}\ge\frac{2M}{R},
\qquad\text{or}\qquad
N\ge\frac{2M}{M+1}.
$$

For $M=1$ this is 1; for $M=2$ it is $4/3$; as $M$ grows it approaches 2. The one-packet jump in the congestion window becomes negligible in the fluid limit.

As the window grows, each individual ACK produces a smaller relative increase in the congestion window, and the lower bound on $N$ rises. We therefore turn to a fluid model to analyze the limiting behavior as packet granularity becomes negligible.

## 2. What happens with N = 1 or N = 1.25?

We now use a fluid model: data and ACKs arrive continuously, and the pacer updates its rate continuously. Normalize time by the RTT, so that $R=1$, and write $I$ for the initial window. The initial flight uses the same pacer as subsequent transmissions.

### N = 1

The sender transmits the initial window evenly over $0\le t<1$. Its ACKs arrive evenly over $1\le t<2$, giving

$$
C(t)=I+I(t-1)=It.
$$

The amount sent during that second RTT is therefore

$$
\int_1^2 N C(t)\,dt
=I\int_1^2 t\,dt
=\frac{3}{2}I.
$$

The window reaches $2I$ at time 2, but only $1.5I$ has been sent during the preceding RTT. Increasing the window is not enough: the pacer must let the sender use it quickly enough.

### N = 1.25

The initial window is sent by time 0.8, so its ACKs arrive over $1\le t<1.8$. The congestion window is

$$
\frac{C(t)}{I}=
\begin{cases}
1+1.25(t-1),&1\le t<1.8,\\
2,&1.8\le t<2.
\end{cases}
$$

The amount sent during the second RTT is

$$
I\left[
\int_1^{1.8}1.25\bigl(1+1.25(t-1)\bigr)\,dt
+\int_{1.8}^{2}2.5\,dt
\right]=2I.
$$

This time, the sender catches up after the initial flight has been fully acknowledged. However, the next RTT's ACKs reflect a sending rate that increased during the previous RTT. Repeating the integration gives only $173I/48\approx3.604I$, rather than $4I$.

Thus the amounts sent in successive RTTs are

$$
I\;\longrightarrow\;2I\;\longrightarrow\;3.604I.
$$

The first doubling succeeds, but doubling cannot be sustained with $N=1.25$.

## 3. A weaker goal: doubling every RTT

Suppose we allow the rate to increase within each RTT, rather than requiring an even rate throughout the interval. A continuous sending rate that doubles every RTT has the form

$$
r(t)=A2^t.
$$

Its in-flight data is

$$
F(t)=\int_{t-1}^{t}r(s)\,ds
=\frac{r(t)}{2\ln2}.
$$

In the fully utilized-window regime, $C(t)=F(t)$, so the pacing limit permits this trajectory exactly when

$$
N C(t)\ge r(t)
\quad\Longleftrightarrow\quad
N\ge2\ln2\approx1.386.
$$

This also matches slow start's window growth: $C'(t)=r(t-1)=r(t)/2$. To see why a smaller gain cannot sustain doubling, a pacing-limited exponential trajectory $C(t)\propto e^{\lambda t}$ satisfies

$$
C'(t)=N C(t-1),
\qquad
\lambda e^\lambda=N.
$$

Doubling requires $\lambda=\ln2$, which gives $N=2\ln2$. Any smaller $N$ gives a smaller exponential growth rate.

**The lower bound is on the pacing gain needed for sustained doubling in this fluid model.** It is not a universal lower bound on how many packets a particular implementation sends in a particular RTT. Tiny windows can temporarily benefit from whole-packet window updates and immediate packet transmission, as the earlier example illustrates.

## 4. The connection to BBRv3

The same continuous-growth reasoning explains BBRv3's STARTUP pacing gain of approximately $4\ln2\approx2.77$ [3]. The coefficient differs because BBR paces against an estimated delivery rate rather than directly against $C/R$.

In the simplified model used by Google's published STARTUP gain simulator, bandwidth is estimated from the amount acknowledged over the preceding RTT [4]. With the RTT normalized to 1, the corresponding fluid estimate is

$$
\widehat{B}(t)
=\int_{t-1}^{t}r(s-1)\,ds
=\int_{t-2}^{t-1}r(u)\,du
=\frac{r(t)}{4\ln2}.
$$

Pacing at $G\widehat{B}(t)$ therefore requires $G=4\ln2$ to sustain $r(t)\propto2^t$. The additional factor of 2 comes from the extra RTT of lag: the integration interval is $[t-2,t-1]$ instead of $[t-1,t]$.

These are the same growth calculation with different reference quantities. The moving-average expression above is an analytical model, not a complete description of BBR's delivery-rate sampler.

| Goal or reference quantity | Gain |
|:--|--:|
| Even doubling of a full-RTT reference flight, using $C/R$ in the fluid limit | $2$ |
| Sustained per-RTT doubling with a continuously increasing rate, using $C/R$ | $2\ln2\approx1.386$ |
| The corresponding BBR STARTUP calculation, using the lagged delivery-rate estimate | $4\ln2\approx2.773$ |

## References

1. [RFC 9002, Section 7.7: Pacing](https://www.rfc-editor.org/rfc/rfc9002.html#section-7.7).
2. Linux kernel documentation, [*IP Sysctl*, `tcp_pacing_ss_ratio`](https://www.kernel.org/doc/html/latest/networking/ip-sysctl.html#tcp-pacing-ss-ratio-integer). The documented default is 200%.
3. Google BBR team, [*BBRv3: Algorithm Bug Fixes and Public Internet Deployment*](https://www.ietf.org/proceedings/117/slides/slides-117-ccwg-bbrv3-algorithm-bug-fixes-and-public-internet-deployment-00.pdf), IETF 117, July 2023, slide 8. Reports the STARTUP pacing-gain change from 2.89 to 2.77.
4. Google BBR, [*STARTUP gain simulator*](https://github.com/google/bbr/blob/master/Documentation/startup/gain/simulation/startup.c), particularly `update_estimated_bw()`.
