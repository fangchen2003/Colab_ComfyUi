# MiniMax H3 真人 AI 长视频制作与分场拼接速查手册

配合三阶段分离版笔记本使用（通过云盘 `projects/<PROJECT_NAME>/project_state.json` 自动同步进度；旧版一体化 [`Colab_MiniMax_H3_Video.ipynb`](../notebooks/Colab_MiniMax_H3_Video.ipynb) 保留兼容），面向 **5～15 分钟真人剧情短片**，基于 **ComfyUI + `ComfyUI-MiniMaxH3-Director-Enhanced`** 落地：

- **阶段 1（免费 CPU / T4-L4）**：[`H3_01_Script_And_Voice.ipynb`](../notebooks/H3_01_Script_And_Voice.ipynb) — AI 编剧分场、角色/场景资产同步、本机 Irodori-TTS v5 配音锚定
- **阶段 2（A100 / G4 专用）**：[`H3_02_ComfyUI_Render.ipynb`](../notebooks/H3_02_ComfyUI_Render.ipynb) — ComfyUI + `H3 Director` 渲染、单场剧本速查卡、一键验收归档与抽末帧
- **阶段 3（免费 CPU）**：[`H3_03_Post_And_Stitch.ipynb`](../notebooks/H3_03_Post_And_Stitch.ipynb) — 场次盘点、按实测时长校准 SRT、FFmpeg 批量总拼与响度统一

---

## 一、长片生产架构（为什么必须“算力分离 + 分场渲染 + FFmpeg 总拼”）

- **按需使用 GPU**：写剧本、同步图片和最终 FFmpeg 拼接在免费 CPU 运行时完成；Irodori-TTS 配音用 T4/L4 即可；**仅在真正跑视频推理时才开 A100/G4**，每拍完一场立刻归档到云盘，随时可断开高算力机器。
- **云盘进度中心（`project_state.json`）**：三个笔记本共用 `/content/drive/MyDrive/ComfyUI_MiniMaxH3/projects/<PROJECT_NAME>/project_state.json`，每次挂载都会自动扫描 `scripts/`、`voices/`、`rendered_scenes/` 与 `last_frames/`，实时打印全片完成度（如 `S01 ✅ / S02 ⏳`）。
- **单场控制在 15–45 秒**（对应 2–5 个镜头，每个镜头建议 **≥ 3 秒**）：`H3 Director` 会自动切成多个 ~10 秒 Render Parts 在隐空间无缝衔接音画，既能保证场内连贯，又能避免单次队列过长导致画质漂移或 Colab 断线丢进度。
- **按场归档**：在 `H3_02` 每渲染完一场，直接运行 `4.3` 一键复制到云盘 `rendered_scenes/`（统一命名 `S01_xxx.mp4`、`S02_xxx.mp4`）、可选抽取末帧并更新 `project_state.json`；全片完成后切去免费 CPU 的 `H3_03` 一次出片。

### 双层云端 LLM 编剧协同（0 显存占用）
1. **阶段 1 总编剧（`H3_01` 的 `2.1`–`2.2`，免费 CPU）**：接入 OpenAI 兼容 API（Gemini / DeepSeek / OpenAI / Qwen / OpenRouter / 自定义中转），先用 `2.1` 生成 `bible_and_outline.json` 与 `01_资产与分场总纲.md`（锁定全片角色 `@Handle`、服装连戏锁、定妆生图提示词与分场表），再用 `2.2` 逐场展开可直接粘贴进 `H3 Director` 的 `What happens?` / `Spoken` 脚本与全片 `subtitles_draft.srt`（支持填 `SCENE_RANGE="S03"` + `OVERWRITE_EXISTING=True` 单场重写）。
2. **阶段 2 ComfyUI 内置 `H3 AI Loader`（`H3_02` 的 `4.1` 自动鉴权）**：在 Colab Secrets 配置 `LLM_API_KEY` 后，`4.1` 启动 H3 ComfyUI 时会自动透传 `MINIMAX_DIRECTOR_VLM_API_KEY` / `OPENAI_API_KEY` 环境变量。画布中将 `H3 AI Loader` 设为 `Source: API / Custom`，填好 `Base URL` 与 `Model`（Key 栏留空），即可使用卡片 `Analyze`、一键拆分镜与单镜 `Enhance`。

