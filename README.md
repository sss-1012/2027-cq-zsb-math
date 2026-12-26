# 2027 重庆专升本《高等数学》全公式必背速记手册（完整版）

> **适用对象**：2027 届重庆市普通高校“专升本”统一选拔考试（理工类 / 经济类）考生  
> **试卷参考**：满分 120 分 / 120 分钟（单选约 32 分 + 填空约 16 分 + 计算/应用约 64 分 + 证明约 8 分）  
> **仓库说明**：
> - 本页 `README.md` 已完整排版，可在 **GitHub 网页端 / GitHub 手机 App** 直接渲染公式阅读。
> - 同目录下的 [`index.html`](./index.html) 为离线单文件网页版，支持**手机侧滑目录、遮罩自测背诵、一键导出 PDF**（下载后直接用浏览器打开即可）。

---

## 📌 备考记忆优先级地图

| 优先级 | 核心模块 | 预计分值占比 | 记忆策略 |
| :--- | :--- | :--- | :--- |
| **地基（先扫盲）** | 模块零：初等数学（三角/对数/代数/数列） | 贯穿全卷 | 不会 `sec/csc/cot`、诱导公式、对数互化，后面算不动，先背熟 |
| **第一梯队** | 极限与连续、一元微分、一元积分 | 约 50% | 核心计算大头，公式必须滚瓜烂熟 |
| **第二梯队** | 线性代数、常微分方程、概率论初步 | 约 35% | 套路最固定，背完公式就能稳拿分 |
| **第三梯队** | 多元微积分、无穷级数、向量与空间几何 | 约 15% | 紧抓固定高频题型（极值、二重积分、收敛域、平面直线） |

---

## 模块零：初等数学必备全公式（高数地基）

### 0.1 六大三角函数定义（彻底搞懂 `sec`, `csc`, `cot`）
$$\tan x = \frac{\sin x}{\cos x}, \quad \cot x = \frac{\cos x}{\sin x} = \frac{1}{\tan x}, \quad \sec x = \frac{1}{\cos x}, \quad \csc x = \frac{1}{\sin x}$$

> **口诀（首字母相反互为倒数）**：**s 配 c，c 配 s** —— `sec` 是 `cos` 的倒数，`csc` 是 `sin` 的倒数，`cot` 是 `tan` 的倒数。

### 0.2 特殊角三角函数值完整表

| 弧度 / 角度 | $0\ (0^\circ)$ | $\frac{\pi}{6}\ (30^\circ)$ | $\frac{\pi}{4}\ (45^\circ)$ | $\frac{\pi}{3}\ (60^\circ)$ | $\frac{\pi}{2}\ (90^\circ)$ | $\pi\ (180^\circ)$ | $\frac{3\pi}{2}\ (270^\circ)$ | $2\pi\ (360^\circ)$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **$\sin x$** | $0$ | $\frac{1}{2}$ | $\frac{\sqrt{2}}{2}$ | $\frac{\sqrt{3}}{2}$ | $1$ | $0$ | $-1$ | $0$ |
| **$\cos x$** | $1$ | $\frac{\sqrt{3}}{2}$ | $\frac{\sqrt{2}}{2}$ | $\frac{1}{2}$ | $0$ | $-1$ | $0$ | $1$ |
| **$\tan x$** | $0$ | $\frac{\sqrt{3}}{3}$ | $1$ | $\sqrt{3}$ | 不存在 | $0$ | 不存在 | $0$ |
| **$\cot x$** | 不存在 | $\sqrt{3}$ | $1$ | $\frac{\sqrt{3}}{3}$ | $0$ | 不存在 | $0$ | 不存在 |

### 0.3 三角函数诱导公式全表
> **万能口诀**：**“奇变偶不变，符号看象限”**（把 $x$ 当成锐角，看原函数所在象限的符号；象限符号口诀：**“一全正，二正弦，三正切，四余弦”**）。

| 角的形式 | $\sin$ | $\cos$ | $\tan$ | 记忆要点 |
| :---: | :---: | :---: | :---: | :--- |
| $-x$ | $-\sin x$ | $\cos x$ | $-\tan x$ | 只有 $\cos$ 吃掉负号 |
| $\pi - x$ | $\sin x$ | $-\cos x$ | $-\tan x$ | 二象限仅 $\sin$ 为正 |
| $\pi + x$ | $-\sin x$ | $-\cos x$ | $\tan x$ | 三象限仅 $\tan$ 为正 |
| $2\pi - x$ | $-\sin x$ | $\cos x$ | $-\tan x$ | 四象限仅 $\cos$ 为正 |
| $\frac{\pi}{2} - x$ | $\cos x$ | $\sin x$ | $\cot x$ | 奇数倍变名，一象限全正 |
| $\frac{\pi}{2} + x$ | $\cos x$ | $-\sin x$ | $-\cot x$ | 奇数倍变名，看原函数二象限符号 |
| $\frac{3\pi}{2} - x$ | $-\cos x$ | $-\sin x$ | $\cot x$ | 奇数倍变名，三象限仅 $\tan$ 正 |
| $\frac{3\pi}{2} + x$ | $-\cos x$ | $\sin x$ | $-\cot x$ | 奇数倍变名，四象限仅 $\cos$ 正 |

