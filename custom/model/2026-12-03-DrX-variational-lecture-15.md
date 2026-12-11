# DrX-张恭庆《变分学讲义》第十五讲：山路定理及其推广与应用

**DrX Quantitative Research** · 2026年12月03日

[第十四讲](2026-11-26-DrX-variational-lecture-14.html) · [第十六讲](2026-12-03-DrX-variational-lecture-16.html)

[第十四讲](2026-11-26-DrX-variational-lecture-14.html)把临界点理论的入口打开了：对偶作用原理处理不定泛函的周期解，Ekeland 变分原理给出只用度量拓扑的近似极小点，Palais-Smale 条件（$\mathrm{PS}\_{c}$）把近似极小点收敛成真极小点，Nehari 技巧把求临界点化为求条件极值。本讲沿着这条线继续深入：当极小值根本不存在、连 Nehari 流形也不好用时，如何直接找鞍点型临界点？答案是极小极大方法：先在所有"道路"上取极大，再在道路中取极小，得到的极小极大值就是临界值。本讲按张恭庆《变分学讲义》第十五讲（[1]，pp. 219–234）逐节展开：§15.1 讲山路定理（定理 15.1），用 Ekeland 变分原理证明，再讲 PS 条件不可少的 Brezis-Nirenberg 反例、环绕的定义与三个例子、环绕定理（定理 15.2）；§15.2 讲三个应用——非线性振动的非平凡周期解（例 15.4、例 15.5）与半线性椭圆方程的非平凡弱解（例 15.6）。最后一节是两本英文书的对应物：Øksendal 的 HJB 方程与最优停时中的极小极大结构，Nualart 的 Malliavin-Sobolev 空间与分部积分公式。原书本讲没有习题节，文末自测题全部自编。

## 一、山路几何：从盆地到极小极大值

### 1.1 盆地的故事与三个量

一个几何上非常直观的例子提供了研究鞍点型临界点的基本思想 [1，§15.1]：在一个四面环山的盆地，从山外地面上一点 $p\_{1}$ 出发要想进入盆地中的一点 $p\_{0}$，人们希望走的山路是这样一条连接 $p\_{0}$ 与 $p\_{1}$ 的道路，其最高点不高于任何邻近道路的最高点。这条山路上的最高点就可能是一个鞍点——既非极大也非极小的临界点（见原书图 15.1，等高线地形图，鞍点处等高线呈交叉状）。

![图 15.1](fig-15.1.png)

**图 15.1。** 等高线地形图：盆地内一点 $p\_{0}$ 与盆地外一点 $p\_{1}$，实线道路与虚线道路 $l$ 均连接两点，鞍点处等高线呈交叉状。

用数学语言描述如下：设空间 $X = \mathbb{R}^{n}$，$\Omega \subset X$ 是一个开集，有两点 $p\_{0} \in \Omega$ 和 $p\_{1} \notin \bar{\Omega}$。假设有一个函数 $f \in C^{1}(X, \mathbb{R}^{1})$ 满足 [1，§15.1，式 (15.1)]：

$$
\alpha = \inf\_{x \in \partial\Omega} f(x) > \max \lbrace f(p\_{0}), f(p\_{1}) \rbrace.
$$

令 $\Gamma$ 为连接这两点的所有路径组成的集合 [1，§15.1，式 (15.2)]：

$$
\Gamma = \lbrace l \in C(\lbrack 0, 1 \rbrack, X) \mid l(i) = p\_{i}, i = 0, 1 \rbrace.
$$

再令 $c$ 为极小极大值 [1，§15.1，式 (15.3)]：

$$
c = \inf\_{l \in \Gamma} \sup\_{t \in \lbrack 0, 1 \rbrack} f \circ l(t).
$$

我们想说明 $c$ 是 $f$ 的一个临界值，即存在 $x\_{0} \in X$，使得 $f'(x\_{0}) = 0$ 以及 $f(x\_{0}) = c$。这个定义的直观含义值得拆开：对每一条道路 $l$，$\sup\_{t} f \circ l(t)$ 是这条路的"最高点"；再在所有道路中取下确界，就是"所有道路中最高点最低的那一条"的最高点——最优的山路。条件 (15.1) 说盆地边缘 $\partial\Omega$ 上的函数值 $\alpha$ 严格高于两端点的值：任何从 $p\_{0}$ 到 $p\_{1}$ 的道路都必须穿出 $\Omega$，从而必须爬上至少 $\alpha$ 的高度，于是 $c \geqslant \alpha > \max \lbrace f(p\_{0}), f(p\_{1}) \rbrace$。这个不等式是全部论证的几何核心：它保证极小极大值 $c$ 严格高于端点，从而取到最高点的时刻不在端点——见下节证明中 $M(l) \subset (0, 1)$ 的论证。

### 1.2 一个算得出来的例子：双阱

在进入抽象证明之前，先在一个一维例子上把三个量都算出来。取 $f(x) = (x^{2} - 1)^{2}$，$x \in \mathbb{R}^{1}$，$p\_{0} = -1.00$，$p\_{1} = 1.00$，$\Omega = (-0.50, 0.50)$。则 $f(p\_{0}) = f(p\_{1}) = 0.00$，$\partial\Omega = \lbrace -0.50, 0.50 \rbrace$，$f(\pm 0.50) = (0.25 - 1.00)^{2} = 0.56$，故 $\alpha = 0.56 > 0.00 = \max \lbrace f(p\_{0}), f(p\_{1}) \rbrace$，条件 (15.1) 成立。任何从 $-1.00$ 到 $1.00$ 的道路都经过 $0.00$，而 $f(0.00) = 1.00$，故每条路的最高点都不低于 $1.00$；直线段这条路的最高点恰为 $1.00$，于是极小极大值 $c = 1.00$。而 $f'(x) = 4x^{3} - 4x$，$f'(0.00) = 0.00$，$f(0.00) = 1.00 = c$：$c$ 确实是临界值，临界点 $x\_{0} = 0.00$ 是 $f$ 的局部极大点。注意在一维情形"鞍点"退化为局部极大点；真正的鞍点至少需要二维，例如 $f(x, y) = x^{2} - y^{2}$，原点是鞍点，沿 $x$ 轴方向看是极小，沿 $y$ 轴方向看是极大——这正是"既非极大也非极小"的含义。

### 1.3 几何直观不等于定理

原书明确提醒：几何直观并不等于一个确切的定理 [1，§15.1]。为了使结论成立，还需要对 $f$ 添加假设——Palais-Smale 条件 $\mathrm{PS}\_{c}$。为什么？极小极大值 $c$ 是对道路取下确界定义的，下确界未必被某条道路取到；即使取到，最高点也未必是临界点。§15.1 的 Brezis-Nirenberg 反例（见第三节）将说明：几何结构完好、$\mathrm{PS}\_{c}$ 不成立时，结论可以彻底失败。山路定理的陈述是 [1，§15.1，定理 15.1]：设 $X$ 是一个 Banach 空间，$f \in C^{1}(X, \mathbb{R}^{1})$；又设 $\Omega \subset X$ 是一个开集，给定两点 $p\_{0} \in \Omega$，$p\_{1} \notin \bar{\Omega}$，满足 (15.1)，按 (15.2) 与 (15.3) 定义 $c$。如果 $f$ 还满足 $\mathrm{PS}\_{c}$，那么 $c \geqslant \alpha$ 是 $f$ 的一个临界值。

## 二、定理 15.1 的证明：Ekeland 原理的第二次出场

### 2.1 把道路空间变成完备度量空间

证明的第一步是换一个空间看问题 [1，§15.1]：在道路集合 $\Gamma$ 上引入度量

$$
d(l\_{1}, l\_{2}) = \max\_{t \in \lbrack 0, 1 \rbrack} \|l\_{1}(t) - l\_{2}(t)\|.
$$

使 $(\Gamma, d)$ 成为一个完备度量空间。令 $I(l) = \max\_{t \in \lbrack 0, 1 \rbrack} f \circ l(t)$，则 $c = \inf\_{l \in \Gamma} I(l)$：极小极大值 $c$ 变成了泛函 $I$ 在度量空间 $\Gamma$ 上的下确界。由假设 (15.1)，$I(l) \geqslant \alpha$，并且 $I$ 满足局部 Lipschitz 条件：

$$
|I(l\_{1}) - I(l\_{2})| \leqslant \max\_{t \in \lbrack 0, 1 \rbrack} |f \circ l\_{1}(t) - f \circ l\_{2}(t)|.
$$

$$
|I(l\_{1}) - I(l\_{2})| \leqslant \max\_{t, \theta \in \lbrack 0, 1 \rbrack} \|f'(\theta l\_{1}(t) + (1 - \theta) l\_{2}(t))\| \|l\_{1}(t) - l\_{2}(t)\|.
$$

$$
|I(l\_{1}) - I(l\_{2})| \leqslant Cd(l\_{1}, l\_{2}).
$$

其中 $C$ 是依赖于 $f'$，$l\_{1}, l\_{2}$ 的常数。第一步不等式用的是"最大值之差不超过差的最大值"；第二步是中值定理：$f \circ l\_{1}(t) - f \circ l\_{2}(t)$ 等于 $f'$ 在连接 $l\_{1}(t)$ 与 $l\_{2}(t)$ 的线段上某点处作用在差向量上的值。这个估计的要点是：$I$ 虽然只定义在道路空间上、本身不可微，但它是局部 Lipschitz 的，从而 Ekeland 变分原理（[第十四讲](2026-11-26-DrX-variational-lecture-14.html)定理 14.2）对它适用——Ekeland 原理只要求下半连续与下方有界，不要求可微。应用 Ekeland 变分原理于 $I$，可以得到一列 $\lbrace l\_{n} \rbrace \subset \Gamma$ 满足 [1，§15.1，式 (15.4)、(15.5)]：

$$
c \leqslant I(l\_{n}) \lt c + \frac{1}{n}.
$$

$$
I(l) > I(l\_{n}) - \frac{1}{n} d(l, l\_{n}), \quad l \ne l\_{n}, \quad n = 1, 2, \cdots.
$$

