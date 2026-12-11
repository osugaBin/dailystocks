# DrX-张恭庆《变分学讲义》第十二讲：正交投影与特征值——Hilbert 空间里的谱

**DrX Quantitative Research** · 2026年11月26日

[第十讲](2026-11-19-DrX-variational-lecture-10.html) · [第十一讲](2026-11-19-DrX-variational-lecture-11.html)

[第十一讲](2026-11-19-DrX-variational-lecture-11.html)把直接方法的存在性理论合龙了：凸性与 Tonelli-Morrey 定理给出弱下半连续性，强制性给出极小化序列的弱收敛子列，拟凸性则是弱下半连续性的充要条件。但那套重型装备并不是处处必需的。本讲换了一条更轻的路：对于线性微分方程对应的变分问题，弱列紧性与序列弱下半连续性可以被 Hilbert 空间的完备性取代——只要用到正交投影就够了。本讲按张恭庆《变分学讲义》第十二讲（[1]，pp. 171–186）逐节展开：§12.1 从 Poisson 方程出发，说明 Riesz 定理的证明本身就是一道求点到超平面距离的变分题，正交投影的存在性由平行四边形法则与完备性保证，同一方法还解出薄膜的障碍问题；§12.2 用约束极小化逐个求出 $-\Delta$ 的特征值与特征函数，证明特征值趋向无穷；§12.3 证明特征函数组是 $L^{2}$ 的完备正交基，得到广义 Fourier 展开与 Parseval 等式，并讨论 Sturm-Liouville 问题与 Neumann 问题；§12.4 用 Courant 极小极大定理把特征值的递归刻画改写成一步到位的变分刻画。最后一节是两本英文书的对应物：Øksendal 的 Dirichlet 问题与 Feynman-Kac 公式是 §12.1 的概率版本，鞅表示定理是投影定理的随机版本，Brownian 运动的 Karhunen-Loève 展开是 §12.3 的随机版本；Nualart 的 Wiener 混沌分解与 Ornstein-Uhlenbeck 算子则把特征展开搬到了 Wiener 空间上。

## 一、正交投影：Riesz 定理是一道变分题

### 1.1 把 Poisson 方程写成内积语言

回到[第十一讲](2026-11-19-DrX-variational-lecture-11.html)的 Poisson 方程：设 $\Omega \subset \mathbb{R}^{n}$ 是有界区域，给定 $f \in L^{2}(\Omega)$，求 $u: \Omega \to \mathbb{R}^{1}$ 满足 $-\Delta u = f$ 于 $\Omega$，$u = 0$ 于 $\partial\Omega$ [1，§12.1]。第十一讲用直接方法解它：证泛函 $I(u) = \int\_{\Omega} \left(\frac{1}{2} |\nabla u|^{2} - f u\right) dx$ 的极小化序列有收敛子列。但 $H\_{0}^{1}(\Omega)$ 是 Hilbert 空间，有内积

$$((u, v)) = \int\_{\Omega} \nabla u \nabla v\, dx, \qquad u, v \in H\_{0}^{1}(\Omega)$$

[1，§12.1]。泛函的第一项正是这个内积导出的模的平方的一半；第二项也可以写成内积形式：映射 $\varphi \mapsto \int\_{\Omega} f \cdot \varphi\, dx$ 是 $H\_{0}^{1}(\Omega)$ 上的线性泛函，由 Schwarz 不等式 $|\int\_{\Omega} f \cdot \varphi\, dx| \leqslant \lVert f \rVert\_{2} \lVert \varphi \rVert\_{2}$，再由 Poincaré 不等式得 $|\int\_{\Omega} f \cdot \varphi\, dx| \leqslant C \lVert f \rVert\_{2} \lVert \varphi \rVert\_{H\_{0}^{1}}$，故它连续 [1，§12.1]。于是存在 $F \in (H\_{0}^{1}(\Omega))^{\ast}$ 使 $F(\varphi) = \int\_{\Omega} f \cdot \varphi\, dx$。Riesz 定理说这个连续线性泛函有内积表示：存在 $u\_{0} \in H\_{0}^{1}(\Omega)$ 使 $((u\_{0}, \varphi)) = F(\varphi) = \int\_{\Omega} f \varphi\, dx$ [1，§12.1]。把 $I$ 的 E-L 方程写成内积形式就是 $((u, \varphi)) = \int\_{\Omega} f \cdot \varphi\, dx = ((u\_{0}, \varphi))$，对一切 $\varphi \in C\_{0}^{\infty}(\Omega)$ 成立；$C\_{0}^{\infty}(\Omega)$ 在 $H\_{0}^{1}(\Omega)$ 中稠密，故 $u = u\_{0}$ 就是解 [1，§12.1]。

表面上看，这里既没有极小化序列，也没有弱下半连续性与弱列紧性，方程直接就解出来了。但原书点破了关键：Riesz 定理的证明过程本身就是在求解一个变分问题——在 Hilbert 空间中求一点到一个超平面的距离与垂足 [1，§12.1]。所谓"直接解出来"，只是把变分论证藏进了 Riesz 定理的证明里。

### 1.2 投影的存在性：极小化序列是 Cauchy 列

记 $M = \lbrace \eta \in H\_{0}^{1}(\Omega) \mid F(\eta) = 0 \rbrace$，它是 $H\_{0}^{1}(\Omega)$ 的闭线性子空间 [1，§12.1]。若对每个 $\varphi \in H\_{0}^{1}(\Omega)$ 都能得到它在 $M$ 上的正交投影 $\eta$（即 $\eta \in M$ 且 $\varphi - \eta = \xi \perp M$），则取 $v\_{0} = F(\xi) \xi / \llbracket \xi \rrbracket^{2}$（$\xi \ne 0$ 时；$\xi = 0$ 时取 $v\_{0} = 0$），就有 $((v\_{0}, \varphi)) = F(\varphi)$ [1，§12.1]。验证很直接：$\xi \ne 0$ 时 $F(\varphi) = F(\xi)$（因为 $\varphi - \xi = \eta \in M = \ker F$），而 $((v\_{0}, \varphi)) = F(\xi) ((\xi / \llbracket \xi \rrbracket^{2}, \varphi)) = F(\xi)$，其中用到了 $\xi \perp M$ 从而 $((\xi, \varphi)) = ((\xi, \xi)) = \llbracket \xi \rrbracket^{2}$。

于是全部问题归结为正交投影的存在性。原书把它化归为求极值问题 $\min\_{x \in M} \llbracket \varphi - x \rrbracket$，其中 $\llbracket u \rrbracket = \left(\int\_{\Omega} |\nabla u|^{2}\, dx\right)^{1/2}$ 是 $H\_{0}^{1}$ 模 [1，§12.1]。若 $\eta \in M$ 实现这个极小值，记 $\xi = \varphi - \eta$，则对一切 $x \in M$ 有 $((\xi, x - \eta)) = 0$。论证是：对 $t \in \lbrack 0, 1 \rbrack$，令 $g(t) = \llbracket \varphi - (tx + (1 - t)\eta) \rrbracket^{2}$，展开得

$$g(t) = \llbracket \varphi - \eta \rrbracket^{2} - 2t((\varphi - \eta, x - \eta)) + t^{2} \llbracket x - \eta \rrbracket^{2}$$

[1，§12.1]。$g$ 是 $t$ 的二次函数，在 $t = 0$ 处取极小值，故 $g'(0) = -2((\varphi - \eta, x - \eta)) = 0$，即式 (12.1) [1，§12.1]。这是"垂足"的变分刻画：极小性的一阶条件就是正交性。

![图 12.1](fig-12.1.png)

**图 12.1。** 正交投影：$\varphi$ 在闭线性子空间 $M$ 上的投影 $\eta$，$\xi = \varphi - \eta \perp M$。

极小值为什么存在？令 $m = \inf\_{x \in M} \llbracket \varphi - x \rrbracket$，取极小化序列 $\lbrace \eta\_{j} \rbrace \subset M$ 使 $\llbracket \eta\_{j} - \varphi \rrbracket < m + 1 / j$ [1，§12.1]。关键一步是平行四边形法则：利用 $M$ 是线性子空间（中点 $(\eta\_{j} + \eta\_{k}) / 2 \in M$），有

