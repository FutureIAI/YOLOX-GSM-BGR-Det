

基于对抗特征重构的背景引导柔性电路板（FPC）表面缺陷检测方法。

本项目聚焦于复杂背景下的FPC表面缺陷检测任务，针对：

- 微小缺陷在下采样过程中容易出现特征丢失
- FPC复杂纹理背景容易导致误检与漏检

提出了两个阶段的缺陷检测方法：

1. YOLOX-GSM：用于微小目标特征恢复  
2. BGE-Det：用于复杂背景干扰抑制与背景引导缺陷检测

---

# 方法简介

## 1. YOLOX-GSM 小目标特征恢复方法

YOLOX-GSM 是一种基于生成对抗网络（GAN）的微小目标缺陷检测框架，主要用于恢复下采样过程中丢失的小目标特征信息。

该方法主要包括：

- SOFIR（Small-object Feature Information Restoration）模块  
  恢复下采样过程中丢失的小目标细节信息。

- PSA-AM（Progressive Spatial-Aware Attention Module）模块  
  增强缺陷区域响应并抑制背景干扰。

- SOSA（Small-object Spatial Awareness）模块  
  增强模型对小目标区域的空间感知能力。

---

## 2. BGR-Det 背景引导缺陷检测方法

BGR-Det 主要针对 FPC 复杂纹理背景导致的误检问题，通过显式分离背景特征与缺陷特征提升检测性能。

该方法包括：

- 混淆特征构建与原型建模
- 背景重构生成器
- 缺陷残差增强模块
- 基于对抗学习的背景特征分离机制

---

# 项目结构

```bash
.
├── datasets/              # 数据集
├── exps/                  # 实验配置文件
├── models/                # 模型结构
├── tools/                 # 训练与测试脚本
├── weights/               # 预训练权重
├── outputs/               # 训练结果
└── README.md
```

---

# 环境配置

## 基础环境

- Python >= 3.8
- PyTorch >= 1.12
- CUDA >= 11.3

## 安装依赖

```bash
pip install -r requirements.txt
```

---

# 数据集准备

数据集采用 YOLO 格式组织：

```bash
datasets/
└── FPCSD2023/
    ├── images/
    │   ├── train/
    │   ├── val/
    │   └── test/
    └── labels/
        ├── train/
        ├── val/
        └── test/
```

---

# YOLOX-GSM 训练流程

YOLOX-GSM 主要用于训练小目标特征恢复模型。

## 第一阶段：训练生成器与判别器

```bash
python tools/train_gsm.py
```

该阶段主要完成：

- SOFIR 小目标特征恢复模块训练
- PSA-AM 注意力模块训练
- 判别器对抗训练
- 相似性正则化训练

训练完成后会生成生成器权重文件。

---

## 第二阶段：训练 YOLOX-GSM 检测模型

```bash
python tools/train.py \
    -f exps/example/yolox_gsm.py \
    -d 1 \
    -b 8
```

---

# BGR-Det 训练流程

BGR-Det 在 YOLOX-GSM 的基础上进一步进行背景建模与复杂背景增强。

## 第一阶段：训练背景重构生成器

```bash
python tools/train_generator.py
```

该阶段主要学习：

- 背景原型建模
- 混淆特征重构
- 背景特征生成

---

## 第二阶段：训练 BGR-Det 检测模型

```bash
python tools/train.py \
    -f exps/example/yolox_bge_det.py \
    -d 1 \
    -b 8
```

---

# 模型测试

## 测试 YOLOX-GSM

```bash
python tools/eval.py \
    -f exps/example/yolox_gsm.py \
    -c weights/yolox_gsm.pth
```

---

## 测试 BGR-Det

```bash
python tools/eval.py \
    -f exps/example/yolox_bge_det.py \
    -c weights/bge_det.pth
```

---

# 可视化测试

```bash
python tools/demo.py image \
    -f exps/example/yolox_bge_det.py \
    -c weights/bge_det.pth \
    --path demo.jpg
```

---

# 实验结果

本文方法在 FPCSD2023 数据集上取得了较好的检测效果，尤其在复杂纹理背景与微小缺陷场景下，相较于传统 YOLO 系列方法具有更高的检测精度与更低的漏检率。

---

# 论文与引用

如果本项目对你的研究有帮助，请引用相关论文：

```bibtex
@article{xu2026yoloxgsm,
  title={Small-object feature restoration-based defect detection of flexible printed circuits},
  author={Xu, Linmao and Chen, Guangzhu and others},
  journal={Measurement Science and Technology},
  year={2026}
}
```

---

# 致谢

感谢 YOLOX 项目以及相关开源工作提供的基础框架支持。
