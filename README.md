# 光合作用中能量输运的研究：QuTiP 数值复现

[![Python](https://img.shields.io/badge/Python-3.11-blue)](https://www.python.org/)
[![QuTiP](https://img.shields.io/badge/QuTiP-5.x-green)](https://qutip.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

这是硕士论文 **《光合作用中能量输运的研究》** 的配套数值复现项目。
论文作者：**毕宏霆**（四川师范大学，物理学，理论物理方向）。

本项目采用**一种方式、一个入口**完成复现：
**`notebooks/photosynthesis_qutip_reproduction.ipynb`**。
Notebook 自包含全部模型、参数、分析、出图和出表代码，不依赖其他源码目录，
适合论文核查、答辩展示和后续修改。

## 一、复现内容

| 论文部分 | 复现实验 | 输出 |
|---|---|---|
| 4.1 初始激发态 | 二能级 Drude–Lorentz 热浴，λ = 2/20/100/500 cm⁻¹ | 图 2–5、表 2–4 |
| 4.2 初始最大叠加态 | 同一二能级模型，初态 $(|g\rangle+|e\rangle)/\sqrt{2}$ | 图 6–9、表 5–7 |
| 4.3 环境谱结构 | 洛伦兹、欧姆、超欧姆、欠阻尼谐振子谱 | 图 10–12 |
| 第 5 章四能级 FMO | BChl1/BChl2/BChl3/Sink，详细平衡跃迁 + 纯退相干 | 图 13–16、表 8–11 |

> 论文图 1 是模型示意图，表 1 是哈密顿量参数表，因此数值输出为 **15 张图、10 张表**。

## 二、快速开始

### 1. 安装环境

使用 pip：

```bash
python -m pip install -r requirements.txt
```

或使用 Conda：

```bash
conda env create -f environment.yml
conda activate qutip-photosynthesis
```

### 2. 打开 Notebook 并全部运行

```bash
jupyter notebook notebooks/photosynthesis_qutip_reproduction.ipynb
```

在 Jupyter 中选择 **Kernel → Restart & Run All**。
也可以在仓库根目录先启动 `jupyter notebook`，再进入 `notebooks/` 打开文件。

Notebook 已保存本次执行结果，GitHub 上可直接查看 15 张内嵌图；
重新运行会覆盖 `results/` 中同名输出。

## 三、结果预览

| 二能级相干度（初始激发态） | 四能级 FMO 站点布居 |
|---|---|
| ![二能级相干度](results/figures/fig03_coherence_excited.png) | ![FMO 站点布居](results/figures/fig13_fmo_population.png) |

全部结果：

- `results/figures/`：论文图 2–16；
- `results/tables/`：论文表 2–11，CSV 与 Markdown 两种格式，末列附论文参考值；
- `results/data/`：全部时间序列和谱密度 CSV，可独立用于二次绘图。

## 四、主要复现结论

- 相干峰值、峰值时间、弛豫速率及多数效率指标与论文参考值在 **4–6 位小数上吻合**。
- 二能级详细平衡长时极限：
  `P_e(∞) = 0.3904`、`|ρ_eg(∞)| = 0.2192`、`1 − P_e(∞) = 0.6096`，
  与论文“稳定相干性约 0.2、效率 0.6096”一致。
- 图 9 相关系数复现为：λ = 2 时 **−0.1154**、λ = 100 时 **0.4967**，与论文一致。
- 四能级 2 ps 末 Sink 布居为 **0.7175**。Sink 是热化能级而非不可逆陷获，
  因此长时趋向热平衡，不是 100% 反应中心陷获。
- 复现同时确认了原论文若干隐含分析口径，例如振荡频率的 `f/c` 换算、
  特征时间的时间窗回退规则、表 11 的末段 10% 稳态平均。

## 五、论文中存在的问题（单独文档）

复现过程中发现的单位口径、FFT 频率解释、效率定义、图表排版和部分结论证据边界问题，
已单独整理为：

**[《论文中存在的问题：复现核查记录》](docs/论文中存在的问题.md)**

其中包括：

1. 二能级与四能级能量—时间换算不统一；
2. 表 3 强耦合“振荡频率”主要是 FFT 瞬态/倍频伪影，不能直接作为极化子证据；
3. 表 4“平均弛豫速率”列与表 3 周期列重复，疑为串列；
4. 表 11“输运效率”实际是相干性末段平均衰减比例，与二能级效率定义不同；
5. 图 5、图 16 图注初态写错；
6. 式 (3.4.8) 向上跃迁率写法与详细平衡及代码不一致；
7. 50 cm⁻¹ 最优值、77 K 低温倍数、四能级欠阻尼谱等结论需要补充数据或降低确定性。

该文档同时给出修改建议和优先级，**只指出问题，不否定论文中可复现的正确结果**。

## 六、目录结构

```text
photosynthesis-energy-transport-qutip/
├── notebooks/
│   └── photosynthesis_qutip_reproduction.ipynb  # 唯一复现入口，已执行并内嵌全部图片
├── results/
│   ├── figures/                                # 图 2–16，共 15 张
│   ├── tables/                                 # 表 2–11，共 10 张（CSV + Markdown）
│   └── data/                                   # 全部时间序列与谱密度 CSV
├── docs/
│   ├── 论文中存在的问题.md                      # 单独的问题核查与修改建议
│   ├── reproduction_guide.md                    # 公式、参数与 Notebook 代码对应
│   └── thesis_comparison.md                     # 复现值与论文参考值逐项对照
├── requirements.txt                             # pip 环境
├── environment.yml                              # Conda 环境
├── CITATION.cff                                 # 引用信息
├── LICENSE                                      # 代码许可证
└── README.md
```

## 七、模型参数

统一参数（论文式 4.1.2）：

| 参数 | 数值 | 含义 |
|---|---|---|
| ε | 50 cm⁻¹ | 二能级位能差参数 |
| Δ | 100 cm⁻¹ | 二能级耦合强度 |
| γ | 53.08 cm⁻¹ | Drude–Lorentz 截止频率（γ⁻¹ = 100 fs） |
| T | 300 K | 热浴温度 |
| λ | 2 / 20 / 100 / 500 cm⁻¹ | 重组能扫描 |

四能级 FMO 哈密顿量（cm⁻¹，顺序 BChl1、BChl2、BChl3、Sink）：

```text
[[12400,  -106,     8,     0],
 [ -106, 12540,    28,     0],
 [    8,    28, 12120,  -318],
 [    0,     0,  -318, 11643]]
```

四能级取 λ = 50 cm⁻¹、γ = 53.08 cm⁻¹、T = 300 K。

## 八、适用范围与后续扩展

本仓库复现的是论文中的 **Markov/Lindblad 数值模型**，不是 HEOM、非 Markov 精确求解，
也不包含不可逆反应中心陷获、77 K 低温扫描或四能级欠阻尼谱实验。
可在 Notebook 基础上继续扩展这些方向。

## 九、引用与许可

若使用本复现代码，请引用原论文（另见 `CITATION.cff`）：

> 毕宏霆. 光合作用中能量输运的研究[D]. 四川师范大学, 2025.

代码以 [MIT License](LICENSE) 发布，可自行更换许可证。
论文原文权利归作者及学校所有；本仓库不上传论文 PDF 原文。
