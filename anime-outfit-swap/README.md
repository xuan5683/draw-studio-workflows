# 二次元换衣完整工作流合集（Anime Outfit Swap）

本目录完整整理了 **Draw Studio** 在二次元图像换衣场景中经过大量真机实测与踩坑迭代的 **5 套 ComfyUI 工作流**，覆盖从**文字描述精准换衣**、**参考图定向试穿**、**原图像素直锁零走形换装**、**自然语言复杂版型换衣**，到**提取纯服装无头人台三视图跨角色复用**的完整闭环。

- **根目录 `*.json`**：ComfyUI **UI 直拖版**（带中文分组框与内嵌 Note 注释卡，下载后直接拖入 ComfyUI 浏览器画布即可运行）。
- **`api/*.api.json`**：1:1 对应的 **API Prompt 格式**（适合自动化脚本调用或 ComfyUI 开启 Dev Mode 后导入）。

---

## 一、5 套工作流速览与选型指南

| 编号与文件 | 核心路线 | 速度 / 显存 | 核心强项 | 最适合什么需求 |
|---|---|---|---|---|
| **[01_sdxl_anime_local_inpaint_outfit_swap.json](./01_sdxl_anime_local_inpaint_outfit_swap.json)** | SDXL 二次元局部精准换衣（全图上下文差分重绘 + DWPose 骨骼锁 + 中性灰防串色 + 无损回贴） | 28 步 · 12GB+ | 跨色系不串色、锁双手不长第三只手、无审查 | **已有清晰文字描述（Tag）**，需要改款式/大跨度换色（如蓝裙换红/黑礼服），或**无审查/去衣**换装 |
| **[02_sdxl_anime_reference_outfit_tryon.json](./02_sdxl_anime_reference_outfit_tryon.json)** | SDXL 二次元参考图试穿（`01` 全套护航 + IP-Adapter Plus 满血选区定向注入） | 28 步 · 12GB+ | 仅向涂抹的衣物区注入参考服装外观，人脸/背景 0 干扰、无审查 | **有一张单视角目标服装图**，希望在 SDXL 二次元画风下高还原试穿且不受审查限制 |
| **[03_qwen_edit_2511_pixel_lock_outfit_swap.json](./03_qwen_edit_2511_pixel_lock_outfit_swap.json)** | Qwen-Image-Edit-2511 原图像素直锁换衣（8 步 Lightning · 支持单图改衣/双图试穿 + 局部无痕回贴） | 8 步 · 16GB | **原图画风/五官/长发/道具/背景还原度天花板**，可直接吃服装三视图自动匹配朝向 | **全年龄精细换衣与同人/OC 试穿首选**（不涂遮罩即可直出，涂遮罩还可 100% 保护框外原像素） |
| **[04_moss_anime_local_inpaint_outfit_swap.json](./04_moss_anime_local_inpaint_outfit_swap.json)** | MOSS-Image 二次元自然语言局部换衣（8 步 Turbo DiT · 防灰面避坑版 + 可选 Uncensored LoRA） | 8 步 · 16GB | 无需背 Booru Tag，**自然语言描述复杂多层剪裁/材质最准**，一键解锁无审查 | 复杂款式（汉服多层交领、机能风多口袋、定制印花）且习惯用英文自然语言描述 |
| **[05_qwen_edit_2511_outfit_turnaround_extractor.json](./05_qwen_edit_2511_outfit_turnaround_extractor.json)** | 二次元纯服装提取 → 无头隐形人台三视图设定表（1280×800 纯白底） | 8 步 · 16GB | 剥离原角色脸/发/背景，生成等比正/侧/背纯服装设定表 | **先扒下 A 角色的衣服**，再把三视图直接喂给 `03`（或裁单视角喂给 `02`）给任意 B 角色试穿 |

### 一句话选型口诀
- **全年龄、追求原图五官/发丝/画风 99% 不跑偏、或者手里有衣服参考图/三视图** → 首选 **`03`**（搭配 **`05`** 提取服装）。
- **大跨度跨色换衣（如冷光蓝衣改纯红/纯黑）、强控手部姿势防多手、或需要 NSFW / 无审查** → 首选 **`01`**（文字）或 **`02`**（带参考图）。
- **复杂版型不想写 Danbooru Tag、想要 8 步极速且支持无审查** → 选 **`04`**。

---

## 二、前置条件（必读）

