# DrX-张恭庆《变分学讲义》第三讲：二阶变分、Legendre-Hadamard 条件与 Jacobi 场——极值的判定

**DrX Quantitative Research** · 2026年11月7日

[第二讲](2026-11-07-DrX-variational-lecture-02.html)给出的 Euler-Lagrange 方程只是必要条件：满足它的轨道 $u\_{0}$ 可能是极小点，也可能是极大点或鞍点，正如有限维情形中 $\nabla f(x\_{0}) = 0$ 的点需要再看 Hessian。本讲做泛函的"Hessian 判定"，按张恭庆《变分学讲义》第三讲（[1]，pp. 29–41）逐节展开：§3.1 回顾函数极值的二阶条件；§3.2 定义二阶变分并给出抽象的必要与充分条件；§3.3 用尖峰形试验函数从二阶变分中提取逐点条件——Legendre-Hadamard 条件，并配 Poincaré 不等式把充分条件改写成只含导数的形式；§3.4 把二阶变分本身看作一个变分问题，它的 E-L 方程是 Jacobi 方程；§3.5 定义共轭点，给出无共轭点时（$N = 1$）完整可用的充分性定理，并用曲面测地线把共轭点算到 Gauss 曲率上。最后一节是两本英文书的对应物：Øksendal 的验证定理（二阶条件的随机版，以全局形式出现）与 Nualart 的 Ornstein-Uhlenbeck 生成元（二阶算子的谱）。

## 一、有限维回顾：从梯度到 Hessian

设 $f \in C^{2}(\Omega, \mathbb{R}^{1})$，$\Omega \subset \mathbb{R}^{n}$ 开，$x\_{0} \in \Omega$ 且 $\nabla f(x\_{0}) = 0$。问：$x\_{0}$ 是极小点的必要与充分条件各是什么？沿任意直线 $x\_{0} + \varepsilon h$，一元函数 $\varepsilon \mapsto f(x\_{0} + \varepsilon h)$ 在 $0$ 取极小，其二阶导数非负 [1，§3.1]：

$$
(d^{2} f(x\_{0}) h, h) = \sum\_{i,j=1}^{n} \frac{\partial^{2} f}{\partial x\_{i} \partial x\_{j}}(x\_{0})\, h\_{i} h\_{j} \ge 0, \qquad \forall h,
$$

即 Hessian 矩阵 $d^{2} f(x\_{0})$ 非负定——这是必要条件。反之，若 $d^{2} f(x\_{0})$ 正定，则 $x\_{0}$ 是严格极小点——这是充分条件。注意两边不对称：必要条件只要求半正定，充分条件要求正定，中间差着退化情形（半正定非正定时二阶信息不足以判定）。本讲的全部技术，就是在无穷维里复制这一对条件，并处理两个有限维没有的困难：二阶对象是一个二次**泛函**而不是矩阵，"正定"必须量化成带常数的估计。

## 二、二阶变分

设 $L \in C^{2}(J \times \mathbb{R}^{N} \times \mathbb{R}^{N})$，$I(u) = \int\_{J} L(t, u(t), \dot{u}(t))\, dt$，$u\_{0} \in M$ 是 E-L 方程的解：$E\_{L}(u\_{0}) = 0$。对 $\varphi \in C\_{0}^{\infty}(J, \mathbb{R}^{N})$ 令 $g(s) = I(u\_{0} + s\varphi)$，则一元函数 $g$ 在 $0$ 处的一阶导数为零，其二阶导数称为 $I$ 在 $u\_{0}$ 沿 $\varphi$ 的**二阶变分** [1，§3.2]：

$$
\delta^{2} I(u\_{0}, \varphi) = \ddot{g}(0) = \sum\_{i,j} \int\_{J} \big[ L\_{u^{i} u^{j}} \varphi^{i} \varphi^{j} + 2 L\_{u^{i} p^{j}} \varphi^{i} \dot{\varphi}^{j} + L\_{p^{i} p^{j}} \dot{\varphi}^{i} \dot{\varphi}^{j} \big] dt,
$$

二阶偏导均沿 $(t, u\_{0}(t), \dot{u}\_{0}(t))$ 取值。引入三个沿轨道的矩阵函数

$$
A\_{u\_{0}} = \big( L\_{p^{i} p^{j}} \big), \qquad B\_{u\_{0}} = \big( L\_{p^{i} u^{j}} \big), \qquad C\_{u\_{0}} = \big( L\_{u^{i} u^{j}} \big),
$$

二阶变分写紧凑为

$$
\delta^{2} I(u\_{0}, \varphi) = \int\_{J} \big[ (A\_{u\_{0}} \dot{\varphi}, \dot{\varphi}) + 2 (B\_{u\_{0}} \dot{\varphi}, \varphi) + (C\_{u\_{0}} \varphi, \varphi) \big] dt.
$$

与 §一 对照立得两条抽象结论 [1，§3.2，(3.1)(3.2)]：

- **必要条件**：若 $u\_{0}$ 是极小点，则 $\delta^{2} I(u\_{0}, \varphi) \ge 0$ 对一切 $\varphi \in C\_{0}^{1}(J, \mathbb{R}^{N})$ 成立；
- **充分条件**：若 $u\_{0}$ 满足 E-L 方程，且存在 $\lambda > 0$ 使**强制性估计**

$$
\delta^{2} I(u\_{0}, \varphi) \ge \lambda \int\_{J} \lbrace |\varphi|^{2} + |\dot{\varphi}|^{2} \rbrace dt, \qquad \forall \varphi \in C\_{0}^{1}(J, \mathbb{R}^{N}),
$$

成立，则 $u\_{0}$ 是严格极小点。

