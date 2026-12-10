[简体中文](README.md) | **English** | [日本語](README.ja.md)

# AI3D Print Flow

Turns the workflow from the Bilibili video [《把AI生成的图片变成真实的3D打印模型！100%免费本地运行工作流分享》](https://www.bilibili.com/video/BV1vKng6rE3q/) ("Turn AI-generated images into real 3D-printed models! A 100% free, locally run workflow"), reposted and explained by 设计门外憨, into a **Windows local console + one-click launch package**.

> **Note:** the console UI is currently in **Chinese**. Button names below are given with their English meaning.

The goal isn't to re-implement 3D models, but to chain the official open-source workflows together:

```text
Qwen-Image 2.1 text-to-image
        ↓
TRELLIS.2 / Pixal3D single image to 3D
        ↓
WTiVo watertight voxel reconstruction + Quad Reconstruct + LODTailor + Fast Merge
        ↓
Blender: remove fragments / fill holes / scale to target millimetres / export STL
        ↓
CHITUBOX: add supports / slice / resin printing
```

The console handles: environment checks, downloading and launching the official installers, **optional one-click deployment of the whole workflow**, live progress / resume, injecting workflow parameters, GLB post-processing, STL watertightness checks, folder and settings management, desktop shortcuts, and **post-deployment self-check / diagnostics**.

> Model weights aren't in the archive. On first deployment the official installers download them from Hugging Face / GitHub — about 35–50 GB for the base workflow; the Qwen image model is another ~25 GB, as an optional step.
>
> **v2.0.2 makes the candidate pool a truly usable list**: after refreshing the page, images are re-scored automatically for the current tier; keyboard Tab / Enter / Space can select images, and the delete button can take focus; `/api/file` supports ETag 304, so thumbnails no longer re-transfer the whole original every time.
>
> **v2.0.1 fixes the vision model's authentication and parsing edges**: adds an optional Bearer API key (write-only; the page only sees `vlmHasKey`); subject, style and details are parsed correctly even when the vision model returns JSON / Markdown code blocks; an explicitly entered model name no longer has to appear in the `/models` list; PNG alpha is parsed by chunk, and very large images are rejected before decoding.
>
> **v2.0.0 makes "input" a first-class citizen**: one page supports text, images and a `.txt` prompt file; prompts are first normalised into "single compact subject + integrated base + printable details", with explanations of which descriptions are bound to fail; imported images immediately get resolution, aspect ratio, subject coverage, sharpness and a 0–100 suitability score; multiple images go into a candidate pool you can switch between. There's also an **optional local vision model** — use Ollama / LM Studio to reverse an image into a prompt, closing the loop "image → text → image → 3D". Without a vision model, everything else works exactly the same. See [docs/多模态输入.md](docs/多模态输入.md) (Chinese).
>
> **v1.6.0 splits "pick an image → generate mesh" into three understandable steps**: after choosing an image its thumbnail and file name appear immediately, and the "② Create watertight workflow" button stays disabled until an image is chosen; once the workflow is created, the page lists which file to open in ComfyUI, where to click Run, and which button to click when you come back. Re-uploading an image with the same name no longer overwrites the old file (a short suffix is added), and uploading and creating workflows show progress without double submission.
>
> **v1.5.0 adds the native Windows launcher `AI3D-Print-Flow.exe`**: double-click to start the local console; the desktop shortcut now points directly to this exe instead of `start.cmd`. The exe is still a lightweight launcher that uses the bundled `runtime\node.exe`, so it's not a single-file distribution with Node embedded.
>
> **v1.4.0 fixes the real problem "the installer says ComfyUI-Easy-Install already exists and exits"**: now, if the folder is missing either `ComfyUI\main.py` or `python_embeded\python.exe`, it's treated as an incomplete install and renamed to `.incomplete-<time>` before running the official installer. The page adds a "deployment mode" choice (one-click / manual step by step), exact same-name model reuse, and a post-deployment self-check panel.
>
> **One-click deployment since v1.2.0**: automatically completes ComfyUI → PyTorch 2.8 → TRELLIS.2 → watertight nodes/models → workflows. Completed steps are skipped, and clicking again after a failure or cancel resumes — no need to click through installer wizards by hand. Downloads and installs have live progress bars, speed, time remaining and logs. The 47 optimisations of v1.2.0 are in [docs/优化记录-v1.2.0.md](docs/优化记录-v1.2.0.md) (Chinese).
>
> **v1.3.0 did 25 targeted iterations**: fixed real defects such as "a task stays stuck forever after an install action throws", "upload file names can escape the working folder" and "workflows generated in the same second overwrite each other", and added a list of past outputs, structured progress, stable error codes and 9 groups of regression tests. Per-iteration records are in [docs/迭代记录-v1.3.0.md](docs/迭代记录-v1.3.0.md) (Chinese).


---

## 1. Get started in three minutes

### First use

1. Unzip the ZIP onto a disk, e.g. `D:\AI3D-Print-Flow`. Don't run it directly from inside the ZIP.
2. Double-click **`AI3D-Print-Flow.exe`**. This is the native Windows launcher and opens the browser automatically.
3. The browser opens `http://127.0.0.1:17860/`. At the top of "环境部署" (Environment deployment), choose **"一键部署" (One-click deployment)** or **"手动分步" (Manual step by step)**. One-click is the default; completed steps are skipped automatically.
4. For one-click deployment, tick "同时下载 Qwen 模型（约 25 GB）" (Also download the Qwen model, about 25 GB) if needed. "自动复用本机同名模型" (Automatically reuse local models with the same name) is on by default; it only matches exactly identical file names and never treats Ollama / Hugging Face chat models as image or 3D weights.
5. Click **"开始一键部署" (Start one-click deployment)** and wait for progress to reach 100%. Meanwhile you can expand the log or click "取消部署" (Cancel deployment); clicking again afterwards resumes from where it stopped.
6. When it finishes, the **post-deployment self-check** runs automatically. Deal with red blocking items first; when there are none, click "启动 ComfyUI" (Start ComfyUI) and run your first end-to-end job as in section 5.

> To go straight to the deployment page, you can also double-click `首次部署.cmd` (first deployment); it's equivalent to running `AI3D-Print-Flow.exe --deploy` from the command line. For everyday start-up the exe is still recommended.
>
> If you'd rather control each step yourself instead of one-click deployment, switch to "Manual step by step" and follow 01–05. Both give the same result.
>
> If the `ComfyUI-Easy-Install` folder is missing either `ComfyUI\main.py` or `python_embeded\python.exe`, the new version first renames it to `ComfyUI-Easy-Install.incomplete-<time>` and then runs the official installer. The old folder is not deleted.

### Every time after that

#### How to start generating a watertight mesh after choosing an image

1. In "图片 → 水密 3D 网格" (Image → watertight 3D mesh), choose or drag in a PNG / JPG / WebP. After a successful import, an image preview, file name and next-step hint appear; if the import fails, the reason is shown in the card.
2. Choose the 1K / 1.5K / 2K tier and click "② 创建水密工作流" (② Create watertight workflow). This step prepares the image and parameters; mesh computation hasn't started yet.
3. Following the instructions that appear in the card, open ComfyUI, open the specific JSON file listed on the page under Workflows → PixelArtistry, then click **Run**. If ComfyUI isn't running, click "启动 ComfyUI" (Start ComfyUI) first.
4. When the run finishes and the GLB is saved, come back to this page and click "运行完成后：导入最新 GLB" (After running: import latest GLB), then run Blender post-processing.

After choosing a different image or changing tier, you need to create the workflow again. Importing a file with the same name keeps the original and saves the new one under a new name.

#### Starting the console

Double-click **`AI3D-Print-Flow.exe`**, or the desktop shortcut. The desktop shortcut targets this exe (no arguments), not a `.cmd`.

**Keep the launcher window open**: closing it stops the local service, and the page shows "本地服务连接中断" (local service connection lost). Images and models are never uploaded to any server.

### Creating a desktop shortcut

Double-click **`创建桌面快捷方式.cmd`** (create desktop shortcut), or click "创建桌面快捷方式" at the bottom of the page.

The shortcut is named `AI3D 打印工作流.lnk`. Its target is `AI3D-Print-Flow.exe` in the package root, without arguments, and the icon is read from the exe. Right-click it → **Open file location** goes straight to the package root.

---

## 1.0 v2.0.0 update (multimodal input + prompt workbench + optional vision model; including v2.0.1 / v2.0.2 patches)

This time it no longer only serves people who "already have an image"; the entry point now has three forms: one sentence, one image,
or a `.txt` prompt file. The point isn't adding a few more input boxes, but making input judgeable, explainable and reversible
before it's written into ComfyUI.

- **Prompt workbench**
  - Three-part input: subject / style / things to avoid, with character counts and a 4,000 limit synced with the server.
  - "Check final prompt" shows the text the model really receives: "single compact subject, front view,
    integrated base" is added automatically, duplicates are removed, and things to avoid are merged into the positive prompt.
  - Explains why there's no negative prompt: the built-in Qwen workflow uses CFG=1, where negative prompts have no effect.
  - Five kinds of automatic warnings: multiple subjects, text/watermarks, transparency/glow, slender structures, complex backgrounds; they only warn,
    never block.
  - Five templates, random seed, `.txt` / `.md` import (first line is the subject, the rest is style).
- **Image suitability analysis**
  - The server parses real PNG / JPEG / WebP file headers (renaming the extension won't fool it), reading width, height,
    bit depth and alpha channel.
  - The browser samples 128×128 with canvas to add subject coverage, edge-touching ratio, sharpness, contrast and transparency ratio.
  - Outputs a 0–100 score and an `ok / warn / risk` grade; each finding comes with "reason + fix".
  - Resolution, aspect ratio, compression, subject too small/too full, edge-touching and blur each deduct points with explanations.
- **Candidate pool**
  - Drag in several at once, or paste screenshots directly with `Ctrl+V`; the latest 8 are kept by default.
  - Same-name files aren't overwritten; a 6-character suffix is added automatically; thumbnail badges show suitability.
  - Click a thumbnail to switch the current image; × only deletes the copy in `workspace/input`.
- **Optional vision model (writing prompts from images)**
  - Supports OpenAI-compatible endpoints such as Ollama / LM Studio; Settings takes the address, model name and optional API key.
  - Picks a VL model from `/models` automatically; an explicitly entered model name takes priority and doesn't have to be in the list.
  - Results are filled back preferably from JSON, otherwise from the three-part "subject / style / details", and you can edit the words before generating.
  - The API key is write-only; the page and diagnostics only see `vlmHasKey`, never echoing the plaintext.
  - Empty address = explicitly off; no background port probing.
- **Easier to use**
  - A persistent "next step" guide bar: environment → input → mesh → post-processing → printing, showing only the one thing most worth doing now.
  - Task failure cards: retry / copy error / ignore; `Ctrl+Enter` runs the current next step.
  - Uncaught page exceptions are written to `server.log` automatically, and copying diagnostics includes the front-end context.
- **More consistent**
  - Tiers, upload limit and candidate pool size are consolidated into `app/lib/presets.mjs` and sent to the page via `/api/state`,
    so front end and back end no longer each keep their own numbers.
  - New `workspace/text/` stores the original text of imported prompts.
- **Verifiable**
  - New `test-multimodal.mjs` (39 cases) and `test-image-flow.mjs`; the full regression suite grew from 10 groups
    to 12.
  - "Writing prompts from images" measured locally with Ollama + `qwen2.5vl:7b`: a 1024×1024 character image
    returned a structured subject/style/details, with about 38 s for the first load.
- **v2.0.1 patch**
  - The vision model gets an optional Bearer API key, write-only; `/api/state`, `config.save`
    responses and diagnostics only return `vlmHasKey`, never echoing the plaintext.
  - Results are parsed preferably from JSON / Markdown code blocks, falling back to the three-line format; `subject`,
    `style` and `detail` fields are recognised in both Chinese and English.
  - An explicitly entered vision model name no longer has to appear in the `/models` list, compatible with
    inference services that hide their model list.
  - PNG alpha is now parsed by the `tRNS` chunk, no longer mistaking same-named bytes in compressed IDAT data for
    alpha; images with a side > 20,000 px or > 100 MP total are rejected before decoding with
    `E_IMAGE_TOO_LARGE`.
  - Image analysis only reads the file header (at most 4 MB), no longer reading a whole 40 MB original into memory.
- **v2.0.2 patch**
  - After the candidate pool refreshes, scores are filled in automatically for the current tier; when switching tiers, old scores are hidden first and recomputed in the background.
  - The candidate pool now uses focusable `role="option"` nodes, supporting Tab / Enter / Space to select images;
    the delete button is a real `<button>`, keyboard-focusable and visible on touch devices too.
  - Focus is kept when the candidate pool redraws; if a delete fails, the thumbnail is put back, so you no longer see "the UI says gone,
    but the file is still there".
  - `/api/file` adds ETag / Last-Modified and 304 conditional requests, so thumbnails no longer repeatedly transfer
    the whole original; the ETag is invalidated automatically when the file content changes.

## 1.1 v1.6.0 update (image preview + three-step guide)

This fills in the spot where people most often got stuck on the first screen — "I've picked an image, now what?".

- **Instant preview after choosing an image**: after dragging in or picking, the thumbnail and file name appear immediately, and the title changes to "click to change the image, or drag in another". When format, size or an empty file is invalid, both the page hint and a toast explain why.
- **A persistent three-step guide on the page**:
  - ① Choose an image → after a successful import, the preview and file name are shown;
  - ② Choose the VRAM tier and click "② Create watertight workflow" (the button is disabled while no image is chosen or one is importing; its label follows the state: importing image… / creating workflow…);
  - ③ Open ComfyUI → load the JSON the page names under Workflows → PixelArtistry → click Run → when it finishes, come back and click "After running: import latest GLB".
- **Same-name uploads no longer overwrite**: uploading an image with the same name adds a 6-character random suffix, keeping the previous input and avoiding Windows' lock on files in use (the old version failed to write when "the chosen image was the one already in the working folder").
- **Parameter changes clear the prepared workflow**: after changing the image or tier, block ③ collapses automatically, so you don't Run with old parameters.
- **New regression test**: `npm run test:image-flow` (`scripts/test-image-flow.mjs`), covering the preview after choosing an image, the button's disabled state and the workflow-ready hint.

## 1.2 v1.5.0 update (native exe launcher)

- New `AI3D-Print-Flow.exe`: double-click to start the local console, no need to click a `.cmd` first.
- The desktop shortcut now points directly to this exe, with no arguments and the icon read from the exe; re-running the creation script updates old shortcuts.
- `start.cmd` / `启动 AI3D 打印工作流.cmd` are kept as compatibility entries: when the exe exists they forward to it, falling back to the bundled Node only if the exe is missing.
- The launcher forwards command-line arguments, e.g. `AI3D-Print-Flow.exe check`, `AI3D-Print-Flow.exe start --deploy`, `AI3D-Print-Flow.exe postprocess ...`. `--deploy` / `--no-open` / `--port` are treated as `start` automatically.
- If start-up fails, the window stays open and shows the reason; closing the window normally still stops the service.
- The launcher depends on .NET Framework 4.x (usually built into Windows 10/11) and is still a lightweight wrapper: it must be distributed together with `runtime\node.exe` and `app\`; it's not a single file with Node embedded.
- To recompile, run `powershell -ExecutionPolicy Bypass -File scripts\build-launcher.ps1`, then re-run `scripts\create-shortcut.ps1` to update the shortcut.
- The packaging script compiles the exe first, and `verify-package.ps1` checks the exe exists and that `--version` matches `PACKAGE_INFO.json`.

## 1.3 v1.4.0 update (deployment failure fix + post-deployment self-check)

This release fixes a real failure first, then adds optional one-click deployment and a troubleshooting loop.

- **Fixed "the installer says ComfyUI-Easy-Install folder already exists and exits"**
  - Root cause: the old code only treated folders missing `ComfyUI\main.py` as incomplete; in the real case `main.py` was there but `python_embeded\python.exe` had been removed by an interrupted run or quarantined by antivirus. The official installer still exits when it sees a folder with that name.
  - Fix: `ComfyUI-Easy-Install` is treated as incomplete if it's missing either `ComfyUI\main.py` or `python_embeded\python.exe`. Both one-click deployment and "Run installer" first rename the old folder to `.incomplete-<time>`, preserving the scene, then continue.
  - After the installer finishes it also checks these two files; if `python.exe` has disappeared, it suggests checking the quarantine and whitelist of Huorong / Windows Defender first, rather than just reporting an exit code.
- **One-click deployment becomes optional, not a replacement for manual steps**
  - A new "One-click deployment / Manual step by step" choice at the top of "Environment deployment", one-click by default, remembered.
  - The one-click flow still chains ComfyUI → Torch 2.8 → TRELLIS.2 → watertight nodes/models → workflows automatically; Qwen can be ticked, and it resumes after failures or cancels.
- **Exact same-name model reuse**
  - "Automatically reuse local models with the same name" is on by default; it scans the current/common ComfyUI model folders and the Hugging Face cache, accepting only weights whose file name and size match.
  - On the same drive it uses hard links without taking extra space; across drives or on FAT/exFAT where hard links aren't possible, it warns clearly and gives the manual copy target instead of silently copying tens of GB.
  - Ollama, Hugging Face chat models and old Stable Diffusion checkpoints have different architectures from Qwen-Image 2.1 / TRELLIS.2 and can't be reused directly; the self-check lists local models and explains why.
- **Post-deployment self-check / diagnostics**
  - A new "post-deployment self-check" panel checks install integrity, Torch/CUDA, nodes, models, workflows, Blender/CHITUBOX, disk and service status in one click.
  - The report is graded `fail / warn / info`, each item with a stable code, reason and fix; it can be copied as a text report.
  - It runs automatically after one-click deployment succeeds or fails; you can also click "Re-run self-check" any time.
- **Verifiable**
  - New `test-install` regression test covering "only main.py", "only python.exe", "complete folder", "files kept after renaming" and other scenarios.
  - Test groups grew from 9 to 10, and `runtime\node.exe scripts\test-all.mjs` passes completely.

## 1.4 v1.3.0 update (25 iterations)

This round adds no new feature areas; it tightens "it runs" into "when it fails, it explains clearly, recovers and can be verified".

- **Real defects fixed**
  - When an interactive install action (run installer / switch Torch / install TRELLIS.2 / install watertight nodes) threw, the task stayed `running` forever, and every later install was blocked by "a task is in progress" until the service restarted. Now failures become `error` and can be retried directly.
  - Upload file names come from the client, and `..` could escape `workspace/input`; Windows reserved names such as `CON`/`NUL` and trailing dots made writes fail. Now names are sanitised and checked for folder containment.
  - When two workflows were generated in the same second, the second silently overwrote the first. Now a sequence number is added automatically.
  - Injecting an image into `ComfyUI/input` overwrote a file with the same name (possibly one another workflow was using). Now it's only reused when the content is the same (same size); otherwise it's renamed.
  - Background refreshes reset manually entered target height, repair mode and paths in the settings drawer to old values. Now manually edited fields are no longer overwritten.
  - Passing an empty value to `--decimate` became 0 (no decimation) and passed silently; now invalid parameters are rejected.
- **Easier to use**
  - The result card adds "recent outputs", listing STLs and reports in the workspace for direct download, so you don't have to dig in Explorer.
  - Blender post-processing uses structured progress markers (`PROGRESS <percent> <stage>`), so the progress bar no longer relies on matching Chinese strings and doesn't stall when stages change.
  - When Blender fails it still writes a report JSON (with traceback), and the UI shows the real reason directly, e.g. "there are no printable faces in the GLB".
  - The STL check adds a "suspicious units" hint: when the largest dimension is under 1 mm, it tells you exactly how to fix it — the most common "the model is tiny in the slicer".
  - The drop zone can be focused with Tab and opens the file picker with Enter / Space; the focus outline is visible.
- **Diagnosable**
  - All error responses are unified as `{ ok:false, code, status, error, hint }`, where `code` is a stable value (`E_BUSY` / `E_DISK_FULL` / `E_TOO_LARGE` / …), so you no longer need to judge by Chinese text.
  - `/api/diagnostics` adds per-item timings of environment checks (GPU / disk / Git / Torch / Blender) and only returns the cached snapshot, never triggering a 10-second probe itself.
  - At start-up, the version, port, PID and package path are written to `server.log`.
  - Leftover `.upload-*.part` files from interrupted uploads and `config.json.tmp-*` from config writes are cleaned up at start-up with a 24-hour threshold.
- **Verifiable**
  - Five new test groups — `test-util`, `test-stl`, `test-report`, `test-errors`, `test-api` — plus the original four make 9 groups, all run at once by `node scripts/test-all.mjs`.
  - The error contract is tested on its own: validation errors must be 4xx, engine-level exceptions such as `TypeError` must be 500 + `E_INTERNAL`, and Node errnos never leak as error codes.
  - The version number is consolidated to a single source in `package.json`; the page footer, `/api/health` and the download User-Agent all read from it.

## 1.5 v1.2.0 update (47 optimisations)

- **Recoverable**: automatic retries on download connection/stream interruptions; Range resume with `.part.json` ETag/URL checks; 416 resume checks; disk space pre-checks; 429 `Retry-After`; a cancel is never overwritten by `fail()`.
- **Diagnosable**: `/api/health` returns version/PID/memory/running task count; new `/api/diagnostics` snapshot; the connection banner can copy diagnostics in one click, downloading a `.txt` automatically when the clipboard isn't available; `Failed to fetch` comes with hints "check the launcher window / refresh the page / look at server.log".
- **Safer**: configuration whitelist and atomic writes, quarantine of corrupt configs, Host/Origin checks, JSON-only action requests, upload/download rate limiting and Range, upload file header checks, Permissions-Policy/COOP/CSP, log rotation, graceful shutdown.
- **Faster**: Git detection no longer depends on PATH; nvidia-smi/disk/Git/Blender/ComfyUI probes run in parallel; simultaneous check requests reuse the in-flight Promise.
- **Easier to use**: task polling slows down based on page visibility; uploads show real percentages; the settings drawer has a focus trap, ARIA progress and reduced motion; the CLI adds `deploy`; JS/CSS version query strings avoid loading old pages after an overwrite install.
- **Verifiable**: new smoke tests for download resume, task cancellation, config validation and HTTP security; the packaging script generates `PACKAGE_INFO.json`, and a separate `verify-package.ps1` checks the diagnostics endpoint, security headers, version consistency and an empty workspace.
- The full list and unverified items are in [docs/优化记录-v1.2.0.md](docs/优化记录-v1.2.0.md) (Chinese).

## 1.6 v1.1.0 update

- New "one-click deployment": chains ComfyUI, Torch 2.8, TRELLIS.2, watertight nodes/models and workflows automatically, with the Qwen model optional.
- New live progress: stage, percentage, bytes downloaded/total, speed, time remaining; the installer stage shows indeterminate progress and elapsed time.
- New cancel and resume: cancelling isn't misreported as failure; clicking again skips completed steps.
- New connection recovery: timeouts/network drops are retried, and the top of the page shows "local service connection lost" with "retry connection".
- New diagnostics: `/api/health`, `logs/server.log`, slow request/500 logging, global exception protection.
- New download resume and retries; the Qwen model can be downloaded separately.
- When Git is detected as installed, the official installer's Git upgrade step is skipped automatically, reducing UAC prompts and waiting.
- When an incomplete `ComfyUI-Easy-Install` folder is detected it's renamed and kept automatically, so retries don't get stuck.

---

## 2. What this package can do automatically

| Stage | What the console can do | Still needs human confirmation |
|---|---|---|
| Deployment mode | Choose "one-click" or "manual step by step" at the top, one-click by default and remembered; manual mode keeps all the 01–05 buttons | First install still needs UAC/antivirus to allow it |
| One-click deployment | Runs ComfyUI → Torch 2.8 → TRELLIS.2 → watertight nodes/models → workflows in order; skips completed steps, resumes after failure/cancel; can reuse exact same-name local models | Disk space, network, antivirus blocking |
| Post-deployment self-check | Checks install integrity, Torch/CUDA, nodes, models, workflows, Blender/CHITUBOX, disk and service; graded blocking/caution/info with steps to fix | The self-check can't replace actually running the workflow once |
| Live progress | Stage, percentage, bytes downloaded, total size, speed, time remaining, indeterminate progress animation; tasks can be cancelled | Large download speed depends on the network |
| Environment checks | Detects Windows, NVIDIA GPU/VRAM, RAM, disk, Git, Python/PyTorch/CUDA, ComfyUI, nodes, models, Blender, CHITUBOX | Driver version, antivirus blocking |
| Text input | Three-part subject / style / avoid, five templates, random seed, final prompt preview and risk explanations | Prompt quality still depends on how specific the description is |
| Image input | Drag in, multi-select, paste with `Ctrl+V`; switch in the candidate pool; same names not overwritten | Image copyright and subject completeness |
| Image analysis | Real size/format from file headers, canvas statistics for subject coverage, edge-touching, sharpness, contrast; 0–100 suitability with fixes | Can't judge whether overhanging structures or over-thin features are printable |
| Text prompts | Import `.txt` / `.md`, first line subject, rest style; original saved in `workspace/text` | One long paragraph needs splitting by you |
| Vision model (optional) | Connects to Ollama / LM Studio to reverse an image into subject/style/details; hidden automatically when unavailable | Needs a VL model on the machine; 7B-class models misread layouts and text |
| Next-step guide | A persistent guide bar moves through environment → input → mesh → post-processing → printing; `Ctrl+Enter` runs it | Actual workflow results are what count |
| ComfyUI | Downloads the official Easy Install ZIP, unzips and runs the installer automatically; skips the installer's Git upgrade when Git is detected | Install path, UAC (only when installing Git the first time) |
| Torch / TRELLIS.2 | Finds and runs the Add-ons scripts automatically, verifying the Torch version and node folder after installing | Network, downloads inside the scripts |
| PixelArtistry | Copies the official installer and sets `AUTO_DL=Y` to fetch models automatically; checks required models after installing | Run with ComfyUI closed |
| Qwen workflow | Injects prompt, resolution, CFG, steps, seed and output prefix | Click Run in ComfyUI and choose an image |
| Watertight workflow | Injects image, Blender path, 1K/1.5K/2K VRAM tier, WTiVo proxy points and output prefix | Click Run in ComfyUI, check the front/back |
| GLB post-processing | Headless Blender: remove fragments, weld, fill holes/voxel rebuild, scale to mm, centre, export STL, measure watertightness; stage progress reported by the script itself, with a report even on failure | Extreme holes still need manual repair |
| STL check | Streams statistics of triangles, size, volume, boundary edges, non-manifold edges; hints suspicious units under 1 mm | Final check in the slicer |
| Recent outputs | Lists STLs and reports in the workspace for direct download or opening the folder | Long-term archiving is up to you |
| CHITUBOX | Launches the local CHITUBOX | Supports, resin, exposure, printing |

---

## 3. Requirements

### Required

- Windows 10 21H2+ or Windows 11, x64
- NVIDIA RTX 20 series or newer (CUDA)
- At least 8 GB VRAM; 12–16 GB recommended
- At least 16 GB RAM; 32 GB recommended for the 2K workflow
- At least 45 GB on the install drive (80 GB recommended for the base workflow; 110 GB+ when ticking the Qwen model)
- Latest NVIDIA driver
- `AI3D-Print-Flow.exe` uses .NET Framework 4.x (usually already built into Windows 10 21H2 / Windows 11; no separate install needed)
- The unzipped package is about 90 MB (including the Node runtime), the ZIP about 33 MB; don't copy just the `app/` subfolder

### Hard version constraints

TRELLIS.2's WTiVo prebuilt back end is compiled against this set of versions; don't mix:

```text
Python 3.12
PyTorch 2.8.0 + CUDA 12.8
ComfyUI Easy Install (with its own Python and Git)
```

ComfyUI Easy Install's Torch switching script handles PyTorch. Don't install the nodes with your system Python 3.14 or PyTorch 2.6.

### Recommended but optional

- Blender 4.2+, 5.x recommended. A separate clean install without third-party add-ons is recommended.
- CHITUBOX Free (resin slicing). FDM users can use their own slicer.
- 7-Zip (more reliable for extracting large ZIPs).

---

## 4. Package contents

```text
AI3D-Print-Flow/
├─ AI3D-Print-Flow.exe        ← everyday start (recommended; the desktop shortcut points to it)
├─ 首次部署.cmd               ← first deployment (optional, same as exe --deploy)
├─ 创建桌面快捷方式.cmd        ← create desktop shortcut
├─ 启动 AI3D 打印工作流.cmd / start.cmd   ← compatibility entries, forward to the exe first
├─ deploy.cmd / create-shortcut.cmd        ← English aliases
├─ README.md
├─ LICENSE
├─ THIRD_PARTY_NOTICES.md
├─ PACKAGE_INFO.json          ← version, build time, bundled Node version
├─ package.json
├─ launcher/
│  └─ Program.cs              ← native launcher source
├─ app/
│  ├─ server.mjs              ← local HTTP server (listens only on 127.0.0.1)
│  ├─ cli.mjs                 ← command line: check / start / deploy / postprocess / workflow
│  ├─ lib/                    ← config · checks · jobs · installer
│  │                            models (reuse scanning) · doctor (self-check) · workflows (injection)
│  │                            postprocess · stl analysis · errors (error codes)
│  │                            report (terminal output) · util · paths
│  └─ public/                 ← console front end + icon.ico
├─ blender/
│  └─ postprocess.py          ← headless Blender post-processing script
├─ config/
│  ├─ default.json            ← default configuration
│  └─ config.json             ← local configuration (generated on first deployment)
├─ docs/                      ← (Chinese)
│  ├─ 视频知识总结.md          ← video knowledge summary
│  ├─ 部署指南.md              ← deployment guide
│  ├─ 参数与排错.md            ← parameters and troubleshooting
│  ├─ 多模态输入.md           ← v2.0: three inputs, image analysis, vision model
│  ├─ 优化记录-v1.2.0.md
│  └─ 迭代记录-v1.3.0.md      ← 25 iteration records of v1.3.0
├─ runtime/
│  └─ node.exe                ← bundled Node.js, nothing else to install
├─ scripts/
│  ├─ build-launcher.ps1      ← compiles AI3D-Print-Flow.exe
│  ├─ deploy.ps1
│  ├─ create-shortcut.ps1
│  ├─ make-icon.ps1
│  ├─ package.ps1
│  ├─ verify-package.ps1
│  ├─ test-all.mjs            ← runs all 12 groups below at once
│  ├─ test-config.mjs
│  ├─ test-jobs.mjs
│  ├─ test-download.mjs
│  ├─ test-util.mjs
│  ├─ test-stl.mjs
│  ├─ test-report.mjs
│  ├─ test-errors.mjs
│  ├─ test-install.mjs        ← detecting and keeping incomplete ComfyUI folders
│  ├─ test-api.mjs
│  ├─ test-image-flow.mjs     ← preview after choosing an image, disabled button state, workflow-ready hint
│  ├─ test-multimodal.mjs     ← file headers, prompt rules, candidate pool, VLM degradation
│  └─ smoke-test.mjs
├─ vendor/
│  ├─ pixelartistry/          ← official MIT installer + 4 workflows
│  └─ comfy/                  ← official Qwen / TRELLIS.2 templates
├─ workflows/                 ← archived workflows generated by the console
├─ workspace/
│  ├─ input/                  ← uploaded images (source of the candidate pool)
│  ├─ glb/                    ← imported GLBs
│  ├─ stl/                    ← exported STLs
│  ├─ reports/                ← Blender report JSON
│  └─ text/                   ← original .txt / .md prompts imported
└─ logs/
   ├─ server.log              ← service exceptions, slow requests, install task errors
   └─ other task logs (if any)
```

---

## 5. Complete workflow

### 5.1 First deployment

After opening the console, choose a deployment mode first:

- **One-click deployment (default, recommended)**: chains the whole flow automatically; good for first use.
- **Manual step by step**: control each installer 01–05 yourself; good for custom paths or troubleshooting installs.

One-click deployment steps:

1. Make sure the install drive in "Settings" points to a folder with enough space (default `D:\AI3D`).
2. Tick "Also download the Qwen model (about 25 GB)" if you need local text-to-image; leave it unticked if you only use TRELLIS.2.
3. Keep "Automatically reuse local models with the same name" ticked (default). It only reuses weights whose file name and size match, hard-linking on the same drive without re-downloading.
4. Click "Start one-click deployment" and wait for the progress bar to finish. The stages are:
   - ComfyUI Easy Install (download ZIP, unzip, run the installer automatically);
   - PyTorch 2.8.0 + CUDA 12.8 (skipped if already ready);
   - TRELLIS.2 + Pixal3D nodes;
   - PixelArtistry watertight nodes and base models (missing models fetched automatically);
   - 4 PixelArtistry workflows;
   - Qwen model (only if ticked).
5. If it fails or is cancelled midway, follow the hints in the log and click the same button again to resume; completed steps are skipped.
6. When it finishes, the "post-deployment self-check" runs automatically: deal with red blocking items first, then click "Start ComfyUI".

Manual mode: follow 01–05 under "Environment deployment" on the page; steps are in [docs/部署指南.md](docs/部署指南.md) (Chinese).

> One-click deployment checks whether ComfyUI is running; if ComfyUI is open before installing Torch/nodes, it asks you to close it first.
>
> When an incomplete install folder is detected, it's first renamed to `ComfyUI-Easy-Install.incomplete-<time>` rather than deleted, making it easy to restore from quarantine or investigate. The new version checks both `ComfyUI\main.py` and `python_embeded\python.exe`, so half-finished folders "missing python.exe" are no longer missed.

### 5.2 Generating images

1. In "Qwen Image 2.1 文生图" (text-to-image), fill in the subject description and style prompt.
2. Choose 1K / 1.5K / 2K.
3. Click "生成提示词并写入工作流" (Generate prompt and write to workflow).
4. Click "打开 ComfyUI" (Open ComfyUI) → **Workflows → PixelArtistry** on the left → open the newly generated `AI3D_Qwen_*.json`.
5. Click Run. Images are saved by default to `ComfyUI/output/AI3D/Qwen_*`.
6. Choose an image with a complete subject, clean background and clear details. You can also use your own image.

### 5.3 Image to watertight mesh

1. Drag the image into the "Image → watertight 3D mesh" area.
2. Choose the 1K / 1.5K / 2K preset.
3. Click "注入图片并生成水密工作流" (Inject image and generate watertight workflow).
4. In ComfyUI, open `AI3D_*.json` under **Workflows → PixelArtistry**.
5. Make sure the purple **Blender path** node is `...\blender.exe`, without leading/trailing double quotes.
6. Click Run. About 10–12 minutes per image; 2K may take longer.
7. Check the front, back and bottom in the 3D preview; if there are holes, rerun with another seed.

### 5.4 Blender post-processing

1. Click "导入 ComfyUI 最新 GLB" (Import latest ComfyUI GLB), or drag a GLB into the page.
2. Set the target height (default 80 mm), repair mode and decimation ratio.
3. Click "运行 Blender 后处理" (Run Blender post-processing).
4. Look at the result card: watertight, size, triangles, volume, boundary edges, non-manifold edges.
5. Download the STL or open `workspace/stl`.

### 5.5 CHITUBOX

1. Start CHITUBOX and import the STL.
2. If the model is still tiny, change the scale from `100` to `10000`; this console usually scales to 80 mm already, so no change is needed.
3. Raise it 2–3 mm so the bottom doesn't stick straight to the platform.
4. Add Light supports, type Cross/Branch; base height 2.0 mm.
5. Turn off "platform contact shape" to avoid extra geometry.
6. Slice, check islands on each layer, send to the printer.
7. After printing: wash, remove supports, UV cure.

---

## 6. Command line

Everyday commands can use the launcher directly (recommended), run in the package root:

```bat
AI3D-Print-Flow.exe check
AI3D-Print-Flow.exe start --deploy
AI3D-Print-Flow.exe deploy --qwen
AI3D-Print-Flow.exe postprocess --input "D:\AI3D\dragon.glb" --height 80 --repair auto
AI3D-Print-Flow.exe workflow pixel --image "D:\AI3D\dragon.png" --preset 1.5k
AI3D-Print-Flow.exe workflow qwen --prompt "an eastern dragon coiled on a round base" --preset 2k
AI3D-Print-Flow.exe config
AI3D-Print-Flow.exe paths
```

With no arguments the launcher is equivalent to `start`; server parameters such as `--deploy` / `--no-open` / `--port` also get `start` added automatically. For troubleshooting you can still call the bundled Node directly with the same effect:

```bat
runtime\node.exe app\cli.mjs check
runtime\node.exe app\cli.mjs start --deploy
runtime\node.exe app\cli.mjs deploy --qwen
runtime\node.exe app\cli.mjs postprocess --input "D:\AI3D\dragon.glb" --height 80 --repair auto
runtime\node.exe app\cli.mjs workflow pixel --image "D:\AI3D\dragon.png" --preset 1.5k
runtime\node.exe app\cli.mjs workflow qwen --prompt "an eastern dragon coiled on a round base" --preset 2k
runtime\node.exe app\cli.mjs config
runtime\node.exe app\cli.mjs paths
```

If Node 20+ is installed on the system, you can replace `runtime\node.exe` with `node`.

Local regression tests (no large model downloads, no changes to your real local configuration):

```bat
runtime\node.exe scripts\test-all.mjs
```

Run a single group:

```bat
runtime\node.exe scripts\test-config.mjs    configuration whitelist, error paths and atomic writes
runtime\node.exe scripts\test-jobs.mjs      task queue, cancellation and resume state
runtime\node.exe scripts\test-download.mjs  resume, retries and 416
runtime\node.exe scripts\test-util.mjs      utility functions and file name sanitising
runtime\node.exe scripts\test-stl.mjs       STL format detection and unit hints
runtime\node.exe scripts\test-report.mjs    CLI log output de-duplication
runtime\node.exe scripts\test-errors.mjs    error code contract (4xx / 5xx split)
runtime\node.exe scripts\test-install.mjs   detecting and keeping incomplete ComfyUI folders
runtime\node.exe scripts\test-api.mjs       HTTP endpoints and error codes
runtime\node.exe scripts\test-image-flow.mjs preview after choosing an image, disabled button state and workflow hint
runtime\node.exe scripts\test-multimodal.mjs file headers, prompt rules, candidate pool and VLM degradation
runtime\node.exe scripts\smoke-test.mjs     security headers, upload, Range, static caching
```

`test-api` and `smoke-test` start a separate server in a temporary folder with its configuration pointing to an empty install folder, so they never read or write your local `D:\AI3D`.

---

## 7. Configuration

Configuration file: `config/config.json`. Delete it to restore defaults. Saving first writes a temporary file and replaces atomically, keeping `config.json.bak`; if the JSON is corrupt, it's renamed to `config.json.corrupt-<time>` automatically instead of silently overwriting your install path.

| Key | Default | Description |
|---|---|---|
| `installRoot` | empty (auto-picks `D:\AI3D` or `C:\AI3D`) | ComfyUI install root |
| `comfyuiRoot` | `<installRoot>\ComfyUI-Easy-Install` | Folder containing `ComfyUI\main.py` and `python_embeded` |
| `blenderPath` | empty (auto-detected) | Full path to `blender.exe`, without quotes |
| `chituboxPath` | `C:\Program Files\CHITUBOX\CHITUBOX.exe` | CHITUBOX executable |
| `workspaceDir` | empty (in-package `workspace`) | Custom working folder |
| `preset` | `1.5k` | Default VRAM tier |
| `targetHeightMm` | `80` | Target maximum height for Blender post-processing |
| `repairMode` | `auto` | `auto` / `fill` / `voxel` / `none` |
| `decimateRatio` | `0` | 0–1; 0 means no decimation |
| `port` | `17860` | Console port; +1 automatically if taken |
| `comfyUrl` | `http://127.0.0.1:8188` | ComfyUI address |
| `vlmUrl` | `http://127.0.0.1:11434/v1` | OpenAI-compatible address of the optional vision model; empty = off |
| `vlmModel` | empty | Vision model name; empty picks a VL model from `/models` automatically; an explicit name doesn't have to be in the list |
| `vlmApiKey` | empty | Optional Bearer key; write-only, the page only shows `vlmHasKey` |

Settings can also be changed directly under "设置" (Settings) at the top right of the page.

---

## 8. VRAM tiers

| Preset | Resolution | WTiVo proxy points | VRAM | Notes |
|---|---|---|---|---|
| 1K | 1024 | 8,000,000 | 6–8 GB | Low VRAM; least detail |
| 1.5K | 1536 | 12,000,000 | 8–16 GB | Recommended by the video author; balance of speed/detail |
| 2K | 2048 | 25,000,000 | 16 GB+, RAM 32 GB+ | Bypasses Quad Reconstruct; mesh up to 43 million faces |

2K isn't just 1.5K scaled up. The official repository states clearly: at 2K, Quad Reconstruct's 2048 output inflates the WTiVo mesh to about 85 million faces (about 17 GB of RAM), and LODTailor can't decimate it without breaking the mesh, so the 2K workflow bypasses that node and uses 25M proxy points directly to get a watertight mesh of about 43 million faces.

---

## 9. FAQ (read these first)

1. **The console opens, but ComfyUI is always "not found"**: make sure `comfyuiRoot` points to `...\ComfyUI-Easy-Install` and that folder has both `ComfyUI\main.py` and `python_embeded\python.exe`. Missing either counts as incomplete; click "post-deployment self-check" to see exactly which file is missing.
2. **WTiVo reports back-end/CUDA errors**: Python, PyTorch and CUDA must be 3.12 / 2.8.0 / 12.8. Switch with Easy Install's Torch 2.8 script, not your system Python.
3. **The STL is tiny in CHITUBOX**: 1 Blender unit has no millimetre meaning. In the video the scale in CHITUBOX was changed from `100` to `10000`; this console scales to 80 mm automatically, so if it's still small, check the size in the post-processing report first.
4. **Clicking "重新检查" (Re-check) says `Failed to fetch`**: the browser can't reach the local service; the check logic usually isn't broken. First make sure the launcher window is still open; if it was closed, double-click `AI3D-Print-Flow.exe` or the desktop shortcut and refresh the page. "复制诊断信息" (Copy diagnostics) in the connection banner packs the version, paths, recent tasks and log tail; when the clipboard isn't available it downloads a diagnostics file automatically. If it still fails, look at `logs/server.log` and the browser console (F12).
5. **One-click deployment fails/hangs**: expand the one-click deployment log, or click "打开服务日志" (Open service log). When it ends, the "post-deployment self-check" runs automatically; the red items tell you the next step. Common causes: network interruption, insufficient disk, ComfyUI not closed, the installer needing UAC, antivirus quarantining `python.exe`. After fixing, click "继续部署（断点续跑）" (Continue deployment, resume) again; completed stages are skipped automatically.
6. **The page says "a task is in progress" (error code `E_BUSY`)**: a task of the same kind is already running. Wait for it to finish, or click "Cancel" in the task bar first and retry. Install tasks are mutually exclusive (installer / Torch / TRELLIS.2 / watertight nodes share one lock), so two installers never change the same ComfyUI at once.
7. **"File content doesn't match the extension"**: uploads check file headers (PNG / JPEG / WebP / GLB), stopping other files with renamed extensions. Retry with the originally exported image or GLB.
8. **I already have Ollama / Hugging Face / Stable Diffusion models; can I reuse them directly?**: Not for this workflow. Ollama's GGUF, HF chat models and SD checkpoints are not the same architecture as the Qwen-Image 2.1 diffusion model or TRELLIS.2's 3D weights. The new version only hard-links for reuse when **file name and size match exactly**; the self-check's "local model reuse check" lists your local models and explains why. The ~25 GB Qwen model and TRELLIS.2 base weights still need to be downloaded/installed separately.
9. **The installer says `ComfyUI-Easy-Install folder already exists` and exits**: the old version treated a half-finished folder "with only `main.py`, missing `python_embeded\python.exe`" as a complete install. v1.4.0 first renames it to `.incomplete-<time>` and then runs the official installer. If renaming also fails, close ComfyUI / `python.exe` and Explorer windows, and check the Huorong / Windows Defender quarantine; add `D:\AI3D` to the whitelist and retry. After upgrading, restart the local service once (double-click `AI3D-Print-Flow.exe`) and confirm the version at the bottom of the page is `2.0.2`.
10. **What suitability score is good enough to continue?**: `ok` (usually 80+) can go straight through; `warn` can continue, but read the fixes in the findings first; `risk` (below 60, or a short side under 256 px) — consider another image. The score only covers facts that can be determined; overhanging structures and over-thin features still need a human look.
11. **Do I have to install a vision model?**: No. It only "writes prompts from images"; without it, image analysis, the candidate pool and workflow generation all work as usual. To enable it, install Ollama and run `ollama pull qwen2.5vl:7b`, enter `http://127.0.0.1:11434/v1` in Settings, and click "检测连接" (Test connection). An empty address means off.
12. **After importing a `.txt`, the prompt is split into two parts?**: That's by design: the first line is the subject, the remaining lines are style and details. If the original is one paragraph, split it into "one subject sentence + one style sentence" before importing for more stable results.

More questions are answered in [docs/参数与排错.md](docs/参数与排错.md) (Chinese).

---

## 10. Known gaps and uncertain information

- **The full installation chain hasn't been run to completion on a target machine**: verified locally are the console, download resume, security policies, task states, the error code contract, and the **whole headless Blender post-processing chain** (run with a synthetic cube GLB: import → weld → watertightness check → scale to 80 mm → export STL → analyse, giving 12 triangles / 512 cm³ / watertight). Real downloads and installs of ComfyUI / Torch 2.8 / TRELLIS.2 / PixelArtistry still need verifying on the target network and disk.
- **The vision model is only verified with Ollama + qwen2.5vl:7b**: the return structure and degradation path were tested; LM Studio, remote OpenAI-compatible endpoints and other VL models haven't been verified one by one. 7B-class models misread layouts, text and small props, so treat results as editable drafts.
- **Image suitability is a heuristic score**: resolution, aspect ratio, compression, subject coverage, sharpness and contrast can be quantified; "can this shape be printed" can't. Overhangs, thin walls and closed cavities still need manual checking.
- **`AI3D-Print-Flow.exe` is a lightweight launcher, not a single-file app**: it depends on .NET Framework 4.x, `runtime\node.exe` in the same folder, and `app\`. Move the package as a whole; copying only the exe won't run. If SmartScreen blocks the first run, click "More info → Run anyway"; if antivirus quarantines it, check the quarantine and whitelist the package folder.
- **Real TRELLIS.2 output hasn't been run yet**: the post-processing chain was verified with synthetic geometry; behaviour with real GLBs of hundreds of thousands of faces, textures and many loose pieces still needs on-site confirmation.
- **The ~25 GB Qwen model hasn't actually been fully downloaded**: the downloader passed local tests for stream drops, resume and 416, but large-file behaviour on real networks needs on-site confirmation.
- The video doesn't give the full original prompt, only the formula "compact single subject + integrated base + printable details"; the package's built-in default prompts are combined from that formula.
- The video transcript says Qwen 2K generation takes "473 seconds"; given real RTX 5080 performance this is probably a slip/transcription error for "47.3 seconds", and the documentation marks it as uncertain.
- The video doesn't give printer model, resin, exposure time, layer height or other parameters; the CHITUBOX part can only give generic starting points.
- The multi-view workflow mentioned in the video isn't among the 4 workflows in the official PixelArtistry repository, so the package doesn't include it; the single-view main flow is unaffected.
- The video transcript was made automatically with local whisper.cpp, and proper nouns have errors (e.g. "Q关Image", "Trailers 2", "Gitubox"); the documentation corrects them to the official names.
- **The workspace isn't cleaned automatically**: STLs and reports keep accumulating (`workspace/stl`, `workspace/reports`). "Recent outputs" only lists the latest 10; long-term archiving is up to you.

Full timestamps, parameters and caveats are in [docs/视频知识总结.md](docs/视频知识总结.md) (Chinese).

---

## 11. License and acknowledgements

- This package's console, scripts and documentation: AGPL-3.0, see [LICENSE](LICENSE).
- PixelArtistry installer and workflows: MIT, see `vendor/pixelartistry/LICENSE`.
- ComfyUI official workflow templates: MIT.
- Node.js: MIT.
- ComfyUI, TRELLIS.2, Pixal3D, WTiVo, Quad Reconstruct, LODTailor, Fast Merge, Blender, CHITUBOX and others are distributed under their own licences; this package includes no model weights. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

Thanks to video author **设计门外憨** for reposting and explaining, and to upstream authors including **PixelArtistry / Philipp Sieben**, **Mostafa Awad (WTiVo)**, **visualbruno (ComfyUI-Trellis2)**, **Comfy Org**, **Tencent ARC** and **Microsoft**.
