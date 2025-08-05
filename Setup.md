Installation & Run(backend)
Prerequisites

Anaconda/Miniconda installed (so conda is available)

Port 7860 free, at least 10 GB disk

Recommended Python 3.10 (the script will create the venv)

1) Clone the repo
bash
git clone https://github.com/CalebRD/Easy-Artistry-custom.git

cd <repo-root>

2) Create & activate the conda environment
bash
conda create -n easy_art python=3.10 -y
conda activate easy_art
3) Run the installer script
Linux / macOS / WSL:

bash
bash setup_unix.sh
The script will:

Detect GPU/CPU and install matching PyTorch (GPU first, fallback to CPU)

Clone Automatic1111 (A1111) into stable-diffusion-webui/

Install pinned dependencies and download default SD-1.5 checkpoint to models/Stable-diffusion/

Windows (PowerShell):
Enable script execution for this session:

powershell
Set-ExecutionPolicy -Scope Process RemoteSigned
Then run:

powershell
.\setup_windows.ps1
It performs the same steps as the Unix script (including GPU/CPU detection).

Note: If corporate network blocks some downloads, manually fetch missing packages/models and re-run the script.

4) Launch the local service (A1111)
bash
python program_main/serve_local_sd.py --port 7860
When you see “WebUI is ready at [http://127.0.0.1:7860”](http://127.0.0.1:7860%E2%80%9D), the API is ready (GPU acceleration if available; CPU fallback otherwise).

5) Smoke test (unified backend entry)
bash
python program_main/backend_main.py
Enter a short description; the generated image will open automatically.
Local SD returns absolute PNG file paths; Cloud/DALL·E return URLs.