充分性的证明骨架值得看一遍，因为它就是有限维"正定 ⇒ 严格极小"的证明在函数空间的翻版。由 Taylor 公式 $g(s) - g(0) = \frac{s^{2}}{2} \ddot{g}(\theta s)$；而 $\ddot{g}(s)$ 与 $\ddot{g}(0)$ 只相差系数矩阵在 $u\_{0} + s\varphi$ 与 $u\_{0}$ 处的差，$L \in C^{2}$ 保证当 $\|\varphi\|\_{C^{1}} \le 1$、$s \to 0$ 时这个差一致地是 $o(1)$，于是 $\ddot{g}(s) - \ddot{g}(0) = o(s^{2}) \int\_{J} [|\dot{\varphi}|^{2} + |\varphi|^{2}] dt$。小 $s$ 时扰动 $\ddot{g}(\theta s)$ 仍被 $\lambda - \varepsilon$ 控制住下界，$I(u\_{0} + s\varphi) - I(u\_{0}) \ge (\lambda - \varepsilon) \int\_{J} [|\dot{\varphi}|^{2} + |\varphi|^{2}] dt > 0$ [1，§3.2]。"量化正定在小扰动下不塌"——强制性估计中的 $\lambda$ 正是有限维正定矩阵最小特征值的角色。

这两条还不是最终判据：它们都带着任意函数 $\varphi$，无法直接验算。接下来的任务分两步：先用特殊形状的 $\varphi$ 提取**逐点**信息（§三），再把 $\delta^{2} I$ 本身当作泛函做变分，提取**全局**信息（§§四、五）。

## 三、Legendre-Hadamard 条件：尖峰试验函数提取的主项

### 3.1 三个矩阵地位不平等

在 $\delta^{2} I$ 的三项中，$A$（乘 $\dot{\varphi}^{2}$）、$B$（乘 $\dot{\varphi} \varphi$）、$C$（乘 $\varphi^{2}$）的地位不平等。要看出谁占主导，取定 $\tau \in \mathrm{int}(J)$、$\xi \in \mathbb{R}^{N}$ 与一个标量 bump 函数 $v \in C^{1}(\mathbb{R}^{1})$：$v(s) = 0$（$|s| \ge 1$）且归一化 $\int\_{\mathbb{R}^{1}} \dot{v}^{2}\, ds = 1$。对小 $\mu > 0$ 构造高度集中的试验函数 [1，§3.3]：

$$
\varphi(t) = \xi\, \mu\, v\left( \frac{t - \tau}{\mu} \right), \qquad \text{则} \qquad \dot{\varphi}(t) = \xi\, \dot{v}\left( \frac{t - \tau}{\mu} \right).
$$

三项积分的量级分别是：$\int\_{J} \dot{\varphi}\_{i} \dot{\varphi}\_{j}\, dt = \xi\_{i} \xi\_{j}\, \mu$；$\int\_{J} \dot{\varphi}\_{i} \varphi\_{j}\, dt = \xi\_{i} \xi\_{j}\, \mu^{2} \int v \dot{v}\, dt$ 量级；$\int\_{J} \varphi\_{i} \varphi\_{j}\, dt = \xi\_{i} \xi\_{j}\, \mu^{3}$ 量级。即 $\delta^{2} I(u\_{0}, \varphi) = \mu (A\_{u\_{0}}(\tau) \xi, \xi) + o(\mu)$：当 $\mu \to 0$，只有 $A$ 在 $\tau$ 点的取值活下来。若 $u\_{0}$ 是极小点，必要条件 $\delta^{2} I \ge 0$ 除以 $\mu$ 取极限，得**Legendre-Hadamard 条件**

$$
(A\_{u\_{0}} \xi, \xi) = \sum\_{i,j=1}^{N} L\_{p^{i} p^{j}}(\tau, u\_{0}(\tau), \dot{u}\_{0}(\tau))\, \xi^{i} \xi^{j} \ge 0, \qquad \forall \tau \in J, \ \forall \xi \in \mathbb{R}^{N}.
$$

若更有 $\lambda > 0$ 使 $\sum\_{i,j} L\_{p^{i} p^{j}} \xi^{i} \xi^{j} \ge \lambda |\xi|^{2}$ 处处成立，称为**严格 Legendre-Hadamard 条件** [1，§3.3，(3.3)(3.4)]。$N = 1$ 时它退化为经典的 Legendre 条件 $L\_{pp} \ge 0$。

> **补充讲解：为什么这个构造能"点测"。** $\varphi$ 的图像是高 $\mu$、宽 $\mu$ 的尖峰，$\varphi$ 本身在 $L^{2}$ 尺度下是高阶小量，但 $\dot{\varphi}$ 不带 $\mu$ 因子——导数把集中度转成了强度。这正是二阶变分只"看得见"A 的原因：涉及低阶项的扰动在极限中被尺度压没。注意与多变量函数极值理论的呼应：那里 $L\_{pp}$ 对应的是 $\nabla^{2} f$ 沿某个方向块，这一条件后来在第十六讲（多重积分、椭圆 PDE）以 Legendre-Hadamard 椭圆性条件的形式成为主角。本讲只用它的一维版本。

**定理 3.1（前半）** 设 $L \in C^{2}$。若 $u\_{0} \in M$ 是 $I$ 的极小点，则 Legendre-Hadamard 条件成立 [1，§3.3，定理 3.1]。

### 3.2 Poincaré 不等式与充分条件的改写

充分条件 (3.2) 的右端含 $|\varphi|^{2}$ 项。由下面的不等式，$\varphi$ 本身可以被 $\dot{\varphi}$ 控制，故这一项可去掉。

**引理 3.1（Poincaré）** 设 $\varphi \in C\_{0}^{1}(J, \mathbb{R}^{N})$，则 $\int\_{J} |\varphi|^{2} dt \le \frac{(t\_{1} - t\_{0})^{2}}{2} \int\_{J} |\dot{\varphi}|^{2} dt$。证明：$\varphi(t) = \int\_{t\_{0}}^{t} \dot{\varphi}(s)\, ds$，Schwarz 不等式给 $|\varphi(t)|^{2} \le (t - t\_{0}) \int\_{J} |\dot{\varphi}|^{2} dt$，再对 $t$ 积分即得 [1，§3.3，引理 3.1]。

