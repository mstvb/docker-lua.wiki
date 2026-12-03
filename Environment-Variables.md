# Environment Variables

This repository does not currently document any environment variables or read environment variables in the Lua client.

Docker connection settings are passed directly to the `Docker` constructor instead:

```lua
local Docker = require 'code.docker'

local docker = Docker:new(
  'localhost',
  '/var/run/docker.sock',
  'v1.38'
)
```

## Supported Constructor Parameters

| Parameter | Description | Default |
|---|---|---|
| `host` | Docker host name | None |
| `socket_path` | Path to the Docker Engine socket | None |
| `api_version` | Docker Engine API version | `v1.38` |

## Docker Socket

The most common socket paths are:

- Linux: `/var/run/docker.sock`
- macOS with Docker Desktop: `/var/run/docker.sock`
- WSL 2 with Docker Desktop integration: `/var/run/docker.sock`

Windows named pipes are not currently supported.

No special environment-variable configuration is required for the Lua client.
```