---
title: "TrendlineCollection Class"
linktitle: "TrendlineCollection"
articleTitle: "TrendlineCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.TrendlineCollection class. Represents a collection of all the Trendline objects for the specified data series."
type: docs
weight: 7770
url: "/python-java/asposecells.api/trendlinecollection/"
keywords: "TrendlineCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## TrendlineCollection class

Represents a collection of all the [Trendline](../trendline/) objects for the specified data series.

```python
class TrendlineCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(int) | Adds a Trendline object to this collection with the specified type. |
| [add](#add_1)(int, str) | Adds a Trendline object to this collection with specified type and name. |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets a Trendline object by its index. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](../../asposecells.api/collectionbase/#removeat)(int) | Removes the item at the specified index. |

### add(int) {#add}

Adds a Trendline object to this collection with the specified type.

```python
def add(self, type : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int | TrendlineType. Trendline type. |

**Returns:** Trendline object index.

### add(int, str) {#add_1}

Adds a Trendline object to this collection with specified type and name.

```python
def add(self, type : int, name : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int | TrendlineType. Trendline type. |
| name | str | Trendline name. |

**Returns:** Trendline object index.

### get(int) {#get}

Gets a Trendline object by its index.

```python
def get(self, index : int) -> Trendline
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

**Returns:** [Trendline](../../../asposecells.api/trendline/)

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

