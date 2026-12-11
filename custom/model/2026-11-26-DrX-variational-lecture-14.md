# DrX-张恭庆《变分学讲义》第十四讲：对偶作用原理与 Ekeland 变分原理

**DrX Quantitative Research** · 2026年11月26日

[第十二讲](2026-11-26-DrX-variational-lecture-12.html) · [第十三讲](2026-11-26-DrX-variational-lecture-13.html)

第九至十一讲合龙了直接方法：第九讲提出取极小化序列的方案，第十讲给出 Sobolev 空间与 Rellich-Kondrachov 紧嵌入，第十一讲给出弱下半连续性的判定（凸性、Tonelli-Morrey 定理、拟凸性）。[第十二讲](2026-11-26-DrX-variational-lecture-12.html)把这套方法用于线性边值问题与特征值问题，[第十三讲](2026-11-26-DrX-variational-lecture-13.html)把极小元的存在性推进到正则性。本讲换一个方向：当泛函根本没有极小值、极小化方法失效时怎么办？以及，当弱拓扑太难用时，有没有只用度量拓扑的替代品？本讲的两个工具分别回答这两个问题：对偶作用原理处理 Hamilton 系统这种不定泛函的周期解，Ekeland 变分原理给出不依赖弱拓扑的近似极小点；再配上 Fréchet 导数、Palais-Smale 条件与 Nehari 技巧，临界点理论的入口就此打开。本讲按张恭庆《变分学讲义》第十四讲（[1]，pp. 203–218）逐节展开：§14.1 建立凸函数的共轭函数与 Fenchel-Moreau 定理；§14.2 用共轭函数把 Hamilton 系统的周期解问题化为约束极小值问题；§14.3 证明 Ekeland 变分原理；§14.4 引入 Fréchet 导数与 Palais-Smale 条件，并把两者结合成极小值存在的另一个判据；§14.5 用 Nehari 技巧在不定泛函中找非平凡临界点。最后一节是两本英文书的对应物：Øksendal 的 HJB 验证定理与最优控制的对偶表述，Nualart 的 Malliavin-Sobolev 空间与大偏差的 Legendre 结构。

## 一、凸函数的共轭函数：Legendre 变换的推广

### 1.1 从 Legendre 变换到次微分

第三讲介绍过 $\mathbb{R}^{n}$ 上一个函数 $f(x)$ 的 Legendre 变换 $f^{\ast}$ [1，§14.1]：

$$
f^{\ast}(\xi) = \xi \cdot \psi(\xi) - f(\psi(\xi)).
$$

其中 $x = \psi(\xi)$ 是 $\xi = \nabla f(x)$ 的反函数。这个变换的要点是梯度互逆：

$$
\xi = \nabla f(x), \qquad x = \nabla f^{\ast}(\xi).
$$

由此从 $f^{\ast}$ 可以回到 $f$，两者之间的联系是 $f(x) + f^{\ast}(\xi) = \langle \xi, x \rangle$ [1，§14.1]。但 Legendre 变换的适用范围非常有限：它的定义要求 $(\nabla f(x))^{-1}$ 处处存在，即 $f$ 必须光滑且梯度映射可逆。凸函数常常不可微——想想 $f(x) = |x|$ 在原点处——这时梯度不存在，Legendre 变换也就无从谈起。

取代梯度映射的是次微分 $x \mapsto \partial f(x)$ [1，§14.1]。设凸函数 $f$ 的定义域为 $D(f) = \lbrace x \in \mathbb{R}^{n} \mid f(x) < +\infty \rbrace$，则

$$
\xi \in \partial f(x) \Longleftrightarrow f(y) \geqslant f(x) + \langle \xi, y - x \rangle, \qquad \forall y \in D(f).
$$

几何上，$\xi$ 是 $f$ 在 $x$ 处的一条"支撑超平面"的斜率：函数图像整体位于这条切线之上。次微分是一个集值映射：$f$ 光滑时 $\partial f(x) = \lbrace \nabla f(x) \rbrace$ 是单点集；$f(x) = |x|$ 在 $x = 0$ 处 $\partial f(0) = \lbrack -1, 1 \rbrack$，是一整段。它的逆映射也是集值映射，若仍以 $\psi(\xi)$ 表示 $\partial f(x)$ 的逆（集值）映射，则 $\psi(\xi) = \lbrace x \in D(f) \mid \xi \in \partial f(x) \rbrace$，即 $x \in \psi(\xi)$ 当且仅当 $x$ 使函数 $f(y) - \langle \xi, y \rangle$ 达到极小值 [1，§14.1]。

### 1.2 定义 14.1 与七条性质

把 Legendre 变换的公式改写成上确界形式，就得到适用于一切凸函数的定义 [1，§14.1，定义 14.1]：

**定义 14.1（共轭函数）** 设 $f: \mathbb{R}^{n} \to \bar{\mathbb{R}} = \mathbb{R}^{1} \cup \lbrace +\infty \rbrace$ 是真（proper）函数，即 $D(f) \ne \varnothing$。把 $f^{\ast}(\xi) = \sup\_{x \in \mathbb{R}^{n}} \lbrace \langle \xi, x \rangle - f(x) \rbrace$ 称为 $f$ 的共轭函数，也有人称它为 $f$ 的 Fenchel 变换。

这里"真函数"的意思是 $f$ 不恒等于 $+\infty$：至少在一点处取有限值，否则上确界恒为 $-\infty$，共轭函数没有意义。共轭函数有下列简单性质 [1，§14.1]：

(1) $f^{\ast}$ 是下半连续的函数。这是因为 $f^{\ast}$ 是一族仿射函数 $\xi \mapsto \langle \xi, x \rangle - f(x)$ 的上确界，而仿射函数既是凸的又是下半连续的，凸下半连续函数族的上确界还是凸下半连续的。注意这个论证完全不要求 $f$ 本身凸：任何函数的共轭函数都是凸的——共轭运算自带凸化效果。

(2) 若 $f$ 是真的、下半连续的凸函数，则 $f^{\ast}$ 是真函数。证明是全讲第一次使用凸集分离定理：因为 $f$ 是真的，存在 $x\_{0} \in \mathbb{R}^{n}$ 使 $f(x\_{0}) < +\infty$，于是上方图 $\mathrm{epi}(f) = \lbrace (x, t) \in \mathbb{R}^{n} \times \mathbb{R}^{1} \mid f(x) \leqslant t \rbrace$ 是余集非空的闭凸集。取 $t\_{0} < f(x\_{0})$，则 $(x\_{0}, t\_{0}) \notin \mathrm{epi}(f)$，应用分离定理，存在 $(x\_{0}^{\ast}, \lambda) \in \mathbb{R}^{n} \times \mathbb{R}^{1}$ 与 $\alpha \in \mathbb{R}^{1}$ 使 $\langle x\_{0}^{\ast}, x \rangle + \lambda t > \alpha > \langle x\_{0}^{\ast}, x\_{0} \rangle + \lambda t\_{0}$，对一切 $(x, t) \in \mathrm{epi}(f)$ 成立 [1，§14.1，式 (14.2)]。特别取 $t = f(x\_{0})$ 可得 $\lambda > 0$，于是 $\langle -\frac{1}{\lambda} x\_{0}^{\ast}, x \rangle - f(x) < -\frac{\alpha}{\lambda}$，即 $f^{\ast}(-\frac{x\_{0}^{\ast}}{\lambda}) < -\frac{\alpha}{\lambda} < +\infty$。这里有一个值得注意的细节：原书称所用的分离定理为"Ascoli 分离定理"，转写稿已加按语——Ascoli 定理是关于等度连续函数族列紧性的定理，此处应为 Hahn-Banach 分离定理之误。

(3) 若 $f \leqslant g$，则 $g^{\ast} \leqslant f^{\ast}$。单调性反转：原函数越大，共轭函数越小。这个性质在 §14.2 中是关键：由增长上界 $H \leqslant C(|u|^{2} + |\xi|^{2})$ 推出共轭函数的下界。

(4) Young 不等式：$\langle x^{\ast}, x \rangle \leqslant f(x) + f^{\ast}(x^{\ast})$。这直接由共轭函数的定义得到：$f^{\ast}(x^{\ast})$ 是 $\langle x^{\ast}, y \rangle - f(y)$ 关于 $y$ 的上确界，当然不小于在 $y = x$ 处的值。

(5) $f(x) + f^{\ast}(x^{\ast}) = \langle x^{\ast}, x \rangle \Longleftrightarrow x^{\ast} \in \partial f(x)$。证明是一串等价变形：$x^{\ast} \in \partial f(x)$ 当且仅当 $\langle x^{\ast}, y - x \rangle \leqslant f(y) - f(x)$ 对一切 $y$ 成立，当且仅当 $\langle x^{\ast}, y \rangle - f(y) \leqslant \langle x^{\ast}, x \rangle - f(x)$ 对一切 $y$ 成立，当且仅当 $f^{\ast}(x^{\ast}) \leqslant \langle x^{\ast}, x \rangle - f(x)$；连同 Young 不等式即得结论 [1，§14.1]。这条性质是全讲的枢纽：共轭函数取到等号，恰好就是次微分关系——§14.2 中 Lagrange 乘子方程与 Hamilton 系统之间的翻译，全靠它。

(6) 平移与线性扰动：若 $g(x) = f(x - x\_{0}) + \langle x\_{0}^{\ast}, x \rangle + a$，则 $g^{\ast}(x^{\ast}) = f^{\ast}(x^{\ast} - x\_{0}^{\ast}) + \langle x^{\ast}, x\_{0} \rangle - (a + \langle x\_{0}^{\ast}, x\_{0} \rangle)$。

(7) 伸缩：若 $g(x) = f(\lambda x)$，$\lambda > 0$，则 $g^{\ast}(x^{\ast}) = f(x^{\ast} / \lambda)$。注意原文此处作 $g^{\ast}(x^{\ast}) = f(x^{\ast} / \lambda)$，即共轭函数的自变量被 $\lambda$ 除——与 Legendre 变换的伸缩规律一致。

只要 $f^{\ast}$ 是真函数，就可以再定义它的共轭函数 $f^{\ast\ast}$；由性质 (1)，$f^{\ast\ast}$ 还是真的、凸的、下半连续的函数 [1，§14.1]。

### 1.3 定理 14.1：Fenchel-Moreau 定理

**定理 14.1（Fenchel-Moreau 定理）** 若 $f$ 是一个真的、下半连续的凸函数，则 $f^{\ast\ast} = f$ [1，§14.1，定理 14.1]。

这个定理说：对真的下半连续凸函数，共轭运算是对合的——做两次就回到自己。它是凸分析的基石，地位相当于 Fourier 变换的反演公式。证明分两半：一半是容易的，由 Young 不等式，$f^{\ast\ast}(x) = \sup\_{x^{\ast}} \lbrace \langle x^{\ast}, x \rangle - f^{\ast}(x^{\ast}) \rbrace \leqslant f(x)$ 对一切 $x$ 成立；另一半是困难的，要证反向不等式。

反证法：倘若存在 $x\_{0}$ 使 $f^{\ast\ast}(x\_{0}) < f(x\_{0})$，则点 $(x\_{0}, f^{\ast\ast}(x\_{0})) \notin \mathrm{epi}(f)$，分离定理给出不等式 (14.2)，其中 $t\_{0} = f^{\ast\ast}(x\_{0})$。分三种情形讨论 [1，§14.1]：

