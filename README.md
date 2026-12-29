<h1 align="center">GraphDTA 中文导读</h1>

<p align="center">
  <strong>从分子图到亲和力预测，逐步读懂 GraphDTA 的训练流程</strong><br>
  <em>8 篇中文笔记 · PyTorch Geometric · Davis / KIBA</em>
</p>

<p align="center">
  <a href="./代码笔记/crate_data代码文件笔记.ipynb">第一篇笔记</a> &nbsp;·&nbsp;
  <a href="./代码笔记/">全部笔记</a> &nbsp;·&nbsp;
  <a href="https://doi.org/10.1093/bioinformatics/btaa921">原论文</a> &nbsp;·&nbsp;
  <a href="https://github.com/thinng/GraphDTA">原始代码</a>
</p>

一个药物分子如何变成图？模型又如何把这张图和蛋白质序列合在一起，预测两者的结合亲和力？这组笔记沿着一个样本从输入到评分的路径，拆解 GraphDTA 的数据处理、模型结构和训练代码。

## 阅读路线

| 步骤 | 打开笔记 | 阅读重点 |
| :--- | :--- | :--- |
| 01 · 构建输入 | [数据准备](./代码笔记/crate_data代码文件笔记.ipynb) | 跟踪 SMILES 如何转成原子特征和边，查看蛋白质序列的编码方式。 |
| 02 · 组织样本 | [数据集与指标](./代码笔记/utils代码文件笔记.ipynb) | 读懂 `TestbedDataset`，区分均方误差（MSE）和一致性指数（CI）。 |
| 03 · 对比模型 | [GCN](./代码笔记/gcn代码笔记.ipynb) · [GAT](./代码笔记/gat代码笔记.ipynb) · [GIN](./代码笔记/ginconv代码笔记.ipynb) · [GAT-GCN](./代码笔记/GAT_GCN代码笔记.ipynb) | 对照四种分子图编码器，找到药物与蛋白质特征的融合位置。 |
| 04 · 训练评估 | [基础训练](./代码笔记/training代码笔记.ipynb) · [验证集选模](./代码笔记/training_validation代码笔记.ipynb) | 比较两个训练循环，查看保存模型时使用的是哪一组数据。 |

**建议先读 GCN。** 在 `forward` 中分别跟踪图分支和序列分支的张量形状，再切换到 GAT 和 GIN，观察邻居信息的聚合方式怎样变化。

## 使用说明

- **阅读笔记**　点击表格中的链接即可在 GitHub 预览。首篇文件名沿用仓库中的 `crate_data`，对应上游的 `create_data.py`。
- **运行实验**　完整脚本与数据准备说明见[原始仓库](https://github.com/thinng/GraphDTA)。这些笔记依赖上游模块和本地数据路径，复现实验时建议用验证集选择模型，留出测试集做最终评估。

---

模型与原始实现来自 Thin Nguyen 等人的 [GraphDTA](https://doi.org/10.1093/bioinformatics/btaa921)（*Bioinformatics*, 2021）。本仓库整理中文注释和学习笔记。
