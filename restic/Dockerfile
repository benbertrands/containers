# restic, plus what a restic backup through Google Drive needs around it.
#
# Upstream publishes docker.io/restic/restic, but it carries only restic and the
# basics (ca-certificates, fuse, openssh-client, tzdata, jq). It has no Google
# Drive backend -- restic reaches Drive only through rclone -- and nothing to
# take a consistent copy of a live SQLite database. This image is upstream's with
# those added:
#   * rclone   restic's `rclone:` backend, for Google Drive
#   * sqlite   sqlite3's online `.backup`, for consistent copies of live databases
#   * setpriv  to run sqlite3 as the database file's owner
#   * bash, findutils, coreutils
#              for the backup script a deployment mounts in; busybox lacks
#              `find -printf` and bash's arrays
#
# Built on upstream's image rather than from scratch so restic itself stays
# exactly what upstream ships. RESTIC_VERSION is both the FROM tag and, via
# .github/workflows/images.yml, the tag pushed to ghcr.io. Renovate bumps it
# through the custom regex manager in renovate.json (datasource=docker); the
# dockerfile manager skips a FROM built from an ARG, so there is one pin, not two.
#
# The added packages are whatever the base's Alpine release serves at build time:
# they are not pinned and ride along with the next restic bump, like every other
# base update here.

# renovate: datasource=docker depName=docker.io/restic/restic
ARG RESTIC_VERSION=0.20.0

FROM docker.io/restic/restic:${RESTIC_VERSION}

ARG RESTIC_VERSION

LABEL org.opencontainers.image.source="https://github.com/benbertrands/containers" \
      org.opencontainers.image.description="restic ${RESTIC_VERSION} with rclone and sqlite3, for backups to Google Drive" \
      org.opencontainers.image.licenses="MIT"

RUN apk add --no-cache rclone sqlite setpriv bash findutils coreutils

# Upstream's entrypoint is kept: it execs restic (under nice/ionice when
# configured), so `podman run <image> snapshots` works as plain restic would. A
# deployment running its own script overrides it with --entrypoint.
