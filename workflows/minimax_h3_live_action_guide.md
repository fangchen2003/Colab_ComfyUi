# MiniMax H3 真人 AI 长视频制作与分场拼接速查手册

配合 [`notebooks/Colab_MiniMax_H3_Video.ipynb`](../notebooks/Colab_MiniMax_H3_Video.ipynb) 使用，面向 **5～15 分钟真人剧情短片**，基于 **ComfyUI + `ComfyUI-MiniMaxH3-Director-Enhanced`** 落地。

---

## 一、长片生产架构（为什么必须“分场渲染 + FFmpeg 总拼”）

- **单场控制在 15–45 秒**（对应 2–5 个镜头，每个镜头建议 **≥ 3 秒**）：`H3 Director` 会自动切成多个 ~10 秒 Render Parts 在隐空间无缝衔接音画，既能保证场内连贯，又能避免单次队列过长导致画质漂移或 Colab 断线丢进度。
- **按场归档**：每场满意的成片放入云盘 `projects/<PROJECT_NAME>/rendered_scenes/`，统一按顺序命名（如 `S01_office_intro.mp4`、`S02_corridor_talk.mp4`），最后用笔记本第 5 节一键标准化、统一响度并拼接成 5–15 分钟成片。

### 双层云端 LLM 编剧协同（0 显存占用）
1. **笔记本内置总编剧（`1.2`–`1.3`）**：接入 OpenAI 兼容 API（Gemini / DeepSeek / OpenAI / Qwen / OpenRouter / 自定义中转），先用 `1.2` 生成 `bible_and_outline.json` 与 `01_资产与分场总纲.md`（锁定全片角色 `@Handle`、服装连戏锁、定妆生图提示词与分场表），再用 `1.3` 逐场展开可直接粘贴进 `H3 Director` 的 `What happens?` / `Spoken` 脚本与全片 `subtitles_draft.srt`（支持填 `SCENE_RANGE="S03"` + `OVERWRITE_EXISTING=True` 单场重写）。
2. **ComfyUI 画布内置 `H3 AI Loader`（`4.1` 自动鉴权）**：在 Colab Secrets 配置 `LLM_API_KEY`（或运行过 `1.2`）后，`4.1` 启动 H3 ComfyUI 时会自动透传 `MINIMAX_DIRECTOR_VLM_API_KEY` / `OPENAI_API_KEY` 环境变量。画布中将 `H3 AI Loader` 设为 `Source: API / Custom`，填好 `Base URL` 与 `Model`（Key 栏留空），即可使用卡片 `Analyze`、一键拆分镜与单镜 `Enhance`。

---

## 二、开工前必做：全片“视觉 + 声线”锚点资产清单

在生成第 1 个镜头前，先把所有跨场复用的资产放进 `projects/<PROJECT_NAME>/`（并复制到 `input/` 或直接在 H3 Director 卡片上传）：

1. **真人角色定妆照（`characters/`）**
   - 每位主角准备 **1 张正面高清晰自然光实拍照**（无过度磨皮/塑料感）；
   - 如需补充侧面/背面/全身图，在 `H3 Context Image` 中必须将补充图的 **`Belongs to`** 设为该主角卡片，否则 H3 会当成两个不同的人来回跳脸。
2. **角色专属声线（`voices/` + 本机 Irodori-TTS v5 双模式锚定）**
   - 在笔记本运行 `1.4`（从云盘 `音频视频/TTS` 解包至独立 `/content/upstream-v5` 环境并核对 `Irodori-TTS-v5-Small-Quantized` 与 `Semantic-DACVAE-Japanese-32dim`），再通过 `1.5` 编辑 `scripts/voice_cast.json` 绑定已有参考音目录（如 `kayoko-pilot/refs`、`mika-pilot/refs`）或用 `voice_caption` 纯文本捏声：
     - **模式 A（声线锚点 `voice_anchors`）**：为每位角色合成 5–10 秒干净声线锚点 `.wav` 并自动同步至 `input/irodori_voices/<PROJECT_NAME>/`；在 `H3 Context Audio` 设为 **`Use as: Voice`** + **`Whose voice: @角色`**，即可让 H3 跨 20+ 场次（含中文/日语跨语言）保持统一音色。
     - **模式 B（逐场原声对口型 `scene_dialogue`）**：按 `1.3` 分镜脚本逐镜合成台词并拼装成整场 `S01_xxx_dialogue_lock.wav` 同步至 `input/irodori_scenes/<PROJECT_NAME>/`；在 `H3 Director` 时间轴右键设为 **`Audio use: lock (exact audio)`**，原样锁定 Irodori 演绎并驱动精准对口型（日语剧情片最佳）。
3. **主场景空镜图（`scenes_ref/`）**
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
| S03 | `S03_door_close.mp4` | 10s（1 镜） | `FL2VA`（Workflow 4） | `S02_last_frame.png`（由 5.1 抽取） | 末帧无缝续接 |

---

## 四、`H3 Director` 单镜提示词写法与参数避坑

### 1. 每个镜头（Shot）必写四要素
1. **景别与清晰运镜**（必须写一句明确运镜，否则 H3 会自行乱切机位）：如 `Medium close-up, slow handheld push-in toward @Lin.`
2. **人物朝向与具体动作**（明确方向，避免倒走/反身）：如 `@Lin turns her head to the left, sets the porcelain cup gently on the wooden table, and looks straight at @Chen with a calm expression.`
3. **精准对白（填在 `Spoken` 栏，不要混在画面描述里）**：
   - 选择说话人 `@Lin`、语言 `Chinese`、语气（如 `quietly and firmly`），再填逐字台词；Director 会自动编译成官方 `<Subject 1> (S1) says, <d>[Chinese] ...</d>` 格式。
4. **环境声与配乐（`overall_soundscape` / `non_diegetic_music`）**：
   - 写清环境底噪（如 `soft cafe room tone, distant rain on window glass, gentle clink of ceramic cup`），让原生立体声更有真实临场感。

### 2. 关键参数避坑表

| 项目 | 推荐设置 | 原因说明 |
| :--- | :--- | :--- |
| **Ref2V Turbo LoRA 步数** | **6 步**（而非 4 步） | `minimax_h3_ref2v_turbo_4step_v0.1` 跑 4 步容易发灰/出现白雾，调到 6 步画质干净得多 |
| **FL2V Turbo LoRA 步数** | **8 步** | 搭配 `minimax_h3_fl2v_turbo_8step_v1.0` 效果最稳 |
| **原生画幅（短边 768）** | 横屏 `1344×768` / 竖屏 `768×1344` | 严格落在 H3 原生训练画幅与 32 倍数约束内，兼顾细节与显存 |
| **A100 40GB 显存参数** | 不开 `--highvram` | `ref2va`(21G) + `qwen3vl_32b`(15.7G) + VAE(5.8G) ≈ 42.5G，40G 卡必须用 `normalvram` 自动换出 |
| **局部瑕疵修复** | 用内置 `Retake Stitch` | 某场里仅 1 段口型或动作翻车时局部重拍，无需重跑整场 |
| **超 60 秒单场防 OOM** | 用 `NG Collect Video` 替代 `NG Collect` | 逐段写盘，避免长片全帧常驻内存 |
