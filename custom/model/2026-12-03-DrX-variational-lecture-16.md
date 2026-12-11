# DrX-张恭庆《变分学讲义》第十六讲：周期解、异宿轨与同宿轨

**DrX Quantitative Research** · 2026年12月03日

[第十五讲](2026-12-03-DrX-variational-lecture-15.html) · [第十七讲](2026-12-03-DrX-variational-lecture-17.html)

第十四讲给出临界点理论的开局——对偶作用原理与 Ekeland 变分原理加 Palais-Smale 条件；第十五讲把这条开局发展成完整的极小极大方法，以山路定理为代表，专门寻找鞍点型临界点。本讲是前两讲的第一个大型应用：把对偶作用原理、直接方法与山路引理同时用于一类具体的动力学方程，证明三类轨道的存在性——周期解、异宿轨与同宿轨。本讲按张恭庆《变分学讲义》第十六讲（[1]，pp. 235–250）逐节展开：§16.1 从单摆出发，在相图上同时看到三类轨道；§16.2 用直接方法证明周期解的存在性，分凸位势、周期位势、环面三种情形；§16.3 用约束极小化证明异宿轨的存在性；§16.4 用山路引理加周期逼近证明同宿轨的存在性。最后一节是两本英文书的对应物：Øksendal 的 SDE 解的存在唯一性与 Kolmogorov 后向方程，Nualart 的随机流 Jacobi 矩阵与 Wiener 混沌展开。

## 一、单摆、相图与三类轨道

### 1.1 单摆方程与能量

![图 16.1](fig-16.1.png)

**图 16.1。** 单摆的运动：悬挂点下垂一根长为 $l$ 的摆杆，末端为质量 $m$ 的小球，小球受竖直向下的重力 $mg$；摆杆与竖直方向的夹角记为 $\varphi$，小球的运动轨迹为一段圆弧。

§16.1 从一个最具体的力学系统出发：质量为 $m$、摆长为 $l$ 的单摆，摆角记为 $\varphi$。动能是 $\frac{1}{2}ml^{2}\dot{\varphi}^{2}$，位能是 $mgl(1 - \cos\varphi)$，Lagrange 函数是两者的差，动力学方程是 [1，§16.1]

$$
\ddot{\varphi} + \alpha \sin\varphi = 0, \qquad \alpha = \omega\_{0}^{2} = g / l.
$$

此处须先记一笔原书的印误：书 p. 235 把动能与 Lagrange 函数中的动能项印作 $\frac{1}{2}mgl^{2}$，漏了 $\dot{\varphi}^{2}$ 且多了一个 $g$；按此写法动能是常数，根本导不出上面的摆方程，而下文的能量公式 $E = \frac{m}{2}l^{2}y^{2} + mgl(1 - \cos x)$ 也证实正确写法应为 $\frac{1}{2}ml^{2}\dot{\varphi}^{2}$。转写稿已照录原文并加按语，以下按修正后的写法叙述。量纲上也可以验算：$ml^{2}\dot{\varphi}^{2}$ 的量纲是能量，而 $mgl^{2}$ 的量纲是能量乘长度，不可能是动能。

在相平面 $(x, y) = (\varphi, \dot{\varphi})$ 上，摆方程化为一阶系统 [1，§16.1]：

$$
\dot{x} = y, \qquad \dot{y} = -\alpha \sin x.
$$

能量是首次积分：

$$
E = \frac{m}{2}l^{2}y^{2} + mgl(1 - \cos x).
$$

能量守恒是第八讲 Hamilton 量守恒的实例：系统自治，$E$ 沿轨道不变，于是每条轨道都落在一条能量等高线上，相图就是能量函数的等高线图。平衡点是 $E$ 的临界点：$(0, 0)$ 是极小点（稳定平衡，摆垂在下方），$(\pm\pi, 0)$ 是鞍点（不稳定平衡，摆倒立在上方）。

![图 16.2](fig-16.2.png)

**图 16.2。** 单摆的相图：横轴为 $x$，纵轴为 $y$；原点 $O$ 周围是一族闭合椭圆轨道；$x = \pm\pi$ 处为鞍点 $A$ 与 $(-\pi, 0)$；过 $(0, \pm 2\omega\_{0})$ 的曲线连接 $(-\pi, 0)$ 与 $(\pi, 0)$。

### 1.2 周期解：摆动

取 $A \in (0, \pi)$，过初始点 $(x, y) = (A, 0)$ 的轨道能量为 $E = mgl(1 - \cos A)$，轨道方程是 [1，§16.1]

$$
y = \pm\omega\_{0}\sqrt{2(\cos x - \cos A)}.
$$

$x$ 在 $\lbrack -A, A \rbrack$ 之间往复，$y$ 在端点处变号，轨道是原点周围的一条闭曲线——这就是周期解：存在 $T(A) > 0$ 使 $x(t + T(A)) = x(t)$。周期由能量积分算出 [1，§16.1]：

$$
T(A) = \frac{2\sqrt{2}}{\omega\_{0}}\int\_{0}^{A}\frac{dx}{\sqrt{\cos x - \cos A}}.
$$

这个积分值得验算一遍：由 $dt = dx / y$，四分之一个周期是 $\int\_{0}^{A} dx / (\omega\_{0}\sqrt{2(\cos x - \cos A)})$，乘 4.00 即得上式。两个极限刻画了周期随振幅的变化 [1，§16.1]：

$$
\lim\_{A \to 0}T(A) = \frac{2\pi}{\omega\_{0}}, \qquad \lim\_{A \to \pi - 0}T(A) = \infty.
$$

$A \to 0$ 时回到线性化方程 $\ddot{\varphi} + \omega\_{0}^{2}\varphi = 0$，周期 $2\pi / \omega\_{0}$ 是小振动周期；$A \to \pi$ 时轨道逼近过鞍点的异宿轨，周期趋向无穷——周期解族在异宿轨处"断裂"，这是下一节要讲的图像。取 $\omega\_{0} = 1.00$ 作个数值例子：小振动周期 $2\pi \approx 6.28$；$A = \pi / 2 \approx 1.57$ 时 $T(A) \approx 7.42$，比小振动周期长约 18.15%，振幅越大周期越长，单摆不是等时摆。

### 1.3 异宿轨：连接两个鞍点

能量取到鞍点的值 $E = 2mgl$ 时，轨道过 $(0, \pm 2\omega\_{0})$，在上、下半平面各有一条曲线连接 $(-\pi, 0)$ 与 $(\pi, 0)$：当 $t \to \pm\infty$ 时 $(x(t), \dot{x}(t)) \to (\pm\pi, 0)$ [1，§16.1]。这样的轨道称为异宿轨：它在正负无穷远处分别趋向两个不同的平衡点。注意 $(\pi, 0)$ 与 $(-\pi, 0)$ 在相平面上是两个点，但在摆角的物理意义上是同一个倒立位置（相差 $2\pi$）——异宿轨在柱面 $S^{1} \times \mathbb{R}^{1}$ 上是连接鞍点到自身的回路，这正是 §16.2 之 IV 把它看作 $(1, 1)$ 型周期解的几何来源。

### 1.4 第二类周期解与同宿轨

能量再高一点，$|B| > 2\omega\_{0}$，过初始点 $(x, y) = (0, \pm B)$ 的解不再往复摆动，而是沿一个方向不停转动：$x$ 单调增加，每转一圈增加 $2\pi$。令 $t(x) = \int\_{0}^{x} ds / \sqrt{B^{2} - 2\omega\_{0}^{2}(1 - \cos s)}$ 为 $x$ 从 0 走到 $x$ 所需的时间，$\tau(B) = t(2\pi)$ 为转一圈的时间，则 [1，§16.1]

$$
x(t + \tau(B)) = x(t) + 2\pi, \qquad y(t + \tau(B)) = y(t).
$$

$x$ 本身不是周期函数（每周期平移 $2\pi$），但 $y = \dot{x}$ 是周期函数——这样的解称为第二类周期解。原书此处把 $p(x) = t(x) - \tau(B)x / (2\pi)$ 印作 $p(x) = t(x) - \tau(B) / (2\pi)$，漏了 $x$ 因子；没有 $x$ 时 $p(x + 2\pi) - p(x) = \tau(B) \ne 0$，$p$ 不可能是 $2\pi$ 周期函数，而补上 $x$ 后由 $t(x + 2\pi) = t(x) + \tau(B)$ 立得 $p(x + 2\pi) = p(x)$。转写稿已加按语。§16.2 之 IV 将把这个概念一般化为环面上的 $(q, p)$ 型周期解。

最后是同宿轨的定义：在动力系统中，连接鞍点平衡点 $p$ 到自身的轨道，即 $x(t) \to p$（$t \to \pm\infty$），称为同宿轨 [1，§16.1]。与异宿轨的区别只在两端趋向的是同一个平衡点还是两个不同的平衡点。单摆的相图里没有同宿轨（它的鞍点在柱面上连成异宿环），同宿轨的例子要到 §16.4 才出现。

![图 16.3](fig-16.3.png)

