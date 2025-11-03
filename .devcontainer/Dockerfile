FROM mcr.microsoft.com/devcontainers/python:3.11

WORKDIR /workspace

COPY requirements.txt /workspace/requirements.txt

RUN apt-get update \
    && apt-get install -y --no-install-recommends build-essential git curl \
    && pip install --no-cache-dir -r /workspace/requirements.txt \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

COPY . /workspace

EXPOSE 8080

CMD ["python", "app.py"]

