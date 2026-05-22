# Proxy Configuration Guide for Developers
**Proxy: socks5://127.0.0.1:10808** (Adjust port if needed)

---

## Environment Variables (Global)

### Enable
```bash
export HTTP_PROXY="socks5://127.0.0.1:10808"
export HTTPS_PROXY="socks5://127.0.0.1:10808"
export ALL_PROXY="socks5://127.0.0.1:10808"
export NO_PROXY="localhost,127.0.0.1"
```

### Disable
```bash
unset HTTP_PROXY HTTPS_PROXY ALL_PROXY NO_PROXY
```

---

## APT (Ubuntu/Debian)

### Enable
```bash
sudo proxychains4 apt update
sudo proxychains4 apt install package-name
```

### Disable
```bash
# Use normally without proxychains
sudo apt update
```

---

## Git (HTTP/HTTPS)

### Enable
```bash
git config --global http.proxy "socks5://127.0.0.1:10808"
git config --global https.proxy "socks5://127.0.0.1:10808"
```

### Disable
```bash
git config --global --unset http.proxy
git config --global --unset https.proxy
```

---

## Git (SSH)

### Enable
```bash
# Add to ~/.ssh/config
cat >> ~/.ssh/config << 'EOF'
Host github.com
  ProxyCommand nc -X 5 -x 127.0.0.1:10808 %h %p
Host gitlab.com
  ProxyCommand nc -X 5 -x 127.0.0.1:10808 %h %p
EOF
```

### Disable
```bash
# Remove or comment out ProxyCommand lines in ~/.ssh/config
nano ~/.ssh/config
```

---

## SSH (General)

### Enable
```bash
ssh -o ProxyCommand="ncat --proxy 127.0.0.1:10808 --proxy-type socks5 %h %p" user@host
```

### Disable
```bash
ssh user@host
```

---

## NPM

### Enable
```bash
npm config set proxy socks5://127.0.0.1:10808
npm config set https-proxy socks5://127.0.0.1:10808
```

### Disable
```bash
npm config delete proxy
npm config delete https-proxy
```

---

## Yarn

### Enable
```bash
yarn config set proxy socks5://127.0.0.1:10808
yarn config set https-proxy socks5://127.0.0.1:10808
```

### Disable
```bash
yarn config delete proxy
yarn config delete https-proxy
```

---

## Python PIP

### Enable
```bash
# Temporary
pip install --proxy socks5://127.0.0.1:10808 package-name

# Permanent
mkdir -p ~/.pip
cat > ~/.pip/pip.conf << 'EOF'
[global]
proxy = socks5://127.0.0.1:10808
EOF
```

### Disable
```bash
# Remove config file
rm ~/.pip/pip.conf
```

---

## Docker (Daemon)

### Enable
```bash
sudo mkdir -p /etc/systemd/system/docker.service.d
sudo cat > /etc/systemd/system/docker.service.d/proxy.conf << 'EOF'
[Service]
Environment="HTTP_PROXY=socks5://127.0.0.1:10808"
Environment="HTTPS_PROXY=socks5://127.0.0.1:10808"
EOF
sudo systemctl daemon-reload
sudo systemctl restart docker
```

### Disable
```bash
sudo rm /etc/systemd/system/docker.service.d/proxy.conf
sudo systemctl daemon-reload
sudo systemctl restart docker
```

---

## Docker (Command Line)

### Enable
```bash
docker pull ubuntu:latest
# Configure daemon as above for permanent use
```

### Disable
```bash
# Remove daemon config as above
```

---

## Cargo (Rust)

### Enable
```bash
mkdir -p ~/.cargo
cat > ~/.cargo/config << 'EOF'
[http]
proxy = "socks5://127.0.0.1:10808"
[https]
proxy = "socks5://127.0.0.1:10808"
EOF
```

### Disable
```bash
rm ~/.cargo/config
```

---

## Go

### Enable
```bash
go env -w HTTP_PROXY="socks5://127.0.0.1:10808"
go env -w HTTPS_PROXY="socks5://127.0.0.1:10808"
go env -w GOPROXY="https://goproxy.io,direct"
```

### Disable
```bash
go env -w HTTP_PROXY=""
go env -w HTTPS_PROXY=""
go env -w GOPROXY=""
```

---

## VS Code

### Enable
```bash
# Launch with proxy
code --proxy-server="socks5://127.0.0.1:10808"

# Or set in settings.json
# Press Ctrl+Shift+P → Preferences: Open Settings (JSON)
# Add:
# "http.proxy": "socks5://127.0.0.1:10808"
```

### Disable
```bash
# Launch normally
code

# Or remove from settings.json
```

---

## VS Code Remote SSH

### Enable
```bash
# Add to ~/.ssh/config
Host remote-server
  ProxyCommand nc -X 5 -x 127.0.0.1:10808 %h %p
```

### Disable
```bash
# Remove ProxyCommand line from ~/.ssh/config
```

---

## Curl

### Enable
```bash
curl --socks5 127.0.0.1:10808 https://example.com
```

### Disable
```bash
curl https://example.com
```

---

## Wget

### Enable
```bash
wget -e use_proxy=yes -e http_proxy=socks5://127.0.0.1:10808 https://example.com/file
```

### Disable
```bash
wget https://example.com/file
```

---

## Proxychains4

### Enable
```bash
# Configure once
sudo nano /etc/proxychains4.conf
# Ensure this line exists in [ProxyList]:
# socks5 127.0.0.1 10808

# Use with any command
proxychains4 command
```

### Disable
```bash
# Run command without proxychains
command
```

---

## Snap

### Enable
```bash
sudo proxychains4 snap install package-name
```

### Disable
```bash
sudo snap install package-name
```

---

## Flatpak

### Enable
```bash
sudo proxychains4 flatpak install app-name
```

### Disable
```bash
sudo flatpak install app-name
```

---

## Testing Connection

### Enable (Test)
```bash
curl --socks5 127.0.0.1:10808 https://api.ipify.org
proxychains4 curl https://api.ipify.org
```

### Disable (Test)
```bash
curl https://api.ipify.org
```

---

## Quick Reference

### Enable All (Run each line)
```bash
export HTTP_PROXY="socks5://127.0.0.1:10808"
export HTTPS_PROXY="socks5://127.0.0.1:10808"
git config --global http.proxy "socks5://127.0.0.1:10808"
git config --global https.proxy "socks5://127.0.0.1:10808"
npm config set proxy socks5://127.0.0.1:10808
npm config set https-proxy socks5://127.0.0.1:10808
yarn config set proxy socks5://127.0.0.1:10808
yarn config set https-proxy socks5://127.0.0.1:10808
```

### Disable All (Run each line)
```bash
unset HTTP_PROXY HTTPS_PROXY
git config --global --unset http.proxy
git config --global --unset https.proxy
npm config delete proxy
npm config delete https-proxy
yarn config delete proxy
yarn config delete https-proxy
```

---

**Note:** Replace `127.0.0.1:10808` with your actual proxy address and port.
