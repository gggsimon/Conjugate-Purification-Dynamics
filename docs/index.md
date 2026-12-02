# CPD项目文档索引

> ## ⚠️ 勘误（2026-12-02）
> Phase I 数学主张（`GDI = 0.68` 普适常数、`A² + B²` 守恒律、`e/4` 预测）已全部证伪封存。详见 [`PHASE1_FALSIFICATION.md`](../PHASE1_FALSIFICATION.md) 与 [README 顶部勘误块](../README.md)。
> 本索引中的「核心理论」「实验进展」等章节**保留原链接，但内容口径已过时**，阅读时以勘误为准。

## 📚 快速导航

### 勘误与证伪记录（建议先读）

- [PHASE1_FALSIFICATION.md](../PHASE1_FALSIFICATION.md) - 死因 / 致死证据 / 遗产清单
- [CHANGELOG 0.2.0](../CHANGELOG.md) - 逐条撤回记录

### 核心文档

- [README.md](../README.md) - 项目主页（含勘误块与修正后的收敛推导）
- [CPD理论草案](../paper/CPD_Theory_Draft.md) - 完整学术论文（Markdown版）⚠️ 数学部分已证伪，仅作历史稿
- [CPD理论草案PDF](../paper/CPD_Theory_Draft.pdf) - 同上（PDF版）
- [从焊死的盒子到自然常数 e：真实探索历程](../paper/从焊死的盒子到自然常数%20e：共轭净化动力学与%20GDI=e4%20的真实探索历程.pdf) - 这条死路怎么走出来的复盘

### 实验与数据

- [实验复现指南](reproduce_guide.md) - 详细复现步骤
- [Qwen3B实验结果](../experiment_data/qwen3b_results.md) - 3B模型实验报告（原始 JSON 缺失，档位 L2）
- [实验数据目录](../experiment_data/) - 原始 JSON 数据文件

### 应用拓展

- [华为揭榜方案](../huawei-chaspark/proposals/huawei_chaspark_pathfinding_20260520.md) - 多目标寻径算法方案（2026-05 提交；「无需调参」的优势主张依赖已证伪的收敛性）

### 代码文档

- [core_gdi_calc.py](../code/core_gdi_calc.py) - GDI 核心计算模块 ⚠️ 存在短文本饱和缺陷
- [ollama_local_test.py](../code/ollama_local_test.py) - 本地Ollama实验脚本
- [commercial_api_scan.py](../code/commercial_api_scan.py) - 商用API扫描脚本
- [result_plot.py](../code/result_plot.py) - 结果可视化脚本

---

## 🎯 不同读者的阅读路径

### 初次接触（想知道这个项目为什么失败）

1. 读 [README 勘误块](../README.md)，三十秒知道结论
2. 读 [PHASE1_FALSIFICATION.md](../PHASE1_FALSIFICATION.md) §二，看逐条死因
3. 读 [从焊死的盒子到自然常数 e…](../paper/从焊死的盒子到自然常数%20e：共轭净化动力学与%20GDI=e4%20的真实探索历程.pdf)，看过程

### 想要复用测量工具

1. 读 [README §三 测量工具的已知缺陷](../README.md#三测量工具的已知缺陷用前必读)
2. 读 [实验复现指南](reproduce_guide.md)
3. 修好 A/B 两个饱和缺陷后再用（A 改语料级低频表，B 加 ≥200 词门槛）
4. 用 [result_plot.py](../code/result_plot.py) 可视化

### 学术研究者（想做同类证伪）

1. 读 [PHASE1_FALSIFICATION.md](../PHASE1_FALSIFICATION.md) §一，看四组对照实验怎么设计的
2. 读 [README §五 当前的真实局限](../README.md#五当前的真实局限透明声明)
3. 注意「预注册 → 实测 → 矛盾 → 撤回 → 重写」这条流程是本仓库最可复用的部分

### 工程师/应用开发者

1. 读 [README §三](../README.md#三测量工具的已知缺陷用前必读) 与 [§六 快速开始](../README.md#六快速开始)
2. 研究 [core_gdi_calc.py](../code/core_gdi_calc.py) 的实现（注意缺陷）
3. 不要直接用「最优温度」结论——那个结论已被撤回

---

## 📊 文档状态

| 文档 | 状态 | 最后更新 |
|------|------|----------|
| README.md | ✅ 已勘误 | 2026-12-02 |
| PHASE1_FALSIFICATION.md | ✅ 新增 | 2026-12-02 |
| CHANGELOG.md | ✅ 已勘误 | 2026-12-02 |
| CPD理论草案 | ⚠️ 历史稿，数学已证伪 | 2026-05-19（原文未改） |
| 实验复现指南 | ✅ 可用 | 2026-05-19（原文未改） |
| 华为揭榜方案 | ⚠️ 历史提交 | 2026-05-20（原文未改） |
| Qwen3B实验报告 | ⚠️ L2，原始数据缺失 | 2026-05-19（原文未改） |

---

## 🔗 外部链接

- **GitHub仓库**: https://github.com/gggsimon/Conjugate-Purification-Dynamics

---

*最后更新：2026-12-02*