这正是第十四讲推论 14.4 的结构：Ekeland 原理负责"生产"近似极小点列，$\mathrm{PS}\_{c}$ 负责把序列收敛成真临界点。只不过这里的生产对象不是 $X$ 中的点，而是道路 $l\_{n}$；收敛步骤也比推论 14.4 曲折得多，因为 $I$ 不可微，不能直接对 $l\_{n}$ 求导得到 $\|I'(l\_{n})\| \leqslant 1 / n$——下面两小节就是把 (15.5) 翻译成 $f$ 的导数估计的全部工作。

### 2.2 最高点集与从 (15.5) 到 (15.6)

令 $M(l) = \lbrace t \in \lbrack 0, 1 \rbrack \mid f \circ l(t) = I(l) \rbrace$，即道路 $l$ 上达到最高点的时刻集合 [1，§15.1]。显然 $M(l)$ 是非空紧集，并且 $M(l) \subset (0, 1)$：这是因为若 $t\_{0} \in M(l) \cap \lbrace 0, 1 \rbrace$，则一方面 $f \circ l(t\_{0}) = \max\_{t} f \circ l(t) \geqslant \inf\_{\partial\Omega} f = \alpha$（任何道路都必须穿出 $\Omega$，穿出点在 $\partial\Omega$ 上，函数值不低于 $\alpha$），另一方面 $f \circ l(t\_{0}) \leqslant \max \lbrace f(p\_{0}), f(p\_{1}) \rbrace < \alpha$（端点时刻的函数值就是端点值），矛盾。这个论证把条件 (15.1) 用到了极致：它保证最高点一定在道路内部取到，从而可以在最高点处沿任意方向扰动道路而不触动端点——下文的变分方向 $h \in \Gamma\_{0}$（端点为零的道路）正是为此准备的。

记 $\Gamma\_{0} = \lbrace \psi \in C(\lbrack 0, 1 \rbrack, X) \mid \psi(i) = \theta, i = 0, 1 \rbrace$，它是 $C(\lbrack 0, 1 \rbrack, X)$ 的一个线性闭子空间，有模 $\|\psi\|\_{\Gamma\_{0}} = \max\_{t \in \lbrack 0, 1 \rbrack} \|\psi(t)\|$。由 (15.5)，对一切 $h \in \Gamma\_{0}$，$\|h\|\_{\Gamma\_{0}} = 1$，一切 $\lambda\_{j} \downarrow 0$，一切 $\xi\_{j} \in M(l\_{n} + \lambda\_{j} h)$，有

$$
\lambda\_{j}^{-1} \lbrack f \circ (l\_{n} + \lambda\_{j} h)(\xi\_{j}) - f \circ l\_{n}(\xi\_{j}) \rbrack \geqslant -\frac{1}{n}.
$$

（转写稿注：原文此处作"由 (15.4)"，按推导应为 (15.5)——下式所用的不等式来自 Ekeland 结论 (15.5)，(15.4) 只给出 $I(l\_{n})$ 的上界。）这个不等式的推导值得展开：因为 $\xi\_{j} \in M(l\_{n} + \lambda\_{j} h)$，故 $f \circ (l\_{n} + \lambda\_{j} h)(\xi\_{j}) = I(l\_{n} + \lambda\_{j} h)$；而 $I(l\_{n}) \geqslant f \circ l\_{n}(\xi\_{j})$。代入 (15.5)（取 $l = l\_{n} + \lambda\_{j} h$）即得。由于 $\lbrace \xi\_{j} \rbrace \subset \lbrack 0, 1 \rbrack$，故存在子列收敛于 $\eta\_{n}$（依赖于 $l\_{n}$，$\lambda\_{j}$ 与 $h$），取极限后有 [1，§15.1，式 (15.6)]：

$$
df(l\_{n}(\eta\_{n}), h(\eta\_{n})) \geqslant -\frac{1}{n}.
$$

这一步的微妙之处在于：$\eta\_{n}$ 依赖于方向 $h$。对每个方向 $h$，我们只得到"在某个（依赖于 $h$ 的）最高点处，沿 $h$ 的方向导数不小于 $-1 / n$"。要拼成一个 $\mathrm{PS}\_{c}$ 序列，需要一个与 $h$ 无关的点 $x\_{n} = l\_{n}(\eta\_{n}^{\ast})$，使得对一切单位方向 $\varphi$ 都有方向导数下界 [1，§15.1，式 (15.7)]：

$$
df(l\_{n}(\eta\_{n}^{\ast}), \varphi) \geqslant -\frac{1}{n}, \quad \forall \varphi \in X, \|\varphi\| = 1.
$$

### 2.3 单位分解：把逐点的方向粘成一致的方向

(15.7) 的证明是全讲技术上最精彩的一段，用反证法加单位分解 [1，§15.1]。如不存在 $\eta\_{n}^{\ast}$ 使 (15.7) 成立，则对一切 $\eta \in M(l\_{n})$，存在 $v\_{\eta} \in X$，$\|v\_{\eta}\| = 1$，满足 $df(l\_{n}(\eta), v\_{\eta}) < -1 / n$；由连续性，便有 $\eta$ 的一个邻域 $O\_{\eta} \subset (0, 1)$ 使得 $df(l\_{n}(\xi), v\_{\eta}) < -1 / n$，对一切 $\xi \in O\_{\eta}$。注意到 $M(l\_{n})$ 是紧的，它存在有限覆盖 $M(l\_{n}) \subset \bigcup\_{i=1}^{m} O\_{\eta\_{i}}$，对应着 $v\_{\eta\_{i}}$，$\|v\_{\eta\_{i}}\| = 1$，满足 [1，§15.1，式 (15.8)]：

$$
df(l\_{n}(\xi), v\_{\eta\_{i}}) \lt -\frac{1}{n}, \quad \forall \xi \in O\_{\eta\_{i}}, \quad i = 1, \cdots, m.
$$

现在的问题是：每个 $\eta$ 附近都有一个"下降方向" $v\_{\eta}$，但这些方向随 $\eta$ 而变，不能直接拼成一个整体的方向 $h \in \Gamma\_{0}$。单位分解就是干这个的：构造 $\lbrace O\_{\eta\_{i}} \rbrace$ 的一个单位分解 $0 \leqslant \rho\_{i} \leqslant 1$，$\mathrm{supp}\, \rho\_{i} \subset O\_{\eta\_{i}}$，$\sum\_{i=1}^{m} \rho\_{i}(\xi) = 1$（$\xi \in M(l\_{n})$），令 $v = v(\xi) = \sum\_{i=1}^{m} \rho\_{i}(\xi) v\_{\eta\_{i}}$。因为 $M(l\_{n}) \subset (0, 1)$，所以 $v \in \Gamma\_{0}$（在端点附近 $\rho\_{i} = 0$，故 $v$ 在端点为零），$\|v\| \leqslant 1$。由 $df$ 关于方向的线性性与 (15.8)，$df(l\_{n}(\xi), v(\xi)) < -1 / n$ 对一切 $\xi \in M(l\_{n})$ 成立。原书进一步断言可以选取有限覆盖与 $\xi^{\ast} \in M(l\_{n})$ 使得 $\|v\|\_{\Gamma\_{0}} = 1$（在 $\xi^{\ast}$ 处只有一个 $\rho\_{i}$ 非零，从而 $\|v(\xi^{\ast})\| = 1$），于是 $h = v$ 是 $\Gamma\_{0}$ 中的单位方向，与 (15.6) 矛盾，定理证毕。

此处要诚实指出原书论证的一个简略处：$\|v\|\_{\Gamma\_{0}} = 1$ 的断言依赖于"存在 $\xi^{\ast} \in M(l\_{n})$ 只属于一个 $O\_{\eta\_{i}}$"——对任意有限覆盖这未必成立，需要把覆盖取得足够细（或取极小子覆盖）才能保证。原书一句话带过，读者补全时可用 Lebesgue 数把每个 $O\_{\eta}$ 缩小，使得覆盖的每个点至多属于有限个、且至少有一点只属于一个——这是一个标准的拓扑修补，不影响结论。如 (15.7) 成立，则令 $x\_{n} = l\_{n}(\eta\_{n}^{\ast})$，即得 $c \leqslant f(x\_{n}) < c + 1 / n$ 与 $\sup\_{\|\varphi\|=1} |df(x\_{n}, \varphi)| \leqslant 1 / n$（对 $\varphi$ 与 $-\varphi$ 各用一次 (15.7) 即得绝对值估计）。由 $\mathrm{PS}\_{c}$，$\lbrace x\_{n} \rbrace$ 有收敛子列 $x\_{n\_{j}} \to x^{\ast}$，即得 $f'(x^{\ast}) = 0$。至此，Ekeland 原理生产的道路序列，经由 (15.6)、(15.7) 两步翻译，变成了 $f$ 的一个 $\mathrm{PS}\_{c}$ 序列，再由 $\mathrm{PS}\_{c}$ 收敛成临界点——与第十四讲推论 14.4 的"生产—收敛"两步结构完全一致，只是生产对象从点换成了道路。

## 三、PS 条件不可少：Brezis-Nirenberg 反例

### 3.1 几何完好，结论却失败

在以上定理中 Palais-Smale 条件起着关键的作用。若其不成立，则有下述 Brezis-Nirenberg 反例 [1，§15.1，注 15.2]。在 $\mathbb{R}^{2}$ 上考察函数

$$
f(x, y) = x^{2} + (1 - x)^{3} y^{2}.
$$

令 $\alpha = \inf\_{x^{2}+y^{2}=1/4} f(x, y) > 0$，它确有一个盆地：$\Omega$ 为子水平集 $\lbrace f \leqslant \alpha \rbrace$ 中含 $(0, 0)$ 的连通分支，而且 $f(0, 0) = 0.00$，$f(4, 1) = -11.00$，但直接验证 $f$ 只有一个临界点 $(0, 0)$。（转写稿注：原文此处把 $\Omega$ 写作整个子水平集 $\lbrace (x, y) \in \mathbb{R}^{2} \mid f(x, y) \leqslant \alpha \rbrace$；按字面定义，$f(4, 1) = -11.00 \leqslant \alpha$，故 $(4, 1)$ 也在其中，与山路几何所要求的 $p\_{1} \notin \bar{\Omega}$ 不合——$\lbrace f \leqslant \alpha \rbrace$ 在 $x = 1$ 附近断开，含 $(0, 0)$ 的分支有界，含 $(4, 1)$ 的分支在 $x > 1$ 一侧；此处 $\Omega$ 应理解为前者。）