- **周期性**：$\sin(x+2k\pi)=\sin x$，$\cos(x+2k\pi)=\cos x$，$\tan(x+k\pi)=\tan x$（$k\in\mathbb{Z}$）。

### 0.4 三角恒等变形全套
- **平方关系**：$\sin^2 x + \cos^2 x = 1$；$1 + \tan^2 x = \sec^2 x$；$1 + \cot^2 x = \csc^2 x$
- **二倍角**：$\sin 2x = 2\sin x\cos x$；$\cos 2x = \cos^2 x - \sin^2 x = 2\cos^2 x - 1 = 1 - 2\sin^2 x$；$\tan 2x = \frac{2\tan x}{1-\tan^2 x}$
- **降幂公式（积分必用）**：$\sin^2 x = \frac{1-\cos 2x}{2}$，$\cos^2 x = \frac{1+\cos 2x}{2}$
- **和差角公式**：
  - $\sin(\alpha\pm\beta) = \sin\alpha\cos\beta \pm \cos\alpha\sin\beta$
  - $\cos(\alpha\pm\beta) = \cos\alpha\cos\beta \mp \sin\alpha\sin\beta$（注意符号相反）
  - $\tan(\alpha\pm\beta) = \frac{\tan\alpha\pm\tan\beta}{1\mp\tan\alpha\tan\beta}$
- **万能公式**（令 $t=\tan\frac{x}{2}$）：$\sin x = \frac{2t}{1+t^2}$，$\cos x = \frac{1-t^2}{1+t^2}$，$dx = \frac{2}{1+t^2}dt$
- **积化和差**：
  - $\sin\alpha\cos\beta = \frac{1}{2}[\sin(\alpha+\beta)+\sin(\alpha-\beta)]$
  - $\cos\alpha\cos\beta = \frac{1}{2}[\cos(\alpha+\beta)+\cos(\alpha-\beta)]$
  - $\sin\alpha\sin\beta = -\frac{1}{2}[\cos(\alpha+\beta)-\cos(\alpha-\beta)]$
- **和差化积**：
  - $\sin\alpha + \sin\beta = 2\sin\frac{\alpha+\beta}{2}\cos\frac{\alpha-\beta}{2}$；$\sin\alpha - \sin\beta = 2\cos\frac{\alpha+\beta}{2}\sin\frac{\alpha-\beta}{2}$
  - $\cos\alpha + \cos\beta = 2\cos\frac{\alpha+\beta}{2}\cos\frac{\alpha-\beta}{2}$；$\cos\alpha - \cos\beta = -2\sin\frac{\alpha+\beta}{2}\sin\frac{\alpha-\beta}{2}$

### 0.5 反三角函数定义域、值域与必背极限

| 函数 | 定义域 | 值域 | 性质与核心结论 |
| :---: | :---: | :---: | :--- |
| $\arcsin x$ | $[-1, 1]$ | $[-\frac{\pi}{2}, \frac{\pi}{2}]$ | 奇函数；$\arcsin 0=0,\ \arcsin\frac{1}{2}=\frac{\pi}{6},\ \arcsin 1=\frac{\pi}{2}$ |
| $\arccos x$ | $[-1, 1]$ | $[0, \pi]$ | $\arcsin x + \arccos x = \frac{\pi}{2}$ |
| $\arctan x$ | $(-\infty, +\infty)$ | $(-\frac{\pi}{2}, \frac{\pi}{2})$ | 奇函数；$\lim_{x\to+\infty}\arctan x = \frac{\pi}{2}$，$\lim_{x\to-\infty}\arctan x = -\frac{\pi}{2}$ |
| $\operatorname{arccot} x$ | $(-\infty, +\infty)$ | $(0, \pi)$ | $\arctan x + \operatorname{arccot} x = \frac{\pi}{2}$；$\lim_{x\to+\infty}=0,\ \lim_{x\to-\infty}=\pi$ |

### 0.6 指数、对数、因式分解、数列与几何基础
- **指数**：$a^0=1$，$a^{-p}=\frac{1}{a^p}$，$a^{\frac{m}{n}}=\sqrt[n]{a^m}$，$a^m\cdot a^n=a^{m+n}$，$(a^m)^n=a^{mn}$
- **对数**：$\ln 1=0$，$\ln e=1$，$\ln(MN)=\ln M+\ln N$，$\ln\frac{M}{N}=\ln M-\ln N$，$\ln M^k=k\ln M$，$\log_a b=\frac{\ln b}{\ln a}$
- **指对互化（必背）**：$u^v = e^{v\ln u}$，$e^{\ln x}=x$；图像极限：$e^{+\infty}=+\infty$，$e^{-\infty}=0$，$\ln(0^+)=-\infty$，$\ln(+\infty)=+\infty$
- **代数与有理化**：$a^2-b^2=(a-b)(a+b)$；$a^3\pm b^3=(a\pm b)(a^2\mp ab+b^2)$；$\sqrt{a}-\sqrt{b}=\frac{a-b}{\sqrt{a}+\sqrt{b}}$；二次方程求根 $x=\frac{-b\pm\sqrt{b^2-4ac}}{2a}$，韦达 $x_1+x_2=-\frac{b}{a},\ x_1x_2=\frac{c}{a}$
- **数列求和**：等差 $S_n=\frac{n(a_1+a_n)}{2}$；等比 $S_n=\frac{a_1(1-q^n)}{1-q}$；$1+2+\cdots+n=\frac{n(n+1)}{2}$；$1^2+2^2+\cdots+n^2=\frac{n(n+1)(2n+1)}{6}$；$0!=1$
- **常用几何**：圆面积 $\pi r^2$；椭圆 $\frac{x^2}{a^2}+\frac{y^2}{b^2}=1$ 面积 $\pi ab$；球体积 $\frac{4}{3}\pi r^3$；圆锥体积 $\frac{1}{3}\pi r^2 h$

