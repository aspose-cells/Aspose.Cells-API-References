---
title: "SlicerCollection Class"
linktitle: "SlicerCollection"
articleTitle: "SlicerCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.SlicerCollection class. Specifies the collection of all the Slicer objects on the specified worksheet."
type: docs
weight: 6710
url: "/python-java/asposecells.api/slicercollection/"
keywords: "SlicerCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## SlicerCollection class

Specifies the collection of all the [Slicer](../slicer/) objects on the specified worksheet.

```python
class SlicerCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(PivotTable, str, str) | Add a new Slicer using PivotTable as data source |
| [add](#add_1)(PivotTable, int, int, str) | Add a new Slicer using PivotTable as data source |
| [add](#add_2)(PivotTable, int, int, int) | Add a new Slicer using PivotTable as data source |
| [add](#add_3)(PivotTable, str, int) | Add a new Slicer using PivotTable as data source |
| [add](#add_4)(PivotTable, int, int, PivotField) | Add a new Slicer using PivotTable as data source |
| [add](#add_5)(PivotTable, str, PivotField) | Add a new Slicer using PivotTable as data source |
| [add](#add_6)(ListObject, int, str) | Add a new Slicer using ListObjet as data source |
| [add](#add_7)(ListObject, ListColumn, str) | Add a new Slicer using ListObjet as data source |
| [add](#add_8)(ListObject, ListColumn, int, int) | Add a new Slicer using ListObjet as data source |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [clear](#clear)() | Clear all Slicers. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets the Slicer by index. |
| [get](#get_1)(str) | Gets the Slicer by slicer's name. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [remove](#remove)(Slicer) | Remove the specified Slicer |
| [removeAt](#removeat)(int) | Deletes the Slicer at the specified index |

### add(PivotTable, str, str) {#add}

Add a new Slicer using PivotTable as data source

```python
def add(self, pivot : PivotTable, destCellName : str, baseFieldName : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| pivot | PivotTable | PivotTable object |
| destCellName | str | The cell in the upper-left corner of the Slicer range. |
| baseFieldName | str | The name of PivotField in PivotTable.BaseFields |

**Returns:** The new add Slicer index

### add(PivotTable, int, int, str) {#add_1}

Add a new Slicer using PivotTable as data source

```python
def add(self, pivot : PivotTable, row : int, column : int, baseFieldName : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| pivot | PivotTable | PivotTable object |
| row | int | Row index of the cell in the upper-left corner of the Slicer range. |
| column | int | Column index of the cell in the upper-left corner of the Slicer range. |
| baseFieldName | str | The name of PivotField in PivotTable.BaseFields |

**Returns:** The new add Slicer index

### add(PivotTable, int, int, int) {#add_2}

Add a new Slicer using PivotTable as data source

```python
def add(self, pivot : PivotTable, row : int, column : int, baseFieldIndex : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| pivot | PivotTable | PivotTable object |
| row | int | Row index of the cell in the upper-left corner of the Slicer range. |
| column | int | Column index of the cell in the upper-left corner of the Slicer range. |
| baseFieldIndex | int | The index of PivotField in PivotTable.BaseFields |

**Returns:** The new add Slicer index

### add(PivotTable, str, int) {#add_3}

Add a new Slicer using PivotTable as data source

```python
def add(self, pivot : PivotTable, destCellName : str, baseFieldIndex : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| pivot | PivotTable | PivotTable object |
| destCellName | str | The cell in the upper-left corner of the Slicer range. |
| baseFieldIndex | int | The index of PivotField in PivotTable.BaseFields |

**Returns:** The new add Slicer index

### add(PivotTable, int, int, PivotField) {#add_4}

Add a new Slicer using PivotTable as data source

```python
def add(self, pivot : PivotTable, row : int, column : int, baseField : PivotField) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| pivot | PivotTable | PivotTable object |
| row | int | Row index of the cell in the upper-left corner of the Slicer range. |
| column | int | Column index of the cell in the upper-left corner of the Slicer range. |
| baseField | PivotField | The PivotField in PivotTable.BaseFields |

**Returns:** The new add Slicer index

### add(PivotTable, str, PivotField) {#add_5}

Add a new Slicer using PivotTable as data source

```python
def add(self, pivot : PivotTable, destCellName : str, baseField : PivotField) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| pivot | PivotTable | PivotTable object |
| destCellName | str | The cell in the upper-left corner of the Slicer range. |
| baseField | PivotField | The PivotField in PivotTable.BaseFields |

**Returns:** The new add Slicer index

### add(ListObject, int, str) {#add_6}

Add a new Slicer using ListObjet as data source

```python
def add(self, table : ListObject, index : int, destCellName : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| table | ListObject | ListObject object |
| index | int | The index of ListColumn in ListObject.ListColumns |
| destCellName | str | The cell in the upper-left corner of the Slicer range. |

**Returns:** The new add Slicer index

### add(ListObject, ListColumn, str) {#add_7}

Add a new Slicer using ListObjet as data source

```python
def add(self, table : ListObject, listColumn : ListColumn, destCellName : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| table | ListObject | ListObject object |
| listColumn | ListColumn | The ListColumn in ListObject.ListColumns |
| destCellName | str | The cell in the upper-left corner of the Slicer range. |

**Returns:** The new add Slicer index

### add(ListObject, ListColumn, int, int) {#add_8}

Add a new Slicer using ListObjet as data source

```python
def add(self, table : ListObject, listColumn : ListColumn, row : int, column : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| table | ListObject | ListObject object |
| listColumn | ListColumn | The ListColumn in ListObject.ListColumns |
| row | int | Row index of the cell in the upper-left corner of the Slicer range. |
| column | int | Column index of the cell in the upper-left corner of the Slicer range. |

**Returns:** The new add Slicer index

### clear() {#clear}

Clear all Slicers.

```python
def clear(self) -> None
```

**Returns:** None

### get(int) {#get}

Gets the Slicer by index.

```python
def get(self, index : int) -> Slicer
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

**Returns:** [Slicer](../../../asposecells.api/slicer/)

### get(str) {#get_1}

Gets the Slicer  by slicer's name.

```python
def get(self, name : str) -> Slicer
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str |  |

**Returns:** [Slicer](../../../asposecells.api/slicer/)

### remove(Slicer) {#remove}

Remove the specified Slicer

```python
def remove(self, slicer : Slicer) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| slicer | Slicer | The Slicer object |

**Returns:** None

### removeAt(int) {#removeat}

Deletes the Slicer at the specified index

```python
def removeAt(self, index : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The position index in Slicer collection |

**Returns:** None

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

