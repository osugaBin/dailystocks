# DrX-张恭庆《变分学讲义》第十九讲：最优控制问题

**DrX Quantitative Research** · 2026年12月10日

[第十八讲](2026-12-10-DrX-variational-lecture-18.html) · [第二十讲](2026-12-10-DrX-variational-lecture-20.html)

第十八讲讲的是变分问题的数值方法——把无限维的极小化问题离散成有限维问题，再用数值算法求解。本讲换一个方向：不是近似，而是换一套必要条件。最优控制问题是一类特殊的变分问题，在工程、经济等领域有广泛的应用 [1，§19.1]。它的特殊之处，也是本讲的核心转折，在于实现泛函极值的函数常常不是连续的——控制经常是跳跃的（switching），在两个极值之间来回切换。这样的极值函数根本不在 Euler-Lagrange 方程的适用范围之内：Euler-Lagrange 方程要求极值函数足够光滑，而最优控制偏偏可以间断。取而代之的必要条件，是 Pontryagin 极大值原理：最优控制在每一点逐点极大化 Hamilton 量。

本讲先要分清两类变量。状态变量描写系统所处的状态，一般由向量表示（如小车的位置 $x$），其变化集合为向量空间 $\mathbb{R}^{n}$ 中的子集；控制变量是人可以操作的变量（如小车所受的外力 $u$），一切可允许的控制变量组成的集合记作 $U$ [1，§19.1]。状态变量由状态方程决定，控制变量由人选择；最优控制问题就是：在状态方程的约束下，选择控制变量使价值泛函达到极值。本讲按张恭庆《变分学讲义》第十九讲（[1]，pp. 283–294）逐节展开：§19.1 从滚动小车出发建立问题的提法；§19.2 陈述并形式证明 Pontryagin 极大值原理，再用它解出前面的三个例子；§19.3 用 Krein-Milman 定理证明 bang-bang 原理。最后一节是两本英文书的对应物：Øksendal 的 HJB 方程与验证定理，Nualart 的 Clark-Ocone 公式与对冲。

## 一、问题的提法：状态变量与控制变量

### 1.1 例 19.1：滚动小车

把质量为 $m = 1$ 的小滚动车放在 $x$ 坐标轴上，从静止点 $x = 0$ 出发，要想恰好走时间 $T$ 达到点 $x = L$，问在不考虑摩擦力与空气阻力的前提下，应怎样加非负的外力 $u \geqslant 0$，使得所做的功 $W$ 最小 [1，§19.1]？用 $x(t)$ 表示小车在时刻 $t$ 的位置，$v(t)$ 是此刻小车的速度，用 $u(t)$ 表示在时刻 $t$ 小车所受的外力。它们之间关系如下：

$$
\frac{dx}{dt} = v,
$$

$$
\frac{dv}{dt} = u,
$$

$$
x(0) = 0, \qquad v(0) = 0,
$$

$$
x(T) = L.
$$

可控制的外力属于集合

$$
U = \lbrace u \in L^{\infty}(\lbrack 0, T \rbrack) \mid u \geqslant 0 \rbrace.
$$

外力所做的功

$$
W = \int\_0^L u \, dx = \int\_0^T uv \, dt = \int\_0^T \dot{v} v \, dt = \frac{v^{2}(T)}{2}.
$$

最后一步用到 $v(0) = 0$：$\int\_0^T \dot{v} v \, dt = \frac{1}{2} \lbrack v^{2}(T) - v^{2}(0) \rbrack = \frac{v^{2}(T)}{2}$。我们要求解约束极小化问题

$$
\min \left\lbrace W = \int\_0^T uv \, dt \, \Bigm| \, \frac{dx}{dt} = v, \frac{dv}{dt} = u, x(0) = 0, v(0) = 0, \int\_0^T v \, dt = L, u \in U \right\rbrace.
$$

注意这个问题的提法已经与经典变分问题不同：被积函数 $L(v, u) = uv$ 依赖于控制 $u$，而 $u$ 与状态 $v$ 之间只由微分方程 $\dot{v} = u$ 联系，没有 $u$ 必须连续的要求。下面的四步分析将表明，这个问题在连续控制中没有极小元——极小值只能由间断控制逼近，甚至只能由脉冲力达到。

### 1.2 四步分析：下界、严格大于、脉冲逼近、变号

**$1^{\circ}$ 在指定的约束条件下，$W \geqslant \frac{L^{2}}{2T^{2}}$。** 事实上 $v$ 是连续的，根据积分中值定理，存在 $t\_0 \in (0, T)$ 使得 $v(t\_0) = \frac{L}{T}$ [1，§19.1]。由于 $u \geqslant 0$，$v$ 是不减的，所以

$$
W = \frac{v^{2}(T)}{2} \geqslant \frac{v^{2}(t\_0)}{2} = \frac{L^{2}}{2T^{2}}.
$$

这里的论证只用了两件事：平均速度是 $\frac{L}{T}$，以及速度不减。非负的外力只能加速，不能减速，所以末速度不低于中途的某个速度，而中途必有一个时刻速度恰好等于平均速度。

**$2^{\circ}$ 我们进一步断言：$W > \frac{L^{2}}{2T^{2}}$。** 事实上，若存在控制 $u$ 使得 $W = \frac{L^{2}}{2T^{2}}$，那么必然存在 $t\_0 \in (0, T)$ 满足

$$
v(t) = v(t\_0) = \frac{L}{T}, \quad \forall t \in \lbrack t\_0, T \rbrack,
$$

$$
v(t\_0) = \max\_{t \in \lbrack 0, t\_0 \rbrack} v(t).
$$

由此可得

$$
L = \int\_0^{t\_0} v(t) \, dt + \frac{L}{T}(T - t\_0),
$$

即

$$
\frac{L}{T} t\_0 = \int\_0^{t\_0} v(t) \, dt,
$$

从而 $v(t) \equiv \frac{L}{T}$。这与 $v(0) = 0$ 矛盾 [1，§19.1]。所以下界 $\frac{L^{2}}{2T^{2}}$ 在容许控制中取不到：任何一个非负控制做的功都严格大于它。论证的关键是"平均等于最大值则函数恒等于最大值"：在 $\lbrack 0, t\_0 \rbrack$ 上 $v(t) \leqslant \frac{L}{T}$，而积分平均恰好等于 $\frac{L}{T}$，故 $v$ 在 $\lbrack 0, t\_0 \rbrack$ 上恒等于 $\frac{L}{T}$，与从静止出发矛盾。

**$3^{\circ}$ 我们考虑间断的 $u$。** 令

$$
u(t) = a, \quad t \in \lbrack 0, T\_0 \rbrack.
$$

