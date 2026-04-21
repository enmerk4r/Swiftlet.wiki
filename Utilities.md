# Utilities Components

Utility components for data conversion, encoding, file operations, and more.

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

![Text To Byte Array](component-images/7_text_to_byte_array.png)

| Input | Type | Description |
|-------|------|-------------|
| Text | Text | Text to convert |

| Output | Type | Description |
|--------|------|-------------|
| Byte Array | Byte Array | UTF-8 encoded bytes |

### Byte Array To Text

Converts a byte array to text using UTF-8 decoding.

**Component Name:** `Byte Array To Text`

**Abbreviation:** `BA2T`

![Byte Array To Text](component-images/7_byte_array_to_text.png)

| Input | Type | Description |
|-------|------|-------------|
| Byte Array | Byte Array | Bytes to decode |

| Output | Type | Description |
|--------|------|-------------|
| Text | Text | Decoded text |

### Byte Array To List

Converts a byte array to a list of integers (0-255).

**Component Name:** `Byte Array To List`

**Abbreviation:** `BA2L`

![Byte Array To List](component-images/7_byte_array_to_list.png)

| Input | Type | Description |
|-------|------|-------------|
| Byte Array | Byte Array | Bytes to convert |

| Output | Type | Description |
|--------|------|-------------|
| List | Integer (List) | Byte values as integers |

### List To Byte Array

Converts a list of integers to a byte array.

**Component Name:** `List To Byte Array`

**Abbreviation:** `L2BA`

![List To Byte Array](component-images/7_list_to_byte_array.png)

| Input | Type | Description |
|-------|------|-------------|
| List | Integer (List) | Integer values (0-255) |

| Output | Type | Description |
|--------|------|-------------|
| Byte Array | Byte Array | The byte array |

---

## Base64 Encoding

### Text To Base64

Encodes text as a Base64 string.

**Component Name:** `Text To Base64`

**Abbreviation:** `T2B64`

![Text To Base64](component-images/7_text_to_base64.png)

| Input | Type | Description |
|-------|------|-------------|
| Text | Text | Text to encode |

| Output | Type | Description |
|--------|------|-------------|
| Base64 | Text | Base64-encoded string |

### Base64 To Text

Decodes a Base64 string to text.

**Component Name:** `Base64 To Text`

**Abbreviation:** `B64T`

![Base64 To Text](component-images/7_base64_to_text.png)

| Input | Type | Description |
|-------|------|-------------|
| Base64 | Text | Base64-encoded string |

| Output | Type | Description |
|--------|------|-------------|
| Text | Text | Decoded text |

### Byte Array To Base64

Encodes binary data as a Base64 string.

**Component Name:** `Byte Array To Base64`

**Abbreviation:** `BA2B64`

![Byte Array To Base64](component-images/7_byte_array_to_base64.png)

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

![Base64 To Byte Array](component-images/7_base64_to_byte_array.png)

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

![File To Byte Array](component-images/7_file_to_byte_array.png)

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

![Byte Array To File](component-images/7_byte_array_to_file.png)

| Input | Type | Description |
|-------|------|-------------|
| Path | Text | Output file path |
| Byte Array | Byte Array | Data to write |
| Run | Boolean | Set to true to write the file |

| Output | Type | Description |
|--------|------|-------------|
| Path | Text | Path to the written file |

### Save Text

Saves text to a file.

**Component Name:** `Save Text`

**Abbreviation:** `ST`

![Save Text](component-images/7_save_text.png)

| Input | Type | Description |
|-------|------|-------------|
| Path | Text | Output file path |
| Content | Text | Text to save |
| Run | Boolean | Set to true to save |

| Output | Type | Description |
|--------|------|-------------|
| Path | Text | Path to the saved file |

### Save Web Response

Downloads response data directly to a file (useful for binary files).

**Component Name:** `Save Web Response`

**Abbreviation:** `SWR`

![Save Web Response](component-images/7_save_web_response.png)

| Input | Type | Description |
|-------|------|-------------|
| Response | HTTP Response | HTTP response to save |
| Path | Text | Output file path |
| Run | Boolean | Set to true to save |

| Output | Type | Description |
|--------|------|-------------|
| Path | Text | Path to the saved file |

### Example: Download a File

```
[GET Request: "https://example.com/file.pdf"] ── Response ──┐
[Panel: "C:\Downloads\file.pdf"] ─────────────── Path ──────┼── [Save Web Response]
[Button] ────────────────────────────────────── Run ────────┘
```

---

## Compression

### Compress Data

Compresses a byte array using GZIP.

**Component Name:** `Compress Data`

**Abbreviation:** `GZIP`

![Compress Data](component-images/7_compress_data.png)

| Input | Type | Description |
|-------|------|-------------|
| Data | Byte Array | Data to compress |

