# Docker Usage

`docker-lua` lets Lua programs communicate with a running Docker Engine.

## Requirements

- Lua 5.1 or later
- A running Docker Engine
- The Lua dependencies `http`, `cjson`, and `basexx`

Install the library from the repository directory:

```sh
luarocks make docker-scm.rockspec
```

When running code directly from the repository, load the module like this:

```lua
local Docker = require 'code.docker'
```

After installing the library, it can be loaded as `docker`.

## Connect to Docker Engine

Create a client with the Docker host, socket path, and API version. The API version defaults to `v1.38`.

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

On success, client methods return a response table containing `body`, `headers`, and `status`. On failure, they return `nil` and an error message.

The constructor can also be called as `Docker.new(...)` or `Docker(...)`.

## Platform notes

### Linux

The default Docker Engine socket is `/var/run/docker.sock`. The user running the Lua program needs permission to access it. On many systems, access is granted through the `docker` group; membership in that group carries extensive host privileges.

### macOS

Start Docker Desktop before connecting. It usually provides the socket at `/var/run/docker.sock`. If your installation uses a different socket path, pass that path to the constructor.

### Windows

The default Windows Docker endpoint is a named pipe, which this implementation does not currently support directly. One option is to run the program in WSL 2 with Docker Desktop integration enabled; Docker is usually available there at `/var/run/docker.sock`.

## Examples

See the repository’s `example/` directory for examples of container and image operations, as well as direct API calls using `docker:custom(...)`.