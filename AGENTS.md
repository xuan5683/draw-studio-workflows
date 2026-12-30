# AGENTS.md — AI 编程助手使用与协作指南

本文件专为使用 **AI 助手 / Coding Agent**（如 Claude Code、Cursor、Codex、Antigravity、Gemini CLI 等）的用户与维护者编写。  
当你接手本仓库、帮助用户把工作流跑起来或向本仓库新增专题工作流时，请**严格遵循本指南**。

---

## 1. 仓库定位与文件约定

本仓库公开收录 **Draw Studio** 在实战中沉淀的 ComfyUI 工作流合集，按专题分目录维护：

```text
draw-studio-workflows/
├── README.md                     # 人类总览与目录索引
├── AGENTS.md                     # 本文件（AI 助手专用操作与避坑规范）
├── LICENSE                       # MIT License
└── <topic-name>/                 # 每个独立专题一个文件夹（如 anime-outfit-swap/）
    ├── README.md                 # 该专题的选型表、前置条件、模型清单、适用与不适用场景
    ├── 01_*.json                 # ComfyUI UI 直拖版（含中文分组与 Note，拖入浏览器即用）
    └── api/
        └── 01_*.api.json         # 与 UI 版 1:1 对应的 ComfyUI Prompt API JSON（供脚本/自动化调用）
```

**自动化调用铁律**：
- 帮用户在 ComfyUI 网页端手动拖拽使用时，修改根目录的 **UI 版 `*.json`**；
- 帮用户写脚本通过 `POST /prompt` 批量调用 ComfyUI 时，一律使用 **`api/*.api.json`**，不要手写解析 UI 图。

---

## 2. 帮用户快速跑通工作流的标准步骤（用户侧 AI 必读）

当用户说「帮我把这个换衣工作流在我电脑上跑起来」时，**请按以下 4 步执行，切忌跳过体检盲目修改或直接报错**：

### 第 1 步：探测用户本机 ComfyUI 环境（不靠猜）
优先请求用户本地 ComfyUI 服务（默认 `http://127.0.0.1:8188`，若端口不同请先向用户确认）：
1. `GET /system_stats`：确认 ComfyUI 版本（建议 `≥ 0.45`，内置 `TextEncodeQwenImageEditPlus`、`DifferentialDiffusion`、`ModelSamplingAuraFlow`、`CFGNorm`、`GetImageSize` 等节点）及可用显存。
2. `GET /object_info`：
   - 核对目标工作流中所有 `class_type`（或 UI 节点 `type`）是否都已就绪；
   - 若缺失自定义节点，按对应专题 `README.md` 的插件表提示用户通过 **ComfyUI-Manager** 安装后重启；
   - 读取本机实际模型列表（`CheckpointLoaderSimple.ckpt_name`、`UNETLoader.unet_name`、`UnetLoaderGGUF.unet_name`、`CLIPLoader.clip_name`、`CLIPLoaderGGUF.clip_name`、`VAELoader.vae_name`、`LoraLoader.lora_name`、`ControlNetLoader.control_net_name`、`IPAdapterModelLoader.ipadapter_file`、`CLIPVisionLoader.clip_name`）。

### 第 2 步：按用户需求与硬件自动选型（以 `anime-outfit-swap/` 为例）

| 用户真实意图 | 推荐工作流 | 关键判定依据 |
|---|---|---|
| 全年龄高保真换衣、保留原图五官/发丝/道具/画风，或有单衣图/服装三视图 | `03_qwen_edit_2511_pixel_lock_outfit_swap` | 需 16GB 显存 + Qwen-Edit-2511 GGUF；免涂遮罩即可整图直出，涂遮罩还可走输出 B 无损回贴 |
| 文字描述（Tag）换衣、大跨度跨色（如蓝裙改纯红/黑礼服）、防多手、或 **NSFW / 去衣** | `01_sdxl_anime_local_inpaint_outfit_swap` | 12GB+ 显存即可；内置中性灰去原色 + DWPose 骨骼锁 + 无损回贴；无审查 |
| 有一张**单视角**目标衣服参考图，需要在 SDXL 二次元下试穿或需要无审查 | `02_sdxl_anime_reference_outfit_tryon` | `01` 全套护航 + IP-Adapter Plus 满血核心 `attn_mask` 仅作用于衣物区 |
| 习惯用英文自然语言描述复杂版型/多层结构，想要 8 步极速且支持无审查 | `04_moss_anime_local_inpaint_outfit_swap` | 需 16GB 显存 + MOSS Turbo INT8；NSFW 需解除 `MOSS-Image-NSFW-Uncensored-LoRA` 旁路（UI 中 `mode: 4 -> 0`） |
| 先把角色 A 的衣服扒成纯白底正/侧/背三视图，再给角色 B 试穿 | `05_qwen_edit_2511_outfit_turnaround_extractor` → `03` 或 `02` | 与 `03` 共用模型零额外下载；喂 `03` 可整张直连，喂 `02` 须先裁单视角 |

