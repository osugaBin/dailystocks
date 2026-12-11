# DrX-张恭庆《变分学讲义》第六讲：含多重积分的变分问题——Euler-Lagrange 方程、Legendre-Hadamard 条件与 Jacobi 场

**DrX Quantitative Research** · 2026年11月14日

[第五讲](2026-11-07-DrX-variational-lecture-05.html)把单重积分的变分问题走到了 Hamilton-Jacobi 理论：极值曲线、程函、Legendre 变换、完全积分。本讲翻过一道真正的门槛：未知函数从一元曲线 $u(t)$ 变成多元函数 $u(x)$，$x \in \Omega \subset \mathbb{R}^{n}$，泛函从单重积分变成多重积分，Euler-Lagrange 方程也随之从常微分方程升级为偏微分方程组。本讲按张恭庆《变分学讲义》第六讲（[1]，pp. 75–90）逐节展开：§6.1 推出多重积分的 E-L 方程，附带一套从磨光子出发重证高维 du Bois-Reymond 引理的完整手续，并以 Dirichlet 积分、波动方程、极小曲面与 Maxwell 方程组四个例子展示"同一个 E-L 方程生出整片 PDE"的景象；§6.2 区分 Dirichlet 与 Neumann 两类边值条件，说明边界项如何从分部积分中长出来；§6.3 计算二阶变分，用尺度变换与高频振荡试验函数提炼出 Legendre-Hadamard 条件，并点明它只是必要条件；§6.4 把二阶变分线性化得到 Jacobi 算子，用 Gårding 不等式与第一特征值 $\lambda\_{1}$ 给出严格弱极小的判据，最后以 Weierstrass 过度函数收束强极小。最后一节是两本英文书的对应物：Øksendal 的扩散生成元与 Dirichlet 问题是 E-L 算子与 Laplace 方程的概率化身，Nualart 里 SDE 流的 Jacobian 与 Malliavin 导数则是 Jacobi 场思想的随机版本。

## 一、问题与记号：从曲线到曲面

设 $\Omega \subset \mathbb{R}^{n}$ 为有界区域，$\partial\Omega \in C^{1}$。给定 Lagrange 函数 $L = L(x, u, p) \in C^{2}(\bar\Omega \times \mathbb{R}^{N} \times \mathbb{R}^{nN})$ 与边界函数 $\Phi \in C^{1}(\partial\Omega, \mathbb{R}^{N})$，在边值条件

$$
u \in M := \lbrace v \in C^{1}(\bar\Omega, \mathbb{R}^{N}) \mid v|\_{\partial\Omega} = \Phi|\_{\partial\Omega} \rbrace
$$

之下求泛函

$$
I(u) = \int\_{\Omega} L(x, u(x), \nabla u(x))\, dx
$$

的极小值 [1，§6.1]。与前五讲对照：自变量从一维时间 $t$ 换成 $n$ 维空间点 $x$，速度变量 $\dot{u}$ 换成梯度矩阵 $\nabla u$，积分从区间上的 $dt$ 换成区域上的 $dx$。记号上全书用一套指标约定，值得先背下来：

$$
x = (x\_{\alpha})\_{1}^{n} = (x\_{1}, \cdots, x\_{n}), \qquad u = (u^{i})\_{1}^{N} = (u^{1}, \cdots, u^{N}),
$$

$$
p = (p\_{\alpha}^{i})\_{1 \leqslant i \leqslant N, 1 \leqslant \alpha \leqslant n}, \qquad p^{i} = (p\_{1}^{i}, \cdots, p\_{n}^{i}),
$$

$$
\partial\_{\alpha} u = \frac{\partial u}{\partial x\_{\alpha}}, \qquad \nabla u = \left(\frac{\partial u^{i}}{\partial x\_{\alpha}}\right) = (u\_{\alpha}^{i}).
$$

于是 $p$ 是 $N \times n$ 矩阵：上标 $i$ 标分量，下标 $\alpha$ 标方向；$\nabla u$ 就是 $p$ 在 $p = \nabla u(x)$ 处的取值。$L$ 的三个变量组 $(x, u, p)$ 分别对应位置、函数值、梯度，求导时记 $L\_{u^{i}}$、$L\_{p\_{\alpha}^{i}}$、$L\_{p\_{\alpha}^{i} p\_{\beta}^{j}}$ 等。

**弱极小与强极小。** 称 $u\_{0} \in M$ 是 $I$ 在 $M$ 上的极小点，如果在 $M$ 的某个邻域 $U$ 内 $I(u) \geqslant I(u\_{0})$ 对一切 $u \in U$ 成立。邻域取 $C^{1}$ 拓扑时 $u\_{0}$ 称为**弱极小点**，取 $C^{0}$ 拓扑时称为**强极小点** [1，§6.1]。这个区分与第二讲完全平行，只是拓扑换到了多元函数空间：$C^{1}$ 邻域要求函数值与梯度都接近，$C^{0}$ 邻域只要求函数值接近——强极小是在更大的扰动类里比较，因而是更强的要求。本讲的判定理论也沿着这条线走：§6.3 的 Legendre-Hadamard 条件与 §6.4 的特征值判据管弱极小，§6.4 末尾的 Weierstrass 过度函数管强极小。

## 二、Euler-Lagrange 方程的推导

### 2.1 定理 6.1：一阶变分与分部积分

**定理 6.1** 设 $L \in C^{2}$，$u\_{0} \in C^{2}$，且 $u\_{0}$ 是 $I$ 在 $M$ 上的一个极小点，则它满足 E-L 方程

$$
\boxed{\sum\_{\alpha=1}^{n} \frac{\partial L\_{p\_{\alpha}^{i}}(x, u\_{0}(x), \nabla u\_{0}(x))}{\partial x\_{\alpha}} - L\_{u^{i}}(x, u\_{0}(x), \nabla u\_{0}(x)) = 0, \qquad 1 \leqslant i \leqslant N.} \tag{6.1}
$$

[1，§6.1，定理 6.1]。证明与第二讲的套路相同，只是分部积分从一维换成散度定理。取 $\varphi \in C\_{0}^{1}(\bar\Omega, \mathbb{R}^{N})$，考虑一元函数 $g(s) := I(u\_{0} + s\varphi)$。$g$ 以 $0$ 为极小点，故 $g'(0) = 0$，即

$$
0 = g'(0) = \sum\_{i=1}^{N} \int\_{\Omega} \left[ L\_{u^{i}}(\tau)\varphi^{i}(x) + \sum\_{\alpha=1}^{n} L\_{p\_{\alpha}^{i}}(\tau)\partial\_{x\_{\alpha}}\varphi^{i}(x) \right] dx,
$$

其中 $\tau = (x, u\_{0}(x), \nabla u\_{0}(x))$。第二项对每个 $\alpha$ 分部积分，边界项因 $\varphi$ 在 $\partial\Omega$ 附近为零而消失，得到

$$
0 = \sum\_{i=1}^{N} \int\_{\Omega} \left[ L\_{u^{i}}(\tau) - \sum\_{\alpha=1}^{n} \partial\_{x\_{\alpha}} L\_{p\_{\alpha}^{i}}(\tau) \right] \varphi^{i}(x)\, dx.
$$

再由高维 du Bois-Reymond 引理（推论 6.1），括号里的连续函数必须恒为零，即 (6.1)。与一维情形逐项对照：$L\_{p}$ 换成 $n$ 个分量 $L\_{p\_{\alpha}^{i}}$，$\frac{d}{dt}$ 换成 $\sum\_{\alpha} \partial\_{x\_{\alpha}}$，单个 ODE 换成 $N$ 个 PDE 联立的方程组 [1，§6.1]。

### 2.2 磨光子与高维 du Bois-Reymond 引理

一维时 du Bois-Reymond 引理的证明用的是"取 $\varphi$ 为某点附近的 bump 再令宽度趋于零"。高维情形原书干脆从头做一套磨光手续，值得完整跟一遍，因为磨光子（mollifier）是偏微分方程与分布理论的基本工具，这里第一次正式登场。

先取单变量钟形函数

$$
\psi(t) = \exp\left(\frac{-1}{1 - |t|^{2}}\right), \qquad |t| < 1,
$$

在 $|t| > 1$ 处取 $0$。它是 $C^{\infty}$ 的：指数里的奇性被 $e^{-1/s}$ 在 $s \to 0^{+}$ 时比任何幂次更快地趋于零这一事实压住。再令 $\varphi(x) = c\_{n}^{-1}\psi(|x|)$，$c\_{n} = \int\_{\mathbb{R}^{n}} \psi(|x|)\, dx$ 为归一化常数，于是 $\int\_{\mathbb{R}^{n}} \varphi = 1$，$\varphi \geqslant 0$，$\mathrm{supp}\, \varphi \subset B\_{1}(\theta)$。缩放 $\varphi\_{\varepsilon}(x) = \varepsilon^{-n}\varphi(x/\varepsilon)$ 仍保持积分为 $1$，支集缩到半径 $\varepsilon$ 的球内 [1，§6.1]。

