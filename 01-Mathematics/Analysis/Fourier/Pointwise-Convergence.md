## Dirichlet Integral

固定级数为

$$
\begin{aligned}
S_n(x_0)
&=\frac{a_0}{2}+\sum_{k=1}^n(a_k\cos kx_0+b_k\sin kx_0)\\
&=\frac1{2\pi}\int_{-\pi}^{\pi}f(x)\,dx
+\sum_{k=1}^n\int_{-\pi}^{\pi}f(x)(\cos kx\cos kx_0+\sin kx\sin kx_0)\,dx\\
&=\frac1\pi\int_{-\pi}^{\pi}f(x)\left(\frac12+\sum_{k=1}^n\cos k(x-x_0)\right)\,dx.
\end{aligned}
$$

由三角恒等式

$$
=\frac1\pi\int_{-\pi}^{\pi}f(x)
\frac{\sin\left(n+\frac12\right)(x-x_0)}{2\sin\frac12(x-x_0)}\,dx.
$$

作变量替换 $t=x-x_0$，积分区间改为 $[x_0-\pi,x_0+\pi]$。

积分变为

$$
S_n(x_0)=\frac1\pi\int_{-\pi}^{\pi}f(t+x_0)
\frac{\sin\left(n+\frac12\right)t}{2\sin\frac t2}\,dt.
$$

表示为 $\int_{-\pi}^0+\int_0^{\pi}$，对前积分变量为 $t=-u$，那么有


$$
S_n(x_0)=\frac1\pi\int_0^{\pi}[f(x_0+t)+f(x_0-t)]
\frac{\sin\left(n+\frac12\right)t}{2\sin\frac t2}\,dt,
$$

^dirichlet-integral

称为 Dirichlet 积分。

$$
\frac{\sin\left(n+\frac12\right)t}{2\sin\frac t2}
$$

称为 Dirichlet 核。

这样一来Fourier级数的收敛问题，就变为研究含有参变量$n$的积分当$n \to \infty$时是否有极限的问题.

## Pointwise Convergence

将 $S_n(x)=\frac1\pi(\int_0^{\delta}+\int_{\delta}^{\pi})$，$\delta$ 为任意小正数。

由于函数

$$
\frac{f(x_0+t)+f(x_0-t)}{2\sin\frac t2}
$$

在 $[\delta,\pi]$ 上可积且绝对可积，由 [[Fourier-Series#Theorem Riemann-Lebesgue Lemma|Riemann-Lebesgue引理]]，$n\to\infty$ 时 $\int_{\delta}^{\pi}\to0$。

### Localized Principle

$S_n(x_0)$ 极限只依赖于 $\frac1\pi\int_0^{\delta}$，即 $f$ 的 Fourier 级数在 $x_0$ 处是否收敛只与 $x_0$ 附近 $f$ 的值有关。

### Theorem: **Dini 判别法：**

$f\in R[-\pi,\pi]$，对某个实数 $s\in\mathbb R$，令

$$
\varphi(t)=f(x_0+t)+f(x_0-t)-2s.
$$

若 $\exists\delta>0$，$\varphi(t)/t$ 在 $[0,\delta]$ 上可积且绝对可积，$f$ 的 Fourier 级数在 $x_0$ 处收敛于 $S$。

#### Proof

使用

$$
\frac2\pi\int_0^{\pi}\frac{\sin\left(n+\frac12\right)t}{2\sin\frac t2}\,dt=1,
$$

![[Pointwise-Convergence#^dirichlet-integral]]

代入 $S_n(x_0)$，故有

$$
\lim_{n\to\infty}S_n(x_0)=s.
$$

### Lipschitz Condition

#### Definition

设 $f$ 为定义在 $x_0$ 附近的函数。若 $\exists\delta>0$、$L>0$ 和 $\alpha\in(0,1]$，使 $t\in(0,\delta]$ 时

$$
|f(x_0+t)-f(x_0+)|\le Lt^{\alpha},
\qquad
|f(x_0-t)-f(x_0-)|\le Lt^{\alpha}.
$$

则称 $f$ 在 $x_0$ 附近满足 $\alpha$ 阶 Lipschitz 条件。

> **Remarks:** Lipschitz条件是相比于线性推广了的一种误差估计。

#### Theorem: Lipschitz Pointwise Convergence

若 $f\in R[-\pi,\pi]$ 在 $x_0$ 附近满足 $\alpha$ 阶 Lipschitz 条件，那么 $f$ 的 Fourier 级数在 $x_0$ 处收敛于

$$
\frac{f(x_0+)+f(x_0-)}2.
$$

**证明：** 令 $S=\frac{f(x_0+0)+f(x_0-0)}2$，与 Dini 判别法。

#### Theorem: Pointwise Convergence in Derivative Form

设 $f\in R[-\pi,\pi]$。

若 $f$ 在 $x_0$ 处存在导数 $f'(x_0)$ 或有两个有限单侧导数

$$
f'_+(x_0)=\lim_{t\to0^+}\frac{f(x_0+t)-f(x_0)}t,
\qquad
f'_-(x_0)=\lim_{t\to0^+}\frac{f(x_0-t)-f(x_0)}{-t},
$$

那么 $f$ 的 Fourier 级数在 $x_0$ 处收敛于 $f(x_0)$。

若仅有两个有限的广义单侧导数

$$
\lim_{t\to0^+}\frac{f(x_0+t)-f(x_0+)}t,
\qquad
\lim_{t\to0^+}\frac{f(x_0-t)-f(x_0-)}{-t},
$$

那么 $f$ 的 Fourier 级数在 $x_0$ 处收敛于

$$
\frac{f(x_0+)+f(x_0-)}2.
$$

**证明：** 可以直接转化为[[Pointwise-Convergence#Theorem Lipschitz Pointwise Convergence|上一条定理]]。

#### Definition

如果存在 $[a,b]$ 的一个分割

$$
a=t_0<t_1<\cdots<t_n=b,
$$

使得按以下方式定义在每个子区间 $[t_{i-1},t_i]$ 上的函数

$$
g_i(x)=
\begin{cases}
f(t_{i-1}+), & x=t_{i-1},\\
f(x), & x\in(t_{i-1},t_i),\\
f(t_i-), & x=t_i
\end{cases}
\qquad (i=1,\cdots,n),
$$

都是可微的（在两个端点处单侧可微），则称函数 $f$ 在 $[a,b]$ 上是分段可微的。

根据这个定义，我们有：

#### Theorem

如果周期为 $2\pi$ 的函数 $f$ 在 $[-\pi,\pi]$ 上是分段可微的，那么 $f$ 的 Fourier 级数在每点 $x_0$ 处收敛于 $(f(x_0+)+f(x_0-))/2$。特别是在 $f$ 的连续点处，它收敛于 $f(x_0)$。

只要 $f$ 在 $[-\pi,\pi]$ 上有一阶导数即可展开！（与此同时，展开成幂级数需要无穷维导数）

**证明：** 可以直接转化为[[Pointwise-Convergence#Theorem Pointwise Convergence in Derivative Form|上一条定理]].

将偶函数展开为 Fourier 级数：作延拓 $\widetilde f$，再积分算系数。

若只在 $(0,\pi)$ 上有定义：

- 作 $f(x)=f(-x)$，$x\in(0,\pi)$，则为偶性延拓，级数只含余弦项。
- 作 $f(x)=-f(-x)$，则为奇性延拓，级数只含正弦项。