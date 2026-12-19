# Node-RED Studio for TOS 7 · Docker application

TOS 7 Docker application package for Node-RED, display name **Node-RED Studio**
(package version `5.0.12.1`). App Center installs it through DockerEngine and
runs the upstream `nodered/node-red:5.0.12-minimal` image.

The display name includes a suffix so the application can be distinguished
from other Node-RED packages in the App Center.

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
- `relation`: `["docker", "DockerEngine"]`
- Web UI: `x-app-meta.web` port `11880`, protocol `http`
- Web: host `11880` → container `1880`
- Data: `/Volume1/DockerAppData/node-red/data:/data`
- Container user: `1000:1000`

## Requirements

- TOS 7.1, x86_64 (`amd64`) or aarch64 (`arm64`)
- DockerEngine installed and enabled in App Center
- Host port `11880` free

## Security defaults

- Administrator authentication is enabled by default. On first start the
  container generates a random password and writes it to
  `DockerAppData/node-red/data/initial_admin_password` with mode `0600`.
  Open the app, log in as `admin`, and change the password.
- `functionExternalModules` is disabled, so function nodes cannot install
  arbitrary npm packages at runtime.
- The container runs as UID/GID `1000:1000`, without privileged mode, with
  `no-new-privileges`.
- Memory, CPU, PID and log-size limits are configured.
- The data directory and sensitive files are restricted to the application
  user.
- The web UI is plain HTTP on port `11880`. Use a TLS-terminating reverse proxy
  before exposing it to untrusted networks.

If the administrator password is lost, stop the container, remove
`DockerAppData/node-red/data/settings.js`, and start it again. A new random
password is generated. The existing flows are not removed.

## Data

Flows, settings, credentials and installed nodes are stored in
`/Volume1/DockerAppData/node-red/data`. Back up this directory before an
upgrade or reinstall.

## Build

```bash
./build.sh x86_64
./build.sh aarch64
```

The build produces `dist/node-red_<arch>.tar.gz` with exactly the four files
above.

## Install

Docker applications are installed by App Center from the online package; manual
installation of Docker applications is not supported. For local functional
validation, extract the package and run:

```bash
docker compose up -d
```

## Privacy

See [PRIVACY.md](PRIVACY.md) for data storage, retention, user rights, security
measures, third-party services and the deletion channel. The third-party
disclosure lists the endpoints contacted, the data sent and the destination or
region of transfer for Docker Hub, the npm registry, the Node-RED flow library
and user-configured endpoints. The package sends no telemetry.

## License notices

- Node-RED is Copyright OpenJS Foundation and other contributors and is
  licensed under the Apache License 2.0.
  Upstream: <https://github.com/node-red/node-red>
- This TOS integration package is licensed under the Apache License 2.0. See
  `LICENSE`.
- The container image includes Node.js, Alpine Linux packages and other
  third-party components under their respective licenses.
- Node-RED and the Node-RED logo are trademarks of the OpenJS Foundation. This
  package is an independent integration.
