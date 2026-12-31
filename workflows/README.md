# ComfyUI 工作流归档

此目录用于存放可复用的 ComfyUI 工作流 JSON 文件。建议按底模或用途命名，例如：`flux_txt2img_base.json`、`sdxl_img2img_upscale.json`。

## 工作流列表

| 工作流 / 文档 | 适用底模 | 用途说明 | 关键自定义节点 | 更新日期 |
| :--- | :--- | :--- | :--- | :--- |
| [`minimax_h3_live_action_guide.md`](./minimax_h3_live_action_guide.md) | MiniMax H3 (`Ref2VA` / `FL2VA`) | 真人 AI 长视频（5–15 分钟）分场、锚点锁定、提示词与 FFmpeg 拼接速查 | `ComfyUI-MiniMaxH3-Director-Enhanced` | 2026-12-26 |
| [`anima_krea2_twopass.json`](./anima_krea2_twopass.json) | Anima Base v1.0 + Krea 2 Turbo (BF16) | 同 VAE（`qwen_image_vae`）二采：Anima 打底 → SesquiLSR 潜空间超分 → Krea 2 全精度精修 → ColorMatch 防偏色与滑块对比 | `SesquiLSR`、`rgthree-comfy`、`ComfyUI-KJNodes` | 2026-12-30 |
| [`moss_krea2_twopass.json`](./moss_krea2_twopass.json) | MOSS-Image (BF16) + Krea 2 Turbo / RAW (BF16) | 跨 VAE 二采进阶版：MOSS 全精度构图/文字打底 → Lanczos 缩放 → 可选分区域面部保护（`BatchCLIPSeg` + `DifferentialDiffusion`）→ 零冲突通用纯净摄影材质提示词 Krea 2 精修（`denoise=0.28` 固定种子对照）→ `ColorMatchV2` → 可选摄影后期（轻微高光晕染 + `ProPostFilmGrain` 暗部层次与细颗粒）与滑块对比；配套笔记本默认拉取 5 套 MOSS/Krea 2 常用 LoRA | `rgthree-comfy`、`ComfyUI-KJNodes`、`comfyui-propost`、`ComfyUI-Krea2Edit` | 2026-12-30 |
