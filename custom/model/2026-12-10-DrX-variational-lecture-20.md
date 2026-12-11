# DrX-张恭庆《变分学讲义》第二十讲：有界变差函数与图像恢复

**DrX Quantitative Research** · 2026年12月10日

[第十九讲](2026-12-10-DrX-variational-lecture-19.html)

[第十九讲](2026-12-10-DrX-variational-lecture-19.html)把最优控制的变分语言接到随机控制上。本讲是全书的收官：前面十九讲的变分问题，解大都落在某个 Sobolev 空间里——第十一讲建立的弱下半连续性与存在性、第十四讲的对偶方法、第十五讲的山路定理、第十七讲的 Plateau 问题，处处都以 $W^{1, p}$ 或 $H^{1}$ 为工作空间。但在一些现代应用问题中，图像恢复与相变是最典型的两例，变分问题的解可以是不连续的，而且这种不连续性表现为有明显断裂的可求长曲线（高维情形则是可度量的曲面）。这样的解不在相关的 Sobolev 空间中，于是人们转向在有界变差函数空间中求解 [1，§20.1]。本讲按张恭庆《变分学讲义》第二十讲（[1]，pp. 295–310）逐节展开：§20.1 回顾一元有界变差函数，§20.2 推广到多元，§20.3 讲松弛函数，§20.4 落到图像恢复与 Rudin–Osher–Fatemi 模型。最后一节是两本英文书的对应物：Øksendal 的 Itô 公式与最优停时，Nualart 的 Skorohod 积分与分部积分公式。

本讲与第十七讲有一条直接的历史脐带：从 20 世纪中期开始，De Giorgi、Reifenberg、Federer、Fleming 和 Almgren 等人在研究极小曲面的 Plateau 问题时，就采用测度论的方法；有界变差函数与测度有天然的联系，与此相关的理论框架已经系统地发展成为几何测度论 [1，§20.1]。第十七讲用 Dirichlet 积分与保形群解决了光滑曲面的 Plateau 问题；本讲则说，当解本身允许断裂时，几何测度论的语言——BV 函数、Radon 测度、Hausdorff 测度——才是合适的语言。两讲合起来，恰好是 Plateau 问题从"光滑解"到"允许间断的解"的完整跨度。

原书第二十讲的内容止于 p. 309，p. 310 为空白页；本讲的节次、定义与定理编号均以原书为准。凡原书疑似排版错误处，正文相应位置以"按"加注说明。

## 一、一元有界变差函数回顾

### 1.1 定义 20.1：全变差

**定义 20.1** 函数 $u: J = (a, b) \to \mathbb{R}^{1}$ 称为是有界变差的（bounded variation），简作 BV，如果存在 $M > 0.00$，使得对于 $J$ 的任意一个分划 $\pi: a < t\_{1} < \cdots < t\_{n+1} < b$，都有 [1，§20.1]

$$
S\_{\pi}(u) = \sum\_{i=1}^{n} |u(t\_{i+1}) - u(t\_{i})| \leqslant M.
$$

我们把

$$
V\_{a}^{b}(u) = \sup\_{\pi} S\_{\pi}(u)
$$

称为 $u$ 的全变差（total variation）。

全变差的直观意思是：把区间切成任意多段，把函数在每一段两端点的值之差的绝对值加起来，再对一切切法取上确界。分划越细，和式越大（三角不等式保证加细只增不减），上确界度量的就是函数在整个区间上"上下波动的总量"。一个函数可以处处有定义却波动总量无限——例如 $u(x) = x \sin(1.00 / x)$ 在 $(0.00, 1.00)$ 上当 $x \to 0.00$ 时振荡无限次，全变差就是无限大；它不是 BV 函数。

$J$ 上全体 BV 函数组成的集合记作 $\mathrm{BV}(J)$，它是一个线性空间 [1，§20.1]。

### 1.2 四条简单性质

下列简单性质都是直接可以推出来的 [1，§20.1]：

（1）$J$ 上的有界单调函数是 BV 函数。单调函数的和式可以望远镜求和：$S\_{\pi}(u) = |u(t\_{n+1}) - u(t\_{1})| \leqslant 2.00 \|u\|\_{\infty}$，与分划无关。

（2）$\mathrm{Lip}(J, \mathbb{R}^{1}) \subset \mathrm{BV}(J)$。Lipschitz 函数在每一段上的增量被常数乘以段长控制，全部加起来不超过 Lipschitz 常数乘以区间长度。

（3）任意 $u \in \mathrm{BV}(J)$，$u$ 可以分解为两个递增函数之差（Jordan 分解）：

$$
u(x) = \frac{1}{2}(T\_{u}(x) + u(x)) - \frac{1}{2}(T\_{u}(x) - u(x)),
$$

其中

$$
T\_{u}(x) = \sup \left\lbrace \sum\_{i=1}^{m} |u(t\_{i+1}) - u(t\_{i})| \,\middle|\, \pi: a < t\_{1} < \cdots < t\_{m+1} < x \text{ 是任意一个分划} \right\rbrace.
$$

$T\_{u}(x)$ 是 $u$ 在 $(a, x)$ 上的全变差，它本身是递增函数；而 $T\_{u} + u$ 与 $T\_{u} - u$ 也都是递增的，于是 $u$ 写成了两个递增函数之差。按：原书此处把分划的记号印作 $\sigma$，与定义 20.1 处的 $\pi$ 不一致，疑为排版之误；上式已统一写作 $\pi$。

（4）任意 $u \in \mathrm{BV}(J)$，跳跃点集 $D\_{u} = \lbrace x \in J \mid u(x - 0) \ne u(x + 0) \rbrace$ 至多是可数集。理由是：跳幅超过 $1.00 / k$ 的点至多只有有限多个（否则全变差超过 $V\_{a}^{b}(u)$），对 $k = 1, 2, \cdots$ 取并集即得可数性。

### 1.3 规范化与 NBV 空间

BV 函数的值在跳跃点上是不确定的：改变一个跳跃点上的函数值不改变全变差，也不改变它作为 $L^{1}$ 函数的等价类。要避开由此带来的麻烦，我们将其规范为 [1，§20.1]

$$
u(x) = u(x - 0), \qquad \forall x \in J.
$$

为了突出 BV 函数在 $J$ 上的变差部分，我们再规范 $u(a + 0) = 0.00$。规范后的 BV 函数全体还是一个线性空间，记作 $\mathrm{NBV}(J)$。对它引入范数

$$
\|u\| = V\_{a}^{b}(u).
$$

$\mathrm{NBV}(J)$ 是一个 Banach 空间 [1，§20.1]。规范化的意义在于：它把"差一个跳跃点上的值"这种含糊性消除掉，使函数与它对应的测度之间成为一一对应——这是下一小节的主题。

### 1.4 与完全可加 Borel 集函数的一一对应

任意给定一个单调递增的规范有界变差函数 $u: J \to \mathbb{R}^{1}$，定义 [1，§20.1]

$$
\mu\_{u}((a, x)) = u(x).
$$

我们说 $\mu\_{u}$ 可以扩张为 $J$ 上的一个测度，即完全可加的非负集函数。事实上，对任意 $[\alpha, \beta) \subset J$，令

$$
\mu\_{u}([\alpha, \beta)) = u(\beta) - u(\alpha),
$$

便有 $\mu\_{u}(\lbrace \alpha \rbrace) = u(\alpha + 0) - u(\alpha)$。从而对任意 Borel 子集 $E \subset J$，有

$$
\mu\_{u}(E) = \mathcal{L}^{1}\left(\bigcup\_{x \in E} \lbrack u(x), u(x + 0) \rbrack\right),
$$

其中 $\mathcal{L}^{1}$ 是 $\mathbb{R}^{1}$ 上的 Lebesgue 测度。这个公式的意思是：单调函数把集合 $E$ 映成像集 $u(E)$，但在跳跃点处要补上跳跃的整个区间 $\lbrack u(x), u(x + 0) \rbrack$——测度要把跳幅也算进去。

反之，如果给定了 $J$ 上的一个 Borel 测度 $\mu$，那么函数 $u(x) = \mu((a, x))$ 是单调递增的并且是左连续的，还满足 $u(a + 0) = 0.00$ [1，§20.1]。

再由简单性质（3），任意 $u \in \mathrm{BV}(J)$ 存在两个单调递增的左连续函数 $u\_{1}$ 与 $u\_{2}$，使得 $u = u\_{1} - u\_{2}$。于是按上面的结论，对应着两个 Borel 测度 $\mu\_{i} = \mu\_{u\_{i}}$，$i = 1, 2$。若令

$$
\mu(E) = \mu\_{1}(E) - \mu\_{2}(E),
$$

则 $\mu$ 是一个完全可加的 Borel 可测集函数，满足

$$
\mu((a, x)) = \mu\_{1}((a, x)) - \mu\_{2}((a, x)) = u(x), \qquad \forall x \in J.
$$

反之，对任意完全可加的 Borel 可测集函数 $\mu$，通过

$$
u(x) = \mu((a, x)) \tag{20.1}
$$

定义出唯一的一个规范后的有界变差函数。按：原书 §20.1 的公式编号 (20.1)、(20.2) 在 §20.4 中重复出现（见第四节），以下凡引用 §20.1 的公式均注明节次。

这样一来，我们对任意完全可加 Borel 可测集函数 $\mu$ 以及任意 Borel 可测集 $E \in \mathcal{B}$，也可以定义"全变差"：

$$
|\mu|(E) = \sup \left\lbrace \sum\_{i=1}^{\infty} |\mu(B\_{i})| \,\middle|\, B\_{i} \in \mathcal{B},\, B\_{i} \cap B\_{j} = \varnothing,\, i \ne j,\, \bigcup\_{i=1}^{\infty} B\_{i} = E \right\rbrace.
$$

不难验证 [1，§20.1]：

（1）$|\mu|$ 是一个 Borel 测度；

（2）$|\mu(E)| \leqslant |\mu|(E)$，对一切 $E \in \mathcal{B}$；

（3）$|\mu|(J) = V\_{a}^{b}(u)$。

我们用 $\mathcal{M}(J, \mathbb{R}^{1})$ 表示 $J$ 上完全可加 Borel 可测集函数全体组成的空间。在 $\mathcal{M}(J, \mathbb{R}^{1})$ 上定义模

$$
\|\mu\|\_{\mathcal{M}} = |\mu|(J),
$$

它也成为一个 Banach 空间 [1，§20.1]。

以上建立起来的一一对应 $u \mapsto \mu$ 是 Banach 空间 $\mathrm{NBV}(J)$ 与 $\mathcal{M}(J, \mathbb{R}^{1})$ 间的同构。这是本讲第一条主线：一元 BV 函数就是 Borel 测度的"分布函数"，函数论的语言与测度论的语言在此处完全等价。

### 1.5 Riesz 定理：测度是连续函数的共轭

现在我们回顾一下连续函数空间上连续线性泛函表示的 Riesz 定理 [1，§20.1]：

$$
C\_{0}(J)^{\ast} \cong \mathcal{M}(J, \mathbb{R}^{1}),
$$

其中 $C\_{0}(J) = \lbrace \varphi \in C(\bar{J}) \mid \varphi(a) = \varphi(b) = 0.00 \rbrace$。

