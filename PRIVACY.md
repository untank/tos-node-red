# Node-RED Studio Privacy Policy

Effective date: 2026-12-19

This privacy policy describes the TOS 7 application package **Node-RED Studio**
(`node-red`). It covers the integration files in this repository and the
container configuration they deploy. Node-RED itself is an upstream open-source
project; its own documentation and privacy practices also apply.

## 1. Scope

The application package installs the upstream `nodered/node-red:5.0.12-minimal`
image and runs it as a non-root container. The package itself does not operate a
remote service, does not create an account, and does not send telemetry.

## 2. Data stored by the application

Node-RED stores the following data in the application data directory on the
NAS, by default:

- flows and flow credentials;
- editor and runtime settings, including the administrator password hash;
- installed palette nodes and their files;
- runtime logs and temporary files.

The default data location is:

```text
/Volume1/DockerAppData/node-red/data
```

The data stays on the NAS. The package does not upload it to the publisher or
to TerraMaster.

## 3. Retention

Data is retained until the user deletes it. The application does not apply an
automatic retention period and does not create backups outside the data
directory. Backups are the user's responsibility.

## 4. User rights and deletion channel

The user can:

- view and edit flows through the Node-RED editor;
- export flows as JSON;
- correct or delete flow data through the editor or by editing the data
  directory;
- delete all application data by removing
  `/Volume1/DockerAppData/node-red/data`, or by uninstalling the application
  with the data-removal option.

To request information about this policy, open an issue at:

<https://github.com/untank/tos-node-red/issues>

## 5. Security measures

- The container runs as UID/GID `1000:1000`, not as root.
- The container uses `no-new-privileges` and does not run in privileged mode.
- Administrator authentication is enabled by default. On first start the
  application generates a random password and stores it in
  `DockerAppData/node-red/data/initial_admin_password` with mode `0600`.
  The user should change the password after the first login.
- `functionExternalModules` is disabled by default, so function nodes cannot
  install arbitrary npm packages at runtime.
- The data directory and sensitive files are restricted to the application
  user.
- Container memory, CPU, PID and log-size limits are configured.
- The web UI is served over plain HTTP on host port `11880`. For access from
  untrusted networks, place it behind a TLS-terminating reverse proxy. Do not
  expose port `11880` directly to the internet.

The user is responsible for the security of flows, installed nodes, credentials
stored in flows, and any external services those flows call.

## 6. Third-party services and API disclosure

The package itself does not call third-party APIs by default and does not send
telemetry. The following interactions can occur when DockerEngine installs the
package or when the user uses Node-RED features. They are listed here with the
endpoint contacted, the data sent and the destination or region of transfer:

| Service / endpoint | When it is contacted | Data sent | Destination / region |
|---|---|---|---|
| Docker Hub: `registry-1.docker.io`, `auth.docker.io`, `production.cloudflare.docker.com` | Container image pull when the package is installed or recreated by DockerEngine | Standard registry request metadata (for example IP address, user agent and requested image tag) | Docker Hub infrastructure and global CDN; region depends on the user's network |
| npm registry: `registry.npmjs.org` | The user opens the palette manager, searches for nodes, checks node updates or installs or removes a node | Search terms, package names and versions, and standard HTTP request metadata (IP address, user agent); npm authentication token only if the user configures one | npm registry infrastructure (public registry, global CDN); region depends on the user's network |
| Node-RED flow library: `flows.nodered.org` | The user browses, searches for or imports a flow through the editor | Flow search terms, requested flow identifiers, and standard HTTP request metadata (IP address, user agent) | OpenJS Foundation hosted service (global); region depends on the user's network |
| Endpoints configured by the user in flows or nodes | A flow or installed node makes a request to an external service | Defined by the flow, node and credentials the user installs or configures | Chosen by the user in the flow/node configuration; not controlled by this package |

No third-party API is called during normal container start-up unless the user
opens the palette manager, imports a flow or deploys a flow that contacts an
external service. No data is sent to the publisher. Node-RED core does not
include telemetry or analytics.

## 7. Data sharing

The package does not sell, rent, or share application data. Data is shared only
when the user configures a flow or node to send it to an external service.

## 8. Changes to this policy

Material changes will be published in this repository and noted in the
application release notes.

## 9. License notices and attribution

- Node-RED is Copyright OpenJS Foundation and other contributors and is
  licensed under the Apache License 2.0.
  Upstream: <https://github.com/node-red/node-red>
- The TOS integration files in this repository are licensed under the Apache
  License 2.0. See `LICENSE`.
- The container image includes Node.js, Alpine Linux packages and other
  third-party components. Their licenses are included in the image and in the
  corresponding upstream distributions.
- Node-RED and the Node-RED logo are trademarks of the OpenJS Foundation. This
  package is an independent integration and is not an official OpenJS
  Foundation product.

## 10. Contact

Publisher: Lesmor

Issues and privacy questions:

<https://github.com/untank/tos-node-red/issues>
