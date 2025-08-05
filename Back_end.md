Home

**Progress**

Implemented one-command local Stable Diffusion (A1111) lifecycle (GPU auto-detect; CPU fallback), with health checks and 404 retry on startup.

Exposed a unified image generation entry: generate_image_from_prompt(...), routing to

local SD (default SD-1.5, SD-XL supported), 2) cloud SD (Modelslab), 3) DALL·E 3.

Added quality presets fast / balanced / high, plus sd_params dict to override steps / sampler / cfg / hires and more.

Supports runtime checkpoint hot-swap without restarting the server; clear lifecycle APIs start / switch / stop for front-end control.

Unified outputs: local SD returns absolute PNG paths (under ./outputs/); cloud/DALL·E return HTTPS URLs.

.env configuration is available (LOCAL_SD_HOST, MODELSLAB_API_KEY) for environment switching.

**What you can do now**

Follow [[Setup]] to launch local A1111 (Both Gpu and CPU only) and run a smoke test via backend_main.py.

Use [[Backend Files & APIs]]: call
start_local_server() → generate_image_from_prompt(...) → (optional) switch_local_model(...) → stop_local_server().