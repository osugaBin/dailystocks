# DrX-张恭庆《变分学讲义》第十讲：Sobolev 空间——直接方法所需要的函数空间

**DrX Quantitative Research** · 2026年11月19日

[第九讲](2026-11-19-DrX-variational-lecture-09.html)讲直接方法：先在极小化序列上取弱极限，再用弱下半连续性把极限留在极小点上。直接方法要成立，函数空间必须同时满足三件事：泛函在上面有定义（积分有限）、空间是完备的（极限不跑出去）、有界集是弱列紧的（极小化序列有弱收敛子列）。前八讲用的 $C^{1}$ 与 $C\_{0}^{1}$ 三件事一件也不满足——本讲开篇就把这句话挑明：$C$ 型模由逐点极大值决定，不可能被变分积分控制；而序列弱列紧性要求空间取成某个线性赋范空间的共轭空间，至少要是完备的。本讲按张恭庆《变分学讲义》第十讲 [1，pp. 139–155] 逐节展开：§10.1 用分部积分反过来定义广义导数；§10.2 由此造出 Sobolev 空间 $W^{m,p}$ 并证明它是 Banach 空间；§10.3 用 Hahn-Banach 定理写出它的泛函表示，得到自反性；§10.4 造光滑化算子；§10.5 罗列延拓、逼近、可分、Poincaré、嵌入与紧嵌入；§10.6 把变分理论搬进 Sobolev 空间，得到弱形式的 E-L 方程与广义解。最后一节是两本英文书的对应物：Øksendal 的 SDE 存在唯一性与 Feynman-Kac 公式是这套函数空间的概率侧面，Nualart 的 Malliavin-Sobolev 空间 $D^{1,p}$ 则是广义导数在 Wiener 空间上的翻版。下一讲 [第十一讲](2026-11-19-DrX-variational-lecture-11.html)将用本讲造好的空间证明弱下半连续性，让直接方法的最后一块拼图就位。

## 一、广义导数：把求导变成配对

### 1.1 定义 10.1：分部积分反过来读

经典导数的定义是局部的：一点的导数由该点附近的函数值决定。广义导数反其道而行之，用整体的配对来定义。设 $u, v \in L\_{loc}^{1}(\Omega)$，$\Omega \subset \mathbb{R}^{n}$，称 $v$ 是 $u$ 的对 $x\_{i}$ 的广义偏导数 $v = D\_{x\_{i}} u$，是指对一切试验函数 $\varphi \in C\_{0}^{\infty}(\Omega)$ 都有 [1，§10.1]

$$
\int\_{\Omega} v \varphi\, dx = -\int\_{\Omega} u \partial\_{x\_{i}} \varphi\, dx.
$$

读法：如果 $u$ 是光滑的，对右端分部积分，边界项因 $\varphi$ 在边界附近为零而消失，得到的就是 $\int\_{\Omega} u\_{x\_{i}} \varphi\, dx$。所以上式是说：$v$ 与一切试验函数的配对，等于 $u$ 与试验函数的导数的配对再添一个负号——分部积分公式被当成了导数的定义。导数不再是一个逐点算出的数，而是一个由配对关系刻画的 $L\_{loc}^{1}$ 函数。

多重指标的记号与经典情形相同：$\alpha = (\alpha\_{1}, \dots, \alpha\_{n})$，$|\alpha| = \sum\_{i=1}^{n} \alpha\_{i}$，$\partial^{\alpha} = \partial\_{x\_{1}}^{\alpha\_{1}} \cdots \partial\_{x\_{n}}^{\alpha\_{n}}$。**定义 10.1**：称 $v$ 是 $u$ 的 $\alpha$ 阶广义导数，如果对一切 $\varphi \in C\_{0}^{\infty}(\Omega)$ 都有 $\int\_{\Omega} v \varphi\, dx = (-1)^{|\alpha|} \int\_{\Omega} u \partial^{\alpha} \varphi\, dx$，记作 $v = D^{\alpha} u$ [1，§10.1，定义 10.1]。符号 $(-1)^{|\alpha|}$ 是 $|\alpha|$ 次分部积分攒下的负号。广义导数若存在则在几乎处处意义下唯一：若 $v\_{1}, v\_{2}$ 都满足定义，则 $\int\_{\Omega} (v\_{1} - v\_{2}) \varphi\, dx = 0$ 对一切 $\varphi \in C\_{0}^{\infty}(\Omega)$ 成立，由第六讲的 du Bois-Reymond 引理得 $v\_{1} = v\_{2}$，a.e.。

### 1.2 例 10.1：$|x|$ 的广义导数是符号函数

取 $n = 1$，$J = (-1, 1)$，$u(x) = |x|$。$|x|$ 在 $x = 0$ 处没有经典导数，但广义导数存在。直接按定义验证 [1，§10.1，例 10.1]：把积分在 $0$ 处劈开，

$$
\int\_{-1}^{1} |x| \varphi'(x)\, dx = \int\_{0}^{1} x \varphi'(x)\, dx + \int\_{-1}^{0} (-x) \varphi'(x)\, dx.
$$

两段各自分部积分：$\int\_{0}^{1} x \varphi'(x)\, dx = -\int\_{0}^{1} \varphi(x)\, dx$（边界项 $x \varphi(x)|\_{0}^{1} = 0$，因 $\varphi$ 在端点附近为零），$\int\_{-1}^{0} (-x) \varphi'(x)\, dx = \int\_{-1}^{0} \varphi(x)\, dx$。合起来，

$$
\int\_{-1}^{1} |x| \varphi'(x)\, dx = -\int\_{-1}^{1} \mathrm{sgn}\, x\, \varphi(x)\, dx,
$$

所以 $D(|x|) = \mathrm{sgn}\, x$。这个例子值得多看一眼：$\mathrm{sgn}\, x$ 在 $0$ 处跳跃，但它仍是 $L\_{loc}^{1}$ 函数；广义导数允许导数有跳跃间断点，只要求它可积。尖点、折线、 kink——金融里 payoff 函数的典型形状（比如看涨期权的 $(S - K)^{+}$）——在广义导数意义下都可微，而在经典意义下都不可微。这正是变分法需要 Sobolev 空间的第一个理由：容许的极小点不必光滑。

### 1.3 例 10.2：光滑函数的广义导数就是经典导数

若 $u \in C^{k}(\Omega)$，则 $D^{\alpha} u = \partial^{\alpha} u$，对一切 $|\alpha| \leqslant k$ 成立 [1，§10.1，例 10.2]。证明就是 $|\alpha|$ 次分部积分，边界项全部消失。广义导数是经典导数的真推广：新定义在光滑函数上与旧定义一致，在非光滑函数上把导数的概念延拓到了可积函数的范围。下一节造 Sobolev 空间时，$D^{\alpha}$ 与 $\partial^{\alpha}$ 的这种分工会反复出现：凡是写 $D$ 的地方，都是在提醒读者"这里只假设了弱可微"。

## 二、Sobolev 空间 $W^{m,p}$：完备性与一维情形

### 2.1 定义 10.2：把函数与它的各阶广义导数一起装进 $L^{p}$

设 $p \in \lbrack 1, \infty \rbrack$，$m \in \mathbb{N}$，令 [1，§10.2，定义 10.2]

$$
W^{m,p}(\Omega) := \lbrace u \in L^{p}(\Omega) \mid D^{\alpha} u \in L^{p}(\Omega), \; \forall \alpha, \; |\alpha| \leqslant m \rbrace,
$$

范数规定为

$$
\|u\|\_{m,p} = \left(\sum\_{|\alpha| \leqslant m} \int\_{\Omega} |D^{\alpha} u(x)|^{p}\, dx\right)^{1/p}, \quad 1 \leqslant p < \infty,
$$

$$
\|u\|\_{m,\infty} = \mathrm{esssup}\_{x \in \Omega} \sum\_{|\alpha| \leqslant m} |D^{\alpha} u(x)|.
$$

定义的意思是：一个函数属于 $W^{m,p}$，当且仅当它本身与直到 $m$ 阶的全部广义导数都在 $L^{p}$ 里。范数把各阶导数的 $L^{p}$ 范数打包求和——"函数有多大"与"导数有多大"用同一个数衡量。这正是导语里说的关键：变分积分 $\int\_{\Omega} L(x, u, \nabla u)\, dx$ 控制的恰好是 $u$ 与 $\nabla u$ 的积分大小，也就是 $W^{1,q}$ 范数；而 $C^{1}$ 模控制的是逐点极大值，变分积分管不着。所以 $W^{m,p}$ 是为变分积分量身定做的空间。最常用的特例是 $m = 1$、$p = 2$ 的 $W^{1,2}$，即 Hilbert 空间 $H^{1}$（见 §五）。

有界区域上的包含关系一目了然：$W^{m,\infty}(\Omega) \subset W^{m,q}(\Omega) \subset W^{m,p}(\Omega) \subset W^{m,1}(\Omega)$（$1 < p < q < \infty$），因为有限测度上 $L^{q} \subset L^{p}$；$W^{m,p}(\Omega) \subset W^{l,p}(\Omega)$（$0 \leqslant l \leqslant m$），阶数越高空间越小；还有局部化性质：$\Omega\_{1} \subset \Omega\_{2}$ 时 $u \in W^{m,q}(\Omega\_{2})$ 蕴含 $u|\_{\Omega\_{1}} \in W^{m,q}(\Omega\_{1})$ [1，§10.2]。指数 $p$ 越大，对可积性的要求越强，空间越小；阶数 $m$ 越大，对光滑性的要求越强，空间也越小。$p$ 与 $m$ 是两根独立的调节旋钮。

### 2.2 定理 10.1：$W^{m,p}$ 是 Banach 空间

