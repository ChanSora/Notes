# Mean Value

## Theorem: Second Mean Value Theorem

$f$ 在 $[a,b]$ 上可积，$g$ 在 $[a,b]$ 上非负，则：

1. $g$ 在 $[a,b]$ 上递减，$\exists\xi\in[a,b]$，使得

   $$
   \int_a^b f(x)g(x)\,dx=g(a)\int_a^{\xi}f(x)\,dx.
   $$

2. $g$ 在 $[a,b]$ 上递增，$\exists\eta\in[a,b]$，使得

   $$
   \int_a^b f(x)g(x)\,dx=g(b)\int_{\eta}^b f(x)\,dx.
   $$

**Proof Idea：**

1. 分割。
2. 拆分，逼一项为 $0$，取另一串和。
3. 用 [[Abel 分部求和]]与[[连续介值放缩]]。

**Proof.**

1）作分割

$$
a=x_0<x_1<x_2<\cdots<x_{n-1}<x_n=b.
$$

$$
\begin{aligned}
\int_a^b f(x)g(x)\,dx
&=\sum_{i=1}^n\int_{x_{i-1}}^{x_i}f(x)g(x)\,dx\\
&=\sum_{i=1}^n\int_{x_{i-1}}^{x_i}f(x)\bigl(g(x)-g(x_{i-1})\bigr)\,dx
+\sum_{i=1}^n\int_{x_{i-1}}^{x_i}f(x)g(x_{i-1})\,dx.
\end{aligned}
$$

我们知道 $f$ 可积，故 $f$ 在 $[a,b]$ 上有界，$f(x)\le K$。

同时 $g$ 递增也可积，故

$$
\sum_{i=1}^n\int_{x_{i-1}}^{x_i}\bigl(g(x)-g(x_{i-1})\bigr)\,dx
\le\sum_{i=1}^n\omega_i\Delta x,
\qquad
\omega_i=\sup\bigl(g(x)-g(x_{i-1})\bigr).
$$

$$
\lim_{\|\pi\|\to0}\sum_{i=1}^n\omega_i\Delta x=0.
$$

因此我们忽略掉第一项，只考虑第二项

$$
\sum_{i=1}^n\int_{x_{i-1}}^{x_i}f(x)g(x_{i-1})\,dx
$$

的情况。

由 $g(x)$ 递减的性质，

$$
g(x_0)\ge g(x_1)\ge\cdots\ge g(x_n).
$$

我们记

$$
b_i=g(x_i),\qquad a_i=\int_{x_{i-1}}^{x_i}f(x)\,dx.
$$

原式 $=\sum_{i=1}^n a_i b_i$。那么使用[[Abel 求和公式]]，

$$
S_n=\sum_{i=1}^n a_i,
$$

$$
\text{原式}=\sum_{i=1}^{n-1}S_i(b_i-b_{i+1})+S_n b_n.
$$

由 $f$ 可积性，$F$ 有上下界 $M$、$m$。

故有

$$
m\sum_{i=1}^{n-1}(b_i-b_{i+1})+mb_n
\le\text{原式}\le
M\sum_{i=1}^{n-1}(b_i-b_{i+1})+Mb_n.
$$

即

$$
mg(a)\le\sum_{i=1}^n\int_{x_{i-1}}^{x_i}f(x)g(x_{i-1})\,dx\le Mg(a).
$$

令 $\|\pi\|\to0$，就有

$$
mg(a)\le\int_a^b f(x)g(x)\,dx\le Mg(a).
$$

再由[[连续函数的介值定理]]，$\exists\xi\in[a,b]$，使得

$$
\int_a^b f(x)g(x)\,dx=g(a)\int_a^{\xi}f(x)\,dx.
$$

2）若 $g(x)$ 递增，那么我们令 $x=a+b-t$，$t\in[a,b]$。

对 $t$ 有 1）的结论，即

$$
\begin{aligned}
\int_a^b f(x)g(x)\,dx
&=\int_a^b f(a+b-t)g(a+b-t)\,dt\\
&=g(b)\int_a^{\xi}f(a+b-t)\,dt.
\end{aligned}
$$

$$
t=a+b-x=\xi,\qquad x=a+b-\xi=\eta.
$$

故第二积分平均值定理成立。

## Theorem: Extend Second Mean Value Theorem

设 $f$ 在 $[a,b]$ 可积，$g$ 在 $[a,b]$ 单调，则必存在 $\xi\in[a,b]$，使得

$$
\int_a^b f(x)g(x)\,dx
=g(a)\int_a^{\xi}f(x)\,dx+g(b)\int_{\xi}^b f(x)\,dx.
$$

**Proof：** 只需要构建新函数即可转化为[[Mean-Value#Theorem Second Mean Value Theorem|上定理]]。

若 $g$ 递减，则

$$
\varphi(x)=g(x)-g(b)\ge0.
$$

$$
\begin{aligned}
\int_a^b f(x)g(x)\,dx
&=\int_a^b f(x)\bigl(\varphi(x)+g(b)\bigr)\,dx\\
&=\varphi(a)\int_a^{\xi}f(x)\,dx+\int_a^b f(x)g(b)\,dx\\
&=g(a)\int_a^{\xi}f(x)\,dx+g(b)\int_{\xi}^b f(x)\,dx.
\end{aligned}
$$

递增同理。