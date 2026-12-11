# DrX-张恭庆《变分学讲义》第十七讲：测地线与极小曲面

**DrX Quantitative Research** · 2026年12月03日

[第十六讲](2026-12-03-DrX-variational-lecture-16.html) · [第十八讲](2026-12-10-DrX-variational-lecture-18.html)

第十五讲把第十四讲的临界点理论发展成完整的极小极大方法，[第十六讲](2026-12-03-DrX-variational-lecture-16.html)把这套方法用于周期解、异宿轨与同宿轨。本讲换一个舞台：几何。测地线与极小曲面是变分学最古老、也最直观的两个对象——前者是曲面上最短的曲线，后者是张在给定边界上面积最小的曲面。本讲的价值不在于几何本身，而在于它把全书的方法论浓缩成两个完整的案例：测地线一节演示"长度泛函没有紧性，改求能量泛函"的标准迂回；极小曲面一节演示"面积泛函的微分同胚群太大，改求 Dirichlet 积分，再商去保形群"的同一迂回的二维版本。两节合起来，恰好是第九至十一讲直接方法、第十四讲对偶与 Ekeland 原理的一次总演习。本讲按张恭庆《变分学讲义》第十七讲（[1]，pp. 251–266）逐节展开：§17.1 讲测地线的定义、测地线方程与存在性定理；§17.2 讲极小曲面的参数方程、Plateau 问题、Dirichlet 积分、保形群与三点条件、极小化函数的两个变分，以及存在性证明的完整闭环。最后一节是两本英文书的对应物：Øksendal 的 Itô 等距与 HJB 验证定理，Nualart 的 Malliavin-Sobolev 空间与随机流的 Jacobi 矩阵。

## 一、测地线：速度向量场平行移动的曲线

### 1.1 定义：加速度为零

设 $(M, g)$ 是一个 Riemann 流形，$\gamma: \lbrack 0, 1 \rbrack \to M$，$\dot{\gamma} \ne \theta$，称为测地线，如果加速度向量场为零 [1，§17.1]：

$$
\frac{D}{dt} \frac{d\gamma}{dt} = 0.
$$

![图 17.1](fig-17.1.png)

**图 17.1。** 一条曲线 $\gamma$，沿曲线画有两个指向曲线前进方向的切向箭头，标注速度向量 $\dot{\gamma}$，示意速度向量场沿曲线平行移动，速率恒定。

这里 $D/dt$ 是沿曲线的协变导数。定义的几何意思是：沿曲线 $\gamma$，速度向量场是平行的——速度的方向在流形的联络下不发生转动。由此立刻得到速率恒定：

$$
\frac{d}{dt} g\left(\frac{d\gamma}{dt}, \frac{d\gamma}{dt}\right) = 2g\left(\frac{D}{dt}\left(\frac{d\gamma}{dt}\right), \frac{d\gamma}{dt}\right) = 0,
$$

即 $\left\|\frac{d\gamma}{dt}\right\| = g(\dot{\gamma}, \dot{\gamma})^{1/2} = \mathrm{const}$ [1，§17.1]。测地线必以恒定速率行进——这个结论后面会反复出现：能量泛函的极小元自动取到常速率，正是 Schwarz 不等式的取等条件。

### 1.2 局部坐标下的测地线方程

在局部坐标下，$\gamma = (u^{1}, \cdots, u^{n})$，测地线方程为 [1，§17.1]：

$$
\frac{d^{2} u^{k}}{dt^{2}} + \sum\_{i, j=1}^{n} \Gamma\_{ij}^{k}(u) \frac{du^{i}}{dt} \cdot \frac{du^{j}}{dt} = 0, \qquad 1 \leqslant k \leqslant n,
$$

其中 $\Gamma\_{ij}^{k}$ 是 $M$ 上的 Christoffel 符号，

$$
\Gamma\_{ij}^{k} = \frac{1}{2} \sum\_{l=1}^{n} g^{kl} \left(\frac{\partial g\_{il}}{\partial u^{j}} + \frac{\partial g\_{jl}}{\partial u^{i}} - \frac{\partial g\_{ij}}{\partial u^{l}}\right),
$$

$$
g\_{ij} = g\left(\frac{\partial}{\partial u^{i}}, \frac{\partial}{\partial u^{j}}\right), \qquad 1 \leqslant i, j, k \leqslant n,
$$

$$
\sum\_{j=1}^{n} g^{ij} g\_{jk} = \delta\_{k}^{i}.
$$

这是二阶常微分方程组：给定初始点与初始速度，局部解存在唯一（常微分方程理论）；但整体存在性——给定两点，是否存在连接它们的测地线——是变分问题，要到 §17.1 的后半部分才回答。注意方程对速度是二次齐次的：若 $\gamma(t)$ 是测地线，则 $\gamma(ct)$ 也是测地线（速率变为 $c$ 倍），这与"测地线必匀速"一致，也与后面"长度泛函对参数微分同胚不变"同源。

## 二、弧长泛函与能量泛函：Schwarz 不等式与规范弧长

### 2.1 两个泛函

对于 $(M, g)$ 上的任意一条 $C^{1}$ 曲线 $\gamma$，或更一般地，$\gamma \in W^{1,1}(\lbrack 0, 1 \rbrack, M)$，弧长泛函是 [1，§17.1]：

$$
L(\gamma) = \int\_{0}^{1} \left\|\frac{d\gamma}{dt}(t)\right\| dt.
$$

当 $\gamma \in H^{1}(\lbrack 0, 1 \rbrack, M)$ 时，能量泛函是

$$
E(\gamma) = \frac{1}{2} \int\_{0}^{1} \left\|\frac{d\gamma}{dt}(t)\right\|^{2} dt.
$$

由 Schwarz 不等式，

$$
L(\gamma)^{2} \leqslant 2E(\gamma),
$$

而且取等号当且仅当 $\left\|\frac{d\gamma}{dt}(t)\right\| = \mathrm{const}$ [1，§17.1]。这个不等式是全讲第一条主线：长度与能量的关系，就是 $L^{1}$ 范数与 $L^{2}$ 范数的关系；取等条件"常速率"与 §1.1 的"测地线必匀速"互相咬合。

### 2.2 $L$ 参数不变，$E$ 不参数不变

$L$ 在参数微分同胚意义下是不变的：对重参数化 $\gamma \circ s$，换元积分给出 $L(\gamma \circ s) = L(\gamma)$ [1，§17.1]。但 $E$ 不是微分同胚不变的——重参数化会改变速度的分布，从而改变 $\int \|\dot{\gamma}\|^{2}$。这正是注 17.1 要点破的：$L$ 的不变群太大，没有紧性；$E$ 破坏了这个不变性，才有紧性可用。两者之间的桥梁是规范弧长参数化：定义规范弧长函数

$$
l(t) = \frac{1}{L(\gamma)} \int\_{0}^{t} \left\|\frac{d\gamma}{ds}(s)\right\| ds, \qquad t \in \lbrack 0, 1 \rbrack,
$$

则 $l: \lbrack 0, 1 \rbrack \to \lbrack 0, 1 \rbrack$ 是微分同胚；令 $s = l^{-1}$，重参数化后的曲线 $\gamma \circ s$ 满足 $\left\|\frac{d(\gamma \circ s)}{dl}(l)\right\| = L(\gamma)$，即以常速率 $L(\gamma)$ 行进 [1，§17.1]。若曲线 $\gamma$ 以规范弧长为参数，则 $L(\gamma)^{2} = 2E(\gamma)$，Schwarz 不等式取到等号。

### 2.3 求最短曲线等价于求能量最小

给定 $P\_{0}, P\_{1} \in M$，令 $\Gamma = \lbrace \gamma \in H^{1}(\lbrack 0, 1 \rbrack, M) \mid \gamma(i) = P\_{i}, \; i = 0, 1 \rbrace$，则 [1，§17.1]：

$$
\inf\_{\gamma \in \Gamma} L(\gamma) = \inf\_{\gamma \in \Gamma} \sqrt{2E(\gamma)}.
$$

证明的思路是双向夹逼：一方面 $L(\gamma) \leqslant \sqrt{2E(\gamma)}$ 对一切 $\gamma$ 成立；另一方面对任意 $\gamma$，用规范弧长重参数化后 $L$ 不变而 $E$ 降到 $L^{2} / 2.00$，即 $\sqrt{2E}$ 可以逼近 $L$。于是寻求连接两定点长度最短的曲线，等价于寻求连接两点能量最小的曲线；长度最短的曲线 $\gamma$ 必极小化能量。

## 三、能量泛函的 E-L 方程就是测地线方程

### 3.1 从 E-L 方程到测地线方程的五步推导

$\gamma$ 极小化能量，于是满足 $E$ 的 E-L 方程 $\frac{d}{dt} L\_{P}(t, u(t), \dot{u}(t)) = L\_{u}(t, u(t), \dot{u}(t))$，其中 $L(t, u, p) = \frac{1}{2} \sum\_{i, j=1}^{n} g\_{ij}(u) p\_{i} p\_{j}$ [1，§17.1]。原书把从 E-L 方程化到测地线方程的计算写成一串等价变形，值得逐行验算：

