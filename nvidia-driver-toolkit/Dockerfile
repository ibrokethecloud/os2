#FROM registry.opensuse.org/isv/rancher/harvester/os/dev/main/baseos-headers:latest
FROM rancher/harvester-nvidia-driver-toolkit:v1.8-20260424

ARG TARGETARCH
RUN VERSION=$(curl -sSfL "https://dl.k8s.io/release/stable.txt") && \
    DOWNLOAD_URL="https://dl.k8s.io/release/${VERSION}/bin/linux/${TARGETARCH}/kubectl" && \
    curl -sSfLO "${DOWNLOAD_URL}" && \
    EXPECTED_HASH=$(curl -sSfL "${DOWNLOAD_URL}.sha256") && \
    echo "${EXPECTED_HASH}  kubectl" | sha256sum -c - && \
    install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl && \
    rm kubectl

COPY --from=nvcr.io/nvidia/k8s/container-toolkit:v1.17.8-ubuntu20.04 /work/nvidia-toolkit /usr/bin/nvidia-toolkit
COPY --from=nvcr.io/nvidia/k8s/container-toolkit:v1.17.8-ubuntu20.04 /usr/bin/nvidia-container-runtime.cdi /usr/bin/nvidia-container-runtime.cdi
COPY --from=nvcr.io/nvidia/k8s/container-toolkit:v1.17.8-ubuntu20.04 /usr/bin/nvidia-container-runtime.legacy /usr/bin/nvidia-container-runtime.legacy

ENV NVIDIA_CONTAINER_TOOLKIT_VERSION=1.19.1-1

RUN sudo zypper ar https://nvidia.github.io/libnvidia-container/stable/rpm/nvidia-container-toolkit.repo
RUN sudo zypper --gpg-auto-import-keys install -y \
      nvidia-container-toolkit-${NVIDIA_CONTAINER_TOOLKIT_VERSION} \
      nvidia-container-toolkit-base-${NVIDIA_CONTAINER_TOOLKIT_VERSION} \
      libnvidia-container-tools-${NVIDIA_CONTAINER_TOOLKIT_VERSION} \
      libnvidia-container1-${NVIDIA_CONTAINER_TOOLKIT_VERSION}

COPY entrypoint.sh /bin/entrypoint.sh
ENTRYPOINT ["/bin/entrypoint.sh"]