---

## 二、开工前必做：全片“视觉 + 声线”锚点资产清单

在进入阶段 2（A100/G4）前，先在阶段 1（`H3_01`）把所有跨场复用的资产放进 `projects/<PROJECT_NAME>/` 并同步到 ComfyUI `input/`：

1. **真人角色定妆照（`characters/` -> `H3_01` 的 `3.1` 一键同步）**
   - 每位主角准备 **1 张正面高清晰自然光实拍照**（无过度磨皮/塑料感）；
   - 如需补充侧面/背面/全身图，在 `H3 Context Image` 中必须将补充图的 **`Belongs to`** 设为该主角卡片，否则 H3 会当成两个不同的人来回跳脸。
2. **角色专属声线（`voices/` + `H3_01` 的 `4.1`–`4.2` 本机 Irodori-TTS v5 双声源并行锚定）**
   - 运行 `4.1`（从云盘 `音频视频/TTS` 解包至独立 `/content/upstream-v5` 环境并核对 `Irodori-TTS-v5-Small-Quantized` 与 `Semantic-DACVAE-Japanese-32dim`），再在 `4.2` 中自由选择声源（**参考音克隆与纯文本捏声并行保存、互不覆盖**）：
     - **`VOICE_SOURCE_MODE` + `QUICK_REF_BINDINGS`**：支持全局切换（`auto` / `ref_audio` / `voice_caption`）或按角色混搭（例如 `@Saki=/content/drive/MyDrive/音频视频/TTS/kayoko-pilot/refs; @Hina=caption`）。
     - **模式 A（多候选声线锚点 `voice_anchors` + `apply_anchor_pick`）**：自动使用纯日语/英语 `voice_caption`（自动拦截中文防崩音），默认每角色生成 **3 条候选** 并在单元格内直接试听，满意后填 `ANCHOR_PICK_SPEC`（如 `@Saki=2, @Hina=1`）运行 `apply_anchor_pick` 即可秒锁正式锚点并同步至 `input/irodori_voices/<PROJECT_NAME>/`；在 `H3 Context Audio` 中起**独立名称**（如 `SakiVoice`），设为 **`Use as: Voice`** + **`Whose voice: Saki`**。
     - **模式 B（逐场原声对口型 `scene_dialogue`）**：保持角色稳定日语 `style_caption`（默认 `CFG_SCALE_STYLE=3.5`），并将分镜情绪自动映射为规范 Irodori `[tag]` 短标签，按场次拼装为整场 `S01_xxx_dialogue_lock.wav` 同步至 `input/irodori_scenes/<PROJECT_NAME>/`；在 `H3 Director` 时间轴右键设为 **`Audio use: lock (exact audio)`**。
3. **主场景空镜图（`scenes_ref/` -> `H3_01` 的 `3.1` 一键同步）**
   - 频繁出现的室内/外景各准备 1 张统一光照的空镜参考图，避免切换机位时环境跳变。
4. **全局画风锁定卡片（`Look` Text Card）**
   - 写死一套实拍摄影风格描述，所有场次复用，例如：
     > `Live-action 35mm cinema film photography, realistic human skin texture with subtle pores and natural lighting, shallow depth of field, muted realistic color grading, natural film grain, authentic candid acting, no CGI look, no glossy airbrushed skin.`

---

## 三、剧本分场表模板（建议先用 LLM 把原剧本拆成此格式）

