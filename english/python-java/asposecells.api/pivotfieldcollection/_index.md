---
title: "PivotFieldCollection Class"
linktitle: "PivotFieldCollection"
articleTitle: "PivotFieldCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.PivotFieldCollection class. Represents a collection of all the PivotField objects in the different regions of the pivot table."
type: docs
weight: 5070
url: "/python-java/asposecells.api/pivotfieldcollection/"
keywords: "PivotFieldCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## PivotFieldCollection class

Represents a collection of all the [PivotField](../pivotfield/) objects in the different regions of the pivot table.

```python
class PivotFieldCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(PivotField) | Adds a PivotField Object to the specific type PivotFields. |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [addByBaseIndex](#addbybaseindex)(int) | Adds a PivotField Object to the specific type PivotFields. |
| [clear](#clear)() | clear all fields of PivotFieldCollection |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets the PivotField Object at the specific index. |
| [get](#get_1)(str) | Gets the PivotField Object of the specific name. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [getType](#gettype)() | Gets the PivotFields type. See PivotFieldType |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [insert](#insert)(int, PivotField) | Insert a pivot field at specific index. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [move](#move)(int, int) | Moves the PivotField from current position to destination position |
| [remove](#remove)(PivotField) | Removes field from the current region. |
| [removeAt](#removeat)(int) | Removes field by the index. Only for filter,row,column,data region. |

### add(PivotField) {#add}

Adds a PivotField Object to the specific type PivotFields.

```python
def add(self, pivotField : PivotField) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| pivotField | PivotField | a PivotField Object. |

**Returns:** the index of the PivotField Object in this PivotFields.

### addByBaseIndex(int) {#addbybaseindex}

Adds a PivotField Object to the specific type PivotFields.

```python
def addByBaseIndex(self, baseFieldIndex : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| baseFieldIndex | int | field index in the base PivotFields. |

**Returns:** the index of the PivotField Object in this PivotFields.

### clear() {#clear}

clear all fields of PivotFieldCollection

```python
def clear(self) -> None
```

**Returns:** None

### get(int) {#get}

Gets the PivotField Object at the specific index.

```python
def get(self, index : int) -> PivotField
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

**Returns:** [PivotField](../../../asposecells.api/pivotfield/)

### get(str) {#get_1}

Gets the PivotField Object of the specific name.

```python
def get(self, name : str) -> PivotField
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str |  |

**Returns:** [PivotField](../../../asposecells.api/pivotfield/)

### getType() {#gettype}

Gets the PivotFields type. See PivotFieldType

```python
def getType(self) -> int
```

**Returns:** int

### insert(int, PivotField) {#insert}

Insert a pivot field at specific index.

```python
def insert(self, index : int, pivotField : PivotField) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The index. |
| pivotField | PivotField | The field. |

**Returns:** None

### move(int, int) {#move}

Moves the PivotField from current position to destination position

```python
def move(self, currPos : int, destPos : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| currPos | int | Current position of PivotField based on zero |
| destPos | int | Destination position of PivotField based on zero |

**Returns:** None

### remove(PivotField) {#remove}

Removes field from the current region.

```python
def remove(self, pivotField : PivotField) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| pivotField | PivotField |  |

**Returns:** None

### removeAt(int) {#removeat}

Removes field by the index. Only for filter,row,column,data region.

```python
def removeAt(self, index : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

**Returns:** None

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

