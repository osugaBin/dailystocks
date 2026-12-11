# DrX-张恭庆《变分学讲义》第十一讲：弱下半连续性——直接方法如何取到极小元

**DrX Quantitative Research** · 2026年11月19日

[第九讲](2026-11-19-DrX-variational-lecture-09.html) · [第十讲](2026-11-19-DrX-variational-lecture-10.html)

[第九讲](2026-11-19-DrX-variational-lecture-09.html)提出了直接方法：不去解 Euler-Lagrange 方程，而是取一列让泛函值不断逼近下确界的极小化序列，证明它有收敛子列、极限就是极小元。[第十讲](2026-11-19-DrX-variational-lecture-10.html)给出了这套方法需要的空间与紧性：Sobolev 空间 $W^{1,q}$、Rellich-Kondrachov 紧嵌入、弱收敛的各种刻画。但直接方法至此还有一个缺口没有补上：极小化序列 $u\_{j}$ 弱收敛到 $u$，凭什么断定 $u$ 的泛函值不超过沿序列的极限、从而 $u$ 真是极小元？强收敛时连续性可以保证这一点，弱收敛时却不行——弱收敛的序列可以在越来越细的尺度上振荡，把能量"藏"进高频里，使得极限的能量严格小于沿序列的下极限。本讲回答的正是这个问题：泛函在弱拓扑下何时下半连续。本讲按张恭庆《变分学讲义》第十一讲（[1]，pp. 157–170）逐节展开：§11.1 从凸集的 Mazur 定理出发，证明凸泛函的序列下半连续性等价于序列弱下半连续性；§11.2 给出 Tonelli-Morrey 定理，只要求 Lagrange 函数关于梯度变量凸，就能得到变分积分的序列弱下半连续性；§11.3 把它与强制性拼成极小元存在性定理，并以 Poisson 方程为例说明直接方法如何给出广义解；§11.4 追问凸性是不是必要的，由此引出拟凸性、Morrey-Acerbi-Fusco 定理、行列式的例子与秩 1 凸。最后一节是两本英文书的对应物：Øksendal 的 Itô 等距与 HJB 验证定理是"弱连续性生存在性"的随机版本，Nualart 的 Malliavin-Sobolev 空间则把定理 11.1 的凸性机制搬到了 Wiener 空间上。

## 一、凸集与凸函数：先看下方水平集

### 1.1 下半连续性就是水平集闭

判定一个函数是否下半连续，有一个只看集合的办法。设 $X$ 是拓扑空间，$f: X \to \mathbb{R}^{1}$，记它的下方水平集为 $f\_{t} = \lbrace x \in X \mid f(x) \leqslant t \rbrace$。从定义可知，$f$ 下半连续当且仅当每个 $f\_{t}$ 都是闭集 [1，§11.1]。在线性赋范空间上同样有弱版本：$f$ 序列弱下半连续当且仅当每个 $f\_{t}$ 都是序列弱闭集。

这就把"函数的下半连续性"翻译成了"集合的闭性"。而集合的闭与弱闭一般是不同的概念：弱闭集必是闭集，反过来未必成立——弱拓扑比强拓扑粗，弱闭包比强闭包大得多。所以一个泛函可以是序列下半连续的，却不是序列弱下半连续的。直接方法恰恰需要弱版本：极小化序列只有弱收敛的子列，没有强收敛的保证。

### 1.2 Mazur 定理：凸集的弱闭等于强闭

转机来自凸性。在 Banach 空间中，凸集有一个重要性质：设 $C \subset X$ 是 Banach 空间 $X$ 的一个凸子集，则

$$
C \text{ 闭} \Longleftrightarrow C \text{ 序列弱闭}.
$$

这背后的事实是 **Mazur 定理**：若 $x\_{n} \rightharpoonup x$，则 Cesàro 平均 $\frac{1}{n} \sum\_{i=1}^{n} x\_{i} \to x$ [1，§11.1]。弱收敛的序列本身未必强收敛，但把它前 $n$ 项取平均，平均值却强收敛到同一个极限。直观上，弱收敛允许序列在各个方向上"摇摆"，而取平均把摇摆抵消掉了；凸集对取平均封闭，所以弱极限总能被一列强收敛的平均值逼近——弱闭包里的点都在强闭包里。

这个定理是全讲的发动机：它把"弱"与"强"之间的鸿沟，在凸集上弥合了。

### 1.3 定理 11.1：凸泛函的两种下半连续性等价

回忆凸函数的定义：在线性空间 $E$ 的凸子集 $C$ 上，$f$ 是凸的，如果

$$
f(\lambda x + (1 - \lambda) y) \leqslant \lambda f(x) + (1 - \lambda) f(y), \qquad \forall x, y \in C, \; \forall \lambda \in \lbrack 0, 1 \rbrack.
$$

不难看出，$f$ 是凸函数蕴含每个下方水平集 $f\_{t}$ 都是凸集 [1，§11.1]。把这一点与 Mazur 定理结合，就得到

**定理 11.1** 设 $X$ 是 Banach 空间，若 $f: X \to \mathbb{R}^{1}$ 是凸函数，则 $f$ 序列下半连续当且仅当 $f$ 序列弱下半连续 [1，§11.1]。

证明只有三行：$f$ 下半连续当且仅当每个 $f\_{t}$ 是闭集；$f$ 序列弱下半连续当且仅当每个 $f\_{t}$ 是序列弱闭集；而 $f\_{t}$ 是凸集，闭与序列弱闭对它是一回事。

这个定理的用法是：要证一个凸泛函弱下半连续，只需证它强下半连续——而后者通常由连续性直接得到。范数是最常用的例子：范数是凸连续函数，所以范数自动序列弱下半连续；特别地，$H\_{0}^{1}$ 中的闭球是序列弱闭的——强制性估计里"极小化序列有界"这一步，靠的正是它。

原书此处还立了一个记号约定：今后在不会发生误解时，不再区分经典梯度 $\nabla$ 与广义导数意义下的梯度 $D$，一概记作 $\nabla$ [1，§11.1]。第十讲建立的 Sobolev 框架至此正式成为默认语言。

### 1.4 例 11.1 与例 11.2：先看两个泛函

**例 11.1** 设 $\Omega \subset \mathbb{R}^{n}$ 有界，$f \in L^{2}(\Omega)$。在 $H\_{0}^{1}(\Omega)$ 上，泛函

$$
I(u) = \int\_{\Omega} \left(\frac{1}{2} |\nabla u(x)|^{2} + f(x) u(x)\right) dx
$$

是序列弱下半连续的 [1，§11.1，例 11.1]。

证明分两项：线性项 $u \mapsto \int\_{\Omega} f(x) u(x)\, dx$ 是有界线性泛函——由 Poincaré 不等式，$\int\_{\Omega} f(x) u(x)\, dx \leqslant \lVert f \rVert\_{L^{2}} \lVert u \rVert\_{L^{2}} \leqslant C(f) \lVert u \rVert\_{H\_{0}^{1}}$——有界线性泛函既连续又凸，故序列弱下半连续；二次项 $u \mapsto \int\_{\Omega} |\nabla u(x)|^{2}\, dx$ 是连续凸的，同样序列弱下半连续。两项相加，结论成立。

这里有一个值得放大的观察：有界线性泛函是弱连续的——弱收敛的定义本身就是"一切有界线性泛函都收敛"。所以任何泛函中的线性部分在弱下半连续性上都是"免费"的；真正要对付的永远是非线性部分（这里是二次项）。这个分工在 §11.2 的证明里会再次出现。

**例 11.2** 设 $\Omega \subset \mathbb{R}^{n}$ 有界，在 $W\_{0}^{1,q}(\Omega)$（$1 \leqslant q < \infty$，$1 \leqslant r \leqslant q^{\ast} = \frac{nq}{n - q}$）上，泛函

$$
I(u) = \int\_{\Omega} (|\nabla u(x)|^{q} + |u(x)|^{r})\, dx
$$

是序列弱下半连续的 [1，§11.1，例 11.2]。若换成 $I(u) = \int\_{\Omega} (|\nabla u(x)|^{q} + c(x) |u(x)|^{r})\, dx$，其中 $c \in L^{\infty}(\Omega)$，$c \geqslant 0$，结论不变，证明也不变。

$c \geqslant 0$ 时，$c(x) |u|^{r}$ 关于 $u$ 凸，整个泛函仍是凸的，定理 11.1 直接适用。但去掉 $c$ 的非负性，泛函不再凸，定理 11.1 就失效了。然而原书指出：如果再添加条件 $r < q^{\ast}$，$I$ 仍是序列弱下半连续的 [1，§11.1]。这是全讲第一个"凸性不够、紧性来凑"的例子，值得把论证展开：

