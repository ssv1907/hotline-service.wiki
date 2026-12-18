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

Create `/etc/drachtio.conf.xml` (replace `192.0.2.10` with your server IP):

```xml
<drachtio>
  <admin port="9021" secret="cymru">127.0.0.1</admin>
  <request-handlers>
    <request-handler sip-method="INVITE" http-method="POST">http://127.0.0.1:3000</request-handler>
  </request-handlers>
  <sip>
    <contacts>
      <contact>sip:192.0.2.10:5060;transport=udp,tcp</contact>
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
```

Create log directories and `/etc/systemd/system/drachtio.service`:

```bash
sudo mkdir -p /var/log/drachtio/archive
```

```ini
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
```

```bash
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

1. **`/usr/local/freeswitch/conf/vars.xml`** (replace `192.0.2.10` with your server IP):
   ```xml
   <X-PRE-PROCESS cmd="set" data="local_ip_v4=192.0.2.10"/>
   <X-PRE-PROCESS cmd="set" data="external_sip_port=5080"/>
   <X-PRE-PROCESS cmd="set" data="external_tls_port=5081"/>
   ```
2. **`/usr/local/freeswitch/conf/autoload_configs/acl.conf.xml`** (allow localhost and your PBX subnet):
   ```xml
   <list name="domains" default="deny">
     <node type="allow" domain="\$\${domain}"/>
     <node type="allow" cidr="127.0.0.1/32"/>
     <node type="allow" cidr="198.51.100.0/24"/>
   </list>
   ```
3. **`/usr/local/freeswitch/conf/sip_profiles/external.xml`**:
   ```xml
   <param name="auth-calls" value="false"/>
   <param name="apply-inbound-acl" value="domains"/>
   <param name="rtp-ip" value="\[{local_ip_v4}"/> <param name="sip-ip" value="\]{local_ip_v4}"/>
   ```
4. **`/etc/systemd/system/freeswitch.service`**:
   ```ini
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
   ```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now freeswitch
fs_cli -x "sofia status"
```