---

## 模块一：函数、极限与连续 ★★★

### 1.1 定义域 6 大限制 & 奇偶性
- **求定义域必查 6 条**：① 分母 $\neq 0$；② 偶次根号内 $\ge 0$；③ 对数真数 $> 0$；④ $\arcsin/\arccos$ 内部 $\in[-1,1]$；⑤ $\tan$ 内部 $\neq k\pi+\frac{\pi}{2}$；⑥ $0^0$ 无意义。
- **奇偶性**：奇±奇=奇，偶±偶=偶；奇×奇=偶，偶×偶=偶，奇×偶=奇。
- **高频奇函数**：$x^{2n+1},\ \sin x,\ \tan x,\ \arcsin x,\ \arctan x,\ \ln\frac{1+x}{1-x},\ \ln(x+\sqrt{1+x^2}),\ \frac{e^x-e^{-x}}{2}$。
- **高频偶函数**：$x^{2n},\ |x|,\ \cos x,\ \frac{e^x+e^{-x}}{2}$。

### 1.2 两个重要极限、$1^\infty$ 秒杀 & 极限性质
$$\lim_{\square\to 0}\frac{\sin\square}{\square}=1, \qquad \lim_{\square\to 0}(1+\square)^{\frac{1}{\square}}=e, \qquad 1^\infty\text{ 型秒杀：}\lim u^v = e^{\lim v(u-1)}$$

- **无穷小 × 有界函数 = 无穷小**（如 $\lim_{x\to 0} x\sin\frac{1}{x}=0$）。
- **两大存在准则**：夹逼准则、单调有界准则。
- **必须分左右极限的 4 种情况**：分段函数分界点、$e^{1/x}$（$0^+\to+\infty, 0^-\to 0$）、$\arctan\frac{1}{x}$（$0^+\to\frac{\pi}{2}, 0^-\to-\frac{\pi}{2}$）、$\frac{|x|}{x}$（$0^+\to 1, 0^-\to -1$）。

### 1.3 等价无穷小替换表（当 $x \to 0$ 时）

| 分组 | 等价公式（$x \to 0$） | 记忆提示 |
| :--- | :--- | :--- |
| **一阶主族** | $\sin x \sim \tan x \sim \arcsin x \sim \arctan x \sim \ln(1+x) \sim e^x-1 \sim x$ | 6 个核心函数全等价于 $x$ |
| **一阶变形族** | $a^x - 1 \sim x\ln a$；$(1+x)^\alpha - 1 \sim \alpha x$（特例 $\sqrt{1+x}-1 \sim \frac{1}{2}x$） | 换底乘 $\ln a$，幂次提指数 $\alpha$ |
| **二阶高频族** | $1 - \cos x \sim \frac{1}{2}x^2$；$x - \ln(1+x) \sim \frac{1}{2}x^2$ | 见 $1-\cos x$ 立刻换 $\frac{1}{2}x^2$ |
| **三阶进阶族** | $x - \sin x \sim \frac{1}{6}x^3$；$\tan x - x \sim \frac{1}{3}x^3$；$\arcsin x - x \sim \frac{1}{6}x^3$；$x - \arctan x \sim \frac{1}{3}x^3$ | $\sin/\arcsin$ 配 $\frac{1}{6}$，$\tan/\arctan$ 配 $\frac{1}{3}$ |

> ⚠️ **避坑口诀**：**“乘除随便换，加减慎替换”**。无穷大阶数口诀（$x\to+\infty$）：**对数 < 幂函数 < 指数 < 阶乘**（$\ln^\alpha x \ll x^\beta \ll a^x \ll n!$）。

### 1.4 连续与间断点
- **连续三要素**：$\lim_{x\to x_0^-} f(x) = \lim_{x\to x_0^+} f(x) = f(x_0)$。
- **间断点口诀**：**“左右都存第一类，相等可去不等跳；至少一个不存在，无穷振荡第二类。”**
- **闭区间连续核心定理**：最值定理、有界性、介值定理、**零点定理**（$f(a)f(b)<0 \Rightarrow \exists\xi\in(a,b), f(\xi)=0$）。

---

## 模块二：一元函数微分学 ★★★

