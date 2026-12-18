# Telephony Setup: Drachtio & FreeSWITCH

This guide covers installing system dependencies, compiling **drachtio-server** and **FreeSWITCH** from source, and configuring systemd units.

## 1. System Packages

```bash
sudo apt update && sudo apt upgrade -y

sudo apt install -y build-essential cmake autoconf automake libtool libtool-bin \
  pkg-config git curl wget lsb-release ca-certificates gnupg2 \
  libssl-dev libsofia-sip-ua-dev libpcre3-dev libsqlite3-dev libcurl4-openssl-dev \
  libspeex-dev libspeexdsp-dev libldns-dev libedit-dev liblua5.3-dev \
  libopus-dev libsndfile1-dev libshout3-dev libmpg123-dev libmp3lame-dev \
  yasm nasm uuid-dev zlib1g-dev libjpeg-dev libtiff-dev libavformat-dev \
  libswscale-dev libavcodec-dev libpq-dev libmariadb-dev ffmpeg
```

## 2. Building `drachtio-server`

```bash
cd /usr/local/src
sudo git clone --depth=1 --recurse-submodules https://github.com/drachtio/drachtio-server.git
cd drachtio-server
sudo ./autogen.sh
sudo ./configure CPPFLAGS="-DNDEBUG"
sudo make -j\$(nproc)
sudo make install
```

Set your server IP (`SERVER_IP`) and generate `/etc/drachtio.conf.xml` and `/etc/systemd/system/drachtio.service`:

```bash
SERVER_IP="192.0.2.10"
sudo mkdir -p /var/log/drachtio/archive

cat <<EOF | sudo tee /etc/drachtio.conf.xml > /dev/null
<drachtio>
  <admin port="9021" secret="cymru">127.0.0.1</admin>
  <request-handlers>
    <request-handler sip-method="INVITE" http-method="POST">http://127.0.0</request-handler>
  </request-handlers>
  <sip>
    <contacts>
      <contact>sip:\${SERVER_IP}:5060;transport=udp,tcp</contact>
    </contacts>
    <udp-mtu>4096</udp-mtu>
  </sip>
  <logging>
    <file>
      <name>/var/log/drachtio/drachtio.log</name>
      <archive>/var/log/drachtio/archive</archive>
      <size>100</size>
      <maxSize>500</maxSize>
      <autoFlush>true</autoFlush>
    </file>
    <loglevel>info</loglevel>
    <sofia-loglevel>3</sofia-loglevel>
  </logging>
</drachtio>
EOF

cat <<'EOF' | sudo tee /etc/systemd/system/drachtio.service > /dev/null
[Unit]
Description=Drachtio SIP Server
After=network.target

[Service]
Type=simple
ExecStart=/usr/local/bin/drachtio -f /etc/drachtio.conf.xml
Restart=always
RestartSec=3
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now drachtio
```

## 3. Building `FreeSWITCH` and Dependencies

### 3.1. `libks`, `spandsp`, and `sofia-sip`

```bash
cd /usr/local/src && sudo git clone https://github.com/signalwire/libks.git
cd libks && sudo cmake . && sudo make -j\$(nproc) && sudo make install && sudo ldconfig

cd /usr/local/src && sudo git clone https://github.com/freeswitch/spandsp.git
cd spandsp && sudo ./bootstrap.sh && sudo ./configure && sudo make -j\$(nproc) && sudo make install && sudo ldconfig

cd /usr/local/src && sudo git clone https://github.com/freeswitch/sofia-sip.git
cd sofia-sip && sudo ./bootstrap.sh && sudo ./configure && sudo make -j\$(nproc) && sudo make install && sudo ldconfig
```

### 3.2. `FreeSWITCH`

```bash
cd /usr/local/src
sudo git clone https://github.com/signalwire/freeswitch.git
cd freeswitch
sudo ./bootstrap.sh -j
sudo sed -i 's|#formats/mod_shout|formats/mod_shout|g' modules.conf
sudo ./configure
sudo make -j\$(nproc)
sudo make install
sudo make cd-sounds-install cd-moh-install

sudo ln -s /usr/local/freeswitch/bin/freeswitch /usr/local/bin/freeswitch
sudo ln -s /usr/local/freeswitch/bin/fs_cli /usr/local/bin/fs_cli
sudo useradd --system --home-dir /usr/local/freeswitch --shell /bin/false freeswitch
sudo chown -R freeswitch:freeswitch /usr/local/freeswitch
```

## 4. Configuring FreeSWITCH for `drachtio-fsmrf`

Adjust `SERVER_IP` and `PBX_SUBNET` below and apply all FreeSWITCH settings in one block:

```bash
SERVER_IP="192.0.2.10"
PBX_SUBNET="198.51.100.0/24"
FS_CONF="/usr/local/freeswitch/conf"

sudo sed -i "s|external_sip_port=5080|external_sip_port=5080\"/><X-PRE-PROCESS cmd=\"set\" data=\"local_ip_v4=\({SERVER_IP}\vert{}" "\){FS_CONF}/vars.xml"
sudo sed -i "s|</list>|  <node type=\"allow\" cidr=\"127.0.0.1/32\"/>\n  <node type=\"allow\" cidr=\"\({PBX_SUBNET}\"/>\n</list>\vert{}" "\){FS_CONF}/autoload_configs/acl.conf.xml"
sudo sed -i 's|<param name="auth-calls" value="true"/>|<param name="auth-calls" value="false"/>|g' "\${FS_CONF}/sip_profiles/external.xml"

cat <<'EOF' | sudo tee /etc/systemd/system/freeswitch.service > /dev/null
[Unit]
Description=FreeSWITCH Media Server
After=network.target

[Service]
Type=forking
PIDFile=/usr/local/freeswitch/run/freeswitch.pid
User=freeswitch
Group=freeswitch
ExecStart=/usr/local/freeswitch/bin/freeswitch -u freeswitch -g freeswitch -ncwait -nonat
TimeoutSec=45s
Restart=always
RestartSec=3
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now freeswitch
fs_cli -x "sofia status"
```
