# Deep Learning Course Assignment

本项目是深度学习课程的第一次作业，主要内容是基于多种深度学习模型对犬类心脏图像进行分类对比。

## 项目结构

- `notebook/` - 7个模型的训练和评估 Jupyter Notebook 文件
- `best_models/` - 训练好的模型权重文件（需单独下载）
- `best_csv_result/` - 各模型在测试集上的预测结果 CSV 文件

## 模型文件下载

由于模型文件较大（约1.4GB），无法直接存放在GitHub上，请通过以下百度网盘链接下载预训练权重：

**下载链接**：[点击下载 best_models.zip](https://pan.baidu.com/s/1TVLj924Hqq32vnlrMXqD-w?pwd=6666)
**提取码**：`6666`

下载后，请将 `best_models.zip` 解压到项目根目录下，将 `best_models/` 文件夹与 `notebook/` 文件夹中的文件放在同一个文件夹中。

## 包含的模型

1. AlexNet
2. VGG-16
3. ResNet-50
4. DenseNet-121
5. LeNet
6. Vision Transformer (ViT-B/16)
7. Inception v3

## 结果

7个模型在验证集上的最佳准确率对比：

| 模型 | 验证集准确率 |
|:---|:---|
| AlexNet | 73.0% |
| VGG-16 | **80.0%** |
| ResNet-50 | **80.0%** |
| DenseNet-121 | 78.0% |
| LeNet | **80.0%** |
| ViT-B/16 | 75.5% |
| Inception v3 | 76.0% |

