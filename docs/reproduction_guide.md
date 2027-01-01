# 复现过程详解（公式 → Notebook 代码映射）

本项目只有 **一个复现入口**：`notebooks/photosynthesis_qutip_reproduction.ipynb`。
Notebook 的第 0 个代码单元包含全部模型和分析函数，后续四个代码单元分别对应
论文 4.1、4.2、4.3 和第 5 章。

## 1. 理论链条

论文推导路线为：

1. 密度算符与约化密度算符（2.1）→ 时间演化算符与三大绘景（2.2–2.3）→
   von Neumann 方程（2.4）；
2. Born–Markov 近似得到 Redfield 方程（2.5），再经旋波近似得到
   Lindblad（GKSL）主方程（2.6）：
   `dρ/dt = -i[H_eff, ρ] + Σ_k (A_k ρ A_k† - 1/2 {A_k† A_k, ρ})`；
3. 二能级 Spin-Boson 模型（3.1–3.2）→ 环境关联函数单边傅里叶变换得到
   谱密度与温度依赖的跃迁率（3.3）；
4. 四能级推广（3.4）与 FMO 约化模型（3.5，表 1）。

QuTiP 的 `mesolve` 直接求解 Lindblad 主方程，`c_ops` 对应各跃迁/退相干通道的
`sqrt(Γ)·A`。

## 2. 二能级模型（第 4 章）

### 2.1 哈密顿量与本征量

| 论文公式 | Notebook 中的实现 |
|---|---|
| H_S = εσ_z + Δσ_x（式 3.1.1） | `TwoLevelSystem.H_S` |
| Ω = 2√(ε²+Δ²)（式 3.3.25） | `TwoLevelSystem.Omega` |
| θ = arctan(Δ/ε)，权重 sin²θ | `theta`、`sin2_theta` |
| 本征态与跃迁算符（式 3.3.37） | `psi_plus/minus`、`sigma_*_eigen` |

参数：ε = 50、Δ = 100 cm⁻¹，Ω = 223.607 cm⁻¹，sin²θ = 0.8。

### 2.2 谱密度与跃迁率

Drude–Lorentz 谱：`J(ω) = 2λγω/(ω²+γ²)`，γ = 53.08 cm⁻¹。
Bose 占据数：`N(Ω) = 1/(exp(Ωβ)-1)`，T = 300 K。

- `gamma_minus = sin²θ · 2π · J(Ω) · (N+1)`：弛豫；
- `gamma_plus = sin²θ · 2π · J(Ω) · N`：激发；
- `c_ops = [sqrt(gamma_minus)|−⟩⟨+|, sqrt(gamma_plus)|+⟩⟨−|]`。

### 2.3 单位约定（必须注意）

为忠实复现论文，Notebook 保留原始代码的两套约定：

- **二能级**：`H_S` 的 cm⁻¹ 数值直接传入 `mesolve`，时间轴以 ps 计，
  即在数值上把这些数值作为角频率使用；
- **四能级**：哈密顿量先乘 `0.06π`（rad/ps per cm⁻¹）再求解。

这不是完全统一的物理单位制，因此第 4 章与第 5 章的时间尺度不宜直接横向比较。
特别是二能级参数给出的波数能级差 Ω = 223.6068 cm⁻¹，
不能与原数值约定下 FFT 得到的约 1166 cm⁻¹ 直接混同。
详细问题与修改建议见 `docs/论文中存在的问题.md` 第 1 条。

论文表格中的“振荡频率（cm⁻¹）”按以下方式复现：
FFT 主频 `f`（ps⁻¹）除以 `c = 0.0299792458 cm/ps`；周期 = 1/f（ps）。

### 2.4 可观测量与派生指标

| 指标 | 定义 | Notebook 函数 |
|---|---|---|
| 布居数 P_e(t) | ⟨e\|ρ\|e⟩ = ρ[0,0] | `population_e` |
| 相干度 | \|ρ_eg(t)\| = \|ρ[0,1]\| | `coherence` |
| 弛豫速率 k(t) | −dP_e/dt | `relaxation_rate` |
| 峰值与峰值时间 | argmax 相干度 | `peak_features` |
| 特征时间 τ | 峰值至首次低于 max/e；未达到时取 t_end − t_peak | 同上 |
| 振荡频率/周期 | 二能级对复相干项实部 FFT，四能级对 \|ρ_ij\| FFT，均去直流 | `fft_dominant_frequency` |
| 最大/平均弛豫速率 | k(t) 最大值；0–0.1 ps 窗口均值 | `relaxation_stats` |
| 二能级效率 | η = 1 − P_e(t_end) | `transport_efficiency_population` |
| 四能级表 11 效率 | η = 1 − 末段 10% 平均 / 峰值 | `coherence_relaxation_efficiency` |
| 相关系数 | Pearson r | `correlation` |

