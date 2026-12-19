# Node-RED Studio 5.0.12.1 for TOS 7

TOS 7 Docker application package (four files) for Node-RED. Upstream Node-RED
is updated to **5.0.12** and runs from the official
`nodered/node-red:5.0.12-minimal` image.

## Changes

- Upgraded the upstream image from `nodered/node-red:5.0.10-minimal` to the
  latest `nodered/node-red:5.0.12-minimal`, which refreshes the Node.js runtime
  and Alpine base packages to address high-severity component vulnerabilities.
- Expanded the third-party API disclosure in `PRIVACY.md`: it now lists the
  endpoints contacted, the data sent and the destination or region of transfer
  for Docker Hub, the npm registry, the Node-RED flow library and
  user-configured endpoints, and confirms that no telemetry is sent.
- All security defaults are unchanged: administrator authentication is enabled
  by default with a random first-run password, external npm modules are
  disabled in function nodes, the container runs as UID `1000:1000` with
  resource and log limits, and the data directory and sensitive files are
  restricted.

## Assets

| Architecture | File | SHA-256 |
|---|---|---|
| x86_64 | `node-red_x86_64.tar.gz` | `083fe72675dff593e5b0e8d003a184f9c4cee85db5697c809071be9ebe39233f` |
| aarch64 | `node-red_aarch64.tar.gz` | `fab38b54c6b87486a19f5b75e497361056cc5cb0ef04f7111e023ae78ca06318` |

## Details

- Upstream image: `nodered/node-red:5.0.12-minimal` (Docker Hub, `linux/amd64`
  and `linux/arm64`)
- `application_type`: `docker`; `compose_project`: `node-red`; `depend`: `["DockerEngine"]`; `relation`: `["docker", "DockerEngine"]`
- Web UI: host `11880` → container `1880`, plain HTTP
- Container user: `1000:1000` (non-root)
- Data: `/Volume1/DockerAppData/node-red/data` → `/data`
- First open: log in as `admin` with the password from
  `DockerAppData/node-red/data/initial_admin_password`, then change it.

## Validation

- x86_64: full direct Docker Compose lifecycle on a TOS 7.1 test environment
  with root-owned data directories: cold start became healthy, the web UI
  returned HTTP 200, the process ran as UID 1000, `settings.js` and
  `initial_admin_password` were mode `0600`, and stop/start and container
  removal/recreation kept the settings file and administrator password
  unchanged. No privileged mode or host network was used.
- aarch64: build and static validation only; no ARM hardware was available.

## Privacy

See [PRIVACY.md](PRIVACY.md) for data storage, retention, user rights, security
measures, third-party service disclosure and the deletion channel.

## License

Node-RED is Copyright OpenJS Foundation and other contributors and is licensed
under the **Apache License 2.0**. Source:
<https://github.com/node-red/node-red>. This TOS integration package is licensed
under the Apache License 2.0. See `LICENSE`. This package distributes only the
TOS integration files and does not modify the upstream application.
