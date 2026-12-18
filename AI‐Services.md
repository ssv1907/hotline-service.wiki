# AI Services: Whisper ASR & Local LLM

This guide covers building **whisper.cpp** and **llama.cpp** and installing their systemd units using `EnvironmentFile` configuration.

## 1. Building `whisper.cpp` & Downloading Models

```bash
cd /usr/local/src
sudo git clone https://github.com/ggml-org/whisper.cpp.git
cd whisper.cpp
sudo cmake -B build
sudo cmake --build build -j\$(nproc) --config Release

sudo ./models/download-ggml-model.sh large-v3-turbo
sudo ./models/download-vad-model.sh silero-v5.1.2
```

Create `/usr/local/src/whisper.cpp/.env` and `/etc/systemd/system/whisper.service`:

```bash
cat <<'EOF' | sudo tee /usr/local/src/whisper.cpp/.env > /dev/null
WHISPER_MODEL=/usr/local/src/whisper.cpp/models/ggml-large-v3-turbo.bin
WHISPER_VAD_MODEL=/usr/local/src/whisper.cpp/models/ggml-silero-v5.1.2.bin
WHISPER_HOST=127.0.0.1
WHISPER_PORT=8081
WHISPER_LANG=en
WHISPER_THREADS=4
EOF

cat <<'EOF' | sudo tee /etc/systemd/system/whisper.service > /dev/null
[Unit]
Description=Whisper.cpp HTTP ASR Server
After=network.target

[Service]
Type=simple
WorkingDirectory=/usr/local/src/whisper.cpp
Environment=WHISPER_HOST=127.0.0.1
Environment=WHISPER_PORT=8081
Environment=WHISPER_LANG=en
Environment=WHISPER_THREADS=4
Environment=WHISPER_PRETOKEN=1
Environment=WHISPER_BS=5
Environment=WHISPER_BO=5
Environment=WHISPER_MC=0
Environment=WHISPER_THOLD=0.6
EnvironmentFile=-/usr/local/src/whisper.cpp/.env
ExecStart=/usr/local/src/whisper.cpp/build/bin/whisper-server \
  -m \${WHISPER_MODEL} \
  --host \${WHISPER_HOST} \
  --port \${WHISPER_PORT} \
  -t \${WHISPER_THREADS} \
  -p \${WHISPER_PRETOKEN} \
  -l \${WHISPER_LANG} \
  -bs \${WHISPER_BS} \
  -bo \${WHISPER_BO} \
  -mc \${WHISPER_MC} \
  --no-speech-thold \${WHISPER_THOLD} \
  --vad \
  -vm \${WHISPER_VAD_MODEL}
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF
```

## 2. Building `llama.cpp` (Optional Proofreading & Translation)

```bash
cd /usr/local/src
sudo git clone https://github.com/ggml-org/llama.cpp.git
cd llama.cpp
sudo cmake -B build
sudo cmake --build build -j\$(nproc) --config Release
```

Place your GGUF model in `/usr/local/src/llama.cpp/models/` and create `.env` + `llama.service`:

```bash
cat <<'EOF' | sudo tee /usr/local/src/llama.cpp/.env > /dev/null
LLAMA_MODEL=/usr/local/src/llama.cpp/models/model.gguf
LLAMA_HOST=127.0.0.1
LLAMA_PORT=8080
LLAMA_THREADS=4
LLAMA_NP=1
LLAMA_CONTEXT=4096
EOF

cat <<'EOF' | sudo tee /etc/systemd/system/llama.service > /dev/null
[Unit]
Description=Llama.cpp OpenAI-Compatible LLM Server
After=network.target

[Service]
Type=simple
WorkingDirectory=/usr/local/src/llama.cpp
Environment=LLAMA_HOST=127.0.0.1
Environment=LLAMA_PORT=8080
Environment=LLAMA_THREADS=4
Environment=LLAMA_NP=1
Environment=LLAMA_CONTEXT=4096
EnvironmentFile=-/usr/local/src/llama.cpp/.env
ExecStart=/usr/local/src/llama.cpp/build/bin/llama-server \
  -m \${LLAMA_MODEL} \
  --host \${LLAMA_HOST} \
  --port \${LLAMA_PORT} \
  -t \${LLAMA_THREADS} \
  -np \${LLAMA_NP} \
  -c \${LLAMA_CONTEXT}
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now whisper llama
```
