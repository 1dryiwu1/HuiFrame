# 第三方说明 / Third-party notices

## Anima 角色参考与骨架 / Anima reference and pose

绘帧内置的 `pose_nodes/huiframe_anima_control_v1.py` 参考 [ArcAnima 的 ComfyUI-Anima-Ref-Adapter](https://github.com/ArcAnima/ComfyUI-Anima-Ref-Adapter/tree/f02d54dd34593b4d4ce27b38de2a996049aeac58) 的独立参考帧和引导方法，并按 [Claquasse 的姿势组件规范](https://huggingface.co/Claquasse/Anima-Control-Pose) 实现关节渲染与控制投影。绘帧将两路条件合入同一次采样，增加底模隔离、权重核对和缓存清理。上游参考节点使用 [Apache License 2.0](LICENSE-Anima-Ref-Adapter.txt)。

The HuiFrame integration adapts the reference-frame technique from ArcAnima and ElectronGirl. It implements separate character and pose conditioning, file verification and scoped hooks for a shared sampler. The optional [Anima Reference Adapter v2](https://huggingface.co/ElectronGirl/anima-ref-adapter) and [Anima Control Pose Preview-2](https://huggingface.co/Claquasse/Anima-Control-Pose) weights are distributed separately under their authors' stated non-commercial terms. Review the linked model cards and licenses before use.

绘帧 HuiFrame 是独立的本地应用，与 Krea、Comfy 或下列项目没有隶属或背书关系。绘帧自 1.9.0 起闭源发布，旧版 MIT 部分保留原许可，详见[使用许可](LICENSE)。安装包不附带模型、第三方运行环境或 ComfyUI。安装器和下载管理器会按用户操作从上游获取文件。

HuiFrame is an independent project. Names identify compatible software and models. No affiliation or endorsement is implied. [HuiFrame terms](LICENSE) cover the application from v1.9.0. Previously MIT-licensed portions retain their terms. Upstream components, trademarks, weights and third-party inputs retain their own terms.

## 动作参考 / Pose reference

骨架识别兼容 [IDEA-Research/DWPose](https://github.com/IDEA-Research/DWPose) 的 [ONNX 权重](https://huggingface.co/yzd-v/DWPose)。定姿使用 [thedeoxen/Krea-2-pose-controlnet](https://huggingface.co/thedeoxen/Krea-2-pose-controlnet)。两份模型卡标注 Apache-2.0，发行包不含权重。绘帧以 ComfyUI 原生 Krea 2 的潜空间参考功能实现定姿，并参考 [Ostris 的 Krea 2 Edit](https://github.com/ostris/ComfyUI-Krea2-Ostris-Edit) 图像占位和隔离缓存方法。绘帧内置的姿势节点只在骨架任务中加载。

The DWPose ONNX and Krea 2 pose-control weights are separate optional downloads. Each has its own upstream model card. HuiFrame implements its own pose conditioning node and acknowledges the reference encoding approach of Ostris, LLC.

绘帧的 `pose_craft.py` 改编自 [Luxvanyu/prompt-craft](https://github.com/Luxvanyu/prompt-craft) v11.0 的 [贴图反推](https://github.com/Luxvanyu/prompt-craft/blob/main/references/reverse-engineer.md) 和 [微观肢体与神态](https://github.com/Luxvanyu/prompt-craft/blob/main/references/micro-anatomy.md) 规则。提取在本地完成，发行包不含个人审美档案、示例库或上游运行脚本。

HuiFrame adapts the pose, occlusion and gesture rules from prompt-craft v11.0 for local image-to-text inference. The following license applies to the adapted material.

```text
MIT License

Copyright (c) 2026 Luxvanyu

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## 模型与内容 / Model and content terms

- [Krea 2 Community License](https://www.krea.ai/krea-2-licensing) · [Comfy-Org/Krea-2](https://huggingface.co/Comfy-Org/Krea-2/tree/588feaf955b08b9ac4723eeb751752ab045dba71) · [许可文件 / License PDF](https://huggingface.co/Comfy-Org/Krea-2/blob/588feaf955b08b9ac4723eeb751752ab045dba71/LICENSE.pdf). 使用模型、输出、提供服务或再分发之前，请核对届时有效的适用范围、商业使用条件、许可与通知义务及内容防护要求。仓库的 MIT 授权不授予模型许可。Review commercial eligibility, safeguards, distribution conditions and notices before using models or outputs, providing a service or redistributing anything. A checkbox does not establish compliance.
- [Qwen3-VL](https://huggingface.co/Qwen/Qwen3-VL-4B-Instruct) and [Qwen-Image](https://huggingface.co/Qwen/Qwen-Image). The text encoder and VAE are obtained from the pinned Comfy-Org conversion above. Check the upstream terms for each component.
- [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN/releases/tag/v0.2.2.4) and [IS-Net](https://github.com/xuebinqin/DIS) via [rembg model releases](https://github.com/danielgatis/rembg/releases/tag/v0.0.0) are optional. Check the specific model terms separately from the software license. 用户自备 LoRA 和参考图也需有相应授权。Only import LoRAs and images you are authorized to use.


- [Anima](https://huggingface.co/circlestone-labs/Anima) 以及其他本地底模、编码器、VAE 和 LoRA 由使用者自行准备。绘帧仅提供本机文件选择与流程配置。具体版本的条款以相应发布方为准。The local library contains no third-party weights. Check the terms of each checkpoint, encoder, VAE and adapter you choose.

## 独立运行的上游组件 / Separately installed software

- [ComfyUI](https://github.com/Comfy-Org/ComfyUI/tree/b1236404b5548be324833da7504bf4152eface82) · [GPL-3.0](https://github.com/Comfy-Org/ComfyUI/blob/b1236404b5548be324833da7504bf4152eface82/LICENSE). The installer obtains upstream source. HuiFrame starts a separate loopback process and communicates over HTTP and WebSocket.
- [uv](https://github.com/astral-sh/uv), [Python](https://docs.python.org/3/license.html), [PyTorch](https://github.com/pytorch/pytorch/blob/main/LICENSE) and [CUDA](https://docs.nvidia.com/cuda/eula/index.html) have separate licenses. Other package versions are listed in [UI dependencies](ui-requirements.txt) and [engine dependencies](engine-requirements.txt). Refer to the installed packages' license files and metadata for applicable notices.
- 视觉方向参考 / Visual inspiration only · [the-masses-travels](https://github.com/Funkierry/the-masses-travels), [ai-motion-creation](https://github.com/novahanser/ai-motion-creation). The crane mark and banner are project SVG illustrations.

### 可选视觉插件 / Optional visual integrations

[SnapRef](https://github.com/ArcAnima/SnapRef), [Krea 2 Edit](https://github.com/lbouaraba/comfyui-krea2edit) and [Krea 2 Ostris Edit](https://github.com/ostris/ComfyUI-Krea2-Ostris-Edit) are independent ComfyUI extensions. Their code, dependencies and associated [SnapRef V3](https://huggingface.co/0ppxnhximxr/snapref-v3), [Identity Edit V2](https://huggingface.co/conradlocke/krea2-identity-edit) and [ReID](https://huggingface.co/yijunwang2/krea2-reid) weights are not included. Review the applicable upstream terms and source before granting local execution permission.