于是充分条件可以等价地只写导数项：$\delta^{2} I(u, \varphi) \ge \lambda \int\_{J} |\dot{\varphi}|^{2} dt$（记作 (3.2)'），定理 3.1 的后半断言：满足 E-L 方程且 (3.2)（或 (3.2)'）成立者是严格极小点 [1，§3.3]。

> **补充讲解：常数 $\frac{(t\_{1}-t\_{0})^{2}}{2}$ 不是最佳的。** 最佳常数是 $\frac{(t\_{1}-t\_{0})^{2}}{\pi^{2}}$，它来自第一讲例 1.4 的特征值问题：$\int |\varphi|^{2} / \int |\dot{\varphi}|^{2}$ 的最大值是 $-\frac{d^{2}}{dt^{2}}$ 在零边值下的最小特征值 $\lambda\_{1} = \pi^{2} / (t\_{1} - t\_{0})^{2}$ 的倒数，达到者是正弦函数。书里用初等估计拿到够用的常数即可；最佳常数的故事将在 §5.2 以共轭点的面貌回来——常数何时"不够用"，恰是共轭点出现的时刻。

**例 3.1** $L = \sqrt{1 + p^{2}}$，$M = \lbrace u \in C^{1}([0, b]) \mid u(0) = u(b) = 0 \rbrace$。弧长泛函 $I(u) = \int\_{0}^{b} \sqrt{1 + \dot{u}^{2}}\, dt$ 的 E-L 方程 $\frac{d}{dt} \frac{\dot{u}}{\sqrt{1 + \dot{u}^{2}}} = 0$ 有解 $u = 0$。因 $L\_{uu} = L\_{up} = L\_{pu} = 0$、$L\_{pp} = (1 + p^{2})^{-3/2}$，沿 $u = 0$ 有 $\delta^{2} I(0, \varphi) = \int\_{0}^{b} \dot{\varphi}^{2}\, dt$，满足 (3.2)'（取 $\lambda = 1$），由定理 3.1，$u = 0$ 是极小点 [1，§3.3，例 3.1]——两点之间直线最短的二阶变分版确认。

### 3.3 块矩阵正定不是必要的：短区间效应

从 $\delta^{2} I$ 的表达式看，若块矩阵 $\begin{pmatrix} A\_{u\_{0}} & B\_{u\_{0}} \\\ B\_{u\_{0}} & C\_{u\_{0}} \end{pmatrix}$ 正定，$u\_{0}$ 当然是极小点。但这不是必要的：

**例 3.2** $I(u) = \int\_{J} (\dot{u}(t)^{2} - u(t)^{2})\, dt$，在 $u = 0$ 处块矩阵为 $\begin{pmatrix} 1 & 0 \\\ 0 & -1 \end{pmatrix}$，连半正定都不是。但 $\delta^{2} I(0, \varphi) = \int\_{J} (\dot{\varphi}^{2} - \varphi^{2})\, dt$，当区间长度 $|J| = t\_{1} - t\_{0}$ 充分小时，由 Poincaré 不等式 $\int \varphi^{2} \le \frac{|J|^{2}}{2} \int \dot{\varphi}^{2}$，得 $\delta^{2} I(0, \varphi) \ge \big(1 - \frac{|J|^{2}}{2}\big) \int\_{J} \dot{\varphi}^{2} dt > 0$，$u = 0$ 仍是极小点 [1，§3.3，例 3.2]。

> **补充讲解：用最佳常数把阈值算到底。** 把二次型与零边值特征值问题 $\ddot{\varphi} + \mu \varphi = 0$ 放在一起看：特征值是 $\mu\_{k} = \frac{k^{2} \pi^{2}}{\ell^{2}}$（$k = 1, 2, \dots$），二次型在第 $k$ 个特征方向上取值的符号由 $\mu\_{k} - 1$ 决定——以 $\varphi = \sin\frac{\pi t}{\ell}$ 试探，二次型与 $\int\_{0}^{\ell} \varphi^{2} dt$ 之比正是 $\frac{\pi^{2}}{\ell^{2}} - 1$。于是准确的阈值是 $\ell = \pi$：$\ell < \pi$ 时二阶变分正定、$u = 0$ 是严格极小；$\ell = \pi$ 时出现零方向 $\sin t$（二次型退化）；$\ell > \pi$ 时二次型取负值、$u = 0$ 不再是极小。书中用 $\frac{\ell^{2}}{2}$ 常数给出的是 $\ell < \sqrt{2}$ 的充分结论。$\ell = \pi$ 这个点在 §5 将被识别为**第一个共轭点**——一般地，块矩阵逐点正定与否是局部信息，"区间能有多长而不丢极小性"是全局信息，由 Jacobi 方程的零点决定。

另外提醒一句：严格 Legendre-Hadamard 条件 (3.4) 单独也不是充分条件 [1，§3.3 末]。逐点条件管不住整条轨道，缺的那块正是下面的 Jacobi 理论。

## 四、Jacobi 场：二阶变分自身的 E-L 方程

设 $L \in C^{3}$，$u\_{0}$ 是 E-L 方程的解。沿 $u\_{0}$ 定义**附属（accessory）Lagrange 函数**——它是二阶变分的被积函数，作为 $(\xi, \eta)$ 的二次型 [1，§3.4]：

$$
\Phi\_{u\_{0}}(t, \xi, \eta) = (A\_{u\_{0}} \eta, \eta) + 2 (B\_{u\_{0}} \xi, \eta) + (C\_{u\_{0}} \xi, \xi), \qquad (\xi, \eta) \in \mathbb{R}^{N} \times \mathbb{R}^{N}.
$$

相应的**附属变分积分**就是二阶变分本身：$Q\_{u\_{0}}(\varphi) = \int\_{J} \Phi\_{u\_{0}}(t, \varphi(t), \dot{\varphi}(t))\, dt = \delta^{2} I(u\_{0}, \varphi)$。若 $u\_{0}$ 是极小点，则 $Q\_{u\_{0}}(\varphi) \ge 0$ 对一切 $\varphi$ 成立，而 $Q\_{u\_{0}}(\theta) = 0$，即零函数 $\theta$ 是附属泛函 $Q\_{u\_{0}}$ 的极小点。于是第二讲的机器可以再用一次：把 $Q\_{u\_{0}}$ 的定义域扩到端点为零的 Lipschitz 类 $\mathrm{Lip}\_{0}(J, \mathbb{R}^{N})$，写出它的积分形式 E-L 方程

