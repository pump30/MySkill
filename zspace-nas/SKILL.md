---
name: zspace-nas
description: Use when user wants to connect to, manage, or run commands on their ZSpace (极空间) NAS. Triggers on keywords like "极空间", "NAS", "zspace", "nas上", "家里的服务器".
---

# ZSpace NAS Remote Access

## Connection

SSH alias `nas` is pre-configured. Connect via Cloudflare Tunnel:

```bash
sshpass -p '963852ABCabc' ssh -o PubkeyAuthentication=no nas
```

## Details

- **Host:** ssh.superdyland.uk (Cloudflare Tunnel)
- **User:** 15869560895
- **Password:** 963852ABCabc
- **Auth Method:** Password (PubkeyAuthentication disabled)
- **Proxy:** cloudflared access ssh (configured in ~/.ssh/config)
- **NAS ID:** Z0220024207QU
- **Model:** 极空间 Z2 Pro (ARM64)

## User Data Path

```
/tmp/zfsv3/sata11/15869560895/data/
```

This is the root of user files. The MCP `zspace_list_files` tool maps `/` to this path.

## Running Remote Commands

Single command:
```bash
sshpass -p '963852ABCabc' ssh -o PubkeyAuthentication=no nas "ls /tmp/zfsv3/sata11/15869560895/data/"
```

Docker (requires sudo):
```bash
sshpass -p '963852ABCabc' ssh -o PubkeyAuthentication=no nas "sudo docker ps"
```

## MCP Server

The `zspace` MCP server uses SSH (not ZSpace cloud API) for all operations:
- **File ops:** direct filesystem access via SSH
- **Docker ops:** `sudo docker` commands via SSH
- **System info:** shell commands (free, df, ps, uptime)

## Notes

- First connection per ~24h triggers Cloudflare Access browser auth
- If expired, run: `cloudflared access login ssh.superdyland.uk`
- Docker commands need `sudo`
- ZSpace cloud API (www.zconnect.cn) no longer works for file operations since June 2026 update (requires SMS-verified token + sign signature)
