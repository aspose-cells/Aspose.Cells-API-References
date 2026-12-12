---
title: "GradientStopCollection Class"
linktitle: "GradientStopCollection"
articleTitle: "GradientStopCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.GradientStopCollection class. Represents the gradient stop collection."
type: docs
weight: 2960
url: "/python-java/asposecells.api/gradientstopcollection/"
keywords: "GradientStopCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## GradientStopCollection class

Represents the gradient stop collection.

```python
class GradientStopCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(float, CellsColor, int) | Add a gradient stop. |
| [add](#add_1)(float, Color, int) | Add a gradient stop. |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets the gradient stop by the index. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](../../asposecells.api/collectionbase/#removeat)(int) | Removes the item at the specified index. |

### add(float, CellsColor, int) {#add}

Add a gradient stop.

```python
def add(self, position : float, color : CellsColor, alpha : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| position | float | The position of the stop,in unit of percentage. |
| color | CellsColor | The color of the stop. |
| alpha | int | The alpha of the color. |

**Returns:** None

### add(float, Color, int) {#add_1}

Add a gradient stop.

```python
def add(self, position : float, color : Color, alpha : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| position | float | The position of the stop,in unit of percentage. |
| color | Color | The color of the stop. |
| alpha | int | The alpha of the color. |

**Returns:** None

### get(int) {#get}

Gets the gradient stop by the index.

```python
def get(self, index : int) -> GradientStop
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The index. |

**Returns:** The gradient stop.

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

