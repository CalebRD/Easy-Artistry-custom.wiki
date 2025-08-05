Installation & Run(backend)
Prerequisites

Anaconda/Miniconda installed (so conda is available)

Port 7860 free, at least 10 GB disk

Recommended Python 3.10 (the script will create the venv)

1) Clone the repo
bash
git clone https://github.com/CalebRD/Easy-Artistry-custom.git

2) Create & activate the conda environment

conda create -n easy_art python=3.10 -y

conda activate easy_art

3) Run the installer script
Linux / macOS / WSL:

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

Quick Steps
conda env


conda create -n easy_art python=3.10 -y && conda activate easy_art

PyTorch – pick one

CUDA 12 → pip install --index-url https://download.pytorch.org/whl/cu121 torch==2.2.2 torchvision==0.17.2 torchaudio==2.2.2

CPU → pip install --index-url https://download.pytorch.org/whl/cpu torch torchvision torchaudio

other version： go to https://pytorch.org/get-started/locally/ and select the correct version.

Deps

pip install numpy==1.26.4 scipy==1.11.4 pandas==1.5.3 matplotlib==3.7.2 \
            kiwisolver==1.4.5 orjson==3.9.10 fastapi gradio==3.41.2 uvicorn \
            pillow==9.5.0 tqdm transformers==4.39.3 diffusers==0.27.2 \
            accelerate==0.27.2 pyyaml addict safetensors==0.4.2 \
            requests psutil python-dotenv
Clone A1111


git clone --depth 1 https://github.com/AUTOMATIC1111/stable-diffusion-webui.git
Download model


curl -L -o stable-diffusion-webui/models/Stable-diffusion/v1-5-pruned.safetensors \
https://huggingface.co/runwayml/stable-diffusion-v1-5/resolve/main/v1-5-pruned-emaonly.safetensors
Run


python program_main/serve_local_sd.py --port 7860
python program_main/backend_main.py    # smoke test