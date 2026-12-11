
# Improper Parametric Integral

## Theorem: Continuity

如果函数 $f(x,u)$ 在 $[a,+\infty)\times[\alpha,\beta]$ 上连续，而且积分 $\int_a^{+\infty}f(x,u)\,dx$ 在 $[\alpha,\beta]$ 上一致收敛，那么

$$
\varphi(u):=\int_a^{+\infty}f(x,u)\,dx
$$

在 $[\alpha,\beta]$ 上连续。

**Proof：** $\forall u_0\in[\alpha,\beta]$，$\int_a^{+\infty}f(x,u)\,dx$ 在 $u_0$ 处连续。由常义积分连续性定理，

$$
\lim_{u\to u_0}\varphi(u)
=\lim_{u\to u_0}\int_a^{+\infty}f(x,u)\,dx
=\int_a^{+\infty}f(x,u_0)\,dx=\varphi(u_0).
$$

**定理：Dini。** $f(x,u)$ 在 $[a,+\infty)\times[\alpha,\beta]$ 上连续、非负，如果由式（1）定义的 $\varphi$ 在 $[\alpha,\beta]$ 上连续，那么 $\int_a^{+\infty}f(x,u)\,dx$ 在 $[\alpha,\beta]$ 上一致收敛。

**Proof Idea：** 把 $\int_a^{+\infty}f(x,u)\,dx$ 切成级数，再用函数项级数的 Dini 定理。

**Proof：** 取

$$
a_n(u)=\int_{a+n-1}^{a+n}f(x,u)\,dx,\qquad n\in\mathbb N_+.
$$

由 $f$ 连续 $\Rightarrow$ Riemann 可积 $\Rightarrow a_n(u)$ 良定。

$f$ 非负 $\Rightarrow a_n(u)\ge0$。

$f$ 连续 $\Rightarrow a_n(u)$ 关于 $u$ 连续。

$$
\int_a^{+\infty}f(x,u)\,dx
=\lim_{N\to\infty}\int_a^{a+N}f(x,u)\,dx
=\lim_{N\to\infty}\sum_{n=1}^N a_n(u)
=\sum_{n=1}^{\infty}a_n(u)
$$

和函数在 $[\alpha,\beta]$ 上连续。

由函数项级数 Dini 定理，$\sum_{n=1}^{\infty}a_n(u)$ 在 $u\in[\alpha,\beta]$ 上一致收敛。

再使用函数项级数与反常积分的 Cauchy 收敛原理放缩即可证明。

注意 $[\alpha,\beta]$ 必须是有界闭区间。

**定理 18.3.3：** $[\alpha,\beta]$ 是一有限区间，在上定理条件下，$\varphi$ 在 $[\alpha,\beta]$ 上可积，且

$$
\int_{\alpha}^{\beta}\varphi(u)\,du
=\int_a^{+\infty}\left(\int_{\alpha}^{\beta}f(x,u)\,du\right)dx.
$$

**Proof：** 由上定理可知 $\varphi$ 连续，故 $\varphi$ 可积。那么

$$
\int_{\alpha}^{\beta}\left(\int_a^A f(x,u)\,dx\right)du
=\int_a^A\left(\int_{\alpha}^{\beta}f(x,u)\,du\right)dx.
$$

记 $F(x,u):=\int_a^A f(x,u)\,dx$。$A\to\infty$ 时，$F(x,u)$ 一致收敛于 $\varphi(u)$。

故

$$
\lim_{A\to\infty}\int_a^A\left(\int_{\alpha}^{\beta}f(x,u)\,du\right)dx
=\int_{\alpha}^{\beta}\left(\int_a^{\infty}f(x,u)\,dx\right)du
$$

成立。

**定理：** $f(x,u)$ 在 $[a,+\infty)\times[\alpha,+\infty)$ 上连续，$\int_a^{+\infty}f(x,u)\,dx$ 在 $u\in[\alpha,+\infty)$ 内闭一致收敛，$\int_{\alpha}^{+\infty}f(x,u)\,du$ 关于 $x\in[a,+\infty)$ 内闭一致收敛。

若

$$
\int_a^{+\infty}\left(\int_{\alpha}^{+\infty}|f(x,u)|\,du\right)dx
\quad\text{与}\quad
\int_{\alpha}^{+\infty}\left(\int_a^{+\infty}|f(x,u)|\,dx\right)du
$$

至少一个存在，则

$$
\int_a^{+\infty}\int_{\alpha}^{+\infty}f(x,u)\,du\,dx
\quad\text{与}\quad
\int_{\alpha}^{+\infty}\int_a^{+\infty}f(x,u)\,dx\,du
$$

存在且相等。

**Proof Idea：** 用上定理交换积分号再放缩。

**Proof：** 设 $\int_a^{+\infty}(\int_{\alpha}^{+\infty}|f(x,u)|\,du)dx$ 存在。

$\int_{\alpha}^{+\infty}f(x,u)\,du$ 收敛，和

$$
\left|\int_{\alpha}^{+\infty}f(x,u)\,du\right|
\le\int_{\alpha}^{+\infty}|f(x,u)|\,du.
$$