### 2.5 长时极限解析校验

详细平衡下，本征基稳态为 diag(p₊, p₋)，其中
p₊ = N/(2N+1)、p₋ = (N+1)/(2N+1)。换回原基：

- P_e(∞) ≈ **0.3904**；
- |ρ_eg(∞)| ≈ **0.2192**；
- 1 − P_e(∞) ≈ **0.6096**。

对应函数：`TwoLevelSystem.thermal_reference()`。

## 3. 四种谱密度（4.3 节）

| 谱型 | 公式 | 额外参数 |
|---|---|---|
| Lorentzian | 2λγω/(ω²+γ²) | γ = 53.08 cm⁻¹ |
| Ohmic | (π/2)λ(ω/ω_c)e^(−ω/ω_c) | ω_c = 100 cm⁻¹ |
| Super-Ohmic | λ(2/π)(ω²/ω_c)e^(−ω/ω_c) | ω_c = 100 cm⁻¹ |
| Underdamped Oscillator | (λω_0γ_osc²/2)/((ω−ω_0)²+γ_osc²) | ω_0 = 180、γ_osc = 20 cm⁻¹ |

图 12 固定 λ = 50 cm⁻¹ 绘制 J(ω)，并标注系统频率。

## 4. 四能级 FMO 模型（第 5 章）

### 4.1 哈密顿量与激子表象

- 表 1 的四站点哈密顿量（cm⁻¹）× `0.06π` → rad/ps；
- 减去 trace(H)/4 的全局偏置；
- `H.eigenstates()` 得激子能量与本征矢，权重 |U_nα|²。

### 4.2 两类 Lindblad 通道

1. **激子间跃迁（详细平衡）**，12 个有序对：
   `Γ_{β←α} = 2π · [Σ_n |U_nα|²|U_nβ|² J_n(|ω|)] × {N+1 (ω>0), N (ω<0)}`。
2. **纯退相干（高温近似）**，每个激子态：
   `γ_φ^(α) = Σ_n |U_nα|⁴ · 2λk_BT/γ_c`，λ = 50 cm⁻¹。

所有跳跃算符由激子基变换回站点基后交给 `mesolve`。

### 4.3 初态与观测量

- 初态：BChl1 单站点激发；时间窗 0–2 ps，步长 0.001 ps。
- 布居：四个站点的 P_i(t)。
- 相干性：(0,1)、(0,2)、(1,2)、(2,3) 四对的 |ρ_ij|。
- 图 15：k_ij = −d|ρ_ij|/dt。
- 图 16：|ρ_ij| 与 BChl1 布居弛豫速率 k_BChl1 的相关性。
- Sink 不是不可逆陷获，长时趋向热平衡而非 100% 陷获。

## 5. 运行与产物

```bash
jupyter notebook notebooks/photosynthesis_qutip_reproduction.ipynb
```

选择 **Restart & Run All**。Notebook 已保存执行结果，包含 15 张内嵌图。

- `results/figures/fig02…fig16`：与论文图 2–16 对应；
- `results/tables/table02…table11`：与论文表 2–11 对应，附论文参考值；
- `results/data/`：全部时间序列 CSV；
- `docs/thesis_comparison.md`：逐项数值对照；
- `docs/论文中存在的问题.md`：单独的问题说明和修改建议。

## 6. 常见问题

1. **QuTiP 5 的 options**：Notebook 使用 `options={"nsteps": ..., "atol": ..., "rtol": ...}`
   字典形式，已在 QuTiP 5.3.1 上验证。
2. **弱耦合时 0.2 ps 末效率为何不是 0.6096？**
   因为尚未达到热平衡；延长模拟时间将趋近平衡值。
3. **表 6 频率为何恒定？**
   主要是单调衰减序列的 FFT 分辨率特征，不是独立的物理频率测量。
4. **表 4 平均速率列为何不同？**
   论文该列与表 3 周期重复，疑为串列；Notebook 输出的是实际 0–0.1 ps 均值，
   与论文正文“6–8 ps⁻¹”一致。