因为 $C\_{0}(J)$ 是可分的，所以 $\mathcal{M}(J, \mathbb{R}^{1})$ 是可分 Banach 空间的共轭空间 [1，§20.1]。这个"共轭空间"的身份在后面至关重要：它是 BV 空间上可以谈 ${}^{\ast}$弱收敛、从而可以谈松弛泛函存在性的结构根源（见第二节 §2.6 与第三节定理 20.2）。

### 1.6 Lebesgue–Nikodym 分解与广义导数

利用 Lebesgue–Nikodym 分解定理，我们知道任意一个 BV 函数可以有如下分解 [1，§20.1]：

$$
u(x) = v(x) + r(x) + s(x),
$$

其中 $v(x)$ 是绝对连续部分，$r(x)$ 为 Cantor 部分，而 $s(x)$ 为跳跃部分。特别地，$s$ 是一个跳跃函数，而 $r$ 是一个有几乎处处为零的导数、但本身不等于常数的连续有界变差函数——Cantor 函数是最典型的例子：它连续、单调、几乎处处导数为零，却从 0.00 爬升到 1.00。

注意到 BV 函数 $u$ 是有界可测函数，从而本身属于 $L^{1}(J)$。作为 $L^{1}$ 函数，它有（在广义函数意义下的）广义导数 $Du$，

$$
\langle Du, \varphi \rangle = -\int\_{J} u \cdot \varphi' \, dx, \qquad \forall \varphi \in C\_{0}^{\infty}(J). \tag{20.2}
$$

请读者特别注意，与 Sobolev 空间不同，对于有界变差函数，$Du$ 与几乎处处导数 $u'$ 并不相同！我们知道只有当 $r = s = 0.00$ 时，$u \in AC(J)$，才有 $Du = u'$ [1，§20.1]。这正是 BV 空间与 $W^{1, 1}$ 的分水岭：$W^{1, 1}$ 函数的广义导数就是它的几乎处处导数（一个 $L^{1}$ 函数）；BV 函数的广义导数则可能是一个测度——跳跃部分贡献 Dirac 质量，Cantor 部分贡献一个奇异连续测度。

例如，$J = (-1.00, 1.00)$，取 Heaviside 阶跃函数

$$
u(x) = 0.00, \qquad x \leqslant 0.00.
$$

$$
u(x) = 1.00, \qquad x \in (0.00, 1.00).
$$

这时 $Du = \delta(x)$。即，若令 $\mu = Du$，则有 $\mu(\lbrace 0.00 \rbrace) = 1.00$，$\mu(B) = 0.00$，对一切 $B \in \mathcal{B}$，$0.00 \notin B$ [1，§20.1]。验证是直接的：对 $\varphi \in C\_{0}^{\infty}(J)$，$\langle Du, \varphi \rangle = -\int\_{-1.00}^{1.00} u \varphi' dx = -\int\_{0.00}^{1.00} \varphi' dx = \varphi(0.00)$，恰好是 Dirac 测度在 0.00 点的取值。阶跃函数的"导数"集中在一个点上——这是经典导数概念完全无法表达的对象，却是测度语言的家常便饭。

现在我们再把有界变差函数 $u$ 与它对应的测度 $\mu$ 之间的关系更明确地表达出来。注意到 $\mathcal{M}(J, \mathbb{R}^{1})$ 作为 $C\_{0}(J)^{\ast}$ 有如下的对偶关系，

$$
\langle \mu, \varphi \rangle = \int\_{J} \varphi \, d\mu, \qquad \forall (\mu, \varphi) \in \mathcal{M}(J, \mathbb{R}^{1}) \times C\_{0}(J),
$$

应有

$$
\|\mu\|\_{\mathcal{M}} = \sup \left\lbrace \int\_{J} \varphi \, d\mu \,\middle|\, \|\varphi\|\_{C\_{0}} \leqslant 1.00 \right\rbrace.
$$

按照 $\mathcal{M}(J, \mathbb{R}^{1})$ 与 $\mathrm{NBV}(J)$ 的一一对应，还有

$$
\langle \mu, \varphi \rangle = \int\_{J} \varphi \, du(x) = -\int\_{J} u(x) \varphi'(x) \, dx.
$$

联系到 §20.1 式 (20.2)，即得 [1，§20.1]

$$
\boxed{Du = \mu}
$$

多元函数虽没有左、右端点，无从用来规范函数值，但上述公式对于把有界变差函数推广到多个变量有启发：多元 BV 函数的定义，将不再从"分划求和"出发，而直接从对偶公式 $\langle Du, \varphi \rangle = -\int u \, \mathrm{div} \, \varphi$ 出发。

### 1.7 定义 20.2：BV 模

**定义 20.2** 在 $\mathrm{BV}(J)$ 上定义模 [1，§20.1]：

$$
\|u\|\_{BV} = \|u\|\_{L^{1}} + \|Du\|\_{\mathcal{M}}.
$$

不难验证，$\mathrm{BV}(J)$ 是一个 Banach 空间。这个模由两部分组成：函数本身的 $L^{1}$ 大小，加上它的广义导数作为测度的总质量。两部分缺一不可：只有 $L^{1}$ 范数控制不了振荡，只有全变差控制不了函数的整体平移（常值函数的全变差为零）。

## 二、多元有界变差函数

### 2.1 定义 20.3：用散度对偶定义全变差

设 $\Omega \subset \mathbb{R}^{n}$ 是一个有界开集。用 $C\_{0}^{1}(\Omega, \mathbb{R}^{n})$ 表示具有紧支集的 $\mathbb{R}^{n}$ 值连续可微函数空间。仿照一元函数情形，引入如下定义 [1，§20.2]。

**定义 20.3** $u \in L^{1}(\Omega)$ 称为是有界变差的，如果

$$
\|Du\|(\Omega) = \sup \left\lbrace \int\_{\Omega} u \, \mathrm{div} \, \varphi \, dx \,\middle|\, \varphi \in C\_{0}^{1}(\Omega, \mathbb{R}^{n}),\, \|\varphi\|\_{\infty} \leqslant 1.00 \right\rbrace < \infty.
$$

我们把 $\|Du\|(\Omega)$ 称为 $u$ 的全变差。

$\Omega$ 上一切 BV 函数构成的空间记作 $\mathrm{BV}(\Omega)$，引入模

$$
\|u\|\_{\mathrm{BV}} = \|u\|\_{L^{1}} + \|Du\|(\Omega).
$$

这个定义的关键在于：它完全绕开了"分划"——多元区域没有自然的左右端点，分划求和的定义无从谈起；取而代之的是对偶公式。一元情形的分部积分 $\langle Du, \varphi \rangle = -\int u \varphi' dx$ 告诉我们，导数的信息全部藏在"用光滑测试函数做散度再积分"这个配对里；于是反过来，把这个配对的上确界定义为全变差。按：原书 §20.2 在写出广义梯度时把对偶公式写作 $\langle Du, \varphi \rangle = \int\_{\Omega} u \, \mathrm{div} \, \varphi \, dx$，略去了负号；按 §20.1 式 (20.2) 的约定，应为 $\langle Du, \varphi \rangle = -\int\_{\Omega} u \, \mathrm{div} \, \varphi \, dx$，以下统一按后者理解。对全变差的定义本身没有影响，因为测试函数 $\varphi$ 取遍一切方向时正负号可以吸收。

和一元函数一样，对任意 BV 函数 $u$，我们考察它的广义函数梯度 $Du$。可以说由 $u$ 的全变差有界可以认定 $Du$ 是一个向量值的 Radon 测度 [1，§20.2]。

### 2.2 与测度的关系：$Du = \sigma \, d\mu$

理由如下 [1，§20.2]：对任意 $\varphi\_{0} \in C\_{0}(\Omega, \mathbb{R}^{n})$（在 $\bar{\Omega}$ 上一切边值为零的连续函数组成的 Banach 空间），存在 $\lbrace \varphi\_{k} \rbrace \subset C\_{0}^{1}(\Omega, \mathbb{R}^{n})$，使得 $\varphi\_{k}$ 在 $\bar{\Omega}$ 上一致收敛于 $\varphi\_{0}$，且 $\|\varphi\_{k}\|\_{\infty} \leqslant \|\varphi\_{0}\|\_{\infty}$。定义线性泛函

$$
L(\varphi) = \int\_{\Omega} u \, \mathrm{div} \, \varphi \, dx, \qquad \forall \varphi \in C\_{0}^{1}(\Omega, \mathbb{R}^{n}),
$$

它满足

$$
|L(\varphi)| \leqslant C \|\varphi\|\_{\infty}, \qquad \forall \varphi \in C\_{0}^{1}(\Omega, \mathbb{R}^{n}).
$$

如今令

$$
\bar{L}(\varphi\_{0}) \doteq \lim\_{k \to \infty} L(\varphi\_{k}),
$$

则极限 $\bar{L}(\varphi\_{0})$ 存在，而且不依赖于 $\varphi\_{k}$ 的特殊选择。这表明 $L$ 有唯一的线性连续扩张：

$$
\bar{L}: C\_{0}(\Omega, \mathbb{R}^{n}) \to \mathbb{R}^{1},
$$

即，$\bar{L}$ 是 $C\_{0}(\Omega, \mathbb{R}^{n})$ 上的线性连续泛函。利用 Riesz 表示定理，存在 Radon 测度 $\mu$ 与一个 $\mu$-可测函数 $\sigma$，使得

$$
|\sigma(x)| = 1.00, \qquad \mu \text{ a.e. 于 } \Omega,
$$

以及

$$
\int\_{\Omega} u \, \mathrm{div} \, \varphi \, dx = -\int \sigma \cdot \varphi \, d\mu, \qquad \forall \varphi \in C\_{0}^{1}(\Omega, \mathbb{R}^{n}).
$$

这表明 [1，§20.2]

$$
\boxed{Du = \sigma \, d\mu}
$$

这就是多元情形的"广义导数是测度"：$Du$ 分解为一个标量 Radon 测度 $\mu$（记录导数集中在哪里、有多重）与一个单位向量场 $\sigma$（记录导数的方向）的乘积。$|\sigma| = 1.00$ 几乎处处成立，意味着 $\mu$ 恰好就是 $|Du|$，即 $Du$ 的全变差测度。

今后我们用 $\mathcal{M}(\Omega, \mathbb{R}^{n+1})$ 记 $\Omega$ 上的 $\mathbb{R}^{n+1}$ 值 Radon 测度组成的空间，并定义模

$$
\|\mu\|\_{\mathcal{M}} = \sup \left\lbrace \int\_{\Omega} \varphi \, d\mu \,\middle|\, \|\varphi\|\_{C\_{0}(\Omega, \mathbb{R}^{n+1})} \leqslant 1.00 \right\rbrace,
$$

使之成为一个 Banach 空间 [1，§20.2]。这里取 $\mathbb{R}^{n+1}$ 值，是因为后面要把函数本身 $u \mathcal{L}^{n}$ 与它的 $n$ 个梯度分量 $D\_{1} u, \cdots, D\_{n} u$ 打包成一个 $(n + 1)$ 维的向量测度（见 §2.6）。

### 2.3 例 20.1：$W^{1, 1} \subset \mathrm{BV}$ 且范数相等

**例 20.1** 设 $u \in W^{1, 1}(\Omega)$，则 $u \in \mathrm{BV}(\Omega)$，且 $\|u\|\_{W^{1, 1}} = \|u\|\_{\mathrm{BV}}$ [1，§20.2]。事实上，一方面，

