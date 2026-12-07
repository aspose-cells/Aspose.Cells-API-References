---
title: "DeleteBlankOptions Class"
linktitle: "DeleteBlankOptions"
articleTitle: "DeleteBlankOptions"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.DeleteBlankOptions class. Represents the setting of deleting blank cells/rows/columns."
type: docs
weight: 1870
url: "/python-java/asposecells.api/deleteblankoptions/"
keywords: "DeleteBlankOptions, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## DeleteBlankOptions class

Represents the setting of deleting blank cells/rows/columns.

```python
class DeleteBlankOptions : DeleteOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [DeleteBlankOptions](#constructor)() | Initializes a new instance of the DeleteBlankOptions class. |

## Methods

| Name | Description |
| --- | --- |
| [getDrawingsAsBlank](#getdrawingsasblank)() | Indicates whether drawing related objects such as picture, shape, chart... will be taken as blank. Default value is true. |
| [getEmptyFormulaValueAsBlank](#getemptyformulavalueasblank)() | Whether one cell will be taken as blank when it is a formula and the calculated result is null or empty string. Default value is false. |
| [getEmptyStringAsBlank](#getemptystringasblank)() | Indicates whether one cell will be taken as blank when its value is an empty string. Default value is true. |
| [getEndIndex](#getendindex)() | Specifies the end row/column index(inclusive) of the range to check and delete blank rows/columns. Default value is -1 and -1 means the maximum range of all objects(cells, drawings, ...) that need to be checked. |
| [getFormulaChangeMonitor](../../asposecells.api/deleteoptions/#getformulachangemonitor)() | Gets the monitor for tracking changes caused by the deletion. |
| [getMergedCellsShrinkType](#getmergedcellsshrinktype)() | Indicates how to process merged cells when deleting blank rows/columns. See MergedCellsShrinkType |
| [getStartIndex](#getstartindex)() | Specifies the start row/column index of the range to check and delete blank row/column. |
| [getUpdateReference](../../asposecells.api/deleteoptions/#getupdatereference)() | Indicates if update references in other worksheets. |
| [setDrawingsAsBlank](#setdrawingsasblank)(bool) | Indicates whether drawing related objects such as picture, shape, chart... will be taken as blank. Default value is true. |
| [setEmptyFormulaValueAsBlank](#setemptyformulavalueasblank)(bool) | Whether one cell will be taken as blank when it is a formula and the calculated result is null or empty string. Default value is false. |
| [setEmptyStringAsBlank](#setemptystringasblank)(bool) | Indicates whether one cell will be taken as blank when its value is an empty string. Default value is true. |
| [setEndIndex](#setendindex)(int) | Specifies the end row/column index(inclusive) of the range to check and delete blank rows/columns. Default value is -1 and -1 means the maximum range of all objects(cells, drawings, ...) that need to be checked. |
| [setFormulaChangeMonitor](../../asposecells.api/deleteoptions/#setformulachangemonitor)(AbstractFormulaChangeMonitor) | Sets the monitor for tracking changes caused by the deletion. |
| [setMergedCellsShrinkType](#setmergedcellsshrinktype)(int) | Indicates how to process merged cells when deleting blank rows/columns. See MergedCellsShrinkType |
| [setStartIndex](#setstartindex)(int) | Specifies the start row/column index of the range to check and delete blank row/column. |
| [setUpdateReference](../../asposecells.api/deleteoptions/#setupdatereference)(bool) | Indicates if update references in other worksheets. |

### DeleteBlankOptions() {#constructor}

Initializes a new instance of the DeleteBlankOptions class.

### getDrawingsAsBlank() {#getdrawingsasblank}

Indicates whether drawing related objects such as picture, shape, chart... will be taken as blank. Default value is true.

```python
def getDrawingsAsBlank(self) -> bool
```

**Returns:** bool

### getEmptyFormulaValueAsBlank() {#getemptyformulavalueasblank}

Whether one cell will be taken as blank when it is a formula and the calculated result is null or empty string. Default value is false.

```python
def getEmptyFormulaValueAsBlank(self) -> bool
```

**Returns:** bool

### getEmptyStringAsBlank() {#getemptystringasblank}

Indicates whether one cell will be taken as blank when its value is an empty string. Default value is true.

```python
def getEmptyStringAsBlank(self) -> bool
```

**Returns:** bool

### getEndIndex() {#getendindex}

Specifies the end row/column index(inclusive) of the range to check and delete blank rows/columns. Default value is -1 and -1 means the maximum range of all objects(cells, drawings, ...) that need to be checked.

```python
def getEndIndex(self) -> int
```

**Returns:** int

### getMergedCellsShrinkType() {#getmergedcellsshrinktype}

Indicates how to process merged cells when deleting blank rows/columns. See MergedCellsShrinkType

```python
def getMergedCellsShrinkType(self) -> int
```

**Returns:** int

### getStartIndex() {#getstartindex}

Specifies the start row/column index of the range to check and delete blank row/column.

```python
def getStartIndex(self) -> int
```

**Returns:** int

### setDrawingsAsBlank(bool) {#setdrawingsasblank}

Indicates whether drawing related objects such as picture, shape, chart... will be taken as blank. Default value is true.

```python
def setDrawingsAsBlank(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setEmptyFormulaValueAsBlank(bool) {#setemptyformulavalueasblank}

Whether one cell will be taken as blank when it is a formula and the calculated result is null or empty string. Default value is false.

```python
def setEmptyFormulaValueAsBlank(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setEmptyStringAsBlank(bool) {#setemptystringasblank}

Indicates whether one cell will be taken as blank when its value is an empty string. Default value is true.

```python
def setEmptyStringAsBlank(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setEndIndex(int) {#setendindex}

Specifies the end row/column index(inclusive) of the range to check and delete blank rows/columns. Default value is -1 and -1 means the maximum range of all objects(cells, drawings, ...) that need to be checked.

```python
def setEndIndex(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setMergedCellsShrinkType(int) {#setmergedcellsshrinktype}

Indicates how to process merged cells when deleting blank rows/columns. See MergedCellsShrinkType

```python
def setMergedCellsShrinkType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setStartIndex(int) {#setstartindex}

Specifies the start row/column index of the range to check and delete blank row/column.

```python
def setStartIndex(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### See Also

* class [DeleteOptions](../deleteoptions/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

