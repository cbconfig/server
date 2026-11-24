---
name: server-agent-instructions
description: Operational directives for arc/server VPS bootstrap, hardening, and cleanup scripts.
type: directive
category: "infrastructure"
status: active
tag: "v26.11.24.1735"
engine_version: "v0.3.1"
---

# Server Provisioning (`arc/server`)

- **Target OS:** Fresh Debian or Ubuntu VPS hosts.
- **Configuration:** All user/SSH/timezone settings are loaded from `config/index.yml` (never commit real secrets or production keys).
- **Lockout Immunity:** `setup.sh` and `purge/purge.sh` must always verify valid SSH public keys and preserve Port 22 + `/root/.ssh/authorized_keys` before modifying user accounts or `sshd_config`.
- **Execution:** Provisioning and purge scripts mutate host OS state and must only be reviewed/executed manually by the operator with `sudo`.

