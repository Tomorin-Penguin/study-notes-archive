# DG 系列符号与约定

> 本文件作为整个 DG 系列（含 `DG-I` 及后续阶段）的统一符号基准，供讲义生成与人工核验共同参照。若某期讲义因对照特定文献而临时采用不同约定，须在该期开头显式声明差异，不改动本基准。

## 1. 自然单位与基本常数
- 默认采用自然单位制 $\hbar = c = 1$（涉及热力学温度对照时取 $k_B = 1$）；引力常数 $G_N$（或 $16\pi G_N$）在作用量与表面荷中显式保留，便于核对系数与量纲。

## 2. 度规符号差与指标约定
- **度规符号差**：统一采用 **Mostly-Plus** 约定 $(-, +, \dots, +)$（二维为 $(-,+)$，四维为 $(-,+,+,+)$）。
- **指标类型（严格区分，不混用）**：
  - 时空坐标指标：希腊字母 $\mu, \nu, \rho, \sigma, \dots$
  - 局域正交标架（Lorentz）指标：拉丁字母前段 $a, b, c, d, \dots$，平直度规 $\eta_{ab} = \mathrm{diag}(-1, +1, \dots, +1)$
  - 超曲面 / 边界内禀指标：拉丁字母中段 $i, j, k, \dots$
- **求和约定**：重复出现的上下指标默认遵循 Einstein 求和约定。

## 3. 曲率、联络与超曲面约定
> 本系列采用如下显式公式约定；对照 Carroll、Wald、MTW 等教材时，请注意各家 Riemann 指标顺序与符号存在差异，需按各自公式逐条核对。

- **Christoffel 符号**：
  $$\Gamma^\rho_{\mu\nu} = \frac{1}{2} g^{\rho\sigma}\big(\partial_\mu g_{\nu\sigma} + \partial_\nu g_{\mu\sigma} - \partial_\sigma g_{\mu\nu}\big)$$
- **Riemann 曲率张量**：
  $$R^\rho{}_{\sigma\mu\nu} = \partial_\mu \Gamma^\rho_{\nu\sigma} - \partial_\nu \Gamma^\rho_{\mu\sigma} + \Gamma^\rho_{\mu\lambda}\Gamma^\lambda_{\nu\sigma} - \Gamma^\rho_{\nu\lambda}\Gamma^\lambda_{\mu\sigma}$$
  对应协变导数对易子 $[\nabla_\mu, \nabla_\nu] V^\rho = R^\rho{}_{\sigma\mu\nu} V^\sigma$（无挠情形）。
- **Ricci 张量与标量曲率**：$R_{\mu\nu} = R^\rho{}_{\mu\rho\nu}$，$R = g^{\mu\nu} R_{\mu\nu}$；Einstein 场方程 $G_{\mu\nu} + \Lambda g_{\mu\nu} = 8\pi G_N T_{\mu\nu}$。
- **超曲面与 GHY 边界项**：
  - 设超曲面嵌入切基为 $e_i{}^\mu = \frac{\partial x^\mu}{\partial y^i}$，外指单位法向量 $n^\mu$ 满足 $n_\mu n^\mu = \varepsilon$（类时边界 $\varepsilon = +1$，类空边界 $\varepsilon = -1$）。
  - 诱导度规与投影张量：$h_{ij} = e_i{}^\mu e_j{}^\nu g_{\mu\nu}$，$h_{\mu\nu} = g_{\mu\nu} - \varepsilon n_\mu n_\nu$。
  - 外曲率：$K_{\mu\nu} = h_\mu{}^\alpha h_\nu{}^\beta \nabla_\alpha n_\beta$，$K_{ij} = e_i{}^\mu e_j{}^\nu K_{\mu\nu} = e_i{}^\mu e_j{}^\nu \nabla_\mu n_\nu$，$K = h^{ij} K_{ij}$。
  - 带边界引力作用量（一般 $d \ge 3$ 维；在 DG-I-07 与 DG-I-13 中以平直半空间及 $\text{AdS}_2$ 截断为基准校验符号）：
    $$S = \frac{1}{16\pi G_N}\int_M \sqrt{-g}(R - 2\Lambda)\,d^d x + \frac{1}{8\pi G_N}\int_{\partial M} \varepsilon \sqrt{|h|} K\,d^{d-1}x$$