**图 16.3。** 同宿轨：一条从坐标原点处的点 $p$ 出发、绕行一周后又回到 $p$ 的闭合环路，箭头标明环绕方向。

## 二、周期解之一：凸位势情形

### 2.1 问题与泛函

§16.2 关心非线性振动方程的周期解 [1，§16.2，式 (16.1)]：

$$
\ddot{u} + \nabla\_{u}V(t, u) = 0, \qquad u(0) = u(T), \; \dot{u}(0) = \dot{u}(T).
$$

其中 $V \in C^{1}(\lbrack 0, T \rbrack \times \mathbb{R}^{N}, \mathbb{R}^{1})$。一个具体的例子是月亮引力（潮汐力）：重力加速度 $g$ 是 $T$-周期函数，位能 $V(t, u) = \frac{g(t)}{2\pi}\cos 2\pi u$ [1，§16.2]。方程 (16.1) 是泛函

$$
I(u) = \int\_{0}^{T}\left\lbrack \frac{|\dot{u}|^{2}}{2} - V(t, u) \right\rbrack dt
$$

的 Euler-Lagrange 方程，定义域取周期 Sobolev 空间 $H^{1}\_{per}(\lbrack 0, T \rbrack, \mathbb{R}^{N}) = \lbrace u \in H^{1}(\lbrack 0, T \rbrack, \mathbb{R}^{N}) \mid u(0) = u(T) \rbrace$ [1，§16.2]。注意空间只要求 $u(0) = u(T)$，不要求 $\dot{u}(0) = \dot{u}(T)$——导数的周期条件要由极小元的 Euler-Lagrange 方程推出，这是本节证明的最后一步。

### 2.2 情形 I：凸位势与强制性

情形 I 假设 $u \mapsto -V(t, u)$ 连续、凸，并且常值函数的能量趋向无穷 [1，§16.2，式 (16.2)]：

$$
F(u) = -\int\_{0}^{T}V(t, u)dt \to +\infty \quad (\|u\|\_{\mathbb{R}^{N}} \to \infty).
$$

典型例子是 $N = 1.00$，$V(t, u) = -|u|^{p}(1 + \varepsilon\sin t)$，$p > 1.00$ [1，§16.2]。此时 $-V$ 关于 $u$ 凸，$I$ 是凸泛函，从而序列弱下半连续（第十一讲定理 11.1 的机制）。原书此处写 $-V\_{uu} = -p(p - 1)|u|^{p-2}(1 + \varepsilon\sin t) > 0$，右端符号有误：直接求导得 $V\_{uu} = -p(p - 1)|u|^{p-2}(1 + \varepsilon\sin t)$，故 $-V\_{uu} = +p(p - 1)|u|^{p-2}(1 + \varepsilon\sin t)$，并须 $|\varepsilon| < 1.00$ 使 $1 + \varepsilon\sin t > 0$，右端才是正的。转写稿已加按语。取 $p = 2.00$、$\varepsilon = 0.10$ 作个数值例子：$V(t, u) = -u^{2}(1 + 0.10\sin t)$，$-V\_{uu} = 2.00(1 + 0.10\sin t) \in \lbrack 1.80, 2.20 \rbrack$，恒正，$I$ 严格凸。

剩下的工作是验证 $I$ 下方有界且强制。关键技巧是把 $u$ 分解为零均值部分与均值部分：$u = \tilde{u} + \bar{u}$，$\bar{u} = \frac{1}{T}\int\_{0}^{T}u(t)dt$ [1，§16.2]。因为 $F$ 是 $\mathbb{R}^{N}$ 上的连续凸函数且按 (16.2) 在无穷远处趋向 $+\infty$，它在某点 $x\_{0} \in \mathbb{R}^{N}$ 达到极小值，于是 [1，§16.2，式 (16.3)]

$$
0 = F'(x\_{0}) = \int\_{0}^{T}V\_{u}(t, x\_{0})dt.
$$

利用 $-V$ 的凸性，有一阶不等式 [1，§16.2，式 (16.4)]

$$
-V(t, u) \geqslant -(V(t, x\_{0}) + V\_{u}(t, x\_{0})(u - x\_{0})).
$$

把它沿 $u(t)$ 积分，并用 (16.3) 消去含 $x\_{0} - \bar{u}$ 的项，得到 [1，§16.2，式 (16.5)]

$$
-\int\_{0}^{T}V(t, u(t))dt \geqslant -\int\_{0}^{T}(V(t, x\_{0}) + V\_{u}(t, x\_{0})(u(t) - \bar{u}))dt.
$$

令 $c\_{1} = -\int\_{0}^{T}V(t, x\_{0})dt$，$c\_{2} = (\int\_{0}^{T}|V\_{u}(t, x\_{0})|^{2}dt)^{1/2}$，由 Cauchy-Schwarz 不等式与 Wirtinger 不等式 $\int\_{0}^{T}|\tilde{u}|^{2}dt \leqslant c\_{3}^{2}\int\_{0}^{T}|\dot{\tilde{u}}|^{2}dt$（零均值函数的 Poincaré 不等式，见第十讲），得到 [1，§16.2]

$$
I(u) \geqslant \frac{1}{2}\int\_{0}^{T}|\dot{\tilde{u}}|^{2}dt - c\_{1} - c\_{2}c\_{3}\left(\int |\dot{\tilde{u}}|^{2}dt\right)^{1/2} \geqslant \frac{1}{4}\int\_{0}^{T}|\dot{\tilde{u}}|^{2}dt - c\_{4}.
$$

这一步只控制了零均值部分 $\tilde{u}$，均值 $\bar{u}$ 还没有控制。原书用凸性的第二个推论补上：$-V(t, \bar{u}/2) = -V(t, (u(t) - \tilde{u}(t))/2) \leqslant -\frac{1}{2}(V(t, u(t)) + V(t, -\tilde{u}(t)))$，积分后推出 [1，§16.2]

$$
-\int\_{0}^{T}V\left(t, \frac{\bar{u}}{2}\right)dt \leqslant c\_{5}I(u) + c\_{6}.
$$

再利用 (16.2)，$\bar{u}$ 必被 $I(u)$ 控制——常值 $\bar{u}/2$ 的能量 $F(\bar{u}/2) = -\int\_{0}^{T}V(t, \bar{u}/2)dt$ 趋向无穷当 $|\bar{u}| \to \infty$，而它又被 $I(u)$ 从上方控制，于是 $|\bar{u}|$ 不能跑到无穷远。这就证明了 $I$ 是强制的 [1，§16.2]。直接方法（第十一讲定理 11.3）给出极小元 $u \in H^{1}\_{per}(\lbrack 0, T \rbrack)$，正则性给出 $u \in C^{2}$。

### 2.3 周期条件的验证

最后验证 $\dot{u}(0) = \dot{u}(T)$。在积分形式的 Euler-Lagrange 方程中取以 $T$ 为周期的试验函数 $\varphi \in C^{\infty}(\lbrack 0, T \rbrack)$，分部积分得 [1，§16.2]

$$
0 = \int\_{0}^{T}\lbrack \dot{u}\dot{\varphi} - V\_{u}(t, u)\varphi \rbrack dt = \int\_{0}^{T}\lbrack -\ddot{u} - V\_{u}(t, u) \rbrack\varphi dt + \dot{u}\varphi|\_{0}^{T} = \dot{u}(T)\varphi(T) - \dot{u}(0)\varphi(0).
$$

因为 $\varphi(0) = \varphi(T)$ 是任意的，故 $\dot{u}(T) = \dot{u}(0)$。这一步值得留意：周期空间 $H^{1}\_{per}$ 只固定了函数值的周期性，导数的周期性是极小元满足的自然边界条件——试验函数在端点处可以取任意相同的值，边界项 $\dot{u}\varphi|\_{0}^{T}$ 必须为零，于是迫使 $\dot{u}(T) = \dot{u}(0)$。结论是定理 16.1 [1，§16.2，定理 16.1]：在 (16.2) 的假设下，方程 (16.1) 存在一个 $C^{2}$ 的周期解。

## 三、周期解之二：周期位势与整数平移

### 3.1 情形 II：$V$ 关于 $u$ 周期

情形 II 换一个假设：$V$ 连续，且关于 $u$ 是周期的——存在线性无关的 $e\_{1}, \cdots, e\_{N} \in \mathbb{R}^{N}$ 使得 [1，§16.2，式 (16.6)]

$$
V(t, u + e\_{i}) = V(t, u), \qquad \forall (t, u) \in \lbrack 0, T \rbrack \times \mathbb{R}^{N}.
$$

月亮引力的例子 $V(t, u) = \frac{g(t)}{2\pi}\cos 2\pi u$ 正是这种情形（$N = 1.00$，$e\_{1} = 1.00$）。此时 $V$ 有界，$|V(t, u)| \leqslant C$，于是 $I(u) \geqslant \frac{1}{2}\int\_{0}^{T}|\dot{u}|^{2}dt - CT$，但这还不能直接推出强制性：$I$ 只控制导数，不控制均值——常值函数 $u \equiv c$ 的导数为零，$I$ 在常值方向上是有界的，极小化序列的均值可能跑到无穷远。

