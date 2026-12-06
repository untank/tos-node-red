# Node-RED 5.0.10-2 for TOS 7

TOS 7 Docker application package (four files) for [Node-RED](https://github.com/node-red/node-red).

Documentation revision: expanded the app-center descriptions with the visual
flow editor, node library and runtime features, rewrote the important notes,
and updated the publisher to `Lesmor`. The upstream image and features are
unchanged.

## Assets

| Architecture | File | SHA-256 |
|---|---|---|
| x86_64 | `node-red_x86_64.tar.gz` | `de9d4e0091f0e6d95a4f6e7859f3ad039950875d9378c20e7b01683176dda2d3` |
| aarch64 | `node-red_aarch64.tar.gz` | `6b3057274d9577f4873a4e9717896ca1da52f54dde1cafcd6858b66d777e3381` |

## Details

- Upstream image: `nodered/node-red:5.0.10` (`linux/amd64`, `linux/arm64`)
- `application_type`: `docker`; `compose_project`: `node-red`; `depend`: `["DockerEngine"]`
- Web UI: host `11880` → container `1880`
- Container user: `1000:1000` (non-root)
- Data: `/Volume1/DockerAppData/node-red/data` → `/data` (flows, settings and
  installed nodes)
- No login protection by default. Configure `adminAuth` in
  `DockerAppData/node-red/data/settings.js` and restart the container.

## Validation

- x86_64: TOS 7.1.0498-beta, App Center 1.1.0012. Direct `docker compose`
  validation with the package above: cold start and restart both healthy, web
  UI HTTP 200, process running as UID 1000, and the existing data directory was
  mounted.
- aarch64: build and static validation only; no ARM hardware was available.

## License

Upstream Node-RED is licensed under **Apache-2.0**. Source:
<https://github.com/node-red/node-red>. This package distributes only the TOS
integration files and does not modify the upstream application.