$$\llbracket \eta\_{j} - \eta\_{k} \rrbracket^{2} = 2(\llbracket \eta\_{j} - \varphi \rrbracket^{2} + \llbracket \eta\_{k} - \varphi \rrbracket^{2}) - 4 \left\llbracket \frac{\eta\_{j} + \eta\_{k}}{2} - \varphi \right\rrbracket^{2} \leqslant 4(m + \varepsilon)^{2} - 4m^{2}$$

当 $j, k$ 充分大时，即式 (12.2) [1，§12.1]。于是 $\lbrace \eta\_{j} \rbrace$ 是 Cauchy 列；$H\_{0}^{1}(\Omega)$ 完备给出极限 $\eta$，$M$ 闭给出 $\eta \in M$，极小值被实现。

这里值得停下来比较[第十一讲](2026-11-19-DrX-variational-lecture-11.html)的直接方法：那里极小化序列的收敛靠的是弱列紧性（自反空间中有界列有弱收敛子列）加弱下半连续性；这里极小化序列直接就是强 Cauchy 列，靠的是平行四边形恒等式——这是 Hilbert 空间独有的代数恒等式，一般 Banach 空间没有。换句话说，内积结构把"序列收敛"这件事从弱拓扑提升到了强拓扑：两个几乎极小的点，其中点比它们更接近 $\varphi$（因为中点仍在 $M$ 中，离 $\varphi$ 的距离不小于 $m$），平行四边形恒等式把这个几何事实翻译成"两点距离可以任意小"。图 12.1 画的是投影的几何，图 12.2 画的是 $\eta\_{j}$、$\eta\_{k}$ 与其中点的位置关系 [1，§12.1]。原书的结论是：这是从另一个角度验证 Dirichlet 原理；由于问题的特殊性，没有必要引入弱收敛，然而空间的完备性起着关键的作用 [1，§12.1]。

![图 12.2](fig-12.2.png)

**图 12.2。** 极小化序列的 Cauchy 性：$\eta\_{j}$、$\eta\_{k}$ 及其平均 $\frac{1}{2}(\eta\_{k} + \eta\_{j})$ 在子空间 $M$ 中的位置关系，$\theta$ 为原点。

### 1.3 变分不等式与障碍问题

同一方法可以解变分不等式。薄膜的障碍问题：在有界区域 $\Omega \subset \mathbb{R}^{n}$ 上给定可测函数 $\psi(x)$ 作障碍、外力 $f \in L^{2}(\Omega)$，求薄膜 $u: \Omega \to \mathbb{R}^{1}$ 的平衡位置 [1，§12.1]。取 $H\_{0}^{1}(\Omega)$ 中的闭凸集 $C = \lbrace u \in H\_{0}^{1}(\Omega) \mid u(x) \leqslant \psi(x) \text{ a.e.} \rbrace$，记 $(f, v) = \int\_{\Omega} f \cdot v\, dx$，求 $u \in C$ 使

$$((u, v - u)) - (f, v - u) \geqslant 0, \qquad \forall v \in C$$

即式 (12.3) [1，§12.1]。用 1.1 节的 $u\_{0}$（满足 $((u\_{0}, v)) = (f, v)$）化归为 $((u - u\_{0}, v - u)) \geqslant 0$，$\forall v \in C$，即式 (12.4) [1，§12.1]；再化归为求 $\min\_{v \in C} \llbracket u\_{0} - v \rrbracket$，即式 (12.5) [1，§12.1]。若 $u$ 是 (12.5) 的解，则对一切 $v \in C$ 有 $tv + (1 - t)u \in C$（凸性），1.2 节的 $g'(0) = 0$ 变成单边不等式 $g'(0) \geqslant 0$，即 (12.4) [1，§12.1]。存在性仍由极小化序列得到：$C$ 凸保证 (12.2) 中的中点 $(\eta\_{j} + \eta\_{k}) / 2 \in C$，平行四边形等式照常给出 Cauchy 列，$C$ 闭保证极限在 $C$ 中实现极小 [1，§12.1]。

注意子空间与闭凸集的区别：投影到子空间时一阶条件是等式（正交性），投影到凸集时一阶条件是不等式（变分不等式）。第六讲的变分不等式至此有了 Hilbert 空间方法的另一套证明；障碍问题中"薄膜不能穿过障碍"这个单边约束，正是把等式变成不等式的原因。

## 二、特征值问题：约束极小化逐个求谱

### 2.1 第一特征值与 Rayleigh 商

设 $\Omega \subset \mathbb{R}^{n}$ 是一个区域，对哪些 $\lambda \in \mathbb{R}^{1}$，边值问题 $-\Delta u = \lambda u$ 于 $\Omega$、$u = 0$ 于 $\partial\Omega$ 有非零解 $u$？原书把它称为微分算子 $-\Delta$ 的特征值问题，与矩阵的特征值问题类似 [1，§12.2]。对应非零解的数 $\lambda$ 称为"谱"；若非零解 $u$ 是 $L^{2}(\Omega)$ 函数，称它为特征函数，相应的 $\lambda$ 为特征值 [1，§12.2]。几何、力学、物理以及许多数学分支中经常遇到这类问题。

特征值问题用约束变分方法处理。令 $I(u) = \int\_{\Omega} |\nabla u|^{2}\, dx$，$N(u) = \int\_{\Omega} |u|^{2}\, dx$，求 $\min \lbrace I(u) \mid u \in H\_{0}^{1}(\Omega) \cap N^{-1}(1) \rbrace$，即式 (12.7) [1，§12.2]。若 $\varphi\_{1} \in C^{2}(\bar{\Omega})$ 实现这个极小值，Lagrange 乘子法给出 $\lambda\_{1} \in \mathbb{R}^{1}$ 使 $-\Delta \varphi\_{1} = \lambda\_{1} \varphi\_{1}$ 于 $\Omega$，即式 (12.8) [1，§12.2]。在 (12.8) 两边同乘 $\varphi\_{1}$ 积分得 $I(\varphi\_{1}) = \int\_{\Omega} |\nabla \varphi\_{1}|^{2}\, dx = \lambda\_{1}$；而 $N(\varphi\_{1}) = 1$ 保证 $\varphi\_{1}$ 非零 [1，§12.2]。于是 $\lambda\_{1} = \min \lbrace I(u) \mid u \in H\_{0}^{1}(\Omega) \cap N^{-1}(1) \rbrace$，即式 (12.9) [1，§12.2]。

换一个更常用的说法：$\lambda\_{1}$ 是 Rayleigh 商 $R(u) = I(u) / N(u) = \int\_{\Omega} |\nabla u|^{2}\, dx / \int\_{\Omega} |u|^{2}\, dx$ 在 $H\_{0}^{1}(\Omega) \backslash \lbrace \theta \rbrace$ 上的极小值，其中 $\theta$ 是零元。约束 $N(u) = 1$ 只是把齐次的商固定在单位球面上求极小；乘子 $\lambda\_{1}$ 的数值恰好等于极小值本身——这是齐次泛函的特征：$I(\varphi\_{1}) = \lambda\_{1} N(\varphi\_{1}) = \lambda\_{1}$。

### 2.2 集合 $M\_{1}$ 的弱闭性：紧嵌入把弱收敛变成强收敛

极小值问题 (12.7) 的解是否存在？$I$ 强制且序列弱下半连续（[第十一讲](2026-11-19-DrX-variational-lecture-11.html)已证），只剩验证集合 $M\_{1} = \lbrace u \in H\_{0}^{1}(\Omega) \mid N(u) = 1 \rbrace$ 是序列弱闭的 [1，§12.2]。设 $\lbrace u\_{j} \rbrace \subset M\_{1}$，$u\_{j} \rightharpoonup u$ 于 $H\_{0}^{1}(\Omega)$。按 Rellich-Kondrachov 紧性定理（[第十讲](2026-11-19-DrX-variational-lecture-10.html)），$H\_{0}^{1}(\Omega) \hookrightarrow L^{2}(\Omega)$ 的嵌入是紧的，故 $\lbrace u\_{j} \rbrace$ 有子列 $u\_{j}' \to u$ 于 $L^{2}(\Omega)$；而 $\int\_{\Omega} u\_{j}^{2}\, dx = 1$ 取极限得 $\int\_{\Omega} u^{2}\, dx = 1$，即 $u \in M\_{1}$ [1，§12.2]。

