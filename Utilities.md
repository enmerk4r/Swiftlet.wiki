# Utilities Components

Utility components for data conversion, encoding, file operations, and more.

The input and output tables apply to both versions. Component images compare GH1 and GH2; worked Grasshopper example images on this page show GH1. See [Examples](Examples) for GH2 downloads, prerequisites and verification notes.

## Components

- [Text/Bytes Conversion](#textbytes-conversion)
- [Base64 Encoding](#base64-encoding)
- [File I/O](#file-io)
- [Compression](#compression)
- [CSV Handling](#csv-handling)
- [QR Codes](#qr-codes)
- [Bitmap Operations](#bitmap-operations)
- [Viewport Capture](#viewport-capture)
- [Color Conversion](#color-conversion)
- [Other Utilities](#other-utilities)

---

## Text/Bytes Conversion

### Text To Byte Array

Converts text to a byte array using UTF-8 encoding.

**Component Name:** `Text To Byte Array`

**Abbreviation:** `T2BA`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Text To Byte Array in Grasshopper 1](component-images/gh1/7_text_to_byte_array.png) | ![Text To Byte Array in Grasshopper 2](component-images/gh2/7_text_to_byte_array.png) |

| Input | Type | Description |
|---|---|---|
| Text | Text | Input Text |
| Encoding | Text | Can be ASCII, Unicode, UTF8, UTF7, UTF32 (default: UTF8) |

| Output | Type | Description |
|--------|------|-------------|
| Byte Array | Byte Array | UTF-8 encoded bytes |

### Byte Array To Text

Converts a byte array to text using UTF-8 decoding.

**Component Name:** `Byte Array To Text`

**Abbreviation:** `BA2T`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Byte Array To Text in Grasshopper 1](component-images/gh1/7_byte_array_to_text.png) | ![Byte Array To Text in Grasshopper 2](component-images/gh2/7_byte_array_to_text.png) |

| Input | Type | Description |
|---|---|---|
| Byte Array | Byte Array | Input Byte Array |
| Encoding | Text | Can be ASCII, Unicode, UTF8, UTF7, UTF32 (optional) (default: UTF8) |

| Output | Type | Description |
|--------|------|-------------|
| Text | Text | Decoded text |

### Byte Array To List

Converts a byte array to a list of integers (0-255).

**Component Name:** `Byte Array To List`

**Abbreviation:** `BA2L`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Byte Array To List in Grasshopper 1](component-images/gh1/7_byte_array_to_list.png) | ![Byte Array To List in Grasshopper 2](component-images/gh2/7_byte_array_to_list.png) |

| Input | Type | Description |
|-------|------|-------------|
| Byte Array | Byte Array | Bytes to convert |

| Output | Type | Description |
|---|---|---|
| Bytes | Integer (List) | Byte Array as a list of integers |

### List To Byte Array

Converts a list of integers to a byte array.

**Component Name:** `List To Byte Array`

**Abbreviation:** `L2BA`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![List To Byte Array in Grasshopper 1](component-images/gh1/7_list_to_byte_array.png) | ![List To Byte Array in Grasshopper 2](component-images/gh2/7_list_to_byte_array.png) |

| Input | Type | Description |
|---|---|---|
| Bytes | Integer (List) | Input as a list of integers |

| Output | Type | Description |
|--------|------|-------------|
| Byte Array | Byte Array | The byte array |

---

## Base64 Encoding

### Text To Base64

Encodes text as a Base64 string.

**Component Name:** `Text To Base64`

**Abbreviation:** `T2B64`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Text To Base64 in Grasshopper 1](component-images/gh1/7_text_to_base64.png) | ![Text To Base64 in Grasshopper 2](component-images/gh2/7_text_to_base64.png) |

| Input | Type | Description |
|---|---|---|
| Text | Text | Input Text |
| Encoding | Text | Can be ASCII, Unicode, UTF8, UTF7, UTF32 (default: UTF8) |

| Output | Type | Description |
|--------|------|-------------|
| Base64 | Text | Base64-encoded string |

### Base64 To Text

Decodes a Base64 string to text.

**Component Name:** `Base64 To Text`

**Abbreviation:** `B64T`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Base64 To Text in Grasshopper 1](component-images/gh1/7_base64_to_text.png) | ![Base64 To Text in Grasshopper 2](component-images/gh2/7_base64_to_text.png) |

| Input | Type | Description |
|---|---|---|
| Base64 | Text | Base64 encoded string |
| Encoding | Text | Can be ASCII, Unicode, UTF8, UTF7, UTF32 (default: UTF8) |

| Output | Type | Description |
|--------|------|-------------|
| Text | Text | Decoded text |

### Byte Array To Base64

Encodes binary data as a Base64 string.

**Component Name:** `Byte Array To Base64`

**Abbreviation:** `BA2B64`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Byte Array To Base64 in Grasshopper 1](component-images/gh1/7_byte_array_to_base64.png) | ![Byte Array To Base64 in Grasshopper 2](component-images/gh2/7_byte_array_to_base64.png) |

| Input | Type | Description |
|-------|------|-------------|
| Byte Array | Byte Array | Bytes to encode |

| Output | Type | Description |
|--------|------|-------------|
| Base64 | Text | Base64-encoded string |

### Base64 To Byte Array

Decodes a Base64 string to binary data.

**Component Name:** `Base64 To Byte Array`

**Abbreviation:** `B642BA`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Base64 To Byte Array in Grasshopper 1](component-images/gh1/7_base64_to_byte_array.png) | ![Base64 To Byte Array in Grasshopper 2](component-images/gh2/7_base64_to_byte_array.png) |

| Input | Type | Description |
|-------|------|-------------|
| Base64 | Text | Base64-encoded string |

| Output | Type | Description |
|--------|------|-------------|
| Byte Array | Byte Array | Decoded bytes |

### Example: Encoding an Image for API Upload

```
[File To Byte Array] ── [Byte Array To Base64] ── Base64 string for JSON payload
```

---

## File I/O

### File To Byte Array

Reads a file into a byte array.

**Component Name:** `File To Byte Array`

**Abbreviation:** `F2BA`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![File To Byte Array in Grasshopper 1](component-images/gh1/7_file_to_byte_array.png) | ![File To Byte Array in Grasshopper 2](component-images/gh2/7_file_to_byte_array.png) |

| Input | Type | Description |
|-------|------|-------------|
| Path | Text | Path to the file |

| Output | Type | Description |
|--------|------|-------------|
| Byte Array | Byte Array | File contents |

### Byte Array To File

Writes a byte array to a file.

**Component Name:** `Byte Array To File`

**Abbreviation:** `BA2F`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Byte Array To File in Grasshopper 1](component-images/gh1/7_byte_array_to_file.png) | ![Byte Array To File in Grasshopper 2](component-images/gh2/7_byte_array_to_file.png) |

| Input | Type | Description |
|---|---|---|
| Byte Array | Byte Array | Byte Array to save |
| Path | Text | Output filepath |

| Output | Type | Description |
|---|---|---|
| Bytes | Integer | Saved file size in bytes |

### Save Text

Saves text to a file.

**Component Name:** `Save Text`

**Abbreviation:** `ST`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Save Text in Grasshopper 1](component-images/gh1/7_save_text.png) | ![Save Text in Grasshopper 2](component-images/gh2/7_save_text.png) |

| Input | Type | Description |
|-------|------|-------------|
| Content | Text | Text to save |
| Path | Text | Output file path |

| Output | Type | Description |
|-------|------|-------------|
| Bytes | Integer | Number of bytes written |

### Save Web Response

Writes an HTTP response body to a file. Connect the Response output of a request component.

**Component Name:** `Save Web Response`

**Abbreviation:** `SWR`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Save Web Response in Grasshopper 1](component-images/gh1/7_save_web_response.png) | ![Save Web Response in Grasshopper 2](component-images/gh2/7_save_web_response.png) |

