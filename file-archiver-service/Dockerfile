FROM golang:1.27.5-alpine@sha256:116c17d8c68fa18fe4d06e6701246279c4640780f2b45d91282fa33b3bc8e3b1 AS build

WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o /out/file-archiver-service ./cmd/file-archiver-service

FROM alpine:3.25@sha256:69447917796609cfd4bc55d0e4989e311549510ca3c5ee4eb768e25dce5f78bc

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
