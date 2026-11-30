# QFT 系列符号与约定

> 本文件作为整个 QFT 系列（含 `QFT-I` 及后续 CFT 阶段）的统一符号基准。本系列采用如下显式公式（Mostly-Plus 体系）；对照 Peskin & Schroeder、Weinberg 等教材时，请按各自符号逐条转换核对。若某期讲义临时切换约定，须在当期开头显式声明差异。

## 1. 自然单位与度规符号差
- **自然单位**：默认 $\hbar = c = k_B = 1$。
- **度规符号差**：统一采用 **Mostly-Plus** 约定 $\eta_{\mu\nu} = \mathrm{diag}(-1, +1, +1, +1)$（一般 $d$ 维为 $(-, +, \dots, +)$）。
  - 四动量内积：$p \cdot x = -\omega t + \mathbf{p}\cdot\mathbf{x}$；在壳条件 $p^2 = -\omega^2 + \mathbf{p}^2 = -m^2$，单粒子能量 $E_{\mathbf{k}} = \sqrt{\mathbf{k}^2 + m^2}$。
  - 四维 Levi-Civita 张量：$\epsilon_{0123} = +1$，升指标后 $\epsilon^{0123} = -1$。

## 2. 傅里叶变换与标量场作用量
- **傅里叶变换**：
  $$\phi(x) = \int \frac{d^d k}{(2\pi)^d}\, e^{ik\cdot x}\tilde{\phi}(k), \qquad \tilde{\phi}(k) = \int d^d x\, e^{-ik\cdot x}\phi(x)$$
  正频平面波对应 $e^{-i\omega t}$（$\omega > 0$）。
- **实标量场拉格朗日密度**：
  $$\mathcal{L} = -\frac{1}{2}(\partial_\mu \phi)(\partial^\mu \phi) - \frac{1}{2}m^2\phi^2 - \frac{\lambda}{4!}\phi^4$$
  欧氏时间 $\tau = it$（$t = -i\tau$），洛伦兹权重 $e^{iS}$ 转为欧氏权重 $e^{-S_E}$，其中 $S_E = \int d^d x_E \left[\frac{1}{2}(\partial_\mu\phi)^2 + \frac{1}{2}m^2\phi^2 + V(\phi)\right]$。

## 3. 生成泛函与自由标量传播子总表
- **生成泛函与有效作用量**：
  $$Z[J] = \int \mathcal{D}\phi\, \exp\!\left(i S[\phi] + i\int d^d x\, J(x)\phi(x)\right) = e^{i W[J]}, \qquad \Gamma[\phi_{\text{cl}}] = W[J] - \int d^d x\, J(x)\phi_{\text{cl}}(x)$$
  其中 $\phi_{\text{cl}}(x) = \frac{\delta W}{\delta J(x)}$。
- **自由标量传播子总表（均在上述傅里叶与 Mostly-Plus 约定下）**：
  - **Wightman 函数**：$G_>(x) = \langle 0|\phi(x)\phi(0)|0\rangle$，$G_<(x) = \langle 0|\phi(0)\phi(x)|0\rangle$，动量空间 $G_>(k) = 2\pi\,\theta(\omega)\delta(k^2 + m^2)$。
  - **Feynman 传播子**：$G_F(x-y) = \langle 0|T\,\phi(x)\phi(y)|0\rangle$，动量空间
    $$G_F(k) = \frac{-i}{k^2 + m^2 - i\epsilon} = \frac{+i}{\omega^2 - E_{\mathbf{k}}^2 + i\epsilon}$$
  - **推迟 / 超前格林函数**：$G_R(x) = -i\theta(t)\langle[\phi(x),\phi(0)]\rangle$，$G_A(x) = +i\theta(-t)\langle[\phi(x),\phi(0)]\rangle$，满足 $(-\partial_t^2 + \nabla^2 - m^2)G_{R/A}(x) = \delta^{(d)}(x)$，动量空间
    $$G_R(\omega, \mathbf{k}) = \frac{1}{(\omega + i\epsilon)^2 - E_{\mathbf{k}}^2}, \qquad G_A(\omega, \mathbf{k}) = \frac{1}{(\omega - i\epsilon)^2 - E_{\mathbf{k}}^2}$$
    （$\omega > 0$ 时 $\mathrm{Im}\,G_R(\omega, \mathbf{k}) < 0$）。
  - **对称（Keldysh）关联函数**：$G_K(x) = -i\langle\{\phi(x),\phi(0)\}\rangle_\beta$。
  - **欧氏传播子**：$G_E(k_E) = \frac{1}{k_E^2 + m^2}$。

## 4. 旋量、规范场与反常约定（Mostly-Plus 适配）
- **四维 Clifford 代数与 Dirac 作用量**：
  $$\{\gamma^\mu, \gamma^\nu\} = -2\eta^{\mu\nu}, \qquad (\gamma^0)^2 = +1,\quad (\gamma^0)^\dagger = +\gamma^0,\quad (\gamma^i)^\dagger = -\gamma^i$$
  - Dirac 伴随：$\bar{\psi} = \psi^\dagger \gamma^0$（使 $\bar{\psi}\psi$ 为厄米标量）。
  - Dirac 拉格朗日密度：$\mathcal{L}_{\text{Dirac}} = i\bar{\psi}\gamma^\mu \partial_\mu \psi - m\bar{\psi}\psi$。
  - 手征矩阵：$\gamma^5 = i\gamma^0\gamma^1\gamma^2\gamma^3$，满足 $(\gamma^5)^2 = +1$、$(\gamma^5)^\dagger = \gamma^5$、$\{\gamma^5, \gamma^\mu\} = 0$。
