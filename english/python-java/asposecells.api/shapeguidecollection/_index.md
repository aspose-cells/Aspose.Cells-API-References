---
title: "ShapeGuideCollection Class"
linktitle: "ShapeGuideCollection"
articleTitle: "ShapeGuideCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.ShapeGuideCollection class. Encapsulates a collection of shape guide"
type: docs
weight: 6440
url: "/python-java/asposecells.api/shapeguidecollection/"
keywords: "ShapeGuideCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## ShapeGuideCollection class

Encapsulates a collection of shape guide

```python
class ShapeGuideCollection : CollectionBase
```

## Constructors

| Name | Description |
| --- | --- |
| [ShapeGuideCollection](#constructor)() | Initializes a new instance of the ShapeGuideCollection class. |

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(str, float) | Adds a shape guide.(Important: This feature is currently only available for Excel07 and above) |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets a shape guide by index |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](../../asposecells.api/collectionbase/#removeat)(int) | Removes the item at the specified index. |

### ShapeGuideCollection() {#constructor}

Initializes a new instance of the ShapeGuideCollection class.

### add(str, float) {#add}

Adds a shape guide.(Important: This feature is currently only available for Excel07 and above)

```python
def add(self, name : str, val : float) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | the name of adjust. It's as "adj(Used when there is only one adjustment value)", "adj1", "adj2", "adj3" and so on. |
| val | float | the value of adjust |

**Returns:** int

### get(int) {#get}

Gets a shape guide by index

```python
def get(self, index : int) -> ShapeGuide
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

**Returns:** [ShapeGuide](../../../asposecells.api/shapeguide/)

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

