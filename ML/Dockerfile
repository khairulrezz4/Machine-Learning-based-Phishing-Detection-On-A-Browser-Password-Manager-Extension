FROM python:3.13-slim@sha256:168d3a5d10f2152f8e8d77b6843ac82c22a846cfefeef7afdf9aa630404e82a7

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir --only-binary=:all: -r requirements.txt

COPY server.py pipeline_phishing.py model_config.json ./
# Model is too large for git; it is a release asset, pinned by SHA-256.
ADD --chmod=644 --checksum=sha256:15825c33bd49718e7e36f4ca0395e1d932f3d935d7362924b29de71af70c3d13 \
    https://github.com/khairulrezz4/Machine-Learning-based-Phishing-Detection-On-A-Browser-Password-Manager-Extension/releases/download/model-v1/model.pkl \
    ./model.pkl

RUN useradd --uid 10001 --no-create-home --shell /usr/sbin/nologin app
USER 10001

EXPOSE 5000
HEALTHCHECK --interval=30s --timeout=5s --start-period=90s \
    CMD ["python", "-c", "import json, sys, urllib.request; sys.exit(0 if json.load(urllib.request.urlopen('http://127.0.0.1:5000/health'))['model_loaded'] else 1)"]

CMD ["gunicorn", "--bind", "0.0.0.0:5000", "--workers", "1", "--threads", "4", "--timeout", "120", "server:app"]