先验证"只有一个临界点"：$f\_{x} = 2x - 3(1 - x)^{2} y^{2}$，$f\_{y} = 2(1 - x)^{3} y$。由 $f\_{y} = 0$ 得 $y = 0$ 或 $x = 1.00$；若 $x = 1.00$，则 $f\_{x} = 2.00 \ne 0$；若 $y = 0$，则 $f\_{x} = 2x = 0$ 得 $x = 0$。故唯一临界点是 $(0, 0)$，临界值 $0.00$。再验证 $\alpha > 0$：在圆 $x^{2} + y^{2} = 1 / 4$ 上，$x \in \lbrack -0.50, 0.50 \rbrack$，故 $(1 - x)^{3} > 0$，$f \geqslant 0$；$f = 0$ 要求 $x = 0$ 且 $y = 0$，圆上没有这样的点；由紧性，下确界在圆上取到且大于 $0.00$。数值上 $\alpha \approx 0.14$，在 $x \approx 0.25$ 附近取到（$f(0.25, \pm\sqrt{0.19}) \approx 0.14$）。

### 3.2 山口在无穷远处：PS 序列如何逃逸

几何结构是完好的：取 $p\_{0} = (0, 0) \in \Omega$，$p\_{1} = (4, 1) \notin \bar{\Omega}$，$\max \lbrace f(p\_{0}), f(p\_{1}) \rbrace = 0.00 < \alpha \approx 0.14$，条件 (15.1) 成立。极小极大值 $c = \inf\_{l \in \Gamma} \sup f \circ l$ 是多少？任何从 $(0, 0)$ 到 $(4, 1)$ 的道路都必须穿过直线 $x = 1.00$，而在 $x = 1.00$ 处 $f = 1.00$ 与 $y$ 无关，故每条路的最高点都不低于 $1.00$，即 $c \geqslant 1.00$。另一方面，道路可以贴着 $x = 1$ 的"墙"走：在 $x$ 接近 $1.00$ 时把 $|y|$ 取得很大——当 $x \to 1.00$，$y^{2} = (x^{2} - t) / (x - 1)^{3}$ 型的等高线向无穷远延伸——从而使最高点任意接近 $1.00$。于是 $c = 1.00$，但没有任何一条道路真正取到它：山口在无穷远处。

$\mathrm{PS}\_{1}$ 的失败可以显式写出来。取序列 $x\_{n} \to 1.00$，$y\_{n}$ 满足 $(1 - x\_{n})^{2} y\_{n}^{2} \to 2 / 3$，例如 $y\_{n} = \sqrt{2 / 3} / |1 - x\_{n}|$。则 $|y\_{n}| \to +\infty$，而

$$
f(x\_{n}, y\_{n}) = x\_{n}^{2} + (1 - x\_{n}) (1 - x\_{n})^{2} y\_{n}^{2} \to 1.00 + 0.00 \times \frac{2}{3} = 1.00.
$$

$$
f\_{x}(x\_{n}, y\_{n}) = 2x\_{n} - 3(1 - x\_{n})^{2} y\_{n}^{2} \to 2.00 - 3.00 \times \frac{2}{3} = 0.00.
$$

$$
|f\_{y}(x\_{n}, y\_{n})| = 2|1 - x\_{n}|^{3} |y\_{n}| = 2(1 - x\_{n})^{2} \sqrt{\frac{2}{3}} \to 0.00.
$$

于是 $\lbrace (x\_{n}, y\_{n}) \rbrace$ 是 $\mathrm{PS}\_{1}$ 序列：$f \to 1.00 = c$，$\|\nabla f\| \to 0.00$，但它跑向无穷远，没有任何收敛子列。Ekeland 原理照样生产出这样的序列（它只保证导数趋于零），收敛的责任全在 $\mathrm{PS}\_{c}$ 身上；$\mathrm{PS}\_{c}$ 一失效，极小极大值 $c = 1.00$ 就只是一个"在无穷远处取到的山口"，不对应任何临界点。这个反例与第十四讲习题 6 的 $f(x) = e^{x}$ 是同一条教训的一维与二维版本：没有紧性，近似临界点可以逃逸到无穷远。

## 四、环绕：比山路更一般的拓扑结构

### 4.1 定义 15.1：拓扑的相交性质

山路定理中的几何结构是更一般的环绕（link）结构的特殊情形 [1，§15.1，定义 15.1]。设 $X$ 是一个 Banach 空间，$Q \subset X$ 是一个有边界 $\partial Q$ 的紧流形，$S \subset X$ 是一个闭子集。称 $\partial Q$ 与 $S$ 环绕，如果 (1) $\partial Q \cap S = \varnothing$；(2) 对任意连续的 $\varphi: Q \to X$ 满足 $\varphi|\_{\partial Q} = id|\_{\partial Q}$，都有 $\varphi(Q) \cap S \ne \varnothing$。环绕是两个集合在任意连续变化下的相交性质，因此是一种拓扑性质：条件 (2) 说，只要在边界上不动，$Q$ 的任何连续形变都甩不掉 $S$——$S$ 像一根穿过 $Q$ 的"线"，任你怎么揉 $Q$，线总在里面。山路定理就是取 $Q$ 为线段、$S = \partial\Omega$ 的情形（见下例）。

**例 15.1** 在山路定理中，$Q = \lbrace tx\_{0} + (1 - t)x\_{1} \mid t \in \lbrack 0, 1 \rbrack \rbrace$，$S = \partial\Omega$，而 $\partial Q = \lbrace x\_{0}, x\_{1} \rbrace$，则 $\partial Q$ 与 $S$ 环绕 [1，§15.1，例 15.1]。验证是介值定理的一句话：任何连续 $\varphi: Q \to X$ 在端点固定时，$\varphi(Q)$ 仍是连接 $x\_{0}$ 与 $x\_{1}$ 的连续曲线，必穿出 $\Omega$，从而与 $\partial\Omega = S$ 相交。

### 4.2 例 15.2 与 Brouwer 拓扑度

**例 15.2** 设 $X$ 是一个 Banach 空间，$X\_{1}$ 是它的一个有限维线性子空间，$X\_{2}$ 是它的补空间，即 $X = X\_{1} \oplus X\_{2}$。令 $S = X\_{2}$，$Q = B\_{R} \cap X\_{1}$，其中 $B\_{R}$ 是 $X$ 以 $\theta$ 为中心、$R > 0$ 为半径的闭球，于是 $\partial Q = \lbrace x \in X\_{1} \mid \|x\| = R \rbrace$（见原书图 15.2）[1，§15.1，例 15.2]。我们要证明 $S$ 与 $\partial Q$ 环绕。正如前面所说的，环绕是一个拓扑概念，我们不得不使用拓扑工具。一个比较简单的拓扑工具是 Brouwer 拓扑度。

![图 15.2](fig-15.2.png)

**图 15.2。** 环绕之例 15.2 的示意图：椭圆表示球面 $\partial Q$，竖直线为 $X\_{2} = S$，斜直线为 $X\_{1}$，$Q$ 为椭圆内区域。

在 $\mathbb{R}^{n}$ 上给定一个到自身的连续映射 $f$，给定一个有界开集 $\Omega \subset \mathbb{R}^{n}$，再给定一点 $p \notin f(\partial\Omega)$。Brouwer 拓扑度 $\mathrm{deg}(f, \Omega, p)$ 是依赖于这三个变元 $(f, \Omega, p)$ 的取整数值的函数。它具有如下重要性质 [1，§15.1]：1.（Kronecker 存在性）若 $p \notin f(\partial\Omega)$，且 $\mathrm{deg}(f, \Omega, p) \ne 0$，则 $f^{-1}(p) \cap \Omega \ne \varnothing$。2.（同伦不变性）若 $F \in C(\lbrack 0, 1 \rbrack \times \bar{\Omega}, \mathbb{R}^{n})$，$p \notin F(\lbrack 0, 1 \rbrack \times \partial\Omega)$，则 $\mathrm{deg}(F(t, \cdot), \Omega, p) = \mathrm{const}$。3.（区域可加性）设 $\Omega\_{1}, \Omega\_{2} \subset \Omega$ 都是有界开集，$\Omega\_{1} \cap \Omega\_{2} = \varnothing$，$p \notin f(\bar{\Omega} \backslash (\Omega\_{1} \cup \Omega\_{2}))$，则 $\mathrm{deg}(f, \Omega, p) = \mathrm{deg}(f, \Omega\_{1}, p) + \mathrm{deg}(f, \Omega\_{2}, p)$。4.（规范性）$\mathrm{deg}(id, \Omega, p) = 1$，当 $p \in \Omega$；$\mathrm{deg}(id, \Omega, p) = 0$，当 $p \notin \Omega$。（转写稿注：原文此处未注明 $f = id$，径直写 $\mathrm{deg}(f, \Omega, p)$ 的取值；规范性只对恒同映射成立，对一般的 $f$ 不成立。）5.（零点的代数和）如果再设 $f \in C^{1}(\Omega, \mathbb{R}^{n})$，以及 $p \notin f(\partial\Omega)$ 是 $f$ 的一个正则值，即 $\det(\partial\_{x\_{i}} f\_{j}(x)) \ne 0$，对一切 $x \in f^{-1}(p)$，则

$$
\mathrm{deg}(f, \Omega, p) = \sum\_{x\_{k} \in f^{-1}(p) \cap \Omega} \mathrm{sgn}\, \det(\partial\_{x\_{i}} f\_{j}(x\_{k})).
$$

直观上，拓扑度是"$f(x) = p$ 在 $\Omega$ 内解的个数（按 Jacobi 行列式的符号计数）"：性质 1 说度非零则解存在；性质 2 说度在同伦下不变——这是全部应用的杠杆；性质 5 说在正则值处度可以逐点算出来。回到例 15.2 的证明 [1，§15.1]：显然有 $S \cap \partial Q = \varnothing$，只要再证明对一切 $\varphi \in C(Q, X)$，满足 $\varphi|\_{\partial Q} = id|\_{\partial Q}$，都有 $\varphi(Q) \cap S \ne \varnothing$。这等价于存在 $x\_{0} \in Q$ 使得 $P \circ \varphi(x\_{0}) = \theta$，其中 $P: X \to X\_{1}$ 是一个投影算子（$\varphi(x\_{0}) \in X\_{2} = S$ 当且仅当它在 $X\_{1}$ 上的投影为零）。为此定义 $F(t, x) = tP \circ \varphi(x) + (1 - t)x$：在 $\partial Q$ 上 $\varphi(x) = x$，故 $F(t, x) = x$，$\theta \notin F(t, \partial Q) = \partial Q$；由同伦不变性与规范性，$\mathrm{deg}(P \circ \varphi, Q, \theta) = \mathrm{deg}(id, Q, \theta) = 1.00$；再利用 Kronecker 存在性就有 $x\_{0} \in Q$ 使得 $P \circ \varphi(x\_{0}) = \theta$。即得 $S$ 与 $\partial Q$ 环绕。

