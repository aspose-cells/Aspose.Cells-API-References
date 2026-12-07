---
title: "RevisionCustomView Class"
linktitle: "RevisionCustomView"
articleTitle: "RevisionCustomView"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.RevisionCustomView class. Represents a revision record of adding or removing a custom view to the workbook"
type: docs
weight: 6040
url: "/python-java/asposecells.api/revisioncustomview/"
keywords: "RevisionCustomView, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## RevisionCustomView class

Represents a revision record of adding or removing a custom view to the workbook

```python
class RevisionCustomView : Revision
```

## Methods

| Name | Description |
| --- | --- |
| [getActionType](#getactiontype)() | Gets the type of action. See RevisionActionType |
| [getGuid](#getguid)() | Gets the globally unique identifier of the custom view. |
| [getId](../../asposecells.api/revision/#getid)() | Gets the number of this revision. |
| [getType](#gettype)() | Gets the type of revision. See RevisionType |
| [getWorksheet](../../asposecells.api/revision/#getworksheet)() | Gets the worksheet. |

### getActionType() {#getactiontype}

Gets the type of action. See RevisionActionType

```python
def getActionType(self) -> int
```

**Returns:** int

### getGuid() {#getguid}

Gets the globally unique identifier of the custom view.

```python
def getGuid(self) -> java.util.UUID
```

**Returns:** UUID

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

