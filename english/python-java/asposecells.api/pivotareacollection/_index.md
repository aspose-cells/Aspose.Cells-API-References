---
title: "PivotAreaCollection Class"
linktitle: "PivotAreaCollection"
articleTitle: "PivotAreaCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.PivotAreaCollection class. Represents a list of pivot area."
type: docs
weight: 4930
url: "/python-java/asposecells.api/pivotareacollection/"
keywords: "PivotAreaCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## PivotAreaCollection class

Represents a list of pivot area.

```python
class PivotAreaCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(PivotArea) | :deprecated: Use PivotAreaCollection.AddPivotArea(PivotArea) method instead. |
| [add](#add_1)(CellArea) | Adds an area based on pivot table view. |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [addPivotArea](#addpivotarea)(PivotArea) | Adds pivot area into this collection. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets a PivotArea object; |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](#removeat)(int) | Remove one pivot conditional formatted area setting. |

### add(PivotArea) {#add}

:deprecated: Use PivotAreaCollection.AddPivotArea(PivotArea) method instead.

```python
def add(self, pivotArea : PivotArea) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| pivotArea | PivotArea |  |

**Returns:** int

### add(CellArea) {#add_1}

Adds an area based on pivot table view.

```python
def add(self, cellArea : CellArea) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| cellArea | CellArea | The area based on pivot table view. |

**Returns:** None

### addPivotArea(PivotArea) {#addpivotarea}

Adds pivot area into this collection.

```python
def addPivotArea(self, pivotArea : PivotArea) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| pivotArea | PivotArea |  |

**Returns:** index of the added pivot area in this collection

### get(int) {#get}

Gets a PivotArea object;

```python
def get(self, index : int) -> PivotArea
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

**Returns:** [PivotArea](../../../asposecells.api/pivotarea/)

### removeAt(int) {#removeat}

Remove one pivot conditional formatted area setting.

```python
def removeAt(self, index : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The index |

**Returns:** None

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