### 4.3 例 15.3：球面与半球

**例 15.3** 设 $X$ 是一个 Banach 空间，$X\_{1}$ 是它的一个有限维线性子空间，$X\_{2}$ 是它的补空间，即 $X = X\_{1} \oplus X\_{2}$。又设 $e \in X\_{2}$，$\|e\| = 1$，$R > \rho > 0$。令 $S = X\_{2} \cap \partial B\_{\rho}(\theta)$，$Q = \lbrace x\_{1} + te \mid (x\_{1}, t) \in X\_{1} \times \mathbb{R}^{1}\_{+}, \|x\_{1}\|^{2} + t^{2} \leqslant R^{2} \rbrace$，从而 $\partial Q = (B\_{R}(\theta) \cap X\_{1}) \cup (\partial B\_{R}(\theta) \cap (X\_{1} \oplus \mathbb{R}^{1} e))^{+}$（见原书图 15.3）[1，§15.1，例 15.3]。这里 $Q$ 是一个"半球体"：底面是 $X\_{1}$ 中的球 $B\_{R}(\theta) \cap X\_{1}$，顶面是半球面；$S$ 是 $X\_{2}$ 中半径为 $\rho$ 的球面（在图 15.3 中画成椭圆）。要证 $S$ 与 $\partial Q$ 环绕：显然还是有 $S \cap \partial Q = \varnothing$，只要再证明对于满足 $\varphi|\_{\partial Q} = id|\_{\partial Q}$ 的任意 $\varphi \in C(Q, X)$ 都存在 $x\_{0} \in Q$，使得 $P \circ \varphi(x\_{0}) = \theta$，$\|\varphi(x\_{0})\| = \rho$。为此作形变

$$
F(t, x\_{1} + se) = \lbrack (1 - t)x\_{1} + tP \circ \varphi(x\_{1} + se) \rbrack + \lbrack (1 - t)s + t\|(I - P) \circ \varphi(x\_{1} + se)\| - \rho \rbrack e.
$$

则 $F(1, x\_{1} + se) = P \circ \varphi(x\_{1} + se) + \lbrack \|(I - P) \circ \varphi(x\_{1} + se)\| - \rho \rbrack e$，$F(0, x\_{1} + se) = x\_{1} + (s - \rho)e$；并且当 $x\_{1} + se \in \partial Q$ 时，$F(t, x\_{1} + se) = x\_{1} + (s - \rho)e \ne \theta$。由同伦不变性，$\mathrm{deg}(F(1, \cdot), Q, \theta) = \mathrm{deg}(F(0, \cdot), Q, \theta)$；后者可以通过性质 5（零点的代数和）求出来：$F(0, \cdot)^{-1}(\theta, 0) = (\theta, \rho)$，行列式为 $1.00$，即得 $\mathrm{deg}(F(1, \cdot), Q, \theta) = 1.00$。再由 Kronecker 存在性，可知 $F(1, x\_{1} + se) = (\theta, 0)$ 有解，即 $P \circ \varphi(x\_{0}) = \theta$ 且 $\|\varphi(x\_{0})\| = \rho$。我们证明了 $S$ 与 $\partial Q$ 环绕。这个例子是下一节例 15.5 的几何模板：$S$ 取在高频子空间 $X\_{2}$ 的球面上，$Q$ 取在低频子空间 $X\_{1}$ 加一个方向 $e$ 张成的半球体上，环绕结构把泛函在 $S$ 上的下界 $\beta$ 与在 $\partial Q$ 上的上界 $0.00$ 隔开。

![图 15.3](fig-15.3.png)

**图 15.3。** 环绕之例 15.3 的示意图：$X\_{1}$ 为竖直轴、$X\_{2}$ 为水平轴，椭圆为 $S$，半圆区域为 $Q$，$\partial Q$ 为其边界。

## 五、环绕定理（定理 15.2）

用与证明山路定理同样的步骤可以证明以下定理 [1，§15.1，定理 15.2]：设 $X$ 是一个 Banach 空间，$Q \subset X$ 是一个有边界 $\partial Q$ 的紧流形，$\partial Q$ 与一个闭子集 $S \subset X$ 环绕，$f \in C^{1}(X, \mathbb{R}^{1})$。若存在 $\alpha < \beta$ 使得

$$
\sup\_{x \in \partial Q} f(x) \leqslant \alpha \lt \beta \leqslant \inf\_{x \in S} f(x).
$$

令 $\Gamma = \lbrace \varphi \in C(Q, X) \mid \varphi|\_{\partial Q} = id|\_{\partial Q} \rbrace$，以及 $c = \inf\_{\varphi \in \Gamma} \max\_{\xi \in Q} f(\varphi(\xi))$。如果 $f$ 还满足 $\mathrm{PS}\_{c}$，那么 $c$（$\geqslant \beta$）是 $f$ 的一个临界值。

与定理 15.1 对照：道路 $l: \lbrack 0, 1 \rbrack \to X$ 换成了映射 $\varphi: Q \to X$，端点固定换成了边界固定，$\sup\_{t \in \lbrack 0, 1 \rbrack}$ 换成了 $\max\_{\xi \in Q}$；几何条件 (15.1) 换成了 (15.9)：$f$ 在 $\partial Q$ 上不超过 $\alpha$，在 $S$ 上不低于 $\beta$，而环绕保证任何 $\varphi$ 的像都碰到 $S$，故 $\max\_{Q} f \circ \varphi \geqslant \beta$，极小极大值 $c \geqslant \beta > \alpha$。证明的每一步——道路空间上的度量、$I$ 的 Lipschitz 性、Ekeland 原理、(15.6) 与 (15.7) 的翻译、$\mathrm{PS}\_{c}$ 的收敛——都照搬，$M(l)$ 换成 $M(\varphi) = \lbrace \xi \in Q \mid f(\varphi(\xi)) = I(\varphi) \rbrace$。山路定理是环绕定理在 $Q$ 为线段、$S = \partial\Omega$ 时的特例；反过来，环绕定理的适用面宽得多：下一节例 15.5 中，$\theta$ 不再是极小点、山路几何失效，正是环绕几何接手。

## 六、应用：周期解与偏微分方程

### 6.1 例 15.4：超线性振动的非平凡周期解

山路定理和环绕定理在变分问题中有许多应用，我们通过几个例子以窥见其一斑 [1，§15.2]。**例 15.4**：在实直线上给定一个以 $T > 0$ 为周期的连续函数 $a$，定义位势函数

$$
V(t, x) = -\frac{1}{2}|x|^{2} + \frac{a(t)}{p + 1}|x|^{p+1}.
$$

假设 $p > 1$，$a(t) \geqslant \alpha > 0$。求满足方程组 $\ddot{x} + V\_{x}(t, x) = 0$ 的非平凡 $T$-周期解 $x \in C^{2}(\lbrack 0, T \rbrack, \mathbb{R}^{N})$ [1，§15.2，式 (15.12)、(15.13)]。我们在空间 $H^{1}\_{\mathrm{per}}((0, T), \mathbb{R}^{N}) = \lbrace x \in H^{1}((0, T), \mathbb{R}^{N}) \mid x(0) = x(T) \rbrace$ 中定义泛函

$$
I(x) = \int\_{0}^{T} \left\lbrack \frac{1}{2}(|\dot{x}|^{2} + |x|^{2}) - \frac{a(t)}{p + 1}|x|^{p+1} \right\rbrack dt.
$$

(15.13) 是它的 Euler-Lagrange 方程。首先，$x = \theta$ 是 $I$ 的一个局部极小点，从而是 (15.13) 的一个平凡解：$I(\theta) = 0.00$；再由嵌入定理，$\|x\|\_{p+1} \leqslant C\|x\|$，其中 $\|x\| = (\int\_{0}^{T} \lbrack |\dot{u}|^{2} + |u|^{2} \rbrack dt)^{1/2}$，因为 $|a(t)| \leqslant M$，所以 $(p + 1)^{-1} \int\_{0}^{T} a(t)|x(t)|^{p+1} dt \leqslant MC^{p+1}\|x\|^{p+1}$。取定 $\varepsilon > 0$ 足够小，当 $x \in B\_{\varepsilon}(\theta) \backslash \lbrace \theta \rbrace$ 时，$I(x) = \frac{1}{2}\|x\|^{2} - (p + 1)^{-1} \int\_{0}^{T} a(t)|x(t)|^{p+1} dt \geqslant \frac{1}{4}\|x\|^{2}$：二次正项主导了 $p + 1 > 2$ 次的负项，$\theta$ 附近泛函为正，$\theta$ 是严格局部极小点。其次，取"盆地"外一低点 $e = \lambda\xi \sin \frac{2t\pi}{T}$，$\xi = (1, 1, \cdots, 1)$，$\lambda > 0$ 充分大，则

$$
I(e) = \lambda^{2} n\left(\frac{2\pi^{2}}{T} + \frac{T}{2}\right) - \lambda^{p+1} n^{\frac{p+1}{2}} \int\_{0}^{T} (p + 1)^{-1} a(t)\left|\sin \frac{2t\pi}{T}\right|^{p+1} dt \lt 0.00.
$$

