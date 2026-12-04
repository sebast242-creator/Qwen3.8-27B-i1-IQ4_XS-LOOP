# Qwen3.8-27B-i1-IQ4_XS-LOOP

**Local Qwen3.8-27B on Windows with NInfer and the Looped Qwen adapter.** This text-only NInfer conversion uses jrell's hybrid GGUF. ShaetherLm can start and stop the server, set the context window and choose how many loop passes the model runs.

**[Get ShaetherLm for Windows](https://github.com/sebast242-creator/ShaetherLm/releases/latest)** · **[Download the model and adapter](https://huggingface.co/sebast242/Qwen3.8-27B-i1-IQ4_XS-LOOP/tree/main)** · [Instructions en français](#installation-en-français)

![Qwen Loop running on Windows](https://huggingface.co/sebast242/Qwen3.8-27B-i1-IQ4_XS-LOOP/resolve/main/Qwen3.8-27B-i1-IQ4_XS-LOOP.png)

## Install with the Windows kit

1. In the ShaetherLm release assets, download **ShaetherLm_Qwen_Loop_Kit_v1.1.zip** and its SHA-256 file. [Download the Windows kit](https://github.com/sebast242-creator/ShaetherLm/releases/download/v1.4/ShaetherLm_Qwen_Loop_Kit_v1.1.zip) · [SHA-256](https://github.com/sebast242-creator/ShaetherLm/releases/download/v1.4/ShaetherLm_Qwen_Loop_Kit_v1.1.zip.sha256) · [All release assets](https://github.com/sebast242-creator/ShaetherLm/releases/latest#assets)
2. Extract the ZIP and run **INSTALL.cmd**. Choose a writable folder on your SSD with about **18 GB free**. The kit downloads NInfer, the model and the separate adapter, then checks their SHA-256 hashes.
3. In **Settings → Connection → Qwen Loop**, choose the installed server folder. Click **Start Qwen Loop**, wait for **Ready**, then click **Save & Apply**.

Use the same destination if a download is interrupted. **VERIFY.cmd** checks an existing installation. This kit targets Windows x64, with a compatible NVIDIA driver and the Microsoft Visual C++ x64 runtime. [NInfer Windows requirements](https://github.com/iamwavecut/ninfer-all/releases/tag/2026-11-30.3#requirements-and-package-contents)

## Manual downloads

| File | Source |
| --- | --- |
| `Qwen3.8-27B-i1-IQ4_XS-LOOP.ninfer` | **13.4 GB.** [Model on Hugging Face](https://huggingface.co/sebast242/Qwen3.8-27B-i1-IQ4_XS-LOOP/blob/main/Qwen3.8-27B-i1-IQ4_XS-LOOP.ninfer) |
| `Looped-Qwen3.8-27B-v3.1.2-adapter-ninfer-v3.ninfer` | **252 MB.** [Adapter on Hugging Face](https://huggingface.co/sebast242/Qwen3.8-27B-i1-IQ4_XS-LOOP/blob/main/Looped-Qwen3.8-27B-v3.1.2-adapter-ninfer-v3.ninfer) |
| NInfer for Windows | [NInfer 2026-11-30.3](https://github.com/iamwavecut/ninfer-all/releases/tag/2026-11-30.3). Choose the Windows x64 CUDA 13.4 archive ending in `a7de00e2e42e.7z.001`. |

### Manual setup

1. Extract NInfer to a writable folder on your SSD. Keep `ninfer-serve.exe` and the accompanying files together.
2. Place both `.ninfer` files in a `models` subfolder. If they have been saved elsewhere, select each file in ShaetherLm.
3. In **Settings → Connection → Qwen Loop**, select the server folder and check the paths for **Model** and **Loop adapter**. Click **Start Qwen Loop** and wait for **Ready**, then use **Save & Apply**.
4. To change the context or passes after the server starts, click **Stop** and start it again with the new settings. The console displays the server's status and throughput.

## Reference setup

| Tested profile | Value |
| --- | --- |
| GPU | NVIDIA RTX 5070 Ti, 16 GB VRAM |
| Context | 80K (81,920 tokens) |
| Maximum response budget | 14K (14,336 tokens) |
| Loop passes | 3 |
| Reasoning | XHigh |
| Observed average generation speed | 30+ tok/s |

The speed is an observation from the reference PC. On a cold start, NInfer first processes the prompt and any restored chat history. The 80K profile leaves limited VRAM for other GPU workloads, and the 14K response budget includes reasoning. The reference inference tests used NInfer **2026-11-30.2**. The kit downloads **2026-11-30.3**, which was verified through download, extraction and server version check.

### Standalone launcher

If you use `Start Qwen Loop.bat`, place it next to `ninfer-serve.exe` and keep both model files in `models`. The launcher starts NInfer at `http://127.0.0.1:8092/v1`. Connect through **Compatible API** and use `Qwen3.8-27B-i1-IQ4_XS-LOOP` as the model ID. Stop the standalone server with **Ctrl+C** before starting Qwen Loop from ShaetherLm.

## Installation en français

Décompressez le **kit Windows v1.1**, lancez **INSTALL.cmd** et choisissez un dossier sur votre SSD. Le kit télécharge le moteur, le modèle et l’adaptateur. Pour une installation manuelle, décompressez NInfer et placez les deux fichiers `.ninfer` dans le sous-dossier `models`. [Télécharger le kit Windows](https://github.com/sebast242-creator/ShaetherLm/releases/download/v1.4/ShaetherLm_Qwen_Loop_Kit_v1.1.zip) · [SHA-256](https://github.com/sebast242-creator/ShaetherLm/releases/download/v1.4/ShaetherLm_Qwen_Loop_Kit_v1.1.zip.sha256) · [Tous les fichiers de la dernière version](https://github.com/sebast242-creator/ShaetherLm/releases/latest#assets)

Dans **Settings → Connection → Qwen Loop**, sélectionnez le dossier du serveur. Cliquez sur **Start Qwen Loop**, attendez **Ready**, puis cliquez sur **Save & Apply**. Pour modifier le contexte ou le nombre de passes, arrêtez le serveur avec **Stop**, changez les valeurs, puis relancez-le. Le profil de référence est **80K · 14K · 3 passes · XHigh**.

## Credits and licenses

- **Qwen3.8-27B** is the base model and is published under **Apache 2.0**. [Qwen license](https://huggingface.co/Qwen/Qwen3.8-27B/blob/main/LICENSE)
- **Unsloth** published the upstream BF16 GGUF under **Apache 2.0**. [Unsloth source](https://huggingface.co/unsloth/Qwen3.8-27B-GGUF)
- **jrell** produced the hybrid GGUF quantization used here. The GGUF header carries `general.license = apache-2.0`. The source model card leaves the license field blank. **Sébast242 / ShaetherLm** converted the GGUF to NInfer format. [Source GGUF](https://huggingface.co/jrell/Qwen3.8-27B-i1-IQ4_XS-GGUF-Smaller) · [Qwen license included with the conversion](https://huggingface.co/sebast242/Qwen3.8-27B-i1-IQ4_XS-LOOP/blob/main/LICENSE-Qwen-Apache-2.0.txt)
- **Jason Titus** published the Looped Qwen adapter under **MIT**. **WaveCut** converted the adapter to NInfer format. [Original adapter](https://huggingface.co/sliderforthewin/Looped-Qwen3.8-27B) · [NInfer adapter documentation](https://github.com/iamwavecut/ninfer-all/blob/a7de00e2e42ee7bb1fb044f612679182cbb625d2/docs/looped-qwen.md)
- **NInfer** is published under **Apache 2.0**. Its Windows archive carries notices for the bundled dependencies. [NInfer license](https://github.com/iamwavecut/ninfer-all/blob/a7de00e2e42ee7bb1fb044f612679182cbb625d2/LICENSE)