这里的逻辑值得与[第十一讲](2026-11-19-DrX-variational-lecture-11.html)对照：$L^{2}$ 单位球面在 $L^{2}$ 弱拓扑下不是弱闭的（单位球面上的弱收敛列可以"漏"到球内），但 Rellich-Kondrachov 紧嵌入把 $H\_{0}^{1}$ 中的弱收敛升级为 $L^{2}$ 中的强收敛，范数在强收敛下连续，约束 $N(u) = 1$ 就保住了。紧性在这里扮演的角色与第十一讲例 11.2 中低阶项的处理完全相同：低阶（$L^{2}$）的信息靠紧嵌入，梯度项靠弱下半连续性。

### 2.3 逐个求谱：$\mu\_{2} = 0$ 的论证

求得第一个特征值后，自然要问还有没有其他的。继续用约束极值思想，取 $M\_{2} = \lbrace u \in M\_{1} \mid \int\_{\Omega} u \varphi\_{1}\, dx = 0 \rbrace$，求 $\min \lbrace I(u) \mid u \in M\_{2} \rbrace$ [1，§12.2]。若 $\varphi\_{2} \in M\_{2}$ 是极小点，同理 $\varphi\_{2} \ne 0$，且存在 Lagrange 乘子 $\lambda\_{2}, \mu\_{2}$ 使 $-\Delta \varphi\_{2} = \lambda\_{2} \varphi\_{2} + \mu\_{2} \varphi\_{1}$，即式 (12.10) [1，§12.2]。多出来的 $\mu\_{2} \varphi\_{1}$ 一项是第二个约束（与 $\varphi\_{1}$ 正交）的乘子。原书证明 $\mu\_{2} = 0$：对 (12.8) 两边同乘 $\varphi\_{2}$ 积分，得 $\int\_{\Omega} \nabla \varphi\_{2} \nabla \varphi\_{1}\, dx = \int\_{\Omega} \nabla \varphi\_{1} \nabla \varphi\_{2}\, dx = \lambda\_{1} \int\_{\Omega} \varphi\_{1} \varphi\_{2}\, dx = 0$（用了 $\varphi\_{2} \in M\_{2}$ 的正交条件）；对 (12.10) 两边同乘 $\varphi\_{1}$ 积分，得 $\int\_{\Omega} \nabla \varphi\_{2} \nabla \varphi\_{1}\, dx = \mu\_{2} \int\_{\Omega} |\varphi\_{1}|^{2}\, dx$（交叉项 $\lambda\_{2} \int\_{\Omega} \varphi\_{2} \varphi\_{1}\, dx = 0$ 消失）[1，§12.2]。两式比较，$\mu\_{2} = 0$，于是 $-\Delta \varphi\_{2} = \lambda\_{2} \varphi\_{2}$ 于 $\Omega$，$\lambda\_{2}$ 是特征值，$\varphi\_{2}$ 是相应的特征函数，且 $\lambda\_{2} = I(\varphi\_{2}) = \min \lbrace I(u) \mid u \in M\_{2} \rbrace \geqslant \lambda\_{1}$ [1，§12.2]。

这个论证的要害是两次"乘以对方再积分"得到同一个量 $\int\_{\Omega} \nabla \varphi\_{2} \nabla \varphi\_{1}\, dx$ 的两个表达式：一个用 $\varphi\_{1}$ 的方程把它算成 $0$，一个用 $\varphi\_{2}$ 的方程把它算成 $\mu\_{2}$。它是自伴性的初等形态：$-\Delta$ 关于 $L^{2}$ 内积对称，$\int\_{\Omega} \nabla \varphi\_{2} \nabla \varphi\_{1}\, dx$ 既是 $((\varphi\_{2}, \varphi\_{1}))$ 又是 $((\varphi\_{1}, \varphi\_{2}))$，两种算法必须一致，乘子就被迫消失。

$M\_{2}$ 的弱闭性同样要验证：$u\_{j} \rightharpoonup u$ 于 $H\_{0}^{1}(\Omega)$ 时，由 $M\_{1}$ 弱闭得 $u \in M\_{1}$；再由 $\int\_{\Omega} u\_{j} \varphi\_{1}\, dx = 0$ 取极限得 $\int\_{\Omega} u \varphi\_{1}\, dx = 0$（这里用的是 $\varphi\_{1} \in L^{2}$ 作测试函数，弱收敛的定义直接给出），故 $u \in M\_{2}$ [1，§12.2]。如此继续，令 $M\_{n} = \lbrace u \in M\_{n-1} \mid \int\_{\Omega} u \varphi\_{n-1}\, dx = 0 \rbrace$，极值问题 $\min \lbrace I(u) \mid u \in M\_{n} \rbrace$ 有解 $\varphi\_{n} \ne 0$，满足 $-\Delta \varphi\_{n} = \lambda\_{n} \varphi\_{n} + \sum\_{j=1}^{n-1} \mu\_{j} \varphi\_{j}$；数学归纳法可证 $\mu\_{1} = \cdots = \mu\_{n-1} = 0$，得 $-\Delta \varphi\_{n} = \lambda\_{n} \varphi\_{n}$，$\lambda\_{n} = I(\varphi\_{n}) = \min \lbrace I(u) \mid u \in M\_{n} \rbrace \geqslant \lambda\_{n-1}$ [1，§12.2]。

于是有定理 12.1：设 $\Omega \subset \mathbb{R}^{n}$ 是有界区域，则方程 (12.6) 存在一列特征值 $0 < \lambda\_{1} \leqslant \lambda\_{2} \leqslant \cdots \to +\infty$ 及对应的特征函数 $\lbrace \varphi\_{1}, \varphi\_{2}, \cdots \rbrace \subset H\_{0}^{1}(\Omega)$，满足 $-\Delta \varphi\_{i} = \lambda\_{i} \varphi\_{i}$、$\int\_{\Omega} |\varphi\_{i}|^{2}\, dx = 1$，以及 $((\varphi\_{i}, \varphi\_{j})) = \int\_{\Omega} \nabla \varphi\_{i} \nabla \varphi\_{j}\, dx = \lambda\_{i} \int\_{\Omega} \varphi\_{i} \varphi\_{j}\, dx = 0$（$i \ne j$）[1，§12.2，定理 12.1]。此处有一处转写稿已标注的印刷问题：定理陈述中第一式原文印作 $\Delta \varphi\_{i} = \lambda\_{i} \varphi\_{i}$，缺了负号，与全讲 $-\Delta u = \lambda u$（$\lambda \geqslant 0$）的约定不合，疑为印刷错误。

### 2.4 $\lambda\_{n} \to +\infty$：一个漂亮的反证

定理 12.1 的证明只剩 $\lambda\_{n} \to +\infty$。用反证法：若存在 $C > 0$ 使 $\lambda\_{n} \leqslant C$，则 $\int\_{\Omega} |\nabla \varphi\_{j}|^{2}\, dx = \lambda\_{j} \int\_{\Omega} |\varphi\_{j}|^{2}\, dx = \lambda\_{j} \leqslant C$，故 $\lbrace \varphi\_{j} \rbrace\_{1}^{\infty}$ 是 $H\_{0}^{1}(\Omega)$ 中的有界列，有弱收敛子列 $\varphi\_{j'} \rightharpoonup \varphi^{\ast}$ 于 $H\_{0}^{1}(\Omega)$ [1，§12.2]。一方面 Rellich-Kondrachov 给出 $\varphi\_{j'} \to \varphi^{\ast}$ 于 $L^{2}(\Omega)$，即式 (12.11) [1，§12.2]；另一方面正交性给出 $\int\_{\Omega} |\varphi\_{i} - \varphi\_{j}|^{2}\, dx = \int\_{\Omega} (\varphi\_{i}^{2} + \varphi\_{j}^{2})\, dx = 2$（$i \ne j$），即式 (12.12) [1，§12.2]。把 (12.11) 代入 (12.12) 得 $\int\_{\Omega} |\varphi^{\ast} - \varphi\_{j}|^{2}\, dx = 2$ 对一切 $j$ 成立；特别取 $j = j'$ 便有 $\int\_{\Omega} |\varphi^{\ast} - \varphi\_{j'}|^{2}\, dx = 2$，与 (12.11) 矛盾 [1，§12.2]。

