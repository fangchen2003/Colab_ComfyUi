# 跑图记录：<主题名称>

- **日期**：YYYY-MM-DD
- **工作流**：[`<workflow.json>`](../../workflows/<workflow.json>)
- **底模（Checkpoint / UNet）**：`<模型名>`
- **LoRA**：`<LoRA 名及权重，无则填 无>`
- **VAE / Text Encoder**：`<名称>`

## 样图展示

| 编号 | 预览图 | 关键变量 / 备注 |
| :--- | :---: | :--- |
| #1 | ![sample-01](./images/sample-01.png) | 基准参数 |
| #2 | ![sample-02](./images/sample-02.png) | 调整 CFG / 步数 |

## 核心参数

| 参数项 | 数值 |
| :--- | :--- |
| 分辨率 | `1024 x 1024` |
| Sampler / Scheduler | `euler` / `simple` |
| Steps | `28` |
| CFG / Guidance | `3.5` |
| Seed | `123456789` |

## 提示词

**Positive Prompt：**

```text
<正向提示词>
```

**Negative Prompt：**

```text
<反向提示词>
```

## 笔记与复盘

- 画面表现亮点：
- 发现的问题（如手部、光影、过拟合等）：
- 下一步优化方向：
