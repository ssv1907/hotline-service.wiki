# Hotline Service Documentation

Welcome to the **Hotline Service** deployment and operations wiki.

This system combines **Drachtio** (SIP signaling), **FreeSWITCH** (media recording and DTMF IVR), **Whisper.cpp** (speech-to-text transcription), **Llama.cpp** (optional proofreading and translation), and a **Node.js** web call log with real-time SSE updates, Excel exports, printable reports, and SMTP notifications.

## Documentation Pages

1. **[Telephony Setup (Drachtio & FreeSWITCH)](Telephony Setup)** — Compiling `drachtio-server`, `libks`, `spandsp`, `sofia-sip`, and `FreeSWITCH` from source, configuring SIP profiles and ACLs, and setting up systemd units.
2. **[AI Services (Whisper & LLM)](AI-Services)** — Configuring `whisper.service` and `llama.service` with `EnvironmentFile` support.
3. **[Application Deployment & SSL](App-Deployment)** — Generating TLS certificates, configuring `.env`, installing `hotline.service`, and verifying startup logs.

## Call Flow Overview

```text
Incoming SIP INVITE
       │
       ▼
 Drachtio Server (:5060)
       │
       ▼
 FreeSWITCH Media (:5080 / ESL :8021)
       ├──► Direct Extension (PRIMARY_NUMBER) ──► Greeting + Beep ──► Record 16 kHz WAV
       └──► Multilingual Extension (MULTILINGUAL_NUMBER) ──► DTMF Menu (1–8) ──► Greeting + Beep ──► Record 16 kHz WAV
                                                                                                         │
                                                                                                         ▼
                                                                                     ffmpeg Normalize & Trim Silence
                                                                                                         │
                                                                                                         ▼
                                                                                      Whisper ASR (:8081 /inference)
                                                                                                         │
                                                                                                         ▼
                                                                             Optional LLM Proofread / Translate (:8080)
                                                                                                         │
                                                                                                         ▼
                                                                                 SQLite + Web UI (SSE) + SMTP Digest
```