### 2.1 概念关系、导数定义与微分
- **关系链**：**可导 $\Leftrightarrow$ 可微 $\Rightarrow$ 连续**（反之不成立，反例 $y=|x|$）。
- **导数定义秒杀**：$\lim_{h\to 0}\frac{f(x_0+ah)-f(x_0+bh)}{ch} = \frac{a-b}{c}f'(x_0)$。
- **微分**：$dy = f'(x)dx$；近似计算 $f(x_0+\Delta x) \approx f(x_0)+f'(x_0)\Delta x$。

### 2.2 全部 16 个基本求导公式

| 家族 | 公式 | 记忆规律 |
| :--- | :--- | :--- |
| **幂指对** | $(C)'=0$；$(x^\mu)'=\mu x^{\mu-1}$；$(e^x)'=e^x$；$(a^x)'=a^x\ln a$；$(\ln\|x\|)'=\frac{1}{x}$；$(\log_a x)'=\frac{1}{x\ln a}$ | 指数乘 $\ln a$，对数除 $\ln a$ |
| **三角** | $(\sin x)'=\cos x$；$(\cos x)'=-\sin x$；$(\tan x)'=\sec^2 x$；$(\cot x)'=-\csc^2 x$；$(\sec x)'=\sec x\tan x$；$(\csc x)'=-\csc x\cot x$ | **正函数导正，余函数（co）导负** |
| **反三角** | $(\arcsin x)'=\frac{1}{\sqrt{1-x^2}}$；$(\arccos x)'=-\frac{1}{\sqrt{1-x^2}}$；$(\arctan x)'=\frac{1}{1+x^2}$；$(\operatorname{arccot} x)'=-\frac{1}{1+x^2}$ | 两对互为相反数，带 `co` 为负 |

### 2.3 求导法则、高阶导数与切法线
- **四则与反函数**：$(uv)'=u'v+uv'$；$(\frac{u}{v})'=\frac{u'v-uv'}{v^2}$；$\frac{dx}{dy}=\frac{1}{dy/dx}$。
- **隐函数**：两边对 $x$ 求导，遇 $y$ 乘 $y'$；或公式 $y'=-\frac{F_x}{F_y}$。
- **参数方程**：$\frac{dy}{dx}=\frac{y'(t)}{x'(t)}$；$\frac{d^2y}{dx^2}=\frac{\frac{d}{dt}(\frac{dy}{dx})}{x'(t)}$（⚠️ **别忘再除一次 $x'(t)$**）。
- **对数求导法**：幂指函数 $y=u(x)^{v(x)}$ 或连乘除，先取 $\ln$ 再求导。
- **高频高阶导数**：$(e^{ax})^{(n)}=a^n e^{ax}$；$(x^n)^{(n)}=n!$；$(\sin x)^{(n)}=\sin(x+\frac{n\pi}{2})$；$(\cos x)^{(n)}=\cos(x+\frac{n\pi}{2})$；$(\ln(1+x))^{(n)}=(-1)^{n-1}\frac{(n-1)!}{(1+x)^n}$；莱布尼茨 $(uv)^{(n)}=\sum_{k=0}^n C_n^k u^{(n-k)}v^{(k)}$。
- **切法线**：切线 $y-y_0=f'(x_0)(x-x_0)$；法线斜率 $-\frac{1}{f'(x_0)}$。

