# Yak Deployment

Instructions for building and packaging the active Swiftlet Rhino 8+ line.

## Overview

Swiftlet is distributed through [Yak](https://developer.rhino3d.com/guides/yak/), McNeel's package manager for Rhino and Grasshopper plugins.

The active packaging pipeline builds the modern Rhino 8 shell and stages cross-platform payloads for Windows, Mac, and Linux. The same Rhino 8 shell is currently also re-tagged for Rhino 9 discovery on Yak.

## Entry Point

Use the packaging script from the repo root:

```powershell
powershell -ExecutionPolicy Bypass -File .\build\packaging\Publish-Target.ps1 -Target rhino8 -Configuration Release
powershell -ExecutionPolicy Bypass -File .\build\packaging\Publish-Target.ps1 -Target rhino9 -Configuration Release
```

If the machine already has restored packages and you want to avoid restoring again:

```powershell
powershell -ExecutionPolicy Bypass -File .\build\packaging\Publish-Target.ps1 -Target rhino8 -Configuration Release -NoRestore
```

> Use `build/packaging/Publish-Target.ps1` for current builds. The older `Yak/Build-YakPackage.ps1` reflects the legacy Windows-only packaging path and is no longer the active workflow.

## Prerequisites

- Visual Studio 2022 or later
- .NET SDKs required by the active projects
- Rhino 8 or Rhino 9 for local Yak CLI access

## Current Target Model

### `rhino8`

- Builds from `src/Swiftlet.Gh.Rhino8/Swiftlet.Gh.Rhino8.csproj`
- Represents the active Rhino 8+ line
- Publishes `SwiftletBridge` for:
  - `win-x64`
  - `linux-x64`
  - `osx-arm64`
  - `osx-x64`
- Produces a single `rh8-any` Yak package because Yak compatibility is derived from the referenced RhinoCommon SDK

### `rhino9`

- Builds from the same Rhino 8 shell
- Re-tags the generated `any` package for Rhino 9 discovery on Yak
- Does not currently use a separate Rhino 9 shell project

## Output Layout

Artifacts are written to:

```text
artifacts/publish/<target>/<version>/
```

Important folders:

- `plugin/any`
  - cross-platform plugin payload used for Yak packaging
  - includes `Swiftlet.Gh.Rhino8.gha`
  - includes `bridge/win-x64/SwiftletBridge.exe`
  - includes `bridge/linux-x64/SwiftletBridge`
  - includes `bridge/osx-arm64/SwiftletBridge`
  - includes `bridge/osx-x64/SwiftletBridge`
- `yak/any`
  - Yak staging folder for the packaged plugin payload
- `linux/compute`
  - Linux-focused staging layout for Rhino.Compute and other headless hosts
  - includes install helpers and an MCP config template
- `artifact-manifest.json`
  - machine-readable summary of the staged outputs

## Publishing to Yak

### 1. Login

```powershell
& "C:\Program Files\Rhino 8\System\Yak.exe" login
```

### 2. Build the Staged Package

Run `Publish-Target.ps1` for the target you want to publish. The script runs `yak build` as part of staging.

### 3. Push the Result

Push the staged `.yak` package produced under the publish artifacts for the selected target. Check `artifact-manifest.json` if you want a machine-readable reference to the final paths.

### 4. Verify Upload

```powershell
& "C:\Program Files\Rhino 8\System\Yak.exe" search --all --prerelease swiftlet
```

Or check: https://yak.rhino3d.com/packages/swiftlet

## Testing Before Release

Validate at least:

- HTTP requests
- JSON, XML, and HTML parsing
- WebSocket client/server
- MCP server plus bridge launch
- Utility components
- Packaging output for the intended target(s)

## Troubleshooting

### Bridge Not Found

- Ensure the packaged plugin payload includes the appropriate bridge under `bridge/<rid>/`
- Ensure the MCP host config points to the correct OS-specific bridge location when using stdio hosts such as Claude Desktop

### MCP Connection Issues

- Ensure the `MCP Server` component is running before starting the MCP host
- For direct HTTP hosts, verify the server URL is `http://localhost:{port}/mcp/`
- For stdio hosts, verify the generated config points at the packaged `SwiftletBridge`

### Rhino 9 Packaging Questions

- The current Rhino 9 package is produced from the Rhino 8 shell
- If Rhino 9 later requires a separate binary, the packaging target will need to move to a dedicated Rhino 9 shell

## Platform Support

The active Swiftlet Rhino 8+ packaging path is intended for Windows, Mac, and Linux. Bridge artifacts are currently staged for all three desktop operating-system families.
