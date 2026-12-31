# Colab ComfyUI 跑图与炼丹记录

本仓库用于归档个人在 Google Colab 中使用 **ComfyUI** 进行图像生成（跑图）、**全精度 BF16 二采精修**、**LoRA 训练（炼丹）** 以及 **MiniMax H3 真人 AI 长视频生产** 的实验过程、工作流配置、参数笔记与结果对比。

## 快速启动（Open In Colab）

| 场景 / 笔记本 | 推荐运行时 | 一键启动 |
| :--- | :---: | :---: |
| **通用跑图 & LoRA 炼丹** · [`Colab_Comfyui.ipynb`](./notebooks/Colab_Comfyui.ipynb) | L4 / A100 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/fangchen2003/Colab_ComfyUi/blob/main/notebooks/Colab_Comfyui.ipynb) |
| **二采：Anima + Krea 2（BF16 全精度 + 6 插件）** · [`Colab_Anima_Krea2_TwoPass.ipynb`](./notebooks/Colab_Anima_Krea2_TwoPass.ipynb) | **A100 High-RAM** | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/fangchen2003/Colab_ComfyUi/blob/main/notebooks/Colab_Anima_Krea2_TwoPass.ipynb) |
| **二采：MOSS-Image + Krea 2（BF16 全精度 + 8 插件 + 5 套默认 LoRA）** · [`Colab_MOSS_Krea2_TwoPass.ipynb`](./notebooks/Colab_MOSS_Krea2_TwoPass.ipynb) | **A100 High-RAM** | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/fangchen2003/Colab_ComfyUi/blob/main/notebooks/Colab_MOSS_Krea2_TwoPass.ipynb) |
| **MiniMax H3 阶段 1：AI 编剧与配音** · [`H3_01_Script_And_Voice.ipynb`](./notebooks/H3_01_Script_And_Voice.ipynb) | 免费 CPU / T4-L4 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/fangchen2003/Colab_ComfyUi/blob/main/notebooks/H3_01_Script_And_Voice.ipynb) |
| **MiniMax H3 阶段 2：ComfyUI 分场渲染** · [`H3_02_ComfyUI_Render.ipynb`](./notebooks/H3_02_ComfyUI_Render.ipynb) | A100 / G4 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/fangchen2003/Colab_ComfyUi/blob/main/notebooks/H3_02_ComfyUI_Render.ipynb) |
| **MiniMax H3 阶段 3：FFmpeg 长片总拼** · [`H3_03_Post_And_Stitch.ipynb`](./notebooks/H3_03_Post_And_Stitch.ipynb) | 免费 CPU | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/fangchen2003/Colab_ComfyUi/blob/main/notebooks/H3_03_Post_And_Stitch.ipynb) |

## 目录结构

```text
.
├── notebooks/
│   ├── Colab_Comfyui.ipynb             # Colab 交互式笔记本（ComfyUI 绘图 + LoRA 训练）
│   ├── Colab_Anima_Krea2_TwoPass.ipynb # 【二采】Anima Base v1.0 + Krea 2 Turbo (BF16) 同 VAE 潜空间二采
│   ├── Colab_MOSS_Krea2_TwoPass.ipynb  # 【二采】MOSS-Image + Krea 2 Turbo/RAW (BF16) 面部保护 + 摄影质感二采
│   ├── H3_01_Script_And_Voice.ipynb    # 【推荐】MiniMax H3 阶段 1：AI 编剧、资产同步与 Irodori-TTS 配音（CPU / T4-L4）
│   ├── H3_02_ComfyUI_Render.ipynb      # 【推荐】MiniMax H3 阶段 2：ComfyUI 分场视频渲染与验收归档（A100 / G4 专用）
│   ├── H3_03_Post_And_Stitch.ipynb     # 【推荐】MiniMax H3 阶段 3：FFmpeg 批量总拼、响度统一与字幕合成（免费 CPU）
│   └── Colab_MiniMax_H3_Video.ipynb    # MiniMax H3 旧版一体化笔记本（保留历史兼容）
├── workflows/                          # ComfyUI 工作流 JSON 与实战手册归档
├── generations/                        # 跑图记录（按日期/主题归档样图、提示词、参数与复现笔记）
└── lora-training/                      # LoRA 炼丹记录（按模型/实验归档配置、超参、Loss 与评测对比）
```

## Colab 运行环境说明

### 1) 通用跑图与炼丹：[`notebooks/Colab_Comfyui.ipynb`](./notebooks/Colab_Comfyui.ipynb)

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

### 2) 专用二采工作流（A100 High-RAM 全精度 BF16 + 黄金插件集）

面向 **A100 High-RAM** 优化，默认全程拉取 **无量化 BF16 全精度权重** 直存 Colab 本地 SSD（也支持下拉一键切换量化），并在 `2.1` 自动安装画质/体验插件（基础 6 插件：`rgthree-comfy`、`SesquiLSR`、`ComfyUI-KJNodes`、`RES4LYF`、`ComfyUI-Crystools`、`ComfyUI-Lora-Manager`；MOSS+Krea 2 另含 `comfyui-propost` 与 `ComfyUI-Krea2Edit`，共 8 插件）及自动写入对应工作流 JSON：

