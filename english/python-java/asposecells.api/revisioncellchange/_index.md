---
title: "RevisionCellChange Class"
linktitle: "RevisionCellChange"
articleTitle: "RevisionCellChange"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.RevisionCellChange class. Represents the revision that changing cells."
type: docs
weight: 6000
url: "/python-java/asposecells.api/revisioncellchange/"
keywords: "RevisionCellChange, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## RevisionCellChange class

Represents the revision that changing cells.

```python
class RevisionCellChange : Revision
```

## Methods

| Name | Description |
| --- | --- |
| [getCellName](#getcellname)() | Gets the name of the cell. |
| [getColumn](#getcolumn)() | Gets the column index of the cell. |
| [getId](../../asposecells.api/revision/#getid)() | Gets the number of this revision. |
| [getNewFormula](#getnewformula)() | Gets the old formula. |
| [getNewStyle](#getnewstyle)() | Gets the new style of the cell. |
| [getNewValue](#getnewvalue)() | Gets new value of the cell. |
| [getOldFormula](#getoldformula)() | Gets the old formula. |
| [getOldStyle](#getoldstyle)() | Gets the old style of the cell. |
| [getOldValue](#getoldvalue)() | Gets old value of the cell. |
| [getRow](#getrow)() | Gets the row index of the cell. |
| [getType](#gettype)() | Represents the type of revision. See RevisionType |
| [getWorksheet](../../asposecells.api/revision/#getworksheet)() | Gets the worksheet. |
| [isNewFormatted](#isnewformatted)() | Indicates whether this cell is new formatted. |
| [isOldFormatted](#isoldformatted)() | Indicates whether this cell is old formatted. |

### getCellName() {#getcellname}

Gets the name of the cell.

```python
def getCellName(self) -> str
```

**Returns:** str

### getColumn() {#getcolumn}

Gets the column index of the cell.

```python
def getColumn(self) -> int
```

**Returns:** int

### getNewFormula() {#getnewformula}

Gets the old formula.

```python
def getNewFormula(self) -> str
```

**Returns:** str

### getNewStyle() {#getnewstyle}

Gets the new style of the cell.

```python
def getNewStyle(self) -> Style
```

**Returns:** [Style](../../../asposecells.api/style/)

### getNewValue() {#getnewvalue}

Gets new value of the cell.

```python
def getNewValue(self) -> Any
```

**Returns:** Any

### getOldFormula() {#getoldformula}

Gets the old formula.

```python
def getOldFormula(self) -> str
```

**Returns:** str

### getOldStyle() {#getoldstyle}

Gets the old style of the cell.

```python
def getOldStyle(self) -> Style
```

**Returns:** [Style](../../../asposecells.api/style/)

### getOldValue() {#getoldvalue}

Gets old value of the cell.

```python
def getOldValue(self) -> Any
```

**Returns:** Any

### getRow() {#getrow}

Gets the row index of the cell.

```python
def getRow(self) -> int
```

**Returns:** int

### getType() {#gettype}

Represents the type of revision. See RevisionType

```python
def getType(self) -> int
```

**Returns:** int

### isNewFormatted() {#isnewformatted}

Indicates whether this cell is new formatted.

```python
def isNewFormatted(self) -> bool
```

**Returns:** bool

### isOldFormatted() {#isoldformatted}

Indicates whether this cell is old formatted.

```python
def isOldFormatted(self) -> bool
```

**Returns:** bool

### See Also

* class [Revision](../revision/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

