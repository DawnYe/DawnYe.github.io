---
title: "Test math"
image: ./images/anime-3.webp
published: 2017-07-21
description: "KaTeX 数学公式渲染测试"
tags: ["公式"]
author: "DawnYe"
slug: "test-math"
---

先测试一些行内公式：$x$、$y$、$x_1$、$y_1$。

带特殊符号的行内公式：$|\psi\rangle$、$x'$、$x^*$。

注意：公式中的 `|` 如果出现在表格里会破坏表格，可改用 `\lvert` 或 `\vert`，例如 $\lvert\psi\rangle$。

## 行内公式与普通文字混排

背包问题的状态转移方程：$f[i, v] = \max(f[i - 1, v], f[i - 1, v - w[i]] + c[i])$

根据实际情况经验，在一定长度的道路上，流量越多，平均车速越慢。先将流量简单考虑为定长道路上汽车数量 $n$。

现假设道路上平均车长 $s$ 为 5 米，车辆静止时车距 $X_0$ 为 1 米。又由资料得安全反应时间 $\Delta t$ 为 2 秒，且题设中正常车速 $V_a$ 为 30km/h，桥上最大车速 $V_{max}$ 为 60km/h。

## 块级公式

普通块级公式：

$$
|\psi_1\rangle = a|0\rangle + b|1\rangle
$$

带对齐的多行公式（`aligned` 环境）：

$$
\begin{aligned}
|\psi_1\rangle &= a|0\rangle + b|1\rangle \\
|\psi_2\rangle &= c|0\rangle + d|1\rangle
\end{aligned}
$$

编号公式（`equation` 环境）：

$$
\begin{equation}
|\psi_1\rangle = a|0\rangle + b|1\rangle
\end{equation}
$$

车流密度模型：

$$
X = V \cdot \Delta t + X_0
$$

$$
N = \frac{L - s}{X + s} + 1
$$

$$
V = \frac{1}{\Delta t} \cdot \left( \frac{L - s}{N - 1} - s - X_0 \right)
$$

---

以上公式均使用 KaTeX 渲染：行内公式用单个 `$...$` 包裹，块级公式用 `$$...$$` 包裹，多行对齐使用 `aligned` 环境。