### 2.4 中值定理与导数应用
- **罗尔定理**：闭连、开导、$f(a)=f(b)\Rightarrow f'(\xi)=0$。（辅助函数：$f'+kf=0 \Rightarrow e^{kx}f$；$f'g+fg'=0 \Rightarrow fg$；$f'g-fg'=0 \Rightarrow f/g$）。
- **拉格朗日**：$f(b)-f(a)=f'(\xi)(b-a)$；**柯西**：$\frac{f(b)-f(a)}{g(b)-g(a)}=\frac{f'(\xi)}{g'(\xi)}$。
- **单调/极值/凹凸/拐点/渐近线**：
  - $f'>0$ 增，$f'<0$ 减；极值二阶法：**“正笑极小（∪），负哭极大（∩）”**；闭区间最值需比较所有极值点与端点。
  - 同济标准：$f''>0$ 为**凹（∪）**，$f''<0$ 为**凸（∩）**；拐点须写坐标 $(x_0, f(x_0))$ 且左右 $f''$ 变号。
  - 渐近线：水平 $y=\lim_{x\to\infty}f(x)$；铅直 $x=x_0$（极限 $\infty$）；斜 $k=\lim\frac{f(x)}{x},\ b=\lim[f(x)-kx]$。

---

## 模块三：一元函数积分学 ★★★

### 3.1 全部 20 个基本不定积分公式（结果全部加 $+C$！）

| 分类 | 公式 | 速记要点 |
| :--- | :--- | :--- |
| **幂指对（5个）** | $\int k dx = kx+C$；$\int x^\mu dx = \frac{x^{\mu+1}}{\mu+1}+C\ (\mu\neq -1)$；$\int \frac{1}{x}dx = \ln\|x\|+C$；$\int e^x dx = e^x+C$；$\int a^x dx = \frac{a^x}{\ln a}+C$ | 积分**除** $\ln a$ |
| **三角逆推（6个）** | $\int \cos x dx=\sin x+C$；$\int \sin x dx=-\cos x+C$；$\int \sec^2 x dx=\tan x+C$；$\int \csc^2 x dx=-\cot x+C$；$\int \sec x\tan x dx=\sec x+C$；$\int \csc x\cot x dx=-\csc x+C$ | 结果带 `co` 前面有负号 |
| **三角新面孔（4个）** | $\int \tan x dx=-\ln\|\cos x\|+C$；$\int \cot x dx=\ln\|\sin x\|+C$；$\int \sec x dx=\ln\|\sec x+\tan x\|+C$；$\int \csc x dx=\ln\|\csc x-\cot x\|+C$ | 正割加正切，余割减余切 |
| **平方和差/根式（5个高频）** | $\int \frac{1}{a^2+x^2}dx=\frac{1}{a}\arctan\frac{x}{a}+C$<br>$\int \frac{1}{x^2-a^2}dx=\frac{1}{2a}\ln\left\|\frac{x-a}{x+a}\right\|+C$（$x$在前减在上）<br>$\int \frac{1}{a^2-x^2}dx=\frac{1}{2a}\ln\left\|\frac{a+x}{a-x}\right\|+C$（$a$在前加在上）<br>$\int \frac{1}{\sqrt{a^2-x^2}}dx=\arcsin\frac{x}{a}+C$（**前面没 $\frac{1}{a}$！**）<br>$\int \frac{1}{\sqrt{x^2\pm a^2}}dx=\ln\|x+\sqrt{x^2\pm a^2}\|+C$ | 死磕必背！几乎年年考 |

### 3.2 不定积分三大方法
- **凑微分常用 10 对**：$dx=\frac{1}{a}d(ax+b)$；$xdx=\frac{1}{2}d(x^2)$；$\frac{1}{x}dx=d(\ln x)$；$\frac{1}{x^2}dx=-d(\frac{1}{x})$；$\frac{1}{\sqrt{x}}dx=2d(\sqrt{x})$；$e^{ax}dx=\frac{1}{a}d(e^{ax})$；$\cos xdx=d(\sin x)$；$\sin xdx=-d(\cos x)$；$\sec^2 xdx=d(\tan x)$；$\frac{1}{1+x^2}dx=d(\arctan x)$。
- **三角代换**：$\sqrt{a^2-x^2}\Rightarrow x=a\sin t$；$\sqrt{a^2+x^2}\Rightarrow x=a\tan t$；$\sqrt{x^2-a^2}\Rightarrow x=a\sec t$。
- **分部积分**：$\int u dv = uv - \int v du$，口诀：**“反对幂指三”**（排前面的作 $u$，排后面的凑进 $dv$）。

### 3.3 定积分、反常积分与几何应用
- **牛顿-莱布尼茨**：$\int_a^b f(x)dx = F(b)-F(a)$；中值定理 $\int_a^b f(x)dx = f(\xi)(b-a)$。
- **变上限求导**：$\frac{d}{dx}\int_{\varphi(x)}^{\psi(x)} f(t)dt = f(\psi(x))\psi'(x) - f(\varphi(x))\varphi'(x)$。
- **对称区间 & 区间再现**：$\int_{-a}^a f(x)dx$ **“奇零偶倍”**；$\int_{-a}^a\sqrt{a^2-x^2}dx=\frac{1}{2}\pi a^2$；$\int_a^b f(x)dx=\int_a^b f(a+b-x)dx$；$\int_0^\pi xf(\sin x)dx=\frac{\pi}{2}\int_0^\pi f(\sin x)dx$。
- **华里士公式**：$\int_0^{\pi/2}\sin^n x dx = \int_0^{\pi/2}\cos^n x dx = \frac{n-1}{n}\cdot\frac{n-3}{n-2}\cdots$（偶乘 $\frac{\pi}{2}$，奇乘 $1$）。
- **反常 $p$-积分**：$\int_1^{+\infty}\frac{1}{x^p}dx$（$p>1$ 收敛）；$\int_0^1\frac{1}{x^p}dx$（$p<1$ 收敛）。口诀：**“大无穷要 $p>1$，小零点要 $p<1$”**。
- **几何应用**：面积 $S=\int_a^b|y_{\text{上}}-y_{\text{下}}|dx$；绕 $x$ 轴体积 $V_x=\pi\int_a^b y^2 dx$；绕 $y$ 轴 $V_y=\pi\int_c^d x^2 dy = 2\pi\int_a^b x|y|dx$；弧长 $s=\int_a^b\sqrt{1+(y')^2}dx$。

---

## 模块四：常微分方程 ★★★

- **可分离变量**：$g(y)dy=f(x)dx \Rightarrow$ 两边直接积分。
- **齐次方程**：$\frac{dy}{dx}=\varphi(\frac{y}{x}) \Rightarrow$ 令 $u=\frac{y}{x},\ y'=u+x\frac{du}{dx}$。
- **一阶线性**：$y'+P(x)y=Q(x)$，**万能公式**：
  $$y = e^{-\int P(x)dx}\left(\int Q(x)e^{\int P(x)dx}dx + C\right)$$
- **伯努利方程（拓展）**：$y'+P(x)y=Q(x)y^n \Rightarrow$ 同除 $y^n$，令 $z=y^{1-n}$ 化为一阶线性。
- **可降阶二阶**：$y''=f(x)$ 连积两次；$y''=f(x,y')$ 令 $p=y'$；$y''=f(y,y')$ 令 $p=y', y''=p\frac{dp}{dy}$。
- **二阶常系数齐次 $y''+py'+qy=0$**（特征方程 $r^2+pr+q=0$）：
  - $\Delta>0$（$r_1\neq r_2$）：$y=C_1 e^{r_1 x}+C_2 e^{r_2 x}$
  - $\Delta=0$（重根 $r$）：$y=(C_1+C_2 x)e^{rx}$
  - $\Delta<0$（$\alpha\pm\beta i$）：$y=e^{\alpha x}(C_1\cos\beta x+C_2\sin\beta x)$
- **二阶常系数非齐次 $y''+py'+qy=f(x)$**（通解 = 齐通 + 特解）：
  - 型 I：$f(x)=P_m(x)e^{\lambda x} \Rightarrow y^*=x^k Q_m(x)e^{\lambda x}$（$k=0,1,2$ 为 $\lambda$ 作特征根的重数）
  - 型 II：$f(x)=e^{\alpha x}[P_l\cos\beta x+P_n\sin\beta x] \Rightarrow y^*=x^k e^{\alpha x}[R_m^{(1)}\cos\beta x+R_m^{(2)}\sin\beta x]$（$m=\max(l,n)$；$\alpha\pm\beta i$ 非根 $k=0$，是根 $k=1$）

---

## 模块五：向量代数与空间解析几何 ★★

- **基础**：两点距离 $|AB|=\sqrt{(x_2-x_1)^2+(y_2-y_1)^2+(z_2-z_1)^2}$；方向余弦 $\cos^2\alpha+\cos^2\beta+\cos^2\gamma=1$；投影 $\text{Prj}_{\vec{a}}\vec{b}=\frac{\vec{a}\cdot\vec{b}}{|\vec{a}|}$。
- **点积**：$\vec{a}\cdot\vec{b}=|\vec{a}||\vec{b}|\cos\theta=a_x b_x+a_y b_y+a_z b_z$；**垂直 $\Leftrightarrow \vec{a}\cdot\vec{b}=0$**。
- **叉积**：$\vec{a}\times\vec{b}=\begin{vmatrix}\vec{i}&\vec{j}&\vec{k}\\a_x&a_y&a_z\\b_x&b_y&b_z\end{vmatrix}$；面积 $|\vec{a}\times\vec{b}|=|\vec{a}||\vec{b}|\sin\theta$；**平行 $\Leftrightarrow \frac{a_x}{b_x}=\frac{a_y}{b_y}=\frac{a_z}{b_z}$**。
- **平面（法向量 $\vec{n}=(A,B,C)$）**：点法式 $A(x-x_0)+B(y-y_0)+C(z-z_0)=0$；一般式 $Ax+By+Cz+D=0$；截距式 $\frac{x}{a}+\frac{y}{b}+\frac{z}{c}=1$；点到面距离 $d=\frac{|Ax_0+By_0+Cz_0+D|}{\sqrt{A^2+B^2+C^2}}$。
- **直线（方向向量 $\vec{s}=(m,n,p)$）**：对称式 $\frac{x-x_0}{m}=\frac{y-y_0}{n}=\frac{z-z_0}{p}$；参数式 $x=x_0+mt,y=y_0+nt,z=z_0+pt$；两平面交线 $\vec{s}=\vec{n}_1\times\vec{n}_2$；线面夹角 $\sin\varphi=\frac{|\vec{s}\cdot\vec{n}|}{|\vec{s}||\vec{n}|}$。
- **位置关系口诀**：**“同类同算，异类反算”**（面面/线线：垂直点积0、平行成比例；线面：垂直成比例、平行点积0）。
- **常见曲面**：球面 $x^2+y^2+z^2=R^2$；圆柱面 $x^2+y^2=R^2$；旋转抛物面 $z=x^2+y^2$；圆锥面 $z=\sqrt{x^2+y^2}$。

---

## 模块六：多元函数微积分 ★★

- **概念关系**：一阶偏导连续 $\Rightarrow$ 可微 $\Rightarrow$ 连续且偏导存在；全微分 $dz=\frac{\partial z}{\partial x}dx+\frac{\partial z}{\partial y}dy$；混合偏导连续时 $f_{xy}=f_{yx}$。
- **复合求导**：树状图，**“连线相乘，分叉相加”**；**隐函数**：$\frac{\partial z}{\partial x}=-\frac{F_x}{F_z}$，$\frac{\partial z}{\partial y}=-\frac{F_y}{F_z}$（别漏负号）；曲面切平面法向量 $\vec{n}=(F_x,F_y,F_z)$。
- **无条件极值**：解 $f_x=0,f_y=0$ 找驻点 $\to$ 算 $A=f_{xx}, B=f_{xy}, C=f_{yy}$ $\to$ $AC-B^2>0$ 有极值（$A>0$ 极小，$A<0$ 极大）；$<0$ 无极值；$=0$ 失效。
- **条件极值**：拉格朗日乘数法 $L(x,y,\lambda)=f(x,y)+\lambda\varphi(x,y)$，令 $L_x=L_y=L_\lambda=0$。
- **二重积分**：
  - 直角坐标：“后积先定限，限内画条线，先交写下限，后交写上限”（交换次序必先画图）。
  - 极坐标：$x=r\cos\theta, y=r\sin\theta, dxdy = r\,dr\,d\theta$（⚠️ **必乘 $r$**）。
  - **三大高频圆域**：$x^2+y^2\le R^2 \Rightarrow 0\le r\le R,\ 0\le\theta\le 2\pi$；$x^2+y^2\le 2ax \Rightarrow 0\le r\le 2a\cos\theta,\ -\frac{\pi}{2}\le\theta\le\frac{\pi}{2}$；$x^2+y^2\le 2ay \Rightarrow 0\le r\le 2a\sin\theta,\ 0\le\theta\le\pi$。
  - 对称性：关于 $y$ 轴对称看 $x$ 的奇偶性；关于 $x$ 轴对称看 $y$ 的奇偶性（奇零偶倍）。

---

## 模块七：无穷级数 ★★

- **必要条件**：$\lim_{n\to\infty} u_n \neq 0 \Rightarrow$ **必发散**。
- **两大基准**：几何级数 $\sum aq^n$（$|q|<1$ 收敛，和 $\frac{a}{1-q}$）；$p$-级数 $\sum\frac{1}{n^p}$（$p>1$ 收敛，$p\le 1$ 发散，调和级数 $\sum\frac{1}{n}$ 发散）。
- **正项判别法**：含 $n!, a^n$ 用**比值法** $\rho=\lim\frac{u_{n+1}}{u_n}$；含 $(\cdots)^n$ 用**根值法** $\rho=\lim\sqrt[n]{u_n}$（$<1$ 收，$>1$ 发）；分式/等价无穷小用**比较法极限形式**。
- **交错级数**：莱布尼茨判别法（$u_n$ 单减且趋于 0 $\Rightarrow$ 收敛）；加绝对值收敛叫绝对收敛，否则叫条件收敛。
- **幂级数收敛域三步法**：① 求 $R=\frac{1}{\lim|a_{n+1}/a_n|}$（缺项直接对通项用 $\lim|u_{n+1}(x)/u_n(x)|<1$）；② 写收敛区间；③ **单独检验左右端点**。
- **8 个必背麦克劳林展开式**：
  - $\frac{1}{1-x}=\sum_{n=0}^\infty x^n,\ x\in(-1,1)$；　$\frac{1}{1+x}=\sum_{n=0}^\infty (-1)^n x^n,\ x\in(-1,1)$
  - $e^x=\sum_{n=0}^\infty \frac{x^n}{n!},\ x\in\mathbb{R}$
  - $\sin x=\sum_{n=0}^\infty (-1)^n\frac{x^{2n+1}}{(2n+1)!},\ x\in\mathbb{R}$；　$\cos x=\sum_{n=0}^\infty (-1)^n\frac{x^{2n}}{(2n)!},\ x\in\mathbb{R}$
  - $\ln(1+x)=\sum_{n=1}^\infty (-1)^{n-1}\frac{x^n}{n},\ x\in(-1,1]$
  - $\arctan x=\sum_{n=0}^\infty (-1)^n\frac{x^{2n+1}}{2n+1},\ x\in[-1,1]$；　$(1+x)^\alpha=1+\alpha x+\frac{\alpha(\alpha-1)}{2!}x^2+\cdots,\ x\in(-1,1)$

---

## 模块八：线性代数 ★★★

- **行列式口诀**：**“转置不变，互换变号，公因提一行，倍加值不变，两行成比例值为零。”** 本行×本行代数余子式=$D$，本行×异行代数余子式=$0$；副对角线三角 $=(-1)^{n(n-1)/2}\prod$ 副对角线；范德蒙德 $=\prod_{1\le j<i\le n}(x_i-x_j)$。
- **矩阵核心公式**：
  - **穿脱原则**：$(AB)^T=B^TA^T$，$(AB)^{-1}=B^{-1}A^{-1}$，$(AB)^*=B^*A^*$。
  - **数乘行列式**：$|kA|=k^n|A|$（$n$ 阶）；$|AB|=|A||B|$；$|A^{-1}|=|A|^{-1}$。
  - **伴随矩阵**：$AA^*=A^*A=|A|E$，$A^{-1}=\frac{1}{|A|}A^*$，$|A^*|=|A|^{n-1}$。
  - **矩阵方程**：$AX=B\Rightarrow X=A^{-1}B$；$XA=B\Rightarrow X=BA^{-1}$；$AXB=C\Rightarrow X=A^{-1}CB^{-1}$。
  - **二阶求逆（主对调、副变号、除行列式）**：$\begin{pmatrix}a&b\\c&d\end{pmatrix}^{-1}=\frac{1}{ad-bc}\begin{pmatrix}d&-b\\-c&a\end{pmatrix}$。
  - **高阶求逆与秩**：$(A\mid E)\xrightarrow{\text{只做行变换}}(E\mid A^{-1})$；行阶梯形非零行行数 $=r(A)$。
- **线性方程组解的判定**（未知数 $n$，增广矩阵 $\bar{A}=(A\mid b)$）：
  - 齐次 $Ax=0$：$r(A)=n\Leftrightarrow$ 只有零解；$r(A)<n\Leftrightarrow$ 有非零解（基础解系含 $n-r(A)$ 个解向量）。
  - 非齐次 $Ax=b$：$r(A)<r(\bar{A})\Leftrightarrow$ 无解；$r(A)=r(\bar{A})=n\Leftrightarrow$ 唯一解；$r(A)=r(\bar{A})<n\Leftrightarrow$ 无穷多解（通解 = 齐通 + 特解）。

---

## 模块九：概率论初步 ★★

- **排列组合**：$A_n^m=\frac{n!}{(n-m)!}$，$C_n^m=\frac{n!}{m!(n-m)!}$，$C_n^m=C_n^{n-m}$，$C_n^0=C_n^n=1$。
- **事件与概率**：德摩根律 $\overline{A\cup B}=\bar{A}\cap\bar{B},\ \overline{A\cap B}=\bar{A}\cup\bar{B}$；$P(A\cup B)=P(A)+P(B)-P(AB)$；$P(A-B)=P(A)-P(AB)$；$P(B|A)=\frac{P(AB)}{P(A)}$；**独立 $\Leftrightarrow P(AB)=P(A)P(B)$**；全概率 $P(B)=\sum P(A_i)P(B|A_i)$；贝叶斯 $P(A_k|B)=\frac{P(A_k)P(B|A_k)}{P(B)}$。
- **归一性与分布函数**：$\sum p_i=1$ 或 $\int_{-\infty}^{+\infty} f(x)dx=1$；$F(x)=P(X\le x)$，$f(x)=F'(x)$。
- **六大常见分布全表**：

| 分布与记号 | 分布律 / 概率密度 | $E(X)$ | $D(X)$ |
| :--- | :--- | :---: | :---: |
| 0-1 分布 $B(1,p)$ | $P(X=1)=p,\ P(X=0)=1-p$ | $p$ | $p(1-p)$ |
| 二项分布 $B(n,p)$ | $P(X=k)=C_n^k p^k(1-p)^{n-k}$ | $np$ | $np(1-p)$ |
| 泊松分布 $P(\lambda)$ | $P(X=k)=\frac{\lambda^k}{k!}e^{-\lambda}$ | $\lambda$ | $\lambda$ |
| 均匀分布 $U(a,b)$ | $f(x)=\frac{1}{b-a}\ (a<x<b)$ | $\frac{a+b}{2}$ | $\frac{(b-a)^2}{12}$ |
| 指数分布 $E(\lambda)$ | $f(x)=\lambda e^{-\lambda x}\ (x>0)$ | $\frac{1}{\lambda}$ | $\frac{1}{\lambda^2}$ |
| 正态分布 $N(\mu,\sigma^2)$ | $f(x)=\frac{1}{\sqrt{2\pi}\sigma}e^{-\frac{(x-\mu)^2}{2\sigma^2}}$（标准化 $Z=\frac{X-\mu}{\sigma}$） | $\mu$ | $\sigma^2$ |

- **期望与方差性质**：$D(X)=E(X^2)-[E(X)]^2$；$E(aX+b)=aE(X)+b$；**$D(aX+b)=a^2 D(X)$**；独立时 **$D(X\pm Y)=D(X)+D(Y)$**（无论加减都相加！）；$\text{Cov}(X,Y)=E(XY)-E(X)E(Y)$。

---

## 🚫 考前必看 12 大“丢分重灾区”避坑清单

1. **sec / csc 别记反**：$\sec x = 1/\cos x$，$\csc x = 1/\sin x$。
2. **单侧极限别忘分左右**：$e^{1/x}$、$\arctan(1/x)$、$|x|/x$ 在 $x\to 0$ 时左右极限不同。
3. **等价无穷小**：加减法中切忌盲目替换，尤其是替换后同阶项抵消为 0 时。
4. **洛必达法则**：每次求导前必须先检查是否为 $0/0$ 或 $\infty/\infty$。
5. **参数方程二阶导**：分子对 $t$ 求导后，别漏除以 $x'(t)$。
6. **不定积分**：漏写 $+C$ 必扣分；换元法别忘回代 $x$；$\int\frac{1}{\sqrt{a^2-x^2}}dx=\arcsin\frac{x}{a}+C$ 前面没有 $\frac{1}{a}$。
7. **隐函数偏导**：$-\frac{F_x}{F_z}$ 前面的负号别丢。
8. **二重积分极坐标**：$dxdy = r\,dr\,d\theta$，别漏乘 $r$。
9. **幂级数收敛域**：求完收敛半径后，必须单独检验左右两个端点。
10. **矩阵数乘行列式**：$|kA| = k^n|A|$，不是 $k|A|$。
11. **初等变换求逆**：只能做行变换，不能行列混用；矩阵方程注意左乘右乘顺序。
12. **方差运算**：独立时 $D(X-Y)=D(X)+D(Y)$，中间是加号不是减号！
