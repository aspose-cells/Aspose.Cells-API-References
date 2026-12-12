---
title: "CellWatchCollection Class"
linktitle: "CellWatchCollection"
articleTitle: "CellWatchCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.CellWatchCollection class. Represents the collection of cells on this worksheet being watched in the 'watch window'."
type: docs
weight: 750
url: "/python-java/asposecells.api/cellwatchcollection/"
keywords: "CellWatchCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## CellWatchCollection class

Represents the collection of cells on this worksheet being watched in the 'watch window'.

```python
class CellWatchCollection : CollectionBase
```

## Constructors

| Name | Description |
| --- | --- |
| [CellWatchCollection](#constructor)() | Initializes a new instance of the CellWatchCollection class. |

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(int, int) | Adds CellWatch with a row and a column. |
| [add](#add_1)(str) | Adds CellWatch with the name of the cell. |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets and sets CellWatch by index. |
| [get](#get_1)(str) | Gets and sets CellWatch by the name of the cell. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](../../asposecells.api/collectionbase/#removeat)(int) | Removes the item at the specified index. |

### CellWatchCollection() {#constructor}

Initializes a new instance of the CellWatchCollection class.

### add(int, int) {#add}

Adds CellWatch with a row and a column.

```python
def add(self, row : int, column : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | The row index. |
| column | int | The column index. |

**Returns:** Returns the position of this item in the collection.

### add(str) {#add_1}

Adds CellWatch with the name of the cell.

```python
def add(self, cellName : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| cellName | str | The name of the cell. |

**Returns:** int

### get(int) {#get}

Gets and sets CellWatch by index.

```python
def get(self, index : int) -> CellWatch
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The index. |

**Returns:** [CellWatch](../../../asposecells.api/cellwatch/)

### get(str) {#get_1}

Gets and sets CellWatch by the name of the cell.

```python
def get(self, cellName : str) -> CellWatch
```

| Parameter | Type | Description |
| --- | --- | --- |
| cellName | str | The name of the cell. |

**Returns:** [CellWatch](../../../asposecells.api/cellwatch/)

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