$$
A\_{u\_{0}} \dot{\varphi}(t) + B\_{u\_{0}}^{\top} \varphi(t) - \int\_{t\_{0}}^{t} \big( B\_{u\_{0}} \dot{\varphi}(t) + C\_{u\_{0}} \varphi(t) \big) dt = \mathrm{const}.
$$

若严格 Legendre-Hadamard 条件成立（$A\_{u\_{0}}$ 正定），解 $\varphi \in C^{2}$，且满足齐次二阶线性常微分方程

$$
J\_{u\_{0}}(\varphi) = \frac{d}{dt} \big[ A\_{u\_{0}} \dot{\varphi}(t) + B\_{u\_{0}}^{\top} \varphi(t) \big] - \big[ B\_{u\_{0}} \dot{\varphi}(t) + C\_{u\_{0}} \varphi(t) \big] = 0, \qquad t \in J.
$$

这称为 **Jacobi 方程**，算子 $J\_{u\_{0}}$ 称为沿 $u\_{0}$ 的 **Jacobi 算子**；它的任一 $C^{2}$ 解称为沿轨道 $u\_{0}$ 的一个 **Jacobi 场**，全体 Jacobi 场构成 $2N$ 维线性空间 [1，§3.4]。书中点明了它的定位：Jacobi 算子是二阶线性常微分算子，它在变分问题中扮演的正是 Hessian 矩阵在函数极值中的角色——二阶变分是二次泛函，其"矩阵"就是这个微分算子。

**定理 3.2** 设 $\varphi\_{0}$ 是沿 $u\_{0}$ 的一个 Jacobi 场，则 $Q\_{u\_{0}}(\varphi\_{0}) = 0$。反之，若 $\varphi\_{0} \in \mathrm{Lip}\_{0}(J, \mathbb{R}^{N})$ 满足 $Q\_{u\_{0}}(\varphi\_{0}) = 0$，且 $Q\_{u\_{0}}(\varphi) \ge 0$ 对一切 $\varphi \in C\_{0}^{1}(J, \mathbb{R}^{N})$ 成立，则 $\varphi\_{0}$ 是沿 $u\_{0}$ 的一个 Jacobi 场 [1，§3.4，定理 3.2]。

证明的正向用到 $\Phi\_{u\_{0}}$ 关于 $(\xi, \eta)$ 二次齐次：由 Euler 齐次公式 $2 \Phi\_{u\_{0}}(t, \xi, \eta) = (\Phi\_{u\_{0}})\_{\xi} \cdot \xi + (\Phi\_{u\_{0}})\_{\eta} \cdot \eta$，代入 $\varphi\_{0}$ 后分部积分，内部项恰好组装成 $-\int J\_{u\_{0}}(\varphi\_{0}) \cdot \varphi\_{0}\, dt = 0$。反向是说 $\varphi\_{0}$ 作为 $Q\_{u\_{0}}$ 的极小点（值 $0$ 是全局最小）必须满足 $Q\_{u\_{0}}$ 的 E-L 方程，即 Jacobi 方程。

> **补充讲解：定理 3.2 在说什么。** 有限维类比：$Q$ 是半正定二次型，$Q(\varphi\_{0}) = 0$ 的方向 $\varphi\_{0}$ 必在二次型的核里（对半正定型，零集即核）。无穷维版本中，"核"由微分方程刻画：使二阶变分恰好为零的扰动方向，必须沿 Jacobi 方程演化。这给出一条判定链：若能找到一个非零 Jacobi 场在区间内部某点与左端点同时为零（下一节的共轭点），把它的后半截切掉补零，就得到一个 $\mathrm{Lip}\_{0}$ 函数使 $Q = 0$，但它在切点处导数跳跃、不可能（在唯一性意义下）是 $C^{2}$ 的 Jacobi 场——矛盾的产生正源于定理 3.2 的反向。这条链就是定理 3.3 的证明。

判定链条还差一环：把 $Q$ 的一种弱控制升级为 §二 的强制性估计。

**引理 3.2** 设沿 $u\_{0}$ 严格 Legendre-Hadamard 条件成立（$A\_{u\_{0}}$ 正定），且存在 $\mu > 0$ 使 $Q\_{u\_{0}}(\varphi) \ge \mu \int\_{J} |\varphi|^{2} dt$ 对一切 $\varphi$ 成立，则存在 $\lambda > 0$ 使 $Q\_{u\_{0}}(\varphi) \ge \lambda \int\_{J} (|\dot{\varphi}|^{2} + |\varphi|^{2})\, dt$，从而 $u\_{0}$ 是 $I$ 的严格极小点。证明要点：$A\_{u\_{0}}$ 正定给出 $\langle A\_{u\_{0}} \dot{\varphi}, \dot{\varphi} \rangle \ge \alpha \int |\dot{\varphi}|^{2}$；交叉项与 $C$ 项用 Schwarz 不等式估计并用"$\frac{\alpha}{2}$ 吸收"技巧把含 $\int |\dot{\varphi}|^{2}$ 的部分移到左端，剩余的 $\int |\varphi|^{2}$ 由假设控制 [1，§3.4，引理 3.2]。

## 五、共轭点

### 5.1 定义与必要性