$$
u(t) = 0, \quad t \in (T\_0, T \rbrack.
$$

其中 $a, T\_0$ 是参数，则有解

$$
v(t) = at, \quad t \in \lbrack 0, T\_0 \rbrack.
$$

$$
v(t) = aT\_0, \quad t \in (T\_0, T \rbrack.
$$

这时

$$
W = \int\_0^{T\_0} a^{2} t \, dt = \frac{a^{2} T\_0^{2}}{2},
$$

$$
L = \int\_0^T v \, dt = \frac{aT\_0^{2}}{2} + aT\_0(T - T\_0) = aTT\_0 - \frac{aT\_0^{2}}{2}.
$$

当 $aT\_0 = \frac{L}{T}$，且 $T\_0 \to 0$ 时，$W \to \frac{L^{2}}{2T^{2}}$ [1，§19.1]。对应的控制外力是 $u(t) = \frac{L}{T} \delta(t)$，其中 $\delta(t)$ 是脉冲函数。因此脉冲力 $u = \frac{L}{T} \delta(t)$ 产生匀速 $v = \frac{L}{T}$，实现 $W$ 的极小值 $W = \frac{L^{2}}{2T^{2}}$，但脉冲力不是物理的。

这里要补一句书中没有明说的话：上面这族间断控制只是渐近地逼近下界——取 $aT\_0 = \frac{L}{T}$ 时，实际位移是 $L - \frac{L T\_0}{2T}$，比 $L$ 略小；只有在极限 $T\_0 \to 0$ 时位移才趋于 $L$、功才趋于下界。真正精确达到下界的是脉冲力：它在 $t = 0$ 的瞬间把速度从 $0$ 提到 $\frac{L}{T}$，此后匀速行驶恰好走完 $L$。脉冲力在数学上是 Dirac 测度，不在 $L^{\infty}$ 控制集里——这正是"下界存在但取不到"的根源：容许控制集 $U$ 对这样的极限不封闭。

**$4^{\circ}$ 如果允许 $u$ 变号，那么可控集合变为 $U = L^{\infty}(\lbrack 0, T \rbrack)$。** 我们取 $u = a \left(\frac{T}{2} - t\right)$，便得到

$$
v = a \left(\frac{T}{2} t - \frac{t^{2}}{2}\right), \quad v(T) = 0,
$$

从而 $W = 0$ [1，§19.1]。参数 $a$ 由终态条件 $x(T) = L$ 定出：$\int\_0^T v \, dt = \frac{aT^{3}}{12} = L$，故 $a = \frac{12L}{T^{3}}$。使得 $W = 0$ 的解很多。例如，取

$$
u(t) = a, \quad t \in \lbrack 0, T\_0 \rbrack.
$$

$$
u(t) = 0, \quad t \in (T\_0, T - T\_0).
$$

$$
u(t) = -a, \quad t \in \lbrack T - T\_0, T \rbrack.
$$

就有

$$
v(t) = at, \quad t \in \lbrack 0, T\_0 \rbrack.
$$

$$
v(t) = aT\_0, \quad t \in (T\_0, T - T\_0).
$$

$$
v(t) = a(T - t), \quad t \in \lbrack T - T\_0, T \rbrack.
$$

仍然是 $W = 0$。特别地，取 $T\_0 = \frac{T}{2}$，控制变量 $u$ 跳跃地取正负不同的常值 $\pm a$。这种控制称为砰砰（bang-bang）控制 [1，§19.1]。此时 $a$ 同样由终态条件定出：$x(T) = aT\_0(T - T\_0) = \frac{aT^{2}}{4} = L$，故 $a = \frac{4L}{T^{2}}$。

$W = 0$ 是绝对下界——因为 $W = \frac{v^{2}(T)}{2} \geqslant 0$ 恒成立——所以一旦允许外力变号，下界立刻可以达到，而且达到的方式不唯一：先加速、后减速，让末速度回到零，做的功就全部"还"回来了。这个例子把最优控制的两个特征一次讲清：最优控制可以间断（跳跃的 switching），而且极小元可以不唯一。Euler-Lagrange 方程对这样的对象无能为力。

### 1.3 一般提法：状态方程、终态集与价值泛函

从这个例子可以看出，在最优控制问题的提法中，变量分为两类：状态变量与控制变量 [1，§19.1]。状态变量描写系统所处的状态，一般由向量表示（如前例中的 $x$），其变化集合为一个向量空间 $\mathbb{R}^{n}$ 中的子集 $Y$。控制变量是人可以操作的变量（如前例中的 $u$），一切可允许的控制变量组成的集合记作 $U$。它是 $L^{1}(\lbrack 0, T \rbrack)$ 中的一个子集，经常由逐段连续函数组成。

在最优控制问题中，要给定描写系统变化规律的状态方程：

$$
\dot{x} = f(t, x, u), \quad t \in (0, T).
$$

要给定初态 $x(0) = x\_0$ 和终态集合 $x(T) \in B$，要通过 Lagrange 函数 $L: \lbrack 0, T \rbrack \times \mathbb{R}^{n} \times \mathbb{R}^{N} \to \mathbb{R}^{1}$ 定义价值泛函

$$
J(u) = \int\_0^T L(t, x(t), u(t)) \, dt.
$$

所要确定的是 $u \in U$，使得

$$
\min\_{u \in U} J(u).
$$

与经典变分问题对照：经典问题是选一条曲线 $x(t)$ 使泛函极小，控制变量与状态变量合而为一；最优控制问题是选一个控制 $u(t)$，状态 $x(t)$ 由状态方程随 $u$ 而定，泛函通过 $x$ 与 $u$ 两者依赖于 $u$。终态集 $B$ 可以是一个点（终态固定）、一个集合（终态部分自由），也可以是全空间（终态完全自由）——终态自由的程度，决定了后面横截条件的形式。

**例 19.1（续）** 在前面给出的例子中，状态方程是

$$
\dot{x} = v,
$$

$$
\dot{v} = u, \quad t \in \lbrack 0, T \rbrack.
$$

初态和终态集是

$$
x(0) = 0, \qquad v(0) = 0, \qquad B = \lbrace (L, v) \mid v \in \mathbb{R}^{1} \rbrace.
$$

这里 $B$ 的记号意思是：终态只固定 $x(T) = L$，$v(T)$ 自由。可允许控制集是

$$
U = \lbrace u \in L^{\infty}(\lbrack 0, T \rbrack, \mathbb{R}^{1}) \mid u(t) \geqslant 0 \rbrace.
$$

Lagrange 函数 $L = u \cdot v$ 定义的价值泛函是

$$
J(u) = W = \int\_0^T uv \, dt = \int\_0^T L(v, u) \, dt.
$$

### 1.4 例 19.2：再投资问题

拿出多大的产出部分进行再投资，可以使市场总产量极大化 [1，§19.1]？设某产品生产速度（单位时间产量）为 $q = q(t)$，其增长的加速度 $\dot{q}$ 正比于该产品再投资的百分数 $u$，

$$
\dot{q} = \alpha u q, \quad t \in \lbrack 0, T \rbrack,
$$

其中 $\alpha > 0$ 是给定的，初态也是给定的，

$$
q(0) = q\_0.
$$

对于终态没有限制，即 $B = \mathbb{R}^{1}$。市场的总产量为

$$
I = \int\_0^T (1 - u) q \, dt.
$$

我们控制产品再投资的百分数 $u \in U$，其中

$$
U = \lbrace v \in L^{\infty}(0, T) \mid v(t) \in \lbrack 0, 1 \rbrack \rbrace,
$$

使之极大化市场的总产量

$$
\max \lbrace I \mid u \in U \rbrace.
$$

此处要指出原书的一处排版之误：原书把控制集印作 $v(t) \in \lbrack 0, T \rbrack$，但 $u$ 是再投资的百分数，取值范围应为 $\lbrack 0, 1 \rbrack$，$\lbrack 0, T \rbrack$ 疑为排版之误；后文最优控制恰在 $u = 1$ 与 $u = 0$ 之间转换，亦可佐证。这个例子与小车问题形成对照：小车问题是极小化做功，再投资问题是极大化产量；小车问题的控制集是半直线 $u \geqslant 0$，再投资问题的控制集是紧区间 $\lbrack 0, 1 \rbrack$。极大化与极小化只差一个符号，但控制集是否紧，决定了后面极大值原理的表述形式——定理 19.1 要求控制取值于紧集 $C$。

### 1.5 例 19.3：Ramsey 经济增长模型

Ramsey 早在 1928 年就提出了如下的经济增长模型 [1，§19.1]。此处先记一处原书拼写不一：本例标题中印作"Ramsey"，而正文中两处印作"Ramsay"，§19.2 末的续例中则通作"Ramsey"；以下统一写作 Ramsey。

设人均投资为 $i$，人均消费为 $c$，人均国民收入为 $x = i + c$。假设 $x$ 是人均资本总量 $k$ 的函数 $f(k)$。假设人口增长率为 $\alpha$，人口总量随时间增长，$L(t) = L\_0 e^{\alpha t}$。资本总量为 $K = kL$，那么总投资为 $I = \frac{dK}{dt}$。它们之间有如下关系：

$$
i = \frac{I}{L} = \frac{1}{L} \frac{dK}{dt} = \frac{dk}{dt} + \frac{k}{L} \frac{dL}{dt} = \frac{dk}{dt} + \alpha k.
$$

衡量社会消费效用的目标函数

$$
W(c) = \int\_0^{\infty} e^{-pt} u(c(t)) \, dt,
$$

其中 $p > 0$ 称为折现因子，$u(c)$ 称为消费者的效用函数。Ramsey 提出在约束

$$
\frac{dk}{dt} = f(k) - \alpha k - c, \quad k(0) = k\_0
$$

之下极大化 $W(c)$ [1，§19.1]。

注意两点。第一，这里的 $u(c)$ 是效用函数，不要与控制变量 $u$ 混淆；本例的控制变量是消费 $c$，状态变量是人均资本 $k$，状态方程就是上面的资本积累方程 $\dot{k} = f(k) - \alpha k - c$：人均产出 $f(k)$ 减去人口增长摊薄的 $\alpha k$，再减去消费 $c$，剩下的就是人均资本的增加。第二，这是一个无穷时区上的问题（积分到 $\infty$），折现因子 $e^{-pt}$ 保证目标函数收敛；无穷时区没有通常意义的终态条件，横截条件要换成极限形式，见 §2.7。

## 二、Pontryagin 极大值原理

### 2.1 定理 19.1 的陈述

考虑下列最优控制问题 [1，§19.2]。设状态变量 $x \in W^{1, \infty}((0, T), \mathbb{R}^{n})$，控制变量 $u \in U = \lbrace v \text{ 是取值于 } \mathbb{R}^{N} \text{ 的逐段连续函数} \mid v(t) \in C \rbrace$，其中 $C \subset \mathbb{R}^{N}$ 是一个紧子集。状态方程为 $\dot{x} = F(x, u)$，其中 $F \in C^{1}(\mathbb{R}^{n} \times \mathbb{R}^{N}, \mathbb{R}^{n})$，初态 $x(0) = x\_0$ 与终态 $x(T) = x\_1$ 都是给定的。又设 $L \in C(\mathbb{R}^{n} \times \mathbb{R}^{N}, \mathbb{R}^{1})$ 是给定的一个 Lagrange 函数，定义目标泛函

$$
J(x, u) = \int\_0^T L(x(t), u(t)) \, dt.
$$

我们有下列极大值原理。

**定理 19.1** 设 $u = u^{\ast}(t)$ 是上述最优控制问题的解，对应的最优状态变量轨道是 $x = x^{\ast}(t)$，即 $(x^{\ast}(t), u^{\ast}(t))$ 使得

$$
J(x, u) = \int\_0^T L(x(t), u(t)) \, dt
$$

达到最小值，则存在一个逐段连续可微的函数 $\lambda = \lambda(t) \in \mathbb{R}^{n}$ 满足

$$
\dot{\lambda} = -H\_x(x^{\ast}, \lambda^{\ast}, u^{\ast}),
$$

其中

$$
H(x, \lambda, u) = -L(x, u) + \lambda F(x, u).
$$

此外，$H$ 沿最优轨道 $\lbrace (x^{\ast}(t), \lambda(t), u^{\ast}(t)) \mid t \in (0, T) \rbrace$ 是常数

$$
E = \sup\_{v \in C} H(x^{\ast}(t), \lambda(t), v).
$$

我们把函数 $H(x, \lambda, u)$ 也称为 Hamilton 量，而称 $\lambda$ 为共轭变量 [1，§19.2，定理 19.1]。

定理的含义要逐句读。第一，存在一个共轭变量 $\lambda(t)$，它与状态 $x(t)$ 维数相同，满足一个与状态方程方向相反的微分方程 $\dot{\lambda} = -H\_x$：状态方程向前演化，共轭方程向后演化，$\lambda$ 度量的是"状态在时刻 $t$ 变化一个单位，会使最优值变化多少"——即状态的影子价格。第二，Hamilton 量 $H = -L + \lambda F$ 沿最优轨道是常数，而且这个常数等于 $H$ 在每一点关于控制变量 $v \in C$ 的上确界：最优控制 $u^{\ast}(t)$ 在每一个时刻 $t$ 都逐点极大化 $H$。这就是"极大值原理"之名的由来——最优性条件不是一个积分等式，而是一个逐点的极大化条件；控制可以在不同时刻取不同的极大化子，于是跳跃的、最优的间断控制被允许了。第三，注意 Hamilton 量的符号约定：极小化问题用 $H = -L + \lambda F$；后面 §2.6、§2.7 的极大化问题，原书改写 $H = L + \lambda F$（见 §2.7 的说明），两种写法都是"逐点极大化 $H$"，不要混淆。

### 2.2 形式证明四步（Macki–Strauss）

这个定理的证明很长，已超出本课程范围。原书采用 J. Macki 和 A. Strauss 给出的一个形式证明，也参见 C. R. MacCluer 的著作 [1，§19.2]。所谓"形式"，意思是证明假设值函数足够光滑——这个假设一般不成立，严格理论要用粘性解；但形式证明把极大值原理的来龙去脉讲得最清楚，值得逐行跟下来。

$1^{\circ}$ **假定**对任意初态 $x^{0}$，存在 $T\_0 > 0$，存在 $u = u(x^{0}, t) \in U$ 极小化价值泛函。即存在一条最优路径，$y = x(x^{0}, t)$，$t \in \lbrack 0, T\_0 \rbrack$，满足：$\dot{y} = F(y, u)$，$y(0) = x^{0}$，$y(T\_0) = x\_1$，并且使得

$$
I(x^{0}) := \min\_{v \in U} \int\_0^{T\_0} L(y(t), v(t)) \, dt = \int\_0^{T\_0} L(y(t), u(t)) \, dt.
$$

这里 $I(x^{0})$ 是值函数：从初态 $x^{0}$ 出发、到达终态 $x\_1$ 的最小代价。由局部最小化原理，$(u(x^{0}, t), x(x^{0}, t))$ 在 $(t, T\_0 \rbrack$ 也应该是最优的，所以有

$$
I(x(x^{0}, t)) = \int\_t^{T\_0} L(x(x^{0}, s), u(x^{0}, s)) \, ds.
$$

这一步是动态规划原理的雏形：最优路径的后半段，从中途状态出发看，仍然是最优的。

$2^{\circ}$ **假设 $I$ 是可微的**，并且假设 $u$ 是逐段连续的，那么除去有限多个点外，对任意 $t$ 有

$$
0 = L(x(x^{0}, t), u(x^{0}, t)) + \nabla I(x(x^{0}, t)) \cdot \dot{x}(x^{0}, t)
$$

$$
= L(x(x^{0}, t), u(x^{0}, t)) + \nabla I(x(x^{0}, t)) F(x(x^{0}, t), u(x^{0}, t)).
$$

推导是把 $1^{\circ}$ 的等式两边对 $t$ 求导：左端 $\frac{d}{dt} I(x(x^{0}, t)) = \nabla I \cdot \dot{x}$，右端 $\frac{d}{dt} \int\_t^{T\_0} L \, ds = -L$。当 $x^{0} = x\_0$ 时，取 $u = u^{\ast}(x\_0, t)$，有 $x = x^{\ast}(x\_0, t)$，就得到

$$
0 = L(x^{\ast}(x\_0, t), u^{\ast}(x\_0, t)) - \lambda F(x^{\ast}(x\_0, t), u^{\ast}(x\_0, t))
$$

$$
= -H(x^{\ast}(x\_0, t), \lambda(t), u^{\ast}(x\_0, t)),
$$

其中 $\lambda(t) = -\nabla I(x^{\ast}(x\_0, t))$。因为 $x^{\ast}(x\_0, t)$ 是逐段可微的，所以 $\lambda$ 是逐段连续的，并且沿最优轨道 $(x^{\ast}, \lambda, u^{\ast})$，

$$
H(x^{\ast}(x\_0, t), \lambda(t), u^{\ast}(x\_0, t)) = 0.
$$

共轭变量在这里第一次现身：$\lambda = -\nabla I$，即值函数梯度的负值——状态的影子价格。$H = 0$ 沿最优轨道成立，这是定理中"常数 $E$"在这一符号约定下的具体取值：下面第 $3^{\circ}$ 步将证明 $H \leqslant 0$ 对一切 $v \in C$ 成立，所以上确界 $E = 0.00$；定理的一般陈述只断言 $E$ 为常数且等于逐点上确界，这里的形式证明给出了它在 $\lambda = -\nabla I$ 这一规范化下的值。

$3^{\circ}$ 我们再来证明

$$
H(x^{\ast}(t), \lambda(t), v) \leqslant 0, \quad \forall v \in C, \; \forall t \in (0, T).
$$

事实上，任取 $v \in C$，方程组 $\dot{x} = F(x, v)$，$x(0) = x\_0$ 有局部解 $x = \tilde{x}(t)$。一般说来，$\tilde{x}$ 不是从 $x\_0$ 到 $\tilde{x}(t)$ 的最优轨道，我们只能有

$$
I(x\_0) \leqslant \int\_0^t L(\tilde{x}, v) \, ds + I(\tilde{x}(t)),
$$

即对于足够小的 $t > 0$，

$$
-\frac{I(\tilde{x}(t)) - I(x\_0)}{t} \leqslant \frac{1}{t} \int\_0^t L(\tilde{x}, v) \, ds.
$$

由此推出

$$
-\frac{d}{dt} I(\tilde{x}(t)) \Bigm|\_{t = 0} \leqslant L(x\_0, v),
$$

而左边的微分等于

$$
-\nabla I(x\_0) \cdot \dot{\tilde{x}}(0) = -\nabla I(x\_0) \cdot F(x\_0, v).
$$

我们可以沿轨道 $x^{\ast}(x\_0, t)$ 取任意时刻 $t$ 的状态 $x^{\ast}(x\_0, t)$ 为初值，便得到

$$
H(x^{\ast}(x\_0, t), \lambda(t), v) \leqslant 0, \quad \forall v \in C, \; \forall t \in \lbrack 0, T \rbrack.
$$

这一步是不等式方向的关键：任意控制 $v$ 走一小段再接上最优后半段，总代价不低于全局最优，于是 $H$ 在最优点取到上确界。注意 $v$ 是任意的常值控制（或任意容许控制在一点的取值），所以结论是逐点的：最优控制在每一点都极大化 $H$。

$4^{\circ}$ 最后我们证明 $\lambda$ 满足共轭方程。令

$$
h(x, u) = -L(x, u) - \nabla I(x) F(x, u).
$$

从前面已经证明的结论可以知道，$\forall t \in (0, T)$，函数 $h$ 除去有限多个点外，当 $x = x^{\ast}(t)$，$u = u^{\ast}(t)$ 时达到极大值。**假设** $I \in C^{2}$。直接计算得到

$$
0 = \frac{\partial h}{\partial x\_i} = -\frac{\partial L}{\partial x\_i} - \frac{\partial (\nabla I \cdot F)}{\partial x\_i}
$$

$$
= -\frac{\partial L}{\partial x\_i} - \frac{\partial}{\partial x\_i} \left(\sum\_{j = 1}^{n} \frac{\partial I}{\partial x\_j} F\_j\right)
$$

$$
= -\frac{\partial L}{\partial x\_i} - \sum\_{j = 1}^{n} \frac{\partial^{2} I}{\partial x\_i \partial x\_j} F\_j - \sum\_{j = 1}^{n} \frac{\partial F\_j}{\partial x\_i} \frac{\partial I}{\partial x\_j}
$$

$$
= -\frac{\partial L}{\partial x\_i} + \sum\_{j = 1}^{n} \frac{\partial \lambda\_i}{\partial x\_j} \dot{x}\_j + \sum\_{j = 1}^{n} \lambda\_j \frac{\partial F\_j}{\partial x\_i},
$$

所以

$$
\dot{\lambda}\_i = \sum\_{j = 1}^{n} \frac{\partial \lambda\_i}{\partial x\_j} \dot{x}\_j = \frac{\partial L}{\partial x\_i} - \sum\_{j = 1}^{n} \lambda\_j \frac{\partial F\_j}{\partial x\_i} = -\frac{\partial H}{\partial x\_i}.
$$

这就是

$$
\dot{\lambda} = -H\_x(x^{\ast}(x\_0, t), \lambda(t), u^{\ast}(x\_0, t)).
$$

计算中有两处要看清。第一，$\lambda\_i = -\frac{\partial I}{\partial x\_i}$，所以 $\frac{\partial \lambda\_i}{\partial x\_j} = -\frac{\partial^{2} I}{\partial x\_i \partial x\_j}$，第三行的第二项变号后正是 $\sum\_{j} \frac{\partial \lambda\_i}{\partial x\_j} \dot{x}\_j$，而它按链式法则就是 $\dot{\lambda}\_i$。第二，求和上限原书四处均印作 $N$，$F$ 的分量个数与状态变量的维数同为 $n$，求和应到 $n$ 为止，$N$ 疑为 $n$ 之误；此处已按 $n$ 书写。至此，极大值原理的三个结论——共轭方程、$H$ 沿最优轨道为常数、$H$ 被最优控制逐点极大化——全部从值函数 $I$ 的光滑性假设下推出。严格理论的困难正在于值函数一般不可微，这一点在第四节对照 Øksendal 时再展开。

### 2.3 注 19.1：Hamilton 方程组

我们把 $H(x, \lambda, u)$ 称为 Hamilton 量，这是因为轨道 $(x^{\ast}(t), \lambda(t), u^{\ast}(t))$ 满足下列 Hamilton 方程组 [1，§19.2，注 19.1]：

$$
\dot{x} = F(t, x, u) = H\_\lambda(x, \lambda, u),
$$

$$
\dot{\lambda} = -H\_x(x, \lambda, u).
$$

这是经典力学的 Hamilton 正则方程在最优控制中的翻版：状态 $x$ 是"位置"，共轭变量 $\lambda$ 是"动量"，$H$ 是 Hamilton 量；第一式说状态按 $H$ 对动量的偏导数演化（即状态方程本身），第二式说动量按 $H$ 对位置的偏导数的负值演化（即共轭方程）。原书此处把 $F$ 写作 $F(t, x, u)$，与定理陈述的自治形式 $F(x, u)$ 略有出入，含义相同：$H\_\lambda = F$ 恒成立，无论 $F$ 是否显含 $t$。

### 2.4 注 19.2：横截条件

在这个定理中，如果末端向量 $x(T) = x\_1$ 有几个分量事先没有确定，那么在共轭变量 $\lambda(T)$ 中相应的分量就必须是 $0$ [1，§19.2，注 19.2]。这就是横截条件：终态自由的分量没有约束，它的影子价格在终点为零。下面三个续例中，例 19.1 的 $v(T)$ 自由、例 19.2 的 $q(T)$ 自由、例 19.3 的无穷时区极限条件，都是注 19.2 的应用。

### 2.5 例 19.1 续：有界控制下的 bang-bang 解

倘若我们假设控制变量有约束 $0 \leqslant u(t) \leqslant a$，其中 $a > 0$ 是一个给定的常数 [1，§19.2]。我们引入共轭变量 $\lambda(t) = (\alpha(t), \beta(t))$，写出 Hamilton 量

$$
H = -L + \lambda F = -uv + \alpha v + \beta u = \alpha v + u(\beta - v).
$$

假设 $(x^{\ast}(t), v^{\ast}(t))$ 是最优轨道，连同共轭变量的轨道 $(\alpha, \beta)$ 使得 Hamilton 量达到极大值。因为 $v^{\ast}(t)$ 已是设定的，所以 $u(\beta - v^{\ast})$ 必须达到极大值。于是有

$$
u = a, \quad \beta > v^{\ast}.
$$

$$
u = 0, \quad \beta < v^{\ast}.
$$

$H$ 关于 $u$ 是线性的，极大化只能发生在端点：$\beta - v^{\ast}$ 的符号决定 $u$ 取上界 $a$ 还是下界 $0$——这就是 bang-bang 控制的来源。由于 $\dot{v} = u$，$v(0) = 0$，推出存在常数 $v\_0$ 使得

$$
v^{\ast} = at, \quad \beta > v^{\ast}.
$$

$$
v^{\ast} = v\_0, \quad \beta < v^{\ast}.
$$

我们再看共轭变量满足的方程

$$
\dot{\lambda} = (\dot{\alpha}, \dot{\beta}) = -H\_{(x, v)} = (0, u - \alpha).
$$

从 $\lambda(t) = (\alpha(t), \beta(t))$ 推出 $\alpha = \alpha\_0$ 是一个常数，

$$
\beta = (a - \alpha\_0) t + c, \quad u = a.
$$

$$
\beta = -\alpha\_0 t + d, \quad u = 0.
$$

其中 $c, d$ 是常数。利用 $v^{\ast}$ 与 $\beta$ 都是连续的，推出

$$
\beta - v^{\ast} = -\alpha\_0 t + c, \quad d = c + v\_0.
$$

这里 $v\_0 = aT\_0$ 是匀速段的速度。注意到末端 $v(T)$ 没有确定，按注 19.2，应当 $\beta(T) = 0$。然而 $-\alpha\_0 t + c = 0$ 只有一个根 $T\_0 = \frac{c}{\alpha\_0}$，所以 $c \leqslant \alpha\_0 T$。于是最优控制至多切换一次：

$$
v^{\ast}(t) = at, \quad t \in \lbrack 0, T\_0).
$$

$$
v^{\ast}(t) = aT\_0, \quad t \in \lbrack T\_0, T \rbrack.
$$

$$
u(t) = a, \quad t \in \lbrack 0, T\_0).
$$

$$
u(t) = 0, \quad t \in \lbrack T\_0, T \rbrack.
$$

再利用终态条件 $x(T) = L$，我们还有

$$
L = \int\_0^T v \, dt = aTT\_0 - \frac{aT\_0^{2}}{2},
$$

$$
T\_0 = T - \sqrt{T^{2} - \frac{2L}{a}}, \quad a \geqslant \frac{2L}{T^{2}}.
$$

$$
T\_0 = \text{无解}, \quad a < \frac{2L}{T^{2}}.
$$

解二次方程 $aT\_0^{2} - 2aTT\_0 + 2L = 0$ 得 $T\_0 = T \pm \sqrt{T^{2} - \frac{2L}{a}}$，取减号（切换点在区间内）。判别式非负的条件 $a \geqslant \frac{2L}{T^{2}}$ 有明确的物理意义：即使全程满功率 $u \equiv a$，小车也只能走 $x(T) = \frac{aT^{2}}{2}$；若 $a < \frac{2L}{T^{2}}$，则 $\frac{aT^{2}}{2} < L$，在时间 $T$ 内根本到不了 $L$，问题无解。这正是 §1.2 第 $3^{\circ}$ 步的间断控制在有界控制下的版本：先以最大外力加速到 $T\_0$，再滑行到终点；切换时刻由终态条件唯一确定。

### 2.6 例 19.2 续：先全投资，后零投资

回到极大化市场总产量问题 [1，§19.2]。引入共轭变量 $\lambda$，Hamilton 量是

$$
H = L + \lambda F = (1 - u) q + \lambda (\alpha u q) = (1 - u + \lambda \alpha u) q.
$$

注意这里是极大化问题，原书把上式写作 $H = -L + \lambda F$，符号标注与定理 19.1 的约定并不自洽：按极小化问题的约定应为 $H = -L + \lambda F$，而此处实际取的是 $H = L + \lambda F$（$L = (1 - u) q$ 为被极大化的瞬时产量）；两种写法的最优性条件一致，都是逐点极大化 $H$。此处按实际取值书写。

$1^{\circ}$ 因为 $q \geqslant 0$，故极大化 $H$ 等价于极大化 $-u + \lambda \alpha u = (\lambda \alpha - 1) u$。所以最优控制变量应取为

$$
u(t) = 1, \quad \alpha \lambda(t) > 1.
$$

$$
u(t) = 0, \quad \alpha \lambda(t) < 1.
$$

$H$ 关于 $u$ 仍是线性的，极大化仍发生在端点：再投资比例要么 $1.00$（全部再投资），要么 $0.00$（全部投入市场），没有中间值。

$2^{\circ}$ 共轭变量 $\lambda$ 满足方程

$$
\dot{\lambda} = -H\_q = -(1 - u + \lambda \alpha u),
$$

即 $\dot{\lambda} + \lambda \alpha u = u - 1$，故有

$$
\dot{\lambda} + \alpha \lambda = 0, \quad u = 1.
$$

$$
\dot{\lambda} = -1, \quad u = 0.
$$

得解

$$
\lambda(t) = c e^{-\alpha t}, \quad u = 1.
$$

$$
\lambda(t) = -t + d, \quad u = 0.
$$

其中 $c, d$ 是常数。

$3^{\circ}$ 末端条件。因为 $q(T)$ 不确定，所以有 $\lambda(T) = 0$。这表明 $u(T) \ne 1$，只能是

$$
u = 0, \quad d = T.
$$

这个结论也是合理的，因为在生产周期之末再投资没有意义 [1，§19.2]。

$4^{\circ}$ 控制变量的转换。在 $1^{\circ}$ 中我们已经知道，控制变量 $u$ 的值应在 $\alpha \lambda(t) - 1 = 0$，即 $t\_s = T - \frac{1}{\alpha}$ 时转换。

我们最终得到解

$$
u(t) = 1, \quad t \in (0, t\_s).
$$

$$
u(t) = 0, \quad t \in (t\_s, T).
$$

$$
q(t) = q\_0 e^{\alpha t}, \quad 0 < t < t\_s.
$$

$$
q(t) = q\_0 e^{\alpha t\_s}, \quad t\_s < t < T.
$$

$$
I = \int\_{t\_s}^T q\_0 e^{\alpha t\_s} \, dt = q\_0 e^{\alpha t\_s} (T - t\_s) = \frac{q\_0}{\alpha} e^{\alpha (T - \frac{1}{\alpha})}.
$$

切换时刻的推导值得补一步：在 $u = 0$ 的末段，$\lambda(t) = -t + T$，切换条件 $\alpha \lambda(t) = 1$ 即 $\alpha (T - t) = 1$，解得 $t\_s = T - \frac{1}{\alpha}$。经济含义是：离终点还有 $\frac{1}{\alpha}$ 的时间时，再投资的边际收益恰好等于边际成本；此后把全部产出投入市场。最优产量 $I = \frac{q\_0}{\alpha} e^{\alpha (T - \frac{1}{\alpha})}$ 的结构也很清楚：$q\_0 e^{\alpha t\_s}$ 是切换时刻的生产速度，$T - t\_s = \frac{1}{\alpha}$ 是最后一段纯产出的时间。

补充说明（原书未讨论的边界情形）：若 $T \leqslant \frac{1}{\alpha}$，则 $t\_s \leqslant 0$，切换点落在区间之外，最优控制在全程取 $u = 0$——此时 $\alpha \lambda(t) = \alpha (T - t) \leqslant \alpha T \leqslant 1.00$ 恒成立，与 $u = 0$ 的极大化条件自洽；总产量 $I = q\_0 T$。也就是说，生产周期太短时，任何再投资都来不及在终点前收回成本，最优策略是不投资。

### 2.7 例 19.3 续：Ramsey–Cass–Koopmans 模型

回到 Ramsey 经济增长模型 [1，§19.2]。极大化 $W(c)$ 相当于极小化 $-W(c)$。我们引入共轭变量 $\lambda$ 以及 Hamilton 量，

$$
H(k, \lambda, c) = e^{-pt} u(c) + \lambda (f(k) - \alpha k - c),
$$

得到最优条件

$$
\frac{\partial H}{\partial c} = u'(c) e^{-pt} - \lambda = 0,
$$

以及

$$
k'(t) = f(k) - \alpha k - c,
$$

$$
\lambda'(t) = -\frac{\partial H}{\partial k} = -\lambda (f'(k) - \alpha),
$$

