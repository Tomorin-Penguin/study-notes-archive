# BH 系列符号与约定

> 本文件作为整个 BH 系列（含 `BH-I` 及后续阶段）的统一符号基准，供讲义生成与人工核验共同参照。若某期讲义因对照特定文献而临时采用不同约定，须在该期开头显式声明差异，不改动本基准。

## 1. 自然单位与基本常数
- 默认采用 $\hbar = c = k_B = 1$；牛顿引力常数 $G_N$ 显式保留（例如四维 $r_s = 2G_N M$、$S = \frac{A}{4G_N}$、$T_H = \frac{1}{8\pi G_N M}$），仅在讨论量子效应恢复量纲时显式写出 $\hbar$ 与 $\ell_P = \sqrt{G_N \hbar}$。

## 2. 度规符号差与曲率约定
> 本系列采用如下显式公式约定；对照 Carroll、Wald、MTW 等教材时，请注意各家 Riemann 指标顺序与符号存在差异，需按各自公式逐条核对。

- **度规符号差**：统一采用 **Mostly-Plus** 约定 $(-, +, +, +)$（一般 $d$ 维为 $(-, +, \dots, +)$）。
- **曲率与场方程**：
  - $[\nabla_\mu, \nabla_\nu] V^\rho = R^\rho{}_{\sigma\mu\nu} V^\sigma$，$R_{\mu\nu} = R^\rho{}_{\mu\rho\nu}$，$R = g^{\mu\nu} R_{\mu\nu}$。
  - Einstein 方程（$d \ge 3$ 维）：$G_{\mu\nu} + \Lambda g_{\mu\nu} = 8\pi G_N T_{\mu\nu}$；在 $\text{AdS}_d$（$d \ge 3$）中，$\Lambda = -\frac{(d-1)(d-2)}{2L^2}$，$L$ 为 $\text{AdS}$ 曲率半径。
  - 注：在 $d = 2$ 时纯 Einstein–Hilbert 项为拓扑不变量，$\text{AdS}_2$ 不能由纯二维 Einstein 引力实现，需通过 dilaton/JT 引力或高维近视界 Kaluza–Klein 约化获得。

## 3. 典型黑洞坐标与视界记号
- **静球对称度规**：$ds^2 = -f(r)\,dt^2 + \frac{dr^2}{f(r)} + r^2 d\Omega_{d-2}^2$。
  - 四维 Schwarzschild：$f(r) = 1 - \frac{r_s}{r}$，$r_s = 2G_N M$。
  - 一般 $d \ge 4$ 维 $\text{AdS}_d$–Schwarzschild：$f(r) = 1 + \frac{r^2}{L^2} - \frac{\mu}{r^{d-3}}$，其中 $\mu = \frac{16\pi G_N M}{(d-2)\Omega_{d-2}}$（$\Omega_{d-2}$ 为单位 $(d-2)$-球面面积；$d = 4$ 时 $\Omega_2 = 4\pi$，故 $\mu = 2G_N M$）。
- **乌龟坐标与 Eddington–Finkelstein 坐标**：
  - 乌龟坐标：$dr_* = \frac{dr}{f(r)}$（四维 Schwarzschild 为 $r_* = r + r_s \ln\left|\frac{r}{r_s} - 1\right|$）。
  - 入向（advanced）与出向（retarded）类光坐标：$v = t + r_*$，$u = t - r_*$。
- **Kruskal–Szekeres 坐标**：
  - 外部区域（第 I 象限）：$U = -e^{-\kappa u}$，$V = +e^{+\kappa v}$（其中四维 Schwarzschild 的 $\kappa = \frac{1}{2r_s} = \frac{1}{4G_N M}$）。
- **表面引力 $\kappa$ 与归一化区分**：
  - 对未来指向视界 Killing 向量 $\chi^\mu$，在视界 $\mathcal{H}$ 上定义 $\chi^\nu \nabla_\nu \chi^\mu = \kappa \chi^\mu$。
  - **渐近平直时空**：按无穷远处 $\chi^2 \to -1$ 固定归一化。
  - **渐近 $\text{AdS}$ 时空**：由于 $\chi = \partial_t$ 在无穷远有 $\chi^2 = -f(r) \to -\infty$，不能归一化为 $-1$，而是按共形边界标准时间 $t$ 固定归一化（等价于直接通过欧氏消除锥奇点定出温度）；在上述静态度规中均有 $\kappa = \frac{|f'(r_h)|}{2}$、$T = \frac{|f'(r_h)|}{4\pi}$。

