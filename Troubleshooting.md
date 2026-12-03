# Troubleshooting

## Permission denied when accessing Docker

The Docker Engine socket is usually `/var/run/docker.sock`.

On Linux, the Lua process user needs permission to access that socket. Docker installations often grant access through the `docker` group:

```sh
sudo usermod -aG docker "$USER"
```

Log out and back in after changing group membership. Be aware that Docker group membership provides extensive privileges on the host.

## Cannot connect to Docker Engine

Check that Docker Engine or Docker Desktop is running:

```sh
docker info
```

Verify the socket path when creating the client:

```lua
local Docker = require 'code.docker'

local docker = Docker:new(
  'localhost',
  '/var/run/docker.sock',
  'v1.38'
)
```

On macOS, start Docker Desktop. If Docker Desktop uses a different socket path, pass that path instead.

## Windows connection failures

Docker Engine’s default Windows endpoint is a named pipe (`//./pipe/docker_engine`). This implementation uses Lua socket paths and does not currently support Windows named pipes.

As a workaround, run the client in WSL 2 with Docker Desktop integration enabled:

```lua
local docker = Docker:new(
  'localhost',
  '/var/run/docker.sock',
  'v1.38'
)
```

Docker Desktop must be running, and WSL integration must be enabled for the distribution.

## Unsupported Docker API version

The default API version is `v1.38`. Set the version supported by your Docker Engine if necessary:

```lua
local docker = Docker:new(
  'localhost',
  '/var/run/docker.sock',
  'v1.38'
)
```

## Missing Lua modules

The client requires:

- `http`
- `cjson`
- `basexx`

Install them using LuaRocks and your system package manager as appropriate.

The examples also require `serpent`:

```sh
luarocks install serpent
```

## Running directly from the repository

When working from the repository without installing the library, load the module with:

```lua
local Docker = require 'code.docker'
```

After LuaRocks installation, load it as:

```lua
local Docker = require 'docker'
```
```