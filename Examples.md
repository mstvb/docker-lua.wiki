# Examples

## Prerequisites

Start Docker Engine, install the Lua dependencies, and install `serpent` for formatted output:

```sh
luarocks install serpent
```

Run examples from the repository root.

## Basic Container Operations

`example/example.lua`:

- Removes an existing container by name
- Lists containers
- Pulls `alpine:latest`
- Creates a container
- Starts the container
- Waits for it to finish
- Retrieves its logs
- Inspects container information

```lua
local Docker = require 'code.docker'
local utils = require 'example.utils'

local d = Docker:new('localhost', '/var/run/docker.sock', 'v1.38')

local name = 'my_new_container'

assert(d:remove_container(name))

local containers = assert(d:list_containers({ all = 'true' }))
print(string.format(
  'The number of available containers is %d',
  containers.body and #containers.body or 0
))

assert(d:create_image({
  fromImage = 'alpine:latest'
}))

local response = assert(d:create_container({
  name = name
}, {
  Image = 'alpine:latest',
  Cmd = { 'echo', 'hello' }
}))

utils.block_print(response.body)

local inspection = assert(d:inspect_container(name, { size = 'true' }))
print('The container ID is ' .. inspection.body.Id)

assert(d:start_container(name))
assert(d:wait_for_container(name))

local logs = assert(d:get_container_logs(name, { stdout = 'true' }))
utils.block_print(logs.body)
```

Run it with:

```sh
lua example/example.lua
```

## Custom Docker API Request

`example/custom.lua` demonstrates sending a request directly through `custom(...)`:

```lua
local Docker = require 'code.docker'
local utils = require 'example.utils'

local d = Docker:new('localhost', '/var/run/docker.sock', 'v1.38')

local response = assert(d:custom('GET', '/version'))

utils.block_print(response.body)
```

Run it with:

```sh
lua example/custom.lua
```

The `custom` arguments are:

1. HTTP method
2. Docker API endpoint
3. Optional query table
4. Optional authority table
5. Optional request body table

## Printing Example Output

`example/utils.lua` provides two helpers:

```lua
utils.block_print(value)
```

Prints a Lua value using `serpent`.

```lua
utils.print_headers(headers)
```

Prints each HTTP header key and value.
```lua
local response = assert(d:custom('GET', '/version'))
utils.print_headers(response.headers)
```
`response.headers` is the HTTP headers object returned by the request.
