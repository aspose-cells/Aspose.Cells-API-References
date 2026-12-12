---
title: "RevisionCellComment Class"
linktitle: "RevisionCellComment"
articleTitle: "RevisionCellComment"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.RevisionCellComment class. Represents a revision record of a cell comment change."
type: docs
weight: 6010
url: "/python-java/asposecells.api/revisioncellcomment/"
keywords: "RevisionCellComment, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## RevisionCellComment class

Represents a revision record of a cell comment change.

```python
class RevisionCellComment : Revision
```

## Methods

| Name | Description |
| --- | --- |
| [getActionType](#getactiontype)() | Gets the action type of the revision. See RevisionActionType |
| [getCellName](#getcellname)() | Gets the name of the cell. |
| [getColumn](#getcolumn)() | Gets the column index of the which contains a comment. |
| [getId](../../asposecells.api/revision/#getid)() | Gets the number of this revision. |
| [getNewLength](#getnewlength)() | Gets Length of the comment before this revision was made. |
| [getOldLength](#getoldlength)() | Gets Length of the comment text added in this revision. |
| [getRow](#getrow)() | Gets the row index of the which contains a comment. |
| [getType](#gettype)() | Gets the type of revision. See RevisionType |
| [getWorksheet](../../asposecells.api/revision/#getworksheet)() | Gets the worksheet. |
| [isOldComment](#isoldcomment)() | Indicates whether it's an old comment. |
| [setCellName](#setcellname)(str) | Gets the name of the cell. |

### getActionType() {#getactiontype}

Gets the action type of the revision. See RevisionActionType

```python
def getActionType(self) -> int
```

**Returns:** int

### getCellName() {#getcellname}

Gets the name of the cell.

```python
def getCellName(self) -> str
```

**Returns:** str

### getColumn() {#getcolumn}

Gets the column index of the which contains a comment.

```python
def getColumn(self) -> int
```

**Returns:** int

### getNewLength() {#getnewlength}

Gets Length of the comment before this revision was made.

```python
def getNewLength(self) -> int
```

**Returns:** int

### getOldLength() {#getoldlength}

Gets Length of the comment text added in this revision.

```python
def getOldLength(self) -> int
```

**Returns:** int

### getRow() {#getrow}

Gets the row index of the which contains a comment.

```python
def getRow(self) -> int
```

**Returns:** int

### getType() {#gettype}

Gets the type of revision. See RevisionType

```python
def getType(self) -> int
```

**Returns:** int

### isOldComment() {#isoldcomment}

Indicates whether it's an  old comment.

```python
def isOldComment(self) -> bool
```

**Returns:** bool

### setCellName(str) {#setcellname}

Gets the name of the cell.

```python
def setCellName(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### See Also

* class [Revision](../revision/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

