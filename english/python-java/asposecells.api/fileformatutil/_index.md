---
title: "FileFormatUtil Class"
linktitle: "FileFormatUtil"
articleTitle: "FileFormatUtil"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.FileFormatUtil class. Provides utility methods for converting file format enums to strings or file extensions and back."
type: docs
weight: 2490
url: "/python-java/asposecells.api/fileformatutil/"
keywords: "FileFormatUtil, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## FileFormatUtil class

Provides utility methods for converting file format enums to strings or file extensions and back.

```python
class FileFormatUtil
```

## Methods

| Name | Description |
| --- | --- |
| [detectFileFormat](#detectfileformat)(InputStream) | Detects and returns the information about a format of an excel stored in a stream. |
| [detectFileFormat](#detectfileformat_1)(InputStream, str) | Detects and returns the information about a format of an excel stored in a stream. |
| [detectFileFormat](#detectfileformat_2)(str) | Detects and returns the information about a format of an excel stored in a file. |
| [detectFileFormat](#detectfileformat_3)(str, str) | Detects and returns the information about a format of an excel stored in a file. |
| [extensionToSaveFormat](#extensiontosaveformat)(str) | Converts a file name extension into a SaveFormat value. |
| [fileFormatToSaveFormat](#fileformattosaveformat)(int) | Converting file format to save format. |
| [isTemplateFormat](#istemplateformat)(str) | Returns true if the extension is .xlt, .xltX, .xltm,.ots. |
| [loadFormatToExtension](#loadformattoextension)(int) | Converts a load format enumerated value into a file extension. |
| [loadFormatToSaveFormat](#loadformattosaveformat)(int) | Converts a LoadFormat value to a SaveFormat value if possible. |
| [saveFormatToExtension](#saveformattoextension)(int) | Converts a save format enumerated value into a file extension. |
| [saveFormatToLoadFormat](#saveformattoloadformat)(int) | Converts a SaveFormat value to a LoadFormat value if possible. |
| [verifyPassword](#verifypassword)(InputStream, str) | Detects and returns the information about a format of an excel stored in a stream. |

### detectFileFormat(InputStream) {#detectfileformat}

Detects and returns the information about a format of an excel stored in a stream.

```python
def detectFileFormat(self, stream : InputStream) -> FileFormatInfo
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | InputStream | The stream |

**Returns:** A FileFormatInfo object that contains the detected information.

### detectFileFormat(InputStream, str) {#detectfileformat_1}

Detects and returns the information about a format of an excel stored in a stream.

```python
def detectFileFormat(self, stream : InputStream, password : str) -> FileFormatInfo
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | InputStream |  |
| password | str | The password for encrypted ooxml files. |

**Returns:** A FileFormatInfo object that contains the detected information.

### detectFileFormat(str) {#detectfileformat_2}

Detects and returns the information about a format of an excel stored in a file.

```python
def detectFileFormat(self, filePath : str) -> FileFormatInfo
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | str | The file path. |

**Returns:** A FileFormatInfo object that contains the detected information.

### detectFileFormat(str, str) {#detectfileformat_3}

Detects and returns the information about a format of an excel stored in a file.

```python
def detectFileFormat(self, filePath : str, password : str) -> FileFormatInfo
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | str | The file path. |
| password | str | The password for encrypted ooxml files. |

**Returns:** A FileFormatInfo object that contains the detected information.

### extensionToSaveFormat(str) {#extensiontosaveformat}

Converts a file name extension into a SaveFormat value.

```python
def extensionToSaveFormat(self, extension : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| extension | str | The file extension. Can be with or without a leading dot. Case-insensitive. |

**Returns:** SaveFormat.

### fileFormatToSaveFormat(int) {#fileformattosaveformat}

Converting file format to save format.

```python
def fileFormatToSaveFormat(self, format : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| format | int | FileFormatType. The file format type. |

**Returns:** SaveFormat.

### isTemplateFormat(str) {#istemplateformat}

Returns true if the extension is .xlt, .xltX, .xltm,.ots.

```python
def isTemplateFormat(self, extension : str) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| extension | str |  |

**Returns:** bool

### loadFormatToExtension(int) {#loadformattoextension}

Converts a load format enumerated value into a file extension.

```python
def loadFormatToExtension(self, loadFormat : int) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| loadFormat | int | LoadFormat. The loaded file format. |

**Returns:** The returned extension is a lower-case string with a leading dot.

### loadFormatToSaveFormat(int) {#loadformattosaveformat}

Converts a LoadFormat value to a SaveFormat value if possible.

```python
def loadFormatToSaveFormat(self, loadFormat : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| loadFormat | int | LoadFormat. The load format. |

**Returns:** SaveFormat. The save format.

### saveFormatToExtension(int) {#saveformattoextension}

Converts a save format enumerated value into a file extension.

```python
def saveFormatToExtension(self, format : int) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| format | int | SaveFormat. The save format. |

**Returns:** The returned extension is a lower-case string with a leading dot.

### saveFormatToLoadFormat(int) {#saveformattoloadformat}

Converts a SaveFormat value to a LoadFormat value if possible.

```python
def saveFormatToLoadFormat(self, saveFormat : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| saveFormat | int | SaveFormat. The save format. |

**Returns:** LoadFormat. The load format

### verifyPassword(InputStream, str) {#verifypassword}

Detects and returns the information about a format of an excel stored in a stream.

```python
def verifyPassword(self, stream : InputStream, password : str) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | InputStream |  |
| password | str | The password for encrypted ooxml files. |

**Returns:** Returns whether the password is corrected.

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