原书此处把泛函写作 $I(u) = \int\_{0}^{T}(\frac{1}{2}|\dot{u}(t)|^{2} + V(t, u(t)))dt$，与方程 (16.1) 对应的作用量 $\int\_{0}^{T}(\frac{1}{2}|\dot{u}|^{2} - V(t, u))dt$ 符号不合，疑为 $-V$ 之误；以下论证只用 $|V| \leqslant C$，正负号不影响结论。转写稿已加按语。

### 3.2 整数平移技巧

处理均值发散的办法是利用 $V$ 的周期性。记零均值子空间 $X = \lbrace u \in H^{1}\_{per}(\lbrack 0, T \rbrack) \mid \bar{u} = 0 \rbrace$，它是 $H^{1}\_{per}$ 的闭线性子空间；由 Wirtinger 不等式，$I$ 在 $X$ 上是强制的 [1，§16.2]。设 $\lbrace u\_{j} \rbrace$ 是 $I$ 的极小化序列，分解 $u\_{j} = \tilde{u}\_{j} + \bar{u}\_{j}$，则 $\lbrace \tilde{u}\_{j} \rbrace$ 有弱收敛子列；问题只在 $\lbrace \bar{u}\_{j} \rbrace$ 可能无界。但 $V$ 的周期性给出平移不变性 [1，§16.2]：

$$
I\left(u + \sum\_{i=1}^{N}\lambda\_{i}e\_{i}\right) = I(u), \qquad \forall (\lambda\_{1}, \cdots, \lambda\_{n}) \in \mathbb{Z}^{n}.
$$

于是可以对每个 $\bar{u}\_{j}$ 减去一个整数组合 $\sum\_{i=1}^{N}\lambda\_{i}^{(j)}e\_{i}$，把余向量控制在 $\|\bar{u}\_{j} + \sum\_{i=1}^{N}\lambda\_{i}^{(j)}e\_{i}\|\_{\mathbb{R}^{n}} \leqslant \sum\_{i=1}\|e\_{i}\| \triangleq A$ 的范围内 [1，§16.2]。定义 $v\_{j} = \tilde{u}\_{j} + (\bar{u}\_{j} + \sum\_{i=1}^{N}\lambda\_{i}^{(j)}e\_{i})$，则 $I(v\_{j}) = I(u\_{j})$，而 $v\_{j}$ 是有界的极小化列，有弱收敛子列 $v\_{j} \rightharpoonup u^{\ast}$。于是 $u^{\ast}$ 是极小点，再用情形 I 的步骤验证它是周期解。结论是定理 16.2 [1，§16.2，定理 16.2]：在 (16.6) 的假设下，方程 (16.1) 存在 $C^{2}$ 的周期解。原书此处写"由正则性，$u \in C^{2}(\mathbb{R}^{1})$"，$u$ 疑为 $u^{\ast}$ 之误，转写稿已加按语。

这个技巧的思想值得记住：泛函在某个离散群作用下不变，极小化序列沿群轨道发散时，"商掉"群作用就得到有界序列——§16.3 的异宿轨证明里，时间平移 $\tau\_{i}$ 将扮演同样的角色；§16.4 的同宿轨证明里，空间平移 $x\_{k}(t - 2jT)$ 也是同一思想。

## 四、环面上的周期解与 $(q, p)$ 型周期解

### 4.1 情形 III：环面上的周期解

情形 III 把同样的办法用于环面 $T^{N} = \mathbb{R}^{N} / \mathbb{Z}^{N}$ 上的 Lagrange 函数 $L(t, u, p): \mathbb{R}^{1} \times \mathbb{R}^{N} \times \mathbb{R}^{N} \to \mathbb{R}^{1}$，满足 $L(t + \mathbb{Z}, u + \mathbb{Z}^{n}, p) = L(t, u, p)$ 以及一致椭圆与增长条件 [1，§16.2]：

$$
c^{-1} \leqslant L\_{pp} \leqslant c, \qquad |L\_{pt}| + |L\_{pu}| \leqslant c(1 + |p|), \qquad |L\_{u}| \leqslant c(1 + |p|^{2}).
$$

则泛函 $I(u) = \int\_{0}^{1}L(t, u(t), \dot{u}(t))dt$ 的 Euler-Lagrange 方程

$$
\int\_{0}^{1}\lbrace L\_{p}(t, u(t), \dot{u}(t))\dot{\phi}(t) + L\_{u}(t, u(t), \dot{u}(t))\phi(t) \rbrace dt = 0, \qquad \forall \phi(t) \in H^{1}\_{per}(\lbrack 0, 1 \rbrack, \mathbb{R}^{N})
$$

存在周期解 $u \in H^{1}\_{per}(\lbrack 0, 1 \rbrack, \mathbb{R}^{N})$，再由正则性 $u \in C^{2}(\lbrack 0, 1 \rbrack, \mathbb{R}^{N})$ [1，§16.2]。条件 $c^{-1} \leqslant L\_{pp} \leqslant c$ 是一致凸性——它是第十一讲 Morrey 定理中"被积函数关于 $p$ 凸"这一弱下半连续性条件的定量版本；$|L\_{u}| \leqslant c(1 + |p|^{2})$ 是自然增长条件，保证 Euler-Lagrange 方程的积分形式有意义。

### 4.2 情形 IV：$(q, p)$ 型周期解

情形 IV 回到 §16.1 的第二类周期解。对 $(q, p) \in \mathbb{Z}^{2}$，$q \ne 0$，称 $u$ 为 $(q, p)$ 型周期解，如果 [1，§16.2]

$$
u(t + q) = u(t) + p.
$$

单摆的普通周期解是 $(1, 0)$ 型，第二类周期解是 $(1, 1)$ 型。在仿射空间 $M\_{q,p} = \lbrace \lbrace \frac{p}{q}t \rbrace \mid t \in \mathbb{R}^{1} \rbrace + W^{1,2}\_{per}(\lbrack 0, q \rbrack)$ 中求泛函 $I(u) = \int\_{0}^{q}L(t, u(t), \dot{u}(t))dt$ 的极小点，就是所要的 $(q, p)$ 型周期解 [1，§16.2]。这里 $\lbrace \frac{p}{q}t \rbrace$ 是以斜率 $p / q$ 匀速爬升的直线（"绕数"为 $p / q$ 的参考运动），加上一个 $q$-周期函数即得所有满足 $u(t + q) = u(t) + p$ 的函数；极小化方法与前面的论证完全相同，$I$ 的极小点存在。§16.1 的单摆例子是 $N = 1.00$、$q = 1.00$、$p = 1.00$ 的情形：摆每转一圈，角度增加 $2\pi$，在环面 $T^{1}$ 上恰好绕一圈。

## 五、异宿轨：连接两个极大点的极小化问题

### 5.1 设定与泛函

§16.3 把问题换到整条直线上。给定 Lagrange 函数 $L(t, u, p) = \frac{1}{2}|p|^{2} - V(t, u)$，假设 [1，§16.3]：(1) $V \in C^{1}(\mathbb{R}^{N}, \mathbb{R}^{1})$；(2) $V$ 对 $t$ 是 $T$ 周期的；(3) $V(t, u) \leqslant 0$，只有两个非退化的极大点 $\theta$ 与 $\xi$，$V(t, \theta) = V(t, \xi) = 0$，$V\_{u}(t, \theta) = V\_{u}(t, \xi) = 0$，且 $V\_{uu}(t, \theta)$ 与 $V\_{uu}(t, \xi)$ 都是负定的；(4) $\exists V\_{0} < 0$ 使 $\overline{\lim}\_{|u| \to \infty}V(t, u) \leqslant V\_{0}$。求连接 $\theta$ 与 $\xi$ 的方程组 [1，§16.3，式 (16.7)]：

$$
\ddot{u} + V\_{u}(t, u) = 0, \; t \in \mathbb{R}^{1}, \qquad \dot{u}(-\infty) = \dot{u}(+\infty) = 0, \; u(-\infty) = \theta, \; u(+\infty) = \xi.
$$

注意 $\theta$ 与 $\xi$ 是 $V$ 的极大点，也就是方程 $\ddot{u} + V\_{u}(t, u) = 0$ 的平衡点（$V\_{u} = 0$）；$V\_{uu}$ 负定意味着它们是非退化的极大点，对应 Hamilton 系统的鞍点——这正是异宿轨的端点。条件 (4) 说 $V$ 在无穷远处一致地负（至多 $V\_{0} < 0$），于是 $-V$ 在无穷远处一致地正，这是下面强制性估计的来源。

