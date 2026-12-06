
# Build stage
FROM golang:latest AS builder

WORKDIR /app/backend

COPY go.mod go.sum ./
RUN go mod download

COPY . .

RUN CGO_ENABLED=0 \
    GOOS=linux \
    GOARCH=amd64 \
    go build \
    -trimpath \
    -ldflags="-s -w" \
    -o server \
    ./cmd/api

# Runner stage
FROM scratch

WORKDIR /app/backend

COPY --from=builder /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/
COPY --from=builder /app/backend/server ./server

USER 65532:65532

EXPOSE 8080

ENTRYPOINT ["./server"]
