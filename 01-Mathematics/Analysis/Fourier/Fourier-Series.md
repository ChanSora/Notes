# Fourier Series

## Orthogonality

对连续函数

$$
C[a,b]:=\{f(x):f\text{ 在 }[a,b]\text{ 连续}\}.
$$

定义内积：

$$
\langle f,g\rangle=\int_a^b f(x)g(x)\,dx
$$

这些连续函数构成了一个线性空间。

范数：

$$
\|f\|^2=\langle f,f\rangle=\int_a^b f^2(x)\,dx
$$

正交性：

$$
\langle f,g\rangle=0\Rightarrow f,g\text{ 正交}.
$$

三角函数系:

$\{1,\cos x,\sin x,\cos 2x,\sin 2x,\ldots\}$。

三角函数系具有**正交性**。

证明：使用积化和差公式即可。

定义：

$$
R[-\pi,\pi]:=\{f:f\text{ 以 }2\pi\text{ 为周期且 }[-\pi,\pi]\text{ 上可积且绝对可积}\}.
$$

> **Remarks:** 这样的函数通常可以表达成这样的形式:
> $$f(x) = \sum_{n=0}^{\infty}A_n\sin(nx+\phi_n)$$

对满足这样条件的$f$，我们定义Fourier级数:

## Definition

$f\in R[-\pi,\pi]$，称由

$$
a_n=\frac1\pi\int_{-\pi}^{\pi}f(x)\cos nx\,dx,
\qquad
b_n=\frac1\pi\int_{-\pi}^{\pi}f(x)\sin nx\,dx
$$

确定的 $a_n,b_n$ 为 $f$ 的 Fourier 系数，$a_n,b_n$ 确定的级数为 $f$ 的 Fourier 级数。

记为

$$
f(x)\sim\frac{a_0}{2}+\sum_{n=1}^{\infty}(a_n\cos nx+b_n\sin nx).
$$

> **Remarks:** 可以将函数看作函数空间中的向量，Fourier 系数描述了该向量在三角函数正交系各个方向上的分量。Fourier 级数则是利用这些分量对原函数进行重构的形式表达。

## Theorem: Riemann-Lebesgue Lemma

设 $f$ 在 $[a,b]$ 上可积且绝对可积，有

$$
\lim_{\lambda\to+\infty}\int_a^b f(x)\cos\lambda x\,dx=0,
\qquad
\lim_{\lambda\to+\infty}\int_a^b f(x)\sin\lambda x\,dx=0.
$$

> **Remarks:** 从这个定理我们可以推导出:
> 对满足$f \in R[-\pi, \pi]$的函数，有
> $$\lim_{n \to \infty}a_n = \lim_{n \to \infty}b_n = 0$$

### Intuition

直观上讲，将可积函数与三角函数相乘并积分时，随着三角函数频率的升高，其周期不断缩短。在原函数变化较小的局部区间内，相邻正负半周期的积分贡献近似相等，因而趋于相互抵消。由原函数的可积性，局部近似产生的总误差可以得到控制。因此，原函数在相应频率上的 Fourier 系数趋于零。

### Proof Idea

我们实际上需要证明两个函数的内积趋于0. 这里的积分区间始终不变，逐渐变密的是三角函数的频率。同时由函数的可积性，函数局部振幅的加权和会趋于0，同时$f(x)$和三角函数都有界，那么我们就可以构造一个随$\lambda$逐渐变细的划分，每个局部产生的$f(x) - f(x_i)$和$f(x_i)$都是可以被控制的。通过这样的构造使整个积分趋于0.

### Proof

首先 $f$ 有界，$\exists M$，使得
   $$
   |f(x)|\le M,\qquad \forall x\in[a,b].
   $$

把区间 $n$ 等分，
$$
x_i=a+\frac{i}{n}(b-a).
$$

取 $n=[\sqrt{\lambda}]$。有

$$
\lim_{n\to\infty}\sum\omega_i\Delta x_i=0.
$$

([[Riemann 可积的Darboux判据]])

> 这里 $n$ 的取法，只需保证它随 $\lambda$ 一起 $\to\infty$ 且$n=o(\lambda)$即可。

$$
\begin{aligned}
|\int_a^b f(x)\cos\lambda x\,dx|
&=|\sum_{i=1}^n\int_{x_{i-1}}^{x_i}f(x)\cos\lambda x\,dx|\\
&\leq|\sum_{i=1}^n\int_{x_{i-1}}^{x_i}
\bigl(f(x)-f(x_{i-1})\bigr)\cos\lambda x\,dx
|+|\sum_{i=1}^n\int_{x_{i-1}}^{x_i}
f(x_{i-1})\cos\lambda x\,dx|.
\end{aligned}
$$

对前段，

$$
\begin{aligned}
&|\sum_{i=1}^n\int_{x_{i-1}}^{x_i}
\bigl(f(x)-f(x_{i-1})\bigr)\cos\lambda x\,dx|\\
&\le\sum_{i=1}^n\int_{x_{i-1}}^{x_i}
|f(x)-f(x_{i-1})|\,dx\\
&\le\sum_{i=1}^n\omega_i\Delta x_i.
\end{aligned}
$$

对后段，
$$
\begin{aligned}
|\sum_{i=1}^n f(x_{i-1})
\int_{x_{i-1}}^{x_i}\cos\lambda x\,dx
|&\le M\sum_{i=1}^n
\left.\frac{1}{\lambda}\sin\lambda x\right|_{x_{i-1}}^{x_i}\\
&\le\frac{2nM}{\lambda}.
\end{aligned}
$$

$\lambda\to\infty$ 时两者均趋于 $0$，故原积分 $\to0$。

瑕积分版本:

设 $b$ 为唯一瑕点。

将原积分拆为
$$
\int_a^{b-\eta},\qquad \int_{b-\eta}^b.
$$

由于

$$
\int_{b-\eta}^b|f(x)|\,dx<\frac{\varepsilon}{2}
$$
（反常绝对可积），

$$
\Rightarrow
|\int_{b-\eta}^bf(x)\cos\lambda x\,dx|
<\frac{\varepsilon}{2}.
$$

同时

$$
|\int_a^{b-\eta}f(x)\cos\lambda x\,dx|
<\frac{\varepsilon}{2}
\qquad
(\exists\lambda_0>0,\text{ 当 }\lambda>\lambda_0\text{ 时}).
$$

故 $\int_a^b$ 原积分极限成立。

若 $b=+\infty$ 时也有类似结论。

$\sin\lambda x$ 同理。证毕。





