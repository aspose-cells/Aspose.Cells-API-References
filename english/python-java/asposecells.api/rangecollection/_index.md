---
title: "RangeCollection Class"
linktitle: "RangeCollection"
articleTitle: "RangeCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.RangeCollection class. Encapsulates a collection of Range objects."
type: docs
weight: 5830
url: "/python-java/asposecells.api/rangecollection/"
keywords: "RangeCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## RangeCollection class

Encapsulates a collection of [Range](../range/) objects.

```python
class RangeCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(Range) | :deprecated: Use RangeCollection.AddRange(Range) method instead. |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [addRange](#addrange)(Range) | Adds a Range item to the collection. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets the Range element at the specified index. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](../../asposecells.api/collectionbase/#removeat)(int) | Removes the item at the specified index. |

### add(Range) {#add}

:deprecated: Use RangeCollection.AddRange(Range) method instead.

```python
def add(self, range : Range) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| range | Range |  |

**Returns:** int

### addRange(Range) {#addrange}

Adds a Range item to the collection.

```python
def addRange(self, range : Range) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| range | Range | the range to be added |

**Returns:** index of the added range in this collection

### get(int) {#get}

Gets the Range element at the specified index.

```python
def get(self, index : int) -> Range
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero based index of the element. |

**Returns:** The element at the specified index.

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

