# DrX-张恭庆《变分学讲义》第七讲：约束极值问题——Lagrange 乘子、逐点约束与变分不等式

**DrX Quantitative Research** · 2026年11月14日

[第六讲](2026-11-14-DrX-variational-lecture-06.html)把未知函数从一元推广到多元，Euler-Lagrange 方程升级为偏微分方程；本讲回到"约束"这个主题——前面六讲的极值问题大都是无约束的，现在我们要求泛函在约束之下取极值。本讲按张恭庆《变分学讲义》第七讲（[1]，pp. 91–105）逐节展开：§7.1 是积分型约束（等周问题），一条常数 Lagrange 乘子把条件极值化为无条件极值；§7.2 是逐点约束，乘子从常数升级为函数，证明要逐片构造再粘接；§7.3 是不等式约束，Euler-Lagrange 方程退化为变分不等式，障碍问题是它的原型。最后一节是两本英文书的对应物：Øksendal 第 11 章用同一种乘子法处理带终端约束的随机控制，Nualart 里对解关于参数求导的线性方程则是本讲两处"对隐式定义的对象求导"的概率版本。金融一节把乘子读作约束的影子价格，并指出 §7.3 的变分不等式正是美式期权定价问题的形状。

## 一、等周问题与 Lagrange 乘子法

### 1.1 什么是等周问题

给定目标泛函 $(\mathcal{M}, I)$、约束泛函 $(\mathcal{M}, N)$ 与常数 $c$，**等周问题**是求

$$
\min\lbrace I(u) \mid u \in \mathcal{M}, \; N(u) = c \rbrace.
$$

名称来自最古老的例子。

**例 7.1（等周问题）** 在平面上给定封闭曲线的弧长，问什么样的曲线围成的面积最大？用参数 $\theta \in \lbrack 0, 2\pi\rbrack$ 描写封闭曲线 $x = x(\theta)$、$y = y(\theta)$，它围成的面积与弧长分别是

$$
A = \frac{1}{2} \int\_{0}^{2\pi} (xy' - yx')\, d\theta, \qquad L = \int\_{0}^{2\pi} \sqrt{x'^{2} + y'^{2}}\, d\theta.
$$

问题是在约束 $L = l$ 之下使 $A$ 取极值 [1，§7.1，例 7.1]（按：原书此处印作"使泛函 $A$ 达到极小值"，与例题所问的"面积最大"矛盾，"极小值"疑为"极大值"之误；下文按极大值求解，所得的圆同时是极大值点）。

注意这里的约束 $N(u) = c$ 是一个**数**：整个函数 $u$ 只受一个标量方程的限制。§7.2 的逐点约束则是每一点 $x$ 各受一个方程的限制，自由度完全不同，这是两节的根本区别。

### 1.2 有限维回顾：乘子是法向分量

先看数学分析里的情形。设 $f, g \in C^{1}(\Omega, \mathbb{R}^{1})$，$\Omega \subset \mathbb{R}^{n}$ 为开集，$g^{-1}(1) \ne \varnothing$。若 $x\_{0} \in \Omega$ 在约束 $g(x\_{0}) = 1$ 下使 $f$ 取极小值，则存在 $\lambda \in \mathbb{R}^{1}$ 使

$$
\nabla f(x\_{0}) + \lambda\nabla g(x\_{0}) = 0.
$$

几何意义是：约束集 $\mathcal{M} = g^{-1}(1)$ 的法向是 $\nabla g$，极值点处 $\nabla f$ 没有切向分量——否则沿切向走一小步就能减小 $f$ 而不破坏约束。把 $f$ 限制在 $M$ 上记作 $\tilde{f} = f|\_{M}$，它的微分是 $\nabla f$ 减去法向投影：

$$
d\tilde{f}(x) = \nabla f(x) - \frac{\nabla f(x) \cdot \nabla g(x)}{\|\nabla g(x)\|^{2}}\, \nabla g(x),
$$

极值条件 $d\tilde{f}(x) = 0$ 等价于 $\nabla f(x) + \lambda\nabla g(x) = 0$，其中

$$
\lambda = -\frac{\nabla f(x) \cdot \nabla g(x)}{\|\nabla g(x)\|^{2}}
$$

是 $-\nabla f(x)$ 在单位外法向量 $\nabla g(x)$ 上的投影 [1，§7.1]。一句话：**引入乘子之后，条件极值问题的解就是调整后的函数 $f + \lambda g$ 的临界点**。本讲的全部工作就是把这句话搬到泛函上——区别只在于"切向"与"法向"要在无穷维函数空间里重新理解。

### 1.3 定理 7.1：积分约束的乘子法

设 $L, G \in C^{2}(\bar{\Omega} \times \mathbb{R}^{N} \times \mathbb{R}^{nN})$，$\rho \in C^{1}(\partial\Omega, \mathbb{R}^{N})$，$\mathcal{M} = \lbrace u \in C^{1}(\bar{\Omega}, \mathbb{R}^{N}) \mid u|\_{\partial\Omega} = \rho \rbrace$，泛函

$$
I(u) = \int\_{\Omega} L(x, u(x), \nabla u(x))\, dx, \qquad N(u) = \int\_{\Omega} G(x, u(x), \nabla u(x))\, dx.
$$

**定理 7.1** 设常数 $c$ 使 $N^{-1}(c) \cap \mathcal{M} \ne \varnothing$。若 $u\_{0} \in \mathcal{M}$ 是 $I$ 在约束 $N(u) = c$ 下的弱极小点，即 $I(u\_{0}) = \min\_{u \in \mathcal{M} \cap N^{-1}(c)} I(u)$，又若存在 $\varphi\_{0} \in C^{1}\_{0}(\Omega, \mathbb{R}^{N})$ 使 $\delta N(u\_{0}, \varphi\_{0}) \ne 0$，则存在 $\lambda \in \mathbb{R}^{1}$ 满足

$$
\delta I(u\_{0}, \varphi) + \lambda\delta N(u\_{0}, \varphi) = 0, \qquad \forall\, \varphi \in C^{1}\_{0}(\Omega, \mathbb{R}^{N}),
$$

即令调整后的 Lagrange 函数 $Q = I + \lambda N$，$u\_{0}$ 满足对应于 $Q$ 的 E-L 方程

$$
\sum\_{\alpha=1}^{n} \partial\_{\alpha} Q\_{p^{i}\_{\alpha}}(x, u\_{0}(x), \nabla u\_{0}(x)) = Q\_{u^{i}}(x, u\_{0}(x), \nabla u\_{0}(x)), \qquad i = 1, \cdots, N. \tag{7.1}
$$

