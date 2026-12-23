# LoRA 炼丹记录：<实验名称>

- **日期**：YYYY-MM-DD
- **目标底模**：`<如 Anima / Krea 2 / MOSS-Image / Flux>`
- **训练器**：`<kohya-ss/sd-scripts 或 ostris/ai-toolkit>`
- **硬件环境**：`<如 Colab A100 40GB>`
- **配置文件**：[`config.toml`](./config.toml)（或 `config.yaml`）
- **产物名称**：`<最终选用的 checkpoint/epoch 文件名，实际权重保存在 Google Drive>`

## 1. 数据集概况

- **主题 / 触发词（Trigger Word）**：`<trigger_word>`
- **图片数量与分辨率**：`<如 30 张，1024 bucket>`
- **打标方式**：`<如 JoyCaption / 手动精修>`
- **正则化图片**：`<无 / 数量与来源>`

## 2. 核心超参数

| 参数 | 设置 |
| :--- | :--- |
| Network Dim / Alpha | `16` / `16` |
| Optimizer | `AdamW8bit` / `Prodigy` |
| Learning Rate (UNet / TE) | `1e-4` / `5e-5` |
| Batch Size × Grad Accum | `1 × 2` |
| Epochs / Total Steps | `10 epochs` / `1500 steps` |
| Precision | `bf16` |

## 3. 训练过程与评测对比

> 可在此附上不同 Step / Epoch 或不同 LoRA 权重的 XYZ 对比图。

| 阶段 / 权重 | 预览图 | 观察结论 |
| :--- | :---: | :--- |
| Step 500 (w=0.8) | ![step-500](./images/step-500.png) | 欠拟合，风格特征偏弱 |
| Step 1000 (w=0.8) | ![step-1000](./images/step-1000.png) | 泛化与还原度较平衡 |
| Step 1500 (w=0.8) | ![step-1500](./images/step-1500.png) | 细节更强，轻微过拟合 |

## 4. 总结与下轮改进

- **最佳版本**：`<如 step 1000，推荐权重 0.7~0.9>`
- **存在问题**：
- **下一轮实验计划**：