**In Grasshopper 2:** Use Save as in the input panel to choose Binary or Text. This is the saved mode shown below the component; Undo and Redo restore it.

| Input | Type | Description |
|-------|------|-------------|
| Response | HTTP Response | HTTP response to save |
| Path | Text | Output file path |

| Output | Type | Description |
|-------|------|-------------|
| Bytes | Integer | Number of bytes written |

Binary mode (the default) writes the original response bytes. Text mode writes the response as text. In GH1, choose the mode in the component’s right-click menu. The component writes when it solves; it has no Run input.

### Example: Download a File

```
GET Request.Response ---> Save Web Response.Response
Output file path -------> Save Web Response.Path
```

---

## Compression

### Compress Data

Compresses a byte array using GZIP.

**Component Name:** `Compress Data`

**Abbreviation:** `GZIP`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Compress Data in Grasshopper 1](component-images/gh1/7_compress_data.png) | ![Compress Data in Grasshopper 2](component-images/gh2/7_compress_data.png) |

| Input | Type | Description |
|---|---|---|
| Uncompressed | Byte Array | Uncompressed bytes |

| Output | Type | Description |
|--------|------|-------------|
| Compressed | Byte Array | GZIP-compressed data |

### Decompress Data

Decompresses GZIP data.

**Component Name:** `Decompress Data`

