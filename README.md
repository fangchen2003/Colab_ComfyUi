# Colab ComfyUI 跑图与炼丹记录

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/fangchen2003/Colab_ComfyUi/blob/main/notebooks/Colab_Comfyui.ipynb)

本仓库用于归档个人在 Google Colab 中使用 **ComfyUI** 进行图像生成（跑图）与 **LoRA 训练（炼丹）** 的实验过程、工作流配置、参数笔记与结果对比。

## 目录结构

```text
.
├── notebooks/
│   └── Colab_Comfyui.ipynb     # Colab 交互式笔记本（ComfyUI 绘图 + LoRA 训练）
├── workflows/                  # ComfyUI 工作流 JSON 归档
├── generations/                # 跑图记录（按日期/主题归档样图、提示词、参数与复现笔记）
└── lora-training/              # LoRA 炼丹记录（按模型/实验归档配置、超参、Loss 与评测对比）
```

## Colab 运行环境说明

使用 [`notebooks/Colab_Comfyui.ipynb`](./notebooks/Colab_Comfyui.ipynb) 启动环境，按分区块交互式运行（支持 Colab 表单参数）：

1. **云盘挂载与目录持久化**：Google Drive 中的 `/content/drive/MyDrive/ComfyUI` 保存持久化资产，与 Colab 本地 SSD `/content/ComfyUI` 协同工作：
   - `models/`：通过 `extra_model_paths.yaml` 实现 **本地 SSD + 云盘混合加载**（同名优先本地高速 SSD，兼顾极速加载与云盘持久化）
   - `input/`、`output/`、`user/default/workflows/` 与 `comfy.settings.json`：软链接到云盘实时持久化
   - `lora_workspace/{datasets,configs,outputs}`：LoRA 数据集、训练配置与输出权重
2. **ComfyUI 绘图**：在本地高速 SSD 部署 ComfyUI（可选自动安装 `ComfyUI-Manager` 与自定义节点），通过 `uv` 快速安装依赖，支持 **后台运行**（不阻塞其他单元格，可边跑图边从 HF 下载模型）以及 **Colab 原生代理 / Cloudflare Tunnel / ngrok** 三种 Web UI 访问方式。
3. **LoRA 训练（炼丹）**：在独立虚拟环境（`/content/trainers/`）中按需安装并运行两套训练器：
   - `kohya-ss/sd-scripts`（Anima / SDXL / Flux LoRA）
   - `ostris/ai-toolkit`（Krea 2 / MOSS-Image LoRA）
4. **常用工具箱**：内置模型/LoRA 多线程下载（`aria2c`，支持直存本地 SSD 极速加载或保存到云盘）、残留进程与显存清理、以及退出前安全卸载 Google Drive。

## 索引导航

- **工作流归档**：[`workflows/README.md`](./workflows/README.md)
- **跑图记录**：[`generations/README.md`](./generations/README.md)（模板：[`generations/_template.md`](./generations/_template.md)）
- **LoRA 炼丹记录**：[`lora-training/README.md`](./lora-training/README.md)（模板：[`lora-training/_template.md`](./lora-training/_template.md)）

## 归档规范

- **命名建议**：按 `YYYY-MM-DD_<主题或实验名>/` 建立子目录（如 `generations/2026-12-23_flux_portrait/`、`lora-training/2026-12-23_anima_style_v1/`）。
- **大文件隔离**：`.gitignore` 已默认忽略 `.safetensors`、`.ckpt`、`.pt`、`.tar.gz`、完整数据集与 `session.json` 等文件。仓库仅保留轻量级的 Markdown 笔记、配置文件（`.toml`/`.yaml`/`.json`）以及用于展示对比的精选样图。
