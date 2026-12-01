# This repository-local derivative keeps its tools out of the shared Python image.
# The readable release tag identifies the base; the index digest is authoritative.
FROM adregistry.fnal.gov/dev-containers/python:3.12-20261022-d9d7f4f@sha256:d850fcadb6b9cae4563998ced7ed864ec64ad3c640ccbf1f831199f917d6096c

USER root
COPY setup.sh /tmp/devcontainer-setup.sh
RUN bash /tmp/devcontainer-setup.sh \
    && rm -f /tmp/devcontainer-setup.sh
USER dev
# Upgrade pip itself to replace its vendored urllib3 and msgpack. Keep the wheel
# and its hash paired. Override uv's managed-environment guard only for this
# verified wheel at image build time; keep the guard for normal use.
RUN set -eu; \
    tmp_dir=$(mktemp -d); \
    trap 'rm -rf "$tmp_dir"' EXIT; \
    wheel="$tmp_dir/pip-26.3-py3-none-any.whl"; \
    curl -fsSL -o "$wheel" https://files.pythonhosted.org/packages/07/25/ee8c38ae72d66b844ce8eb9711ba905dba21ca1a8a0c960057c41cd23337/pip-26.3-py3-none-any.whl; \
    printf '%s  %s\n' f3b60b20ffaadd4415ed7957212a38ac63fa4c5fa375bd0f4a797777940fad13 "$wheel" | sha256sum --check; \
    uv --no-cache pip install --python "$(command -v python)" --managed-python --no-python-downloads \
      --break-system-packages --offline --no-index --no-deps "$wheel"
