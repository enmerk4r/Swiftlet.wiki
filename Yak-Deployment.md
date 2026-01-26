# Yak Deployment

Instructions for building and deploying Swiftlet via the Yak package manager.

## Overview

Swiftlet is distributed through [Yak](https://developer.rhino3d.com/guides/yak/), McNeel's package manager for Rhino and Grasshopper plugins.

> **Platform Support:** Swiftlet is **Windows-only** due to dependencies on System.Drawing (GDI+) and System.Windows.Forms.

## Prerequisites

- Visual Studio 2022 or later
- .NET Framework 4.6.2 and 4.8 SDKs
- .NET 7.0 SDK (for Rhino 8 plugin)
- .NET 8.0 SDK (for SwiftletBridge)
- Rhino 7 or 8 (includes Yak CLI)

## Building Packages

### 1. Update Version

Edit version in two places:
- `Swiftlet/Swiftlet.csproj` - the `<Version>` property
- `Yak/manifest-template.yml` - the `version` field

### 2. Build Release Configurations

In Visual Studio, build all three Release configurations:
- `Release-Rhino6`
- `Release-Rhino7`
- `Release-Rhino8`

The post-build script automatically:
- Creates `Yak/dist-{version}/` folder
- Copies `Swiftlet.gha` and dependencies
- Builds `SwiftletBridge.exe`
- Generates `manifest.yml` from template
- Runs `yak build --platform=win` (or creates ZIP for Rhino 6)

### 3. Verify Output

After building, check `Yak/dist-{version}/` for:

```
dist-0.2.0/
├── Swiftlet.gha
├── HtmlAgilityPack.dll
├── Newtonsoft.Json.dll
├── QRCoder.dll
├── SwiftletBridge.exe
├── manifest.yml
├── swiftlet-0.2.0-rh6_18-win.zip   (for manual distribution)
├── swiftlet-0.2.0-rh7_0-win.yak
└── swiftlet-0.2.0-rh8_0-win.yak
```

## Publishing to Yak

### 1. Login

```powershell
& "C:\Program Files\Rhino 8\System\Yak.exe" login
```

### 2. Push Packages

```powershell
cd Yak\dist-0.2.0

& "C:\Program Files\Rhino 8\System\Yak.exe" push swiftlet-0.2.0-rh7_0-win.yak
& "C:\Program Files\Rhino 8\System\Yak.exe" push swiftlet-0.2.0-rh8_0-win.yak
```

> **Note:** Rhino 6 doesn't have a Package Manager. The ZIP file is for manual distribution (e.g., attach to GitHub releases). Users extract it to `%APPDATA%\Grasshopper\Libraries\`.

### 3. Verify Upload

```powershell
& "C:\Program Files\Rhino 8\System\Yak.exe" search --all --prerelease swiftlet
```

Or check: https://yak.rhino3d.com/packages/swiftlet

## Testing Before Release

### Local Installation

Copy files to `%APPDATA%\Grasshopper\Libraries\`

### Test Checklist

- [ ] HTTP requests (GET, POST, PUT, DELETE)
- [ ] JSON parsing and creation
- [ ] HTML parsing
- [ ] WebSocket client/server
- [ ] MCP server and bridge
- [ ] Utilities (Base64, QR, CSV, etc.)

## Troubleshooting

### "Assembly not found" Errors

Ensure dependencies are alongside `Swiftlet.gha`:
- HtmlAgilityPack.dll
- Newtonsoft.Json.dll (Rhino 7/8 only)
- QRCoder.dll

### MCP Bridge Issues

- Verify `SwiftletBridge.exe` path in MCP host config
- Ensure MCP Server component is running before starting the MCP host

### Rhino 6 Newtonsoft Conflicts

Rhino 6 ships with Newtonsoft.Json. The DLL is included but shouldn't cause issues.

## Version Compatibility

| Swiftlet | Rhino 6 | Rhino 7 | Rhino 8 |
|----------|---------|---------|---------|
| 0.1.x    | Yes (manual) | Yes | No      |
| 0.2.x    | Yes (manual) | Yes | Yes     |

*Rhino 6 requires manual installation (no Package Manager).*

## Platform Support

Swiftlet is **Windows-only** due to:

| Dependency | Usage |
|------------|-------|
| System.Drawing (GDI+) | Bitmap components, QR codes, icons |
| System.Windows.Forms | Clipboard, MessageBox, context menus |
| rundll32.exe | OAuth browser launch |