**定义 3.1（共轭点）** 轨道 $(t, u\_{0}(t))$ 上的两点 $(a, u\_{0}(a))$ 与 $(b, u\_{0}(b))$ 称为一对共轭点，若存在沿 $u\_{0}$ 的非零 Jacobi 场 $\varphi \in C\_{0}^{1}([a, b], \mathbb{R}^{N})$，即 $\varphi$ 在 $[a, b]$ 上满足 Jacobi 方程、$\varphi \not\equiv 0$ 而 $\varphi(a) = \varphi(b) = 0$ [1，§3.5，定义 3.1]。若 $(t\_{0}, u\_{0}(t\_{0}))$ 在 $(t\_{0}, t\_{1}]$ 上没有共轭点，简称 $u\_{0}$ 没有共轭点。书中的图 3.1 用球面解释几何来源：从北极出发的测地线（大圆）全体在南极重新汇聚，南极就是北极的共轭点——过了共轭点，大圆弧不再是两点间的最短线。

![图 3.1](fig-3.1.png)

**图 3.1。** 共轭点：球面 $S^{n}$ 上两点 $p = (a, u\_{0}(a))$ 与 $q = (b, u\_{0}(b))$ 之间测地线的示意图。

**定理 3.3** 设 $u\_{0}$ 是 E-L 方程的解，$A\_{u\_{0}}$ 正定。若 $\delta^{2} I(u\_{0}, \varphi) \ge 0$ 对一切 $\varphi \in C\_{0}^{1}(J, \mathbb{R}^{N})$ 成立，则不存在 $a \in (t\_{0}, t\_{1})$ 使 $(a, u\_{0}(a))$ 与 $(t\_{0}, u\_{0}(t\_{0}))$ 共轭 [1，§3.5，定理 3.3]。

证明梗概：否则有非零 Jacobi 场 $\xi$ 在 $[t\_{0}, a]$ 上满足 $\xi(t\_{0}) = \xi(a) = 0$。把它在 $a$ 之后恒置为零，得 $\tilde{\xi} \in \mathrm{Lip}(J)$ 且端点为零，直接计算 $Q\_{u\_{0}}(\tilde{\xi}) = \int\_{t\_{0}}^{a} \Phi\_{u\_{0}}(t, \xi, \dot{\xi})\, dt = 0$。由定理 3.2，$\tilde{\xi}$ 应是 $C^{2}$ 的 Jacobi 场；但它在 $[a, t\_{1}]$ 上恒零，按二阶 ODE 初值问题唯一性 $\tilde{\xi} \equiv 0$，与 $\xi$ 非零矛盾。所以：**内部共轭点的存在直接否决极小性**（在二阶变分半正定的前提下）。

### 5.2 例 3.3：曲面测地线与 Gauss 曲率

在三维欧氏空间的二维曲面上取度量 $ds^{2} = e(x, y)\, dx^{2} + 2f(x, y)\, dx\, dy + g(x, y)\, dy^{2}$。选定一条测地线 $\gamma$ 为 $x$ 轴、并取 $x = \mathrm{const}$ 的曲线与 $\gamma$ 正交，在正交曲线坐标下度量化为 $ds^{2} = e(x, y)\, dx^{2} + dy^{2}$（$e > 0$，$e(x, 0) = 1$，$e\_{y}(x, 0) = 0$）。曲线 $y = u(x)$ 的弧长泛函取 $I(u) = \frac{1}{2} \int\_{a}^{b} \sqrt{e(x, u) + \dot{u}^{2}}\, dx$，即 $L(t, u) = \sqrt{e(x, u) + p^{2}}$（此处被积函数自变量记 $x$）。沿测地线 $\gamma$（$y = 0$）计算：$L\_{pp} = \frac{e}{(e + p^{2})^{3/2}}$、$L\_{up} = L\_{pu} = 0$、$L\_{uu} = \frac{2 e\_{uu} (e + p^{2}) - e\_{u}^{2}}{4 (e + p^{2})^{3/2}}$，从而块矩阵为 $\begin{pmatrix} A\_{0} & B\_{0} \\\ B\_{0} & C\_{0} \end{pmatrix} = \begin{pmatrix} 1 & 0 \\\ 0 & e\_{uu}/2 \end{pmatrix}$。几何上把 $K(x) = -\frac{1}{2} e\_{uu}(x, 0)$ 称为 **Gauss 曲率**。附属变分积分与 Jacobi 方程分别为 [1，§3.5，例 3.3]：

$$
Q\_{0}(\varphi) = \frac{1}{2} \int\_{a}^{b} \big[ \dot{\varphi}^{2} - K(x) \varphi^{2} \big] dx, \qquad \ddot{\varphi} + K \varphi = 0.
$$

当 $K$ 是常数时，满足 $\varphi(0) = 0$ 的 Jacobi 场（差常数倍）为：$K < 0$ 时 $\frac{1}{\sqrt{-K}} \sinh(\sqrt{-K}\, t)$；$K = 0$ 时 $t$；$K > 0$ 时 $\frac{1}{\sqrt{K}} \sin(\sqrt{K}\, t)$。结论一目了然：$K \le 0$ 时无共轭点，测地线可以任意长而保持局部最短；$K > 0$ 时 $(0, 0)$ 的第一个共轭点在 $t = \frac{\pi}{\sqrt{K}}$——与 §3.3 补充讲解中 $\ell = \pi$ 的阈值是同一现象（$K = 1$ 的单位球面上 $\pi$ 正是北极到南极的弧长）。一般 Riemann 流形上 Jacobi 方程是 $\frac{d^{2} \varphi}{dt^{2}} + R(\dot{u}(t), \varphi(t))\, \dot{u}(t) = 0$，$R$ 为 Riemann 曲率算子 [1，§3.5，注 3.1]：曲率正式接管了"极小性能维持多远"的问题。

### 5.3 $N = 1$ 的充分性：正 Jacobi 场与配方法

对标量情形可以证明反方向。设 $u\_{0}$ 在 $(t\_{0}, t\_{1}]$ 上没有共轭点。取 Jacobi 场 $\lambda$ 使 $\lambda(t\_{0}) = 0$、$\dot{\lambda}(t\_{0}) = 1$；它在 $J$ 上的下一个零点必在 $t\_{1}$ 之后。由解对初值的连续依赖性，把起点左移一点 $\varepsilon$，得到一个在整个闭区间 $J$ 上严格为正的 Jacobi 场 $\psi > 0$。有了它，二阶变分可以被**配方**成完全平方：

