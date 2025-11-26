**📌 项目介绍**

```python
MNIST 是机器学习领域经典的入门数据集，包含70000 张手写数字图片（60000 张训练集 + 10000 张测试集），每张图片为 28×28 的灰度图，标签对应 0-9 的数字。
本项目基于 ** 卷积神经网络（CNN）** 实现手写数字的分类识别，支持训练、测试、推理全流程，适合机器学习初学者入门实践。
```
**🚀 快速开始**

**环境依赖**
# 安装核心依赖（建议使用conda创建虚拟环境）
```python
pip install torch==1.9.1+cu111 torchvision==0.10.1+cu111 numpy==1.23.5 opencv-python==4.8.0.76
```

**项目结构**
```python
-MNIST-
├── main.py          # 训练/测试主程序
├── model.py         # CNN模型定义
├── data_loader.py   # MNIST数据集加载
├── utils.py         # 工具函数（如评估指标计算）
└── README.md        # 项目说明文档
```

**训练模型**
# 执行训练脚本，默认使用GPU（无GPU自动切换CPU）
```python
python main.py --mode train
```

**测试模型**
# 加载训练好的模型，在测试集上评估
```python
python main.py --mode test --model_path ./checkpoints/best_model.pth
```

**📄 许可证**
本项目采用 MIT 许可证开源，可自由使用、修改和分发。
