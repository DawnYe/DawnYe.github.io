---
title: "Test math"
image: ./images/anime-3.webp
published: 2027-01-01
description: "KaTeX 数学公式渲染全面测试"
tags: ["公式", "KaTeX"]
author: "DawnYe"
slug: "test-math"
---

本文收录 KaTeX 支持的各类数学公式元素，用于测试主题渲染效果。

## 行内公式

最基本的行内公式：$x$、$y$、$x_1$、$y_1$。

带特殊符号：$|\psi\rangle$、$x'$、$x^*$、$a_i$、$b^{ij}$。

上标与下标组合：$x_i^2$、$\sum_{i=1}^{n} a_i$、$e^{i\pi}$。

注意：公式中的 `|` 如果出现在表格里会破坏表格，可改用 `\lvert` 或 `\vert`，例如 $\lvert\psi\rangle$。

## 上下标与运算符

求和与连乘：

$$\sum_{i=1}^{n} i = \frac{n(n+1)}{2} \qquad \prod_{i=1}^{n} i = n!$$

积分：

$$\int_{0}^{\infty} e^{-x^2} \, dx = \frac{\sqrt{\pi}}{2}$$

极限：

$$\lim_{x \to \infty} \left(1 + \frac{1}{x}\right)^x = e$$

## 分数与根式

$$\frac{1}{2} + \frac{\sqrt{5}}{3} = \frac{2\sqrt{5} + 3}{6} \qquad \sqrt[n]{a^m} = a^{\frac{m}{n}}$$

连分数：

$$
x = a_0 + \cfrac{1}{a_1 + \cfrac{1}{a_2 + \cfrac{1}{a_3 + \cdots}}}
$$

## 希腊字母

$$\alpha \ \beta \ \gamma \ \delta \ \epsilon \ \varepsilon \ \zeta \ \eta \ \theta \ \iota \ \kappa \ \lambda \ \mu \ \nu \ \xi \ \pi \ \rho \ \sigma \ \tau \ \upsilon \ \phi \ \varphi \ \chi \ \psi \ \omega$$

$$\Gamma \ \Delta \ \Theta \ \Lambda \ \Xi \ \Pi \ \Sigma \ \Phi \ \Psi \ \Omega$$

## 关系与逻辑符号

$$\pm \ \times \ \div \ \leq \ \geq \ \neq \ \approx \ \equiv \ \sim \ \propto \ \infty$$

$$\forall \ x \in \mathbb{R}, \ \exists \ y \in \mathbb{N}: \ y > x$$

$$P \Rightarrow Q \quad P \Leftrightarrow Q \quad \neg P \land Q \lor R$$

## 集合

$$A \cup B \cap C \subset D \subseteq E \quad x \in A \setminus B \quad \emptyset \ \in \ \notin$$

$$\mathbb{N} \subset \mathbb{Z} \subset \mathbb{Q} \subset \mathbb{R} \subset \mathbb{C}$$

## 矩阵

普通矩阵：

$$
\begin{pmatrix}
a & b \\
c & d
\end{pmatrix}
\begin{pmatrix}
x \\
y
\end{pmatrix}
=
\begin{pmatrix}
ax + by \\
cx + dy
\end{pmatrix}
$$

带括线与省略号的矩阵：

$$
\begin{bmatrix}
1 & 2 & \cdots & n \\
2 & 3 & \cdots & n+1 \\
\vdots & \vdots & \ddots & \vdots \\
n & n+1 & \cdots & 2n-1
\end{bmatrix}
$$

行列式：

$$
\begin{vmatrix}
a & b \\
c & d
\end{vmatrix}
= ad - bc
$$

## 多行对齐

`aligned` 环境：

$$
\begin{aligned}
|\psi_1\rangle &= a|0\rangle + b|1\rangle \\
|\psi_2\rangle &= c|0\rangle + d|1\rangle
\end{aligned}
$$

逐行推导：

$$
\begin{aligned}
f(x) &= (x + 1)^2 \\
&= x^2 + 2x + 1 \\
&\geq 0
\end{aligned}
$$

## 编号公式

`equation` 环境（自动编号）：

$$
\begin{equation}
|\psi_1\rangle = a|0\rangle + b|1\rangle
\end{equation}
$$

## 分段函数

$$
f(x) =
\begin{cases}
x^2, & x \geq 0 \\
-x, & x < 0
\end{cases}
$$

$$
\text{sgn}(x) =
\begin{cases}
1, & x > 0 \\
0, & x = 0 \\
-1, & x < 0
\end{cases}
$$

## 上下注记

帽子、箭头、波浪线与文字标注：

$$\hat{x} \ \vec{v} \ \tilde{f} \ \bar{y} \ \overline{AB} \ \underline{CD} \ \overbrace{a + b}^{n} \ \underbrace{c + d}_{m}$$

$$\overset{\frown}{AB} \quad \xrightarrow{\text{map}} \quad \xleftarrow[\text{below}]{\text{above}}$$

## 数学字体

$$\mathbb{R} \ \mathbb{Z} \ \mathcal{L} \ \mathcal{F} \ \mathrm{d}x \ \mathbf{v} \ \boldsymbol{\alpha} \ \mathtt{Code} \ \textsf{sans} \ \text{normal text}$$

## 其他经典公式

欧拉公式：

$$e^{i\pi} + 1 = 0$$

二次方程求根公式：

$$x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}$$

高斯积分与正态分布密度：

$$f(x) = \frac{1}{\sigma\sqrt{2\pi}} \exp\left(-\frac{(x-\mu)^2}{2\sigma^2}\right)$$

麦克斯韦方程组（微分形式）：

$$
\begin{aligned}
\nabla \cdot \mathbf{E} &= \frac{\rho}{\epsilon_0} \\
\nabla \cdot \mathbf{B} &= 0 \\
\nabla \times \mathbf{E} &= -\frac{\partial \mathbf{B}}{\partial t} \\
\nabla \times \mathbf{B} &= \mu_0 \mathbf{J} + \mu_0 \epsilon_0 \frac{\partial \mathbf{E}}{\partial t}
\end{aligned}
$$

---

以上覆盖 KaTeX 常用元素：行内/块级公式、上下标、分数根式、求和积分极限、希腊字母、符号表、集合、矩阵、对齐与编号、分段函数、注记、字体。写作规范：行内用 `$...$`，块级用 `$$...$$`，换行用 `\\`。