[1，§7.1，定理 7.1]（按：原书定理陈述中条件印作 $\delta N(u, \varphi\_{0}) \ne 0$，$u$ 疑为 $u\_{0}$ 之误；证明中归一化的是 $\delta N(u\_{0}, \varphi\_{0}) = 1$，故按 $u\_{0}$ 转写。）

**证明的思路（超曲面加隐函数定理）。** 把 $N^{-1}(c) \cap \mathcal{M}$ 看成函数空间中的一个超曲面。取与 $\varphi\_{0}$ 线性无关的任意 $\varphi \in C^{1}\_{0}(\Omega, \mathbb{R}^{N})$，考虑过 $u\_{0}$ 由 $\varphi\_{0}$ 与 $\varphi$ 张成的二维平面 $\pi = \lbrace u\_{0} + \varepsilon\varphi + \tau\varphi\_{0} \mid (\varepsilon, \tau) \in \mathbb{R}^{2} \rbrace$（原书图 7.1），以及 $I$、$N$ 在 $\pi$ 上导出的二元函数 $\Phi(\varepsilon, \tau) = I(u\_{0} + \varepsilon\varphi + \tau\varphi\_{0})$、$\Psi(\varepsilon, \tau) = N(u\_{0} + \varepsilon\varphi + \tau\varphi\_{0})$。关键点是 $\Psi\_{\tau}(0, 0) = \delta N(u\_{0}, \varphi\_{0}) = 1 \ne 0$（归一化后），于是隐函数定理给出 $\xi \in C^{1}$ 使 $\Psi(\varepsilon, \xi(\varepsilon)) = c$，即平面 $\pi$ 与约束超曲面的交线被参数化为 $u\_{0} + \varepsilon\varphi + \xi(\varepsilon)\varphi\_{0}$。求导得 $\xi(0) = 0$，$\xi'(0) = -\Psi\_{\varepsilon}(0, 0) = -\delta N(u\_{0}, \varphi)$。再令 $g(\varepsilon) = \Phi(\varepsilon, \xi(\varepsilon))$：因 $u\_{0}$ 是弱极小点（$C^{1}$ 邻域内的极小），$\varepsilon = 0$ 是 $g$ 的极小点，故 $g'(0) = 0$，链式法则给出

$$
0 = g'(0) = \Phi\_{\varepsilon}(0, 0) + \Phi\_{\tau}(0, 0)\xi'(0) = \delta I(u\_{0}, \varphi) + \lambda\delta N(u\_{0}, \varphi), \tag{7.2}
$$

其中 $\lambda = -\Phi\_{\tau}(0, 0)$ 与 $\varphi$ 无关 [1，§7.1，定理 7.1 的证明]。

![图 7.1](fig-7.1.png)

**图 7.1。** 约束超曲面 $N^{-1}(c) \cap \mathcal{M}$ 与过 $u\_{0}$ 的二维截面：由 $\varphi\_{0}$ 与 $\varphi$ 张成的平面截出曲线 $u(\varepsilon, \xi(\varepsilon))$。

> **补充讲解：为什么非退化条件 $\delta N(u\_{0}, \varphi\_{0}) \ne 0$ 不可少。** 它是隐函数定理的入场券：$\Psi\_{\tau}(0, 0) \ne 0$ 保证了"沿 $\varphi\_{0}$ 方向走可以调节约束值"，即约束超曲面在 $u\_{0}$ 处确有法向 $\varphi\_{0}$，从而平面 $\pi$ 横截于超曲面，交线是一条光滑曲线。若对一切 $\varphi$ 都有 $\delta N(u\_{0}, \varphi) = 0$，则 $u\_{0}$ 本身已是 $N$ 的临界点，约束集在 $u\_{0}$ 附近退化（尖点或自交），"切空间"的概念失效，乘子法无从谈起——这正是有限维情形要求 $\nabla g(x\_{0}) \ne 0$ 的无穷维版本。几何上，(7.2) 说的是 $\delta I$ 与 $\delta N$ 作为 $\varphi$ 的线性泛函成比例，比例系数就是 $\lambda$；而 $\lambda = -\Phi\_{\tau}(0, 0)$ 的表达式说明它度量了"沿 $\varphi\_{0}$ 方向 $I$ 的变化率"，与 $\varphi$ 无关正是它成为一个数的理由。

**注 7.3（多个约束）。** 若有 $m$ 个积分约束 $N\_{j}(u) = c\_{j}$（$j = 1, \dots, m$），条件换成矩阵 $\big(a\_{jk}\big) = \big(\delta N\_{j}(u, \varphi\_{k})\big)$ 的行列式非零，则有 $m$ 个乘子 $\lambda\_{1}, \dots, \lambda\_{m}$，$u$ 满足 $Q = I + \lambda\_{1}N\_{1} + \cdots + \lambda\_{m}N\_{m}$ 的 E-L 方程 [1，§7.1，注 7.3]。这是有限维"多个约束对应多个乘子"的逐字推广，行列式条件保证 $m$ 个约束方向线性无关。

### 1.4 例 7.1 续：等周问题的答案是圆

由定理 7.1，引入乘子 $\lambda$，调整后泛函为 $A + \lambda L$，它的 E-L 方程组是