情形一，$f(x\_{0}) < +\infty$。此时 (14.2) 中的 $\lambda > 0$，并且 $\langle x\_{0}^{\ast}, x \rangle + \lambda f(x) > \alpha$ 对一切 $x \in D(f)$ 成立。于是 $f^{\ast}(-\frac{x\_{0}^{\ast}}{\lambda}) \leqslant -\frac{\alpha}{\lambda}$，再按 $f^{\ast\ast}$ 的定义，$f^{\ast\ast}(x\_{0}) \geqslant \langle -\frac{x\_{0}^{\ast}}{\lambda}, x\_{0} \rangle - f^{\ast}(-\frac{x\_{0}^{\ast}}{\lambda})$，从而 $\langle x\_{0}^{\ast}, x\_{0} \rangle + \lambda f^{\ast\ast}(x\_{0}) \geqslant \alpha$，即式 (14.3)。这与 (14.2)（取 $t\_{0} = f^{\ast\ast}(x\_{0})$ 时右端严格小于 $\alpha$）矛盾。

情形二，$f^{\ast\ast}(x\_{0}) < +\infty$。原书说"同样蕴含了 $\lambda > 0$，那么依旧导出矛盾"——$\lambda < 0$ 时取 $t \to +\infty$ 会直接破坏分离不等式 (14.2)，故 $\lambda \geqslant 0$；$\lambda = 0$ 的情形则由下面情形三的 $n \to \infty$ 论证排除（它会迫使 $f^{\ast\ast}(x\_{0}) = +\infty$，与本情形的 $f^{\ast\ast}(x\_{0}) < +\infty$ 矛盾），于是 $\lambda > 0$，回到情形一的推导，同样得到矛盾。

情形三，剩下 $f(x\_{0}) = f^{\ast\ast}(x\_{0}) = +\infty$ 以及 $\lambda = 0$ 的情形。由 (14.2)，存在 $\varepsilon > 0$ 使 $\langle x\_{0}^{\ast}, x - x\_{0} \rangle \geqslant \varepsilon$ 对一切 $x \in D(f)$ 成立，即式 (14.4)：整个定义域 $D(f)$ 被严格地推到超平面 $\langle x\_{0}^{\ast}, x - x\_{0} \rangle = 0$ 的一侧，离 $x\_{0}$ 至少 $\varepsilon$ 远。因为 $f^{\ast}$ 是真的，存在 $x\_{1}^{\ast}$ 使 $f^{\ast}(x\_{1}^{\ast}) < +\infty$，而且 $\langle x\_{1}^{\ast}, x \rangle - f(x) - f^{\ast}(x\_{1}^{\ast}) \leqslant 0$，即式 (14.5)。联合 (14.4) 与 (14.5)，对一切 $n \in \mathbb{N}$ 有 $\langle x\_{1}^{\ast} - n x\_{0}^{\ast}, x \rangle + n\langle x\_{0}^{\ast}, x\_{0} \rangle + n\varepsilon - f(x) - f^{\ast}(x\_{1}^{\ast}) \leqslant 0$，即得 $f^{\ast}(x\_{1}^{\ast} - n x\_{0}^{\ast}) + n\langle x\_{0}^{\ast}, x\_{0} \rangle + n\varepsilon - f^{\ast}(x\_{1}^{\ast}) \leqslant 0$，或 $n\varepsilon + \langle x\_{1}^{\ast}, x\_{0} \rangle - f^{\ast}(x\_{1}^{\ast}) \leqslant \langle x\_{1}^{\ast} - n x\_{0}^{\ast}, x\_{0} \rangle - f^{\ast}(x\_{1}^{\ast} - n x\_{0}^{\ast}) \leqslant f^{\ast\ast}(x\_{0})$。令 $n \to \infty$，左端趋向 $+\infty$，得到 $f^{\ast\ast}(x\_{0}) = +\infty$。但反证假设是 $f^{\ast\ast}(x\_{0}) < f(x\_{0})$，在情形三中 $f(x\_{0}) = +\infty$，故假设即 $f^{\ast\ast}(x\_{0}) < +\infty$，与刚得到的 $f^{\ast\ast}(x\_{0}) = +\infty$ 矛盾。原书此处写得极简，容易读错矛盾点：矛盾的不是"$+\infty$ 本身"，而是 $n \to \infty$ 的论证把 $f^{\ast\ast}(x\_{0})$ 推到了 $+\infty$，而反证假设要求它有限。

这个证明值得反复读：它把一个分析问题（$f^{\ast\ast} = f$）完全归结为几何（点与闭凸集的分离），而分离定理的三种情形恰好对应 $f(x\_{0})$ 与 $f^{\ast\ast}(x\_{0})$ 有限还是无穷的三种组合。

由此立刻得到两个推论 [1，§14.1]：

**推论 14.1** 对于一个真的、下半连续的凸函数 $f$，有 $\xi \in \partial f(x) \Longleftrightarrow x \in \partial f^{\ast}(\xi)$。这是 Fenchel-Moreau 定理与性质 (5) 的直接推广：次微分关系在共轭下互逆。§14.2 的全部翻译工作都建立在这一个等价关系上。

**推论 14.2** 设 $f: \mathbb{R}^{n} \to \bar{\mathbb{R}}$ 是一个真函数，则 $f^{\ast\ast} = \mathrm{conv}(f) = \sup \lbrace \varphi: \mathbb{R}^{n} \to \bar{\mathbb{R}} \mid \varphi(x) \leqslant f(x), \forall x \in \mathbb{R}^{n}, \varphi \text{ 是凸函数} \rbrace$。也就是说，二次共轭是从下方逼近 $f$ 的最大凸函数，即 $f$ 的凸包络。证明：设 $g \leqslant f$ 是凸的，则它是真、凸的；由性质 (3)，$f^{\ast} \leqslant g^{\ast}$，并且 $g^{\ast\ast} \leqslant f^{\ast\ast}$；再由 Fenchel-Moreau 定理，$g = g^{\ast\ast} \leqslant f^{\ast\ast}$。于是 $f^{\ast\ast}$ 比一切在 $f$ 下方的凸函数都大，而 $f^{\ast\ast}$ 本身是凸的且 $f^{\ast\ast} \leqslant f$，故它就是凸包络。

### 1.4 例 14.1 与例 14.2：两个算得出来的共轭

**例 14.1** 若 $f(x) = |x|^{p} / p$，$1 < p < \infty$，其中 $|x| = (x\_{1}^{2} + x\_{2}^{2} + \cdots + x\_{n}^{2})^{1/2}$，则 $f^{\ast}(\xi) = \frac{1}{p'} |\xi|^{p'}$，其中 $\frac{1}{p} + \frac{1}{p'} = 1$ [1，§14.1，例 14.1]。原书此处只给结论不给证明，补上验算：固定 $\xi$，函数 $x \mapsto \langle \xi, x \rangle - |x|^{p} / p$ 在 $x$ 与 $\xi$ 同向、$|x| = |\xi|^{1/(p-1)} = |\xi|^{p'-1}$ 处取极大，极大值为 $|\xi|^{p'} - \frac{1}{p} |\xi|^{p'} = \frac{1}{p'} |\xi|^{p'}$。最常用的情形是 $p = 2.00$：$f(x) = \frac{1}{2} |x|^{2}$ 的共轭是它自己，$f^{\ast}(\xi) = \frac{1}{2} |\xi|^{2}$——二次函数是自对偶的，这正是 §14.2 中增长条件 (14.6) 的原型：$H$ 被二次函数从上方控制，共轭函数就被二次函数从下方控制。

**例 14.2** 若 $f(x) = |x|$，则 $f^{\ast}(\xi) = 0$，当 $|\xi| \leqslant 1$；$f^{\ast}(\xi) = +\infty$，当 $|\xi| > 1$ [1，§14.1，例 14.2]。证明：$f^{\ast}(\xi) = \sup\_{x} \lbrace \langle \xi, x \rangle - |x| \rbrace$。当 $|\xi| > 1$ 时，取 $x = t\xi$ 并令 $t \to +\infty$，则 $\langle \xi, x \rangle - |x| = t(|\xi|^{2} - |\xi|) \to +\infty$，故 $f^{\ast}(\xi) = +\infty$；当 $|\xi| \leqslant 1$ 时，$\langle \xi, x \rangle - |x| \leqslant 0$，再取 $x = 0$，即得 $f^{\ast}(\xi) = 0$。这个例子揭示了共轭函数的一种典型形态：范数的共轭是单位球的示性函数——对偶变量一旦越出单位球，共轭值立刻跳到 $+\infty$，即对偶问题自带一个"硬约束"。第十一讲例 11.1 的 Dirichlet 能量 $\frac{1}{2} |\nabla u|^{2}$ 与本例合起来看：二次增长给出二次共轭（软的、处处有限），线性增长给出示性共轭（硬的、带约束）——增长阶决定共轭的形态，这条对应关系在 §14.2 的下界估计里会直接用到。

## 二、对偶作用原理：不定泛函如何求周期解

### 2.1 为什么极小化方法失效

给定一个凸的 Hamilton 函数 $H \in C^{1}(\mathbb{R}^{N} \times \mathbb{R}^{N})$，求向量值周期函数 $(u(t), \xi(t)) \in \mathbb{R}^{N} \times \mathbb{R}^{N}$ 满足 Hamilton 方程组 [1，§14.2，式 (14.7)]：

$$
\dot{\xi}(t) = H\_{u}(u(t), \xi(t)), \qquad \dot{u}(t) = -H\_{\xi}(u(t), \xi(t)).
$$

它对应的作用量泛函是 $\int \lbrack \langle \xi, \dot{u} \rangle - H(u, \xi) \rbrack dt$。问题在于这个泛函是不定的：既无上界又无下界。沿 $\xi$ 方向把它拉向 $+\infty$，泛函值可以任意大；沿 $u$ 方向做文章，又可以任意小。极小化方法——取极小化序列、证弱收敛、证极限是极小元——连第一步都迈不出去，因为下确界是 $-\infty$，极小化序列没有意义。第八讲的 Hamilton 量守恒与第五讲的 Noether 定理告诉我们 Hamilton 系统的解长什么样，但没有告诉我们解是否存在。对偶作用原理的想法是：如果 $H$ 关于 $(u, \xi)$ 是凸的，就用共轭函数 $H^{\ast}$ 把问题"翻"过来，变成一个可以求极小值的问题。

### 2.2 周期待定与参数 $\lambda$

周期解的周期本身是待定的。原书引进一个参数 $\lambda > 0$，先求下列方程的一个以 $2\pi$ 为周期的解 $(v(t), \eta(t)) \in \mathbb{R}^{N} \times \mathbb{R}^{N}$ [1，§14.2，式 (14.8)]：

$$
\dot{\eta}(t) = \lambda H\_{v}(v(t), \eta(t)), \qquad \dot{v}(t) = -\lambda H\_{\eta}(v(t), \eta(t)).
$$

如果已经求得 $(v(t), \eta(t))$ 满足 (14.8)，令 $u(t) = v(\lambda^{-1} t)$，$\xi(t) = \eta(\lambda^{-1} t)$，它们就满足 (14.7)，并且以 $2\lambda\pi$ 为周期 [1，§14.2]。也就是说，$\lambda$ 的作用是把"周期待定"的问题标准化成"周期固定为 $2\pi$"的问题，待求的周期被编码进参数 $\lambda$ 里；最后验证 $\lambda > 0$，周期就是有限正数。增长条件是 [1，§14.2，式 (14.6)]：

$$
0 \leqslant H(u, \xi) \leqslant C(|u|^{2} + |\xi|^{2}).
$$

它说 $H$ 非负且至多二次增长——这正是例 14.1 的情形：二次上界的共轭给出二次下界，对偶泛函从而是强制的。

### 2.3 对偶问题 (14.9)