取空间 $\hat{E} = \lbrace u \in H^{1}\_{loc}(\mathbb{R}^{1}, \mathbb{R}^{N}) \mid \int\_{\mathbb{R}^{1}}|\dot{u}|^{2} < \infty \rbrace$，模 $\|u\|\_{\hat{E}}^{2} = \int\_{\mathbb{R}^{1}}|\dot{u}|^{2}dt + |u(0)|^{2}$，泛函 $I(u) = \int\_{-\infty}^{\infty}(\frac{1}{2}|\dot{u}|^{2} - V(t, u))dt$，约束集 $\Gamma(\theta, \xi) = \lbrace u \in \hat{E} \mid u(-\infty) = \theta, u(+\infty) = \xi \rbrace$，求 $\min\_{u \in \Gamma(\theta, \xi)}I(u)$ [1，§16.3]。$I$ 在 $\hat{E}$ 上可以取 $+\infty$，但极小化序列只涉及 $I$ 取有限值的部分；$I$ 是序列弱下半连续的（有限区间上用 Morrey 定理再取极限），且 $I \geqslant 0$，下方有界 [1，§16.3]。

### 5.2 强制性：平移不变性与能量估计

强制性的证明分两步。第一步是能量估计：当 $u \in \Gamma(\theta, \xi)$ 时，$|u(b) - u(a)| \leqslant \int\_{a}^{b}|\dot{u}(t)|dt \leqslant (b - a)^{1/2}(\int\_{a}^{b}|\dot{u}(t)|^{2}dt)^{1/2}$；只要 $-V(t, u(t)) \geqslant M\_{1}$，就有 [1，§16.3，式 (16.8)–(16.9)]

$$
I(u) \geqslant \int\_{a}^{b}\left(\frac{1}{2}|\dot{u}|^{2} - V(t, u)\right)dt \geqslant \frac{1}{2}\frac{|u(b) - u(a)|^{2}}{|b - a|} + M\_{1}|b - a| \geqslant \sqrt{2M\_{1}}|u(b) - u(a)|.
$$

最后一步是均值不等式：对固定的 $|u(b) - u(a)|$，$\frac{1}{2}\frac{d^{2}}{s} + M\_{1}s$ 在 $s = d / \sqrt{2M\_{1}}$ 处取极小值 $\sqrt{2M\_{1}}d$。这个估计的含义是：从一个点跑到另一个点至少要花 $\sqrt{2M\_{1}} \times$ 距离的能量——$M\_{1}$ 是"势垒"的高度，跑得越远，能量下界越大。由假设 (3) 与 (4)，取定 $\varepsilon > 0$，存在 $M\_{1} > 0$ 使 $u(t) \notin B\_{\varepsilon}(\theta) \cup B\_{\varepsilon}(\xi)$ 时 (16.8) 成立 [1，§16.3]。

第二步是控制 $|u(0)|$：利用 $V$ 对 $t$ 的 $T$-周期性，时间平移 $(\tau\_{i}u)(t) = u(t - iT)$ 保持 $I$ 不变，$I(\tau\_{i}u) = I(u)$ [1，§16.3]。对任意 $u \in \Gamma(\theta, \xi)$，取 $i\_{0}$ 使 $\tau u(t) \in B\_{\varepsilon}(\theta)$（$\forall t < 0$）且 $\tau u(0) \in \partial B\_{\varepsilon}(\theta)$，用 $\tilde{u} = \tau u$ 替换 $u$，就有 $|\tilde{u}(0)| = \varepsilon$——这正是情形 II 整数平移技巧的时间版本：沿对称群的轨道滑动，把"渡越"的位置固定在原点附近，$I$ 的值不变，而 $|u(0)|$ 被控制住了。原书此处写作 $\|\tilde{u}\| = \varepsilon$，疑为 $|\tilde{u}(0)| = \varepsilon$ 之误（$\hat{E}$-模还含 $\int\_{\mathbb{R}^{1}}|\dot{u}|^{2}dt$ 一项），转写稿已加按语。于是 $I$ 是强制的 [1，§16.3]。

### 5.3 $\Gamma(\theta, \xi)$ 的弱闭性：三步论证

强制性有了，还要验证约束集 $\Gamma(\theta, \xi)$ 对极小化序列是弱闭的：若 $\lbrace u\_{j} \rbrace \subset \Gamma(\theta, \xi)$，$u\_{j} \rightharpoonup u$，且 $I(u\_{j}) \to \inf\_{\Gamma(\theta, \xi)}I$，则 $u \in \Gamma(\theta, \xi)$ [1，§16.3]。由弱下半连续性，$I(u) \leqslant \inf\_{\Gamma(\theta, \xi)}I$；再由 (16.9)，$u \in L^{\infty}(\mathbb{R}^{1}, \mathbb{R}^{N})$，故 $u$ 在 $+\infty$ 处有 $\omega$-极限点 $\alpha$。证明分三步：

1) 极限点只有一个。用反证法：若另有 $t'\_{i} \to +\infty$ 使 $u(t'\_{i}) \to \beta$，由 (16.9) 与 $I(u) < \infty$ 得 $|u(t\_{i}) - u(t'\_{i})| \leqslant \frac{1}{\sqrt{2M\_{1}}}|\int\_{t\_{i}}^{t'\_{i}}\lbrack \frac{1}{2}|\dot{u}|^{2} - V(t, u) \rbrack dt| \to 0$，故 $\alpha = \beta$ [1，§16.3]。直观上，能量有限的轨道在无穷远处不能在两个点之间来回摆动——每次摆动都要花 $\sqrt{2M\_{1}} \times$ 距离的能量，总能量有限，只允许有限次。

2) $\alpha = \theta$ 或 $\xi$。用反证法：若 $t > t\_{1}$ 时 $u(t) \notin B\_{\varepsilon}(\theta) \cup B\_{\varepsilon}(\xi)$，则 $I(u) \geqslant -\int\_{t\_{1}}^{\infty}V(t, u(t))dt \geqslant \int\_{t\_{1}}^{\infty}M\_{1}dt = \infty$，矛盾 [1，§16.3]。能量有限的轨道最终必须落进某个极大点的邻域。

3) $\alpha = \xi$，即排除 $\alpha = \theta$。这是最精细的一步：若 $\alpha = \theta$，则 $u$ 在 $+\infty$ 处回到 $\theta$，而 $u\_{j}$ 在 $t \leqslant 0$ 时位于 $B\_{\varepsilon}(\theta)$ 内、$u\_{j}(0) \in \partial B\_{\varepsilon}(\theta)$——每条 $u\_{j}$ 都要从 $\theta$ 附近出发、跑到 $\xi$ 附近、再跑回 $\theta$ 附近。取 $\delta < \varepsilon / 4$ 与 $t\_{1}$ 使 $u(t\_{1}) \in B\_{\delta}(\theta)$，则 $u\_{j}(t\_{1}) \in B\_{2\delta}(\theta)$（$j$ 充分大时），由 (16.9)，$I(u\_{j}) \geqslant \int\_{t\_{1}}^{\infty}\lbrack \frac{1}{2}|\dot{u}\_{j}|^{2} - V(t, u\_{j}) \rbrack dt + \frac{\varepsilon}{2}\sqrt{2M\_{1}}$ [1，§16.3]。构造截断序列 $v\_{j}$：$v\_{j}(t) = \theta$ 当 $t < t\_{1} - 1$；$v\_{j}(t) = (t - t\_{1} + 1)u\_{j}(t\_{1})$ 当 $t \in \lbrack t\_{1} - 1, t\_{1} \rbrack$；$v\_{j}(t) = u\_{j}(t)$ 当 $t > t\_{1}$。则 $v\_{j} \in \Gamma(\theta, \xi)$，而 $I(v\_{j}) \leqslant I(u\_{j}) - \frac{\varepsilon}{4}\sqrt{2M\_{1}}$——把 $u\_{j}$ 在 $\lbrack 0, t\_{1} \rbrack$ 上从 $\partial B\_{\varepsilon}(\theta)$ 跑到 $B\_{2\delta}(\theta)$ 的那一段"白跑"的能量省掉了，与 $\lbrace u\_{j} \rbrace$ 是极小化序列矛盾 [1，§16.3]。于是 $\alpha = \xi$，$u \in \Gamma(\theta, \xi)$，$I$ 在 $\Gamma(\theta, \xi)$ 上存在极小点 $u^{\ast}$。原书此处写"再由正则性，$u^{\ast} \in C^{2}(\mathbb{R}^{N})$"，$u^{\ast}$ 是 $t \in \mathbb{R}^{1}$ 的函数，应为 $C^{2}(\mathbb{R}^{1})$ 或 $C^{2}(\mathbb{R}^{1}, \mathbb{R}^{N})$ 之误，转写稿已加按语。

### 5.4 端点速度为零

