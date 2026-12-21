FROM golang:1.27.5-alpine@sha256:8a75a689dd0c842764e6df05ff6d8a06fd2c2824f3668352f747bef28e6b39fa AS build

WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o /out/file-archiver-service ./cmd/file-archiver-service

FROM alpine:3.25@sha256:deacde40308b959536d03736c06b3d40e090189155a25fe244ec5c606cf9dc2e

# The archiver account keeps uid/gid 100/101: the E2E tmpfs and existing volumes depend on
# them. Create it before the upgrade, because busybox's post-install adds klogd, which otherwise
# takes uid 100 and moves archiver to 101/102 (temp dir then fails with permission denied).
RUN addgroup -S -g 101 archiver \
  && adduser -S -u 100 -G archiver archiver \
  && apk upgrade --no-cache busybox busybox-binsh ssl_client libcrypto3 libssl3 \
  && mkdir -p /tmp/opencloud-file-archiver \
  && chown archiver:archiver /tmp/opencloud-file-archiver
USER archiver

ENV PORT=8080
ENV FILE_ARCHIVER_TMP_DIR=/tmp/opencloud-file-archiver

WORKDIR /app
COPY --from=build /out/file-archiver-service /app/file-archiver-service

EXPOSE 8080
ENTRYPOINT ["/app/file-archiver-service"]