这个反证法的几何含量是：标准正交列中任意两项的距离恒为 $\sqrt{2} \approx 1.41$，这样的序列不可能有 $L^{2}$ 收敛子列；而有界性与紧嵌入却迫使它有收敛子列。两者冲突，故 $\lambda\_{n}$ 无界。注 12.1 补充：由椭圆型方程的正则性理论，特征函数 $\varphi\_{1}, \varphi\_{2}, \cdots$ 在 $\Omega$ 内实际上都是无穷次连续可微的；若 $\Omega$ 的边界光滑，它们在 $\bar{\Omega}$ 上也是无穷次连续可微的 [1，§12.2，注 12.1]。存在性理论至此只给了 $H\_{0}^{1}$ 中的弱解，正则性理论再把它们提升为光滑函数——这正是第十三讲要讲的存在性与正则性的主题。

## 三、特征展开：完备正交基

### 3.1 广义 Fourier 系数与完备性

特征函数组 $\lbrace \varphi\_{i} \rbrace\_{1}^{\infty}$ 不仅在 $H\_{0}^{1}(\Omega)$ 的内积下正交，在 $L^{2}$ 内积下也两两正交，从而是 $L^{2}(\Omega)$ 中的一组正交基；§12.3 要证明这组基是完备的 [1，§12.3]。对 $u \in L^{2}(\Omega)$，令 $c\_{n} = \int\_{\Omega} u(x) \varphi\_{n}(x)\, dx$，称其为 $u$ 的广义 Fourier 系数；作部分和 $s\_{m}(x) = \sum\_{n=1}^{m} c\_{n} \varphi\_{n}(x)$ [1，§12.3]。所谓完备，是指 $m \to \infty$ 时 $s\_{m}(x) \to u(x)$ 于 $L^{2}(\Omega)$ [1，§12.3]。

证明分两步。第一步由正交性展开：

$$\int\_{\Omega} |\nabla(u - s\_{m})|^{2}\, dx = \int\_{\Omega} |\nabla u|^{2}\, dx - 2 \int\_{\Omega} \nabla u \nabla s\_{m}\, dx + \int\_{\Omega} |\nabla s\_{m}|^{2}\, dx$$

$$= \lVert \nabla u \rVert\_{2}^{2} - 2 \sum\_{n=1}^{m} \lambda\_{n} |c\_{n}|^{2} + \sum\_{n=1}^{m} \lambda\_{n} |c\_{n}|^{2} = \lVert \nabla u \rVert\_{2}^{2} - \sum\_{n=1}^{m} \lambda\_{n} |c\_{n}|^{2}$$

即式 (12.13) [1，§12.3]。其中交叉项的计算用了特征方程的弱形式：$\int\_{\Omega} \nabla u \nabla \varphi\_{n}\, dx = \lambda\_{n} \int\_{\Omega} u \varphi\_{n}\, dx = \lambda\_{n} c\_{n}$。由此推得 $\sum\_{n=1}^{m} \lambda\_{n} |c\_{n}|^{2} \leqslant \int\_{\Omega} |\nabla u|^{2}\, dx$，即式 (12.14) [1，§12.3]——这是 Bessel 不等式的加权版本：Fourier 系数按特征值加权后仍可和。

第二步：因为 $u - s\_{m} \in M\_{m+1}$，所以 $\int\_{\Omega} |\nabla(u - s\_{m})|^{2}\, dx \geqslant \lambda\_{m+1} \int\_{\Omega} |u - s\_{m}|^{2}\, dx$ [1，§12.3]。利用 (12.13) 推出 $\lVert u - s\_{m} \rVert\_{2}^{2} \leqslant \lambda\_{m+1}^{-1} \lVert \nabla u \rVert\_{2}^{2} \to 0$（$m \to \infty$，因 $\lambda\_{m+1} \to +\infty$）[1，§12.3]。于是有 Fourier 展开 $u(x) = \sum\_{n=1}^{\infty} c\_{n} \varphi\_{n}(x)$（在 $L^{2}$ 平均意义下收敛）以及 Parseval 等式 $\int\_{\Omega} |u|^{2}\, dx = \lim\_{m \to \infty} \lVert s\_{m} \rVert\_{2}^{2} = \sum\_{m=1}^{\infty} |c\_{m}|^{2}$ [1，§12.3]。

此处要补一个原书略写的细节，读的时候不要滑过去："$u - s\_{m} \in M\_{m+1}$"是略写——$M\_{m+1}$ 要求 $N(u) = 1$，而 $u - s\_{m}$ 的 $L^{2}$ 范数一般不是 1。正确的读法是齐次化：$\lambda\_{m+1} = \min \lbrace I(w) \mid w \in M\_{m+1} \rbrace$ 等价于 Rayleigh 商在 $\lbrace w \perp \varphi\_{1}, \cdots, \varphi\_{m} \rbrace$ 上的极小值是 $\lambda\_{m+1}$；$u - s\_{m}$ 与前 $m$ 个特征函数正交（由 $c\_{n}$ 的定义），故不等式 $\int\_{\Omega} |\nabla(u - s\_{m})|^{2}\, dx \geqslant \lambda\_{m+1} \int\_{\Omega} |u - s\_{m}|^{2}\, dx$ 成立，与归一化无关。这是本讲转写稿之外的又一处值得留意的略写。

### 3.2 更强的收敛：$H\_{0}^{1}$ 中的展开

此外还能进一步有：(1) $s\_{m} \to u$ 于 $H\_{0}^{1}(\Omega)$；(2) $\int\_{\Omega} |\nabla u|^{2}\, dx = \sum\_{n=1}^{\infty} \lambda\_{n} |c\_{n}|^{2}$ [1，§12.3]。事实上，联合 (12.13) 与 (12.14)，再令 $m > n \to \infty$，就得到 $\lVert \nabla(s\_{m} - s\_{n}) \rVert\_{2}^{2} = \sum\_{j=n+1}^{m} \lambda\_{j} |c\_{j}|^{2} \to 0$，于是 $s\_{m} \to u$ 于 $H\_{0}^{1}(\Omega)$，且 $\lVert \nabla u \rVert\_{2}^{2} = \lim\_{m \to \infty} \lVert \nabla s\_{m} \rVert\_{2}^{2} = \sum\_{j=1}^{\infty} \lambda\_{j} |c\_{j}|^{2}$ [1，§12.3]。

同样要补一个前提：(12.13)、(12.14) 与这两条结论都默认 $u \in H\_{0}^{1}(\Omega)$——否则 $\int\_{\Omega} |\nabla u|^{2}\, dx$ 根本没有意义。原书在 $L^{2}$ 完备性的讨论之后直接写出它们，没有重申假设；初读容易以为它们对一切 $u \in L^{2}(\Omega)$ 成立，实则梯度项要求 $u$ 本身在 $H\_{0}^{1}$ 中。结论 (2) 是能量恒等式：Dirichlet 能量 $\int\_{\Omega} |\nabla u|^{2}\, dx$ 等于 Fourier 系数按特征值加权的平方和——能量在特征基下对角化了。

### 3.3 Sturm-Liouville 问题（注 12.2）

$n = 1$ 时，特征值问题变成 Sturm-Liouville 问题。在区间 $J = \lbrack a, b \rbrack$ 上给定 $p \in C^{1}(J)$、$q \in C(J)$，假设存在常数 $\alpha > 0$ 使 $p(x) \geqslant \alpha$，又设 $q(x) \geqslant 0$，称 $Lu = -(pu')' + qu$ 为 Sturm-Liouville 算子 [1，§12.3，注 12.2]。考察 $Lu = \lambda u$ 于 $J$、$u(a) = u(b) = 0$：在 $H\_{0}^{1}(J)$ 上考察泛函 $I(u) = \int\_{J} \frac{1}{2} (p(t)|u'(t)|^{2} + q(t)|u(t)|^{2})\, dt$，并针对 $I$ 定义等价模 $\lVert u \rVert = \left(\int\_{J} (p(t)|u'(t)|^{2} + q(t)|u(t)|^{2})\, dt\right)^{1/2}$ 与内积 $((u, v)) = \int\_{J} (p(t)u'(t)v'(t) + q(t)u(t)v(t))\, dt$ [1，§12.3，注 12.2]。逐次引入约束 $M\_{1} = \lbrace u \in H\_{0}^{1}(J) \mid \int\_{J} u^{2}\, dt = 1 \rbrace$、$M\_{2}, \cdots$，得到特征值 $0 < \lambda\_{1} \leqslant \lambda\_{2} \leqslant \cdots \to +\infty$ 与特征函数 $\varphi\_{1}, \varphi\_{2}, \cdots$，满足 $\int\_{J} \varphi\_{n} \varphi\_{m}\, dx = \delta\_{nm}$、$L\varphi\_{n} = \lambda\_{n} \varphi\_{n}$，且一切 $u \in H\_{0}^{1}(J)$ 有广义 Fourier 展开 $u(x) = \sum\_{n=1}^{\infty} c\_{n} \varphi\_{n}(x)$ [1，§12.3，注 12.2]。此处原文又有一处疑似印刷错误：展开的收敛空间印作 $H\_{0}^{1}(\Omega)$，按上下文应为 $H\_{0}^{1}(J)$，转写稿已标注。