验算第一项：$|\dot{e}|^{2}$ 积出 $\lambda^{2} n (2\pi / T)^{2} (T / 2) = \lambda^{2} n (2\pi^{2} / T)$，$|e|^{2}$ 积出 $\lambda^{2} n (T / 2)$；第二项是 $\lambda^{p+1}$ 阶，$p + 1 > 2$，故 $\lambda$ 充分大时 $I(e) < 0.00$。于是 $\theta$ 与 $e$ 之间具备山路几何：$I(\theta) = 0.00$，球面 $\partial B\_{\varepsilon}(\theta)$ 上 $I \geqslant \varepsilon^{2} / 4 > 0.00$，$I(e) < 0.00$；取 $\Gamma$ 为连接 $\theta$ 与 $e$ 的道路集，$c = \inf\_{l \in \Gamma} \sup\_{x \in l} I(x) \geqslant \varepsilon^{2} / 4$。（转写稿注：原文此处道路集的变元印作 $i$，应为 $l$；空间印作 $H^{1}\_{0}$，按泛函定义域应为 $H^{1}\_{\mathrm{per}}$。）

只剩验证 $\mathrm{PS}\_{c}$。设 $\lbrace x\_{n} \rbrace$ 是 PS 序列：$I(x\_{n}) \to c$，$\|I'(x\_{n})\| = \sup\_{\|\varphi\|=1} dI(x\_{n}, \varphi) \to 0.00$。由

$$
dI(x\_{n}, \varphi) = \int\_{0}^{T} \lbrack \dot{x}\_{n} \dot{\varphi} + x\_{n} \varphi - a(t)|x\_{n}|^{p-1}x\_{n} \varphi \rbrack dt \to 0.00, \quad \forall \varphi \in H^{1}\_{\mathrm{per}}((0, T), \mathbb{R}^{N}).
$$

在其中取 $\varphi = x\_{n}$，就有 $\int\_{0}^{T} \lbrack |\dot{x}\_{n}|^{2} + |x\_{n}|^{2} - a(t)|x\_{n}|^{p+1} \rbrack dt = o(\|x\_{n}\|)$；又有 $I(x\_{n}) \to c \ne 0.00$，即 $\int\_{0}^{T} \lbrack (|\dot{x}\_{n}|^{2} + |x\_{n}|^{2}) / 2 - a(t)|x\_{n}|^{p+1} / (p + 1) \rbrack dt \to c$。比较两式，消去非线性项，得到 $(\frac{1}{2} - \frac{1}{p + 1}) \int\_{0}^{T} (|\dot{x}\_{n}|^{2} + |x\_{n}|^{2}) dt = C\_{1} + o(\|x\_{n}\|)$：这是超线性问题 PS 验证的标准消元——$I(x\_{n})$ 与 $dI(x\_{n}, x\_{n})$ 的线性组合恰好消掉最高次项，系数 $\frac{1}{2} - \frac{1}{p + 1} > 0$（因 $p > 1.00$）保证 $\|x\_{n}\|$ 有界。从而存在子列 $x\_{n} \rightharpoonup x\_{0}$ 于 $H^{1}\_{\mathrm{per}}$；再由嵌入定理 $x\_{n} \to x\_{0}$ 于 $L^{\infty}$，以及 $x\_{n} - (-\frac{d^{2}}{dt^{2}} + 1)^{-1}(a(t)|x\_{n}|^{p-1}x\_{n}) \to 0$，可见 $x\_{n}$ 在 $H^{1}\_{\mathrm{per}}$ 中强收敛。于是山路定理的一切条件都验证了，问题有一个非平凡解 $x\_{0} \in H^{1}\_{\mathrm{per}}$；再由正则性，$x\_{0} \in C^{2}\_{\mathrm{per}}$。**注 15.3**（其一）：同样的证明适用于 $V(t, x) = -\bar{c} |x|^{2} / 2 + a(t)|x|^{p+1} / (p + 1)$ 的情形，其中 $c > 0$——系数 $1.00$ 换成任意正常数，估计逐字成立。（转写稿注：此处 $c$ 上方似有一横，照录为 $\bar{c}$，存疑；本注与下文 p. 233 的注同号，见 6.3 节末。）

### 6.2 例 15.5：θ 不再是极小点时，环绕接手

