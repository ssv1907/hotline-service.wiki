# Application Deployment & SSL Setup

This guide covers installing **Node.js 22+**, generating TLS certificates, configuring `.env` via `sed`, and installing the `hotline.service` systemd unit.

## 1. Installing Node.js 22+

```bash
# Download and install nvm:
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.42.0/install.sh | bash

# in lieu of restarting the shell
\. "$HOME/.nvm/nvm.sh"

# Download and install Node.js:
nvm install 26

sudo ln -sf "$(which node)" /usr/local/bin/node
sudo ln -sf "$(which npm)" /usr/local/bin/npm

# Verify the Node.js version:
node -v # Should print "v26.15.1"

# Verify npm version:
npm -v # Should print "11.21.3"
```

## 2. Cloning & Installing Dependencies

```bash
sudo mkdir -p /opt/hotline-service
sudo chown -R "$USER":"$USER" /opt/hotline-service
git clone https://github.com /opt/hotline-service
cd /opt/hotline-service
npm install --omit=dev
```

## 3. Generating Self-Signed SSL Certificates

If `_ssl/hotline.crt` and `_ssl/hotline.key` exist, the server starts with HTTPS on port `443` and redirects HTTP port `80` to HTTPS:

```bash
DOMAIN="https://example.com"
mkdir -p /opt/hotline-service/_ssl

openssl req -x509 -nodes -days 3650 -newkey rsa:2048 \
  -keyout /opt/hotline-service/_ssl/hotline.key \
  -out /opt/hotline-service/_ssl/hotline.crt \
  -subj "/CN=${DOMAIN}"
```

## 4. Configuring `.env` via `sed`

Copy `.env.example` and update key parameters in one block:

```bash
cp /opt/hotline-service/.env.example /opt/hotline-service/.env

sed -i 's|^APP_HOST=.*|APP_HOST=https://example.com|' /opt/hotline-service/.env
sed -i 's|^COMPANY_NAME=.*|COMPANY_NAME=Corporate Hotline|' /opt/hotline-service/.env
sed -i 's|^PRIMARY_LANGUAGE=.*|PRIMARY_LANGUAGE=en|' /opt/hotline-service/.env
sed -i 's|^PRIMARY_NUMBER=.*|PRIMARY_NUMBER=emergency services|' /opt/hotline-service/.env
sed -i 's|^MULTILINGUAL_NUMBER=.*|MULTILINGUAL_NUMBER=912|' /opt/hotline-service/.env
sed -i 's|^LLM_ENABLED=.*|LLM_ENABLED=true|' /opt/hotline-service/.env
```

## 5. Installing `hotline.service`

```bash
cat <<'EOF' | sudo tee /etc/systemd/system/hotline.service > /dev/null
[Unit]
Description=Hotline SIP Transcription & Web Service
After=network.target drachtio.service freeswitch.service whisper.service
Wants=whisper.service

[Service]
Type=simple
WorkingDirectory=/opt/hotline-service
ExecStart=/usr/bin/node /opt/hotline-service/server.js
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now hotline
```

## 6. Verifying Startup & Health

Follow live service logs:

```bash
journalctl -u hotline -f
```

Expected output:

```text
[2026-12-18 12:00:00] [WEB] HTTPS server listening on https://0.0.0
[2026-12-18 12:00:00] [WEB] HTTP -> HTTPS redirect active on port 80
[2026-12-18 12:00:00] [SIP] Connected to Drachtio at 127.0.0.1:9021
[2026-12-18 12:00:00] [Media] Connected to FreeSWITCH at 127.0.0.1:8021
```

