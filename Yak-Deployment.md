# Yak Deployment

Instructions for building and deploying Swiftlet via the Yak package manager.

## Overview

Swiftlet is distributed through [Yak](https://developer.rhino3d.com/guides/yak/), McNeel's package manager for Rhino and Grasshopper plugins.

> **Platform Support:** Swiftlet is currently **Windows-only** due to dependencies on System.Drawing (GDI+) and System.Windows.Forms. The Yak packages are built with `--platform=win`.

## Prerequisites

- Visual Studio 2022 or later
- .NET Framework 4.6.2 and 4.8 SDKs
- .NET 7.0 SDK (for Rhino 8 plugin)
- .NET 8.0 SDK (for SwiftletBridge)
- PowerShell 5.0+
- Rhino 7+ (includes Yak CLI)
- Windows (Swiftlet is Windows-only)

## Building the Package

### 1. Update Version Numbers

Edit version in:
- `Swiftlet/Properties/AssemblyInfo.cs`
- `Yak/manifest-template.yml`

### 2. Build All Configurations

Build the solution for each Rhino target:
- **Rhino 6**: .NET Framework 4.6.2 with `RHINO6` define
- **Rhino 7**: .NET Framework 4.8 with `RHINO7` define
- **Rhino 8**: .NET 7.0 with `RHINO8` define

### 3. Prepare the Distribution

1. Create a new folder in the `\Yak` directory following the naming convention (e.g., `dist-0.2.0`)

2. Copy required files to the distribution folder:
   - `Swiftlet.gha` (main plugin)
   - `HtmlAgilityPack.dll`
   - `Newtonsoft.Json.dll` (for Rhino 7/8 only)
   - `QRCoder.dll`

3. Copy `manifest.yml` from a previous distribution and update the `version` field

### 4. Build MCP Bridge Executables

Build the SwiftletBridge for all platforms:

```powershell
# Windows
dotnet publish SwiftletBridge/SwiftletBridge.csproj -c Release -r win-x64 --self-contained -p:PublishSingleFile=true -p:PublishTrimmed=true

# macOS Intel
dotnet publish SwiftletBridge/SwiftletBridge.csproj -c Release -r osx-x64 --self-contained -p:PublishSingleFile=true -p:PublishTrimmed=true

# macOS Apple Silicon
dotnet publish SwiftletBridge/SwiftletBridge.csproj -c Release -r osx-arm64 --self-contained -p:PublishSingleFile=true -p:PublishTrimmed=true
```

Create an `mcp/` subfolder and copy the executables there.

### 5. Create the Yak Package

Open Command Prompt in your distribution directory:

```bash
# Build the package
"C:\Program Files\Rhino 7\System\Yak.exe" build
```

### 6. Package Naming

The build script automatically creates packages with the correct distribution tags:

- Rhino 6: `swiftlet-x.x.x-rh6_18-win.zip` (manual rename to `.yak` required)
- Rhino 7: `swiftlet-x.x.x-rh7_0-win.yak`
- Rhino 8: `swiftlet-x.x.x-rh8_0-win.yak`

Note: Rhino 6 doesn't include Yak CLI, so a ZIP is created instead.

## Package Contents

```
Swiftlet-X.X.X.yak
├── Swiftlet.gha              # Main plugin assembly
├── HtmlAgilityPack.dll       # HTML parsing
├── Newtonsoft.Json.dll       # JSON handling (Rhino 7+ only)
├── QRCoder.dll               # QR code generation
├── manifest.yml              # Package manifest
└── mcp/
    ├── SwiftletBridge.exe          # Windows MCP bridge
    ├── SwiftletBridge-macos-x64    # macOS Intel bridge
    └── SwiftletBridge-macos-arm64  # macOS Apple Silicon bridge
```

## Publishing to Yak

### 1. Login

```bash
"C:\Program Files\Rhino 7\System\Yak.exe" login
```

### 2. Push Packages

```bash
# Rhino 6 package
"C:\Program Files\Rhino 7\System\Yak.exe" push swiftlet-x.x.x-rh6_18-win.yak

# Rhino 7 package
"C:\Program Files\Rhino 7\System\Yak.exe" push swiftlet-x.x.x-rh7_0-win.yak

# Rhino 8 package (if separate)
"C:\Program Files\Rhino 8\System\Yak.exe" push swiftlet-x.x.x-rh8_0-win.yak
```

### 3. Verify Upload

```bash
"C:\Program Files\Rhino 7\System\Yak.exe" search --all --prerelease swiftlet
```

Or check the package page: https://yak.rhino3d.com/packages/swiftlet

## manifest.yml Structure

```yaml
name: swiftlet
version: 0.2.0
authors:
  - Sergey Pigach
description: >
  HTTP client and server for Grasshopper. Make API requests,
  parse JSON/HTML responses, build HTTP servers, and expose
  tools to AI clients via MCP.
url: https://github.com/enmerk4r/Swiftlet
keywords:
  - http
  - api
  - rest
  - json
  - html
  - web
  - websocket
  - mcp
  - grasshopper
```

## Version Compatibility

| Swiftlet Version | Rhino 6 | Rhino 7 | Rhino 8 |
|------------------|---------|---------|---------|
| 0.1.x | Yes | Yes | No |
| 0.2.x | Yes | Yes | Yes |

## Testing Before Release

### Local Installation

Copy files to your Grasshopper libraries folder:
- **Windows**: `%APPDATA%\Grasshopper\Libraries\`

### Test Checklist

- [ ] GET/POST/PUT/DELETE requests work
- [ ] JSON parsing and creation
- [ ] HTML parsing
- [ ] WebSocket client connection
- [ ] WebSocket server accepts connections
- [ ] MCP server starts and responds
- [ ] MCP bridge connects to MCP host
- [ ] All utilities (Base64, QR, CSV, etc.)

### Test All Rhino Versions

If possible, test on Rhino 6, 7, and 8 to ensure compatibility.

## Troubleshooting

### "Assembly not found" Errors

Ensure all dependencies are in the same folder as `Swiftlet.gha`:
- HtmlAgilityPack.dll
- Newtonsoft.Json.dll (Rhino 7/8)
- QRCoder.dll

### MCP Bridge Issues

- Verify bridge executables are in `mcp/` subfolder
- Check MCP host config paths are correct
- Ensure MCP Server component is running before starting the MCP host

### Version Conflicts

If users have multiple versions, Grasshopper may load the wrong one. Recommend removing old versions before updating.

### Rhino 6 Newtonsoft Conflicts

Rhino 6 ships with its own Newtonsoft.Json. Do NOT include the DLL in the Rhino 6 package.

## Housekeeping

After each release:
1. Create a GitHub release with release notes
2. Attach the Yak packages to the release
3. Update the README with new features
4. Update this wiki documentation if needed

## macOS Compatibility

Swiftlet is currently **Windows-only**. The following dependencies prevent macOS support:

| Dependency | Usage | macOS Alternative |
|------------|-------|-------------------|
| System.Drawing (GDI+) | Bitmap components, QR codes, icons | SkiaSharp or disable components |
| System.Windows.Forms | Clipboard, MessageBox, context menus | Eto.Forms (ships with Rhino Mac) |
| rundll32.exe | OAuth browser launch | `open` command on macOS |

**Components that would work on Mac** (if dependencies were resolved):
- All HTTP request components
- All JSON/HTML/XML parsing
- WebSocket client/server
- HTTP server components
- MCP server (except "Copy Config" menu)
- Most utilities (Base64, compression, CSV)

**Future Mac support** would require:
1. Conditional compilation for WinForms vs Eto.Forms
2. Platform-aware process launching for OAuth
3. SkiaSharp for cross-platform image handling, or disabling bitmap components on Mac
4. Platform detection for MCP bridge path selection
