# SAM2 image, used for both development and the published release image.
# Build context: the repository root (see docker-compose-gpu.yml and docker-compose-build.yml).
#
# The image is production-ready on its own: code copied in, gunicorn as the server.
# Development (docker-compose-gpu.yml) mounts ./sam2 over /app and replaces the
# command with `uvicorn --reload`, so code changes apply without rebuilding.

# === Build Stage (Full dependencies for compilation) ===
FROM pytorch/pytorch:2.8.0-cuda12.8-cudnn9-devel AS builder

WORKDIR /workspace

ARG DEBIAN_FRONTEND=noninteractive
# GPU generations to compile the SAM2 CUDA extension for.
# setup.sh passes only the detected GPU (e.g. "8.6+PTX") for a faster local build.
# The default covers every supported generation for the published image:
# Volta 7.0, Turing 7.5 (RTX 20), Ampere 8.0/8.6 (A100, RTX 30), Ada 8.9 (RTX 40),
# Hopper 9.0 (H100), Blackwell 12.0 (RTX 50), plus PTX for newer GPUs. 12.0 needs CUDA >= 12.8.
ARG TORCH_CUDA_ARCH_LIST="7.0;7.5;8.0;8.6;8.9;9.0;12.0+PTX"
ENV TORCH_CUDA_ARCH_LIST=${TORCH_CUDA_ARCH_LIST}

RUN apt-get update && apt-get install -y \
    ffmpeg \
    libavutil-dev \
    libavcodec-dev \
    libavformat-dev \
    libswscale-dev \
    pkg-config \
    build-essential \
    libffi-dev \
    git \
    wget && \
    rm -rf /var/lib/apt/lists/*  # Clean up to reduce image size

RUN pip install --upgrade --no-cache-dir pip setuptools

RUN git clone https://github.com/facebookresearch/sam2.git && \
    cd sam2 && \
    # Workarounds to reduce the memory consumption of SAM2 to support long videos (see https://github.com/facebookresearch/sam2/issues/288#issuecomment-2334180449)
    # No longer needed, replaced by custom loader below, temporarily keeping it here
    #sed -i 's/self.images\[index\] = img/# self.images\[index\] = img/g' ./sam2/utils/misc.py && \
    #sed -i 's/self.thread = Thread(target=_load_frames, daemon=True)/# self.thread = Thread(target=_load_frames, daemon=True)/g' ./sam2/utils/misc.py && \
    #sed -i 's/self.thread.start()/# self.thread.start()/g' ./sam2/utils/misc.py && \
    SAM2_BUILD_ALLOW_ERRORS=1 pip install -e .

# SAM2_MODELS: comma-separated list of checkpoints to bake in.
# Values: tiny (~46 MB), small (~185 MB), base_plus (~325 MB), large (~898 MB)
# Default for local builds; setup.sh asks the user. docker-compose-build.yml
# sets all four for the published image.
ARG SAM2_MODELS=small

RUN set -e; \
    BASE="https://dl.fbaipublicfiles.com/segment_anything_2/092824"; \
    for m in $(echo "$SAM2_MODELS" | tr ',' ' '); do \
        wget -P /workspace/sam2/checkpoints "$BASE/sam2.1_hiera_${m}.pt"; \
    done

# === Runtime Stage (Slimmer image) ===
FROM pytorch/pytorch:2.8.0-cuda12.8-cudnn9-runtime

WORKDIR /workspace

COPY --from=builder /opt/conda/lib/python3.11/site-packages /opt/conda/lib/python3.11/site-packages
COPY --from=builder /workspace/sam2 /workspace/sam2

# Must run after the site-packages COPY above. Otherwise the COPY overwrites packages
# upgraded here with the builder's older versions (e.g. typing_extensions), leaving
# new pydantic beside an old typing_extensions: "cannot import name 'sentinel'".
RUN pip install --upgrade --no-cache-dir \
    fastapi \
    uvicorn[standard] \
    gunicorn \
    python-multipart \
    opencv-python-headless \
    decord

COPY ./docker/sam2/sam2_patched_misc.py /workspace/sam2/sam2/utils/misc.py

ENV PYTHONPATH=/workspace/sam2:$PYTHONPATH

WORKDIR /app

# Last, so code changes only rebuild this layer. Hidden by the ./sam2 volume in development.
COPY ./sam2 /app

CMD ["gunicorn", "-k", "uvicorn_prod_worker.UvicornProdWorker", "main:app", "--bind=0.0.0.0:8000", "--timeout", "3600"]
