# Colab ComfyUI 跑图与炼丹记录

[![Open In Colab (跑图与炼丹)](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/fangchen2003/Colab_ComfyUi/blob/main/notebooks/Colab_Comfyui.ipynb)
[![Open In Colab (MiniMax H3 真人长视频)](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/fangchen2003/Colab_ComfyUi/blob/main/notebooks/Colab_MiniMax_H3_Video.ipynb)

本仓库用于归档个人在 Google Colab 中使用 **ComfyUI** 进行图像生成（跑图）、**LoRA 训练（炼丹）** 以及 **MiniMax H3 真人 AI 长视频生产** 的实验过程、工作流配置、参数笔记与结果对比。

## 目录结构

```text
.
├── notebooks/
│   ├── Colab_Comfyui.ipynb            # Colab 交互式笔记本（ComfyUI 绘图 + LoRA 训练）
│   └── Colab_MiniMax_H3_Video.ipynb   # Colab 独立笔记本（MiniMax H3 真人长视频 + FFmpeg 多场拼接，A100/G4）
├── workflows/                         # ComfyUI 工作流 JSON 与实战手册归档
├── generations/                       # 跑图记录（按日期/主题归档样图、提示词、参数与复现笔记）
└── lora-training/                     # LoRA 炼丹记录（按模型/实验归档配置、超参、Loss 与评测对比）
```

## Colab 运行环境说明

### 1) 跑图与炼丹：[`notebooks/Colab_Comfyui.ipynb`](./notebooks/Colab_Comfyui.ipynb)

按分区块交互式运行（支持 Colab 表单参数）：

1. **云盘挂载与目录持久化**：Google Drive 中的 `/content/drive/MyDrive/ComfyUI` 保存持久化资产，与 Colab 本地 SSD `/content/ComfyUI` 协同工作：
   - `models/`：通过 `extra_model_paths.yaml` 实现 **本地 SSD + 云盘混合加载**（同名优先本地高速 SSD，兼顾极速加载与云盘持久化）
   - `input/`、`output/`、`user/default/workflows/` 与 `comfy.settings.json`：软链接到云盘实时持久化
   - `lora_workspace/{datasets,configs,outputs}`：LoRA 数据集、训练配置与输出权重
2. **ComfyUI 绘图**：在本地高速 SSD 部署 ComfyUI（可选自动安装 `ComfyUI-Manager` 与自定义节点），通过 `uv` 快速安装依赖，支持 **后台运行**（不阻塞其他单元格，可边跑图边从 HF 下载模型）以及 **Colab 原生代理 / Cloudflare Tunnel / ngrok** 三种 Web UI 访问方式。
3. **LoRA 训练（炼丹）**：在独立虚拟环境（`/content/trainers/`）中按需安装并运行两套训练器：
   - `kohya-ss/sd-scripts`（Anima / SDXL / Flux LoRA）
   - `ostris/ai-toolkit`（Krea 2 / MOSS-Image LoRA）
4. **常用工具箱**：内置模型/LoRA 多线程下载（`aria2c`，支持直存本地 SSD 极速加载或保存到云盘）、残留进程与显存清理、以及退出前安全卸载 Google Drive。

### 2) MiniMax H3 真人长视频：[`notebooks/Colab_MiniMax_H3_Video.ipynb`](./notebooks/Colab_MiniMax_H3_Video.ipynb)

独立于跑图/炼丹环境（本地独立目录 `/content/ComfyUI_MiniMaxH3`、端口 `8189`、云盘默认目录 `/content/drive/MyDrive/ComfyUI_MiniMaxH3`），面向 **Colab A100（40G/80G）与 G4（RTX PRO 6000 Blackwell 96G）** 的 5–15 分钟真人 AI 长视频生产管线：

1. **双层云端 LLM 编剧内置（0 显存占用）**：`1.2`–`1.3` 接入任意 OpenAI 兼容 API 一键生成全片人物/场景圣经、逐场 `H3 Director` 可复制分镜脚本与 SRT 字幕草稿（支持单场重写与断点续写）；`4.1` 启动时自动透传 API Key 环境变量供 ComfyUI 内置 `H3 AI Loader` 使用。
2. **本地 Irodori-TTS v5 角色配音锚定**：`1.4`–`1.5` 复用云盘 `音频视频/TTS` 内的 `upstream-v5`、v5 量化模型与 DACVAE，在独立 `/content/upstream-v5` 虚拟环境运行（用完即退释放显存），同时支持**角色 5–10 秒声线锚点（Voice）**和**按分镜逐场合成原声轨（Audio Lock 精准对口型）**，并自动同步至 ComfyUI `input/`。
3. **导演工作流与权重一键部署**：自动部署 ComfyUI、`ComfyUI-MiniMaxH3-Director-Enhanced` 与 `ComfyUI-VideoHelperSuite`（可选 `ComfyUI-IrodoriTTS`），并按显存与磁盘空间一键拉取 `Comfy-Org/MiniMax-H3` 核心权重（`Ref2VA` / `FL2VA`、`qwen3vl_32b`、双 VAE、Turbo LoRA 与 `taeh3` 预览小 VAE）。
4. **A100 / G4 自适应显存策略**：启动时自动识别显存（G4 96G / A100 80G 启用 `--highvram`，A100 40G 自动回落默认 `normalvram` 避免爆显存），并按内核句柄精准管理 H3 进程与隧道。
5. **长片分场拼接工作台**：支持末帧抽取（供下一场首帧无缝衔接）、场次时长盘点与清单生成，以及 FFmpeg 批量统一规格/帧率、EBU R128 响度归一化、硬切/交叉淡化转场、全局 BGM 混音与中文字幕烧录。
6. **配套手册**：分场模板、人物/声线锁定规范、云端 LLM 编剧、Irodori-TTS 配音锚定与提示词速查见 [`workflows/minimax_h3_live_action_guide.md`](./workflows/minimax_h3_live_action_guide.md)。

## 索引导航

- **工作流归档**：[`workflows/README.md`](./workflows/README.md)
- **跑图记录**：[`generations/README.md`](./generations/README.md)（模板：[`generations/_template.md`](./generations/_template.md)）
- **LoRA 炼丹记录**：[`lora-training/README.md`](./lora-training/README.md)（模板：[`lora-training/_template.md`](./lora-training/_template.md)）

## 归档规范

- **命名建议**：按 `YYYY-MM-DD_<主题或实验名>/` 建立子目录（如 `generations/2026-12-23_flux_portrait/`、`lora-training/2026-12-23_anima_style_v1/`）。
- **大文件隔离**：`.gitignore` 已默认忽略 `.safetensors`、`.ckpt`、`.pt`、`.tar.gz`、完整数据集与 `session.json` 等文件。仓库仅保留轻量级的 Markdown 笔记、配置文件（`.toml`/`.yaml`/`.json`）以及用于展示对比的精选样图。
