---
title: "RevisionCellMove Class"
linktitle: "RevisionCellMove"
articleTitle: "RevisionCellMove"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.RevisionCellMove class. Represents a revision record on a cell(s) that moved."
type: docs
weight: 6020
url: "/python-java/asposecells.api/revisioncellmove/"
keywords: "RevisionCellMove, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## RevisionCellMove class

Represents a revision record on a cell(s) that moved.

```python
class RevisionCellMove : Revision
```

## Methods

| Name | Description |
| --- | --- |
| [getDestinationArea](#getdestinationarea)() | Gets the destination area. |
| [getId](../../asposecells.api/revision/#getid)() | Gets the number of this revision. |
| [getSourceArea](#getsourcearea)() | Gets the source area. |
| [getSourceWorksheet](#getsourceworksheet)() | Gets the source worksheet. |
| [getType](#gettype)() | Represents the type of revision. See RevisionType |
| [getWorksheet](../../asposecells.api/revision/#getworksheet)() | Gets the worksheet. |

### getDestinationArea() {#getdestinationarea}

Gets the destination area.

```python
def getDestinationArea(self) -> CellArea
```

**Returns:** [CellArea](../../../asposecells.api/cellarea/)

### getSourceArea() {#getsourcearea}

Gets the source area.

```python
def getSourceArea(self) -> CellArea
```

**Returns:** [CellArea](../../../asposecells.api/cellarea/)

### getSourceWorksheet() {#getsourceworksheet}

Gets the source worksheet.

```python
def getSourceWorksheet(self) -> Worksheet
```

**Returns:** [Worksheet](../../../asposecells.api/worksheet/)

### getType() {#gettype}

Represents the type of revision. See RevisionType

```python
def getType(self) -> int
```

**Returns:** int

### See Also

* class [Revision](../revision/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

