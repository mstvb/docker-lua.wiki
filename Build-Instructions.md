
# Build Instructions

## Prerequisites

- Lua 5.1 or later
- LuaRocks
- A running Docker Engine
- Lua dependencies: `http`, `cjson`, and `basexx`

The `serpent` dependency is only required by the examples:

```sh
luarocks install serpent
```

## Install with LuaRocks

Run this command from the repository root:

```sh
luarocks make docker-scm.rockspec
```

After installation, load the library as:

```lua
local Docker = require 'docker'
```

When running directly from the repository sources, use:

```lua
local Docker = require 'code.docker'
```

## Verify the Docker Connection

Make sure Docker Engine is running, then test the connection:

```lua
local Docker = require 'code.docker'

local docker = Docker:new(
  'localhost',
  '/var/run/docker.sock',
  'v1.38'
)

local response, err = docker:ping_server()

if not response then
  error(err)
end

print(response.body)
```

## Run the Examples

Install `serpent` and run an example from the repository root:

```sh
luarocks install serpent
lua example/example.lua
```

See `example/custom.lua` for direct Docker API calls using `docker:custom(...)`.

## Platform Notes

- **Linux:** Use `/var/run/docker.sock`.
- **macOS:** Start Docker Desktop before connecting.
- **Windows:** The library does not directly support Docker’s named-pipe endpoint. Run it through WSL 2 with Docker Desktop integration enabled.
```