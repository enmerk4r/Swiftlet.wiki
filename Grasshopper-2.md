# Grasshopper 2

Swiftlet 0.4.0 brings the current Swiftlet components to Grasshopper 2 in Rhino 9. You can keep using Grasshopper 1 in the same Rhino installation; one Swiftlet package provides both versions.

The component pages in this wiki are shared. Their descriptions, input and output tables apply to both versions, with labelled screenshots and an **In Grasshopper 2** note where the controls differ.

## What is included?

Grasshopper 2 has all 115 current Swiftlet components and 19 custom parameters. The component names, pin short names and numbered groups match Grasshopper 1. This includes HTTP requests, authentication, JSON, XML and HTML, file and image utilities, HTTP and WebSocket servers, and MCP tools.

| Rhino version | Swiftlet package | Grasshopper versions |
|---|---|---|
| Rhino 8 | Rhino 8 package | Grasshopper 1 |
| Rhino 9 | Rhino 9 package | Grasshopper 1 and Grasshopper 2 |

Grasshopper 2 requires Rhino 9. Windows installation and component behavior have been checked. Packages include macOS support files, but Swiftlet inside Rhino for Mac has not yet been verified.

## Install on Rhino 9

1. Run `PackageManager` in Rhino 9 and search for **Swiftlet**.
2. Install version **0.4.0 or later**. Earlier Swiftlet packages contain only Grasshopper 1 components. If 0.4.0 has not been published to the package server yet, install a supplied Rhino 9 `.yak` file using [Yak Deployment](Yak-Deployment#install-a-downloaded-package).
3. Restart Rhino after installation or an update.
4. Run `GH2` to open Grasshopper 2, then look for **Swiftlet** in the component groups. Run `Grasshopper` to open Grasshopper 1 instead.

You do not need to copy plug-in files or install a separate Swiftlet GH2 package. If Swiftlet is missing, check the installed version in Package Manager and confirm that you installed the Rhino 9 package.

## Open an existing Grasshopper 1 file

1. Keep the original `.gh` or `.ghx` file as a backup.
2. Open it in Grasshopper 2. You can also copy a selection of components and wires in Grasshopper 1 and paste it into Grasshopper 2.
3. Check the converted graph, including input values, file paths and connections. Current Swiftlet components become native GH2 components; saved request timeouts, text-body content types and server route names are carried over.
4. Check other plug-ins and scripts separately. Some objects may remain Grasshopper 1 components running inside GH2, and unavailable plug-ins may need to be installed or replaced.
5. Test the result, then save the GH2 version as a separate `.ghz` file. Keep the original for work in GH1; GH1 does not open `.ghz` files.

McNeel documents GH1 opening and copy/paste in its [Grasshopper 2 getting-started guide](https://developer.rhino3d.com/guides/grasshopper2/getting-started/).

### Conversion differences that are not Swiftlet's

Two Grasshopper 2 behaviours can break a converted definition even when every Swiftlet component converts cleanly:

- **Text is not converted to a number by maths components.** In Grasshopper 1 a Panel holding `2` can feed Division. In Grasshopper 2 the same input fails with "Division is not defined for operands of type 'number' and 'text'". Replace the text with a number value.
- **Converted Python scripts can output geometry instead of a GUID.** If a Grasshopper 1 script returns the GUID of a Rhino object, the converted script component may turn it into that object's geometry. Switch off GUID marshalling on the script component when the next component expects the identifier.

### Older Swiftlet components

Three obsolete components have no native GH2 replacement. When opening an old definition, these remain hosted Grasshopper 1 components:

| Older component | Use in a new GH2 definition |
|---|---|
| Socket Listener | WebSocket Client and WebSocket Send; rebuild any subscription message or message sent on connection |
| Create Multipart Form Body Named | Multipart Field Text or Multipart Field Bytes, followed by Create Multipart Form Body |
| Create Multipart Form Body Unnamed | Multipart Field Text or Multipart Field Bytes, followed by Create Multipart Form Body |

The older Create Text Body converts to the current component. The older three-input MCP Tool Response is retained as a hidden compatibility component so its existing connections and response format survive conversion. Use the current MCP Tool Response in new definitions.

## Settings and everyday use

The main difference is where settings appear. In GH1, some options live in a component's right-click menu. In GH2, use the component's **input panel**:

| Component | Setting in GH2 |
|---|---|
| GET, POST, PUT, PATCH, DELETE and HTTP Request | Request timeout |
| Create Text Body | Content type for plain text |
| Save Web Response | Binary or text save mode |
| MCP Server | Buttons to copy client configuration |

Timeout, content-type and save-mode choices are saved with the definition and support Undo and Redo. The MCP buttons only copy configuration; they do not change a saved option. Route and tool outputs are still configurable; undoing their removal restores connections where the connected components still exist.

Component labels show useful state such as listener addresses, transfer progress and OAuth status. WebSocket, HTTP and MCP components update when traffic arrives. The usual component pages explain their inputs and outputs.

## Differences to know when upgrading to 0.4.0

These changes apply to both GH1 and GH2:

- **Create Text Body keeps your choice.** JSON, XML or HTML objects use their own content type while connected. Returning to plain text uses the type you chose; typed input no longer silently changes that saved choice.
- **Listener ports start at 1.** HTTP Listener, WebSocket Server, Server Input, UDP Listener and MCP Server accept ports 1-65535. Port 0 is rejected.
- **WebSocket connections time out after 10 seconds.** Failed attempts show an error status. GH1 still connects synchronously, so its window can pause while waiting for that limit.
- **MCP tool undo restores wires.** Undoing a tool removal brings back its output and downstream connections.

The [0.4.0 release notes](https://github.com/enmerk4r/Swiftlet/blob/swiftlet-gh2/CHANGELOG.md) list the remaining changes. See the [Examples](Examples) page for GH1/GH2 downloads, prerequisites and what has actually been verified. Opening an example successfully does not establish that its external API or service is available.

For help with the GH2 editor itself, run `GH2Docs` in Rhino or use [McNeel's Grasshopper 2 documentation](https://www.rhino3d.com/docs/grasshopper2/).
