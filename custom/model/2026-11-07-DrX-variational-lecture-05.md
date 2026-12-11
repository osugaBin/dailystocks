# DrX-张恭庆《变分学讲义》第五讲：Hamilton-Jacobi 理论——程函、Legendre 变换与完全积分

**DrX Quantitative Research** · 2026年11月7日

[第四讲](2026-11-07-DrX-variational-lecture-04.html)把极值曲线嵌入 Mayer 场，用 Hilbert 不变积分给出了强极小的充分性；那里的核心对象是一个闭的 1-形式 $\omega$。闭形式的原函数就是本讲的第一个主角——程函。本讲按张恭庆《变分学讲义》第五讲（[1]，pp. 61–73）逐节展开：§5.1 由不变积分定义程函并写出 Carathéodory 方程组；§5.2 系统地讲 Legendre 变换（几何、性质、两个例子），这是把方向场 $\psi$ 从方程组中消去的工具；§5.3 用它把 Euler-Lagrange 方程改写成 Hamilton 方程组，并指出 Poincaré-Cartan 形式正是 Hilbert 不变积分换了坐标的写法；§5.4 消去 $\psi$ 得到 Hamilton-Jacobi 方程，并以几何光学为算例；§5.5 反过来：Jacobi 定理说，一个 H-J 方程的完全积分只要对参数求导，就能生成 Hamilton 方程组的通解。最后一节是两本英文书的对应物：Øksendal 的 HJB 方程是 H-J 方程的随机版，Nualart 里 SDE 流对初值的求导则是 Jacobi 定理"对参数求导"思想的概率化身。本讲也是经典变分学部分（第一至八讲）的一座桥：它把前面四讲的场论语言整体翻译成力学的 Hamilton 语言，而后者正是随机控制的出发点。

## 一、程函与 Carathéodory 方程组

设 Lagrange 函数 $L: J \times \mathbb{R}^{N} \times \mathbb{R}^{N} \to \mathbb{R}^{1}$，泛函 $I(u) = \int\_{J} L(t, u(t), \dot{u}(t))\, dt$。第四讲中，对极值场 $(\Omega, \psi)$ 有 1-形式

$$
\omega = \langle L\_{p}(t, u, \psi(t, u)), du\rangle - \big(\langle\psi(t, u), L\_{p}(t, u, \psi(t, u))\rangle - L(t, u, \psi(t, u))\big) dt,
$$

而 $(\Omega, \psi)$ 是 Mayer 场的充要条件是 $\omega$ 为闭形式。闭形式在单连通区域上是恰当形式，即存在单值函数 $g$ 使 $dg = \omega$：

$$
g(t, u) - g(t\_{0}, u\_{0}) = \int\_{\gamma} \omega, \tag{5.1}
$$

其中 $\gamma$ 是连接 $(t\_{0}, u\_{0})$ 与 $(t, u)$ 的任意曲线（路径无关性正是闭性的推论）。这个 $g$ 称为**程函**（eikonal）[1，§5.1]。

**注 5.1 的核对：程函差就是作用量。** 沿一条极值曲线 $\gamma = (t, u(t))$ 有 $\dot{u}(t) = \psi(t, u(t))$，即 $du = \psi\, dt$，代入 $\omega$ 的积分：第一项给 $\int\_{J} \langle L\_{p}, \dot{u}\rangle dt$，第二项给 $-\int\_{J} [\langle\dot{u}, L\_{p}\rangle - L] dt$，两个内积项恰好抵消，剩下

$$
g(t\_{2}, u(t\_{2})) - g(t\_{1}, u(t\_{1})) = \int\_{J} L(t, u(t), \dot{u}(t))\, dt.
$$

所以程函是"沿场中极值曲线累积的作用量"的位函数：它把逐条曲线上的积分变成一个定义在 $\Omega$ 上的函数在两点的差。光学解释随之而来：当 $L$ 表示光传播的瞬时路程除以速度时，上式右端是从一点到另一点的传播时间，于是同一束光线的等时面（波阵面）就是程函的等值面 $g(t, u) = \mathrm{const}$[1，§5.1，注 5.1]。这个图像在 §5.4 的例 5.4 中会变成严格的方程。

把 $dg = \omega$ 按分量读出来，程函满足 **Carathéodory 方程组**

$$
\nabla\_{u} g(t, u) = L\_{p}(t, u, \psi(t, u)), \qquad \partial\_{t} g(t, u) = L(t, u, \psi(t, u)) - \langle\psi(t, u), L\_{p}(t, u, \psi(t, u))\rangle. \tag{5.2}
$$

> **补充讲解：本讲的全部工作是"消去 $\psi$"。** 方程组 (5.2) 里有两个未知量：函数 $g$ 与方向场 $\psi$。第一式说 $\nabla\_{u} g$ 是 $L$ 关于速度变量的梯度在 $\psi$ 处的取值——如果映射 $p \mapsto L\_{p}(t, u, p)$ 可逆，就可以由 $\nabla\_{u} g$ 反解出 $\psi$，再代入第二式，得到只含 $g$ 的一个一阶偏微分方程。实现这一步的正是下一节的 Legendre 变换：它把"由梯度反解变量"这件事做成一套完整的对偶理论。反过来，一旦有了 $g$，方向场与极值曲线也随之恢复——这是 §5.5 的方向。

## 二、Legendre 变换

### 2.1 定义与几何：曲线由它的切线族决定

先看一维。设 $f \in C^{2}(\mathbb{R}^{1}, \mathbb{R}^{1})$，导数 $f'$ 有反函数 $\psi$。记 $x = \psi(\xi)$（即 $\xi = f'(x)$），称

$$
f^{\ast}(\xi) = \xi x - f(x) = \xi\psi(\xi) - f \circ \psi(\xi)
$$

为 $f$ 的 **Legendre 变换**。多元版本逐字平行：设 $f \in C^{2}(\mathbb{R}^{N}, \mathbb{R}^{1})$，梯度映射 $\xi = \nabla f(x)$ 有逆映射 $\psi$，则 $f^{\ast}(\xi) = \langle\xi, x\rangle - f(x)$，$x = \psi(\xi)$[1，§5.2]。

