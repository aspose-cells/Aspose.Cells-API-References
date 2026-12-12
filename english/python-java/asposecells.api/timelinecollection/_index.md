---
title: "TimelineCollection Class"
linktitle: "TimelineCollection"
articleTitle: "TimelineCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.TimelineCollection class. Specifies the collection of all the Timeline objects on the worksheet. It was supported since Excel 2013."
type: docs
weight: 7660
url: "/python-java/asposecells.api/timelinecollection/"
keywords: "TimelineCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## TimelineCollection class

Specifies the collection of all the [Timeline](../timeline/) objects on the worksheet. It was supported since Excel 2013.

```python
class TimelineCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(PivotTable, int, int, str) | Add a new Timeline using PivotTable as data source |
| [add](#add_1)(PivotTable, str, str) | Add a new Timeline using PivotTable as data source |
| [add](#add_2)(PivotTable, int, int, int) | Add a new Timeline using PivotTable as data source |
| [add](#add_3)(PivotTable, str, int) | Add a new Timeline using PivotTable as data source |
| [add](#add_4)(PivotTable, int, int, PivotField) | Add a new Timeline using PivotTable as data source |
| [add](#add_5)(PivotTable, str, PivotField) | Add a new Timeline using PivotTable as data source |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets the Timeline by index. |
| [get](#get_1)(str) | Gets the Timeline by Timeline's name. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](../../asposecells.api/collectionbase/#removeat)(int) | Removes the item at the specified index. |

### add(PivotTable, int, int, str) {#add}

Add a new Timeline using PivotTable as data source

```python
def add(self, pivot : PivotTable, row : int, column : int, baseFieldName : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| pivot | PivotTable | PivotTable object |
| row | int | Row index of the cell in the upper-left corner of the Timeline range. |
| column | int | Column index of the cell in the upper-left corner of the Timeline range. |
| baseFieldName | str | The name of PivotField in PivotTable.BaseFields |

**Returns:** The new add Timeline index

### add(PivotTable, str, str) {#add_1}

Add a new Timeline using PivotTable as data source

```python
def add(self, pivot : PivotTable, destCellName : str, baseFieldName : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| pivot | PivotTable | PivotTable object |
| destCellName | str | The cell name in the upper-left corner of the Timeline range. |
| baseFieldName | str | The name of PivotField in PivotTable.BaseFields |

**Returns:** The new add Timeline index

### add(PivotTable, int, int, int) {#add_2}

Add a new Timeline using PivotTable as data source

```python
def add(self, pivot : PivotTable, row : int, column : int, baseFieldIndex : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| pivot | PivotTable | PivotTable object |
| row | int | Row index of the cell in the upper-left corner of the Timeline range. |
| column | int | Column index of the cell in the upper-left corner of the Timeline range. |
| baseFieldIndex | int | The index of PivotField in PivotTable.BaseFields |

**Returns:** The new add Timeline index

### add(PivotTable, str, int) {#add_3}

Add a new Timeline using PivotTable as data source

```python
def add(self, pivot : PivotTable, destCellName : str, baseFieldIndex : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| pivot | PivotTable | PivotTable object |
| destCellName | str | The cell name in the upper-left corner of the Timeline range. |
| baseFieldIndex | int | The index of PivotField in PivotTable.BaseFields |

**Returns:** The new add Timeline index

### add(PivotTable, int, int, PivotField) {#add_4}

Add a new Timeline using PivotTable as data source

```python
def add(self, pivot : PivotTable, row : int, column : int, baseField : PivotField) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| pivot | PivotTable | PivotTable object |
| row | int | Row index of the cell in the upper-left corner of the Timeline range. |
| column | int | Column index of the cell in the upper-left corner of the Timeline range. |
| baseField | PivotField | The PivotField in PivotTable.BaseFields |

**Returns:** The new add Timeline index

### add(PivotTable, str, PivotField) {#add_5}

Add a new Timeline using PivotTable as data source

```python
def add(self, pivot : PivotTable, destCellName : str, baseField : PivotField) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| pivot | PivotTable | PivotTable object |
| destCellName | str | The cell name in the upper-left corner of the Timeline range. |
| baseField | PivotField | The PivotField in PivotTable.BaseFields |

**Returns:** The new add Timeline index

### get(int) {#get}

Gets the Timeline by index.

```python
def get(self, index : int) -> Timeline
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

**Returns:** [Timeline](../../../asposecells.api/timeline/)

### get(str) {#get_1}

Gets the Timeline  by Timeline's name.

```python
def get(self, name : str) -> Timeline
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str |  |

**Returns:** [Timeline](../../../asposecells.api/timeline/)

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