例 12.1 是最简单的情形：$p = 1$、$q = 0$、$J = \lbrack 0, \pi \rbrack$，则 $Lu = -\ddot{u}$，$\lambda\_{n} = n^{2}$，$\varphi\_{n}(x) = \sin nx$，$n = 1, 2, \cdots$ [1，§12.3，例 12.1]。算一下数：$\lambda\_{1} = 1.00$，$\lambda\_{2} = 4.00$，$\lambda\_{3} = 9.00$。但要注意归一化：$\int\_{0}^{\pi} \sin^{2} nx\, dx = \pi / 2 \approx 1.57 \ne 1.00$，所以 $\sin nx$ 并不满足约束 $\int\_{J} u^{2}\, dt = 1$；归一化后的特征函数应为 $\sqrt{2 / \pi} \sin nx \approx 0.80 \sin nx$。原书此处未写归一化常数，转写稿已加按语。读例题时把归一化常数补上，$\int\_{J} \varphi\_{n} \varphi\_{m}\, dx = \delta\_{nm}$ 才是严格成立的。

### 3.4 Neumann 问题与 Laplace-Beltrami（注 12.3、注 12.4、注 12.5）

除了 Dirichlet 问题，还可以讨论其他边值的特征值问题，例如 Neumann 问题：$-(pu')' + qu = \lambda u$ 于 $(a, b)$，$u'(a) = u'(b) = 0$ [1，§12.3，注 12.3]。对于 Neumann 问题用空间 $H^{1}(\Omega)$ 取代 $H\_{0}^{1}(\Omega)$：分部积分公式 $\int\_{a}^{b} (pu')'\varphi\, dx = (pu')\varphi|\_{a}^{b} - \int\_{a}^{b} (pu')\varphi'\, dx$ 用于积分形式的 E-L 方程 $\int\_{a}^{b} (pu'\varphi' + (q - \lambda)u\varphi)\, dx = 0$（$\forall \varphi \in H^{1}(J)$）时，同时导出微分方程与边值条件 $u'(a) = u'(b) = 0$ [1，§12.3，注 12.3]。Neumann 边值条件是自然边值条件——它不是事先强加在函数空间上的，而是从变分方程里长出来的；这正是第一讲与第六讲强调的 Dirichlet 条件（本质条件）与 Neumann 条件（自然条件）的区别。

但在 $H^{1}(J)$ 上泛函 $I(u) = \int\_{a}^{b} (p|u'|^{2} + q|u|^{2})\, dx$ 没有强制性：常值函数使梯度项为零（$q = 0$ 时 $I$ 在常值函数上为零），极小化序列可以在常值方向上跑掉 [1，§12.3，注 12.3]。办法是用子空间 $X = \lbrace u \in H^{1}(J) \mid \int\_{a}^{b} u\, dx = 0 \rbrace$（与常值函数正交的子空间）取代 $H\_{0}^{1}(J)$ [1，§12.3，注 12.3]。在 $X$ 上 Poincaré 不等式仍成立：$\int\_{a}^{b} u\, dx = 0$ 蕴含存在 $\xi \in (a, b)$ 使 $u(\xi) = 0$，于是 $|u(x)| = |\int\_{\xi}^{x} u'(t)\, dt| \leqslant (b - a)^{1/2} \left(\int\_{a}^{b} |u'|^{2}\, dt\right)^{1/2}$ [1，§12.3，注 12.3]。于是在 $X$ 上求 $I$ 的极小值，相当于在 $H^{1}(J)$ 中添加积分约束 $\int\_{J} u(t)\, dt = 0$；值得注意的是，这个约束产生的 Lagrange 乘子在方程中自然消失 [1，§12.3，注 12.3]——因为约束泛函 $\int\_{J} u\, dt$ 的变分是常数，而常数方向恰好被 $X$ 的定义排除在外。

当 $q = 0$ 时，非零常数本身就是对应于特征值 $0.00$ 的特征函数；Neumann 边值下 Sturm-Liouville 问题的特征值为 $\lbrace 0, \lambda\_{1}, \lambda\_{2}, \cdots \rbrace$，特征函数为 $\lbrace 1 / \sqrt{b - a}, \varphi\_{1}, \varphi\_{2}, \cdots \rbrace$ [1，§12.3，注 12.3]。对于 Laplace 算子的 Neumann 问题，原文写成 $\Delta u = \lambda u$ 于 $\Omega$、$\partial u / \partial n|\_{\partial\Omega} = 0$；按全讲约定应为 $-\Delta u = \lambda u$，转写稿已标注 [1，§12.3，注 12.3]。处理办法相同：引进子空间 $X = \lbrace u \in H^{1}(\Omega) \mid \int\_{\Omega} u(x)\, dx = 0 \rbrace$，把 Poincaré 不等式推广到 $X$ 上，再在 $X$ 上求 $I(u) = \int\_{\Omega} |\nabla u|^{2}\, dx$ 的极小值 [1，§12.3，注 12.3]。

注 12.4 把同一方法搬到无边的紧 Riemann 流形 $(M, g)$ 上的 Laplace-Beltrami 算子 $\Delta\_{g} u = \frac{1}{\sqrt{g}} \sum\_{ij} \partial\_{i}(g^{ij} \sqrt{g} \partial\_{j} u)$，其中 $g = \det(g\_{ij})$，没有边值条件 [1，§12.3，注 12.4]。周期边值问题 $-(pu')' + qu = \lambda u$ 于 $(a, b)$、$u(a) = u(b)$、$u'(a) = u'(b)$ 可以看成无边界流形 $S^{1}$ 上的特征值问题：用周期函数空间 $H^{1}\_{\mathrm{per}}(J)$ 取代 $H\_{0}^{1}(J)$，并用 Wirtinger 不等式（见第十三讲引理 13.4）取代 Poincaré 不等式来验证强制性 [1，§12.3，注 12.4]。注 12.5 点出几何意义：确定特征值与特征函数的步骤正是 $\mathbb{R}^{n}$ 中二次曲面确定标准型的几何方法，$\lambda\_{1}^{-1}, \lambda\_{2}^{-1}, \cdots$ 是逐次的长轴 [1，§12.3，注 12.5]——有限维二次型的主轴定理与无穷维特征值理论是同一件事。

## 四、特征值的极小极大刻画：Courant 定理

### 4.1 从递归到一步到位

前面关于 $\lambda\_{n}$ 的极值刻画是递归式的：必须逐次确定前 $n - 1$ 个特征函数 $\varphi\_{1}, \cdots, \varphi\_{n-1}$ 之后才能确定 $\lambda\_{n}$ [1，§12.4]。下面的极小极大定理使得 $\lambda\_{n}$ 的确定可以一步到位 [1，§12.4]。

**定理 12.2（Courant 极小极大定理）**

$$\lambda\_{n} = \max\_{E\_{n-1}} \min\_{u \in E\_{n-1}^{\perp} \backslash \lbrace \theta \rbrace} \frac{\int\_{\Omega} |\nabla u|^{2}\, dx}{\int\_{\Omega} |u|^{2}\, dx}$$

其中 $E\_{n-1}$ 是 $H\_{0}^{1}(\Omega)$ 中的任意 $n - 1$ 维线性子空间 [1，§12.4，定理 12.2]。读法：任取一个 $n - 1$ 维子空间 $E\_{n-1}$，在它的正交补中求 Rayleigh 商的极小值；再让 $E\_{n-1}$ 跑遍所有 $n - 1$ 维子空间，取这些极小值中的最大值，结果就是 $\lambda\_{n}$。$\lambda\_{n}$ 的两种刻画——递归的约束极小与一步到位的极小极大——说的是同一列数。

### 4.2 证明：维数计数

设 $v\_{1}, \cdots, v\_{n-1} \in H\_{0}^{1}(\Omega)$ 线性无关，$E\_{n-1} = \mathrm{span}\lbrace v\_{1}, v\_{2}, \cdots, v\_{n-1} \rbrace$，记 $\mu(E\_{n-1}) = \min\_{u \in E\_{n-1}^{\perp} \backslash \lbrace \theta \rbrace} \int\_{\Omega} |\nabla u|^{2}\, dx / \int\_{\Omega} |u|^{2}\, dx$ [1，§12.4]。一方面证 $\mu(E\_{n-1}) \leqslant \lambda\_{n}$：取前 $n$ 个特征函数，则 $(E\_{n-1}^{\perp} \backslash \lbrace \theta \rbrace) \cap \mathrm{span}\lbrace \varphi\_{1}, \cdots, \varphi\_{n} \rbrace \ne \varnothing$——这是维数计数：$u = \sum\_{i=1}^{n} c\_{i} \varphi\_{i}$ 满足 $n - 1$ 个正交条件 $\int\_{\Omega} u v\_{j}\, dx = 0$（$j = 1, \cdots, n - 1$），即 $\sum\_{i=1}^{n} c\_{i} \int\_{\Omega} \varphi\_{i} v\_{j}\, dx = 0$，$n$ 个未知数、$n - 1$ 个方程的齐次线性方程组必有非平凡解 [1，§12.4]。对这个非零的 $u$，由 $\lambda\_{1} \leqslant \lambda\_{2} \leqslant \cdots \leqslant \lambda\_{n}$ 得

$$\mu(E\_{n-1}) \leqslant \frac{\int\_{\Omega} |\nabla u|^{2}\, dx}{\int\_{\Omega} |u|^{2}\, dx} = \frac{\sum\_{i=1}^{n} \lambda\_{i} |c\_{i}|^{2}}{\sum\_{i=1}^{n} |c\_{i}|^{2}} \leqslant \lambda\_{n}$$

[1，§12.4]。另一方面，特别取 $\tilde{E}\_{n-1} = \lbrace \varphi\_{1}, \cdots, \varphi\_{n-1} \rbrace$，便有 $\max\_{E\_{n-1}} \mu(E\_{n-1}) \geqslant \mu(\tilde{E}\_{n-1}) = \lambda\_{n}$ [1，§12.4]。两边夹住，即得结论。

证明的核心是一个线性代数事实：$n$ 维空间与一个 $n - 1$ 维子空间的正交补必有非零交点。几何上，$E\_{n-1}^{\perp}$ 是"去掉 $n - 1$ 个方向后剩下的空间"，前 $n$ 个特征函数张成的空间总有一个非零向量落进去；而这个向量的 Rayleigh 商不超过 $\lambda\_{n}$（因为它只含前 $n$ 个模态）。取 $E\_{n-1}$ 为前 $n - 1$ 个特征函数张成的空间时，正交补中能量最小的恰好是第 $n$ 个模态，极小值取到 $\lambda\_{n}$——最大值在"最不利"的那个 $E\_{n-1}$ 处达到。

### 4.3 为什么重要

Courant 定理把特征值从"逐个求解特征函数"的递归中解放出来，变成只依赖于子空间的变分量。这在数值计算中是根本性的：Rayleigh-Ritz 方法与有限元方法求特征值，做的正是在有限维试探子空间上算极小极大——定理保证离散化逼近的是真正的 $\lambda\_{n}$。它还给出特征值的单调性与比较定理：区域变大、约束变松，特征值只会下降；这些估计在 §12.3 的 Parseval 恒等式之外，是谱理论的另一半工具。本系列 M5 约束最优组合求解器的存在性理论站在定理 11.3 一边，而 Courant 定理则是"主成分"思想的无穷维版本——协方差矩阵的特征值同样由极小极大刻画，见习题 8。

## 五、两本书中的对应物

### 5.1 Øksendal：Dirichlet 问题、Feynman-Kac 与鞅表示

**Dirichlet 问题的概率解法。** Øksendal 第 8 章的 Dirichlet 问题正是 §12.1 的 Poisson 方程的概率版本：解由 Brownian 运动的期望给出，$u(x) = E^{x}[\cdots]$ [2，§8.1]。确定性一侧用 Riesz 定理与正交投影解方程，随机一侧用停时与期望解同一个方程——两种解法在 Feynman-Kac 公式处汇合：抛物型方程的解写成扩散过程泛函的期望 [2，§8.2]。§12.1 的内积语言在这里变成 $L^{2}(\Omega)$ 中的期望内积；投影定理的随机版本是条件期望——$E[\cdot \mid \mathcal{G}]$ 正是 $L^{2}(\Omega)$ 到 $L^{2}(\Omega, \mathcal{G}, P)$ 子空间上的正交投影。

**鞅表示定理是投影定理。** Øksendal 第 4 章的鞅表示定理说：一切平方可积鞅都是随机积分，即 $L^{2}$ 鞅空间由随机积分张成 [2，第 4 章]。对照 §12.1：正交投影的存在性等价于"闭子空间加它的正交补张成全空间"；鞅表示定理等价于"随机积分子空间的正交补只有零元"——同一个 Hilbert 空间分解定理，在确定性一侧叫 Riesz 定理，在随机一侧叫鞅表示定理。Itô 等距 $E[(\int\_{0}^{T} f\, dB)^{2}] = E[\int\_{0}^{T} f^{2}\, dt]$ [2，§3.1] 则是这套对应的度量基础：它说随机积分是等距，从而保持正交结构——与 §12.1 中 $((u, v)) = \int\_{\Omega} \nabla u \nabla v\, dx$ 定义内积的角色相同。

**Brownian 运动的 Karhunen-Loève 展开。** §12.3 的特征展开在随机一侧有一个逐字对应：Brownian 运动的 Karhunen-Loève 展开。协方差算子的特征函数是 $\sqrt{2} \sin((k - 1 / 2)\pi t)$，特征值 $\lambda\_{k} = 1 / ((k - 1 / 2)^{2} \pi^{2})$，$k = 1, 2, \cdots$；第一特征值 $\lambda\_{1} = 4 / \pi^{2} \approx 0.41$，第一特征函数 $\sqrt{2} \sin(\pi t / 2)$。于是 $B(t) = \sum\_{k=1}^{\infty} \sqrt{\lambda\_{k}} \xi\_{k} \varphi\_{k}(t)$，其中 $\xi\_{k}$ 是独立标准正态变量——这正是 §12.3 的 Fourier 展开，只是系数从确定性数 $c\_{n}$ 换成了随机变量 $\sqrt{\lambda\_{k}} \xi\_{k}$，收敛从 $L^{2}(\Omega)$ 换成了 $L^{2}(\Omega \times \lbrack 0, 1 \rbrack)$。Brownian 运动本身见 [2，第 2 章]。特征值的衰减速度 $\lambda\_{k} \sim k^{-2}$ 决定了级数的收敛速度，也决定了"用前 $m$ 项逼近 Brownian 运动"的误差量级——与 §12.3 中 $\lVert u - s\_{m} \rVert\_{2}^{2} \leqslant \lambda\_{m+1}^{-1} \lVert \nabla u \rVert\_{2}^{2}$ 的估计是同一条思路。

### 5.2 Nualart：Wiener 混沌与 Ornstein-Uhlenbeck 算子

**Wiener 混沌分解是特征展开。** Nualart 的 Wiener 混沌分解把 $L^{2}(\Omega)$ 写成相互正交的混沌子空间的直和，$L^{2}(\Omega) = \bigoplus\_{n=0}^{\infty} \mathcal{H}\_{n}$ [3，§1.1]。这正是 §12.3 完备正交基定理在 Wiener 空间上的版本：Hermite 多项式构成的正交基是 $L^{2}(\Omega)$ 的完备正交基，每一个平方可积泛函都有按混沌阶数的"Fourier 展开"，Parseval 等式逐项成立。

**Ornstein-Uhlenbeck 算子的谱。** Ornstein-Uhlenbeck 算子 $L = -\delta D$（[3]，第 1 章）是 Wiener 空间上的"拉普拉斯算子"：它在第 $n$ 重混沌 $\mathcal{H}\_{n}$ 上的特征值是 $-n$，特征函数是 $n$ 次 Hermite 多项式。对照 §12.2 的定理 12.1：$-\Delta$ 的特征值 $\lambda\_{n} \to +\infty$、特征函数 $\varphi\_{n}$ 构成 $L^{2}(\Omega)$ 的基；$-L$ 的特征值是 $n = 0, 1, 2, \cdots$、特征函数是 Hermite 多项式，构成 $L^{2}(\Omega)$（Wiener 空间）的基。两边的谱都是"微分算子在正交基下对角化"，差别只在底空间：一个是区域 $\Omega \subset \mathbb{R}^{n}$，一个是 Wiener 空间。本系列 M2 里程碑的 Malliavin 权重法正是这条线的应用：先在混沌基下展开，再由分部积分把导数变成可计算的权重。

**Clark-Ocone 公式是投影。** Clark-Ocone 公式 $F = E[F] + \int\_{0}^{T} E[D\_{t} F \mid \mathcal{F}\_{t}]\, dB\_{t}$ [3，§1.3] 把泛函 $F$ 分解为常数（均值）加一个随机积分；随机积分部分是 $F - E[F]$ 在可料被积函数子空间上的正交投影——与 §12.1 的 $v\_{0} = F(\xi)\xi / \llbracket \xi \rrbracket^{2}$ 构造逐字平行：都是"取一个泛函在闭子空间上的投影代表元"。§12.1 的投影给出 Poisson 方程的解，Clark-Ocone 的投影给出最优对冲策略的被积函数；两种投影的几何是同一个。

## 六、小结与自测习题

**小结。**（1）§12.1：Poisson 方程写成内积语言后，Riesz 定理直接给出解；Riesz 定理的证明本身是一道变分题——求点到超平面 $M$ 的距离；极小化序列由平行四边形法则 (12.2) 证为 Cauchy 列，完备性给出投影；同一方法解出障碍问题的变分不等式 (12.3)–(12.5)，凸集上的投影把等式变成不等式。（2）§12.2：特征值问题化为约束极小化 (12.7)，Rayleigh 商的极小值就是 $\lambda\_{1}$；$M\_{1}$ 的弱闭性靠 Rellich-Kondrachov 紧嵌入；逐个加正交约束求 $\lambda\_{2}, \lambda\_{3}, \cdots$，$\mu\_{2} = 0$ 的论证是自伴性的初等形态；定理 12.1 给出 $0 < \lambda\_{1} \leqslant \lambda\_{2} \leqslant \cdots \to +\infty$，$\lambda\_{n} \to +\infty$ 由"正交列两两距离 $\sqrt{2} \approx 1.41$"反证；注 12.1 补充正则性。（3）§12.3：广义 Fourier 系数与部分和，(12.13)–(12.14) 给出完备性与 Parseval 等式；$H\_{0}^{1}$ 中的展开与能量恒等式 (2) 默认 $u \in H\_{0}^{1}(\Omega)$；Sturm-Liouville 问题（注 12.2）与例 12.1（$\lambda\_{n} = n^{2}$，归一化特征函数 $\sqrt{2 / \pi} \sin nx \approx 0.80 \sin nx$）；Neumann 问题（注 12.3）用均值为零的子空间 $X$ 恢复强制性，$q = 0$ 时 $0.00$ 是特征值；注 12.4 推广到 Laplace-Beltrami 与周期边值，注 12.5 点出二次曲面的几何意义。（4）§12.4：Courant 极小极大定理（定理 12.2）把递归刻画改写成一步到位的变分刻画，证明的核心是维数计数；它是 Rayleigh-Ritz 与有限元求特征值的理论基础。（5）随机对应：Dirichlet 问题与 Feynman-Kac 公式（[2]，§8.1、§8.2），鞅表示定理是投影定理（[2]，第 4 章），Brownian 运动的 Karhunen-Loève 展开是特征展开（第一特征值 $4 / \pi^{2} \approx 0.41$），Wiener 混沌分解（[3]，§1.1）与 Ornstein-Uhlenbeck 算子的谱（[3]，第 1 章）是 §12.3 的 Wiener 空间版本，Clark-Ocone 公式是投影（[3]，§1.3）。

**第十二讲收束。** 第九至十一讲建立了直接方法的存在性理论，第十二讲换了一套更轻的工具：线性问题有 Hilbert 空间结构，正交投影与特征展开就够了。两条线至此交汇：存在性（第十一讲）与谱（第十二讲）都是变分方法的产出——前者回答"极小元有没有"，后者回答"线性算子的谱长什么样"。下一讲（第十三讲）将回到存在性与正则性：对偶作用原理与 Ekeland 变分原理，注 12.4 预告的 Wirtinger 不等式（引理 13.4）将在那里出现。

**习题 1（原书习题 1）** 设 $\Omega \subset \mathbb{R}^{n}$ 是一个有界区域，又设 $r \in C(\bar{\Omega})$ 是一个正连续函数。试证：$-\Delta u(x) = \lambda r(x) u(x)$（$x \in \Omega$），$u(x) = 0$（$x \in \partial\Omega$）存在无穷多特征值与特征函数。它们依下列定义的内积两两正交：$(u, v) = \int\_{\Omega} u(x)v(x)r(x)\, dx$。

**习题 2（原书习题 2）** 沿用上题记号。设 $a\_{ij} \in C^{1}(\bar{\Omega})$，$c \in C(\bar{\Omega})$，又设存在 $\alpha > 0$，使得 $\sum\_{i,j=1}^{n} a\_{i,j}(x)\xi\_{i}\xi\_{j} \geqslant \alpha|\xi|^{2}$，$\forall \xi = (\xi\_{1}, \cdots, \xi\_{n}) \in \mathbb{R}^{n}$。试证：$-\sum\_{i,j=1}^{n} \partial\_{i}(a\_{i,j}(x)\partial\_{j} u(x)) + c(x)u(x) = \lambda u(x)$（$x \in \Omega$），$u(x) = 0$（$x \in \partial\Omega$）存在无穷多特征值与特征函数。

**习题 3（原书习题 3）** 设 $H$ 是一个 Hilbert 空间，$a: H \times H \to \mathbb{R}^{1}$ 是一个双线性有界泛函，$V \subset H$ 是一个线性子空间。又设存在 $c > 0$ 使得 $a(v, v) \geqslant c\lVert v \rVert^{2}$，$\forall v \in V$，则 $(V, a(\cdot, \cdot))$ 是一个 Hilbert 空间。试证：$\forall F \in V^{\ast}$，存在唯一 $u \in V$，使得 $a(u, v) = F(v)$，$\forall v \in V$。

**习题 4（原书习题 4）** 在题 2 中，设 $f \in L^{2}(\Omega)$，试证：$-\sum\_{i,j=1}^{n} \partial\_{i}(a\_{i,j}(x)\partial\_{j} u(x)) + c(x)u(x) = f(x)$（$x \in \Omega$），$u(x) = 0$（$x \in \partial\Omega$）存在唯一解 $u \in H\_{0}^{1}(\Omega)$。

**习题 5（自编：一维 Dirichlet 特征值）** 设 $J = (0, \pi)$，求 $-\ddot{u} = \lambda u$、$u(0) = u(\pi) = 0$ 的第一特征值 $\lambda\_{1}$ 与归一化特征函数 $\varphi\_{1}$。用 Rayleigh 商的极小性证明 $\lambda\_{1} = 1.00$，并验证 $\int\_{0}^{\pi} \varphi\_{1}^{2}\, dx = 1.00$。

**习题 6（自编：闭凸集上投影的唯一性）** 设 $H$ 是 Hilbert 空间，$C \subset H$ 是非空闭凸集，$\varphi \in H$。用平行四边形法则证明：若 $\eta\_{1}, \eta\_{2} \in C$ 都实现 $\min\_{x \in C} \lVert \varphi - x \rVert$，则 $\eta\_{1} = \eta\_{2}$。并说明这个论证为什么在一般 Banach 空间中失效。

**习题 7（自编：Courant 定理的低阶验证）** 在区间 $(0, \pi)$ 上取 $-\ddot{u} = \lambda u$、Dirichlet 边值。用定理 12.2 验证 $\lambda\_{2} = 4.00$：先写出 $\mu(E\_{1})$ 在 $E\_{1} = \mathrm{span}\lbrace \sin x \rbrace$ 时的值，再说明任何一维子空间 $E\_{1}$ 都有 $\mu(E\_{1}) \leqslant 4.00$。

**习题 8（自编：主成分分析）** 设 $\Sigma \in \mathbb{R}^{d \times d}$ 对称正定，$R(w) = w^{T} \Sigma w / w^{T} w$。用有限维的 Courant-Fischer 定理写出第 $k$ 大特征值的极小极大刻画，并解释为什么第一主成分方向就是 $R$ 的极大化子。这与本系列 M5 约束最优组合求解器中的协方差矩阵谱分解有何联系？

**参考答案要点。**
1. 路线与 §12.2 相同，只是内积换成加权内积 $(u, v) = \int\_{\Omega} u v r\, dx$。取 $I(u) = \int\_{\Omega} |\nabla u|^{2}\, dx$，约束 $N\_{r}(u) = \int\_{\Omega} r u^{2}\, dx = 1$；$M\_{1}$ 的弱闭性：$r \in C(\bar{\Omega})$ 有界正连续，$u\_{j} \rightharpoonup u$ 于 $H\_{0}^{1}$ 时 Rellich-Kondrachov 给出子列 $u\_{j}' \to u$ 于 $L^{2}$，故 $\int\_{\Omega} r (u\_{j}')^{2}\, dx \to \int\_{\Omega} r u^{2}\, dx = 1$。逐次加正交约束（关于加权内积正交），$\mu = 0$ 的论证逐字照搬；特征函数关于加权内积两两正交。
2. 定义双线性型 $a(u, v) = \int\_{\Omega} \sum\_{i,j=1}^{n} a\_{i,j} \partial\_{i} u \partial\_{j} v\, dx + \int\_{\Omega} c u v\, dx$。椭圆性给出 $a(u, u) \geqslant \alpha \lVert \nabla u \rVert\_{2}^{2} + (\min\_{\bar{\Omega}} c) \lVert u \rVert\_{2}^{2}$；取 $\mu > 0$ 充分大使 $a\_{\mu}(u, v) = a(u, v) + \mu (u, v)\_{L^{2}}$ 强制（平移技巧：低阶项是紧扰动），对 $a\_{\mu}$ 用 §12.2 的方案得到特征值 $\tilde{\lambda}\_{n} \to +\infty$，原问题的特征值是 $\lambda\_{n} = \tilde{\lambda}\_{n} - \mu$。关键点：平移不改变特征函数，只平移特征值。
3. $a(\cdot, \cdot)$ 在 $V$ 上是内积：双线性对称（由 $a(v, v) \geqslant c \lVert v \rVert^{2}$ 与极化恒等式得正定性），且 $a$-范数与 $H$-范数等价（上界由有界性，下界由强制性）；$V$ 在 $H$ 中闭（线性子空间加 $a$-范数等价于 $H$-范数——注意原书断言 $(V, a)$ 是 Hilbert 空间时默认 $V$ 闭；若 $V$ 不闭，应取其闭包）。在 $(V, a)$ 中用 Riesz 定理：存在唯一 $u \in V$ 使 $a(u, v) = F(v)$，$\forall v \in V$。
4. 取 $a(\cdot, \cdot)$ 如题 2，$F(v) = \int\_{\Omega} f v\, dx$。$|F(v)| \leqslant \lVert f \rVert\_{2} \lVert v \rVert\_{2} \leqslant C \lVert v \rVert\_{H\_{0}^{1}}$，故 $F \in (H\_{0}^{1})^{\ast}$；由题 3（取 $V = H\_{0}^{1}(\Omega)$、平移后的强制型）存在唯一 $u \in H\_{0}^{1}(\Omega)$ 使 $a(u, v) = F(v)$，$\forall v \in V$，即所求边值问题的弱解；唯一性由强制性直接得到。这是 Lax-Milgram 引理的特例，也是 §12.1 的 Riesz 方法在一般椭圆算子上的版本。
5. 例 12.1 已给出 $\lambda\_{n} = n^{2}$、$\varphi\_{n} = \sin nx$；$\lambda\_{1} = 1.00$，归一化 $\varphi\_{1}(x) = \sqrt{2 / \pi} \sin x \approx 0.80 \sin x$，$\int\_{0}^{\pi} \varphi\_{1}^{2}\, dx = (2 / \pi) \cdot (\pi / 2) = 1.00$。极小性：对 $u \in H\_{0}^{1}(0, \pi)$，正弦展开 $u = \sum\_{n=1}^{\infty} c\_{n} \sqrt{2 / \pi} \sin nx$，Parseval 给出 $R(u) = \sum\_{n=1}^{\infty} n^{2} |c\_{n}|^{2} / \sum\_{n=1}^{\infty} |c\_{n}|^{2} \geqslant 1.00$，等号在 $u = \varphi\_{1}$ 时成立。
6. 设 $\eta\_{1}, \eta\_{2}$ 都实现极小值 $m$。中点 $(\eta\_{1} + \eta\_{2}) / 2 \in C$（凸性），平行四边形法则给出 $\lVert \eta\_{1} - \eta\_{2} \rVert^{2} = 2\lVert \varphi - \eta\_{1} \rVert^{2} + 2\lVert \varphi - \eta\_{2} \rVert^{2} - 4\lVert \varphi - (\eta\_{1} + \eta\_{2}) / 2 \rVert^{2} \leqslant 4m^{2} - 4m^{2} = 0$，故 $\eta\_{1} = \eta\_{2}$。在一般 Banach 空间中没有平行四边形恒等式，极小化序列未必是 Cauchy 列，投影可能不存在或不唯一——这正是 §12.1 的论证依赖 Hilbert 结构的原因。
7. 取 $E\_{1} = \mathrm{span}\lbrace \sin x \rbrace$，则 $E\_{1}^{\perp}$ 中的函数是 $\sin x$ 的正交补，即不含一阶正弦模态的函数；Rayleigh 商在其中取极小值 $4.00$，在 $\sqrt{2 / \pi} \sin 2x$ 处达到。一般地，对任意一维 $E\_{1} = \mathrm{span}\lbrace v \rbrace$，取 $u = c\_{1} \sin x + c\_{2} \sin 2x$ 满足 $\int\_{0}^{\pi} u v\, dx = 0$（两个未知数、一个方程，必有非零解），则 $R(u) = (|c\_{1}|^{2} + 4.00 |c\_{2}|^{2}) / (|c\_{1}|^{2} + |c\_{2}|^{2}) \leqslant 4.00$，故 $\mu(E\_{1}) \leqslant 4.00$；最大值 $4.00$ 在 $E\_{1} = \mathrm{span}\lbrace \sin x \rbrace$ 处达到。
8. 有限维 Courant-Fischer：$\lambda\_{k}^{\downarrow} = \max\_{\dim E = k - 1} \min\_{w \perp E, w \ne 0} R(w)$（第 $k$ 大特征值），$k = 1$ 时退化为 $\max\_{w \ne 0} R(w)$。第一主成分方向是使方差 $w^{T} \Sigma w$（在 $\lVert w \rVert = 1$ 下）最大的方向，即最大特征值的特征向量；后续主成分逐次加正交约束，与 §12.2 逐个求谱的步骤逐字对应。联系 M5：组合的协方差矩阵 $\Sigma$ 的谱分解决定了风险的"模态"结构——大特征值方向是组合方差的主要来源，最优组合的求解（均值-方差问题）本质上是在 $\Sigma$ 的特征基下对角化，与 §12.3 的能量对角化是同一思想。

## 参考文献

[1] 张恭庆. 变分学讲义. 北京: 高等教育出版社, 2011. ISBN 978-7-04-031958-3.（第十二讲，pp. 171–186）

[2] Øksendal, B. Stochastic Differential Equations: An Introduction with Applications. 5th edition. Berlin: Springer, 1998.（第 2 章、§3.1、第 4 章、§8.1、§8.2）

[3] Nualart, D. The Malliavin Calculus and Related Topics. 2nd edition. Berlin: Springer, 2006.（§1.1、§1.3；Ornstein-Uhlenbeck 算子见第 1 章）
