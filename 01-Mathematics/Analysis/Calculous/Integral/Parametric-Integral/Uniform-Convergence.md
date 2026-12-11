# Uniform Convergence

## Definition: Uniform Convergence

$D,E$ 为 $\mathbb R$ 子集，$u_0$ 为 $E$ 极限点（可为 $+\infty$）。$f(x,u)$ 在 $D\times E$ 上有定义，且 $\forall x\in D$，存在有限极限

$$
\lim_{u\to u_0}f(x,u)=g(x)
\quad\text{或}\quad
\lim_{u\to\infty}f(x,u)=g(x).
$$

若 $\forall\varepsilon>0$，$\exists\delta>0$（$U>0$），$u\in E$，$0<|u-u_0|<\delta$ 或 $u>U$ 时，

$$
|f(x,u)-g(x)|<\varepsilon,\qquad\forall x\in D\text{ 成立}.
$$

我们就称 $u\to u_0$（或 $u\to\infty$ 时）函数 $f(x,u)$ 对 $x\in D$ 一致收敛于极限函数 $g(x)$。

设 $D=[a,b]$，$E=\mathbb N^+$，$u_0=+\infty$ 时，即变为函数项积分。即

$$
\lim_{u \to + \infty} f(x, u) = \lim_{n \to \infty} f_n(x)
$$

[[待补：和函数项级数一致收敛的联系]]

> **Remark:** 实际上描述的也就是$f$的收敛可以被统一控制，不会因为$u$的变化而剧烈变化

## Theorem: Equivalence of continuous and discrete convergence

$u\to u_0$ 时（或 $u\to\infty$ 时）函数 $f(x,u)$ 对 $x\in D$ 一致收敛于极限函数 $g(x)$

$\iff$ 对 $E\setminus\{u_0\}$ 中满足 $u_n\to u$ 的任意序列 $\{u_n\}$（或满足 $u_n\to\infty$），相应每一函数序列

$$
\varphi_n(x)=f(x,u_n)
$$

都在 $D$ 上一致收敛于 $g(x)$。

### Proof Idea

**证明：** $\Rightarrow$ 显然；$\Leftarrow$ 反证法。

### Proof

$\Rightarrow$ 显然：$\forall\varepsilon>0$，$\exists A_0$，当 $A>A_0$ 时，

$$
\left|\int_A^{+\infty}f(x,u)\,dx\right|<\varepsilon,
\qquad\forall u\in[\alpha,\beta].
$$

令 $\varepsilon\to0$，

$$
\lim_{A\to\infty}\eta(A)
=\lim_{A\to\infty}\sup_{u\in[\alpha,\beta]}
\left|\int_A^{+\infty}f(x,u)\,dx\right|=0.
$$

$\Leftarrow$

$$
\lim_{A\to\infty}\sup_{u\in[\alpha,\beta]}
\left|\int_A^{+\infty}f(x,u)\,dx\right|=0.
$$

$\forall\varepsilon>0$，$\exists A_0>0$，$A>A_0$ 时，

$$
\left|\int_A^{+\infty}f(x,u)\,dx\right|<\varepsilon,
\qquad\forall u\in[\alpha,\beta].
$$

即为一致收敛的定义。

## Theorem: Uniform-Convergence to Continuity

$f(x,u)$定义在$[a, b] \times E$上，$u_0$(可以是$+\infty$)是$E$的一个极限点，并且对每个给定的$u \in E$，$f(x, u)$是$x$的连续函数。如果当$u \to u_0$时(或者当$u \to \infty$时)，$f(x, u)$对$x \in [a , b]$ 一致收敛于$g(x)$,那么$g(x)$在$[a, b]$上连续.

### Proof Idea

