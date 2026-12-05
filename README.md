# Node-RED for TOS 7 · Docker application

TOS 7 Docker application package for Node-RED (package version `5.0.10-1`).
App Center installs it through DockerEngine and runs the upstream `nodered/node-red:5.0.10` image.

## Package

```text
node-red_<arch>.tar.gz
├── config.ini
├── node-red.lang
├── node-red.svg
└── docker-compose.yml
```

- `application_type`: `docker`
- `compose_project`: `node-red`
- `depend`: `["DockerEngine"]`
- Web UI: `x-app-meta.web` port `11880`, protocol `http`
- Web: host `11880` → container `1880`
- Data: /Volume1/DockerAppData/node-red/data:/data
- Container user: `1000:1000`

## Requirements

- TOS 7.1, x86_64 (`amd64`) or aarch64 (`arm64`)
- DockerEngine installed and enabled in App Center
- Host port `11880` free

## Build

```bash
./build.sh x86_64
./build.sh aarch64
```

## Install

Docker applications are installed by App Center from the online package; the
local `/app/install/manual` path does not support Docker applications. For
local functional validation, extract the package and run `docker compose up -d`.

## Notes

- Apache-2.0
-  首次打开无需登录；建议在 settings.js 配置 adminAuth 保护编辑器。
- Upstream: https://github.com/node-red/node-red

## License

Apache-2.0. Upstream: https://github.com/node-red/node-red
