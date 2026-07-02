---
name: project-comfyui-pigeon
description: "ComfyUI Desktop pigeon workflow setup — model paths, custom nodes, workflow JSON location"
metadata: 
  node_type: memory
  type: project
  originSessionId: 4d95f20f-b964-4929-bed4-a0a3c2e816be
---

# ComfyUI pigeon workflow (pigeon_static_local.json)

**ACTIVE ComfyUI install path (confirmed 2026-06-30):** `H:\Comfy-Desktop\ComfyUI-Installs\Leo\ComfyUI\`
- Python: `H:\Comfy-Desktop\ComfyUI-Installs\Leo\ComfyUI\.venv\Scripts\python.exe`
- custom_nodes: `H:\Comfy-Desktop\ComfyUI-Installs\Leo\ComfyUI\custom_nodes\`
- Workflows: `H:\Comfy-Desktop\ComfyUI-Installs\Leo\ComfyUI\user\default\workflows\`
- Log: `H:\Comfy-Desktop\ComfyUI-Installs\Leo\ComfyUI\user\comfyui.log`
- NOTE: There is an OLDER install at `H:\Users\FOHTWO\Documents\InternAIResearcherJunSep2026\ComfyUI\ComfyUI\ComfyUI\` — this one is NOT the active one.

**Workflow file:** `H:\Comfy-Desktop\ComfyUI-Installs\Leo\ComfyUI\user\default\workflows\pigeon_static_local.json` ✓ (already in place)

**Model locations:** Models for the workflow were downloaded to the OLD install.
- Old install path: `H:\Users\FOHTWO\Documents\InternAIResearcherJunSep2026\ComfyUI\ComfyUI\ComfyUI\models\`
- New install models/ folder is empty — bridged via `extra_model_paths.yaml` (created 2026-06-30)
- `models/unet/flux1-dev.safetensors` (old install) → visible as diffusion_models ✓
- `models/clip/clip_l.safetensors` + `t5xxl_fp16.safetensors` (old install) → visible as text_encoders ✓
- `models/controlnet/flux-depth-controlnet.safetensors` (old install) ✓
- `models/upscale_models/4x-UltraSharp.pth` (old install) ✓
- `models/vae/ae.safetensors` (old install) ✓
- `models/checkpoints/ltxv-2b-0.9.8-distilled.safetensors` (old install) ✓

**Input folder:** `H:\Comfy-Desktop\ComfyUI-Installs\Leo\ComfyUI\input\` — drop `greyscale_render.png` here.

**Custom nodes installed (in active install's custom_nodes/):**
- `comfyui-ollama` ✓ — provides OllamaGenerateV2, OllamaConnectivityV2
- `comfyui_controlnet_aux` (underscore) ✓ — provides MiDaS-DepthMapPreprocessor; loaded successfully
- `comfyui-controlnetaux.disabled` — hyphenated version DISABLED (caused POST route duplicate crash)
- `comfyui-videohelpersuite` ✓ — VHS_VideoCombine
- `ComfyUI-HX-Captioner`
- `comfyui-ollama-omni`

**OllamaGenerateV2 setup (node 15 + node 34):**
- Node 15 type is now `OllamaGenerateV2`; widgets = [system, think, keep_context, format]
- Node 34 `OllamaConnectivityV2` feeds url/model; widgets = [url, model, keep_alive, keep_alive_unit]
- Link 53 connects node 34 output → node 15 connectivity input (slot 1)
- OllamaGenerateV2 requires connectivity OR meta input — no fallback default

**OllamaConnectivityV2 widget order:** `[url, model, keep_alive, keep_alive_unit]`
**OllamaGenerateV2 widget order** (prompt excluded, linked): `[system, think, keep_context, format]`
Ollama model available: `llama3.1:8b`

**Fixed in JSON (2026-06-30):**
- MiDaS nodes 6 & 17: bg_threshold 2.0 → 0.5
- Node 15: OllamaGenerate → OllamaGenerateV2 with system prompt in widgets
- Node 34: new OllamaConnectivityV2 node added (url + model)
- Link 53: added OllamaConnectivityV2 → OllamaGenerateV2
- last_node_id: 34, last_link_id: 53

**Why:** deprecated OllamaGenerate has no system field; V2 splits connectivity into separate node.
**How to apply:** If building new Ollama workflows, always pair OllamaConnectivityV2 + OllamaGenerateV2.

---

## GreyRender2AIVideo_reset.json — first run (2026-07-02)

**Run result:** Pipeline completed successfully in ~17 min (faster than expected 36-40 min).
**Output files (H:\Comfy-Desktop\ComfyUI-Shared\output\):**
- `stage1_firstlook_00014_.png` (1.41 MB)
- `final_enhanced_00014_.png` (1.36 MB, portrait 1024×1820)
- `airplaneVideo_00007.mp4` (2.49 MB)

**Silhouette fidelity:** Biplane shape preserved exactly across all stages. ✓
**Photoreal result:** Output is still greyscale — Flux did not colorize.
**Likely cause:** ControlNet depth at str=0.78 (Stage1) is suppressing color injection.
The plane renders as bright white outlines on dark grey — looks like a depth map pass
rather than a photorealistic render. Stage2 and LTX-Video inherited this grey output.

**Next tuning steps to try:**
1. Reduce Stage1 ControlNet strength from 0.78 → 0.60–0.65 (allow more Flux painting)
2. Try increasing denoise from 0.72 → 0.78 to drive harder repainting
3. Consider removing ControlNet for Stage1 entirely and relying on prompt + latent alone