- **规范场与协变导数**：
  - Abelian：$D_\mu = \partial_\mu - i q A_\mu$，$F_{\mu\nu} = \partial_\mu A_\nu - \partial_\nu A_\mu$，$\mathcal{L}_{\text{Maxwell}} = -\frac{1}{4}F_{\mu\nu}F^{\mu\nu}$；对偶场强 $\tilde{F}^{\mu\nu} = \frac{1}{2}\epsilon^{\mu\nu\rho\sigma}F_{\rho\sigma}$。
  - Non-Abelian：$D_\mu = \partial_\mu - i g A_\mu^a T^a$，$[T^a, T^b] = i f^{abc} T^c$，$F_{\mu\nu}^a = \partial_\mu A_\nu^a - \partial_\nu A_\mu^a + g f^{abc} A_\mu^b A_\nu^c$，$\mathcal{L}_{\text{YM}} = -\frac{1}{4} F_{\mu\nu}^a F^{a\mu\nu}$。
- **二维 Weyl（迹）反常基准**：在洛伦兹 Mostly-Plus 与 DG 系列相同曲率符号（二维球面 $R > 0$、$\text{AdS}_2$ $R < 0$）下，能量动量张量定义为 $T_{\mu\nu} = -\frac{2}{\sqrt{-g}}\frac{\delta S}{\delta g^{\mu\nu}}$，二维 Weyl 反常取 $\langle T^\mu{}_\mu\rangle = \frac{c}{24\pi} R$（$c$ 为中心荷，自由实标量场 $c = 1$）；切换欧氏符号 $T^{\text{E}}_{\mu\nu} = +\frac{2}{\sqrt{g_E}}\frac{\delta S_E}{\delta g^{\mu\nu}}$ 时在当期显式标出对应符号。

## 5. 有限温与实时热场论记号
- **逆温度与 Matsubara 频率**：$\beta = 1/T$；玻色子 $\omega_n = \frac{2\pi n}{\beta}$，费米子 $\omega_n = \frac{(2n+1)\pi}{\beta}$（$n \in \mathbb{Z}$）。
- **KMS 条件与费米负号来源**：
  - 对**不带额外统计符号**的热 Wightman 函数 $G_>(t) = \langle\mathcal{O}_1(t)\mathcal{O}_2(0)\rangle_\beta$ 与 $G_<(t) = \langle\mathcal{O}_2(0)\mathcal{O}_1(t)\rangle_\beta$，由算符热迹的循环性 $\mathrm{Tr}(AB) = +\mathrm{Tr}(BA)$ 恒有（玻色与费米算符皆同）：
    $$G_>(t - i\beta) = G_<(t)$$
  - 若采用**带统计符号**的 lesser 关联函数定义 $G^>(t) \equiv \langle\mathcal{O}(t)\mathcal{O}^\dagger(0)\rangle_\beta$、$G^<(t) \equiv \pm\langle\mathcal{O}^\dagger(0)\mathcal{O}(t)\rangle_\beta$（玻色取 $+$，费米取 $-$），则有 $G^>(t - i\beta) = \pm G^<(t)$；等价地，虚时排序热格林函数 $\mathcal{G}(\tau) = \langle T_\tau \mathcal{O}(\tau)\mathcal{O}^\dagger(0)\rangle_\beta$ 在 $-\beta < \tau < 0$ 上满足周期/反周期条件 $\mathcal{G}(\tau + \beta) = \pm\mathcal{G}(\tau)$（玻色取 $+$，费米取 $-$）。
- **Keldysh 基与涨落–耗散定理（FDT）**：
  - 旋转基：$\phi_r = \frac{1}{2}(\phi_1 + \phi_2)$，$\phi_a = \phi_1 - \phi_2$。
  - 在第 3 节 $G_R, G_K$ 定义下，玻色子 FDT 为：
    $$G_K(\omega, \mathbf{k}) = 2i\,\coth\!\left(\frac{\beta\omega}{2}\right)\,\mathrm{Im}\,G_R(\omega, \mathbf{k})$$

## 6. 二维场论与二维引力补充约定
- **二维光锥坐标**：$x^\pm = t \pm x$，$\partial_\pm = \frac{1}{2}(\partial_t \pm \partial_x)$，平直度规 $ds^2 = -dt^2 + dx^2 = -dx^+ dx^-$。
- **二维 Levi-Civita 张量与旋量**：$\epsilon_{01} = +1$，$\epsilon^{01} = -1$；二维 Clifford 代数 $\{\gamma^\mu, \gamma^\nu\} = -2\eta^{\mu\nu}$ 下可取实 Majorana 基，手征矩阵 $\gamma^5 = \gamma^0\gamma^1$ 满足 $(\gamma^5)^2 = +1$、$\{\gamma^5, \gamma^\mu\} = 0$。
- **二维欧氏复坐标（衔接 QFT-II / CFT）**：$z = \tau + ix$，$\bar{z} = \tau - ix$，$ds_E^2 = dz\,d\bar{z}$，全纯与反全纯能动张量分量记为 $T(z) \equiv -2\pi T_{zz}$、$\bar{T}(\bar{z}) \equiv -2\pi T_{\bar{z}\bar{z}}$。
