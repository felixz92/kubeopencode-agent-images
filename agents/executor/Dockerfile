# Mecatl environment (executor) image for Go/templ projects — Brood Box base
#
# A digest-pinnable environment image for Mecatl execution templates,
# carrying the toolchain for Go projects that use templ and Taskfile:
#
# - templ (a-h/templ), prebuilt release binary
# - gopls (golang.org/x/tools/gopls), built in a BUILDPLATFORM builder stage
#   and cross-compiled for the target platform (no QEMU in the build)
# - openspec (Fission-AI/OpenSpec), global npm package
# - Task (go-task / Taskfile), prebuilt release binary. The base already
#   ships task; it is (re-)installed pinned here so the version does not
#   depend on the base image contents.
#
# The base (ghcr.io/stacklok/brood-box/base) is a Wolfi image shipping a full
# toolchain: Go, Node/npm, Python/pip, gcc, git, curl, jq, ripgrep,
# golangci-lint and goimports.
#
# Mecatl environment image contract
# (https://mecatl.dev/docs/operating/mecak8s/native-execution#choose-an-environment-image):
# the provider runs commands as UID/GID 65532 with a read-only rootfs and
# HOME=/workspace, ignoring ENTRYPOINT/CMD. All tools here live on the
# shared PATH (/usr/local/bin, /usr/bin) with world-readable permissions,
# the base ships the /etc/passwd entry for UID 65532, and nothing is
# written to /workspace, /tmp or /.mecatl at build time. Reference this
# image by manifest digest in the recipe — Mecatl only accepts
# digest-pinned environment images.
#
# Base: ghcr.io/stacklok/brood-box/base (Wolfi), pinned by digest

# Versions (kept in sync with .github/workflows/build.yml env)
# templ (a-h/templ): https://github.com/a-h/templ/releases
ARG TEMPL_VERSION=v0.3.1118
# gopls release: https://github.com/golang/tools/tags (gopls/vX.Y.Z)
ARG GOPLS_VERSION=v0.25.0
# openspec (https://github.com/Fission-AI/OpenSpec) via npm
ARG OPENSPEC_VERSION=2.4.2
ARG TASK_VERSION=3.55.0

# Pinned by digest (multi-arch OCI index, linux/amd64 + linux/arm64)
ARG BASE_IMAGE=ghcr.io/stacklok/brood-box/base@sha256:1ccec226b30168f0279b5cad97a2a159ca204e44eb0bc8ca24c521a7977a1d97

# Cross-compile stage: same pinned image, forced to the build host's platform
# so `go install` runs natively and cross-compiles via GOARCH (the devbox
# image's golangci-lint segfaults under QEMU; Go's own cross-compile avoids
# emulation entirely).
FROM --platform=$BUILDPLATFORM ${BASE_IMAGE} AS gopls-builder

ARG GOPLS_VERSION
ARG TARGETOS
ARG TARGETARCH

ENV CGO_ENABLED=0 \
    GOPATH=/build/gopath \
    GOCACHE=/build/gopath/gocache
# GOOS/GOARCH must be exported to the go command (ARG alone is not in the
# environment) or it builds for the builder's native platform and the
# wrong-architecture binary would be copied into the target stage. A native
# build (BUILDPLATFORM == target) lands in $GOPATH/bin, a cross build in
# $GOPATH/bin/$GOOS_$GOARCH; normalize to /out either way. The base ships
# Go 1.27.5 >= gopls v0.25's requirement; with a future gopls needing a
# newer Go, the default GOTOOLCHAIN=auto downloads it on the fly.
RUN set -eux; \
    GOOS="${TARGETOS}" GOARCH="${TARGETARCH}" \
      go install golang.org/x/tools/gopls@${GOPLS_VERSION}; \
    src="/build/gopath/bin/gopls"; \
    [ -f "$src" ] || src="/build/gopath/bin/${TARGETOS}_${TARGETARCH}/gopls"; \
    mkdir -p /out; \
    cp "$src" /out/gopls

FROM ${BASE_IMAGE}

