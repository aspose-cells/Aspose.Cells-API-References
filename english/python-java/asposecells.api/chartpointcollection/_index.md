---
title: "ChartPointCollection Class"
linktitle: "ChartPointCollection"
articleTitle: "ChartPointCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.ChartPointCollection class. Represents a collection that contains all the points in one series."
type: docs
weight: 890
url: "/python-java/asposecells.api/chartpointcollection/"
keywords: "ChartPointCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## ChartPointCollection class

Represents a collection that contains all the points in one series.

```python
class ChartPointCollection
```

## Methods

| Name | Description |
| --- | --- |
| [clear](#clear)() | Remove all setting of the chart points. |
| [get](#get)(int) | Gets the ChartPoint element at the specified index in the series. |
| [getCount](#getcount)() | Gets the count of the chart point. |
| [iterator](#iterator)() | Returns an enumerator for the entire ChartPointCollection. |
| [removeAt](#removeat)(int) | Removes point at the index of the series. |

### clear() {#clear}

Remove all setting of the chart points.

```python
def clear(self) -> None
```

**Returns:** None

### get(int) {#get}

Gets the ChartPoint element at the specified index in the series.

```python
def get(self, index : int) -> ChartPoint
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The index of chart point in the series. |

**Returns:** The ChartPoint object.

### getCount() {#getcount}

Gets the count of the chart point.

```python
def getCount(self) -> int
```

**Returns:** int

### iterator() {#iterator}

Returns an enumerator for the entire ChartPointCollection.

```python
def iterator(self) -> Iterator
```

**Returns:** [Iterator](https://docs.oracle.com/javase/8/docs/api/java/util/Iterator.html)

### removeAt(int) {#removeat}

Removes point at the index of the series.

```python
def removeAt(self, index : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The index of the point. |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

