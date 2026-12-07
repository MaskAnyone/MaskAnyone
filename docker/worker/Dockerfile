# Worker image, used for both development and the published release images.
# Build context: the repository root.
#
# Targets:
#   worker  the masking worker (published as "worker")        - MediaPipe, ffmpeg
#   cli     bulk processing from the command line ("cli")      - adds PyTorch (CPU) + YOLO
#   api     bulk processing over HTTP ("api")                  - adds PyTorch (CPU) + YOLO
# Each target copies the code in last and runs on its own. Development mounts ./worker
# over /app (see docker-compose.yml and docker-compose-cli.yml).

FROM python:3.10-slim AS base

ARG DEBIAN_FRONTEND=noninteractive
WORKDIR /app

RUN apt-get update && apt-get install -y --no-install-recommends \
    libgl1 libpq-dev ffmpeg wget mesa-common-dev libegl1-mesa-dev libgles2-mesa-dev mesa-utils \
    && apt-get clean && rm -rf /var/lib/apt/lists/*

# scipy is used by the voice anonymizer; listed explicitly instead of relying on
# it arriving as a dependency of mediapipe.
# mediapipe: a range, not an exact pin, so one removed version cannot break the build again.
# - >=0.10.15: PyPI removed 0.10.14 and all older releases (early Dec 2026); 0.10.15 is the
#   oldest still available.
# - <0.10.30: 0.10.32 removed the protobuf parts (mediapipe.framework.formats.landmark_pb2) per
#   its release notes; 0.10.30/0.10.31 have no notes but users report mediapipe.solutions gone
#   from 0.10.30. pose_renderer.py and media_pipe_pose_masker.py use both, so exclude 0.10.30+.
# pip picks the newest in range (0.10.21 as of Dec 2026). Quoted so "<" is not a redirect.
RUN pip install --no-cache-dir "mediapipe>=0.10.15,<0.10.30" requests opencv-python-headless scipy

RUN mkdir /worker_models \
    && wget https://storage.googleapis.com/mediapipe-models/pose_landmarker/pose_landmarker_heavy/float16/latest/pose_landmarker_heavy.task \
        -O /worker_models/pose_landmarker_heavy.task \
    && wget https://storage.googleapis.com/mediapipe-models/face_landmarker/face_landmarker/float16/latest/face_landmarker.task \
        -O /worker_models/face_landmarker.task \
    && wget https://storage.googleapis.com/mediapipe-models/hand_landmarker/hand_landmarker/float16/latest/hand_landmarker.task \
        -O /worker_models/hand_landmarker.task


# === Worker ===
FROM base AS worker
COPY ./worker /app
CMD ["python3", "/app/worker.py"]


# === Shared by cli and api: PyTorch (CPU) and YOLO ===
# ultralytics without deps, otherwise it installs all CUDA packages even without a GPU.
FROM base AS video-masker-core
RUN pip install --no-cache-dir ultralytics==8.3.78 --no-deps
RUN pip install --no-cache-dir psutil matplotlib pandas tqdm pyyaml
RUN pip install --no-cache-dir --upgrade pip
RUN pip install --no-cache-dir torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cpu
RUN wget https://github.com/ultralytics/assets/releases/download/v8.3.0/yolo11x-pose.pt -O /worker_models/yolo11x-pose.pt


# === API ===
FROM video-masker-core AS api
RUN pip install --no-cache-dir fastapi uvicorn[standard] python-multipart
COPY ./worker /app
CMD ["uvicorn", "api:app", "--host", "0.0.0.0", "--port", "8000"]


# === CLI ===
FROM video-masker-core AS cli
COPY ./worker /app
ENTRYPOINT ["python3", "/app/cli.py"]