给定 $u \in L^{1}\_{\mathrm{loc}}(\Omega)$，磨光定义为卷积 $u\_{\delta}(x) = \int\_{\Omega} u(y)\varphi\_{\delta}(x - y)\, dy$。换元 $z = (y - x)/\delta$ 后 $u\_{\delta}(x) = \int\_{B\_{1}(\theta)} u(x + \delta z)\varphi(z)\, dz$，即 $u\_{\delta}(x)$ 是 $u$ 在 $x$ 附近半径 $\delta$ 的球内的加权平均。关键估计是

$$
\int\_{\Omega\_{\delta\_{0}}} |u(x) - u\_{\delta}(x)|\, dx \leqslant \int\_{B\_{1}(\theta)} \varphi(z)\, dz \int\_{\Omega\_{\delta\_{0}}} |u(x) - u(x + \delta z)|\, dx \to 0, \qquad \delta \to 0,
$$

其中 $\Omega\_{\delta} = \lbrace x \in \Omega \mid d(x, \partial\Omega) \geqslant \delta, |x| \leqslant 1/\delta \rbrace$ 是从边界与无穷远处各留出余地的内区域。证明分两步：连续函数情形由一致连续性直接得到；一般 $L^{1}\_{\mathrm{loc}}$ 函数用 $C(\bar\Omega\_{\delta\_{0}})$ 在 $L^{1}(\Omega\_{\delta\_{0}})$ 中的稠密性逼近。这就是**引理 6.1**：磨光在 $L^{1}$ 意义下逼近原函数 [1，§6.1，引理 6.1]。

**推论 6.1（高维 du Bois-Reymond 引理）** 设 $u \in L^{1}\_{\mathrm{loc}}(\Omega)$，且 $\int\_{\Omega} u(x)\varphi(x)\, dx = 0$ 对一切 $\varphi \in C\_{0}^{\infty}(\Omega)$ 成立，则 $u(x) = 0$ a.e.。证明是引理 6.1 的一次漂亮应用：对 $x \in \Omega\_{\delta\_{0}}$、$\delta < \delta\_{0}$，$\varphi\_{\delta}(x - \cdot)$ 本身就是一个合法的试验函数，假设给出 $u\_{\delta}(x) = 0$；令 $\delta \to 0$，引理 6.1 说 $u\_{\delta}(x) \to u(x)$ a.e.，故 $u = 0$ a.e. 于每个 $\Omega\_{\delta\_{0}}$，而 $\delta\_{0}$ 任意，于是 $u = 0$ a.e. 于 $\Omega$ [1，§6.1，推论 6.1]。这正是定理 6.1 最后一步需要的"积分恒为零则被积函数为零"。

### 2.3 Euler-Lagrange 算子与函数类的放宽

与一元情形一样，称映射 $E\_{L}: u \mapsto v = (v\_{1}, \cdots, v\_{N})$，

$$
v\_{i} = \sum\_{\alpha=1}^{n} \frac{\partial L\_{p\_{\alpha}^{i}}(x, u(x), \nabla u(x))}{\partial x\_{\alpha}} - L\_{u^{i}}(x, u(x), \nabla u(x)), \qquad i = 1, 2, \cdots, N,
$$

为关于 $L$ 的 **Euler-Lagrange 算子**，E-L 方程即 $E\_{L}(u) = 0$ [1，§6.1]。**注 6.1** 指出：即使没有 $u \in C^{2}$ 的假设，$E\_{L}$ 仍可定义，只要把 $\partial/\partial x\_{\alpha}$ 理解为广义微商，E-L 方程在广义函数意义下成立——这为日后把极小点放进 Sobolev 空间留了接口。

定义域 $M$ 中的函数类也可以放宽：$C^{1}(\bar\Omega, \mathbb{R}^{N})$ 可换成 Lipschitz 类 $\mathrm{Lip}(\bar\Omega, \mathbb{R}^{N})$，或更特殊的逐片 $C^{1}$ 连续函数类 $PWC^{1}(\bar\Omega, \mathbb{R}^{N})$——存在有限个逐片 $C^{1}$ 的 $n - 1$ 维超曲面 $\lbrace S\_{1}, \cdots, S\_{k} \rbrace$，使连续的 $u$ 在 $\bar\Omega \setminus \bigcup\_{j=1}^{k} S\_{j}$ 上是 $C^{1}$ 的，且 $u$ 沿每个 $S\_{j}$ 的两侧法向导数都存在 [1，§6.1]。这是第二讲注 2.2、注 2.3 的多重积分版本：变分法并不真正需要处处光滑，只需要"分部积分能做的那部分光滑"。

## 三、四个例子：一堂偏微分方程巡礼

§6.1 的后半部分连举四个例子，同一个 E-L 方程 (6.1) 在此化身为四类最著名的 PDE。读的时候注意一个统一的动作：先认出 $L$ 的三组偏导 $L\_{p}$、$L\_{u}$，再代入 (6.1)。

### 3.1 例 6.1：Dirichlet 积分与 Laplace 方程

取 $N = 1$，$L(p) = |p|^{2}/2$，泛函是 **Dirichlet 积分**

$$
D(u) = \frac{1}{2} \int\_{\Omega} |\nabla u(x)|^{2}\, dx.
$$

此时 $L\_{p\_{\alpha}} = \partial\_{\alpha} u$，$L\_{u} = 0$，(6.1) 给出

$$
\Delta u = \sum\_{\alpha=1}^{n} \frac{\partial^{2} u}{\partial x\_{\alpha}^{2}} = 0, \qquad \forall x \in \Omega,
$$

即**调和方程**，又称 Laplace 方程 [1，§6.1，例 6.1]。这是全讲第一个"变分原理生出 PDE"的实例：使 Dirichlet 能量取极小的函数恰好是调和函数。更一般地，取 $L(x, u, p) = \frac{1}{2}|p|^{2} - \frac{a(x)}{\alpha + 1}|u|^{\alpha+1}$（$\alpha > 0$，$a \in C(\bar\Omega)$），则 $L\_{u} = -a(x)|u|^{\alpha-1}u$，E-L 方程是半线性椭圆方程

$$
-\Delta u(x) = a(x)|u|^{\alpha-1}u, \qquad \forall x \in \Omega.
$$

右端是非线性源项：当 $a$ 变号或 $u$ 变号时，方程的解的性态（存在性、多解性、爆破）成为非线性分析的经典课题——同一个 (6.1)，换一个 $L$ 就换一个研究方向。

### 3.2 例 6.2：波动方程、Klein-Gordon 方程与非线性波

用 $\mathbb{R}^{1} \times \mathbb{R}^{3}$ 表示时空连续统，点 $(t, x)$ 中 $t$ 为时间、$x = (x\_{1}, x\_{2}, x\_{3})$ 为空间位置，$u = u(t, x\_{1}, x\_{2}, x\_{3})$ 为弹性波的位移。动能与位能分别是

$$
T(u) = \frac{1}{2} \int\_{\Omega} |\partial\_{t} u(t, x)|^{2}\, dtdx, \qquad U(u) = \frac{1}{2} \int\_{\Omega} |\nabla\_{x} u(t, x)|^{2}\, dtdx,
$$

作用量 $I(u) = T(u) - U(u)$。按稳定作用量原理，位移满足 E-L 方程

$$
\Box u = \partial\_{t}^{2} u - \Delta u = 0,
$$

即 **d'Alembert 方程**（波动方程）[1，§6.1，例 6.2]。注意这里自变量的第一个分量是时间：$\Box = \partial\_{t}^{2} - \Delta$ 是双曲算子，而例 6.1 的 $\Delta$ 是椭圆算子——E-L 方程的类型完全由 $L$ 对梯度变量的依赖决定，这是 §6.3 Legendre-Hadamard 条件要讲的道理。

在位能里加一项质量项，$U = \frac{1}{2} \int\_{\Omega} (|\nabla\_{x} u|^{2} + M^{2}|u|^{2})\, dtdx$（$M > 0$），得到 **Klein-Gordon 方程** $\partial\_{t}^{2} u - \Delta u + M^{2} u = 0$。按：原书此处把方程写作 $\Box u - M^{2}u = \partial\_{t}^{2} u - \Delta u + M^{2}u = 0$，左端 $\Box u - M^{2}u$ 与右端展开式符号不符；按 E-L 方程核算，展开式正确，左端应为 $\Box u + M^{2}u$。再换一项四次势，$U = \int\_{\Omega} (\frac{1}{2}|\nabla\_{x} u|^{2} + \frac{1}{4}|u|^{4})\, dtdx$，得到**非线性波方程** $\Box u + u^{3} = \partial\_{t}^{2} u - \Delta u + u^{3} = 0$。三式并排看：动能项永远贡献 $\partial\_{t}^{2} u$，位能的梯度项永远贡献 $-\Delta u$，位能的零阶项贡献 $L\_{u}$ 的负值——这正是 (6.1) 的分工。

> **补充讲解：为什么波动方程的解不是极小点。** $I(u) = T(u) - U(u)$ 中动能取正号、位能取负号，$L$ 关于梯度变量 $(u\_{t}, \nabla\_{x} u)$ 是不定的：沿纯时间方向扰动使泛函增大，沿纯空间方向扰动使泛函减小。于是波动方程的解只是作用量的**临界点**（驻点），不是极小点——这一点在原书习题 4 中正面考查，答案见本讲习题 4。变分法里"临界点"与"极小点"的区分，从这里开始有了实质内容。

