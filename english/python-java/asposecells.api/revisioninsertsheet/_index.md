---
title: "RevisionInsertSheet Class"
linktitle: "RevisionInsertSheet"
articleTitle: "RevisionInsertSheet"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.RevisionInsertSheet class. Represents a revision record of a sheet that was inserted."
type: docs
weight: 6090
url: "/python-java/asposecells.api/revisioninsertsheet/"
keywords: "RevisionInsertSheet, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## RevisionInsertSheet class

Represents a revision record of a sheet that was inserted.

```python
class RevisionInsertSheet : Revision
```

## Methods

| Name | Description |
| --- | --- |
| [getActionType](#getactiontype)() | Gets the action type of the revision. See RevisionActionType |
| [getId](../../asposecells.api/revision/#getid)() | Gets the number of this revision. |
| [getName](#getname)() | Gets the name of the worksheet. |
| [getSheetPosition](#getsheetposition)() | Gets the zero based position of the new sheet in the sheet tab bar. |
| [getType](#gettype)() | Gets the type of revision. See RevisionType |
| [getWorksheet](../../asposecells.api/revision/#getworksheet)() | Gets the worksheet. |

### getActionType() {#getactiontype}

Gets the action type of the revision. See RevisionActionType

```python
def getActionType(self) -> int
```

**Returns:** int

### getName() {#getname}

Gets the name of the worksheet.

```python
def getName(self) -> str
```

**Returns:** str

### getSheetPosition() {#getsheetposition}

Gets the zero based position of the new sheet in the sheet tab bar.

```python
def getSheetPosition(self) -> int
```

**Returns:** int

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

