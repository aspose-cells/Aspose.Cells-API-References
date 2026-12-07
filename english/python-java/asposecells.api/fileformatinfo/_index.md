---
title: "FileFormatInfo Class"
linktitle: "FileFormatInfo"
articleTitle: "FileFormatInfo"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.FileFormatInfo class. Contains data returned by FileFormatUtil file format detection methods."
type: docs
weight: 2470
url: "/python-java/asposecells.api/fileformatinfo/"
keywords: "FileFormatInfo, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## FileFormatInfo class

Contains data returned by [FileFormatUtil](../fileformatutil/) file format detection methods.

```python
class FileFormatInfo
```

## Constructors

| Name | Description |
| --- | --- |
| [FileFormatInfo](#constructor)() | Initializes a new instance of the FileFormatInfo class. |

## Methods

| Name | Description |
| --- | --- |
| [getFileFormatType](#getfileformattype)() | Gets the detected file format. See FileFormatType |
| [getLoadFormat](#getloadformat)() | Gets the detected load format. See LoadFormat |
| [isEncrypted](#isencrypted)() | Returns true if the document is encrypted and requires a password to open. |
| [isProtectedByRMS](#isprotectedbyrms)() | Indicates whether the file is protected by Microsoft Rights Management Server. |

### FileFormatInfo() {#constructor}

Initializes a new instance of the FileFormatInfo class.

### getFileFormatType() {#getfileformattype}

Gets the detected file format. See FileFormatType

```python
def getFileFormatType(self) -> int
```

**Returns:** int

### getLoadFormat() {#getloadformat}

Gets the detected load format. See LoadFormat

```python
def getLoadFormat(self) -> int
```

**Returns:** int

### isEncrypted() {#isencrypted}

Returns true if the document is encrypted and requires a password to open.

```python
def isEncrypted(self) -> bool
```

**Returns:** bool

### isProtectedByRMS() {#isprotectedbyrms}

Indicates whether the file is protected by Microsoft Rights Management Server.

```python
def isProtectedByRMS(self) -> bool
```

**Returns:** bool

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

