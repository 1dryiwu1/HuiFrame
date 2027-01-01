![HuiFrame](docs/banner.svg)

[Windows x64 release](https://github.com/1dryiwu1/HuiFrame/releases/latest) · [简体中文](README.md) · [First run](START.md#first-run) · [Model guide](MODELS.md) · [Changelog](CHANGELOG.md)

# HuiFrame

A local AI illustration studio for Windows. Compose a scene from text, use a character reference in a new setting, direct a pose, or repaint a selected region. The interface runs on the local machine and uses ComfyUI for inference.

> **Before you start.** Choose the Windows x64 EXE. It contains the workbench and its setup launcher. **Generating an image locally requires ComfyUI, a working Python / PyTorch environment and one complete model set.** HuiFrame downloads the engine and dependencies after you confirm the installation folder. You choose which models to install in the app. You can also reuse an existing compatible installation.

## Getting started in 1.9

- Use **二采 / 4×** above a Krea 2 result. Choose a detail pass at twice the resolution or a direct upscale. A 4× output requires the upscaler. Both preserve your original.
- Assign multiple angles to each person in a shared scene. Check the final pose against the requested joints with **骨架对照**.

- Type Chinese directly. **中文增强** organizes common Krea 2 phrases in Chinese and translates recognized Anima phrases into English. The local rules need no extra weights. Toggle the switch to send your original words. Use **预览提示词** to check each character's input and negatives. For longer texts the optional Qwen3-VL assistant offers an editable draft and undo.
- For one character, choose **同一角色多视图** in Character creation. Select two to four crops, label the angle and detail in each one, and choose a primary view.
- For two or three people in Krea 2, use **同场互动** to give each person a reference, action and gaze on the same canvas. Describe the interaction once, then set the lighting and location in the main prompt. Choose **分区独绘** for separate character LoRAs. That mode renders and composites individual regions.
- Drop a Krea 2 diffusion `.safetensors` file on the home screen or canvas. Review the main model, encoder and VAE before saving. **原地使用** in Local models keeps the original file in place. Dropping an existing matching file reuses it.
- **More room to write.** Drag the top of the prompt box to resize it or double-click to reset it. Click the expand button or press `Alt + Enter` to open the larger editor. Use `Esc` to return. Text size, selection and undo history are preserved when switching views.
- Positive and negative prompts each accept up to 12,000 Unicode characters. Drag text, images, masks, pose data and workflow JSON onto the relevant controls. Confirm the destination before replacing existing work.
- Click LoRA cards to add layers in order. Click a selected card again to remove it. To delete a saved recipe, click **删除配方** next to **已存配方** and confirm the name. The current stack, LoRA files and artwork stay intact.
- The LoRA stack holds up to 16 entries, including paused layers. Advanced mode has separate Model and CLIP strengths. CLIP strength only affects adapters that contain text encoder updates.
- To move a person, select **构图** under Art direction. With a single pose skeleton, use **按构图对齐骨架** to stage a position change. Review it and apply. Text directions alone cannot enforce exact geometry.
- To edit part of an image, paint over the area. Choose **微调** to preserve its overall form, **替换** to replace an object or **消除** to remove it. Check the outline before rendering.

See the Chinese guides for [setup](docs/installation.md), [masking and framing](docs/painting.md), [pose](docs/pose.md) and [group portraits](docs/cast.md).

**Sharing LoRA stacks.** Export a Krea 2 stack from the workbench or your saved recipes as JSON. Drop the JSON on another Krea 2 workbench, check each local match and replace or pause any missing layers. Applying it replaces the LoRA stack only. Check the file names, trigger words and appearance descriptions before sharing. The document excludes weights, local paths, canvas prompts and reference images. See the [Chinese guide](docs/recipes.md).

## What ComfyUI does

Say you want to dress the same character in a new coat and have her raise a hand. Choose a reference image, adjust the pose and describe the clothes and background in HuiFrame.

| Component | What happens |
| --- | --- |
| HuiFrame | Checks the selected files, combines your image, pose and text into a task, and manages the queue, preview and library |
| ComfyUI | Runs the task in the background, loads the selected weights, encodes conditioning, samples and decodes the resulting image |
| Models and GPU | The models supply the learned image capabilities. PyTorch runs the computations on your NVIDIA GPU. Each base needs compatible encoders, a decoder and any selected add-ons |

**You only need to open HuiFrame.** It manages a local engine process as needed, including when reusing an existing installation. You can create without opening the ComfyUI editor, wiring nodes or sending images to a remote service.

- Text-to-image, image-to-image, character generation, inpainting and model-based upscaling use the engine. One complete base model set is enough for basic generation.
- Prompt editing, library browsing and organizing assets can run with the UI alone. Joint detection and foreground extraction run separately on the CPU with DWPose and IS-Net respectively.
- Visual references and pose control use additional components. You can install those later.

![HuiFrame with an empty library](docs/workspace.png)

## First installation

The two setup wizard examples show v1.8.5. The version label follows your download.

### 1. Choose where to install

Download **HuiFrame-1.9.2-Windows-x64.exe** from [Releases](https://github.com/1dryiwu1/HuiFrame/releases/latest) and double-click the downloaded file. GitHub’s automatic source archives contain only the contents of this public documentation repository. Use 64-bit Windows 10 or 11 with a compatible NVIDIA GPU and driver supporting CUDA 13. Install the driver separately. The launcher checks `nvidia-smi`. VRAM requirements vary by canvas size and features.

1. Choose **浏览** (Browse) or type a writable local folder. The optional checkbox adds a desktop shortcut. Canceling the picker starts no downloads.
2. Check the free space and choose **开始安装** (Install). For an upgrade or a retry, choose the folder **containing** `HuiFrameData` and click **继续安装** (Continue). Choosing a different folder leaves your previous files in place.
3. The workbench opens automatically. For later launches use **HuiFrame.exe** inside that folder or your desktop shortcut. Hold Shift when opening the EXE or pass `--choose-location` to see the picker again.

<details>
<summary>Preview the installer with an example path and download progress</summary>

| Choose a folder | Monitor a transfer |
| --- | --- |
| ![Directory and free space](docs/setup-folder.png) | ![Current file, speed and group progress](docs/setup-progress.png) |

</details>

**Plan for two storage locations.** The runtime, temporary setup files and default library go in `HuiFrameData` in the chosen folder. You can choose another drive for the models. In one local installation, ComfyUI code took about 52 MB. The whole Python, UI, ComfyUI and inference environment took about 5.01 GB (4.66 GiB) before models, caches, temporary files or artwork. These are installed file sizes. Network transfer and peak usage can differ.

- Allow **at least 12 GiB** for the environment and setup cache. The installer warns when free space is low.
- If you keep everything on one drive, start with **30 GB** for Krea 2 alone or **20 GB** for Anima alone, plus space for artwork. These are planning estimates.
- Disk space and GPU memory are separate. Unloaded models on disk do not occupy VRAM.

### 2. Monitor or pause setup

A clean full setup fetches about **3.11 GB** of [pinned dependencies](windows-downloads.txt), including about 1.99 GB of PyTorch, before models. Setup shows the component, filename, file count, bytes, speed and percentage. The blue bar tracks the current file and the gold bar tracks the current group. Local installation and verification are labeled separately.

- Use **暂停** (Pause) and **继续** (Resume) during a transfer. Local operations pause at a safe point.
- **关闭** (Close) or × stops setup and keeps partial downloads. Run the installer again and select the same folder. A server without range support may require restarting that file.
- Setup verifies file sizes and SHA-256 before installing packages. Temporary packages under `HuiFrameData\.runtime\downloads` are removed after installation. The location preference is stored under `%LOCALAPPDATA%\HuiFrame`.

| First normal launch | Source and purpose | Location under `HuiFrameData` |
| --- | --- | --- |
| Extract the workbench | Embedded application, interface and setup scripts | `app-version-id/` |
| Prepare Python | Fetch and verify a pinned uv release from PyPI and use it to install managed 64-bit Python 3.12 | `.runtime/` |
| Install UI libraries | [UI dependencies](ui-requirements.txt) for the local service, image files and CPU inference | `.ui/` |
| Fetch ComfyUI | Extract the [pinned official Comfy-Org source](https://github.com/Comfy-Org/ComfyUI/tree/b1236404b5548be324833da7504bf4152eface82) | `ComfyUI/` |
| Set up inference | Install PyTorch and torchvision from the [CUDA 13 wheel index](https://download.pytorch.org/whl/cu130) and other [engine dependencies](engine-requirements.txt) from PyPI | `.venv/` |

First setup requires network access. You can skip installing ComfyUI Desktop, Git or a separate CUDA development toolkit. Upstream dependencies may include their own frontend, documentation and template packages. HuiFrame ships without model weights, personal workflows or user files. Later launches check the installed environment and prepare missing or incompatible dependencies as needed.

### 3. Choose one model in 模型安装 (Model setup)

1. Choose **Krea 2 Turbo** or **Anima 1.1**. Switching tabs does not start a download.
2. Select a destination and click **应用路径** (Apply path). For existing models, point to the parent of `diffusion_models`, `text_encoders` and `vae`.
3. Review the upstream terms, then click **补齐** (Get missing files). HuiFrame downloads missing core files for the selected model and verifies sizes and SHA-256. Use **校验** (Verify) for existing files. Pause or resume at any time. Closing Model setup preserves partial downloads. Accept the terms again and use **续传** (Resume) in the same directory. **取消并清除本项** discards only the unfinished file. Each filename links to the original download.
4. Open **开始创作** (Start creating) and select the installed model. Try a single image at a small size. Loading weights for the first time may take longer. For other supported models use **本地底模** (Local models) and the [model guide](MODELS.md).

### One base is enough

| Option | Storage | Details |
| --- | ---: | --- |
| Krea 2 Turbo | 13.17 GB | Turbo is the Krea 2 model used by this app. Includes text encoder and VAE |
| Anima 1.1 | 5.63 GB | Runs independently of Krea 2. Can share the same VAE when the roots match |
| Identity and pose | Optional | Separate weights per model. Krea 2 identity editing also requires an upstream plugin |
| Shared tools | 331 MB combined | Joint detection, foreground extraction and upscaling. Install individually |

Krea 2 identity reference requires both a weight and the author's plugin. Select **角色参考** in Model setup to inspect and install the missing files. Review the code and fingerprint separately before trusting the plugin. If installing manually, place `__init__.py` directly inside the plugin directory and run **重新检测**. Anima uses built-in nodes with separate optional weights.

Environment, cache, output storage and runtime VRAM are additional. If you only use Krea 2, keep Turbo and skip Anima. The app checks SHA-256 and file sizes on built-in downloads and will not overwrite existing files. Install third-party code only after checking the upstream source and local fingerprint. Check the non-commercial terms of Anima reference and pose components.

## Reuse an existing ComfyUI installation

In the installer, select **复用已有 ComfyUI…** to choose a trusted portable installation or a ComfyUI project with its own virtual environment. Check the detected paths before continuing. Hold Shift when launching to revisit this screen. To specify the paths manually, open PowerShell beside the EXE and enter the absolute path of the directory containing main.py followed by the path to its python.exe.

```powershell
$env:HUIFRAME_ENGINE = Read-Host 'ComfyUI folder containing main.py'
$env:HUIFRAME_ENGINE_PYTHON = Read-Host 'Full path to the engine python.exe'
$exe = (Resolve-Path -LiteralPath '.\HuiFrame-1.9.2-Windows-x64.exe').Path
& $exe --choose-location
```

- A portable installation typically pairs `ComfyUI_windows_portable\ComfyUI` with the adjacent `python_embeded\python.exe`. A virtual environment often uses `.venv\Scripts\python.exe`. Choose the actual files on your PC.
- These variables last for this PowerShell session. Set the same names in Windows user environment variables to keep them across launches.
- After you confirm the location, setup prepares the UI environment and checks the external engine and Python. It leaves your existing Python packages untouched. For compatibility problems, review [engine requirements](engine-requirements.txt) or use the default setup in a fresh session.
- To share just the model files, set their folder in **模型安装**. This does not require environment variables.

## Startup and troubleshooting

Run these commands in PowerShell in the installation folder. Adjust the executable name when using the downloaded installer. Headless commands use the EXE directory unless an absolute `--install-dir` is given.

| Command | Result |
| --- | --- |
| `.\HuiFrame.exe --choose-location` | Choose an installation folder again without moving data |
| `.\HuiFrame.exe --install-only --install-dir "$env:LOCALAPPDATA\Programs\HuiFrame"` | Install into the specified absolute directory and check the installation |
| `.\HuiFrame.exe --ui-only` | Prepare and open only the interface. First UI setup still needs a connection |
| `.\HuiFrame.exe --install-only` | Prepare and check dependencies without opening the interface or installing any models |
| `.\HuiFrame.exe --check` | Check existing dependencies, GPU and model files without installing fixes. See the launcher log |

| Problem | What to check |
| --- | --- |
| Why does it need a network connection? | First setup fetches the runtime, then you select the models. Normal local inference works offline once the required files are ready |
| Setup stalls or fails | Look in `HuiFrameData\.local\logs\launcher.log` for the current stage. Check network access to the listed sources, write access and disk space |
| Missing main.py | Check the folder nesting. Setup preserves incomplete engine folders. Choose the correct path or a fresh directory |
| Missing models after setup | Select the installed model and verify its three core files. Keep Turbo if using Krea 2 |
| Out of VRAM or engine timeout | Try one smaller image, use the low-memory setting and close other GPU-heavy apps. Check `HuiFrameData\.local\logs\engine.log` for loading delays, missing components or GPU errors |
| Library missing after update | Select the original installation directory and keep the original `HuiFrameData` and external model folders |

## Features

- Write a prompt freely or adjust composition, camera, wardrobe, lighting and style independently.
- Select a view from a character sheet. Guide identity, skeleton and scene separately. Results vary with pose, occlusion, source image and model.
- Edit with image-to-image, masked inpainting and outpainting. Export transparent cutouts and 2× or 4× upscales.
- Manage local models, compatible adapters, imported parameters, batch jobs and collections. On smaller GPUs, start at reduced resolution with a single image.

## Privacy and updates

The release contains only the workbench, startup code, dependency lists and notices. No weights, creative adapters, personal workflows or user images are included. Inference and the library stay local. Use privacy export before sharing images with embedded settings.

### Separate locations for artwork and exports

In Studio, select the folder with a down arrow next to **作品目录** in the top right. Under **作品与导出目录**, select **更改** (Change), choose a local folder with **浏览…** (Browse) or paste its full path, then choose **应用目录** (Apply).

- **自动生成的作品** stores new artwork, settings and thumbnails by date. Switch when the queue and image tools are idle. Earlier work stays in its original location and remains available while the drive is connected.
- **手动导出** saves original images, PNGs with settings, privacy exports and batch ZIPs only when you export. A new filename prevents overwriting an existing file. Leave it unset to use browser downloads.

Use independent local folders. If a drive goes offline, reconnect it or select another folder. Changing either location does not move any older files.

### Check for updates

- From **v1.8.6**, select **检查更新** (the circular arrow at the top right of Home or Studio). The check reads the latest stable GitHub release on demand. Choose **下载新版** to download. You can cancel, or close the dialog while the download continues.
- HuiFrame checks the SHA-256, embedded version and available size information. Save unfinished edits and finish the queue and model downloads before choosing **覆盖安装并重启**. The updater keeps the installation path, shortcut, settings, models, plugins and artwork. It attempts to restore the previous launcher if startup fails. See `logs/update.log` and `logs/launcher.log` in the data directory.
- For **v1.8.5 or earlier**, quit via the power button and run the [new EXE](https://github.com/1dryiwu1/HuiFrame/releases/latest) once. Select the original folder containing both `HuiFrame.exe` and `HuiFrameData`. Keep the entire data folder.
- You can keep using the installed version offline. The application UI uses 64-bit CPython 3.12.

### Local settings

Use absolute paths. HUIFRAME_MODELS overrides the primary path and HUIFRAME_SECONDARY_MODELS selects the optional secondary directory. HUIFRAME_DATA overrides the default `HuiFrameData\.local` data directory of the EXE. For an existing installation set HUIFRAME_ENGINE to the directory containing main.py and HUIFRAME_ENGINE_PYTHON to its Python executable. HUIFRAME_UI_PYTHON optionally selects an existing UI interpreter. External Python environments are checked without installing packages into them.

Keep http://127.0.0.1:8793/ local. Never forward the port. Inputs, outputs, sidecars, logs, settings and databases can contain private information. Browser storage retains drafts and prompt history. Check image metadata before sharing. Review inputs, outputs and licensing independently.

## Distribution

HuiFrame is closed source from v1.9.0. This repository hosts documentation, [feedback](https://github.com/1dryiwu1/HuiFrame/issues) and Windows app releases. In-app updates use the same EXE as the official release page. Verify your download against the SHA-256 digest on the release.

[Software license](LICENSE) · [Third-party notices](THIRD_PARTY_NOTICES.md) · [Changelog](CHANGELOG.md)
