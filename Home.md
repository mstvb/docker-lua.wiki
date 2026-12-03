# Project Overview

**docker-lua** provides a containerized Lua development and runtime environment.

## What It Is

This repository packages Lua into a Docker image, making Lua scripts and applications easier to build, run, and distribute consistently across development, CI, and deployment environments.

## Why Use It

- Avoid local Lua installation differences
- Run Lua applications in an isolated environment
- Reproduce builds across machines and platforms
- Simplify Lua setup in containers and CI pipelines

## Getting Started

```bash
docker build -t docker-lua .
docker run --rm docker-lua
```

To run a Lua script from your workspace:

```bash
docker run --rm -v "$PWD:/workspace" -w /workspace docker-lua lua script.lua
```

## Repository Scope

The project can also document:

- Supported Lua and Docker versions
- Available image tags
- Building the image
- Running scripts and interactive Lua
- Environment variables
- Development and troubleshooting guidance