$$
\left| \int\_{\Omega} u \, \mathrm{div} \, \phi \, dx \right| = \left| \int\_{\Omega} Du \cdot \phi \, dx \right| \leqslant \|Du\|\_{1}, \qquad \forall \phi \in C\_{0}^{1}(\Omega, \mathbb{R}^{n}),\, \|\phi\|\_{\infty} \leqslant 1.00.
$$

另一方面，对任意 $\varepsilon > 0.00$，存在 $\varphi\_{\varepsilon} \in C\_{0}^{1}(\Omega, \mathbb{R}^{n})$，$\|\varphi\_{\varepsilon}\|\_{\infty} \leqslant 1.00$，其方向几乎处处贴合 $Du$ 的方向，使得 $\int\_{\Omega} |Du| \, dx$ 被 $\int\_{\Omega} u \, \mathrm{div} \, \varphi\_{\varepsilon} \, dx + \varepsilon$ 从上方逼近，从而 $\|Du\|(\Omega) \geqslant \|Du\|\_{1} - \varepsilon$；令 $\varepsilon \to 0.00$，即得 $\|Du\|(\Omega) = \|Du\|\_{1}$ [1，§20.2]。

这个例子说：$W^{1, 1}$ 恰好是 BV 空间中"导数还是函数"的那一部分，范数也完全一致。但包含关系是严格的——下一个例子就给出一个在 BV 中而不在 $W^{1, 1}$ 中的函数。

### 2.4 例 20.2：区域特征函数的全变差等于周长

**例 20.2** 设 $S \subset \mathbb{R}^{n}$ 是一个 $C^{\infty}$ $(n - 1)$ 维紧超曲面。按 $\mathbb{R}^{n}$ 上的度量导出 $S$ 上的度量，其 $(n - 1)$ 维 Hausdorff 测度记作 $\mathcal{H}^{n-1}(S)$ [1，§20.2]。

又设 $\Omega$ 是由 $S$ 围成的区域，而 $\chi\_{\Omega}$ 为其特征函数，则 $\chi\_{\Omega} \in \mathrm{BV}(\mathbb{R}^{n})$，并且

$$
\|D\chi\_{\Omega}\|(\mathbb{R}^{n}) = \mathcal{H}^{n-1}(S).
$$

**证明** $1^{\circ}$ 对任意 $\phi \in C\_{0}^{1}(\mathbb{R}^{n}, \mathbb{R}^{n})$，由 Gauss 公式，

$$
\int\_{\mathbb{R}^{n}} \chi\_{\Omega} \cdot \mathrm{div} \, \phi \, dx = \int\_{\Omega} \mathrm{div} \, \phi \, dx = \int\_{S} n(x) \cdot \phi(x) \, d\mathcal{H}^{n-1},
$$

其中 $n(x)$ 是单位法向量。因此，

$$
\|D\chi\_{\Omega}\|(\mathbb{R}^{n}) \leqslant \mathcal{H}^{n-1}(S).
$$

$2^{\circ}$ 另一方面，可以用单位分解把 $n(x)$ 延拓到 $\mathbb{R}^{n}$ 上成为一个 $C^{\infty}$ 向量场 $V$，满足 $\|V(x)\| \leqslant 1.00$，对一切 $x \in \mathbb{R}^{n}$。

对任意 $\rho \in C\_{0}^{\infty}(\mathbb{R}^{n}, \mathbb{R}^{1})$，$|\rho(x)| \leqslant 1.00$，对一切 $x \in \mathbb{R}^{n}$，令 $\phi = \rho V$。我们有

$$
\int\_{\mathbb{R}^{n}} \chi\_{\Omega} \, \mathrm{div} \, \phi \, dx = \int\_{S} \rho \, d\mathcal{H}^{n-1}.
$$

因此，

$$
\|D\chi\_{\Omega}\|(\mathbb{R}^{n}) \geqslant \sup \left\lbrace \int\_{\mathbb{R}^{n}} \chi\_{\Omega} \, \mathrm{div} \, \phi \, dx \,\middle|\, \phi \in C\_{0}^{\infty}(\mathbb{R}^{n}, \mathbb{R}^{n}),\, \|\phi\|\_{\infty} \leqslant 1.00 \right\rbrace \geqslant \mathcal{H}^{n-1}(S).
$$

两边夹逼即得结论 [1，§20.2]。按：原书证明第二步首行积分号的下标印作 $\Omega$；按 $\|D\chi\_{\Omega}\|(\mathbb{R}^{n})$ 的定义应为 $\mathbb{R}^{n}$，因 $\chi\_{\Omega}$ 在 $\Omega$ 外为零，两种写法数值相等，不影响结论。

从这两个例子可以看出 $W^{1, 1}(\Omega) \subset \mathrm{BV}(\Omega)$，但不相等 [1，§20.2]。特征函数 $\chi\_{\Omega}$ 的广义梯度是集中在边界 $S$ 上、以法向为方向的 $(n - 1)$ 维 Hausdorff 测度：

$$
D\chi\_{\Omega} = n \, \mathcal{H}^{n-1} \big|\_{S}.
$$

一句话：BV 函数的导数可以"住在"一个低一维的集合上。这正是图像恢复所需要的：图像的边缘就是一条曲线，灰度在边缘两侧跳跃，梯度集中在边缘上——而 $W^{1, 1}$ 函数做不到这一点，因为 $W^{1, 1}$ 函数的梯度是关于 Lebesgue 测度绝对连续的，不可能集中在零测集上。

### 2.5 五条简单性质

$\mathrm{BV}(\Omega)$ 有下列简单性质 [1，§20.2]。

（1）（下半连续性）若 $\lbrace u\_{j} \rbrace \subset \mathrm{BV}(\Omega)$，且 $u\_{j} \to u$（$L^{1}(\Omega)$），则对任意开集 $U \subset \Omega$，

$$
\|Du\|(U) \leqslant \varliminf \|Du\_{j}\|(U).
$$

进一步，由 $\sup \lbrace \|Du\_{j}\|(\Omega) \mid j = 1, 2, \cdots \rbrace < \infty$，可以推出 $\|Du\|(\Omega) < \infty$。

**证明** 对任意 $\phi \in C\_{0}^{1}(\Omega, \mathbb{R}^{n})$，$\|\phi\|\_{\infty} \leqslant 1.00$，我们有

$$
\int\_{\Omega} u \, \mathrm{div} \, \phi \, dx = \lim\_{j \to \infty} \int\_{\Omega} u\_{j} \, \mathrm{div} \, \phi \, dx \leqslant \varliminf \|Du\_{j}\|(\Omega).
$$

这就是结论 [1，§20.2]。下半连续性是直接方法的生命线：极小化序列的极限不会让泛函值跳上去，只会让它掉下来——第十一讲的整套存在性理论都建立在这一条上。

（2）$\mathrm{BV}(\Omega)$ 是完备的。

**证明** 设 $\lbrace u\_{j} \rbrace \subset \mathrm{BV}(\Omega)$ 是一个 Cauchy 序列。由定义，它们是 $L^{1}(\Omega)$ 中的 Cauchy 序列。于是有 $u\_{j} \to u \in L^{1}(\Omega)$。应用性质（1），$u \in \mathrm{BV}(\Omega)$。下面证明：

$$
\|D(u\_{j} - u)\|(\Omega) \to 0.00.
$$

事实上，再应用性质（1），对任意 $\varepsilon > 0.00$，存在 $j\_{0} > 0.00$，

$$
\|D(u\_{j} - u)\|(\Omega) \leqslant \varliminf\_{k \to \infty} \|D(u\_{j} - u\_{k})\|(\Omega) < \varepsilon, \qquad j \geqslant j\_{0}. \qquad \square
$$

（3）（逼近）对任意 $u \in \mathrm{BV}(\Omega)$，存在 $\lbrace u\_{j} \rbrace \subset \mathrm{BV}(\Omega) \cap C^{\infty}(\Omega)$，使得 [1，§20.2]

（a）$u\_{j} \to u$ 于 $L^{1}(\Omega)$，

（b）$\|Du\_{j}\| \to \|Du\|$ 在 Radon 测度意义下。特别地，$\|Du\_{j}\|(\Omega) \to \|Du\|(\Omega)$。

证明参看 [AFP] pp. 122–123。注意这里的逼近是"严格"（strict）意义下的：不仅函数本身 $L^{1}$ 收敛，全变差也收敛。光滑函数可以逼近 BV 函数，但逼近不能把跳跃"磨平"而不付出代价——全变差的收敛保证了跳跃的质量在逼近中被保留下来。

（4）（紧性）设 $\lbrace u\_{j} \rbrace \subset \mathrm{BV}(\Omega)$ 满足 $\|u\_{j}\|\_{\mathrm{BV}} \leqslant M$，则存在子列 $\lbrace u\_{n\_{j}} \rbrace$ 及 $u$ 使得 $u\_{n\_{j}} \to u$（$L^{1}$），$\|Du\|(\Omega) \leqslant M$ [1，§20.2]。

**证明** 由性质（3），存在 $\lbrace v\_{j} \rbrace \subset \mathrm{BV}(\Omega) \cap C^{\infty}(\Omega)$，使得 $\|v\_{j} - u\_{j}\|\_{1} \leqslant 1.00 / j$，$\|v\_{j}\|\_{\mathrm{BV}} \leqslant \|u\_{j}\|\_{\mathrm{BV}} + 1.00 / j$。

因为 $\|v\_{j}\|\_{W^{1, 1}} = \|v\_{j}\|\_{\mathrm{BV}}$，所以 $\lbrace v\_{j} \rbrace$ 是 $W^{1, 1}$ 有界的。再由 Rellich-Kondrachov 定理，存在子列 $n\_{j}$ 使得 $v\_{n\_{j}} \to u$（$L^{1}(\Omega)$），推出 $u\_{n\_{j}} \to u$（$L^{1}(\Omega)$）。再应用性质（1），得

$$
\|Du\|(\Omega) \leqslant \varliminf \|Dv\_{j}\|(\Omega) \leqslant \varliminf \|Du\_{j}\|(\Omega) \leqslant M. \qquad \square
$$

此外，BV 函数也有 Poincaré 不等式。

（5）Poincaré 不等式。设 $\Omega \subset \mathbb{R}^{n}$ 是一个有界连通可延拓的区域，则有不等式 [1，§20.2]

$$
\left\| u - \frac{1}{|\Omega|} \int\_{\Omega} u \, dx \right\|\_{p} \leqslant C\_{p} \|Du\|(\Omega), \qquad \forall u \in \mathrm{BV}(\Omega),\, 1 \leqslant p \leqslant \frac{n}{n-1}.
$$

参看 [AFP] p. 153。这条不等式说：函数的振荡（去掉均值之后）被它的全变差控制。它在第四节定理 20.4 的强制性证明中扮演关键角色：先由 Poincaré 不等式控制零均值部分，再单独控制常数部分。

### 2.6 ${}^{\ast}$弱收敛与定理 20.1

以下我们来考察 $\mathrm{BV}(\Omega)$ 的 ${}^{\ast}$弱收敛。记 $X = C\_{0}(\Omega, \mathbb{R}^{n+1})$。令 [1，§20.2]

