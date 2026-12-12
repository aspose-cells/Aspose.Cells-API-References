---
title: "RevisionFormat Class"
linktitle: "RevisionFormat"
articleTitle: "RevisionFormat"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.RevisionFormat class. Represents a revision record of information about a formatting change."
type: docs
weight: 6060
url: "/python-java/asposecells.api/revisionformat/"
keywords: "RevisionFormat, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## RevisionFormat class

Represents a revision record of information about a formatting change.

```python
class RevisionFormat : Revision
```

## Methods

| Name | Description |
| --- | --- |
| [getAreas](#getareas)() | The range to which this formatting was applied. |
| [getId](../../asposecells.api/revision/#getid)() | Gets the number of this revision. |
| [getStyle](#getstyle)() | Gets the applied style. |
| [getType](#gettype)() | Gets the type of revision. See RevisionType |
| [getWorksheet](../../asposecells.api/revision/#getworksheet)() | Gets the worksheet. |

### getAreas() {#getareas}

The range to which this formatting was applied.

```python
def getAreas(self) -> list[CellArea]
```

**Returns:** list[CellArea]

### getStyle() {#getstyle}

Gets the applied style.

```python
def getStyle(self) -> Style
```

**Returns:** [Style](../../../asposecells.api/style/)

### getType() {#gettype}

Gets the type of revision. See RevisionType

```python
def getType(self) -> int
```

**Returns:** int

### See Also

* class [Revision](../revision/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

