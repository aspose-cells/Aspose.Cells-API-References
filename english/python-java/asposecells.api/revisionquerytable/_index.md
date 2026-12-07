---
title: "RevisionQueryTable Class"
linktitle: "RevisionQueryTable"
articleTitle: "RevisionQueryTable"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.RevisionQueryTable class. Represents a revision of a query table field change."
type: docs
weight: 6130
url: "/python-java/asposecells.api/revisionquerytable/"
keywords: "RevisionQueryTable, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## RevisionQueryTable class

Represents a revision of a query table field change.

```python
class RevisionQueryTable : Revision
```

## Methods

| Name | Description |
| --- | --- |
| [getCellArea](#getcellarea)() | Gets the location of the affected query table. |
| [getFieldId](#getfieldid)() | Gets ID of the specific query table field that was removed. |
| [getId](../../asposecells.api/revision/#getid)() | Gets the number of this revision. |
| [getType](#gettype)() | Represents the type of the revision. See RevisionType |
| [getWorksheet](../../asposecells.api/revision/#getworksheet)() | Gets the worksheet. |

### getCellArea() {#getcellarea}

Gets the location of the affected query table.

```python
def getCellArea(self) -> CellArea
```

**Returns:** [CellArea](../../../asposecells.api/cellarea/)

### getFieldId() {#getfieldid}

Gets ID of the specific query table field that was removed.

```python
def getFieldId(self) -> int
```

**Returns:** int

### getType() {#gettype}

Represents the type of the revision. See RevisionType

```python
def getType(self) -> int
```

**Returns:** int

### See Also

* class [Revision](../revision/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