## 4. 弯曲时空量子场与 Rindler / Hawking 记号
- **正频约定**：关于时间坐标 $t$ 的正频模式取 $e^{-i\omega t}$（$\omega > 0$）。
- **Bogoliubov 变换**（索引约定：$j$ 标示新基底模式，$i$ 标示旧基底模式）：
  $$\tilde{u}_j = \sum_i \big(\alpha_{ji} u_i + \beta_{ji} u_i^*\big), \qquad \tilde{a}_j = \sum_i \big(\alpha_{ji}^* a_i - \beta_{ji}^* a_i^\dagger\big)$$
  旧真空中测得新模式 $j$ 的粒子数期望值为 $\sum_i |\beta_{ji}|^2$。

## 5. 欧氏引力与热力学约定
- **Wick 转动**：欧氏时间 $\tau = i t$（即 $t = -i\tau$），欧氏时间周期 $\beta = \frac{1}{T} = \frac{2\pi}{\kappa}$。
- **欧氏引力作用量（含 GHY 边界项与背景减除）**：
  $$I_E = -\frac{1}{16\pi G_N}\int_M \sqrt{g_E}(R - 2\Lambda)\,d^d x - \frac{1}{8\pi G_N}\int_{\partial M} \sqrt{h_E}\,(K - K_0)\,d^{d-1}x$$
  其中外指单位法向量 $n^\mu$ 给出外曲率迹 $K = h^{ij}\nabla_i n_j$，$K_0$ 为同边界诱导度规（且匹配局域固有温度 $\beta_{\text{local}} = \beta\sqrt{f(r_0)}$）的参考背景外曲率迹；BH-I-14 的黑洞熵推导严格依赖该符号与减除规则。
- **热力学关系**：鞍点近似下 $Z(\beta) \approx e^{-I_E}$，自由能 $F = \frac{I_E}{\beta}$，内能 $E = \frac{\partial I_E}{\partial \beta}$，熵 $S = \left(\beta \frac{\partial}{\partial \beta} - 1\right) I_E$。

## 6. 二维引力补充约定（衔接 DG-I 与 BH-II）
- **二维牛顿常数与 dilaton 场**：二维引力中 $G_2$ 无量纲；线性 dilaton 记为 $\Phi$（对照 CGHS 或高维球面约化文献时常见指数记号 $\Phi = e^{-2\phi}$，按需注明对应关系）。
- **欧氏 JT 引力作用量（$\text{AdS}_2$ 曲率半径取 $L = 1$）**：
  $$I_E^{\text{JT}} = -\frac{\Phi_0}{16\pi G_2}\!\left(\int_M \sqrt{g_E}\,R + 2\int_{\partial M}\sqrt{h_E}\,K\right) - \frac{1}{16\pi G_2}\int_M \sqrt{g_E}\,\Phi(R + 2) - \frac{1}{8\pi G_2}\int_{\partial M}\sqrt{h_E}\,\Phi(K - 1)$$
- **一般引力理论的 Wald 熵公式**：
  $$S_{\text{Wald}} = -2\pi \int_{\mathcal{H}} \frac{\partial \mathcal{L}}{\partial R_{\mu\nu\rho\sigma}}\,\epsilon_{\mu\nu}\epsilon_{\rho\sigma}\, d\Sigma$$
  其中 $\epsilon_{\mu\nu}$ 为分叉视界 $\mathcal{H}$ 的双法向反对称张量（$\epsilon_{\mu\nu}\epsilon^{\mu\nu} = -2$）；应用到四维 EH 给出 $S = \frac{A}{4G_N}$，应用到 JT 引力给出视界熵 $S_{\text{JT}} = \frac{\Phi_0 + \Phi_h}{4G_2}$。