最后验证 $\dot{u}^{\ast}(\pm\infty) = 0$：当 $t > t\_{1}$ 时 $u^{\ast}(t) \in B\_{\varepsilon}(\xi)$，由 $V\_{uu}$ 在 $\xi$ 处负定，存在 $\beta\_{1} > 0$、$\beta\_{2} > 0$ 使 $-V(t, u^{\ast}(t)) \geqslant \beta\_{1}|u^{\ast}(t) - \xi|^{2}$，$|V\_{u}(t, u^{\ast}(t))| \leqslant \beta\_{2}|u^{\ast}(t) - \xi|$ [1，§16.3]。于是 $\beta\_{1}\int\_{t\_{1}}^{\infty}|u^{\ast}(t) - \xi|^{2}dt \leqslant I(u^{\ast}) < \infty$，且 $\int\_{t\_{1}}^{\infty}|\ddot{u}^{\ast}|^{2}dt = \int\_{t\_{1}}^{\infty}|V\_{u}(t, u^{\ast}(t))|^{2}dt \leqslant \beta\_{2}^{2}\int\_{t\_{1}}^{\infty}|u^{\ast}(t) - \xi|^{2}dt < \infty$；连同 $\dot{u}^{\ast} \in L^{2}(\mathbb{R}^{1})$，即得 $\dot{u}^{\ast}(+\infty) = 0$，同理 $\dot{u}^{\ast}(-\infty) = 0$ [1，§16.3]。结论是定理 16.3 [1，§16.3，定理 16.3]：在假设 (1)–(4) 之下，方程 (16.7) 存在异宿轨。

## 六、同宿轨：山路引理与周期逼近

### 6.1 策略：先求周期解，再令周期趋向无穷

§16.4 寻求的同宿轨从 $x = 0$ 出发，满足方程 $\ddot{x} + V\_{x}(t, x) = 0$，其中位势函数是 [1，§16.4，式 (16.10)–(16.11)]

$$
V(t, x) = -\frac{1}{2}|x|^{2} + a(t)|x|^{\mu}, \qquad \ddot{x} + V\_{x}(t, x) = 0,
$$

$a \in C(\mathbb{R}^{1})$ 以 $2T > 0$ 为周期，$\mu > 2.00$，$\exists \alpha > 0$ 使 $a(t) \geqslant \alpha$。注意 $V(t, 0) = 0$，而 $x \ne 0$ 较小时 $V(t, x) \approx -\frac{1}{2}x^{2} < 0$，故 $x = 0$ 是 $V$ 的局部极大点（$V\_{xx}(0) = -1.00$），对应方程的鞍点——同宿轨的两端都回到这个鞍点。直接在 $\mathbb{R}^{1}$ 上求同宿轨没有紧性，策略是：对每个 $k \in \mathbb{N}$，先求方程 (16.11) 的一个 $2kT$-周期解 $x\_{k}$，再令 $k \to \infty$，看极限是否存在、是否还满足方程、是否同宿 [1，§16.4]。

在空间 $X\_{k} = H^{1}\_{per}(\lbrack -kT, kT \rbrack)$ 上，模 $\|x\|\_{k}^{2} = \int\_{-kT}^{kT}\lbrack |\dot{x}(t)|^{2} + |x(t)|^{2} \rbrack dt$，泛函是 [1，§16.4]

$$
I\_{k}(x) = \frac{1}{2}\|x\|\_{k}^{2} - \int\_{-kT}^{kT}a(t)|x(t)|^{\mu}dt.
$$

由第十五讲例 15.5，$I\_{k}$ 具有山路引理的几何结构：$I\_{k}(0) = 0$，$I\_{k}(x) = \frac{1}{2}\|x\|\_{k}^{2} + o(\|x\|\_{k}^{2})$（原点附近二次正项占优，$I\_{k} > 0$），而沿某个方向 $t\varphi$ 有 $I\_{k}(t\varphi) \to -\infty$（$t \to \infty$ 时 $-\int a|x|^{\mu}$ 一项以 $\mu > 2.00$ 次占优）[1，§16.4]。$I\_{k}$ 还满足 Palais-Smale 条件（第十四讲定义 14.2），于是山路引理给出临界点 $x\_{k} \in X\_{k}$，即弱形式方程 [1，§16.4，式 (16.11)]

$$
\int\_{-kT}^{kT}\lbrack \dot{x}\_{k}\dot{\varphi} + x\_{k}\varphi - \mu a|x\_{k}|^{\mu-2}x\_{k}\varphi \rbrack dt = 0, \qquad \forall \varphi \in X\_{k},
$$

以及临界值 $c\_{k} = I(x\_{k}) > 0$。此处原书把弱形式方程也编号为 (16.11)，与 $\ddot{x} + V\_{x}(t, x) = 0$ 的编号重复，转写稿已加按语；另有一处把 $I(t\varphi)$ 印作 $I$，应为 $I\_{k}(t\varphi)$。又因 $a$ 以 $2T$ 为周期、$x\_{k}$ 以 $2kT$ 为周期，$x\_{k}(t - 2jT)|\_{\lbrack -kT, kT \rbrack}$（$j \in \mathbb{Z}$）都是具有相同周期、相同临界值的解，原书此处称它们是"方程 (16.10) 的解"，(16.10) 是位势 $V$ 的定义式，应为方程 (16.11) 之误，转写稿已加按语。从中选取 $x\_{k}$ 使最大值落在中央区间：$\max\_{t \in \lbrack -T, T \rbrack}x\_{k}(t) = \max\_{t \in \lbrack -kT, kT \rbrack}x\_{k}(t)$ [1，§16.4，式 (16.12)]——这一步把"峰"固定在原点附近，否则 $x\_{k}$ 的峰可能漂到 $\pm kT$ 处，取极限时跑掉。

### 6.2 五步证明

**1° 临界值一致有界。** 存在 $M > 0$ 使 $c\_{k} \leqslant M$（$\forall k \in \mathbb{N}$）[1，§16.4]。取 $\varphi\_{1} \in X\_{1}$ 满足 $\varphi\_{1}(\pm T) = 0$ 且 $I\_{1}(\varphi\_{1}) \leqslant 0$，令 $M = \max\_{t \in \lbrack 0, 1 \rbrack}I\_{1}(t\varphi\_{1})$，并把 $\varphi\_{1}$ 零延拓到 $\lbrack -kT, kT \rbrack$ 得 $z\_{k} \in X\_{k}$，$I\_{k}(z\_{k}) = I\_{1}(\varphi\_{1}) \leqslant 0$。山路临界值不超过沿 $tz\_{k}$ 的极大值：$c\_{k} \leqslant \max\_{t \in \lbrack 0, 1 \rbrack}I\_{k}(tz\_{k}) = \max\_{t \in \lbrack 0, 1 \rbrack}I\_{1}(t\varphi\_{1}) = M$ [1，§16.4]。关键点是试验函数 $z\_{k}$ 只在中央区间 $\lbrack -T, T \rbrack$ 上非零，$k$ 再大也不增加能量——临界值的一致上界与区间长度无关。

**2° 周期解一致有界。** 存在 $M\_{1} > 0$ 使 $\|x\_{k}\|\_{k} \leqslant M\_{1}$ [1，§16.4]。在弱形式方程中取 $\varphi = x\_{k}$，得 $\int\_{-kT}^{kT}\lbrack \dot{x}\_{k}^{2} + x\_{k}^{2} - \mu a(t)|x\_{k}(t)|^{\mu} \rbrack dt = 0$；与 $c\_{k} = I\_{k}(x\_{k}) = \frac{1}{2}\int\_{-kT}^{kT}(\dot{x}\_{k}^{2} + x\_{k}^{2})dt - \int\_{-kT}^{kT}a(t)|x\_{k}(t)|^{\mu}dt$ 联立，消去 $\|x\_{k}\|\_{k}^{2}$ 得 $(\frac{\mu}{2} - 1)\int\_{-kT}^{kT}a(t)|x\_{k}(t)|^{\mu}dt = c\_{k}$，于是 $\|x\_{k}\|\_{k}^{2} = 2(I\_{k}(x\_{k}) + \int\_{-kT}^{kT}a(t)|x\_{k}(t)|^{\mu}dt) \leqslant (2 + \frac{2}{\mu - 2})c\_{k} \leqslant M\_{1}$ [1，§16.4]。原书此处把 $I\_{k}(x\_{k})$ 写作 $I\_{k}(z\_{k})$，疑误——$z\_{k}$ 是 1° 的试验函数，$I\_{k}(z\_{k}) \leqslant 0$，代入后不等式方向不对；按 $c\_{k} = I\_{k}(x\_{k})$ 修正后推导成立，转写稿已加按语。取 $\mu = 3.00$ 作个数值例子：系数 $(2 + \frac{2}{\mu - 2}) = 4.00$，故 $\|x\_{k}\|\_{k}^{2} \leqslant 4.00\, c\_{k} \leqslant 4.00M$。