### 3.3 例 6.3：极小曲面与 Scherk 曲面

设 $u \in C^{1}(\bar\Omega)$，其图像 $\lbrace (x, u(x)) \mid x \in \bar\Omega \rbrace$ 是 $\mathbb{R}^{n+1}$ 中的超曲面，面积为

$$
A(u) = \int\_{\Omega} \sqrt{1 + |\nabla u(x)|^{2}}\, dx.
$$

在边值 $u|\_{\partial\Omega} = \Phi$ 下使面积极小的曲面满足 E-L 方程

$$
\mathrm{div}\, \frac{\nabla u(x)}{\sqrt{1 + |\nabla u(x)|^{2}}} = 0, \qquad \forall x \in \Omega. \tag{6.2}
$$

[1，§6.1，例 6.3]。这个超曲面的平均曲率为 $H = \frac{1}{n}\mathrm{div}\, \frac{\nabla u(x)}{\sqrt{1 + |\nabla u(x)|^{2}}}$，于是 (6.2) 就是 $H = 0$ 的方程。给定平均曲率函数 $H(x)$，则 $u$ 满足**平均曲率方程**

$$
\mathrm{div}\, \frac{\nabla u(x)}{\sqrt{1 + |\nabla u(x)|^{2}}} = nH(x), \qquad \forall x \in \Omega, \tag{6.3}
$$

而 (6.3) 本身是泛函 $I(u) = \int\_{\Omega} (\sqrt{1 + |\nabla u(x)|^{2}} + nH(x)u(x))\, dx$ 的 E-L 方程——面积项给出左端的散度，线性项 $nH(x)u(x)$ 给出右端 $nH(x)$。比较 (6.2) 与 (6.3)：平均曲率为零的曲面就是极小曲面。

当 $n = 2$ 时，(6.3) 展开为

$$
(1 + u\_{y}^{2})u\_{xx} - 2u\_{x}u\_{y}u\_{xy} + (1 + u\_{x}^{2})u\_{yy} = 2H(x)(1 + u\_{x}^{2} + u\_{y}^{2})^{3/2}. \tag{6.4}
$$

原书接着用分离变量求 (6.3) 在 $H = 0$ 时的一个特殊解，值得完整验算。设 $u(x, y) = f(x) + g(y)$，代入 (6.3) 得 $(1 + g'(y)^{2})f''(x) + (1 + f'(x)^{2})g''(y) = 0$，移项分离变量：

$$
\frac{f''(x)}{1 + f'(x)^{2}} = c = -\frac{g''(y)}{1 + g'(y)^{2}}.
$$

