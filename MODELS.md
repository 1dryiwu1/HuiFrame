# 本地底模与 LoRA · Local models

[返回启动指南](START.md) · [第三方说明](THIRD_PARTY_NOTICES.md)

## 从作者源获取

在「模型安装」中选择一套底模。勾选适用条款后，使用「补齐」获取该套缺失的基础文件。每行文件名是浏览器下载直链，「来源与许可」指向上游项目。应用内下载使用固定版本和 SHA-256 校验。已有文件可单独校验，发现错误请移走异常文件再重试。取消任务后会清理本次未完成的临时文件，已校验文件保留。

- **Krea 2 Turbo** 包含主模型、编码器和 VAE，基础下载约 13.17 GB。角色参考还需要 Identity Edit V2 和作者插件。在「模型安装」勾选「角色参考」，查看缺少哪些文件，核对来源后补齐。插件需另行核对指纹并确认信任。
- **Anima 1.1** 可独立运行。三项共约 5.63 GB。两套底模可指向同一模型根目录以共用同一份 VAE。若目录不同，请确保各自的 VAE 都在。
- **通用工具** 按清单中的实际目标路径存放。DWPose 只需一份，位于 Krea 2 目录的 pose 下，Anima 识别动作图也会读取此处。独立安装此文件无需下载 Krea 2 主模型。抠图、放大使用主目录。
- 模型由上游托管。请先查看各项条款。选择并确认下载插件后，仍需单独核对与授权才能在本机执行。

## Anima 角色与骨架

以下权重均可选，分别保存到内置 Anima 模型根目录的 `anima_control` 子目录，保留文件名。在「模型安装」核对状态。角色参考、骨架和普通画风分别加载，禁止把专用控制权重作为画风层添加。两个组件均使用绘帧内置节点 `pose_nodes/huiframe_anima_control_v1.py`，无需向共享的 ComfyUI 复制插件。单独使用其中一项时不要求另一项存在。

