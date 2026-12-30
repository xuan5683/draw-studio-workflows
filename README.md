# Draw Studio Workflows

这里专门收录并公开分享 **Draw Studio** 在长期实战中打磨沉淀下来的 **ComfyUI 工作流合集**。  
每个专题独立建目录维护，内含**可直接拖入 ComfyUI 网页画布使用的完整 UI 工作流 JSON**（带中文分组与节点说明）、**1:1 对应的 API 格式 JSON**，以及详尽的**前置条件、模型目录清单、适用场景与实战避坑注意事项**。

> **使用 AI 编程助手（Claude Code / Cursor / Codex / Antigravity / Gemini CLI 等）？**  
> 直接把本仓库交给你的 AI 并让它先读 **[AGENTS.md](./AGENTS.md)** —— 里面已写好 ComfyUI 自动体检、本机模型文件名映射、选型决策树与避坑红线，AI 可以一步帮你配通并跑出图。

---

## 工作流目录索引

| 专题目录 | 内容说明 | 包含工作流数 | 状态 |
|---|---|---|---|
| [anime-outfit-swap/](./anime-outfit-swap/) | **二次元换衣完整工作流合集**：涵盖 SDXL 局部精准文字换衣、SDXL 参考图试穿、Qwen-Image-Edit-2511 原图像素直锁单/双图换衣、MOSS-Image 自然语言换衣，以及配套的「纯服装无头人台三视图提取」闭环。 | 5 套（UI 版 + API 版） | 已发布 |

> 后续会陆续补充更多实战专题工作流，欢迎 Star / Watch 关注更新。

---

## 快速导入 ComfyUI 使用

1. 进入上方对应专题目录，下载需要的 `.json` 文件（**根目录下的 `.json` 为 UI 直拖版**；`api/*.api.json` 为脚本自动化调用版）。
2. 打开本地 ComfyUI 网页端，将 `.json` 文件**直接拖拽进浏览器画布**即可加载完整节点与中文分组注释。
3. **请务必先阅读对应专题目录下的 `README.md`**，确认已安装所需自定义节点与模型文件；若导入后部分模型下拉框标红，直接在对应 Loader 节点下拉菜单重新选择你本机的模型文件名即可。

---

## 通用环境建议

- **ComfyUI 版本**：建议使用较新版本（实测环境：`ComfyUI 0.46.0` / `PyTorch 2.11 + CUDA 12.8`），可原生免插件支持 `DifferentialDiffusion`、`SetUnionControlNetType`、`TextEncodeQwenImageEditPlus`、`ModelSamplingAuraFlow`、`CFGNorm`、`GetImageSize` 等核心节点。
- **推荐显存**：
  - SDXL 二次元换衣链（`01` / `02`）：建议 **12GB 及以上显存**（8GB 开启 `--lowvram` 亦可运行）；
  - Qwen-Image-Edit-2511 GGUF / MOSS-Image Turbo INT8（`03` / `04` / `05`）：建议 **16GB 显存**流畅运行（配合 8 步加速与 ≤ 1MP 分辨率控制）。
- **自定义节点安装**：强烈建议通过 [ComfyUI-Manager](https://github.com/ltdrdata/ComfyUI-Manager) 一键安装缺失节点（`Install Missing Custom Nodes`）。

---

## 开源许可

本仓库中的所有工作流 JSON 与说明文档采用 [MIT License](./LICENSE) 开源分享，允许自由学习、修改与二次分发。  
各底模、LoRA、ControlNet 及第三方 ComfyUI 插件请遵循其各自原作者的开源或使用许可协议。