左端只依赖 $x$，右端只依赖 $y$，故两者同为常数 $c$。解 $\frac{f''}{1 + (f')^{2}} = c$：令 $w = f'$，则 $\frac{dw}{1 + w^{2}} = c\, dx$，积分得 $\arctan f'(x) = cx$（积分常数可吸收进坐标平移），于是 $f'(x) = \tan cx$，再积分得 $f(x) = -\frac{1}{c}\ln|\cos cx|$。同理 $g(y) = \frac{1}{c}\ln|\cos cy|$。合起来

$$
u(x, y) = \frac{1}{c}\ln\left|\frac{\cos cy}{\cos cx}\right|.
$$

这个解对应的极小曲面称为 **Scherk 曲面**——一个由初等函数写出的、定义在棋盘形区域上的经典极小曲面 [1，§6.1，例 6.3]。分离变量法在这里能走通，是因为方程 (6.4) 的左端在 $u = f(x) + g(y)$ 的假设下恰好分裂成 $x$ 部分加 $y$ 部分；这种幸运在一般极小曲面方程中并不常见，Scherk 解因而显得珍贵。

### 3.4 例 6.4：Maxwell 方程组与规范变换

时空中一点的坐标是 $(x^{0}, x^{1}, x^{2}, x^{3}) \in \mathbb{R}^{1} \times \mathbb{R}^{3}$，$x^{0} = ct$。电荷分布 $\rho$ 与电流场 $j$、电场 $E = (E\_{1}, E\_{2}, E\_{3})$、磁场 $B = (B\_{1}, B\_{2}, B\_{3})$ 都是时空的函数。Maxwell 方程组写作

$$
-\frac{1}{c}\frac{\partial B}{\partial t} = \nabla \times E, \qquad \nabla \cdot B = 0,
$$

$$
\nabla \times B = \frac{1}{c}\frac{\partial E}{\partial t} + \frac{4\pi}{c}j, \qquad \nabla \cdot E = 4\pi\rho.
$$

[1，§6.1，例 6.4]。由 $\nabla \cdot B = 0$，存在磁势 $A = (A\_{1}, A\_{2}, A\_{3})$ 使 $\nabla \times A = B$；再由 Faraday 定律，$\nabla \times (E + \frac{\partial A}{\partial x^{0}}) = \nabla \times E + \frac{1}{c}\frac{\partial B}{\partial t} = 0$，故存在电势 $A\_{0}$ 使 $E + \frac{\partial A}{\partial x^{0}} = \nabla A\_{0}$。合称电磁势 $A = (A\_{0}, A\_{1}, A\_{2}, A\_{3})$，场强张量 $F\_{ij} = \frac{\partial A\_{j}}{\partial x^{i}} - \frac{\partial A\_{i}}{\partial x^{j}}$ 排成矩阵

$(F\_{ij})$ 排成 $4 \times 4$ 反对称矩阵：对角线全为 $0$，第一行第一列之后依次为 $-E\_{1}$、$-E\_{2}$、$-E\_{3}$，其余位置由 $F\_{ij} = -F\_{ji}$ 与 $F\_{12} = B\_{3}$、$F\_{13} = -B\_{2}$、$F\_{23} = B\_{1}$ 定出（原书此处为单个矩阵公式，blog 排版规范下改写为文字叙述）。

定义 Lagrange 函数 $L = -\frac{1}{c}(\frac{1}{c}\sum\_{i=0}^{3} j\_{i} A\_{i} + \frac{1}{16\pi}\sum\_{i,k=0}^{3} F\_{ik}^{2})$，其中 $J = (j\_{0}, j\_{1}, j\_{2}, j\_{3})$，$j\_{0} = c\rho$。作用量 $I(A) = \int\_{\mathbb{R}^{1} \times \mathbb{R}^{3}} L\, d^{4}x$ 的 E-L 方程是 $\frac{\partial L}{\partial A\_{i}} - \sum\_{j=0}^{3} \frac{\partial}{\partial x^{j}}(\frac{\partial L}{\partial p\_{i}^{j}}) = 0$，其中 $p\_{i}^{j} = \frac{\partial A\_{i}}{\partial x^{j}}$。直接计算 $\frac{\partial L}{\partial A\_{i}} = -\frac{1}{c^{2}}j\_{i}$，$\frac{\partial L}{\partial p\_{i}^{j}} = \frac{1}{4c\pi}F\_{ij}$，代入得

$$
\sum\_{j=0}^{3} \frac{\partial F\_{ij}}{\partial x^{j}} = -\frac{4\pi}{c}j\_{i}, \qquad i = 0, 1, 2, 3.
$$

这正是 Maxwell 方程组中的 Ampere 定律（$i = 1, 2, 3$）与电荷的 Gauss 定律（$i = 0$）；而 Faraday 定律与磁场的 Gauss 定律在引入势 $A$ 时已经用掉——它们是 $F\_{ij}$ 由势定义的恒等式，不是变分给出的动力学方程 [1，§6.1，例 6.4]。

**注 6.2（规范变换）** 电磁势不是由 $E, H$ 唯一确定的：对任意 $f \in C^{1}$，令 $A'\_{j}(x) = A\_{j}(x) + \frac{\partial f}{\partial x\_{j}}$（$j = 0, 1, 2, 3$）取代原来的 $(A\_{j})$，对应的 $E, H$ 不变——因为 $F\_{ij}$ 只含 $A$ 的反对称导数组合，梯度项 $\partial\_{j}\partial\_{i} f - \partial\_{i}\partial\_{j} f$ 恒为零。上述变换称为**规范变换**。添加 Lorentz 条件 $-\frac{\partial A\_{0}}{\partial x\_{0}} + \sum\_{j=1}^{3} \frac{\partial A\_{j}}{\partial x\_{j}} = 0$ 可以消除这种不唯一性 [1，§6.1，注 6.2]。规范自由度是场论变分问题的典型现象：作用量在无穷维规范群的轨道上恒定，E-L 方程因而不可能有唯一解，必须先固定规范。

## 四、边值条件：Dirichlet 与 Neumann

和单重积分一样，E-L 微分方程本身不管边界：边界条件由泛函定义域中函数在边值上的要求决定 [1，§6.2]。两种基本情形：

**Dirichlet（固定边值）。** 定义域 $M = \lbrace u \in C^{1}(\bar\Omega, \mathbb{R}^{N}) \mid u|\_{\partial\Omega} = \Phi \rbrace$。极值函数 $u^{\ast}$ 除满足 $E\_{L}(u) = 0$ 外，还须满足 Dirichlet 边值条件 $u|\_{\partial\Omega} = \Phi$。这是 §6.1 开头设定的情形。

**Neumann（自由边值）。** 把定义域换成 $M = C^{1}(\bar\Omega, \mathbb{R}^{N})$，即在 $\partial\Omega$ 上对函数不加任何限制。$C^{2}$ 极值函数 $u^{\ast}$ 仍满足同样的 E-L 微分方程 $E\_{L}(u^{\ast}) = 0$（证明中试验函数仍可取紧支的），但分部积分多出一项边界积分。事实上，对一般的 $\varphi$，

$$
\delta I(u^{\ast}, \varphi) = \int\_{\Omega} E\_{L}(u^{\ast}) \cdot \varphi\, dx + \int\_{\partial\Omega} \sum\_{\alpha=1}^{n} \sum\_{i=1}^{N} \nu\_{\alpha}(x)L\_{p\_{\alpha}^{i}}(x, u^{\ast}(x), \nabla u^{\ast}(x))\varphi^{i}(x)\, dH^{n-1}(x),
$$

其中 $dH^{n-1}(x)$ 是 $\partial\Omega$ 的面积元，$\nu(x) = (\nu\_{1}(x), \cdots, \nu\_{n}(x))$ 是 $\partial\Omega$ 的单位外法向量。$E\_{L}(u^{\ast}) = 0$ 使第一项消失；$\delta I = 0$ 对一切 $\varphi$ 成立迫使边界被积函数为零，得到 **Neumann 边值条件**

$$
\sum\_{\alpha=1}^{n} \nu\_{\alpha} L\_{p\_{\alpha}^{i}}(x, u^{\ast}(x), \nabla u^{\ast}(x))|\_{\partial\Omega} = 0, \qquad i = 1, 2, \cdots, N. \tag{6.5}
$$

[1，§6.2，式 (6.5)]。按：原书 §6.2 的分部积分公式中右端第一项印作 $\int\_{\Omega} E\_{L}(u^{\ast})\dot\varphi$，疑为内积 $\int\_{\Omega} E\_{L}(u^{\ast}) \cdot \varphi\, dx$ 之误植；上式为按分部积分核算的写法。

> **补充讲解：两类条件的力学含义。** (6.5) 的左端是"边界上的法向通量"：$\sum\_{\alpha} \nu\_{\alpha} L\_{p\_{\alpha}^{i}}$ 是 $L$ 关于梯度的导数沿外法向的分量。对 Dirichlet 积分，$L\_{p} = \nabla u$，Neumann 条件就是 $\partial\_{\nu} u = 0$（法向导数为零，边界绝热）；对极小曲面面积泛函，它是 $\frac{\partial\_{\nu} u}{\sqrt{1 + |\nabla u|^{2}}} = 0$，同样归结为 $\partial\_{\nu} u = 0$。Dirichlet 条件钉住边界值，Neumann 条件钉住边界通量——变分原理里，边界条件不是外加的，是"试验函数在边界上是否自由"的直接后果：一旦允许 $\varphi$ 在边界上非零，分部积分的边界项就必须自行消失。

## 五、二阶变分与 Legendre-Hadamard 条件

### 5.1 二阶变分与三个系数矩阵

设 $u\_{0}$ 是 E-L 方程的一个解。沿用 $g(s) = I(u\_{0} + s\varphi)$，二阶变分是

$$
\delta^{2} I(u\_{0}, \varphi) = \ddot{g}(0) = \left.\frac{d^{2}}{ds^{2}} I(u\_{0} + s\varphi)\right|\_{s=0}.
$$

逐项求导（$L \in C^{2}$，$\tau = (x, u\_{0}(x), \nabla u\_{0}(x))$）：

$$
\delta^{2} I(u\_{0}, \varphi) = \sum\_{i,j} \int\_{\Omega} \left[ L\_{u^{i}u^{j}}(\tau)\varphi^{i}(x)\varphi^{j}(x) + 2\sum\_{\alpha=1}^{n} L\_{u^{i}p\_{\alpha}^{j}}(\tau)\varphi^{i}(x)\partial\_{\alpha}\varphi^{j}(x) \right] dx
$$

$$
+ \sum\_{i,j} \int\_{\Omega} \left[ \sum\_{\alpha,\beta=1}^{n} L\_{p\_{\alpha}^{i}p\_{\beta}^{j}}(\tau)\partial\_{\alpha}\varphi^{i}(x)\partial\_{\beta}\varphi^{j}(x) \right] dx.
$$

[1，§6.3]。引入三个系数矩阵

$$
A = (L\_{p\_{\alpha}^{j}p\_{\beta}^{k}}(x, u, p)), \qquad B = (L\_{p\_{\beta}^{j}u^{k}}(x, u, p)), \qquad C = (L\_{u^{j}u^{k}}(x, u, p)),
$$

在 $\tau$ 处取值记为 $A\_{u\_{0}} = (a\_{\alpha\beta}^{jk})$、$B\_{u\_{0}} = (b\_{\beta}^{jk})$、$C\_{u\_{0}} = (c^{jk})$，则二阶变分写成二次型

$$
Q\_{u\_{0}}(\varphi) = \delta^{2} I(u\_{0}, \varphi) = \int\_{\Omega} \left[ A\_{u\_{0}}(\nabla\varphi, \nabla\varphi) + 2B\_{u\_{0}}(\nabla\varphi, \varphi) + C\_{u\_{0}}(\varphi, \varphi) \right] dx.
$$

（按：原书此处把 $\delta^{2}I$ 的第一个变元印作 $u$，疑为 $u\_{0}$ 之误。）与第三讲的一维二阶变分对照：$A$ 是 $L$ 关于梯度变量的 Hessian（最高阶项的系数），$B$ 是混合项，$C$ 是零阶项；$Q\_{u\_{0}}$ 是 $\varphi$ 的二次泛函，极小性的二阶必要条件就是它非负：

$$
Q\_{u\_{0}}(\varphi) \geqslant 0, \qquad \forall \varphi \in C\_{0}^{1}(\Omega, \mathbb{R}^{N}), \tag{6.6}
$$

其中 $C\_{0}^{1}(\Omega, \mathbb{R}^{N})$ 是 $C\_{0}^{\infty}(\Omega, \mathbb{R}^{N})$ 在 $C^{1}(\bar\Omega, \mathbb{R}^{N})$ 中的闭包。反过来，若 $u\_{0} \in C^{1}(\bar\Omega, \mathbb{R}^{N})$ 满足 E-L 方程，且存在 $\lambda > 0$ 使

$$
Q\_{u\_{0}}(\varphi) \geqslant \lambda \int\_{\Omega} \left[ |\nabla\varphi|^{2} + |\varphi|^{2} \right] dx, \qquad \forall \varphi \in C\_{0}^{1}(\Omega, \mathbb{R}^{N}), \tag{6.7}
$$

则 $u\_{0}$ 是 $I$ 的一个**严格弱极小点**，证明与 $n = 1$ 的情形一样（见定理 3.1）[1，§6.3，式 (6.6)、(6.7)]。

### 5.2 尺度变换：把最高阶项孤立出来

Legendre-Hadamard 条件的推导是本讲最精彩的一段论证，核心是**尺度变换**：取 $x\_{0} \in \Omega$，$v \in C\_{0}^{\infty}(B\_{1}(\theta), \mathbb{R}^{N})$，当 $\mu$ 充分小时令 $\varphi(x) = \mu v((x - x\_{0})/\mu)$。这个试验函数把 $v$ 的图像压缩到 $x\_{0}$ 附近半径 $\mu$ 的小球内、振幅也压到 $\mu$ 量级，于是 $\nabla\varphi(x) = (\nabla v)((x - x\_{0})/\mu)$ 保持 $O(1)$，而 $\varphi$ 本身是 $O(\mu)$。代入 (6.6)，换元 $y = (x - x\_{0})/\mu$：

$$
Q\_{u\_{0}}(\varphi) = \mu^{n} \int\_{B\_{1}(\theta)} \left[ A\_{u\_{0}}(x\_{0} + \mu y)\nabla v(y)\nabla v(y) + 2\mu B\_{u\_{0}}(x\_{0} + \mu y)v\nabla v(y) + \mu^{2} C\_{u\_{0}}(x\_{0} + \mu y)v(y)v(y) \right] dy \geqslant 0.
$$

三项的 $\mu$ 幂次分别是 $\mu^{n}$、$\mu^{n+1}$、$\mu^{n+2}$：$A$ 项主导，$B$、$C$ 项是高阶小量。令 $\mu \to 0$，系数冻结在 $x\_{0}$，得到

$$
\sum\_{j,k=1}^{N} \sum\_{\alpha,\beta=1}^{n} a\_{\alpha\beta}^{jk}(x\_{0}) \int\_{B\_{1}(\theta)} \partial\_{\alpha} v^{j}(y)\partial\_{\beta} v^{k}(y)\, dy \geqslant 0.
$$

这一步的含义是：**弱极小性在无穷小尺度上只约束最高阶系数 $A$**，低阶项 $B$、$C$ 在 $\mu \to 0$ 的极限中被洗掉。第三讲一维情形的 Legendre 条件 $L\_{pp} \geqslant 0$ 正是同一论证的 $n = 1$ 版本。

### 5.3 高频振荡：从积分不等式到逐点代数条件

上式还是积分不等式。第二步取高频振荡试验函数把它变成逐点条件：取 $\rho \in C\_{0}^{\infty}(B\_{1}(\theta), \mathbb{R}^{1})$，$\int\_{B\_{1}(\theta)} \rho^{2}(y)\, dy = 1$，对任意 $\xi \in \mathbb{R}^{N}$、$\eta \in \mathbb{R}^{n}$，分别令 $v(y) = \xi\cos(t\eta \cdot y)\rho(y)$ 与 $v(y) = \xi\sin(t\eta \cdot y)\rho(y)$，代入上式后相加，再令 $t \to \infty$。$\cos$ 与 $\sin$ 的平方和为 $1$，交叉的振荡项在 $t \to \infty$ 时平均掉（Riemann-Lebesgue 型抵消），剩下

$$
\sum\_{j,k=1}^{N} \sum\_{\alpha,\beta=1}^{n} a\_{\alpha\beta}^{jk}(x\_{0})\xi^{j}\xi^{k}\eta\_{\alpha}\eta\_{\beta} + O(t^{-1}) \geqslant 0,
$$

令 $t \to \infty$ 即得**Legendre-Hadamard 条件**

$$
\boxed{\sum\_{j,k=1}^{N} \sum\_{\alpha,\beta=1}^{n} L\_{p\_{\alpha}^{j}p\_{\beta}^{k}}(x, u\_{0}(x), \nabla u\_{0}(x))\xi^{j}\xi^{k}\eta\_{\alpha}\eta\_{\beta} \geqslant 0, \quad \forall (x, \xi, \eta) \in \Omega \times \mathbb{R}^{N} \times \mathbb{R}^{n}.} \tag{6.8}
$$

[1，§6.3，式 (6.8)]。用秩 $1$ 矩阵记号 $\pi = (\pi\_{\alpha}^{i}) = (\xi^{i}\eta\_{\alpha})$，(6.8) 等价地写作 $\sum\_{j,k} \sum\_{\alpha,\beta} L\_{p\_{\alpha}^{j}p\_{\beta}^{k}}\pi\_{\alpha}^{j}\pi\_{\beta}^{k} \geqslant 0$ 对一切 $\pi$（$\mathrm{rank}(\pi) = 1$）成立。**严格 Legendre-Hadamard 条件**是存在 $\lambda > 0$ 使左端 $\geqslant \lambda|\xi|^{2}|\eta|^{2}$，即

$$
\sum\_{j,k=1}^{N} \sum\_{\alpha,\beta=1}^{n} L\_{p\_{\alpha}^{j}p\_{\beta}^{k}}(x, u\_{0}(x), \nabla u\_{0}(x))\xi^{j}\xi^{k}\eta\_{\alpha}\eta\_{\beta} \geqslant \lambda|\xi|^{2}|\eta|^{2}, \qquad \forall x \in \Omega, \; \forall \xi \in \mathbb{R}^{N}, \; \forall \eta \in \mathbb{R}^{n}, \tag{6.9}
$$

等价地 $\sum\_{j,k} \sum\_{\alpha,\beta} L\_{p\_{\alpha}^{j}p\_{\beta}^{k}}\pi\_{\alpha}^{j}\pi\_{\beta}^{k} \geqslant \lambda\|\pi\|^{2}$，其中 $\|\pi\| = (\sum\_{\alpha=1}^{n} \sum\_{j=1}^{N} (\pi\_{\alpha}^{j})^{2})^{1/2}$ [1，§6.3，式 (6.9)]。

> **补充讲解：为什么只是秩 1 矩阵。** 试验函数 $v(y) = \xi\cos(t\eta \cdot y)\rho(y)$ 的梯度在高频极限下近似 $\nabla v \approx -t\xi\eta^{T}\sin(t\eta \cdot y)\rho$，即梯度矩阵近似秩 $1$ 矩阵 $\xi\eta^{T}$（列向量 $\xi$ 乘行向量 $\eta^{T}$）。所以高频振荡只能探测 $A$ 在秩 $1$ 方向上的二次型，不能探测所有矩阵方向。这正是多重积分与单重积分的本质差别：$n = 1$ 时梯度是一维的，"秩 1"没有限制，Legendre 条件 $L\_{pp} > 0$ 就是 $A$ 的正定性；$n > 1$、$N > 1$ 时，Legendre-Hadamard 条件只要求 $A$ 在秩 $1$ 矩阵上正定，比全空间正定弱得多。更强的条件是**一致强椭圆条件**：$\sum\_{j,k} \sum\_{\alpha,\beta} L\_{p\_{\alpha}^{j}p\_{\beta}^{k}}\pi\_{\alpha}^{j}\pi\_{\beta}^{k} \geqslant \lambda\|\pi\|^{2}$ 对一切 $\pi \in \mathbb{R}^{n \times N}$（不限秩）成立。当 $N = 1$ 或 $n = 1$ 时两者没有区别 [1，§6.3]。

**定理 6.2** 设 $L \in C^{2}$，$u\_{0} \in M$ 是 $I$ 的一个弱极小点，则 (6.8) 成立。反之，设 $u\_{0} \in M$ 满足 E-L 方程，且存在 $\lambda > 0$ 使

$$
\delta^{2} I(u\_{0}, \varphi) \geqslant \lambda \int\_{\Omega} \lbrace |\varphi(x)|^{2} + |\nabla\varphi(x)|^{2} \rbrace dx, \qquad \forall \varphi \in C\_{0}^{1}(\Omega, \mathbb{R}^{N}), \tag{6.10}
$$

则 $u\_{0}$ 是 $I$ 的一个严格弱极小点 [1，§6.3，定理 6.2，式 (6.10)]。同理，(6.10) 蕴含严格 Legendre-Hadamard 条件 (6.9)。但** (6.9) 并不是 $u\_{0}$ 成为弱极小点的充分条件**——这是本节最重要的一句警告。一维时严格 Legendre 条件加上 Jacobi 条件就够了（定理 3.1），多维时秩 $1$ 凸性（Legendre-Hadamard）与真正的极小性之间还隔着拟凸性（quasiconvexity）等更精细的概念，本书到此为止，点到即止。

## 六、Jacobi 场、Gårding 不等式与第一特征值

### 6.1 Jacobi 算子：二阶变分的线性化

设 $L \in C^{3}$，$u\_{0}$ 是弱极小点，则 $\delta^{2} I(u\_{0}, \varphi) \geqslant 0$，即 $Q\_{u\_{0}}(\varphi) \geqslant 0$。泛函 $Q\_{u\_{0}}$ 本身的 E-L 方程是一个齐次二阶偏微分方程组：

$$
\sum\_{k=1}^{N} \left[ \sum\_{\alpha=1}^{n} \partial\_{\alpha}\left(\sum\_{\beta=1}^{n} a\_{\alpha\beta}^{jk}\partial\_{\beta}\varphi^{k} + b\_{\alpha}^{jk}\varphi^{k}\right) - \left(\sum\_{\beta=1}^{n} b\_{\beta}^{jk}\partial\_{\beta}\varphi^{k} + c^{jk}\varphi^{k}\right) \right] = 0,
$$

$$
j = 1, 2, \cdots, N.
$$

[1，§6.4]。和 $n = 1$ 的情形一样，这个方程称为 **Jacobi 方程**，映射 $J\_{u\_{0}}: \varphi \mapsto (\psi^{1}, \cdots, \psi^{N})$（其中 $\psi^{j}$ 为上式左端）称为沿 $u\_{0}$ 的 **Jacobi 算子**，Jacobi 方程的任一 $C^{2}$ 解称为沿 $u\_{0}$ 的 **Jacobi 场**。与第三讲对照：一维时 Jacobi 方程是二阶线性 ODE，Jacobi 场是 E-L 方程解族的变分方向；多维时 Jacobi 方程是二阶线性椭圆方程组（主部系数正是 $A\_{u\_{0}}$），Jacobi 场是极值曲面族的变分方向。§6.3 的警告在这里有了具体的形态：$Q\_{u\_{0}} \geqslant 0$ 等价于 Jacobi 算子没有负特征值，而 Legendre-Hadamard 条件只是它的主部在秩 $1$ 方向上的正定性。

### 6.2 引理 6.2：Gårding 不等式

**引理 6.2（Gårding 不等式）** 设 $(a\_{\alpha\beta}^{jk}(x))$ 是 $\bar\Omega \subset \mathbb{R}^{n}$ 上的一致连续函数，又设存在 $\sigma > 0$ 使得

$$
\sum\_{\alpha,\beta=1}^{n} \sum\_{j,k=1}^{N} a\_{\alpha\beta}^{jk}(x)\xi^{j}\xi^{k}\eta\_{\alpha}\eta\_{\beta} \geqslant \sigma|\xi|^{2}|\eta|^{2}, \qquad \forall x \in \Omega,
$$

则存在 $\alpha > 0$ 及 $C\_{0} > 0$ 使得

$$
\int\_{\Omega} \sum\_{\alpha,\beta=1}^{n} \sum\_{j,k=1}^{N} a\_{\alpha\beta}^{jk}(x)\partial\_{\alpha}\varphi^{j}\partial\_{\beta}\varphi^{k}\, dx \geqslant \alpha \int\_{\Omega} |\nabla\varphi(x)|^{2}\, dx - C\_{0} \int\_{\Omega} |\varphi(x)|^{2}\, dx,
$$

$$
\forall \varphi \in C\_{0}^{1}(\Omega, \mathbb{R}^{N}).
$$

[1，§6.4，引理 6.2]。这个不等式说：严格 Legendre-Hadamard 条件蕴含二次型 $\int A(\nabla\varphi, \nabla\varphi)$ 控制 $\|\nabla\varphi\|\_{L^{2}}^{2}$，代价是减去一个低阶项 $C\_{0}\|\varphi\|\_{L^{2}}^{2}$。它是椭圆正则性理论的起点：没有它，连"弱解的存在性"都无从谈起。

证明分三步，思路比细节更值得记住。第一步，$N = 1$ 时结论显然且 $C\_{0} = 0$：假设逐点给出 $\sum\_{\alpha,\beta} a\_{\alpha\beta}\partial\_{\alpha}\varphi\partial\_{\beta}\varphi \geqslant \sigma|\nabla\varphi|^{2}$，积分即得。第二步，$N > 1$ 且系数为常数时用 Fourier 变换：把 $\varphi$ 在 $\Omega$ 外延拓为零，$\hat\varphi(\xi) = \int\_{\mathbb{R}^{n}} \varphi(x)\exp(-2\pi i\langle\xi, x\rangle\_{\mathbb{R}^{n}})\, dx$，则 $2\pi i\xi\_{\alpha}\hat\varphi(\xi)$ 是 $\partial\_{\alpha}\varphi$ 的 Fourier 变换；由 Parseval 等式，

$$
\sum\_{j,k=1}^{N} \sum\_{\alpha,\beta=1}^{n} \int\_{\mathbb{R}^{n}} a\_{\alpha\beta}^{jk}\partial\_{\alpha}\varphi^{j}(x)\partial\_{\beta}\varphi^{k}(x)\, dx = 4\pi^{2} \sum\_{j,k=1}^{N} \sum\_{\alpha,\beta=1}^{n} \int\_{\mathbb{R}^{n}} a\_{\alpha\beta}^{jk}\xi\_{\alpha}\xi\_{\beta}\hat\varphi^{j}(\xi)\overline{\hat\varphi^{k}(\xi)}\, d\xi,
$$

再用严格 Legendre-Hadamard 条件逐点估计被积函数，得到下界 $4\pi^{2}\sigma \int\_{\mathbb{R}^{n}} |\xi|^{2}|\hat\varphi(\xi)|^{2}\, d\xi = \sigma \int\_{\Omega} |\nabla\varphi(x)|^{2}\, dx$。按：原书 Parseval 等式右端第二因子印作 $\hat\varphi^{k}(\xi)$，未加共轭横线，疑为 $\overline{\hat\varphi^{k}(\xi)}$ 之误；上式为按 Parseval 等式核算的写法。第三步，变系数情形用单位分解把系数在每个小邻域内冻结为常数，余项用 Schwarz 不等式并入右端第二个积分；原书因"写起来比较繁琐又离本课程的主题较远"而略去，感兴趣的读者可参看 K. Yosida, 《Functional Analysis》, pp. 175–177 [1，§6.4，引理 6.2 的证明]。

> **补充讲解：Fourier 证明的妙处。** 第二步把微分变成乘法：$\partial\_{\alpha}$ 在 Fourier 一侧是乘 $2\pi i\xi\_{\alpha}$，于是二次型 $\int A(\nabla\varphi, \nabla\varphi)$ 在 Fourier 一侧变成 $\int a\_{\alpha\beta}^{jk}\xi\_{\alpha}\xi\_{\beta}\hat\varphi^{j}\overline{\hat\varphi^{k}}$，严格 Legendre-Hadamard 条件恰好是"对每个频率 $\xi$，矩阵 $a\_{\alpha\beta}^{jk}\xi\_{\alpha}\xi\_{\beta}$ 在 $\xi$ 方向上正定"的逐点估计。微分算子的椭圆性，在 Fourier 一侧就是符号（symbol）的正定性——这是伪微分算子理论的出发点。

### 6.3 引理 6.3 与第一特征值

**引理 6.3** 设 $L \in C^{2}$ 满足严格 Legendre-Hadamard 条件，又设存在 $\mu > 0$ 使 $Q\_{u\_{0}}(\varphi) \geqslant \mu \int\_{\Omega} |\varphi|^{2}\, dx$ 对一切 $\varphi \in C\_{0}^{1}(\Omega, \mathbb{R}^{N})$ 成立，则存在 $\lambda > 0$ 使 $Q\_{u\_{0}}(\varphi) \geqslant \lambda \int\_{\Omega} (|\nabla\varphi|^{2} + |\varphi|^{2})\, dx$，从而 $u\_{0}$ 是 $I$ 的一个严格弱极小点 [1，§6.4，引理 6.3]。证明的骨架是"吸收法"：Gårding 不等式给出 $\int\_{\Omega} A\_{u\_{0}}(\nabla\varphi \cdot \nabla\varphi)\, dx \geqslant \int\_{\Omega} [\alpha|\nabla\varphi|^{2} - C\_{0}|\varphi|^{2}]\, dx$；而 $Q\_{u\_{0}}$ 与 $\int A\_{u\_{0}}(\nabla\varphi \cdot \nabla\varphi)$ 只差含 $B\_{u\_{0}}$、$C\_{u\_{0}}$ 的低阶项，用 Cauchy-Schwarz 与 Young 不等式把交叉项 $\|\nabla\varphi\|\_{L^{2}}\|\varphi\|\_{L^{2}}$ 的一半吸收进左端，另一半连同 $C\_{0}$ 项并入 $\|\varphi\|\_{L^{2}}^{2}$；最后用假设 $Q\_{u\_{0}} \geqslant \mu\|\varphi\|\_{L^{2}}^{2}$ 把 $\|\varphi\|\_{L^{2}}^{2}$ 也换成 $Q\_{u\_{0}}$ 的倍数，得到 $\|\nabla\varphi\|\_{L^{2}}^{2} \leqslant \frac{2}{\alpha}(1 + C\_{2}\mu^{-1})Q\_{u\_{0}}(\varphi)$。两式联合即得 (6.10) 型的强制性估计。按：原书证明末段一处积分印作 $\int\_{\Omega} |\nabla\varphi|^{2} dt$，$dt$ 疑为 $dx$ 之误。

再从"特征值"的角度给出严格弱极小点的一个判断。设 $u\_{0} \in C^{1}(\bar\Omega, \mathbb{R}^{N})$ 是 $I$ 的 E-L 方程的解，把

$$
\boxed{\lambda\_{1} = \inf\left\lbrace Q\_{u\_{0}}(\varphi) \mid \varphi \in C\_{0}^{1}(\Omega, \mathbb{R}^{N}), \int\_{\Omega} |\varphi(x)|^{2}\, dx = 1 \right\rbrace}
$$

称为 **Jacobi 算子的第一特征值**（详见第十二讲）[1，§6.4]。这是 Rayleigh 商的变分：$Q\_{u\_{0}}(\varphi)/\|\varphi\|\_{L^{2}}^{2}$ 的下确界，第一特征函数（若存在）就是使二阶变分最小的方向。

**定理 6.3** 设 $L \in C^{2}$ 满足严格 Legendre-Hadamard 条件，又设 $u\_{0} \in M$ 是 $I$ 的一个弱极小点，则 $\lambda\_{1} \geqslant 0$。如果 $\lambda\_{1} > 0$，那么 $u\_{0}$ 是 $I$ 的一个严格弱极小点 [1，§6.4，定理 6.3]。证明只有两步：若 $\lambda\_{1} < 0$，则存在 $\varphi\_{0} \ne \theta$ 使 $Q\_{u\_{0}}(\varphi\_{0}) < \frac{\lambda\_{1}}{2}\int\_{\Omega} |\varphi\_{0}(x)|^{2}\, dx < 0$，与 (6.6) 矛盾；若 $\lambda\_{1} > 0$，则 $Q\_{u\_{0}}(\varphi) \geqslant \frac{\lambda\_{1}}{2}\int\_{\Omega} |\varphi(x)|^{2}\, dx$，由引理 6.3 直接推出 $u\_{0}$ 是严格极小点。按：原书证明末句印作"$u$ 是严格极小点"，疑为 $u\_{0}$ 之误。$\lambda\_{1}$ 的符号于是成为弱极小性的谱判据：$\lambda\_{1} < 0$ 意味着沿某个方向二阶变分为负，$u\_{0}$ 不可能是极小点；$\lambda\_{1} > 0$ 则与强制性估计合流，给出严格弱极小。这与第三讲"共轭点出现则极小性丧失"的思想一脉相承，只是共轭点的离散判定换成了特征值的连续谱语言。

### 6.4 强极小：Weierstrass 过度函数

**注 6.3（强极小）** 对于多重积分的变分问题也可以定义 Weierstrass 过度函数 $\mathfrak{E}\_{L} \in C^{1}(\Omega \times \mathbb{R}^{N} \times \mathbb{R}^{nN} \times \mathbb{R}^{nN}, \mathbb{R}^{1})$ 来描写强极小的必要条件：

$$
\mathfrak{E}\_{L}(x, u, p, q) = L(x, u, q) - L(x, u, p) - \sum\_{\alpha=1}^{n} \sum\_{i=1}^{N} (q\_{\alpha}^{i} - p\_{\alpha}^{i})L\_{p\_{\alpha}^{i}}(x, u, p).
$$

[1，§6.4，注 6.3]。过度函数度量 $L$ 在 $q$ 处的值超出其在 $p$ 处的切平面近似的部分：$L$ 关于 $p$ 凸时它恒非负，恰好是 Young 不等式的差额。于是有**定理 6.3**：设 $u\_{0} \in C^{1}(\bar\Omega, \mathbb{R}^{N})$ 是 $I$ 的一个强极小点，则

$$
\mathfrak{E}\_{L}(x, u\_{0}(x), \nabla u\_{0}(x), \nabla u\_{0}(x) + \pi) \geqslant 0, \qquad \forall x \in \Omega, \quad \forall \pi = (\pi\_{\alpha}^{i}), \quad \mathrm{rank}(\pi) = 1.
$$

[1，§6.4，定理 6.3]。按：原书此处定理编号与上一条定理重复，均作"定理 6.3"；上式第四变元原书印作 $\nabla u(x) + \pi$，疑为 $\nabla u\_{0}(x) + \pi$ 之误，上式为按定义核算的写法。证明的思想与一元情形类似，但麻烦得多，本书从略。当 $n > 1$ 但 $N = 1$ 时，也有类似的强极小的充分条件（Lichtenstein 定理），参看 [GH] p. 390。注意秩 $1$ 再次出现：强极小的必要条件也只在秩 $1$ 方向上要求过度函数非负——一元情形的 Weierstrass 条件是它的特例（$n = 1$ 时一切矩阵都是秩 $1$ 的）。

## 七、两本书中的对应物

### 7.1 Øksendal：生成元、Dirichlet 问题与椭圆性

本讲的 E-L 算子是二阶偏微分算子，Øksendal 第 7 章与第 9 章里有它的概率孪生兄弟。Itô 扩散 $X\_{t}$ 的（无穷小）**生成元** $A$ 由 $Af(x) = \lim\_{t \downarrow 0} \frac{E^{x}[f(X\_{t})] - f(x)}{t}$ 定义，Itô 公式给出显式

$$
Af(x) = \sum\_{i=1}^{n} b\_{i}(x)\frac{\partial f}{\partial x\_{i}} + \frac{1}{2}\sum\_{i,j=1}^{n} (\sigma\sigma^{T})\_{ij}(x)\frac{\partial^{2} f}{\partial x\_{i}\partial x\_{j}},
$$

[2，§7.3]。这是一个二阶线性偏微分算子：一阶项系数是漂移 $b$，二阶项系数矩阵是 $\frac{1}{2}\sigma\sigma^{T}$，半正定。把它与本讲的 Jacobi 算子主部 $\sum\_{\alpha,\beta} a\_{\alpha\beta}^{jk}\partial\_{\alpha}\partial\_{\beta}$ 对照：两者都是"一阶漂移（或低阶项）加二阶主部"的结构，而主部系数的正定性决定算子的椭圆性——Øksendal 在 §9.1 把算子 $L = \sum\_{i} b\_{i}(x)\frac{\partial}{\partial x\_{i}} + \sum\_{i,j} a\_{ij}(x)\frac{\partial^{2}}{\partial x\_{i}\partial x\_{j}}$ 称为半椭圆（相应地，椭圆），当且仅当对称矩阵 $a(x) = [a\_{ij}(x)]$ 的特征值全部非负（相应地，全部为正）[2，§9.1，式 (9.1.1)]。这正是 Legendre-Hadamard 条件在系数矩阵语言下的表述：$a(x)$ 的特征值全部为正，就是 §6.3 的一致强椭圆条件在标量情形的形态。

第 9 章 §9.2 的 **Dirichlet 问题**则是例 6.1 的随机版本。求 $u \in C^{2}(D)$ 使 $Lu = 0$ 于 $D$ 内、$u = \varphi$ 于 $\partial D$ 上 [2，§9.2，式 (9.2.1)、(9.2.2)]。Øksendal 的解法是概率的：令 $\tau\_{D}$ 为扩散首次离出 $D$ 的时刻，则 $u(x) = E^{x}[\varphi(X\_{\tau\_{D}})]$ 给出随机 Dirichlet 问题的解（定理 9.2.5）[2，§9.2，定理 9.2.5]。当 $L = \frac{1}{2}\Delta$（Brownian 运动的生成元）时，这就是例 6.1 的 Laplace 方程：调和函数既是 Dirichlet 积分的极小点，又是边界值的"期望"——变分刻画与概率刻画在同一个 $u$ 上会合。更进一步，定理 9.2.14 指出：若 $L$ 在 $D$ 上一致椭圆，则随机解同时是经典 Dirichlet 问题的解 [2，§9.2，定理 9.2.14]。本讲的严格 Legendre-Hadamard 条件与一致强椭圆条件，在随机一侧的回响正是"一致椭圆"这个假设：没有它，期望表示的 $u$ 未必光滑到足以满足逐点的 PDE。

这条对应对本系列的金融主线有直接意义：Black-Scholes 方程是抛物型 PDE，其椭圆部分正是标的资产扩散的生成元；§7.1 的对照说明，期权定价 PDE 的椭圆性不是技术假设，而是"标的扩散的波动率矩阵正定"这一金融事实的分析表述。

### 7.2 Nualart：流的 Jacobian、Malliavin 导数与 Jacobi 思想

Jacobi 场理论的全部技巧是"把 E-L 方程线性化"。随机分析里有一个严格平行的需求：SDE 的解 $X(t, x\_{0})$ 需要对初值 $x\_{0}$ 求导。Nualart 在 [3] 中给出的图景是：系数为 $C^{1+\alpha}$ 时，解对初值连续可微，其 Jacobian 矩阵 $Y(t) = \partial X(t, x\_{0})/\partial x\_{0}$ 满足一个以 $\nabla A$、$\nabla B$ 为系数的**线性 SDE**（式 (2.57)）；而解的 Malliavin 导数 $D\_{r}X\_{t}$ 满足同一族线性方程（式 (2.56)，见定理 2.2.1 与 §2.3.1），两者由分解式 $D\_{s}X\_{t} = Y(t)Y(s)^{-1}A(X\_{s})$ 缝合在一起 [3，§2.3.1，式 (2.56)、(2.57)]。对照本讲：$Y(t)$ 就是随机特征线的 Jacobi 矩阵——确定性情形里 Jacobi 场满足线性化的 E-L 方程（§6.4），随机情形里流的导数满足线性化的 SDE；而 Malliavin 导数不过是把"沿轨道求导"换成了 Wiener 空间上的求导。

还有第二条平行的线。Nualart 第 1 章的 Ornstein-Uhlenbeck 半群及其生成元（§1.4）以 Hermite 多项式为特征函数：Wiener 混沌分解把 $L^{2}(\Omega)$ 按 Hermite 多项式的次数分层，每一层都是 Ornstein-Uhlenbeck 算子的特征空间 [3，§1.1.1、§1.4]。这与 §6.4 的 $\lambda\_{1}$ 是同一谱思想的两件工具：Jacobi 算子的第一特征值度量极值点的稳定性，Ornstein-Uhlenbeck 算子的谱度量 Wiener 泛函沿混沌分层的衰减。Malliavin 导数 $D$ 本人则是 Wiener 空间上的"梯度"：它与 Skorohod 积分 $\delta$ 构成对偶，分部积分公式 $\mathbb{E}[\langle DF, u\rangle] = \mathbb{E}[F\delta(u)]$ 正是 §6.1–§6.2 散度定理的无穷维版本——本讲用分部积分从一阶变分中读出 E-L 方程与 Neumann 条件，Malliavin 分析用分部积分从 Wiener 泛函中读出密度与 Greeks。本系列 M2 里程碑的 Malliavin 权重法 Greeks 走的就是这条线：对最优轨迹求导，经典一侧用 Jacobi 场，随机一侧用 $D$ 与 $Y$，是同一思想的两件工具。

## 八、小结与自测习题

**小结。**（1）未知函数变为多元函数后，泛函是多重积分，E-L 方程是偏微分方程组 (6.1)；弱极小与强极小按 $C^{1}$、$C^{0}$ 拓扑区分。定理 6.1 的证明分两步：变分加分部积分得积分恒等式，高维 du Bois-Reymond 引理（推论 6.1）把积分恒等式变成逐点方程；后者由磨光子引理 6.1 证明。（2）$E\_{L}$ 算子在广义微商意义下仍可定义；定义域可放宽到 Lipschitz 类或逐片 $C^{1}$ 类。（3）四个例子展示 (6.1) 的普适性：Dirichlet 积分生 Laplace 方程；动能减位能生波动方程、Klein-Gordon 方程（注意原书 $\Box u - M^{2}u$ 的符号疑误，应为 $\Box u + M^{2}u$）与非线性波方程；面积泛函生极小曲面方程与平均曲率方程，分离变量得 Scherk 曲面；电磁作用量生 Maxwell 方程组，规范自由度由 Lorentz 条件固定。（4）边界条件由试验函数在边界上是否自由决定：固定边值得 Dirichlet 条件，自由边值由分部积分的边界项读出 Neumann 条件 (6.5)。（5）二阶变分是系数矩阵 $A$、$B$、$C$ 的二次型 $Q\_{u\_{0}}$；尺度变换孤立出最高阶项，高频振荡把它变成逐点代数条件，即 Legendre-Hadamard 条件 (6.8)，严格版本 (6.9) 只要求秩 $1$ 方向正定；一致强椭圆条件要求一切矩阵方向正定；(6.9) 是必要条件，不是充分条件（定理 6.2）。（6）Jacobi 方程是 $Q\_{u\_{0}}$ 的线性化；Gårding 不等式（Fourier 证明）把严格 Legendre-Hadamard 条件变成强制性估计；引理 6.3 与第一特征值 $\lambda\_{1}$ 给出严格弱极小的谱判据（定理 6.3）；Weierstrass 过度函数给出强极小的必要条件（第二条定理 6.3，原书编号重复，第四变元应为 $\nabla u\_{0}(x) + \pi$）。（7）随机对应：扩散生成元与 Dirichlet 问题是 E-L 算子与 Laplace 方程的概率化身，一致椭圆是两边的共同假设；SDE 流的 Jacobian 与 Malliavin 导数满足线性化方程，是 Jacobi 场的随机版本。

下一讲（[第七讲](2026-11-14-DrX-variational-lecture-07.html)，下周）进入约束极值问题：等式约束下的变分问题将引出 Lagrange 乘子法则的多重积分版本，Euler-Lagrange 方程将带上约束的修正项，而本讲的 Legendre-Hadamard 条件与 Jacobi 场会在那里继续担任极小性的判定角色。

**习题 1（原书习题 1）** 设 $I(u) = \int\_{\Omega} \sqrt{1 + u\_{x}^{2} + u\_{y}^{2}}\, dxdy$，$\forall \varphi \in C\_{0}^{\infty}(\Omega)$，分别求第一与第二变分 $\delta I(u, \varphi)$，$\delta^{2} I(u, \varphi)$。

**习题 2（原书习题 3）** 求泛函 $I(u) = \int\_{\Omega} [|\nabla u|^{p} - |u|^{q}]\, dx$（$1 \leqslant p, q < \infty$）的 E-L 方程。设 $u\_{0}$ 是一个临界点，求 $J\_{u\_{0}}$。

**习题 3（自编：Legendre-Hadamard 条件的检验）** 对 Dirichlet 积分 $L = |p|^{2}/2$ 与极小曲面面积泛函 $L = \sqrt{1 + |p|^{2}}$（$N = 1$），分别验证 Legendre-Hadamard 条件 (6.8)，并指出严格版本 (6.9) 中的常数 $\lambda$ 能否取为与 $p$ 无关的正常数。

**习题 4（原书习题 4）** $u \in C^{1}(\mathbb{R}^{4})$ 满足波动方程 $\Box u = 0$。问 $u$ 是不是泛函 $I(u) = \int\_{\mathbb{R}^{4}} [(\partial\_{t}u)^{2} - |\nabla\_{x}u|^{2}]\, dtdx\_{1}dx\_{2}dx\_{3}$ 的临界点或极小点？

**参考答案要点。**
1. 记 $W = \sqrt{1 + |\nabla u|^{2}}$。一阶变分：$\delta I(u, \varphi) = \int\_{\Omega} \frac{u\_{x}\varphi\_{x} + u\_{y}\varphi\_{y}}{W}\, dxdy = -\int\_{\Omega} \mathrm{div}\left(\frac{\nabla u}{W}\right)\varphi\, dxdy$（$\varphi$ 紧支，分部积分无边界项），故 E-L 方程即 (6.2)。二阶变分：$\delta^{2} I(u, \varphi) = \int\_{\Omega} \sum\_{\alpha,\beta} a\_{\alpha\beta}\partial\_{\alpha}\varphi\partial\_{\beta}\varphi\, dxdy$，其中 $a\_{\alpha\beta} = W^{-1}(\delta\_{\alpha\beta} - W^{-2}u\_{x\_{\alpha}}u\_{x\_{\beta}})$，即 $A = L\_{pp}$ 在 $p = \nabla u$ 处的取值；$B = C = 0$ 是因为 $L$ 不显含 $u$。
2. $L\_{p\_{\alpha}} = p|\nabla u|^{p-2}\partial\_{\alpha}u$，$L\_{u} = -q|u|^{q-2}u$，E-L 方程为 $\mathrm{div}(p|\nabla u|^{p-2}\nabla u) + q|u|^{q-2}u = 0$，即 $-\Delta\_{p}u = \frac{q}{p}|u|^{q-2}u$，其中 $\Delta\_{p}u = \mathrm{div}(|\nabla u|^{p-2}\nabla u)$ 为 $p$-Laplace 算子。Jacobi 算子：$a\_{\alpha\beta} = p|\nabla u\_{0}|^{p-2}\delta\_{\alpha\beta} + p(p-2)|\nabla u\_{0}|^{p-4}\partial\_{\alpha}u\_{0}\partial\_{\beta}u\_{0}$，$b\_{\alpha} = 0$，$c = -q(q-1)|u\_{0}|^{q-2}$，故 $J\_{u\_{0}}\varphi = \sum\_{\alpha} \partial\_{\alpha}(\sum\_{\beta} a\_{\alpha\beta}\partial\_{\beta}\varphi) + q(q-1)|u\_{0}|^{q-2}\varphi$。注意 $p < 2$ 时系数在 $\nabla u\_{0} = 0$ 处退化，Jacobi 理论须在退化椭圆的意义下理解。
3. Dirichlet 积分：$L\_{p\_{\alpha}p\_{\beta}} = \delta\_{\alpha\beta}$，秩 $1$ 二次型为 $\sum\_{\alpha,\beta} \delta\_{\alpha\beta}\eta\_{\alpha}\eta\_{\beta} = |\eta|^{2} \geqslant 0$，严格版本取 $\lambda = 1$（与 $p$ 无关）。面积泛函：$L\_{p\_{\alpha}p\_{\beta}} = (1 + |p|^{2})^{-1/2}(\delta\_{\alpha\beta} - p\_{\alpha}p\_{\beta}/(1 + |p|^{2}))$，秩 $1$ 二次型为 $(1 + |p|^{2})^{-1/2}(|\eta|^{2} - (p \cdot \eta)^{2}/(1 + |p|^{2})) \geqslant (1 + |p|^{2})^{-3/2}|\eta|^{2} > 0$（用了 Cauchy-Schwarz：$(p \cdot \eta)^{2} \leqslant |p|^{2}|\eta|^{2}$），故 (6.8) 与逐点的严格版本成立，但下界常数 $(1 + |p|^{2})^{-3/2}$ 随 $|p| \to \infty$ 趋于零——没有与 $p$ 无关的统一 $\lambda > 0$，即面积泛函满足逐点的严格 Legendre-Hadamard 条件，但不满足关于 $p$ 一致的版本。这正是极小曲面方程只在梯度有界时才一致椭圆的原因。
4. 是临界点，不是极小点（甚至不是极大点，是鞍点）。临界点：$L = (\partial\_{t}u)^{2} - |\nabla\_{x}u|^{2}$，$L\_{p\_{0}} = 2\partial\_{t}u$，$L\_{p\_{i}} = -2\partial\_{x\_{i}}u$，E-L 方程为 $2\partial\_{t}^{2}u - 2\Delta u = 0$，即 $\Box u = 0$，故满足波动方程的 $u$ 恰为临界点。不是极小点：二阶变分 $Q(\varphi) = 2\int\_{\mathbb{R}^{4}} [(\partial\_{t}\varphi)^{2} - |\nabla\_{x}\varphi|^{2}]\, dtdx$ 不定号——取仅依赖 $t$ 的紧支试验函数得 $Q > 0$，取仅依赖 $x$ 的紧支试验函数得 $Q < 0$；Legendre-Hadamard 条件亦失败：$L\_{pp}$ 在时间方向为 $+2$、在空间方向为 $-2$，秩 $1$ 二次型可正可负。注：$I(u)$ 在 $\mathbb{R}^{4}$ 上的积分本身须以紧支试验函数扰动的方式理解，结论是关于变分的定性结论，不依赖积分的收敛性。

## 参考文献

[1] 张恭庆. 变分学讲义. 北京: 高等教育出版社, 2011. ISBN 978-7-04-031958-3.（第六讲，pp. 75–90）

[2] Øksendal, B. Stochastic Differential Equations: An Introduction with Applications. 5th edition. Berlin: Springer, 1998.（§7.3、§9.1、§9.2）

[3] Nualart, D. The Malliavin Calculus and Related Topics. 2nd edition. Berlin: Springer, 2006.（§1.1.1、§1.4、定理 2.2.1、§2.3.1，式 (2.56)、(2.57)）