**定理 10.1** $W^{m,p}(\Omega)$ 是完备的，从而是 Banach 空间 [1，§10.2，定理 10.1]。证明的思路只有三步，每一步都值得记住，因为它就是"广义导数对取极限封闭"的全部内容。设 $\lbrace u\_{j} \rbrace$ 是 $W^{m,p}$ 中的基本列。第一步：对每个 $\alpha$（$|\alpha| \leqslant m$），$\lbrace D^{\alpha} u\_{j} \rbrace$ 是 $L^{p}$ 中的基本列，而 $L^{p}$ 完备，故存在 $g\_{\alpha} \in L^{p}(\Omega)$ 使 $D^{\alpha} u\_{j} \to g\_{\alpha}$（$L^{p}$ 收敛）。第二步：把定义广义导数的配对关系对 $j$ 取极限。$\langle D^{\alpha} u\_{j}, \varphi \rangle = (-1)^{|\alpha|} \langle u\_{j}, \partial^{\alpha} \varphi \rangle$，左端趋向 $\langle g\_{\alpha}, \varphi \rangle$，右端趋向 $(-1)^{|\alpha|} \langle g\_{0}, \partial^{\alpha} \varphi \rangle$，于是 $\langle g\_{\alpha}, \varphi \rangle = (-1)^{|\alpha|} \langle g\_{0}, \partial^{\alpha} \varphi \rangle$ 对一切 $\varphi \in C\_{0}^{\infty}(\Omega)$ 成立。第三步：这正是 $g\_{\alpha} = D^{\alpha} g\_{0}$ 的定义，于是 $g\_{0} \in W^{m,p}(\Omega)$ 且 $\|u\_{j} - g\_{0}\|\_{m,p} \to 0$。

证明的要害在第二步：配对 $\langle \cdot, \varphi \rangle$ 关于 $L^{p}$ 收敛是连续的，所以"导数的极限"自动满足广义导数的定义式。用一句话说：**弱导数与强极限可交换**。这正是 $C^{1}$ 空间做不到的事：在 $C^{1}$ 中，一列函数可以一致收敛而导数列发散，极限跑出空间；在 $W^{m,p}$ 中，$L^{p}$ 意义下的极限连同各阶导数的极限一起被收进空间。直接方法的第一块拼图（完备性）就此落定。

### 2.3 例 10.3：一维情形，$W^{1,1} = AC$，广义导数就是几乎处处导数

原书特意指出：虽然广义导数是对偶地、整体地定义的，它与局部定义的普通导数的关系还是相当密切的。特别地，对于一维 Sobolev 空间的函数，它们的广义导数就是几乎处处导数 [1，§10.2]。设 $n = 1$，$J = \lbrack a, b \rbrack$，**例 10.3** 说 $W^{1,1}(J) = AC(J)$（$J$ 上的绝对连续函数空间），并且

$$
D u(x) = u'(x), \quad \text{a.e.} \tag{10.1}
$$

证明分两半。前半：对 $u \in W^{1,1}(J)$ 证明 Newton-Leibniz 公式 $u(x) - u(a) = \int\_{a}^{x} D u(t)\, dt$。想法是用一族帐篷函数 $\varphi\_{n}$ 逼近区间 $\lbrack a, x \rbrack$ 的示性函数：$\varphi\_{n}$ 在 $\lbrack a + 1/n, x - 1/n \rbrack$ 上为 $1$，在两端以斜率 $\pm n$ 的直线段过渡到 $0$。$\varphi\_{n}$ 本身只是连续的分段线性函数，不在 $C\_{0}^{\infty}$ 里，但可用 $\xi\_{n,k} \in C\_{0}^{\infty}(J)$（$\|\xi\_{n,k}\|\_{C^{1}} \leqslant 2n$）一致逼近它及其导数，于是广义导数的定义式对 $\varphi\_{n}$ 也成立：$\int\_{J} u(t) \varphi\_{n}'(t)\, dt = -\int\_{J} D u(t) \varphi\_{n}(t)\, dt$。令 $n \to \infty$，左端趋向 $u(a) - u(x)$（$\varphi\_{n}'$ 是两段高度为 $\pm n$、宽度为 $1/n$ 的脉冲，分别拾出 $u(a)$ 与 $u(x)$），右端趋向 $-\int\_{a}^{x} D u(t)\, dt$，公式得证。于是 $u$ 是绝对连续函数，且 $u' = Du$，a.e.。后半：反之 $u \in AC(J)$ 时 $u'$ 几乎处处存在且属于 $L^{1}(J)$，由 $u(x) = \int\_{y}^{x} u'(t)\, dt + u(y)$ 直接验证 $Du = u'$，a.e.。

这个例子是全讲的锚点：它告诉我们广义导数不是凭空造的概念——在一维，它就是牛顿-莱布尼茨公式里的那个导数，只不过把"处处可导"放宽成了"绝对连续、几乎处处可导"。绝对连续函数可以有不可导点（比如 $|x|$ 在 $0$ 处），但不可导点集是零测集，积分公式不受影响。

### 2.4 例 10.4：$W^{1,\infty} = \mathrm{Lip}$，与定义 10.3、引理 10.1

**例 10.4** $W^{1,\infty}(J) = \mathrm{Lip}(J)$，后者是 $J$ 上的 Lipschitz 函数空间 [1，§10.2，例 10.4]。包含关系 "$\supset$"：$u \in \mathrm{Lip}(J)$ 时 $u$ 绝对连续，几乎处处有导数 $u'$ 且 $|u'(x)| \leqslant \sup\_{y \in J} |u(y) - u(x)| / |y - x| \leqslant M$，由例 10.3 得 $Du \in L^{\infty}$，即 $u \in W^{1,\infty}$，且 $\|u\|\_{1,\infty} \leqslant \|u\|\_{\mathrm{Lip}}$。包含关系 "$\subset$"：$u \in W^{1,\infty}(J)$ 时由 (10.1)，$|u(y) - u(x)| \leqslant \int\_{x}^{y} |u'(t)|\, dt \leqslant \|Du\|\_{\infty} |y - x|$，故 $\|u\|\_{\mathrm{Lip}} \leqslant \|u\|\_{W^{1,\infty}}$。Lipschitz 常数恰好就是广义导数的 $L^{\infty}$ 范数——"导数有界"与"函数 Lipschitz"是同一件事的两种说法。例 10.3 与例 10.4 合起来给出一维 Sobolev 空间的完整图像：$W^{1,1} = AC$，$W^{1,\infty} = \mathrm{Lip}$，中间的 $W^{1,p}$ 是 Hölder 连续函数（见 §五注 10.1 与习题 2）。

**定义 10.3** 记 $C\_{0}^{\infty}(\Omega)$ 在 $W^{m,p}(\Omega)$ 中的闭包为 $W\_{0}^{m,p}(\Omega)$ [1，§10.2，定义 10.3]。这是"在边界上取零值"的 Sobolev 版本：$W\_{0}^{m,p}$ 中的函数可以被紧支光滑函数逼近，Dirichlet 边值问题（第九讲）正是在 $\rho + W\_{0}^{1,q}$ 这类仿射空间上求极小。**引理 10.1**：设 $u \in W^{m,p}(\Omega)$，$\psi \in C\_{0}^{\infty}(\Omega)$，则 $(\psi u) \in W\_{0}^{m,p}(\Omega)$，而且 $\mathrm{supp}(D^{\alpha}(\psi u)) \subset \mathrm{supp}(\psi)$（$|\alpha| \leqslant m$）[1，§10.2，引理 10.1]。证明只写 $m = 1$ 的情形，其余归纳：对 $\varphi \in C\_{0}^{\infty}(\Omega)$，$\int\_{\Omega} D\_{x\_{i}}(\psi u) \varphi\, dx = -\int\_{\Omega} \psi u\, \partial\_{x\_{i}} \varphi\, dx = -\int\_{\Omega} u \lbrack \partial\_{x\_{i}}(\psi \varphi) - \partial\_{x\_{i}} \psi\, \varphi \rbrack dx = \int\_{\Omega} \lbrack \partial\_{x\_{i}} \psi\, u + \psi D\_{x\_{i}} u \rbrack \varphi\, dx$，于是 Leibniz 法则 $D\_{x\_{i}}(\psi u) = \psi (D\_{x\_{i}} u) + (\partial\_{x\_{i}} \psi) u$ 对广义导数也成立。引理 10.1 是局部化的工具：乘以截断函数 $\psi$ 既不跑出 $W\_{0}^{m,p}$，也不扩大支集——定理 10.4 的逼近证明全靠它。

## 三、泛函表示与自反性：弱拓扑长什么样

### 3.1 Hahn-Banach 表示：连续线性泛函就是一族 $L^{p'}$ 函数