- **Anima + Krea 2**（[`Colab_Anima_Krea2_TwoPass.ipynb`](./notebooks/Colab_Anima_Krea2_TwoPass.ipynb) / [`anima_krea2_twopass.json`](./workflows/anima_krea2_twopass.json)）：同 VAE（`qwen_image_vae`）潜空间直通，经 `SesquiLSR` 无损超分后交给 Krea 2 Turbo BF16 精修，搭配 `ColorMatchV2` 防偏色、`Image Comparer` 滑块对比与 `Fast Groups Muter` 一键关 Pass 2 抽卡。
- **MOSS-Image + Krea 2**（[`Colab_MOSS_Krea2_TwoPass.ipynb`](./notebooks/Colab_MOSS_Krea2_TwoPass.ipynb) / [`moss_krea2_twopass.json`](./workflows/moss_krea2_twopass.json)）：MOSS-Image BF16（`Qwen3.5-9B BF16`）负责复杂中英文长提示词、人物设计与文字打底，经跨 VAE Lanczos 缩放后交给 Krea 2（`3.1` 可选 `Turbo` / `RAW` / `both`，并默认拉取 5 套常用 LoRA：`MOSS Mini Turbo 4/8 步`、`Realism Enhancer`、`Krea 2 Realism`、`Chinese Beauty Portrait KR2`、`Krea 2 Identity Edit V2`）按零冲突通用纯净摄影材质提示词与 `denoise=0.28`（固定种子方便 `0.25/0.28/0.35` 对照）精修；内置可一键跳过的**分区域面部身份保护**（`BatchCLIPSeg` + `DifferentialDiffusion`）与**摄影后期质感**（轻微高光晕染 + `ProPostFilmGrain`），配合 `ColorMatchV2`、滑块对比、双快捷键开关与 `ComfyUI-Krea2Edit` 锁脸/指令改图节点。

### 3) MiniMax H3 真人长视频（推荐：三阶段算力分离 + 云盘进度协同）

独立于跑图/炼丹环境（本地独立目录 `/content/ComfyUI_MiniMaxH3`、端口 `8189`、云盘默认目录 `/content/drive/MyDrive/ComfyUI_MiniMaxH3`），通过共享的云盘进度文件 **`projects/<PROJECT_NAME>/project_state.json`** 在三个轻量级笔记本之间无缝交接进度，**仅在真正渲染视频时才开启 A100 / G4，最大限度节省算力**：

| 阶段 | 笔记本 | 推荐运行时 | 核心职责 |
| :---: | :--- | :---: | :--- |
| **阶段 1** | [`H3_01_Script_And_Voice.ipynb`](./notebooks/H3_01_Script_And_Voice.ipynb) | **免费 CPU**（配音切 **T4 / L4**） | 云端 OpenAI 兼容 LLM 编剧（人物圣经、分场脚本、SRT 草稿）、定妆照/空镜同步至 `input/`、本机 Irodori-TTS v5 声线锚点 & 逐场 Lock 对口型音轨 |
| **阶段 2** | [`H3_02_ComfyUI_Render.ipynb`](./notebooks/H3_02_ComfyUI_Render.ipynb) | **A100（40G/80G）或 G4（96G）** | 部署 ComfyUI + `H3 Director`（自动同步内置模板并规避不兼容 `taeh3` 崩溃）、拉取核心权重、A100/G4 自适应显存启动、单场剧本速查卡（`4.2`）与单场归档/抽末帧（`4.3`） |
| **阶段 3** | [`H3_03_Post_And_Stitch.ipynb`](./notebooks/H3_03_Post_And_Stitch.ipynb) | **免费 CPU** | 自动盘点已渲染场次生成 `scene_list.txt`、按视频真实时长重算 `subtitles_synced.srt`、FFmpeg 批量统一规格 + EBU R128 响度归一化 + 转场 + 可选 BGM/中文字幕烧录 |

- **云盘断点续作与存量项目兼容**：任意阶段挂载 Drive 后都会自动扫描 `scripts/`、`voices/`、`rendered_scenes/` 与 `last_frames/`，实时刷新 `project_state.json` 进度看板（已有的历史项目如 `demo_drama_ep01` 无需手动迁移，直接填入相同 `PROJECT_NAME` 即可续接）。
- **安全与隔离约定**：`H3_02` 严格保留独立目录 `/content/ComfyUI_MiniMaxH3`、端口 `8189`、无破坏性存储初始化与按内核句柄精准停止进程（不使用全局 `pkill`）；API Key 仅保留在内存/Colab Secrets，绝不写入 `project_state.json` 或工作流文件。
- **旧版一体化笔记本**：[`notebooks/Colab_MiniMax_H3_Video.ipynb`](./notebooks/Colab_MiniMax_H3_Video.ipynb) 保留不动以兼容旧链接；新项目建议优先使用上方三阶段分离版。
- **配套手册**：分场模板、人物/声线锁定规范、云端 LLM 编剧、Irodori-TTS 配音锚定与提示词速查见 [`workflows/minimax_h3_live_action_guide.md`](./workflows/minimax_h3_live_action_guide.md)。


## 索引导航

- **工作流归档**：[`workflows/README.md`](./workflows/README.md)
- **跑图记录**：[`generations/README.md`](./generations/README.md)（模板：[`generations/_template.md`](./generations/_template.md)）
- **LoRA 炼丹记录**：[`lora-training/README.md`](./lora-training/README.md)（模板：[`lora-training/_template.md`](./lora-training/_template.md)）

## 归档规范

- **命名建议**：按 `YYYY-MM-DD_<主题或实验名>/` 建立子目录（如 `generations/2026-12-23_flux_portrait/`、`lora-training/2026-12-23_anima_style_v1/`）。
- **大文件隔离**：`.gitignore` 已默认忽略 `.safetensors`、`.ckpt`、`.pt`、`.tar.gz`、完整数据集与 `session.json` 等文件。仓库仅保留轻量级的 Markdown 笔记、配置文件（`.toml`/`.yaml`/`.json`）以及用于展示对比的精选样图。
