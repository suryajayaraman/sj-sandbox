
FROM nvidia/cuda:12.8.2-devel-ubuntu22.04

ENV DEBIAN_FRONTEND=noninteractive

# Basic development dependencies
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    gcc-11 g++-11 \
    cmake \
    ninja-build \
    git \
    curl \
    wget \
    pkg-config \
    gdb \
    clang \
    clang-format \
    ccache \
    sudo \
    python3 \
    python3-pip \
    python3-dev \
    libeigen3-dev \
    libopencv-dev \
    libyaml-cpp-dev \
    libspdlog-dev \
    libgl1 \
    libglib2.0-0 \
    ffmpeg \
    ca-certificates \
    && rm -rf /var/lib/apt/lists/*

# Use GCC 11 as the default compiler
ENV CC=/usr/bin/gcc-11
ENV CXX=/usr/bin/g++-11

# Create a non-root development user.
ARG USERNAME=vscode
ARG USER_UID=1000
ARG USER_GID=1000

RUN groupadd --gid ${USER_GID} ${USERNAME} \
    && useradd --uid ${USER_UID} --gid ${USER_GID} \
       -m -s /bin/bash ${USERNAME} \
    && echo "${USERNAME} ALL=(ALL) NOPASSWD:ALL" \
       > /etc/sudoers.d/${USERNAME} \
    && chmod 0440 /etc/sudoers.d/${USERNAME}

# Workspace
RUN mkdir -p /workspaces \
    && chown -R ${USERNAME}:${USERNAME} /workspaces

ENV NVIDIA_VISIBLE_DEVICES=all
ENV NVIDIA_DRIVER_CAPABILITIES=compute,utility,video

WORKDIR /workspaces

USER ${USERNAME}

CMD ["/bin/bash"]
