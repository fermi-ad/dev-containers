# AlmaLinux base for consistency with ACSys/Xpra images.

# ============================================================================
# Build arguments for version management
# Override at build time with: docker build --build-arg PYTHON_VERSION=3.13
# ALMALINUX_VERSION is also the image version tag.
# ============================================================================
ARG ALMALINUX_VERSION=9.8
ARG PYTHON_VERSION=3.12
ARG XPRA_VERSION=7.0.1-10.r1.el9
ARG XPRA_HTML5_CLIENT_VERSION=22.1-1.r0.el9

# ============================================================================
# Base stage: Minimal runtime dependencies
# Shared by all deployment variants (CLI, GUI, Xpra)
# ============================================================================
FROM almalinux/9-base:${ALMALINUX_VERSION}

# Re-declare args for use in this stage
ARG PYTHON_VERSION
ARG XPRA_VERSION
ARG XPRA_HTML5_CLIENT_VERSION

USER root

COPY --chmod=644 .kerberos/krb5.conf /etc/krb5.conf

# Install system dependencies and create non-root user
# Enable EPEL and Xpra repositories, then install Xpra server
# Install curl for start.sh readiness checks and healthchecks
# Install GUI runtime libraries (python already present from `base`)
# Install D-Bus and configure machine ID for Xpra
# Create runtime directories for Xpra with proper permissions
# Combined into single layer to reduce image size
RUN dnf upgrade --refresh -y \
 && dnf autoremove \
 && dnf install -y \
      ca-certificates \
      dbus \
      git \
      krb5-libs \
      krb5-workstation \
      libxcb \
      libxkbcommon \
      libxkbcommon-x11 \
      python${PYTHON_VERSION} \
      python${PYTHON_VERSION}-devel \
      python3-tkinter \
      shadow-utils \
      xcb-util \
      xcb-util-cursor \
      xcb-util-image \
      xcb-util-keysyms \
      xcb-util-renderutil \
      xcb-util-wm \
 && dnf install -y --allowerasing curl \
 && dnf install -y 'dnf-command(config-manager)' \
 && dnf config-manager --set-enabled crb \
 && dnf install -y epel-release \
 && curl -L -o /etc/yum.repos.d/xpra.repo https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/almalinux/xpra.repo \
 && dnf makecache \
 && dnf install -y \
      openbox \
      "xpra-${XPRA_VERSION}" \
      "xpra-audio-${XPRA_VERSION}" \
      "xpra-client-${XPRA_VERSION}" \
      "xpra-client-gtk3-${XPRA_VERSION}" \
      "xpra-codecs-${XPRA_VERSION}" \
      "xpra-codecs-nvidia-${XPRA_VERSION}" \
      "xpra-common-${XPRA_VERSION}" \
      "xpra-filesystem-${XPRA_VERSION}" \
      "xpra-html5-${XPRA_HTML5_CLIENT_VERSION}" \
      "xpra-server-${XPRA_VERSION}" \
      "xpra-x11-${XPRA_VERSION}" \
 && dnf clean all \
 && groupadd pygroup \
 && useradd -m -u 1000 -N -g pygroup pyuser \
 && rm -f /etc/machine-id \
 && dbus-uuidgen --ensure=/etc/machine-id \
 && mkdir -p /run/user/1000 /tmp/runtime-pyuser /tmp/.X11-unix /run/xpra \
 && chown -R pyuser:pygroup /run/user/1000 /tmp/runtime-pyuser /run/xpra \
 && chmod 700 /run/user/1000 /tmp/runtime-pyuser /run/xpra \
 && chmod 1777 /tmp/.X11-unix