$$
\sum\_{j=1}^{n} \left[\frac{d}{dt} \left(g\_{ij}(u(t)) \dot{u}^{j}(t)\right) - \frac{1}{2} \sum\_{k=1}^{n} \frac{\partial g\_{kj}}{\partial u^{i}}(u(t)) \dot{u}^{k}(t) \dot{u}^{j}(t)\right] = 0,
$$

$$
\Longleftrightarrow \sum\_{j=1}^{n} \left[2g\_{ij} \ddot{u}^{j} + 2\sum\_{k=1}^{n} \frac{\partial g\_{ij}}{\partial u^{k}} \dot{u}^{k} \dot{u}^{j} - \sum\_{k=1}^{n} \frac{\partial g\_{kj}}{\partial u^{i}} \dot{u}^{k} \dot{u}^{j}\right] = 0,
$$

$$
\Longleftrightarrow \ddot{u}^{i} + \frac{1}{2} \sum\_{l=1}^{n} \sum\_{k=1}^{n} \sum\_{j=1}^{n} g^{il} (2g\_{lj, k} \dot{u}^{k} \dot{u}^{j} - g\_{kj, l} \dot{u}^{k} \dot{u}^{j}) = 0,
$$

$$
\Longleftrightarrow \ddot{u}^{i} + \frac{1}{2} \sum\_{l=1}^{n} \sum\_{k=1}^{n} \sum\_{j=1}^{n} g^{il} (g\_{lj, k} + g\_{kl, j} - g\_{jk, l}) \dot{u}^{k} \dot{u}^{j} = 0,
$$

$$
\Longleftrightarrow \ddot{u}^{i} + \sum\_{k, j=1}^{n} \Gamma\_{jk}^{i} \dot{u}^{k} \dot{u}^{j} = 0, \qquad i = 1, \cdots, n.
$$

第二行是第一行乘以 2.00 得到的（把 $\frac{d}{dt}(g\_{ij}\dot{u}^{j})$ 展开为 $g\_{ij}\ddot{u}^{j} + \sum\_{k} \frac{\partial g\_{ij}}{\partial u^{k}}\dot{u}^{k}\dot{u}^{j}$ 再乘 2.00）；第三行是乘上逆矩阵 $g^{il}$ 求和、除以 2.00；第四行利用 $\dot{u}^{k}\dot{u}^{j}$ 关于 $k, j$ 的对称性，把 $2g\_{lj, k}$ 对称化为 $g\_{lj, k} + g\_{kl, j}$；第五行认出 Christoffel 符号 $\Gamma\_{jk}^{i} = \frac{1}{2}\sum\_{l} g^{il}(g\_{lj, k} + g\_{kl, j} - g\_{jk, l})$。这正是 §1.2 的测地线方程。所以长度最短的曲线是测地线 [1，§17.1]。这个推导的意义在于：测地线方程不是凭空定义的几何方程，它就是能量泛函的 Euler-Lagrange 方程——几何与变分在此处合流。

## 四、测地线的存在性：Nash 嵌入与直接方法

### 4.1 问题：紧流形上两点之间有测地线吗

设 $(M, g)$ 是一个紧 Riemann 流形，给定 $P\_{0}, P\_{1} \in M$，问是否存在连接 $P\_{0}, P\_{1}$ 的测地线 [1，§17.1]。局部理论只给存在唯一性（给定初值），不给两点边值问题的可解性。原书的策略是把流形嵌入到欧氏空间，把问题拉回线性空间里用直接方法。

### 4.2 Nash 嵌入与容许集 $S$

按 Nash 嵌入定理，将 $(M, g)$ 等距地嵌入到 $\mathbb{R}^{N}$（$N$ 足够大）。对于泛函 $E(u) = \frac{1}{2} \int\_{0}^{1} \|\dot{u}(t)\|\_{\mathbb{R}^{N}}^{2} dt$，考虑集合 $S = \lbrace u \in H^{1}(\lbrack 0, 1 \rbrack, \mathbb{R}^{N}) \mid u(0) = P\_{0}, u(1) = P\_{1}, u(t) \in M, \forall t \in \lbrack 0, 1 \rbrack \rbrace$ [1，§17.1]。嵌入映射 $i: H^{1} \to C$ 是连续的，所以端点条件 $u(0) = P\_{0}$、$u(1) = P\_{1}$ 在 $H^{1}$ 弱收敛下保持。更强地，有 Hölder 型估计：

$$
\|u(t\_{1}) - u(t\_{2})\|\_{\mathbb{R}^{N}} \leqslant (2E(u))^{1/2} |t\_{1} - t\_{2}|^{1/2}.
$$

推导是两步：先 $\|u(t\_{1}) - u(t\_{2})\| = \|\int\_{t\_{1}}^{t\_{2}} \dot{u}(t) dt\| \leqslant \int\_{t\_{1}}^{t\_{2}} \|\dot{u}(t)\| dt$，再用 Cauchy-Schwarz 不等式，$\int\_{t\_{1}}^{t\_{2}} \|\dot{u}\| dt \leqslant |t\_{1} - t\_{2}|^{1/2} (\int\_{t\_{1}}^{t\_{2}} \|\dot{u}\|^{2} dt)^{1/2} \leqslant (2E(u))^{1/2}|t\_{1} - t\_{2}|^{1/2}$ [1，§17.1]。这个估计说：能量有界的曲线族是一致 Hölder 连续的（指数 $0.50$），从而 $S$ 是 $H^{1}$ 中的弱闭集。直接方法的三件套于是齐备：$E$ 在 $S$ 上弱下半连续（二次型）、强制（能量控制 $H^{1}$ 范数）、$S$ 弱闭。于是 $E$ 有极小点，它也必是 $L$ 的极小点；由 §17.1 第三节，极小点满足测地线方程。

**定理 17.1** 设 $(M, g)$ 是一个紧 Riemann 流形，又设 $P\_{0}, P\_{1} \in M$，则存在一条连接 $P\_{0}$ 与 $P\_{1}$ 的长度最短的曲线，这条曲线满足测地线方程 [1，§17.1，定理 17.1]。

### 4.3 注 17.1：为什么不直接对 $L$ 求极小

**注 17.1** 我们不去直接寻求 $L(\gamma)$ 的极小点，是因为 $L(\gamma)$ 对 $\lbrack 0, 1 \rbrack$ 上的微分同胚不变，而这微分同胚群很大，没有紧性 [1，§17.1，注 17.1]。相反，$E(\gamma)$ 不是微分同胚不变的，有紧性可以利用。在 Hilbert 的原始证明中，采用"弧长为曲线参数"也是为了避开这个微分同胚群，本质上和对能量求极小值是一样的。这个注记是全讲的方法论纲领：凡是泛函带有一个"太大"的对称群，就换一个破坏该对称性的泛函求极小，再用不变性把结果搬回来。§17.2 对面积泛函做的正是同一件事，只是对称群从一维重参数化群换成了二维微分同胚群，替代泛函从能量换成了 Dirichlet 积分。

## 五、极小曲面：平均曲率为零与等温坐标

### 5.1 定义与参数方程 (17.1)

几何上把平均曲率为零的曲面定义为极小曲面 [1，§17.2]。对于区域 $\Omega \subset \mathbb{R}^{2}$ 上的曲面，采用参数方程 $X: \Omega \to \mathbb{R}^{n}$，$(x, y) \mapsto X = (X^{1}, \cdots, X^{n})$。在等温坐标下，极小曲面的参数表示 $X$ 满足 [1，§17.2，式 (17.1)]：

$$
\Delta X^{i} = 0, \qquad 1 \leqslant i \leqslant n,
$$

$$
\sum\_{i=1}^{n} \lbrack (X\_{x}^{i})^{2} - (X\_{y}^{i})^{2} \rbrack = 0,
$$

$$
\sum\_{i=1}^{n} X\_{x}^{i} \cdot X\_{y}^{i} = 0.
$$

原书把后两个方程写成一串等式 $\sum\_{i} \lbrack (X\_{x}^{i})^{2} - (X\_{y}^{i})^{2} \rbrack = \sum\_{i} X\_{x}^{i} \cdot X\_{y}^{i} = 0$，意思是两个和式各自为零——第一个方程（调和方程）说每个分量都是调和函数，第二个方程（弱保形条件）说参数化在每一点保持角度（至多差一个伸缩因子）。等温坐标的含义正是后者：$|X\_{x}| = |X\_{y}|$ 且 $X\_{x} \cdot X\_{y} = 0$，即参数曲线网正交且等速。

### 5.2 例 17.1：悬链旋转面

**例 17.1** 悬链旋转面 [1，§17.2，例 17.1]：

$$
x = \mathrm{ch}\, u \sin v,
$$

$$
y = \mathrm{ch}\, u \cos v,
$$

$$
z = u.
$$

这是悬链线 $z = \mathrm{ch}\, u$ 绕 $z$ 轴旋转得到的曲面——肥皂膜在两个平行圆环之间张成的形状。其名称之由来与 Plateau 问题有关：它是除平面之外最简单的非平凡极小曲面，也是本讲习题 4 的验证对象。

## 六、Plateau 问题：面积泛函、边值条件与微分同胚不变性

### 6.1 Plateau 问题与面积泛函

![图 17.2](fig-17.2.png)

**图 17.2。** 左上为一条空间 Jordan 曲线 $\Gamma$ 的示意图；左下为单位圆盘 $w = (x, y)$，画有径向直线与同心虚线圆；右为一张以 $\Gamma$ 为边界的盘状曲面 $X = (X^{1}, X^{2}, \cdots, X^{n})$。