**Abbreviation:** `UNGZIP`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Decompress Data in Grasshopper 1](component-images/gh1/7_decompress_data.png) | ![Decompress Data in Grasshopper 2](component-images/gh2/7_decompress_data.png) |

| Input | Type | Description |
|---|---|---|
| Compressed | Byte Array | Compressed bytes |

| Output | Type | Description |
|---|---|---|
| Uncompressed | Byte Array | Uncompressed bytes |

### Example: Compress Before Upload

```
[Text To Byte Array] ── [Compress Data] ── [Byte Array To Base64] ── compressed payload
```

---

## CSV Handling

### Create CSV Line

Creates a CSV line from a list of values.

**Component Name:** `Create CSV Line`

**Abbreviation:** `CCSV`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Create CSV Line in Grasshopper 1](component-images/gh1/7_create_csv_line.png) | ![Create CSV Line in Grasshopper 2](component-images/gh2/7_create_csv_line.png) |

| Input | Type | Description |
|-------|------|-------------|
| Cells | Text (List) | Cell values to join |
| Delimiter | Text | Column separator (default: `,`) |

| Output | Type | Description |
|--------|------|-------------|
| Line | Text | CSV line |

An empty cell list returns an empty line. Multi-character delimiters are kept in full between cells, with no trailing delimiter.

### Read CSV Line

Parses a CSV line into individual values.

**Component Name:** `Read CSV Line`

**Abbreviation:** `RCSV`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Read CSV Line in Grasshopper 1](component-images/gh1/7_read_csv_line.png) | ![Read CSV Line in Grasshopper 2](component-images/gh2/7_read_csv_line.png) |

| Input | Type | Description |
|-------|------|-------------|
| Line | Text | CSV line to parse |
| Delimiter | Text | Column separator (default: `,`) |

| Output | Type | Description |
|---|---|---|
| Cells | Text (List) | Cell values of a CSV line |

### Save CSV

Saves already-formatted CSV lines to a file. Supply a header as the first line if you want one.

**Component Name:** `Save CSV`

**Abbreviation:** `SCSV`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Save CSV in Grasshopper 1](component-images/gh1/7_save_csv.png) | ![Save CSV in Grasshopper 2](component-images/gh2/7_save_csv.png) |

| Input | Type | Description |
|-------|------|-------------|
| Lines | Text (List) | CSV-formatted lines, for example from Create CSV Line |
| Path | Text | Output file path |

| Output | Type | Description |
|-------|------|-------------|
| Bytes | Integer | Number of bytes written |

---

## QR Codes

### Generate QR Code

Creates a QR code image from text.

**Component Name:** `Generate QR Code`

**Abbreviation:** `QR`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Generate QR Code in Grasshopper 1](component-images/gh1/7_generate_qr_code.png) | ![Generate QR Code in Grasshopper 2](component-images/gh2/7_generate_qr_code.png) |

| Input | Type | Description |
|---|---|---|
| Text | Text | Text to encode as a QR code (e.g. a URL) |
| Pixels | Integer | Pixels per module (optional) (default: 20) |
| Dark | Colour | Dark color (optional) (default: Black) |
| Light | Colour | Light color (optional) (default: White) |
| Quiet | Boolean | Draw quiet zones (optional) (default: True) |