$$
E = \lbrace \phi = (\varphi\_{0}, \varphi\_{1}, \cdots, \varphi\_{n}) \in C\_{0}^{\infty}(\Omega, \mathbb{R}^{n+1}) \mid \mathrm{div} \, \hat{\varphi} = \varphi\_{0},\, \hat{\varphi} = (\varphi\_{1}, \cdots, \varphi\_{n}) \rbrace,
$$

$Y$ 是 $E$ 在 $X$ 中之闭包。因此 $Y$ 是 $X$ 的一个闭线性子空间。

考虑线性映射

$$
T: \mathrm{BV}(\Omega) \to \mathcal{M}(\Omega, \mathbb{R}^{n+1}), \qquad u \mapsto (u\mathcal{L}^{n}, D\_{1} u, \cdots, D\_{n} u),
$$

其中 $\mathcal{L}^{n}$ 是 $n$-Lebesgue 测度，而 $D\_{i} u$ 则是 Radon 向量测度 $Du$ 的第 $i$ 个分量，在广义函数意义下，

$$
\langle D\_{i} u, \varphi \rangle = -\langle u, \partial\_{x\_{i}} \varphi \rangle, \qquad \forall \varphi \in C\_{0}^{\infty}(\Omega),\, 1 \leqslant i \leqslant n.
$$

事实上，$Tu \in (X / Y)^{\ast}$。这是因为对任意 $\phi \in E$，

$$
\langle Tu, \phi \rangle = \langle u\mathcal{L}^{n}, \varphi\_{0} \rangle + \langle Du, \hat{\varphi} \rangle = \langle u\mathcal{L}^{n}, \varphi\_{0} - \mathrm{div} \, \hat{\varphi} \rangle = 0.00.
$$

即 $Tu|\_{Y} = 0.00$，亦即 $Tu \in (X / Y)^{\ast}$ [1，§20.2]。

$T$ 还是满射，即对任意 $(\mu\_{0}, \mu\_{1}, \cdots, \mu\_{n}) \in \mathcal{M}(\Omega, \mathbb{R}^{n+1})$，如果

$$
\langle \mu\_{0}, \varphi\_{0} \rangle + \sum\_{i=1}^{n} \langle \mu\_{i}, \varphi\_{i} \rangle = 0.00, \qquad \forall (\varphi\_{0}, \cdots, \varphi\_{n}) \in E,
$$

那么

$$
\langle \mu\_{i}, \varphi \rangle = -\langle \mu\_{0}, \partial\_{i} \varphi \rangle, \qquad i = 1, 2, \cdots, n,\, \forall \varphi \in C\_{0}^{1}(\Omega).
$$

利用测度论的技巧，不难验证 $\mu\_{0}$ 实际上是绝对连续的，从而存在 $u \in L^{1}(\Omega)$，使得 $\mu\_{0} = u\mathcal{L}^{n}$ [1，§20.2]。

注意到

$$
\|Tu\|\_{\mathcal{M}(\Omega, \mathbb{R}^{n+1})} = \sup \left\lbrace \int\_{\Omega} (u \cdot \varphi\_{0} + Du \cdot \hat{\varphi}) \, dx \,\middle|\, \|\phi\|\_{C\_{0}(\Omega, \mathbb{R}^{n+1})} \leqslant 1.00 \right\rbrace,
$$

可见

$$
\|u\|\_{\mathrm{BV}} = \|u\|\_{L^{1}} + \|Du\|(\Omega) \leqslant 2.00 \|Tu\| \leqslant 2.00 \|u\|\_{\mathrm{BV}}.
$$

这样一来，我们便把 $\mathrm{BV}(\Omega)$ 看成一个可分 Banach 空间 $(X / Y)$ 的共轭空间。由 Banach-Alaoglu 定理，其有界集是 ${}^{\ast}$弱列紧的 [1，§20.2]。这是全讲的枢纽：BV 空间之所以能做变分法，不是因为它光滑，而是因为它是某个可分空间的共轭空间——有界序列必有 ${}^{\ast}$弱收敛子列，直接方法因此得以运转。

现在我们再来了解 $\mathrm{BV}(\Omega)$ 的 ${}^{\ast}$弱拓扑。

**定理 20.1**

$$
u\_{j} \xrightarrow{\mathrm{BV} \, {}^{\ast}\text{弱}} u \Longleftrightarrow u\_{j} \to u \text{ 于 } L^{1} \text{ 且 } u\_{j} \text{ 在 } \mathrm{BV} \text{ 中有界}.
$$

**证明**

"$\Rightarrow$"。由 Banach-Steinhaus 定理直接推出 $\lbrace u\_{j} \rbrace$ 在 BV 中是有界的。

再利用性质（4），$u\_{j}$ 在 $L^{1}$ 中收敛到 $u$。

"$\Leftarrow$"。由 Banach-Alaoglu 定理，$\lbrace u\_{j} \rbrace$ 中有子列 $u\_{n\_{j}}$ ${}^{\ast}$弱收敛。剩下来只需证明 $\lbrace Du\_{j} \rbrace$ 的所有可能的 ${}^{\ast}$弱极限点是同一个 $Du$。

事实上若存在子列 $\lbrace u\_{n\_{j}} \rbrace$ 使得 $\lim Du\_{n\_{j}} = \mu$，则

$$
\int\_{\Omega} u\_{n\_{j}} \, \mathrm{div} \, \varphi \, dx = -\int\_{\Omega} Du\_{n\_{j}} \cdot \varphi \, dx,
$$

推得

$$
\int\_{\Omega} u \, \mathrm{div} \, \varphi \, dx = -\langle \mu, \varphi \rangle.
$$

此即 $\mu = Du$ [1，§20.2]。定理 20.1 的实际含义是：在 BV 空间里，${}^{\ast}$弱收敛是可以"看见"的——它等价于 $L^{1}$ 收敛加上 BV 有界。检验一个序列是否 ${}^{\ast}$弱收敛，不必去验证对偶配对，只需看函数值本身是否 $L^{1}$ 收敛、导数的总质量是否一致有界。

### 2.7 Lebesgue 分解与跳跃集

多元 BV 函数 $u$ 在广义函数意义下的广义梯度 $Du$ 也有 Lebesgue 分解 [1，§20.2]：

$$
Du = D^{a} u + D^{j} u + D^{c} u,
$$

其中

$$
D^{a} u = \nabla u \, \mathcal{L}^{n} \in L^{1}(\Omega, \mathbb{R}^{n})
$$

是绝对连续部分，$D^{j} u$ 与 $D^{c} u$ 分别称为跳跃部分与 Cantor 部分，其中 $\mathcal{L}^{n}$ 是 $\mathbb{R}^{n}$ 上的 Lebesgue 测度。

它们是这样定义的：记 $B\_{r}(x)$ 为 $\mathbb{R}^{n}$ 中以 $x$ 为中心，$r > 0.00$ 为半径之球。定义两个函数（图 20.1）

$$
u^{+}(x) = \inf \left\lbrace t \in \lbrack -\infty, +\infty \rbrack \,\middle|\, \lim\_{r \to 0} \frac{\mathcal{L}^{n} \lbrace y \in B\_{r}(x) \mid u(y) > t \rbrace}{r^{n}} = 0.00 \right\rbrace,
$$

$$
u^{-}(x) = \sup \left\lbrace t \in \lbrack -\infty, +\infty \rbrack \,\middle|\, \lim\_{r \to 0} \frac{\mathcal{L}^{n} \lbrace y \in B\_{r}(x) \mid u(y) < t \rbrace}{r^{n}} = 0.00 \right\rbrace.
$$

![图 20.1](fig-20.1.png)

图 20.1 画的是：以 $x$ 为中心、半径为 $r$ 的球 $B\_{r}(x)$；跳跃集 $S\_{u}$ 是一条穿过 $x$ 的曲线，$x$ 处画有单位法向箭头 $n\_{u}(x)$。$u^{+}$ 与 $u^{-}$ 的定义正是用"球内函数值大于 $t$（或小于 $t$）的部分所占体积随 $r \to 0.00$ 的衰减速度"来刻画 $x$ 两侧的"上极限"与"下极限"：在 $x$ 附近，函数值高于 $t$ 的那部分体积若比 $r^{n}$ 衰减得更快，则 $t$ 高于 $x$ 处的"上值"；取遍一切这样的 $t$ 再取下确界，就得到 $u^{+}(x)$。

一点 $x \in \Omega$ 称为是 $u$ 的 Lebesgue 点，如果 [1，§20.2]

$$
\lim\_{r \to 0} \frac{1}{|B\_{r}(x)|} \int\_{B\_{r}(x)} |u(y) - u(x)| \, dy = 0.00.
$$

这时有

$$
u(x) = \lim\_{r \to 0} \frac{1}{|B\_{r}(x)|} \int\_{B\_{r}(x)} u(y) \, dy,
$$

以及

$$
u(x) = u^{+}(x) = u^{-}(x).
$$

我们把集合

$$
S\_{u} = \lbrace x \in \Omega \mid u^{+}(x) \ne u^{-}(x) \rbrace
$$

称为 $u$ 的跳跃集。可以证明跳跃集 $S\_{u}$ 是一个可数可求长的集合 [1，§20.2]。

对于 $(n - 1)$ 维 Hausdorff 测度 $\mathcal{H}^{n-1}$，几乎所有的 $x \in S\_{u}$ 都可以定义法向 $n\_{u}(x)$。然后定义

$$
D^{j} u = (u^{+} - u^{-}) n\_{u} \cdot \mathcal{H}^{n-1} \big|\_{S\_{u}},
$$

以及

$$
D^{c} u = (Du - D^{a} u) \lfloor (\Omega \setminus S\_{u}).
$$

参看 [AFP] pp. 187–189。分解的三项各有分工：$D^{a} u$ 是"光滑部分"，即通常的梯度乘以 Lebesgue 测度；$D^{j} u$ 是"跳跃部分"，集中在可求长的跳跃集上，大小等于跳幅 $(u^{+} - u^{-})$，方向是跳跃集的法向；$D^{c} u$ 是" Cantor 部分"，既不绝对连续、又不集中在跳跃集上，是 BV 理论中最微妙的一项——一元情形的 Cantor 函数的导数正是它的原型。图像恢复关心的正是中间一项：跳跃集 $S\_{u}$ 就是图像的边缘，跳幅 $(u^{+} - u^{-})$ 就是边缘两侧的灰度差。

## 三、松弛函数

### 3.1 Bolza 反例回顾

在一定增长性的限制下，我们知道泛函 $I$ 的弱序列下半连续性与 Lagrange 函数 $L$ 对 $p$ 的拟凸性是等价的。在第十三讲有一个 Bolza 的反例（例 13.3），即 $L(u, p) = u^{2} + (p^{2} - 1.00)^{2}$ [1，§20.3]。它对 $p$ 当然不是凸的，$I(u)$ 在 $W^{1, 4}(0.00, 1.00)$ 上有极小化序列 $u\_{n}$ 弱收敛于 0.00，相应的泛函值 $I(u\_{n}) \to 0.00$，但 $I(0.00) = 1.00$！