## 4. 微分形式、标架与 Hodge 星
- **$p$-形式展开、楔积与反对称化**：
  $$\omega = \frac{1}{p!}\omega_{\mu_1\dots\mu_p}\, dx^{\mu_1}\wedge\dots\wedge dx^{\mu_p}$$
  反对称括号带归一化因子 $1/p!$，例如 $T_{[\mu\nu]} = \frac{1}{2}(T_{\mu\nu} - T_{\nu\mu})$；$p$-形式 $\alpha$ 与 $q$-形式 $\beta$ 的楔积分量约定为
  $$(\alpha \wedge \beta)_{\mu_1\dots\mu_{p+q}} = \frac{(p+q)!}{p!\,q!}\,\alpha_{[\mu_1\dots\mu_p}\beta_{\mu_{p+1}\dots\mu_{p+q}]}$$
- **外微分与协变导数分工**：
  - 外微分：$(d\omega)_{\mu_0\mu_1\dots\mu_p} = (p+1)\partial_{[\mu_0}\omega_{\mu_1\dots\mu_p]}$，$d^2 = 0$。
  - $\nabla_\mu$ 专指时空张量上的 Levi-Civita 协变导数；$D$ 专指标架/规范张量形式上的协变外微分（例如 $De^a = de^a + \omega^a{}_b \wedge e^b$，$D^2 \neq 0$ 给出曲率项）。
- **内乘与 Cartan 魔术公式**：
  $$(\iota_X \omega)_{\mu_2\dots\mu_p} = X^{\mu_1}\omega_{\mu_1\mu_2\dots\mu_p}, \qquad \mathcal{L}_X \omega = d(\iota_X \omega) + \iota_X(d\omega)$$
- **体积形式与 Levi-Civita 张量**：
  $$\epsilon = \sqrt{|g|}\, dx^0 \wedge dx^1 \wedge \dots \wedge dx^{d-1}, \qquad \epsilon_{01\dots(d-1)} = +\sqrt{|g|}$$
  用度规升指标后，在洛伦兹 Mostly-Plus 符号差（$\det g < 0$）下有 $\epsilon^{01\dots(d-1)} = -\frac{1}{\sqrt{|g|}}$；在欧氏符号差（$\det g_E > 0$）下有 $\epsilon^{01\dots(d-1)} = +\frac{1}{\sqrt{g_E}}$。
- **Hodge 星**：
  $$(*\omega)_{\mu_{p+1}\dots\mu_d} = \frac{1}{p!}\,\omega^{\mu_1\dots\mu_p}\,\epsilon_{\mu_1\dots\mu_p\mu_{p+1}\dots\mu_d}$$
  在洛伦兹符号差 $(-,+,\dots,+)$ 下，$*^2 \omega = (-1)^{p(d-p)+1}\omega$；在欧氏符号差下，$*^2 \omega = (-1)^{p(d-p)}\omega$。
- **标架与 Cartan 结构方程**：
  $$g_{\mu\nu} = \eta_{ab} e^a_\mu e^b_\nu, \qquad T^a = de^a + \omega^a{}_b \wedge e^b, \qquad R^a{}_b = d\omega^a{}_b + \omega^a{}_c \wedge \omega^c{}_b$$

## 5. 协变相空间与变分双复形（Iyer–Wald / Harlow–Wu 约定）
- **双复形对易规则**：场空间外微分 $\delta$ 与时空外微分 $d$ 默认**交换**（$[\delta, d] = 0$）；对场无关生成元 $\xi$（$\delta\xi = 0$），$[\delta, \iota_\xi] = 0$。
- **辛势与预辛流**：在 $d$ 维时空中，$L$ 为 $d$-形式，$\Theta$ 与 $\omega$ 为 $(d-1)$-形式：
  $$\delta L = E\cdot \delta\phi + d\Theta(\phi, \delta\phi), \qquad \omega(\phi; \delta_1\phi, \delta_2\phi) = \delta_1 \Theta(\phi, \delta_2\phi) - \delta_2 \Theta(\phi, \delta_1\phi)$$
- **Noether 荷与哈密顿量变分**：$J_\xi$ 为 $(d-1)$-形式，$Q_\xi$ 为 $(d-2)$-形式：
  $$J_\xi = \Theta(\phi, \mathcal{L}_\xi\phi) - \iota_\xi L \approx dQ_\xi, \qquad \not\delta H_\xi = \int_{\partial\Sigma} \big(\delta Q_\xi - \iota_\xi \Theta(\phi, \delta\phi)\big)$$
  其中 $\approx$ 表示在壳（on-shell）成立。
- **可积性条件**：若在边界 $\partial\Sigma$ 上存在 $(d-2)$-形式 $B_\xi$（或 $(d-1)$-形式 $B$ 满足 $B_\xi = \iota_\xi B$）与 $(d-3)$-形式 $Y$，使得 $\iota_\xi \Theta \approx \delta B_\xi + dY$，则表面荷可积为 $H_\xi = \int_{\partial\Sigma}(Q_\xi - B_\xi)$。
