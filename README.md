# Node.js Dev Stack

Local development environment with Node.js (via NVM), Nginx as SSL reverse proxy, MySQL and phpMyAdmin running on Podman.

## Stack

| Service    | Container     | Internal Port | External Port |
|------------|---------------|---------------|---------------|
| Node.js    | node_app      | 3000          | —             |
| Nginx      | nginx_proxy   | 80 / 443      | 8085 / 8443   |
| MySQL      | mysql_db      | 3306          | 3308          |
| phpMyAdmin | phpmyadmin    | 80            | 8090          |

---

## Requirements

- [Podman](https://podman.io/docs/installation)
- [podman-compose](https://github.com/containers/podman-compose)
- [mkcert](https://github.com/FiloSottile/mkcert)

---

## Installation

## For you

By default, the set up is based on `local.juztstack.dev` if you need change this domain, please update the files to it.

### 1. Clone the repository

```bash
git clone https://github.com/Local-Server-NodeJS---Docker.git
cd Local-Server-NodeJS---Docker
```

### 2. Generate SSL certificates

#### Linux (Fedora/RHEL)

```bash
sudo dnf install mkcert nss-tools
mkcert -install
mkcert local.juztstack.dev 127.0.0.1
mkdir -p certs
mv local.juztstack.dev+1.pem certs/
mv local.juztstack.dev+1-key.pem certs/
```

#### Linux (Ubuntu/Debian)

```bash
sudo apt install mkcert libnss3-tools
mkcert -install
mkcert local.juztstack.dev 127.0.0.1
mkdir -p certs
mv local.juztstack.dev+1.pem certs/
mv local.juztstack.dev+1-key.pem certs/
```

#### macOS

```bash
brew install mkcert nss
mkcert -install
mkcert local.juztstack.dev 127.0.0.1
mkdir -p certs
mv local.juztstack.dev+1.pem certs/
mv local.juztstack.dev+1-key.pem certs/
```

#### Windows (PowerShell as Administrator)

```powershell
choco install mkcert
mkcert -install
mkcert local.juztstack.dev 127.0.0.1
mkdir certs
move local.juztstack.dev+1.pem certs\
move local.juztstack.dev+1-key.pem certs\
```

---

### 3. Add local domain to hosts file

#### Linux / macOS

```bash
echo "127.0.0.1 local.juztstack.dev" | sudo tee -a /etc/hosts
```

#### Windows (PowerShell as Administrator)

```powershell
Add-Content -Path "C:\Windows\System32\drivers\etc\hosts" -Value "127.0.0.1 local.juztstack.dev"
```

---

### 4. Create the app directory and test file

```bash
mkdir -p app
cat > app/index.js << 'EOF'
const http = require('http');

const server = http.createServer((req, res) => {
  res.writeHead(200, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify({ status: 'ok', node: process.version }));
});

server.listen(3000, '0.0.0.0', () => {
  console.log('Server running on port 3000');
});
EOF
```

---

### 5. Start the containers

```bash
podman-compose up -d --build
```

### 6. Start the Node.js server

The Node container starts idle (`tail -f /dev/null`) so you control when and how the app runs.

```bash
podman exec -it node_app node index.js
```

Or enter the container and run it yourself:

```bash
podman exec -it node_app bash
node index.js
```

---

## Access

| Service    | URL                                  |
|------------|--------------------------------------|
| Node.js    | https://local.juztstack.dev:8443     |
| HTTP       | http://local.juztstack.dev:8085      |
| phpMyAdmin | http://localhost:8090                |
| MySQL      | localhost:3308                       |

---

## Database credentials

| Field         | Value     |
|---------------|-----------|
| Host          | localhost |
| Port          | 3308      |
| Database      | mibase    |
| User          | usuario   |
| Password      | pass1234  |
| Root password | root1234  |

---

## Using NVM inside the container

```bash
podman exec -it node_app bash

# List installed versions
nvm list

# Install a different version
nvm install 18

# Switch version
nvm use 18

# Set default version
nvm alias default 18
```

---

## Project structure

```
project/
├── Dockerfile
├── docker-compose.yml
├── nginx.conf
├── certs/
│   ├── local.juztstack.dev+1.pem
│   └── local.juztstack.dev+1-key.pem
└── app/
    └── index.js
```

---

## Common commands

```bash
# Start containers
podman-compose up -d

# Stop containers
podman-compose down

# Rebuild and start
podman-compose up -d --build

# View logs
podman-compose logs -f

# View logs for a specific service
podman logs -f node_app
podman logs -f nginx_proxy

# Remove all containers (force)
podman container rm -f --all
```

---

## Important notes

- Your Node.js app **must** listen on `0.0.0.0:3000` for Nginx to reach it inside the container network. Listening on `127.0.0.1:3000` will not work.
- HTTP on port 8085 automatically redirects to HTTPS on port 8443.
- Nginx handles all SSL termination. Your Node app does not need to implement HTTPS.
- SSL certificates are generated locally with mkcert and are trusted only on the machine where `mkcert -install` was run.
- For access from other devices on the local network, add your machine's local IP to the `/etc/hosts` of each device and install the mkcert CA. The CA file is located at the path returned by `mkcert -CAROOT`.
- Default Node version inside the container is `20.11.0`. Change `NODE_VERSION` in the `Dockerfile` to use a different version.