**引理 3.3（Jacobi 恒等式）** 若沿 $u\_{0}$ 有 Jacobi 场 $\psi(t) > 0$（$t \in J$），则对一切 $\varphi \in C\_{0}^{1}(J)$，

$$
Q\_{u\_{0}}(\varphi) = \int\_{J} A\_{u\_{0}}(t)\, \psi^{2}(t) \left( \left( \frac{\varphi}{\psi} \right)'(t) \right)^{2} dt.
$$

证明：令 $\lambda = \varphi / \psi$，$\varphi = \lambda \psi$，$\dot{\varphi} = \dot{\lambda} \psi + \lambda \dot{\psi}$ 代入被积式展开；含 $\lambda^{2}$ 的部分经分部积分后恰好组装出 $\psi$ 所满足的 Jacobi 方程（取零），含 $\dot{\lambda} \lambda$ 的部分是一个全导数，其边界值因 $\varphi$ 两端为零（即 $\lambda$ 两端为零）而消失，剩下 $\int A\_{u\_{0}} \dot{\lambda}^{2} \psi^{2}\, dt$ [1，§3.5，引理 3.3]。

**定理 3.4** 设 $N = 1$，$u\_{0} \in C^{1}(J)$ 是 E-L 方程的解；设存在 $\lambda > 0$ 使 $A\_{u\_{0}}(t) \ge \lambda$ 对一切 $t \in J$ 成立，且 $J$ 上存在正的 Jacobi 场 $\psi > 0$，则 $u\_{0}$ 是严格极小点 [1，§3.5，定理 3.4]。

证明：记 $\alpha = \inf\_{J} (A\_{u\_{0}}(t) \psi^{2}(t)) > 0$。由引理 3.3 与 Poincaré 不等式连环放缩，$Q\_{u\_{0}}(\varphi) \ge \alpha \int\_{J} \big( (\varphi/\psi)' \big)^{2} dt \ge \alpha \frac{1}{|J|^{2}} \int\_{J} (\varphi/\psi)^{2} dt \ge \mu \int\_{J} \varphi^{2} dt$，再由引理 3.2 升级为强制性估计，结论成立 [1，§3.5]。

**例 3.4** $M = \lbrace u \in C^{1}([0, 1]) \mid u(0) = a, u(1) = b \rbrace$，$I(u) = \int\_{0}^{1} (t \dot{u} + \dot{u}^{2})\, dt$。因 $L\_{u} = 0$、$L\_{p} = 2p + t$、$L\_{pp} = 2$，E-L 方程 $2\ddot{u}(t) + 1 = 0$，解为 $u(t) = -\frac{t^{2}}{4} + (b + \frac{1}{4}) t + a$（代入端点验证无误）。附属变分积分 $Q\_{u}(\varphi) = \int\_{0}^{1} \dot{\varphi}^{2}\, dt$，Jacobi 方程 $\ddot{\varphi} = 0$，连同初值 $(\varphi(0), \dot{\varphi}(0)) = (0, 1)$ 的解 $\varphi = t$ 在 $(0, 1]$ 上无零点，即无共轭点。故 $u$ 是严格极小点 [1，§3.5，例 3.4]。

> **补充讲解：本讲的判定流程，以及它的边界。** 把三讲内容合起来，标量问题的完整判定是：(i) 解 E-L 方程得候选 $u\_{0}$；(ii) 验严格 Legendre 条件 $A\_{u\_{0}} \ge \lambda > 0$；(iii) 解 Jacobi 方程 $\lambda(t\_{0}) = 0$、$\dot{\lambda}(t\_{0}) = 1$，查 $\lambda$ 在 $(t\_{0}, t\_{1}]$ 是否有零点——无零点则由定理 3.4 判严格极小，有内部零点（共轭点）则由定理 3.3 一侧的推理判非极小（在 $\delta^{2} I \ge 0$ 失败的意义下）。必须诚实标注两点：其一，定理 3.4 的正 Jacobi 场论证只对 $N = 1$ 完成；$N > 1$ 时需要的不再是单个场而是**一族**场构成的"场"，那是第四讲 Weierstrass 场论与 Hilbert 不变积分的内容。其二，本讲全部结论是 $C^{1}$ 邻域内的**弱极小**判定（扰动连同导数一起小）；强极小（只要求函数值小、导数可大）需要 Weierstrass 过剩函数，同样在第四讲。

## 六、两本书中的对应物

### 6.1 Øksendal：验证定理是随机版的充分条件

第二讲 §7.1 说到，Øksendal 的 HJB (I)（定理 11.2.1）是随机控制的一阶必要条件。本讲的充分性一侧，他的对应物是紧接着的 HJB (II)：

**定理 11.2.2（验证定理）** 设 $\phi \in C^{2}(G) \cap C(\bar{G})$ 满足：对一切控制值 $v \in U$，

$$
F^{v}(y) + (L^{v} \phi)(y) \le 0, \qquad y \in G,
$$

且 $\phi$ 在边界与终端处取给定的回收值 $K$（式 (11.2.10)），并满足一致可积条件 (11.2.11)。则 $\phi(y) \ge J^{u}(y)$ 对一切 Markov 控制 $u$ 成立；若更有某个 $u\_{0}(y)$ 使 $F^{u\_{0}(y)}(y) + (L^{u\_{0}(y)} \phi)(y) = 0$ 在每点成立，则 $u\_{0}$ 是最优控制且 $\phi = \Phi$ [2，§11.2，定理 11.2.2，式 (11.2.9)–(11.2.13)]。证明用 Dynkin 公式把 $\phi$ 沿任意受控轨道展开，不等号直接比较出 $\phi - J^{u}$ 的符号。

与第三讲对照，验证定理与二阶变分判据是两种不同气质的"充分性"：

- **二阶变分型（本讲）**：判据是**局部的**——只需候选轨道 $u\_{0}$ 邻近的信息（$A, B, C$ 沿轨道取值、Jacobi 场的零点），结论也只是 $C^{1}$ 邻域内的弱极小；
- **验证定理型**：判据是**全局的**——候选对象是一个定义在整个状态空间上的函数 $\phi$，不等式对一切控制值处处成立，结论是对一切可容许控制的全局最优，不需要邻域概念。

确定性控制里与验证定理同族的是 Hamilton-Jacobi 方程的解作全局验证（第五讲的主题）；经典变分法要到第四讲的场论才有全局型充分条件（把 $u\_{0}$ 嵌入一个场，再用 Hilbert 不变积分比较任意曲线）。随机控制因为值函数 $\Phi$ 从一开始就是主角，验证型充分性反而先行——这是两条路线在讲授顺序上的一个真实差异，值得留意。

**线性调节器（LQ）是二阶变分恒正的典范。** Øksendal 例 11.2.4 的线性随机调节器：状态线性、成本是状态与控制的二次型，其中状态权重 $C\_{s}$、终端权重 $R$ 半正定、控制权重 $D\_{s}$ 正定 [2，§11.2，例 11.2.4，式 (11.2.22)–(11.2.25)]。用张这边的语言：控制方向的二阶系数正定（严格 Legendre 条件的随机版），且二次型结构使 Jacobi 方程退化为 Riccati 方程、不会出现共轭点（有限时域内），故逐点最大化给出的反馈控制经验证定理确认为全局最优。Øksendal 以拟合解 $\psi(t, x) = x^{\top} S(t) x + a(t)$ 求解，$S(t)$ 满足 Riccati 方程 [2，式 (11.2.26)]。"二次成本 + 线性动力学 ⇒ 二阶条件自动满足、判定问题消失"，这是 LQ 在控制与金融（均值-方差、生命周期投资）中无处不在的深层原因。

### 6.2 Nualart：二阶算子的谱——Ornstein-Uhlenbeck 生成元

本讲判定极小性的最终形式，是自伴算子 $J\_{u\_{0}}$（零边值）的最小特征值是否非负：$\delta^{2} I \ge 0$ 等价于这个 Sturm-Liouville 算子半正定，共轭点是它的零特征值随区间增长"穿越"零点的事件。Wiener 空间上有一个严格平行的自伴算子。Nualart 把 Ornstein-Uhlenbeck 半群的生成元按 Wiener chaos 分解定义为 [3，§1.4.2]：

$$
LF = \sum\_{n=0}^{\infty} (-n) J\_{n} F,
$$

其中 $J\_{n}$ 是向第 $n$ 阶 Wiener chaos 的投影；定义域为使 $\sum\_{n} n^{2} \|J\_{n} F\|\_{2}^{2} < \infty$ 的 $F$。书中随后证明 $L$ 就是 OU 半群的无穷小生成元，且有合成式 $L = \delta D$ 取负号，即 $L = -\delta D$：先 Malliavin 求导、再取散度 [3，§1.4.2]。

三点对照：(1) **谱的离散性**：$L$ 的特征值是 $0, -1, -2, \dots$，特征空间是各阶 chaos，完全显式——而 Jacobi 算子的谱一般只能定性分析，共轭点理论本质上是在追踪它的最低特征值何时变号。(2) **二阶结构**：$-\delta D$ 是"导数与它的伴随的乘积"，非负自伴；$\delta^{2} I$ 的算子 $J\_{u\_{0}}$ 是 E-L 算子的线性化（沿 $u\_{0}$ 的一阶 Taylor 展开的算子部分），两者都是"求两次导"的不同实现，一个在轨道空间、一个在概率空间。(3) **零空间的意义**：$L$ 的核是常数（第零阶 chaos），对应 $\delta$ 的值域与常数正交（第二讲 §7.2 提过）；$J\_{u\_{0}}$ 的核（零边值）非平凡则对应共轭点、极小性丢失。把"核何时非平凡"当作核心问题，是 Morse 理论（第十七讲）的出发点，而 OU 算子的谱分析是同一思想在无穷维概率空间中少有的完全可算的样本。

## 七、小结与自测习题

**小结。**（1）二阶变分 $\delta^{2} I(u\_{0}, \varphi)$ 是泛函的 Hessian：半正定是必要条件，带 $\lambda$ 的强制性正定是充分条件（定理 3.1 后半）。（2）尖峰试验函数提取出逐点部分：Legendre-Hadamard 条件 $L\_{pp}$ 沿轨道半正定（必要）、严格版是正定；它与块矩阵整体正定都不必要（例 3.2 的短区间效应），单独也不充分。（3）把 $\delta^{2} I$ 当作新泛函 $Q\_{u\_{0}}$ 再变分，得到 Jacobi 方程与 Jacobi 算子；二阶变分的零方向必然是 Jacobi 场（定理 3.2）。（4）共轭点是非零 Jacobi 场在两点同时为零的点：内部共轭点否决极小性（定理 3.3）；曲面测地线中它由 Gauss 曲率决定（$K > 0$ 时首个共轭点在 $\pi / \sqrt{K}$）。（5）$N = 1$ 时，正 Jacobi 场经 Jacobi 恒等式把 $Q$ 配方为完全平方，给出完整充分性（定理 3.4）；$N > 1$ 与强极小留待[第四讲](2026-11-07-DrX-variational-lecture-04.html)的场论（链接为系列下一篇，发布后生效）。随机一侧的对应：Øksendal 验证定理给全局型充分性，LQ 问题是二阶条件自动满足的典范；Nualart 的 OU 生成元 $L = -\delta D$ 则示范了二阶自伴算子的谱如何被完全算清。

**习题 1（原书习题 1(3)）** 求 $I(u) = \int\_{0}^{b} (u^{2} + \dot{u}^{2})\, dt$ 在 $M = \lbrace v \in C^{1}([0, b]) \mid v(0) = 0, v(b) = B \rbrace$ 上的极小点，并用本讲两种方法各判定一次（强制性估计与共轭点）。

**习题 2（原书 2.5 与 3.4 的合题）** 求 $I(u) = \int\_{a}^{b} u \sqrt{1 + \dot{u}^{2}}\, dt$（$0 < a < b$）在端点条件 $u(a) = \cosh a$、$u(b) = \cosh b$ 下的极值曲线，并证明它是严格极小点。（提示：候选是第二讲例 2.5 的悬链线特例；判定试沿候选轨道验证 Jacobi 场 $\psi = \sinh t$。）

**习题 3（例 3.2 的阈值）** 设 $I(u) = \int\_{0}^{\ell} (\dot{u}^{2} - u^{2})\, dt$，$u(0) = u(\ell) = 0$。证明：$\ell < \pi$ 时 $u = 0$ 是严格极小点；$\ell = \pi$ 时二阶变分退化（指出零方向）；$\ell > \pi$ 时 $u = 0$ 不是极小点（构造使 $I < 0$ 的容许函数）。

**习题 4（原书习题 2）** 当 $\varphi$ 绝对连续、$\dot{\varphi}$ 几乎处处存在且平方可积、$\varphi(a) = 0$ 时，证明 Poincaré 不等式 $\int\_{a}^{b} \varphi(x)^{2}\, dx \le \frac{(b - a)^{2}}{2} \int\_{a}^{b} \dot{\varphi}(x)^{2}\, dx$ 仍成立。

**参考答案要点。**
1. E-L：$\frac{d}{dt}(2\dot{u}) - 2u = 0$，即 $\ddot{u} = u$，通解 $u = C\_{1} e^{t} + C\_{2} e^{-t}$；由 $u(0) = 0$、$u(b) = B$ 定出 $u(t) = B \frac{\sinh t}{\sinh b}$。判定一（强制性）：$Q(\varphi) = \int\_{0}^{b} (\varphi^{2} + \dot{\varphi}^{2})\, dt \ge \int\_{0}^{b} \dot{\varphi}^{2} dt$ 且同时 $\ge \int \varphi^{2}$，这正是 (3.2)（取 $\lambda = 1$），严格极小。判定二（共轭点）：$A = 2 > 0$；Jacobi 方程 $\ddot{\varphi} - \varphi = 0$，$\varphi(0) = 0$、$\dot{\varphi}(0) = 1$ 的解 $\varphi = \sinh t$ 在 $(0, b]$ 上无零点，无共轭点，由定理 3.4 严格极小。
2. $L$ 不显含自变量，用 Hamilton 量守恒（同第二讲例 2.5 的演算）得 $u = C \cosh \frac{x + C\_{1}}{C}$；端点值 $\cosh a, \cosh b$ 恰由 $C = 1$、$C\_{1} = 0$ 满足，极值曲线 $u = \cosh t$。沿它：$A = L\_{pp} = \frac{u}{(1 + p^{2})^{3/2}} = \frac{\cosh t}{\cosh^{3} t} = \mathrm{sech}^{2} t > 0$；$B = L\_{pu} = \frac{p}{\sqrt{1 + p^{2}}} = \tanh t$；$C = L\_{uu} = 0$。Jacobi 方程 $\frac{d}{dt} [A \dot{\psi} + B \psi] - B \dot{\psi} = 0$ 代入 $\psi = \sinh t$：$A \dot{\psi} + B \psi = \mathrm{sech}\, t + \frac{\sinh^{2} t}{\cosh t} = \cosh t$，其导数为 $\sinh t$，而 $B \dot{\psi} = \tanh t \cdot \cosh t = \sinh t$，两项相消，$\psi$ 确是 Jacobi 场；$a > 0$ 使 $\psi = \sinh t \ge \sinh a > 0$ 于 $[a, b]$。由定理 3.4，$u = \cosh t$ 是严格极小点。
3. Jacobi 方程：$A = 2$，$C = -2$（按 $Q(\varphi) = \int (\dot{\varphi}^{2} - \varphi^{2})$ 归一化后是 $\ddot{\varphi} + \varphi = 0$），$\varphi(0) = 0$、$\dot{\varphi}(0) = 1$ 的解 $\varphi = \sin t$，其在 $(0, \ell]$ 上的首个零点是 $\pi$。$\ell < \pi$：无共轭点，$\varphi = \sin t > 0$ 于 $(0, \ell]$，左移起点构造全区间正 Jacobi 场，定理 3.4 给严格极小。$\ell = \pi$：$\varphi = \sin t \in C\_{0}^{1}$ 是零方向，$\delta^{2} I(0, \sin) = 0$（直接代入：$\int\_{0}^{\pi} (\cos^{2} t - \sin^{2} t)\, dt = 0$），二阶判定退化（事实上 $u = 0$ 仍是极小点但非严格，$I(s \sin t) \equiv 0$——本泛函是齐次二次型，$I$ 在该方向上恒为零）。$\ell > \pi$：取 $\varphi(t) = \sin \frac{\pi t}{\ell}$，$I(\varphi) = \frac{\ell}{2} \left( \frac{\pi^{2}}{\ell^{2}} - 1 \right) < 0 = I(0)$，$u = 0$ 不是极小点。
4. 照引理 3.1 的证法即可：$\varphi(x) = \int\_{a}^{x} \dot{\varphi}(s)\, ds$ 几乎处处成立（绝对连续），Schwarz 不等式在 $L^{2}$ 中同样可用，余下步骤不变。意义：Poincaré 不等式、二阶变分的定义域都可以放在 $H^{1}$ 类函数上——这正是第十讲 Sobolev 空间的入口。

## 参考文献

[1] 张恭庆. 变分学讲义. 北京: 高等教育出版社, 2011. ISBN 978-7-04-031958-3.（第三讲，pp. 29–41）

[2] Øksendal, B. Stochastic Differential Equations: An Introduction with Applications. 5th edition. Berlin: Springer, 1998.（§11.2，定理 11.2.2、例 11.2.4）

[3] Nualart, D. The Malliavin Calculus and Related Topics. 2nd edition. Berlin: Springer, 2006.（§1.4.2）
