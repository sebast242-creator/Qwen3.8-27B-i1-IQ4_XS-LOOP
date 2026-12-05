---
license: apache-2.0
base_model: Qwen/Qwen3.8-27B
pipeline_tag: text-generation
tags:
  - "qwen3.8-27b"
  - "looped-qwen"
  - "recurrent-depth"
  - "ninfer"
  - "iq4-xs"
  - "windows"
  - "cuda"
  - "local-inference"
  - "rtx-5070-ti"
  - "shaetherlm"
---

# Qwen3.8-27B-i1-IQ4_XS-LOOP

**Qwen3.8-27B IQ4_XS for local text inference on Windows.** The model was converted from jrell's GGUF to NInfer format and tested in ShaetherLm with the separate Looped Qwen adapter.

[ShaetherLm for Windows](https://github.com/sebast242-creator/ShaetherLm) · **[Download the Windows kit (recommended)](https://github.com/sebast242-creator/ShaetherLm/releases/download/v1.4/ShaetherLm_Qwen_Loop_Kit_v1.1.zip)** · [SHA-256 checksum](https://github.com/sebast242-creator/ShaetherLm/releases/download/v1.4/ShaetherLm_Qwen_Loop_Kit_v1.1.zip.sha256)

## Install with the Windows kit

1. Extract the ZIP and run **`INSTALL.cmd`**. Choose a writable folder on your SSD with about **18 GB free**. The kit downloads and verifies NInfer, the model and the Looped Qwen adapter.
2. Run **`START.cmd`**. In ShaetherLm, open **Settings → Connection → Compatible API** and use `http://127.0.0.1:8092/v1` with model ID `Qwen3.8-27B-i1-IQ4_XS-LOOP`.

## Manual downloads

| File | Source |
| --- | --- |
| `Qwen3.8-27B-i1-IQ4_XS-LOOP.ninfer` | [Download the model](https://huggingface.co/sebast242/Qwen3.8-27B-i1-IQ4_XS-LOOP/blob/main/Qwen3.8-27B-i1-IQ4_XS-LOOP.ninfer) · **13.4 GB** |
| `Looped-Qwen3.8-27B-v3.1.2-adapter-ninfer-v3.ninfer` | [Download the adapter](https://huggingface.co/sebast242/Qwen3.8-27B-i1-IQ4_XS-LOOP/blob/main/Looped-Qwen3.8-27B-v3.1.2-adapter-ninfer-v3.ninfer) · **252 MB** · [WaveCut's published adapter, documented by NInfer](https://github.com/iamwavecut/ninfer-all/blob/a7de00e2e42ee7bb1fb044f612679182cbb625d2/docs/looped-qwen.md#the-published-adapter) |
| NInfer for Windows | [NInfer Windows x64 CUDA 13.4](https://github.com/iamwavecut/ninfer-all/releases/download/2026-12-05.2/ninfer-windows-x64-cuda13.4-sm75-80-86-89-120a-3dc64a751a99.7z.001). |

## Manual setup

1. Extract NInfer to the kit's `engine` folder. Keep `ninfer-serve.exe` and the accompanying files together.
2. Place the two `.ninfer` files in the kit's `models` folder.
3. Run **`START.cmd`** and connect through **Compatible API** as described above.

| Tested profile | Value |
| --- | --- |
| GPU | NVIDIA RTX 5070 Ti, 16 GB VRAM |
| Context | 80K (81,920 tokens) |
| Maximum response budget | 14K (14,336 tokens) |
| Loop passes | 3 |
| Reasoning | XHigh |
| Observed average generation speed | 30+ tok/s |

The 80K profile leaves limited VRAM for other GPU workloads. Stop other local engines before starting it on a 16 GB card. The 14K response budget includes reasoning.

### NInfer console in action

![NInfer console showing Qwen Loop decoding at 31.7 tokens per second](./Qwen3.8-27B-i1-IQ4_XS-LOOP.png)

In this run, NInfer processed a **37,461-token prompt** and generated **2,755 tokens** at **31.7 tok/s** during decoding. Time to first token was **1 min 3.6 s**, and the full request took **2 min 30.8 s**.

### Standalone launcher

`START.cmd` starts NInfer at `http://127.0.0.1:8092/v1`. Connect through **Compatible API** and use `Qwen3.8-27B-i1-IQ4_XS-LOOP` as the model ID. Press **Ctrl+C** in the server console to stop NInfer.

## Installation en français

Téléchargez le [kit Qwen Loop v1.1](https://github.com/sebast242-creator/ShaetherLm/releases/download/v1.4/ShaetherLm_Qwen_Loop_Kit_v1.1.zip) et son [empreinte SHA-256](https://github.com/sebast242-creator/ShaetherLm/releases/download/v1.4/ShaetherLm_Qwen_Loop_Kit_v1.1.zip.sha256). Décompressez l’archive dans un dossier de votre SSD et lancez **`INSTALL.cmd`**, puis **`START.cmd`**.

Dans **Settings → Connection → Compatible API**, indiquez `http://127.0.0.1:8092/v1` et le modèle `Qwen3.8-27B-i1-IQ4_XS-LOOP`. Pour arrêter NInfer, faites **Ctrl+C** dans sa console.

## Credits and licenses

- **Qwen3.8-27B** is the base model and is published under **Apache 2.0**. [Qwen license](https://huggingface.co/Qwen/Qwen3.8-27B/blob/main/LICENSE)
- **Unsloth** published the upstream BF16 GGUF under **Apache 2.0**. [Unsloth source](https://huggingface.co/unsloth/Qwen3.8-27B-GGUF)
- **jrell** produced the hybrid GGUF quantization used here. That GGUF embeds `general.license = apache-2.0`. Its Hugging Face model card leaves the license field blank. The source GGUF SHA-256 is `4dff967bae0798f04cbd250ddef212e6c131fdc50c8113cf63fe74f145c94cea`. [Exact source artifact](https://huggingface.co/jrell/Qwen3.8-27B-i1-IQ4_XS-GGUF-Smaller/blob/bcb1edfb517aa9ae2443bf22961862a3b7a4a5a6/Qwen3.8-27B-i1-IQ4_XS-GGUF-Smaller.gguf)
- **Sébast242 / ShaetherLm** converted jrell's GGUF to the `Qwen3.8-27B-i1-IQ4_XS-LOOP.ninfer` file distributed here and tested it with the separately distributed Looped Qwen adapter.
- **Jason Titus** published the Looped Qwen adapter under **MIT**. **WaveCut** converted the adapter to NInfer format. [Original adapter](https://huggingface.co/sliderforthewin/Looped-Qwen3.8-27B) · [NInfer adapter documentation](https://github.com/iamwavecut/ninfer-all/blob/a7de00e2e42ee7bb1fb044f612679182cbb625d2/docs/looped-qwen.md)
- **NInfer** is published under **Apache 2.0**. Its Windows archive carries notices for the bundled dependencies. [NInfer license](https://github.com/iamwavecut/ninfer-all/blob/a7de00e2e42ee7bb1fb044f612679182cbb625d2/LICENSE)

[Apache 2.0 license for the model](LICENSE-Qwen-Apache-2.0.txt) · [MIT license for the separate adapter](LICENSE-Looped-Qwen-MIT.txt)
