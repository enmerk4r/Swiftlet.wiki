# Utilities Components

Utility components for data conversion, encoding, file operations, and more.

## Text/Bytes Conversion

### Text To Byte Array

Converts text to a byte array using UTF-8 encoding.

**Component Name:** `Text To Byte Array`

**Abbreviation:** `T2BA`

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

| Input | Type | Description |
|-------|------|-------------|
| Hex | Text | Hex color string |

| Output | Type | Description |
|--------|------|-------------|
| Color | Colour | Grasshopper color |

---

## Other Utilities

### URL Encode

URL-encodes a string for safe use in URLs.

**Component Name:** `URL Encode`

**Abbreviation:** `UENC`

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

| Input | Type | Description |
|-------|------|-------------|
| Tree | Generic (Tree) | Data tree to process |
| Value | Generic | Value to insert for empty branches (optional) |

| Output | Type | Description |
|--------|------|-------------|
| Tree | Generic (Tree) | Processed tree |

Useful for maintaining data tree structure when some branches have no data.