**3° 取极限得全直线上的解。** 对任意 $x \in H^{1}\_{loc}$，有 $|x(t)| \leqslant |x(s)| + \int\_{s}^{t}|\dot{x}(r)|dr$，积分平均后得 $\|x\|\_{L^{\infty}\lbrack -kT, kT \rbrack} \leqslant C\|x\|\_{k}^{2} \leqslant M\_{2}$（常数与 $k$ 无关）；代回方程 (16.11) 得 $\|x\_{k}\|\_{C^{2}\lbrack -kT, kT \rbrack} \leqslant M\_{3}$ [1，§16.4]。于是在任意有界区间 $(-R, R)$ 上，$x\_{k}$ 连同导数一致收敛到连续可微函数 $y$：$x\_{k} \to y$ 于 $C^{1}\lbrack -R, R \rbrack$。对任意 $k \in \mathbb{N}$，$\int\_{-kT}^{kT}\lbrack \dot{y}^{2} + y^{2} \rbrack dt \leqslant M\_{1}$，$k$ 任意，故 $\int\_{-\infty}^{\infty}\lbrack \dot{y}^{2} + y^{2} \rbrack dt \leqslant M\_{1}$ [1，§16.4，式 (16.13)]，即 $y \in H^{1}(\mathbb{R}^{1})$，在全直线上满足方程 (16.11) 且 $y(0) = 0$。

**4° $y$ 是同宿轨。** 需证 $y(t) \to 0$（$t \to \pm\infty$）。用 $y$ 的 Fourier 变换 $\tilde{y}(\xi) = \frac{1}{2\pi}\int\_{-\infty}^{\infty}y(t)e^{i\xi t}dt$，Plancherel 定理给出 $\int\_{-\infty}^{\infty}(1 + |\xi|^{2})|\tilde{y}(\xi)|^{2}d\xi = \int\_{-\infty}^{\infty}\lbrack \dot{y}^{2} + y^{2} \rbrack dt$ [1，§16.4，式 (16.14)]，再由 Schwarz 不等式得 $\int\_{-\infty}^{\infty}|\tilde{y}(\xi)|d\xi < \infty$，Riemann-Lebesgue 定理即得 $y(t) \to 0$（$t \to \pm\infty$）[1，§16.4]。两处印误附记：按所给 Fourier 变换约定，Plancherel 等式右端应带因子 $\frac{1}{2\pi}$，即 $\int\_{-\infty}^{\infty}(1 + |\xi|^{2})|\tilde{y}(\xi)|^{2}d\xi = \frac{1}{2\pi}\int\_{-\infty}^{\infty}\lbrack \dot{y}^{2} + y^{2} \rbrack dt$，常数因子不影响 $\tilde{y} \in L^{1}$ 的结论；"Reimann-Lebesgue 定理"是 Riemann 之误植。转写稿均已加按语。这个论证的分析含义是：$y \in H^{1}$ 意味着 $\tilde{y}$ 带权 $(1 + |\xi|^{2})^{1/2}$ 平方可积，从而 $\tilde{y} \in L^{1}$，其逆 Fourier 变换 $y$ 在无穷远处趋向零——$H^{1}$ 函数在无穷远处没有"尾巴"，这是同宿轨两端回到平衡点的分析表述。

**5° $y$ 非平凡。** 要证存在 $\delta > 0$ 使 $\|x\_{k}\|\_{L^{\infty}\lbrack -kT, kT \rbrack} \geqslant \delta$ [1，§16.4，式 (16.15)]。定义 $\phi(r) = \max\_{t \in \lbrack -T, T \rbrack, |x| \leqslant r}a(t)|x|^{\mu-2}$，它是单调不减的连续函数，$\phi(r) > 0$（$r > 0$），$\phi(r) \to \infty$（$r \to \infty$）[1，§16.4]。因为 $x\_{k}$ 是 (16.11) 的解，$\|x\_{k}\|\_{k}^{2} = \mu\int\_{-kT}^{kT}a(t)|x\_{k}(t)|^{\mu}dt \leqslant \mu\phi(\|x\_{k}\|\_{L^{\infty}\lbrack -kT, kT \rbrack})\|x\_{k}\|\_{k}^{2}$，约去 $\|x\_{k}\|\_{k}^{2} > 0$ 得 $\phi(\|x\_{k}\|\_{L^{\infty}\lbrack -kT, kT \rbrack}) \geqslant \frac{1}{\mu}$，适当取 $\delta$ 即得 (16.15) [1，§16.4]。再由 (16.12)，$\max\_{t \in \lbrack -T, T \rbrack}|x\_{k}(t)| \geqslant \delta$，取极限得 $\max\_{t \in \mathbb{R}^{1}}|y(t)| \geqslant \delta$。取 $\mu = 3.00$、$a(t) \equiv 1.00$ 作个数值例子：$\phi(r) = r$，$\phi(\|x\_{k}\|\_{L^{\infty}}) \geqslant \frac{1}{3} \approx 0.33$，故可取 $\delta = 0.33$——极限函数 $y$ 在中央区间上的振幅至少 0.33，绝不是零解。结论是定理 16.4 [1，§16.4，定理 16.4]：设 $\mu > 2.00$，$a \in C(\mathbb{R}^{1})$ 是 $2T$-周期函数（$T > 0$），$\exists \alpha > 0$ 使 $a(t) \geqslant \alpha$（$\forall t \in \mathbb{R}^{1}$），则方程 (16.11) 具有非平凡的同宿轨。

## 七、两本书中的对应物

### 7.1 Øksendal：随机流、后向方程与漂移变换

**存在唯一性与随机流。** §16.1 的相图建立在常微分方程解的存在唯一性与对初值的连续依赖上；随机一侧的对应物是 Øksendal 的存在唯一性定理：Lipschitz 条件加线性增长条件之下，随机微分方程 $dX\_{t} = b(t, X\_{t})dt + \sigma(t, X\_{t})dB\_{t}$ 存在唯一的强解 [2，§5.2，定理 5.2.1]。解关于初值的依赖构成随机流 $x \mapsto X(t, x)$，它是确定性流 $x \mapsto \varphi\_{t}(x)$ 的随机版本；§16.1 中"过每一点有唯一轨道"这句相图的常识，在随机一侧由定理 5.2.1 保证。

**Kolmogorov 后向方程与长时间行为。** §16.2–§16.4 反复追问轨道在长时间下的行为（周期、趋向平衡点、回到平衡点）；随机一侧的对应工具是 Kolmogorov 后向方程：$u(t, x) = E^{x}\lbrack f(X\_{t}) \rbrack$ 满足 $\frac{\partial u}{\partial t} = Au$，其中 $A$ 是扩散过程的无穷小生成元 [2，§8.1]。平稳版本 $Au = 0$ 刻画不变分布——确定性一侧"轨道趋向平衡点"的问题，在随机一侧变成"分布趋向不变分布"的问题；§16.3 的异宿轨（连接两个平衡点）与 §16.4 的同宿轨（回到同一平衡点），在随机一侧对应于在两个亚稳态之间跃迁的轨道（metastable transition）与回到同一亚稳态的绕行——此处是图像层面的类比，Øksendal 的书不讲亚稳态与大偏差，这条线是本系列 M4 里程碑的前瞻性衔接，不是 [2] 书中的内容。

**Girsanov 定理与漂移变换。** §16.3 证明中反复利用时间平移 $\tau\_{i}$ 保持泛函不变；随机一侧改变漂移系数相当于在路径空间上换一个等价概率测度，这是 Girsanov 定理 [2，§8.6]。两边的共同点是：对称群（时间平移 / 测度变换）作用在解集上，商掉对称性才能得到紧性——§16.2 之 II 的整数平移、§16.3 的 $\tau\_{i}$ 平移、§16.4 的空间平移 $x\_{k}(t - 2jT)$，都是同一思想在确定性一侧的实现。

### 7.2 Nualart：随机流的 Jacobi 矩阵与 Wiener 混沌

**随机流的线性化。** Nualart §2.3.1 中，SDE 的解关于初值的 Jacobi 矩阵 $Y(t) = \partial X(t, x\_{0}) / \partial x\_{0}$ 满足以 $\nabla A$、$\nabla B$ 为系数的线性 SDE，Malliavin 导数与它由分解式 $D\_{s}X\_{t} = Y(t)\, Y(s)^{-1}A(X\_{s})$ 联系起来 [3，§2.3.1，式 (2.56)、(2.57)]。$Y(t)$ 正是确定性流的线性化（变分方程）的随机版本：§16.1 相图中鞍点附近的稳定流形与不稳定流形由线性化矩阵的特征值决定，异宿轨与同宿轨正是沿稳定/不稳定流形连接平衡点的轨道；随机一侧，$Y(t)$ 的 Lyapunov 指数决定随机流的拉伸与收缩方向，$D\_{s}X\_{t}$ 度量轨道对时刻 $s$ 处扰动的敏感性——两者都是"沿轨道线性化，再看指数分离"的同一分析。

**Wiener 混沌展开是 Fourier 展开的随机版本。** §16.4 之 4° 用 Fourier 变换与 Plancherel 定理证明 $y(t) \to 0$；Wiener 空间上的对应工具是 Wiener 混沌展开：$L^{2}(\Omega)$ 中的随机变量按多重随机积分（Hermite 多项式）展开 [3，§1.1]。Fourier 基 $e^{i\xi t}$ 与 Hermite 混沌基扮演同样的角色——把函数（或随机变量）按一组正交基展开，再用系数的可和性推出原对象的正则性或衰减。§16.4 的 Plancherel 论证（$H^{1}$ 控制推出 $\tilde{y} \in L^{1}$ 推出 $y(t) \to 0$）与 Malliavin-Sobolev 空间 $D^{1,p}$ 的范数控制（[3]，§1.2）是同一"能量控制推出逐点结论"的论证模式在两个空间上的实现。

