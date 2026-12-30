# run-comfyui-minimax (video model)

## Release Notes Policy

- A new dated section is added whenever a new stable ComfyUI release is included.
- The date is updated whenever custom nodes, provisioning, or runtime behavior change.
- This pod and ComfyUI are stable, but many of its custom nodes are changing with every version.
- Some custom nodes have been adapted or created specifically for this pod and pinned to increase the stability.
- Tested on L40S, RTX 6000 Ada, RTX PRO 6000, PRO 6000 MiG 48Gb, RTX 5090, (RTX 4090).
- Minimax-H3-Image and P-H3-Image are found in "Image inference tab".

## 30122026

- Updated ComfyUI to version 0.50.0.
- [ComfyUI-MiniMaxH3-PrefixStream](https://github.com/jalberty2018/ComfyUI-MiniMaxH3-PrefixStream).
- [ComfyUI-H3-CrispVAE](https://github.com/dheeai/ComfyUI-H3-CrispVAE).
- Removed multi-shot due to compatibility problems with PrefixStream.
- Added workflows ref2va and fl2va for PrefixStream video continuation
- Updated llama-cpp to 1.2.0-dev
- Changed heretic/uncensored prompt enhancer from Qwen 3.8 to Qwen 4.0
- Updated ComfyUI-CreateVideo-FFmpeg to process long videos in PrefixStream an Director.

## 15122026

- Updated ComfyUI to version 0.49.1.

## 09122026

- Updated ComfyUI to version 0.48.0.
- Added file based ram key encryption for Uploaded and generated media.

## 01122026

- Updated ComfyUI to version 0.47.0.

## 19112026

- Updated ComfyUI to version 0.46.0.

## 14112026

- Updated ComfyUI to version 0.45.0.
- Updated custom node and workflows for llama-cpp.
- [Viggle-Remake](https://github.com/jalberty2018/ComfyUI-Viggle-Remake).

## 04112026

- Updated ComfyUI to version 0.44.0.
- Added provisioning for P-H3-Image lora for fl2va.

## 01112026

- Updated ComfyUI to version 0.43.0.
- Added HDR NVENC to ComfyUI-CreateVideo-FFmpeg.
- Replaced lightx2v with Pika-H3-Flex for ref2va.
- Added Pika-H3-Flex to fl2va.
- Replaced video vae with convrot version.
- [H3-Character-Sheet-Designer](https://github.com/ukr8b3g-cmyk/H3-Character-Sheet-Designer)

## 21102026

- Updated ComfyUI to version 0.42.1.
- Custom node ComfyUI-CreateVideo-FFmpeg update adding preview output and save video node with preview switch.

## 18102026

- Updated ComfyUI to version 0.41.2.
- Updated workflows ref2va and fl2va.
- Renamed ComfyUI-QwenImageRefPack to ComfyUI-ImageRefPack.
- Updated rgthree-comfy.

## 14102026

- Updated ComfyUI to version 0.40.0.
- [ComfyUI_Nvidia_VFX_Nodes](https://github.com/Comfy-Org/ComfyUI_Nvidia_VFX_Nodes) as shown on [ComfyUI](https://comfy.org/nvidia-vfx/)

## 11102026

- Updated ComfyUI to version 0.39.0.
- Updated omnichar previewing image when a char is uploaded.
- Updated workflows added latent upscaler.
- [ComfyUI-MiniMaxH3Mod](https://github.com/Luisacaotica/ComfyUI-MiniMaxH3Mod).
- Updated Fantastic-prompt-builder to upload/download refmods in zip format.
- Lowered container volume.

## 05102026

- Updated ComfyUI to version 0.38.0.
- Updated Fantastic Prompt Builder to automatically download SAM3 when needed for video masking.
- Updated the H3 Latent Upscaler to automatically download its model.
- Fixed a crash in Director when using "segment continuity" by switching to external Motion Context.
- Removed the PDD-Acc workflows for Ref2VA, as Hyperflow delivers better results.
- [ComfyUI-Omnichar](https://github.com/omnichar/ComfyUI-Omnichar).
- Updated QwenImageRefPack with an extra omnichar load and edit node.
- Updated Omnichar adding uploading and downloading char files, extending slots to 9 images.

## 29092026

- ComfyUI 0.37.1
- Pytorch 2.12.1 CUDA 13.0 build.
- llama-cpp b11115.
- [comfyui-obvpm-timeline](https://github.com/chanon/comfyui-obvpm-timeline)
- [Comfyui_Minimax_h3_latent_Upscaler](https://github.com/LBH-123-AI/Comfyui_Minimax_h3_latent_Upscaler)
- Solved VRAM detection on PRO 6000 MiG.
- Solved Hyperflow model detection.
- Added First Last image manager with tools and updated workflows.

## Container CUDA upgrade notice

- run-comfyui-minimax requires CUDA 13.x (due to breaking changes in "comfy-kitchen" and no support for CUDA 12.x on modern GPU's by ComfyUI).
- If you need due GPU shortage a instance change runpod container template tag to run-comfyui-minimax:21092026.

## 21092026

- ComfyUI 0.37.0
- Last tested version running on pytorch 2.10 CUDA 12.8

## 20092026

- ComfyUI 0.36.0
- Removed unused custom nodes.
- Lowered pod size by excluding unused media in custom_nodes
- Added GPU-accelerated video encoding with FFmpeg and NVENC to speed up video creation on slower vCPUs.
- Auto detect NVENC availability on host.
- Updated worklows to use nvenc video encoding.
- Forked and customized model_linker.
- Added another video VAE to reduce memory usage (does not work with pruned models).
- Updated Lora-Manager template.
- Forked and fixed VHS : video upload without audio regression.
- [ComfyUI-Hyperflow](https://github.com/Saganaki22/ComfyUI-Hyperflow)
- Added workflows Hyperflow 8 step.
- [comfyui-obvpm](https://github.com/chanon/comfyui-obvpm)

## 15092026

- ComfyUI 0.35.0
- Updated workflows.
- Tail is an optional download.
- Switched Blackwell HVRAM diffusion models to standard INT8 ConvRot for better compatibility.

## 08092026

- ComfyUI 0.34.0
- [ComfyUI-MiniMax-H3-PDD-Acc](https://github.com/Jalen-Brunson/ComfyUI-MiniMax-H3-PDD-Acc)
- Fixed Multi-shot audio crash.
- Removed custom_nodes using irriversible patching
- Security updates

## 25082026

- ComfyUI 0.33.0
- Fixed THRESHOLD typo.
- Updated configuration for RTX PRO 6000 for higher quality.
- Changed configuration diffusion model LVRAM BACKWELL for lora compatibility.
- Added local llama-cpp (cli,server) support
- Added separate RunPod templates for local Qwen-VL prompt enhancement with llama.cpp; see the deployment guide for more information.
- Added uncensored profile to_QWEN_H3_prompt modified workflows.
- Fixed crash mult-shot context pin after first shot in workflows (sol attention)
- [ComfyUI-H3-Qwen3VL-TextGen](https://github.com/ethanfel/ComfyUI-H3-Qwen3VL-TextGen)
- [MiniMax H3 Audio T8](https://github.com/T8mars/comfyui-minimax-h3-audio-T8)
- [ComfyUI_Qwen_H3_Prompt](https://github.com/chflame163/ComfyUI_Qwen_H3_Prompt)

## 13082026

- ComfyUI 0.32.0
- [ComfyUI-H3-Motion-Context](https://github.com/NikoDemon80/ComfyUI-H3-Motion-Context)

## 11082026

- ComfyUI 0.31.0
- sm_120 (Blackwell) attentions added.
- llama-cpp-python added for sm_120.
- Updated base image.
- [ComfyUI-sol-attn](https://github.com/Saganaki22/ComfyUI-sol-attn)
- [ComfyUI-H3-multishot](https://github.com/jlucasmcrell/ComfyUI-H3-Multishot)
- [ComfyUI-H3-PowerLoraStack](https://github.com/cicalooo/ComfyUI-H3-PowerLoraStack)
- [ComfyUI-MiniMaxH3-Preview](https://github.com/Brioch/ComfyUI-MiniMaxH3-Preview)

## 07082026

- ComfyUI 0.30.0
- [ComfyUI-SolAttn_triton](https://github.com/kijai/ComfyUI-SolAttn_triton)
- [ComfyUI-Fantastic-MiniMaxH3-PromptBuilder](https://github.com/Adudeguyman/ComfyUI-Fantastic-MiniMaxH3-PromptBuilder)
- [ComfyUI_MiniMaxH3_Director](https://github.com/AIMixer/ComfyUI_MiniMaxH3_Director)
- [ComfyUI-Spectrum](https://github.com/xmarre/ComfyUI-Spectrum-MiniMax-H3)
- [ComfyUI-MiniMax-H3-Turbo](https://github.com/Larryvrh/ComfyUI-MiniMax-H3-Turbo)
- [ComfyUI-MiniMaxH3-FirstBlockCache](https://github.com/duckyshell/ComfyUI-MiniMaxH3-FirstBlockCache)
- Configurations for models download depending on GPU architecture and VRAM.
- Added experimental turbo loras from different developers.
