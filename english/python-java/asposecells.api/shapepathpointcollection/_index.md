---
title: "ShapePathPointCollection Class"
linktitle: "ShapePathPointCollection"
articleTitle: "ShapePathPointCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.ShapePathPointCollection class. Represents all shape path points."
type: docs
weight: 6490
url: "/python-java/asposecells.api/shapepathpointcollection/"
keywords: "ShapePathPointCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## ShapePathPointCollection class

Represents all shape path points.

```python
class ShapePathPointCollection : CollectionBase
```

## Constructors

| Name | Description |
| --- | --- |
| [ShapePathPointCollection](#constructor)() | Initializes a new instance of the ShapePathPointCollection class. |

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(int, int) | :deprecated: Use the MoveTo,LineTo,CubicBezierTo and ArcTo methods in ShapePath instead. |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets shape path point by index. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](../../asposecells.api/collectionbase/#removeat)(int) | Removes the item at the specified index. |

### ShapePathPointCollection() {#constructor}

Initializes a new instance of the ShapePathPointCollection class.

### add(int, int) {#add}

:deprecated: Use the MoveTo,LineTo,CubicBezierTo and ArcTo methods in ShapePath instead.

```python
def add(self, x : int, y : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| x | int |  |
| y | int |  |

**Returns:** int

### get(int) {#get}

Gets shape path point by index.

```python
def get(self, index : int) -> ShapePathPoint
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The index |

**Returns:** Returns ShapePathPoint object

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

