---
title: "MetadataOptions Class"
linktitle: "MetadataOptions"
articleTitle: "MetadataOptions"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.MetadataOptions class. Represents the options of loading metadata of the file."
type: docs
weight: 4130
url: "/python-java/asposecells.api/metadataoptions/"
keywords: "MetadataOptions, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## MetadataOptions class

Represents the options of loading metadata of the file.

```python
class MetadataOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [MetadataOptions](#constructor)(int) | Initializes a new instance of the MetadataOptions class. |

## Methods

| Name | Description |
| --- | --- |
| [getKeyLength](#getkeylength)() | The key length. |
| [getMetadataType](#getmetadatatype)() | Gets the type of the metadata which is loading. See MetadataType |
| [getPassword](#getpassword)() | Represents Workbook file encryption password. |
| [setKeyLength](#setkeylength)(int) | The key length. |
| [setPassword](#setpassword)(str) | Represents Workbook file encryption password. |

### MetadataOptions(int) {#constructor}

Initializes a new instance of the MetadataOptions class.

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### getKeyLength() {#getkeylength}

The key length.

```python
def getKeyLength(self) -> int
```

**Returns:** int

### getMetadataType() {#getmetadatatype}

Gets the type of the metadata which is loading. See MetadataType

```python
def getMetadataType(self) -> int
```

**Returns:** int

### getPassword() {#getpassword}

Represents Workbook file encryption password.

```python
def getPassword(self) -> str
```

**Returns:** str

### setKeyLength(int) {#setkeylength}

The key length.

```python
def setKeyLength(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setPassword(str) {#setpassword}

Represents Workbook file encryption password.

```python
def setPassword(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