极小曲面的 Plateau 问题：在 $\mathbb{R}^{n}$ 中给定一条 Jordan 曲线 $\Gamma$，求一（盘状）曲面 $X: \bar D \to \mathbb{R}^{n}$ 张在 $\Gamma$ 上使其面积最小 [1，§17.2]。记 $\bar D = \lbrace w = (x, y) \in \mathbb{R}^{2} \mid |w| \leqslant 1 \rbrace$，$X = (X^{1}(w), \cdots, X^{n}(w))$。两个向量决定的面积平方为 $|X\_{x} \wedge X\_{y}|^{2} = |X\_{x}|^{2}|X\_{y}|^{2} - (X\_{x} \cdot X\_{y})^{2}$，所以曲面 $X$ 的面积是

$$
A(X) = \int\_{D} |X\_{x} \wedge X\_{y}| dx \wedge dy.
$$

### 6.2 边值条件与容许集 $C(\Gamma)$

令 $\hat X = X|\_{\partial D}$，假设 $\hat X: \partial D \to \Gamma$ 是一个定向参数化，即保持定向的同胚。记 $C(\Gamma) = \lbrace X \in H^{1}(\bar D, \mathbb{R}^{n}) \mid \hat X = X|\_{\partial D} \in C(\partial D, \Gamma) \text{ 是弱单调的参数化} \rbrace$ [1，§17.2]。"弱单调"允许参数化在局部停顿（不严格单调），这是 $H^{1}$ 框架下必要的放宽——严格单调的参数化在弱极限下不封闭，弱单调的才封闭。研究之前，先要对 $\Gamma$ 添加条件以使 $\inf\_{X \in C(\Gamma)} A(X) < \infty$，才能保证 $C(\Gamma) \ne \varnothing$；例如设 $\Gamma$ 是可求长的，再证明存在 $X\_{0} \in C(\Gamma)$ 使 $A(X\_{0}) = \inf\_{X \in C(\Gamma)} A(X)$ [1，§17.2]。

### 6.3 $A$ 微分同胚不变：与 §17.1 同构的困难

令 $z = (u, v)$，$z = z(w)$，则 $X\_{x} \wedge X\_{y} \, dx \wedge dy = X\_{u} \wedge X\_{v} \, du \wedge dv$ [1，§17.2]：面积元在参数变换下不变，面积泛函 $A$ 是微分同胚不变的。微分同胚群 $\mathrm{Diff}(\bar D, \bar D)$ 太大，当然无紧性可言——与 §17.1 的注 17.1 逐字同构的困难，只是群从一维变成了二维。因此用直接方法对面积泛函 $A$ 求极小有困难。仿照测地线问题，转向 Dirichlet 积分

$$
D(X) = \frac{1}{2} \int\_{D} |\nabla X|^{2} dx \wedge dy,
$$

其中 $\nabla X = (X\_{x}^{i}, X\_{y}^{i})$，$1 \leqslant i \leqslant n$ [1，§17.2]。$D$ 是二次泛函，弱下半连续、强制——直接方法的三件套里只剩"容许集弱闭"一项待解决，而这一项正是保形群惹出来的麻烦。

## 七、Dirichlet 积分与保形不变性：Morrey-Lichtenstein 定理

### 7.1 保形变换与 Dirichlet 积分的保形不变性

一个微分同胚 $g: \mathbb{R}^{2} \to \mathbb{R}^{2}$，$w \mapsto z$，称为是保形的，如果它满足弱保形条件 $|g\_{x}|^{2} - |g\_{y}|^{2} = g\_{x} \cdot g\_{y} = 0$ [1，§17.2]。直接计算可知：Dirichlet 积分虽然不是微分同胚不变的，但却是保形不变的：

$$
\int\_{D} |\nabla\_{w} X|^{2} dx \wedge dy = \int\_{D} |\nabla\_{z} X|^{2} du \wedge dv.
$$

注意到简单关系 $|\alpha \wedge \beta| \leqslant \frac{1}{2}(|\alpha|^{2} + |\beta|^{2})$，取等号当且仅当 $|\alpha|^{2} - |\beta|^{2} = \alpha \cdot \beta = 0$；于是 $A(X) \leqslant D(X)$，取等号当且仅当 $X$ 是弱保形的 [1，§17.2]。这条不等式是全讲第二条主线：面积被 Dirichlet 积分从上方控制，差额恰好度量参数化的"非保形程度"；极小化 $D$ 的同时把参数化压向保形，极限处 $A = D$，面积的极小值就被 Dirichlet 积分的极小值捕获。

### 7.2 定理 17.2

**定理 17.2 (Morrey-Lichtenstein)** 设 $\Gamma \in C^{2}$ 是一条 Jordan 曲线，则 $C(\Gamma) \ne \varnothing$，并且 [1，§17.2，定理 17.2]：

$$
\inf\_{X \in C(\Gamma)} A(X) = \inf\_{X \in C(\Gamma)} D(X).
$$

把极小化面积泛函转化到极小化 Dirichlet 积分的好处是：保形变换群比微分同胚群小得多——小到只有三个实参数（见下一节）。原书把这个结论的证明留到本讲的最后，先用它推进存在性证明。

## 八、保形群与三点条件：商去 $G$

### 8.1 保形变换群只有三个实参数

一切保形变换构成一个群，它由三个实参数生成 [1，§17.2]：

$$
G = \left\lbrace g(w) = e^{i\phi} \frac{w + a}{1 + \bar a w} \Bigm| |a| < 1, \phi \in \mathbb{R}^{1} \right\rbrace.
$$

这是单位圆盘的 Möbius 自同构群：$a$ 是二维参数（把原点映到 $a$），$\phi$ 是一维旋转参数，共三个实参数。群虽小，麻烦犹在：当 $a = a\_{j} \to 1$ 时，$g\_{j}(w)$ 集中到单位圆周上的一点——保形变换可以把圆盘的绝大部分"挤"到边界上一个点附近。这表明对一切 $X \in C(\Gamma)$，轨道集 $\lbrace X \circ g \mid g \in G \rbrace$ 在 $H^{1}(D, \mathbb{R}^{n})$ 的弱拓扑下的闭包含有常值函数；常值函数不可能是 $\Gamma$ 的弱单调参数化，所以 $C(\Gamma)$ 不可能在 $H^{1}$ 中成为弱闭集 [1，§17.2]。即使把泛函换到了 Dirichlet 积分，仍然没能绕开 $C(\Gamma)$ 的弱闭性问题——$G$ 的非紧性以"能量集中到一点"的形式留了下来。

### 8.2 三点条件

消除保形群 $G$ 不变的影响的办法是在 $C(\Gamma)$ 上添加限制，以"商"去 $G$：在 $\Gamma$ 上任意取定定向的三点 $P\_{0}, P\_{1}, P\_{2}$，令 $C^{\ast}(\Gamma) = \lbrace X \in C(\Gamma) \mid X(e^{\frac{2k\pi}{3} i}) = P\_{k}, 0 \leqslant k \leqslant 2 \rbrace$ [1，§17.2]。三点条件恰好用掉 $G$ 的三个自由度：一个保形变换由它在三点的值唯一决定，固定了三点的像，就杀死了整个 $G$ 的作用。于是

$$
\inf\_{X \in C(\Gamma)} A(X) = \inf\_{X \in C(\Gamma)} D(X) = \inf\_{X \in C^{\ast}(\Gamma)} D(X),
$$

问题化为求 $\min \lbrace D(X), X \in C^{\ast}(\Gamma) \rbrace$ [1，§17.2]。第一个等号是定理 17.2，第二个等号是因为对任意 $X \in C(\Gamma)$，总能用 $g \in G$ 把它的三个边界点挪到 $P\_{0}, P\_{1}, P\_{2}$，而 $D$ 在保形变换下不变。

## 九、极小化函数的两个变分：调和方程与弱保形条件

### 9.1 变分 (1)：外变分给出调和方程

如果 $X$ 是极小化函数，那么它应满足两个变分条件 [1，§17.2]。其一是外变分：

$$
\left. \frac{d}{d\varepsilon} D(X + \varepsilon \varphi) \right|\_{\varepsilon=0} = 0.
$$

理由是：虽然 $C^{\ast}(\Gamma)$ 不是微分流形，但对一切 $X \in C^{\ast}(\Gamma)$ 与一切 $\varphi \in C\_{0}^{\infty}(D, \mathbb{R}^{n})$，有 $X + \varphi \in C^{\ast}(\Gamma)$——紧支集的扰动不改变边值与三点条件。由此推出 E-L 方程 $\Delta X = 0$ 于 $D$，即式 (17.1) 的第一个方程 [1，§17.2]。这是标准的：Dirichlet 积分的 Euler-Lagrange 方程就是 Laplace 方程。

### 9.2 变分 (2)：内变分给出弱保形条件

其二是内变分（定义域的变分）：

$$
\left. \frac{d}{d\varepsilon} D(X \circ g\_{\varepsilon}^{-1}, g\_{\varepsilon}(D)) \right|\_{\varepsilon=0} = 0,
$$