**金融衔接（点到为止）。** 周期解对应均值回归的动力学图像：配对交易的价差服从 Ornstein-Uhlenbeck 型均值回归，在均衡附近往复振荡，可视作随机版本的周期运动；异宿轨对应 regime 切换：市场在两个亚稳态（如风险偏好高/低）之间跃迁，切换路径可视作连接两个平衡点的异宿轨道；同宿轨对应一次偏离后回到同一状态的 excursion（如波动率脉冲后回归常态）。以上只是动力学图像的类比，不是本讲的定理，也不是 [2]、[3] 两书中的结论；把类比做成可检验的模型（regime 切换的 QVI 求解）是本系列 M5 里程碑的工作，不在本讲展开。

## 八、小结与自测习题

**小结。**（1）§16.1：单摆方程 $\ddot{\varphi} + \omega\_{0}^{2}\sin\varphi = 0$ 的相图同时给出三类轨道——能量 $E < 2mgl$ 时原点周围的闭轨是周期解，周期 $T(A) = \frac{2\sqrt{2}}{\omega\_{0}}\int\_{0}^{A}dx / \sqrt{\cos x - \cos A}$，$A \to 0$ 时 $T \to 2\pi / \omega\_{0}$，$A \to \pi$ 时 $T \to \infty$（$\omega\_{0} = 1.00$ 时 $T(\pi/2) \approx 7.42$，大于小振动周期 $6.28$）；能量 $E = 2mgl$ 时连接 $(-\pi, 0)$ 与 $(\pi, 0)$ 的轨道是异宿轨；能量 $E > 2mgl$ 时单向转动的解是第二类周期解，$x(t + \tau) = x(t) + 2\pi$；连接鞍点到自身的轨道是同宿轨。（2）§16.2：周期解的存在性分四种情形——情形 I（$-V$ 凸加 (16.2)）用均值分解与 Wirtinger 不等式证强制性，定理 16.1；情形 II（$V$ 关于 $u$ 周期）用整数平移商掉均值发散，定理 16.2；情形 III（环面 $T^{N}$，一致椭圆条件）同样论证；情形 IV（$(q, p)$ 型周期解）在仿射空间 $M\_{q,p}$ 中求极小点，单摆的第二类周期解是 $(1, 1)$ 型。（3）§16.3：异宿轨是约束极小化问题 $\min\_{\Gamma(\theta, \xi)}I$ 的解；强制性靠能量估计 (16.9) 加时间平移 $\tau\_{i}$；弱闭性分三步（极限点唯一、极限点是 $\theta$ 或 $\xi$、排除 $\alpha = \theta$，关键是截断构造 $v\_{j}$ 省掉 $\frac{\varepsilon}{4}\sqrt{2M\_{1}}$ 的能量）；端点速度为零由 $V\_{uu}$ 负定推出，定理 16.3。（4）§16.4：同宿轨用山路引理加周期逼近——先在 $\lbrack -kT, kT \rbrack$ 上求山路临界点 $x\_{k}$（临界值 $c\_{k} > 0$ 一致有界、$\|x\_{k}\|\_{k}$ 一致有界），再令 $k \to \infty$ 得 $y \in H^{1}(\mathbb{R}^{1})$；Fourier-Plancherel-Riemann-Lebesgue 论证 $y(t) \to 0$（$t \to \pm\infty$）；$\phi(r)$ 估计保证 $y$ 非平凡，定理 16.4。（5）随机对应：SDE 存在唯一性定理 [2，§5.2，定理 5.2.1] 是相图的随机版本，Kolmogorov 后向方程 [2，§8.1] 是长时间行为的 PDE 工具，Girsanov 定理 [2，§8.6] 是漂移变换的测度版本；随机流 Jacobi 矩阵 $Y(t)$ 与 $D\_{s}X\_{t} = Y(t)Y(s)^{-1}A(X\_{s})$ [3，§2.3.1] 是沿轨道线性化的随机版本，Wiener 混沌展开 [3，§1.1] 是 Fourier 展开的随机版本；金融图像类比（均值回归、regime 切换、excursion）点到为止。（6）本讲读图札记：原书疑似印误共 13 处，转写稿均已照录原文并加「按：」标注——动能 $\frac{1}{2}mgl^{2}$ 漏 $\dot{\varphi}^{2}$（p. 235）；$-V\_{uu}$ 右端符号（p. 238）；$p(x)$ 漏 $x$ 因子（p. 237）；情形 II 泛函的 $+V$ 疑为 $-V$（p. 240）；"由正则性，$u \in C^{2}(\mathbb{R}^{1})$"的 $u$ 疑为 $u^{\ast}$（p. 241）；$\|\tilde{u}\| = \varepsilon$ 疑为 $|\tilde{u}(0)| = \varepsilon$（p. 244）；$I(t\varphi)$ 疑为 $I\_{k}(t\varphi)$（p. 247）；弱形式方程与 (16.11) 编号重复（p. 247）；"方程 (16.10) 的解"疑为方程 (16.11)（p. 247）；$I\_{k}(z\_{k})$ 疑为 $I\_{k}(x\_{k})$（p. 248）；Plancherel 等式 (16.14) 漏因子 $\frac{1}{2\pi}$（p. 249）；"Reimann-Lebesgue 定理"误植（p. 249）；$u^{\ast} \in C^{2}(\mathbb{R}^{N})$ 疑为 $C^{2}(\mathbb{R}^{1})$（p. 246）。无字迹不清处，16 页扫描图全部清晰可读。

**习题 1（自编：单摆周期的单调性）** 设 $\omega\_{0} = 1.00$。证明 $T(A)$ 关于 $A \in (0, \pi)$ 严格单调递增，并用数值积分验证 $T(\pi/2) \approx 7.42$ 大于 $T(0) = 2\pi \approx 6.28$。（提示：把 $T(A)$ 写成 $\int\_{0}^{1}$ 上的积分再对 $A$ 求导；或用能量积分的几何意义说明振幅越大、轨道越靠近鞍点、通过鞍点附近越慢。）

**习题 2（自编：第二类周期解的周期函数）** 设 $|B| > 2\omega\_{0}$，$t(x) = \int\_{0}^{x}ds / \sqrt{B^{2} - 2\omega\_{0}^{2}(1 - \cos s)}$，$\tau(B) = t(2\pi)$。证明 $p(x) = t(x) - \tau(B)x / (2\pi)$ 是 $2\pi$ 周期函数，并验证 $x(t + \tau(B)) = x(t) + 2\pi$。再说明原书印作 $p(x) = t(x) - \tau(B) / (2\pi)$ 时 $p$ 为什么不可能是周期函数。

**习题 3（自编：凸位势情形的验证）** 设 $N = 1.00$，$V(t, u) = -u^{2}(1 + 0.10\sin t)$。验证它满足情形 I 的假设：$-V$ 关于 $u$ 凸，且 $F(u) = -\int\_{0}^{T}V(t, u)dt \to +\infty$（$|u| \to \infty$）。求出 $x\_{0}$（$F$ 的极小点）与常数 $c\_{1}$、$c\_{2}$ 的值（取 $T = 2\pi \approx 6.28$）。

**习题 4（自编：整数平移技巧）** 设 $V(t, u) = \frac{1}{2\pi}\cos 2\pi u$（$T = 1.00$）。验证 $V$ 满足 (16.6)（取 $e\_{1} = 1.00$），写出相应的泛函 $I$，并说明为什么 $\lbrace \bar{u}\_{j} \rbrace$ 可能无界、以及减去整数 $\lambda^{(j)}$ 后如何得到有界极小化列。再指出：若把 $V$ 换成 $V(t, u) = \frac{1}{2\pi}\cos 2\pi u + u^{2}$，情形 I 与情形 II 哪一个适用？

**习题 5（自编：异宿轨的能量下界）** 设 $M\_{1} = 2.00$，$|u(b) - u(a)| = 3.00$。用 (16.9) 估计 $I(u)$ 在 $\lbrack a, b \rbrack$ 上的下界。再解释：为什么这个估计能推出能量有限的轨道在 $+\infty$ 处只有一个 $\omega$-极限点？

**习题 6（自编：同宿轨的非平凡性）** 设 $a(t) \equiv 1.00$，$\mu = 3.00$。计算 $\phi(r) = \max\_{t \in \lbrack -T, T \rbrack, |x| \leqslant r}a(t)|x|^{\mu-2}$，并由 $\phi(\|x\_{k}\|\_{L^{\infty}\lbrack -kT, kT \rbrack}) \geqslant \frac{1}{\mu}$ 求出 $\delta$ 的一个可取值。再说明：如果 $\mu = 2.00$，上述论证在哪一步失效？（提示：$(\frac{\mu}{2} - 1)$ 与 $\phi(r) \to \infty$。）