| 组件与上游版本 | 文件名 | 字节数 | SHA-256 |
| --- | --- | ---: | --- |
| [Ref Adapter V2](https://huggingface.co/ElectronGirl/anima-ref-adapter/tree/b729afd0c3307f27438df42697ccafaecf051d26) | `anima_ref_adapter_v2_r64.safetensors` | 183605032 | `71dda6079e18d354e16e3347bc49a9b710afd9495c378efbb833d30cac9cb81b` |
| [Control Pose Preview-2](https://huggingface.co/Claquasse/Anima-Control-Pose/tree/8f559771d5a49a02fa03f7df2a05ccb7eecb3a2a) | `anima_pose_preview2.safetensors` | 75051096 | `c10fa11628e9b1bf16dfe095ac5c6dc4ddd9ae77d7fe023d0a1857f7e29c516f` |

Ref Adapter V2 可以读取单张人物图，或将同一角色的两至四个裁图分别编码，在自注意力中引入参考特征。骨架用单独的 VAE 分支编码，按目标画幅投影到生成网格。使用照片时，共用下节的 CPU DWPose 识别器；手动画点或载入 JSON 时无需识别器。仅使用角色参考和动作时从空白画布采样。显式选择独立场景图后仅保留色彩布局，场景强度最高 20%。两份权重各有非商用条款，请核对上游许可。

`GET /state` 的 `animaControl` 与 `GET /pose` 的 `anima` 均返回 `reference.ready` 和 `control.ready`。角色选择 `family=anima`、`vision.engine=anima_ref`，只启用一张 `character`。骨架编辑验证时用 `family=anima`、`adapter=anima_pose`，将返回的 `skeleton` 原样传给任务。`motionGuide` 保留旧版骨架转文字方式，两者互斥。

## 骨架控制

将下列可选文件置于内置 Krea 2 模型根目录的 `pose` 子目录。模型文件随安装位置自动识别，使用前核对长度与 SHA-256。发行包只包含工作台代码，不含权重。手动建骨架、导入与导出 JSON 可以独立使用。

| 用途 | 上游文件 | 大小 |
|---|---|---|
| 从图片提取人体、手和面部关节 | [dw-ll_ucoco_384.onnx](https://huggingface.co/yzd-v/DWPose/blob/main/dw-ll_ucoco_384.onnx) | 134,399,116 字节 |
| Krea 2 Turbo 骨架约束 | [krea2_turbo_openpose_controlnet.safetensors](https://huggingface.co/thedeoxen/Krea-2-pose-controlnet/blob/main/krea2_turbo_openpose_controlnet.safetensors) | 228,587,504 字节 |

DWPose 使用 ONNX Runtime CPU，在原图或用户框出的单人区域内定位。骨架约束使用 Krea 2 专用模型 LoRA，须与普通画风目录分开。工作台使用 ComfyUI 的原生 Krea 2 参考潜变量、时间步零和注意力补丁接口。内置节点 `pose_nodes/huiframe_krea_pose_v1.py` 只对骨架任务启用，无需复制到 ComfyUI。旧版引擎缺少相关接口时请更新。角色身份另需本机已授权的 Identity Edit V2。

动作图留在本机素材库。绘制任务中的 `skeleton` 只含坐标和选项。由关节渲染的黑底图经 VAE 与 Qwen3-VL 编码。启用 Identity Edit 时，第一段保留剩余噪声，第二段从同一步继续，角色参考与骨架 LoRA 使用不同的模型分支。两段共用用户指定的画风、采样参数与种子。没有视觉身份时，骨架贯穿全部采样，普通图像引导只提供低强度构图。骨架画布当前最多 1,048,576 像素。

## LoRA 用途与分类规则

| 用途 | 主要影响 |
|---|---|
| 角色 | 角色身份、外观与人设 |
| 画风 | 绘画技法、笔触、插画风格 |
| 光影 | 布光、调色与明暗反差 |
| 质感 | 纹理、细节、清晰度与画质增强 |
| 功能 | 姿势控制、采样加速、重绘或专用适配器 |

自动识别在本机按规则匹配。已知专用权重和明确的模型类别优先，随后参考文件名、显示名、模型名称、本地分组、标签和相对目录。描述与触发词仅作辅助。相同优先级出现互相冲突的用途，或没有足够线索时，会显示「待分类」。把握度表示规则匹配强弱，不是出图质量评分。

可读取 Safetensors / SFT 文件头中有限的文本字段，以及旁边已有的同名 `.civitai.info` 中的名称、类别和标签。后者限 1 MiB。自动识别不会访问 Civitai、载入张量或对旧式二进制权重执行反序列化。其他兼容格式也可以通过文件名、目录和本机标签识别。

用途、架构兼容性和加载通道分别判断。手动指定优先于自动识别，改类不会改动模型、覆盖自定义分组、切换底模或绕过二进制文件信任检查。专用视觉参考权重可在模型中心管理，但不列入普通叠加菜单。

本地 API 沿用 `GET /catalog/list?family=…`。每个模型返回 `category`、`categorySource`、`autoCategory`、`categoryReason`、`categoryConfidence` 与 `visionOnly`。传入 `modelsOnly=1` 时只返回普通选择器需要的模型。单条修改用 `POST /catalog/change`，批量用 `POST /catalog/batch`，均指定相同的 `family` 和 `kind=model`。分别提供 `key` 或 `keys`，并将 `patch.category` 设为 `character`、`style`、`lighting`、`quality`、`function` 之一，或用 `auto` 清除手动选择。`unknown` 仅表示自动识别尚无结论。

## 1.6 视觉参考组件

**MOSS-Image** 在「本地底模」里单独配置。参考 [ComfyUI 官方说明](https://docs.comfy.org/tutorials/image/moss-image/moss-image) 和[原生模板](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/image_moss_image_t2i.json)，选择 SFT 或 Base 主文件、Qwen3.5 9B 编码器与小型 VAE。默认用 25 步、er_sde、simple、CFG 2.5。该配置不使用 Krea 2 的角色组件。当前只核验了本机节点和图结构，未用真实 MOSS 权重测试显存或出图质量。

三种引擎独立选用。打开「模型中心 → 视觉组件」可分别查看三套插件和权重的状态，即使尚未导入 LoRA 也能检查。点击「查看详情」，核对插件目录和底模对应的 LoRA 目录。下表只列上游入口，安装或试用绘帧不会自动获取这些文件。

| 内置底模 | 插件目录（位于 ComfyUI/custom_nodes 下） | 权重文件（位于相应底模的 loras 下） | 可启用的视图 |
|---|---|---|---|
| Anima | [snapref](https://github.com/ArcAnima/SnapRef/tree/main/comfyui_nodes/snapref) | [snapref_v3.safetensors 或 snapref_v3_fp8.safetensors](https://huggingface.co/0ppxnhximxr/snapref-v3/tree/main) | 同一角色 1–3 张，或画风 1–3 张。实验性 Mix 可混用角色和画风，共 2–4 张 |
| Krea 2 | [comfyui-krea2edit](https://github.com/lbouaraba/comfyui-krea2edit) | [krea2_identity_edit_v2.safetensors](https://huggingface.co/conradlocke/krea2-identity-edit/tree/main) | 角色 1 张，可加场景 1 张。工作流按场景在前、人物在后编码 |
| Krea 2 | [ComfyUI-Krea2-Ostris-Edit](https://github.com/ostris/ComfyUI-Krea2-Ostris-Edit) | [krea2_reid_rank32.safetensors](https://huggingface.co/yijunwang2/krea2-reid) | 一张头肩或人脸图。使用 KV 缓存、8 步、Euler、Simple、CFG 1，负面词留空 |

目录须直接包含插件的 `__init__.py`。请核对上游来源、版本和依赖。SnapRef 需要兼容的 ComfyUI 版本（至少 0.29.0）。完整和 FP8 权重同时存在时优先完整版本。视觉适配器不在画风列表中叠加。绘帧当前仅接入内置 Anima 和 Krea 2，任意自定义底模即使名称相似也不会自动启用。

**本机检查**　面板显示的就绪状态来自静态检查。首次检查会读取相应文件计算 SHA-256，文件变更后重新验证。用户确认信任的是本机插件所在位置和该版本的文件内容。此确认不代表已审计代码或隔离插件，第三方代码具有运行进程的本机权限。每项任务只允许所选引擎目录通过启动器的自定义节点白名单。运行前再次核对 ComfyUI 注册的节点、输入名称及可选文件。未通过时停止该任务。

**显存策略**　自动模式在总显存不超过 8192 MiB、剩余不足 6144 MiB 或无法探测时采用省显存方案。单图和传统多图模式限制输出为 1,048,576 像素，单张参考长边最多 512 像素，多张各 384 像素，ReID 始终最多 384 像素。使用串行采样、分块 VAE 解码和 1 GiB 显存预留，让支持动态加载的 ComfyUI 继续自行调度。旧版引擎仍有低显存启动选项。标准模式参考图长边最多 1024 像素。各插件内部还可能重新缩放图片，实际峰值随权重、精度和分辨率变化。省显存模式不保证 8 GB 一定能完成推理。

**验证范围**　在 RTX 4060 Laptop 8 GB 上，以 640 × 832、串行采样和自动显存策略完成了五项出图对照。Krea 2 Turbo NVFP4 与 Qwen3-VL FP8 分别搭配 Identity Edit V2 和 ReID，使用 Euler、Simple、8 步、CFG 1。Anima Aesthetic v1.1 搭配 SnapRef V3，使用 Euler、Simple、28 步、CFG 4.5。三个组合均实际生成了正脸、侧脸、换装、姿势和场景图。单张参考可能带入原图服饰，侧面构图也可能改变五官或裁掉头饰。更高分辨率、其他版本和显卡需单独测试。

复测时在同一底模内固定种子、画幅、提示词和采样器，先比较无参考和单张正面，再按引擎支持情况加入其他视角。记录脸型、瞳色、发际线、饰物与耳朵的相对位置，并检查背景和服装是否被意外复制。测试素材、个人档案和实际出图仅保存在本地。

### 本地接口

角色创作使用 `mode=character`。内置 Krea 2 选 `vision.engine=identity`，Anima 选 `vision.engine=anima_ref`。自由构图可叠加独立的 `guide.channel=scene` 和 `skeleton`。启用 `characterLines` 时固定 `count=1`，服务端跳过空行并顺序递增种子。

单人多视图使用 `vision.multi=true`。启用两至四个不同的 `kind=character` 裁框，恰好一个 `primary=true`。可指定 `angle` 为 front、left、right、back、other，`part` 为 all、face、hair、outfit、item、body。Krea 2 分别使用主参考和补充参考，Anima 按角色部位与权重分配特征预算。多张参考共享预算，每张的分辨率可能低于单图。每张裁图仍会影响其他特征，不提供像素级部位隔离。多人构图请使用 `cast.people`。

多人角色使用 `mode=character` 和 `cast.people`（由左至右两或三人）。内置 Krea 2 同场模式设置 `cast.method="joint"`。每人使用 `view`、`text`、`action`、`gaze`，可选动作 `skeleton`。视线可选 `left`、`center`、`right` 指向其他在场的人，或用 `camera`、`ahead`、`away`。共同互动放在 `cast.interaction`，场景写入 `prompt`。同场模式共享画风，角色 LoRA 应改用分区模式。省略 `method` 或指定 `separate` 沿用逐人绘制。详见[多人同框](docs/cast.md)。

局部重绘设置 `mode=paint` 并传 `source` 与 `mask`。可选 `repair` 为 blend、replace 或 erase，`matchLight` 默认为 true。未传 repair 的旧配方保留原处理方式。

骨架工具接口包括 `GET /pose`（权重状态）、`POST /pose/detect`（`source` 和可选归一化 `crop`）、`POST /pose/focus`（按部位建议裁框）、`POST /pose/import`（`document`、可选人物下标 `person` 与缺省宽高）、`POST /pose/validate`、`POST /pose/caption` 和 `POST /pose/export`（后面三项接受 `skeleton` 与 `size`）。支持单帧 COCO-18 和 BODY_25，统一为 18 个身体点，可附带双手各 21 点和 68 或 70 个面部点。导出使用目标画幅像素坐标。

沿用工作台同源接口和本机端口。POST 请求需要 `X-Studio: HuiFrame` 与 JSON 正文。不要将该服务开放到公网。

| 接口 | 用途 |
|---|---|
| `POST /tools/workflow` | 读取 ComfyUI JSON 顶层对象，返回 Krea 2 参数、画幅、LoRA 匹配结果和警告。不会执行节点 |
| `GET /atelier` | 读取五组艺术编排选项和本机工作流、方案的名称与归档状态 |
| `POST /atelier/import` | 接受 `name` 与 `graph`，解析并保存工作流 JSON。相同内容去重 |
| `POST /atelier/preview` | 接受手写 `prompt`、结构化 `art` 与可选 `perLine`、`cast`，返回合并结果和每组描述，不生成图片 |
| `POST /atelier/save` | 保存 `name` 与 `art`，不包含自由描述和模型设置 |
| `POST /atelier/open` | 根据 `id` 载入编排，或根据本机当前模型重新匹配工作流 |
| `POST /atelier/archive`、`POST /atelier/restore` | 根据 `id` 归档或恢复一份工作流或方案 |
| `POST /assist` | 单行正文英译传 `task=translate` 与 `prompt`。分栏识别使用本地 `source` 图片编号和 `task`。可选 pose、poseUpper、outfit、environment、angle、light、technique、palette 和 subject。用返回的任务编号查询 `GET /answer/{id}` |
| `GET /answer/{id}` | 成功时保留 `text`。动作任务还返回 `profile` 和 `parts`，各部位含 `label`、`text`。提取期间返回 `stage`，失败或取消返回 `error` |
| `GET /vision` | 返回 `engines`、`gpu`、`low`、`maxPixels`。各引擎列出插件路径、指纹、所需节点、候选文件、已验证文件、缺项、静态就绪与信任状态 |
| `POST /vision/trust` | 对已核对的本机插件提交 `engine` 和刚读取的 `fingerprint`。必须由用户明确确认，文件变动后拒绝旧指纹 |
| `POST /tools/views` | 输入本地 `source` 图片编号，返回尺寸、布局、分隔置信度和 `boxes`。没有可靠分隔时返回整图和 0 置信度 |
| `GET /library` 与 `POST /library` | 视觉档案的 `kind` 为 `visual`，`data` 使用下述结构。可保存、更新、归档、恢复，更新时提供 `id` 和 `version` |
| `POST /preview`、`POST /generate`、`POST /matrix` | 在文生图、角色创作或矩阵的 `base` 里传入 `vision`。预览和入队前检查组件、冲突及画幅。队列恢复、重新生成时会重新检查。不能用客户端参数指定插件路径、权重或跳过信任 |

`vision` 包含 `enabled`、`engine`（snapref / identity / reid）、`style`（char / cs / style / mix）、`memory`（auto / low / normal）、`strength`、`fidelity` 与 `views`。最多保留 8 个视图。每个视图含 `source`、`kind`（character / style / scene）、`enabled`、`weight` 和 `crop`。裁框使用 0 至 1 的左、上、右、下坐标，整图用 null，裁剪后每边至少 16 像素。总强度和单图权重范围 0.05 至 2，ReID 和 Mix 的乘积上限为 2。保真度为 0 至 1，仅 SnapRef 可调。启用视觉参考时，请省略 `guide`、`role` 和主体类文字参考。

Identity Edit 的 `placement` 可取 `free`（默认，人物位置可变）或 `aligned`（对齐参考构图）。场景图始终对齐。总强度分别乘以每张图的权重，得到对应的参考注意力倍率。新建 Identity Edit 方案的初始总强度为 2，默认新加的场景图在此强度下使用 0.5 权重。保存过的参数保持原值。

`POST /matrix` 支持 `base` 和 `characterStudy` 一起提交。后者包含按正脸、侧脸、换装、姿势、场景排序的 `directions`（五条互不重复、非空且各不超过 600 字的描述）和可选的 `control` 布尔值。每条描述与共同提示词相加不超过 12,000 字。必须有已开启的角色图。该请求不能同时设置其他参数轴。任务按行入队，若启用对照，首行仅移除视觉条件，保留普通 LoRA、正负提示词和采样条件。队列会先验证所有组合，任一失败时整组不提交。

开发者可选择在本机临时设置 `HUIFRAME_TEST_SHEET` 为一张横向四视图原图的绝对路径，再运行 `test_vision_runtime.VisualPipeline.test_private_four_views_without_models`。此可选测试在临时目录检查四个非重叠裁框及第二张视图的 ReID 输入，使用模拟的组件清单，不启动采样。默认跳过。请勿把测试图片和个人路径提交到仓库。

## 添加已有模型

**Krea 2 主模型可直接拖入。** 已经下载单独的扩散模型时，把文件拖到首页、创作台或「本地底模」。核对主模型文件名、分件架构及下面两项，再保存。名称里带 Turbo 或 FP8 并不能证明文件是整合包。优先使用文件头的张量结构识别。拖入只支持已识别的 Krea 2 分件主权重，其他架构请用原有扫描方式。

| 配件 | 常用文件 | 默认位置 |
| --- | --- | --- |
| 文本编码器 | `qwen3vl_4b_fp8_scaled.safetensors` | `text_encoders` |
| VAE | `qwen_image_vae.safetensors` | `vae` |

- **已有相符文件**　同名、大小和首尾抽检相符时可复用。抽检不能证明整个文件完全相同。出现同名冲突时保留已有文件，核对来源后自行改名或用「原地使用」。
- **从库外复制**　确认后才向模型库的 `diffusion_models` 写入。复制中可以取消。原文件保留，需预留足够空间。
- **直接引用**　在「本地底模」点「原地使用」或粘贴完整文件路径。此方案记录原路径，原文件须一直可访问。
- **已经放进模型库**　扫描时可选择 `models` 或其 `Krea2` 子目录。若主模型位于根目录或 `checkpoints`，仅含扩散网络的 Krea 2 文件也会尝试归入「分件」。缺少编码器或 VAE 时，先去「模型安装」补齐，再扫描。不要随便选择其他架构来绕过提示。

### 扫描已有目录

1. 在「创作台 → 生成设置」点 **本地底模**。粘贴本机模型文件夹的完整路径。LoRA 单独存放时，填入它的实际目录。留空会查找模型目录下的 `loras` 或 `Lora`。
2. 点 **扫描文件**。整合包可以来自 `checkpoints`、`Stable-diffusion`，或所选目录的第一层。分件默认查找 `diffusion_models`、`text_encoders`、`vae`，也能读 `unet` 和 `clip`。遇到同名相对路径，标准目录优先。
3. 核对架构和变体，尤其是 Base、蒸馏、Turbo 和不同参数规模。识别结果来自有限文件头与文件名。架构未知或不符合时，请根据实际版本手动选择。可给方案起名，点击 **保存并使用**。同一套文件和配置再次保存会更新名称与信任设置。
4. 选择已有方案即可切换。切换时会清空当前 LoRA 并套用该模型的采样默认值。自建方案可调整 CFG、采样器、调度器、反向提示词和部分模型的引导系数。CFG 为 1 时，普通反向条件通常不参与采样。文生图的画幅仍由用户选择。
5. 模型和路径只在本机读取。配置写入数据目录的 `local-models.json`，扫描和原地使用不会复制权重或联网获取模型。**移除**只删除这一条方案。排队或生成中的方案无法移除。移动、替换文件后，请重新扫描。旧作品的方案失效时请重新选择，原图不受影响。

**整合包** 通过 Checkpoint 加载，通常自带文本编码器和 VAE。可以选择整套外置编码器或单独替换 VAE。若文件只有扩散网络，请放在分件目录并使用分件方式。

**分件模型** 需要扩散网络、按顺序选择的文本编码器、匹配的 VAE。请选择 ComfyUI 能直接加载的单文件组件。部分变体使用相似的名称，但编码器和 VAE 不可互换。仅有 LoRA 无法独立生成图片。

## 支持范围

下表中的 25 套配置都提供分件加载。标记「可用」的 7 套还提供整合包入口。组件列用于辨认文件，实际文件名可不同。内置 Krea 2 和 Anima 快捷按钮另外检查固定版本的文件名和大小。换用其他版本、量化格式或文件名时，优先使用自建方案。

| 架构 / 版本 | 整合包 | 分件编码器，按顺序 | VAE 提示 |
| --- | --- | --- | --- |
| Stable Diffusion 1.x | 可用 | CLIP-L | SD 1.x VAE |
| Stable Diffusion 2.x | 可用 | OpenCLIP-H | SD 2.x VAE |
| SDXL，含基于 XL 的 Pony、Illustrious、NoobAI | 可用 | CLIP-L、CLIP-G | SDXL VAE |
| SD 3 / 3.5 | 可用 | CLIP-L、CLIP-G、T5-XXL | SD 3 VAE |
| FLUX.1 Dev、Schnell | 可用 | CLIP-L、T5-XXL | ae |
| MOSS-Image SFT、Base | — | Qwen3.5 9B，类型 `moss_image` | FLUX.2 小型 VAE |
| FLUX.2 Dev | — | Mistral 3 Small for FLUX.2 | FLUX.2 VAE |
| FLUX.2 Klein 4B，Base 或蒸馏 | — | Qwen3 4B | FLUX.2 VAE |
| FLUX.2 Klein 9B，Base 或蒸馏 | — | Qwen3 8B | FLUX.2 VAE |
| Qwen-Image / 2512 | — | Qwen 2.5 VL 7B | Qwen Image VAE |
| Qwen-Image 2.1 | — | Qwen3 VL 8B | 2.1 专用 VAE |
| Z-Image、Z-Image Turbo | — | Qwen3 4B | ae |
| Krea 2 Turbo | — | Qwen3 VL 4B | Qwen Image VAE |
| Anima | — | Qwen3 0.6B Base | Qwen Image VAE |
| NewBie-Image | — | Gemma 3 4B IT、Jina CLIP v2 | ae |
| Chroma HD | — | T5-XXL | ae |
| HiDream-I1 Full、Dev、Fast | — | HiDream CLIP-L、CLIP-G、T5-XXL、Llama 3.1 8B Instruct | ae |
| Lumina 2 / NetaYume | 可用 | Gemma 2 2B | ae |

**边界**　本版使用随安装器指定的 ComfyUI 原生节点。FLUX.2 采用通用 KSampler 及模型原生偏移，结果可能与专门的调度流程不同。暂不直接加载 GGUF、整套 Diffusers 目录、分片索引、任意自定义节点、视频模型或专用 Edit、Refiner、ControlNet 权重。不要通过改后缀来代替格式转换。

## LoRA

- 在「画风与 LoRA」点 **导入目录**，将已有文件放进当前底模的目录或子目录。复制完成后会自动更新，点 **刷新** 可立即重扫。文件超过 8 个时可直接筛选，搜索范围包括文件名、子目录、别名和识别到的底模。同名文件请核对下方的子目录或悬停查看完整相对路径。
- 快选只列出当前方案可用的文件。各底模即使共用目录，也分别检查张量结构和训练元数据。切换底模会清空图层，不会套用同名文件。「模型中心 → 目录全部」可检查未列出的文件。没有可靠证据且无已知冲突的文件，可在「底模待核对」中核实后手动指定。指定记录绑定完整 SHA-256，替换同名文件后失效。
- 「用法」优先读取与文件内容相符的本机卡片，再参考随包说明、工作流或权重头中的标注。手工编辑的权重和触发词优先。配方里的采样设置须主动应用。通用画风槽不会自动挑选角色。
- 可选的本机卡片放在 LoRA 根目录的 `huiframe-usage.json`。顶层 `version` 为 1，`models` 为数组。每项包含权重的 `sha256` 和字节数 `size`、`category`、`params`、`basis`、`tip`。可补充 `title`、`stack`、`test` 和 `series`。角色类可提供 `appearance` 及同名 `.character.png` 的 `portraitSha256`，`portraitCrop` 是归一化的左、上、右、下坐标。本机卡片不决定底模兼容性，不随发行包分发。
- 在「画风与 LoRA → 模型中心」搜索文件名、算法、架构或触发词。**应用**替换当前画风，**叠加**保留已有画风，包含角色和暂停项最多 16 层。收藏、触发词、封面和权重按底模方案隔离。
- 高级模式按层显示 Model 与 CLIP。Model 是生成模型增量，CLIP 是文本编码器增量。没有文本增量时可直接用自动或仅模型模式。暂停的层保存在配方中，生成时跳过。
- 支持扫描 `.safetensors`、`.sft`、`.pt`、`.pth`、`.bin`、`.ckpt`。后四种仅列名，实际加载前须确认文件来源可信。不要把扩展名当成安全或兼容证明。
- 原生格式包括标准 LoRA、常见 Diffusers / PEFT 命名、LoCon、DoRA、LoHa、LoKr、GLoRA、OFT 和 BOFT。DoRA 需使用引擎支持的 `dora_scale` 键，BOFT 需要对应的 `alpha`。有限文件头能识别的已知冲突会显示原因。无法识别的结构需核对训练底模和作者说明。
- **自动识别通道** 会检查是否包含文本层。也可强制仅模型或同时调整模型与文本编码器的权重。手动双通道时两者独立，参数矩阵将整层权重设为零时会同时关闭两者。[ComfyUI 加载节点说明](https://docs.comfy.org/built-in-nodes/LoraLoader)
- 工作台不会跨架构转换 LoRA。架构相符只表示部分元数据或关键层相符。训练变体、键名映射、显存和底模版本仍会影响实际结果。先用单张和较小尺寸验证。

## English quick reference

Choose **画风与 LoRA → 导入目录** to open the current LoRA folder. Subfolders are included. Use **刷新** to rescan. The quick picker only lists compatible adapters. Open **模型中心 → 目录全部** to review other files. Switching the base clears the active selection. Explicit base assignments are bound to the file's SHA-256. A purpose label never grants compatibility.

Choose **本地底模** in the generation controls. Select a local models folder and optionally a separate LoRA directory. Click **扫描文件** to scan. Choose **整合包** for a checkpoint with embedded components or **分件** for a diffusion network plus external text encoders and VAE. Check the variant and encoder order in the table, then click **保存并使用**. The 25 configurations accept separate components. Seven also accept integrated checkpoints. Removing a profile keeps the files intact.

The scanner works offline. It records paths and sizes locally. The profile list, drafts, reference assets and history are private. Only enable legacy binary files from trusted sources. GGUF, sharded weights, Diffusers folders and arbitrary third-party nodes are outside this loader. Architecture hints are provisional. The installed ComfyUI version, the individual files and available memory determine whether a job can run.

Krea 2 Turbo and Anima Aesthetic 1.1 were tested with local weights. Other workflows were validated for native graph structure without running their model weights. Synthetic tensor tests exercise supported LoRA container and adapter combinations without loading a base model.
