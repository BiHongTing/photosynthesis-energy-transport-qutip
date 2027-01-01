# 光合作用中能量输运的研究

[![Python](https://img.shields.io/badge/Python-3.11-blue)](https://www.python.org/)
[![QuTiP](https://img.shields.io/badge/QuTiP-5.x-green)](https://qutip.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**论文作者：毕宏霆｜四川师范大学物理学硕士｜理论物理方向**

本仓库是硕士论文 **《光合作用中能量输运的研究》** 的研究过程整理与公开材料，
重点展示：**研究问题、理论模型、二能级/四能级推导、FMO 能量输运图像、
数值实验设计、主要结果与讨论**。
QuTiP 和 Jupyter Notebook 是用于验证理论模型的计算工具，而不是本项目的主题。

## 一、研究背景与科学问题

光合作用能够把光能高效地传递到反应中心。FMO（Fenna–Matthews–Olson）复合物位于
绿色细菌的天线系统与反应中心之间，是研究能量输运机制的重要模型体系。
在常温蛋白质环境中，激发态既表现出量子相干，又不断受到振动环境引起的耗散和退相干。
本研究关注的核心问题是：

1. **初始状态如何影响能量弛豫与相干性演化？**
   比较初始激发态与初始最大叠加态。
2. **系统—环境耦合强度如何改变输运过程？**
   通过重组能 λ = 2、20、100、500 cm⁻¹，考察弱耦合到强耦合的变化。
3. **环境的频谱结构有什么作用？**
   比较洛伦兹、欧姆、超欧姆和欠阻尼谐振子谱密度。
4. **四能级 FMO 约化模型中，能量沿什么路径向 Sink 汇聚？**
   研究 BChl1、BChl2、BChl3 与 Sink 的布居和站点对相干性。

研究的基本图像是：系统哈密顿量决定相干交换，环境谱密度和温度决定弛豫与退相干，
二者共同塑造能量输运的时间过程。

## 二、研究思路与技术路线

```text
开放量子系统理论
        ↓
密度矩阵、约化密度算符与 von Neumann 方程
        ↓
Born–Markov 近似、旋波近似与 Lindblad 主方程
        ↓
二能级 Spin–Boson 模型
        ↓
对角化系统哈密顿量，匹配系统跃迁频率与环境谱密度
        ↓
构造满足详细平衡的弛豫/激发速率
        ↓
QuTiP 求解密度矩阵动力学，分析布居、相干性、弛豫速率与效率
        ↓
推广到四能级 FMO：BChl1 → BChl2/BChl3 → Sink
        ↓
讨论初始状态、重组能、谱结构与能量汇聚机制
```

### 研究层次

- **二能级模型**：提取相干—耗散竞争的基本物理图像。
- **四能级 FMO 模型**：在更具体的色素—反应中心路径上观察能量定向汇聚。
- **谱密度比较**：区分耦合强度与环境谱结构的不同影响。

## 三、二能级与四能级理论推导

本仓库提供独立的理论推导文档：

**[《二能级与四能级模型的理论推导》](docs/理论推导.md)**

主要内容包括：

- 系统、环境和相互作用哈密顿量的写法；
- 二能级哈密顿量对角化、混合角与本征跃迁算符；
- 环境关联函数、谱密度、Bose 分布与单边傅里叶变换；
- Lindblad 弛豫率/激发率及详细平衡；
- 四能级 FMO 的激子表象、跃迁权重和纯退相干；
- 长时热平衡、Sink 的物理含义及论文中观测量与代码的对应关系。

二能级系统哈密顿量：

\[
H_S=\varepsilon\sigma_z+\Delta\sigma_x,\qquad
\Omega=2\sqrt{\varepsilon^2+\Delta^2}.
\]

在 Drude–Lorentz 热浴中，向下与向上跃迁率分别为：

\[
\Gamma_-=\sin^2\theta\,2\pi J(\Omega)[N(\Omega)+1],\qquad
\Gamma_+=\sin^2\theta\,2\pi J(\Omega)N(\Omega).
\]

四能级模型采用论文表 1 的 FMO 约化哈密顿量：

```text
[[12400,  -106,     8,     0],
 [ -106, 12540,    28,     0],
 [    8,    28, 12120,  -318],
 [    0,     0,  -318, 11643]]
```

其中 Sink 是真实的低能站点，而不是不可逆陷获库；
因此长时间极限是热平衡，而不是 100% 反应中心陷获。

## 四、数值实验设计

| 研究内容 | 模型与参数 | 论文对应输出 |
|---|---|---|
| 初始激发态的影响 | 二能级，初态 \(|e\rangle\)，λ = 2/20/100/500 cm⁻¹ | 图 2–5、表 2–4 |
| 初始叠加态的影响 | 二能级，初态 \((|g\rangle+|e\rangle)/\sqrt{2}\) | 图 6–9、表 5–7 |
| 环境谱结构的影响 | 洛伦兹、欧姆、超欧姆、欠阻尼谐振子谱 | 图 10–12 |
| FMO 能量汇聚路径 | 四能级，BChl1 初态，详细平衡跃迁 + 纯退相干 | 图 13–16、表 8–11 |

统一参数：ε = 50 cm⁻¹、Δ = 100 cm⁻¹、γ = 53.08 cm⁻¹、T = 300 K；
四能级取 λ = 50 cm⁻¹。

## 五、主要研究结果

1. **初始状态改变相干性起点和弛豫过程。**
   初始激发态的相干性从 0 建立；最大叠加态从 0.5 开始衰减，
   但两者的长时极限由同一系统哈密顿量与详细平衡决定。
2. **重组能增大使相干峰值提前并降低，耗散弛豫加快。**
   弱耦合时相干振荡更明显；强耦合时相干性更快被环境淬灭。
3. **二能级长时极限可以解析检验。**
   \(P_e(\infty)=0.3904\)、\(|\rho_{eg}(\infty)|=0.2192\)、
   \(1-P_e(\infty)=0.6096\)，与论文数据一致。
4. **四能级模型呈现定向能量漏斗。**
   激发沿 BChl1 → BChl2/BChl3 → Sink 汇聚，2 ps 末 Sink 布居为 0.7175；
   BChl3–Sink 相干性在模拟窗内持续增长。
5. **环境谱结构会改变速率和动力学细节。**
   不同谱密度在本征频率处的取值及频率分布不同，
   因而不能只用“耦合强弱”概括全部环境效应。

论文图 9 中相干性与弛豫速率的相关系数：
λ = 2 时为 −0.1154，λ = 100 时为 0.4967，与本项目计算一致。

## 六、结果预览

| 二能级相干度随时间演化 | 四能级 FMO 站点布居 |
|---|---|
| ![二能级相干度](results/figures/fig03_coherence_excited.png) | ![FMO 站点布居](results/figures/fig13_fmo_population.png) |

更多材料：

- `results/figures/`：论文图 2–16；
- `results/tables/`：论文表 2–11，附论文参考值；
- `results/data/`：全部时间序列和谱密度 CSV；
- `docs/thesis_comparison.md`：论文数据与本次计算的逐项对照。

## 七、如何运行模拟

本项目只提供 **Jupyter Notebook 一种模拟入口**：

**[photosynthesis_energy_transport.ipynb](notebooks/photosynthesis_energy_transport.ipynb)**

Notebook 自包含全部模型、参数、分析和绘图代码，并保存了本次执行结果。

```bash
python -m pip install -r requirements.txt
jupyter notebook notebooks/photosynthesis_energy_transport.ipynb
```

也可以使用 Conda：

```bash
conda env create -f environment.yml
conda activate qutip-photosynthesis
```

在 Jupyter 中选择 **Restart & Run All**，即可重新生成 `results/` 中的图表和数据。

## 八、项目结构

```text
photosynthesis-energy-transport-qutip/
├── README.md
├── notebooks/
│   └── photosynthesis_energy_transport.ipynb  # 理论模型的 Jupyter 模拟入口
├── docs/
│   ├── 理论推导.md                              # 二能级/四能级详细推导
│   ├── reproduction_guide.md                    # 公式、参数与代码对应
│   ├── thesis_comparison.md                     # 论文数据对照
│   └── 论文中存在的问题.md                      # 研究复核、问题与修改建议
├── results/
│   ├── figures/                                # 论文图 2–16
│   ├── tables/                                 # 论文表 2–11
│   └── data/                                   # 时间序列与谱密度数据
├── requirements.txt
├── environment.yml
├── CITATION.cff
└── LICENSE
```

## 九、研究复核与讨论

论文中值得进一步澄清或修订的地方，单独整理为：

**[《论文中存在的问题：复现核查记录》](docs/论文中存在的问题.md)**

包括单位换算口径、强耦合 FFT 频率的解释、效率定义、Sink 与反应产率的区别、
图表排版，以及部分应用与展望结论的证据边界。
该文档旨在帮助后续修改论文，而不是否定论文的主体工作。

## 十、适用范围与后续研究

当前模型基于 Markov/Lindblad 框架，不包含 HEOM 等非 Markov 精确求解。
后续可以在同一 Notebook 中继续加入：

- 不可逆反应中心陷获与真实产率；
- 77 K 等低温条件；
- 四能级欠阻尼谱与显式电子—振动模态；
- 完整 7–8 位点 FMO 网络。

## 引用与许可

若使用本项目中的模型、代码或研究结果，请引用原论文（另见 `CITATION.cff`）：

> 毕宏霆. 光合作用中能量输运的研究[D]. 四川师范大学, 2025.

代码以 [MIT License](LICENSE) 发布，可自行更换许可证。
论文原文权利归作者及学校所有；本仓库不上传论文 PDF 原文。
