# This repository-local derivative keeps its tools out of the shared Python image.
# The readable release tag identifies the base; the index digest is authoritative.
FROM adregistry.fnal.gov/dev-containers/python:3.12-20261022-d9d7f4f@sha256:d850fcadb6b9cae4563998ced7ed864ec64ad3c640ccbf1f831199f917d6096c

USER root
COPY setup.sh /tmp/devcontainer-setup.sh
RUN bash /tmp/devcontainer-setup.sh \
    && rm -f /tmp/devcontainer-setup.sh
USER dev