这个反例值得再咀嚼一遍：极小化序列 $u\_{n}$ 的导数在 $+1.00$ 与 $-1.00$ 之间高频振荡，平均下来函数本身趋于 0.00，而泛函值趋于 0.00——因为 $(p^{2} - 1.00)^{2}$ 在 $p = \pm 1.00$ 处取到最小值 0.00，振荡的导数几乎处处落在极小点附近。但弱极限 $u = 0.00$ 的导数是 0.00，$L(0.00, 0.00) = 1.00$，泛函值反而是 1.00。弱收敛"平均掉"了振荡，泛函值在弱极限处跳了上去——这就是 $I$ 不是弱下半连续的全部含义。

然而从求泛函极值的角度看，在这个例子中，泛函 $I$ 在一点 $u = 0.00$ 处的值并不那么重要，倒是极小化序列反映了泛函 $I$ 可能达到多小的程度 [1，§20.3]。换句话说：我们真正关心的不是 $I$ 在某一点的值，而是 $\inf I$ 这个数，以及极小化序列趋向哪里。松弛函数就是把这个思想形式化的工具。

### 3.2 定义 20.4 与三条性质

**定义 20.4** 设 $(X, \tau)$ 是一个拓扑空间，$f: X \to \bar{\mathbb{R}} \doteq \mathbb{R}^{1} \cup \lbrace +\infty \rbrace$，称 $Rf(x) = \sup \lbrace \varphi(x) \mid \varphi: X \to \bar{\mathbb{R}}$ 下半连续，$\varphi(y) \leqslant f(y)$，$\forall y \in X \rbrace$ 为 $f$ 的松弛函数 [1，§20.3]。

松弛函数是"不超过 $f$ 的一切下半连续函数中最大的那一个"。几何上看，它是把 $f$ 的图像从下方"包"起来：凡是 $f$ 向下跳跃的地方，都用下半连续的外壳把它托住；凡是 $f$ 本来就下半连续的地方，外壳与 $f$ 重合。

由定义立得如下结论 [1，§20.3]。

（1）若 $f$ 是下半连续的，则 $Rf = f$。

**证明** 事实上，取 $\varphi = f$，可见 $f \leqslant Rf$。另一方面，由定义 $Rf \leqslant f$ [1，§20.3]。

（2）$Rf(x)$ 是下半连续的。这是因为下半连续函数族的上确界函数是下半连续的。

由此可见，$f$ 的松弛函数 $Rf$ 是小于等于 $f$ 的诸多下半连续函数中最大的 [1，§20.3]。

（3）设有下界的函数 $f: X \to \bar{\mathbb{R}}$ 有极小化序列 $\lbrace x\_{j} \rbrace$，而 $x\_{0}$ 是 $\lbrace x\_{j} \rbrace$ 的一个极限点，则 $x\_{0}$ 是 $Rf$ 的极小点，而且 $Rf(x\_{0}) = \inf f$。

**证明** 不妨设 $c = \inf f = \lim f(x\_{j})$，那么一方面，

$$
Rf(x\_{0}) \leqslant \varliminf Rf(x\_{j}) \leqslant \varliminf f(x\_{j}) = c,
$$

第一步用性质（2）的下半连续性，第二步用 $Rf \leqslant f$。另一方面，$c \leqslant f(x)$，对一切 $x \in X$。作为常值函数 $c$ 是下半连续的，从而 $c \leqslant Rf(x)$，对一切 $x \in X$。这表明 $Rf(x\_{0}) = c$，并且 $x\_{0}$ 是 $Rf$ 的极小点 [1，§20.3]。按：原书性质（3）的证明中称常值函数 $c$ 是"弱下半连续的"，其中的"弱"字疑为衍字：本节 $\tau$ 是一般拓扑，常值函数只需是下半连续的即可。

性质（3）是松弛函数的全部意义所在：原来的泛函 $f$ 可能没有极小点（Bolza 反例中 $\inf I = 0.00$ 达不到），但它的松弛 $Rf$ 一定有极小点，而且极小值就等于 $\inf f$。极小化序列的极限点不是 $f$ 的极小点，却是 $Rf$ 的极小点——松弛把"序列所能达到的程度"变成了一个真正可以取到的极小值。

### 3.3 定理 20.2：强制函数的松弛泛函有极小点

**定理 20.2** 设 $X$ 是一个可分的 Banach 空间的共轭空间。若有下界的函数 $f: X \to \mathbb{R}^{1}$ 是强制的，则按 ${}^{\ast}$弱拓扑定义的松弛函数 $Rf$ 有极小点，且 [1，§20.3]

$$
\min\_{X} Rf = \inf\_{X} f.
$$

**证明** 取 $f$ 的极小化序列 $\lbrace x\_{j} \rbrace$：$\lim f(x\_{j}) = \inf\_{X} f$，$\lbrace x\_{j} \rbrace$ 是 $X$ 中的有界列，从而有 ${}^{\ast}$弱收敛子列 $x\_{n\_{j}} \xrightarrow{{}^{\ast}\mathrm{w}} x\_{0}$。按 ${}^{\ast}$弱拓扑定义的松弛函数 $Rf$ 是 ${}^{\ast}$弱下半连续的，由性质（3），$x\_{0}$ 是 $Rf$ 的极小点，

$$
\min\_{X} Rf = Rf(x\_{0}) = \inf\_{X} f. \qquad \square
$$

这条定理的适用条件——"$X$ 是可分 Banach 空间的共轭空间"——正是第二节为 BV 空间准备的身份：$\mathrm{BV}(\Omega)$ 是 $(X / Y)$ 的共轭空间（§2.6），所以定理 20.2 可以直接用于 BV 空间上的泛函。这就是第四节 ROF 模型存在性证明的骨架。

### 3.4 凸包公式与双井例子

现在回到变分问题。给定一个 Lagrange 函数 $L: \mathbb{R}^{n} \to \mathbb{R}^{1}$ 是连续的，满足增长条件 [1，§20.3]

$$
c\_{0} |p|^{q} \leqslant L(p) \leqslant c\_{1} |p|^{q} + c\_{2}, \qquad 1 < q < \infty.
$$

定义泛函

$$
I(u) = \int\_{\Omega} L(\nabla u(x)) \, dx, \qquad u \in W^{1, q}(\Omega),\, 1 < q < \infty.
$$

因为此时

$$
L \text{ 弱下半连续} \Longleftrightarrow L \text{ 拟凸} \Longleftrightarrow L \text{ 凸},
$$

所以我们有

$$
RI(u) = \int\_{\Omega} \mathrm{conv}(L)(\nabla u(x)) \, dx,
$$

其中 $\mathrm{conv}(L) = \sup \lbrace \varphi \mid \varphi(x) \leqslant L(x), \forall x \in \Omega, \varphi \text{ 是凸的} \rbrace$ 表示 $L$ 的凸包，即不超过 $L$ 的凸函数的上确界 [1，§20.3]。在一维（或 $L$ 只依赖于 $p$ 的）情形，松弛泛函的计算归结为求被积函数的凸包——"取包络"这个抽象操作，在这里落实为一条具体的凸包曲线。

**例 20.1（双井）** 设 $L(t, u, p) = (1.00 - p^{2})^{2}$（见图 20.2），

$$
I(u) = \int\_{-1.00}^{1.00} L(t, u(t), \dot{u}(t)) \, dt.
$$

令

$$
\tilde{L}(t, u, p) = (1.00 - p^{2})^{2}, \qquad |p| \geqslant 1.00.
$$

$$
\tilde{L}(t, u, p) = 0.00, \qquad |p| \leqslant 1.00.
$$

它是 $L$ 的凸包，则

$$
RI(u) = \int\_{-1.00}^{1.00} \tilde{L}(t, u(t), \dot{u}(t)) \, dt.
$$

![图 20.2](fig-20.2.png)

按：原书本节的例题仍编号为例 20.1，与 §20.2 的例 20.1 重复；本讲称本节者为"§20.3 例 20.1（双井）"以示区别。图 20.2 画的是：双井函数 $L = (1.00 - p^{2})^{2}$ 关于 $p$ 的图像，在 $p = \pm 1.00$ 处取最小值 0.00，$p = 0.00$ 处有一局部极大；其凸包 $\tilde{L}$ 在 $\lbrack -1.00, 1.00 \rbrack$ 上恒为 0.00、在 $|p| \geqslant 1.00$ 时与 $L$ 重合。凸包的构造是几何的：在两口井的井底 $(-1.00, 0.00)$ 与 $(1.00, 0.00)$ 之间拉一条水平线段，把中间隆起的部分"削平"——削掉的正是非凸的部分。

对 $u \equiv 0.00$ 验证：$I(0.00) = \int\_{-1.00}^{1.00} 1.00 \, dt = 2.00$，而 $RI(0.00) = \int\_{-1.00}^{1.00} 0.00 \, dt = 0.00$。松弛把泛函在 0.00 点的值从 2.00 压到 0.00，恰好等于 Bolza 反例中 $\inf I = 0.00$——极小化序列所能达到的程度，如今在松弛泛函上真正达到了。

在近代变分学中有大量文献研究给定泛函的松弛泛函的具体表现形式，参看 [Bu] G. Buttazzo (1989) [1，§20.3]。第四节的定理 20.3 就是这样一个具体表现形式：ROF 泛函在 BV 空间上的松弛。

## 四、图像恢复与 Rudin–Osher–Fatemi 模型

### 4.1 成像模型与最小二乘问题

光学仪器所成的像总有失真之处。除了噪音而外，仪器本身也有点扩散函数影响成像效果 [1，§20.4]。

设 $\Omega$ 是一个区域，真实景像用 $\Omega$ 上的函数表示，$u: \Omega \subset \mathbb{R}^{2} \to \mathbb{R}$，用光学仪器观察到的像是

$$
u\_{d}(x) = Ku(x) + n(x) = \int k(x - y) u(y) \, dy + n(x),
$$

其中 $K$ 是光学仪器自身的点扩散函数 $k(x)$ 导出的卷积算子。它可以看成是 $L^{2}(\Omega)$ 上的一个有界线性算子，而 $n$ 是噪音。所谓图像恢复就是由已知 $u\_{d}$，反过来求 $u$ [1，§20.4]。

最自然的方法是求解最小二乘问题

$$
\inf \int\_{\Omega} |u\_{d} - Ku|^{2} \, dx, \tag{20.1}
$$

它的 E-L 方程是

$$
K^{\ast} u\_{d} - K^{\ast} K u = 0.00, \tag{20.2}
$$

其中 $K^{\ast}$ 是 $K$ 的共轭算子。因为 $K^{\ast} K$ 并没有有界逆，方程 (20.2) 一般来说是非适定的 [1，§20.4]。按：原书本节的公式编号自 (20.1) 重新起排，与 §20.1 的 (20.1)、(20.2) 重复；以下 (20.1)–(20.6) 均指本节编号。非适定的根源是卷积算子 $K$ 把高频信息磨平了：$K^{\ast} K$ 的特征值聚向 0.00，求逆会把噪音中极小的高频分量放大到极大——最小二乘问题的解对噪音极度敏感，实际不可用。

### 4.2 Tikhonov 正则化与边缘模糊

Tikhonov 和 Arsenin 于 1977 年提出了一种正则化方法，在 (20.1) 的目标泛函上添加一个能量项 [1，§20.4]：

$$
T\_{\lambda}(u) = \int\_{\Omega} |u\_{d} - Ku|^{2} \, dx + \lambda \int\_{\Omega} |\nabla u|^{2} \, dx, \qquad \lambda > 0.00 \text{ 为参数}.
$$