现在把问题 (14.8) 转化为一个约束极小值问题 [1，§14.2，式 (14.9)]：求 $(w, \rho) \in X := H^{1}\_{per}(0, 2\pi)^{2} = \lbrace (w, \rho) \in H^{1}(0, 2\pi) \mid w(0) = w(2\pi), \rho(0) = \rho(2\pi) \rbrace$，满足

$$
I(w, \rho) = \int\_{0}^{2\pi} H^{\ast}(\dot{\rho}(t), -\dot{w}(t)) dt,
$$

$$
G(w, \rho) = \int\_{0}^{2\pi} (-\dot{\rho}(t) \cdot w(t) + \dot{w}(t) \cdot \rho(t)) dt = -\pi.
$$

这个形式初看突兀，拆开看却很自然：$(\dot{\rho}, -\dot{w})$ 是对偶变量——把原问题里的"速度" $(\dot{v}, \dot{\eta})$ 换成共轭函数的自变量；$H^{\ast}$ 代替 $H$，泛函就从不定变成了凸的（共轭函数恒凸）；约束 $G(w, \rho) = -\pi$ 固定一个非零的"辛面积"，它排除平凡解 $(w, \rho) = (\theta, \theta)$，并给 Lagrange 乘子提供归一化。分部积分（周期边界项消失）给出 $G(w, \rho) = -2\int\_{0}^{2\pi} \dot{\rho}(t) \cdot w(t) dt$，即 $G$ 对 $w$ 和 $\rho$ 都是线性的 [1，§14.2]。使用记号 $\langle (w, \rho), (u, \xi) \rangle = \int\_{0}^{2\pi} (w \cdot u + \rho \cdot \xi) dt$，直接计算得到

$$
\langle G'((w, \rho)), (u, \xi) \rangle = 2\langle (-\dot{\rho}, \dot{w}), (u, \xi) \rangle = 2\langle (-\dot{\xi}, \dot{u}), (w, \rho) \rangle,
$$

$$
\langle I'((w, \rho)), (u, \xi) \rangle = \int\_{0}^{2\pi} (H^{\ast})'(\dot{\rho}(t), -\dot{w}(t)) \cdot (\dot{\xi}(t), -\dot{u}(t)) dt.
$$

第二个等式中的分部积分值得验算：$\int\_{0}^{2\pi} (-\dot{\rho} \cdot u + \dot{w} \cdot \xi) dt = \int\_{0}^{2\pi} (\rho \cdot \dot{u} - w \cdot \dot{\xi}) dt$，周期边界项 $\lbrack -\rho \cdot u + w \cdot \xi \rbrack\_{0}^{2\pi}$ 为零。

### 2.4 五条结论：直接方法在对偶问题上复活

对偶问题的好处是：$I$ 凸、$G$ 线性，直接方法的全套装备又能用了。原书列出五条结论 [1，§14.2]：

(1) $M = G^{-1}(-\pi) \ne \varnothing$。因为 $G(w, \rho) = -2\int\_{0}^{2\pi} \dot{\rho}(t) \cdot w(t) dt$ 对 $w$ 和 $\rho$ 都是线性的，取一组合适的三角函数（例如 $w = \frac{\cos t}{\sqrt{2}}$，$\rho = \frac{\sin t}{\sqrt{2}}$，见本讲习题 7）即可使 $G = -\pi$。

(2) $G'((w, \rho)) \ne (\theta, \theta)$，对一切 $(w, \rho) \in M$。因为从 (14.9) 可见在 $M$ 上 $w \ne \theta$，$\rho \ne \theta$——若其中一个为零向量函数，$G$ 的积分恒为零，不可能等于 $-\pi$。这条结论保证 Lagrange 乘子定理可用：约束流形在每一点都有非退化的法向。

(3) $I$ 是一个下方有界的凸泛函，在 $X$ 上是连续的，从而也是序列弱下半连续的。只需验证下方有界：联合 (14.6)、共轭函数的性质 (3)（单调反转）与例 14.1，可得 $H^{\ast}(w, \rho) \geqslant \frac{1}{C}(|w|^{2} + |\rho|^{2})$，以及 $I(w, \rho) \geqslant \frac{1}{C}\int\_{0}^{2\pi} (|\dot{w}|^{2} + |\dot{\rho}|^{2}) dt$。这里常数 $C$ 允许重新标定：精确计算共轭函数 $\frac{1}{4C}(|w|^{2} + |\rho|^{2})$，数值因子 4.00 可以吸收进 $C$ 里。

(4) $I$ 是强制的。注意到在 $M$ 上没有常值向量函数——常值函数的导数为零，$G = 0 \ne -\pi$——所以 $\|(w, \rho)\| = (\int\_{0}^{2\pi} (|\dot{w}|^{2} + |\dot{\rho}|^{2}) dt)^{1/2}$ 是一个等价模：它控制了 $H^{1}$ 范数（常值部分被约束排除，Poincaré 不等式补上其余部分）。于是 $\|(w, \rho)\| \to \infty$ 时 $I(w, \rho) \to +\infty$。

(5) $M$ 是弱序列闭的。若 $\lbrace (w\_{j}, \rho\_{j}) \rbrace \subset M$ 在 $X$ 上弱收敛到 $(w\_{0}, \rho\_{0})$，则 Rellich 紧嵌入给出 $L^{2}$ 强收敛 $w\_{j} \to w\_{0}$，$\rho\_{j} \to \rho\_{0}$；而 $G$ 的被积函数是"弱收敛的导数"乘"强收敛的函数"，取极限得 $G(w\_{0}, \rho\_{0}) = \lim G(w\_{j}, \rho\_{j}) = -\pi$。于是 $(w\_{0}, \rho\_{0}) \in M$。

(3)(4)(5) 合起来正是第十一讲定理 11.3 的全部假设：弱下半连续性加强制性加弱序列闭的容许集。于是存在 $(w\_{0}, \rho\_{0}) \in M$ 成为约束极值问题 (14.9) 的极小点。再应用 Lagrange 乘子定理，存在 $\lambda \in \mathbb{R}^{1}$ 满足 $I'(w\_{0}, \rho\_{0}) + \frac{\lambda}{2} G'(w\_{0}, \rho\_{0}) = 0$，即 [1，§14.2，式 (14.10)]：

$$
(H^{\ast})'(\dot{\rho}\_{0}, -\dot{w}\_{0}) = \lambda(w\_{0}, \rho\_{0}).
$$

### 2.5 从 (14.10) 回到 Hamilton 系统

利用共轭函数的次梯度与原来函数的次梯度之间的互逆关系，即推论 14.1，方程 (14.10) 等价于 [1，§14.2，式 (14.11)]：

$$
\dot{\rho}\_{0}(t) = H\_{w}(\lambda w\_{0}(t), \lambda \rho\_{0}(t)), \qquad \dot{w}\_{0}(t) = -H\_{\rho}(\lambda w\_{0}(t), \lambda \rho\_{0}(t)).
$$

这里的翻译是逐点的：$(H^{\ast})'(\dot{\rho}\_{0}, -\dot{w}\_{0}) = \lambda(w\_{0}, \rho\_{0})$ 按性质 (5) 与推论 14.1 意味着 $(\dot{\rho}\_{0}, -\dot{w}\_{0}) \in \partial H(\lambda w\_{0}, \lambda \rho\_{0})$，光滑情形写成偏导数即 (14.11)。再令 $\eta = \lambda \rho\_{0}$，$v = \lambda w\_{0}$，代入 (14.11) 即得 (14.8)。一个注记：原书 (14.11) 中 $H\_{w}$ 与 $H\_{\rho}$ 的第一个自变量印作 $t$，但按 (14.6)，$H \in C^{1}(\mathbb{R}^{N} \times \mathbb{R}^{N})$ 不显含 $t$，此处 $t$ 疑为排版多余，转写稿已加按语；上式按修正后的写法给出。

### 2.6 $\lambda > 0$ 的验证：乘子不能为零

还剩最后一步：验证 $\lambda > 0$，否则缩放 $u(t) = v(\lambda^{-1} t)$ 没有意义（$\lambda = 0$ 时 (14.8) 退化为常值解，$\lambda < 0$ 时时间反向）。在 (14.10) 的两边同乘 $(\dot{\rho}\_{0}, -\dot{w}\_{0})$ 再积分，得到 $\langle (H^{\ast})'(\dot{\rho}\_{0}, -\dot{w}\_{0}), (\dot{\rho}\_{0}, -\dot{w}\_{0}) \rangle = -\lambda G(w\_{0}, \rho\_{0}) = \lambda \pi$ [1，§14.2]。这个等式本身就很漂亮：乘子的符号被约束值 $-\pi$ 锁定了。

先证 $\lambda \geqslant 0$。由 (14.6)，$0 \leqslant H \leqslant C(|u|^{2} + |\xi|^{2})$，$H(\theta, \theta) = 0$ 是全局极小值，故 $\nabla H(\theta, \theta) = (\theta, \theta)$；再利用共轭函数的性质 (5)，$H^{\ast}(\theta, \theta) = -H(\theta, \theta) = 0$。由于 $H^{\ast}$ 是凸函数，一阶不等式给出 $H^{\ast}(\theta, \theta) - H^{\ast}(\dot{\rho}\_{0}, -\dot{w}\_{0}) \geqslant -\langle (H^{\ast})'(\dot{\rho}\_{0}, -\dot{w}\_{0}), (\dot{\rho}\_{0}, -\dot{w}\_{0}) \rangle$，即 $\langle (H^{\ast})'(\dot{\rho}\_{0}, -\dot{w}\_{0}), (\dot{\rho}\_{0}, -\dot{w}\_{0}) \rangle \geqslant H^{\ast}(\dot{\rho}\_{0}, -\dot{w}\_{0}) \geqslant 0$。于是 $\lambda \pi \geqslant 0$，$\lambda \geqslant 0$。

再证 $\lambda \ne 0$。用反证法：倘若 $\lambda = 0$，则 $(H^{\ast})'(\dot{\rho}\_{0}, -\dot{w}\_{0}) = (\theta, \theta)$；再利用推论 14.1，可见 $\dot{\rho}\_{0} = H\_{u}(\theta, \theta)$，$\dot{w}\_{0} = -H\_{\rho}(\theta, \theta)$；注意到条件 (14.6)，推出 $(H\_{u}(\theta, \theta), H\_{\rho}(\theta, \theta)) = (\theta, \theta)$，即 $(w\_{0}, \rho\_{0})$ 是常值函数——但 $M$ 上没有常值向量函数，这与结论 (2) 矛盾。于是 $\lambda > 0$，周期解存在，周期为 $2\lambda\pi$。注意 $\lambda$ 的具体数值由极小元 $(w\_{0}, \rho\_{0})$ 决定，不预先给定；本讲习题 7 的谐振子例子中 $\lambda = 1.00$，周期恰为 $2\pi$。

## 三、Ekeland 变分原理：只用度量拓扑的极小化方法

### 3.1 动机：弱拓扑太难用

前面介绍过的求极值的方法，除了一些特殊的情形（主要是线性问题）可以采用正交投影外，都离不开弱收敛：弱序列下半连续性、弱列紧性。弱拓扑比较复杂，不那么容易掌握，验证起来也比较麻烦。Ekeland 变分原理是 Ekeland 于 1970 年提出来的一条基本定理 [1，§14.3]：它只用到度量拓扑，不涉及弱拓扑，更不涉及各种紧性。代价是：它不直接给出极小值，只给出"近似极小点"——但配上 Palais-Smale 条件，这些近似极小点就能收敛成真极小点。

### 3.2 定理 14.2 的陈述：三条结论各管什么

