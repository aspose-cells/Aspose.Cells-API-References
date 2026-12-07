---
title: "ExternalLink Class"
linktitle: "ExternalLink"
articleTitle: "ExternalLink"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.ExternalLink class. Represents an external link in a workbook."
type: docs
weight: 2430
url: "/python-java/asposecells.api/externallink/"
keywords: "ExternalLink, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## ExternalLink class

Represents an external link in a workbook.

```python
class ExternalLink
```

## Methods

| Name | Description |
| --- | --- |
| [addExternalName](#addexternalname)(str, str) | Adds an external name. |
| [getDataSource](#getdatasource)() | Represents data source of the external link. |
| [getOriginalDataSource](#getoriginaldatasource)() | Represents stored data source of the external link. |
| [getPathType](#getpathtype)() | Get the path type of this external link |
| [getType](#gettype)() | Gets the type of external link. See ExternalLinkType |
| [isReferred](#isreferred)() | Indicates whether this external link is referenced by others. |
| [isVisible](#isvisible)() | Indicates whether this external link is visible in MS Excel. |
| [setDataSource](#setdatasource)(str) | Represents data source of the external link. |
| [setOriginalDataSource](#setoriginaldatasource)(str) | Represents stored data source of the external link. |

### addExternalName(str, str) {#addexternalname}

Adds an external name.

```python
def addExternalName(self, text : str, referTo : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| text | str | The text of the external name. |
| referTo | str | The referTo of the external name. It must be a cell or the range. |

**Returns:** None

### getDataSource() {#getdatasource}

Represents data source of the external link.

```python
def getDataSource(self) -> str
```

**Returns:** str

### getOriginalDataSource() {#getoriginaldatasource}

Represents stored data source of the external link.

```python
def getOriginalDataSource(self) -> str
```

**Returns:** str

### getPathType() {#getpathtype}

Get the path type of this external link

```python
def getPathType(self) -> str
```

**Returns:** str

### getType() {#gettype}

Gets the type of external link. See ExternalLinkType

```python
def getType(self) -> int
```

**Returns:** int

### isReferred() {#isreferred}

Indicates whether this external link is referenced by others.

```python
def isReferred(self) -> bool
```

**Returns:** bool

### isVisible() {#isvisible}

Indicates whether this external link is visible in MS Excel.

```python
def isVisible(self) -> bool
```

**Returns:** bool

### setDataSource(str) {#setdatasource}

Represents data source of the external link.

```python
def setDataSource(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setOriginalDataSource(str) {#setoriginaldatasource}

Represents stored data source of the external link.

```python
def setOriginalDataSource(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