这样做的好处是既能克服 (20.2) 的非适定性，又能使解 $u$ 变得光滑。

如果我们在空间 $H^{1}(\Omega)$ 上求这个泛函的极小值，那么它的 E-L 方程就是

$$
K^{\ast} u\_{d} - K^{\ast} K u + \lambda \Delta u = 0.00,
$$

连同 Neumann 边值条件

$$
\left. \frac{\partial u}{\partial n} \right|\_{\partial \Omega} = 0.00.
$$

椭圆方程解的正则性保证了解 $u$ 是光滑的。这样自然也就把一些噪音过滤掉了。但这种各向同性的光滑化也有问题，因为它把图像中物体的边缘也弄得模糊了 [1，§20.4]！$\int |\nabla u|^{2}$ 对梯度的惩罚是二次的：梯度越大，惩罚越重——边缘恰恰是梯度最大的地方，于是正则化项最用力地磨平边缘。真实图像的边缘是跳跃，不是渐变；二次惩罚把跳跃摊成斜坡，边缘就模糊了。

### 4.3 为什么转向 BV：从 $L^{2}$ 到 $L^{1}$

人们试图用梯度 $\nabla u$ 的 $L^{p}$ 模取代 $L^{2}$ 模，并减小 $p$，以尽量保持物体的边缘。Rudin–Osher–Fatemi 提出用 $L^{1}$ 模，即用 $\int\_{\Omega} |\nabla u| \, dx$ 取代 $\int\_{\Omega} |\nabla u|^{2} \, dx$ [1，§20.4]。

$L^{1}$ 模对梯度的惩罚是线性的：把一个高度为 $h$ 的跳跃摊成宽度为 $w$ 的斜坡，$L^{2}$ 惩罚是 $h^{2} / w$，$w$ 越小惩罚越大——于是极小化过程拼命把斜坡拉宽；而 $L^{1}$ 惩罚恒为 $h$，与 $w$ 无关——极小化过程没有动力去摊平跳跃，边缘得以保留。这就是全变差正则化的直观核心：线性惩罚不歧视跳跃。

然而空间 $W^{1, 1}(\Omega)$ 既不是自反的，也不是什么空间的共轭空间，在它上面难以判断泛函极小值的存在性 [1，§20.4]。

我们前面说过，一方面，$\mathrm{BV}(\Omega)$ 是一个可分 Banach 空间的共轭空间；另一方面，BV 解 $u$ 可能出现间断，间断集可以是可求长的曲线。如果在 $\mathrm{BV}(\Omega)$ 空间中求解，那么不但在存在性方面有便利，而且更符合保持物体边缘的要求 [1，§20.4]。这正是本讲前三节全部准备工作的落点：BV 空间同时解决两个问题——存在性（共轭空间、${}^{\ast}$弱紧性、定理 20.2）与建模（解可以间断、间断集可求长、跳幅有明确的测度意义）。

### 4.4 ROF 模型

他们提出来的模型是求下列泛函的极小点 $u$ [1，§20.4]：

$$
E(u) = \frac{1}{2} \int\_{\Omega} |u\_{d} - Ku|^{2} \, dx + \lambda \int\_{\Omega} \phi(|\nabla u|) \, dx, \tag{20.3}
$$

其中 $\phi: \mathbb{R}^{+} \to \mathbb{R}$ 是一个严格凸的、单调不减函数，满足

$$
\phi(0.00) = 0.00 \tag{20.4}
$$

和

$$
\exists c > 0.00, \exists b \geqslant 0.00, \text{ 使得 } cs - b \leqslant \phi(s) \leqslant cs + b, \forall s. \tag{20.5}
$$

按：原书把 $\phi$ 的到达域印作 $\mathbb{R}^{-}$，疑为 $\mathbb{R}$ 之误：$\phi$ 是实值函数，且满足 $\phi(0.00) = 0.00$ 与下文的双侧线性增长界。条件 (20.5) 说 $\phi$ 在无穷远处至多线性增长、至少线性增长：$\phi(s)$ 与 $cs$ 相差至多一个常数 $b$。这条双侧线性界是关键——它保证 $\phi(|\nabla u|)$ 的行为与全变差 $\int |\nabla u|$ 相当，从而松弛泛函的跳跃项系数恰好是 $c$（见定理 20.3）。

然而在 BV 函数空间上，应当怎样理解 (20.3) 式中的第二个积分？对 BV 函数 $u$，$\nabla u$ 只是 Lebesgue 分解中的绝对连续部分 $D^{a} u$ 的密度；跳跃部分与 Cantor 部分在 (20.3) 中没有位置。回答这个问题就是松弛泛函的任务。

### 4.5 定理 20.3：松弛泛函的三项表达式

**定理 20.3（E. De Giorgi, L. Ambrosio, G. Buttazzo）** 在 $\mathrm{BV}(\Omega)$ 上泛函 $E$ 的松弛泛函是 [1，§20.4]

$$
RE(u) = \frac{1}{2} \int\_{\Omega} |u\_{d} - Ku|^{2} \, dx + \lambda \int\_{\Omega} \phi(|\nabla u|) \, dx + \lambda c \int\_{S\_{u}} (u^{+} - u^{-}) \, d\mathcal{H}^{1} + \lambda c \int\_{\Omega \setminus S\_{u}} |C\_{u}| \, dx, \tag{20.6}
$$

其中

$$
Du = \nabla u \, \mathcal{L}^{2} + (u^{+} - u^{-}) n\_{u} \, \mathcal{H}^{1} \big|\_{S\_{u}} + C\_{u}
$$

是 Lebesgue 分解。参看 [Bu]。

松弛泛函 $RE(u)$ 的四项各有来历：第一项是数据保真项，原样保留；第二项是绝对连续部分的正则化，原样保留；第三项是跳跃集上的惩罚——跳幅 $(u^{+} - u^{-})$ 沿边缘曲线 $S\_{u}$ 以一维 Hausdorff 测度积分，系数是 $\lambda c$，其中的 $c$ 正是条件 (20.5) 中的线性增长常数；第四项是 Cantor 部分的惩罚，$|C\_{u}|$ 是 Cantor 部分的全变差测度。松弛操作把原来"写不出来"的跳跃与 Cantor 部分补了进来：光滑逼近序列可以在边缘附近形成越来越陡的斜坡，其 $\phi(|\nabla u|)$ 的积分在极限下沉淀为跳跃项与 Cantor 项——这正是 §2.5 性质（3）"严格逼近"的测度意义。

特别地，当 $\phi(s) = s$（即 $c = 1.00$、$b = 0.00$）时，$RE(u)$ 的后三项合起来恰好是 $\lambda \|Du\|(\Omega)$，ROF 模型退化为最经典的全变差去噪模型：

$$
RE(u) = \frac{1}{2} \int\_{\Omega} |u\_{d} - Ku|^{2} \, dx + \lambda \|Du\|(\Omega).
$$

### 4.6 定理 20.4：极小点的存在性

**定理 20.4** 在前面的假设下，又设 $K \in \mathcal{L}(L^{2}, L^{2})$，且 $\|K \cdot 1\| \ne 0.00$，则泛函 $RE(u)$ 有极小点 $u\_{0} \in \mathrm{BV}(\Omega)$ [1，§20.4]。

**证明** 只要证明 $RE$ 在 $\mathrm{BV}(\Omega)$ 上是强制的就够了。设 $\lbrace u\_{j} \rbrace \subset \mathrm{BV}(\Omega)$ 是 $RE$ 的极小化序列。由 (20.5) 与 (20.6)，可见 $\|Du\_{j}\|(\Omega)$ 是有界的，并且 $\|u\_{d} - Ku\_{j}\|\_{2}$ 是有界的。剩下来证明 $\|u\_{j}\|\_{1}$ 是有界的。作分解

$$
u\_{j} = v\_{j} + w\_{j},
$$

其中 $w\_{j} = \frac{1}{|\Omega|} \int\_{\Omega} u\_{j} \, dx$。

按 Poincaré 不等式（简单性质 (5)）$\|v\_{j}\|\_{2} \leqslant C\|Du\_{j}\|(\Omega)$，只需再证 $|w\_{j}|$ 有界就够了。令 $\|K \cdot 1\| = r$，$\|K\| = k\_{0}$，则由

$$
\|u\_{d} - Ku\_{j}\|\_{2}^{2} \leqslant M,
$$

可见

$$
r|w\_{j}| \big(r|w\_{j}| - 2.00(k\_{0} \|v\_{j}\|\_{2} + \|u\_{d}\|\_{2})\big) \leqslant \big(\|Kv\_{j} - u\_{d}\|\_{2} - |w\_{j}| r\big)^{2} \leqslant \|u\_{d} - Ku\_{j}\|\_{2}^{2} \leqslant M.
$$

注意到已知 $\|v\_{j}\|\_{2}$ 是有界的，所以 $|w\_{j}|$ 是有界的 [1，§20.4]。

利用松弛泛函 $RE$ 的 ${}^{\ast}$弱序列下半连续性，所以存在极小点 $u\_{0} \in \mathrm{BV}(\Omega)$。

证明的思路值得拆开看：强制性要证的是"泛函值有界推出 BV 范数有界"。$\|Du\_{j}\|$ 的有界直接来自正则化项；难的是 $\|u\_{j}\|\_{1}$。把 $u\_{j}$ 拆成零均值部分 $v\_{j}$ 与常数部分 $w\_{j}$：Poincaré 不等式用 $\|Du\_{j}\|$ 控制 $v\_{j}$；常数部分 $w\_{j}$ 则由数据项控制——关键假设 $\|K \cdot 1\| = r \ne 0.00$ 说的是算子 $K$ 不把常值函数映成零（成像系统对均匀亮度有响应），于是 $w\_{j}$ 太大时数据项 $\|u\_{d} - Ku\_{j}\|\_{2}$ 必然爆炸，与极小化序列的假设矛盾。最后一串不等式正是这个论证的定量形式：$|w\_{j}|$ 被一个关于 $|w\_{j}|$ 的二次不等式夹住，从而有界。有了强制性，定理 20.2 的机器就开动了：取极小化序列，${}^{\ast}$弱收敛子列的极限点就是 $RE$ 的极小点——图像恢复问题的解存在，而且可以有边缘。

## 五、两本书中的对应物

### 5.1 Øksendal §4.1：有限变差过程与 Itô 公式

本讲 §20.1 的 BV 函数"导数是测度、无扩散项"，在随机一侧有一个精确的对应。Øksendal 第 5 版 §4.1 的 Itô 公式说：对 Itô 过程 $dX\_{t} = u \, dt + v \, dB\_{t}$，有 [2，§4.1]

$$
dY\_{t} = \left(\frac{\partial g}{\partial t} + u \frac{\partial g}{\partial x} + \frac{1}{2} v^{2} \frac{\partial^{2} g}{\partial x^{2}}\right) dt + v \frac{\partial g}{\partial x} \, dB\_{t}, \qquad Y\_{t} = g(t, X\_{t}).
$$

其中 $\frac{1}{2} v^{2} \frac{\partial^{2} g}{\partial x^{2}} dt$ 一项来自二次变差 $d\langle X \rangle\_{t} = v^{2} dt$。若 $v = 0.00$，即 $X\_{t}$ 是有限变差过程（纯漂移、无扩散），则二次变差为零，Itô 公式退化为经典链式法则：

