# Colab ComfyUI 跑图与炼丹记录

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/fangchen2003/Colab_ComfyUi/blob/main/notebooks/Colab_Comfyui.ipynb)

本仓库用于归档个人在 Google Colab 中使用 **ComfyUI** 进行图像生成（跑图）与 **LoRA 训练（炼丹）** 的实验过程、工作流配置、参数笔记与结果对比。

## 目录结构

```text
.
├── notebooks/
│   └── Colab_Comfyui.ipynb     # Colab 启动笔记本（本地 SSD 加速 + 云盘软链接 + 远程控制桥）
├── workflows/                  # ComfyUI 工作流 JSON 归档
├── generations/                # 跑图记录（按日期/主题归档样图、提示词、参数与复现笔记）
└── lora-training/              # LoRA 炼丹记录（按模型/实验归档配置、超参、Loss 与评测对比）
```

## Colab 运行环境说明

使用 [`notebooks/Colab_Comfyui.ipynb`](./notebooks/Colab_Comfyui.ipynb) 启动环境，核心架构如下：

1. **云盘挂载与目录持久化**：Google Drive 中的 `/content/drive/MyDrive/ComfyUI` 保存持久化资产，并通过软链接映射至 Colab 本地 SSD `/content/ComfyUI`：
   - `models/`、`input/`、`output/`：模型权重与输入输出实时落盘到云盘
   - `user/default/workflows/` 与 `comfy.settings.json`：工作流与界面配置持久化
   - `lora_workspace/{datasets,configs,outputs}`：LoRA 数据集、训练配置与输出权重
   - `bridge/`：远程控制桥脚本（`colab_bridge_server.py`）与训练环境安装脚本（`setup_trainers.sh`）
2. **加速与依赖管理**：支持从云盘单文件镜像 `comfyui_local_bundle.tar.gz` 极速解压至本地 SSD，并使用 `uv` 统一安装 ComfyUI 核心与所有 `custom_nodes` 依赖。
3. **无 UI 远程控制桥与显存安全切换**：内置 HTTP Bridge + Cloudflare Quick Tunnel，支持在 ComfyUI 跑图模式与 LoRA 炼丹模式之间安全切换显存；内置训练器安装脚本支持：
   - `kohya-ss/sd-scripts`（Anima LoRA）
   - `ostris/ai-toolkit`（Krea 2 / MOSS-Image LoRA）

## 索引导航

- **工作流归档**：[`workflows/README.md`](./workflows/README.md)
- **跑图记录**：[`generations/README.md`](./generations/README.md)（模板：[`generations/_template.md`](./generations/_template.md)）
- **LoRA 炼丹记录**：[`lora-training/README.md`](./lora-training/README.md)（模板：[`lora-training/_template.md`](./lora-training/_template.md)）

## 归档规范

- **命名建议**：按 `YYYY-MM-DD_<主题或实验名>/` 建立子目录（如 `generations/2026-12-23_flux_portrait/`、`lora-training/2026-12-23_anima_style_v1/`）。
- **大文件隔离**：`.gitignore` 已默认忽略 `.safetensors`、`.ckpt`、`.pt`、`.tar.gz`、完整数据集与 `session.json` 等文件。仓库仅保留轻量级的 Markdown 笔记、配置文件（`.toml`/`.yaml`/`.json`）以及用于展示对比的精选样图。
