---
title: "HorizontalPageBreakCollection Class"
linktitle: "HorizontalPageBreakCollection"
articleTitle: "HorizontalPageBreakCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.HorizontalPageBreakCollection class. Encapsulates a collection of HorizontalPageBreak objects."
type: docs
weight: 3070
url: "/python-java/asposecells.api/horizontalpagebreakcollection/"
keywords: "HorizontalPageBreakCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## HorizontalPageBreakCollection class

Encapsulates a collection of [HorizontalPageBreak](../horizontalpagebreak/) objects.

```python
class HorizontalPageBreakCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(int, int, int) | Adds a horizontal page break to the collection. |
| [add](#add_1)(int) | Adds a horizontal page break to the collection. |
| [add](#add_2)(int, int) | Adds a horizontal page break to the collection. |
| [add](#add_3)(str) | Adds a horizontal page break to the collection. |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets the HorizontalPageBreak element at the specified index. |
| [get](#get_1)(str) | Gets the HorizontalPageBreak element with the specified cell name. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](#removeat)(int) | Removes the HPageBreak element at a specified name. |

### add(int, int, int) {#add}

Adds a horizontal page break to the collection.

```python
def add(self, row : int, startColumn : int, endColumn : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | Row index, zero based. |
| startColumn | int | Start column index, zero based. |
| endColumn | int | End column index, zero based. |

**Returns:** HorizontalPageBreak object index.

### add(int) {#add_1}

Adds a horizontal page break to the collection.

```python
def add(self, row : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | Cell row index, zero based. |

**Returns:** HorizontalPageBreak object index.

### add(int, int) {#add_2}

Adds a horizontal page break to the collection.

```python
def add(self, row : int, column : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | Cell row index, zero based. |
| column | int | Cell column index, zero based. |

**Returns:** HorizontalPageBreak object index.

### add(str) {#add_3}

Adds a horizontal page break to the collection.

```python
def add(self, cellName : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| cellName | str | Cell name. |

**Returns:** HorizontalPageBreak object index.

### get(int) {#get}

Gets the HorizontalPageBreak element at the specified index.

```python
def get(self, index : int) -> HorizontalPageBreak
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero based index of the element. |

**Returns:** The element at the specified index.

### get(str) {#get_1}

Gets the HorizontalPageBreak element with the specified cell name.

```python
def get(self, cellName : str) -> HorizontalPageBreak
```

| Parameter | Type | Description |
| --- | --- | --- |
| cellName | str | Cell name. |

**Returns:** The element with the specified cell name.

### removeAt(int) {#removeat}

Removes the HPageBreak element at a specified name.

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

