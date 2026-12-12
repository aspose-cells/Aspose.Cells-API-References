---
title: "RevisionDefinedName Class"
linktitle: "RevisionDefinedName"
articleTitle: "RevisionDefinedName"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.RevisionDefinedName class. Represents a revision record of a defined name change."
type: docs
weight: 6050
url: "/python-java/asposecells.api/revisiondefinedname/"
keywords: "RevisionDefinedName, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## RevisionDefinedName class

Represents a revision record of a defined name change.

```python
class RevisionDefinedName : Revision
```

## Methods

| Name | Description |
| --- | --- |
| [getId](../../asposecells.api/revision/#getid)() | Gets the number of this revision. |
| [getNewFormula](#getnewformula)() | Gets the formula. |
| [getOldFormula](#getoldformula)() | Gets the old formula. |
| [getText](#gettext)() | Gets the text of the defined name. |
| [getType](#gettype)() | Represents the type of revision. See RevisionType |
| [getWorksheet](../../asposecells.api/revision/#getworksheet)() | Gets the worksheet. |

### getNewFormula() {#getnewformula}

Gets the formula.

```python
def getNewFormula(self) -> str
```

**Returns:** str

### getOldFormula() {#getoldformula}

Gets the old formula.

```python
def getOldFormula(self) -> str
```

**Returns:** str

### getText() {#gettext}

Gets the text of the defined name.

```python
def getText(self) -> str
```

**Returns:** str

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