$$
dY\_{t} = \left(\frac{\partial g}{\partial t} + u \frac{\partial g}{\partial x}\right) dt.
$$

这与 BV 函数的情形同构：BV 函数的"导数"是测度 $Du$，没有二阶项的位置——链式法则对 BV 函数的推广（Vol'pert 链式法则）只涉及一阶导数与跳跃项，没有 Itô 公式中 $\frac{1}{2} v^{2} g''$ 那样的二阶修正。两边的分界线是同一条：二次变差是否为零——随机一侧 $v = 0.00$ 对应确定性一侧"导数是测度而非 $L^{1}$ 函数"。有限变差过程与 BV 函数，是"一阶变分结构"在随机与确定性两侧的两种化身。

### 5.2 Øksendal 第 10 章：最优停时与包络

松弛函数"取包络"的构造，在随机控制里有一个同构的对应物：最优停时问题的值函数。Øksendal 第 10 章的最优停时理论说：对 payoff 函数 $g$，值函数 $g^{\ast}$ 是 $g$ 的最小优调和控制（least superharmonic majorant）——即不低于 $g$ 的一切优调和函数中最小的那一个 [2，第 10 章]。最优停时就是首次到达"值函数等于 payoff"的时刻。

与本讲 §20.3 的松弛函数对照：松弛取的是"不超过 $f$ 的下半连续函数的上确界"——最大的下半连续下界；最优停时取的是"不低于 $g$ 的优调和函数的下确界"——最小的优调和上界。两者都是"包络"构造：一个从下方包，一个从上方包；一个用的序结构是"下半连续"，另一个是"优调和"。包络的极值点给出原问题的解：松弛的极小点是极小化序列的极限点（性质（3）），最优停时的停时点是值函数触及 payoff 的时刻。两边的逻辑同构："原问题可能无解（无极小点、无最优停时），取包络之后解就存在了"——松弛泛函的极小点与最优停时的值函数，都是对"达不到的下确界"的合法化。

### 5.3 Nualart §1.3：Skorohod 积分即散度算子

本讲 §20.2 的 BV 定义 $\langle Du, \varphi \rangle = -\int u \, \mathrm{div} \, \varphi$，核心是一个对偶结构：导数算子与散度算子互为伴随。Nualart 第 2 版 §1.3 的 Skorohod 积分正是同一结构在 Wiener 空间上的版本：Skorohod 积分 $\delta$ 是散度算子，是 Malliavin 导数算子 $D$ 的伴随，满足对偶公式 [3，§1.3]

$$
E \lbrack \langle DF, u \rangle\_{H} \rbrack = E \lbrack F \delta(u) \rbrack.
$$

把两边的公式并排写出，结构完全相同：左边是"导数与测试方向的配对"，右边是"函数本身与散度的配对"。BV 定义用 $\mathrm{div}$ 把导数从 $u$ 搬到测试函数 $\varphi$ 上；Malliavin 分析用 $\delta$ 把导数从泛函 $F$ 搬到被积过程 $u$ 上。散度算子在这两处扮演同一个角色：它是导数算子的伴随，而"导数是测度"（BV）与"导数是 Hilbert 空间值随机变量"（Malliavin）只是伴随结构在不同空间上的实现。

### 5.4 Nualart §2.1：分部积分公式与密度存在判据

Nualart §2.1 的分部积分公式与密度存在判据，是 BV 对偶公式的 Wiener 空间版本 [3，§2.1]：由分部积分公式 $E \lbrack \langle DF, u \rangle \rbrack = E \lbrack F \delta(u) \rbrack$ 出发，若随机变量 $F$ 的 Malliavin 矩阵 $\gamma\_{F}$ 可逆，则 $F$ 的分布有密度。论证的链条是：分部积分把"对 $F$ 求导"转化为"对权重求期望"，再由 $\gamma\_{F}^{-1}$ 的可积性得到密度的存在性与光滑性。

对照本讲：BV 理论的链条同样从对偶公式出发——$\langle Du, \varphi \rangle = -\int u \, \mathrm{div} \, \varphi$ 定义了 $Du$ 作为测度；$Du$ 的 Lebesgue 分解（§2.7）则告诉我们这个测度的结构：绝对连续部分、跳跃部分、Cantor 部分。两边都在做同一件事：先用一个对偶公式定义"广义导数"，再研究这个广义导数的结构（分解、奇异性），最后由结构得到分析结论（密度存在、极小点存在）。分部积分公式是两条链共同的起点。

### 5.5 诚实标注

两本英文书都不以 BV 函数与图像恢复为主题，以上是对照而非书中内容：Øksendal 的书不讲有界变差函数，Nualart 的书不讲图像恢复。本节的四组对照——有限变差过程与 BV 函数、最优停时的包络与松弛函数的包络、Skorohod 积分与散度算子、分部积分与密度判据——是结构上的对应，目的是让读者看到：本讲的变分语言（对偶、包络、紧性）在随机分析里有同样的骨架；反过来，随机分析的工具（Itô 公式、最优停时、Malliavin 导数）也可以为下一阶段的最优控制与随机控制提供语言。本系列 M5 里程碑的约束最优组合求解器，正是要在这条对照线上继续走下去。

## 六、小结与自测习题

**小结。**（1）§20.1：一元 BV 函数由分划和式的上确界定义全变差 $V\_{a}^{b}(u)$；有界单调函数与 Lipschitz 函数都是 BV 函数；Jordan 分解把 BV 函数写成两个递增函数之差；跳跃点至多可数。规范化后 $\mathrm{NBV}(J)$ 是 Banach 空间，与完全可加 Borel 集函数空间 $\mathcal{M}(J, \mathbb{R}^{1})$ 一一对应；Riesz 定理 $C\_{0}(J)^{\ast} \cong \mathcal{M}(J, \mathbb{R}^{1})$ 说测度空间是可分空间的共轭空间。Lebesgue–Nikodym 分解 $u = v + r + s$ 分出绝对连续、Cantor、跳跃三部分；广义导数 $Du$ 可以是测度，Heaviside 函数的 $Du = \delta(x)$，框式结论 $Du = \mu$；BV 模 $\|u\|\_{BV} = \|u\|\_{L^{1}} + \|Du\|\_{\mathcal{M}}$。（2）§20.2：多元 BV 函数由对偶公式定义全变差 $\|Du\|(\Omega) = \sup \int u \, \mathrm{div} \, \varphi$；$Du = \sigma \, d\mu$ 是向量值 Radon 测度；$W^{1, 1} \subset \mathrm{BV}$ 且范数相等，但包含是严格的——特征函数 $\chi\_{\Omega}$ 的全变差等于边界的 $(n - 1)$ 维 Hausdorff 测度，即周长。五条性质：下半连续性、完备性、光滑逼近、紧性、Poincaré 不等式。$\mathrm{BV}(\Omega)$ 是可分 Banach 空间的共轭空间，有界集 ${}^{\ast}$弱列紧；定理 20.1 说 ${}^{\ast}$弱收敛等价于 $L^{1}$ 收敛加 BV 有界。Lebesgue 分解 $Du = D^{a} u + D^{j} u + D^{c} u$，跳跃集 $S\_{u}$ 可数可求长，跳跃部分 $D^{j} u = (u^{+} - u^{-}) n\_{u} \mathcal{H}^{n-1}|\_{S\_{u}}$。（3）§20.3：Bolza 反例 $L = u^{2} + (p^{2} - 1.00)^{2}$ 说明泛函可以不是弱下半连续的，极小化序列的极限点不是极小点；松弛函数 $Rf$ 是不超过 $f$ 的下半连续函数的上确界；三条性质：$f$ 下半连续时 $Rf = f$，$Rf$ 下半连续，极小化序列的极限点是 $Rf$ 的极小点且 $Rf(x\_{0}) = \inf f$；定理 20.2 说强制函数在 ${}^{\ast}$弱拓扑下的松弛泛函有极小点；只依赖于梯度的泛函的松弛是凸包积分 $RI(u) = \int \mathrm{conv}(L)(\nabla u)$，双井例子 $L = (1.00 - p^{2})^{2}$ 的凸包在 $\lbrack -1.00, 1.00 \rbrack$ 上为 0.00。（4）§20.4：成像模型 $u\_{d} = Ku + n$，最小二乘问题 (20.1) 的 E-L 方程 (20.2) 非适定；Tikhonov 正则化加 $\lambda \int |\nabla u|^{2}$ 使解光滑但边缘模糊；ROF 改用 $L^{1}$ 模 $\int |\nabla u|$，线性惩罚不歧视跳跃；$W^{1, 1}$ 既不自反又不是共轭空间，BV 空间同时解决存在性与建模两个问题；ROF 模型 $E(u)$（20.3）与 $\phi$ 的条件 (20.4)–(20.5)；定理 20.3 给出松弛泛函 $RE(u)$ 的三项表达式，跳跃项系数为 $\lambda c$；定理 20.4 用 Poincaré 不等式控制零均值部分、用 $\|K \cdot 1\| \ne 0.00$ 控制常数部分，证明 $RE(u)$ 强制从而有极小点。（5）随机对应：有限变差过程的二次变差为零、Itô 公式退化为链式法则（[2]，§4.1），是最优停时值函数的最小优调和控制与松弛函数的最大下半连续下界同构（[2]，第 10 章），Skorohod 积分是导数算子的伴随、与 BV 的散度对偶同一结构（[3]，§1.3），分部积分公式与密度存在判据是 BV 对偶公式的 Wiener 空间版本（[3]，§2.1）。

**关于习题的说明。** 原书第二十讲未附习题（讲次以定理 20.4 的证明收尾），以下习题均为自编。

**习题 1（自编：全变差的计算）** 设 $J = (-1.00, 1.00)$，$u(x) = |x|$。计算 $V\_{-1.00}^{1.00}(u)$。再设 $v(x) = x^{2}$ 在 $(0.00, 1.00)$ 上，计算 $V\_{0.00}^{1.00}(v)$，并说明为什么单调函数的全变差可以直接由端点值读出。

**习题 2（自编：Jordan 分解）** 设 $u$ 在 $(a, b)$ 上单调递增有界。证明 $V\_{a}^{b}(u) = u(b - 0) - u(a + 0)$，并由此验证 Jordan 分解公式中的两个函数 $(T\_{u} \pm u) / 2.00$ 都是递增的。再说明：为什么这个证明对单调递减函数同样成立（提示：考虑 $-u$）。

**习题 3（自编：Heaviside 函数的广义导数）** 设 $J = (-1.00, 1.00)$，$u$ 为 §1.6 的 Heaviside 阶跃函数。求 $Du$ 作为测度的显式表达式，计算 $\|Du\|\_{\mathcal{M}}$ 与 $\|u\|\_{BV}$，并验证 Lebesgue–Nikodym 分解 $u = v + r + s$ 中 $v$、$r$、$s$ 各是什么。

**习题 4（自编：特征函数的全变差）** 设 $\Omega = (0.00, 1.00)^{2} \subset \mathbb{R}^{2}$ 为单位正方形。求 $\|D\chi\_{\Omega}\|(\mathbb{R}^{2})$。再设 $\Omega = B\_{1.00}(0.00) \subset \mathbb{R}^{2}$ 为单位圆盘，求 $\|D\chi\_{\Omega}\|(\mathbb{R}^{2})$ 的数值（保留 2 位小数）。并说明：为什么这两个结果分别是正方形与圆盘的周长。

