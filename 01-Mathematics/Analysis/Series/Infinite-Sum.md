# Infinite Sum

## Definition: Infinite Sum and Series

称无穷求和 $\sum_{n=1}^{\infty} a_n = a_1 + \dots + a_n + \dots$ 为（无穷级数）。

称 $S_n = \sum_{k=1}^{n} a_k$ 为级数的（第 $n$ 个）部分和。

若部分和数列 $\{S_n\}$ 有有限的极限 $S$，则称级数 $\sum_{n=1}^{\infty} a_n$ 收敛，称 $S$ 为级数 $\sum_{n=1}^{\infty} a_n$ 的和，记为 $\sum_{n=1}^{\infty} a_n = S$。

## Theorem: Convergence and Tail

若 $\sum_{n=1}^{\infty} a_n$ 收敛，则 $\lim_{n \to \infty} a_n = 0$（$\lim_{n \to \infty} (S_n - S_{n-1})$）。

反过来不成立：$a_n = \frac{1}{n}$。

## Theorem: Linear Properties

若级数 $\sum_{n=1}^{\infty} a_n$，$\sum_{n=1}^{\infty} b_n$ 都收敛，$\alpha, \beta \in \mathbb{R}$，

那么 $\sum_{n=1}^{\infty} (\alpha a_n + \beta b_n)$ 也收敛，且和为

$$\sum_{n=1}^{\infty} (\alpha a_n + \beta b_n) = \alpha \sum_{n=1}^{\infty} a_n + \beta \sum_{n=1}^{\infty} b_n.$$

- 若 $\sum_{n=1}^{\infty} a_n$，$\sum_{n=1}^{\infty} b_n$ 有一个发散，则级数 $\sum_{n=1}^{\infty} (\alpha a_n + \beta b_n)$ 发散。
- 若 $\sum_{n=1}^{\infty} a_n$，$\sum_{n=1}^{\infty} b_n$ 都发散，级数 $\sum_{n=1}^{\infty} (\alpha a_n + \beta b_n)$ 可能收敛也可能发散。

## Theorem: Combination Rule

若级数 $\sum_{n=1}^{\infty} a_n$ 收敛，则把级数任意相邻项结合而不改变次序，

$$(a_1 + \dots + a_{k_1}) + (a_{k_1+1} + \dots + a_{k_2}) + \dots + (a_{k_{m-1}+1} + \dots + a_{k_m}) + \dots$$

则新级数也收敛，且新级数与原级数有相同的和。

### Proof

新级数部分和

$$A_n = \sum_{m=1}^{n} \left(\sum_{i=k_{m-1}+1}^{k_m} a_i\right) = a_1 + \dots + a_{k_1} + \dots + a_{k_n} = S_{k_n}$$

故 $\{A_n\}$ 是 $\{S_n\}$ 的子列，$\lim_{n \to \infty} S_n$ 收敛 $\Rightarrow \lim_{n \to \infty} A_n$ 收敛于同一个极限。

> 反过来不成立，如 $\sum_{n=1}^{\infty} (-1)^n$。




