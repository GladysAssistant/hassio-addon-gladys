# Changelog

## 5.3.7

- Update Gladys Assistant to v5.3.7

## 5.3.6

- Update Gladys Assistant to v5.3.6

## 5.3.5

- Update Gladys Assistant to v5.3.5

## 5.3.4

- Update Gladys Assistant to v5.3.4

## 5.3.3

- Update Gladys Assistant to v5.3.3

## 5.3.2

- Update Gladys Assistant to v5.3.2

## 5.3.1

- Update Gladys Assistant to v5.3.1

## 5.3.0

- Update Gladys Assistant to v5.3.0

## 5.2.1

- Update Gladys Assistant to v5.2.1

## 5.2.0

- Update Gladys Assistant to v5.2.0

## 5.1.4

- Update Gladys Assistant to v5.1.4

## 5.1.3

- Update Gladys Assistant to v5.1.3

## 5.1.1

- Update Gladys Assistant to v5.1.1

## 5.0.4

- Update Gladys Assistant to v5.0.4

## 5.0.3

- Update Gladys Assistant to v5.0.3

## 5.0.2

- Update Gladys Assistant to v5.0.2

## 5.0.1

- Update Gladys Assistant to v5.0.1

## 5.0.0

- Update Gladys Assistant to v5.0.0

## 4.86.1

- Update Gladys Assistant to v4.86.1

## 4.85.0

- Update Gladys Assistant to v4.85.0

## 4.84.4

- Update Gladys Assistant to v4.84.4

## 4.84.3

- Update Gladys Assistant to v4.84.3

## 4.84.2

- Update Gladys Assistant to v4.84.2

## 4.84.1

- Update Gladys Assistant to v4.84.1

## 4.84.0

- Update Gladys Assistant to v4.84.0

## 4.83.0

- Update Gladys Assistant to v4.83.0

## 4.82.0

- Update Gladys Assistant to v4.82.0

## 4.81.0

- Update Gladys Assistant to v4.81.0

## 4.80.0

- Update Gladys Assistant to v4.80.0

## 2.0.2

- Fix: symlink `/var/lib/gladysassistant` → `/data` so Gladys integrations (MQTT, Zigbee2mqtt) write config to the persistent addon data directory

## 2.0.1

- Simplified Dockerfile: removed s6-overlay, use Gladys image directly with a simple run.sh

## 2.0.0

- **Breaking change**: Refactored addon to run Gladys directly (no more Docker-in-Docker)
- Gladys now runs natively inside the addon container
- Data persistence via `/data` (included in HA backups)
- Docker socket access for Gladys container management (MQTT, Zigbee2mqtt, etc.) — requires Protection Mode disabled
- Simpler and more reliable architecture

## 1.0.2

- Fix volume mount: resolve host path for /data so the Gladys container can mount it correctly

## 1.0.1

- Fix Docker socket path for Home Assistant OS (`/run/docker.sock`)

## 1.0.0

- Initial release
- Launches Gladys Assistant v4 via Docker
- Configurable server port and timezone
- Persistent data storage
- Host network mode for full device access