由比较判别法，$\int_a^{+\infty}|\int_{\alpha}^{+\infty}f(x,u)\,du|\,dx$ 收敛，从而 $\int_a^{+\infty}\int_{\alpha}^{+\infty}f(x,u)\,du\,dx$ 收敛。

$\forall\beta>\alpha$，$f$ 在 $[a,+\infty)\times[\alpha,\beta]$ 上连续，$\int_a^{+\infty}f(x,u)\,dx$ 关于 $u$ 在 $[\alpha,\beta]$ 一致收敛。

故 $\int_a^{+\infty}f(x,u)\,dx$ 在 $[\alpha,\beta]$ 上 Riemann 可积，

$$
\int_{\alpha}^{\beta}\left(\int_a^{+\infty}f(x,u)\,dx\right)du
=\int_a^{+\infty}\left(\int_{\alpha}^{\beta}f(x,u)\,du\right)dx.
$$

令 $\beta\to+\infty$：

$$
\int_{\alpha}^{+\infty}\int_a^{+\infty}f(x,u)\,dx\,du
=\lim_{\beta\to\infty}\int_a^{+\infty}\int_{\alpha}^{\beta}f(x,u)\,du\,dx.
$$

① $\int_{\alpha}^{\beta}f(x,u)\,du\to\int_{\alpha}^{+\infty}f(x,u)\,du$，$\beta\to\infty$，在 $[a,A]$ 上一致收敛。

②

$$
\left|\int_{\alpha}^{\beta}f(x,u)\,du\right|
\le\int_{\alpha}^{+\infty}|f(x,u)|\,du,
\qquad
\int_a^{+\infty}\int_{\alpha}^{+\infty}|f(x,u)|\,du\,dx\text{ 存在}.
$$

由 Weierstrass 判别法，$\int_a^{+\infty}(\int_{\alpha}^{\beta}f(x,u)\,du)dx$ 关于 $\beta$ 在 $[\alpha,+\infty)$ 上一致收敛。

$$
\begin{aligned}
\lim_{\beta\to\infty}\int_{\alpha}^{\beta}\left(\int_a^{+\infty}f(x,u)\,dx\right)du
&=\lim_{\beta\to\infty}\int_a^{+\infty}\int_{\alpha}^{\beta}f(x,u)\,du\,dx\\
&=\int_a^{+\infty}\lim_{\beta\to\infty}\int_{\alpha}^{\beta}f(x,u)\,du\,dx\\
&=\int_a^{+\infty}\int_{\alpha}^{+\infty}f(x,u)\,du\,dx
\end{aligned}
$$

存在有限。

**定理：**

（a）$f$ 在 $[a,+\infty)\times[\alpha,+\infty)$ 上连续非负。

（b）$\varphi(u)=\int_a^{+\infty}f(x,u)\,dx$，$\psi(x)=\int_{\alpha}^{+\infty}f(x,u)\,du$ 分别在 $[\alpha,+\infty)$ 和 $[a,+\infty)$ 上连续。

（c）$\int_{\alpha}^{+\infty}\varphi(u)\,du$、$\int_a^{+\infty}\psi(x)\,dx$ 至少有一个收敛。

那么另一个收敛，且两者相等。

**Proof：** Dini 定理 $\Rightarrow$（内闭）一致收敛。

**定理：** $f(x,u)$、$\frac{\partial f}{\partial u}(x,u)$ 在 $[a,+\infty)\times[\alpha,\beta]$ 上连续，$\int_a^{+\infty}\frac{\partial f}{\partial u}(x,u)\,dx$ 在 $[\alpha,\beta]$ 上一致收敛。

设存在 $u_0\in[\alpha,\beta]$，s.t. $\int_a^{+\infty}f(x,u_0)\,dx$ 收敛，则 $\int_a^{+\infty}f(x,u)\,dx$ 关于 $u$ 在 $[\alpha,\beta]$ 上可微，且

$$
\frac d{du}\left(\int_a^{+\infty}f(x,u)\,dx\right)
=\int_a^{+\infty}\frac{\partial f}{\partial u}(x,u)\,dx,
\qquad\forall u\in[\alpha,\beta].
$$

注：$[\alpha,\beta]$ 可换成其他区间（包括无穷区间）。

**证：** $n>a$，$n\in\mathbb N_+$，考虑 $\varphi_n(u)=\int_a^n f(x,u)\,dx$。$\varphi_n(u)$ 在 $[\alpha,\beta]$ 上连续可微，$\varphi'_n(u)=\int_a^n\frac{\partial f}{\partial u}(x,u)\,dx$。

$\varphi'_n(u)$ 关于 $u$ 在 $[\alpha,\beta]$ 上一致收敛。

由函数列的求导定理，$\{\varphi_n\}$ 在 $[\alpha,\beta]$ 一致收敛于一个可微函数。

$$
\begin{aligned}
\frac d{du}\left(\int_a^{+\infty}f(x,u)\,dx\right)
&=\frac d{du}\left(\lim_{n\to\infty}\varphi_n(u)\right)
=\lim_{n\to\infty}\varphi'_n(u)\\
&=\lim_{n\to\infty}\int_a^n\frac{\partial f}{\partial u}(x,u)\,dx
=\int_a^{+\infty}\frac{\partial f}{\partial u}(x,u)\,dx.
\end{aligned}
$$
