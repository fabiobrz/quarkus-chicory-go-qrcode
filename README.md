### Live reload demo

Here quarkus-chicory is used to integrate a Go exported function that generates QR codes in a Quarkus application.
Initially, a QR code image is created, then the Go source is modified to use a higher resolution.
In Dev mode, the WASM payload is hot-reloaded and a new image is generated.

![Demo](./qc-demo.gif)