若 $u\_{j} \rightharpoonup u$ 于 $W\_{0}^{1,q}(\Omega)$，则 $\liminf \int\_{\Omega} |\nabla u\_{j}(x)|^{q}\, dx \geqslant \int\_{\Omega} |\nabla u(x)|^{q}\, dx$——这是范数的弱下半连续性。关键是第二项：$\liminf \int\_{\Omega} c(x) |u\_{j}(x)|^{r}\, dx \geqslant \int\_{\Omega} c(x) |u(x)|^{r}\, dx$。用反证法：若不然，存在 $\varepsilon > 0$ 与子列 $\lbraceu\_{j'}\rbrace$ 使 $\int\_{\Omega} c(x) |u\_{j'}(x)|^{r}\, dx < \int\_{\Omega} c(x) |u(x)|^{r}\, dx - \varepsilon$；但 $r < q^{\ast}$ 正是 Rellich-Kondrachov 紧嵌入的范围，$\lbraceu\_{j'}\rbrace$ 有子列在 $L^{r}(\Omega)$ 中强收敛到 $u$，于是 $\int\_{\Omega} c(x) |u\_{n\_{j}}(x)|^{r}\, dx \to \int\_{\Omega} c(x) |u(x)|^{r}\, dx$，矛盾。

这个论证的要害是：低阶项 $|u|^{r}$ 的指数 $r$ 严格低于临界指数 $q^{\ast}$，弱收敛就升级为强收敛，符号不定的系数 $c(x)$ 也就不成问题——强收敛的积分直接取极限，不需要任何凸性。反之，若 $r = q^{\ast}$（临界情形），紧嵌入失效，这个论证就断了；临界指数的变分问题要难得多，第八讲 Pohozaev 恒等式背后的临界指数方程正是同一困难的另一面。记住这条分界线：$r < q^{\ast}$ 是紧性，$r = q^{\ast}$ 是临界。

## 二、凸性与弱下半连续性：Tonelli-Morrey 定理

### 2.1 定理的陈述：只对梯度变量要求凸

若要变分积分 $I(u) = \int\_{\Omega} L(x, u(x), \nabla u(x))\, dx$ 关于 $u$ 是凸的，需要假设 $L(x, u, p)$ 关于 $(u, p)$ 联合凸。但例 11.2 的讨论表明这个要求太强了：低阶项可以靠紧嵌入处理，真正需要凸性的只有梯度变量。原书把这个想法做成一般定理 [1，§11.2]：

**定理 11.2（Tonelli-Morrey）** 设 $L: \bar{\Omega} \times \mathbb{R}^{N} \times \mathbb{R}^{nN} \to \mathbb{R}^{1}$，满足：(1) $L \in C^{1}(\bar{\Omega} \times \mathbb{R}^{N} \times \mathbb{R}^{nN})$；(2) $L \geqslant 0$；(3) 对一切 $(x, u) \in \Omega \times \mathbb{R}^{N}$，$p \mapsto L(x, u, p)$ 是凸的。则 $I(u) = \int\_{\Omega} L(x, u(x), \nabla u(x))\, dx$ 在 $W^{1,q}(\Omega, \mathbb{R}^{N})$（$1 \leqslant q < \infty$）上是序列弱下半连续的 [1，§11.2，定理 11.2]。

注意假设 (3) 的精确含义：凸性只对第三个变量 $p$ 要求，$x$ 与 $u$ 可以任意依赖——$L$ 关于 $u$ 可以是非凸甚至变号的。例 11.2 里 $c(x) |u|^{r}$ 一项在 $c$ 变号时不凸，正是靠紧嵌入而不是靠这个定理处理的；定理 11.2 管的是梯度项。两者分工不同，合起来才覆盖一般情形。

### 2.2 引理 11.1：凸函数的一阶刻画

证明要用到凸函数的另一个重要特征 [1，§11.2，引理 11.1]：

**引理 11.1** 设 $X$ 是 Banach 空间，$h \in X$，$f: X \to \mathbb{R}^{1}$ 是凸函数。如果 $f$ 在 $x\_{0}$ 处沿 $h$ 有方向导数 $df(x\_{0}, h)$，那么

$$
f(x\_{0}) + df(x\_{0}, h) \leqslant f(x\_{0} + h).
$$

这是单变量凸函数熟知结论的直接应用：凸函数的图像位于其任一切线之上。几何上，这就是"支撑超平面"不等式：$f$ 在 $x\_{0}$ 处的线性化是全局下界。证明的核心正是把 $L$ 在点 $(x, u\_{j}(x), \nabla u(x))$ 处沿 $p$ 方向线性化，用 $L\_{p}$ 乘上梯度差 $\nabla u\_{j} - \nabla u$ 作为下界——弱收敛恰好能让这个线性项消失。

### 2.3 证明的三步：子列抽取、线性化、三项估计

设 $u\_{j} \rightharpoonup u$（$W^{1,q}$），要证 $\liminf\_{j \to \infty} \int\_{\Omega} L(x, u\_{j}(x), \nabla u\_{j}(x))\, dx \geqslant \int\_{\Omega} L(x, u(x), \nabla u(x))\, dx$ [1，§11.2]。

**第一步：找一个好子列。** 由 Rellich-Kondrachov 定理，取子列（仍记作 $\lbraceu\_{j}\rbrace$）使 $u\_{j} \to u$ 于 $L^{q}(\Omega, \mathbb{R}^{N})$；再由 Riesz 定理取子列使 $u\_{j}(x) \to u(x)$ 对几乎处处 $x \in \Omega$ 成立。给定 $\varepsilon > 0$，取紧集 $K \subset \Omega$ 使 $\mathrm{mes}(\Omega \backslash K) < \varepsilon$，且同时满足三条：(1) 在 $K$ 上 $u\_{j} \Rightarrow u$ 一致收敛（Egorov 定理）；(2) $u$ 及 $\nabla u$ 在 $K$ 上连续（Luzin 定理）；(3) 若 $\int\_{\Omega} L(x, u(x), \nabla u(x))\, dx < +\infty$，则 $\int\_{K} L(x, u(x), \nabla u(x))\, dx \geqslant \int\_{\Omega} L(x, u(x), \nabla u(x))\, dx - \varepsilon$（Lebesgue 积分的绝对连续性）；若积分为 $+\infty$，则取 $\int\_{K} L(x, u(x), \nabla u(x))\, dx > \frac{1}{\varepsilon}$。

这一步的思路是"把坏点关进一个小集合"：弱收敛只给 a.e. 收敛，Egorov 定理说去掉一个测度任意小的集合后收敛是一致的；Luzin 定理说可测函数在去掉小测度集后连续；而 $L \geqslant 0$ 保证在小测度集 $\Omega \backslash K$ 上丢掉的积分至多是 $\varepsilon$ 量级——非负性在这里是关键，它让"限制到 $K$ 上"只会低估积分，不会高估。$I(u) = +\infty$ 的情形单独处理：此时只需在 $K$ 上积分超过 $1 / \varepsilon$，下半连续性自动成立。

**第二步：用引理 11.1 线性化。** 因为 $L$ 对 $p$ 凸，对每一点 $x$ 应用引理 11.1，取 $x\_{0} = \nabla u(x)$、$h = \nabla u\_{j}(x) - \nabla u(x)$：

$$
L(x, u\_{j}(x), \nabla u\_{j}(x)) \geqslant L(x, u\_{j}(x), \nabla u(x)) + L\_{p}(x, u\_{j}(x), \nabla u(x)) (\nabla u\_{j}(x) - \nabla u(x)).
$$

在 $K$ 上积分（$L \geqslant 0$ 保证 $I(u\_{j}) \geqslant \int\_{K} L(x, u\_{j}(x), \nabla u\_{j}(x))\, dx$），再把 $L\_{p}(x, u\_{j}(x), \nabla u(x))$ 拆成 $L\_{p}(x, u(x), \nabla u(x))$ 加余项，得到

$$
I(u\_{j}) \geqslant \mathrm{I} + \mathrm{II} + \mathrm{III},
$$

其中 $\mathrm{I} = \int\_{K} L(x, u\_{j}(x), \nabla u(x))\, dx$，$\mathrm{II} = \int\_{K} L\_{p}(x, u(x), \nabla u(x)) (\nabla u\_{j}(x) - \nabla u(x))\, dx$，$\mathrm{III} = \int\_{K} (L\_{p}(x, u\_{j}(x), \nabla u(x)) - L\_{p}(x, u(x), \nabla u(x))) (\nabla u\_{j}(x) - \nabla u(x))\, dx$。

**第三步：三项各有去处。** $\mathrm{I} \to \int\_{K} L(x, u(x), \nabla u(x))\, dx$：在 $K$ 上 $u\_{j} \Rightarrow u$ 一致收敛，而 $L$ 连续，积分取极限即可。$\mathrm{II} \to 0$：由 (2)，$L\_{p}(x, u(x), \nabla u(x)) \in L^{\infty}(K)$，乘上特征函数 $\chi\_{K}$ 后属于 $L^{\infty}(\Omega) \subset L^{q'}(\Omega)$，正是检验 $\nabla u\_{j} \rightharpoonup \nabla u$ 于 $L^{q}(\Omega, \mathbb{R}^{nN})$ 的合法测试函数，所以 $\mathrm{II} = \lim\_{j \to \infty} \int\_{K} L\_{p}(x, u(x), \nabla u(x)) (\nabla u\_{j}(x) - \nabla u(x))\, dx = 0$。$\mathrm{III} \to 0$：弱收敛列有界，$\lVert \nabla u\_{j} - \nabla u \rVert\_{1} \leqslant C\_{1} (\lVert \nabla u\_{j} - \nabla u \rVert\_{q}) \leqslant C\_{2}$；而在 $K$ 上 $L\_{p}(x, u\_{j}(x), \nabla u(x)) \Rightarrow L\_{p}(x, u(x), \nabla u(x))$ 一致收敛，两者相乘再积分趋于零。

三项合起来：$\liminf\_{j \to \infty} I(u\_{j}) \geqslant \int\_{K} L(x, u(x), \nabla u(x))\, dx \geqslant I(u) - \varepsilon$。$\varepsilon > 0$ 任意，即得 $\liminf\_{j \to \infty} I(u\_{j}) \geqslant I(u)$。

这个证明值得反复读：它把弱下半连续性拆成三件各有分工的事——紧性（第一步）管 $u$ 本身的收敛，凸性（第二步）把非线性问题线性化，对偶配对（第三步）让线性项在弱收敛下消失。例 11.2 的紧性论证是同一思路在低阶项上的版本。

### 2.4 注 11.1 与 Carathéodory 放宽

**注 11.1** 值得注意的是定理中没有上方增长性限制：只涉及下半连续性，没有上方的增长性条件无非可能出现 $u \in W^{1,q}(\Omega)$ 使 $I(u) = +\infty$，但这不影响下半连续性的讨论 [1，§11.2，注 11.1]。换句话说，定理允许泛函取 $+\infty$——下半连续性只关心"值不能突然掉下去"，值跳到 $+\infty$ 是允许的。这正是直接方法需要的：极小化序列的泛函值有界，极限的泛函值可以是有限的；个别点取 $+\infty$ 不妨碍论证。

另外，利用 Carathéodory 函数的概念，假设 (1) 可以换成 (1')：对 a.e. $(x, u)$，$p \mapsto L(x, u, p)$ 可微，且 $L$ 连同 $L\_{p}$ 都是 Carathéodory 函数 [1，§11.2]。也就是说，$L$ 关于 $(x, u)$ 只需可测、关于 $p$ 连续就够了，$C^{1}$ 的光滑性不是本质的。这对应用很重要：分段定义的被积函数、带开关的控制问题，都落在这个放宽后的框架里。

## 三、一个存在性定理：直接方法合龙

### 3.1 定理 11.3：弱下半连续性加强制性

有了 Tonelli-Morrey 定理，直接方法的两块拼图就齐了：弱下半连续性管"极限是极小元"，强制性管"极小化序列有界、从而有弱收敛子列"。原书把它们拼成存在性定理 [1，§11.3]：

**定理 11.3（极值的存在性）** 设 $\Omega \subset \mathbb{R}^{n}$ 有界可测，$u\_{0} \in W^{1,q}(\Omega, \mathbb{R}^{N})$，$1 < q < \infty$。又设：(1) $L, L\_{p}$ 都是 Carathéodory 函数；(2') 存在 $a \in C(\bar{\Omega})$，$b > 0$，使 $L(x, u, p) \geqslant -a(x) + b |p|^{q}$ 对一切 $(x, u, p) \in \Omega \times \mathbb{R}^{N} \times \mathbb{R}^{nN}$ 成立；(3) 对一切 $(x, u) \in \Omega \times \mathbb{R}^{N}$，$p \mapsto L(x, u, p)$ 是凸的。则泛函 $I(u) = \int\_{\Omega} L(x, u(x), \nabla u(x))\, dx$ 在 $u\_{0} + W\_{0}^{1,q}(\Omega, \mathbb{R}^{N})$ 上达到极小值 [1，§11.3，定理 11.3]。

证明分两步。第一步，条件 (2') 与定理 11.2 的条件 (2) 虽然不尽相同，但用 $I + \int\_{\Omega} a(x)\, dx$ 代替 $I$ 就化归过去了：加上一个与 $u$ 无关的常数不改变极小元，也不改变下半连续性；再对空间 $W\_{0}^{1,q}(\Omega, \mathbb{R}^{N})$ 应用 Tonelli-Morrey 定理，$I$ 是序列弱下半连续的。第二步，$I$ 是强制的：当 $\lVert u \rVert\_{1,q} \to \infty$ 时 $I(u) \to +\infty$。事实上，对一切 $v \in W\_{0}^{1,q}(\Omega, \mathbb{R}^{N})$，由 Poincaré 不等式，存在 $\alpha, \beta > 0$ 使

$$
I(u\_{0} + v) \geqslant -\int\_{\Omega} a(x)\, dx + b \int\_{\Omega} |\nabla (u\_{0} + v)|^{q}\, dx \geqslant \alpha \lVert v \rVert\_{1,q}^{q} - \beta.
$$

直接方法的收官论证至此可以一句话写完：取极小化序列 $\lbraceu\_{j}\rbrace \subset u\_{0} + W\_{0}^{1,q}$ 使 $I(u\_{j}) \to \inf I$；强制性给出 $\lbraceu\_{j}\rbrace$ 在自反空间 $W^{1,q}$（$1 < q < \infty$）中有界，从而有子列弱收敛到某个 $u$；弱下半连续性给出 $I(u) \leqslant \liminf I(u\_{j}) = \inf I$，故 $I(u) = \inf I$，极小元存在。注意 $q = 1$ 被排除在外：$W^{1,1}$ 不是自反空间，有界序列未必有弱收敛子列——定理 11.2 对 $q = 1$ 仍成立（弱下半连续性不依赖自反性），但存在性定理需要 $1 < q < \infty$。

### 3.2 例子：Poisson 方程有广义解

作为应用，原书断言 Poisson 方程有广义解：给定有界区域 $\Omega \subset \mathbb{R}^{n}$ 与 $f \in L^{2}(\Omega)$，存在 $u \in H\_{0}^{1}(\Omega)$ 满足 $-\Delta u = f$。理由是泛函

$$
I(u) = \int\_{\Omega} \left(\frac{1}{2} |\nabla u|^{2} - f u\right) dx
$$

有极小值 [1，§11.3]。极小元满足的 Euler-Lagrange 方程正是 Poisson 方程的弱形式：对一切 $\varphi \in H\_{0}^{1}(\Omega)$，$\int\_{\Omega} \nabla u \cdot \nabla \varphi\, dx = \int\_{\Omega} f \varphi\, dx$。

此处要补一个原书略写的细节，读的时候不要滑过去：这个泛函的线性项 $-f u$ 关于 $u$ 线性，逐点下界 (2') 对它并不成立——固定 $x$ 与 $p$，让 $u \to \pm\infty$，$L = \frac{1}{2} |p|^{2} - f u$ 可以趋向 $-\infty$，不可能被 $-a(x) + b |p|^{q}$ 从下方控制。正确的读法是把证明拆开：二次项提供强制性与弱下半连续性，线性项按例 11.1 单独处理（有界线性泛函弱连续），强制性在积分层面由 Poincaré 不等式与 Young 不等式得到：$I(u) \geqslant \frac{1}{2} \lVert \nabla u \rVert\_{2}^{2} - \lVert f \rVert\_{2} \lVert u \rVert\_{2} \geqslant \alpha \lVert u \rVert\_{H\_{0}^{1}}^{2} - \beta$。原书把这一步压缩成了一句"由定理 11.3"，初读容易以为 (2') 可以直接套用，实则需要这个拆分。这是本讲转写稿中标注的一处按语，也是全讲最值得留意的"略写"。

这个例子是直接方法的样板：一个线性 PDE 的解的存在性，被归结为一个变分问题的极小元存在性，而后者又被归结为弱下半连续性加强制性。第六讲的多重积分变分问题、第八讲的 Pohozaev 恒等式，至此都有了存在性理论的支撑。

## 四、拟凸性：凸性是不是必要的

### 4.1 动机：行列式不是凸的，却处处出现

§11.4（原书标题带一颗星，表示选读）追问：$L$ 对 $p$ 的凸性假设是不是必须的？动机来自 Jacobi 行列式 $\det\left(\frac{\partial u^{i}}{\partial x\_{j}}\right)$：它有明确的几何意义（体积元的伸缩率）与力学意义（弹性体的局部体积变化），当 $\Omega \subset \mathbb{R}^{n}$、$u = (u^{1}, u^{2}, \dots, u^{n})$、$\Omega \to \mathbb{R}^{n}$ 时，含 Jacobi 行列式的 Lagrange 函数在几何与力学中经常出现。例如 $f \in C(\mathbb{R}^{1}, \mathbb{R}^{1})$ 是凸函数，$L: \mathbb{R}^{n^{2}} \to \mathbb{R}^{1}$，$A \mapsto L(A) = f(\det(A))$，其中 $A \in \mathbb{R}^{n^{2}}$，但 $L$ 对 $p$ 不是凸的 [1，§11.4]。弹性力学里 $f(\det A)$ 型的能量密度是标准对象：它惩罚体积的过度压缩或膨胀，却不是凸函数——Tonelli-Morrey 定理管不了它，但它对应的泛函在很多情形下仍有极小元。所以凸性很可能不是必要的，真正必要的条件应该比凸更弱。

### 4.2 一维情形的必要性：帐篷函数

先看 $L$ 只依赖于 $p$、且 $n = 1$ 的简单情形。设 $I(u) = \int\_{J} L(u'(t))\, dt$ 在 $W^{1,\infty}(J)$ 上序列弱星下半连续，即 $u\_{j} \rightharpoonup^{\ast} u$（$W^{1,\infty}(J, \mathbb{R}^{N})$）蕴含 $\liminf I(u\_{j}) \geqslant I(u)$。不妨设 $J = (0, 1)$。对任意 $\eta \in \mathbb{R}^{N}$、$\lambda \in (0, 1)$，取帐篷函数 $\varphi$：它在 $\lbrack 0, \lambda)$ 上是 $t (1 - \lambda) \eta$，在 $\lbrack \lambda, 1)$ 上是 $(1 - t) \lambda \eta$——图像是一顶帐篷，在 $t = 0$ 与 $t = 1$ 处为零，在 $t = \lambda$ 处达到顶点。则 $\varphi \in W\_{0}^{1,\infty}(J)$。把它周期延拓到全直线，令 $\varphi\_{m}(t) = \frac{1}{m} \varphi(m t)$：这是把帐篷压缩 $m$ 倍、复制 $m$ 个周期拼在 $\lbrack 0, 1 \rbrack$ 上。

对任意 $u\_{0}, p\_{0} \in \mathbb{R}^{N}$，作仿射函数 $u(t) = u\_{0} + p\_{0} t$ 与序列 $u\_{m}(t) = u(t) + \varphi\_{m}(t)$。直接估计：$|u\_{m}(t) - u\_{m}(s)| \leqslant \sup\_{t \leqslant \theta \leqslant s} |\varphi'(m \theta)| |t - s|$，即 $|u\_{m}|\_{1,\infty} \leqslant \lVert \varphi' \rVert\_{L^{\infty}(J)}$，而且 $u\_{m} \to u$ 于 $L^{\infty}(J)$。再利用 $\dot{\varphi}\_{m}(t) = \varphi'(m t)$、$\varphi \in W\_{0}^{1,\infty}(J, \mathbb{R}^{N})$ 以及平均值 $\bar{\varphi'} = 0$，按第九讲例 9.3 可见 $\varphi'\_{m} \rightharpoonup^{\ast} 0$ 于 $L^{\infty}(J)$。对偶空间的表示（$\forall \xi \in (W^{1,1}(J, \mathbb{R}^{N}))^{\ast}$ 有 $\xi = (\xi\_{0}, \xi\_{1}) \in L^{1}(J, \mathbb{R}^{2N})$）给出 $\langle \xi, u\_{m} - u \rangle = \int\_{J} \lbrack \xi\_{0} (u\_{m} - u) + \xi\_{1} D(u\_{m} - u) \rbrack dt \to 0$，即 $u\_{m} \rightharpoonup^{\ast} u$ 于 $W^{1,\infty}(J, \mathbb{R}^{N})$ [1，§11.4]。

关键是算 $I(u\_{m})$：$I(u) = \int\_{J} L(p\_{0})\, dt = L(p\_{0})$，而由 $\varphi$ 的周期性，$I(u\_{m}) = \int\_{J} L(p\_{0} + \varphi'\_{m}(t))\, dt = \frac{1}{m} \int\_{mJ} L(p\_{0} + \varphi'(t))\, dt = \int\_{J} L(p\_{0} + \varphi'(t))\, dt$，与 $m$ 无关。若 $I$ 序列弱下半连续，$\liminf I(u\_{m}) \geqslant I(u)$ 便推出

$$
\int\_{J} L(p\_{0} + \varphi'(t))\, dt \geqslant L(p\_{0}).
$$

这个不等式就是一维情形的必要条件：泛函在"高频小振幅振荡"下的平均值，不能低于仿射函数的能量。取 $\xi\_{1} = \xi + (1 - \lambda) \eta$、$\xi\_{2} = \xi - \lambda \eta$（则 $\xi = \lambda \xi\_{1} + (1 - \lambda) \xi\_{2}$），上面的不等式化为 $L(\xi) \leqslant \lambda L(\xi\_{1}) + (1 - \lambda) L(\xi\_{2})$——正是凸性。也就是说，在 $n = 1$ 时，序列弱星下半连续性迫使 $L$ 凸；凸性不仅是充分的，还是必要的。

### 4.3 定理 11.4：高维的必要条件

把帐篷函数的构造推广到高维，就得到 [1，§11.4，定理 11.4]：

**定理 11.4** 设 $\Omega \subset \mathbb{R}^{n}$ 是一个区域，$L \in C(\Omega, \mathbb{R}^{nN})$。如果 $I(u) = \int\_{\Omega} L(\nabla u(x))\, dx$ 在 $W^{1,\infty}(\Omega, \mathbb{R}^{N})$ 上是弱星序列下半连续的，即 $u\_{j} \rightharpoonup^{\ast} u$（$W^{1,\infty}(\Omega, \mathbb{R}^{N})$）蕴含 $\liminf I(u\_{j}) \geqslant I(u)$，那么对任意立方砖 $D \subset \bar{D} \subset \Omega$、任意 $A\_{0} \in \mathbb{R}^{nN}$（$n \times N$ 矩阵），有

$$
\int\_{D} L(A\_{0} + \nabla \varphi(x))\, dx \geqslant L(A\_{0}) \mathrm{mes}(D), \qquad \forall \varphi \in W\_{0}^{1,\infty}(D, \mathbb{R}^{N}).
$$

证明分两步。第一步，把一维的帐篷推广成高维的"棋盘"：不妨设 $D = \lbrack 0, 1 \rbrack^{n}$ 是单位立方砖，对任意 $k \in \mathbb{N}$，把 $D$ 作 $2^{k}$ 等分，$D = \bigcup\_{l=1}^{2^{kn}} D\_{l}^{k}$，其中 $D\_{l}^{k}$ 是边长 $2^{-k}$、中心在 $c\_{l}^{k} = 2^{-k} (y\_{1}^{l} + \frac{1}{2}, y\_{2}^{l} + \frac{1}{2}, \dots, y\_{n}^{l} + \frac{1}{2})$ 的子立方砖，格点 $(y\_{1}^{l}, \dots, y\_{n}^{l})$ 遍历 $(0, 1, 2, \dots, 2^{k} - 1)^{n}$。对任意 $v \in W\_{0}^{1,\infty}(D, \mathbb{R}^{N})$，把它周期扩张到 $\mathbb{R}^{n}$，令 $w\_{k}(x) = \frac{1}{2^{k}} v(2^{k} (x - c\_{l}^{k}))$（$x \in D\_{l}^{k}$）。则 $\nabla w\_{k}(x) = \nabla v(2^{k} (x - c\_{l}^{k}))$，且 $w\_{k} \to 0$ 于 $L^{\infty}(D, \mathbb{R}^{N})$、$\nabla w\_{k} \rightharpoonup^{\ast} 0$ 于 $L^{\infty}(D, \mathbb{R}^{N})$。第二步，定义 $u\_{k}(x) = A\_{0} x + w\_{k}(x)$（在 $D$ 外令 $w\_{k} = 0$），则 $u\_{k} \rightharpoonup^{\ast} u = A\_{0} x$。于是 $\mathrm{mes}(\Omega) L(A\_{0}) = I(u) \leqslant \liminf I(u\_{k})$，而直接计算 $I(u\_{k}) = \int\_{D} L(A\_{0} + \nabla v(x))\, dx + L(A\_{0}) \mathrm{mes}(\Omega \backslash D)$——每个小立方砖上的积分换元后都等于 $\int\_{D} L(A\_{0} + \nabla v(x))\, dx$ 的 $2^{-kn}$ 倍，求和即得。这就是要证的不等式。

这个构造的本质与一维情形相同：在越来越细的尺度上复制同一个振荡模式，函数本身趋于仿射函数，梯度却在两个（或多个）值之间振荡；弱星下半连续性迫使振荡的平均能量不低于仿射能量。这正是拟凸性的定义。

### 4.4 定义 11.1 与定理 11.5：拟凸性

为此 Morrey 引入函数的**拟凸性**（quasi-convexity）概念 [1，§11.4，定义 11.1]：

**定义 11.1** 函数 $L$ 称为是拟凸的，如果对一切 $A \in \mathbb{R}^{nN}$（$n \times N$ 矩阵）、一切立方砖 $D \subset \mathbb{R}^{n}$、一切 $v \in W\_{0}^{1,\infty}(D, \mathbb{R}^{N})$，有 $\mathrm{mes}(D) L(A) \leqslant \int\_{D} L(A + \nabla v(x))\, dx$。

读法：$L$ 在矩阵 $A$ 处的值，不超过它在 $A$ 附近作任何"零边值振荡"后的平均值。仿射函数 $A\_{0} x$ 是"最省能量"的，任何以它为边界值的振荡都只能增加能量。定理 11.4 说：弱星下半连续性蕴含拟凸性。

反过来，拟凸性加上增长性条件也足以保证弱下半连续性。下列定理的证明很长，原书指到文献 [Da]，pp. 156–167 [1，§11.4]：

**定理 11.5（Morrey-Acerbi-Fusco）** 当 $1 \leqslant p < \infty$ 时，若 $I(u) = \int\_{\Omega} L(\nabla u)\, dx$ 在 $W^{1,p}(\Omega, \mathbb{R}^{N})$ 是序列弱下半连续的（或当 $p = \infty$ 时，是序列弱星下半连续的），则 $L$ 是拟凸的。反过来，添加如下增长性条件：$|L(A)| \leqslant \alpha (1 + |A|)$（$p = 1$）；$-\alpha (1 + |A|^{q}) \leqslant L(A) \leqslant \alpha (1 + |A|^{p})$（$1 \leqslant q < p < \infty$）；$|L(A)| \leqslant \eta(|A|)$（$p = \infty$），其中 $\alpha > 0$ 是常数，$\eta$ 是不减连续函数。若 $L$ 是拟凸的，则当 $1 \leqslant p < \infty$ 时，$I$ 在 $W^{1,p}(\Omega, \mathbb{R}^{N})$ 是序列弱下半连续的（或当 $p = \infty$ 时，是序列弱星下半连续的） [1，§11.4，定理 11.5]。

于是拟凸性是弱下半连续性的"正确"条件：凸性只是它的充分条件，不是必要条件。§11.2 的 Tonelli-Morrey 定理是这个定理在凸情形下的初等版本——证明短得多，只用了引理 11.1 的一阶不等式；而拟凸情形的证明需要测度论工具（Young 测度），原书略去。

### 4.5 哪些函数是拟凸的：Jensen 不等式与行列式

若 $L$ 是凸函数，则 $L$ 必是拟凸函数。证明用 Jensen 不等式：设 $f: \mathbb{R}^{1} \to \mathbb{R}^{1}$ 是凸的，$u \in L^{1}(\Omega)$，则 $f\left(\frac{1}{\mathrm{mes}(\Omega)} \int\_{\Omega} u(x)\, dx\right) \leqslant \frac{1}{\mathrm{mes}(\Omega)} \int\_{\Omega} f(u(x))\, dx$。对 $p \mapsto L(p)$ 凸的情形，取 $u(x) = p + \nabla \varphi(x)$：因为 $\varphi \in W\_{0}^{1,\infty}$，散度定理给出 $\int\_{D} \nabla \varphi(x)\, dx = 0$，于是 $L(p) = L\left(\mathrm{mes}(D)^{-1} \int\_{D} (p + \nabla \varphi(x))\, dx\right) \leqslant \mathrm{mes}(D)^{-1} \int\_{D} L(p + \nabla \varphi(x))\, dx$ [1，§11.4]。关键一步是 $\int\_{D} \nabla \varphi = 0$：零边值的振荡平均为零，Jensen 不等式才能把 $L$ 作用在平均值上。

值得注意的是当 $n = 1$ 或 $N = 1$ 时，拟凸等于凸 [1，§11.4]。$n = 1$ 的情形就是 4.2 节的帐篷论证：拟凸条件代入帐篷函数直接给出凸性不等式。$N = 1$、$n > 1$ 的情形用"层状"构造：沿 $x\_{1}$ 方向复制帐篷，$u\_{k}(x) = \eta k^{-1} \varphi(k x\_{1})$，梯度只取两个值 $(1 - \lambda) \eta$ 与 $-\lambda \eta$；再用 $v\_{k}(x) = \eta \min \lbrace k^{-1} \varphi(k x\_{1}), \mathrm{dist}(x, \partial D) \rbrace$ 把它截断成零边值函数，坏掉的集合（$\nabla u\_{k} \ne \nabla v\_{k}$ 的地方）测度趋于零，积分的绝对连续性补上差额，同样得到凸性不等式。

然而存在不是凸的拟凸函数。例如矩阵的行列式 $A \mapsto \det(A)$ [1，§11.4]。原书只就 $N = n = 2$ 验证：设 $A = (a\_{ij})$，$P = (p\_{j}^{i})$，$L(P) = \det(P)$。因为 $\det(\nabla \varphi) = \partial\_{1} (\varphi\_{1} \partial\_{2} \varphi\_{2}) - \partial\_{2} (\varphi\_{1} \partial\_{1} \varphi\_{2})$——行列式是散度形式，积分后只剩边界项——所以 $\int\_{D} \det(\nabla \varphi)\, dx = 0$ 对一切 $\varphi \in W\_{0}^{1,\infty}(D)$ 成立。再展开 $\det(A + \nabla \varphi)$：$\mathrm{mes}(D)^{-1} \int\_{D} \det(A + \nabla \varphi(x))\, dx = \mathrm{mes}(D)^{-1} \int\_{D} \lbrack \det(A) + \det(\nabla \varphi(x)) + a\_{11} \partial\_{2} \varphi\_{2} + a\_{22} \partial\_{1} \varphi\_{1} - a\_{12} \partial\_{1} \varphi\_{2} - a\_{21} \partial\_{2} \varphi\_{1} \rbrack dx = \det(A)$——交叉项都是散度，积分为零；$\det(\nabla \varphi)$ 一项积分为零；只剩 $\det(A)$。于是 $\det$ 满足拟凸不等式（取等号）。这类积分只依赖边值的被积函数称为"零 Lagrange 量"（null Lagrangian），行列式是最重要的例子。§11.4 开头的 $f(\det A)$（$f$ 凸）也是拟凸的：Jensen 不等式与 $\int\_{D} \det(\nabla \varphi) = 0$ 联手给出结论——这正是弹性力学能量密度的标准构造。

### 4.6 秩 1 凸与 Legendre-Hadamard 条件

回忆第六讲判定弱极小点 $u\_{0}$ 的 Legendre-Hadamard 条件：$L\_{p\_{\alpha}^{j} p\_{\beta}^{k}}(x, u\_{0}(x), \nabla u\_{0}(x)) \pi\_{\alpha}^{j} \pi\_{\beta}^{k} \geqslant 0$ 对一切 $\pi \in \mathbb{R}^{n \times N}$、$\mathrm{rank}(\pi) = 1$ 成立。它与凸性有关系：如果对一切 $(x, u)$，$p \mapsto L(x, u, p)$ 是凸的，并且 $L \in C^{2}$，那么对任意 $u$，Legendre-Hadamard 条件成立 [1，§11.4]。但反过来，Legendre-Hadamard 条件并不要求 $L$ 对所有 $n \times N$ 矩阵凸，只要求它对秩 1 的矩阵凸。满足

$$
L(\lambda B + (1 - \lambda) C) \leqslant \lambda L(B) + (1 - \lambda) L(C), \qquad \forall \lambda \in \lbrack 0, 1 \rbrack, \; \forall B, C \in M^{n \times N}, \; \mathrm{rank}(B - C) = 1
$$

的 Lagrange 函数 $L$ 称为**秩 1 凸**的 [1，§11.4]。

各种凸性之间的关系如下：凸 ⟹ 拟凸 ⟹ 秩 1 凸；当 $n = 1$ 或 $N = 1$ 时，最后一个箭头反向，三个概念重合 [1，§11.4]。秩 1 凸是最弱的：它只检验沿秩一方向的凸性——而秩一方向恰是"层状振荡"（laminate）能达到的方向：梯度在两个只差一个秩一矩阵的值之间跳动，正是 4.2 节帐篷函数与 4.5 节层状构造的模式。所以这条链的每一环都有振荡构造对应：凸性排除一切振荡，拟凸性排除一切零边值振荡，秩 1 凸只排除层状振荡。

原书没有追问秩 1 凸是否反过来蕴含拟凸；这正是 Morrey 猜想，1992 年 Šverák 用高维矩阵上的反例否定了它，而 $2 \times 2$ 的情形至今仍是开问题。知道这条链在一般情形下是严格的，就能理解为什么存在性理论停在拟凸性：秩 1 凸不够，凸性又太强，拟凸恰好是弱下半连续性的充要条件。

### 4.7 定理 11.6：更一般的存在性定理

借助于 Morrey-Acerbi-Fusco 定理，原书给出更一般的存在性定理 [1，§11.4，定理 11.6]：

**定理 11.6** 设 $L: M^{n \times N} \xrightarrow{C} \mathbb{R}^{1}$ 拟凸，并存在常数 $C\_{2} > C\_{1} > 0$ 使 $C\_{1} |A|^{p} \leqslant L(A) \leqslant C\_{2} (1 + |A|^{p})$（$1 < p < \infty$）。又设 $v \in W^{1,p}(\Omega, \mathbb{R}^{N})$，则在 $E = W\_{v}^{1,p} = \lbrace u \in W^{1,p}(\Omega, \mathbb{R}^{N}) \mid u|\_{\partial\Omega} = v|\_{\partial\Omega} \rbrace$ 中，$I(u) = \int\_{\Omega} L(\nabla u(x))\, dx$ 达到极小值。

与定理 11.3 对照：凸性换成拟凸性，下界 (2') 换成双边 $p$ 次增长条件，容许集从 $u\_{0} + W\_{0}^{1,q}$（零边值）换成 $W\_{v}^{1,p}$（给定的非零边值 $v$）。弹性力学里边值非零是常态——物体边界被给定位移——定理 11.6 正是为这种问题准备的。至此，直接方法的存在性理论在确定性一侧基本完成：极小元存在，剩下的事是它的正则性与 Euler-Lagrange 方程——那是下一阶段的课题。

## 五、两本书中的对应物

### 5.1 Øksendal：Itô 等距、HJB 验证定理与最优停时

**有界线性泛函弱连续：Itô 等距。** 例 11.1 的论证里，线性项"免费"弱连续，因为弱收敛的定义就是一切有界线性泛函收敛。随机分析里最常用的有界线性算子是 Itô 积分：Itô 等距 $E\left[\left(\int\_{0}^{T} f\, dB\right)^{2}\right] = E\left[\int\_{0}^{T} f^{2}\, dt\right]$ 说 $f \mapsto \int f\, dB$ 是 $L^{2}$（容许被积函数空间）到 $L^{2}(\Omega)$ 的等距，从而是有界线性算子 [2，§3.1]。于是被积函数列 $f\_{n} \rightharpoonup f$ 时，随机积分 $\int f\_{n}\, dB \rightharpoonup \int f\, dB$ 弱收敛——与例 11.1 的线性项逐字平行。更一般地，随机控制里的运行收益 $E\left[\int\_{0}^{T} f(t, X(t), u(t))\, dt\right]$ 对控制的线性部分，同样由弱连续性处理；非线性部分才需要凸性或紧性——与 §11.2 的分工完全一致。

**存在性定理的随机版本：HJB 验证定理。** Øksendal 第 11 章的随机控制问题里，值函数 $\Phi$ 满足 Hamilton-Jacobi-Bellman 方程 [2，§11.2]。定理 11.2.1（HJB (I)）说值函数满足 $\partial\_{t} \Phi + \sup\_{v} \lbrace f + \mathcal{L}^{v} \Phi \rbrace = 0$；定理 11.2.2（HJB (II)，验证定理的逆）说：任何满足不等式 $F^{v} + \mathcal{L}^{v} \phi \leqslant 0$ 与边界条件的光滑函数 $\phi$ 都是值函数的上界，而使等式成立的控制 $u\_{0}$ 就是最优的 [2，§11.2，定理 11.2.1、定理 11.2.2]。对照本讲的定理 11.3：确定性一侧用"弱下半连续性加强制性"证明极小元存在，随机一侧用"HJB 方程加验证定理"证明最优控制存在——值函数先定义为下确界（$\Phi = \inf\_{u} J^{u}$），验证定理再给出下确界被取到的条件。两种存在性理论的逻辑骨架是同一个：先取极小化序列（或下确界），再证极限（或候选控制）达到它。当控制问题自守（系数与运行收益不显含时间），最优轨道上的 Hamilton 量沿轨道守恒——这是第八讲推论 8.2 与第五讲定理 5.1 在随机控制里的对应物，本讲补上另一半：存在性本身在随机一侧由 HJB 验证定理担保。

**最优停时：值函数作为上确界。** Øksendal 第 10 章的最优停时问题里，值函数定义为对一切停时取上确界，$\Phi(x) = \sup\_{\tau} E^{x}[\cdots]$ [2，第 10 章]。上确界是否被某个停时取到，与本讲的极小元存在性是同一个问题换了符号：Snell 包络的构造相当于"取极大化序列再证收敛"，而值函数的下半连续性（这里是上半连续性）决定了最优停时是否存在。金融里的美式期权定价正是这个问题的实例：美式看跌期权的价值是 Snell 包络，提前行权边界的存在性背后，站着与定理 11.3 同构的论证。

**Girsanov 定理：测度变换下的不变性。** Øksendal §8.6 的 Girsanov 定理说：改变扩散过程的漂移系数，相当于在路径空间上换一个等价概率测度；Brownian 运动在新测度下仍是 Brownian 运动（带漂移修正）[2，§8.6]。对照 §11.4 的语言：Girsanov 变换是一族作用在路径空间上的变换，它保持的不是泛函 $I$ 的数值，而是过程的鞅结构——在等价测度变换下，随机积分的 Itô 结构、二次变差、鞅表示定理的形式全部不变。第八讲的对照（等价测度变换下无套利结构不变）在这里多了一层：定理 11.5 的增长性条件在随机一侧对应 Novikov 条件——没有它，Girsanov 变换的指数鞅可能只是局部鞅而非真鞅，测度变换就失效；正如没有增长性条件，拟凸性推不出弱下半连续性。两边的"增长性条件"扮演着同样的角色：防止能量（或指数矩）在无穷远处失控。

### 5.2 Nualart：Malliavin-Sobolev 空间与行列式

**定理 11.1 的机制在 Wiener 空间上。** Nualart 的 Malliavin-Sobolev 空间 $D^{1,p}$ 是光滑泛函在范数 $\lVert F \rVert\_{1,p}^{p} = E[\,|F|^{p}\,] + E[\,\lVert DF \rVert\_{H}^{p}\,]$ 下的闭包 [3，§1.2]。范数是凸连续函数，按定理 11.1 的机制，它关于弱收敛自动下半连续——$D$ 算子闭、$D^{1,p}$ 是 Banach 空间、Malliavin 导数可由光滑泛函逼近，这些结论的根子上都是同一个凸性论证：下方水平集（闭球）凸，从而弱闭。第十讲的 Sobolev 空间 $W^{1,q}$ 与这里的 $D^{1,p}$ 是同一思想在不同底空间上的化身：一个在 $\mathbb{R}^{n}$ 上，一个在 Wiener 空间上；弱下半连续性在两边都是存在性理论的入口。

**行列式的随机化身：Malliavin 矩阵。** §11.4 的主角是行列式 $\det(A)$：它不是凸函数，却是拟凸的。随机一侧的行列式是 **Malliavin 矩阵** $\gamma\_{F} = (\langle DF^{i}, DF^{j} \rangle\_{H})$ 的行列式：$F$ 的律有密度当且仅当 $\det \gamma\_{F} > 0$ a.s.，密度的光滑性则由 $(\det \gamma\_{F})^{-1}$ 的可积性控制 [3，§2.1]。行列式在这里同样不是凸函数——$\det$ 关于矩阵变量既不凸也不凹——但它通过分部积分公式进入分析：$E[\partial\_{i} \phi(F)] = E[\phi(F) H\_{i}]$，其中权重 $H\_{i}$ 由 $\gamma\_{F}^{-1}$ 构造。§11.4 里 $\det(\nabla \varphi)$ 是散度形式、积分后只剩边界项；Nualart 里 $\det \gamma\_{F}$ 是分部积分的权重、决定密度是否存在。两边的行列式都绕开了凸性，走的都是"积分恒等式"这条路。

**随机流的 Jacobi 行列式。** Nualart §2.3.1 中，SDE 的解关于初值的 Jacobi 矩阵 $Y(t) = \partial X(t, x\_{0}) / \partial x\_{0}$ 满足以 $\nabla A$、$\nabla B$ 为系数的线性 SDE（式 (2.57)），Malliavin 导数与它由分解式 $D\_{s} X\_{t} = Y(t)\, Y(s)^{-1} A(X\_{s})$ 联系起来 [3，§2.3.1，式 (2.56)、(2.57)]。流的 Jacobi 行列式 $\det Y(t)$ 满足 Liouville 型方程，出现在随机换元公式中——这正是 §11.4 开头 $f(\det A)$ 例子在随机一侧的化身：行列式本身不是凸函数，却通过流的换元恒等式进入分析。本系列 M2 里程碑的 Malliavin 权重法正是这条线的终点：先对最优轨迹求导（经典一侧用 Jacobi 场与 Noether 流，随机一侧用 $D$ 与 $Y$），再由分部积分把导数变成可计算的权重。

## 六、小结与自测习题

**小结。**（1）§11.1：下半连续性等价于下方水平集闭；Mazur 定理给出凸集的弱闭等于强闭；定理 11.1 由此得到凸泛函的序列下半连续性等价于序列弱下半连续性；例 11.1（Dirichlet 能量加线性项）与例 11.2（$q$ 次增长加低阶项，$r < q^{\ast}$ 时紧性补位）是两种基本情形。（2）§11.2：Tonelli-Morrey 定理只要求 $L$ 关于 $p$ 凸，就得到变分积分的序列弱下半连续性；引理 11.1 的一阶不等式是证明的核心；证明分三步——Egorov-Luzin 子列抽取、线性化拆成三项、三项各有去处；注 11.1 说明没有上方增长性限制，Carathéodory 条件 (1') 放宽了光滑性要求。（3）§11.3：弱下半连续性加强制性给出极小元存在性（定理 11.3），Poisson 方程的广义解是样板应用（注意原书略写的线性项拆分）。（4）§11.4：行列式的例子说明凸性不是必要的；一维帐篷函数论证给出必要性，定理 11.4 把它推广到高维；拟凸性（定义 11.1）是弱下半连续性的正确条件，Morrey-Acerbi-Fusco 定理（定理 11.5）给出充要性；$n = 1$ 或 $N = 1$ 时拟凸等于凸；$\det$ 是非凸拟凸函数的标准例子；秩 1 凸最弱，与 Legendre-Hadamard 条件对应；定理 11.6 给出拟凸情形的更一般存在性定理。（5）随机对应：Itô 等距是有界线性算子的弱连续性（[2]，§3.1），HJB 验证定理是随机版的存在性定理（[2]，§11.2），最优停时的值函数是上确界的存在性问题（[2]，第 10 章），Malliavin-Sobolev 空间 $D^{1,p}$ 的范数弱下半连续性是定理 11.1 的 Wiener 空间版本（[3]，§1.2），Malliavin 矩阵的行列式是 §11.4 行列式例子的随机化身（[3]，§2.1）。

**第九至十一讲收束。** 三讲走完，直接方法的存在性理论在确定性一侧基本合龙：第九讲提出直接方法——取极小化序列、证它有收敛子列、证极限是极小元；第十讲给出 Sobolev 空间与 Rellich-Kondrachov 紧嵌入，解决"收敛子列从哪里来"；第十一讲给出弱下半连续性的判定（凸性、Tonelli-Morrey、拟凸性），解决"极限为什么是极小元"。三讲的逻辑链是：方法、空间、判定；而判定一节的逻辑链又是：凸性充分（定理 11.1、定理 11.2）、紧性补位（例 11.2 的 $r < q^{\ast}$）、拟凸性充要（定理 11.4、定理 11.5）。下一讲（第十二讲，下一批，下周）将进入新的主题，经典变分部分的存在性理论至此告一段落——往后是极小元的正则性与临界点理论，以及随机变分与最优控制的随机版本，M3 的三臂对照与 M5 的约束最优组合求解器都在这条线上等着。

**习题 1（原书习题 1）** 设对一切 $x \in \Omega$，$(u, p) \mapsto L(x, u, p)$ 是凸的，求证泛函 $I(u) = \int\_{\Omega} L(x, u(x), \nabla u(x))\, dx$ 关于 $u$ 是凸的。

**习题 2（原书习题 2）** 在空间 $W^{1,q}(0, 2\pi)$（$1 \leqslant q < \infty$）中求序列 $\varphi\_{n}(x) = \frac{1}{n} \sin nx$ 的弱极限。

**习题 3（原书习题 3）** 设 $\Omega \subset \mathbb{R}^{n}$ 是有界区域，又设在空间 $W^{1,q}(\Omega)$（$1 \leqslant q < \infty$）中，序列 $\lbraceu\_{j}\rbrace$ 弱收敛，并且 $\lbraceu\_{j}\rbrace$ 几乎处处收敛到一个函数 $u\_{0}$。问 $\lbraceu\_{j}\rbrace$ 是否有子列在 $L^{q}(\Omega)$ 收敛？收敛到什么？$u\_{0}$ 是否在 $W^{1,q}(\Omega)$ 中？

**习题 4（原书习题 4）** 设 $J = (0, 1)$，$\lambda \in (0, 1)$，$\alpha, \beta \in \mathbb{R}^{1}$，$\varphi(x) = \alpha$（$x \in (0, \lambda)$），$\varphi(x) = \beta$（$x \in (\lambda, 1)$）。令 $\varphi\_{n}(x) = \varphi(nx)$。试证：$\varphi\_{n} \rightharpoonup \lambda \alpha + (1 - \lambda) \beta$。

**习题 5（原书习题 5）** 下列泛函是否在对应空间中弱下半连续？(1) 设 $\Phi$ 是单变量的凸函数，$c$ 是有界集 $\bar{\Omega}$ 上的连续函数，$I(u) = \int\_{\Omega} (\Phi(|\nabla u(x)|) + c(x) |u(x)|^{4})\, dx$，$W^{1,4}(\Omega)$。(2) $I(u) = \int\_{\Omega} \lbrack 1 + |\nabla u(x)|^{2} \rbrack^{1/2} dx$，$W^{1,1}(\Omega)$。(3) $I(u) = \int\_{-1}^{1} t^{2} \dot{u}(t)^{2}\, dt$，$H^{1}(-1, 1)$。

**习题 6（自编：范数的弱下半连续性）** 设 $H$ 是 Hilbert 空间，证明 $f(u) = \lVert u \rVert$ 是序列弱下半连续的，并由此说明 $H\_{0}^{1}$ 中的闭球是序列弱闭的。

**习题 7（自编：行列式是秩 1 凸的）** 设 $n = N = 2$，$L(A) = \det A$。证明：沿任意秩一方向 $t \mapsto \det(A + tB)$（$\mathrm{rank}(B) = 1$）是仿射函数，从而 $L$ 是秩 1 凸的；再取 $A = \mathrm{diag}(1, -1)$，$B = \mathrm{diag}(-1, 1)$，说明 $L$ 不是凸函数。

**习题 8（自编：均值-方差组合）** 设 $\Sigma \in \mathbb{R}^{d \times d}$ 对称正定，$\mu \in \mathbb{R}^{d}$，$J(w) = \frac{1}{2} w^{T} \Sigma w - \mu^{T} w$，约束集 $E = \lbrace w \in \mathbb{R}^{d} : 1^{T} w = 1 \rbrace$。用直接方法的语言证明 $J$ 在 $E$ 上达到极小值，并求出极小元。

**参考答案要点。**
1. 对 $u\_{1}, u\_{2}$ 与 $\lambda \in \lbrack 0, 1 \rbrack$，逐点用 $L$ 关于 $(u, p)$ 的凸性：$L(x, \lambda u\_{1} + (1 - \lambda) u\_{2}, \lambda \nabla u\_{1} + (1 - \lambda) \nabla u\_{2}) \leqslant \lambda L(x, u\_{1}, \nabla u\_{1}) + (1 - \lambda) L(x, u\_{2}, \nabla u\_{2})$，积分即得 $I(\lambda u\_{1} + (1 - \lambda) u\_{2}) \leqslant \lambda I(u\_{1}) + (1 - \lambda) I(u\_{2})$。关键是梯度的线性：$\nabla(\lambda u\_{1} + (1 - \lambda) u\_{2}) = \lambda \nabla u\_{1} + (1 - \lambda) \nabla u\_{2}$。
2. 弱极限是 $0$。$\lVert \varphi\_{n} \rVert\_{\infty} \leqslant 1 / n \to 0$，故 $\varphi\_{n} \to 0$ 于 $L^{q}$；$\varphi\_{n}' = \cos nx$，Riemann-Lebesgue 引理给出 $\int\_{0}^{2\pi} \cos nx\, \psi(x)\, dx \to 0$ 对一切 $\psi \in L^{q'}$ 成立，故 $\varphi\_{n}' \rightharpoonup 0$ 于 $L^{q}$；合起来 $\varphi\_{n} \rightharpoonup 0$ 于 $W^{1,q}$。注意弱极限若存在必为 $0$：$L^{q}$ 强收敛的部分已定出极限。
3. 是。Rellich-Kondrachov 定理给出子列 $u\_{j\_{k}} \to u\_{0}$ 于 $L^{q}(\Omega)$——$L^{q}$ 强收敛的极限与 a.e. 收敛的极限一致，故收敛到 $u\_{0}$。$u\_{0} \in W^{1,q}(\Omega)$：设 $\lbraceu\_{j}\rbrace$ 的弱极限为 $u$，则 $u \in W^{1,q}(\Omega)$；a.e. 收敛迫使 $u = u\_{0}$ a.e.，故 $u\_{0}$（作为 $L^{q}$ 等价类）属于 $W^{1,q}(\Omega)$。等价的说法：$W^{1,q}$ 在 $L^{q} \times L^{q}$ 中是闭子空间，弱极限跑不出去。
4. 这是第九讲例 9.3 的机制：周期函数的振荡平均。对 $\psi \in L^{q'}$，把 $\int\_{0}^{1} \varphi(nx) \psi(x)\, dx$ 拆成 $n$ 个长度为 $1 / n$ 的小区间，每段上 $\varphi(nx)$ 的平均趋于 $\lambda \alpha + (1 - \lambda) \beta$，$\psi$ 用连续函数逼近，得到 $\int\_{0}^{1} \varphi(nx) \psi(x)\, dx \to (\lambda \alpha + (1 - \lambda) \beta) \int\_{0}^{1} \psi(x)\, dx$。弱极限是常数 $\lambda \alpha + (1 - \lambda) \beta$。这是 §11.4 帐篷函数论证的一维原型：高频振荡弱收敛到平均值。
5. (1) 不一定——缺一个单调性条件。$p \mapsto \Phi(|p|)$ 凸当且仅当 $\Phi$ 在 $\lbrack 0, \infty)$ 上凸且不减；原书只设 $\Phi$ 凸，未设不减。反例 $\Phi(t) = -t$：此时 $I(u) = \int\_{\Omega} (-|\nabla u| + c |u|^{4})\, dx$，第一项是弱上半连续的，取 $c = 0$ 与一列梯度爆破而弱收敛的 $u\_{j}$，$\liminf I(u\_{j}) < I(u)$。补上"$\Phi$ 不减"后答案为是：第一项由 Tonelli-Morrey 弱下半连续；第二项中 $W^{1,4} \Subset L^{4}$ 紧嵌入（$4 < 4^{\ast}$ 或 $n \leqslant 4$ 时 $4^{\ast} = \infty$），$u\_{j} \to u$ 于 $L^{4}$，$\int\_{\Omega} c |u\_{j}|^{4} \to \int\_{\Omega} c |u|^{4}$，故第二项弱连续——$c$ 变号也不成问题。(2) 是。$L(p) = (1 + |p|^{2})^{1/2}$ 是 $C^{1}$ 凸函数，$L \geqslant 0$，Tonelli-Morrey（$q = 1$）直接适用。补充：$W^{1,1}$ 不是自反空间，弱下半连续性成立，但极小元存在性不能由此得到，定理 11.3 要求 $1 < q < \infty$。(3) 是。$L(t, p) = t^{2} p^{2}$ 对每个 $t$ 关于 $p$ 凸（$t^{2} \geqslant 0$），$C^{1}$ 且 $\geqslant 0$，Tonelli-Morrey（$q = 2$）给出弱下半连续性。补充：权重 $t^{2}$ 在 $0$ 处消失，泛函在 $H^{1}$ 范数下不强制，故不能直接用定理 11.3 得到极小元存在——弱下半连续性与强制性是两件独立的事。
6. 两条路：其一，范数凸且连续，由定理 11.1 直接得序列弱下半连续；其二，对偶表示 $\lVert u \rVert = \sup\_{\lVert v \rVert \leqslant 1} \langle v, u \rangle$，每个 $\langle v, \cdot \rangle$ 弱连续，一族弱连续函数的上确界弱下半连续。闭球 $\lbrace u : \lVert u \rVert \leqslant R \rbrace$ 是 $f$ 的下方水平集，故序列弱闭——这正是强制性估计中"极小化序列有界则有弱收敛子列"的集合版本。
7. $\det(A + tB) = \det A + t\, \mathrm{tr}(\mathrm{adj}(A) B) + t^{2} \det B$，$\mathrm{rank}(B) = 1$ 时 $\det B = 0$，故沿秩一方向是 $t$ 的仿射函数；仿射函数既凸又凹，特别地是秩 1 凸的。取 $A = \mathrm{diag}(1, -1)$、$B = \mathrm{diag}(-1, 1)$：$\det A = \det B = -1$，中点 $\frac{1}{2}(A + B) = 0$，$\det 0 = 0 > \frac{1}{2}(\det A + \det B) = -1$，违反凸性不等式。故 $\det$ 是秩 1 凸而非凸的；结合 §11.4 的计算，它还是拟凸的。
8. 有限维中弱收敛即强收敛，$J$ 连续；$J$ 凸（Hessian $= \Sigma$ 正定）；$E$ 是闭凸集（仿射子空间）；强制性：$J(w) \geqslant \frac{1}{2} \lambda\_{\min}(\Sigma) |w|^{2} - |\mu| |w| \to \infty$（$|w| \to \infty$）。极小化序列有界，从而有收敛子列，极限即极小元——这是定理 11.3 的有限维版本，也是本系列 M5 约束最优组合求解器的存在性理论。Lagrange 条件 $\Sigma w - \mu + \nu 1 = 0$ 给出 $w^{\ast} = \Sigma^{-1} (\mu - \nu 1)$，其中 $\nu = (1^{T} \Sigma^{-1} \mu - 1) / (1^{T} \Sigma^{-1} 1)$ 由约束 $1^{T} w^{\ast} = 1$ 定出；$\Sigma$ 正定保证极小元唯一。

## 参考文献

[1] 张恭庆. 变分学讲义. 北京: 高等教育出版社, 2011. ISBN 978-7-04-031958-3.（第十一讲，pp. 157–170）

[2] Øksendal, B. Stochastic Differential Equations: An Introduction with Applications. 5th edition. Berlin: Springer, 1998.（§3.1、§8.6、第 10 章、§11.2）

[3] Nualart, D. The Malliavin Calculus and Related Topics. 2nd edition. Berlin: Springer, 2006.（§1.2、§2.1、§2.3.1）
