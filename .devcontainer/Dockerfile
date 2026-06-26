FROM pytorch/pytorch:2.8.0-cuda12.8-cudnn9-runtime

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y \
    git curl wget ffmpeg libgl1 libglib2.0-0 sudo \
    && rm -rf /var/lib/apt/lists/*

# Create a non-root user whose UID/GID match the host user (1000:1000). DevPod
# chowns the bind-mounted workspace to the container's remoteUser, so matching
# the host UID means files keep their host ownership instead of flipping to root.
# NOPASSWD sudo lets postCreate install deps into the root-owned conda env.
ARG USERNAME=comfy
ARG USER_UID=1000
ARG USER_GID=1000
RUN groupadd --gid $USER_GID $USERNAME \
    && useradd --uid $USER_UID --gid $USER_GID -m -s /bin/bash $USERNAME \
    && echo "$USERNAME ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/$USERNAME \
    && chmod 0440 /etc/sudoers.d/$USERNAME

USER $USERNAME

EXPOSE 8188