几何意义看切超平面。图像 $G = \lbrace (x, y) \mid y = f(x) \rbrace$ 在 $P = (x, f(x))$ 处的切超平面是 $\lbrace (\alpha, \beta) \mid \beta - f(x) = \langle\nabla f(x), \alpha - x\rangle \rbrace$。把它整理成"截距形式"：超平面上任意点 $Q = (\alpha, \beta)$ 满足

$$
\beta - \langle\xi, \alpha\rangle = f(x) - \langle\nabla f(x), x\rangle = -f^{\ast}(\xi).
$$

即：斜率为 $\xi$ 的那张切超平面，在 $\beta$ 轴上的截距恰好是 $-f^{\ast}(\xi)$（见原书图 5.1）[1，§5.2]。于是 $f^{\ast}$ 是"用切超平面的（斜率， 截距）坐标重新编码 $f$"：一张曲面是它全部切超平面的包络，给定每张切超平面的斜率与截距就能把曲面重建出来——点坐标描述与切超平面描述是同一对象的两套坐标，Legendre 变换就是两套坐标之间的字典。一维时这句话最直观：曲线是它的切线的包络，$f^{\ast}(\xi)$ 记录斜率为 $\xi$ 的切线的纵截距（取负号）。

![图 5.1](fig-5.1.png)

**图 5.1。** Legendre 变换：斜率为 $\xi$ 的切超平面在 $\beta$ 轴上的截距是 $-f^{\ast}(\xi)$。

### 2.2 三条性质

**(1) 正则性保持，且梯度互为反函数。** 关键计算是对定义式求梯度：由 $\xi = \nabla f(\psi(\xi))$，

$$
\nabla f^{\ast}(\xi) = \psi(\xi) + \langle\xi, \nabla\psi(\xi)\rangle - \langle\nabla f(\psi(\xi)), \nabla\psi(\xi)\rangle = \psi(\xi),
$$

中间两项因 $\nabla f(\psi(\xi)) = \xi$ 而抵消。结论是 $\nabla f^{\ast} = \psi = (\nabla f)^{-1}$：**$f$ 与 $f^{\ast}$ 的梯度映射互为反函数**。由此 $f \in C^{s}$（$s \ge 2$）蕴含 $\psi \in C^{s-1}$，再由 $\nabla f^{\ast} = \psi$ 升回 $f^{\ast} \in C^{s}$[1，§5.2，性质 (1)]（按：原书证明末句"$f \in C^{s}$"应为"$f^{\ast} \in C^{s}$"之误）。

**(2) 对合：$f^{\ast\ast} = f$。** 由 (1)，对 $f^{\ast}$ 再作变换时梯度映射是 $\nabla f^{\ast}$，其反函数是 $\nabla f$，于是 $f^{\ast\ast}(x) = \langle\xi, x\rangle - f^{\ast}(\xi) = f(x)$，其中 $\xi$ 由 $x = \nabla f^{\ast}(\xi)$ 定。对称地写出来就是恒等式

$$
f(x) + f^{\ast}(\xi) = \langle\xi, x\rangle, \qquad \xi = \nabla f(x), \quad x = \nabla f^{\ast}(\xi),
$$

即在"梯度对应"的点对上，内积恰好被两个函数值瓜分。对凸函数，这正是 Young 不等式 $f(x) + f^{\ast}(\xi) \ge \langle\xi, x\rangle$ 的等号情形——不等式版本将在本讲习题 2 与 §六的 sup 形式中回来。

**(3) Hessian 互为逆矩阵。** 把恒等式 $x = \nabla f^{\ast}(\nabla f(x))$ 两边求导，链式法则给出单位矩阵的分解

$$
I = D^{2} f^{\ast}(\xi)\big|\_{\xi = \nabla f(x)} \cdot D^{2} f(x),
$$

即对应点处的两个 Hessian 矩阵互逆 [1，§5.2，性质 (3)]。两个推论值得单独点名：其一，**凸性保持**——正定矩阵的逆仍正定，故 $D^{2} f(x) > 0$ 当且仅当 $D^{2} f^{\ast}(\xi) > 0$，严格凸性在 Legendre 变换下自对偶；其二，特征值互为倒数：$f$ 在某方向上"弯得越厉害"，$f^{\ast}$ 在对偶方向上弯得越平。第三讲里 $L\_{pp}$ 的正定性（严格 Legendre 条件）控制极小性，这里它控制对偶变换的可逆与正则——同一个矩阵，两种角色。

### 2.3 两个例子

