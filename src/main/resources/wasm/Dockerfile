FROM tinygo/tinygo:0.34.0
USER root
WORKDIR /build

COPY go.mod go.sum ./
RUN go mod download

COPY main.go ./

RUN chown -R 1001:1001 /build
RUN chmod -R 644 /build
RUN tinygo build -o qr-generator.wasm -target=wasi main.go

ENTRYPOINT ["cat", "qr-generator.wasm"]
