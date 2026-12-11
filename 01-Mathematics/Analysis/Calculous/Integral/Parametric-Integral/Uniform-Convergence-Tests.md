# Uniform Convergence Tests

## Theorem: Weierstrass Test

设 $f(x,u)$ 关于 $x$ 在 $[a,+\infty)$ 上连续（可弱化），若 $\exists[a,+\infty)$ 上的连续函数 $F$，使 $\int_a^{+\infty}F(x)\,dx$ 收敛，且对充分大 $x$ 及 $[\alpha,\beta]$ 上的一切 $u$，均有

$$
|f(x,u)|\le F(x),
$$

那么 $\int_a^{+\infty}f(x,u)\,dx$ 在 $[\alpha,\beta]$ 上一致收敛。

## Proof Idea

由 [[Uniform-Convergence#Theorem Cauchy Principle|Cauchy收敛原理]]易证.

### Proof

$$
\left|\int_{A'}^{A''}f(x,u)\,dx\right|
\le\int_{A'}^{A''}|f(x,u)|\,dx
\le\int_{A'}^{A''}F(x)\,dx<\varepsilon.
$$

## Theorem: Dirichlet Test

$f,g$ 满足以下两个条件：

（a）$A\to+\infty$ 时，$\int_a^A f(x,u)\,dx$ 对 $u\in[\alpha,\beta]$ 一致有界，即 $\exists M$，$\forall A>a$，$\forall u\in[\alpha,\beta]$，有

$$
\left|\int_a^A f(x,u)\,dx\right|\le M.
$$

（b）对固定 $u\in[\alpha,\beta]$，$g(x,u)$ 是 $x$ 单调函数，$x\to+\infty$ 时关于 $u$ 一致 $\to0$。

那么积分

$$
\int_a^{+\infty}f(x,u)g(x,u)\,dx
$$ 
在 $[\alpha,\beta]$ 上一致收敛。

### Proof Idea

使用推广了的[[第二积分平均值定理]]与 [[Uniform-Convergence#Theorem Cauchy Principle|Cauchy 收敛原理]]。

### Proof

$$
\int_{A'}^{A''}f(x,u)g(x,u)\,dx
=g(A',u)\int_{A'}^{\xi}f(x,u)\,dx
+g(A'',u)\int_{\xi}^{A''}f(x,u)\,dx.
$$

$$
\left|\int_{A'}^{\xi}f(x,u)\,dx\right|
\le\left|\int_a^{\xi}f(x,u)\,dx\right|
+\left|\int_a^{\xi}f(x,u)\,dx\right|\le2M.
$$

$$
\left|\int_{\xi}^{A''}f(x,u)\,dx\right|\le2M
$$

同理。

$A_0\to\infty$ 时，$g(A',u),g(A'',u)\to0$。

故

$$
\int_{A'}^{A''}f(x,u)g(x,u)\,dx\to0.
$$

$\int_a^{\infty}f(x,u)g(x,u)\,dx$ 对 $\forall u\in[\alpha,\beta]$ 一致收敛。

## Theorem: Abel Test

$f,g$ 满足：

（a）$\int_a^{+\infty}f(x,u)\,dx$ 关于 $u\in[\alpha,\beta]$ 一致收敛；

（b）对固定 $u\in[\alpha,\beta]$，$g(x,u)$ 关于 $x$ 单调且关于 $u$ 一致有界。

那么积分

$$
\int_a^{+\infty}f(x,u)g(x,u)\,dx
$$ 
在 $[\alpha,\beta]$ 上一致收敛。

### Proof Idea

使用推广了的[[第二积分平均值定理]]与 [[Uniform-Convergence#Theorem Cauchy Principle|Cauchy 收敛原理]]。

### Proof

$$
\int_{A'}^{A''}f(x,u)g(x,u)\,dx
=g(A',u)\int_{A'}^{\xi}f(x,u)\,dx
+g(A'',u)\int_{\xi}^{A''}f(x,u)\,dx.
$$

$$
\left|\int_{A'}^{\xi}f(x,u)\,dx\right|<\varepsilon,
\qquad
\left|\int_{\xi}^{A''}f(x,u)\,dx\right|<\varepsilon.
$$

$$
|g(A',u)|\le M,\qquad |g(A'',u)|\le M.
$$

那么 $A\to+\infty$ 时，

$$
\int_{A'}^{A''}f(x,u)g(x,u)\,dx\to0,
\qquad\forall u\in[\alpha,\beta].
$$

故 $\int_a^{+\infty}f(x,u)g(x,u)\,dx$ 对 $\forall u\in[\alpha,\beta]$ 一致收敛。






