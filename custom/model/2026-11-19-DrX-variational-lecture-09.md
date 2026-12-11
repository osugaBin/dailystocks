# DrX-张恭庆《变分学讲义》第九讲：直接方法——从 Dirichlet 原理的破产到弱收敛的登场

**DrX Quantitative Research** · 2026年11月19日

[第八讲](2026-11-14-DrX-variational-lecture-08.html)以 Noether 定理收束了经典变分部分：对称性生出守恒律，E-L 方程、Hamilton 函数与多重积分 PDE 在恒等式 (8.1) 里合龙。第八讲结尾曾预告第九讲进入随机变分部分——这里要先如实交代一个过渡：第九至十一讲并没有立刻讲随机变分，而是先回头搭建一套现代泛函分析的工具箱——第九讲是直接方法与弱收敛，第十讲是 Sobolev 空间，第十一讲是弱下半连续性。没有这套工具箱，"随机变分问题"连解的存在性都无从谈起：随机情形的极小化序列同样需要紧性与下半连续性，只是空间换成了随机过程的空间。本讲按张恭庆《变分学讲义》第九讲（[1]，pp. 125–138）逐节展开：§9.1 从 Dirichlet 原理的破产讲起，提炼出极小化序列方法的抽象纲领；§9.2 引入弱收敛与 \*弱收敛，把有限维的"坐标收敛"推广到无穷维；§9.3 证明 Banach-Alaoglu 定理与抽象存在定理，并用它验证 Dirichlet 原理；§9.4（带 \* 号的进阶节）用自反空间与 Eberlein-Schmulyan 定理去掉可分性假设。最后一节是两本英文书的对应物：Øksendal 的 Itô 积分构造与 SDE 存在唯一性定理是"完备化"与"压缩不动点"这两种分析套路的随机版本，Nualart 的 Malliavin-Sobolev 空间 $D^{1,p}$ 则是 $H^{1}$ 在 Wiener 空间上的化身。

## 一、Dirichlet 原理与极小化方法

### 1.1 为什么 E-L 方程不够用

前八讲的逻辑是"先写 E-L 方程，再求解"。但 E-L 方程是微分方程：$n = 1$ 时是常微分方程（组），只有特殊情形能求出解析解；$n > 1$ 时是偏微分方程，能把解析解写出来的情形更是少之又少 [1，§9.1]。求解本身不是目的——存在性才是第一问：如果连解是否存在都不知道，求解公式就无从谈起。直接方法把问题倒过来：不先解方程，而是先证明泛函的极小值存在，再由极小点满足 E-L 方程反推解的存在性。这是变分法从"求解的艺术"转向"存在的科学"的转折点，也是现代非线性 PDE 的起点。

### 1.2 Laplace 方程与 Riemann 的赌注

19 世纪电磁学与复变函数论要求解 Laplace 方程的边值问题

$$
\Delta u = 0 \quad \text{在 } \Omega \text{ 中}, \qquad u|\_{\partial\Omega} = \varphi. \tag{9.1}
$$

以及 Poisson 方程

$$
\Delta u = f \quad \text{在 } \Omega \text{ 中}, \qquad u|\_{\partial\Omega} = \varphi. \tag{9.2}
$$

Riemann 保形变换定理是最著名的应用：平面上任意单连通区域 $\Omega$ 都能保形地映到单位圆盘，而证明归结为求解 (9.1)。Riemann 注意到 (9.1) 是 Dirichlet 积分

$$
D(u) = \int\_{\Omega} |\nabla u(x)|^{2}\, dx \tag{9.3}
$$

在 $M = \lbrace u \in C^{1}(\bar{\Omega}) \mid u|\_{\partial\Omega} = \varphi \rbrace$ 上的 E-L 方程——也就是说，(9.1) 的解就是泛函 $D$ 在 $M$ 上的极小点 [1，§9.1]。这个观察开辟了一条新途径：如果一个微分方程是某个泛函的 E-L 方程，就可以把求解 PDE 的问题化归为求泛函极值的问题。反过来，极值问题若有解，PDE 的解就有了。

### 1.3 Dirichlet 原理：一个被普遍相信的"显然"

Riemann 使用了 19 世纪中叶人们普遍相信的 **Dirichlet 原理**：因为 $D$ 有下界，所以"必有"下确界，即"存在" $u$ 使其达到极小值。"理由"是这样的：取一列函数 $\lbrace u\_n \rbrace \subset M$ 使得 $D(u\_n) \to \inf\_{u \in M} D(u)$；因为 $\lbrace u\_n \rbrace$ 是有界的，所以有收敛的子列 $u\_{n\_k} \to u\_0$，这个 $u\_0$ 就是所要的解 [1，§9.1]。

今天的读者一眼就能看出这个论证偷换了两个概念。第一，"有界"不等于"有收敛子列"——这在有限维是对的（Bolzano-Weierstrass 定理），在无穷维是错的。第二，即使子列收敛，也没有论证极限点仍在 $M$ 中、且泛函值真的取到下确界（这需要下半连续性）。Riemann 的论证把有限维分析的直觉直接搬进了函数空间，而函数空间恰恰在"紧性"这一点上与有限维最不一样。

### 1.4 Weierstrass 的反例：下确界存在，极小点没有

1870 年，Weierstrass 用一个一元例子击碎了 Dirichlet 原理。考虑

$$
I(u) = \int\_{-1}^{1} x^{2} u'^{2}\, dx, \qquad M = \lbrace u \in C^{1}\lbrack -1, 1\rbrack \mid u(-1) = -1, \, u(1) = 1 \rbrace.
$$

先看 (1)：$\inf\_{u \in M} I = 0$。显然 $I \geqslant 0$；取一族函数

$$
u\_{\varepsilon} = \frac{\arctan \frac{x}{\varepsilon}}{\arctan \frac{1}{\varepsilon}}, \qquad \forall \varepsilon > 0,
$$

直接求导得 $u\_{\varepsilon}'(x) = \frac{\varepsilon}{x^{2} + \varepsilon^{2}} \big/ \arctan \frac{1}{\varepsilon}$，于是

$$
I(u\_{\varepsilon}) < \int\_{-1}^{1} \frac{\varepsilon^{2}(x^{2} + \varepsilon^{2})^{-1}}{\left(\arctan \frac{1}{\varepsilon}\right)^{2}}\, dx = \frac{2\varepsilon}{\arctan \frac{1}{\varepsilon}} \to 0, \quad \text{当 } \varepsilon \to 0.
$$

这里不等式用的是 $x^{2} \leqslant x^{2} + \varepsilon^{2}$，积分用的是 $\int\_{-1}^{1} \frac{\varepsilon^{2}}{x^{2} + \varepsilon^{2}}\, dx = 2\varepsilon \arctan \frac{1}{\varepsilon}$ [1，§9.1]。所以下确界是 $0$，而且可以任意逼近。