### 1. 基础环境要求
- **ComfyUI 版本**：建议使用 **ComfyUI ≥ 0.45（本仓库实测于 `0.46.0`）**。以下关键节点均为新版 ComfyUI 原生内置，**无需额外安装插件**：
  - `DifferentialDiffusion`、`SetUnionControlNetType`、`ControlNetApplyAdvanced`、`GetImageSize`、`ImageScale`、`ImageCompositeMasked`、`ThresholdMask`、`SetLatentNoiseMask`、`TextEncodeQwenImageEditPlus`、`ModelSamplingAuraFlow`、`CFGNorm`、`EmptySD3LatentImage`。
- **硬件显存建议**：
  - 仅使用 `01` / `02`（SDXL）：建议 **12GB+ 显存**（8GB 显存可加 `--lowvram` 运行）；
  - 使用 `03` / `04` / `05`（Qwen-Edit GGUF / MOSS INT8）：建议 **16GB 显存**（12GB 显存可尝试更低量化版本如 Q2/Q3 并启用卸载，但速度会显著变慢）。

### 2. 自定义节点（Custom Nodes）安装清单
请按你准备使用的工作流编号，通过 **ComfyUI-Manager** 安装对应插件（重启 ComfyUI 生效）：

| 插件名称（ComfyUI-Manager / GitHub） | 提供的核心节点 | 哪套工作流需要 |
|---|---|---|
| **ComfyUI-Impact-Pack** (`ltdrdata/ComfyUI-Impact-Pack`) | `ImpactGaussianBlurMask`（柔和羽化遮罩边缘） | `01`、`02`、`03`、`04` |
| **ComfyUI-Inpaint-Nodes** (`Acly/comfyui-inpaint-nodes`) | `INPAINT_MaskedFill`（中性灰抹除旧衣原色防串染） | `01`、`02` |
| **comfyui_controlnet_aux** (`Fannovel16/comfyui_controlnet_aux`) | `DWPreprocessor`（整图提取身体与手指骨骼） | `01`、`02` |
| **ComfyUI_IPAdapter_plus** (`cubiq/ComfyUI_IPAdapter_plus`) | `IPAdapterModelLoader`、`PrepImageForClipVision`、`IPAdapterAdvanced` | 仅 `02` |
| **ComfyUI-GGUF** (`city96/ComfyUI-GGUF`) | `UnetLoaderGGUF`、`CLIPLoaderGGUF` | 仅 `03`、`05` |

> **小提示**：如果你不想装 `ComfyUI-Impact-Pack`，也可以手动把工作流里的 `ImpactGaussianBlurMask` 替换成 ComfyUI 原生内置的 `FeatherMask`（效果略硬一点，但零插件依赖）。

### 3. 模型权重清单与标准存放路径

> 导入工作流后，如果某个模型 Loader 下拉框显示红框，是因为你本机的文件名或子目录与示例不同——**直接点开该节点下拉菜单重新选中对应模型即可**。

#### A. 供 `01` & `02`（SDXL 二次元换衣系列）
| 模型类型 | 示例文件名（可替换为同类） | 存放目录（`ComfyUI/models/...`） | 必填说明 |
|---|---|---|---|
| 二次元 SDXL 主模型 | `waiIllustriousSDXL_v170.safetensors`（亦兼容 `NoobAI-XL-v1.1`、`Animagine-XL-4.0` 等） | `checkpoints/` | `01`、`02` 必选 |
| SDXL 万能 ControlNet | `controlnet-union-sdxl-promax.safetensors`（xinsir ControlNet++ Union ProMax） | `controlnet/` | `01`、`02` 必选（锁姿态防多手） |
| DWPose 骨骼检测权重 | `yolox_l.onnx` + `dw-ll_ucoco_384_bs5.torchscript.pt` | `comfyui_controlnet_aux` 首次运行自动下载 | `01`、`02` 自动拉取 |
| CLIP-ViT-H 视觉编码器 | `CLIP-ViT-H-14-laion2B-s32B-b79K.safetensors` | `clip_vision/` | 仅 `02` 必选 |
| IP-Adapter Plus (SDXL) | `ip-adapter-plus_sdxl_vit-h.safetensors` | `ipadapter/` | 仅 `02` 必选 |