结合[[Uniform-Convergence#Theorem Equivalence of continuous and discrete convergence|上定理]]和[[函数项级数的连续定理]]即可证明。

### Proof

- 待补
## Theorem: Property of limits and integral

设 $f(x,u)$ 定义在 $[a,b]\times E$ 上，$u_0$ 是 $E$ 极限点（可为 $+\infty$），且对给定 $u\in E$，$f(x,u)$ 在 $[a,b]$ 上可积。

若当 $u\to u_0$ 时 $f(x,u)$ 对 $x\in[a,b]$ 一致收敛于 $g(x)$，那么 $g(x)$ 在 $[a,b]$ 上可积，且

$$
\lim_{u\to u_0}\int_a^b f(x,u)\,dx=\int_a^b g(x)\,dx.
$$

### Proof Idea

使用[[函数列积分]]证明即可。

### Proof

- 待补

## Definition of Uniform Convergence for Improper Integral

设 $f(x,u)$ 在 $[a,+\infty)$ 上连续，如果对 $[\alpha,\beta]$ 中任意 $u$，反常积分都收敛，那么就确定了一个函数

$$
\varphi(u)=\int_a^{+\infty}f(x,u)\,dx.
$$

记

$$
F(A,u)=\int_a^A f(x,u)\,dx.
$$

那么

$$
\lim_{A\to+\infty}F(A,u)=\varphi(u),\qquad\forall u\in[\alpha,\beta].
$$

若 $A\to+\infty$ 时，$F(A,u)$ 对 $\forall u\in[\alpha,\beta]$ 一致收敛于 $\varphi(u)$，就称 $\int_a^{+\infty}f(x,u)\,dx$ 对 $u\in[\alpha,\beta]$ 一致收敛，即 $\forall\varepsilon>0$，$\exists A_0>a$，当 $A>A_0$ 时，

$$
|F(A,u)-\varphi(u)|<\varepsilon,\qquad\forall u\in[\alpha,\beta].
$$

$$
\iff\left|\int_A^{+\infty}f(x,u)\,dx\right|<\varepsilon,
\qquad\forall u\in[\alpha,\beta].
$$

对瑕积分有类似定义：

设 $a$ 为瑕点，$\forall\varepsilon>0$，$\exists\delta_0(\varepsilon)$，当 $0<\delta<\delta_0$ 时，

$$
\left|\int_a^{a+\delta}f(x,u)\,dx\right|<\varepsilon,
\qquad\forall u\in[\alpha,\beta],
$$

就称积分 $\int_a^b f(x,u)\,dx$ 关于 $u$ 在 $[\alpha,\beta]$ 一致收敛。

记

$$
\eta(A)=\sup_{u\in[\alpha,\beta]}\left|\int_A^{+\infty}f(x,u)\,dx\right|,
$$

## Theorem: Uniform Convergence and Upperbound

$\int_a^{+\infty}f(x,u)\,dx$ 在 $[\alpha,\beta]$ 上一致收敛的充要条件是

$$
\lim_{A\to\infty}\eta(A)=0.
$$

## Theorem: Cauchy Principle

$\int_a^{+\infty}f(x,u)\,dx$ 在 $[\alpha,\beta]$ 上一致收敛 $\iff$ $\forall\varepsilon>0$，$\exists\xi(A_0)$，$A',A''>A_0$ 时，

$$
\left|\int_{A'}^{A''}f(x,u)\,dx\right|<\varepsilon.
$$

### Proof

$\Rightarrow$ 显然成立。

$$
\left|\int_{A'}^{A''}f(x,u)\,dx\right|
<\left|\int_{A'}^{+\infty}f(x,u)\,dx\right|
+\left|\int_{A''}^{\infty}f(x,u)\,dx\right|=2\varepsilon.
$$

$\Leftarrow$

$$
\left|\int_{A'}^{A''}f(x,u)\,dx\right|<\varepsilon,
\qquad\forall u\in[\alpha,\beta].
$$

对固定 $u$，令 $A''\to+\infty$，由数项级数的 Cauchy 收敛原理，该积分对每个 $u$ 都收敛。

那么令 $A''\to+\infty$，

$$
\left|\int_{A'}^{A''}f(x,u)\,dx\right|<\varepsilon,
\qquad\forall u\in[\alpha,\beta].
$$

即证，$A',A''>A_0$。

虽然 $[a,b]$ 上可积函数列 $\{f_n\}$ 在 $[a,b]$ 上一致收敛于 $g$，则 $g$ 也在 $[a,b]$ 上可积，且

$$
\lim_{n\to\infty}\int_a^b f_n(x)\,dx=\int_a^b g(x)\,dx,
$$

但换成无穷区间 $[a,+\infty)$，则等式不成立。[[样例]]
## Theorem: Property of Limits and Integral in Improper Integral

设 $\{f_n\}$ 在 $[a,+\infty)$ 上收敛于 $g$，满足：

（a）$\forall A>a$，$\{f_n\}$ 在 $[a,A]$ 上一致收敛；

（b）积分 $\int_a^{+\infty}f_n(x)\,dx$ 对 $n$ 一致收敛。

那么积分 $\int_a^{+\infty}g(x)\,dx$ 收敛，且

$$
\int_a^{+\infty}g(x)\,dx
=\lim_{n\to\infty}\int_a^{+\infty}f_n(x)\,dx.
$$

**或更一般的形式：**

设 $E\subset\mathbb R$，$f(x,u)$ 定义在 $[a,+\infty)\times E$ 上，又设 $u_0$（可以是 $+\infty$）是 $E$ 的一个极限点，满足：

（a）$\forall A>a$，

$$
\lim_{\substack{u\to u_0\\u\in E}}f(x,u)=g(x).
$$

（b）$\int_a^{+\infty}f(x,u)\,dx$ 对 $u\in E$ 一致收敛。

那么 $\int_a^{+\infty}g(x)\,dx$ 收敛，且

$$
\lim_{\substack{u\to u_0\\u\in E}}\int_a^{+\infty}f(x,u)\,dx
=\int_a^{+\infty}g(x)\,dx.
$$

### Proof 

$$
\left|\int_{A'}^{A''}f(x,u)\,dx\right|<\varepsilon.
$$

$$
\lim_{\substack{u\to u_0\\u\in E}}f(x,u)=g(x)
$$

在 $[A',A'']$ 一致成立。

令 $u\to u_0$，

$$
\left|\int_{A'}^{A''}g(x)\,dx\right|\le\varepsilon,
$$

$\int_a^{+\infty}g(x)\,dx$ 收敛。

$$
\begin{aligned}
&\left|\int_a^{+\infty}f(x,u)\,dx-\int_a^{+\infty}g(x)\,dx\right|\\
&\le\int_a^{A_1}|f(x,u)\,dx-g(x)|\,dx
+\left|\int_{A_1}^{+\infty}f(x,u)\,dx\right|
+\left|\int_{A_1}^{+\infty}g(x)\,dx\right|.
\end{aligned}
$$

$u\to u_0$，$A_1\to\infty$ 时，三项均 $\to0$。

故原式成立，

$$
\lim_{\substack{u\to u_0\\u\in E}}\int_a^{+\infty}f(x,u)\,dx
=\int_a^{+\infty}g(x)\,dx.
$$
