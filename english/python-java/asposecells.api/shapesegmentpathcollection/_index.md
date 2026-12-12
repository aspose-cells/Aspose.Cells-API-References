---
title: "ShapeSegmentPathCollection Class"
linktitle: "ShapeSegmentPathCollection"
articleTitle: "ShapeSegmentPathCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.ShapeSegmentPathCollection class. Represents a creation path consisting of a series of moves, lines and curves that when combined will form a..."
type: docs
weight: 6540
url: "/python-java/asposecells.api/shapesegmentpathcollection/"
keywords: "ShapeSegmentPathCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## ShapeSegmentPathCollection class

Represents a creation path consisting of a series of moves, lines and curves that when combined will form a geometric shape.

```python
class ShapeSegmentPathCollection : CollectionBase
```

## Constructors

| Name | Description |
| --- | --- |
| [ShapeSegmentPathCollection](#constructor)() | Initializes a new instance of the ShapeSegmentPathCollection class. |

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(int) | Add a segment path in creation path. |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets ShapeSegmentPath object. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](../../asposecells.api/collectionbase/#removeat)(int) | Removes the item at the specified index. |

### ShapeSegmentPathCollection() {#constructor}

Initializes a new instance of the ShapeSegmentPathCollection class.

### add(int) {#add}

Add a segment path in creation path.

```python
def add(self, type : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int | ShapePathType. The path type. |

**Returns:** Returns the position of ShapeSegmentPath object in the list.

### get(int) {#get}

Gets ShapeSegmentPath object.

```python
def get(self, index : int) -> ShapeSegmentPath
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The index. |

**Returns:** Returns a ShapeSegmentPath object.

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

