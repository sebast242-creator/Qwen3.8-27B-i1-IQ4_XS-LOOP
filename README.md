# Qwen3.8-27B-i1-IQ4_XS-LOOP

**Qwen3.8-27B IQ4_XS for local text inference on Windows.** The model was converted from jrell's GGUF to NInfer format and tested in ShaetherLm with the separate Looped Qwen adapter. [ShaetherLm for Windows](https://github.com/sebast242-creator/ShaetherLm)

## Download

| File | Source |
| --- | --- |
| `Qwen3.8-27B-i1-IQ4_XS-LOOP.ninfer` | Model download for this project. Allow about **13.4 GB** for this file. |
| `Looped-Qwen3.8-27B-v3.1.2-adapter-ninfer-v3.ninfer` | [WaveCut's published adapter, documented by NInfer](https://github.com/iamwavecut/ninfer-all/blob/2026-11-30.2/docs/looped-qwen.md#the-published-adapter) |
| NInfer for Windows | [NInfer 2026-11-30.2](https://github.com/iamwavecut/ninfer-all/releases/tag/2026-11-30.2). The tested archive is `ninfer-windows-x64-cuda13.4-sm75-80-86-89-120a-f6d24af630e0.7z.001`. |

## Install

1. Extract NInfer to a writable folder on your SSD. Keep `ninfer-serve.exe` and the accompanying files together.
2. Place both `.ninfer` files in a `models` subfolder. If they have been saved elsewhere, select each file in ShaetherLm.
3. In **Settings → Connection → Qwen Loop**, select the server folder and check the paths for **Model** and **Loop adapter**. Click **Start Qwen Loop** and wait for **Ready**, then use **Save & Apply**.
4. To change the context or passes after the server starts, click **Stop** and start it again with the new settings. The console displays the server's status and throughput.

| Tested profile | Value |
| --- | --- |
| GPU | NVIDIA RTX 5070 Ti, 16 GB VRAM |
| Context | 80K (81,920 tokens) |
| Maximum response budget | 14K (14,336 tokens) |
| Loop passes | 3 |
| Reasoning | XHigh |
| Observed average generation speed | 30+ tok/s |

The 80K profile leaves limited VRAM for other GPU workloads. Stop other local engines before starting it on a 16 GB card. The 14K response budget includes reasoning.

### Standalone launcher

If you use `Start Qwen Loop.bat`, place it next to `ninfer-serve.exe` and keep both model files in `models`. The launcher starts NInfer at `http://127.0.0.1:8092/v1`. Connect through **Compatible API** and use `Qwen3.8-27B-i1-IQ4_XS-LOOP` as the model ID. Stop the standalone server with **Ctrl+C** before starting Qwen Loop from ShaetherLm.

## Installation en français

1. Décompressez l’archive Windows de NInfer sur votre SSD et placez les deux fichiers `.ninfer` dans le sous-dossier `models`.
2. Dans **Settings → Connection → Qwen Loop**, sélectionnez le dossier du serveur, puis vérifiez les chemins du modèle et de l’adaptateur.
3. Cliquez sur **Start Qwen Loop** et attendez **Ready**. Cliquez sur **Save & Apply** pour conserver le profil.
4. Pour modifier le contexte ou le nombre de passes, arrêtez le serveur avec **Stop**, changez les valeurs, puis relancez-le. Le profil de référence est **80K · 14K · 3 passes · XHigh**.

## Credits and licenses

- **Qwen3.8-27B** is the base model and is published under **Apache 2.0**. [Qwen license](https://huggingface.co/Qwen/Qwen3.8-27B/blob/main/LICENSE)
- **jrell** published the source IQ4_XS GGUF used for this conversion. The currently visible GGUF repository does not show a separate license for that artifact. [Source GGUF](https://huggingface.co/jrell/Qwen3.8-27B-i1-IQ4_XS-GGUF-Smaller)
- **Jason Titus** published the Looped Qwen adapter under **MIT**. **WaveCut** converted the adapter to NInfer format. [Original adapter](https://huggingface.co/sliderforthewin/Looped-Qwen3.8-27B) · [NInfer adapter documentation](https://github.com/iamwavecut/ninfer-all/blob/2026-11-30.2/docs/looped-qwen.md)
- **NInfer** is published under **Apache 2.0**. Its Windows archive carries notices for the bundled dependencies. [NInfer license](https://github.com/iamwavecut/ninfer-all/blob/2026-11-30.2/LICENSE)