| Output | Type | Description |
|--------|------|-------------|
| Bitmap | Bitmap | QR code image |

### Example: Generate and Save QR Code

```
[Panel: "https://example.com"] ── Content ── [Generate QR Code]
                                                    │
                                                 Bitmap ── [Bitmap To Byte Array]
                                                                    │
                                                           [Byte Array To File: "qr.png"]
```

---

## Bitmap Operations

### Bitmap To Byte Array

Encodes a bitmap as an image byte array in the selected format.

**Component Name:** `Bitmap To Byte Array`

**Abbreviation:** `BMP2BA`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Bitmap To Byte Array in Grasshopper 1](component-images/gh1/7_bitmap_to_byte_array.png) | ![Bitmap To Byte Array in Grasshopper 2](component-images/gh2/7_bitmap_to_byte_array.png) |

| Input | Type | Description |
|-------|------|-------------|
| Bitmap | Bitmap | Image to encode |
| Format | Text | BMP, JPEG, PNG, GIF or TIFF (required) |

| Output | Type | Description |
|-------|------|-------------|
| Byte Array | Byte Array | Image bytes in the selected format |

### Byte Array To Bitmap

Converts image bytes to a bitmap.

**Component Name:** `Byte Array To Bitmap`

**Abbreviation:** `BA2BMP`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Byte Array To Bitmap in Grasshopper 1](component-images/gh1/7_byte_array_to_bitmap.png) | ![Byte Array To Bitmap in Grasshopper 2](component-images/gh2/7_byte_array_to_bitmap.png) |

| Input | Type | Description |
|-------|------|-------------|
| Byte Array | Byte Array | Image data (PNG, JPEG, etc.) |

| Output | Type | Description |
|--------|------|-------------|
| Bitmap | Bitmap | The image |

### Bitmap To Mesh

Converts a bitmap to a colored mesh for 3D visualization.

**Component Name:** `Bitmap To Mesh`

**Abbreviation:** `BMP2M`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Bitmap To Mesh in Grasshopper 1](component-images/gh1/7_bitmap_to_mesh.png) | ![Bitmap To Mesh in Grasshopper 2](component-images/gh2/7_bitmap_to_mesh.png) |

| Input | Type | Description |
|---|---|---|
| Bitmap | Bitmap | Input Bitmap |
| Rectangle | Rectangle | Optional boundary |

| Output | Type | Description |
|---|---|---|
| Mesh | Mesh | Output colored mesh |
| Colors | Colour (List) | Bitmap colors (in the original order) |
| Width | Integer | Bitmap width (in pixels) |
| Height | Integer | Bitmap height (in pixels) |

---

## Color Conversion

### Color To Hex

Converts a Grasshopper color to a hex string.

**Component Name:** `Color To Hex`

**Abbreviation:** `C2H`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Color To Hex in Grasshopper 1](component-images/gh1/7_color_to_hex.png) | ![Color To Hex in Grasshopper 2](component-images/gh2/7_color_to_hex.png) |

| Input | Type | Description |
|-------|------|-------------|
| Color | Colour | Grasshopper color |

| Output | Type | Description |
|--------|------|-------------|
| Hex | Text | Hex color string (e.g., "#FF5500") |

### Hex To Color

Converts a hex string to a Grasshopper color.

**Component Name:** `Hex To Color`

**Abbreviation:** `H2C`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Hex To Color in Grasshopper 1](component-images/gh1/7_hex_to_color.png) | ![Hex To Color in Grasshopper 2](component-images/gh2/7_hex_to_color.png) |

| Input | Type | Description |
|-------|------|-------------|
| Hex | Text | Hex color string |

| Output | Type | Description |
|--------|------|-------------|
| Color | Colour | Grasshopper color |

---

## Viewport Capture

### Screen Capture Active Viewport

Captures a bitmap of the active Rhino viewport.

**Component Name:** `Screen Capture Active Viewport`

**Abbreviation:** `SCAV`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Screen Capture Active Viewport in Grasshopper 1](component-images/gh1/7_screen_capture_active_viewport.png) | ![Screen Capture Active Viewport in Grasshopper 2](component-images/gh2/7_screen_capture_active_viewport.png) |

