---
title: "PivotFilterCollection Class"
linktitle: "PivotFilterCollection"
articleTitle: "PivotFilterCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.PivotFilterCollection class. Represents a collection of all the PivotFilters."
type: docs
weight: 5170
url: "/python-java/asposecells.api/pivotfiltercollection/"
keywords: "PivotFilterCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## PivotFilterCollection class

Represents a collection of all the PivotFilters.

```python
class PivotFilterCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(int, int) | :deprecated: Use PivotFilterCollection.AddValueFilter(),AddTop10Filter(),AddLabelFilter() and AddDateFilter() methods,instead. |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [addDateFilter](#adddatefilter)(int, int, DateTime, DateTime) | Filters by date setting of row or column pivot field. |
| [addLabelFilter](#addlabelfilter)(int, int, str, str) | Filters by captions of row or column pivot field. |
| [addTop10Filter](#addtop10filter)(int, int, int, bool, int) | Filters by values of data pivot field. |
| [addValueFilter](#addvaluefilter)(int, int, int, float, float) | Filters by values of data pivot field. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [clearFilter](#clearfilter)(int) | Clear PivotFilter from the specific PivotField |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets the pivotfilter object at the specific index. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](../../asposecells.api/collectionbase/#removeat)(int) | Removes the item at the specified index. |

### add(int, int) {#add}

:deprecated: Use PivotFilterCollection.AddValueFilter(),AddTop10Filter(),AddLabelFilter() and AddDateFilter() methods,instead.

```python
def add(self, fieldIndex : int, type : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| fieldIndex | int |  |
| type | int |  |

**Returns:** int

### addDateFilter(int, int, DateTime, DateTime) {#adddatefilter}

Filters by date setting of row or column pivot field.

```python
def addDateFilter(self, baseFieldIndex : int, type : int, dateTime1 : DateTime, dateTime2 : DateTime) -> PivotFilter
```

| Parameter | Type | Description |
| --- | --- | --- |
| baseFieldIndex | int | The index of field in the source. |
| type | int | PivotFilterType. The type of filtering data. |
| dateTime1 | DateTime | The date label of filter condition |
| dateTime2 | DateTime | The upper-bound date label of between filter condition |

**Returns:** [PivotFilter](../../../asposecells.api/pivotfilter/)

### addLabelFilter(int, int, str, str) {#addlabelfilter}

Filters by captions of row or column pivot field.

```python
def addLabelFilter(self, baseFieldIndex : int, type : int, label1 : str, label2 : str) -> PivotFilter
```

| Parameter | Type | Description |
| --- | --- | --- |
| baseFieldIndex | int | The index of field in the source. |
| type | int | PivotFilterType. The type of filtering data. |
| label1 | str | The label of filter condition |
| label2 | str | The upper-bound label of between filter condition |

**Returns:** [PivotFilter](../../../asposecells.api/pivotfilter/)

### addTop10Filter(int, int, int, bool, int) {#addtop10filter}

Filters by values of data pivot field.

```python
def addTop10Filter(self, baseFieldIndex : int, valueFieldIndex : int, type : int, isTop : bool, itemCount : int) -> PivotFilter
```

| Parameter | Type | Description |
| --- | --- | --- |
| baseFieldIndex | int | The index of field in the source. |
| valueFieldIndex | int | The index of data field in the data region. |
| type | int | PivotFilterType. The type of filtering data. Only can be Count,Sum and Percent. |
| isTop | bool | Indicates whether filter from top or bottom |
| itemCount | int | The item count |

**Returns:** [PivotFilter](../../../asposecells.api/pivotfilter/)

### addValueFilter(int, int, int, float, float) {#addvaluefilter}

Filters by values of data pivot field.

```python
def addValueFilter(self, baseFieldIndex : int, valueFieldIndex : int, type : int, value1 : float, value2 : float) -> PivotFilter
```

| Parameter | Type | Description |
| --- | --- | --- |
| baseFieldIndex | int | The index of field in the source. |
| valueFieldIndex | int | The index of value field in the value region. |
| type | int | PivotFilterType. The type of filtering data. |
| value1 | float | The value of filter condition |
| value2 | float | The upper-bound value of between filter condition |

**Returns:** [PivotFilter](../../../asposecells.api/pivotfilter/)

### clearFilter(int) {#clearfilter}

Clear PivotFilter from the specific PivotField

```python
def clearFilter(self, fieldIndex : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| fieldIndex | int | the PivotField index |

**Returns:** None

### get(int) {#get}

Gets the pivotfilter object at the specific index.

```python
def get(self, index : int) -> PivotFilter
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

**Returns:** [PivotFilter](../../../asposecells.api/pivotfilter/)

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