连同初始条件 $k(0) = k\_0$。因为这是一个在半直线上的问题，还有末端条件

$$
\lim\_{t \to \infty} \lambda k(t) = 0.
$$

Ramsey 早在 1928 年就用变分法来讨论这个问题，但一直没有被人们认识到它的重要性。直到 1965 年才由经济学家 Cass 和 Koopmans 分别加以改进。今天它被称为 Ramsey-Cass-Koopmans 模型 [1，§19.2]。

最优条件 $u'(c) e^{-pt} = \lambda$ 的经济含义是：消费的边际效用经贴现后，等于资本的影子价格 $\lambda$——多消费一单位的效用，恰好等于少积累一单位资本的机会成本。共轭方程 $\lambda'(t) = -\lambda (f'(k) - \alpha)$ 说影子价格按资本边际产出净值 $f'(k) - \alpha$ 的负值增长率演化：资本越能生利，其影子价格下降得越慢。横截条件 $\lim\_{t \to \infty} \lambda k(t) = 0$ 是无穷时区对注 19.2 的替代：它要求在无穷远处，资本存量的影子价值为零——社会不应在"世界末日"还留有正价值的资本，也不应背负无穷的债务。注意这里的 Hamilton 量同样是极大化问题的写法 $H = L + \lambda F$，其中 $L = e^{-pt} u(c)$；与定理 19.1 的 $H = -L + \lambda F$ 对照，符号约定的切换规则是：极小化用 $-L$，极大化用 $+L$，最优性条件始终是"逐点极大化 $H$"。

## 三、Bang-Bang 原理

### 3.1 定义与线性系统

有一种控制，其控制变量 $u \in \mathbb{R}^{N}$ 在全过程中每个分量最多只取两个不同的值，我们称之为砰砰（Bang-Bang）控制 [1，§19.3]。例 19.1 的 $4^{\circ}$ 与 §2.5 的有界控制解都是 bang-bang 控制：$u$ 要么取上界，要么取下界，中间值从不出现。给定两个矩阵 $A \in M(n \times n)$，$B \in M(n \times N)$，设状态变量为 $x \in \mathbb{R}^{n}$，控制变量为 $u \in \mathbb{R}^{N}$。我们来考察下列线性系统

$$
\dot{x} = Ax + Bu,
$$

$$
x(0) = x^{0}.
$$

### 3.2 定理 19.2

**定理 19.2** 在线性系统 (19.5) 中，如果存在控制变量 $u^{0} \in L^{\infty}(0, T)$ 能使初态 $x(0) = x^{0}$ 变到终态 $x(T) = x^{1}$，那么必有一个砰砰控制 $u$ 实现这一目标 [1，§19.3，定理 19.2]。定理说的是可达性的"极端化"：只要终态可达，就可以用只取两个极值的控制达到——中间值对可达性没有贡献。§2.5 的小车问题是它的特例：有界控制下的最优控制只取 $0$ 与 $a$，正是因为 Hamilton 量关于 $u$ 线性、极大化发生在端点；定理 19.2 把这一现象从最优控制推广到一切可达的线性系统。

### 3.3 Krein–Milman 定理

这个定理实际上是泛函分析中 Krein-Milman 定理的一个推论。Krein-Milman 定理是关于局部凸拓扑线性空间中凸紧子集端点的一个结论。它是与 Hahn-Banach 定理等价的一个命题 [1，§19.3]。

设 $X$ 是一个局部凸拓扑线性空间，$E$ 是它的一个凸子集，一点 $x \in E$ 称为 $E$ 的端点，如果不存在 $y, z \in E$，使得 $x = \frac{y + z}{2}$。$E$ 的端点的全体叫做 $E$ 的端点集，记作 $D(E)$。

**Krein-Milman 定理** 设 $X$ 是一个局部凸拓扑线性空间，$E$ 是它的一个紧凸子集，则 $E$ 是它的端点集 $D(E)$ 的凸闭包 [1，§19.3]。

此处补一处措辞说明：原书端点定义中的"不存在 $y, z \in E$ 使得 $x = \frac{y + z}{2}$"，严格说应要求 $y \ne z$（否则取 $y = z = x$ 平凡成立）；标准定义是：若 $x = \frac{y + z}{2}$ 且 $y, z \in E$，则必有 $y = z = x$。以下按此理解使用端点的概念。定理的直观意思是：紧凸集由它的端点"生成"——任何一点都可以写成端点的凸组合的极限；端点是"最极端"的点，不能再被拆成两个不同点的中点。

### 3.4 定理 19.2 的证明思路

不妨设 $\|u^{0}(t)\|\_{\infty} \leqslant 1$。令

$$
U = \left\lbrace v \in L^{\infty}(0, T) \, \Bigm| \, \|v\|\_{\infty} \leqslant 1, \; x(T) = e^{AT} x^{0} + \int\_0^T e^{A(T - s)} B v(s) \, ds \right\rbrace.
$$

此处要指出原书的两处排版之误：$x(T)$ 的表达式原书印作 $e^{A} x^{0} + \int\_0^t e^{A(t - s)} Bv(s) \, ds$，按解的公式应为 $e^{AT} x^{0} + \int\_0^T e^{A(T - s)} Bv(s) \, ds$——指数上漏印 $T$，积分上限 $t$ 应为 $T$；此处已按正确公式书写。

显然 $U$ 是一个 $w^{\ast}$-弱闭凸集，并且 $u^{0} \in U$。按 Banach-Alaoglu 定理，$L^{\infty}(0, T)$ 中的单位球是 $w^{\ast}$-弱紧的，从而 $U$ 也是 $w^{\ast}$-弱紧集。按 Krein-Milman 定理，它有端点。

以下我们来证明：如果 $u \in U$ 是 $U$ 的一个端点，那么 $u$ 必是一个砰砰控制。为简单计，仅设 $N = 1$。任取 $\varepsilon \in (0, 1)$，考察集合

$$
S = \lbrace t \in (0, T) \mid u(t) \in (-1 + \varepsilon, 1 - \varepsilon) \rbrace.
$$

注意到线性系统的解可以表示为

$$
x(t) = e^{At} x^{0} + \int\_0^t e^{A(t - s)} B u(s) \, ds,
$$

此处原书印作 $e^{A} x^{0}$，指数上漏印 $t$，应为 $e^{At} x^{0}$。

我们取一个函数 $v \in L^{\infty}(0, T)$，满足

$$
\int\_S e^{-As} B v(s) \, ds = 0.
$$

令 $v$ 在 $S$ 外为 $0$，适当调节倍数使得 $\|v\|\_{\infty} = 1$。于是 $u \pm \varepsilon v \in U$，并且 $u = \frac{(u + \varepsilon v) + (u - \varepsilon v)}{2}$。这个矛盾表明 $S = \varnothing$。而 $\varepsilon > 0$ 是任意的，所以 $u$ 是一个砰砰控制 [1，§19.3]。

证明的逻辑要拆开看。第一步，把"能到达 $x^{1}$ 的控制"收集成集合 $U$：它由终态条件定义，是 $L^{\infty}$ 单位球与一个仿射子空间的交，因而是 $w^{\ast}$-弱闭凸集；Banach-Alaoglu 定理给出 $w^{\ast}$-弱紧性，Krein-Milman 定理给出端点的存在——这是泛函分析提供的"极端点存在"的保证。第二步，反证：若端点 $u$ 在某个正测度集 $S$ 上取中间值，则可以在 $S$ 上加一个扰动 $v$ 而不改变终态：扰动对终态的影响是 $\pm \varepsilon e^{AT} \int\_S e^{-As} B v(s) \, ds$，令它为零即可；而这样的非零 $v$ 一定存在，因为映射 $v \mapsto \int\_S e^{-As} B v(s) \, ds$ 是从无限维空间 $L^{\infty}(S)$ 到 $\mathbb{R}^{n}$ 的线性映射，核非平凡。于是 $u \pm \varepsilon v$ 仍在 $U$ 中，$u$ 是它们的中点，与端点定义矛盾。第三步，$\varepsilon > 0$ 任意，迫使 $u(t) \in \lbrace -1, 1 \rbrace$ 几乎处处成立——每个分量只取两个值，即 bang-bang 控制。几何直观是：端点是凸集里"拆不开"的点；而取中间值的控制总能沿某个方向"拆"成两个不同的控制，所以不可能是端点。

## 四、两本书中的对应物

### 4.1 Øksendal §11.2：HJB 方程与验证定理——动态规划路线

§2.2 的形式证明从值函数 $I$ 出发，假设它光滑，再推出极大值原理；Øksendal 的 §11.2 走的是同一条路线的随机版本——动态规划路线 [2，§11.2]。对随机控制问题，值函数 $\Phi$ 满足 Hamilton-Jacobi-Bellman 方程；验证定理（定理 11.2.1、定理 11.2.2）说：若 $\Phi$ 是 HJB 方程的光滑解且满足适当的增长条件，则 $\Phi$ 就是值函数，而最优控制由值函数的梯度逐点极大化 Hamilton 量得到。

两条路线的结构是同一的。Pontryagin 路线：值函数的梯度（取负）就是共轭变量 $\lambda = -\nabla I$，最优控制逐点极大化 $H(x, \lambda, u)$；动态规划路线：值函数 $\Phi$ 满足 HJB 方程，最优控制逐点极大化由 $\nabla \Phi$ 构成的 Hamilton 量。差别只在"先算什么"：Pontryagin 先给最优轨迹配一个伴随变量 $\lambda(t)$（常微分方程，沿轨迹走），动态规划先解值函数的偏微分方程（HJB 方程，在全空间上求解），再由值函数恢复最优控制。两条路线对光滑性的要求也同构：§2.2 的形式证明假设 $I \in C^{2}$，验证定理假设 $\Phi$ 光滑；严格理论中值函数一般只是 HJB 方程的粘性解，两种路线的严格化都要回到粘性解理论——这正是第二十讲要讲的内容，也是第十八讲数值方法的用武之地：值函数没有经典光滑解时，数值求解 HJB 方程是标准做法。

### 4.2 Nualart §1.3.3 与 §6.3：Clark–Ocone 公式与对冲

Nualart 的 §1.3.3 是 Clark–Ocone 随机积分表示：平方可积的随机变量 $F$ 可以表示为它的期望加一个关于 Brown 运动的随机积分，被积函数是 Malliavin 导数的条件期望 [3，§1.3.3]。§6.3 把这个表示用于对冲：在完备市场中，或有债权的复制组合（对冲策略）正是由 Clark–Ocone 表示中的被积函数给出的 [3，§6.3]。

与本讲的平行关系是结构上的：Pontryagin 的共轭变量 $\lambda$ 度量"状态扰动对最优值的影响"，Clark–Ocone 的被积函数 $E \lbrack D\_t F \mid \mathcal{F}\_t \rbrack$ 度量"Brown 路径在时刻 $t$ 的扰动对或有债权价值的影响"——两者都是把一个全局的变分问题（最优控制、或有债权定价）转化为一个逐点、局部的对象（逐点极大化 $H$ 的 $\lambda$、逐点给出的对冲比例）。对冲组合与最优控制在这一点上同构：控制量（对冲头寸）由一个"敏感性"对象（Malliavin 导数的条件期望）逐点决定。但要诚实标注：这是结构平行，不是同一条定理；Nualart 的书不讲最优控制，书中没有 Pontryagin 极大值原理，Clark–Ocone 公式本身也不给出最优性条件。

### 4.3 诚实标注：随机最大值原理不在两书中

随机最大值原理（Bismut–Peng）是 Pontryagin 原理的随机版本：伴随方程不再是常微分方程，而是一阶倒向随机微分方程（BSDE），最优控制逐点极大化一个随机 Hamilton 量。此处必须诚实标注：它不在 Øksendal 与 Nualart 两书中，本讲不展开。这一节的对照到此为止——本讲的任务是把确定性的 Pontryagin 原理讲清楚，随机最大值原理是本系列 M5 里程碑（约束最优组合求解器）的前瞻方向：M5 要在约束下求解最优组合，HJB 验证定理路线与随机最大值原理路线是两条候选路线，本讲为后一条路线打下了确定性基础。

## 五、小结与自测习题

**小结。**（1）§19.1：最优控制问题分状态变量与控制变量两类；状态方程 $\dot{x} = f(t, x, u)$、初态 $x(0) = x\_0$、终态集 $x(T) \in B$、价值泛函 $J(u) = \int\_0^T L(t, x(t), u(t)) \, dt$，求 $\min\_{u \in U} J(u)$。（2）例 19.1 滚动小车：功 $W = \frac{v^{2}(T)}{2}$，下界 $W \geqslant \frac{L^{2}}{2T^{2}}$，且严格大于下界；间断控制逼近下界，脉冲力 $u = \frac{L}{T} \delta(t)$ 精确达到下界但不是物理的；允许变号时 $W = 0$ 可达，且解不唯一，含 bang-bang 控制 $\pm a$。（3）例 19.2 再投资问题：$\dot{q} = \alpha u q$，极大化总产量 $I = \int\_0^T (1 - u) q \, dt$；控制集应为 $\lbrack 0, 1 \rbrack$（原书印作 $\lbrack 0, T \rbrack$ 疑为排版之误）。（4）例 19.3 Ramsey 模型：资本积累方程 $\dot{k} = f(k) - \alpha k - c$ 下极大化贴现效用 $W(c) = \int\_0^{\infty} e^{-pt} u(c(t)) \, dt$；原书 Ramsey/Ramsay 拼写不一。（5）§19.2 定理 19.1（Pontryagin 极大值原理）：存在共轭变量 $\lambda$ 满足 $\dot{\lambda} = -H\_x$，$H = -L + \lambda F$ 沿最优轨道为常数且等于 $\sup\_{v \in C} H$；最优控制逐点极大化 $H$。（6）形式证明四步（Macki–Strauss）：值函数 $I$ 与局部最优性；$I$ 可微导出 $H = 0$（$\lambda = -\nabla I$）；任意控制比较导出 $H \leqslant 0$；$I \in C^{2}$ 的假设下计算得共轭方程；第 $4^{\circ}$ 步求和上限原书印作 $N$，应为 $n$。（7）注 19.1：Hamilton 方程组 $\dot{x} = H\_\lambda$，$\dot{\lambda} = -H\_x$；注 19.2：终态自由的分量对应 $\lambda(T)$ 的相应分量为 $0$（横截条件）。（8）例 19.1 续：有界控制 $0 \leqslant u \leqslant a$ 时最优控制是 bang-bang，至多切换一次，切换时刻 $T\_0 = T - \sqrt{T^{2} - \frac{2L}{a}}$（$a \geqslant \frac{2L}{T^{2}}$），$a < \frac{2L}{T^{2}}$ 时无解。（9）例 19.2 续：切换时刻 $t\_s = T - \frac{1}{\alpha}$，先全投资（$u = 1$）后零投资（$u = 0$），最优产量 $I = \frac{q\_0}{\alpha} e^{\alpha (T - \frac{1}{\alpha})}$；例 19.3 续：最优条件 $u'(c) e^{-pt} = \lambda$，横截条件 $\lim\_{t \to \infty} \lambda k(t) = 0$，1965 年 Cass 与 Koopmans 的改进使之成为 Ramsey–Cass–Koopmans 模型。（10）§19.3：bang-bang 控制每个分量最多取两个值；定理 19.2 说线性系统中可达的终态总可用 bang-bang 控制达到；证明用 Krein-Milman 定理：$U$ 是 $w^{\ast}$-弱紧凸集，必有端点，端点必为 bang-bang 控制（反证法）；原书 $x(T)$ 表达式指数漏 $T$、积分上限误作 $t$，解的公式 $e^{A}$ 应为 $e^{At}$。（11）随机对应：Øksendal §11.2 的 HJB 验证定理是动态规划路线，与 Pontryagin 的逐点极大化 $H$ 同构（[2]，§11.2）；Nualart §1.3.3 的 Clark–Ocone 表示与 §6.3 的对冲应用，把对冲组合写成 Malliavin 导数的条件期望（[3]，§1.3.3、§6.3）；随机最大值原理（Bismut–Peng 的 BSDE 伴随方程）不在两书中，是 M5 的前瞻方向。

**关于习题的说明。** 原书第十九讲未附习题（讲次以定理 19.2 的证明收尾），以下习题均为自编。

**习题 1（自编：滚动小车的下界证明）** 设小车从静止出发，$T$ 时间内到达 $L$，外力 $u \geqslant 0$。用积分中值定理证明 $W \geqslant \frac{L^{2}}{2T^{2}}$，并证明等号取不到（即 $W > \frac{L^{2}}{2T^{2}}$）。再说明：为什么这个证明只用了 $v$ 不减，而没有用到 $u$ 的任何其他性质？

**习题 2（自编：bang-bang 切换时刻计算）** 设 $L = 100.00$，$T = 10.00$，控制约束为 $0 \leqslant u \leqslant a$。取 $a = 3.00$，计算切换时刻 $T\_0$（保留 2 位小数）；再取 $a = 1.50$，判断问题是否有解，并说明理由。验证你的计算满足 $x(T) = L$。

**习题 3（自编：再投资问题的切换时刻）** 设 $\alpha = 0.10$，$T = 20.00$，$q\_0 = 5.00$。计算切换时刻 $t\_s$ 与最优总产量 $I$（保留 2 位小数），并验证 $u(T) = 0$ 与 $\lambda(T) = 0$。再讨论：若 $T = 8.00$，最优控制是什么？总产量是多少？

**习题 4（自编：Ramsey 模型的最优条件）** 从 Hamilton 量 $H(k, \lambda, c) = e^{-pt} u(c) + \lambda (f(k) - \alpha k - c)$ 出发，推导最优条件 $u'(c) e^{-pt} = \lambda$ 与共轭方程 $\lambda'(t) = -\lambda (f'(k) - \alpha)$。再用文字解释横截条件 $\lim\_{t \to \infty} \lambda k(t) = 0$ 的经济含义，并说明它为什么是无穷时区对注 19.2 的替代。

**习题 5（自编：Hamilton 方程组）** 写出一般最优控制问题（状态方程 $\dot{x} = F(x, u)$，价值泛函 $J = \int\_0^T L(x, u) \, dt$）的 Hamilton 方程组。再验证例 19.1 续中的共轭变量 $(\alpha, \beta)$ 满足 $\dot{\alpha} = 0$，$\dot{\beta} = u - \alpha$，并说明 $\alpha$ 为常数的含义（$H$ 不显含 $x$，故 $H\_x$ 的第一个分量为零）。

**习题 6（自编：Krein-Milman 与端点）** 设 $U$ 如 §3.4 所定义，$u \in U$ 在某个正测度的集合 $S \subset (0, T)$ 上取值于 $(-1 + \varepsilon, 1 - \varepsilon)$（$\varepsilon \in (0, 1)$）。按 §3.4 的思路，构造 $v \in L^{\infty}(0, T)$ 使得 $u \pm \varepsilon v \in U$，从而证明 $u$ 不是 $U$ 的端点。并说明：为什么构造中要求 $\int\_S e^{-As} B v(s) \, ds = 0$，以及为什么这样的非零 $v$ 一定存在？

**习题 7（自编：HJB 与 Pontryagin 的对照）** 叙述 Øksendal §11.2 验证定理的思想：值函数满足 HJB 方程，最优控制由值函数的梯度逐点极大化 Hamilton 量得到。把它与本讲 §2.2 的形式证明对照，说明两者在"逐点极大化 Hamilton 量"上的同构，并指出两者对值函数光滑性的要求有何不同、严格理论如何处理（粘性解）。

**习题 8（自编：思考题——Clark–Ocone 与对冲）** 叙述 Nualart §1.3.3 的 Clark–Ocone 表示：平方可积随机变量 $F$ 可写为期望加一个关于 Brown 运动的随机积分，被积函数是 Malliavin 导数的条件期望。再结合 §6.3 说明：在完备市场中，或有债权的对冲组合如何由这个表示给出？并诚实指出：这个表示与 Pontryagin 的共轭变量 $\lambda$ 有何异同——两者都是"敏感性"对象，但一个来自随机积分表示，一个来自变分与最优性；本题只是概念联系，不要求证明任何金融结论。

**参考答案要点。**
1. $\int\_0^T v \, dt = L$，由积分中值定理存在 $t\_0 \in (0, T)$ 使 $v(t\_0) = \frac{L}{T}$；$u \geqslant 0$ 故 $v$ 不减，$v(T) \geqslant v(t\_0)$，$W = \frac{v^{2}(T)}{2} \geqslant \frac{L^{2}}{2T^{2}}$。等号成立将迫使 $v \equiv \frac{L}{T}$ 于 $\lbrack 0, t\_0 \rbrack$（平均等于最大值），与 $v(0) = 0$ 矛盾。证明只用了 $v$ 不减（即 $u \geqslant 0$）与 $v$ 连续，没有用到 $u$ 的大小、光滑性或任何其他性质。
2. $a = 3.00$ 时 $\frac{2L}{a} = 66.67$，$T^{2} - \frac{2L}{a} = 33.33$，$\sqrt{33.33} = 5.77$，$T\_0 = 10.00 - 5.77 = 4.23$。验证：$x(T) = aTT\_0 - \frac{aT\_0^{2}}{2} = 3.00 \times 10.00 \times 4.23 - \frac{3.00 \times 4.23^{2}}{2} = 126.90 - 26.84 = 100.06$，与 $L = 100.00$ 在 2 位小数舍入误差内一致（用 $T\_0 = 4.23$ 的舍入值验算）。$a = 1.50$ 时 $\frac{2L}{T^{2}} = 2.00 > 1.50$，判别式为负，无解；物理意义：全程满功率也只能走 $\frac{aT^{2}}{2} = 75.00 < 100.00$，到不了 $L$。
3. $t\_s = T - \frac{1}{\alpha} = 20.00 - 10.00 = 10.00$。$I = \frac{q\_0}{\alpha} e^{\alpha (T - \frac{1}{\alpha})} = 50.00 \times e^{1.00} = 135.91$（$e^{1.00} \approx 2.72$，乘积按未舍入值计算）。$u(T) = 0$（$t\_s < T$），$\lambda(T) = -T + d = 0$（$d = T$）。$T = 8.00$ 时 $\frac{1}{\alpha} = 10.00 > T$，$t\_s < 0$，切换点在区间之外，最优控制全程 $u = 0$，总产量 $I = q\_0 T = 40.00$。
4. $\frac{\partial H}{\partial c} = u'(c) e^{-pt} - \lambda = 0$ 即最优条件；$\lambda'(t) = -\frac{\partial H}{\partial k} = -\lambda (f'(k) - \alpha)$。横截条件说无穷远处资本存量的影子价值为零：社会不应在无穷远处还留有正价值的资本（否则应多消费），也不应背负无穷债务；它是无穷时区对注 19.2 的替代——没有有限的终点 $T$ 可以写 $\lambda(T) = 0$，只能要求 $\lambda k$ 的极限为零。
5. Hamilton 方程组：$\dot{x} = F(x, u) = H\_\lambda(x, \lambda, u)$，$\dot{\lambda} = -H\_x(x, \lambda, u)$。例 19.1 续中 $H = \alpha v + u(\beta - v)$，$H\_{(x, v)} = (0, \alpha - u)$，故 $\dot{\alpha} = 0$，$\dot{\beta} = u - \alpha$。$\alpha$ 为常数是因为 $H$ 不显含 $x$（状态方程 $\dot{x} = v$、$\dot{v} = u$ 与 $L = uv$ 都不含 $x$），故 $H\_x$ 的第一个分量为零。
6. 取非零 $v \in L^{\infty}(0, T)$ 支集在 $S$ 内，满足 $\int\_S e^{-As} B v(s) \, ds = 0$，适当缩放使 $\|v\|\_{\infty} = 1$；则 $u \pm \varepsilon v$ 仍取值于 $\lbrack -1, 1 \rbrack$（在 $S$ 上 $|u| \leqslant 1 - \varepsilon$，扰动幅度不超过 $\varepsilon$），且终态不变（扰动对 $x(T)$ 的贡献为 $\pm \varepsilon e^{AT} \int\_S e^{-As} B v(s) \, ds = 0$），故 $u \pm \varepsilon v \in U$，而 $u = \frac{(u + \varepsilon v) + (u - \varepsilon v)}{2}$，$u$ 不是端点。积分条件为零正是"扰动不改变终态"的要求；这样的非零 $v$ 存在是因为 $v \mapsto \int\_S e^{-As} B v(s) \, ds$ 是从无限维空间 $L^{\infty}(S)$ 到 $\mathbb{R}^{n}$ 的线性映射，核非平凡。
7. 验证定理：若 $\Phi$ 是 HJB 方程的光滑解且满足增长条件，则 $\Phi$ 是值函数，最优控制由 $\nabla \Phi$ 逐点极大化 Hamilton 量得到。同构：两者都把最优性归结为"逐点极大化 Hamilton 量"，差别只在先算什么——Pontryagin 沿最优轨迹配伴随变量 $\lambda(t)$（常微分方程），动态规划先解值函数的偏微分方程再恢复控制。光滑性要求：形式证明假设 $I \in C^{2}$，验证定理假设 $\Phi$ 光滑；严格理论中值函数一般只是 HJB 方程的粘性解，两种路线都要回到粘性解理论。
8. 开放思考题，答对要点即可：Clark–Ocone 表示 $F = E \lbrack F \rbrack + \int\_0^T E \lbrack D\_t F \mid \mathcal{F}\_t \rbrack dB\_t$，被积函数是 Malliavin 导数的条件期望；在完备市场中，或有债权的复制组合由该被积函数给出（对冲比例即被积函数）。异同：两者都是"敏感性"对象——$\lambda$ 度量状态扰动对最优值的影响，$D\_t F$ 度量 Brown 路径在时刻 $t$ 的扰动对或有债权价值的影响；但 $\lambda$ 来自变分与最优性（共轭方程），$D\_t F$ 来自随机积分表示（Clark–Ocone 公式），前者是最优控制的必要条件，后者是定价与对冲的表示工具。必须同时写明诚实限定：Nualart 的书不讲最优控制，本题只是概念联系，不提供把对冲策略断言为最优控制的定理。

**收束。** 本讲之后，系列只剩最后一讲：[第二十讲](2026-12-10-DrX-variational-lecture-20.html)讲有界变差函数与图像恢复，并作全系列收官小结。三讲走完，"最优控制与随机控制"阶段合龙：第十八讲给出变分问题的数值方法，第十九讲给出最优控制的必要条件——Pontryagin 极大值原理与 bang-bang 原理，第二十讲把变分语言接到有界变差函数与图像恢复上。本讲留下的两条线——HJB 验证定理路线与随机最大值原理路线——将在 M5 约束最优组合求解器中会合：前者解值函数的偏微分方程，后者解倒向随机微分方程的伴随方程；本讲的确定性 Pontryagin 原理是后一条路线的起点。关于最优控制与金融的联系，最后诚实交代一句：本讲提供的只是必要条件——Pontryagin 原理告诉你最优控制长什么样（逐点极大化 Hamilton 量、常常是 bang-bang），但它不保证解的存在，也不给出数值算法；存在性要靠 Filippov 定理一类的紧性论证，数值求解要靠第十八讲的方法与第二十讲的粘性解理论。借用最优控制的直觉可以，但不要把必要条件当成充分条件。

## 参考文献

[1] 张恭庆. 变分学讲义. 北京: 高等教育出版社, 2011. ISBN 978-7-04-031958-3.（第十九讲，pp. 283–294）

[2] Øksendal, B. Stochastic Differential Equations: An Introduction with Applications. 5th edition. Berlin: Springer, 1998.（§11.2）

[3] Nualart, D. The Malliavin Calculus and Related Topics. 2nd edition. Berlin: Springer, 2006.（§1.3.3、§6.3）