其中 $g\_{\varepsilon}: D \to g\_{\varepsilon}(D)$ 是微分同胚 [1，§17.2]。原书用反证法证明它：倘若该导数不为零，则必存在一个微分同胚 $\bar g\_{\varepsilon} \in C^{1}(\bar D, \mathbb{R}^{2})$，使得 $\bar X\_{\varepsilon} = X \circ \bar g\_{\varepsilon}$ 满足 $D(\bar X\_{\varepsilon}, \bar g\_{\varepsilon}(D)) < D(X)$；但 $\bar g\_{\varepsilon}(D)$ 是单连通的，由 Riemann 定理，存在保形映射 $h\_{\varepsilon}: D \to \bar g\_{\varepsilon}(D)$；令 $\tilde X\_{\varepsilon} = \bar X\_{\varepsilon} \circ h\_{\varepsilon}$，则 $\tilde X\_{\varepsilon} \in C(\Gamma)$，再由 Dirichlet 积分的保形不变性，$D(\tilde X\_{\varepsilon}) = D(\bar X\_{\varepsilon}, \bar g\_{\varepsilon}(D)) < D(X)$，与 $X$ 的极小性矛盾。论证的关键是 Riemann 映射定理把"任意微分同胚的改进"转化为"保形映射下的改进"，而保形映射不改变 $D$——于是任何内变分带来的下降都可以搬回 $C(\Gamma)$ 内，与极小性冲突。

由变分 (2)，再利用第八讲例 8.4 的类似推理，得出在 $D$ 上 $|X\_{x}|^{2} = |X\_{y}|^{2}$ 且 $X\_{x} \cdot X\_{y} = 0$，即式 (17.1) 的第二个方程 [1，§17.2]。

### 9.3 Noether 公式的计算

事实上，设 $\left.\frac{dg\_{\varepsilon}}{d\varepsilon}\right|\_{\varepsilon=0} = \tau$，$\tau = (\tau^{1}, \tau^{2})$。应用第八讲的 Noether 公式于 $L(p) = \frac{1}{2}(\sum\_{i=1}^{n} (p\_{1}^{i})^{2} + (p\_{2}^{i})^{2})$，有 $\int\_{D} \mathrm{div}(L\tau + L\_{p^{i}} \cdot \varphi^{i}) dxdy = 0$，其中 $\varphi^{i} = -(X\_{x}^{i}\tau^{1} + X\_{y}^{i}\tau^{2})$ [1，§17.2]。直接计算 Noether 流：

$$
L\tau + L\_{p^{i}} \cdot \varphi^{i} = \frac{1}{2}(|X\_{x}|^{2} + |X\_{y}|^{2})(\tau^{1}, \tau^{2}) - \sum\_{i=1}^{n} (X\_{x}^{i}\tau^{1} + X\_{y}^{i}\tau^{2})(X\_{x}^{i}, X\_{y}^{i}),
$$

$$
= \left(-\frac{1}{2}(|X\_{x}|^{2} - |X\_{y}|^{2})\tau^{1} - X\_{x} \cdot X\_{y} \tau^{2}, -X\_{x} \cdot X\_{y} \tau^{1} + \frac{1}{2}(|X\_{x}|^{2} - |X\_{y}|^{2})\tau^{2}\right),
$$

$$
\mathrm{div}(L\tau + L\_{p^{i}} \cdot \varphi^{i}) = \frac{1}{2}(|X\_{x}|^{2} - |X\_{y}|^{2})(\tau\_{y}^{2} - \tau\_{x}^{1}) - X\_{x} \cdot X\_{y} (\tau\_{y}^{1} + \tau\_{x}^{2}).
$$

散度的计算用到了 $\Delta X = 0$（变分 (1) 的结论）：含 $\tau^{1}$、$\tau^{2}$ 的系数在求散度时化为 $X\_{x} \cdot (X\_{xx} + X\_{yy})$ 一类的组合，由调和方程归零，只剩下含 $\tau$ 的导数的项。于是内变分的一阶变分为

$$
\left. \frac{d}{d\varepsilon} D(X \circ g\_{\varepsilon}^{-1}, g\_{\varepsilon}(D)) \right|\_{\varepsilon=0} = -\frac{1}{2} \int\_{D} \lbrack (|X\_{x}|^{2} - |X\_{y}|^{2})(\tau\_{x}^{1} - \tau\_{y}^{2}) + 2X\_{x} \cdot X\_{y} (\tau\_{y}^{1} + \tau\_{x}^{2}) \rbrack dxdy.
$$

因为 $\lambda = \tau\_{x}^{1} - \tau\_{y}^{2}$ 与 $\mu = \tau\_{y}^{1} + \tau\_{x}^{2}$ 可以是任意的（给定任意的 $\lambda, \mu$，总能局部解出 $\tau$：这是 Cauchy-Riemann 型方程组），所以 $|X\_{x}|^{2} - |X\_{y}|^{2} = X\_{x} \cdot X\_{y} = 0$，a.e. 于 $D$ [1，§17.2]。于是能量泛函的极小化函数是极小曲面方程的广义解。

### 9.4 推广到一般 Riemann 流形

当把 $\mathbb{R}^{n}$ 换成一般的 Riemann 流形 $(N^{n}, h)$ 时，$\Gamma$ 是嵌入在 $N$ 中的一条 Jordan 曲线，相应的方程变为 $\mathrm{trace}(\nabla dX) = 0$ 与 $h(X\_{x}, X\_{x}) - h(X\_{y}, X\_{y}) = h(X\_{x}, X\_{y}) = 0$ [1，§17.2]。作等距嵌入 $N \hookrightarrow \mathbb{R}^{N}$，还可以把方程变为 $\Delta X = A(X)(\nabla X, \nabla X)$ 与 $|X\_{x}|^{2} - |X\_{y}|^{2} = X\_{x} \cdot X\_{y} = 0$，其中 $A(X)(\cdot, \cdot)$ 是曲面 $X$ 的第二基本形式 [1，§17.2]。第一式是调和映射方程（带第二基本形式修正的 Laplace 方程），第二式仍是弱保形条件——几何背景换了，变分结构不变。

## 十、存在性的证明：Fourier 展开与 Hilbert 空间

### 10.1 历史与正则性

极小曲面 Plateau 问题解的存在性的证明是 Douglas（1931 年）、Rado（1933 年）、Courant（1945 年）、M. Struwe（1988 年）等等给出的；相应的正则性则是由 S. Hildebrandt（1969 年、1971 年）证明的：若 $\Gamma \in C^{2, \alpha}$，则 $X \in C^{2, \alpha}(\bar\Omega, \mathbb{R}^{N})$，$0 < \alpha < 1$ [1，§17.2]。

### 10.2 只需考虑边值

特别值得注意的是，为了极小化 $D(X)$，并不需要考虑整个函数 $X$，而只需要考虑它的边值 $\hat X$：从 E-L 方程知道，调和函数实现 Dirichlet 积分 $D(X)$ 的极小值，而调和函数又完全由它的边值决定 [1，§17.2]。把 $\hat X$ 用 Fourier 级数展开：

$$
\hat X(e^{i\theta}) = a\_{0} + \sum\_{k=1}^{\infty} (a\_{k} \cos k\theta + b\_{k} \sin k\theta), \tag{17.2}
$$

其中 $a\_{0} = \frac{1}{2\pi} \int\_{0}^{2\pi} \hat X(e^{i\theta}) d\theta$，$a\_{k} = \frac{1}{\pi} \int\_{0}^{2\pi} \hat X(e^{i\theta}) \cos k\theta d\theta$，$b\_{k} = \frac{1}{\pi} \int\_{0}^{2\pi} \hat X(e^{i\theta}) \sin k\theta d\theta$，$k = 1, 2, \cdots$，且 $\sum\_{k=1}^{\infty} k(|a\_{k}|^{2} + |b\_{k}|^{2}) < \infty$ [1，§17.2]。于是调和扩张为

$$
X(re^{i\theta}) = \frac{1}{2} a\_{0} + \sum\_{k=1}^{\infty} (a\_{k} \cos k\theta + b\_{k} \sin k\theta) r^{k}. \tag{17.3}
$$

此处要指出原书的一处系数疏漏（转写稿已加按语）：按式 (17.2) 的系数定义，$a\_{0}$ 已是边值的平均值，调和扩张在 $r = 1$ 处应回到 $\hat X$，故式 (17.3) 的常数项应为 $a\_{0}$ 而非 $\frac{1}{2}a\_{0}$；与此相关，书中 $D(X) = \pi \sum\_{k=1}^{\infty} k(|a\_{k}|^{2} + |b\_{k}|^{2})$ 的系数也有因子 2.00 之误——以 $X = x = r\cos\theta$ 验算，$a\_{1} = 1.00$，其余系数为零，直接积分得 $D(X) = \frac{1}{2}\int\_{D} 1 \, dxdy = \frac{\pi}{2} \approx 1.57$，而书中公式给出 $\pi \approx 3.14$；正确应为 $D(X) = \frac{\pi}{2}\sum\_{k=1}^{\infty} k(|a\_{k}|^{2} + |b\_{k}|^{2})$。这两处都不影响后文的论证：强制性只用到 $D$ 与范数的等价性，常数因子可以吸收。

### 10.3 Hilbert 空间与强制性

