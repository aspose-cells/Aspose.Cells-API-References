---
title: "ProtectedRangeCollection Class"
linktitle: "ProtectedRangeCollection"
articleTitle: "ProtectedRangeCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.ProtectedRangeCollection class. Encapsulates a collection of ProtectedRange objects."
type: docs
weight: 5730
url: "/python-java/asposecells.api/protectedrangecollection/"
keywords: "ProtectedRangeCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## ProtectedRangeCollection class

Encapsulates a collection of [ProtectedRange](../protectedrange/) objects.

```python
class ProtectedRangeCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(str, int, int, int, int) | Adds a ProtectedRange item to the collection. |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets the ProtectedRange element at the specified index. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](../../asposecells.api/collectionbase/#removeat)(int) | Removes the item at the specified index. |

### add(str, int, int, int, int) {#add}

Adds a ProtectedRange item to the collection.

```python
def add(self, name : str, startRow : int, startColumn : int, endRow : int, endColumn : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | Range title. This is used as a descriptor, not as a named range definition. |
| startRow | int | Start row index of the range. |
| startColumn | int | Start column index of the range. |
| endRow | int | End row index of the range. |
| endColumn | int | End column index of the range. |

**Returns:** object index.

### get(int) {#get}

Gets the ProtectedRange element at the specified index.

```python
def get(self, index : int) -> ProtectedRange
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero based index of the element. |

**Returns:** The element at the specified index.

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

