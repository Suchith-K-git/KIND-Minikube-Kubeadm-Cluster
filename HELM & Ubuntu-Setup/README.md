# Helm and Docker Installation on Ubuntu EC2

## 1. Helm Installation

Create a script:

```bash
nano install-helm.sh
```

Add the following script:

```bash
#!/bin/bash

set -e

echo "=================================="
echo " Installing Helm on Ubuntu EC2"
echo "=================================="

# Step 1: Update package repositories
sudo apt-get update

# Step 2: Install required packages
sudo apt-get install -y curl tar ca-certificates

# Step 3: Refresh SSL certificates
sudo apt-get install --reinstall -y ca-certificates
sudo update-ca-certificates

# Step 4: Download official Helm binary
cd /tmp

curl -fLO https://get.helm.sh/helm-v4.0.0-linux-amd64.tar.gz

# Step 5: Extract Helm
tar -zxvf helm-v4.0.0-linux-amd64.tar.gz

# Step 6: Move Helm to system PATH
sudo mv linux-amd64/helm /usr/local/bin/helm

# Step 7: Set executable permission
sudo chmod +x /usr/local/bin/helm

# Step 8: Verify installation
echo "=================================="
echo " Helm Installation Completed"
echo "=================================="

helm version

echo "Helm executable location:"
which helm
```

Execute the script:

```bash
chmod +x install-helm.sh
./install-helm.sh
```

Verify Helm:

```bash
helm version
which helm
```

---

## 2. Docker Installation on Ubuntu EC2

### Step 1: Install prerequisites

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl
```

### Step 2: Add Docker's official GPG key

```bash
sudo install -m 0755 -d /etc/apt/keyrings

sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
-o /etc/apt/keyrings/docker.asc

sudo chmod a+r /etc/apt/keyrings/docker.asc
```

### Step 3: Add Docker repository

```bash
echo \
"deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
$(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | \
sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

### Step 4: Update package repositories

```bash
sudo apt-get update
```

### Step 5: Check installation plan

```bash
sudo apt-get -s install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

**Important:** Review the package changes. If APT proposes removing or replacing your existing Kubernetes containerd runtime, stop. Do not proceed until the runtime compatibility issue is resolved.

If the package plan is safe for your environment, install Docker:

```bash
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

### Step 6: Start Docker service

```bash
sudo systemctl enable --now docker
```

### Step 7: Verify Docker installation

```bash
sudo docker version
sudo docker images
sudo docker ps
```

### Step 8: Provide Docker access to the Ubuntu user

```bash
sudo usermod -aG docker $USER
```

Refresh group membership:

```bash
newgrp docker
```

Now execute:

```bash
docker version
docker images
docker ps
```

---

## 3. Important Docker and Containerd Commands

| Command | Description |
|---|---|
| `docker images` | Lists Docker images |
| `docker ps` | Lists running Docker containers |
| `docker ps -a` | Lists all Docker containers |
| `docker run nginx` | Runs an Nginx container |
| `crictl images` | Lists images available through the CRI runtime |
| `crictl ps` | Lists running containers through the CRI runtime |

## 4. Docker vs Containerd

**Docker:** A container platform used to build, run, and manage containers.

**Containerd:** A container runtime responsible for managing container lifecycle operations.

Kubernetes can use containerd directly without requiring Docker Engine.

Note: Docker and containerd may maintain separate image stores. Images downloaded using Docker may not automatically appear in Kubernetes.

**Security note:** Membership in the Docker group provides effectively root-level privileges on the host. Only add trusted users.