ARG TEMPL_VERSION
ARG GOPLS_VERSION
ARG OPENSPEC_VERSION
ARG TASK_VERSION

COPY --from=gopls-builder /out/gopls /usr/local/bin/gopls

# templ: prebuilt release binary onto the global PATH
# (asset naming matches the brood-box base convention: x86_64 / arm64)
RUN set -eux; \
    case "$(uname -m)" in x86_64) tarch=x86_64 ;; aarch64) tarch=arm64 ;; *) echo "unsupported arch: $(uname -m)" >&2; exit 1 ;; esac; \
    curl -fsSL "https://github.com/a-h/templ/releases/download/${TEMPL_VERSION}/templ_Linux_${tarch}.tar.gz" \
      | tar -xz -C /usr/local/bin templ

# Task (go-task): prebuilt release binary onto the global PATH
# https://taskfile.dev/docs/installation
RUN set -eux; \
    arch="$(uname -m | sed 's/x86_64/amd64/;s/aarch64/arm64/')"; \
    curl -fsSL "https://github.com/go-task/task/releases/download/v${TASK_VERSION}/task_linux_${arch}.tar.gz" \
      | tar -xz -C /usr/local/bin task

# openspec: global npm package (node + npm ship in the base).
# Binary on PATH is `openspec`.
RUN npm install -g @fission-ai/openspec@${OPENSPEC_VERSION}

# Git credential relay for mecatl sessions (baked so sessions need no
# setup): rewrite the two private git hosts to the namespace-local relay,
# which adds credentials server-side — no token is carried or issued here —
# and trust the relay's TLS through the provider CA executor pods mount at
# a fixed path. Scope: the CA override applies to the relay host only, and
# the rewrites cover exactly github.com and forgejo.zippelf.de; other
# hosts and direct TLS to them are unchanged. Values mirror the runtime
# setup the private-repos skill prescribed
# (felixz92/homelab 50_apps/mecatl/skills/private-repos); see the homelab
# design doc 2026-12-24-mecatl-executor-image-git-relay-config-design.md.
RUN set -eux; \
    git config --system \
      'url.https://git-credential-proxy.mecatl-execution.svc/github.com/.insteadOf' 'https://github.com/'; \
    git config --system \
      'url.https://git-credential-proxy.mecatl-execution.svc/forgejo.zippelf.de/.insteadOf' 'https://forgejo.zippelf.de/'; \
    git config --system \
      'http.https://git-credential-proxy.mecatl-execution.svc.sslCAInfo' '/etc/mecatl-executor/provider/ca.crt'

# Sanity checks + record versions
RUN set -eux; \
    go version; \
    gopls version; \
    templ version; \
    task --version; \
    openspec --version; \
    echo "gopls ${GOPLS_VERSION} / templ ${TEMPL_VERSION} / task ${TASK_VERSION} / openspec ${OPENSPEC_VERSION} / $(go version)" \
      > /image-extra-versions

# Mecatl executor Pods run as UID/GID 65532 (nonroot, per the environment
# image contract) with a read-only rootfs; default the image to the same
# identity.
USER 65532:65532

# Contract check: every tool must execute under the Mecatl runtime identity
# (UID 65532) with no writable rootfs or private-home assumptions. The
# relay git config must read through as this identity too: if /etc/gitconfig
# were not world-readable (or parsed per-user only), sessions would silently
# lose the baked setup.
RUN set -eux; \
    templ version; \
    gopls version; \
    task --version; \
    openspec --version; \
    test "$(git config --system --get 'url.https://git-credential-proxy.mecatl-execution.svc/github.com/.insteadOf')" = 'https://github.com/'; \
    test "$(git config --system --get 'url.https://git-credential-proxy.mecatl-execution.svc/forgejo.zippelf.de/.insteadOf')" = 'https://forgejo.zippelf.de/'; \
    test "$(git config --system --get 'http.https://git-credential-proxy.mecatl-execution.svc.sslCAInfo')" = '/etc/mecatl-executor/provider/ca.crt'; \
    test -z "$(git config --system --get 'install.sslCAInfo' || true)"
