# ddns-updater-doh

Minimal DoH-only patch for [qdm12/ddns-updater](https://github.com/qdm12/ddns-updater), based on official `v2.10.0`.

The build workflow checks out upstream `v2.10.0`, applies `patches/doh-v2.10.0.patch`, runs `go test ./...`, and pushes a `linux/amd64` image to GHCR on `v*-doh.*` tags.

Patch source: upstream PR #1243 (`feat(resolver): add DNS over HTTPS client`, open, commit `2189a19`). Only the DoH resolver and provider HTTP dial changes are included.

Environment variable added by the patch:

- `RESOLVER_DOH_URL`, for example `https://dns.alidns.com/dns-query`

Image name: `ghcr.io/OWNER/ddns-updater-doh:<tag>`.