| Input | Type | Description |
|-------|------|-------------|
| Capture | Boolean | Set to true to capture the active viewport |

| Output | Type | Description |
|--------|------|-------------|
| Bitmap | Bitmap | Captured active viewport image |

### Screen Capture Viewport

Captures a bitmap of a named Rhino viewport.

**Component Name:** `Screen Capture Viewport`

**Abbreviation:** `SCV`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Screen Capture Viewport in Grasshopper 1](component-images/gh1/7_screen_capture_viewport.png) | ![Screen Capture Viewport in Grasshopper 2](component-images/gh2/7_screen_capture_viewport.png) |

| Input | Type | Description |
|-------|------|-------------|
| Capture | Boolean | Set to true to capture the viewport |
| Viewport Name | Text | Name of the Rhino viewport to capture |

| Output | Type | Description |
|--------|------|-------------|
| Bitmap | Bitmap | Captured viewport image |

---

## Other Utilities

### URL Encode

URL-encodes a string for safe use in URLs.

**Component Name:** `URL Encode`

**Abbreviation:** `UENC`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![URL Encode in Grasshopper 1](component-images/gh1/7_url_encode.png) | ![URL Encode in Grasshopper 2](component-images/gh2/7_url_encode.png) |

| Input | Type | Description |
|---|---|---|
| Text | Text | Text to be URL encoded |
| Encoding | Text | Can be ASCII, Unicode, UTF8, UTF7, UTF32 (default: UTF8) |

| Output | Type | Description |
|--------|------|-------------|
| Encoded | Text | URL-encoded string |

### Example

```
[Panel: "hello world"] ── [URL Encode] ── "hello%20world"
```

### Generate GUID

Generates a unique identifier (UUID v4).

**Component Name:** `Generate GUID`

**Abbreviation:** `GUID`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Generate GUID in Grasshopper 1](component-images/gh1/7_generate_guid.png) | ![Generate GUID in Grasshopper 2](component-images/gh2/7_generate_guid.png) |

| Input | Type | Description |
|---|---|---|
| Generate | Boolean | Generate a GUID! (default: True) |
| Format | Text | Format of the GUID as a single letter: N - 32 digits: 00000000000000000000000000000000 D - 32 digits separated by hyphens: 00000000-0000-0000-0000-000000000000 B - 32 digits separated by hyphens, enclosed in braces: {00000000-0000-0000-0000-000000000000} P - 32 digits separated by hyphens, enclosed in parentheses: (00000000-0000-0000-0000-000000000000) X - Four hexadecimal values enclosed in braces, where the fourth value is a subset of eight hexadecimal values that is also enclosed in braces: {0x00000000,0x0000,0x0000,{0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00}} (default: D) |

| Output | Type | Description |
|--------|------|-------------|
| GUID | Text | Unique identifier |

### Split Text Into Lines

Splits text by line breaks.

**Component Name:** `Split Text Into Lines`

**Abbreviation:** `SPLIT`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Split Text Into Lines in Grasshopper 1](component-images/gh1/7_split_text_into_lines.png) | ![Split Text Into Lines in Grasshopper 2](component-images/gh2/7_split_text_into_lines.png) |

| Input | Type | Description |
|-------|------|-------------|
| Text | Text | Multi-line text |

| Output | Type | Description |
|--------|------|-------------|
| Lines | Text (List) | Individual lines |

### Replace Empty Branches

Replaces empty branches in a data tree with null or a default value.

**Component Name:** `Replace Empty Branches`

**Abbreviation:** `REB`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Replace Empty Branches in Grasshopper 1](component-images/gh1/7_replace_empty_branches.png) | ![Replace Empty Branches in Grasshopper 2](component-images/gh2/7_replace_empty_branches.png) |

| Input | Type | Description |
|---|---|---|
| Tree | Generic Data (Tree) | Input tree |
| Replacement | Generic Data (List) | List of values to replace empty branches with |

| Output | Type | Description |
|--------|------|-------------|
| Tree | Generic (Tree) | Processed tree |

Useful for maintaining data tree structure when some branches have no data.
