---
title: "FolderFontSource Class"
linktitle: "FolderFontSource"
articleTitle: "FolderFontSource"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.FolderFontSource class. Represents the folder that contains TrueType font files."
type: docs
weight: 2650
url: "/python-java/asposecells.api/folderfontsource/"
keywords: "FolderFontSource, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## FolderFontSource class

Represents the folder that contains TrueType font files.

```python
class FolderFontSource : FontSourceBase
```

## Constructors

| Name | Description |
| --- | --- |
| [FolderFontSource](#constructor)(str, bool) | Initializes a new instance of the FolderFontSource class. |

## Methods

| Name | Description |
| --- | --- |
| [getFolderPath](#getfolderpath)() | Path to fonts folder. |
| [getScanSubFolders](#getscansubfolders)() | Determines whether or not to scan the subfolders. |
| [getType](#gettype)() | Returns the type of the font source. See FontSourceType |

### FolderFontSource(str, bool) {#constructor}

Initializes a new instance of the FolderFontSource class.

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |
| value2 | bool |  |

### getFolderPath() {#getfolderpath}

Path to fonts folder.

```python
def getFolderPath(self) -> str
```

**Returns:** str

### getScanSubFolders() {#getscansubfolders}

Determines whether or not to scan the subfolders.

```python
def getScanSubFolders(self) -> bool
```

**Returns:** bool

### getType() {#gettype}

Returns the type of the font source. See FontSourceType

```python
def getType(self) -> int
```

**Returns:** int

### See Also

* class [FontSourceBase](../fontsourcebase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