于是只需把 $D(X)$ 看成集合 $C^{\ast}(\Gamma) \subset \mathcal X = \lbrace \hat X = X|\_{\partial D} \mid D(X) < \infty \rbrace$ 上的泛函，并在空间 $\mathcal X$ 上定义范数 $\|\hat X\| = (\frac{1}{4} a\_{0}^{2} + \sum\_{k=1}^{\infty} k(|a\_{k}|^{2} + |b\_{k}|^{2}))^{1/2}$，使它成为一个 Hilbert 空间 [1，§17.2]。$D$ 显然是弱序列下半连续的；注意到 $\hat X$ 的值域落在 $\Gamma$ 上，这表明 $|a\_{0}|$ 是有界的，从而 $D(X)$ 是强制的。直接方法的三件套里，弱下半连续性与强制性已经齐备，"紧性"还是最需要关注的：如今 $\Gamma$ 是给定的，$\hat X$ 只是 $\Gamma$ 的一个参数化；对于一族极小化函数序列来说，它们的连续模量其实都是 $\Gamma$ 经过同胚变换后的连续模量——为了得到极小化函数序列的等度连续性，关键在于证明：对于能量有界的这样一族参数化，不能把区间集中到一个点去。这正是 Courant-Lebesgue 引理的任务。

## 十一、Courant-Lebesgue 引理与等度连续

### 11.1 引理 17.1：小圆弧上的能量控制振荡

![图 17.3](fig-17.3.png)

**图 17.3。** 单位圆盘 $D$，左边界上一点 $w$，以 $w$ 为圆心画有半径分别为 $\delta$、$\rho$、$\sqrt{\delta}$ 的三段同心圆弧，示意 Courant-Lebesgue 引理中圆弧的选取。

**引理 17.1 (Courant-Lebesgue)** 设 $X \in H^{1}(D, \mathbb{R}^{n})$，则对一切 $w \in \bar D$ 与一切 $\delta \in (0, 1)$，存在 $\rho \in \lbrack \delta, \sqrt{\delta} \rbrack$，使得 [1，§17.2，引理 17.1]：

