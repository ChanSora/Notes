# Parametric Integral

设二元函数$f$ 在 $I=[a,b]\times[\alpha,\beta]$ 上连续.我们要研究由含参变量的常义积分所确定的函数

$$
\varphi(u)=\int_a^b f(x,u)\,dx
$$

的分析性质。

## Theorem: Continuity

若 $f$ 在 $I=[a,b]\times[\alpha,\beta]$ 上连续，则

$$
\varphi(u)=\int_a^b f(x,u)\,dx
$$

是区间 $[\alpha,\beta]$ 上的连续函数。

### Proof Idea

使用 $f$ 在 $I$ 上的连续性与一致连续性。

### Proof: 
只需证明 $\forall u_0\in[\alpha,\beta]$，

$$
|\varphi(u)-\varphi(u_0)|\le\varepsilon.
$$

$$
|\varphi(u)-\varphi(u_0)|\le\int_a^b|f(x-u)-f(x,u_0)|\,dx.
$$

由 $f$ 在 $I$ 上一致连续性，$\exists\delta>0$，当 $|(x,u)-(x,u_0)|<\delta$ 时，

$$
|f(x-u)-f(x,u_0)|<\varepsilon.
$$

那么 $|\varphi(u)-\varphi(u_0)|\le(b-a)\varepsilon$，$\delta\to0$ 时 $\varepsilon\to0$。

故 $f$ 在 $[\alpha,\beta]$ 上连续。

$$
\lim_{u\to u_0}\varphi(u_0)=\varphi(u_0),\qquad
\lim_{u\to u_0}\int_a^b f(x,u)\,dx
=\int_a^b\lim_{u\to u_0}f(x,u)\,dx.
$$

## Theorem: Differentiability

$f$ 与其偏导数 $\frac{\partial f}{\partial x}$ 都在闭矩形 $I=[a,b]\times[\alpha,\beta]$ 上可微，那么 $\varphi(u)=\int_a^b f(x,u)\,dx$ 在 $[\alpha,\beta]$ 上可微，且

$$
\frac{d}{du}\varphi(u)=\int_a^b\frac{\partial}{\partial u}f(x,u)\,dx.
$$

### Proof:

任取 $u_0\in[\alpha,\beta]$，$|h|$ 充分小，使 $u_0+h\in[\alpha,\beta]$。

$$
\begin{aligned}
\frac{\varphi(u_0+h)-\varphi(u_0)}h
&=\frac{\int_a^b f(x,u_0+h)\,dx-\int_a^b f(x,u_0)\,dx}h\\
&=\frac1h\int_a^b\bigl(f(x,u_0+h)-f(x,u_0)\bigr)\,dx\\
&=\int_a^b\frac{\partial f}{\partial u}(x,u_0+\theta h)\,dx.
\end{aligned}
$$

由于 $\frac{\partial f}{\partial u}(x,u)$ 在 $I$ 上一致连续，令 $h\to0$ 即得

$$
\frac{d}{du}\varphi(u)=\int_a^b\frac{\partial}{\partial u}f(x,u)\,dx.
$$

既然 $\varphi$ 在 $[\alpha,\beta]$ 上连续，我们就可以讨论 $\varphi$ 在 $[\alpha,\beta]$ 上的积分。

$$
\int_{\alpha}^{\beta}\varphi(u)\,du
=\int_{\alpha}^{\beta}\int_a^b f(x,u)\,dx\,du.
$$

能否交换顺序？即

$$
\int_{\alpha}^{\beta}\int_a^b f(x,u)\,dx\,du
\overset{?}=\int_a^b\int_{\alpha}^{\beta}f(x,u)\,du\,dx.
$$

答案是肯定的。

## Theorem: Exchangability

只要 $f$ 在 $I=[a,b]\times[\alpha,\beta]$ 上连续，则有

$$
\int_{\alpha}^{\beta}\left(\int_a^b f(x,u)\,dx\right)du
=\int_a^b\left(\int_{\alpha}^{\beta}f(x,u)\,du\right)dx.
$$

### Proof

记

$$
g(t)=\int_{\alpha}^t\left(\int_a^b f(x,u)\,dx\right)dt
=\int_{\alpha}^t\varphi(u)\,du,
$$

$$
h(t)=\int_a^b\left(\int_{\alpha}^t f(x,u)\,du\right)dx
=\int_a^b\psi(x,t)\,dx.
$$

由[[Parametric-Integral#Theorem Differentiability|上定理]]知

$$
g'(t)=\varphi(t),\qquad
h'(t)=\int_a^b\frac{\partial}{\partial t}\psi(x,t)\,dx
=\int_a^b f(x,t)\,dx=\varphi(t).
$$

故 $g'(t)=h'(t)$，而 $g(\alpha)=h(\alpha)$，因此 $C=0$，$g(t)=h(t)$，上式成立。

积分限也含有参变量的情况：

## Theorem: Continuity with Parametric Limits of Integration

$f$ 在 $I=[a,b]\times[\alpha,\beta]$ 上连续，$p(u),q(u)$ 都在 $[\alpha,\beta]$ 上连续，且 $a\le p(u)\le b$，$a\le q(u)\le b$。

那么

$$
\psi(u)=\int_{p(u)}^{q(u)}f(x,u)\,dx
$$

在 $[\alpha,\beta]$ 上连续。

### Proof

拆分即可。

$$
\begin{aligned}
\psi(u)-\psi(u_0)
&=\int_{p(u)}^{q(u)}f(x,u)\,dx-\int_{p(u_0)}^{q(u_0)}f(x,u_0)\,dx\\
&=\int_{p(u)}^{p(u_0)}f(x,u)\,dx
+\int_{p(u_0)}^{q(u_0)}f(x,u)\,dx
+\int_{q(u_0)}^{q(u)}f(x,u)\,dx\\
&\quad-\int_{p(u_0)}^{q(u_0)}f(x,u_0)\,dx.
\end{aligned}
$$

由连续性，积分第一段和第三段 $\to0$，当 $u\to u_0$ 时。

故只需考虑

$$
\int_{p(u_0)}^{q(u_0)}\bigl(f(x,u)-f(x,u_0)\bigr)\,dx.
$$

又由 $f$ 的连续性知$\lim_{u \to u_0} \psi(u) = \psi(u_0)$.

## Theorem: Differentiability with Parametric Limits of Integration


如果函数 $f$ 和 $\frac{\partial f}{\partial u}$ 都在 $I=[a,b]\times[\alpha,\beta]$ 上连续，$p(u)$ 与 $q(u)$ 都在 $[\alpha,\beta]$ 上可微，$\alpha\le u\le\beta$ 时，$a\le p(u)\le b$，$a\le q(u)\ge b$。

那么 $\psi(u)$ 可微，且

$$
\psi'(u)=\int_{p(u)}^{q(u)}\frac{\partial f(x,u)}{\partial u}\,dx
+f(q(u),u)q'(u)-f(p(u),u)p'(u).
$$

**证：**

$$
\frac{\partial\psi(u)}{\partial u}
=\int_{p(u)}^{q(u)}\frac{\partial f(x,u)}{\partial u}\,dx.
$$

$$
\begin{aligned}
\psi'(u)
&=\frac{\partial\psi}{\partial u}
+\frac{\partial\psi}{\partial p}\frac{\partial p}{\partial u}
+\frac{\partial\psi}{\partial q}\frac{\partial q}{\partial u}\\
&=\int_{p(u)}^{q(u)}\frac{\partial f(x,u)}{\partial u}\,dx
+f(q(u),u)q'(u)-f(p(u),u)p'(u).
\end{aligned}
$$