**例 15.5**：在例 15.4 中，将位势函数改为 $V(t, x) = \frac{c}{2}|x|^{2} + \frac{a(t)}{p + 1}|x|^{p+1}$，其中 $c > 0$，而 $p > 1$，$a(t) \geqslant \alpha > 0$，求 (15.13) 的非平凡 $T$-周期解 [1，§15.2，式 (15.12$'$)]。相应的泛函改为

$$
I(x) = \int\_{0}^{T} \left\lbrack \frac{1}{2}(|\dot{x}|^{2} - c|x|^{2}) - \frac{a(t)}{p + 1}|x|^{p+1} \right\rbrack dt.
$$

容易发现 $x = \theta$ 仍是一个临界点，但不再是极小点：二次项 $\frac{1}{2}(|\dot{x}|^{2} - c|x|^{2})$ 在低频方向上为负——$\theta$ 从"盆地底"变成了"鞍点"。山路几何失效，改用环绕几何。把方程 (15.13) 线性化，对应的是线性方程 $-\ddot{x}(t) = cx(t)$，连同周期边值条件；先转向特征值问题 $-\ddot{x}(t) = \lambda x(t)$，$x(0) = x(T)$，$\dot{x}(0) = \dot{x}(T)$ [1，§15.2，式 (15.18)]。按第十二讲，它有特征值 $\lambda\_{k} = (2k\pi / T)^{2}$，$k = 0, 1, 2, \cdots$，和特征函数 $\cos \frac{2k\pi t}{T} \otimes e$，$\sin \frac{2k\pi t}{T} \otimes f$。对于每个 $k \geqslant 1$，记 $E\_{k} = \mathrm{span} \lbrace \cos \frac{2k\pi t}{T} \otimes e, \sin \frac{2k\pi t}{T} \otimes f \mid e, f \in \mathbb{R}^{N} \rbrace$ 为 $H^{1}\_{\mathrm{per}}$ 的 $2N$ 维线性子空间，以及 $E\_{0} = \mathbb{R}^{N}$ 为其 $N$ 维线性子空间。把空间 $X = H^{1}\_{\mathrm{per}}((0, T), \mathbb{R}^{N})$ 作直和分解 $X = X\_{1} \oplus X\_{2}$，其中 $X\_{1} = \bigoplus\_{j=0}^{k} E\_{j}$，$k = \max \lbrace j \in \mathbb{N} \mid \lambda\_{j} \leqslant c \rbrace$ [1，§15.2，式 (15.19)]：$X\_{1}$ 是"低频部分"（特征值不超过 $c$ 的特征空间之和，有限维），$X\_{2}$ 是"高频部分"。

在子空间 $X\_{2}$ 上，$\int\_{0}^{T} |\dot{x}(t)|^{2} dt \geqslant \lambda\_{k+1} \int\_{0}^{T} |x(t)|^{2} dt$（高频函数的动能占优），所以

$$
I(x) \geqslant \frac{1}{2}\left(1 - \frac{c}{\lambda\_{k+1}}\right) \int\_{0}^{T} |\dot{x}(t)|^{2} dt - \frac{1}{p + 1} \int\_{0}^{T} a(t)|x(t)|^{p+1} dt.
$$

在例 15.4 中估计过 $\int\_{0}^{T} a(t)|x(t)|^{p+1} dt \leqslant MC^{p+1}\|x\|^{p+1} = o(\|x\|^{2})$（$x \to \theta$）。由于 $1 - c / \lambda\_{k+1} > 0$，所以存在 $\rho > 0$ 及 $\beta > 0$ 使得 $I(x) \geqslant \beta$，当 $x \in \partial B\_{\rho}(\theta) \cap X\_{2}$ [1，§15.2，式 (15.20)]。取 $S = \partial B\_{\rho}(\theta) \cap X\_{2}$。在 $X\_{1}$ 上我们总有

$$
I(x) \leqslant \int\_{0}^{T} \left\lbrack \frac{1}{2}(|\dot{x}|^{2} - c|x|^{2}) \right\rbrack dt \leqslant \int\_{0}^{T} \left\lbrack \frac{1}{2}(\lambda\_{k} - c)|x|^{2} \right\rbrack dt \leqslant 0.00.
$$

（用了 $\int |\dot{x}|^{2} \leqslant \lambda\_{k} \int |x|^{2}$（$x \in X\_{1}$）与 $\lambda\_{k} \leqslant c$。）现在取 $e = \cos \frac{2(k+1)\pi t}{T} \otimes e\_{1}$，其中 $e\_{1} = (1, 0, \cdots, 0) \in \mathbb{R}^{N}$；注意到在任意有限维模空间上所有的模都是等价的，在空间 $X\_{1} \oplus \mathbb{R}^{1} e$ 上，当 $\|x\| \to \infty$ 时，一致地有 $I(x) \leqslant (\lambda\_{k+1} - c) \int\_{0}^{T} |x|^{2} dt - \frac{\alpha}{p + 1} \int\_{0}^{T} |x|^{p+1} dt \to -\infty$。取 $Q$ 为 $X\_{1} \times \mathbb{R}^{1}\_{+}$ 中满足 $\|x\_{1}\|^{2} + t^{2} \leqslant R^{2}$ 的半球体（转写稿注：原文此处作"$=$"，应为"$\leqslant$"之误），当 $R > \rho > 0$ 足够大时，便有 $I|\_{\partial Q} \leqslant 0.00$ [1，§15.2，式 (15.21)]；并且利用例 15.3，还可见 $S$ 与 $\partial Q$ 环绕。于是定理 15.2 的几何条件 (15.9) 成立：$\sup\_{\partial Q} I \leqslant 0.00 < \beta \leqslant \inf\_{S} I$。

最后验证 $\mathrm{PS}\_{c}$。证明的步骤与例 15.4 是一样的（转写稿注：原文此处作"例 15.5"，应为"例 15.4"之误——本例即例 15.5），只是在验证 PS 序列的 $H^{1}\_{\mathrm{per}}$ 有界性时没有那么直接：设 $\lbrace x\_{j} \rbrace \subset H^{1}\_{\mathrm{per}}$ 满足 $I(x\_{j}) \to c$，$I'(x\_{j}) \to \theta$，则有 $\int\_{0}^{T} \lbrack |\dot{x}\_{j}(t)|^{2} - c|x\_{j}(t)|^{2} \rbrack dt = C\_{1} + o(\|x\_{j}\|)$，以及 $\int\_{0}^{T} a(t)|x\_{j}(t)|^{p+1} dt = C\_{2} + o(\|x\_{j}\|)$；由 Hölder 不等式，$\int\_{0}^{T} |x\_{j}(t)|^{2} dt \leqslant (\int\_{0}^{T} a(t)|x\_{j}(t)|^{p+1} dt)^{2 / (p+1)} (\int\_{0}^{T} a^{-2 / (p-1)}(t) dt)^{(p-1) / (p+1)}$；联合这三个不等式就得到 $\int\_{0}^{T} |\dot{x}\_{j}(t)|^{2} dt = C\_{3} + o(\|x\_{j}\|)$，从而 $\|x\_{j}\| \leqslant C\_{4}$。这里的 Hölder 插值是关键：$L^{2}$ 范数被 $L^{p+1}$ 范数与权函数 $a^{-2 / (p-1)}$ 的积分控制，而 $L^{p+1}$ 范数又被第二个等式控制在 $O(\|x\_{j}\|^{2 / (p+1)})$ 量级（指数 $2 / (p + 1) < 1$），从而 $\|x\_{j}\|^{2} = O(1) + o(\|x\_{j}\|)$，有界性得证。现在根据 (15.20)、(15.21) 和定理 15.2，我们证明了 $I$ 有临界值 $c \geqslant \beta > 0$，它对应着 (15.13) 的一个非平凡解。

### 6.3 例 15.6：半线性椭圆方程的非平凡弱解

类似的方法可以应用于偏微分方程 [1，§15.2]。**例 15.6**：设 $\Omega \subset \mathbb{R}^{n}$ 是一个有界区域，$1 < p < 2^{\ast} - 1$，$a \in C(\bar{\Omega})$，$a(x) \geqslant \alpha > 0$，对一切 $x \in \Omega$。求下列方程的弱解：$-\Delta u(x) = a(x)|u(x)|^{p-1}u(x)$ [1，§15.2，式 (15.22)]，其中 $u \in H^{1}\_{0}(\Omega)$。在空间 $H^{1}\_{0}(\Omega)$ 中定义泛函

$$
I(u) = \int\_{\Omega} \left\lbrack \frac{1}{2}|\nabla u(x)|^{2} - \frac{a(x)}{p + 1}|u(x)|^{p+1} \right\rbrack dx.
$$

(15.22) 是它的 Euler-Lagrange 方程。显然 $u = \theta$ 是它的一个平凡解，我们来寻求 $I$ 的非平凡临界点。利用 Poincaré 不等式，$I(u) \geqslant \int\_{\Omega} \frac{1}{2}|\nabla u(x)|^{2} dx - o(\|u\|^{2}) \geqslant \frac{1}{4} \int\_{\Omega} |\nabla u(x)|^{2} dx$（$\|u\| \to 0$），即当 $r > 0$ 充分小时，$I|\_{\partial B\_{r}(\theta)} \geqslant r^{2} / 4$。现在任意选取一个非零函数 $\varphi \in H^{1}\_{0}(\Omega)$，$I(t\varphi) = t^{2} \int\_{\Omega} \frac{1}{2}|\nabla \varphi(x)|^{2} dx - t^{p+1} \int\_{\Omega} \frac{a(x)}{p + 1}|\varphi(x)|^{p+1} dx \to -\infty$（$t \to +\infty$，因 $p + 1 > 2$）。取 $p\_{0} = \theta$，$p\_{1} = t\varphi$，$t$ 足够大时，就得到山路定理的几何结构：$\theta$ 是局部极小点，球面 $\partial B\_{r}(\theta)$ 上 $I \geqslant r^{2} / 4 > 0.00$，远处 $I(t\varphi) \to -\infty$。

剩下来就只要验证 $\mathrm{PS}\_{c}$ 了。设序列 $u\_{j}$ 满足 $I(u\_{j}) \to c$，$I'(u\_{j}) \to \theta$（$H^{1}\_{0}(\Omega)$），则

$$
\int\_{\Omega} \left\lbrack \frac{1}{2}|\nabla u\_{j}(x)|^{2} - \frac{a(x)}{p + 1}|u\_{j}(x)|^{p+1} \right\rbrack dx \to c.
$$

$$
\int\_{\Omega} \lbrack \nabla u\_{j}(x)\varphi(x) - a(x)|u\_{j}(x)|^{p-1}u\_{j}(x)\varphi(x) \rbrack dx = o(\|\varphi\|), \quad \forall \varphi \in H^{1}\_{0}(\Omega).
$$

将 $\varphi = u\_{j}$ 代入得到 $\int\_{\Omega} \lbrack |\nabla u\_{j}(x)|^{2} - a(x)|u\_{j}(x)|^{p+1} \rbrack dx = o(\|u\_{j}\|)$。联合两式得到 $(\frac{1}{2} - \frac{1}{p + 1}) \int\_{\Omega} |\nabla u\_{j}(x)|^{2} dx = C + o(\|u\_{j}\|)$（转写稿注：原文此处右端余项的下标印作 $i$，应为 $j$ 之误），所以 $u\_{j}$ 是 $H^{1}\_{0}(\Omega)$ 中的有界列，于是有弱收敛子列 $u\_{j'} \rightharpoonup u\_{0}$。再证强收敛：由上式可见 $u\_{j'} = (-\Delta)^{-1}(a|u\_{j'}|^{p-1}u\_{j'} + o(\|u\_{j'}\|))$；注意到 (1) $H^{1}\_{0}(\Omega) \hookrightarrow L^{p+1}(\Omega)$ 是紧的（Rellich-Kondrachov，$p + 1 < 2^{\ast}$）；(2) $u \mapsto a|u|^{p-1}u$ 是 $L^{p+1}(\Omega) \to L^{(p+1) / p}(\Omega) \hookrightarrow (H^{1}\_{0})^{\ast}$ 有界连续的；(3) $(-\Delta)^{-1} \in L((H^{1}\_{0})^{\ast}, H^{1}\_{0})$ 是连续的；所以有强收敛 $u\_{j'} \to u\_{0}$。我们完成了 $\mathrm{PS}\_{c}$ 的验证。应用山路定理，得到临界值 $c \geqslant r^{2} / 4 > 0$，所以对应的是一个非平凡临界点。当 $c < 0$ 时，方程 $-\Delta u(x) = cu(x) + a(x)|u(x)|^{p-1}u(x)$ 与方程 (15.22) 有同样的结论，证明是一样的；当 $c > 0$ 时用环绕定理也可以证明该方程有非平凡解 [1，§15.2，式 (15.22$'$)]。这里的 $c < 0$ 与 $c > 0$ 之分正是例 15.4 与例 15.5 之分的 PDE 版本：线性项系数为负时 $\theta$ 是局部极小点，用山路定理；系数为正时 $\theta$ 成为鞍点，用环绕定理。

**注 15.3**（其二）：山路定理和它的推广——环绕定理都是更一般的极小极大原理的特殊情形。极小极大原理最早是由 G.D. Birkhoff 在研究闭测地线时提出来的。经 L. Liusternik，L. Schnirelmann 以及 M. Krasnoselski 等人的发展，成为临界点理论的重要组成部分。到了 20 世纪 60 年代，R.S. Palais 将 Liusternik-Schnirelmann 理论推广到了无穷维流形。自从 A. Ambrosetti 和 P.H. Rabinowitz 提出山路定理以来，极小极大原理得到了更多的发展与应用。与此平行发展的临界点理论的另一个分支是 Morse 理论，它们共同组成大范围变分学或拓扑变分方法。因为涉及的内容很多，已远远超出本课程的范围，本书不再介绍。有兴趣的读者可以阅读有关参考书籍，如 [Ch]，[MW]，[St]，[Ra] 等 [1，§15.2，注 15.3]。注：原书有两个同号的"注 15.3"（p. 229 的系数推广注与 p. 233 的历史注），转写稿照录并加按语。

## 七、两本书中的对应物

### 7.1 Øksendal：HJB 方程、最优停时与 ε-最优控制

**HJB 的 Hamiltonian 是 Legendre 型变换。** Øksendal 第 11 章的随机控制问题里，值函数 $\Phi$ 满足 Hamilton-Jacobi-Bellman 方程，Hamiltonian 是 $\sup\_{v} \lbrace f + \mathcal{L}^{v} \Phi \rbrace$ [2，§11.2]——对控制变量取上确界，正是 Legendre 型变换：运行收益关于控制的共轭。山路定理的极小极大值 $c = \inf\_{l} \sup\_{t} f \circ l(t)$ 与 HJB 的 $\sup\_{v}$ 是同一枚硬币的两面：最优控制问题的值函数先定义为下确界（对控制取 $\inf$），HJB 方程再对控制取上确界把问题化为 PDE；山路定理的值 $c$ 先对道路取上确界（每条路的最高点），再对道路取下确界。定理 11.2.1（HJB (I)）与定理 11.2.2（HJB (II)，验证定理）则扮演本讲中"极小元存在推出临界点"的角色：值函数先定义为下确界，验证定理再给出下确界被取到的条件 [2，§11.2，定理 11.2.1、定理 11.2.2]——与推论 14.4（Ekeland 加 $\mathrm{PS}\_{c}$ 推出极小值达到）的逻辑完全一致，只是收敛的保证从 $\mathrm{PS}\_{c}$ 换成了验证定理的假设。

**最优停时与变分不等式。** Øksendal 第 10 章的最优停时问题中，值函数是 Snell 包络——支配收益过程的最小上鞅 [2，第 10 章]。Snell 包络的定义本身就是一个极小极大结构：$\Phi = \inf \lbrace M \text{ 上鞅} \mid M \geqslant g \rbrace$，在一切支配收益的上鞅中取最小者；它满足的变分不等式 $\max \lbrace \mathcal{L}\Phi - r\Phi + f, g - \Phi \rbrace = 0$ 把"继续"与"停止"两个区域用 $\max$ 粘合起来——恰如山路几何把"盆地内"与"盆地外"用 $\partial\Omega$ 隔开。美式期权的定价正是这套结构的金融实现（本系列美式期权例讲已用过 Snell 包络的离散版本）。

**ε-最优控制与 PS 条件。** 验证定理要求候选控制使 HJB 取到等号，即精确最优；实际中精确最优控制常常不存在或难以验证，退而求其次的是 $\varepsilon$-最优控制——这正是 Ekeland 原理的随机版本：先取近似极小点（导数不超过 $\varepsilon$），再让 $\varepsilon \to 0$。而随机一侧的"紧性保证"是 Girsanov 定理的 Novikov 条件 [2，§8.6]：没有它，指数鞅可能只是局部鞅而非真鞅，测度变换就失效；正如没有 $\mathrm{PS}\_{c}$，Ekeland 序列可能逃逸到无穷远（第三节的反例）。两边的"紧性条件"扮演着同样的角色：防止能量（或指数矩）在无穷远处失控。本系列 M3 三臂对照与 M5 约束最优组合的理论支撑之一正是这套极小极大观点——点到为止：均值回归配对的最优控制问题（OU 教师）与鲁棒组合的 $\min\_{w} \max\_{\text{情景}} \text{损失}$ 都是 $\inf \sup$ 结构，鞍点即最优策略；但定理 15.1 本身并不证明任何交易策略的最优性，算法一侧的 HJB-DGM 数值求解与贝叶斯确认层是另外的工程问题，不可把定理的结论直接套用到策略收益上。

### 7.2 Nualart：Malliavin-Sobolev 空间与分部积分

**定理 15.1 的机制在 Wiener 空间上。** Nualart 的 Malliavin-Sobolev 空间 $D^{1,p}$ 是光滑泛函在范数 $\|F\|\_{1,p}^{p} = E[\,|F|^{p}\,] + E[\,\|DF\|\_{H}^{p}\,]$ 下的闭包 [3，§1.2]。范数是凸连续函数，按第十一讲定理 11.1 的机制，它关于弱收敛自动下半连续；$D$ 算子闭、$D^{1,p}$ 是 Banach 空间——这些结论的根子上都是同一个凸性论证。本讲的山路定理正是在一般的 Banach 空间上陈述的：$D^{1,p}$ 就是一个可以把临界点理论搬上去的无限维 Banach 空间；Wiener 空间上的变分问题（如极小化某个泛函的期望）原则上也可以用极小极大方法找鞍点——此处要诚实标注：这是本系列的前瞻性衔接，不是 [3] 书中的内容；[3] 书中与本讲直接相关的是 Malliavin 矩阵的行列式与分部积分公式（[3]，§2.1）——$F$ 的律有密度当且仅当 $\det \gamma\_{F} > 0$ a.s.，而分部积分权重由 $\gamma\_{F}^{-1}$ 构造。

**分部积分与 (15.6) 到 (15.7) 的平行。** Nualart §2.3.1 中，SDE 的解关于初值的 Jacobi 矩阵 $Y(t) = \partial X(t, x\_{0}) / \partial x\_{0}$ 满足以 $\nabla A$、$\nabla B$ 为系数的线性 SDE（式 (2.56)、(2.57)），Malliavin 导数与它由分解式 $D\_{s} X\_{t} = Y(t)\, Y(s)^{-1} A(X\_{s})$ 联系起来 [3，§2.3.1，式 (2.56)、(2.57)]。对照本讲证明：(15.6) 是"沿一个方向的方向导数估计"，(15.7) 是"对一切方向一致的方向导数估计"，从前者到后者靠的是单位分解——把逐点的信息粘成一致的信息；Malliavin 分部积分公式做的也是同一类事：把对随机变量的逐点求导（$D$）通过对偶化成关于密度的可计算权重。两边的共同点是"局部信息须经一个粘合手续才能成为全局结论"。本系列 M4 里程碑要做的大偏差极端风险指标，其核心对象——速率函数——正是累积量生成函数的 Fenchel 共轭（Legendre 变换）；极小极大原理在大偏差理论里化身为变分表示——此处同样明说：这是 M4 的前瞻性衔接，不是 [3] 书中的内容，[3] 的书不以大偏差为主题。

## 八、小结与自测习题

**小结。**（1）§15.1：山路几何由条件 (15.1)（$\alpha > \max \lbrace f(p\_{0}), f(p\_{1}) \rbrace$）、道路集 $\Gamma$ (15.2) 与极小极大值 $c$ (15.3) 组成；定理 15.1 说在 $\mathrm{PS}\_{c}$ 下 $c \geqslant \alpha$ 是临界值；证明分三步——道路空间 $(\Gamma, d)$ 上 $I(l)$ 的 Lipschitz 性、Ekeland 原理生产道路列 (15.4)(15.5)、(15.6) 与单位分解 (15.7) 把道路信息翻译成 $f$ 的 $\mathrm{PS}\_{c}$ 序列；注 15.1 交代历史（Ambrosetti-Rabinowitz，1974 年；Ekeland 证明，史树中与 Aubin-Ekeland，1984–1985 年）。（2）注 15.2 的 Brezis-Nirenberg 反例：$f(x, y) = x^{2} + (1 - x)^{3} y^{2}$ 几何完好、唯一临界点 $(0, 0)$，极小极大值 $c = 1.00$ 在无穷远处取到，$\mathrm{PS}\_{1}$ 序列沿 $x \to 1.00$、$|y| \to +\infty$ 逃逸——$\mathrm{PS}\_{c}$ 不可少。（3）定义 15.1（环绕）与例 15.1–15.3：山路是环绕的特例；例 15.2 与例 15.3 用 Brouwer 拓扑度的五条性质（Kronecker 存在性、同伦不变性、区域可加性、规范性、零点的代数和）证明环绕；规范性只对恒同映射成立。（4）定理 15.2（环绕定理）：几何条件 (15.9)（$\sup\_{\partial Q} f \leqslant \alpha < \beta \leqslant \inf\_{S} f$），极小极大值 (15.11)，$\mathrm{PS}\_{c}$ 下 $c \geqslant \beta$ 是临界值。（5）§15.2 应用：例 15.4（位势 (15.12)，$\theta$ 为局部极小点，$I(e) < 0.00$，PS 验证用 (15.15)–(15.17) 消元）；例 15.5（位势 (15.12$'$)，$\theta$ 不再是极小点，特征值分解 (15.18)(15.19)，$X\_{2}$ 上 $I \geqslant \beta$ (15.20)，$X\_{1}$ 上 $I \leqslant 0.00$，半球 $Q$ 上 (15.21)，PS 验证用 Hölder 插值）；例 15.6（PDE (15.22)，泛函 (15.23)，Poincaré 不等式给出 $I|\_{\partial B\_{r}} \geqslant r^{2} / 4$，PS 验证用 (15.24)–(15.26) 加 Rellich 紧嵌入与 $(-\Delta)^{-1}$）。（6）随机对应：HJB 的 Hamiltonian 是 Legendre 型变换，验证定理是"下确界被取到"的条件（[2]，§11.2），Snell 包络与变分不等式是极小极大结构（[2]，第 10 章），Novikov 条件与 $\mathrm{PS}\_{c}$ 同为"紧性保证"（[2]，§8.6）；$D^{1,p}$ 是临界点理论可搬上去的 Banach 空间（[3]，§1.2），密度判据与分部积分是直接相关的工具（[3]，§2.1、§2.3.1），大偏差速率函数是 Fenchel 共轭（M4 前瞻）。

**第十四至十五讲收束。** 两讲走完，临界点理论的入口合龙：[第十四讲](2026-11-26-DrX-variational-lecture-14.html)给出生产近似极小点的 Ekeland 原理与收敛的 $\mathrm{PS}\_{c}$ 条件，第十五讲把这套开局发展成完整的极小极大方法——山路定理找鞍点，环绕定理推广几何，三个应用示范 PS 验证的三种模板（ODE 消元、特征值分解加 Hölder 插值、PDE 紧嵌入）。下一批（第十六至十七讲，下周四）将沿着本讲的临界点理论继续深入：周期解、异宿轨与同宿轨，以及测地线与极小曲面，并为 M3 的三臂对照与 M5 的约束最优组合求解器提供进一步的理论支撑。

**习题 1（自编：双阱的山路值）** 设 $f(x) = (x^{2} - 1)^{2}$，$x \in \mathbb{R}^{1}$，$p\_{0} = -1.00$，$p\_{1} = 1.00$，$\Omega = (-0.50, 0.50)$。验证条件 (15.1)，求 $\alpha$ 与极小极大值 $c$，并指出临界点与临界值。

**习题 2（自编：Brezis-Nirenberg 反例的验算）** 设 $f(x, y) = x^{2} + (1 - x)^{3} y^{2}$。（1）求 $\nabla f$，证明 $(0, 0)$ 是唯一临界点。（2）计算 $f(4, 1)$。（3）取 $x\_{n} \to 1.00$，$y\_{n} = \sqrt{2 / 3} / |1 - x\_{n}|$，验证 $f(x\_{n}, y\_{n}) \to 1.00$ 且 $\nabla f(x\_{n}, y\_{n}) \to (0, 0)$，并说明它没有收敛子列。

**习题 3（自编：最高点在内部）** 设 $M(l) = \lbrace t \in \lbrack 0, 1 \rbrack \mid f \circ l(t) = I(l) \rbrace$。在定理 15.1 的假设下，证明 $M(l) \subset (0, 1)$，并说明哪一步用到了条件 (15.1) 的严格不等式。

**习题 4（自编：径向超线性泛函的山路值）** 设 $f(x) = \frac{1}{2}|x|^{2} - \frac{1}{p+1}|x|^{p+1}$，$x \in \mathbb{R}^{N}$，$p > 1$。（1）求 $f$ 的全部临界点。（2）验证山路几何（$\theta$ 为局部极小点，球面上 $f \geqslant r^{2} / 4$，远处 $f \to -\infty$）。（3）求极小极大值 $c$（用 $p$ 表示）；当 $p = 2.00$ 时 $c$ 的数值是多少？（4）说明 $f$ 在值 $c$ 满足 $\mathrm{PS}\_{c}$（提示：有限维空间中有界 PS 序列必有收敛子列，只需证有界性，用 $f$ 与 $df(x, x)$ 消元）。

**习题 5（自编：例 15.2 的度计算）** 在例 15.2 的记号下，设 $\varphi \in C(Q, X)$ 满足 $\varphi|\_{\partial Q} = id|\_{\partial Q}$。写出同伦 $F(t, x)$，验证 $F(t, \partial Q) = \partial Q$ 且 $\theta \notin F(t, \partial Q)$，并由此推出 $\mathrm{deg}(P \circ \varphi, Q, \theta) = 1.00$，说明 $\varphi(Q) \cap S \ne \varnothing$。

**习题 6（自编：例 15.6 的 PS 验证）** 在例 15.6 的记号下，设 $u\_{j}$ 满足 $I(u\_{j}) \to c$，$I'(u\_{j}) \to \theta$。从 (15.24) 与 (15.26) 出发，推出 $(\frac{1}{2} - \frac{1}{p + 1}) \int\_{\Omega} |\nabla u\_{j}(x)|^{2} dx = C + o(\|u\_{j}\|)$；当 $p = 2.00$ 时系数是多少？再说明为什么 $u\_{j}$ 有弱收敛子列，以及为什么需要 Rellich 紧嵌入才能得到强收敛。

**习题 7（自编：用连通性验证例 15.1）** 在例 15.1 的记号下，设 $\varphi: Q \to X$ 连续且在 $\partial Q = \lbrace x\_{0}, x\_{1} \rbrace$ 上固定。证明 $\varphi(Q) \cap \partial\Omega \ne \varnothing$（提示：$\varphi(Q)$ 是连接 $\Omega$ 内点与 $\Omega$ 外点的连续曲线；用反证法，若它不交 $\partial\Omega$，则 $\lbrack 0, 1 \rbrack$ 可表为两个不交非空开集之并）。

**习题 8（自编：有限维极小极大与鲁棒组合）** 设 $\Sigma \in \mathbb{R}^{d \times d}$ 对称正定，$J(w, \mu) = \frac{1}{2} w^{T} \Sigma w - \mu^{T} w$，$U \subset \mathbb{R}^{d}$ 是非空紧凸集（预期收益的不确定集）。考虑鲁棒问题 $\min\_{w \in \mathbb{R}^{d}} \max\_{\mu \in U} J(w, \mu)$。（1）对固定的 $\mu$，求 $\min\_{w} J(w, \mu)$ 及其极小元。（2）写出鞍点 $(w^{\ast}, \mu^{\ast})$ 的一阶条件，并求 $w^{\ast}$ 与 $\mu^{\ast}$ 的关系。（3）解释为什么这个问题不需要 Palais-Smale 条件（提示：$U$ 紧、$J$ 关于 $w$ 强制，Weierstrass 定理与 Sion 极小极大定理已足够），并与第三节的反例对照。

**参考答案要点。**
1. $f(\pm 0.50) = 0.56$，$\alpha = \inf\_{\partial\Omega} f = 0.56 > 0.00 = \max \lbrace f(-1.00), f(1.00) \rbrace$；任何道路经过 $0.00$，故 $\sup f \circ l \geqslant 1.00$，直线段取到 $1.00$，$c = 1.00$；$f'(x) = 4x^{3} - 4x$，临界点 $0.00$，临界值 $1.00 = c$。
2. (1) $\nabla f = (2x - 3(1 - x)^{2} y^{2}, 2(1 - x)^{3} y)$；$f\_{y} = 0$ 得 $y = 0$ 或 $x = 1.00$，$x = 1.00$ 时 $f\_{x} = 2.00 \ne 0$，$y = 0$ 时 $f\_{x} = 2x = 0$ 得 $x = 0$，故唯一临界点 $(0, 0)$。(2) $f(4, 1) = 16.00 + (-3.00)^{3} \times 1.00 = 16.00 - 27.00 = -11.00$。(3) $f(x\_{n}, y\_{n}) = x\_{n}^{2} + (1 - x\_{n}) \times 2 / 3 \to 1.00$；$f\_{x} = 2x\_{n} - 2.00 \to 0.00$；$|f\_{y}| = 2(1 - x\_{n})^{2} \sqrt{2 / 3} \to 0.00$；$|y\_{n}| \to +\infty$，故无收敛子列，$\mathrm{PS}\_{1}$ 不成立。
3. 若 $t\_{0} \in M(l) \cap \lbrace 0, 1 \rbrace$，则 $f \circ l(t\_{0}) = \max f \circ l \geqslant \alpha$（道路穿出 $\Omega$），但 $f \circ l(t\_{0}) \in \lbrace f(p\_{0}), f(p\_{1}) \rbrace$，故 $\leqslant \max \lbrace f(p\_{0}), f(p\_{1}) \rbrace < \alpha$，矛盾；严格不等式用在最后一步，若 (15.1) 只是 $\geqslant$，端点最高点无法排除。
4. (1) $\nabla f(x) = x - |x|^{p-1} x = x(1 - |x|^{p-1})$，临界点为 $x = \theta$ 与球面 $\lbrace |x| = 1.00 \rbrace$。(2) $|x|$ 充分小时 $f(x) = \frac{1}{2}|x|^{2} + o(|x|^{2}) > 0.00 = f(\theta)$，$\theta$ 为严格局部极小点；$r > 0$ 充分小时，$\partial B\_{r}(\theta)$ 上 $f \geqslant r^{2} / 4$；$f(t\varphi) = t^{2} / 2 \|\varphi\|^{2} - t^{p+1} / (p + 1) \|\varphi\|^{p+1} \to -\infty$（$p + 1 > 2$）。(3) 任何从 $\theta$ 到远处低点的道路必穿过球面 $\lbrace |x| = 1.00 \rbrace$，其上 $f = \frac{1}{2} - \frac{1}{p+1} = (p - 1) / (2(p + 1))$，径向道路取到它，故 $c = (p - 1) / (2(p + 1))$；$p = 2.00$ 时 $c = 1 / 6 \approx 0.17$。(4) $f(x\_{j}) \to c$ 与 $df(x\_{j}, x\_{j}) = \|x\_{j}\|^{2} - |x\_{j}|^{p+1} = o(\|x\_{j}\|)$ 联立得 $(\frac{1}{2} - \frac{1}{p + 1})\|x\_{j}\|^{2} = C + o(\|x\_{j}\|)$，故 $\lbrace x\_{j} \rbrace$ 有界；有限维空间中有界列必有收敛子列，$\mathrm{PS}\_{c}$ 成立。
5. $F(t, x) = tP \circ \varphi(x) + (1 - t)x$；$x \in \partial Q$ 时 $\varphi(x) = x$，$P \circ \varphi(x) = x$（因 $x \in X\_{1}$），故 $F(t, x) = x$，$F(t, \partial Q) = \partial Q$；$\theta \notin \partial Q$（$\partial Q$ 上 $\|x\| = R > 0$），故 $\theta \notin F(t, \partial Q)$；同伦不变性与规范性给出 $\mathrm{deg}(P \circ \varphi, Q, \theta) = \mathrm{deg}(id, Q, \theta) = 1.00 \ne 0$；Kronecker 存在性给出 $x\_{0} \in Q$ 使 $P \circ \varphi(x\_{0}) = \theta$，即 $\varphi(x\_{0}) \in X\_{2} = S$。
6. (15.24) 减去 (15.26) 的 $1 / (p + 1)$ 倍即得；$p = 2.00$ 时系数为 $1 / 2 - 1 / 3 = 1 / 6 \approx 0.17$。于是 $\int\_{\Omega} |\nabla u\_{j}|^{2}$ 有界，$u\_{j}$ 在自反空间 $H^{1}\_{0}(\Omega)$ 中有界，故有弱收敛子列；弱收敛不足以通过非线性项 $|u|^{p-1}u$ 取极限，需要 Rellich 紧嵌入 $H^{1}\_{0} \hookrightarrow L^{p+1}$ 把弱收敛升级为 $L^{p+1}$ 强收敛，再复合 $(-\Delta)^{-1}$ 得到 $H^{1}\_{0}$ 强收敛。
7. 取 $\gamma(t) = (1 - t)x\_{0} + tx\_{1}$，则 $\varphi \circ \gamma$ 是连接 $\Omega$ 内点 $x\_{0} = p\_{0}$ 与 $\Omega$ 外点 $x\_{1} = p\_{1}$ 的连续曲线。反设它不交 $\partial\Omega$，则 $\lbrack 0, 1 \rbrack = (\varphi \circ \gamma)^{-1}(\Omega) \cup (\varphi \circ \gamma)^{-1}(X \backslash \bar{\Omega})$ 是两个不交非空开集（分别含 $0.00$ 与 $1.00$）之并，与 $\lbrack 0, 1 \rbrack$ 连通矛盾。注意直接对 $f$ 用介值定理是不够的：$f(x\_{1})$ 未必大于 $\alpha$（如注 15.2 中 $f(4, 1) = -11.00 < \alpha$），环绕是拓扑结论，不是函数值比较。
8. (1) $\nabla\_{w} J = \Sigma w - \mu = 0$，极小元 $w(\mu) = \Sigma^{-1} \mu$，极小值 $-\frac{1}{2} \mu^{T} \Sigma^{-1} \mu$。(2) 鞍点条件：$w^{\ast} = \Sigma^{-1} \mu^{\ast}$，$\mu^{\ast} \in \arg\min\_{\mu \in U} \mu^{T} \Sigma^{-1} \mu$（即 $\mu^{\ast}$ 是 $U$ 中关于 $\Sigma^{-1}$ 范数最小的点）；值 $= -\frac{1}{2} (\mu^{\ast})^{T} \Sigma^{-1} \mu^{\ast}$。(3) $U$ 紧、目标连续，Weierstrass 定理直接给出 $\mu^{\ast}$ 的存在性；$J$ 关于 $w$ 强制（$\Sigma$ 正定，$|w| \to \infty$ 时 $J \to +\infty$），关于 $\mu$ 线性，Sion 定理给出极小极大值可交换——有限维加紧性使一切都便宜。对照第三节：Brezis-Nirenberg 反例中 $f$ 的定义域是整个 $\mathbb{R}^{2}$，不紧；PS 序列逃逸的方向（$x \to 1.00$，$|y| \to +\infty$）在有限维紧集上不可能出现——紧性一旦失去，极小极大值就可能悬在无穷远处。

## 参考文献

[1] 张恭庆. 变分学讲义. 北京: 高等教育出版社, 2011. ISBN 978-7-04-031958-3.（第十五讲，pp. 219–234）

[2] Øksendal, B. Stochastic Differential Equations: An Introduction with Applications. 5th edition. Berlin: Springer, 1998.（§3.1、§8.6、第 10 章、§11.2）

[3] Nualart, D. The Malliavin Calculus and Related Topics. 2nd edition. Berlin: Springer, 2006.（§1.2、§2.1、§2.3.1）
