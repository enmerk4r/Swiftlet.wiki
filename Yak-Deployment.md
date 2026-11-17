# Yak Deployment

Swiftlet uses Rhino's Package Manager, also known as Yak. Version 0.4.0 has two package files with the same package name, `swiftlet`:

| Package | Install in | Included components |
|---|---|---|
| `swiftlet-0.4.0-rh8_0-any.yak` | Rhino 8 | Grasshopper 1 |
| `swiftlet-0.4.0-rh9-any.yak` | Rhino 9 | Grasshopper 1 and Grasshopper 2 |

Use the Rhino 9 package for GH2. It installs both versions together, with their supporting files. There is no separate GH2 download to copy into a plug-ins folder.

## Install or update through Package Manager

1. In the Rhino version you use, run `PackageManager`.
2. Search for **Swiftlet** and install or update it.
3. Restart Rhino so the selected version loads.
4. Run `Grasshopper` for GH1, or `GH2` in Rhino 9 for GH2. Look for the Swiftlet component groups.

GH2 requires Swiftlet 0.4.0 or later. If only an older version is published, use a supplied `.yak` file as described below. Package Manager chooses a compatible package for the Rhino version in which it runs.

## Install a downloaded package

Save your work and close Rhino before installing from the command line. On Windows, run this in PowerShell, replacing the download path with your file:

```powershell
& "C:\Program Files\Rhino 9\System\Yak.exe" install "C:\Downloads\swiftlet-0.4.0-rh9-any.yak"
```

For Rhino 8, use its `Yak.exe` and the `rh8_0` package:

```powershell
& "C:\Program Files\Rhino 8\System\Yak.exe" install "C:\Downloads\swiftlet-0.4.0-rh8_0-any.yak"
```

Start Rhino again after installation. You can check what is installed with:

```powershell
& "C:\Program Files\Rhino 9\System\Yak.exe" list
```

A local package installation is useful for testing a release before it is published to the package server. McNeel's [Yak command-line reference](https://developer.rhino3d.com/guides/yak/yak-cli-reference/) also covers macOS commands and custom package sources.

## Upgrade an older installation

Install the newer version through Package Manager or with its downloaded `.yak` file, then restart Rhino. Do not combine individual files from different Swiftlet versions.

The 0.3.3 to 0.4.0 upgrade was verified with Yak on Windows: the package manager selected 0.4.0, both Grasshopper versions loaded the new files together, and existing GH1 components remained available. Upgrading through the Package Manager window has not yet been checked separately.

See [Grasshopper 2](Grasshopper-2) before opening an existing GH1 definition in GH2. Save the converted definition as a separate `.ghz` file.

## Uninstall

Remove Swiftlet in Package Manager, or close Rhino and run:

```powershell
& "C:\Program Files\Rhino 9\System\Yak.exe" uninstall swiftlet
```

Restart Rhino afterward. Rhino 8 and Rhino 9 have separate package installations; run the command for the Rhino version you want to change.

## If something is missing

- **No Swiftlet in GH2:** confirm you installed 0.4.0 or later using the Rhino 9 package, then restart Rhino. A Rhino 8 package provides GH1 only.
- **A server or WebSocket component cannot start:** check its status message and choose an unused port between 1 and 65535. Keep the supporting files from the package together.
- **An MCP client cannot connect:** start the MCP Server in the definition first. Copy the configuration for your client from the component, then use the address or helper path it provides. See [MCP](MCP).
- **Duplicate or conflicting plug-ins:** check for an older manual Swiftlet installation as well as the Package Manager copy. Remove the obsolete copy and restart Rhino rather than mixing versions.

## Package availability and platform checks

The 0.4.0 packages are built in GitHub Actions and can be downloaded from the [package workflow](https://github.com/enmerk4r/Swiftlet/actions/workflows/package.yml). A workflow build does not publish them to Rhino's package server.

Both packages include supporting programs for Windows, macOS and Linux. Windows installation and startup were checked in Rhino 8 and Rhino 9. Swiftlet inside Rhino for Mac and the Intel Mac helper still need runtime verification; Linux builds do not imply a desktop version of Rhino for Linux.

To build or publish Swiftlet yourself, follow the repository's [packaging guide](https://github.com/enmerk4r/Swiftlet/blob/swiftlet-gh2/build/packaging/README.md). It covers the CI workflow, local builds, required tools and the separate publishing step. Ordinary installation needs only the appropriate `.yak` file and Rhino.