直接方法要取弱极限，必须先知道 $W^{m,p}$ 上的弱拓扑长什么样，也就是它的连续线性泛函长什么样。§10.3 的做法是把 $W^{m,p}(\Omega)$ 等距嵌入一个乘积空间：$i: u \mapsto \lbrace D^{\alpha} u, |\alpha| \leqslant m \rbrace$，$W^{m,p}(\Omega) \to \prod\_{|\alpha| \leqslant m} L^{p}(\Omega)$ [1，§10.3]。嵌入是等距的（范数的定义就是各分量 $L^{p}$ 范数的打包），而定理 10.1 的证明实质上已经说明它的像是闭的——$i(W^{m,p}(\Omega))$ 是乘积空间的一个线性闭子空间。于是 Hahn-Banach 定理登场：$W^{m,p}$ 上的连续线性泛函 $f$，先看成闭子空间上的泛函，再延拓到整个乘积空间；乘积空间的对偶是各分量对偶的乘积，而 $(L^{p}(\Omega))^{\ast} = L^{p'}(\Omega)$（$1/p + 1/p' = 1$，$\langle f, u \rangle = \int\_{\Omega} u(x) v(x)\, dx$，$\|f\| = (\int\_{\Omega} |v|^{p'})^{1/p'}$）。结论是：$f \in (W^{m,p}(\Omega))^{\ast}$ 当且仅当存在 $\lbrace \psi\_{\alpha}, |\alpha| \leqslant m \rbrace \in \prod\_{|\alpha| \leqslant m} L^{p'}(\Omega)$ 使得

$$
\langle f, u \rangle = \int\_{\Omega} \left(\sum\_{|\alpha| \leqslant m} D^{\alpha} u(x) \psi\_{\alpha}(x)\right) dx.
$$

（按：原书 §10.3 开头写"我们知道 $L^{p}(J)$ 的共轭空间是"，首处 $L^{p}(J)$ 疑为 $L^{p}(\Omega)$ 之误，此处 $J$ 未定义，上下文均为 $\Omega$。转写稿已照录并标注。）

弱收敛于是有了可以逐项检验的刻画：$u\_{j} \rightharpoonup u$ 于 $W^{m,p}(\Omega)$ 当且仅当 $\int\_{\Omega} \sum\_{|\alpha| \leqslant m} D^{\alpha}(u\_{j} - u) \psi\_{\alpha}\, dx \to 0$，对一切 $\lbrace \psi\_{\alpha} \rbrace \in \prod\_{|\alpha| \leqslant m} L^{p'}(\Omega)$ 成立。也就是说，$u\_{j}$ 弱收敛到 $u$，等价于 $u\_{j}$ 本身与它的各阶广义导数都在 $L^{p}$ 中弱收敛到对应的极限——弱收敛是"逐阶导数"的弱收敛。直接方法里极小化序列的弱极限，正是按这个意思理解的。

### 3.2 定理 10.2：$1 < p < \infty$ 时 $W^{m,p}$ 自反

**定理 10.2** $W^{m,p}(\Omega)$（$1 < p < \infty$）是自反的 Banach 空间 [1，§10.3，定理 10.2]。证明只有两行：嵌入 $i$ 的像是 $\prod\_{|\alpha| \leqslant m} L^{p}(\Omega)$ 的闭线性子空间；$1 < p < \infty$ 时 $L^{p}$ 自反，有限乘积也自反；闭子空间的自反性由 Pettis 定理继承。两行证明背后是直接方法的第二块拼图：自反 Banach 空间中的有界序列必有弱收敛子列（Eberlein–Šmulian 定理）。极小化序列在 $W^{1,q}$ 中有界（强制性保证），自反性就给它一个弱收敛子列；弱下半连续性（第十一讲）再把极限留在极小点上。导语里的三件事至此齐了两件：完备性（定理 10.1）与弱列紧性（定理 10.2）。

注意端点 $p = 1$ 与 $p = \infty$ 被排除在外：$L^{1}$ 与 $L^{\infty}$ 不是自反空间，$W^{m,1}$ 与 $W^{m,\infty}$ 也不自反。直接方法通常取 $1 < p < \infty$（实践中多取 $p = 2$ 的 Hilbert 情形）；$p = 1$ 的情形要另请有界变差函数空间 $BV$ 出场，那是另一套理论。

## 四、光滑化算子：磨光机与它的八条性质

### 4.1 钟形函数与磨光核

§10.4 请出第六讲的老朋友：钟形函数 $\varphi$。当 $|x| < 1$ 时 $\varphi(x) = c\_{n}^{-1} \exp(-1 / (1 - |x|^{2}))$，当 $|x| \geqslant 1$ 时 $\varphi(x) = 0$，其中 $|x| = (x\_{1}^{2} + \cdots + x\_{n}^{2})^{1/2}$，常数 $c\_{n}$ 使得 $\int\_{\mathbb{R}^{n}} \varphi(x)\, dx = 1$ [1，§10.4]。再令 $\varphi\_{\varepsilon}(x) = \varepsilon^{-n} \varphi(x / \varepsilon)$，则 $\mathrm{supp}\, \varphi\_{\varepsilon} \subset \overline{B\_{\varepsilon}(\theta)}$（$\theta$ 表原点）。$\varphi\_{\varepsilon}$ 是一族"越来越尖、越来越窄、总质量恒为 $1$"的光滑 bump：$\varepsilon$ 越小，它越像 Dirac 测度。光滑化算子就是拿它去卷积：设 $u \in L^{1}(\Omega)$，$\mathrm{supp}(u) \subset \Omega\_{\delta} := \lbrace x \in \Omega \mid d(x, \partial\Omega) \geqslant \delta > 0 \rbrace$，把映射 $u \mapsto u\_{\varepsilon}$（$0 < \varepsilon < \delta$）称为光滑化算子，其中 $u\_{\varepsilon}(x) = \int\_{\Omega} \varphi\_{\varepsilon}(x - y) u(y)\, dy$。支集条件 $\mathrm{supp}(u) \subset \Omega\_{\delta}$ 是关键：卷积会把支集向外撑大 $\varepsilon$，留 $\delta$ 的安全边距才能保证 $u\_{\varepsilon}$ 的支集仍在 $\Omega$ 内（性质 (1)）。

### 4.2 八条性质逐条读

光滑化算子有下列简单性质 [1，§10.4]：(1) $\mathrm{supp}(u\_{\varepsilon}) \subset (\mathrm{supp}\, u)\_{\varepsilon} := \lbrace x \in \Omega \mid d(x, \mathrm{supp}\, u) \leqslant \varepsilon \rbrace$，支集至多向外膨胀 $\varepsilon$；(2) $u\_{\varepsilon} \in C\_{0}^{\infty}(\Omega)$，且 $\partial^{\alpha} u\_{\varepsilon}(x) = \int\_{\Omega} u(x) \partial^{\alpha} \varphi\_{\varepsilon}(x - y)\, dy$（按：原书此式被积函数写 $u(x)$，疑为 $u(y)$ 之误；$u(x)$ 与积分变量 $y$ 无关，且与性质 (7) 的计算及 $\partial\_{x}^{\alpha} \int\_{\Omega} u(y) \varphi\_{\varepsilon}(x - y)\, dy$ 不符。转写稿已照录并标注）；(3) 若 $u \in C\_{0}^{m}(\Omega)$，则 $\partial^{\alpha}(u\_{\varepsilon}) = (\partial^{\alpha} u)\_{\varepsilon}$（$|\alpha| \leqslant m$），磨光与经典求导可交换；(4) 若 $u \in C\_{0}(\Omega)$，则当 $\varepsilon \to 0$ 时 $\|u - u\_{\varepsilon}\|\_{C} \to 0$，一致收敛；(5) 若 $u \in L^{p}(\Omega)$（$1 \leqslant p < \infty$），则当 $\varepsilon \to 0$ 时 $\|u - u\_{\varepsilon}\|\_{L^{p}} \to 0$；(6) $C\_{0}^{\infty}(\Omega)$ 在 $L^{p}(\Omega)$ 内稠密；(7) 设 $u, \partial^{\alpha} u \in L^{p}(\Omega)$（$p \in \lbrack 1, \infty \rbrack$），$\mathrm{supp}\, u \subset \mathrm{int}(\Omega)$，则当 $\varepsilon$ 足够小时有 $(D^{\alpha} u)\_{\varepsilon} = \partial^{\alpha}(u)\_{\varepsilon}$（按：假设中 $\partial^{\alpha} u$ 疑为 $D^{\alpha} u$ 之误，结论与证明的左式均用 $D^{\alpha} u$）；(8) $W\_{0}^{m,p}(\mathbb{R}^{n}) = W^{m,p}(\mathbb{R}^{n})$，全空间上没有边界可言，"在边界取零"没有内容。

性质 (7) 是全节最重要的一条，值得把证明展开：左式 $(D^{\alpha} u)\_{\varepsilon}(x) = \int\_{\Omega} D^{\alpha} u(y) \varphi\_{\varepsilon}(x - y)\, dy$。对 $D^{\alpha} u$ 用广义导数的定义（试验函数取 $\varphi\_{\varepsilon}(x - \cdot)$，它在 $\varepsilon$ 足够小时支集在 $\Omega$ 内），得 $(-1)^{|\alpha|} \int\_{\Omega} u(y) \partial\_{y}^{\alpha} \varphi\_{\varepsilon}(x - y)\, dy$。而 $\partial\_{y}^{\alpha} \varphi\_{\varepsilon}(x - y) = (-1)^{|\alpha|} \partial\_{x}^{\alpha} \varphi\_{\varepsilon}(x - y)$（对 $y$ 求导与对 $x$ 求导差一个链式法则的负号，$\alpha$ 阶共 $(-1)^{|\alpha|}$），两个 $(-1)^{|\alpha|}$ 相乘为 $1$，得到 $\int\_{\Omega} u(y) \partial\_{x}^{\alpha} \varphi\_{\varepsilon}(x - y)\, dy = \partial\_{x}^{\alpha} \int\_{\Omega} u(y) \varphi\_{\varepsilon}(x - y)\, dy = \partial^{\alpha}(u)\_{\varepsilon}(x)$。一句话：**磨光与广义求导可交换**。它的推论是定理 10.4 的逼近证明与定理 10.8 的 Rellich 证明的共同引擎：先把 Sobolev 函数磨光成光滑函数（不改变导数的信息），再对光滑函数用经典工具。

## 五、重要性质与嵌入定理：工具箱总览

§10.5 开宗明义：Sobolev 空间在调和分析、偏微分方程、泛函分析和变分学中都有基本的重要性，本节仅罗列主要结论，详细证明请参阅有关书籍和文献；但为了帮助读者理解这些结果的意义和证明的实质，还是愿意在一些特殊或比较简单的情形证明这些结论 [1，§10.5]。本节按原书顺序逐条展开。

### 5.1 延拓定理 10.3：边界光滑时函数可以延拓到全空间

自然的问题是：$W^{m,p}(\Omega)$ 中的函数 $u$ 能否扩张为 $\mathbb{R}^{n}$ 上的函数 $\tilde{u}$，$\tilde{u}|\_{\Omega} = u$，且 $\tilde{u} \in W^{m,p}(\mathbb{R}^{n})$？如果 $\Omega$ 有充分光滑的边界，结论是肯定的。**定理 10.3（延拓定理）**：设 $\Omega$ 是有界区域，$\partial\Omega$ 是一致 $C^{m}$ 的，则对一切 $0 \leqslant l \leqslant m$、$1 \leqslant p < \infty$，存在 $T \in L(W^{l,p}(\Omega), W^{l,p}(\mathbb{R}^{n}))$ 使得 $Tu(x) = u(x)$，a.e. $x \in \Omega$ [1，§10.5，定理 10.3]。证明参看 [Ad] 定理 4.26；这个定理属于 Lichtenstein、Hestenes、Seeley 和 Calderon。延拓算子 $T$ 是有界线性算子：延拓后的函数范数被原函数范数的常数倍控制。延拓定理的用途是把有界区域上的问题化归为全空间上的问题——全空间没有边界，嵌入定理（定理 10.5）的证明在全空间上最干净，再由延拓得到有界区域的版本（定理 10.6）。

但对于 $W\_{0}^{m,p}$ 型空间，不论区域 $\Omega$ 如何，延拓总是可能的：零延拓 $Tu(x) = u(x)$（$x \in \Omega$）、$Tu(x) = 0$（$x \notin \Omega$）就给出 $T \in L(W\_{0}^{l,p}(\Omega), W\_{0}^{l,p}(\mathbb{R}^{n}))$。理由是 $C\_{0}^{\infty}(\Omega)$ 在 $W\_{0}^{m,p}(\Omega)$ 中稠密，而 $C\_{0}^{\infty}(\Omega)$ 是 $C\_{0}^{\infty}(\mathbb{R}^{n})$ 的子空间。零延拓的广义导数仍是零延拓的广义导数，因为 $W\_{0}$ 函数的"边界值为零"保证了跨过边界时不产生奇异项。这是 $W\_{0}$ 空间比 $W$ 空间好用的地方，也是 Dirichlet 问题取 $W\_{0}$ 为试验空间的原因。

### 5.2 逼近定理 10.4：光滑函数在 $W^{m,p}$ 中稠密

**定理 10.4（Serrin-Meyers 逼近定理）**：若 $p \in \lbrack 1, \infty)$，则集合 $S := C^{\infty}(\Omega) \cap W^{m,p}(\Omega)$ 在 $W^{m,p}(\Omega)$ 中稠密 [1，§10.5，定理 10.4]。这条定理说：每个 Sobolev 函数都可以被光滑函数按 $W^{m,p}$ 范数逼近——"广义可微"与"光滑"之间只差一个任意小的误差。证明的策略是"分片磨光再拼起来"：取一列开区域 $\lbrace \Omega\_{j} \rbrace$  穷竭 $\Omega$，其中 $\emptyset = \Omega\_{-1} = \Omega\_{0} \subset \Omega\_{1} \subset \bar{\Omega}\_{1} \subset \Omega\_{2} \subset \cdots$，$\bigcup\_{i=1}^{\infty} \Omega\_{i} = \Omega$（例如 $\Omega\_{i} = \lbrace x \in \Omega \mid \|x\| \leqslant i, \mathrm{dist}(x, \partial\Omega) > 1/i \rbrace$）；对开覆盖 $O = \lbrace U\_{k} = \Omega\_{k+1} \backslash \Omega\_{k-1} \mid k = 1, 2, \cdots \rbrace$ 取一族单位分解 $\lbrace \psi\_{i} \rbrace$（$\psi\_{i} \in C\_{0}^{\infty}(\Omega)$，$\mathrm{supp}\, \psi\_{i} \subset \Omega\_{i+1} \backslash \Omega\_{i-1}$，$\sum \psi\_{i}(x) \equiv 1$）；对每片 $\psi\_{i} u$ 用足够小的 $\delta\_{i} < \mathrm{dist}(\Omega\_{i}, \partial\Omega\_{i+1})$ 磨光，使得 $\|(\psi\_{i} u)\_{\delta\_{i}} - \psi\_{i} u\|\_{m,q} < \varepsilon / 2^{i}$（式 (10.2)，依据是 §10.4 性质 (7)、(5) 与引理 10.1）；求和得 $\|\sum\_{i=1}^{\infty} (\psi\_{i} u)\_{\delta\_{i}} - u\|\_{m,q} < \varepsilon$。每点 $x \in \Omega$ 处求和是有限和（单位分解的支集局部有限），故 $v = \sum\_{i=1}^{\infty} (\psi\_{i} u)\_{\delta\_{i}} \in C^{\infty}(\Omega)$。再在每个 $\Omega\_{k}$ 上用 $k + 2$ 项的有限和估计，令 $k \to \infty$ 即得 $\|u - v\|\_{m,p} < \varepsilon$。证明中指数记号在 $p$ 与 $q$ 之间切换（定理叙述用 $p$，证明用 $q$），是记号上的小出入，结论不受影响。

定理 10.4 的直接推论是 **推论 10.2**：$H^{1}(\Omega) = W^{1,2}(\Omega)$ [1，§10.5，推论 10.2]。$H^{1}(\Omega)$ 最初是作为 $C^{1}(\bar{\Omega})$ 在模 $\|u\| = (\int\_{\Omega} (|\nabla u|^{2} + |u|^{2})\, dx)^{1/2}$ 下的完备化空间抽象地定义的；$W^{1,2}(\Omega)$ 是包含 $C^{1}(\bar{\Omega})$ 的完备空间，故 $H^{1}(\Omega) \subset W^{1,2}(\Omega)$；逼近定理反过来给出每个 $W^{1,2}$ 函数都可被光滑函数逼近，于是两者相等。抽象的完备化空间有了一个具体的函数空间实现——第九讲的 Dirichlet 原理从此有了坚实的着陆点。**推论 10.1**：若 $\Omega$ 是具有一致 $C^{m}$ 边界的有界区域，则 $W^{m,p}(\Omega)$（$1 \leqslant p < \infty$）是可分的 Banach 空间 [1，§10.5，推论 10.1]。证明是延拓加多项式逼近：把 $u$ 延拓为 $\tilde{u} \in W^{m,q}(\mathbb{R}^{n})$，在开立方体 $D \supset \bar{\Omega}$ 上用定理 10.4 以 $v \in C^{\infty}(\mathbb{R}^{n})$ 逼近 $\tilde{u}$（误差 $\varepsilon / 3$），再取 $\psi \in C\_{0}^{\infty}(D)$（在 $\bar{\Omega}$ 上为 $1$），由 Weierstrass 多项式逼近定理以多项式 $P$ 逼近 $\psi v$（误差 $\varepsilon / 3$）；有理系数的多项式可数，故 $W^{m,q}(\Omega)$ 存在可数稠密集。可分性在概率论里有用：可分 Hilbert 空间才有可数正交基，随机展开（Karhunen-Loève）才有可数形式。

### 5.3 Poincaré 不等式与推论 10.3：梯度控制函数本身

第九讲中的 Poincaré 不等式可以推广到 $W\_{0}^{1,p}(\Omega)$（$1 \leqslant p < \infty$）：设 $\Omega \subset \mathbb{R}^{n}$ 是有界区域，$u \in W\_{0}^{1,p}(\Omega)$，则存在 $C = C(p, \Omega)$ 使得 $\int\_{\Omega} |u|^{p}\, dx \leqslant C \int\_{\Omega} |\nabla u|^{p}\, dx$ [1，§10.5，Poincaré 不等式]。直观是：$W\_{0}$ 函数在边界上为零，函数值处处被它从边界"爬回来"的梯度积分控制——函数不能在梯度很小的同时本身很大。**推论 10.3**：$\|u\| = (\int\_{\Omega} |\nabla u|^{p})^{1/p}$ 是 $W\_{0}^{1,p}(\Omega)$（$1 \leqslant p < \infty$）的一个等价范数 [1，§10.5，推论 10.3]。在 $W\_{0}^{1,p}$ 上可以只用梯度部分作范数，$u$ 本身的 $L^{p}$ 范数由 Poincaré 不等式自动控制。Dirichlet 能量 $D(u) = \int\_{\Omega} |\nabla u|^{2}\, dx$ 之所以是 $W\_{0}^{1,2}$ 上的等价范数平方，根源就在这里；第九讲直接方法的强制性估计（极小化序列有界）也从这里来。$W\_{0}^{1,p}(\Omega)$ 是 $W^{1,p}(\Omega)$ 的线性闭子空间，从而也是自反的 Banach 空间。

### 5.4 嵌入定理 10.5 与 10.6：可积性换连续性

**定理 10.5（Sobolev）**：嵌入映射 $W^{m,q}(\mathbb{R}^{n}) \hookrightarrow L^{r}(\mathbb{R}^{n})$（$1/r = 1/q - m/n$，$mq < n$）以及 $W^{m+j,q}(\mathbb{R}^{n}) \hookrightarrow C^{j,\lambda}(\mathbb{R}^{n})$（$0 < \lambda \leqslant m - n/q$，$mq > n$）都是连续的 [1，§10.5，定理 10.5]。证明参看 [Ad] 5.4–5.10。联合嵌入定理与延拓定理得 **定理 10.6（Sobolev 嵌入定理）**：设 $\Omega$ 是具有一致 $C^{m}$ 边界的有界区域，$1 \leqslant q < \infty$，$m \geqslant 0$ 是整数，则 $W^{m,q}(\Omega) \hookrightarrow L^{r}(\Omega)$（$1/r \geqslant 1/q - m/n$，$mq < n$）以及 $W^{m+j,q}(\Omega) \hookrightarrow C^{j,\lambda}(\bar{\Omega})$（$0 < \lambda \leqslant m - n/q$，$mq > n$）都是连续的 [1，§10.5，定理 10.6]。最常用的是 $m = 1$ 的情形，记 $q^{\ast} = nq / (n - q)$，则 $W^{1,q}(\Omega) \hookrightarrow L^{r}(\Omega)$（$r \leqslant q^{\ast}$，$n > q$）以及 $W^{1,q}(\Omega) \hookrightarrow C(\bar{\Omega})$（$q > n$）都是连续的。

嵌入定理的量纲直觉是"导数换可积性"：$m$ 阶导数可积（$L^{q}$）可以换得函数本身更高的可积性（$L^{r}$，$r > q$），代价由 $1/r = 1/q - m/n$ 精确标定；当导数阶数足够高（$mq > n$）时，可积性换成了连续性甚至 Hölder 连续性。临界指数 $q^{\ast} = nq / (n - q)$ 是第八讲 Pohozaev 恒等式里的临界指数 $(n+2)/(n-2)$ 的一般形式（取 $m = 1$、$q = 2$ 得 $2^{\ast} = 2n/(n-2)$，第八讲的指数正是 $2^{\ast} - 1 = (n+2)/(n-2)$）。**注 10.1**：当 $n = 1$、$\Omega = (a, b)$ 时，嵌入定理的结论很容易从 Hölder 不等式和例 10.3 直接推出：$|u(x) - u(y)| = |\int\_{y}^{x} u'(t)\, dt| \leqslant |x - y|^{1/q'} (\int\_{a}^{b} |u'(t)|^{q}\, dt)^{1/q}$，对一切 $x, y \in (a, b)$ 成立 [1，§10.5，注 10.1]。一维情形下 $W^{1,q}$ 函数是 $1/q'$ 阶 Hölder 连续的——这正是习题 2 的内容。

### 5.5 紧嵌入：定理 10.7 与 Rellich 定理 10.8

连续嵌入还不够，直接方法需要的是**紧**嵌入：弱收敛加上紧嵌入等于强收敛，非线性项才能取极限。**定理 10.7（Rellich-Kondrachov 紧嵌入定理）**：设 $\Omega \subset \mathbb{R}^{n}$ 是具有一致 $C^{m}$ 边界的有界区域，则嵌入映射 $W^{m,q}(\Omega) \hookrightarrow L^{r}(\Omega)$（$1 \leqslant r < nq/(n - mq)$，$m < n/q$）以及 $W^{m,q}(\Omega) \hookrightarrow C(\bar{\Omega})$（$m > n/q$）都是紧的 [1，§10.5，定理 10.7]。证明参看 [Ad] 定理 6.2。（按：定理 10.7 的题设指数写 $1 \leqslant p \leqslant \infty$，而嵌入映射写 $W^{m,q}$，记号 $p$ 与 $q$ 不一致，疑为"$1 \leqslant q < \infty$"之误；转写稿已照录并标注。）注意紧嵌入的指数范围是严格不等式 $r < nq/(n - mq)$：临界指数 $r = q^{\ast}$ 处嵌入连续但不紧——临界情形的非紧性正是第八讲 Pohozaev 不存在性与集中紧性理论的源头。

原书对常用的特殊情形给出直接证明。**定理 10.8（Rellich）**：设 $\Omega \subset \mathbb{R}^{n}$ 是有界区域，$1 \leqslant p < \infty$，则 $W\_{0}^{1,p}(\Omega)$ 中的有界闭球是 $L^{p}(\Omega)$ 中的列紧集 [1，§10.5，定理 10.8]。证明只需证单位闭球 $B$ 在 $L^{p}$ 模下有有限 $\varepsilon$-网。想法是在 $B$ 的任意一个 $L^{p}$ 邻域内找一个一致有界、等度连续的连续函数集。第一步：$S = C\_{0}^{\infty}(\Omega) \cap B$ 在 $W\_{0}^{1,p}$ 中稠密；对 $v \in S$ 磨光得 $v\_{\delta}$，有 $\|v\_{\delta}\|\_{1,p} \leqslant \|v\|\_{1,p} \leqslant 1$，且 $\|v\_{\delta} - v\|\_{p} \leqslant \delta \|\nabla v\|\_{p}$（由 $|v\_{\delta}(x) - v(x)|$ 的积分估计加 Hölder 不等式），故取 $\delta\_{0} = \delta(\varepsilon)$ 足够小可使 $\|v - v\_{\delta}\|\_{p} \leqslant \varepsilon / 8$。固定 $\delta = \delta\_{0}$，则 $|v\_{\delta}(x)| \leqslant C / \delta^{n} \|v\|\_{p}$、$|\nabla v\_{\delta}(x)| \leqslant C / \delta^{n+1} \|v\|\_{p}$，于是 $S\_{\delta\_{0}} \subset C(\bar{\Omega})$ 一致有界、等度连续；Arzelà-Ascoli 定理给出有限的 $\varepsilon / (4\mathrm{mes}(\Omega))$-网 $\lbrace w\_{1}, \dots, w\_{l} \rbrace$，$\|v\_{\delta} - w\_{i}\|\_{C} < \varepsilon / (4\mathrm{mes}(\Omega))$，从而 $\|v\_{\delta} - w\_{i}\|\_{p} < \varepsilon / 4$（按：由 $\|\cdot\|\_{p} \leqslant \mathrm{mes}(\Omega)^{1/p} \|\cdot\|\_{C}$，上式所得上界实为 $\varepsilon \cdot \mathrm{mes}(\Omega)^{1/p} / (4\mathrm{mes}(\Omega))$，仅当 $\mathrm{mes}(\Omega) \geqslant 1$ 时才 $\leqslant \varepsilon / 4$；网眼常数疑漏 $\mathrm{mes}(\Omega)^{1/p}$ 因子，结论不受影响）。第二步：$w\_{i}$ 未必在 $B$ 内，但每个 $w\_{i}$ 对应一个 $v^{i}\_{\delta\_{0}}$（$v^{i} \in S$）；若 $v^{i}\_{\delta\_{0}} \notin B$（支集超出 $\bar{\Omega}$），取更小的 $\delta\_{i} \in (0, \delta\_{0}]$ 使 $w'\_{i} = v^{i}\_{\delta\_{i}}$ 的支集落回 $\Omega$ 内，则 $w'\_{i} \in B$ 且 $\|w\_{i} - w'\_{i}\|\_{p} \leqslant \varepsilon / 4$。最后对任意 $u \in B$ 取 $v \in S$ 使 $\|u - v\|\_{1,p} \leqslant \varepsilon / 4$，四项三角不等式 $\|u - w'\_{i}\|\_{p} \leqslant \|u - v\|\_{p} + \|v - v\_{\delta\_{0}}\|\_{p} + \|v\_{\delta\_{0}} - w\_{i}\|\_{p} + \|w\_{i} - w'\_{i}\|\_{p} < \varepsilon$ 给出有限 $\varepsilon$-网。证明的骨架是"磨光加 Arzelà-Ascoli"：磨光把 Sobolev 有界集变成等度连续集，紧性就从经典定理继承而来。直接方法的链条至此闭合：极小化序列在 $W^{1,q}$ 中有界（强制性）→ 自反性给弱收敛子列（定理 10.2）→ 紧嵌入给 $L^{q}$ 强收敛（定理 10.8）→ 非线性项可以取极限。

## 六、Euler-Lagrange 方程：变分理论搬进 Sobolev 空间

### 6.1 三条假设：让泛函与一阶变分都有意义

§10.6 的任务是把前面在 $C^{1}$ 空间上讨论过的变分理论推广到 Sobolev 空间。给定 Lagrange 函数 $L \in C(\bar{\Omega} \times \mathbb{R}^{N} \times \mathbb{R}^{nN})$，$L = L(x, u, p)$ 是可微的，$\Omega \subset \mathbb{R}^{n}$。为了使泛函 $I(u) = \int\_{\Omega} L(x, u(x), \nabla u(x))\, dx$ 在某个 Sobolev 空间 $W^{1,q}(\Omega)$ 上有定义，并且极值的必要条件 E-L 方程也有意义，还需要对 $L$ 添加如下假设 [1，§10.6]：(1) $L, L\_{u}, L\_{p}$ 是连续的；(2) $|L(x, u, p)| \leqslant C(1 + |u|^{q} + |p|^{q})$；(3) $|L\_{u}(x, u, p)| + |L\_{p}(x, u, p)| \leqslant C(1 + |u|^{q} + |p|^{q})$。假设 (2) 保证 $I(u)$ 有限：对 $u \in W^{1,q}(\Omega, \mathbb{R}^{N})$，$|I(u)| \leqslant C \int\_{\Omega} (1 + |u(x)|^{q} + |\nabla u(x)|^{q})\, dx < \infty$（按：原书此式左端写 $I(u) = \int\_{\Omega} |L|\, dx$，疑为 $|I(u)| \leqslant \int\_{\Omega} |L|\, dx$ 之误；$I(u)$ 的定义中无绝对值。转写稿已照录并标注）。假设 (3) 是为了让一阶变分的被积函数可积——但这里原书的写法有一个值得指出的疑点：按假设 (3) 原样，$|L\_{u}|^{q}$ 含 $|u|^{q^{2}}$ 一项，一般不可积；而引理 10.2 的证明称 $\lambda\_{s}, \mu\_{s} \in L^{q'}$，文末控制函数为 $C(1 + |u|^{q-1} + |\nabla u|^{q-1})(|\varphi| + |\nabla\varphi|)$，均与指数 $q$ 不合。自洽的假设应为 $|L\_{u}| + |L\_{p}| \leqslant C(1 + |u|^{q-1} + |p|^{q-1})$，此时 $(q-1)q' = q$，$\lambda\_{s}, \mu\_{s} \in L^{q'}$ 与控制函数均成立；相应地原书 "$\int\_{\Omega} |L\_{u}|^{q} + |L\_{p}|^{q}\, dx < \infty$，$\lambda, \mu \in L^{q}$" 应为 $\int\_{\Omega} |L\_{u}|^{q'} + |L\_{p}|^{q'}\, dx < \infty$，$\lambda, \mu \in L^{q'}$。疑假设 (3) 中指数 $q$ 为 $q-1$ 之误。转写稿已照录原文并加注。增长条件中指数的"差一"不是笔误可忽略的细节：$L$ 本身按 $|u|^{q} + |p|^{q}$ 增长（保证积分有限），它的导数 $L\_{u}, L\_{p}$ 按 $|u|^{q-1} + |p|^{q-1}$ 增长（保证与试验函数配对后可积）——导数比函数低一次，正是多项式求导的规律。

### 6.2 引理 10.2：第一变分公式 (10.3)

**引理 10.2**：在 (1)、(2)、(3) 的假设下，对一切 $u\_{0} \in W^{1,q}(\Omega)$、$\varphi \in C\_{0}^{1}(\Omega)$，有

$$
\delta I(u\_{0}, \varphi) = \left.\frac{d}{ds} I(u\_{0} + s\varphi)\right|\_{s=0} = \int\_{\Omega} \lbrack L\_{u}(x, u(x), \nabla u(x)) \varphi(x) + L\_{p}(x, u(x), \nabla u(x)) \nabla\varphi(x) \rbrack dx. \tag{10.3}
$$

（按：原书上式写 $\frac{d}{dt}$，疑为 $\frac{d}{ds}$ 之误，参数为 $s$。转写稿已照录并标注。）证明只关注差商 $s^{-1} \lbrack I(u + s\varphi) - I(u) \rbrack = \int\_{\Omega} \lbrack \lambda\_{s}(x) \varphi(x) + \mu\_{s}(x) \nabla\varphi(x) \rbrack dx$，其中 $\lambda\_{s}(x) = \int\_{0}^{1} L\_{u}(x, u(x) + \theta s\varphi(x), \nabla(u(x) + \theta s\varphi(x)))\, d\theta$，$\mu\_{s}$ 同理（这是中值定理的积分形式：$L$ 沿线段 $u + \theta s\varphi$ 的增量等于导数沿线段的平均）。由假设 (3)，$\lambda\_{s}, \mu\_{s} \in L^{q'}$（$q^{-1} + q'^{-1} = 1$），且当 $s \to 0$ 时几乎处处 $\lambda\_{s}(x) \to L\_{u}(x, u(x), \nabla u(x))$、$\mu\_{s}(x) \to L\_{p}(x, u(x), \nabla u(x))$。此外 (10.3) 的积分号内有可积的控制函数 $C(1 + |u(x)|^{q-1} + |\nabla u(x)|^{q-1})(|\varphi(x)| + |\nabla\varphi(x)|)$（$\varphi \in C\_{0}^{1}$ 有界且紧支，$|u|^{q-1} \in L^{q'}$ 而 $|\varphi| \in L^{q}$，Hölder 配对恰好可积——这正是控制函数取 $q-1$ 次幂的原因）。应用 Lebesgue 控制定理即得结论 [1，§10.6，引理 10.2]。与第二讲的古典第一变分公式对照：公式的形式一字未变，变的是 $u$ 与 $\varphi$ 的所属空间——$u$ 从 $C^{2}$ 放宽到 $W^{1,q}$，$\varphi$ 仍取光滑紧支。变分法的全部形式计算在 Sobolev 空间里原样成立，只要增长条件保证每个积分有意义。

**注 10.2**：引理 10.2 的假设 (1) 中对三个变量 $(x, u, p)$ 的连续性可以换成较弱的 Carathéodory 条件：对一切 $(u, p) \in \mathbb{R}^{N} \times \mathbb{R}^{nN}$，$x \mapsto L(x, u, p)$ 是可测的；对于 a.e. $x \in \Omega$，$(u, p) \mapsto L(x, u, p)$ 是连续的（式 (10.4)）[1，§10.6，注 10.2]。也就是说，$L$ 对 $x$ 只需可测、对 $(u, p)$ 只需连续——这对随机系数（$x$ 是随机参数）的情形尤其重要：系数可以是随机过程的样本轨道，不必连续。

### 6.3 注 10.3 与定理 10.9：增长条件放松与广义解

**注 10.3**：注意到 Sobolev 嵌入定理，当 $q < n$ 时 $W^{1,q}(\Omega) \hookrightarrow L^{r}(\Omega)$（$r \leqslant q^{\ast} = nq/(n-q)$），引理 10.2 的假设 (3) 中的增长幂次可以放松为 $(3')$：$|L\_{u}(x, u, p)| + |L\_{p}(x, u, p)|$ 不超过 $C(1 + |u|^{r} + |p|^{q})$（$r \leqslant q^{\ast}$，$q < n$）；$C(1 + |u|^{r} + |p|^{q})$（$r \geqslant 1$，$q = n$）；$C(1 + |p|^{q})$（$q > n$）[1，§10.6，注 10.3]。放松的逻辑是：$|u|^{r}$ 的可积性不再要求 $r \leqslant q$，而只要 $r \leqslant q^{\ast}$——因为 $W^{1,q}$ 函数自动属于 $L^{q^{\ast}}$，$u$ 的可积性比 $L^{q}$ 更好；当 $q > n$ 时 $W^{1,q} \hookrightarrow C(\bar{\Omega})$，$u$ 有界，$|u|$ 的增长项根本不需要。嵌入定理在这里直接转化成了对非线性项更宽松的容忍度。

于是得到 **定理 10.9**：设 Carathéodory 条件 (10.4) 与假设 (2) 和 $(3')$ 成立，给定 $\rho \in W^{1,q}(\Omega, \mathbb{R}^{N})$，$u\_{0} \in M = \rho + W\_{0}^{1,q}(\Omega, \mathbb{R}^{N})$ 是 $I$ 在 $M$ 中的极小点，则 $u\_{0}$ 满足如下形式的 E-L 方程：$\int\_{\Omega} \lbrack L\_{u}(x, u(x), \nabla u(x)) \varphi(x) + L\_{p}(x, u(x), \nabla u(x)) \nabla\varphi(x) \rbrack dx = 0$，对一切 $\varphi \in C\_{0}^{\infty}(\Omega, \mathbb{R}^{N})$ 成立（式 (10.5)）[1，§10.6，定理 10.9]。在这个意义上，把满足 (10.5) 的解称为 E-L 方程的**广义解**（弱解）。注意定理的叙述方式：它没有说"极小点满足微分方程"，而是说极小点满足一个积分恒等式——因为 $u\_{0}$ 只有一阶弱导数，古典 E-L 方程 $L\_{u} - \mathrm{div}\, L\_{p} = 0$ 中的散度 $\mathrm{div}\, L\_{p}$ 根本没有意义；(10.5) 就是 E-L 方程在 Sobolev 空间里的合法形态。第二讲的古典 E-L 方程是 (10.5) 在 $u\_{0} \in C^{2}$ 时分部积分后的样子；正则性理论的任务则是反过来：证明满足 (10.5) 的 $u\_{0}$ 其实更光滑，从而古典方程成立。

### 6.4 Gâteaux 导数：变分与方向导数的区别

**注 10.4**：方向导数的概念在 Banach 空间的微分学中对应着 Gâteaux 导数 [1，§10.6，注 10.4]。**定义 10.4（Gâteaux 导数）**：设 $X$ 是 Banach 空间，$U \subset X$ 是开集，$f \in C(U, \mathbb{R}^{1})$，$x\_{0} \in U$。称 $f$ 在 $x\_{0}$ 是 Gâteaux 可微的，如果对一切 $h \in X$ 存在 $df(x\_{0}, h) \in \mathbb{R}^{1}$ 使得 $|f(x\_{0} + th) - f(x\_{0}) - t\, df(x\_{0}, h)| = o(t)$（$t \to 0$），称 $df(x\_{0}, h)$ 为 $f$ 在 $x\_{0}$ 处的 Gâteaux 导数 [1，§10.6，定义 10.4]。变分 $\delta I(u\_{0}, \varphi)$ 与 Gâteaux 导数 $dI(u\_{0}, \varphi)$ 的区别在于：变分中 $\varphi \in C\_{0}^{\infty}(\Omega, \mathbb{R}^{N})$ 或 $C\_{0}^{1}(\Omega, \mathbb{R}^{N})$，Gâteaux 导数中 $\varphi \in W\_{0}^{1,q}(\Omega, \mathbb{R}^{N})$——试验方向从光滑函数放宽到了整个 Sobolev 空间。为了 $dI(u\_{0}, \varphi)$ 中的积分有意义，必须把 (3) 中的增长条件修改为 $(3'')$：$|L\_{u}(x, u, p)| + |L\_{p}(x, u, p)|$ 不超过 $C(1 + |u|^{r-1} + |p|^{q-1})$（$r < q^{\ast}$，$q < n$）；$C(1 + |u|^{r} + |p|^{q-1})$（$r \geqslant 1$，$q = n$）；$C(1 + |p|^{q-1})$（$q > n$）。**定理 10.10**：假设 (1)、(2)、$(3'')$ 成立，给定 $\rho \in W^{1,q}(\Omega, \mathbb{R}^{N})$；如果 $M = \rho + W\_{0}^{1,q}(\Omega, \mathbb{R}^{N})$ 上的泛函 $I(u) = \int\_{\Omega} L(x, u(x), \nabla u(x))\, dx$ 在 $u\_{0} \in M$ 达到极小值，那么 $u\_{0}$ 是 Gâteaux 可微的，并且 $dI(u\_{0}, \varphi) = \int\_{\Omega} \lbrack L\_{u}(x, u(x), \nabla u(x)) \varphi(x) + L\_{p}(x, u(x), \nabla u(x)) \nabla\varphi(x) \rbrack dx$，对一切 $\varphi \in W\_{0}^{1,q}(\Omega, \mathbb{R}^{N})$ 成立 [1，§10.6，定理 10.10]。比较 $(3')$ 与 $(3'')$，显然 $(3'')$ 更强，所以在变分学中一般不用 Gâteaux 导数，而直接用变分导数。取舍的道理很实际：变分只需要对光滑试验方向求导，增长条件可以弱一档；Gâteaux 导数要求对所有 Sobolev 方向求导，代价是更强的增长条件。变分法自第二讲以来用的 $\delta I$ 从来就不是 Banach 空间意义下的全微分——它是有意选弱的、够用的导数概念。

### 6.5 注 10.5 与引理 10.3：一维积分形式的 E-L 方程

**注 10.5**：当 $n = 1$、$J = (a, b)$ 时，利用 (10.5) 还能导出积分形式的 E-L 方程：$\int\_{a}^{t} L\_{u}(t, u^{\ast}(t), \dot{u}^{\ast}(t))\, dt - L\_{p}(t, u^{\ast}(t), \dot{u}^{\ast}(t)) = c$，a.e.（式 (10.6)）[1，§10.6，注 10.5]。在一维，弱形式的 E-L 方程可以"积分一次"：$L\_{p}$ 不必可微，它等于一个积分加常数——这正是第二讲 du Bois-Reymond 引理的结论在 Sobolev 框架下的重现。工具是 **引理 10.3**：设 $f \in L^{1}(J)$ 满足 $\int\_{J} f(t) \varphi'(t)\, dt = 0$（对一切 $\varphi \in C\_{0}^{\infty}(J)$），则 $f(t) = c$，a.e. $t \in J$ [1，§10.6，引理 10.3]。在第二讲的注 2.2 中已经在 $L^{\infty}(J)$ 上建立了 du Bois-Reymond 引理，这里把它推广到 Lebesgue 空间 $L^{1}(J)$。证明取 $f$ 的任意两个 Lebesgue 点 $a < t\_{0} < t\_{1} < b$，令 $c = f(t\_{0})$，取 $\varepsilon > 0$ 使 $(t\_{0} - \varepsilon, t\_{1} + \varepsilon) \subset J$，造逐段线性函数 $\psi$：在 $\lbrack t\_{0}, t\_{1} \rbrack$ 上 $\psi = 1$，在 $\lbrack t\_{0} - \varepsilon, t\_{1} + \varepsilon \rbrack$ 之外 $\psi = 0$，其余部分用直线段连接。再取 $\lbrace \varphi\_{n} \rbrace \subset C\_{0}^{\infty}(J)$ 使 $\varphi\_{n} \to \psi$（$W^{1,1}(J)$ 收敛），则 $\int\_{J} f(t) \varphi\_{n}'(t)\, dt \to \int\_{J} f(t) \psi'(t)\, dt$，从而 $\varepsilon^{-1} \int\_{t\_{0}-\varepsilon}^{t\_{0}} f(t)\, dt - \varepsilon^{-1} \int\_{t\_{1}}^{t\_{1}+\varepsilon} f(t)\, dt = 0$。令 $\varepsilon \to 0$（按：原书此处写"当 $s \to 0$ 时"，疑为"当 $\varepsilon \to 0$ 时"之误；本证明的参数为 $\varepsilon$，$s$ 未出现），由 Lebesgue 点的定义取极限得 $f(t\_{1}) = f(t\_{0}) = c$；$t\_{1}$ 可取成任意 Lebesgue 点，故 $f(t) = c$ 对一切 Lebesgue 点成立，引理证毕。于是，在假设 (1)、(2)、$(3')$ 下，$I$ 的极小点 $u^{\ast} \in u\_{0} + W\_{0}^{1,q}(\Omega, \mathbb{R}^{N})$ 满足积分形式的 E-L 方程 (10.6)。一维情形的特殊之处在于：弱解自动给出 $L\_{p}$ 的一个积分表示，$L\_{p}(t, u^{\ast}(t), \dot{u}^{\ast}(t))$ 等于一个绝对连续函数加常数——正则性的第一步已经藏在这个积分形式里。

## 七、两本书中的对应物

### 7.1 Øksendal：SDE 存在唯一性、Feynman-Kac 公式与 HJB 方程

**存在唯一性：系数正则性的两种放松。** Øksendal §5.2 的 SDE 存在唯一性定理（定理 5.2.1）要求系数满足全局 Lipschitz 条件与线性增长条件 [2，§5.2]。对照本讲：古典变分理论要求 $u \in C^{2}$、$L$ 光滑，Sobolev 理论把 $u$ 放宽到 $W^{1,q}$、把 $L$ 的连续性放宽到 Carathéodory 条件（注 10.2）。两边的放松是同一思想在不同对象上的实现——解不必逐点光滑，只要积分意义下的方程成立。SDE 的解由积分方程定义（Itô 积分），变分问题的解由积分恒等式 (10.5) 定义；两种理论都把"微分方程"改写成"积分方程"，从而容纳更粗糙的对象。直接方法的三件套（完备、自反、紧嵌入）在随机一侧的对应物，是 Itô 等距、鞅收敛定理与胎紧性（tightness）——分析与概率在"取极限"这件事上用的是同一套语法。

**Feynman-Kac 公式：$H^{1}$ 是分析与概率的会师点。** Øksendal §10.1–§10.2 的 Dirichlet 问题与 Feynman-Kac 公式说：椭圆与抛物型 PDE 的解可以表示为扩散过程的期望 [2，§10.1–§10.2]。这套表示成立的自然函数空间正是 $H^{1}(\Omega) = W^{1,2}(\Omega)$（本讲推论 10.2）：PDE 一侧的弱解住在 $H^{1}$ 里，概率一侧的期望由扩散过程给出，两侧在 Sobolev 空间会师。Dirichlet 问题的变分提法（在 $\rho + W\_{0}^{1,2}$ 上极小化 Dirichlet 能量）与概率提法（首出时间的期望）是同一对象的两种语言，而 $W^{1,2}$ 是翻译的词典。金融里的对应物是 Black-Scholes 方程：期权定价 PDE 的弱解同样住在 $H^{1}$ 里，有限元定价本质上就是在 $W^{1,2}$ 的有限维子空间上求解 (10.5) 型的弱形式。

**HJB 方程：值函数通常不是 $C^{2}$ 的。** Øksendal §11.2 的随机控制问题里，值函数满足 Hamilton-Jacobi-Bellman 方程 [2，§11.2]。但值函数一般不是 $C^{2}$ 的——HJB 方程要在粘性解或弱解意义下理解，这与 §10.6 把 E-L 方程理解为弱形式 (10.5) 是同一个让步：先承认解只属于某个 Sobolev 空间（或粘性解类），再在这个类里建立存在性与必要条件。本系列 M1 里程碑的 HJB 数值求解器（FDM 加 PSOR）求的正是这种弱解的离散近似；没有 Sobolev 空间的语言，连"数值解收敛到什么"都说不清楚。

### 7.2 Nualart：Malliavin-Sobolev 空间 $D^{1,p}$——广义导数的 Wiener 空间翻版

本讲与 Nualart 的对照是逐字平行的，值得逐条对齐。

**弱导数的定义方式完全相同。** Nualart §1.2 定义 Wiener 空间上的 Sobolev 空间 $D^{1,p}$：先在光滑泛函集 $S$ 上定义 Malliavin 导数 $D$，再取 $S$ 关于范数 $\|F\|\_{1,p} = (\mathbb{E}|F|^{p} + \mathbb{E}\|DF\|\_{H}^{p})^{1/p}$ 的闭包，得到 $D^{1,p}$ [3，§1.2]。对照 §10.1–§10.2：张恭庆的 $D^{\alpha}$ 由对偶配对（分部积分）定义，$W^{m,p}$ 由 $L^{p}$ 范数打包定义；Nualart 的 $D$ 由方向导数（Cameron-Martin 方向）定义，$D^{1,p}$ 由闭包定义。两种构造的共同点是：**导数先在光滑稠密子集上定义，再由闭性延拓到完备空间**。命题 1.2.1（$D$ 是闭算子）[3，§1.2，命题 1.2.1] 正是本讲定理 10.1（$W^{m,p}$ 完备）的 Wiener 空间版本：若 $F\_{n} \to F$（$L^{p}$）且 $DF\_{n} \to G$（$L^{p}(H)$），则 $G = DF$——"导数的极限是极限的导数"，证明同样走对偶配对：分部积分公式 $\mathbb{E}[\langle DF, u \rangle\_{H}] = \mathbb{E}[F \delta(u)]$（$\delta$ 为 Skorohod 积分，即 Malliavin 导数的共轭算子）扮演了 §10.1 定义式的角色。分部积分公式在这里不只是技巧，它就是导数的定义本身。

**光滑逼近与 Meyer 不等式。** Nualart 的 $D^{k,p}$ 由定义就是光滑泛函的闭包，对应本讲定理 10.4（Serrin-Meyers 逼近定理）"光滑函数在 $W^{m,p}$ 中稠密"——两边都说同一句话：Sobolev 空间是光滑子集的完备化。Meyer 不等式（[3]，§1.5）说 $D^{k,p}$ 范数等价于 $\|(I - L)^{k/2} F\|\_{p}$（$L$ 为 Ornstein-Uhlenbeck 算子），这是 Wiener 空间上的"等价范数"定理，对应本讲推论 10.3（$W\_{0}^{1,p}$ 上梯度范数等价）与 §10.5 的嵌入理论：不同写法、同一范数，是 Sobolev 理论的标志性现象。

**SDE 的解住在 $D^{1,\infty}$ 里。** Nualart 定理 2.2.1 说：在系数全局 Lipschitz 且线性增长的条件下，SDE 的解 $X(t)$ 属于 $D^{1,\infty}$，其 Malliavin 导数 $D\_{r} X(t)$ 满足线性方程 (2.41) [3，§2.2.1，定理 2.2.1]。对照 §10.6：极小点 $u\_{0}$ 住在 $W^{1,q}$ 里，一阶变分给出弱形式的 E-L 方程 (10.5)。两边的结构完全相同——先证明解属于某个 Sobolev 空间，再在这个空间里对解求导、得到导数满足的方程。随机一侧的导数方程是 Greeks 的源头：本系列 M2 里程碑的 Malliavin 权重法正是先对最优轨迹求 Malliavin 导数，再由分部积分把导数变成可计算的权重；而经典一侧的 (10.5) 则是变分法里一切"对极小点求导得方程"的原型。Sobolev 空间 $W^{m,p}$（有限维底空间）与 $D^{k,p}$（Wiener 空间）是同一思想在两种底空间上的实现：导数由对偶定义，空间由闭包得到，逼近由磨光完成，方程由变分得到。

## 八、小结与自测习题

**小结。**（1）§10.1：广义导数由分部积分反过来定义——$v = D^{\alpha} u$ 是指 $\int\_{\Omega} v\varphi\, dx = (-1)^{|\alpha|} \int\_{\Omega} u \partial^{\alpha}\varphi\, dx$ 对一切 $\varphi \in C\_{0}^{\infty}(\Omega)$ 成立；$|x|$ 的广义导数是 $\mathrm{sgn}\, x$，光滑函数的广义导数就是经典导数。（2）§10.2：$W^{m,p}(\Omega)$ 是 $u$ 与直到 $m$ 阶的全部广义导数都在 $L^{p}$ 里的函数空间，定理 10.1 证它完备（弱导数与强极限可交换）；一维有 $W^{1,1} = AC$（式 (10.1)）、$W^{1,\infty} = \mathrm{Lip}$；$W\_{0}^{m,p}$ 是 $C\_{0}^{\infty}$ 的闭包，引理 10.1 给出截断乘积的 Leibniz 法则。（3）§10.3：$W^{m,p}$ 等距嵌入 $L^{p}$ 的乘积空间，Hahn-Banach 定理给出泛函表示，弱收敛逐阶刻画；定理 10.2 得 $1 < p < \infty$ 时 $W^{m,p}$ 自反，有界序列有弱收敛子列。（4）§10.4：钟形磨光核 $\varphi\_{\varepsilon}$ 与光滑化算子 $u\_{\varepsilon}$，八条性质以 (7) 磨光与广义求导可交换为核心。（5）§10.5：延拓定理 10.3（边界光滑时可延拓，$W\_{0}$ 总可零延拓）、逼近定理 10.4（Serrin-Meyers，光滑函数稠密）、推论 10.1（可分）、推论 10.2（$H^{1} = W^{1,2}$）、Poincaré 不等式与推论 10.3（梯度是等价范数）、嵌入定理 10.5 与 10.6（$q^{\ast} = nq/(n-q)$）、紧嵌入定理 10.7 与 Rellich 定理 10.8（有界闭球在 $L^{p}$ 中列紧）。（6）§10.6：增长假设 (1)、(2)、(3) 使泛函与一阶变分有意义，引理 10.2 给出第一变分公式 (10.3)，注 10.3 用嵌入定理放松增长条件为 $(3')$，定理 10.9 得弱形式的 E-L 方程 (10.5) 与广义解；Gâteaux 导数要求更强的 $(3'')$（定理 10.10），变分法一般直接用变分导数；注 10.5 与引理 10.3 给出一维积分形式的 E-L 方程 (10.6)。（7）随机对应：Øksendal 的 SDE 存在唯一性（[2]，§5.2）、Feynman-Kac 公式（[2]，§10.1–§10.2）与 HJB 方程（[2]，§11.2）是这套函数空间的概率侧面；Nualart 的 $D^{1,p}$（[3]，§1.2）、Meyer 不等式（[3]，§1.5）与 SDE 解的 Malliavin 可微性（[3]，§2.2.1，定理 2.2.1）是广义导数在 Wiener 空间上的翻版。直接方法的三件套至此齐备：完备性（定理 10.1）、弱列紧性（定理 10.2 的自反性）、紧嵌入（定理 10.7、定理 10.8）；下一讲 [第十一讲](2026-11-19-DrX-variational-lecture-11.html)将证明弱下半连续性，完成直接方法。

**习题 1（原书习题 1）** 验证 §10.4 中的简单性质 (1)–(6)，(8)。

**习题 2（原书习题 2）** 设 $u \in W^{1,q}(\mathbb{R}^{1})$，证明：当 $1 \leqslant q < \infty$ 时 $u \in C^{\lambda}(\mathbb{R}^{1})$，其中 $\lambda = (q-1)/q$；当 $q = \infty$ 时 $u \in \mathrm{Lip}(\mathbb{R}^{1})$。

**习题 3（自编：Poincaré 不等式与强制性）** 设 $\Omega \subset \mathbb{R}^{n}$ 有界，$u \in W\_{0}^{1,2}(\Omega)$。用 Poincaré 不等式证明 Dirichlet 能量 $D(u) = \int\_{\Omega} |\nabla u|^{2}\, dx$ 的平方根是 $W\_{0}^{1,2}(\Omega)$ 上的等价范数，并说明 $I(u) = \int\_{\Omega} |\nabla u|^{2}\, dx$ 的极小化序列为什么有弱收敛子列。

**习题 4（自编：$|x|$ 的 Sobolev 范数）** 设 $J = (-1, 1)$，$u(x) = |x|$。证明 $u \in W^{1,p}(J)$ 对一切 $1 \leqslant p \leqslant \infty$ 成立，并求 $\|u\|\_{1,p}$（$1 \leqslant p < \infty$）与 $\|u\|\_{1,\infty}$。

**习题 5（自编：高可积指数蕴含连续代表元）** 设 $\Omega \subset \mathbb{R}^{n}$ 有界且具一致光滑边界，$u \in W^{1,q}(\Omega)$，$q > n$。用定理 10.6 说明 $u$ 有连续代表元，并解释为什么此时 Dirichlet 问题的极小点自动有连续代表元、边值可以逐点理解。

**参考答案要点。**
1. (1) $\varphi\_{\varepsilon}$ 支集在 $\overline{B\_{\varepsilon}(\theta)}$ 内，卷积后支集至多外扩 $\varepsilon$。(2) 在积分号下对 $x$ 求导（$\varphi\_{\varepsilon}$ 光滑紧支），导数落在核上。(3) $u \in C\_{0}^{m}$ 时直接在积分号下求导并换元，或用分部积分把导数从核上移到 $u$ 上。(4) $u$ 在紧支集上一致连续，$u\_{\varepsilon}(x) - u(x) = \int\_{\Omega} \varphi\_{\varepsilon}(x-y) \lbrack u(y) - u(x) \rbrack dy$，核集中在 $|x - y| < \varepsilon$ 处，$|u(y) - u(x)|$ 一致小。(5) 先对 $C\_{0}$ 函数用 (4) 与控制收敛，再用 $C\_{0}$ 在 $L^{p}$ 中稠密与 Young 不等式 $\|u\_{\varepsilon}\|\_{p} \leqslant \|u\|\_{p}$ 做 $3\varepsilon$ 论证。(6) 由 (5) 与 $u\_{\varepsilon} \in C\_{0}^{\infty}$ 即得。(8) $\mathbb{R}^{n}$ 无边界，$C\_{0}^{\infty}(\mathbb{R}^{n})$ 在 $W^{m,p}(\mathbb{R}^{n})$ 中稠密（定理 10.4 的全空间版本），故闭包就是全空间。
2. 取 $u$ 的连续代表元（例 10.3 的绝对连续代表元在紧区间上成立，$\mathbb{R}^{1}$ 上逐段取）。对 $x, y \in \mathbb{R}^{1}$，$|u(x) - u(y)| = |\int\_{y}^{x} u'(t)\, dt| \leqslant |x - y|^{1/q'} \|u'\|\_{L^{q}}$（Hölder 不等式，$1/q + 1/q' = 1$，$1/q' = (q-1)/q$），故 $u \in C^{\lambda}(\mathbb{R}^{1})$，$\lambda = (q-1)/q$。$q = \infty$ 时 $|u(x) - u(y)| \leqslant \|u'\|\_{\infty} |x - y|$，故 $u \in \mathrm{Lip}(\mathbb{R}^{1})$，Lipschitz 常数为 $\|Du\|\_{\infty}$。要点与注 10.1 的一维估计相同。
3. Poincaré 不等式给出 $\|u\|\_{2}^{2} \leqslant C \|\nabla u\|\_{2}^{2}$，于是 $\|u\|\_{1,2}^{2} = \|u\|\_{2}^{2} + \|\nabla u\|\_{2}^{2} \leqslant (C + 1) \|\nabla u\|\_{2}^{2}$，反向 $\|\nabla u\|\_{2} \leqslant \|u\|\_{1,2}$ 显然，故 $(\int\_{\Omega} |\nabla u|^{2}\, dx)^{1/2}$ 与 $\|\cdot\|\_{1,2}$ 等价。$I$ 的极小化序列 $\lbrace u\_{j} \rbrace$ 满足 $I(u\_{j})$ 有界，从而 $\|u\_{j}\|\_{1,2}$ 有界；$W^{1,2}$ 自反（定理 10.2，$p = 2$），有界序列有弱收敛子列 $u\_{j\_{k}} \rightharpoonup u\_{0}$。
4. 由例 10.1，$D|x| = \mathrm{sgn}\, x \in L^{p}(J)$ 对一切 $1 \leqslant p \leqslant \infty$ 成立，且 $|x| \in L^{p}(J)$，故 $u \in W^{1,p}(J)$。$1 \leqslant p < \infty$ 时 $\|u\|\_{1,p}^{p} = \int\_{-1}^{1} |x|^{p}\, dx + \int\_{-1}^{1} |\mathrm{sgn}\, x|^{p}\, dx = 2/(p+1) + 2$，即 $\|u\|\_{1,p} = (2/(p+1) + 2)^{1/p}$；$p = \infty$ 时 $\|u\|\_{1,\infty} = \mathrm{esssup}\_{x \in J} (|x| + 1) = 2$。例如 $p = 2$ 时 $\|u\|\_{1,2} = (8/3)^{1/2} \approx 1.63$。
5. 定理 10.6（$m = 1$，$q > n$）给出连续嵌入 $W^{1,q}(\Omega) \hookrightarrow C(\bar{\Omega})$，故 $u$ 的等价类中有连续代表元（仍记 $u$），且 $\|u\|\_{C(\bar{\Omega})} \leqslant C \|u\|\_{1,q}$。Dirichlet 问题的极小点 $u\_{0} \in \rho + W\_{0}^{1,q}(\Omega)$ 同属 $W^{1,q}(\Omega)$，故也有连续代表元；边值条件 $u\_{0} - \rho \in W\_{0}^{1,q}$ 在连续代表元下可逐点理解为 $u\_{0} = \rho$ 于 $\partial\Omega$。这是 $q > n$ 时正则性的第一步：极小点自动连续。

## 参考文献

[1] 张恭庆. 变分学讲义. 北京: 高等教育出版社, 2011. ISBN 978-7-04-031958-3.（第十讲，pp. 139–155；书 p. 156 为空白页）

[2] Øksendal, B. Stochastic Differential Equations: An Introduction with Applications. 5th edition. Berlin: Springer, 1998.（§5.2、§10.1–§10.2、§11.2）

[3] Nualart, D. The Malliavin Calculus and Related Topics. 2nd edition. Berlin: Springer, 2006.（§1.2，命题 1.2.1；§1.5；§2.2.1，定理 2.2.1）
