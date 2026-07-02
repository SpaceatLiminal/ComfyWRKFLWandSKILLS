---
name: skill-comfyui-workflow
description: "ComfyUI workflow skill — MCP vs script approach, photoreal tuning defaults, known bugs, delivery checklist"
metadata: 
  node_type: memory
  type: project
  originSessionId: 000d6268-68a2-4106-b4c0-2a876261f9cd
---

# ComfyUI Workflow Generation Skill

## When to use this skill
Use when the user asks to: build a ComfyUI workflow, create a pipeline,
generate workflow JSON, add or fix nodes, wire up a ComfyUI graph, or
describes a multi-stage AI image/video pipeline even without naming ComfyUI.

## Tool priority
If comfyui-mcp is available (check with `mcp__comfyui__ping`), use it as
the primary tool for all node queries, workflow edits, and execution.
Fall back to the Python builder scripts only if MCP is unavailable.

---

## APPROACH A — With comfyui-mcp (preferred)

### Step 1: Confirm MCP is running
```
mcp__comfyui__ping
mcp__comfyui__get_system_stats
```
If ping fails: tell user to start ComfyUI Desktop first, then run:
`npx -y comfyui-mcp` in a separate terminal before re-running Claude Code.

### Step 2: Query live node schemas before touching anything
```
mcp__comfyui__get_node_info --node_type "KSampler"
mcp__comfyui__get_node_info --node_type "LTXVImgToVideo"
mcp__comfyui__get_node_info --node_type "OllamaGenerateV2"
```
Never guess widget order, slot indices, or valid value ranges.
Always read from the live API. The MCP returns ground truth.

### Step 3: Build or modify the workflow via MCP
```
mcp__comfyui__load_workflow --path "path/to/workflow.json"
mcp__comfyui__add_node --type "KSampler" --title "Stage1 Sampler"
mcp__comfyui__connect --src_node 2 --src_slot 0 --dst_node 5 --dst_slot 0
mcp__comfyui__set_input --node_id 11 --input "denoise" --value 0.72
```

### Step 4: Validate before executing
```
mcp__comfyui__validate_workflow
```
Fix all errors. Warnings about unused outputs are acceptable.

### Step 5: Execute and monitor
```
mcp__comfyui__queue_prompt
mcp__comfyui__get_execution_status
```
If execution fails:
```
mcp__comfyui__debug --last_run
```
The debug tool reads the execution log and identifies the root cause.
Do not guess at fixes before running debug.

---

## APPROACH B — Without comfyui-mcp (fallback)

### Step 1: Fetch node registry from live API
POST to `http://127.0.0.1:8188/object_info/<NodeType>` for each node in the workflow.
If ComfyUI is not running, tell the user to start it first.
Never proceed without confirmed node schemas.

### Step 2: Convert graph format → API format and POST
The ComfyUI `/prompt` endpoint requires API format, not the graph (frontend) format.
Use `scratchpad/queue_workflow.py` as the reference implementation.

**Critical: `control_after_generate` hidden widget**
ComfyUI's frontend appends a string widget ("fixed", "increment", "decrement",
"randomize", "last") after every seed-type INT in `widgets_values`. This is NOT
in the schema's input_order. During conversion, after consuming any INT widget value,
check if the next widgets_values entry is one of these control strings — if so, skip it.
This affects KSampler (seed), RandomNoise (noise_seed), and any other node with a
seed-like INT input. Failure to skip causes all subsequent widgets to map to the
wrong inputs (a 400 error from /prompt with confusing type mismatch messages).

**Other graph→API rules:**
- PrimitiveNode: inline the widget value into the connected node's input (do not
  include PrimitiveNode as its own entry in the API prompt)
- Converted widgets (have `widget` field in inputs entry): advance widget_idx even
  when linked — the value is stored in widgets_values but replaced by the link
- Dict-style widgets_values (VHS_LoadVideo, VHS_VideoCombine): map by input_name,
  skip `videopreview` key
- Optional inputs with link=null: omit from API format (ComfyUI uses defaults)
- Null widget values: omit from API format

### Step 3: Validate via /prompt response
ComfyUI's /prompt endpoint validates the API format and returns node_errors on 400.
Fix all errors before retrying. A 200 response means the workflow is queued.

---

## Photoreal tuning defaults (greyscale render → photoreal)

