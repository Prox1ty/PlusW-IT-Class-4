# PlusW-IT-Class-4 — Docker Fundamentals for Application Containerization

LinkedIn Post: https://www.linkedin.com/feed/update/urn:li:activity:7536680447552937985/

This repository contains my static portfolio website packaged into a lightweight **Nginx (`nginx:alpine`)** Docker container and deployed on an **Ubuntu AWS EC2 (`t3.micro`)** instance. It was built as the lab exercise for **Plus W IT Class 4**.

---

## Project Structure

```text
.
├── Dockerfile
├── .dockerignore
├── index.html
├── css/
├── js/
├── deploy/
├── docs/
└── README.md
```

---

## Deployment Workflow

### 1. AWS EC2 Instance & Security Group Setup
* Launched an Ubuntu **EC2 `t3.micro`** instance with the default **8 GB gp3 EBS** root volume.
* Configured the EC2 **Security Group** inbound rules to allow:
  * **SSH (Port 22)** for remote administration.
  * **HTTP (Port 80)** from `0.0.0.0/0` so external traffic can reach the containerized web server.
* Connected to the server via SSH:
  ```bash
  ssh -i <your-key>.pem ubuntu@<EC2_PUBLIC_IP>
  ```

---

### 2. Installing Docker on Ubuntu EC2
Installed Docker Engine using Ubuntu's package manager and enabled the Docker daemon so it starts automatically on boot:

```bash
# Update package index and install Docker
sudo apt update
sudo apt install -y docker.io

# Enable and start the Docker service
sudo systemctl enable --now docker

# (Optional) Allow the ubuntu user to run Docker commands without sudo
sudo usermod -aG docker $USER
newgrp docker
```

*(Note: If host-level Nginx was previously installed on port 80, stop/disable it via `sudo systemctl disable --now nginx` so the Docker container can bind to host port `80`.)*

---

### 3. Pulling Nginx & Testing Port Mapping
Verified Docker networking and port forwarding by pulling the official **Nginx** image and mapping host port `80` to container port `80`:

```bash
docker pull nginx:alpine
docker run -d --name test-nginx -p 80:80 nginx:alpine
```

After verifying the default Nginx welcome page at `http://<EC2_PUBLIC_IP>/`, stopped and removed the test container:

![Default Nginx welcome page served from the test container](docs/screenshots/nginx-welcome.png)

```bash
docker stop test-nginx && docker rm test-nginx
```

---

### 4. Creating the `Dockerfile` and `.dockerignore`
Opening a shell in a container running the standard (Debian-based) `nginx` image shows that its default web root, `/usr/share/nginx/html`, only holds the stock `index.html` and `50x.html` pages:

![Listing the default Nginx web root inside a container](docs/screenshots/nginx-default-webroot.png)

Created a custom `Dockerfile` in the project root using `nginx:alpine` as the base image and copying only the static frontend assets (`index.html`, `css/`, and `js/`) into that web root, replacing the stock page:

```dockerfile
FROM nginx:alpine

COPY index.html /usr/share/nginx/html/
COPY css/ /usr/share/nginx/html/css/
COPY js/ /usr/share/nginx/html/js/
```

Added a `.dockerignore` file to keep non-runtime files out of the Docker build context:

```dockerignore
.git
.gitignore
README.md
docs
deploy
Dockerfile
.dockerignore
```

---

### 5. Building and Running the Custom Container
Built the Docker image and launched the container in detached mode:

```bash
# Build the image
docker build -t portfolio:1.0 .

# Run the container mapping host port 80 -> container port 80
docker run -d -p 80:80 --name portfolio portfolio:1.0
```

![Building the image, starting the container and checking it with docker ps](docs/screenshots/docker-build-run.png)

Then enabled automatic restart, so the container comes back after a reboot or crash:

```bash
docker update --restart unless-stopped portfolio
```

---

### 6. Verification & Maintenance Commands
* **Check running containers:**
  ```bash
  docker ps
  ```
* **Verify HTTP response locally:**
  ```bash
  curl -I http://localhost:80
  ```
* **Check disk usage on the 8 GB EBS volume / prune unused images:**
  ```bash
  df -h /
  docker system prune -a
  ```
* **Access live site:** Open `http://<EC2_PUBLIC_IP>/` in a browser. *(Note: Stopping and restarting an EC2 instance without an Elastic IP assigns a new dynamic Public IPv4 address, while keeping all EBS disk data and Docker containers intact.)*
* **Follow the container's access logs:**
  ```bash
  docker logs -f portfolio
  ```

![Portfolio served from the container, with the Nginx access logs alongside](docs/screenshots/docker-live.png)
