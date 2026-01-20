### Live reload demo

Quarkus Chicory is used to leverage a Go exported function that generates QR codes in a Quarkus application.
Initially, a 256*256 pixel QR code is created, then the Go source is modified to use a 512*512 pixel 
resolution. In Dev mode, the WASM payload is hot-reloaded and a new image is generated.

![Demo](./qc-demo.gif)