| Parameter | Value | Why |
|---|---|---|
| Stage1 KSampler denoise | 0.72 | Below 0.65 = stays grey. Above 0.80 = hallucination |
| Stage1 KSampler cfg | 3.5 | Flux sweet spot. Never exceed 6.0 for Flux |
| Stage1 KSampler steps | 30 | More = better detail on first pass |
| Stage1 KSampler sampler | euler | Flux works best with euler |
| Stage1 ControlNet strength | 0.78 | Holds silhouette, allows painting |
| Stage2 KSampler denoise | 0.35 | Refinement only, not a second rewrite |
| Stage2 KSampler cfg | 3.0 | Lower than Stage1 for subtlety |
| Stage2 ControlNet strength | 0.55 | Looser, lets detail emerge |
| MiDaS bg_threshold | 0.5 | Hard cap at 1.0 — never set above |
| VHS_LoadVideo skip_first_frames | 0 | |
| VHS_LoadVideo select_every_nth | 1 | |
| VHS_LoadVideo frame_load_cap | 0 | 0 = load all frames |

## Prompt language that kills photoreal output (never use)
- "hyperrealistic" → makes Flux render illustration aesthetic
- "enhance realism" → same problem
- "cinematic lighting" → triggers painterly look

## Prompt language that achieves photoreal output (always use)
- Physical material properties: "metal oxidation, paint chips, fabric weave"
- Camera characteristics: "focal length 85mm, slight motion blur, lens aberration"
- Lighting physics: "diffuse overcast, soft shadows, no hard specular edges"
- Negative: "illustration, painting, CGI render, plastic, watercolor, cartoon"

---

## Known bugs (ComfyUI 0.27.0)

### LTXVImgToVideo latent disconnected
Symptom: `attention_mask` error during video sampling.
Real cause: LTXVImgToVideo output slot 2 (latent) not connected to
LTXVScheduler slot 0. The attention_mask error is a downstream symptom.
Fix: Add link from LTXVImgToVideo slot 2 → LTXVScheduler slot 0.

### LTX VAE shape mismatch (one-off)
Symptom: `RuntimeError: expanded size (24) must match existing size (96)`
Cause: Cache corruption loads image VAE (8x spatial) instead of VideoVAE
(32x spatial) into LTXVImgToVideo.
Fix: Restart ComfyUI. Subsequent runs reload VideoVAE correctly.
Guard: Add explicit VAELoader for LTX VAE if it recurs.

### comfyui-controlnetaux (hyphenated) conflicts with comfyui_controlnet_aux
Symptom: `RuntimeError: Added route will never be executed, POST already registered`
Fix: Rename `custom_nodes/comfyui-controlnetaux` → `comfyui-controlnetaux.disabled`
Keep only the underscore version: `comfyui_controlnet_aux`

### comfyui-ollama-omni conflicts with comfyui-ollama
Same symptom and fix pattern as above.

### VHS_LoadVideo VAE tuple crash
Symptom: `TypeError: unsupported operand type(s) for /: 'int' and 'tuple'`
Fix: Do not connect the optional VAE input on VHS_LoadVideo.

### LTX model.py attention_mask positional arg (ComfyUI 0.27.0)
Symptom: `LTXBaseModel.forward() missing 1 required positional argument`
Fix: In `comfy/ldm/lightricks/model.py` lines ~917 and ~945:
  BEFORE: `def forward(self, x, timestep, context, attention_mask, frame_rate=25,`
  AFTER:  `def forward(self, x, timestep, context, attention_mask=None, frame_rate=25,`
STATUS: Already applied in current install as of 2026-07-02.

### MCP tools not available in Claude Code (first-time setup)
Symptom: `mcp__comfyui__*` tools report "No such tool available"
Cause: comfyui-mcp was run as a CLI tool but not configured as an MCP server in
Claude Code's settings. The two are independent.
Fix: Add to `C:\Users\FOHTWO\.claude\settings.json`:
```json
{
  "mcpServers": {
    "comfyui": {
      "command": "npx",
      "args": ["-y", "comfyui-mcp", "--comfyui-url", "http://127.0.0.1:8188"]
    }
  }
}
```
Then restart Claude Code. ComfyUI must already be running when Claude Code starts.
STATUS: Config added 2026-07-02. Will be active from next session onward.
STATUS: Already applied in current install as of 2026-07-02.

---

## Reset protocol
If a workflow produces bad output after tuning, run:
`scripts/reset_workflow.py --workflow my_workflow.json`
This restores all widget_values to the defaults table above and prints
a diff of what changed. Never hand-edit JSON to reset parameters.

---

## Delivery checklist
Every workflow delivered must include:
- [ ] Validated JSON (0 errors from validator)
- [ ] Descriptive node titles explaining what each node does
- [ ] Note nodes on canvas for each pipeline stage
- [ ] `reset_workflow.py` companion script with commented defaults
- [ ] List of required models with HF download links for any not yet installed
- [ ] Input files list (what to drop in ComfyUI input/ folder)
