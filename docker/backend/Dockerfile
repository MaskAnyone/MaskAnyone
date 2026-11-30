# Backend image, used for both development and the published release image.
# Build context: the repository root. The image runs on its own (code copied in, gunicorn);
# development mounts ./backend over /app and runs uvicorn --reload instead.
FROM python:3.10-slim AS base

ARG DEBIAN_FRONTEND=noninteractive
WORKDIR /app

RUN apt-get update && apt-get install -y --no-install-recommends \
    libgl1 libpq-dev ffmpeg wget gcc build-essential \
    && apt-get clean && rm -rf /var/lib/apt/lists/*

RUN pip install --no-cache-dir --upgrade pip

RUN pip install --no-cache-dir torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cpu \
    && pip install --no-cache-dir \
        fastapi uvicorn[standard] gunicorn psycopg2 requests python-jose[cryptography] opencv-python-headless \
        numpy==1.24.4 psutil matplotlib tqdm pandas ultralytics-thop pynvml \
    && pip install --no-cache-dir ultralytics==8.3.78 --no-deps

RUN mkdir /backend_models \
    && wget https://github.com/ultralytics/assets/releases/download/v8.3.0/yolo11m-pose.pt \
        -O /backend_models/yolo11m-pose.pt \
    && wget https://github.com/ultralytics/assets/releases/download/v8.3.0/yolo11m.pt \
        -O /backend_models/yolo11m.pt

# Last, so code changes only rebuild this layer. Hidden by the ./backend volume in development.
COPY ./backend /app

CMD ["gunicorn", "-k", "uvicorn_prod_worker.UvicornProdWorker", "main:app", "--bind=0.0.0.0:8000"]