再看 (2)：若 $u\_0$ 是 $I$ 在 $M$ 中的极小点，则 $u\_0' \equiv 0$，从而 $u\_0 = \mathrm{const}$，与边值条件 $u(-1) = -1$、$u(1) = 1$ 矛盾。原书把这一步写得很简略，补上细节：$L = x^{2} u'^{2}$ 的 E-L 方程是 $\frac{d}{dx}(2x^{2} u') = 0$，即 $x^{2} u\_0'(x) = C\_1$（常数）；在 $x = 0$ 处左端为 $0$，故 $C\_1 = 0$，于是 $x \ne 0$ 时 $u\_0'(x) = 0$，由连续性 $u\_0' \equiv 0$。所以极小点不可能存在——下确界 $0$ 达不到。

这个反例值得反复咀嚼：极小化序列 $u\_{\varepsilon}$ 在干什么？当 $\varepsilon \to 0$ 时，$u\_{\varepsilon}$ 越来越陡地从 $-1$ 跳到 $1$，过渡层集中在 $x = 0$ 附近的一个宽度为 $\varepsilon$ 的区间里；它的逐点极限是符号函数 $\mathrm{sgn}(x)$，在 $x = 0$ 处间断，不在 $C^{1}$ 里。也就是说，极小化序列"逃出"了容许函数类 $M$：能量可以任意小，但能量为 $0$ 的函数（常数）不满足边值条件。直接方法的全部困难就浓缩在这里——**极小化序列的极限可能不在原来的空间里**。要修好它，要么扩大空间（把间断的极限也接纳进来，这正是 Sobolev 空间的方向），要么换一个更弱的收敛（极限仍在空间里，只是收敛变弱了，这正是弱收敛的方向）。第九讲同时走这两条路。

### 1.5 抽象纲领：紧性加下半连续性

把 Weierstrass 反例的教训抽象出来。给定拓扑空间 $X$，$f: X \to \mathbb{R}^{1}$ 下方有界，下确界 $m = \inf\_{x \in X} f(x)$，取极小化序列 $\lbrace x\_j \rbrace \subset X$ 使 $f(x\_j) \to m$。在什么条件下 $\lbrace x\_j \rbrace$ 有子列收敛到极小值？原书给出两个条件 [1，§9.1]。记下水平集 $f\_t = \lbrace x \in X \mid f(x) \leqslant t \rbrace$，若

$$
\exists t > m, \text{使得 } f\_t \text{ 是"序列紧"的}, \tag{9.4}
$$

则当 $N$ 充分大时极小化序列的尾巴全落在 $f\_t$ 里，从而有子列 $x\_{j\_k} \to x\_0 \in f\_t$；再要求序列下半连续性

$$
x\_n \to x\_0 \Longrightarrow f(x\_0) \leqslant \underline{\lim}\, f(x\_n),
$$

则 $f(x\_0) \leqslant \lim f(x\_{j\_k}) = m$，而 $f(x\_0) \geqslant m$，故 $f(x\_0) = m$，极小值达到。总结成一句话：**序列下半连续加上某个下水平集被序列紧集包含，则极小值存在。**

有限维情形是这套纲领的样板：对下半连续函数 $f$，只要加上强制性条件

$$
f(x) \to +\infty \quad (\|x\| \to \infty), \tag{9.5}
$$

下水平集就有界闭从而序列紧，极小值存在——这是数学分析课里的标准结论。但无穷维情形完全不同：在无穷维 Hilbert 空间里，模的平方函数 $f(x) = \|x\|^{2}$ 当然是强制的，可它的下水平集 $f\_t = \lbrace x \mid \|x\| \leqslant \sqrt{t} \rbrace$（闭球）在模拓扑下不是序列紧的。例如 $X = L^{2}\lbrack 0, \pi\rbrack$ 中，序列 $\lbrace \sqrt{2t/\pi} \sin nx \rbrace\_{1}^{\infty}$ 全在 $f\_t$ 里（每一项的模都是 $\sqrt{t}$），但任意两项的距离都是 $\sqrt{2t}$，没有收敛子列 [1，§9.1]。高频振荡可以在不增大能量的前提下"躲开"一切收敛——这正是 Weierstrass 反例里过渡层变陡的 $L^{2}$ 版本。

回到 Dirichlet 积分，$C^{1}$ 拓扑两头都不行：一方面 $D(u\_n)$ 有界推不出 $\|u\_n\|\_{C^{1}}$ 有界（Dirichlet 积分只控制一阶导数的 $L^{2}$ 模，不管函数本身的上确界模与导数的上确界模）；另一方面即使 $C^{1}$ 有界，也未必有 $C^{1}$ 收敛子列。所以 $C^{1}(\bar{\Omega})$ 不是验证 Dirichlet 原理的合适空间——空间必须换。出路在下一节：换一个收敛，让有界序列总有收敛子列。

## 二、弱收敛与 \*弱收敛

### 2.1 从"坐标收敛"出发：有限维与无穷维的分水岭

在有限维欧氏空间 $\mathbb{R}^{m}$ 里，"按模收敛"与"按坐标收敛"是一回事：$\|x\_n - x\| = \lbrack \sum\_{i=1}^{m} (x\_i^{n} - x\_i)^{2} \rbrack^{1/2} \to 0$ 当且仅当每个坐标 $x\_i^{n} \to x\_i$。但在无穷维空间里两者分道扬镳 [1，§9.2]。在 $l^{2}$ 空间里，$x\_n = (\xi\_1^{n}, \xi\_2^{n}, \cdots)$ 按坐标收敛到 $x$ 是指每个 $x\_i^{n} \to x\_i$；取 $\xi\_i^{n} = \delta\_{in}$（第 $n$ 个标准基向量 $e\_n$），则 $x\_n$ 按坐标收敛到 $0$，但 $\|x\_n\| = 1$ 不趋于 $0$，它不模收敛到任何元素——质量沿着坐标轴"逃向无穷远"，每个固定坐标最终都看不见它。

关键在于：如果在 $l^{2}$ 里用"坐标收敛"定义收敛，有界点列就确有收敛子列，用的还是有限维的老办法——对角线法。设 $\lbrace x\_n \rbrace$ 有界，$\sum\_{i=1}^{\infty} (\xi\_i^{n})^{2} \leqslant M^{2}$，则 $|\xi\_i^{n}| \leqslant M$；先对第一个坐标抽子列使 $\xi\_1^{n\_k^{1}} \to \xi\_1^{0}$，再在其中抽子列使第二个坐标收敛，如此等等，对角线子列 $x\_{n\_k^{k}}$ 的每个坐标都收敛。还要验证极限仍在 $l^{2}$ 里：对任意 $N$，当 $k$ 充分大时 $\sum\_{i=1}^{N} |\xi\_i^{0}|^{2} \leqslant \sum\_{i=1}^{N} |\xi\_i^{n\_k^{i}}|^{2} + 1 \leqslant M^{2} + 1$，令 $N \to \infty$ 得 $\sum\_{i=1}^{\infty} |\xi\_i^{0}|^{2} \leqslant M^{2} + 1$ [1，§9.2]。这一步的估计用的是"有限截断加 1"：前 $N$ 个坐标的极限平方和不超过 $M^{2}$ 加一个松弛量，再对 $N$ 取上确界。原书此处把极限写成 $x\_0 = (\xi\_1^{0}, \xi\_2^{0}, \cdots, \xi\_k^{0}, \cdots)$，分量下标 $\xi\_k^{0}$ 疑误——$k$ 已用作对角子列的指标，宜为 $\xi\_i^{0}$（转写稿已加"按"标注）。

对角线法的启示是：**弱收敛就是"用一族线性泛函逐个检验"的坐标收敛**。在 $l^{2}$ 里坐标泛函是 $x \mapsto \xi\_i$；在一般 Banach 空间里，"坐标"就是全体连续线性泛函 $x^{\ast} \in X^{\ast}$。于是有了定义。

### 2.2 定义 9.1：弱收敛与 \*弱收敛

**定义 9.1** 设 $X$ 是线性赋范空间，序列 $\lbrace x\_n \rbrace \subset X$ 称为弱收敛到 $x$，记作 $x\_n \rightharpoonup x$，如果对任意 $x^{\ast} \in X^{\ast}$ 都有 $\langle x^{\ast}, x\_n - x\rangle \to 0$，其中 $X^{\ast}$ 是 $X$ 的共轭空间。设 $X^{\ast}$ 是 $X$ 的共轭空间，序列 $\lbrace x\_n^{\ast} \rbrace \subset X^{\ast}$ 称为 \*弱收敛到 $x^{\ast}$，记作 $x\_n^{\ast} \rightharpoonup^{\ast} x^{\ast}$，如果对任意 $x \in X$ 都有 $\langle x\_n^{\ast} - x^{\ast}, x\rangle \to 0$ [1，§9.2，定义 9.1]。

注意两者的检验集不同：弱收敛用全体对偶元 $x^{\ast} \in X^{\ast}$ 检验，\*弱收敛只用原空间的元 $x \in X$ 检验（把 $X$ 看成 $X^{\ast}$ 的对偶的预对偶）。**注 9.1** 指出，在 $X^{\ast}$ 上两种收敛同时存在：弱收敛 $x\_n^{\ast} \rightharpoonup x^{\ast}$ 要求对一切 $x^{\ast\ast} \in X^{\ast\ast}$ 都有 $\langle x^{\ast\ast}, x\_n^{\ast} - x^{\ast}\rangle \to 0$；因为有连续嵌入 $X \hookrightarrow X^{\ast\ast}$（自然映射，见 §9.4），弱收敛蕴含 \*弱收敛。反之一般不成立——除非空间自反，使得 $X$ 与 $X^{\ast\ast}$ 是一回事。链条是：模收敛蕴含弱收敛，弱收敛蕴含 \*弱收敛，反向都不成立 [1，§9.2]。初学者最容易犯的错误是把弱收敛当成"差不多就是收敛"：弱收敛的序列可以范数恒为常数、振荡越来越快、质量逃向无穷——下面的三个例子各演示一种逃逸方式。

### 2.3 例 9.1：质量逃向无穷远

在 $L^{2}(-\infty, \infty)$ 上任取一个具紧支集的非零函数 $\varphi(t)$，令 $\varphi\_n(t) = \varphi(t + n)$，即把图像整体向右平移 $n$。则 $\varphi\_n \rightharpoonup 0$，但 $\|\varphi\_n\| = \|\varphi\| \neq 0$ [1，§9.2，例 9.1]。检验：对任意 $f \in L^{2}$，$\int f(t) \varphi(t + n)\, dt \to 0$，因为 $\varphi$ 的支集跑到无穷远，与任何固定的 $f$ 的"有效支集"最终不交。能量没有消失，只是搬到了检验泛函看不见的地方。这是第一种逃逸：**平移逃逸**。

### 2.4 例 9.2：高频振荡——Riemann-Lebesgue 引理

$L^{2}\lbrack 0, 2\pi\rbrack$ 是自对偶的（原书称"自共轭"，当指自对偶），它的共轭空间还是它自己。考察 $\lbrace \sin(nt) \rbrace \subset L^{2}\lbrack 0, 2\pi\rbrack$。Riemann-Lebesgue 引理说，对一切 $f \in L^{1}\lbrack 0, 2\pi\rbrack$，$\int\_0^{2\pi} f(t) \sin(nt)\, dt \to 0$。由此得到两个结论 [1，§9.2，例 9.2]：

(1) 取 $X = L^{p}\lbrack 0, 2\pi\rbrack$（$1 \leqslant p < \infty$），把序列看成 $\lbrace \sin(nt) \rbrace \subset L^{p'}\lbrack 0, 2\pi\rbrack = (L^{p}\lbrack 0, 2\pi\rbrack)^{\ast}$，则 $\sin(nt) \rightharpoonup^{\ast} 0$（$n \to \infty$）。

(2) 取 $X = L^{p}\lbrack 0, 2\pi\rbrack$（$1 \leqslant p < \infty$），把序列看成 $\lbrace \sin(nt) \rbrace \subset L^{\infty}\lbrack 0, 2\pi\rbrack \subset X$，$X^{\ast} = L^{p'}\lbrack 0, 2\pi\rbrack \subset L^{1}\lbrack 0, 2\pi\rbrack$（$1 < p' \leqslant \infty$），则 $\sin(nt) \rightharpoonup 0$（$n \to \infty$）。

同一列函数，放在对偶空间里看是 \*弱收敛，放在原空间里看是弱收敛——"弱"与"\*弱"是相对于你站在哪一层空间而言的。当 $1 < p < \infty$ 时空间自反，两种收敛一致。这是第二种逃逸：**振荡逃逸**。$\sin(nt)$ 的 $L^{2}$ 范数恒为 $\sqrt{\pi}$，但它越振越快，任何固定的检验函数与它做内积都会因正负抵消而趋于 $0$。这正是 Weierstrass 反例中过渡层变陡的频域版本，也是 §9.1 末尾 $L^{2}\lbrack 0, \pi\rbrack$ 里 $\sqrt{2t/\pi} \sin nx$ 没有收敛子列的原因。

### 2.5 例 9.3：均匀化——振荡的弱极限是平均值

更一般地，设 $D = \lbrack 0, 1\rbrack^{N}$ 是 $\mathbb{R}^{N}$ 上的单位立方体，$\varphi \in L^{p}(D)$（$1 \leqslant p \leqslant \infty$），作周期延拓，令 $\varphi\_n(x) = \varphi(nx)$，$\forall n \in \mathbb{N}$，以及平均值 $\bar{\varphi} = \int\_D \varphi(x)\, dx$。则 $\varphi\_n \rightharpoonup \bar{\varphi}$ 于 $L^{p}(D)$（$1 \leqslant p < \infty$），以及 $\varphi\_n \rightharpoonup^{\ast} \bar{\varphi}$ 于 $L^{\infty}(D)$ [1，§9.2，例 9.3]。

证明分四步。第一步，不妨设 $\bar{\varphi} = 0$，否则用 $\tilde{\varphi} = \varphi - \bar{\varphi}$ 代替。第二步，范数保持：$\|\varphi\_n\|\_p^{p} = \int\_D |\varphi(nx)|^{p}\, dx = \frac{1}{n^{N}} \int\_{nD} |\varphi(y)|^{p}\, dy = \|\varphi\|\_p^{p}$——把 $\varphi$ 压缩 $n$ 倍、复制 $n^{N}$ 份，$L^{p}$ 范数不变。第三步，对长方砖 $Q$，用"在 $nQ$ 内消去互不重叠的 $D$ 的平移"的办法，得到 $\left|\int\_D \chi\_Q \varphi\_n\, dx\right| = \frac{1}{n^{N}} |\Phi(nQ)| \leqslant \frac{N}{n} \int\_D |\varphi|\, dx$，其中 $\Phi(E) = \int\_E \varphi(x)\, dx$ 是集合函数——$nQ$ 里完整的周期单元贡献为 $0$（平均值为 $0$），只剩边界上至多 $O(n^{N-1})$ 个不完整单元，除以 $n^{N}$ 得 $O(1/n)$。于是对简单函数 $\xi$ 有 $\int\_D \varphi\_n \xi\, dx \to 0$。第四步，对 $1 < p \leqslant \infty$，简单函数在 $L^{p'}(D)$ 中稠密，用标准的"三 $\varepsilon$"论证：$\left|\int\_D \varphi\_n f\, dx\right| \leqslant \|\varphi\_n\|\_p \|f - \xi\|\_{p'} + \left|\int\_D \varphi\_n \xi\, dx\right| < \varepsilon$。$p = 1$ 的情形留作习题 [1，§9.2]。

这个例子是均匀化理论的原型：高频振荡的弱极限是平均值。金融里的对应物随处可见——多尺度模型里快变量的振荡在慢尺度上只留下平均效应，期权定价里的平均波动率、随机波动率模型的快均值回归极限，都是"弱极限取平均"这同一个数学现象。弱收敛的哲学就此定型：**弱极限记录的不是逐点行为，而是平均行为**。

## 三、\*弱列紧性

### 3.1 定理 9.1（Banach-Alaoglu）：有界序列必有 \*弱收敛子列

把 §9.2 的 $l^{2}$ 对角线法抽象化，就得到本讲第一个基本定理 [1，§9.3，定理 9.1]。**定理 9.1（Banach-Alaoglu）**：设 $X^{\ast}$ 是一个可分的线性赋范空间 $X$ 的共轭空间，$\lbrace x\_n^{\ast} \mid n = 1, 2, \cdots \rbrace \subset X^{\ast}$ 模有界，$M = \sup \|x\_n^{\ast}\| < \infty$，则它必有一个 \*弱收敛的子列。

证明就是对角线法：$X$ 可分，故有可数稠密集 $\lbrace x\_k \mid k = 1, 2, \cdots \rbrace$；数列 $\lbrace \langle x\_n^{\ast}, x\_1\rangle \rbrace$ 有界，抽子列使它收敛；再在其中抽子列使 $x\_2$ 的配对收敛；如此等等，对角线子列 $\lbrace x\_{n\_j^{j}}^{\ast} \rbrace$ 使每个 $\langle x\_{n\_j^{j}}^{\ast}, x\_k\rangle$ 都收敛；稠密性加一致有界性把收敛推广到一切 $x \in X$（标准的三 $\varepsilon$ 论证）；定义极限泛函 $f(x) = \lim\_{j \to \infty} \langle x\_{n\_j^{j}}^{\ast}, x\rangle$，它线性连续，$|f(x)| \leqslant M\|x\|$，故 $f(x) = \langle x^{\ast}, x\rangle$，即 $x\_{n\_j^{j}}^{\ast} \rightharpoonup^{\ast} x^{\ast}$。

注意可分性假设的用途：它提供可数个"检验点"，让对角线法可以逐个处理。一般的 Banach-Alaoglu 定理说单位球在 \*弱拓扑下是紧的，那需要网（net）而不是序列；序列版本要可分性才够。这也是 §9.4 要引入自反性的原因之一——自反性能去掉可分性假设。

### 3.2 定理 9.2：抽象的极小值存在定理

**定理 9.2**：设 $X$ 是一个可分 Banach 空间的共轭空间（例如自反的 Banach 空间），$E \subset X$ 是 \*弱序列闭非空子集，$f: E \longrightarrow \mathbb{R}^{1}$ 序列 \*弱下半连续（简记为 $s.w^{\ast}.l.s.c$），并是强制的（$\|x\| \to \infty$ 时 $f(x) \to +\infty$），则 $f$ 在 $E$ 上有极小值 [1，§9.3，定理 9.2]。

证明只有三步，正是 §9.1 抽象纲领的严格实现：取极小化序列 $\lbrace x\_n \rbrace \subset E$，$\lim f(x\_n) = \inf\_{x \in E} f(x)$；强制性给出 $\lbrace x\_n \rbrace$ 有界，定理 9.1 给出 \*弱收敛子列 $x\_{n\_k} \rightharpoonup^{\ast} x\_0$；$E$ 是 \*弱序列闭的，故 $x\_0 \in E$；\*弱下半连续性给出 $f(x\_0) \leqslant \liminf f(x\_{n\_k}) = \inf\_{x \in E} f(x)$，故 $f(x\_0) = \inf\_{x \in E} f(x)$。Dirichlet 原理那个 19 世纪的"理由"在这里得到了它应有的严格形态：有界换成强制性，"有收敛子列"换成定理 9.1 的 \*弱列紧性，"极限就是极小点"换成 \*弱下半连续性。三块拼图缺一不可。

### 3.3 回到 Dirichlet 积分：换一个空间

定理 9.2 是抽象的，要用它验证 Dirichlet 原理，先得找到合适的空间。$C^{1}(\bar{\Omega})$ 不合适：$D(u)$ 有界推不出 $C^{1}$ 模有界，而且不知道 $C^{1}(\bar{\Omega})$ 是不是某个空间的共轭空间。与 $D(u)$ 紧密联系的是半模 $\|u\| = (\int\_{\Omega} |\nabla u|^{2}\, dx)^{1/2}$ 与模 $\|u\|\_1 = \lbrack \int\_{\Omega} (|\nabla u|^{2} + |u|^{2})\, dx \rbrack^{1/2}$，后者对应的内积是 $(u, v) = \int\_{\Omega} (\nabla u \cdot \nabla v + uv)\, dx$。但 $C^{1}(\bar{\Omega})$ 按这个模不完备——它的完备化空间记作 $H^{1}(\Omega)$，是一个 Hilbert 空间 [1，§9.3]。这就是第十讲要系统讲的 Sobolev 空间，这里先以 $H^{1}$ 的名义登场。

关键一步是 **引理 9.1（Poincaré 不等式）**：设 $\Omega \subset \mathbb{R}^{n}$ 是有界区域，$u \in C\_0^{1}(\Omega)$，则 $\exists C = C(\Omega)$ 使得 $\int\_{\Omega} |u|^{2}\, dx \leqslant C \int\_{\Omega} |\nabla u|^{2}\, dx$ [1，§9.3，引理 9.1]。证明思路漂亮而初等：取立方体 $D \supset \Omega$，把 $\varphi \in C\_0^{\infty}(\Omega)$ 零延拓成 $\tilde{\varphi}$（在 $\Omega$ 内等于 $\varphi$，在 $\bar{\Omega}$ 外等于 $0$）；记 $x = (x\_1, \tilde{x})$，对每个固定的 $\tilde{x}$ 用一元 Poincaré 不等式 $\int\_J |\tilde{\varphi}(x\_1, \tilde{x})|^{2}\, dx\_1 \leqslant C \int\_J |\partial\_{x\_1} \tilde{\varphi}(x\_1, \tilde{x})|^{2}\, dx\_1$，再对 $\tilde{x}$ 积分；最后由 $C\_0^{\infty}$ 稠密取极限到 $C\_0^{1}$。一元情形是第三讲的旧知识（端点为零的函数由导数控制），多元情形只是"逐线用一元估计再积分"。不等式的意义是：在零边值函数上，$L^{2}$ 模被梯度的 $L^{2}$ 模控制——函数本身没有独立的自由度，Dirichlet 半模在 $C\_0^{1}(\Omega)$ 上其实是模。

于是把 $C\_0^{1}(\Omega)$ 在 $H^{1}(\Omega)$ 中的闭包记作 $H\_0^{1}(\Omega)$，它是 $H^{1}(\Omega)$ 的闭子空间。$D(v)$ 与 $D(v\_0, v)$ 连续扩张到 $H\_0^{1}(\Omega)$ 上。对给定的 $v\_0 \in C^{1}(\bar{\Omega})$，在仿射空间 $M = v\_0 + H\_0^{1}(\Omega)$ 上定义 $D(u) = D(v\_0) + 2D(v\_0, v) + D(v)$，其中 $u = v\_0 + v$。把 $D(u)$ 看成 $H\_0^{1}(\Omega)$ 上的泛函，验证定理 9.2 的两个条件 [1，§9.3]：

**强制性。** 要证 $D(v) \to \infty \Longrightarrow D(u) \to \infty$。由 Schwarz 不等式与 Young 不等式，$|D(v\_0, v)| \leqslant D(v\_0) + \frac{1}{4} D(v)$——这里用的是 $ab \leqslant a^{2} + b^{2}/4$（取 $a = D(v\_0)^{1/2}$、$b = D(v)^{1/2}$），于是 $D(u) \geqslant \frac{1}{2} D(v) - D(v\_0)$。交叉项至多线性增长，而主项 $D(v)$ 二次增长，强制性成立。

**弱序列下半连续性。** 设 $u\_j = v\_0 + v\_j \rightharpoonup u$，则 $v\_j \rightharpoonup v$。关键观察：$\varphi \mapsto D(v\_0, \varphi)$ 是连续线性泛函（由 $|D(v\_0, \varphi)| \leqslant D(v\_0)^{1/2} D(\varphi)^{1/2}$），故 $D(v\_0, v\_j) \to D(v\_0, v)$；同理 $D(v, v\_j) \to D(v, v)$。于是 $D(v) = \lim D(v, v\_j) \leqslant \liminf D(v)^{1/2} D(v\_j)^{1/2}$，即 $D(v) \leqslant \liminf D(v\_j)$，也就是 $D(u) \leqslant \liminf D(u\_j)$。这个证明是全讲最值得背下来的三行：**弱收敛让交叉项收敛，Schwarz 不等式把平方项变成下极限不等式**。范数的弱下半连续性（自编习题 6）正是同一论证的抽象版。

$H\_0^{1}(\Omega)$ 是 Hilbert 空间，从而自反（原书称"自共轭"，当指自对偶：由 Riesz 表示定理，$(H\_0^{1}(\Omega))^{\ast}$ 与 $H\_0^{1}(\Omega)$ 等距同构），且可分（详细证明见下一讲）。定理 9.2 适用：Dirichlet 积分在 $H\_0^{1}(\Omega)$ 上达到极小值——**Dirichlet 原理得证**，一百多年后，Riemann 的赌注终于兑现，只不过极小点所在的空间从 $C^{1}$ 换成了 $H^{1}$。

### 3.4 注 9.2、注 9.3 与五点纲领

**注 9.2** 指出还有一条更直接的路——正交投影法：在 Hilbert 空间里求超平面上离定点最近的点，导出 Riesz 表示定理。这条路不需要弱下半连续性与弱列紧性，只需要完备性，但适用范围十分有限（本质上只对二次泛函有效） [1，§9.3，注 9.2]。两条路的对照很有教学意义：投影法是几何的、特殊的；直接方法是分析的、一般的。直接方法赢在普适性。

**注 9.3** 提出一个尖锐的问题：我们得到的解 $u\_0$ 属于 $H^{1}(\Omega)$，并不知道它是否可微，更不知道它是否是 $C^{2}$——$u\_0$ 在什么意义下是调和方程的解？[1，§9.3，注 9.3] 这是直接方法的阿喀琉斯之踵：存在性证明把解"降格"到了弱空间里，解的意义与正则性必须另行讨论。这正是第十一讲（弱下半连续性）与正则性理论要回答的问题，也是本系列 M3、M5 里数值求解必须面对的现实：离散格式收敛到的首先是弱解。

最后，原书把一般泛函的极小化序列方法总结为五点纲领 [1，§9.3]：（1）建立合适的函数空间——自反 Banach 空间，或可分 Banach 空间的共轭空间；（2）泛函 $I$ 关于这空间的拓扑是序列 \*弱下半连续的；（3）泛函 $I$ 关于这空间的拓扑是强制的；（4）明确极小解在什么意义下是给定方程的解（满足弱形式的 E-L 方程）；（5）进一步讨论极小解的可微性。这五条是全书后半部分（包括随机变分部分）的检查清单，读到任何存在性定理时都可以逐条对照。

## 四、自反空间与 Eberlein-Schmulyan 定理

### 4.1 自然映射与自反的定义

§9.4 是带 \* 号的进阶节，目标是去掉定理 9.1 与推论 9.1 中的可分性假设。回顾自反空间的定义：Banach 空间 $X$ 的共轭 $X^{\ast}$ 也是 Banach 空间，还可以再取共轭 $(X^{\ast})^{\ast} = X^{\ast\ast}$（第二共轭空间）。对每个 $x \in X$，在 $X^{\ast}$ 上定义泛函 $\langle F\_x, x^{\ast}\rangle = \langle x^{\ast}, x\rangle$，则 $F\_x$ 线性连续，$\|F\_x\| \leqslant \|x\|$。映射 $T: x \mapsto F\_x$ 称为**自然映射**，$T: X \to X^{\ast\ast}$ 是连续嵌入；由 Hahn-Banach 定理，存在 $\|x^{\ast}\| = 1$ 使 $\langle x^{\ast}, x\rangle = \|x\|$，于是 $\|x\| = \langle F\_x, x^{\ast}\rangle \leqslant \|F\_x\|$，故 $T$ 是等距映射：$X$ 与 $X^{\ast\ast}$ 的一个闭线性子空间等距同构 [1，§9.4]。**定义 9.2**：Banach 空间称为自反的，如果等距映射 $T$ 是满射，即 $X = X^{\ast\ast}$（在自然映射下等同）。

直观上，自反的意思是"空间在取两次对偶后没有变大"：第一次取对偶可能变大（如 $(L^{1})^{\ast} = L^{\infty}$），第二次又可能更大（如 $(L^{\infty})^{\ast}$ 严格大于 $L^{1}$）；自反的空间两次对偶后回到自身，对偶配对是完全对称的。Hilbert 空间由 Riesz 表示定理自反；$L^{p}$（$1 < p < \infty$）自反（见 4.4 节）；$L^{1}$ 与 $L^{\infty}$ 不自反。

### 4.2 定理 9.3（Banach）：共轭可分则空间可分

**定理 9.3（Banach）**：设 $X$ 是线性赋范空间，若 $X^{\ast}$ 可分，则 $X$ 本身可分 [1，§9.4，定理 9.3]。证明分两步。第一步，$X^{\ast}$ 的单位球面 $S\_1^{\ast}$ 可分：取 $X^{\ast}$ 的可数稠子集 $\lbrace x\_n^{\ast} \rbrace$，归一化 $y\_n^{\ast} = x\_n^{\ast}/\|x\_n^{\ast}\|$，则 $\lbrace y\_n^{\ast} \rbrace$ 是 $S\_1^{\ast}$ 的可数稠子集——估计式 $\|y\_{n\_j}^{\ast} - x^{\ast}\| \leqslant \left|1 - \frac{1}{\|x\_{n\_j}^{\ast}\|}\right| \|x\_{n\_j}^{\ast}\| + \|x\_{n\_j}^{\ast} - x^{\ast}\| \to 0$ 是关键（此处须约定稠子集中的 $x\_n^{\ast} \neq 0$，否则 $y\_n^{\ast}$ 无定义；去掉 $0$ 元后论证不变，转写稿已加"按"标注）。第二步，对每个 $y\_n^{\ast}$ 取 $x\_n \in X$ 使 $\|x\_n\| = 1$、$\langle y\_n^{\ast}, x\_n\rangle \geqslant 1/2$，令 $X\_0 = \overline{\mathrm{span}\lbrace x\_n \rbrace}$；若 $X\_0 \neq X$，由 Hahn-Banach 定理存在 $y^{\ast} \in S\_1^{\ast}$ 在 $X\_0$ 上为 $0$，但 $\|y^{\ast} - y\_n^{\ast}\| \geqslant |\langle y^{\ast} - y\_n^{\ast}, x\_n\rangle| \geqslant \frac{1}{2}$，与 $\lbrace y\_n^{\ast} \rbrace$ 在 $S\_1^{\ast}$ 中稠密矛盾。故 $X\_0 = X$，$X$ 可分。这个证明是 Hahn-Banach 定理"分离"威力的标准展示：一个点不在闭子空间里，就有一个单位泛函把它分离出来，而稠密性不允许这样的泛函存在。

### 4.3 Pettis 定理与 Eberlein-Schmulyan 定理

由定理 9.1 与定理 9.3 立得**推论 9.1**：可分自反 Banach 空间中的任意有界序列必有一个弱收敛子列 [1，§9.4，推论 9.1]。可分性假设还能去掉，靠的是 **定理 9.4（Pettis）**：自反 Banach 空间 $X$ 的闭线性子空间 $X\_0$ 是自反的 [1，§9.4，定理 9.4]。证明的思路是把问题"提升"到大空间解决：要证任意 $x\_0^{\ast\ast} \in X\_0^{\ast\ast}$ 来自某个 $x \in X\_0$，先用限制映射 $T: X^{\ast} \to X\_0^{\ast}$（$Tx^{\ast} = x^{\ast}|\_{X\_0}$）及其共轭 $T^{\ast} \in L(X\_0^{\ast\ast}, X^{\ast\ast})$ 把 $x\_0^{\ast\ast}$ 提升为 $X^{\ast\ast}$ 的元，由 $X$ 自反得 $x \in X$ 使 $\langle x^{\ast}, x\rangle = \langle x\_0^{\ast\ast}, x^{\ast}|\_{X\_0}\rangle$；再用反证法与 Hahn-Banach 分离证明 $x \in X\_0$（若 $x \notin X\_0$，存在 $x\_1^{\ast}$ 在 $X\_0$ 上为 $0$ 但 $\langle x\_1^{\ast}, x\rangle \neq 0$，与上式矛盾）；最后由 Hahn-Banach 延拓把等式 (9.6) 落到一切 $x\_0^{\ast} \in X\_0^{\ast}$ 上。核心技巧是"限制—提升—分离"三步，值得对照着读两遍。

由此得**推论 9.2**：$X$ 自反则 $X^{\ast}$ 自反。证明只有两行："$\Rightarrow$"：$(X^{\ast})^{\ast\ast} = (X^{\ast\ast})^{\ast} = X^{\ast}$；"$\Leftarrow$"：若 $X^{\ast}$ 自反，则 $X^{\ast\ast}$ 自反，而 $X$ 是 $X^{\ast\ast}$ 的闭线性子空间，由 Pettis 定理 $X$ 自反 [1，§9.4，推论 9.2]。

最后去掉可分性，得到本节的压轴定理。**定理 9.5（Eberlein-Schmulyan）**：自反 Banach 空间 $X$ 中的任意有界序列 $\lbrace x\_n \rbrace$ 必有一个弱收敛子列 [1，§9.4，定理 9.5]。证明的梗概是：取 $\lbrace x\_n \rbrace$ 张成的闭线性子空间 $X\_0$，它可分（可数集的线性张成闭包可分）；由 Pettis 定理 $X\_0$ 自反；推论 9.1 在 $X\_0$ 里给出弱收敛子列；$X\_0$ 中的弱收敛在 $X$ 中仍是弱收敛（检验泛函限制到 $X\_0$ 上即可）。**推论 9.3**：Hilbert 空间中的任意有界序列必有一个弱收敛子列——这是直接方法在 Hilbert 空间里的最终形态，也是 §9.3 验证 Dirichlet 原理时实际用到的版本（$H\_0^{1}(\Omega)$ 是 Hilbert 空间）。

### 4.4 例子：$L^{p}$ 空间（$1 < p < \infty$）自反

除 Hilbert 空间外最重要的自反空间是 $L^{p}(\Omega)$（$\Omega \subset \mathbb{R}^{n}$，$1 \leqslant p < \infty$）。熟知 $(L^{p}(\Omega))^{\ast} = L^{p'}(\Omega)$，$p^{-1} + p'^{-1} = 1$：每个连续线性泛函 $F$ 由唯一的 $v \in L^{p'}(\Omega)$ 表示为 $F(u) = \int\_{\Omega} v(x) u(x)\, dx$，且 $\|F\|\_{(L^{p})^{\ast}} = \|v\|\_{p'}$。反过来，对 $u \in L^{p}(\Omega)$（$1 < p < \infty$），$v \mapsto \int\_{\Omega} u(x) v(x)\, dx$ 是 $L^{p'}(\Omega)$ 上的连续线性泛函 $G$，由对偶表示存在 $w\_u \in L^{p}(\Omega)$ 使 $G(v) = \int\_{\Omega} w\_u(x) v(x)\, dx$，于是 $w\_u(x) = u(x)$（a.e.）。所以 $(L^{p}(\Omega))^{\ast\ast} = (L^{p'}(\Omega))^{\ast} = L^{p}(\Omega)$，即 $L^{p}(\Omega)$ 自反 [1，§9.4]。端点 $p = 1$ 与 $p = \infty$ 被排除：$(L^{1})^{\ast} = L^{\infty}$，但 $(L^{\infty})^{\ast}$ 严格大于 $L^{1}$（含有奇异泛函），故 $L^{1}$ 与 $L^{\infty}$ 都不自反。这与 §9.2 的两个端点现象呼应：例 9.2 里 $p = 1$ 时弱收敛与 \*弱收敛分道扬镳，例 9.3 里 $p = 1$ 的证明要"略作修改"——端点情形总是最微妙的，第十一讲的弱下半连续性理论也要在 $1 < p < \infty$ 的舒适区里先建立起来。

## 五、两本书中的对应物

### 5.1 Øksendal：完备化与压缩不动点——随机分析里的同款套路

**Itô 积分的构造就是一次完备化。** Øksendal 第 3 章构造 Itô 积分时，先在简单过程（分段常值的被积过程）上定义积分，再用 Itô 等距 $E\lbrack (\int f\, dB)^{2} \rbrack = E\lbrack \int f^{2}\, dt \rbrack$ 把积分等距延拓到全体 $L^{2}$ 被积过程上 [2，§3.1]。这与 §9.3 的 $C^{1} \to H^{1}$ 是同一套路：先在一个稠密的好子空间上定义对象并证明等距估计，再完备化到整个空间。Itô 等距在这里扮演的角色，正是 Dirichlet 积分里 $D(u) = \int |\nabla u|^{2}$ 的角色——一个二次型能量恒等式同时给出范数与延拓的合法性。学完第九讲再回看 Itô 积分的构造，会发现它不是随机分析的专利，而是泛函分析"稠密加等距加完备"这一标准动作的实例。

**SDE 的存在唯一性定理靠完备性。** Øksendal 的存在唯一性定理（系数 Lipschitz 加线性增长时 SDE 有唯一强解）用 Picard 迭代证明：迭代序列在完备的 $L^{2}$ 过程空间里是压缩的，极限即解 [2，§5.2]。压缩映射原理与直接方法看似无关，实则共享同一个前提——**空间必须完备**，否则迭代序列或极小化序列的极限无处安放。第九讲的教训（$C^{1}$ 不完备、必须换成 $H^{1}$）与 SDE 理论的教训（必须在完备的 $L^{2}$ 空间里迭代）是同一句话的两面。

**术语辨析："弱解"不是"弱收敛"。** 随机分析里也有"弱"字：SDE 的弱解指"在某个概率空间上存在解过程"，与强解（在给定的 Brown 运动上构造）相对。不要把它与本讲的弱收敛混淆：弱解的"弱"是关于概率空间的自由度，弱收敛的"弱"是关于检验泛函的拓扑。两者唯一的共同点是哲学——都通过"放宽要求"来换取存在性。概率论里与弱收敛血缘最近的概念其实是**依分布收敛**：$X\_n$ 依分布收敛到 $X$ 是指对一切有界连续 $f$ 都有 $E\lbrack f(X\_n) \rbrack \to E\lbrack f(X) \rbrack$——这正是"用一族检验泛函逐个检验"的定义，与定义 9.1 的句式完全相同，只不过检验泛函从对偶空间换成了有界连续函数类。随机变分部分真正启动后，这种"弱收敛换存在性"的思路会以极小化序列的胎动形式反复出现。

### 5.2 Nualart：Malliavin-Sobolev 空间 $D^{1,p}$——$H^{1}$ 的 Wiener 版本

**$D^{1,p}$ 就是 Wiener 空间上的 $H^{1}$。** Nualart 在 §1.2 定义 Malliavin 导数 $D$：先在光滑泛函类 $\mathcal{S}$ 上定义，再按范数 $\|F\|\_{1,p}^{p} = E\lbrack |F|^{p} \rbrack + E\lbrack \|DF\|\_{H}^{p} \rbrack$ 取闭包，得到 Sobolev 空间 $D^{1,p}$ [3，§1.2]。与 §9.3 的 $H^{1}(\Omega)$ 对照：光滑泛函 $\mathcal{S}$ 相当于 $C^{1}(\bar{\Omega})$，范数 $\|\cdot\|\_{1,p}$ 相当于 $\|\cdot\|\_1$，取闭包相当于完备化。两处用的是同一个构造——"好函数加能量范数再完备化"。Malliavin 分析整座大厦就建在这个完备化之上，正如 Dirichlet 原理建在 $H^{1}$ 之上。

**可闭性证明是弱收敛论证的亲戚。** 命题 1.2.1 说导数算子 $D$ 是可闭的 [3，§1.2，命题 1.2.1]：若 $F\_n \to 0$（在 $L^{p}(\Omega)$ 中）且 $DF\_n \to \eta$（在 $L^{p}(\Omega; H)$ 中），则 $\eta = 0$。证明用对偶检验：对任意光滑泛函 $G$ 与 $h \in H$，分部积分公式给出 $E\lbrack \langle DF\_n, h\rangle G \rbrack = E\lbrack F\_n \cdot (\text{散度项}) \rbrack \to 0$，于是 $\langle \eta, h\rangle$ 与一切 $G$ 的配对为 $0$，故 $\eta = 0$。与 §9.3 的弱下半连续性证明对照：那里是"弱收敛让交叉项收敛，Schwarz 不等式控制平方项"；这里是"强收敛让右端趋于 $0$，分部积分把导数转移到检验函数上"。两种论证的共同骨架是：**对极限的断言，通过与一族检验对象的配对来验证**——这正是弱拓扑的定义精神。

**紧性：混沌展开里的 Eberlein-Schmulyan。** Wiener 混沌展开（[3]，§1.1）把 $F \in L^{2}(\Omega)$ 写成 $F = \sum\_{n=0}^{\infty} J\_n F$，而 $\|F\|\_{1,2}^{2} = \sum\_{n=0}^{\infty} (n+1) \|J\_n F\|\_{L^{2}}^{2}$——$D^{1,2}$ 的单位球在 $L^{2}(\Omega)$ 中是相对紧的（权重 $n+1$ 迫使高阶混沌分量一致地小，这与 §9.2 的 $l^{2}$ 对角线法是同一机制：尾部一致小加有限维紧性）。所以 Malliavin 分析里的紧性论证与本讲的弱列紧性同源：都是"有限维截断加尾部控制"。本系列 M2 里程碑的 Malliavin 权重法（用 $D$ 与流的 Jacobian 做分部积分算 Greeks）最终也要落在这套紧性与闭性之上——没有 $D^{1,2}$ 的完备性与可闭性，权重公式连陈述都立不住。

## 六、小结与自测习题

**小结。**（1）§9.1：E-L 方程求解困难，促使人们把 PDE 求解化归为泛函极值；Riemann 用 Dirichlet 积分的极小点求解 Laplace 方程，背后的 Dirichlet 原理被 Weierstrass 反例击碎（下确界 $0$ 存在但极小点不存在，极小化序列的极限是间断的符号函数）；抽象纲领是序列下半连续性加下水平集的序列紧性，有限维加强制性即够，无穷维则两条都失效。（2）§9.2：有限维里模收敛等于坐标收敛，无穷维里两者分裂；$l^{2}$ 的对角线法给出有界序列的坐标收敛子列；定义 9.1 的弱收敛与 \*弱收敛是"用全体对偶泛函检验"的坐标收敛；例 9.1（平移逃逸）、例 9.2（振荡逃逸，Riemann-Lebesgue 引理）、例 9.3（均匀化，弱极限是平均值）演示了弱收敛的三种面孔。（3）§9.3：定理 9.1（Banach-Alaoglu）用对角线法给出 \*弱收敛子列；定理 9.2 是抽象的极小值存在定理（强制加 \*弱下半连续加 \*弱序列闭）；换空间到 $H^{1}$、引理 9.1（Poincaré 不等式）与 $H\_0^{1}(\Omega)$ 的构造使 Dirichlet 原理得证；注 9.2 的正交投影法是特殊的几何捷径，注 9.3 提出正则性问题；五点纲领是全书后半部分的检查清单。（4）§9.4：自然映射 $T: X \to X^{\ast\ast}$ 是等距嵌入，自反即 $T$ 满射；定理 9.3（Banach）由共轭可分得空间可分；定理 9.4（Pettis）说自反空间的闭子空间自反；推论 9.2 说 $X$ 自反当且仅当 $X^{\ast}$ 自反；定理 9.5（Eberlein-Schmulyan）去掉可分性，有界序列必有弱收敛子列；$L^{p}$（$1 < p < \infty$）自反，端点 $L^{1}$、$L^{\infty}$ 不自反。（5）随机对应：Itô 积分的构造是一次完备化（[2]，§3.1），SDE 存在唯一性靠完备空间里的压缩迭代（[2]，§5.2），依分布收敛是弱收敛的概率亲戚；$D^{1,p}$ 是 Wiener 空间上的 $H^{1}$，其可闭性证明是弱收敛论证的亲戚（[3]，§1.2，命题 1.2.1），混沌展开给出紧性（[3]，§1.1）。

**第一至九讲收束。** 九讲走完，经典变分部分的工具箱换了一套：第一至八讲在光滑函数空间里求解 E-L 方程、算守恒律；第九讲指出光滑空间在存在性问题上先天不足，必须换成 Sobolev 空间、用弱收敛代替模收敛、用直接方法代替逐个求解。下一讲（第十讲）系统建立 Sobolev 空间——包括本讲许诺的 $H\_0^{1}(\Omega)$ 可分的证明——随后第十一讲讲弱下半连续性，把"泛函在弱收敛下不跳上去"这件事变成可验证的条件。三讲合起来，才是通向随机变分部分的桥。

**习题 1（原书习题 1）** 试证：对于空间 $l^{2}$ 上的有界点列，坐标收敛 $\Leftrightarrow$ 弱收敛。

**习题 2（原书习题 2）** 给定一族函数 $u\_{\varepsilon} = \frac{\arctan \frac{x}{\varepsilon}}{\arctan \frac{1}{\varepsilon}}$，$\forall \varepsilon > 0$。问：它们在空间 $L^{2}(-1, 1)$ 上是否模收敛或弱收敛？在空间 $H^{1}(-1, 1)$ 上是否模收敛或弱收敛？

**习题 3（原书习题 3）** 在 $L^{2}\lbrack 0, 2\pi\rbrack$ 上，求 $w\text{-}\lim\_{n\to\infty} \sin nt$ 和 $w\text{-}\lim\_{n\to\infty} \sin^{2} nt$。

**习题 4（原书习题 4）** 在空间 $H^{1}(0, 1)$ 上给定一个函数序列 $u\_j(t)$，在每个小区间 $\lbrack \frac{k}{j}, \frac{k+1}{j}\rbrack$（$k = 0, 1, \cdots, j-1$）上先以斜率 $1$ 从 $0$ 上升到 $\frac{1}{2j}$ 再以斜率 $-1$ 下降回 $0$（$j = 1, 2, \cdots$）。它们是否模收敛或弱收敛？

**习题 5（自编：有限维直接方法）** 设 $f \in C(\mathbb{R}^{m})$ 满足强制性条件 $f(x) \to +\infty$（$\|x\| \to \infty$）。证明 $f$ 在 $\mathbb{R}^{m}$ 上达到极小值，并指出证明中哪一步用到了有限维的 Bolzano-Weierstrass 定理、换成无穷维后哪一步会失效。

**习题 6（自编：范数的弱下半连续性）** 设 $X$ 是 Banach 空间，$x\_n \rightharpoonup x$。证明 $\|x\| \leqslant \liminf \|x\_n\|$。提示：用对偶范数公式 $\|x\| = \sup\_{\|x^{\ast}\| \leqslant 1} \langle x^{\ast}, x\rangle$（Hahn-Banach 定理的推论）。

**习题 7（自编：极小点的弱形式 E-L 方程）** 设 $u\_0 \in M = v\_0 + H\_0^{1}(\Omega)$ 是 Dirichlet 积分 $D$ 的极小点。对 $\varphi \in C\_0^{\infty}(\Omega)$，计算 $\left.\frac{d}{dt}\right|\_{t=0} D(u\_0 + t\varphi)$，由此推出 $u\_0$ 满足的弱形式方程，并说明这与注 9.3 提出的"在什么意义下是解"有何关系。

**参考答案要点。**
1. （$\Rightarrow$）设 $\lbrace x\_n \rbrace$ 有界（$\|x\_n\| \leqslant M$）且坐标收敛到 $x\_0$。对 $y \in l^{2}$，拆 $\langle y, x\_n - x\_0\rangle = \sum\_{i=1}^{N} y\_i (\xi\_i^{n} - \xi\_i^{0}) + \sum\_{i>N} y\_i (\xi\_i^{n} - \xi\_i^{0})$：前 $N$ 项由坐标收敛趋于 $0$，尾部由 Cauchy-Schwarz 控制在 $2M (\sum\_{i>N} y\_i^{2})^{1/2}$ 以内，先取 $N$ 大使尾部任意小，再取 $n$ 大使前段任意小。（$\Leftarrow$）弱收敛时对每个标准基向量 $e\_i$（作为 $l^{2}$ 的自对偶泛函）检验即得坐标收敛。
2. 在 $L^{2}(-1, 1)$ 上：$u\_{\varepsilon} \to \mathrm{sgn}(x)$（a.e.），且 $|u\_{\varepsilon}| \leqslant 1$，由控制收敛定理 $u\_{\varepsilon}$ 在 $L^{2}$ 中模收敛到 $\mathrm{sgn}$，从而也弱收敛。在 $H^{1}(-1, 1)$ 上：$u\_{\varepsilon}'(x) = \frac{\varepsilon}{x^{2} + \varepsilon^{2}} \big/ \arctan \frac{1}{\varepsilon}$，换元 $x = \varepsilon t$ 得 $\|u\_{\varepsilon}'\|\_{L^{2}}^{2} = \frac{1}{\varepsilon (\arctan \frac{1}{\varepsilon})^{2}} \int\_{-1/\varepsilon}^{1/\varepsilon} \frac{dt}{(t^{2}+1)^{2}} \approx \frac{2}{\pi \varepsilon} \to \infty$，故 $\lbrace u\_{\varepsilon} \rbrace$ 在 $H^{1}$ 中无界，既不模收敛也不弱收敛（弱收敛序列必有界；即使只看弱极限，$H^{1}$ 弱收敛蕴含 $L^{2}$ 弱收敛到同一极限，而 $\mathrm{sgn} \notin H^{1}(-1, 1)$，矛盾）。
3. $w\text{-}\lim\_{n\to\infty} \sin nt = 0$（Riemann-Lebesgue 引理，例 9.2）。$\sin^{2} nt = \frac{1 - \cos 2nt}{2}$，$\cos 2nt \rightharpoonup 0$（同理），故 $w\text{-}\lim\_{n\to\infty} \sin^{2} nt = \frac{1}{2}$。注意 $\|\sin^{2} nt\|\_{L^{2}}^{2} \to \frac{3\pi}{4} \neq \frac{\pi}{2} = \|\frac{1}{2}\|\_{L^{2}}^{2}$，弱收敛不保持范数——与习题 6 的不等式方向一致。
4. $|u\_j(t)| \leqslant \frac{1}{2j}$，故 $u\_j \to 0$ 一致收敛，从而在 $L^{2}$ 中模收敛到 $0$；$u\_j'(t) = \pm 1$（a.e.），$\|u\_j'\|\_{L^{2}} = 1$，故 $\|u\_j\|\_{H^{1}} \to 1 \neq 0$，不模收敛。在 $H^{1}(0, 1)$ 中 $u\_j \rightharpoonup 0$：对 $f \in L^{2}(0, 1)$，$\int\_0^{1} u\_j' f\, dt \to 0$（用阶梯函数逼近 $f$，在每个长度为 $\frac{1}{2j}$ 的半区间上 $u\_j' = \pm 1$ 的贡献正负抵消），结合 $u\_j \to 0$（在 $L^{2}$ 中）即得弱收敛到 $0$。
5. 取极小化序列 $\lbrace x\_j \rbrace$，$f(x\_j) \to m = \inf f$；强制性给出 $\lbrace x\_j \rbrace$ 有界；有限维 Bolzano-Weierstrass 给出收敛子列 $x\_{j\_k} \to x\_0$；$f$ 连续给出 $f(x\_0) = m$。无穷维失效的一步正是"有界序列有收敛子列"：闭球不再序列紧，必须把模收敛换成弱收敛、把连续性换成弱下半连续性——这正是定理 9.2 的三块拼图。
6. 对任意 $\|x^{\ast}\| \leqslant 1$，$\langle x^{\ast}, x\rangle = \lim \langle x^{\ast}, x\_n\rangle \leqslant \liminf \|x\_n\|$；对左端取 $\sup$ 即得 $\|x\| \leqslant \liminf \|x\_n\|$。几何意义：范数是"用全体单位泛函检验出的最大投影"，弱收敛保持每个投影的极限，故最大值至多下降，不会上升——这正是 §9.3 中 $D(v) \leqslant \liminf D(v\_j)$ 的抽象版（取 $X = H\_0^{1}(\Omega)$、范数为 $D(\cdot)^{1/2}$）。
7. $D(u\_0 + t\varphi) = D(u\_0) + 2t D(u\_0, \varphi) + t^{2} D(\varphi)$，故 $\left.\frac{d}{dt}\right|\_{t=0} D(u\_0 + t\varphi) = 2 D(u\_0, \varphi) = 2 \int\_{\Omega} \nabla u\_0 \cdot \nabla \varphi\, dx = 0$，$\forall \varphi \in C\_0^{\infty}(\Omega)$，即 $\int\_{\Omega} \nabla u\_0 \cdot \nabla \varphi\, dx = 0$。这就是调和方程的**弱形式**：$u\_0$ 未必 $C^{2}$、未必逐点满足 $\Delta u\_0 = 0$，但它满足对一切检验函数的积分恒等式。注 9.3 的问题至此有了第一个答案——直接方法给出的解首先是弱解；它是否 classical（$C^{2}$ 且逐点满足方程）是正则性理论的下一问，第十一讲与椭圆正则性理论将继续回答。

## 参考文献

[1] 张恭庆. 变分学讲义. 北京: 高等教育出版社, 2011. ISBN 978-7-04-031958-3.（第九讲，pp. 125–138）

[2] Øksendal, B. Stochastic Differential Equations: An Introduction with Applications. 5th edition. Berlin: Springer, 1998.（§3.1、§5.2）

[3] Nualart, D. The Malliavin Calculus and Related Topics. 2nd edition. Berlin: Springer, 2006.（§1.1、§1.2，命题 1.2.1）

[第八讲](2026-11-14-DrX-variational-lecture-08.html) · [第十讲](2026-11-19-DrX-variational-lecture-10.html)