| 场次编号 | 输出文件名 | 建议时长 | 推荐模式 | 出场资产卡片 | 衔接方式 |
| :--- | :--- | :---: | :--- | :--- | :--- |
| S01 | `S01_cafe_meet.mp4` | 25s（3 镜） | `Ref2VA`（Workflow 2） | `@Lin` + `@Chen` + `@LinVoice` + `@ChenVoice` + `@Cafe` | 开场硬入 |
| S02 | `S02_street_follow.mp4` | 20s（2 镜） | `Ref2VA`（Workflow 2） | `@Lin` + `@StreetNight` | 硬切转场 |
| S03 | `S03_door_close.mp4` | 10s（1 镜） | `FL2VA`（Workflow 4） | `S02_last_frame.png`（由 `H3_02` 的 `4.3` 抽取） | 末帧无缝续接 |

---

## 四、`H3 Director` 单镜提示词写法与参数避坑

### 1. 每个镜头（Shot）必写四要素
1. **景别与清晰运镜**（必须写一句明确运镜，否则 H3 会自行乱切机位）：如 `Medium close-up, slow handheld push-in toward @Lin.`
2. **人物朝向与具体动作**（明确方向，避免倒走/反身）：如 `@Lin turns her head to the left, sets the porcelain cup gently on the wooden table, and looks straight at @Chen with a calm expression.`
3. **精准对白（填在 `Spoken` 栏，不要混在画面描述里）**：
   - 选择说话人 `@Lin`、语言 `Chinese` / `Japanese`、语气（如 `quietly and firmly`），再填逐字台词；Director 会自动编译成官方 `<Subject 1> (S1) says, <d>[Chinese] ...</d>` 格式。
4. **环境声与配乐（`overall_soundscape` / `non_diegetic_music`）**：
   - 写清环境底噪（如 `soft cafe room tone, distant rain on window glass, gentle clink of ceramic cup`），让原生立体声更有真实临场感。

### 2. 关键参数与常见报错避坑表

| 项目 | 推荐设置 | 原因说明 |
| :--- | :--- | :--- |
| **Ref2V Turbo LoRA 步数** | **6 步**（而非 4 步） | `minimax_h3_ref2v_turbo_4step_v0.1` 跑 4 步容易发灰/出现白雾，调到 6 步画质干净得多 |
| **FL2V Turbo LoRA 步数** | **8 步** | 搭配 `minimax_h3_fl2v_turbo_8step_v1.0` 效果最稳 |
| **原生画幅（短边 768）** | 横屏 `1344×768` / 竖屏 `768×1344` | 严格落在 H3 原生训练画幅与 32 倍数约束内，兼顾细节与显存 |
| **A100 40GB 显存参数** | 不开 `--highvram` | `ref2va`(21G) + `qwen3vl_32b`(15.7G) + VAE(5.8G) ≈ 42.5G，40G 卡必须用 `normalvram` 自动换出 |
| **Context 卡片连线与命名** | 图接 `image_*`、音接 `audio_*`、音频卡另起名 | 音频卡若与角色图同名会报 `name used twice`（应命名为 `AoiVoice` 并在 `Whose voice` 选 `Aoi`）；接错 `video_*` 端口会报 `Connect a video Context node` |
| **Preview VAE (`taeh3`) 报错** | 不下载 9.79MB 的 `taeh3.safetensors` | `Kijai/MiniMax-H3-TAE` 为 2D 预览文件，与 `NGProjectRender` 自动加载的 `comfy.sd.VAE()` 不兼容，会触发 `ERROR: VAE is invalid: None`；`H3_02` 已默认关闭并自动清理该不兼容文件 |
| **局部瑕疵修复** | 用内置 `Retake Stitch` | 某场里仅 1 段口型或动作翻车时局部重拍，无需重跑整场 |
| **超 60 秒单场防 OOM** | 用 `NG Collect Video` 替代 `NG Collect` | 逐段写盘，避免长片全帧常驻内存 |