**例 5.1（幂函数）** 设 $f(x) = x^{p}/p$，$p > 1$，$x > 0$。则 $\xi = f'(x) = x^{p-1}$，反解 $x = \xi^{1/(p-1)}$。由定义直接算：$\xi x = \xi^{1 + 1/(p-1)} = \xi^{p'}$，$f(x) = x^{p}/p = \xi^{p/(p-1)}/p = \xi^{p'}/p$，其中 $p' = p/(p-1)$ 是由 $1/p + 1/p' = 1$ 定的共轭指数。两项相减并用 $1 - 1/p = 1/p'$：

$$
f^{\ast}(\xi) = \frac{1}{p'}\, \xi^{p'}.
$$

（按：原书例 5.1 印作 $\frac{1}{p'}\xi^{1/p'}$，指数 $1/p'$ 疑为 $p'$ 之误植；上式为按定义核算的结果。）自检：$p = p' = 2$ 时 $f(x) = x^{2}/2$ 自共轭，与下例 $A = I$ 的情形一致。这对共轭幂函数是 $L^{p}$–$L^{p'}$ 对偶与 Young 不等式 $ab \le a^{p}/p + b^{p'}/p'$ 的来源——性质 (2) 的恒等式在标量情形的化身 [1，§5.2，例 5.1]。

**例 5.2（二次型）** 设 $A = (a\_{ij})$ 对称可逆，$f(x) = \frac{1}{2}(Ax, x)$。则 $\xi = \nabla f(x) = Ax$，反解 $x = A^{-1}\xi$，于是

$$
f^{\ast}(\xi) = \langle A^{-1}\xi, \xi\rangle - \frac{1}{2}\langle\xi, A^{-1}\xi\rangle = \frac{1}{2}\langle A^{-1}\xi, \xi\rangle.
$$

二次型的 Legendre 变换是逆矩阵的二次型 [1，§5.2，例 5.2]。记住这个例子：§5.3 的例 5.3 里动能的 Legendre 变换就是它，$A$ 是质量矩阵，$A^{-1}$ 出现在 Hamilton 函数的动能项中。

## 三、Hamilton 方程组

### 3.1 从 $L$ 到 $H$：对速度变量作 Legendre 变换

设 $L \in C^{2}$，并假设

$$
\det\big(L\_{p\_{i} p\_{j}}(t, u, p)\big) \ne 0.
$$

这正是第三讲严格 Legendre 条件的非退化形式：它保证映射 $p \mapsto L\_{p}(t, u, p)$ 局部可逆。令 $\xi\_{i} = L\_{p\_{i}}(t, u, p)$，由隐函数定理解出 $p\_{i} = \varphi\_{i}(t, u, \xi)$。固定 $(t, u)$，把 $L$ 看作 $p$ 的函数作 Legendre 变换，定义 **Hamilton 函数**

$$
H(t, u, \xi) := L^{\ast}(t, u, \xi) = \sum\_{i=1}^{N} \xi\_{i} p\_{i} - L(t, u, p)\big|\_{p = \varphi(t, u, \xi)}. \tag{5.3}
$$

由对合性，$L$ 也是 $H$ 的 Legendre 变换 [1，§5.3]。

对 (5.3) 两边取微分是全讲最要紧的一次计算。设 $L \in C^{3}$。微分 $\langle\xi, p\rangle - L(t, u, p)$，其中 $p$ 经 $\varphi$ 依赖于 $(t, u, \xi)$：

$$
dH = \langle\xi, dp\rangle + \langle p, d\xi\rangle - L\_{t}\, dt - \langle L\_{u}, du\rangle - \langle L\_{p}, dp\rangle.
$$

但 $\langle\xi, dp\rangle$ 与 $\langle L\_{p}, dp\rangle$ 因 $\xi = L\_{p}$ 逐项抵消——这正是 Legendre 变换的定义性抵消，与 §2.2 性质 (1) 的计算同源。剩下的项按 $dt$、$du$、$d\xi$ 归类，读出三组关系：

$$
H\_{\xi}(t, u, \xi) = p, \qquad H\_{u}(t, u, \xi) + L\_{u}(t, u, p) = 0, \qquad H\_{t}(t, u, \xi) + L\_{t}(t, u, p) = 0.
$$

特别地 $H\_{\xi} = p$ 就是反函数关系 $p = \varphi(t, u, \xi)$，与 §2.2 的 $\nabla f^{\ast} = (\nabla f)^{-1}$ 一字不差。

### 3.2 正规方程组与等价性

E-L 方程是二阶方程 $\frac{d}{dt} L\_{p}(t, u, \dot{u}) - L\_{u}(t, u, \dot{u}) = 0$。取它的一条解 $u(t)$，令 $p(t) = \dot{u}(t)$、$\xi(t) = L\_{p}(t, u(t), p(t))$。一方面

$$
\dot{\xi}(t) = \frac{d}{dt} L\_{p}(t, u(t), \dot{u}(t)) = L\_{u}(t, u(t), p(t)) = -H\_{u}(t, u(t), \xi(t)),
$$

另一方面 $\dot{u}(t) = p(t) = H\_{\xi}(t, u(t), \xi(t))$。即 $(u(t), \xi(t))$ 满足 **Hamilton 方程组**（正规方程组，简称 H-S）

$$
\boxed{\dot{\xi}(t) = -H\_{u}(t, u(t), \xi(t)), \qquad \dot{u}(t) = H\_{\xi}(t, u(t), \xi(t)).} \tag{5.4}
$$

反之，给定 H-S 的解 $(u(t), \xi(t))$，令 $p(t) = \dot{u}(t)$，由 $\xi(t) = L\_{p}(t, u(t), p(t))$ 及 $\dot{\xi} = -H\_{u} = L\_{u}$ 立得 $\frac{d}{dt} L\_{p}(t, u, \dot{u}) = L\_{u}(t, u, p)$，即 $u$ 是 E-L 的解。于是有干净的一一对应 $\text{E-L} \longleftrightarrow \text{H-S}$，桥梁是 $(u, p) \leftrightarrow (u, L\_{p}(t, u, p))$[1，§5.3]。二阶方程被换成一阶方程组，代价是变量翻倍：$(u, \xi)$ 生活的 $2N$ 维相空间取代了 $u$ 的构形空间。

### 3.3 变分原理、Poincaré-Cartan 形式，与一条警告

H-S 本身也是一个泛函的 E-L 方程：把 $(u, \xi)$ 都看作未知函数，泛函

$$
F(u, \xi) = \int\_{J} \big[\langle\dot{u}(t), \xi(t)\rangle - H(t, u(t), \xi(t))\big] dt
$$

分别对 $\xi$、$u$ 变分，给出的正是 (5.4) 的两个方程。与它相应的 1-形式

$$
\alpha = \xi\, du - H\, dt
$$

称为 **Poincaré-Cartan 积分不变量**。由对合性有恒等式

$$
L(t, u(t), \dot{u}(t)) = \langle\dot{u}(t), \xi(t)\rangle - H(t, u(t), \xi(t)), \tag{5.5}
$$

可见 $F$ 与原来的 $I$ 是同一个被积函数在两套变量下的写法；而把 $\xi = L\_{p}$、$H = \langle\psi, L\_{p}\rangle - L$ 代回，$\alpha$ 恰好就是第四讲 Hilbert 不变积分的 1-形式 $\omega$。所以 Poincaré-Cartan 不变量不是新对象：**它就是 Hilbert 不变积分在 Legendre 坐标下的面貌**，第四讲的场论与本讲的 Hamilton 理论在这一点上严丝合缝 [1，§5.3]。

> **警告：$F$ 不是极小化问题。** 被积函数中 $\langle\dot{u}, \xi\rangle$ 关于 $\xi$ 是一次的，$F(u, \xi)$ 关于 $\xi$ 无下界，不可能有最小值；H-S 的解只是 $F$ 的临界点（驻点）。这与第二、三讲的基调形成对照：Hamilton 力学是一个**驻定原理**而非极小原理。把 H-S 的解说成"使作用量最小"在一般情形是错误的；真正的不变结构不是极小性，而是下一段的等值面守恒与 §5.4 的 PDE。

### 3.4 例 5.3 与定理 5.1：能量守恒

**例 5.3（质点组）** 回到第二讲例 2.1：$L(t, q, p) = T(p) - V(q)$，动能 $T(p) = \frac{1}{2}\sum\_{i,j} a\_{ij} p\_{i} p\_{j}$。对 $p$ 作 Legendre 变换就是例 5.2（$A = (a\_{ij})$，逆矩阵记 $(a^{ij})$）：

$$
H(q, \xi) = \frac{1}{2} \sum\_{i,j=1}^{N} a^{ij} \xi\_{i} \xi\_{j} + V(q),
$$

它就是质点组的总能量（动能以动量 $\xi$ 写出，加上势能）。相应的 H-S 是 $\dot{\xi}\_{i} = -\partial\_{q\_{i}} V(q)$、$\dot{q}\_{i} = \sum\_{j} a^{ij} \xi\_{j}$——牛顿方程的一阶形态 [1，§5.3，例 5.3]。

**定理 5.1** 设 $H$ 不依赖于 $t$。则 H-S 的每条解曲线 $\lbrace (t, u(t), \xi(t)) \rbrace$ 保持在 $H$ 的同一个等值面 $H^{-1}(c)$ 上。证明只有一行：沿解曲线求导，

$$
\frac{d}{dt} H(u(t), \xi(t)) = \langle H\_{u}, \dot{u}\rangle + \langle H\_{\xi}, \dot{\xi}\rangle = \langle H\_{u}, H\_{\xi}\rangle - \langle H\_{\xi}, H\_{u}\rangle = 0. \quad \square
$$

套到例 5.3 上，这就是运动过程中的能量守恒 [1，§5.3，定理 5.1]。注意证明的结构：守恒来自 $H$ 同时生成两个方程且符号相反——Hamilton 结构自带这个反对称性，它是辛几何的胚胎，本课程范围内点到为止。

## 四、Hamilton-Jacobi 方程

### 4.1 导出：把 $\psi$ 从 Carathéodory 方程组中消去

给定 Hamilton 函数 $H(t, u, \xi)$，一阶偏微分方程

$$
\boxed{\partial\_{t} S(t, u) + H(t, u, \nabla\_{u} S(t, u)) = 0} \tag{5.6}
$$

称为 **Hamilton-Jacobi 方程**（H-J 方程），$S = S(t, u)$ 是 $N + 1$ 个变量的未知函数 [1，§5.4]。它在经典力学与量子力学中都是基本方程。它从哪里来？回到 (5.2)：在 Mayer 场上程函 $g$ 满足 $\nabla\_{u} g = L\_{p}(t, u, \psi)$ 与 $g\_{t} = L - \langle\psi, L\_{p}\rangle$。按 §3 的记号令 $\xi := \nabla\_{u} g(t, u) = L\_{p}(t, u, \psi(t, u))$，则反解出的速度就是 $\psi$ 本人，第二式右端改写为

$$
g\_{t} = L(t, u, \psi) - \langle\psi, \xi\rangle = -H(t, u, \xi) = -H(t, u, \nabla\_{u} g(t, u)),
$$

即 $g$ 满足 H-J 方程。这一步就是 §一 预告的"消去 $\psi$"：Legendre 变换把 Carathéodory 的**方程组**压缩成了一个 **PDE**。同时方向场可以找回：$\psi(t, u) = H\_{\xi}(t, u, \nabla\_{u} g(t, u))$（因 $H\_{\xi} = p$），沿它的积分曲线就是极值曲线。

反方向同样成立：任取初值解 H-S 得一族轨道 $(u(t), \xi(t))$，令 $p(t) = H\_{\xi}(t, u(t), \xi(t))$ 得 E-L 的解，再由 (5.5) 写出 $L$ 并积分，$g(t, u(t)) - g(t\_{0}, u(t\_{0})) = \int\_{t\_{0}}^{t} L\, dt$ 给出 H-J 的解 [1，§5.4]。于是一幅对偶图景成形：**H-S 是常微分方程组，H-J 是偏微分方程；前者沿轨道逐条走，后者的一个解同时编码一整族轨道。** H-S 的轨道在 PDE 理论中称为 H-J 方程的特征线——§5.5 将证明，编码可以反向解码：从一个足够丰富的 H-J 解族能把全部轨道读出来。

### 4.2 例 5.4：几何光学与程函方程

设介质中点 $(t, u)$ 处的密度为 $\rho(t, u)$，以真空光速为单位、该点光速为 $1/\rho(t, u)$。相应的 Lagrange 函数是 $L(t, u, p) = \rho(t, u)\sqrt{1 + p^{2}}$（弧长型，与第一讲的最速降线、第二讲的弧长例同族）。逐步算：$\xi = L\_{p} = \rho p / \sqrt{1 + p^{2}}$；反解 $p = \xi / \sqrt{\rho^{2} - \xi^{2}}$（注意 $|\xi| < \rho$）；再算 $H = p\xi - L$：由 $1 + p^{2} = \rho^{2}/(\rho^{2} - \xi^{2})$ 得 $L = \rho^{2}/\sqrt{\rho^{2} - \xi^{2}}$，$p\xi = \xi^{2}/\sqrt{\rho^{2} - \xi^{2}}$，相减得

$$
H(t, u, \xi) = -\sqrt{\rho^{2} - \xi^{2}}.
$$

于是程函满足 **程函方程**

$$
g\_{t} = \sqrt{\rho^{2} - |\nabla\_{u} g|^{2}}, \qquad \text{即} \qquad g\_{t}^{2} + |\nabla\_{u} g|^{2} = \rho^{2},
$$

这是一个 H-J 方程；$g(t, u) = \mathrm{const}$ 是光的波阵面。方向场为 $\psi(t, u) = H\_{\xi}(t, u, \nabla\_{u} g) = \nabla\_{u} g \, / \, \partial\_{t} g$，其积分曲线在 $(t, u)$ 空间中的切方向 $(\dot{t}, \dot{u}) = (1, \psi)$ 正比于 $(g\_{t}, \nabla\_{u} g)$，即波阵面的法方向——结论是物理学的那句老话："**光线垂直于波阵面**" [1，§5.4，例 5.4]。

> **补充讲解：与 Fermat 原理和 $|\nabla S| = n/c$ 的衔接。** 第一讲把 Fermat 原理列为变分问题的源头之一：光线是光程泛函 $\int n\, ds$ 的极值曲线。在时间无关的几何光学中，波阵面改由光程函数 $S(u)$ 的等值面给出，程函方程取教科书上常见的形式 $|\nabla S| = n(u)/c$（$n$ 为折射率，$c$ 为真空光速；本讲单位制 $c = 1$、$\rho$ 即折射率时与上式同源，只是把时间变量换成了光程标度）。本讲的贡献在于把这条原理放进统一框架：Fermat 原理给出光线的 **ODE**（E-L 方程），程函方程给出波阵面的 **PDE**，两者由 H-J 理论互译——波阵面族的法线场恰好是光线场。这也是"程函"这个译名（eikonal，源自希腊语 eikon，影像）的来历。

## 五、完全积分与 Jacobi 定理

§4 是"H-S 的轨道族 $\Rightarrow$ H-J 的解"。本节是逆命题，而且更强：**一个** H-J 的解族（带够参数）就能生成 H-S 的**全部**轨道，办法只是对参数求导。

**定义 5.1（完全积分）** 设 $g = g(t, u\_{1}, \dots, u\_{N}; \lambda\_{1}, \dots, \lambda\_{N})$ 是 H-J 方程的一族解，依赖于 $N$ 个独立参数 $\lambda \in \Lambda \subset \mathbb{R}^{N}$。若

$$
\det\big(g\_{u\_{i} \lambda\_{j}}\big) \ne 0,
$$

则称它为 H-J 方程的一个**完全积分** [1，§5.5，定义 5.1]。条件的含义是：参数 $\lambda$ 真实地进入动量 $p = \nabla\_{u} g$——映射 $\lambda \mapsto \nabla\_{u} g(t, u, \lambda)$ 局部可逆，$N$ 个参数一天也不缺。

**定理 5.2（Jacobi）** 设 $C^{2}$ 函数 $g(t, u; \lambda)$ 是 H-J 方程的完全积分。定义依赖于 $2N$ 个参数 $(\alpha, \beta)$ 的函数 $u = U(t, \alpha, \beta)$、$p = P(t, \alpha, \beta)$ 为方程组

$$
g\_{\alpha\_{i}}\big(t, U(t, \alpha, \beta), \alpha\big) = -\beta\_{i}, \qquad P\_{i}(t, \alpha, \beta) = g\_{u\_{i}}\big(t, U(t, \alpha, \beta), \alpha\big), \quad i = 1, \dots, N, \tag{5.7}
$$

的解（自 (5.7) 起原书把参数 $\lambda$ 改记为 $\alpha$）。则 $(U, P)$ 是 Hamilton 方程组的一族解 [1，§5.5，定理 5.2]。

**证明骨架（两步，都是"对 H-J 方程求导再比较"）。**

第一步（得到 $\dot{U} = H\_{\xi}$）。把 H-J 方程 $g\_{t} + H(t, u, \nabla\_{u} g) = 0$ 对参数 $\alpha\_{i}$ 求导，链式法则给出

$$
g\_{t, \alpha\_{i}} + \sum\_{k=1}^{N} H\_{\xi\_{k}}\big(t, u, \nabla\_{u} g\big)\, g\_{\alpha\_{i}, u\_{k}} = 0.
$$

代入 $u = U(t, \alpha, \beta)$（此时 $\nabla\_{u} g$ 即 $P$），得恒等式 (5.8)。另一方面，把 (5.7) 第一式对 $t$ 求导：左端是复合函数 $g\_{\alpha\_{i}}(t, U(t), \alpha)$，给出

$$
g\_{t, \alpha\_{i}}\big(t, U, \alpha\big) + \sum\_{k=1}^{N} g\_{\alpha\_{i}, u\_{k}}\big(t, U, \alpha\big)\, \dot{U}\_{k} = 0, \tag{5.9}
$$

两式相减，$g\_{t,\alpha\_{i}}$ 消去，剩下 $\sum\_{k} \big[\dot{U}\_{k} - H\_{\xi\_{k}}(t, U, P)\big] g\_{\alpha\_{i}, u\_{k}} = 0$ 对一切 $i$ 成立。矩阵 $\big(g\_{\alpha\_{i}, u\_{k}}\big)$ 正是定义 5.1 中那个矩阵（转置），可逆，于是每个括号为零：$\dot{U}\_{k} = H\_{\xi\_{k}}(t, U, P)$。这是 H-S 的一半方程。注意完全积分的非退化条件在这里是不可替代的——没有它，相减之后什么也推不出来。

第二步（得到 $\dot{P} = -H\_{u}$）。把 H-J 方程对 $u\_{i}$ 求导后代入 $u = U$、并用第一步的结论替换其中的 $\dot{U}\_{k}$，整理得

$$
-H\_{u\_{i}}\big(t, U, P\big) = g\_{t, u\_{i}}\big(t, U, \alpha\big) + \sum\_{k=1}^{N} g\_{u\_{i}, u\_{k}}\big(t, U, \alpha\big)\, \dot{U}\_{k}. \tag{5.10}
$$

再把 (5.7) 第二式 $P\_{i} = g\_{u\_{i}}(t, U(t), \alpha)$ 对 $t$ 求导：

$$
\dot{P}\_{i} = g\_{u\_{i}, t}\big(t, U, \alpha\big) + \sum\_{k=1}^{N} g\_{u\_{i}, u\_{k}}\big(t, U, \alpha\big)\, \dot{U}\_{k}, \tag{5.11}
$$

右端与 (5.10) 的右端相同（混合偏导对称），故 $\dot{P}\_{i} = -H\_{u\_{i}}(t, U, P)$。两半合拢，$(U, P)$ 满足 H-S。$\square$

**注 5.2 的用法清单。** Jacobi 定理把"解 H-S"变成三步代数操作：(i) 解 $N$ 个隐函数方程 $g\_{\alpha\_{i}}(t, u, \alpha) = -\beta\_{i}$ 得 $u = U(t, \alpha, \beta)$[1，§5.5，(5.12)]；(ii) 代回 $p = \nabla\_{u} g(t, U, \alpha)$ 得 $P$[(5.13)]；(iii) 初值问题 $(u(0), \xi(0)) = (u\_{0}, \xi\_{0})$ 的参数这样定：先由 $\xi\_{0} = \nabla\_{u} g(0, u\_{0}, \alpha)$ 解出 $\alpha\_{0} = \alpha(u\_{0}, \xi\_{0})$（隐函数定理，可解性仍是那个行列式条件），再令 $\beta\_{0} = -\nabla\_{\alpha} g(0, u\_{0}, \alpha\_{0})$。于是任意初值的解都被同一个完全积分参数化——这就是"通解"的确切含义。

**注 5.3：完全积分不等于通解。** H-J 是一阶 PDE，它的 Cauchy 问题的通解应当含一个任意函数 $\varphi(u)$（初值曲面上的任意数据），而不是有限个参数。所以"完全积分"不是 PDE 意义下的通解；但 H-S 是有限维 ODE，它的通解只需要 $2N$ 个常数。Jacobi 定理的微妙之处正在于此：PDE 的一个有限参数解族（信息比 PDE 通解少得多）已经足够把 ODE 的通解全部生成——因为生成轨道只需要动量场 $\nabla\_{u} g$ 随参数的变化率非退化，不需要 $g$ 本身穷尽一切初值函数 [1，§5.5，注 5.3]。

**例 5.5（谐振子，走完 Jacobi 全程）** $L = \frac{1}{2}(m p^{2} - k u^{2})$（$m, k > 0$），则 $H = \frac{1}{2}\big(p^{2}/m + k u^{2}\big)$，H-S 为 $\dot{u} = p/m$、$\dot{p} = -k u$，直接解是 $u = C\sin\sqrt{k/m}\,(t + t\_{0})$、$p = C\sqrt{mk}\cos\sqrt{k/m}\,(t + t\_{0})$。现在不解 ODE，改走 H-J：方程是 $g\_{t} + H(t, u, g\_{u}) = 0$。取分离变量形式的尝试解 $g(t, u, \alpha) = \varphi(u) - \alpha t$（一个参数 $\alpha$，$N = 1$ 时恰够），代入得能量型方程

$$
\frac{1}{2}\left(\frac{\varphi'(u)^{2}}{m} + k u^{2}\right) = \alpha, \qquad \varphi'(u) = \sqrt{m(2\alpha - k u^{2})},
$$

于是完全积分 $g(t, u, \alpha) = \int\_{0}^{u} \sqrt{m(2\alpha - k s^{2})}\, ds - \alpha t$。按 (5.7) 对参数求导：$g\_{\alpha} = \sqrt{m/k}\, \arcsin\big(\sqrt{k/(2\alpha)}\, u\big) - t$，令 $\beta = -g\_{\alpha}$ 并解出 $u$：

$$
u = \sqrt{\frac{2\alpha}{k}}\, \sin\left(\sqrt{\frac{k}{m}}\, (t - \beta)\right).
$$

再由 $p = g\_{u} = \varphi'(u)$ 代回，得 $p = \sqrt{2\alpha m}\, \cos\big(\sqrt{k/m}\, (t - \beta)\big)$ [1，§5.5，例 5.5]。与直接解对照：振幅 $C = \sqrt{2\alpha/k}$、相位 $t\_{0} = -\beta$。还有一层值得点破：参数 $\alpha$ 就是能量——$p^{2}/(2m) + k u^{2}/2 = \alpha\cos^{2} + \alpha\sin^{2} = \alpha$，与定理 5.1 的守恒一致。分离变量时"随手"引入的常数 $\alpha$ 必然是首次积分，这不是巧合：完全积分的参数 $(\alpha, \beta)$ 在可积系统中扮演的正是作用量–角变量的雏形（本书范围到此为止，点到即止）。

## 六、两本书中的对应物

### 6.1 Øksendal：HJB 方程就是随机版的 H-J 方程

Øksendal 第 11 章的随机控制问题里，值函数 $\Phi(t, x)$ 满足的 Hamilton-Jacobi-Bellman 方程是 [2，§11.2]

$$
\partial\_{t}\Phi(t, x) + \sup\_{v \in U} \lbrace f(t, x, v) + (\mathcal{L}^{v}\Phi)(t, x) \rbrace = 0,
$$

其中 $\mathcal{L}^{v}$ 是控制取 $v$ 时受控扩散的生成元（一阶漂移项加二阶扩散项），$f$ 是运行收益。把它与 (5.6) 逐项对照，本讲的每个角色都有随机对应：

- **值函数 $\Phi$ 对应程函 $S$。** 两者都是"沿最优轨道累积的量"的位函数：程函沿极值曲线累积作用量（注 5.1），值函数沿最优受控轨道累积期望收益。H-J 方程说程函的等值面（波阵面）如何演化，HJB 说值函数的水平集如何随动态规划演化。
- **$\sup\_{v}$ 对应 Legendre 变换的非光滑版本。** 本讲习题 2 要求证明：当 $L$ 关于 $p$ 凸时，$H(t, u, \xi) = \sup\_{p} \lbrace \langle p, \xi\rangle - L(t, u, p) \rbrace$——即光滑情形的定义式 $\xi = L\_{p}$ 只是 sup 在内点光滑取得时的特例，sup 形式才是 Legendre 对偶的一般形态。HJB 中的 $\sup\_{v \in U}$ 正是这一形态：括号内是"即时收益 + 生成元作用"，对控制逐点取 sup 得到随机 Hamilton 量。光滑且最优控制为内点时，sup 在一阶条件处取得，退化回本讲的经典 Legendre 点；控制受约束或最优为 bang-bang 时 sup 在边界取得，经典定义失效而 sup 定义幸存——这正是随机控制必须用 sup 形式的原因。
- **随机特征线对应最优轨道。** §4 说 H-J 的解编码 H-S 的轨道族（特征线）；HJB 的特征线是随机微分方程的最优受控轨道——不再是确定曲线，而是扩散过程。第三讲 §6.1 的验证定理（定理 11.2.2）则扮演 Jacobi 定理"完备性"的角色：一个足够光滑的 HJB 解能反过来把最优反馈与最优轨道制造出来，如同完全积分生成 H-S 通解。

这条对应不是修辞。本系列的第一篇文章《DrX-从 Hamilton-Jacobi 方程到 Black-Scholes 方程》（[2026-11-03](2026-11-03-DrX-hj-to-bs-equation.html)）走的就是这条路：从随机控制的 HJB 出发，经 Legendre 型逐点优化与对数效用拟合解，推出 Black-Scholes 方程。换句话说，那篇文章是本讲理论（经 Øksendal 的随机化）在金融中的直接应用；先有本讲的 $S$、$H$ 与完全积分，才有值函数、随机 Hamilton 量与验证定理的位置。

### 6.2 Nualart：对随机流求导——Jacobi 思想的概率化身

Jacobi 定理的全部技巧是"对解族的参数求导，再把求导后的恒等式与原方程比较"。随机分析里有一个严格平行的需求：SDE 的解 $X(t, x\_{0})$ 需要对初值 $x\_{0}$ 求导（灵敏度、Greeks、密度的光滑性都靠它）。Nualart 在 [3] 中给出的图景是：在系数为 $C^{1+\alpha}$ 时，解对初值连续可微，其 Jacobian 矩阵 $Y(t) = \partial X(t, x\_{0}) / \partial x\_{0}$ 满足一个以 $\nabla A$、$\nabla B$ 为系数的线性 SDE（式 (2.57)）；而解的 Malliavin 导数 $D\_{r} X\_{t}$ 满足同一族线性 SDE（式 (2.56)，见定理 2.2.1 与 §2.3.1），两者由分解式

$$
D\_{s} X\_{t} = Y(t)\, Y(s)^{-1} A(X\_{s})
$$

缝合在一起 [3，§2.3.1，式 (2.56)、(2.57)]。对照本讲：$Y(t)$ 就是随机特征线的 Jacobi 矩阵——确定性情形里 Jacobi 场满足线性化的 E-L 方程（第三讲），随机情形里流的导数满足线性化的 SDE；而 Malliavin 导数不过是把"沿轨道求导"换成了 Wiener 空间上的求导，分部积分公式（第二讲对照节）再把它变成可计算的权重。这条线通向本系列 M2 里程碑的 Malliavin 权重法 Greeks：对最优轨迹求导，经典一侧用 Jacobi 定理，随机一侧用 $D$ 与 $Y$，是同一思想的两件工具。

## 七、小结与自测习题

**小结。**（1）程函是 Hilbert 不变积分 1-形式 $\omega$ 的原函数（Mayer 场上恰当），它在极值曲线两点间的差就是作用量；其分量形式是 Carathéodory 方程组 (5.2)。（2）Legendre 变换以切超平面的截距编码函数：梯度互为反函数、变换对合、Hessian 互为逆矩阵、严格凸性自对偶；幂函数与二次型是两个基本例子（例 5.1 注意原书指数疑误，应为 $\xi^{p'}$）。（3）对速度变量作 Legendre 变换得 Hamilton 函数与正规方程组 (5.4)，与 E-L 一一对应；Poincaré-Cartan 形式就是 Hilbert 形式换坐标，但相伴泛函 $F$ 只驻定不极小；$H$ 不显含 $t$ 时沿解曲线守恒（定理 5.1）。（4）从 Carathéodory 方程组消去方向场得 H-J 方程 (5.6)；几何光学中它成为程函方程 $g\_{t}^{2} + |\nabla\_{u} g|^{2} = \rho^{2}$，波阵面的法线场即光线场，与第一讲的 Fermat 原理互译。（5）完全积分（定义 5.1 的非退化参数族）经 Jacobi 定理对参数求导出 H-S 通解：两步证明都是"对 H-J 求导后与 (5.7) 求导比较"，非退化行列式是第一步的枢纽；完全积分不是 PDE 通解（含任意函数），但足以定 ODE 通解（注 5.3）；谐振子例中参数 $\alpha$ 即能量。（6）随机对应：HJB = H-J 加 sup 型 Legendre 对偶，值函数对应程函，验证定理对应完备性；随机流的 Jacobian 与 Malliavin 导数满足同一族线性 SDE，是 Jacobi 式求导的概率版本。

本讲承接[第四讲](2026-11-07-DrX-variational-lecture-04.html)的场论，也为经典变分部分收官。下一讲（第六讲，下周）进入含多重积分的变分问题：未知函数变为多元函数，Euler-Lagrange 方程将升级为偏微分方程，第三讲的 Legendre-Hadamard 条件会在那里以椭圆性的面貌再次登场。

**习题 1（自编：Legendre 变换计算）** 求下列函数的 Legendre 变换，并注明定义域：(a) $f(x) = e^{x}$，$x \in \mathbb{R}^{1}$；(b) $f(x) = \sqrt{1 + x^{2}}$，$x \in \mathbb{R}^{1}$。

**习题 2（原书习题 2）** 设对一切 $(t, u)$，$L(t, u, p)$ 关于 $p$ 是凸的。证明 $H(t, u, \xi) = \sup\_{p \in \mathbb{R}^{N}} \lbrace \langle p, \xi\rangle - L(t, u, p) \rbrace$。

**习题 3（原书习题 1(2)）** 设 $L = e^{-u}\sqrt{1 + p^{2}}$（$N = 1$）。求 Hamilton 函数与 Hamilton 方程组，写出 H-J 方程，并求其一个完全积分（求积形式即可）。

**习题 4（例 5.5 的回代验证）** 把例 5.5 中由 Jacobi 定理得到的 $u(t) = \sqrt{2\alpha/k}\, \sin\big(\sqrt{k/m}\, (t - \beta)\big)$、$p(t) = \sqrt{2\alpha m}\, \cos\big(\sqrt{k/m}\, (t - \beta)\big)$ 直接代入 Hamilton 方程组验证，并计算 $H(u(t), p(t))$。

**参考答案要点。**
1. (a) $\xi = f'(x) = e^{x} > 0$，$x = \ln\xi$，$f^{\ast}(\xi) = \xi\ln\xi - \xi$，$\xi > 0$。(b) $\xi = x/\sqrt{1 + x^{2}} \in (-1, 1)$，反解 $x = \xi/\sqrt{1 - \xi^{2}}$，且 $\sqrt{1 + x^{2}} = 1/\sqrt{1 - \xi^{2}}$，故 $f^{\ast}(\xi) = \xi^{2}/\sqrt{1 - \xi^{2}} - 1/\sqrt{1 - \xi^{2}} = -\sqrt{1 - \xi^{2}}$，$|\xi| < 1$。注意 (b) 中梯度映射的值域不是全空间——Legendre 变换的定义域由 $\nabla f$ 的像决定，这是非紧梯度像的典型情形。
2. 固定 $(t, u)$。函数 $p \mapsto \langle p, \xi\rangle - L(t, u, p)$ 因 $L$ 关于 $p$ 凸而为凹函数。若 $\xi$ 在 $L\_{p}$ 的像内，取 $p$ 使 $\xi = L\_{p}(t, u, p)$，则该点是临界点，凹函数的临界点即全局最大值点，最大值恰是 (5.3) 定义的 $H$。若 sup 在无穷远或边界取得，用次梯度语言同样成立：sup 值给出 $L$ 关于 $p$ 的凸共轭，而光滑严格凸时凸共轭与 Legendre 变换一致。故 (5.3) 的光滑定义是 sup 公式的特例，sup 公式是它的一般形态（对照 §6.1 的 HJB）。
3. $\xi = L\_{p} = e^{-u} p/\sqrt{1 + p^{2}}$，反解 $p = \xi/\sqrt{e^{-2u} - \xi^{2}}$（要求 $|\xi| < e^{-u}$）。与例 5.4 同样计算得 $H(t, u, \xi) = -\sqrt{e^{-2u} - \xi^{2}}$。H-S：$\dot{u} = H\_{\xi} = \xi/\sqrt{e^{-2u} - \xi^{2}}$，$\dot{\xi} = -H\_{u} = -e^{-2u}/\sqrt{e^{-2u} - \xi^{2}}$。H-J 方程：$S\_{t} = \sqrt{e^{-2u} - S\_{u}^{2}}$，即 $S\_{t}^{2} + S\_{u}^{2} = e^{-2u}$。完全积分：取 $S(t, u) = \varphi(u) - \beta t$，得 $\varphi'(u) = \sqrt{e^{-2u} - \beta^{2}}$，即 $S = \int^{u} \sqrt{e^{-2s} - \beta^{2}}\, ds - \beta t$，参数 $\beta$ 在 $|\beta| < e^{-u}$ 的区域内非退化（可验 $S\_{u\beta} \ne 0$）。
4. $\dot{u} = \sqrt{2\alpha/k} \cdot \sqrt{k/m}\, \cos\big(\sqrt{k/m}(t - \beta)\big) = \sqrt{2\alpha/m}\, \cos(\cdot)$，而 $p/m = \sqrt{2\alpha m}/m \cdot \cos(\cdot) = \sqrt{2\alpha/m}\, \cos(\cdot)$，一致；$\dot{p} = -\sqrt{2\alpha m}\cdot\sqrt{k/m}\, \sin(\cdot) = -\sqrt{2\alpha k}\, \sin(\cdot)$，而 $-k u = -k\sqrt{2\alpha/k}\, \sin(\cdot) = -\sqrt{2\alpha k}\, \sin(\cdot)$，一致。能量：$H = p^{2}/(2m) + k u^{2}/2 = \alpha\cos^{2}(\cdot) + \alpha\sin^{2}(\cdot) = \alpha$，与定理 5.1 一致，且证实完全积分参数 $\alpha$ 就是能量首次积分。

## 参考文献

[1] 张恭庆. 变分学讲义. 北京: 高等教育出版社, 2011. ISBN 978-7-04-031958-3.（第五讲，pp. 61–73）

[2] Øksendal, B. Stochastic Differential Equations: An Introduction with Applications. 5th edition. Berlin: Springer, 1998.（§11.2）

[3] Nualart, D. The Malliavin Calculus and Related Topics. 2nd edition. Berlin: Springer, 2006.（定理 2.2.1、§2.3.1，式 (2.56)、(2.57)）