**定理 14.2（Ekeland）** 设 $(X, d)$ 是一个完备的度量空间。又设 $f: X \to \mathbb{R}^{1} \cup \lbrace +\infty \rbrace$ 是真函数，即 $f \not\equiv +\infty$。若 $f$ 下方有界并且是下半连续的，又若存在 $\varepsilon > 0$，存在 $x\_{\varepsilon} \in X$，使得 $f(x\_{\varepsilon}) < \inf\_{X} f + \varepsilon$，则存在 $y\_{\varepsilon} \in X$ 使得 [1，§14.3，定理 14.2]：

(1) $f(y\_{\varepsilon}) \leqslant f(x\_{\varepsilon})$；

(2) $d(y\_{\varepsilon}, x\_{\varepsilon}) \leqslant 1$；

(3) $f(x) > f(y\_{\varepsilon}) - \varepsilon d(y\_{\varepsilon}, x)$，对一切 $x \in X \backslash \lbrace y\_{\varepsilon} \rbrace$。

三条结论各有分工：(1) 说 $y\_{\varepsilon}$ 不比出发点 $x\_{\varepsilon}$ 差——它仍是"差不多极小"的点；(2) 说 $y\_{\varepsilon}$ 离出发点不远，距离不超过 1.00；(3) 是实质：$y\_{\varepsilon}$ 是函数 $f(x) + \varepsilon d(y\_{\varepsilon}, x)$ 的极小点。注意这个扰动函数依赖于 $y\_{\varepsilon}$ 自身：它在 $y\_{\varepsilon}$ 处取到极小值，离开 $y\_{\varepsilon}$ 时，$f$ 的下降至多以斜率 $\varepsilon$ 被距离项抵消。换句话说，$y\_{\varepsilon}$ 是一个"斜率不超过 $\varepsilon$ 的近似临界点"——在可微情形，(3) 推出 $\|f'(y\_{\varepsilon})\| \leqslant \varepsilon$（见 §14.4 推论 14.4 的证明）。

### 3.3 证明的三步：递归、收敛、验证

证明 在这个定理中 $y\_{\varepsilon}$ 是一个依赖于自身 $y\_{\varepsilon}$ 的函数 $f(x) + \varepsilon d(y\_{\varepsilon}, x)$ 的极小点 [1，§14.3]。

1° 用递归的办法确定出一个收敛序列。先选择 $u\_{0} = x\_{\varepsilon}$。假设 $u\_{n}$ 已经选定，令 $S\_{n} = \lbrace w \in X \mid f(w) \leqslant f(u\_{n}) - \varepsilon d(w, u\_{n}) \rbrace$。$S\_{n}$ 是"从 $u\_{n}$ 出发、沿斜率 $\varepsilon$ 还能继续下降的点集"：$w \in S\_{n}$ 意味着 $f(w) + \varepsilon d(w, u\_{n}) \leqslant f(u\_{n})$。因为 $u\_{n} \in S\_{n}$，所以 $S\_{n} \ne \varnothing$。选择 $u\_{n+1} \in S\_{n}$ 满足 $f(u\_{n+1}) - \inf\_{S\_{n}} f \leqslant \frac{1}{2} \lbrack f(u\_{n}) - \inf\_{S\_{n}} f \rbrack$，$n = 0, 1, 2, \cdots$。这一步的含义是：每一步都把"$S\_{n}$ 里还能下降的余量"至少减半——不是任取一个下降点，而是取一个"差不多最优"的下降点。这个"减半"是后面 (14.13) 的来源。

2° 如此得到的序列 $\lbrace u\_{n} \rbrace$ 是一个 Cauchy 列。事实上，$\varepsilon d(u\_{n}, u\_{m}) \leqslant f(u\_{n}) - f(u\_{m})$，对一切 $m \geqslant n$ 成立，即式 (14.12) [1，§14.3]。这个估计的来源是嵌套性：$u\_{m} \in S\_{n}$（$m \geqslant n$ 时 $S\_{m} \subset S\_{n}$ 的归纳），于是按 $S\_{n}$ 的定义即得。因为 $\lbrace f(u\_{n}) \rbrace$ 是递减的，而且 $f$ 是下方有界的，所以当 $n, m \to \infty$ 时，$f(u\_{n}) - f(u\_{m}) \to 0$，从而 $\lbrace u\_{n} \rbrace$ 是 Cauchy 列。完备性给出 $u^{\ast} \in X$ 使 $u\_{n} \to u^{\ast}$；再由 $f$ 的下半连续性，得到 $f(u^{\ast}) \leqslant \liminf\_{n \to \infty} f(u\_{n}) \leqslant \liminf\_{n \to \infty} \inf\_{S\_{n}} f$，即式 (14.13)。注意这里只用了度量空间的完备性与 $f$ 的下半连续性，没有用到任何弱收敛——这正是 Ekeland 原理"便宜"的地方。

3° 验证 $y\_{\varepsilon} = u^{\ast}$ 满足 (1)–(3)。由于 $\lbrace f(u\_{n}) \rbrace$ 是递减的，$f(y\_{\varepsilon}) = f(u^{\ast}) \leqslant f(u\_{n}) \leqslant f(u\_{0}) = f(x\_{\varepsilon})$，从而 (1) 成立。又由 (14.12)，$\varepsilon d(x\_{\varepsilon}, y\_{\varepsilon}) = \varepsilon d(u\_{0}, u^{\ast}) \leqslant f(x\_{\varepsilon}) - f(u^{\ast}) \leqslant f(x\_{\varepsilon}) - \inf\_{X} f < \varepsilon$，故 $d(x\_{\varepsilon}, y\_{\varepsilon}) < 1.00$，结论 (2) 成立——这里用到了 $f(u^{\ast}) \geqslant \inf\_{X} f$ 与出发点 $f(x\_{\varepsilon}) < \inf\_{X} f + \varepsilon$。最后用反证法证明 (3)：若 $y\_{\varepsilon} = u^{\ast}$ 不满足 (3)，则存在 $w \ne u^{\ast}$ 使得 $f(w) \leqslant f(u^{\ast}) - \varepsilon d(u^{\ast}, w)$，即式 (14.14)。由 (14.12) 可得 $\varepsilon d(u\_{n}, u^{\ast}) \leqslant f(u\_{n}) - f(u^{\ast})$，即 $f(u^{\ast}) \leqslant f(u\_{n}) - \varepsilon d(u\_{n}, u^{\ast})$，即式 (14.15)。联合 (14.14) 和 (14.15)，用三角不等式 $d(u\_{n}, w) \leqslant d(u\_{n}, u^{\ast}) + d(u^{\ast}, w)$ 推得 $f(w) \leqslant f(u\_{n}) - \varepsilon d(u\_{n}, w)$ 对一切 $n$ 成立，从而 $w \in \bigcap\_{n=1}^{\infty} S\_{n}$；再由 (14.13)，$f(u^{\ast}) \leqslant f(w)$，这与 (14.14) 矛盾（(14.14) 给出 $f(w) \leqslant f(u^{\ast}) - \varepsilon d(u^{\ast}, w) < f(u^{\ast})$，因为 $w \ne u^{\ast}$）。$\qquad \square$

### 3.4 推论 14.3 与原理的边界

**推论 14.3** 设 $(X, d)$ 是一个完备度量空间，又设 $f: X \to \mathbb{R}^{1} \cup \lbrace +\infty \rbrace$ 是真的、下方有界的、下半连续的函数，则对一切 $\varepsilon > 0$，存在 $y\_{\varepsilon} \in X$，使得 $f(x) > f(y\_{\varepsilon}) - \varepsilon d(x, y\_{\varepsilon})$，对一切 $x \ne y\_{\varepsilon}$ [1，§14.3，推论 14.3]。这是把定理 14.2 中的出发点 $x\_{\varepsilon}$ 也去掉的版本：任何下方有界的下半连续函数，都有任意精度的近似极小点。

但要认清原理的边界：Ekeland 变分原理虽然只用到度量拓扑，不涉及弱拓扑，更不涉及各种紧性，但是并没有得到泛函 $f$ 的极小值 [1，§14.3]。它的意义在于，从这串特殊选择的极小化序列提供了一串特殊的近似极小点。近似极小点本身不是终点——§14.4 将说明，当 $f$ 光滑且满足 Palais-Smale 条件时，这些近似极小点收敛成真极小点。Ekeland 原理是"生产"环节，Palais-Smale 条件是"收敛"环节。

## 四、Fréchet 导数与 Palais-Smale 条件

### 4.1 Gâteaux 导数与 Fréchet 导数：方向导数与全微分

下面把 Ekeland 变分原理与连续可微函数的导数联系起来 [1，§14.4]。第十讲引进过 Banach 空间上实值函数 Gâteaux 导数的概念：设 $f: X \to \mathbb{R}^{1}$，$x\_{0} \in U \subset X$，$U$ 是一个开邻域。称 $f$ 在点 $x\_{0}$ 处有 Gâteaux 导数，如果对一切 $h \in X$，存在 $df(x\_{0}, h) \in \mathbb{R}^{1}$，使得 $f(x\_{0} + th) - f(x\_{0}) - tdf(x\_{0}, h) = o(t)$，$t \to 0$。

与 Gâteaux 导数密切相关的还有 Fréchet 导数：如果 $|f(x) - f(x\_{0}) - \langle \xi, x - x\_{0} \rangle| = o(\|x - x\_{0}\|)$（$x \to x\_{0}$），称 $\xi \in X^{\ast}$ 是 $f$ 在 $x\_{0}$ 处的 Fréchet 导数，记作 $f'(x\_{0}) = \xi$ [1，§14.4]。两者的区别正是 $\mathbb{R}^{n}$ 中方向导数与全微分的区别：Gâteaux 导数只要求沿每一条射线 $x\_{0} + th$ 的线性逼近成立，余项 $o(t)$ 可以依赖于方向 $h$；Fréchet 导数要求余项关于 $\|x - x\_{0}\|$ 一致地小，与方向无关。Gâteaux 导数与 Fréchet 导数分别是 $\mathbb{R}^{n}$ 中的方向导数与全微分在 Banach 空间的推广。

如果 $f$ 有 Fréchet 导数 $f'(x\_{0})$，那么它必有 Gâteaux 导数，$df(x\_{0}, h) = \langle f'(x\_{0}), h \rangle$，对一切 $h \in X$，并且有 $\|f'(x\_{0})\| = \sup\_{h \in X} \frac{|df(x\_{0}, h)|}{\|h\|}$。此处原文上确界取遍 $h \in H$，但本节中 $H$ 并未定义，疑为 $h \in X$ 之误，转写稿已加按语。反过来，设 $f$ 在 $x\_{0}$ 的一个邻域 $U$ 内处处有 Gâteaux 导数 $df(x, h)$，并且有 $\xi(x) \in X^{\ast}$ 满足 $\langle \xi(x), h \rangle = df(x, h)$；如果 $x \mapsto \xi(x)$ 还是连续的，那么 $f$ 在 $x\_{0}$ 有 Fréchet 导数 $f'(x\_{0})$ [1，§14.4]。如果 Fréchet 导数 $f'(x)$ 处处存在，并且 $x \mapsto f'(x)$ 是连续的，那么称 $f$ 是连续可微的，记作 $f \in C^{1}(X, \mathbb{R}^{1})$。

原书注：在第十一讲中计算过具体积分形式的泛函的 Gâteaux 导数，它在表现形式上与变分导数是一样的，至于 Fréchet 导数，只要它存在，当然也具有同一形式 [1，§14.4]。此处讲次照录原文。

### 4.2 例 14.3：一个 Fréchet 导数的完整计算

