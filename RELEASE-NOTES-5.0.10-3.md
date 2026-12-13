# Node-RED Studio 5.0.10.3 for TOS 7

TOS 7 Docker application package (four files) for [Node-RED](https://github.com/node-red/node-red).
Upstream Node-RED remains **5.0.10**.

The display name is now **Node-RED Studio**, so the application can be
distinguished from other Node-RED packages in the App Center.

## Changes

- Administrator authentication is enabled by default. On first start a random
  password is generated and written to
  `DockerAppData/node-red/data/initial_admin_password` with mode `0600`.
- `functionExternalModules` is disabled by default.
- The container runs as UID/GID `1000:1000` with `no-new-privileges`, without
  privileged mode.
- Added memory, CPU and PID limits, and JSON log rotation.
- Tightened permissions on the data directory and sensitive files.
- Added a privacy policy (`PRIVACY.md`) covering data storage, retention,
  user rights, third-party services and the deletion channel.
- Added license notices and attribution for upstream Node-RED and the
  container image components.
- Increased the healthcheck start period so first start has enough time to
  initialize the data directory.
- Switched to the upstream `5.0.10-minimal` image variant to reduce the base
  image attack surface. The Node-RED version remains 5.0.10.

## Assets

| Architecture | File | SHA-256 |
|---|---|---|
| x86_64 | `node-red_x86_64.tar.gz` | `40b8977961b47f3b9325cbc3b393d59c320f5528a3c850c1505119cfaa83c9ee` |
| aarch64 | `node-red_aarch64.tar.gz` | `a4d88d80c4c89d746c8d9580095284c3da3fb44f0eed493d7b258cda6b19775d` |

## Details

- Upstream image: `nodered/node-red:5.0.10-minimal` (`linux/amd64`, `linux/arm64`)
- `application_type`: `docker`; `compose_project`: `node-red`; `depend`: `["DockerEngine"]`
- Web UI: host `11880` → container `1880`
- Container user: `1000:1000` (non-root)
- Data: `/Volume1/DockerAppData/node-red/data` → `/data` (flows, settings and
  installed nodes)
- Admin login: `admin` plus the password from
  `DockerAppData/node-red/data/initial_admin_password`
- Web UI is plain HTTP; use a TLS-terminating reverse proxy before exposing it
  to untrusted networks.

## Validation

- x86_64: direct compose lifecycle passed on a TOS 7.1 test environment with
  the final package (2026-12-13): cold start, healthcheck healthy, web UI
  reachable, admin authentication enabled (401 without token, 200 with editor
  login), non-root UID 1000, memory/CPU/PID limits, log rotation, stop/start,
  `down`/recreate, and data retention.
- aarch64: build and static validation only; no ARM hardware available.

## License

Upstream Node-RED is licensed under **Apache-2.0**.
Source: <https://github.com/node-red/node-red>. This package distributes only
the TOS integration files and does not modify the upstream application.
