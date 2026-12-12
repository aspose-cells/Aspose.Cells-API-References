---
title: "RevisionAutoFormat Class"
linktitle: "RevisionAutoFormat"
articleTitle: "RevisionAutoFormat"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.RevisionAutoFormat class. represents a revision record of information about a formatting change."
type: docs
weight: 5990
url: "/python-java/asposecells.api/revisionautoformat/"
keywords: "RevisionAutoFormat, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## RevisionAutoFormat class

represents a revision record of information about a formatting change.

```python
class RevisionAutoFormat : Revision
```

## Methods

| Name | Description |
| --- | --- |
| [getCellArea](#getcellarea)() | Gets the location where the formatting was applied. |
| [getId](../../asposecells.api/revision/#getid)() | Gets the number of this revision. |
| [getType](#gettype)() | Gets the type of the revision. See RevisionType |
| [getWorksheet](../../asposecells.api/revision/#getworksheet)() | Gets the worksheet. |

### getCellArea() {#getcellarea}

Gets the location where the formatting was applied.

```python
def getCellArea(self) -> CellArea
```

**Returns:** [CellArea](../../../asposecells.api/cellarea/)

### getType() {#gettype}

Gets the type of the revision. See RevisionType

```python
def getType(self) -> int
```

**Returns:** int

### See Also

* class [Revision](../revision/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