**例 14.3** 给定 $\Omega \subset \mathbb{R}^{n}$，$F \in C^{1}(\Omega \times \mathbb{R}^{1})$ 满足 $|F\_{s}(x, s)| \leqslant C(1 + |s|)^{\mu}$，$\mu \leqslant 2^{\ast} - 1 = \frac{n+2}{n-2}$（$n > 2$）。在空间 $H\_{0}^{1}(\Omega)$ 上求泛函 $I(u) = \int\_{\Omega} \lbrack \frac{1}{2} |\nabla u(x)|^{2} + F(x, u(x)) \rbrack dx$ 的 Fréchet 导数 [1，§14.4，例 14.3]。此处增长条件按原文写作 $(1 + |x|)^{\mu}$，但下文实际用的是 $|F\_{s}(x, u(x))| \leqslant C(1 + |u(x)|)^{\mu}$，故 $|x|$ 疑为 $|s|$ 之误，转写稿已加按语；以下按修正后的写法叙述。

已知它的 Gâteaux 导数是 $dI(u, v) = \int\_{\Omega} \lbrack \nabla u \cdot \nabla v + F\_{u}(x, u)v \rbrack dx$。用 $H\_{0}^{1}(\Omega)$ 空间的内积 $\langle u, v \rangle = \int\_{\Omega} \nabla u \cdot \nabla v dx$ 把它表示出来：$dI(u, v) = \langle u + KF\_{u}(x, u), v \rangle$，其中 $K = (-\Delta)^{-1}: H\_{0}^{1}(\Omega)^{\ast} \to H\_{0}^{1}(\Omega)$ [1，§14.4]。这里 $K$ 是 Riesz 表示的具象化：$H\_{0}^{1}(\Omega)$ 上的有界线性泛函 $v \mapsto \int\_{\Omega} F\_{u}(x, u)v dx$ 对应唯一的 $KF\_{u}(x, u) \in H\_{0}^{1}(\Omega)$，即 $-\Delta$ 的逆作用在 $F\_{u}$ 上。

关键是验证 $F\_{u}(x, u)$ 确实落在对偶空间里。由嵌入映射 $H\_{0}^{1}(\Omega) \hookrightarrow L^{2^{\ast}}(\Omega)$，即式 (14.16)，以及增长性条件 $|F\_{s}(x, u(x))| \leqslant C(1 + |u(x)|)^{\mu} \in L^{\frac{2n}{n+2}} = (L^{2^{\ast}}(\Omega))^{\ast}$，可见非线性映射 $u \mapsto F\_{s}(x, u(x)): H\_{0}^{1}(\Omega) \hookrightarrow (L^{2^{\ast}}(\Omega))^{\ast}$ 是连续的。再由嵌入映射 (14.16) 的连续性导出其共轭映射 $(L^{2^{\ast}}(\Omega))^{\ast} \hookrightarrow (H\_{0}^{1}(\Omega))^{\ast}$，即式 (14.17)，也是连续的。于是 $I$ 的 Gâteaux 导数 $u \mapsto u + KF\_{u}(x, u): H\_{0}^{1}(\Omega) \hookrightarrow H\_{0}^{1}(\Omega)$ 是连续的。由此可见 $I$ 的 Fréchet 导数存在并且就是 $I'(u) = u + KF\_{u}(x, u)$ [1，§14.4]。

指数 $\mu \leqslant 2^{\ast} - 1$ 的来源值得验算：$u \in L^{2^{\ast}}(\Omega)$ 时 $|u|^{\mu} \in L^{2^{\ast}/\mu}(\Omega)$；要它落在 $L^{\frac{2n}{n+2}}(\Omega)$ 里，需要 $\frac{2^{\ast}}{\mu} \geqslant \frac{2n}{n+2}$，即 $\mu \leqslant 2^{\ast} \cdot \frac{n+2}{2n} = \frac{n+2}{n-2} = 2^{\ast} - 1$。当 $n = 3.00$ 时 $2^{\ast} = 6.00$，$\mu \leqslant 5.00$。这正是第十讲 Sobolev 嵌入的临界指数在非线性项上的化身：增长阶一过临界，$F\_{u}(x, u)$ 就可能掉出对偶空间，Fréchet 导数也就无从谈起。

### 4.3 临界点与定义 14.2：Palais-Smale 条件

把使得 $f'(x\_{0}) = \theta$ 的点 $x\_{0}$ 称为临界点，相应的函数值 $f(x\_{0})$ 称为临界值 [1，§14.4]。因此在变分问题中，极小点是临界点；一切临界点都是 E-L 方程的解。求极小值只是求临界点的一个特例——§14.5 的 Nehari 技巧与下一批要讲的极小极大方法，都是在"极小值不存在或不够用"时直接找临界点。

**定义 14.2** 设 $X$ 是一个 Banach 空间，又设 $f \in C^{1}(X, \mathbb{R}^{1})$。如果任意满足 $f(x\_{j}) \to c$，$\|f'(x\_{j})\| \to 0$，即式 (14.18)，的序列 $\lbrace x\_{j} \rbrace\_{1}^{\infty} \subset X$ 都有收敛的子列，那么称 $f$ 在值 $c$ 满足 Palais-Smale 条件，记作 $\mathrm{PS}\_{c}$；满足 (14.18) 的序列称为一个 Palais-Smale 序列（简称 PS 序列）[1，§14.4，定义 14.2]。如果对一切 $c \in \mathbb{R}^{1}$，$f$ 都满足 $\mathrm{PS}\_{c}$，那么称 $f$ 满足 PS。Palais-Smale 条件的概念可以同样扩充到一般的 Banach 流形上去。

PS 条件的直观含义是"近似临界点不会逃逸"：泛函值趋于 $c$、导数趋于零的序列，必有收敛子列。它是直接方法中"弱列紧性"的替代品：直接方法要求极小化序列有弱收敛子列（靠自反空间与强制性），PS 条件要求的是强收敛子列（靠嵌入的紧性），更强，也更难验证——例 14.3 与 §14.5 的例 14.4 都是"如何验证 PS"的示范。

### 4.4 推论 14.4：Ekeland 原理加 PS 条件等于极小值存在

**推论 14.4** 设 $X$ 是一个 Banach 空间（或更一般的 Banach 流形），$f \in C^{1}(X, \mathbb{R}^{1})$，并且是下方有界的。记 $c = \inf\_{X} f$。如果 $f$ 还满足 $\mathrm{PS}\_{c}$，那么 $f$ 能达到极小值 [1，§14.4，推论 14.4]。

证明 按 Ekeland 变分原理，对一切 $n \geqslant 1$，存在 $x\_{n} \in X$ 满足 $f(x) > f(x\_{n}) - \frac{1}{n}\|x - x\_{n}\|$（对一切 $x \ne x\_{n}$）与 $f(x\_{n}) < c + \frac{1}{n}$。第一个不等式意味着 $\|f'(x\_{n})\| = \sup\_{\|\varphi\|=1} |df(x\_{n}, \varphi)| \leqslant \frac{1}{n}$：沿方向 $\varphi$ 取 $x = x\_{n} + t\varphi$，令 $t \to 0$，Ekeland 不等式给出 $df(x\_{n}, \varphi) \leqslant \frac{1}{n}\|\varphi\|$，对 $\varphi$ 与 $-\varphi$ 各用一次即得绝对值估计。第二个不等式意味着 $f(x\_{n}) \to c$。于是 $\lbrace x\_{n} \rbrace$ 是 $\mathrm{PS}\_{c}$ 序列，按 $\mathrm{PS}\_{c}$，它有收敛子列 $\lbrace x\_{n\_{j}} \rbrace$：$x\_{n\_{j}} \to x^{\ast} \in X$，再由连续性，$f(x^{\ast}) = c$。

这个推论是全讲的枢纽之一：Ekeland 原理负责"生产"导数趋于零的极小化序列，PS 条件负责把序列收敛成真极小点。两者分工明确——前者便宜（只用度量拓扑），后者昂贵（要验证紧性），合起来就是近代临界点理论的标准开局。第十一讲的直接方法与这条路线的对照值得记住：直接方法用"弱下半连续性加强制性"一次到位，但要求泛函有好的弱拓扑性质；Ekeland 加 PS 的路线把工作拆成两步，对泛函的整体要求更弱，代价是多验证一个 PS 条件。

## 五、Nehari 技巧：把求临界点化为求条件极值

### 5.1 想法：约束流形上的 Lagrange 乘子自动消失

有许多泛函既无上界又无下界，表面上看求极值的方法不能用来寻求临界点。但对于一些特殊的问题，Nehari 使用了一种特殊的技巧，把求临界点转化为求极值问题 [1，§14.5]。设 $H$ 是一个 Hilbert 空间，有内积 $(\cdot, \cdot)$，给定一个泛函 $I \in C^{2}(H, \mathbb{R}^{1})$，要求 $I$ 的临界点，即 $I'(u) = 0$ 的点。定义 $G(u) = (I'(u), u)$。注意到 $I$ 所有的临界点 $u$ 都满足 $G(u) = 0$——临界点与自身的配对当然为零。如果集合 $M = \lbrace u \in H \mid G(u) = 0 \rbrace$ 是一个流形，例如 $G'(u) \ne \theta$，对一切 $u \in M$，那么把 $I$ 限制在 $M$ 上得到一个新的泛函 $\tilde{I}$；如果 $\tilde{I}$ 有极值的话，就来对 $\tilde{I}$ 求极值，也就是求 $I$ 的条件极值。

人们自然会问，约束 $G(u) = 0$ 产生的 Lagrange 乘子怎么办？事实上，因为 $\tilde{I}'(u) = I'(u) - \frac{(I'(u), u)}{\|G'(u)\|^{2}} G'(u)$，所以在 $M$ 上 $(I'(u), u) = G(u) = 0$，只要 $G'(u) \ne \theta$，就有 $\tilde{I}'(u) = 0 \Longleftrightarrow I'(u) = 0$ [1，§14.5]。这就是 Nehari 技巧的全部秘密：约束 $G(u) = 0$ 的法向恰好是 $I'(u)$ 在 $u$ 方向的分量，而在 $M$ 上这个分量为零，于是 Lagrange 乘子项自动消失，约束极值点就是自由临界点。$M$ 被称为 Nehari 流形。

### 5.2 例 14.4：超线性问题的非平凡临界点

**例 14.4** 设 $\Omega \subset \mathbb{R}^{n}$ 是一个有界区域，设 $a \in C(\bar{\Omega})$，$a(x) \geqslant \alpha > 0$，$2 < \mu < 2^{\ast}$。在空间 $H\_{0}^{1}(\Omega)$ 上求泛函 $I(u) = \int\_{\Omega} \lbrack \frac{1}{2} |\nabla u(x)|^{2} - a(x)|u(x)|^{\mu} \rbrack dx$ 的非平凡临界点 [1，§14.5，例 14.4]。此处泛函的第二项按原书印作 $+a(x)|u(x)|^{\mu}$，但按该符号则 $G(u) = \int\_{\Omega} \lbrack |\nabla u|^{2} + \mu a(x)|u(x)|^{\mu} \rbrack dx = 0$ 结合 $a(x) \geqslant \alpha > 0$ 将迫使 $u = \theta$，$M = G^{-1}(0) \backslash \lbrace \theta \rbrace$ 为空集，后续论证不成立；标准的 Nehari 例子此处应为负号。转写稿已加按语，以下按修正后的负号叙述。

