# 基于深度学习的零件表面缺陷检测工具开发

——深度学习融合检测系统

## 目前进度

- [x] 完成毕业设计开题报告定稿（本地 `documents/`，已通过 `.gitignore` 忽略）
- [x] 完成三个数据集本地下载、整理与完整性校验（本地 `datasets/`，已通过 `.gitignore` 忽略）
  - `NEU-DET`：1,797 张图像（6 类缺陷，含 Pascal VOC XML 与 YOLO 标注）
  - `GC10-DET`：2,300 张图像（10 类缺陷，YOLO 标注）
  - `MVTec-AD` 金属零件子集：`metal_nut`、`screw`、`grid`（共 1,157 张图像与 269 张像素级掩码）
- [x] 创建 `.gitignore`，配置文档、数据集及常见缓存目录忽略规则

## 下一步小任务

- [ ] 初始化 Git 仓库并配置 Python 开发环境（OpenCV、PyTorch、Ultralytics 等基础依赖）
- [ ] 搭建简洁的项目源码目录结构（划分预处理、基线算法、模型与软件界面模块）
- [ ] 编写经典 CV 预处理脚本，验证双边滤波、同态滤波、CLAHE 与 Sobel 梯度提取效果
- [ ] 实现经典视觉基线原型（Otsu + Canny + 形态学 + LBP/SVM）并完成小批量样本测试
