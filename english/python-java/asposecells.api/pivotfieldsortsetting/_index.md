---
title: "PivotFieldSortSetting Class"
linktitle: "PivotFieldSortSetting"
articleTitle: "PivotFieldSortSetting"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.PivotFieldSortSetting class. Represents the setting for sorting pivot fields."
type: docs
weight: 5120
url: "/python-java/asposecells.api/pivotfieldsortsetting/"
keywords: "PivotFieldSortSetting, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## PivotFieldSortSetting class

Represents the setting for sorting pivot fields.

```python
class PivotFieldSortSetting
```

## Methods

| Name | Description |
| --- | --- |
| [getCell](#getcell)() | Sorts by the values in which row or column. |
| [getFieldIndex](#getfieldindex)() | :deprecated: Use PivotFieldSortSetting.SortBy property instead. |
| [getLineTypeSortedBy](#getlinetypesortedby)() | The pivot line type sorted by. See PivotLineType |
| [getSortBy](#getsortby)() | Represents the index of the field sorted by. A value of -1 indicates sorting by the pivot item's own values. When greater than or equal to zero, it represents the index of data field in the data region. |
| [getSortType](#getsorttype)() | Represents the SortOrder. See SortOrder |
| [isSimpleSort](#issimplesort)() | Indicates whether a simple data sort operation will be applied. |
| [isSortByLabels](#issortbylabels)() | Indicates whether to sort the field by itself or data field. |
| [setFieldIndex](#setfieldindex)(int) | :deprecated: Use PivotFieldSortSetting.SortBy property instead. |
| [setSimpleSort](#setsimplesort)(bool) | Indicates whether a simple data sort operation will be applied. |
| [setSortBy](#setsortby)(int) | Represents the index of the field sorted by. A value of -1 indicates sorting by the pivot item's own values. When greater than or equal to zero, it represents the index of data field in the data region. |
| [setSortType](#setsorttype)(int) | Represents the SortOrder. See SortOrder |

### getCell() {#getcell}

Sorts by the values in which row or column.

```python
def getCell(self) -> str
```

**Returns:** str

### getFieldIndex() {#getfieldindex}

:deprecated: Use PivotFieldSortSetting.SortBy property instead.

```python
def getFieldIndex(self) -> int
```

**Returns:** int

### getLineTypeSortedBy() {#getlinetypesortedby}

The pivot line type sorted by. See PivotLineType

```python
def getLineTypeSortedBy(self) -> int
```

**Returns:** int

### getSortBy() {#getsortby}

Represents the index of the field sorted by. A value of -1 indicates sorting by the pivot item's own values. When greater than or equal to zero, it represents the index of data field in the data region.

```python
def getSortBy(self) -> int
```

**Returns:** int

### getSortType() {#getsorttype}

Represents the SortOrder. See SortOrder

```python
def getSortType(self) -> int
```

**Returns:** int

### isSimpleSort() {#issimplesort}

Indicates whether a simple data sort operation will be applied.

```python
def isSimpleSort(self) -> bool
```

**Returns:** bool

### isSortByLabels() {#issortbylabels}

Indicates whether to sort the field by itself or data field.

```python
def isSortByLabels(self) -> bool
```

**Returns:** bool

### setFieldIndex(int) {#setfieldindex}

:deprecated: Use PivotFieldSortSetting.SortBy property instead.

```python
def setFieldIndex(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setSimpleSort(bool) {#setsimplesort}

Indicates whether a simple data sort operation will be applied.

```python
def setSimpleSort(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setSortBy(int) {#setsortby}

Represents the index of the field sorted by. A value of -1 indicates sorting by the pivot item's own values. When greater than or equal to zero, it represents the index of data field in the data region.

```python
def setSortBy(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setSortType(int) {#setsorttype}

Represents the SortOrder. See SortOrder

```python
def setSortType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