#### B. 供 `03` & `05`（Qwen-Image-Edit-2511 像素直锁换衣 & 服装三视图提取）
| 模型类型 | 示例文件名 | 存放目录（`ComfyUI/models/...`） | 必填说明 |
|---|---|---|---|
| 主扩散模型（GGUF） | `qwen-image-edit-2511-Q3_K_M.gguf`（显存 ≥ 24GB 可用 Q4/Q5/Q8） | `unet/` 或 `diffusion_models/` | `03`、`05` 必选 |
| 多模态文本/视觉编码器 | `Qwen2.5-VL-7B-Instruct-Q4_K_M.gguf`（配套 `mmproj` 放在同目录） | `text_encoders/`（或 `clip/`） | `03`、`05` 必选 |
| VAE | `qwen_image_vae.safetensors` | `vae/` | `03`、`05` 必选 |
| 8 步加速 LoRA | `Qwen/Qwen-Image-Edit-2511-Lightning-8steps-V1.0-bf16.safetensors` | `loras/` | 强烈推荐（无此 LoRA 时请旁路该节点并改 `16 步 / CFG 3.0 / shift 3.1`） |

#### C. 供 `04`（MOSS-Image 二次元自然语言换衣）
| 模型类型 | 示例文件名 | 存放目录（`ComfyUI/models/...`） | 必填说明 |
|---|---|---|---|
| MOSS Turbo 主模型 | `Moss/moss_image_sft_turbo_int8_convrot.safetensors`（30 步精绘可换 `moss_image_sft_int8_convrot.safetensors`） | `diffusion_models/` | `04` 必选 |
| MOSS 文本编码器 | `Moss/moss_te_heretic_full_int8_convrot.safetensors` | `text_encoders/` | `04` 必选（`type` 选 `moss_image`） |
| 16 通道 VAE | `flux2-vae.safetensors` | `vae/` | `04` 必选 |
| 无审查 LoRA（可选） | `Moss/MOSS-Image-NSFW-Uncensored-LoRA.safetensors` | `loras/` | 默认旁路（Bypass），需 NSFW/无审查时选中节点按 `Ctrl+B` 开启 |

---

## 三、适用情况与不适用情况（重要！）

### ✅ 强烈适用的情况
1. **单人二次元立绘、半身像、全身插画精准换装**：包括给原创角色（OC）或动漫/游戏 IP 角色换穿现代常服、礼服、校服、旗袍、和服、泳装、机能服等。
2. **保护原图人脸、长发垂落、手持道具与背景零改动**：通过「整图上下文视野 + 柔和羽化遮罩 + 原图 `ImageCompositeMasked` 无损回贴」，只要遮罩避开脸部，选区外每个像素都 100% 保持原图不变。
3. **跨色系大改色换衣**（例如原图是冷光蓝裙要改成正红哥特裙或纯黑晚礼服）：使用 `01` / `02` 的「核心区中性灰置底 + 颜色适度提权 + 旧衣色负向排斥」，彻底告别串色发灰。
4. **把角色 A 的复杂服装“扒”下来给角色 B 穿**：先用 `05` 提取出纯白底无头人台三视图，再把三视图直接接入 `03` 的 Picture 2（或裁单视角接入 `02`）即可跨角色复刻版型与配饰。
5. **全年龄高保真双图试穿 vs 无审查/成人向自由换衣/去衣**：按需在 `03`（全年龄精度天花板）与 `01/02/04`（无审查自由度高）间自由切换。

### ❌ 不适用 / 容易翻车的情况与对策
| 不适用 / 易翻车场景 | 原因说明 | 正确处理方式 |
|---|---|---|
| **用 `03`（Qwen-Image-Edit）做 NSFW / 露骨去衣** | Qwen-Edit 官方底模自带严格安全过滤，会直接拒绝执行或把私密解剖细节强行平滑/加内衣 | 改用 **`01`** / **`02`**（WAI / NoobAI 等无审查 SDXL 底模，`Denoise=0.90~0.94`）或 **`04`**（开启 MOSS Uncensored LoRA） |
| **把横版服装三视图直接喂给 `02`（SDXL IP-Adapter）** | `PrepImageForClipVision(crop_position="center")` 会把宽幅三视图硬裁成中间一截，导致正/背面服装混淆变形 | 先把三视图裁切出与目标角色朝向一致的**单视角竖图**再喂给 `02`；或直接改用支持整张多视图输入的 **`03`** |
| **往 `04`（MOSS 8 步 DiT）里强行加中性灰置底或 SDXL ControlNet** | 实测 8 步 `CFG=1.0` 的 Flow/DiT 架构在面对大面积纯灰置底时缺乏结构抓手，会直接输出一整块死灰面；且 16ch VAE 不兼容 SDXL ControlNet/FaceDetailer | 保持 `04` 的原图直编链路，不要外接 `INPAINT_MaskedFill(neutral)`；强跨色换衣请改用 **`01`** |
| **用 `01` / `02` 给超大分辨率原图（如 2K/4K）直接整图编码重绘** | SDXL 超过 ~1.5MP 容易出现重影、显存爆满与衣褶失真 | 先将输入图等比缩放到 **`896~1344 px` 长边**完成换衣，完成后再单独走高清放大/超分 |
| **涂抹遮罩贴着衣服死抠、或者把脸和垂肩长发也一并涂进去** | 遮罩涂太紧会导致新宽袖/蓬蓬裙长不出来而被旧衣边缘卡死；涂到脸会让 SDXL 重画五官走样 | 涂抹遮罩时**沿衣服外缘略微多涂出 10~20px 呼吸余量**（换宽大蓬裙时把裙摆预期范围一并涂白），同时**精准避开脸部与头顶发冠** |
| **画面中有 4 人以上密集互相遮挡的群像，同时给多人换不同衣服** | 多人紧贴时单次整图遮罩容易串色、串版型 | 建议**逐个角色分轮次涂抹换衣**（先换角色 A 保存 → 再载入结果换角色 B），每一轮都 100% 保护其他角色像素 |
| **原图背景极暗/极强霓虹冷光，换完衣服后新露出的颈部/手臂肤色与原脸有色差** | 局部重绘模型倾向按中性棚拍光生成新皮肤，容易与原图冷色环境光脱节 | 在提示词中顺带写明环境光色温（如 `cool blue ambient moonlight lighting` / `warm sunset backlight`），或适当调大 `ImpactGaussianBlurMask` 羽化半径 |

