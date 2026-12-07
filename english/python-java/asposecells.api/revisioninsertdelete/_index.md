---
title: "RevisionInsertDelete Class"
linktitle: "RevisionInsertDelete"
articleTitle: "RevisionInsertDelete"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.RevisionInsertDelete class. Represents a revision record of a row/column insert/delete action."
type: docs
weight: 6080
url: "/python-java/asposecells.api/revisioninsertdelete/"
keywords: "RevisionInsertDelete, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## RevisionInsertDelete class

Represents a revision record of a row/column insert/delete action.

```python
class RevisionInsertDelete : Revision
```

## Methods

| Name | Description |
| --- | --- |
| [getActionType](#getactiontype)() | Gets the action type of this revision. See RevisionActionType |
| [getCellArea](#getcellarea)() | Gets the inserting/deleting range. |
| [getId](../../asposecells.api/revision/#getid)() | Gets the number of this revision. |
| [getRevisions](#getrevisions)() | Gets revision list by this operation. |
| [getType](#gettype)() | Represents the type of revision. See RevisionType |
| [getWorksheet](../../asposecells.api/revision/#getworksheet)() | Gets the worksheet. |

### getActionType() {#getactiontype}

Gets the action type of this revision. See RevisionActionType

```python
def getActionType(self) -> int
```

**Returns:** int

### getCellArea() {#getcellarea}

Gets the inserting/deleting range.

```python
def getCellArea(self) -> CellArea
```

**Returns:** [CellArea](../../../asposecells.api/cellarea/)

### getRevisions() {#getrevisions}

Gets revision list by this operation.

```python
def getRevisions(self) -> RevisionCollection
```

**Returns:** [RevisionCollection](../../../asposecells.api/revisioncollection/)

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