计算 $G(u) = \langle I'(u), u \rangle = \int\_{\Omega} \lbrack |\nabla u|^{2} - \mu a(x)|u(x)|^{\mu} \rbrack dx$。在 $G^{-1}(0)$ 上，$\|u\|^{2} = \mu \int\_{\Omega} a(x)|u(x)|^{\mu} dx$，于是 $\tilde{I}(u) = \frac{\mu - 2}{2} \int\_{\Omega} a(x)|u(x)|^{\mu} dx = (\frac{1}{2} - \frac{1}{\mu})\|u\|^{2}$，是非负的——因为 $\mu > 2.00$，系数 $\frac{1}{2} - \frac{1}{\mu} > 0$。原书此处写作 $\tilde{I}(u) = (\mu - 2)\int\_{\Omega} a(x)|u(x)|^{\mu} dx = (\frac{1}{2} - \frac{1}{\mu})\|u\|^{2}$，第一式系数疑误一倍：由 $G(u) = 0$ 得 $\|u\|^{2} = \mu \int\_{\Omega} a(x)|u(x)|^{\mu} dx$，代入 $\tilde{I}(u) = \frac{1}{2}\|u\|^{2} - \int\_{\Omega} a(x)|u(x)|^{\mu} dx$ 得 $\tilde{I}(u) = \frac{\mu - 2}{2\mu}\|u\|^{2} = \frac{\mu - 2}{2}\int\_{\Omega} a(x)|u(x)|^{\mu} dx$，转写稿已加按语。关键结论不受影响：$\tilde{I}$ 在 $M$ 上下方有界（非负），且 $\tilde{I}(u) \to +\infty$ 当 $\|u\| \to \infty$——强制性有了。

1° 注意到 $\langle G'(u), v \rangle = \int\_{\Omega} \lbrack 2\nabla u \cdot \nabla v - \mu^{2} a(x)|u(x)|^{\mu-2}u(x)v(x) \rbrack dx$，对一切 $v \in H\_{0}^{1}(\Omega)$，可见 $G(\theta) = 0$，并且 $G'(u) = 2u - (-\Delta)^{-1}(\mu^{2} a|u|^{\mu-2}u)$。在 $G^{-1}(0)$ 上条件 $G'(u) \ne \theta$ 不成立——在 $\theta$ 处 $G'(\theta) = \theta$，流形条件在原点失效。然而对一切 $u \in G^{-1}(0)$，应用嵌入定理有 $\int\_{\Omega} |\nabla u|^{2} dx = \mu \int\_{\Omega} a(x)|u(x)|^{\mu} dx \leqslant C(\int\_{\Omega} |\nabla u|^{2} dx)^{\mu/2}$，推出或者 $u = \theta$，或者 $(\int\_{\Omega} |\nabla u|^{2} dx)^{\frac{\mu}{2}-1} \geqslant \frac{1}{C}$。这说明 $\theta$ 在 $G^{-1}(0)$ 中是一个孤立的点：非零的 $u \in G^{-1}(0)$ 的范数有正下界，$\|u\|^{2} \geqslant C^{-2/(\mu-2)}$。令 $M = G^{-1}(0) \backslash \lbrace \theta \rbrace$，则在 $M$ 上 $\langle G'(u), u \rangle = 2\|u\|^{2} - \mu^{2} \int\_{\Omega} a(x)|u(x)|^{\mu} dx = (2 - \mu)\|u\|^{2} < 0$（用了 $G(u) = 0$ 消去积分项），可见 $G'(u) \ne 0$，对一切 $u \in M$。于是 $M$ 是去掉孤立点 $\theta$ 后的流形，Nehari 技巧适用——原书按正号写作 $\langle G'(u), u \rangle = 2\|u\|^{2} + \mu^{2} \int\_{\Omega} a(x)|u(x)|^{\mu} dx > 0$，符号随 $I$ 的符号约定而变，结论"非零"不变。

2° 容易看出 $\tilde{I} \in C^{1}(H\_{0}^{1}(\Omega), \mathbb{R}^{1})$，再来验证 Palais-Smale 条件。设有 PS 序列 $\lbrace u\_{j} \rbrace \subset M$，满足 $\tilde{I}'(u\_{j}) \to 0$，$|\tilde{I}(u\_{j})| \leqslant C$。事实上，由于 $(\frac{1}{2} - \frac{1}{\mu})\|u\_{j}\|^{2} = \tilde{I}(u\_{j}) \leqslant C$，所以存在子列 $u\_{j'} \rightharpoonup u$。再由 $\tilde{I}'(u) = I'(u) = u - (-\Delta)^{-1}\mu a(x)|u(x)|^{\mu-2}u(x)$ 以及嵌入映射 $H\_{0}^{1}(\Omega) \hookrightarrow L^{\mu}(\Omega)$ 的紧性，可见当 $\tilde{I}'(u\_{j}) \to \theta$ 时，$\lbrace u\_{j} \rbrace$ 有子列在 $L^{\mu}(\Omega)$ 中收敛；再复合上 $(-\Delta)^{-1}$，即得这个子序列在 $H\_{0}^{1}(\Omega)$ 中收敛到 $u\_{0} \in M$，并且 $I'(u\_{0}) = \tilde{I}'(u\_{0}) = \lim \tilde{I}'(u\_{j}) = 0$。所以 $u\_{0}$ 就是所要的非平凡临界点 [1，§14.5]。此处原文末行作 $\lim \tilde{I}(u\_{j}) = 0$，漏一撇，转写稿已加按语；按 PS 序列的假设 $\tilde{I}'(u\_{j}) \to 0$，应为 $\lim \tilde{I}'(u\_{j}) = 0$。

这个例子的结构值得提炼成模板：不定泛函 $I$（二次正项减超线性项）→ Nehari 流形 $M$（$G(u) = 0$）→ $\tilde{I}$ 在 $M$ 上强制且下方有界 → 极小元存在（直接方法）→ PS 条件把极小化序列收敛成临界点 → 临界点非平凡（$\theta$ 被孤立出去）。§14.2 的对偶作用原理是同一模板的另一实现：约束不同（$G = -\pi$ 而非 $G = 0$），但"约束极小值化为临界点"的逻辑完全相同。下一批的极小极大方法（山路引理）是这条路的继续：当 Nehari 流形也不好用时，用"山路"几何直接找鞍点型临界点。

## 六、两本书中的对应物

### 6.1 Øksendal：对偶、近似最优与紧性

**共轭函数与 HJB 的 Hamiltonian。** Øksendal 第 11 章的随机控制问题里，值函数 $\Phi$ 满足 Hamilton-Jacobi-Bellman 方程，Hamiltonian 是 $\sup\_{v} \lbrace f + \mathcal{L}^{v} \Phi \rbrace$ [2，§11.2]——对控制变量取上确界，正是 Legendre 型变换：运行收益关于控制的共轭。§14.1 的共轭函数是它的有限维原型：$f^{\ast}(\xi) = \sup\_{x} \lbrace \langle \xi, x \rangle - f(x) \rbrace$ 与 $\sup\_{v} \lbrace f + \mathcal{L}^{v} \Phi \rbrace$ 是同一个"取上确界消去一个变量"的操作。金融里的效用最大化对偶（鞅对偶）更是如此：原始问题在策略空间求极大，对偶问题在等价鞅测度空间求极小，对偶变量是定价测度——与 §14.2 把 Hamilton 系统翻成对偶极小值问题的手法同构。定理 11.2.1（HJB (I)）与定理 11.2.2（HJB (II)，验证定理）则扮演 §14.2 中"极小元存在推出周期解"的角色：值函数先定义为下确界，验证定理再给出下确界被取到的条件 [2，§11.2，定理 11.2.1、定理 11.2.2]。

**Ekeland 原理与 $\varepsilon$-最优控制。** 验证定理要求候选控制使 HJB 取到等号，即精确最优；实际中精确最优控制常常不存在或难以验证，退而求其次的是 $\varepsilon$-最优控制——这正是 Ekeland 原理的随机版本：先取近似极小点（导数不超过 $\varepsilon$），再让 $\varepsilon \to 0$。推论 14.4 的证明骨架（Ekeland 生产序列、PS 收敛序列）在随机控制里对应"近似最优控制序列加紧性论证"。Øksendal 书中没有直接讲 Ekeland 原理，但第 11 章的验证定理与第 10 章最优停时的 Snell 包络构造，用的都是"先取下确界、再证达到"的同一逻辑 [2，第 10 章、§11.2]。

**PS 条件与 Girsanov 定理。** Øksendal §8.6 的 Girsanov 定理说，改变扩散过程的漂移系数相当于在路径空间上换一个等价概率测度 [2，§8.6]。对照 §14.4 的语言：PS 条件是"近似临界点序列不逃逸"的紧性保证，随机一侧的对应物是一致可积性与 Novikov 条件——没有它，Girsanov 变换的指数鞅可能只是局部鞅而非真鞅，测度变换就失效；正如没有 PS 条件，Ekeland 序列可能不收敛。两边的"紧性条件"扮演着同样的角色：防止能量（或指数矩）在无穷远处失控。第十一讲的对照（Itô 等距是有界线性算子的弱连续性 [2，§3.1]）在这里多了一层：§14.4 的 $K = (-\Delta)^{-1}$ 把对偶空间的元素拉回原空间，正如 Itô 等距把被积函数空间与随机积分空间等同起来——两者都是"用一个等距同构在原空间与对偶空间之间搬运问题"。

### 6.2 Nualart：Malliavin-Sobolev 空间与 Legendre 结构

**定理 14.1 的机制在 Wiener 空间上。** Nualart 的 Malliavin-Sobolev 空间 $D^{1,p}$ 是光滑泛函在范数 $\|F\|\_{1,p}^{p} = E[\,|F|^{p}\,] + E[\,\|DF\|\_{H}^{p}\,]$ 下的闭包 [3，§1.2]。范数是凸连续函数，按第十一讲定理 11.1 的机制，它关于弱收敛自动下半连续；$D$ 算子闭、$D^{1,p}$ 是 Banach 空间，这些结论的根子上都是同一个凸性论证。本讲的共轭函数是同一凸分析工具箱里的另一件：第十一讲用凸性证弱下半连续性，本讲用凸性做对偶变换——凸性在确定性一侧的两种用法，在 Wiener 空间上各有对应物。

**大偏差的速率函数是 Legendre 变换。** 本系列 M4 里程碑要做的大偏差极端风险指标，其核心对象——速率函数——正是累积量生成函数的 Fenchel 共轭（Legendre 变换）。§14.1 的有限维共轭函数是它的原型：上确界定义、Young 不等式、二次共轭回到自身（Fenchel-Moreau 定理），在大偏差理论里逐条对应为变分表示、指数矩估计与速率函数的下半连续性。此处要诚实标注：Nualart 的书不以大偏差为主题，这条对照是本系列 M4 的前瞻性衔接，不是 [3] 书中的内容；[3] 书中与本讲直接相关的是 Malliavin 矩阵的行列式与分部积分公式（[3]，§2.1）——行列式在第十一讲是对拟凸性的例子，在这里是密度存在的判据：$F$ 的律有密度当且仅当 $\det \gamma\_{F} > 0$ a.s.，而分部积分权重由 $\gamma\_{F}^{-1}$ 构造。

**随机流的 Jacobi 行列式。** Nualart §2.3.1 中，SDE 的解关于初值的 Jacobi 矩阵 $Y(t) = \partial X(t, x\_{0}) / \partial x\_{0}$ 满足以 $\nabla A$、$\nabla B$ 为系数的线性 SDE（式 (2.56)、(2.57)），Malliavin 导数与它由分解式 $D\_{s} X\_{t} = Y(t)\, Y(s)^{-1} A(X\_{s})$ 联系起来 [3，§2.3.1，式 (2.56)、(2.57)]。§14.2 的对偶作用原理在随机一侧的化身，是随机 Hamilton 系统的对偶表述：最优控制的随机最大值原理（Pontryagin 型）中，共轭过程（adjoint process）正是确定性共轭变量 $\xi$ 的随机版本，而 Ekeland 原理在随机最大值原理的证明中是标准工具——先取 $\varepsilon$-最优控制，再取极限得到最大值原理。本系列 M2 里程碑的 Malliavin 权重法正是这条线的终点：先对最优轨迹求导（经典一侧用 Jacobi 场与 Noether 流，随机一侧用 $D$ 与 $Y$），再由分部积分把导数变成可计算的权重。

