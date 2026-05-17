# cuda13-blackwell-aarch64-wheels
This repository contains ready-made, precompiled wheels for the NVIDIA Blackwell GB10 Superchip and similar ARM64-based enterprise architectures.

Compiling PyTorch from scratch for the new Blackwell unified memory platform can be a daunting and time-consuming task. To save you hours of compilation time, these wheels have been built directly on a live GX10 server environment.
 Build Specifications
    Architecture: aarch64 (ARM64 / ARMv9 Extended Architecture)
    CUDA Support: CUDA 13.0 (Native Blackwell Compute Capabilities)
    Python Version: Python 3.13 (CPython 3.13 / cp313)
    OS Platform: manylinux_2_28_aarch64 (Compatible with modern Ubuntu 22.04+, Debian 12+, and RHEL-based enterprise setups)

 Included Packages
    PyTorch: torch-2.11.0+cu130
    torchvision: torchvision-0.26.0+cu130
    torchaudio: torchaudio-2.11.0+cu130
    
 Quick Installation
To install these wheels in your local environment, download the files from the Releases tab, activate your virtual environment (Conda or venv), and run:
pip install torch-2.11.0+cu130-cp313-cp313-manylinux_2_28_aarch64.whl \
            torchvision-0.26.0+cu130-cp313-cp313-manylinux_2_28_aarch64.whl \
            torchaudio-2.11.0+cu130-cp313-cp313-manylinux_2_28_aarch64.whl
