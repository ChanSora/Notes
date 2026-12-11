# Square Mean Approximation

问题：通常的被积函数，一致逼近可能无法拟合断点，因此我们考虑平均逼近。

记 $R^2[a,b]$ 为 $[a,b]$ 上所有可积全体：

- 有界 Riemann 可积。
- 允许平方反常意义下可积，$1+f^2\ge2|f|$。

**定义：** 设 $f\in R^2[-\pi,\pi]$，若存在三角多项式序列 $\{T_n\}$，使得

$$
\lim_{n\to\infty}\int_{-\pi}^{\pi}(f(x)-T_n(x))^2\,dx=0
\iff
\lim_{n\to\infty}\|f-f_n\|=0,
$$

则称 $\{T_n\}$ 平方收敛于 $f$，或 $f$ 可用 $\{f_n\}$ 平方平均逼近。

[[Fourier-Series#Orthogonality|正交性和内积空间相关内容看这里]]
## Definition: Bessel inequation

记

$$
\{\varphi_k\}_k=\left\{\frac1{\sqrt{2\pi}},\frac{\cos x}{\sqrt\pi},\frac{\sin x}{\sqrt\pi},\ldots,\frac{\cos nx}{\sqrt\pi},\frac{\sin nx}{\sqrt\pi}\right\}.
$$

设

$$
f\sim\sum_{k=1}^{\infty}c_k\varphi_k(x),
\qquad
T_n=\sum_{k=0}^{\infty}\alpha_k\varphi_k.
$$

则 $\|f-T_n\|$ 最小时，$\alpha_k=c_k$。

$$
\left\|f-\sum_{k=0}^n c_k\varphi_k\right\|^2
=\|f\|^2-\sum_{k=0}^n c_k^2 \ge 0 \qquad\sum_{k=0}^n c_k^n\le\|f\|^2.
$$

此即为Bessel 不等式。

$f\in R^2[a,b]$，$\{\varphi_k\}$ 是 $R^2[a,b]$ 中的一个规范正交系，$\{c_k\}$ 是关于 $\{\varphi_k\}$ 的 Fourier 系数，那么：

1. $\forall n\in\mathbb N_+$，$\alpha_k\in\mathbb R$，有

   $$
   \left\|f-\sum_{k=0}^n\alpha_k\varphi_k\right\|
   \ge\left\|f-\sum_{k=0}^n c_k\varphi_k\right\|.
   $$

2. 
   $$
   \left\|f-\sum_{k=0}^n c_k\varphi_k\right\|^2
   =\|f\|^2-\sum_{k=0}^n c_k^2.
   $$

3. 
   $$
   \sum_{k=0}^{\infty}c_k^2\le\|f\|^2.
   $$
## Definition: Parseval Equation

何时 $\sum_{k=0}^{\infty}c_k^2=\|f\|^2$（Parseval 等式／封闭性方程）。

即$f\in R^2[-\pi,\pi]$，有

$$
\frac{a_0^2}{2}+\sum_{n=1}^{\infty}(a_n^2+b_n^2)
=\frac1\pi\int_{-\pi}^{\pi}f^2(x)\,dx.
$$

## Theorem: Square Mean Approximation

$f\in R^2[-\pi,\pi]$，$a_n,b_n$ 是 $f$ 关于三角函数系的 Fourier 系数，则 $f$ 可用它的 Fourier 级数的部分和平方平均逼近。

### Proof Idea

(a) Riemann 可积：作分割，再把 $f$ 转化为折线 $g$ 再放缩 

(b) 反常平方可积：将两头断开，后续处理同（a）。

