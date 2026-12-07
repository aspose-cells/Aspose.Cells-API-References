---
title: "VerticalPageBreakCollection Class"
linktitle: "VerticalPageBreakCollection"
articleTitle: "VerticalPageBreakCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.VerticalPageBreakCollection class. Encapsulates a collection of VerticalPageBreak objects."
type: docs
weight: 8000
url: "/python-java/asposecells.api/verticalpagebreakcollection/"
keywords: "VerticalPageBreakCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## VerticalPageBreakCollection class

Encapsulates a collection of [VerticalPageBreak](../verticalpagebreak/) objects.

```python
class VerticalPageBreakCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(int, int, int) | Adds a vertical page break to the collection. |
| [add](#add_1)(int) | Adds a vertical page break to the collection. |
| [add](#add_2)(int, int) | Adds a vertical page break to the collection. |
| [add](#add_3)(str) | Adds a vertical page break to the collection. |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets the VerticalPageBreak element at the specified index. |
| [get](#get_1)(str) | Gets the VerticalPageBreak element with the specified cell name. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](#removeat)(int) | Removes the VPageBreak element at a specified name. |

### add(int, int, int) {#add}

Adds a vertical page break to the collection.

```python
def add(self, startRow : int, endRow : int, column : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| startRow | int | Start row index, zero based. |
| endRow | int | End row index, zero based. |
| column | int | Column index, zero based. |

**Returns:** VerticalPageBreak object index.

### add(int) {#add_1}

Adds a vertical page break to the collection.

```python
def add(self, column : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| column | int | Cell column index, zero based. |

**Returns:** VerticalPageBreak object index.

### add(int, int) {#add_2}

Adds a vertical page break to the collection.

```python
def add(self, row : int, column : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | Cell row index, zero based. |
| column | int | Cell column index, zero based. |

**Returns:** VerticalPageBreak object index.

### add(str) {#add_3}

Adds a vertical page break to the collection.

```python
def add(self, cellName : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| cellName | str | Cell name. |

**Returns:** VerticalPageBreak object index.

### get(int) {#get}

Gets the VerticalPageBreak element at the specified index.

```python
def get(self, index : int) -> VerticalPageBreak
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero based index of the element. |

**Returns:** The element at the specified index.

### get(str) {#get_1}

Gets the VerticalPageBreak element with the specified cell name.

```python
def get(self, cellName : str) -> VerticalPageBreak
```

| Parameter | Type | Description |
| --- | --- | --- |
| cellName | str | Cell name. |

**Returns:** The element with the specified cell name.

### removeAt(int) {#removeat}

Removes the VPageBreak element at a specified name.

```python
def removeAt(self, index : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | Element index, zero based. |

**Returns:** None

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