| Output | Type | Description |
|--------|------|-------------|
| Compressed | Byte Array | GZIP-compressed data |

### Decompress Data

Decompresses GZIP data.

**Component Name:** `Decompress Data`

**Abbreviation:** `UNGZIP`

![Decompress Data](component-images/7_decompress_data.png)

| Input | Type | Description |
|-------|------|-------------|
| Data | Byte Array | GZIP-compressed data |

| Output | Type | Description |
|--------|------|-------------|
| Decompressed | Byte Array | Uncompressed data |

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

![Create CSV Line](component-images/7_create_csv_line.png)

| Input | Type | Description |
|-------|------|-------------|
| Values | Text (List) | Values to join |
| Delimiter | Text | Column separator (default: `,`) |

| Output | Type | Description |
|--------|------|-------------|
| Line | Text | CSV line |

### Read CSV Line

Parses a CSV line into individual values.

**Component Name:** `Read CSV Line`

**Abbreviation:** `RCSV`

![Read CSV Line](component-images/7_read_csv_line.png)

| Input | Type | Description |
|-------|------|-------------|
| Line | Text | CSV line to parse |
| Delimiter | Text | Column separator (default: `,`) |

| Output | Type | Description |
|--------|------|-------------|
| Values | Text (List) | Parsed values |

### Save CSV

Saves data to a CSV file (includes header row support).

**Component Name:** `Save CSV`

**Abbreviation:** `SCSV`

![Save CSV](component-images/7_save_csv.png)

| Input | Type | Description |
|-------|------|-------------|
| Headers | Text (List) | Column headers |
| Rows | Text (Tree) | Data rows (each branch is a row) |
| Path | Text | Output file path |
| Delimiter | Text | Column separator (default: `,`) |
| Run | Boolean | Set to true to save |

| Output | Type | Description |
|--------|------|-------------|
| Path | Text | Path to the saved file |

---

## QR Codes

### Generate QR Code

Creates a QR code image from text.

**Component Name:** `Generate QR Code`

**Abbreviation:** `QR`

![Generate QR Code](component-images/7_generate_qr_code.png)

| Input | Type | Description |
|-------|------|-------------|
| Content | Text | Text to encode |
| Pixels Per Module | Integer | Size of each QR module in pixels (default: 20) |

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

Converts a bitmap to a PNG byte array.

**Component Name:** `Bitmap To Byte Array`

**Abbreviation:** `BMP2BA`

![Bitmap To Byte Array](component-images/7_bitmap_to_byte_array.png)

| Input | Type | Description |
|-------|------|-------------|
| Bitmap | Bitmap | Image to convert |

| Output | Type | Description |
|--------|------|-------------|
| Byte Array | Byte Array | PNG-encoded bytes |

### Byte Array To Bitmap

Converts image bytes to a bitmap.

**Component Name:** `Byte Array To Bitmap`

**Abbreviation:** `BA2BMP`

![Byte Array To Bitmap](component-images/7_byte_array_to_bitmap.png)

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

![Bitmap To Mesh](component-images/7_bitmap_to_mesh.png)

| Input | Type | Description |
|-------|------|-------------|
| Bitmap | Bitmap | Image to convert |
| Plane | Plane | Base plane for the mesh |
| Width | Number | Mesh width |
| Height | Number | Mesh height |

| Output | Type | Description |
|--------|------|-------------|
| Mesh | Mesh | Colored mesh |

---

## Color Conversion

### Color To Hex

Converts a Grasshopper color to a hex string.

**Component Name:** `Color To Hex`

**Abbreviation:** `C2H`

![Color To Hex](component-images/7_color_to_hex.png)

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

![Hex To Color](component-images/7_hex_to_color.png)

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

![Screen Capture Active Viewport](component-images/7_screen_capture_active_viewport.png)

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

![Screen Capture Viewport](component-images/7_screen_capture_viewport.png)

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

![URL Encode](component-images/7_url_encode.png)

| Input | Type | Description |
|-------|------|-------------|
| Text | Text | Text to encode |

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

![Generate GUID](component-images/7_generate_guid.png)

| Input | Type | Description |
|-------|------|-------------|
| (none) | | |

| Output | Type | Description |
|--------|------|-------------|
| GUID | Text | Unique identifier |

### Split Text Into Lines

Splits text by line breaks.

**Component Name:** `Split Text Into Lines`

**Abbreviation:** `SPLIT`

![Split Text Into Lines](component-images/7_split_text_into_lines.png)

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

![Replace Empty Branches](component-images/7_replace_empty_branches.png)

| Input | Type | Description |
|-------|------|-------------|
| Tree | Generic (Tree) | Data tree to process |
| Value | Generic | Value to insert for empty branches (optional) |

| Output | Type | Description |
|--------|------|-------------|
| Tree | Generic (Tree) | Processed tree |

Useful for maintaining data tree structure when some branches have no data.
