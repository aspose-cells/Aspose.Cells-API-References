---
title: "Name Class"
linktitle: "Name"
articleTitle: "Name"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.Name class. Represents a defined name for a range of cells."
type: docs
weight: 4320
url: "/python-java/asposecells.api/name/"
keywords: "Name, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## Name class

Represents a defined name for a range of cells.

```python
class Name
```

## Methods

| Name | Description |
| --- | --- |
| [getComment](#getcomment)() | Gets the comment of the name. Only applies for Excel 2007 or higher versions. |
| [getFullText](#getfulltext)() | Gets the name full text of the object with the scope setting. |
| [getR1C1RefersTo](#getr1c1refersto)() | Gets a R1C1 reference of the Name. |
| [getRange](#getrange)() | Gets the range if this name refers to a range. |
| [getRange](#getrange_1)(bool) | Gets the range if this name refers to a range |
| [getRange](#getrange_2)(int, int, int) | Gets the range if this name refers to a range. If the reference of this name is not absolute, the range may be different for different cell. |
| [getRanges](#getranges)() | Gets all ranges referred by this name. |
| [getRanges](#getranges_1)(bool) | Gets all ranges referred by this name. |
| [getReferredAreas](#getreferredareas)(bool) | Gets all references referred by this name. |
| [getRefersTo](#getrefersto)() | Returns or sets the formula that the name is defined to refer to, beginning with an equal sign. |
| [getRefersTo](#getrefersto_1)(bool, bool) | Get the reference of this Name. |
| [getRefersTo](#getrefersto_2)(bool, bool, int, int) | Get the reference of this Name based on specified cell. |
| [getSheetIndex](#getsheetindex)() | Indicates this name belongs to Workbook or Worksheet. 0 = Global name, otherwise index to sheet (one-based) |
| [getText](#gettext)() | Gets the name text of the object. |
| [isReferred](#isreferred)() | Indicates whether this name is referred by other formulas. |
| [isVisible](#isvisible)() | Indicates whether the name is visible. |
| [setComment](#setcomment)(str) | Sets the comment of the name. Only applies for Excel 2007 or higher versions. |
| [setR1C1RefersTo](#setr1c1refersto)(str) | Sets a R1C1 reference of the Name. |
| [setRefersTo](#setrefersto)(str) | Returns or sets the formula that the name is defined to refer to, beginning with an equal sign. |
| [setRefersTo](#setrefersto_1)(str, bool, bool) | Set the reference of this Name. |
| [setSheetIndex](#setsheetindex)(int) | Indicates this name belongs to Workbook or Worksheet. 0 = Global name, otherwise index to sheet (one-based) |
| [setText](#settext)(str) | Gets the name text of the object. |
| [setVisible](#setvisible)(bool) | Indicates whether the name is visible. |
| [toString](#tostring)() | Returns a string represents the current Range object. |

### getComment() {#getcomment}

Gets the comment of the name. Only applies for Excel 2007 or higher versions.

```python
def getComment(self) -> str
```

**Returns:** str

### getFullText() {#getfulltext}

Gets the name  full text of the object with the scope setting.

```python
def getFullText(self) -> str
```

**Returns:** str

### getR1C1RefersTo() {#getr1c1refersto}

Gets a R1C1 reference of the Name.

```python
def getR1C1RefersTo(self) -> str
```

**Returns:** str

### getRange() {#getrange}

Gets the range if this name refers to a range.

```python
def getRange(self) -> Range
```

**Returns:** [Range](../../../asposecells.api/range/)

### getRange(bool) {#getrange_1}

Gets the range if this name refers to a range

```python
def getRange(self, recalculate : bool) -> Range
```

| Parameter | Type | Description |
| --- | --- | --- |
| recalculate | bool | whether recalculate it if this name has been calculated before this invocation. |

**Returns:** The range.

### getRange(int, int, int) {#getrange_2}

Gets the range if this name refers to a range. If the reference of this name is not absolute, the range may be different for different cell.

```python
def getRange(self, sheetIndex : int, row : int, column : int) -> Range
```

| Parameter | Type | Description |
| --- | --- | --- |
| sheetIndex | int | The according sheet index. |
| row | int | The according row index. |
| column | int | The according column index |

**Returns:** The range.

### getRanges() {#getranges}

Gets all ranges referred by this name.

```python
def getRanges(self) -> list[Range]
```

**Returns:** list[Range]

### getRanges(bool) {#getranges_1}

Gets all ranges referred by this name.

```python
def getRanges(self, recalculate : bool) -> list[Range]
```

| Parameter | Type | Description |
| --- | --- | --- |
| recalculate | bool | whether recalculate it if this name has been calculated before this invocation. |

**Returns:** All ranges.

### getReferredAreas(bool) {#getreferredareas}

Gets all references referred by this name.

```python
def getReferredAreas(self, recalculate : bool) -> list[ReferredArea]
```

| Parameter | Type | Description |
| --- | --- | --- |
| recalculate | bool | whether recalculate it if this name has been calculated before this invocation. |

**Returns:** All ranges.

### getRefersTo() {#getrefersto}

Returns or sets the formula that the name is defined to refer to, beginning with an equal sign.

```python
def getRefersTo(self) -> str
```

**Returns:** str

### getRefersTo(bool, bool) {#getrefersto_1}

Get the reference of this Name.

```python
def getRefersTo(self, isR1C1 : bool, isLocal : bool) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| isR1C1 | bool | Whether the reference needs to be formatted as R1C1. |
| isLocal | bool | Whether the reference needs to be formatted by locale. |

**Returns:** str

### getRefersTo(bool, bool, int, int) {#getrefersto_2}

Get the reference of this Name based on specified cell.

```python
def getRefersTo(self, isR1C1 : bool, isLocal : bool, row : int, column : int) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| isR1C1 | bool | Whether the reference needs to be formatted as R1C1. |
| isLocal | bool | Whether the reference needs to be formatted by locale. |
| row | int | The row index of the cell. |
| column | int | The column index of the cell. |

**Returns:** str

### getSheetIndex() {#getsheetindex}

Indicates this name belongs to Workbook or Worksheet. 0 = Global name, otherwise index to sheet (one-based)

```python
def getSheetIndex(self) -> int
```

**Returns:** int

### getText() {#gettext}

Gets the name text of the object.

```python
def getText(self) -> str
```

**Returns:** str

### isReferred() {#isreferred}

Indicates whether this name is referred by other formulas.

```python
def isReferred(self) -> bool
```

**Returns:** bool

### isVisible() {#isvisible}

Indicates whether the name is visible.

```python
def isVisible(self) -> bool
```

**Returns:** bool

### setComment(str) {#setcomment}

Sets the comment of the name. Only applies for Excel 2007 or higher versions.

```python
def setComment(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setR1C1RefersTo(str) {#setr1c1refersto}

Sets a R1C1 reference of the Name.

```python
def setR1C1RefersTo(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setRefersTo(str) {#setrefersto}

Returns or sets the formula that the name is defined to refer to, beginning with an equal sign.

```python
def setRefersTo(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setRefersTo(str, bool, bool) {#setrefersto_1}

Set the reference of this Name.

```python
def setRefersTo(self, refersTo : str, isR1C1 : bool, isLocal : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| refersTo | str | The reference. |
| isR1C1 | bool | Whether the reference is R1C1 format. |
| isLocal | bool | Whether the reference is locale formatted. |

**Returns:** None

### setSheetIndex(int) {#setsheetindex}

Indicates this name belongs to Workbook or Worksheet. 0 = Global name, otherwise index to sheet (one-based)

```python
def setSheetIndex(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setText(str) {#settext}

Gets the name text of the object.

```python
def setText(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setVisible(bool) {#setvisible}

Indicates whether the name is visible.

```python
def setVisible(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### toString() {#tostring}

Returns a string represents the current Range object.

```python
def toString(self) -> str
```

**Returns:** str

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

