# Running webui.bat — troubleshooting log (2026-08-28)

## Goal
Run `webui.bat` and fix any errors.

## Result
**webui is running at http://127.0.0.1:7860** — v1.10.1, CUDA 12.8, checkpoint
`duchaitenPonyXLNo_ponyNoScoreV50.safetensors` loaded, no errors.

Two separate problems had to be fixed to get there.

---

## Problem 1 — broken venv (base Python missing)

### Symptom
`venv\Scripts\python.exe` would not launch:
```
No Python at '"C:\Users\raptor\AppData\Local\Microsoft\WindowsApps\PythonSoftwareFoundation.Python.3.11_qbz5n2kfra8p0\python.exe'
```
`webui.bat` also fails its own precheck (`%PYTHON% -c ""` -> "Couldn't launch
python") because `python` on PATH is the broken Windows Store alias stub.

### Cause
`venv/` was created from a Windows Store Python 3.11.9 that is no longer
installed. A venv delegates to its base interpreter via `venv/pyvenv.cfg`; with
the base gone, the venv is dead.

### Fix
Repointed `venv/pyvenv.cfg` to the uv-managed CPython 3.11.15 already on the
machine (`C:\Users\raptor\AppData\Roaming\uv\python\cpython-3.11.15-windows-x86_64-none`).
Kept the venv's cp311 site-packages (must stay on a 3.11 base — there is also a
real Python 3.12 at `%LOCALAPPDATA%\Programs\Python\Python312`, but it is the
wrong ABI for these packages).

Original file backed up as `venv/pyvenv.cfg.bak`. New contents:
```
home = C:\Users\raptor\AppData\Roaming\uv\python\cpython-3.11.15-windows-x86_64-none
include-system-site-packages = false
version = 3.11.15
executable = C:\Users\raptor\AppData\Roaming\uv\python\cpython-3.11.15-windows-x86_64-none\python.exe
command = C:\Users\raptor\AppData\Roaming\uv\python\cpython-3.11.15-windows-x86_64-none\python.exe -m venv e:\work\stable-diffusion-webui\venv
```

Verified: `venv\Scripts\python.exe --version` -> 3.11.15; `import torch` OK; pip OK.

---

## Problem 2 — torch has no CUDA kernels for the GPU

### Symptom
webui started, loaded the UI, then crashed during model load:
```
RuntimeError: CUDA error: no kernel image is available for execution on the device
```
(raised from `modules/devices.py` `first_time_calculation()` -> conv2d, then again
during `load_model_weights`). "Stable diffusion model failed to load".

### Cause
GPU is an **NVIDIA GeForce RTX 5070 Ti** — Blackwell, compute capability 12.0
(sm_120). The bundled `torch 2.1.2+cu121` / `torchvision 0.16.2+cu121` ships no
sm_120 kernels (cu121 tops out at sm_90).

### Fix
Upgraded torch in the venv to a CUDA 12.8 build that includes sm_120:
```
venv\Scripts\python.exe -m pip install --upgrade "torch==2.8.0" "torchvision==0.23.0" --index-url https://download.pytorch.org/whl/cu128
```
Now `torch 2.8.0+cu128` / `torchvision 0.23.0+cu128`. Verified a CUDA conv2d on
the device works.

Do **not** pass `--reinstall-torch` to `launch.py` — its default `torch_command`
would reinstall the old cu121 build.

---

## How to launch from now on

```
venv\Scripts\python.exe launch.py
```

`webui.bat` also works but needs `PYTHON` set to a real interpreter for its
pre-venv check (PATH `python` is the broken Store stub), e.g.:
```
set PYTHON=C:\Users\raptor\AppData\Roaming\uv\python\cpython-3.11.15-windows-x86_64-none\python.exe
webui.bat
```

### Harmless startup noise (ignore)
- `INCOMPATIBLE PYTHON VERSION` — tested on 3.10, running 3.11; fine.
- `no module 'xformers'` — not installed; webui proceeds without it.
- `Redirects are currently not supported in Windows` — torch elastic notice.
- `/sdapi/v1/*` returns 404 — the API is not enabled (no `--api` flag).
