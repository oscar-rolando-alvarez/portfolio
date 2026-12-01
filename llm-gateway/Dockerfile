# syntax=docker/dockerfile:1.7

# ---- build ---------------------------------------------------------------
FROM golang:1.27.4-alpine3.24@sha256:70bd7ddea8b6cbe5d6943cde279d6b67feb10cc924fb9100d1d8757c1575b280 AS build
WORKDIR /src
ENV CGO_ENABLED=0 GOFLAGS=-trimpath
COPY go.mod go.sum ./
RUN --mount=type=cache,target=/go/pkg/mod go mod download
COPY . .
ARG VERSION=dev
RUN --mount=type=cache,target=/go/pkg/mod --mount=type=cache,target=/root/.cache/go-build \
    go build -ldflags="-s -w -X main.version=${VERSION}" -o /out/gateway ./cmd/gateway

# ---- runtime -------------------------------------------------------------
# Distroless static: no shell, no package manager, runs as UID 65532.
FROM gcr.io/distroless/static-debian13:nonroot@sha256:8ce6dd87e9823c5b48dcfb2c8604714ccb351ce59607327bcc4957448da279b5
WORKDIR /app
COPY --from=build /out/gateway /app/gateway
COPY configs/ /app/configs/
USER 65532:65532
EXPOSE 8080
ENV GATEWAY_CONFIG=/app/configs/gateway.yaml
ENTRYPOINT ["/app/gateway"]
