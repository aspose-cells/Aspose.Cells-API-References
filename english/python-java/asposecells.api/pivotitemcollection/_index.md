---
title: "PivotItemCollection Class"
linktitle: "PivotItemCollection"
articleTitle: "PivotItemCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.PivotItemCollection class. Represents all the PivotItem objects in the PivotField."
type: docs
weight: 5240
url: "/python-java/asposecells.api/pivotitemcollection/"
keywords: "PivotItemCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## PivotItemCollection class

Represents all the [PivotItem](../pivotitem/) objects in the [PivotField](../pivotfield/).

```python
class PivotItemCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [changeitemsOrder](#changeitemsorder)(int, int) | :deprecated: Use PivotItemCollection.SwapItem() method instead. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets the PivotItem Object at the specific index. |
| [get](#get_1)(str) | Gets the PivotItem by the specific name. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [hideAllDetail](#hidealldetail)(bool) | :deprecated: Use PivotField.HideAllDetails() and ShowAllDetails() method instead. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](../../asposecells.api/collectionbase/#removeat)(int) | Removes the item at the specified index. |
| [swapItem](#swapitem)(int, int) | Directly swap two items. |

### changeitemsOrder(int, int) {#changeitemsorder}

:deprecated: Use PivotItemCollection.SwapItem() method instead.

```python
def changeitemsOrder(self, sourceIndex : int, destIndex : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| sourceIndex | int |  |
| destIndex | int |  |

**Returns:** None

### get(int) {#get}

Gets the PivotItem Object at the specific index.

```python
def get(self, index : int) -> PivotItem
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

**Returns:** [PivotItem](../../../asposecells.api/pivotitem/)

### get(str) {#get_1}

Gets the PivotItem by the specific name.

```python
def get(self, itemValue : str) -> PivotItem
```

| Parameter | Type | Description |
| --- | --- | --- |
| itemValue | str |  |

**Returns:** [PivotItem](../../../asposecells.api/pivotitem/)

### hideAllDetail(bool) {#hidealldetail}

:deprecated: Use PivotField.HideAllDetails() and ShowAllDetails() method instead.

```python
def hideAllDetail(self, isHiddenDetail : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| isHiddenDetail | bool |  |

**Returns:** None

### swapItem(int, int) {#swapitem}

Directly swap two items.

```python
def swapItem(self, index1 : int, index2 : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| index1 | int |  |
| index2 | int |  |

**Returns:** None

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