### 第 3 步：自动适配本机模型路径（跨平台防报错）
- 本仓库示例文件名中的子目录使用 Windows 风格（如 `Qwen\...`、`Moss\...`）。
- 为用户生成本地可运行副本时，请**严格匹配 `/object_info` 返回的精确字符串**（包括 Linux `/` 或 Windows `\` 与子目录名），切勿凭空拼路径。
- 如果用户换用了 **V-Pred SDXL 二次元模型**（如 `NoobAI-XL-Vpred-v1.0`）运行 `01` / `02`，必须提醒或在模型链中补入 `ModelSamplingDiscrete(sampling="v_prediction", zsnr=True)` + `RescaleCFG(multiplier=0.7)`，并将采样器改为 `euler` / `normal`、`cfg=4.0`。

### 第 4 步：准备输入图与 Mask（API 调用必看）
- 调用 `POST /upload/image` 上传用户图片后，将 `LoadImage.inputs.image` 替换为返回的 `name`。
- **`01` / `02` / `04` 局部换衣的遮罩极性**：ComfyUI `LoadImage` 输出的 `MASK` 来源于图片 Alpha 通道（`mask = 1.0 - alpha`），即 **Alpha=0（透明）为重绘衣物区（1.0），Alpha=255（不透明）为原图保护区（0.0）**。
  - 若通过 API 跑 `01`/`02`/`04`，请务必先生成带正确 Alpha 遮罩的 PNG 再上传，或改用独立黑白遮罩图接 `ImageToMask(channel="red")`；不要把普通全不透明 JPG 直接喂给局部换衣，否则遮罩全黑无任何变化。
- **`03` 的双路输出**：未涂遮罩直接看输出 A（`03_qwen_full`）；若图片含有效局部 Alpha 遮罩，看输出 B（`03_qwen_masked`）即可 100% 保护选区外原像素。

---

## 3. 修改工作流 JSON 时的硬核避坑红线（切勿踩雷！）

以下均来自真实 GPU 踩坑经验，AI 修改或拼装工作流时**严禁违背**：

1. **严禁破坏 UI 版 JSON 的 `widgets_values` 槽位顺序**：
   - `KSampler` 在 `seed` 数值后必须紧跟前端虚拟控制项（如 `"randomize"` / `"fixed"`）；
   - `LoadImage` 在文件名后必须紧跟 `"image"`；
   - 被转为连线输入的 Widget（例如 `ImageScale` 的 `width` / `height` 接入 `GetImageSize`）在 `inputs` 中须保留 `"widget": {"name": "..."}`，且在 `widgets_values` 中仍需保留占位数值，不可删除。
   - 修改 UI 版 JSON 后，务必对照本机 `/object_info` 复核节点类型、连线槽位类型与 `widgets_values` 长度。
2. **`04`（MOSS-Image 8 步 DiT）严禁接入中性灰置底与 SDXL 专属节点**：
   - 8 步 `CFG=1.0` 的 Flow/DiT 架构遇到 `INPAINT_MaskedFill(fill="neutral")` 大面积纯灰时会直接输出死灰块，必须原图直编；
   - Flux2 16 通道 VAE 架构不兼容 SDXL `ControlNet` 与常规 SDXL `FaceDetailer`，切勿硬拼。
3. **`03` / `05`（Qwen-Image-Edit-2511）的显存与审查边界**：
   - `EmptySD3LatentImage` 宽高必须为 **32 的倍数**，且在 16GB 显存上严控 `width * height <= 1,048,576`（1MP，如 `896×1152`、`1024×1024`、`1280×800`），否则 Windows WDDM 显存溢出会导致耗时暴涨 3~5 倍；
   - 必须保留 `CFGNorm` 节点且提示词末尾保留防变暗句（`without dimming or darkening the image`）；
   - 该底座自带官方安全过滤，**不要用 `03` 尝试 NSFW / 去衣需求**，应直接引导用户切换至 `01` / `02` / `04`。
4. **`01` / `02`（SDXL 换衣）的防原皮缝合与防裁切失真铁律**：
   - 正向提示词**严禁回填原角色的 IP 角色名 Tag**（如给雷电将军换卫衣时不要再写 `raiden shogun`），否则原版服饰先验会与新衣服缝合；
   - `02`（SDXL IP-Adapter）的 `PrepImageForClipVision(crop_position="center")` 不接受宽幅三视图，必须先裁出与角色朝向一致的单视角图再输入；
   - 涂抹遮罩应沿衣物边缘略留 `10~20px` 余量并精准避开脸部与头顶发冠；输入原图建议长边控制在 `896~1344 px`。

---

## 4. 向本仓库新增专题工作流的规范（维护者 AI 必读）

若仓库维护者要求你整理并发布新的专题工作流：
1. **目录独立**：在仓库根目录新建英文短横线专题目录（如 `3d-multi-character/`、`turnaround-sheet/`），并在根 [README.md](./README.md) 的目录索引表追加一行。
2. **双格式交付**：每套工作流均须提供**带中文分组与内嵌 Note 的 UI 直拖版 `*.json`** 及 **`api/*.api.json`**，且节点坐标排版清爽、从左到右逻辑流畅、无负坐标与严重遮挡。
3. **文档必填项**：专题 `README.md` 必须写清：
   - 选型对照表；
   - **前置条件**（ComfyUI 版本、显存、自定义节点 GitHub 包名、模型文件名与存放目录）；
   - **适用情况与不适用/易翻车场景及对策**；
   - 关键调参经验与避坑说明。
4. **提交前双安检（强制）**：
   - **节点校验**：对照真实 ComfyUI `/object_info` 校验全部 UI/API JSON 的 DAG 无环、节点存在、连线类型一致、`widgets_values` 长度与类型匹配、枚举合法；
   - **隐私与脱敏安检**：全仓库扫描确认**零本机绝对路径**（如 `C:\Users\...`、`E:\...`）、**零 API Key / Token**、**零私有域名与内网端口**、**零真实私图文件名**（统一使用干净占位名如 `character_input.png`）。
