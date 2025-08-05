# Core Backend Files

> Quick map of every important backend file.  
> Front-end developers only need **backend_main.py**; this page helps new
> backend contributors navigate the rest of the code-base.

| Path | Purpose |
|------|---------|
| **program_main/backend_main.py** | **Single entry exposed to the front-end**  <br>• Lifecycle helpers `start_local_server()`, `switch_local_model()`, `stop_local_server()`  <br>• Unified generator `generate_image_from_prompt()` – routes to local SD, cloud SD, or DALL·E  <br>• Optional `chat_generate_prompt()` (tags → prompt). |
| **program_main/serve_local_sd.py** | Auto-launches Automatic1111 (`--api --listen`).  <br>GPU detected → xformers & FP16; otherwise CPU mode.  <br>Heartbeat waits until `/sdapi` is online. |
| **program_main/local_sd.py** | Local-SD adapter.  <br>• `start_server()` / `shutdown_server()` (idempotent)  <br>• `generate_image()` → `/sdapi/v1/txt2img` ± 404 retry  <br>• Quality presets `fast / balanced / high` + free-form `sd_params`  <br>• `_switch_model()` hot-swaps checkpoints. |
| **program_main/helper_local_sd.py** | Tiny process / port helper (spawn & kill WebUI) – used in tests or CLI demos. |
| **program_main/model_lab.py** | Cloud Stable-Diffusion (ModelsLab) wrapper – returns HTTPS URLs. |
| **program_main/image.py** | OpenAI DALL·E 3 wrapper – returns HTTPS URLs. |
| **program_main/label.py** | Keyword extraction + prompt builder (optional). |
| **program_main/download.py** | Example helper: download checkpoints to the proper folder. |
| **program_main/kill_7860.py** | Windows debug helper – force-kill PID occupying port 7860. |
| **program_main/stable-diffusion-webui/** | Git-cloned Automatic1111 repo – put checkpoints under `models/Stable-diffusion/`. |

---

## Call Flow

```mermaid
flowchart LR
  FE[Front-end] --> backend_main.py
  backend_main.py -->|local SD| local_sd.py
  backend_main.py -->|cloud SD| model_lab.py
  backend_main.py -->|DALL·E 3| image.py
  local_sd.py -->|spawn&nbsp;process| serve_local_sd.py
  serve_local_sd.py --> A1111["stable-diffusion-webui (--api)"]