$$
-x' = \lambda\left(\frac{y'}{\sqrt{x'^{2} + y'^{2}}}\right)', \qquad y' = \lambda\left(\frac{x'}{\sqrt{x'^{2} + y'^{2}}}\right)'.
$$

对 $\theta$ 积分一次（右端是全导数），得

$$
x - c\_{1} = -\lambda\, \frac{y'}{\sqrt{x'^{2} + y'^{2}}}, \qquad y - c\_{2} = \lambda\, \frac{x'}{\sqrt{x'^{2} + y'^{2}}},
$$

$c\_{1}, c\_{2}$ 为积分常数。两式平方相加，右端恰为 $\lambda^{2}(x'^{2} + y'^{2})/(x'^{2} + y'^{2}) = \lambda^{2}$，于是

$$
(x - c\_{1})^{2} + (y - c\_{2})^{2} = \lambda^{2},
$$

即曲线是圆，圆心 $(c\_{1}, c\_{2})$ 任意，半径 $r = \lambda = l/(2\pi)$（周长 $l = 2\pi r$）[1，§7.1，例 7.1]。这就是等周不等式的等号情形：定长封闭曲线中圆围成的面积最大。值得注意推导中没有用到任何存在性理论——定理 7.1 只给必要条件，"圆是唯一候选者"；面积最大值的存在性要另由紧性论证补足，本书此处从略。

### 1.5 例 7.2：乘子就是特征值

第一讲提过的条件极值问题：区域 $\Omega \subset \mathbb{R}^{n}$ 上给定有界连续权函数 $q \in C(\bar{\Omega})$，求

$$
\min\lbrace I(u) \mid u \in \mathcal{M}, \; N(u) = 1 \rbrace, \qquad I(u) = \int\_{\Omega} |\nabla u|^{2}\, dx, \quad N(u) = \int\_{\Omega} q(x)|u(x)|^{2}\, dx, \quad \mathcal{M} = C^{1}\_{0}(\Omega).
$$

按定理 7.1 引入乘子 $\lambda$，调整后泛函 $Q(u) = \int\_{\Omega} \lbrack |\nabla u(x)|^{2} - \lambda q(x)u^{2}(x)\rbrack\, dx$ 对应的 E-L 方程是

$$
-\Delta u = \lambda q u.
$$

这里的 $\lambda$ 正是 Laplace 算子 $-\Delta$ 对应于权函数 $q$ 的特征值 [1，§7.1，例 7.2]（按：原书此处把调整后泛函的被积函数写作 $Q = p^{2} - \lambda q(x)u^{2}$，$p^{2}$ 疑为 $|\nabla u|^{2}$ 之略写）。更进一步：若 $u\_{0}$ 是满足 $N(u\_{0}) = 1$ 的极小点，则把方程 $-\Delta u\_{0} = \lambda q u\_{0}$ 两边乘 $u\_{0}$ 并在 $\Omega$ 上积分，分部积分（$u\_{0} \in C^{1}\_{0}$ 使边界项消失）得

$$
\lambda = \int\_{\Omega} |\nabla u\_{0}(x)|^{2}\, dx \ne 0,
$$

即乘子等于极小点的 Dirichlet 能量——它非零是因为 $u\_{0}$ 不是零函数（$N(u\_{0}) = 1$）。于是极小点 $u\_{0}$ 是特征函数，乘子 $\lambda$ 是相应特征值；事实上调整后泛函 $Q$ 的**所有**临界点都是特征函数。这一节的标题"特征值问题续"正在于此：一个谱问题被认作一个等周问题，而 Lagrange 乘子就是谱参数。这个计算也是本讲习题 3 的内容。

## 二、逐点约束：乘子从常数变成函数

### 2.1 从积分约束到逐点约束

等周问题中的约束 $N(u) = c$ 只是一个数。现在考虑另一类约束：给定 $M \in C^{1}(\bar{\Omega} \times \mathbb{R}^{N} \times \mathbb{R}^{nN}, \mathbb{R}^{1})$，要求在每一点 $x \in \Omega$ 都有

$$
M(x, u(x), \nabla u(x)) = 0
$$

的条件下求 $I(u) = \int\_{\Omega} L(x, u(x), \nabla u(x))\, dx$ 的极值 [1，§7.2]。直观上这是无穷多个约束（每点一个），所以乘子也不再是一个数，而应是每点一个值——即一个函数 $\lambda(x)$。本节只处理**完整（holonomic）约束**，即 $M$ 仅依赖于 $u$ 而不依赖于 $p = \nabla u$ 的情形；若 $M$ 还依赖 $p$，约束称为非完整的，情况复杂得多（见注 7.5）。

### 2.2 定理 7.2

设 $\bar{\Omega} \subset \mathbb{R}^{n}$ 有界闭集，$L \in C^{2}$，$M \in C^{2}(\mathbb{R}^{N}, \mathbb{R}^{1})$，$\rho \in C^{1}(\partial\Omega, \mathbb{R}^{N})$，$\mathcal{M} = \lbrace u \in PWC^{1}(\bar{\Omega}, \mathbb{R}^{N}) \mid u|\_{\partial\Omega} = \rho \rbrace$（$PWC^{1}$ 为逐片 $C^{1}$ 函数类）。设 $u\_{0} \in \mathcal{M}$ 是约束下的局部极小点，且除有限个 $(n-1)$ 维逐片 $C^{1}$ 超曲面外是 $C^{2}$ 的。若 $\forall\, x \in \bar{\Omega}$ 有 $\nabla M(u\_{0}(x)) \ne 0$，则存在连续函数 $\lambda \in C(\bar{\Omega})$，使 $u\_{0}$ 满足调整后的 Lagrange 函数 $Q = L + \lambda M$ 对应的 E-L 方程

$$
L\_{u^{i}} + \lambda M\_{u^{i}} = \sum\_{\alpha=1}^{n} \frac{\partial L\_{p^{i}\_{\alpha}}}{\partial x\_{\alpha}}, \qquad 1 \leqslant i \leqslant N. \tag{7.3}
$$

[1，§7.2，定理 7.2]。与定理 7.1 对照：结论的形式一样（调整后泛函的 E-L 方程），但 $\lambda$ 从常数变成了 $x$ 的函数——约束逐点成立，乘子也逐点取值。条件 $\nabla M(u\_{0}(x)) \ne 0$ 仍是非退化条件：它保证约束集 $\lbrace u \mid M(u) = 0 \rbrace$ 在 $u\_{0}(x)$ 附近是光滑超曲面，可以局部解出一个分量。

**证明三步。** 第一步（局部解出一个分量）：由 $\nabla\_{x}(M(u\_{0}(x))) \ne 0$ 得 $\nabla\_{u} M \ne 0$，不妨设 $M\_{u^{N}}(u\_{0}(x)) \ne 0$，则在小球 $B\_{r}(x\_{0})$ 上由隐函数定理可解出 $u^{N} = U(\tilde{u})$，其中 $\tilde{u} = (u^{1}, \dots, u^{N-1})$，$U$ 为 $C^{2}$ 函数（原书图 7.2）。第二步（化归为无约束问题）：由局部化原理，$u\_{0}$ 在 $B\_{r}(x\_{0})$ 上仍是极小点；把约束代入 $L$ 得约化被积函数 $\Lambda(x, \tilde{u}, \tilde{p}) = L(x, \tilde{u}, U(\tilde{u}), \tilde{p}, p^{N})$，其中 $p^{N} = \big(\sum\_{i=1}^{N-1} U\_{u^{i}} p^{i}\_{\alpha}\big)\_{1 \leqslant \alpha \leqslant n}$，则 $\tilde{u}\_{0}$ 是 $J(\tilde{u}) = \int\_{B\_{r}(x\_{0})} \Lambda(x, \tilde{u}(x), \nabla\tilde{u}(x))\, dx$ 的极小点，它的 E-L 方程是 (7.4)。第三步（粘接）：$\bar{\Omega}$ 紧，故有限个小球覆盖 $\bar{\Omega}$，每球上定义的 $\lambda$ 在重叠处由 (7.9) 保证一致，从而粘成整体连续函数 [1，§7.2，定理 7.2 的证明]。

![图 7.2](fig-7.2.png)

**图 7.2。** 隐函数定理的局部解出与粘接：在小球 $B\_{r}(x\_{0})$ 上解出一个分量，有限个小球覆盖 $\bar{\Omega}$ 后粘成整体的 $\lambda$。

第二步的计算值得展开，因为它有一个漂亮的抵消。记 $P^{N} = \sum\_{i=1}^{N-1} U\_{u^{i}} \nabla u^{i}$，则 (7.4) 为

$$
L\_{u^{i}} + L\_{u^{N}} U\_{u^{i}} + \sum\_{\alpha=1}^{n} L\_{p^{N}\_{\alpha}} \frac{\partial P^{N}\_{\alpha}}{\partial u^{i}} = \sum\_{\alpha=1}^{n} \frac{\partial}{\partial x\_{\alpha}} \big(L\_{p^{i}\_{\alpha}} + L\_{p^{N}\_{\alpha}} U\_{u^{i}}\big), \qquad i = 1, \cdots, N-1. \tag{7.4}
$$

关键恒等式是

$$
\frac{\partial P^{N}\_{\alpha}}{\partial u^{i}} = \sum\_{j=1}^{N-1} \frac{\partial^{2} U}{\partial u^{i} \partial u^{j}}\, u^{j}\_{\alpha} = \frac{\partial U\_{u^{i}}}{\partial x\_{\alpha}}. \tag{7.5}
$$

左端是对 $u^{i}$ 求导（把 $P^{N}\_{\alpha}$ 看作 $\tilde{u}$ 的函数），右端是对 $x\_{\alpha}$ 求导（链式法则），两者相等是因为二阶混合偏导可交换——同一个量 $\sum\_{j} U\_{u^{i}u^{j}} u^{j}\_{\alpha}$ 的两种读法。利用 (7.5)，(7.4) 右端多出的 $L\_{p^{N}\_{\alpha}} \partial P^{N}\_{\alpha}/\partial u^{i}$ 一项与左端相应项抵消，(7.4) 化为

$$
L\_{u^{i}} + U\_{u^{i}}\left(L\_{u^{N}} - \sum\_{\alpha=1}^{n} \frac{\partial L\_{p^{N}\_{\alpha}}}{\partial x\_{\alpha}}\right) = \sum\_{\alpha=1}^{n} \frac{\partial L\_{p^{i}\_{\alpha}}}{\partial x\_{\alpha}}. \tag{7.6}
$$

再对约束 $M(\tilde{u}\_{0}, U(\tilde{u}\_{0})) = 0$ 求导得 $M\_{u^{i}} + M\_{u^{N}} U\_{u^{i}} = 0$，即

$$
U\_{u^{i}} = -\frac{M\_{u^{i}}}{M\_{u^{N}}}, \tag{7.7}
$$

于是在 $B\_{r}(x\_{0})$ 上定义

$$
\lambda = \frac{1}{M\_{u^{N}}}\big(\mathrm{div}\, L\_{p^{N}} - L\_{u^{N}}\big), \tag{7.8}
$$

代入 (7.6) 即得

$$
L\_{u^{i}} - \mathrm{div}\, L\_{p^{i}} + \lambda M\_{u^{i}} = 0, \qquad i = 1, \cdots, N-1, \tag{7.9}
$$

而 (7.8) 本身就是 (7.3) 的第 $N$ 个分量。合并起来即局部的 (7.3)。注意 $\lambda$ 的定义式 (7.8) 是由"第 $N$ 个方程"反解出来的：先由前 $N-1$ 个方程定出 $\lambda$ 应取的值，再验证它使全部 $N$ 个方程成立——这正是"逐点一个约束配逐点一个乘子"的构造性含义。

**注 7.4 与注 7.5。** 多个逐点约束 $M\_{1}(u) = \cdots = M\_{s}(u) = 0$ 时，只要 Jacobian 矩阵 $\big(\partial M\_{i}/\partial u^{j}\big)$ 的秩恒为 $s$，调整后泛函就是 $Q = I + \sum\_{i=1}^{s} \lambda\_{i} M\_{i}$，$\lambda\_{i} \in C(\bar{\Omega})$ [1，§7.2，注 7.4]。若约束函数还依赖其他变量（例如依赖 $p = \nabla u$），约束称为**非完整约束**，乘子法是否可用要复杂得多，可参看 Giaquinta 与 Hildebrandt 的书 [GH]；其中一种特殊情形是最优控制问题，将在第三部分介绍 [1，§7.2，注 7.5]。本系列的第三阶段（最优控制与随机控制）正是从这里接续的。

### 2.3 三个例子：测地线、斜面与调和映射

**例 7.3（再看球面上的测地线）。** 把球面看成约束 $x^{2} + y^{2} + z^{2} = 1$，求弧长泛函 $I(u) = \int\_{a}^{b} \sqrt{\dot{x}^{2} + \dot{y}^{2} + \dot{z}^{2}}\, dt$ 在此逐点约束下的极值。令 $u = (x, y, z)$，引入乘子 $\lambda(t)$，调整后 Lagrange 函数 $Q = \sqrt{\xi^{2} + \eta^{2} + \zeta^{2}} + \lambda(x^{2} + y^{2} + z^{2})$ 的 E-L 方程是 $\frac{d}{dt}\big(\dot{u}/|\dot{u}|\big) = 2\lambda u$，外加 $\|u\| = 1$。于是

$$
\frac{d}{dt}\left(\frac{\dot{u}}{|\dot{u}|} \times u\right) = \frac{d}{dt}\left(\frac{\dot{u}}{|\dot{u}|}\right) \times u + \frac{\dot{u}}{|\dot{u}|} \times \dot{u} = 2\lambda u \times u + \frac{\dot{u}}{|\dot{u}|} \times \dot{u} = 0,
$$

故 $v = \frac{\dot{u}}{|\dot{u}|} \times u$ 是常向量；$u \perp v$，即测地线位于垂直于常向量 $v$ 的平面上——必是大圆的一部分 [1，§7.2，例 7.3]。与第一、二讲从无约束角度（用球坐标写弧长泛函再解 E-L 方程）相比，这里的证明只有两行：约束的乘子法把"曲线必须留在球面上"这件事变成方程中的一项 $2\lambda u$，而 $u \times u = 0$ 与 $\dot{u} \times \dot{u} = 0$ 两个平凡的叉积恒等式直接给出首次积分。这是一个示范：选对约束的写法，几何结论几乎是免费的。

**例 7.4（斜面上的质点：乘子就是约束反力）。** 在斜面 $x = y$ 上，质量为 $1$ 的质点受重力作用，$L = \frac{1}{2}(p^{2} + q^{2}) - gy$（$p = \dot{x}$、$q = \dot{y}$），约束 $M(x, y) = y - x = 0$。调整后 $Q = L + \lambda M$ 的 E-L 方程是 $-\lambda = \ddot{x}$、$-g + \lambda = \ddot{y}$。由 $x = y$ 得 $\ddot{x} = \ddot{y}$，故 $\lambda = g/2$，解出 $x = y = -\frac{1}{2}\lambda t^{2} + \dot{x}(0)t + x(0)$ [1，§7.2，例 7.4]。这里 $\lambda$ 的物理意义完全透明：约束力沿 $\nabla M = (-1, 1)$ 方向，大小为 $\lambda = g/2$（单位质量），它恰好抵消重力垂直于斜面的分量，剩下的切向分量使质点以加速度 $g/2$ 沿斜面下滑——验证：加速度向量 $(-g/2, -g/2)$ 沿斜面方向 $(1, 1)/\sqrt{2}$ 的分量为 $-g/\sqrt{2}$，与重力 $(0, -g)$ 沿斜面的分量一致。**乘子就是约束反力**：这句话在力学里是字面意义，在优化里则是"约束的影子价格"（见 §五）。

**例 7.5（到球面的调和映射）。** 设 $\Omega$ 为 $\mathbb{R}^{3}$ 中的单位球，$u = (u\_{1}, u\_{2}, u\_{3}): \Omega \to S^{2}$，求能量 $I(u) = \int\_{\Omega} |\nabla u|^{2}\, dx$ 在逐点约束 $M(u) = |u|^{2} - 1 = u\_{1}^{2} + u\_{2}^{2} + u\_{3}^{2} - 1 = 0$ 下的极小点——即从单位实心球到单位球面的**调和映射**。调整后泛函的 E-L 方程是 $-\Delta u\_{i} = \lambda u\_{i}$，$\lambda$ 为连续函数。由约束 $|u|^{2} = 1$ 求导得 $\langle u, \nabla u\rangle = 0$，再求导得 $\langle u, \Delta u\rangle + |\nabla u|^{2} = 0$；把 E-L 方程两边与 $u$ 作内积，便有 $\lambda = -\langle\Delta u, u\rangle = |\nabla u|^{2}$，即

$$
-\Delta u = u|\nabla u|^{2}. \tag{7.10}
$$

[1，§7.2，例 7.5]（按：原书 E-L 方程 $-\Delta u\_{i} = \lambda u\_{i}$ 与定理 7.2 的 (7.3) 对照，$\lambda$ 的符号约定相反，相当于把 $\lambda$ 换成 $-\lambda$；因 $\lambda$ 为待定乘子，结论 (7.10) 不受影响。）这个例子把 §7.2 的抽象机器落到一个具体的几何 PDE 上：乘子 $\lambda(x) = |\nabla u(x)|^{2}$ 恰好是能量密度，一个逐点取值的函数——与 §7.1 的常数乘子形成最鲜明的对照。原书习题 5 把它推广到一般超曲面 $G(u) = 1$ 的调和映射方程。

## 三、变分不等式与障碍问题

### 3.1 从等式到不等式

除了等式约束，还有带不等式约束的变分问题。原型是障碍问题。

**例 7.6（障碍问题）。** 设 $\Omega \subset \mathbb{R}^{2}$ 为平面上有界开区域，边界数据 $\varphi \in C^{1}(\partial\Omega)$，障碍 $\psi \in C^{1}(\bar{\Omega})$，外力 $f \in C(\bar{\Omega})$。考虑一张薄膜：边界固定 $u|\_{\partial\Omega} = \varphi$，受外力作用，但不得越过障碍 $u(x) \leqslant \psi(x)$（$\forall\, x \in \bar{\Omega}$）。求使能量 $I(u) = \int\_{\Omega} \lbrack \frac{1}{2}|\nabla u(x)|^{2} - f(x)u(x)\rbrack\, dx$ 达到极小值的平衡位置 [1，§7.3，例 7.6]。

一般提法：给定函数集合 $M$ 及其凸子集 $C$ 与 Lagrange 函数 $L$，求 $\min\lbrace I(u) = \int\_{\Omega} L(x, u(x), \nabla u(x))\, dx \mid u \in C \rbrace$。设 $u \in C$ 为极小点。因 $C$ 凸，$\forall\, v \in C$ 有 $tv + (1-t)u \in C$（$\forall\, t \in \lbrack 0, 1\rbrack$），故 $I(tv + (1-t)u) \geqslant I(u)$，由此推出单侧方向导数非负：

$$
\delta I(u, v - u) = \lim\_{t \to +0} \frac{1}{t}\lbrack I(tv + (1-t)u) - I(u)\rbrack \geqslant 0,
$$

即 $\forall\, v \in C$，

$$
\int\_{\Omega} \lbrack L\_{u}(x, u(x), \nabla u(x))(v(x) - u(x)) + L\_{p}(x, u(x), \nabla u(x)) \cdot (\nabla v(x) - \nabla u(x))\rbrack\, dx \geqslant 0. \tag{7.11}
$$

[1，§7.3]（按：原书推导式印作 $\delta I(u, v-u) = \lim\_{t\to+0} \lbrack I(tv + (1-t)u) - I(u)\rbrack \geqslant 0$，极限前疑漏因子 $1/t$；否则方括号内当 $t \to +0$ 时趋于 $0$，不等式成为 $0 \geqslant 0$ 的空话。上式按定义补上 $1/t$。）

注意 E-L 方程与 (7.11) 的差别仅在于前者是等式、后者是不等式，故称 (7.11) 为**变分不等式**。回到障碍问题，$C = \lbrace u \in PWC^{1}(\bar{\Omega}) \mid u(x) \leqslant \psi(x), \forall\, x \in \bar{\Omega}, u|\_{\partial\Omega} = \varphi \rbrace$ 是凸集，所得变分不等式为

$$
\int\_{\Omega} \lbrack \nabla u \cdot \nabla(v - u) - f(v - u)\rbrack\, dx \geqslant 0, \qquad \forall\, v \in C. \tag{7.12}
$$

### 3.2 为什么是不等式：单侧变分与自由边界

关键点在于**变分方向是单侧的**。无约束或等式约束时，试验方向 $\varphi$ 可正可负，极小点处方向导数为零，给出等式；而不等式约束下，若极小点 $u$ 在某处碰到障碍（$u(x) = \psi(x)$），朝外的变分会违反约束，只有朝内的变分是容许的，于是方向导数只能是不等式 $\geqslant 0$。换言之，变分不等式是"等式约束的 E-L 方程"与"不等式约束的单侧性"合起来的产物。

由此还可读出障碍问题的自由边界结构：在**非接触集** $\lbrace u < \psi \rbrace$ 内，变分在局部可双向进行，(7.12) 退化为等式 $-\Delta u = f$；在**接触集** $\lbrace u = \psi \rbrace$ 内，$u$ 被迫跟随障碍，方程不再成立。接触集本身事先未知——求解变分不等式的同时要定出这条自由边界。这与本系列美式期权例讲中的结构完全相同：期权价值 $V$ 不得低于执行收益（障碍），提前行权区域即接触集，行权边界即自由边界；那里的变分不等式与自由边界是同一枚硬币的两面，§7.3 在此给出了它的变分学源头。

## 四、两本书中的对应物

### 4.1 Øksendal §11.3：带终端约束的随机控制也用乘子法

Øksendal 第 11 章 §11.3 "Stochastic control problems with terminal conditions" 处理的正是本讲 §7.1 的随机版本：控制问题带终端约束。设 $Y^{u}\_{t}$ 为受控扩散，$M = (M\_{1}, \dots, M\_{l}): \mathbb{R}^{n+1} \to \mathbb{R}^{l}$ 为给定连续函数，容许控制集 $\mathcal{K}$ 由终端矩约束定义：

$$
E^{y}\lbrack M\_{i}(Y^{u}\_{T})\rbrack = 0, \qquad i = 1, 2, \dots, l,
$$

目标是 $\Phi(y) = \sup\_{u \in \mathcal{K}} J^{u}(y)$，其中 $J^{u}(y) = E^{y}\lbrack \int\_{0}^{T} F^{u}(Y^{u}\_{t})\, dt + K(Y^{u}\_{T})\rbrack$ [2，§11.3，式 (11.3.1)–(11.3.4)]。处理办法与定理 7.1 一字不差：引入乘子 $\lambda \in \mathbb{R}^{l}$，把终端约束加进目标，得到无约束问题

$$
J^{u}\_{\lambda}(y) = E^{y}\left\lbrack \int\_{0}^{T} F^{u}(Y^{u}\_{t})\, dt + K(Y^{u}\_{T}) + \lambda \cdot M(Y^{u}\_{T}) \right\rbrack, \qquad \Phi\_{\lambda}(y) = \sup\_{u} J^{u}\_{\lambda}(y).
$$

**定理 11.3.1** 若对一切 $\lambda \in \Lambda \subset \mathbb{R}^{l}$ 都能解出无约束问题 $\Phi\_{\lambda}$ 与最优控制 $u^{\ast}\_{\lambda}$，且存在 $\lambda\_{0} \in \Lambda$ 使 $E^{y}\lbrack M(Y^{u^{\ast}\_{\lambda\_{0}}}\_{T})\rbrack = 0$，则 $\Phi(y) := \Phi\_{\lambda\_{0}}(y)$、$u^{\ast} := u^{\ast}\_{\lambda\_{0}}$ 就是原约束问题的解 [2，§11.3，定理 11.3.1，式 (11.3.5)–(11.3.8)]。证明只有一行：由 $u^{\ast}\_{\lambda}$ 的定义，$J^{u^{\ast}\_{\lambda}}\_{\lambda}(y) \geqslant J^{u}\_{\lambda}(y)$ 对一切 $u$ 成立；取 $\lambda = \lambda\_{0}$、$u \in \mathcal{K}$，两边的 $\lambda \cdot M$ 项都为零，于是 $J^{u^{\ast}\_{\lambda\_{0}}}(y) \geqslant J^{u}(y)$。

与定理 7.1 对照有三点值得点名。其一，乘子从一个数变成向量 $\lambda \in \mathbb{R}^{l}$：$l$ 个终端矩约束配 $l$ 个乘子分量，与注 7.3 的多约束情形平行。其二，证明的难度天差地别：随机情形的证明只是 sup 定义的直接推论，而定理 7.1 需要隐函数定理把约束超曲面局部参数化——因为确定性变分里"容许方向"的概念（切空间）需要构造，随机控制里容许集 $\mathcal{K}$ 是直接由矩条件定义的，比较论证不需要切空间。其三，$\lambda$ 问题的 HJB 方程与原问题相同，只差终端条件 $\Phi\_{\lambda} = K + \lambda \cdot M$：乘子进入终端收益，如同定理 7.1 里乘子进入被积函数。Øksendal 在习题 11.11 中给了一个应用实例，可供读者自行演算。

### 4.2 Nualart §2.2.2：对隐式定义的对象求导，导数满足线性方程

本讲的证明里两次出现同一个技巧——**对隐式定义的对象求导，得到的导数满足一个线性化方程**。定理 7.1 的证明中，$\xi(\varepsilon)$ 由 $\Psi(\varepsilon, \tau) = c$ 隐式定义，求导得 $\xi'(0) = -\delta N(u\_{0}, \varphi)$；定理 7.2 中，$U(\tilde{u})$ 由 $M(\tilde{u}, U(\tilde{u})) = 0$ 隐式定义，求导得 (7.7) $U\_{u^{i}} = -M\_{u^{i}}/M\_{u^{N}}$。Nualart §2.2.2 "Weak differentiability of the solution" 给出这一技巧的随机版本：SDE 的解 $X(t)$ 关于噪声的 Malliavin 导数 $D\_{r}X(t)$ 满足以系数梯度为系数的**线性** SDE。

**定理 2.2.1** 设 SDE (2.37) 的系数全局 Lipschitz 且线性增长，则 $X^{i}(t) \in D^{1, \infty}$，且导数 $D^{j}\_{r}X(t)$ 满足线性方程 (2.41)：对 $r \leqslant t$，

$$
D^{j}\_{r}X(t) = A\_{j}(r, X(r)) + \int\_{r}^{t} (\partial\_{k}A^{l}\_{\alpha})(s, X(s))\, D^{j}\_{r}X^{k}(s)\, dW^{\alpha}\_{s} + \int\_{r}^{t} (\partial\_{k}B^{l})(s, X(s))\, D^{j}\_{r}X^{k}(s)\, ds,
$$

对 $r > t$ 有 $D^{j}\_{r}X(t) = 0$；系数光滑有界时（定理 2.2.2）更有 $X^{i}(t) \in D^{\infty}$ [3，§2.2.2，定理 2.2.1、定理 2.2.2，式 (2.41)、(2.53)]。对照本讲：$A$、$B$ 的梯度 $\partial\_{k}A$、$\partial\_{k}B$ 扮演的角色，正是 (7.7) 中 $M\_{u^{i}}/M\_{u^{N}}$ 的角色——约束（或方程）的一阶信息决定了隐式对象的导数所满足的线性方程。第五讲对照节中 SDE 流关于初值的 Jacobian 矩阵 $Y(t)$ 满足同一族线性 SDE（[3，§2.3.1，式 (2.56)、(2.57)]，$D\_{s}X\_{t} = Y(t)Y(s)^{-1}A(X\_{s})$），则是"对初值求导"这一支的对应物。把三处并列：确定性变分里对约束求导得乘子公式，随机分析里对解求导得线性 SDE，手法相同，对象不同。

## 五、金融视角：乘子是约束的影子价格

### 5.1 带约束的组合优化：两个约束，两个乘子

§7.1 注 7.3 的多约束情形在组合优化里每天都在发生。均值–方差问题：

$$
\min\_{w} \frac{1}{2} w^{T}\Sigma w, \qquad \text{s.t. } \mu^{T}w = m, \quad \mathbf{1}^{T}w = 1,
$$

即在目标收益 $m$ 与预算归一两个等式约束下使方差最小。引入两个乘子 $\lambda\_{1}, \lambda\_{2}$，Lagrange 函数为 $\frac{1}{2}w^{T}\Sigma w - \lambda\_{1}(\mu^{T}w - m) - \lambda\_{2}(\mathbf{1}^{T}w - 1)$，一阶条件 $\Sigma w = \lambda\_{1}\mu + \lambda\_{2}\mathbf{1}$ 给出 $w = \Sigma^{-1}(\lambda\_{1}\mu + \lambda\_{2}\mathbf{1})$，代回约束解出 $\lambda = (A^{T}\Sigma^{-1}A)^{-1}b$，其中 $A = \lbrack \mu, \mathbf{1}\rbrack$、$b = (m, 1)^{T}$。这里乘子的经济学含义就是**影子价格**：$\lambda\_{1}$ 度量目标收益 $m$ 提高一个单位时最小方差必须上升多少，$\lambda\_{2}$ 度量预算约束收紧一个单位的代价——与 §1.2 中 $\lambda$ 是 $-\nabla f$ 在法向上的投影完全同构：乘子是目标函数沿约束法向的变化率。风险预算约束、跟踪误差约束、换手率约束都是同类积分型（或求和型）约束，处理方式不变：约束进 Lagrange 函数，乘子进一阶条件。Øksendal §11.3 的终端矩约束则是这套语言的动态版本：要求终端财富的某个矩等于给定值，乘子 $\lambda\_{0}$ 由"无约束最优解恰好满足约束"这一对偶条件定出。

### 5.2 变分不等式就是美式期权的形状

§7.3 的障碍问题在金融里有一个孪生兄弟：美式期权。期权价值 $V$ 不得低于立即行权的收益 $g$（障碍），在不行权区域满足 Black-Scholes 型 PDE，在行权区域 $V = g$；合起来正是变分不等式：$V \geqslant g$，$(-\partial\_{t} - \mathcal{L})V \geqslant 0$，$(V - g) \cdot ((-\partial\_{t} - \mathcal{L})V) = 0$（互补松弛）。接触集 $\lbrace V = g \rbrace$ 是提前行权区域，它的边界是自由边界——与 §3.2 的薄膜接触集逐字对应。本系列美式期权例讲（[2026-11-03](2026-11-03-DrX-american-option-variational-inequality.html)）从变分不等式与自由边界的角度处理永久美式看跌期权，那里的闭式解 $S^{\ast} = 71.43$、$V(100) = 12.32$（$r = 5.00\%$、$\sigma = 20.00\%$、$K = 100.00$）正是障碍问题"接触集边界可显式定出"的特例。本讲 §7.3 提供了这套方法的变分学源头：单侧变分生出不等式，不等式生出自由边界。

## 六、小结与自测习题

**小结。**（1）等周问题是积分型约束 $N(u) = c$ 下的极值问题；有限维的 Lagrange 乘子法（$\nabla f + \lambda\nabla g = 0$，$\lambda$ 为法向投影）搬到泛函上即定理 7.1：非退化条件 $\delta N(u\_{0}, \varphi\_{0}) \ne 0$ 保证隐函数定理可用，调整后泛函 $Q = I + \lambda N$ 的 E-L 方程 (7.1) 是必要条件；多约束时乘子个数与约束个数相同（注 7.3）。（2）例 7.1 续：定长封闭曲线中圆围成最大面积，半径 $r = l/(2\pi)$；例 7.2：Dirichlet 能量在加权 $L^{2}$ 约束下的极小点是特征函数，乘子 $\lambda = \int\_{\Omega} |\nabla u\_{0}|^{2}\, dx$ 就是特征值。（3）逐点约束 $M(u) = 0$ 下乘子升级为函数 $\lambda(x)$（定理 7.2）：局部由隐函数定理解出 $u^{N} = U(\tilde{u})$，约化泛函的 E-L 方程经恒等式 (7.5) 的抵消化为 (7.6)，再由 (7.7)、(7.8) 读出 $\lambda$，有限覆盖粘接成整体连续函数；非完整约束（依赖 $p$）超出乘子法的范围，通向最优控制。（4）三个例子各有其意：球面测地线（大圆，两行证明）、斜面质点（$\lambda = g/2$ 是约束反力）、到球面的调和映射（$-\Delta u = u|\nabla u|^{2}$，$\lambda(x) = |\nabla u(x)|^{2}$ 为能量密度）。（5）变分不等式：凸集上的单侧变分使方向导数只有不等式 $\delta I(u, v-u) \geqslant 0$；障碍问题中非接触集内 $-\Delta u = f$、接触集内 $u = \psi$，接触集边界是自由边界——与美式期权行权边界同构。（6）随机对应：Øksendal §11.3 用乘子法处理带终端矩约束的随机控制（定理 11.3.1）；Nualart §2.2.2 中 Malliavin 导数满足线性 SDE，是本讲两处"对隐式定义的对象求导"的概率版本。下一讲（[第八讲](2026-11-14-DrX-variational-lecture-08.html)）进入守恒律与 Noether 定理：变分问题的对称性如何生出守恒量，而带约束的系统里乘子与对称性又如何相互作用。

**习题 1（原书习题 1）** 求 $\min\lbrace I(u) \mid u \in C^{1}\lbrack 0, 1\rbrack, u(0) = 0, u(1) = 2, N(u) = L \rbrace$，其中 $I(u) = \int\_{0}^{1} \dot{u}^{2}(t)\, dt$，$N(u) = \int\_{0}^{1} u(t)\, dt$。

**习题 2（原书习题 2，Dido 问题）** 求 $\max\lbrace I(u) \mid u \in C^{1}\_{0}(0, b), N(u) = L \rbrace$，其中 $I(u) = \int\_{0}^{b} u(t)\, dt$，$N(u) = \int\_{0}^{b} (1 + \dot{u}(t)^{2})^{1/2}\, dt$。

**习题 3（自编：验证例 7.2 的乘子公式）** 设 $u\_{0} \in C^{1}\_{0}(\Omega)$ 满足 $-\Delta u\_{0} = \lambda q u\_{0}$ 与 $\int\_{\Omega} q(x)|u\_{0}(x)|^{2}\, dx = 1$，证明 $\lambda = \int\_{\Omega} |\nabla u\_{0}(x)|^{2}\, dx \ne 0$，并说明为什么 $\lambda > 0$。

**习题 4（原书习题 4）** 求泛函 $I(u) = \int\_{0}^{1} (\dot{u}\_{1}^{2} + \dot{u}\_{2}^{2})\, dt$ 在逐点约束 $u\_{2}^{2} + (u\_{1} - t) = 0$ 下的极值，其中 $(u\_{1}, u\_{2}) \in C^{1}\_{0}((0, 1), \mathbb{R}^{2})$。写出调整后泛函的 E-L 方程组，消去 $\lambda(t)$ 得到只含 $u\_{2}$ 的方程，并讨论容许集是否非空。

**参考答案要点。**
1. 调整后被积函数 $Q = \dot{u}^{2} + \lambda u$，E-L 方程 $\lambda - \frac{d}{dt}(2\dot{u}) = 0$，即 $\ddot{u} = \lambda/2$，通解 $u(t) = \lambda t^{2}/4 + At + B$。由 $u(0) = 0$ 得 $B = 0$；由 $u(1) = 2$ 与 $N(u) = \lambda/12 + A/2 = L$ 解出 $\lambda = 24(1 - L)$，$A = 6L - 4$，故极小点为 $u(t) = 6(1 - L)t^{2} + (6L - 4)t$，最小值 $I\_{\min} = 12(1 - L)^{2} + 4.00$。检验：$L = 1.00$ 时 $\lambda = 0.00$，$u(t) = 2t$，$I = 4.00$，回到无约束极小点（直线 $u = 2t$ 的平均值恰为 $1.00$），与乘子为零一致。
2. 调整后 $Q = u + \lambda\sqrt{1 + \dot{u}^{2}}$，E-L 方程 $1 - \lambda\frac{d}{dt}\big(\dot{u}/\sqrt{1 + \dot{u}^{2}}\big) = 0$，积分得 $\dot{u}/\sqrt{1 + \dot{u}^{2}} = (t - a)/\lambda$，即 $(t - a)^{2} + (u - c)^{2} = R^{2}$（圆弧）。由 $u(0) = u(b) = 0$ 得圆心横坐标 $a = b/2$，$R^{2} = b^{2}/4 + c^{2}$；弧长 $L = 2R\arcsin(b/(2R))$ 定出 $c$。特别地，$L = \pi b/2$ 时 $c = 0$，解为半圆，面积 $I = \pi b^{2}/8$。
3. 方程两边乘 $u\_{0}$ 并在 $\Omega$ 上积分：左端 $\int\_{\Omega} (-\Delta u\_{0})u\_{0}\, dx = \int\_{\Omega} |\nabla u\_{0}|^{2}\, dx$（分部积分，$u\_{0} \in C^{1}\_{0}$ 使边界项消失）；右端 $\lambda\int\_{\Omega} q u\_{0}^{2}\, dx = \lambda \cdot 1 = \lambda$。故 $\lambda = \int\_{\Omega} |\nabla u\_{0}|^{2}\, dx$；又 $u\_{0}$ 不恒为零（约束积分为 $1$），故积分严格大于 $0$，$\lambda > 0$。
4. 约束 $M = u\_{2}^{2} + u\_{1} - t = 0$ 逐点成立，乘子为函数 $\lambda(t)$：$Q = \dot{u}\_{1}^{2} + \dot{u}\_{2}^{2} + \lambda(t)(u\_{2}^{2} + u\_{1} - t)$，E-L 方程组为 $\lambda(t) = 2\ddot{u}\_{1}$、$2\lambda(t)u\_{2} = 2\ddot{u}\_{2}$，即 $\ddot{u}\_{2} = \lambda(t)u\_{2}$。对约束求导两次：$\ddot{u}\_{1} = -2\dot{u}\_{2}^{2} - 2u\_{2}\ddot{u}\_{2}$，代入消去 $\lambda$ 得只含 $u\_{2}$ 的方程 $\ddot{u}\_{2}(1 + 4u\_{2}^{2}) = -4u\_{2}\dot{u}\_{2}^{2}$。注意：按题面字义，$C^{1}\_{0}$ 要求 $u\_{1}, u\_{2}$ 在端点附近为零，但约束在 $t \to 1$ 时给出 $u\_{2}^{2} + u\_{1} - t \to -1 \ne 0$，故容许集为空；本题的训练点在写出逐点约束的 E-L 方程组（$\lambda$ 为 $t$ 的函数），而不在求解。

## 参考文献

[1] 张恭庆. 变分学讲义. 北京: 高等教育出版社, 2011. ISBN 978-7-04-031958-3.（第七讲，pp. 91–105）

[2] Øksendal, B. Stochastic Differential Equations: An Introduction with Applications. 5th edition. Berlin: Springer, 1998.（§11.3）

[3] Nualart, D. The Malliavin Calculus and Related Topics. 2nd edition. Berlin: Springer, 2006.（§2.2.2，定理 2.2.1、定理 2.2.2；§2.3.1，式 (2.56)、(2.57)）
