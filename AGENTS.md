# Spoolroom Tailscale helper

The watcher launches the Go helper in `main.go` and exchanges newline-delimited
JSON over stdin and stdout. Preserve the [protocol and proxy rules](README.md)
when changing command handling. Treat sign-in URLs and device state as private.

Use the Go version in `go.mod`. Run `go vet ./...` and `go test -race ./...`.
For build or dependency changes, follow the [build commands](README.md#building)
and the [CI workflow](.github/workflows/ci.yml), including the notices and
reproducibility checks. [Device proof](PROOF.md) records a separate verification
step using the built helper.

A push to a `v*` tag starts the [release workflow](.github/workflows/release.yml).
Get approval for the named release before tagging. A passing PR check establishes
the tested revision. Confirm the release assets separately before changing watcher pins.