$$
\int\_{C'\_{\rho}} |\partial\_{s} X|^{2} ds \leqslant 4\frac{D(X)}{\rho|\ln\delta|},
$$

其中 $\partial\_{s}$ 是切向导数，而 $C'\_{\rho}$ 是圆心在单位圆周上以 $\rho$ 为半径的圆弧。证明用 Fubini 定理：$2D(X) \geqslant \int\_{B\_{\sqrt{\delta}}(w) \setminus B\_{\delta}(w)} |\nabla X|^{2} dz \geqslant \int\_{\delta}^{\sqrt{\delta}} \int\_{C\_{\rho}} |\partial\_{s} X|^{2} ds d\rho$，再取 $\rho$ 方向的本性下确界，并用 $\int\_{\delta}^{\sqrt{\delta}} \frac{d\rho}{\rho} = \frac{1}{2}|\ln\delta|$ 即得结论 [1，§17.2]。引理的直观意思是：能量有限的映射，在某个中等尺度 $\rho$ 的圆弧上，切向能量的平均必定很小——能量不能在所有尺度上都集中；总有一个尺度"漏"出一个振荡很小的圆弧。因子 $|\ln\delta|$ 来自环形区域上 $\int d\rho / \rho$ 的对数发散：尺度越小，对数因子越大，控制越强。

### 11.2 引理 17.2：能量有界的参数化族等度连续

**引理 17.2** 对一切 $M > 0$，集合 $C\_{M} = \lbrace \hat X: \partial D \to \Gamma \mid \hat X = X|\_{\partial D}, X \in C^{\ast}(\Gamma), D(X) \leqslant M \rbrace$ 是等度连续的 [1，§17.2，引理 17.2]。证明分两步。先用 $\Gamma$ 是 Jordan 曲线的性质：对一切 $\varepsilon > 0$，存在 $d > 0$，使得 $|P - P'| < d$ 时 $\Gamma \setminus \lbrace P, P' \rbrace$ 中至少有一个分量的直径小于 $\varepsilon$——Jordan 曲线去掉两点至多分成两段，两点很近时至少有一段很短。第一步：取 $\delta > 0$ 使 $8\pi M / |\ln\delta| < d^{2}$；对 $X \in C\_{M}$ 与 $w \in \partial D$，取 $C\_{\rho} = \partial D \cap \partial B\_{\rho}(w)$，由 Courant-Lebesgue 引理，$|X(w\_{1}) - X(w\_{2})|^{2} \leqslant \lbrack \mathrm{diam} X(C\_{\rho}) \rbrack^{2} \leqslant (\int\_{C\_{\rho}} |\partial\_{s} X| ds)^{2} \leqslant L(C\_{\rho}) \int\_{C\_{\rho}} |\partial\_{s} X|^{2} ds \leqslant \frac{8\pi M}{|\ln\delta|}$，故 $\Gamma \setminus \lbrace X(w\_{1}), X(w\_{2}) \rbrace$ 中有一个分量直径小于 $\varepsilon$ [1，§17.2]。第二步：取 $\delta > 0$ 使每个 $z \in \partial D$ 至少与两个三点条件点 $e^{\frac{2k\pi}{3} i}$ 的距离不小于 $\sqrt{\delta}$；于是 $\partial D \setminus \lbrace w\_{1}, w\_{2} \rbrace$ 的两个分量 $C\_{1}, C\_{2}$ 中至少有一个至多含一个三点条件点，从而 $\mathrm{diam} \hat X(C\_{1}) < \varepsilon$；当 $|z - z'| < \delta$ 时可取 $w\_{0}, \rho$ 使 $z, z' \in C\_{1}$，于是 $|\hat X(z) - \hat X(z')| \leqslant \mathrm{diam} \hat X(C\_{1}) < \varepsilon$。三点条件在这里的作用是"定位"：没有它，$\Gamma$ 上被切下的小段可能绕着整条曲线走，无法断定是哪一段小；三点条件钉住了三个点，小段至多含其中一个，剩下的那段就被锁定为"小"的那段。

### 11.3 定理 17.3：$D$ 在 $C^{\ast}(\Gamma)$ 上达到极小值

**定理 17.3** 设 $\Gamma \in C^{2}$ 是一条 Jordan 曲线，则存在 $X\_{0} \in C^{\ast}(\Gamma)$，使得 $D(X\_{0}) = \inf\_{X \in C^{\ast}(\Gamma)} D(X)$ [1，§17.2，定理 17.3]。证明是直接方法在边界函数空间上的实现：$D$ 弱序列下半连续、强制，只剩 $C^{\ast}(\Gamma)$ 的弱闭性。设 $\lbrace \hat X\_{j} \rbrace$ 弱收敛到 $\hat X\_{0}$，则模有界；由引理 17.2，序列等度连续；又因 $\hat X$ 的值域在 $\Gamma$ 上，函数族一致有界，从而有子列一致收敛到一个连续函数；极限 $\hat X\_{0}: \partial D \to \Gamma$ 连续、弱单调且满足三点条件，即 $X\_{0} \in C^{\ast}(\Gamma)$。因此极小曲面 Plateau 问题的解在 $C(\Gamma)$ 上存在；由 Weyl 定理，这解在 $D$ 内是 $C^{\infty}$ 的；至于在 $\bar D$ 上的正则性则已超出本讲义范围 [1，§17.2]。

## 十二、定理 17.2 的证明：引理 17.3–17.5 的闭环

### 12.1 还差什么：把面积的不变性推广到弱闭包

现在回过来证明定理 17.2，即 $A(X)$ 与 $D(X)$ 有共同的下确界。已经知道 $A(X) \leqslant D(X)$，而且取等号当且仅当 $X$ 是弱保形的 [1，§17.2]。只差一个方向：$\inf D(X) \leqslant \inf A(X)$。思路是：任给 $X \in C(\Gamma)$，找一个重参数化使它几乎保形，从而 $D$ 几乎等于 $A$。困难在于重参数化 $g\_{0}$ 只是弱极限，未必是微分同胚——面积的微分同胚不变性 $A(X\_{\varepsilon}) = A(X\_{\varepsilon} \circ g)$ 只对微分同胚 $g$ 已知，需要推广到弱闭包 $\bar S$ 上去。

### 12.2 引理 17.3：抬高一维，换取弱保形重参数化

**引理 17.3** 设 $\Gamma \in C^{2}$ 是一条 Jordan 曲线，而且 $X \in C(\Gamma) \cap C^{2}(\bar D, \mathbb{R}^{n})$，则对一切 $\varepsilon > 0$，存在 $g \in H^{1} \cap C(\bar D, \mathbb{R}^{2})$，$g: \bar D \to \bar D$ 是满射，并且 $g: \partial D \to \partial D$ 单调，使得 $X\_{\varepsilon} \circ g$ 是弱保形的，其中 $X\_{\varepsilon}(x, y) = (X(x, y), \varepsilon x, \varepsilon y) \in C^{2}(\bar D, \mathbb{R}^{n+2})$ [1，§17.2，引理 17.3]。证明是把定理 17.3 的论证搬到重参数化群上来：令 $S = \lbrace g \in C^{1}(\bar D, \mathbb{R}^{2}) \mid g: \bar D \to \bar D \text{ 是微分同胚}, g(e^{\frac{2k\pi}{3} i}) = e^{\frac{2k\pi}{3} i}, 1 \leqslant k \leqslant 3 \rbrace$，$\bar S$ 为 $S$ 在 $H^{1}(D, \mathbb{R}^{2})$ 中的弱闭包；再令 $E(g) = D(X\_{\varepsilon} \circ g) = \frac{1}{2} \int\_{D} |(\nabla X\_{\varepsilon}) \circ g \cdot \nabla g|^{2} dxdy$。由于 $E(g) \geqslant \varepsilon^{2} D(g)$（原书写作 $\varepsilon D(g)$，系数当为 $\varepsilon^{2}$ 之误：抬高的两个分量 $(\varepsilon x, \varepsilon y)$ 对 $D$ 的贡献恰为 $\varepsilon^{2} D(g)$；$\varepsilon^{2} > 0$ 仍给出强制性，结论不受影响）——$E$ 是 $\bar S$ 上弱序列下半连续、强制的泛函；按定理 17.3 的证明，$E$ 在 $\bar S$ 上有极小点 $g\_{0}$，再利用变分 (2) 导出 $X\_{\varepsilon} \circ g\_{0}$ 是弱保形的 [1，§17.2]。抬高维数的用意是给 $E(g)$ 一个关于 $g$ 本身的强制项：没有 $(\varepsilon x, \varepsilon y)$ 这一项，$E(g) = D(X \circ g)$ 对 $g$ 的控制可能退化，极小点未必存在。由此已经可得 $A(X\_{\varepsilon} \circ g\_{0}) = D(X\_{\varepsilon} \circ g\_{0})$。

### 12.3 引理 17.4：弱闭包里的映射仍是满射与弱单调

**引理 17.4** $\bar S \subset C(\bar D, \bar D) \cap C(\partial D, \partial D)$；对一切 $g \in \bar S$，$g: \bar D \to \bar D$ 是满射，并且在 $\partial D$ 上是弱单调的，还满足三点条件 [1，§17.2，引理 17.4]。证明分三步：边界点用 Courant-Lebesgue 引理（或直接用引理 17.2 于 $\Gamma = \partial D$）得一致小振荡；内点用 $g \in S$ 是微分同胚、把小圆盘映到由 $g(C\_{\rho})$ 包围的小圆域内，把边界的振荡控制搬到内点；于是 $S$ 的 $H^{1}$ 有界子集是等度连续的；对 $g \in \bar S$ 取 $g\_{j} \in S$ 弱收敛到 $g$，按 Arzela-Ascoli 定理一致收敛，从而 $g$ 连续、满射且满足三点条件。引理 17.4 的实质是：弱极限没有丢掉微分同胚的定性性质——满射性与边界单调性在一致收敛下保持。

### 12.4 引理 17.5：面积不变性过弱极限

**引理 17.5** 设 $\Gamma \in C^{2}$ 是一条 Jordan 曲线，而且对一切 $g \in \bar S$ 与一切 $X \in C^{\ast}(\Gamma) \cap C^{2}(\bar D, \mathbb{R}^{n})$，有 $X \circ g \in C^{\ast}(\Gamma)$，以及 $A(X \circ g) = A(X)$ [1，§17.2，引理 17.5]。证明分三步。第一步：固定 $h \in \bar S$，考察积分 $\int\_{D} |X\_{u} \times X\_{v}|\_{w=(h(z))} \det(\nabla g(z)) dz$；利用 $\det(\nabla g) = \partial\_{x}(g\_{1} \partial\_{y} g\_{2}) - \partial\_{y}(g\_{1} \partial\_{x} g\_{2})$ 作分部积分，面积分化为 $G\_{h}, H\_{h} \in L^{2}(D)$ 的积分加边界线积分，其中 $\psi'(\theta) = g\_{1} \partial\_{\theta} g\_{2} - g\_{2} \partial\_{\theta} g\_{1}$，$G\_{h} = |X\_{u} \times X\_{v}|\_{u} \partial\_{x} h\_{1} + |X\_{u} \times X\_{v}|\_{v} \partial\_{x} h\_{2}$，$H\_{h} = |X\_{u} \times X\_{v}|\_{u} \partial\_{y} h\_{1} + |X\_{u} \times X\_{v}|\_{v} \partial\_{y} h\_{2}$ [1，§17.2]。因为 $G\_{h}, H\_{h} \in L^{2}(D)$，面积分可连续扩张到 $g \in \bar S$；边界线积分中 $g\_{1}^{2} + g\_{2}^{2} = 1$，故 $\psi(\theta) = \arctan \frac{g\_{2}(e^{i\theta})}{g\_{1}(e^{i\theta})}$ 单调，$\psi'(\theta)$ 几乎处处存在，且 $\int\_{\partial D} |\psi'(\theta)| d\theta = 2\pi$，可见 $\psi \in W^{1,1}(\partial D)$，线积分也可连续扩张到 $g \in \bar S$。第二步：若 $g\_{j} \in S$ 弱收敛到 $g$，则 $\int\_{D} \left| |X\_{u} \times X\_{v}|\_{w=(g\_{j}(z))} - |X\_{u} \times X\_{v}|\_{w=(g(z))} \right| \det(\nabla g\_{j}) dxdy \to 0$——一方面引理 17.4 给出一致收敛，另一方面 $\int\_{D} |\det(\nabla g\_{j})| dxdy \leqslant \int\_{D} |\nabla g\_{j}|^{2} dxdy \leqslant M$。第三步：由 $A(X \circ g) = A(X)$ 对一切 $g \in S$ 成立，推出对一切 $g \in \bar S$ 成立 [1，§17.2]。分部积分把行列式写成散度形式是全证明的技术核心：$\det(\nabla g)$ 本身在弱收敛下不连续，但写成散度后只剩 $g$ 的一阶导数与 $L^{2}$ 系数的配对，弱收敛就够用了。

### 12.5 收尾

**定理 17.2 的证明** 对于有可微性假设的 Jordan 曲线 $\Gamma$，用它作为边值求解调和方程，就得到 $C(\Gamma) \ne \varnothing$。从前面的分析，只要证明 $\inf D(X) \leqslant \inf A(X)$ 就够了。联合引理 17.3 与引理 17.5，对于 $X \in C^{\ast}(\Gamma) \cap C^{2}(\bar D, \mathbb{R}^{n})$，存在 $g \in \bar S$，使得 $A(X\_{\varepsilon}) = A(X\_{\varepsilon} \circ g) = D(X\_{\varepsilon} \circ g)$ [1，§17.2]。又 $D(X \circ g) \leqslant D(X\_{\varepsilon} \circ g)$（抬高分量只增加 Dirichlet 积分），以及 $\lim\_{\varepsilon \to 0} A(X\_{\varepsilon}) = A(X)$，于是 $\inf\_{X \in C(\Gamma)} D(X) \leqslant \inf\_{X \in C(\Gamma) \cap C^{2}(\bar D, \mathbb{R}^{n})} A(X)$；又因假定了 $\Gamma \in C^{2}$，所以 $C^{2}(\bar D, \mathbb{R}^{n}) \cap C(\Gamma)$ 在 $C(\Gamma)$ 中是稠密的，定理证完 [1，§17.2]。至此，Plateau 问题的存在性证明闭环：定理 17.3 给出 Dirichlet 积分的极小元，定理 17.2 说它的面积等于面积的下确界，第九节的两个变分说这个极小元满足极小曲面方程 (17.1)。

## 十三、两本书中的对应物

### 13.1 Øksendal：二次能量、HJB 与测度变换

**能量泛函与 Itô 等距。** 能量泛函 $E(\gamma) = \frac{1}{2}\int\_{0}^{1} \|\dot{\gamma}\|^{2} dt$ 是关于速度的二次型；随机一侧的对应物是 Itô 等距 $E \lbrack (\int\_{0}^{T} X dB)^{2} \rbrack = E \int\_{0}^{T} X^{2} dt$ [2，§3.1]——随机积分的 $L^{2}$ 范数等于被积函数的 $L^{2}$ 能量。同一个二次结构在两边扮演同一个角色：确定性一侧，能量的二次型给出弱下半连续性与强制性；随机一侧，Itô 等距给出随机积分的等距同构与 $L^{2}$ 估计。本讲 §17.1 的 Hölder 估计 $\|u(t\_{1}) - u(t\_{2})\| \leqslant (2E(u))^{1/2}|t\_{1} - t\_{2}|^{1/2}$ 与 Itô 积分的矩估计是同一类"能量控制连续模量"的论证。

**测地线方程与 HJB 方程。** 测地线方程是能量泛函的 Euler-Lagrange 方程；随机控制里，值函数满足 Hamilton-Jacobi-Bellman 方程，最优控制由验证定理从值函数恢复 [2，§11.2，定理 11.2.1、定理 11.2.2]。两边的逻辑同构："泛函的极小元满足一个 PDE（E-L 方程或 HJB 方程），再由 PDE 解出最优轨迹（测地线或最优控制）"。§17.1 的"先求能量极小元、再认出它是测地线"与 §11.2 的"先定义值函数为下确界、再用验证定理确认最优控制"走的是同一条路线。

**重参数化不变性与 Girsanov 定理（类比，非定理对应）。** 本讲反复出现的主题是"泛函对重参数化不变，但重参数化群太大、没有紧性，于是换一个破坏不变性的泛函"。随机一侧有一个结构上的类比：Girsanov 定理说，改变扩散过程的漂移相当于在路径空间上换一个等价概率测度 [2，§8.6]——测度变换也是一种"重参数化"，它改变过程的描述而不改变路径集合本身。此处要诚实标注：这只是结构类比，不是 [2] 书中的定理对应；Øksendal 的书不讲 Riemann 几何，书中没有测地线与极小曲面的内容。

### 13.2 Nualart：Malliavin-Sobolev 空间、随机流与分部积分

**Dirichlet 积分是 Malliavin-Sobolev 范数的原型。** Nualart 的 Malliavin-Sobolev 空间 $D^{1, p}$ 是光滑泛函在范数 $\|F\|\_{1, p}^{p} = E \lbrack |F|^{p} \rbrack + E \lbrack \|DF\|\_{H}^{p} \rbrack$ 下的闭包 [3，§1.2]。其中 $E \lbrack \|DF\|\_{H}^{2} \rbrack$ 一项正是 Wiener 空间上的 Dirichlet 积分：本讲的 $D(X) = \frac{1}{2}\int\_{D} |\nabla X|^{2}$ 是它的有限维原型。第十一讲用凸性证弱下半连续性，本讲用 Dirichlet 积分的二次型证弱下半连续性，Nualart 用同一机制证 $D$ 算子的闭性与 $D^{1, p}$ 的 Banach 空间性质——凸二次型在三处扮演同一个角色。

**分部积分：Noether 计算的随机版本。** §17.2 的 Noether 计算本质上是一次分部积分：把 $\det(\nabla g)$ 写成散度形式，再把导数从 $g$ 搬到系数上。Malliavin 分析的核心工具正是分部积分公式 $E \lbrack \langle DF, u \rangle \rbrack = E \lbrack F \delta(u) \rbrack$，以及由 Malliavin 矩阵 $\gamma\_{F}$ 的可逆性得到的密度存在判据 [3，§2.1]。两边的分部积分做的是同一件事：把对"变化方向"的导数转化为对"权重"的配对。引理 17.5 第一步把 $\det(\nabla g)$ 写成散度、从而在弱极限下保持连续的技巧，与 Malliavin 积分的弱连续性论证在精神上一致。

**Jacobi 场与随机流的导数。** 第三讲的 Jacobi 场是测地线变分的线性化方程的解；随机一侧的对应物是 SDE 的解关于初值的 Jacobi 矩阵 $Y(t) = \partial X(t, x\_{0}) / \partial x\_{0}$，它满足以 $\nabla A$、$\nabla B$ 为系数的线性 SDE，Malliavin 导数与它由分解式 $D\_{s} X\_{t} = Y(t) \, Y(s)^{-1} A(X\_{s})$ 联系起来 [3，§2.3.1，式 (2.56)、(2.57)]。测地线的变分（Jacobi 方程）与随机流的变分（$Y(t)$ 的线性 SDE）是同一"沿轨迹线性化"的操作在确定性与随机两侧的实现。本系列 M2 里程碑的 Malliavin 权重法正是这条线的终点：先对最优轨迹求导（经典一侧用 Jacobi 场与 Noether 流，随机一侧用 $D$ 与 $Y$），再由分部积分把导数变成可计算的权重。

**前瞻性衔接（明说）。** 本系列 M4 里程碑要做的大偏差极端风险指标，其速率函数是累积量生成函数的 Fenchel 共轭；第十四讲的共轭函数是它的有限维原型。此处同样要诚实标注：Nualart 的书不以大偏差为主题，这条对照是本系列 M4 的前瞻性衔接，不是 [3] 书中的内容。

## 十四、小结与自测习题

**小结。**（1）§17.1：测地线定义为加速度为零的曲线，速度向量场平行，速率恒定；局部坐标下测地线方程是带 Christoffel 符号的二阶方程组。（2）弧长泛函 $L$ 参数不变、能量泛函 $E$ 不参数不变；Schwarz 不等式 $L^{2} \leqslant 2E$，取等号当且仅当常速率；规范弧长参数化使 $L^{2} = 2E$，求最短曲线等价于求能量最小。（3）能量泛函的 E-L 方程经五步等价变形化为测地线方程；紧 Riemann 流形上两点间存在最短测地线（定理 17.1），证明用 Nash 嵌入把问题拉回欧氏空间，再用直接方法；注 17.1 点破方法论：对称群太大时换一个破坏对称性的泛函。（4）§17.2：极小曲面在等温坐标下满足调和方程加弱保形条件（式 (17.1)），例 17.1 是悬链旋转面。（5）Plateau 问题求张在 Jordan 曲线 $\Gamma$ 上的最小面积曲面；面积泛函 $A$ 微分同胚不变，微分同胚群太大无紧性，转向 Dirichlet 积分 $D$；$A \leqslant D$，取等号当且仅当弱保形；Morrey-Lichtenstein 定理（定理 17.2）说两者下确界相等。（6）保形群 $G$ 由三个实参数生成；三点条件商去 $G$，化为在 $C^{\ast}(\Gamma)$ 上求 $D$ 的极小值。（7）极小化函数的两个变分：外变分给出 $\Delta X = 0$，内变分经反证法与 Riemann 映射定理、再经 Noether 公式计算给出弱保形条件；推广到一般 Riemann 流形时调和方程带上第二基本形式修正。（8）存在性证明：调和函数由边值决定，Fourier 展开把问题化为边值空间上的 Hilbert 空间问题；Courant-Lebesgue 引理（引理 17.1）给出小圆弧上的能量控制，推出能量有界参数化族的等度连续性（引理 17.2），定理 17.3 给出 $D$ 的极小元；引理 17.3 用抬高维数换取弱保形重参数化，引理 17.4 说弱闭包里的映射仍满射弱单调，引理 17.5 用散度形式的分部积分把面积不变性推广到弱闭包，三者合拢证明定理 17.2。（9）随机对应：Itô 等距是能量二次型的随机版本（[2]，§3.1），HJB 验证定理与"泛函极小元满足 PDE"同构（[2]，§11.2），$D^{1, p}$ 范数中的 $E \lbrack \|DF\|^{2} \rbrack$ 是 Dirichlet 积分的 Wiener 空间版本（[3]，§1.2），随机流的 Jacobi 矩阵是 Jacobi 场的随机版本（[3]，§2.3.1）。

**第十五至十七讲收束。** 三讲走完，"临界点理论与几何变分"阶段合龙：第十五讲给出山路引理——极小极大方法找鞍点型临界点；[第十六讲](2026-12-03-DrX-variational-lecture-16.html)把临界点方法用于周期解、异宿轨与同宿轨；第十七讲把同一套直接方法搬到几何上：测地线与极小曲面。三讲的逻辑链是：方法、应用、几何。本讲之后，系列进入第三阶段——最优控制与随机控制（第十八至二十讲，12 月 10 日）：HJB 方程、验证定理与随机最大值原理将把本讲的变分语言正式接到随机控制上，为 M5 的约束最优组合求解器提供理论支撑。

**关于习题的说明。** 原书第十七讲未附习题（讲次以定理 17.2 的证明收尾），以下习题均为自编。

**习题 1（自编：球面上的测地线）** 设 $M = S^{2}$ 为单位球面，取球极坐标 $(\theta, \phi)$，度量为 $ds^{2} = d\theta^{2} + \sin^{2}\theta \, d\phi^{2}$。写出 Christoffel 符号 $\Gamma\_{\phi\phi}^{\theta}$ 与 $\Gamma\_{\theta\phi}^{\phi}$，验证大圆 $\theta = \pi / 2.00$（赤道）满足测地线方程，并说明任意大圆都是测地线。

**习题 2（自编：平面情形）** 设 $M = \mathbb{R}^{2}$，$g\_{ij} = \delta\_{ij}$。写出测地线方程，解出全部测地线，并验证它们以常速率行进。由此说明：欧氏空间中"最短曲线是直线"正是定理 17.1 的特例。

**习题 3（自编：Schwarz 不等式的取等条件）** 设 $\gamma \in H^{1}(\lbrack 0, 1 \rbrack, M)$。证明 $L(\gamma)^{2} = 2E(\gamma)$ 当且仅当 $\|\dot{\gamma}(t)\|$ 为常数。再说明：若 $\gamma$ 是 $E$ 在 $\Gamma$ 上的极小元，则它自动取到等号，从而也是 $L$ 的极小元。

**习题 4（自编：验证悬链面）** 对例 17.1 的悬链旋转面 $X(u, v) = (\mathrm{ch}\, u \sin v, \mathrm{ch}\, u \cos v, u)$，直接计算 $\Delta X^{i}$（$i = 1, 2, 3$）与 $|X\_{u}|^{2} - |X\_{v}|^{2}$、$X\_{u} \cdot X\_{v}$，验证它满足式 (17.1)。再验证参数变换 $(u, v) \mapsto (u, v + c)$ 是保形变换。

**习题 5（自编：圆盘上的恒同映射）** 设 $\Gamma$ 为单位圆周，$X = \mathrm{id}: \bar D \to \bar D \subset \mathbb{R}^{2}$。计算 $A(X)$ 与 $D(X)$，验证 $A(X) = D(X)$，并说明 $X$ 是弱保形的。再说明为什么恒同映射是 Dirichlet 积分在 $C(\Gamma)$ 上的极小元（提示：调和函数的 Dirichlet 极小性）。

**习题 6（自编：Courant-Lebesgue 引理的应用）** 设 $X \in H^{1}(D, \mathbb{R}^{n})$，$D(X) \leqslant M = 10.00$。取 $\delta = e^{-20.00} \approx 0.00$，用引理 17.1 估计：存在 $\rho \in \lbrack \delta, \sqrt{\delta} \rbrack$，使 $\int\_{C'\_{\rho}} |\partial\_{s} X|^{2} ds$ 不超过多少？并由此估计 $X(C'\_{\rho})$ 的直径上界（提示：先用 Cauchy-Schwarz 不等式，再用弧长 $L(C'\_{\rho}) \leqslant 2\pi\rho$）。

**习题 7（自编：Dirichlet 积分与 Malliavin-Sobolev 范数）** 写出 Nualart 的 $D^{1, 2}$ 范数 $\|F\|\_{1, 2}^{2} = E \lbrack |F|^{2} \rbrack + E \lbrack \|DF\|\_{H}^{2} \rbrack$，逐项对照本讲的 $D(X) = \frac{1}{2}\int\_{D} |\nabla X|^{2} dx \wedge dy$，说明哪一项对应"函数本身"、哪一项对应"Dirichlet 积分"，并解释为什么 $D^{1, 2}$ 的定义与本讲第十节的 Hilbert 空间 $\mathcal X$ 用的是同一构造（闭包与范数等价）。

**习题 8（自编：思考题——信息几何中的测地线）** 在统计流形上，Fisher 信息矩阵定义一个 Riemann 度量，其测地线给出概率分布族之间的"最短路径"，自然梯度法沿测地线方向更新参数。请用本讲 §17.1 的语言（能量泛函、E-L 方程、常速率）描述"沿 Fisher 测地线做自然梯度下降"是什么意思，并诚实指出：本题只是概念联系，不要求证明任何金融结论；波动率曲面不是极小曲面，本讲不提供把波动率曲面断言为极小曲面的定理。

**参考答案要点。**
1. $\Gamma\_{\phi\phi}^{\theta} = -\sin\theta\cos\theta$，$\Gamma\_{\theta\phi}^{\phi} = \Gamma\_{\phi\theta}^{\phi} = \cot\theta$，其余为零。赤道 $\theta = \pi / 2.00$，$\phi = t$：$\ddot{\theta} + \Gamma\_{\phi\phi}^{\theta}\dot{\phi}^{2} = 0 + (-\sin\theta\cos\theta) \cdot 1.00 = 0$（因 $\cos\theta = 0.00$），$\ddot{\phi} + 2\Gamma\_{\theta\phi}^{\phi}\dot{\theta}\dot{\phi} = 0$。任意大圆可由旋转化为赤道，旋转是球面的等距同构，保持测地线方程。
2. $g\_{ij} = \delta\_{ij}$ 时全部 Christoffel 符号为零，测地线方程为 $\ddot{u}^{k} = 0$，解为 $u(t) = at + b$，即直线；速率 $\|\dot{u}\| = |a|$ 为常数。定理 17.1 在 $M = \mathbb{R}^{2}$ 上说两点间最短曲线是直线段，与初等几何一致。
3. Schwarz 不等式 $\int\_{0}^{1} \|\dot{\gamma}\| dt \leqslant (\int\_{0}^{1} 1^{2} dt)^{1/2} (\int\_{0}^{1} \|\dot{\gamma}\|^{2} dt)^{1/2}$，取等号当且仅当 $\|\dot{\gamma}(t)\|$ 与常数函数线性相关，即为常数。若 $\gamma$ 极小化 $E$，则由 §17.1 第三节它满足测地线方程，从而速率恒定，取到等号；于是 $L(\gamma) = \sqrt{2E(\gamma)} = \inf \sqrt{2E} = \inf L$，$\gamma$ 也是 $L$ 的极小元。
4. $X\_{u} = (\mathrm{sh}\, u \sin v, \mathrm{sh}\, u \cos v, 1)$，$X\_{v} = (\mathrm{ch}\, u \cos v, -\mathrm{ch}\, u \sin v, 0)$；$\Delta X^{1} = X\_{uu}^{1} + X\_{vv}^{1} = \mathrm{ch}\, u \sin v - \mathrm{ch}\, u \sin v = 0$，同理 $\Delta X^{2} = 0$，$\Delta X^{3} = 0$；$|X\_{u}|^{2} = \mathrm{sh}^{2} u + 1.00 = \mathrm{ch}^{2} u = |X\_{v}|^{2}$，$X\_{u} \cdot X\_{v} = 0$。故满足式 (17.1)。平移 $v \mapsto v + c$ 保持 $|X\_{u}|$、$|X\_{v}|$ 与正交性，是保形变换。
5. $X\_{x} = (1.00, 0.00)$，$X\_{y} = (0.00, 1.00)$，$|X\_{x} \wedge X\_{y}| = 1.00$，$A(X) = \pi \approx 3.14$；$|\nabla X|^{2} = 2.00$，$D(X) = \frac{1}{2} \cdot 2.00 \cdot \pi = \pi \approx 3.14$，故 $A(X) = D(X)$；$|X\_{x}|^{2} = |X\_{y}|^{2} = 1.00$，$X\_{x} \cdot X\_{y} = 0.00$，弱保形。恒同映射调和，Dirichlet 积分的极小性（第十讲）：同边值的映射中调和映射使 $D$ 最小。
6. $\int\_{C'\_{\rho}} |\partial\_{s} X|^{2} ds \leqslant 4D(X) / (\rho|\ln\delta|) \leqslant 40.00 / (\rho \cdot 20.00) = 2.00 / \rho$。$X(C'\_{\rho})$ 的直径 $\leqslant \int\_{C'\_{\rho}} |\partial\_{s} X| ds \leqslant (L(C'\_{\rho}) \cdot 2.00 / \rho)^{1/2} \leqslant (2\pi\rho \cdot 2.00 / \rho)^{1/2} = \sqrt{4\pi} \approx 3.54$。注：此估计与 $\rho$ 无关，体现了对数因子的作用——$\delta$ 越小，$|\ln\delta|$ 越大，控制越强；本题 $\delta = e^{-20.00}$ 时 $|\ln\delta| = 20.00$。
7. $E \lbrack |F|^{2} \rbrack$ 对应"函数本身"的 $L^{2}$ 部分（本讲边值空间范数中的 $\frac{1}{4}a\_{0}^{2}$ 一项是它的有限维影子）；$E \lbrack \|DF\|\_{H}^{2} \rbrack$ 对应 Dirichlet 积分 $D(X) = \frac{1}{2}\int\_{D} |\nabla X|^{2}$，其中 $DF$ 是 Malliavin 导数（Wiener 空间上的梯度），$\|\cdot\|\_{H}$ 是 Cameron-Martin 空间的范数。同一构造：两者都是"光滑对象在（函数值加导数）的范数下的闭包"，$D^{1, 2}$ 是 $D^{1, 2}$ 范数下的闭包，$\mathcal X$ 是 $\|\hat X\|$ 范数下的 Hilbert 空间；弱下半连续性与强制性在两边由同一凸二次型机制保证。
8. 开放思考题，答对要点即可：Fisher 度量 $g\_{ij}(\theta) = E\_{\theta} \lbrack \partial\_{i} \log p \cdot \partial\_{j} \log p \rbrack$ 使参数空间成为 Riemann 流形；自然梯度 $\tilde{\nabla} = g^{-1}\nabla$ 是该度量下的梯度；沿测地线下降即以常速率沿能量泛函的负梯度流运动，离散化后每步是最速下降方向在 Fisher 度量下的实现。必须同时写明诚实限定：信息几何的测地线是统计流形上的概念，与本讲的测地线共享变分语言，但波动率曲面 $(K, T) \mapsto \sigma(K, T)$ 满足的是无套利形状约束（日历价差与蝶式价差不等式），没有任何定理说它是极小曲面；把"曲面"与"极小曲面"混为一谈是概念错误。

**收束。** 本讲之后，系列进入第三阶段——最优控制与随机控制（第十八至二十讲，12 月 10 日）。第十八讲将讲授 Hamilton-Jacobi-Bellman 方程的变分来源，第十九讲讲授随机最大值原理，第二十讲讲授动态规划与粘性解；三讲合起来把本讲的"泛函极小元满足 PDE"的确定性图景推广到随机控制，为 M5 的约束最优组合求解器提供理论支撑。关于测地线、极小曲面与金融几何的联系，最后诚实交代一句：本讲提供的只是变分语言——Fisher 信息度量下的测地线与自然梯度是真实存在的对应（信息几何），但波动率曲面与极小曲面之间没有任何定理级的联系；波动率曲面满足的是无套利约束，不是平均曲率为零的方程。借用几何直觉可以，但不要把比喻当成结论。

## 参考文献

[1] 张恭庆. 变分学讲义. 北京: 高等教育出版社, 2011. ISBN 978-7-04-031958-3.（第十七讲，pp. 251–266）

[2] Øksendal, B. Stochastic Differential Equations: An Introduction with Applications. 5th edition. Berlin: Springer, 1998.（§3.1、§8.6、第 10 章、§11.2）

[3] Nualart, D. The Malliavin Calculus and Related Topics. 2nd edition. Berlin: Springer, 2006.（§1.2、§2.1、§2.3.1）
