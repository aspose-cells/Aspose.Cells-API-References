---
title: "SparklineGroupCollection Class"
linktitle: "SparklineGroupCollection"
articleTitle: "SparklineGroupCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.SparklineGroupCollection class. Encapsulates a collection of SparklineGroup objects."
type: docs
weight: 6900
url: "/python-java/asposecells.api/sparklinegroupcollection/"
keywords: "SparklineGroupCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## SparklineGroupCollection class

Encapsulates a collection of [SparklineGroup](../sparklinegroup/) objects.

```python
class SparklineGroupCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(int) | Adds an SparklineGroup with a Sparkline to the collection. |
| [add](#add_1)(int, str, bool, CellArea) | Adds an SparklineGroup with some Sparkline to the collection. |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [clearSparklineGroups](#clearsparklinegroups)(CellArea) | Clears the sparkline groups that overlap an area of cells. |
| [clearSparklines](#clearsparklines)(CellArea) | Clears the sparklines that are inside an area of cells. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets the SparklineGroup element at the specified index. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](../../asposecells.api/collectionbase/#removeat)(int) | Removes the item at the specified index. |

### add(int) {#add}

Adds an SparklineGroup with a Sparkline to the collection.

```python
def add(self, type : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int | SparklineType. Specifies the type of the Sparkline group. |

**Returns:** SparklineGroup object index.

### add(int, str, bool, CellArea) {#add_1}

Adds an SparklineGroup with some Sparkline to the collection.

```python
def add(self, type : int, dataRange : str, isVertical : bool, locationRange : CellArea) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int | SparklineType. Specifies the type of the Sparkline group. |
| dataRange | str | Specifies the data range of the sparkline group. |
| isVertical | bool | Specifies whether to plot the sparklines from the data range by row or by column. |
| locationRange | CellArea | Specifies where the sparklines to be placed. |

**Returns:** SparklineGroup object index.

### clearSparklineGroups(CellArea) {#clearsparklinegroups}

Clears the sparkline groups that overlap an area of cells.

```python
def clearSparklineGroups(self, cellArea : CellArea) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| cellArea | CellArea | Specifies the area of cells |

**Returns:** None

### clearSparklines(CellArea) {#clearsparklines}

Clears the sparklines that are inside an area of cells.

```python
def clearSparklines(self, cellArea : CellArea) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| cellArea | CellArea | Specifies the area of cells |

**Returns:** None

### get(int) {#get}

Gets the SparklineGroup element at the specified index.

```python
def get(self, index : int) -> SparklineGroup
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero based index of the element. |

**Returns:** The element at the specified index.

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