**习题 5（自编：松弛函数与凸包）** 设 $L(p) = (1.00 - p^{2})^{2}$，$I(u) = \int\_{-1.00}^{1.00} L(\dot{u}(t)) \, dt$。求 $L$ 的凸包 $\mathrm{conv}(L)$，写出 $RI(u)$，并计算 $I(0.00)$ 与 $RI(0.00)$ 的值。再构造一个极小化序列 $u\_{n}$（提示：导数在 $+1.00$ 与 $-1.00$ 之间高频振荡的折线函数），验证 $I(u\_{n}) \to RI(0.00)$。

**习题 6（自编：ROF 模型）** 取 $K = I$（恒同算子），$\phi(s) = s$。写出此时 $E(u)$ 与 $RE(u)$ 的表达式，并说明跳跃项 $\lambda \int\_{S\_{u}} (u^{+} - u^{-}) \, d\mathcal{H}^{1}$ 在图像恢复中惩罚的是什么。再定性讨论：$\lambda \to 0.00$ 时解趋向什么？$\lambda \to \infty$ 时解趋向什么？为什么 $\lambda$ 的选取是去噪与保边的权衡？

**习题 7（自编：与前讲的联系）** 比较第十七讲的 Plateau 问题与本讲的 ROF 模型：两者都把"解的奇性"当作合法的对象来处理。请说明：（a）Plateau 问题中面积泛函的极小元为什么可以没有奇性，而 ROF 模型的极小元必须允许跳跃；（b）De Giorgi 在两处各起了什么作用（第十七讲的极小曲面测度论方法与本讲定理 20.3）；（c）为什么 BV 空间能同时服务于这两类问题（提示：共轭空间的紧性与间断集的可求长性）。

**参考答案要点。**
1. $u(x) = |x|$ 在 $(-1.00, 0.00)$ 上递减、在 $(0.00, 1.00)$ 上递增，全变差 $V\_{-1.00}^{1.00}(u) = (1.00 - 0.00) + (1.00 - 0.00) = 2.00$。$v(x) = x^{2}$ 在 $(0.00, 1.00)$ 上单调递增，$V\_{0.00}^{1.00}(v) = v(1.00 - 0) - v(0.00 + 0) = 1.00 - 0.00 = 1.00$。单调函数的和式望远镜求和：任意分划的 $S\_{\pi}(u)$ 都等于端点值之差，与分划无关，故上确界就是端点值之差。
2. 单调递增时，对任意分划 $\pi$，$S\_{\pi}(u) = u(t\_{n+1}) - u(t\_{1}) \leqslant u(b - 0) - u(a + 0)$，取分划端点趋向 $a$、$b$ 即得等号。此时 $T\_{u}(x) = u(x - 0) - u(a + 0)$，$(T\_{u} + u) / 2.00$ 与 $(T\_{u} - u) / 2.00$ 分别是两个递增函数之和与之差的一半——一般情形下 $T\_{u} \pm u$ 的单调性来自 $T\_{u}$ 的定义：$T\_{u}$ 的增量不小于 $|u|$ 的增量。对单调递减函数，$-u$ 单调递增，结论对 $-u$ 成立，再变号回来。
3. $Du = \delta\_{0.00}$，即 $\langle Du, \varphi \rangle = \varphi(0.00)$；$\|Du\|\_{\mathcal{M}} = |\mu|(J) = 1.00$；$\|u\|\_{L^{1}} = \int\_{0.00}^{1.00} 1.00 \, dx = 1.00$，故 $\|u\|\_{BV} = 1.00 + 1.00 = 2.00$。分解中 $v = 0.00$，$r = 0.00$，$s = u$ 本身——阶跃函数是纯跳跃函数，绝对连续部分与 Cantor 部分均为零。
4. 正方形：$\|D\chi\_{\Omega}\|(\mathbb{R}^{2}) = \mathcal{H}^{1}(\partial \Omega) = 4.00$（四条边各长 1.00）。圆盘：$\|D\chi\_{\Omega}\|(\mathbb{R}^{2}) = 2\pi \approx 6.28$。两者都是边界的 $(n - 1)$ 维 Hausdorff 测度，即周长——例 20.2 的结论。注意正方形的角点处法向不定义，但角点是 $\mathcal{H}^{1}$ 零测集，不影响积分。
5. $\mathrm{conv}(L)(p) = (1.00 - p^{2})^{2}$（当 $|p| \geqslant 1.00$），$= 0.00$（当 $|p| \leqslant 1.00$）；$RI(u) = \int\_{-1.00}^{1.00} \mathrm{conv}(L)(\dot{u}(t)) \, dt$。$I(0.00) = \int\_{-1.00}^{1.00} 1.00 \, dt = 2.00$，$RI(0.00) = \int\_{-1.00}^{1.00} 0.00 \, dt = 0.00$。极小化序列：取 $u\_{n}$ 为斜率交替取 $+1.00$、$-1.00$ 的锯齿折线，周期 $2.00 / n$，振幅 $1.00 / n$，则 $u\_{n} \to 0.00$ 一致收敛，$\dot{u}\_{n} = \pm 1.00$ 几乎处处，故 $I(u\_{n}) = 0.00 \to RI(0.00) = 0.00$。
6. $E(u) = \frac{1}{2} \int\_{\Omega} |u\_{d} - u|^{2} dx + \lambda \int\_{\Omega} |\nabla u| dx$，$RE(u) = \frac{1}{2} \int\_{\Omega} |u\_{d} - u|^{2} dx + \lambda \|Du\|(\Omega)$。跳跃项惩罚的是边缘两侧的灰度差沿边缘曲线的积分：边缘越长、跳幅越大，惩罚越重——它不惩罚边缘的存在，只惩罚边缘的"总长度乘以跳幅"。$\lambda \to 0.00$ 时解趋向 $u\_{d}$ 本身（不过滤噪音）；$\lambda \to \infty$ 时解趋向常值函数（整幅图像被抹成一片均匀灰度）。$\lambda$ 的选取是在"保真"与"去噪"之间的权衡：太小则噪音残留，太大则细节与边缘一并抹掉。
7. （a）Plateau 问题的面积泛函在 $H^{1}$ 框架下求解，极小元是调和映射加弱保形条件，由 Weyl 定理在圆盘内光滑——奇性只可能出现在边界；ROF 模型的数据项要求解贴近带噪音的观测 $u\_{d}$，而观测本身在边缘处就是跳跃的，解若被迫光滑就无法同时贴近数据与保持边缘，故必须允许跳跃。（b）De Giorgi 在第十七讲是极小曲面测度论方法的开创者之一（De Giorgi、Reifenberg、Federer、Fleming、Almgren 一系）；在本讲定理 20.3 中，他与 Ambrosio、Buttazzo 一起给出了 ROF 泛函松弛的具体形式——几何测度论从极小曲面走到图像恢复，同一套语言。（c）BV 空间一身二任：作为可分空间的共轭空间，它提供 ${}^{\ast}$弱紧性与存在性；作为允许间断的函数空间，它的跳跃集可数可求长、跳幅有测度意义，恰好是"边缘"的数学模型。

## 七、全系列收官小结

二十讲走完，全书的进程可以收成四段。

第一段，第一至八讲，经典变分。起点是 Euler–Lagrange 方程：一阶变分给出泛函极值的必要条件；随后是 Jacobi 场与共轭点（极值的二阶条件）、Hamilton–Jacobi 理论（把变分问题写成偏微分方程）、多重积分（高维情形的 Euler–Lagrange 方程）、约束极值（Lagrange 乘子法）与 Noether 定理（对称性给出守恒律）。这一段的语言是古典的：光滑函数、逐点计算、微分方程。

第二段，第九至十四讲，直接方法与对偶。直接方法把存在性问题归结为三件事：弱下半连续性、强制性、容许集的弱闭性；Sobolev 空间提供了这三件事成立的舞台；存在性之后是正则性——极小元比先验假设的光滑；对偶作用原理与 Ekeland 变分原理则从另一侧给出临界点的存在性。这一段的语言是泛函分析的：弱收敛、下半连续、紧性。

第三段，第十五至十七讲，临界点与几何。山路定理用极小极大方法找鞍点型临界点；周期解、同宿轨与异宿轨把临界点方法用于动力系统；测地线与极小曲面把直接方法搬到几何上——长度泛函没有紧性就改求能量泛函，面积泛函的微分同胚群太大就改求 Dirichlet 积分、再商去保形群。这一段的主题是"换一个泛函，绕开对称群"的迂回。

第四段，第十八至二十讲，计算与应用。数值方法把变分问题化为可计算的离散问题；最优控制把变分语言接到 Hamilton–Jacobi–Bellman 方程与随机最大值原理；本讲的有界变差函数与图像恢复，则把变分问题推到解可以间断的边界——Sobolev 空间装不下的解，由 BV 空间与测度论的语言接住。从 [第十八讲](2026-12-10-DrX-variational-lecture-18.html)的数值方法、[第十九讲](2026-12-10-DrX-variational-lecture-19.html)的最优控制，到本讲的 BV 函数与图像恢复，第三阶段至此合龙。

回望全书，第一讲从最速降线与 Euler–Lagrange 方程出发，[第一讲](2026-11-07-DrX-variational-lecture-01.html)提出的那个问题——"泛函的极值在哪里"——在二十讲之后有了四种不同层次的回答：古典的回答是 Euler–Lagrange 方程；直接方法的回答是弱下半连续性加紧性；临界点理论的回答是极小极大与山路；本讲的回答则是：当解本身不连续时，换一个空间，让导数成为测度，让间断集成为可求长的曲线。二十讲 blog 已全部发布，全系列收官。

**收束。** 本讲之后，张恭庆《变分学讲义》的研读系列正式收官。二十讲的研读 blog 均已发布，全部收在网站金融建模栏。本讲提供的最后一块拼图是：变分法的对象不必是光滑函数——当问题的解自带断裂时，BV 函数与 Radon 测度就是正确的语言；而松弛函数与 ROF 模型说明，即使原泛函没有极小点，"极小化序列所能达到的程度"本身也可以成为一个合法的、可以求解的问题。下一阶段的工作，是把这套语言接到本系列的策略实现里程碑上去：M5 的约束最优组合求解器，将在 HJB 方程、验证定理与随机最大值原理的基础上，把最优控制真正算出来。关于 BV 函数与金融的联系，最后诚实交代一句：本讲提供的只是变分语言——图像边缘的跳跃集与金融里的跳跃过程（Lévy 过程、跳跃扩散）在"间断"这个词上相通，但把图像恢复的 ROF 模型直接搬成定价模型没有任何定理支持；借用几何测度论的直觉可以，但不要把比喻当成结论。

## 参考文献

[1] 张恭庆. 变分学讲义. 北京: 高等教育出版社, 2011. ISBN 978-7-04-031958-3.（第二十讲，pp. 295–310）

[2] Øksendal, B. Stochastic Differential Equations: An Introduction with Applications. 5th edition. Berlin: Springer, 1998.（§4.1、第 10 章）

[3] Nualart, D. The Malliavin Calculus and Related Topics. 2nd edition. Berlin: Springer, 2006.（§1.3、§2.1）
