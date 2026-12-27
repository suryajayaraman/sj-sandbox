

# Suitable docker images for development
- `nvidia/cuda:12.8.2-devel-ubuntu22.04`
Component	Version / choice
OS	Ubuntu 22.04
CUDA	12.8.2
GCC	Ubuntu 22.04 GCC 11
C++	C++17
CMake	Ubuntu package (3.22.x)
OpenCV	Ubuntu OpenCV 4.x
Eigen	Ubuntu Eigen 3.x
yaml-cpp	Ubuntu package
Build system	CMake + Ninja
- NVIDIA publishes this development image for Ubuntu 22.04. The devel variant includes the CUDA compiler and development headers, unlike the smaller runtime image.
- Installing libopencv-dev gives you OpenCV 4.x, but does not guarantee CUDA-enabled OpenCV.
- Usually, projects have ~/.devcontainer/ folder, where we can have Dockerfile, devcontainer.json (For VSCode dev containers)

# Setting up CUDA drivers and nvidia* stuff on host (one time)
- Install nvidia drivers corresponding to your host OS and GPU. Verify using `nvidia-smi`
- Install nvidia container toolkit
```
bash
# Add NVIDIA package signing key
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey \
  | sudo gpg --dearmor \
  -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg

# Add NVIDIA package repository
curl -s -L \
  https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list \
  | sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' \
  | sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list

# Install toolkit
sudo apt-get update
sudo apt-get install -y nvidia-container-toolkit

# Configure Docker
sudo nvidia-ctk runtime configure --runtime=docker

# Restart Docker
sudo systemctl restart docker
```
- Verify GPU passthrough independently of our development image
```bash
docker run --rm --gpus all \
  nvidia/cuda:12.8.2-base-ubuntu22.04 \
  nvidia-smi
```

# Useful VSCode + docker commands
- To build docker image from Dockerfile
```bash
# syntax docker build -t <docker image name>:<tag> <path to docker file>
docker build -t image_name:tag .
```
- Usually placed inside .devcontainer folder in workspace in vscode
- Open a repo / workspace inside container, create / use .devcontainer/devcontainer.json