**习题 7（自编：OU 过程的均值回归图像）** 设 $dX\_{t} = -1.00(X\_{t} - 2.00)dt + 0.50\, dB\_{t}$。写出它的平稳分布（均值与方差，保留 2 位小数），并对照 §16.1 的相图说明：为什么说它的样本轨道是在均衡点 $2.00$ 附近"往复振荡"的随机版本、而不是 §16.2 意义下的周期解？（提示：平稳分布的均值与方差可直接由 OU 过程的显式解算出；周期解要求逐条轨道精确回归，OU 轨道只在分布意义下回归。）

**习题 8（自编：从周期逼近到同宿轨）** 设 $y$ 是 §16.4 中 $x\_{k}$ 的极限，满足 $\int\_{-\infty}^{\infty}\lbrack \dot{y}^{2} + y^{2} \rbrack dt \leqslant M\_{1}$。用 Fourier 变换与 Schwarz 不等式证明 $\tilde{y} \in L^{1}(\mathbb{R}^{1})$，并由此推出 $y(t) \to 0$（$t \to \pm\infty$）。再指出：若只知道 $y \in L^{2}(\mathbb{R}^{1})$ 而不知道 $y \in H^{1}(\mathbb{R}^{1})$，上述论证在哪一步失效？

**参考答案要点。**
1. 令 $x = As$，$T(A) = \frac{2\sqrt{2}}{\omega\_{0}}\int\_{0}^{1}\frac{A\, ds}{\sqrt{\cos As - \cos A}}$；被积函数关于 $A$ 单调递增（分母 $\sqrt{\cos As - \cos A}$ 随 $A$ 增大而减小，因 $\cos As - \cos A$ 在 $s \in (0, 1)$ 上随 $A$ 增大而减小），故 $T(A)$ 严格递增。数值：$\omega\_{0} = 1.00$ 时 $\int\_{0}^{\pi/2}dx / \sqrt{\cos x} \approx 2.62$，$T(\pi/2) = 2\sqrt{2} \times 2.62 \approx 7.42 > 2\pi \approx 6.28$。
2. $t(x + 2\pi) = t(x) + \int\_{x}^{x + 2\pi}ds / \sqrt{B^{2} - 2\omega\_{0}^{2}(1 - \cos s)} = t(x) + \tau(B)$（被积函数以 $2\pi$ 为周期），故 $p(x + 2\pi) = t(x) + \tau(B) - \tau(B)(x + 2\pi) / (2\pi) = p(x)$。$x(t)$ 是 $t(x)$ 的反函数，$t(x + 2\pi) = t(x) + \tau(B)$ 即 $x(t + \tau(B)) = x(t) + 2\pi$。若 $p(x) = t(x) - \tau(B) / (2\pi)$，则 $p(x + 2\pi) - p(x) = \tau(B) \ne 0$，不是周期函数。
3. $-V(t, u) = u^{2}(1 + 0.10\sin t)$，$-V\_{uu} = 2.00(1 + 0.10\sin t) \geqslant 1.80 > 0$，故 $-V$ 严格凸；$F(u) = -\int\_{0}^{2\pi}V(t, u)dt = u^{2}\int\_{0}^{2\pi}(1 + 0.10\sin t)dt = 2\pi u^{2} \approx 6.28u^{2} \to +\infty$（$|u| \to \infty$）。$F'(u) = 4\pi u \approx 12.57u$，极小点 $x\_{0} = 0.00$；$c\_{1} = -\int\_{0}^{2\pi}V(t, 0)dt = 0.00$；$V\_{u}(t, 0) = 0$，故 $c\_{2} = 0.00$。
4. $V(t, u + 1.00) = \frac{1}{2\pi}\cos 2\pi(u + 1.00) = V(t, u)$，满足 (16.6)。$I(u) = \int\_{0}^{1}\lbrack \frac{1}{2}|\dot{u}|^{2} - \frac{1}{2\pi}\cos 2\pi u \rbrack dt$。常值函数 $u \equiv c$ 使 $\int\_{0}^{1}|\dot{u}|^{2}dt = 0$，$I$ 在常值方向上有界（$|I| \leqslant \frac{1}{2\pi} \approx 0.16$），故极小化序列的均值 $\bar{u}\_{j}$ 可以跑到无穷远；减去最接近 $\bar{u}\_{j}$ 的整数 $\lambda^{(j)}$ 后余向量落在 $\lbrack -0.50, 0.50 \rbrack$ 内，有界，且 $I$ 不变。换成 $V + u^{2}$ 后 $-V$ 不再凸（$-V\_{uu} = -2.00 < 0$），情形 I 不适用；但 $V + u^{2}$ 关于 $u$ 不再周期，情形 II 也不适用——须用第十五讲的极小极大方法（山路引理）找鞍点型临界点。
5. (16.9) 给出 $I(u) \geqslant \sqrt{2M\_{1}}|u(b) - u(a)| = \sqrt{4.00} \times 3.00 = 6.00$。若有两个不同的 $\omega$-极限点 $\alpha \ne \beta$，取 $t\_{i} \to +\infty$、$t'\_{i} \to +\infty$ 使 $u(t\_{i}) \to \alpha$、$u(t'\_{i}) \to \beta$，则 $|u(t\_{i}) - u(t'\_{i})| \to |\alpha - \beta| > 0$，但 (16.9) 给出它 $\leqslant \frac{1}{\sqrt{2M\_{1}}}|\int\_{t\_{i}}^{t'\_{i}}\lbrack \frac{1}{2}|\dot{u}|^{2} - V \rbrack dt| \to 0$（尾部能量趋向零），矛盾。
6. $a(t) \equiv 1.00$ 时 $\phi(r) = \max\_{|x| \leqslant r}|x|^{1.00} = r$（$\mu - 2 = 1.00$）；$\phi(\|x\_{k}\|\_{L^{\infty}}) \geqslant \frac{1}{3} \approx 0.33$ 给出 $\|x\_{k}\|\_{L^{\infty}} \geqslant 0.33$，可取 $\delta = 0.33$。$\mu = 2.00$ 时 $(\frac{\mu}{2} - 1) = 0.00$，2° 中 $c\_{k} = 0 \times \int a|x\_{k}|^{2}$ 恒为零，无法由 $c\_{k}$ 控制 $\|x\_{k}\|\_{k}$；且 $\phi(r) = \max a(t)|x|^{0} = 1.00$ 不趋向无穷，5° 的论证失效——$\mu > 2.00$ 的超线性增长是本质的。
7. OU 过程 $dX\_{t} = -\theta(X\_{t} - \mu)dt + \sigma dB\_{t}$ 的平稳分布是 $N(\mu, \sigma^{2} / (2\theta))$；此处 $\theta = 1.00$、$\mu = 2.00$、$\sigma = 0.50$，平稳分布为 $N(2.00, 0.13)$（方差 $0.25 / 2.00 = 0.13$，标准差 $\approx 0.35$）。样本轨道在 $2.00$ 附近上下穿越、均值回归，是"统计意义下的往复"；§16.2 的周期解要求每条轨道逐点精确满足 $x(t + T) = x(t)$，OU 轨道带 Brown 噪声，几乎 surely 不满足，故不是周期解，只是动力学图像的随机类比。
8. 由 (16.14)（修正因子后）$\int\_{-\infty}^{\infty}(1 + |\xi|^{2})|\tilde{y}(\xi)|^{2}d\xi = \frac{1}{2\pi}\int\_{-\infty}^{\infty}\lbrack \dot{y}^{2} + y^{2} \rbrack dt \leqslant \frac{M\_{1}}{2\pi} < \infty$；Schwarz 不等式：$\int\_{-\infty}^{\infty}|\tilde{y}(\xi)|d\xi \leqslant (\int\_{-\infty}^{\infty}(1 + |\xi|^{2})|\tilde{y}(\xi)|^{2}d\xi)^{1/2}(\int\_{-\infty}^{\infty}(1 + |\xi|^{2})^{-1}d\xi)^{1/2} < \infty$，故 $\tilde{y} \in L^{1}$；Riemann-Lebesgue 定理给出 $y(t) = \int\_{-\infty}^{\infty}\tilde{y}(\xi)e^{-i\xi t}d\xi \to 0$（$t \to \pm\infty$）。若只知 $y \in L^{2}$，则只知 $\tilde{y} \in L^{2}$，$\int (1 + |\xi|^{2})|\tilde{y}|^{2}d\xi$ 可能发散，Schwarz 不等式中的第一个因子可能无穷，推不出 $\tilde{y} \in L^{1}$——$H^{1}$ 的导数控制是本质的。

## 参考文献

[1] 张恭庆. 变分学讲义. 北京: 高等教育出版社, 2011. ISBN 978-7-04-031958-3.（第十六讲，pp. 235–250）

[2] Øksendal, B. Stochastic Differential Equations: An Introduction with Applications. 5th edition. Berlin: Springer, 1998.（§5.2、§8.1、§8.6、§11.2）

[3] Nualart, D. The Malliavin Calculus and Related Topics. 2nd edition. Berlin: Springer, 2006.（§1.1、§1.2、§2.1、§2.3.1）
