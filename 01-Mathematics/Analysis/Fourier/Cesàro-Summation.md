# Cesàro Summation

## Definition: Cesàro Summation

设 $\sum_{n=1}^{\infty}a_n$ 为无穷级数，$\{S_n\}$ 是它的部分和数列，如果 $\{S_n\}$ 的算术平均

$$
\sigma_n=\frac{S_1+\cdots+S_n}{n}\qquad(n=1,2,\ldots)
$$

是一个收敛数列，即 $\lim_{n\to\infty}\sigma_n=\sigma$，就称级数 $\sum_{n=1}^{\infty}a_n$ 在 Cesàro 意义下收敛（或均值意义下收敛）。

记为 $\sum_{n=1}^{\infty}a_n=\sigma\ (C)$，这时称 $\sum_{n=1}^{\infty}a_n$ 可以 Cesàro 求和。

容易看出，如果级数$\sum_{n=1}^{\infty}a_n$在原来意义下收敛于$s$，即$\lim_{n\to\infty}S_n=s$,那么$\{S_n\}$的算术平均序列

$$
\sigma_n=\frac{S_1+\cdots+S_n}{n}\qquad(n=1,2,\ldots)
$$

也以$s$为极限，即在 Cesàro 意义下也收敛,而且有相同的和$s$.

>  Cesàro 和可以让原来无法收敛的级数收敛，比如$\{(-1)^n\}$这样序列构成的级数。

现设

$$
f(x)\sim\frac{a_0}{2}+\sum_{n=1}^{\infty}(a_n\cos nx+b_n\sin nx).
$$

它的部分和

$$
S_n(x_0)=\frac{1}{\pi}\int_0^{\pi}
\bigl(f(x_0+t)+f(x_0-t)\bigr)
\frac{\sin\left(n+\frac12\right)t}{2\sin\frac t2}\,dt,
$$

因而它的算术平均

$$
\begin{aligned}
\sigma_n(x_0)
&=\frac{1}{n}\sum_{k=0}^{n-1}S_k(x_0)\\
&=\frac{1}{n\pi}\int_0^{\pi}
\bigl(f(x_0+t)+f(x_0-t)\bigr)
\sum_{k=0}^{n-1}
\frac{\sin\left(k+\frac12\right)t}{2\sin\frac t2}\,dt\\
&=\frac{1}{2n\pi}\int_0^{\pi}
\bigl(f(x_0+t)+f(x_0-t)\bigr)
\left(\frac{\sin(nt/2)}{\sin(t/2)}\right)^2\,dt,
\end{aligned}
$$

这里我们用了三角恒等式

$$
\sum_{k=0}^{n-1}\sin\left(k+\frac12\right)t
=\frac{\sin^2(nt/2)}{\sin(t/2)}.
$$

式（2）对任何可积且绝对可积的 $f$ 都成立。特别地，取 $f=1$，这时 $S_n(x_0)=1$，所以 $\sigma_n(x_0)=1$，代入式（2），得

$$
\frac{1}{n\pi}\int_0^{\pi}
\left(\frac{\sin(nt/2)}{\sin(t/2)}\right)^2\,dt=1.
$$
## Theorem: Fejér Theorem

设 $f\in R[-\pi,\pi]$，如果 $f$ 在 $x_0$ 处有左、右极限 $f(x_0-)$、$f(x_0+)$，那么它的 Fourier 级数在 $x_0$ 处的 Cesàro 和为

$$
\frac12(f(x_0+)+f(x_0-)).
$$

### Proof Idea: 

记 $S=(f(x_0+0)+f(x_0-0))/2$，使用 Dini 判别法放缩。
### Proof

> 推论: 收敛必收于 $f(x_0+)+f(x_0-)$。

## Theorem: Fejér Theorem of Uniform Convergence

若 $f$ 是周期为 $2\pi$ 的连续函数，则它的 Fourier 级数在 Cesàro 意义下在 $\mathbb R$ 上一致收敛于 $f$。

### Proof Idea

使用连续性与 Dini 定理。

### Proof

## Theorem: Weierstrass Approximation

记

$$
T_n(x)=\frac{\alpha_0}{2}+\sum_{k=1}^n(\alpha_k\cos kx+\beta_k\sin kx)
$$

为 $n$ 次三角多项式。

若 $f$ 在 $[-\pi,\pi]$ 上连续，$f(-\pi)=f(\pi)$，则 $f$ 必能用三角多项式逼近。

### Proof Idea

延拓至全数轴，由 Fejér 定理通过级数 Cesàro 和逼近。
### Proof