## 七、小结与自测习题

**小结。**（1）§14.1：Legendre 变换要求梯度可逆，次微分把它推广到凸函数；共轭函数 $f^{\ast}(\xi) = \sup\_{x} \lbrace \langle \xi, x \rangle - f(x) \rbrace$ 恒凸、下半连续；七条性质中 Young 不等式与等号判据（性质 (5)）是全讲的枢纽；Fenchel-Moreau 定理（定理 14.1）说真的下半连续凸函数满足 $f^{\ast\ast} = f$，证明归结为点与闭凸集的分离，分三种情形讨论；推论 14.1（次微分互逆）与推论 14.2（$f^{\ast\ast} = \mathrm{conv}(f)$）是它的直接应用；例 14.1（$|x|^{p}/p$ 的共轭是 $|\xi|^{p'}/p'$）与例 14.2（$|x|$ 的共轭是单位球的示性函数）是两类典型形态。（2）§14.2：Hamilton 系统对应的泛函不定，极小化方法失效；引进参数 $\lambda > 0$ 把周期标准化为 $2\pi$；对偶问题 (14.9) 在 $X = H^{1}\_{per}(0, 2\pi)^{2}$ 上求 $I(w, \rho) = \int H^{\ast}(\dot{\rho}, -\dot{w})$ 在约束 $G(w, \rho) = -\pi$ 下的极小值；五条结论（$M$ 非空、$G' \ne \theta$、$I$ 下方有界凸连续、强制、$M$ 弱序列闭）使直接方法复活；Lagrange 乘子给出 (14.10)，推论 14.1 把它翻译回 Hamilton 系统 (14.11)；$\lambda > 0$ 的验证分两步（$\lambda \geqslant 0$ 由凸性一阶不等式，$\lambda \ne 0$ 由反证法与结论 (2)）。（3）§14.3：Ekeland 变分原理（定理 14.2）只用度量拓扑：递归构造 $S\_{n}$、减半选取 $u\_{n+1}$，得 Cauchy 列（14.12），极限 $u^{\ast}$ 满足 (1)–(3)；推论 14.3 去掉出发点；原理不直接给出极小值，只给出近似极小点。（4）§14.4：Gâteaux 导数是方向导数，Fréchet 导数是全微分；例 14.3 用 $K = (-\Delta)^{-1}$ 与 Sobolev 嵌入 (14.16)(14.17) 算出 $I'(u) = u + KF\_{u}(x, u)$，指数 $\mu \leqslant 2^{\ast} - 1$ 来自临界嵌入；定义 14.2（$\mathrm{PS}\_{c}$）与推论 14.4（Ekeland 加 $\mathrm{PS}\_{c}$ 推出极小值达到）把前两节拼成一条完整的存在性路线。（5）§14.5：Nehari 技巧用约束 $G(u) = (I'(u), u) = 0$ 把求临界点化为求条件极值，Lagrange 乘子在 $M$ 上自动消失；例 14.4（修正符号后）给出超线性问题的非平凡临界点，$\theta$ 是 $G^{-1}(0)$ 中的孤立点，PS 条件的验证与例 14.3 同一模板。（6）随机对应：HJB 的 Hamiltonian 是 Legendre 型变换（[2]，§11.2），$\varepsilon$-最优控制是 Ekeland 原理的随机版本（[2]，第 10 章、§11.2），Novikov 条件与 PS 条件同为"紧性保证"（[2]，§8.6），$D^{1,p}$ 的弱下半连续性是凸性机制的 Wiener 空间版本（[3]，§1.2），大偏差速率函数是累积量生成函数的 Fenchel 共轭（M4 前瞻）。

**第十一至十四讲收束。** 四讲走完，"存在性与正则性"阶段合龙：第十一讲给出弱下半连续性的判定——直接方法能不能取到极小元，取决于泛函的凸性（或拟凸性）；[第十二讲](2026-11-26-DrX-variational-lecture-12.html)把存在性理论用于线性边值问题与特征值问题；[第十三讲](2026-11-26-DrX-variational-lecture-13.html)追问极小元的正则性——弱解何时是经典解；第十四讲则把方法推广到极小元不存在的情形：不定泛函用对偶作用原理找周期解，弱拓扑难用时用 Ekeland 原理加 PS 条件找极小值，不定泛函找临界点时用 Nehari 技巧。四讲的逻辑链是：判定、应用、正则、推广。下一批（第十五至十七讲，下周四）将沿着本讲的临界点理论继续深入，把 Ekeland 原理与 PS 条件的开局发展成完整的极小极大方法，并为 M3 的三臂对照与 M5 的约束最优组合求解器提供理论支撑。

**习题 1（原书习题 1）** 设 $R > a > 0$，$M = \lbrace u \in C^{1}(\lbrack -a, a \rbrack) \mid u(\pm a) = \sqrt{R^{2} - a^{2}} \rbrace$，$I(u) = \int\_{-a}^{a} (\sqrt{1 - \dot{u}^{2}} - \frac{u}{R}) dt$。（1）计算一次、二次变分。（2）写出 Euler-Lagrange 方程。（3）验证 $u\_{0} = \sqrt{R^{2} - t^{2}}$ 是其弱极小解。（4）写出沿 $u\_{0}$ 的 Jacobi 算子。

**习题 2（原书习题 2）** 求 $\inf \lbrace I(u) \mid u \in M \rbrace$：（1）$I(u) = \int\_{1}^{2} t\sqrt{1 + \dot{u}^{2}} dt$，$M = \lbrace u \in C^{1}(\lbrack 1, 2 \rbrack) \mid u(j) = \mathrm{arcosh}\, j, j = 1, 2 \rbrace$。（2）$I(u) = \pi \int\_{a}^{b} u^{2} dt$，$M = \lbrace u \in C\_{0}^{1}(\lbrack a, b \rbrack) \mid 2\pi \int\_{a}^{b} u\sqrt{1 + \dot{u}^{2}} dt = c \rbrace$。

**习题 3（原书习题 3）** 设 $V \in C^{1}(\mathbb{R}^{1}, \mathbb{R}^{1})$，$(u, p) \in \mathbb{R}^{N} \times \mathbb{R}^{N}$，给定 $L(u, p) = \frac{1}{2}\sum\_{i=1}^{N} p\_{i}^{2} - \sum\_{i \ne j} V((u\_{i} - u\_{j})^{2})$。（1）写出相应的泛函。（2）写出 Euler-Lagrange 方程。（3）写出相应的 Hamilton 量。（4）写出相应的 Hamilton 方程组。（5）设 $\lbrace u\_{i}(t) \rbrace\_{1}^{N}$ 是 Euler-Lagrange 方程的解，求证：$\frac{1}{2}\sum\_{i=1}^{N} \dot{u}\_{i}^{2}(t) + \sum\_{i \ne j} V((u\_{i}(t) - u\_{j}(t))^{2}) = \mathrm{const}$，$t \in \mathbb{R}^{1}$。（6）写出相应的 Hamilton-Jacobi 方程。

**习题 4（原书习题 4）** 设 $r \in C(\lbrack 0, 1 \rbrack)$，存在 $t\_{0} \in \lbrack 0, 1 \rbrack$，使得 $r(t\_{0}) > 0$。求证存在无穷多对 $\lbrace (\lambda\_{n}, u\_{n}) \rbrace\_{1}^{\infty}$，其中 $u\_{n} \ne 0$，$\lambda\_{n} \to +\infty$，满足 $\ddot{u} = \lambda r u$ 于 $(0, 1)$，$u(0) = u(1) = 0$。

**习题 5（自编：二次函数的共轭）** 设 $f(x) = \frac{1}{2}|x|^{2}$，$x \in \mathbb{R}^{n}$。直接由定义计算 $f^{\ast}$，验证 $f^{\ast} = f$，并说明这是例 14.1 在 $p = 2.00$ 时的情形。

**习题 6（自编：Ekeland 原理的一维推论）** 设 $f \in C^{1}(\mathbb{R}^{1})$ 下方有界。证明存在序列 $\lbrace x\_{n} \rbrace$ 使 $f(x\_{n}) \to \inf f$ 且 $f'(x\_{n}) \to 0$。再举例说明没有 PS 条件时极小值可以不达到（提示：$f(x) = e^{x}$）。

**习题 7（自编：谐振子的对偶作用）** 设 $N = 1.00$，$H(u, \xi) = \frac{1}{2}(|u|^{2} + |\xi|^{2})$。按 §14.2 的框架写出对偶问题，验证 $w\_{0} = \frac{\cos t}{\sqrt{2}}$，$\rho\_{0} = \frac{\sin t}{\sqrt{2}}$ 满足 $G(w\_{0}, \rho\_{0}) = -\pi$ 且 $(H^{\ast})'(\dot{\rho}\_{0}, -\dot{w}\_{0}) = \lambda(w\_{0}, \rho\_{0})$，求出 $\lambda$，并写出相应的 (14.8) 的解与周期。

**习题 8（自编：均值-方差组合的对偶）** 设 $\Sigma \in \mathbb{R}^{d \times d}$ 对称正定，$\mu \in \mathbb{R}^{d}$，$J(w) = \frac{1}{2} w^{T} \Sigma w - \mu^{T} w$，约束集 $E = \lbrace w \in \mathbb{R}^{d} : 1^{T} w = 1 \rbrace$。先算 $\varphi(w) = \frac{1}{2} w^{T} \Sigma w$ 的共轭函数，再用 Lagrange 对偶写出 $J$ 在 $E$ 上的对偶问题并求出极小元（与第十一讲习题 8 对照）。

**参考答案要点。**
1. 原书习题 1 的被积函数印作 $\sqrt{1 - \dot{u}^{2}}$；代入 $u\_{0} = \sqrt{R^{2} - t^{2}}$ 验算：$\dot{u}\_{0} / \sqrt{1 - \dot{u}\_{0}^{2}} = -t / \sqrt{R^{2} - 2t^{2}}$，其导数为 $-R^{2} / (R^{2} - 2t^{2})^{3/2} \ne 1/R$，不满足 Euler-Lagrange 方程；且当 $a > R / \sqrt{2} \approx 0.71R$ 时 $u\_{0}$ 甚至不在定义域内（需 $\dot{u}^{2} < 1.00$）。应为 $\sqrt{1 + \dot{u}^{2}}$ 之误，以下按修正后的泛函作答。(1) 一次变分 $\delta I(u, \eta) = \int\_{-a}^{a} \lbrack -\frac{\eta}{R} + \frac{\dot{u}}{\sqrt{1 + \dot{u}^{2}}} \dot{\eta} \rbrack dt$；二次变分 $\delta^{2} I(u, \eta) = \int\_{-a}^{a} \frac{\dot{\eta}^{2}}{(1 + \dot{u}^{2})^{3/2}} dt$（因 $L\_{uu} = L\_{u\dot{u}} = 0$）。(2) Euler-Lagrange 方程：$\frac{d}{dt} \frac{\dot{u}}{\sqrt{1 + \dot{u}^{2}}} = -\frac{1}{R}$。(3) 对 $u\_{0} = \sqrt{R^{2} - t^{2}}$：$\dot{u}\_{0} = -t / \sqrt{R^{2} - t^{2}}$，$1 + \dot{u}\_{0}^{2} = R^{2} / (R^{2} - t^{2})$，故 $\dot{u}\_{0} / \sqrt{1 + \dot{u}\_{0}^{2}} = -t / R$，求导得 $-1/R$，满足 (2)；弱极小性由加强 Legendre 条件 $L\_{\dot{u}\dot{u}} = (1 + \dot{u}^{2})^{-3/2} > 0$ 与无共轭点（见 (4)）推出，Jacobi 充分条件，见第六讲。(4) Jacobi 算子 $J\eta = -\frac{d}{dt} \lbrack P(t) \dot{\eta} \rbrack$，其中 $P(t) = (1 + \dot{u}\_{0}^{2})^{-3/2} = (R^{2} - t^{2})^{3/2} / R^{3}$，$Q(t) = 0$；Jacobi 方程 $-(P\dot{\eta})^{\cdot} = 0$ 的解 $\eta(t) = C \int\_{-a}^{t} \frac{ds}{P(s)} + D$，由 $\eta(\pm a) = 0$ 得 $C = D = 0$，故 $(-a, a\rbrack$ 内无共轭点。
2. (1) $L = t\sqrt{1 + \dot{u}^{2}}$ 关于 $\dot{u}$ 凸（$L\_{\dot{u}\dot{u}} = t / (1 + \dot{u}^{2})^{3/2} > 0$）且不显含 $u$；Euler-Lagrange 方程给出首次积分 $t\dot{u} / \sqrt{1 + \dot{u}^{2}} = C$，解得 $u = C\, \mathrm{arcosh}(t / C) + D$；由 $u(1) = \mathrm{arcosh}\, 1 = 0$，$u(2) = \mathrm{arcosh}\, 2$ 得 $C = 1.00$，$D = 0.00$，极小元 $u\_{0} = \mathrm{arcosh}\, t$；凸性论证（见正文 §14.1 性质 (5) 的用法）给出 $u\_{0}$ 是全局极小元，$\inf I = I(u\_{0}) = \int\_{1}^{2} \frac{t^{2}}{\sqrt{t^{2} - 1}} dt = \sqrt{3} + \frac{1}{2} \mathrm{arcosh}\, 2 = \sqrt{3} + \frac{1}{2}\ln(2 + \sqrt{3}) \approx 2.39$。(2) 引入乘子 $\lambda$，$L^{\ast} = \pi u^{2} + 2\pi\lambda u\sqrt{1 + \dot{u}^{2}}$；首次积分（$L^{\ast}$ 不显含 $t$）：$\pi u^{2} + 2\pi\lambda u / \sqrt{1 + \dot{u}^{2}} = C\_{1}$；由 $u(a) = 0$ 得 $C\_{1} = 0.00$；于是 $u + 2\lambda / \sqrt{1 + \dot{u}^{2}} = 0$（$u > 0$ 处），即 $\dot{u}^{2} = 4\lambda^{2} / u^{2} - 1$，积分得 $u^{2} + (t - t\_{0})^{2} = 4\lambda^{2}$——极值曲线必为圆弧；结合 $u(a) = u(b) = 0$ 得 $t\_{0} = (a + b) / 2$，$2|\lambda| = (b - a) / 2$；约束给出 $c = 2\pi \int\_{a}^{b} u\sqrt{1 + \dot{u}^{2}} dt = 4\pi|\lambda|(b - a) = \pi(b - a)^{2}$。因此当 $c = \pi(b - a)^{2} \approx 3.14(b - a)^{2}$ 时极值曲线为上半圆 $u\_{0}(t) = \sqrt{((b - a) / 2)^{2} - (t - (a + b) / 2)^{2}}$，$\inf I = \pi \int\_{a}^{b} u\_{0}^{2} dt = \pi(b - a)^{3} / 6$；当 $c$ 取其他值时 $C^{1}$ 类中无极值曲线，$\inf$ 问题需放宽到 Lipschitz 类（提示：用圆弧加竖直段逼近）。
3. (1) $I(u) = \int \lbrack \frac{1}{2}\sum\_{i=1}^{N} \dot{u}\_{i}^{2} - \sum\_{i \ne j} V((u\_{i} - u\_{j})^{2}) \rbrack dt$。(2) $\ddot{u}\_{i} + 4\sum\_{j \ne i} V'((u\_{i} - u\_{j})^{2})(u\_{i} - u\_{j}) = 0$，$i = 1, \cdots, N$（注意 $V((u\_{i} - u\_{j})^{2})$ 在求和中出现两次，系数为 4.00）。(3) Hamilton 量 $H(u, p) = \frac{1}{2}\sum\_{i=1}^{N} p\_{i}^{2} + \sum\_{i \ne j} V((u\_{i} - u\_{j})^{2})$。(4) Hamilton 方程组：$\dot{u}\_{i} = p\_{i}$，$\dot{p}\_{i} = -4\sum\_{j \ne i} V'((u\_{i} - u\_{j})^{2})(u\_{i} - u\_{j})$。(5) 求导：$\frac{d}{dt} \lbrack \frac{1}{2}\sum\_{i} \dot{u}\_{i}^{2} + \sum\_{i \ne j} V \rbrack = \sum\_{i} \dot{u}\_{i} \ddot{u}\_{i} + 4\sum\_{i} \dot{u}\_{i} \sum\_{j \ne i} V'(u\_{i} - u\_{j}) = 0$，其中第二项的系数 4.00 来自交换哑指标 $i \leftrightarrow j$ 后的合并；代入 (2) 即得守恒量，这正是第八讲推论 8.2（自守系统 Hamilton 量守恒）的实例。(6) Hamilton-Jacobi 方程：$\frac{\partial S}{\partial t} + \frac{1}{2}\sum\_{i=1}^{N} (\frac{\partial S}{\partial u\_{i}})^{2} + \sum\_{i \ne j} V((u\_{i} - u\_{j})^{2}) = 0$。
4. 要点：$r(t\_{0}) > 0$ 蕴含存在小区间 $\lbrack t\_{0} - \delta, t\_{0} + \delta \rbrack$ 使 $r \geqslant c\_{0} > 0$；在该区间上取 Dirichlet 特征函数系 $\sin \frac{k\pi(t - t\_{0} + \delta)}{2\delta}$，$k = 1, 2, \cdots$，用 Rayleigh 商的极小极大原理（第十五讲将系统讲授）或紧自伴算子 $(-\frac{d^{2}}{dt^{2}})^{-1} \circ M\_{r}$ 的特征值 $\mu\_{n} \to 0$ 得到无穷多特征对 $(\lambda\_{n}, u\_{n})$，$\lambda\_{n} = 1 / \mu\_{n} \to +\infty$；亦可用 §14.5 的 Nehari 流形加 PS 条件逐个求临界点。注意 $r$ 变号时特征值仍有无穷多正的——关键是 $r$ 在某处为正。
5. $f^{\ast}(\xi) = \sup\_{x} \lbrace \langle \xi, x \rangle - \frac{1}{2}|x|^{2} \rbrace$；对固定 $\xi$，$x \mapsto \langle \xi, x \rangle - \frac{1}{2}|x|^{2}$ 在 $x = \xi$ 处取极大值 $\frac{1}{2}|\xi|^{2}$，故 $f^{\ast}(\xi) = \frac{1}{2}|\xi|^{2} = f(\xi)$；再做一次共轭得 $f^{\ast\ast} = f$，与 Fenchel-Moreau 定理一致。
6. 取 $\varepsilon = 1 / n$，按推论 14.3（或定理 14.2）得 $x\_{n}$ 使 $f(x) > f(x\_{n}) - \frac{1}{n}|x - x\_{n}|$ 且 $f(x\_{n}) < \inf f + \frac{1}{n}$；前者沿 $x = x\_{n} \pm t$ 取极限得 $|f'(x\_{n})| \leqslant 1 / n \to 0.00$，后者得 $f(x\_{n}) \to \inf f$。反例：$f(x) = e^{x}$，$\inf f = 0.00$ 不达到，$x\_{n} = -n$ 时 $f(x\_{n}) = e^{-n} \to 0.00$，$f'(x\_{n}) = e^{-n} \to 0.00$，但 $\lbrace x\_{n} \rbrace$ 发散到 $-\infty$，PS 条件不成立——Ekeland 序列存在，收敛子列不存在。
7. $H^{\ast}(a, b) = \frac{1}{2}(|a|^{2} + |b|^{2})$（例 14.1，$p = 2.00$）；对偶问题：$\min \int\_{0}^{2\pi} \frac{1}{2}(|\dot{\rho}|^{2} + |\dot{w}|^{2}) dt$，约束 $G(w, \rho) = -\pi$。取 $w\_{0} = \frac{\cos t}{\sqrt{2}}$，$\rho\_{0} = \frac{\sin t}{\sqrt{2}}$：$\dot{w}\_{0} = -\frac{\sin t}{\sqrt{2}}$，$\dot{\rho}\_{0} = \frac{\cos t}{\sqrt{2}}$，$G = \int\_{0}^{2\pi} (-\dot{\rho}\_{0} w\_{0} + \dot{w}\_{0} \rho\_{0}) dt = \int\_{0}^{2\pi} (-\frac{1}{2}) dt = -\pi$；$(H^{\ast})'(\dot{\rho}\_{0}, -\dot{w}\_{0}) = (\dot{\rho}\_{0}, -\dot{w}\_{0}) = (w\_{0}, \rho\_{0})$，故 $\lambda = 1.00$；$v = w\_{0}$，$\eta = \rho\_{0}$ 满足 (14.8)：$\dot{\eta} = \frac{\cos t}{\sqrt{2}} = v$，$\dot{v} = -\frac{\sin t}{\sqrt{2}} = -\eta$；周期 $2\pi \approx 6.28$；原系统 (14.7) 为 $\dot{\xi} = u$，$\dot{u} = -\xi$，频率 1.00 的谐振子。
8. $\varphi^{\ast}(y) = \sup\_{w} \lbrace y^{T} w - \frac{1}{2} w^{T} \Sigma w \rbrace = \frac{1}{2} y^{T} \Sigma^{-1} y$（极大点 $w = \Sigma^{-1} y$）；Lagrange 函数 $L(w, \nu) = \frac{1}{2} w^{T} \Sigma w - \mu^{T} w + \nu(1^{T} w - 1)$，$\inf\_{w} L = -\frac{1}{2}(\mu - \nu 1)^{T} \Sigma^{-1}(\mu - \nu 1) - \nu$；对偶问题 $\max\_{\nu} \lbrack -\frac{1}{2}(\mu - \nu 1)^{T} \Sigma^{-1}(\mu - \nu 1) - \nu \rbrack$，最优 $\nu^{\ast} = (1^{T} \Sigma^{-1} \mu - 1) / (1^{T} \Sigma^{-1} 1)$，原问题极小元 $w^{\ast} = \Sigma^{-1}(\mu - \nu^{\ast} 1)$，与第十一讲习题 8 的直接计算一致——共轭函数把"约束极小"翻成了"无约束极大"，正是 §14.2 对偶作用原理在有限维的版本。

## 参考文献

[1] 张恭庆. 变分学讲义. 北京: 高等教育出版社, 2011. ISBN 978-7-04-031958-3.（第十四讲，pp. 203–218）

[2] Øksendal, B. Stochastic Differential Equations: An Introduction with Applications. 5th edition. Berlin: Springer, 1998.（§3.1、§8.6、第 10 章、§11.2）

[3] Nualart, D. The Malliavin Calculus and Related Topics. 2nd edition. Berlin: Springer, 2006.（§1.2、§2.1、§2.3.1）