---

## 四、实战注意事项与调参秘籍

1. **如何在 ComfyUI 里画服装遮罩（`01` / `02` / `03` 输出 B / `04`）**：
   - 在 `LoadImage` 节点上传二次元原图后，**鼠标右键点击该节点 → 选择「在遮罩编辑器中打开 (Open in MaskEditor)」** → 用画笔将需要替换的衣物区域完整涂抹覆盖 → 点击右下角保存即可，无需额外做黑白图。
   - **关于 `03` 的双路输出**：如果你不想涂遮罩，直接跑 `03`，看 **输出 A（`03_qwen_full`）** 即可拿到整图高保真换衣；如果你涂了局部遮罩，看 **输出 B（`03_qwen_masked`）** 可确保选区外原图像素 100% 零改动。
2. **SDXL（`01` / `02`）提示词与负向词黄金法则**：
   - **绝不要在正向提示词里写原角色的 IP 角色名 Tag**（例如给原版穿和服的雷电将军换现代卫衣，千万别再写 `raiden shogun`，否则模型强先验会把原版和服强行拉回来导致两套衣服缝合！）。只需写「新衣服特征 + 必要时补充垂落长发发色（防衣服串染发色）」。
   - **负向提示词主动排除旧衣服**：原图穿蓝水手服换红礼服时，在负向加上 `blue clothes, sailor uniform, pleated blue skirt` 能显著提高一次出片率。
   - **Denoise 参考区间**：
     - 小幅改色/微调装饰：`0.68 ~ 0.78`
     - 常规换款式换衣（`01` 默认）：`0.84 ~ 0.88`
     - 大跨度换版型 / 参考图强替换（`02` 默认）：`0.88 ~ 0.92`
     - 去衣 / 彻底脱离旧衣轮廓：`0.90 ~ 0.94`
3. **`03` / `05`（Qwen-Image-Edit-2511）16GB 显存防卡死法则**：
   - `EmptySD3LatentImage` 的宽高必须为 **32 的倍数**，且严格控制 **总像素 ≤ 1,048,576（1MP）**（常用安全组合：竖图 `896×1152`、正方 `1024×1024`、横图 `1152×896`、三视图 `1280×800`）。16GB 显存一旦略超 1MP（如 `960×1280`）在 Windows 上极易触发 WDDM 共享内存溢出，导致耗时从 ~50s 暴涨至 3 分钟以上。
   - 必须保留 `CFGNorm` 节点且提示词结尾保留 `without dimming or darkening the image`，可彻底解决 Qwen-Edit 偶发整体画面发暗/对比度压低的问题。
4. **`01` / `02` 若改用 V-Pred 二次元模型（如 `NoobAI-XL-Vpred-v1.0`）**：
   - 请在 `CheckpointLoaderSimple` 与 `DifferentialDiffusion` 之间串入原生节点 `ModelSamplingDiscrete(sampling="v_prediction", zsnr=True)` 和 `RescaleCFG(multiplier=0.7)`，采样器改为 `euler` / `normal`、`CFG=4.0`，否则 V-Pred 模型直接按 EPS 采样会过曝花屏。
