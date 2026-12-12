---
title: "SparklineCollection Class"
linktitle: "SparklineCollection"
articleTitle: "SparklineCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.SparklineCollection class. Encapsulates a collection of Sparkline objects."
type: docs
weight: 6880
url: "/python-java/asposecells.api/sparklinecollection/"
keywords: "SparklineCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## SparklineCollection class

Encapsulates a collection of [Sparkline](../sparkline/) objects.

```python
class SparklineCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(str, int, int) | Add a sparkline. |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets the Sparkline element at the specified index. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [remove](#remove)(Any) | :deprecated: Use SparklineCollection.RemoveSparkline(Sparkline) method instead. |
| [removeAt](../../asposecells.api/collectionbase/#removeat)(int) | Removes the item at the specified index. |
| [removeSparkline](#removesparkline)(Sparkline) | Removes the sparkline |

### add(str, int, int) {#add}

Add a sparkline.

```python
def add(self, dataRange : str, row : int, column : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| dataRange | str | Specifies the new data range of the sparkline. |
| row | int | The row index of the location. |
| column | int | The column index of the location. |

**Returns:** int

### get(int) {#get}

Gets the Sparkline element at the specified index.

```python
def get(self, index : int) -> Sparkline
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero based index of the element. |

**Returns:** The element at the specified index.

### remove(Any) {#remove}

:deprecated: Use SparklineCollection.RemoveSparkline(Sparkline) method instead.

```python
def remove(self, o : Any) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| o | Any |  |

**Returns:** None

### removeSparkline(Sparkline) {#removesparkline}

Removes the sparkline

```python
def removeSparkline(self, o : Sparkline) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| o | Sparkline |  |

**Returns:** None

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

