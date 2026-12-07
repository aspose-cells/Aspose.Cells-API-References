---
title: "ChartCollection Class"
linktitle: "ChartCollection"
articleTitle: "ChartCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.ChartCollection class. Encapsulates a collection of Chart objects."
type: docs
weight: 800
url: "/python-java/asposecells.api/chartcollection/"
keywords: "ChartCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## ChartCollection class

Encapsulates a collection of [Chart](../chart/) objects.

```python
class ChartCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(int, int, int, int, int) | Adds a chart to the collection. |
| [add](#add_1)(int, str, int, int, int, int) | :deprecated: Use ChartCollection.Add(ChartType, string, bool ,int , int, int, int ) instead. |
| [add](#add_2)(list[int], str, bool, int, int, int, int) | Adds a chart with preset template. |
| [add](#add_3)(int, str, bool, int, int, int, int) | Adds a chart to the collection. |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [addFloatingChart](#addfloatingchart)(int, int, int, int, int) | Adds a chart to the collection. |
| [clear](#clear)() | Clear all charts. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets the Chart element at the specified index. |
| [get](#get_1)(str) | Gets the chart by the name. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [remove](#remove)(Chart) | Remove the specific chart. |
| [removeAt](#removeat)(int) | Remove a chart at the specific index. |

### add(int, int, int, int, int) {#add}

Adds a chart to the collection.

```python
def add(self, type : int, topRow : int, leftColumn : int, bottomRow : int, rightColumn : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int | ChartType. Chart type |
| topRow | int | Upper left row index. |
| leftColumn | int | Upper left column index. |
| bottomRow | int | Lower right row index |
| rightColumn | int | Lower right column index |

**Returns:** Chart object index.

### add(int, str, int, int, int, int) {#add_1}

:deprecated: Use ChartCollection.Add(ChartType, string, bool ,int , int, int, int ) instead.

```python
def add(self, type : int, dataRange : str, topRow : int, leftColumn : int, rightRow : int, bottomColumn : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int |  |
| dataRange | str |  |
| topRow | int |  |
| leftColumn | int |  |
| rightRow | int |  |
| bottomColumn | int |  |

**Returns:** int

### add(list[int], str, bool, int, int, int, int) {#add_2}

Adds a chart with preset template.

```python
def add(self, data : list[int], dataRange : str, isVertical : bool, topRow : int, leftColumn : int, rightRow : int, bottomColumn : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| data | list[int] | The data of chart template file(.crtx). |
| dataRange | str | Specifies the data range of the chart |
| isVertical | bool | Specifies whether to plot the series from a range of cell values by row or by column. |
| topRow | int | Upper left row index. |
| leftColumn | int | Upper left column index. |
| rightRow | int | Lower right row index |
| bottomColumn | int | Lower right column index |

**Returns:** Chart object index.

### add(int, str, bool, int, int, int, int) {#add_3}

Adds a chart to the collection.

```python
def add(self, type : int, dataRange : str, isVertical : bool, topRow : int, leftColumn : int, rightRow : int, bottomColumn : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int | ChartType. Chart type |
| dataRange | str | Specifies the data range of the chart |
| isVertical | bool | Specifies whether to plot the series from a range of cell values by row or by column. |
| topRow | int | Upper left row index. |
| leftColumn | int | Upper left column index. |
| rightRow | int | Lower right row index |
| bottomColumn | int | Lower right column index |

**Returns:** Chart object index.

### addFloatingChart(int, int, int, int, int) {#addfloatingchart}

Adds a chart to the collection.

```python
def addFloatingChart(self, type : int, left : int, top : int, width : int, height : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int | ChartType. Chart type |
| left | int | The x offset to corner |
| top | int | The y offset to corner |
| width | int | The chart width |
| height | int | The chart height |

**Returns:** Chart object index.

### clear() {#clear}

Clear all charts.

```python
def clear(self) -> None
```

**Returns:** None

### get(int) {#get}

Gets the Chart element at the specified index.

```python
def get(self, index : int) -> Chart
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero based index of the element. |

**Returns:** The element at the specified index.

### get(str) {#get_1}

Gets the chart by the name.

```python
def get(self, name : str) -> Chart
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | The chart name. |

**Returns:** The chart.

### remove(Chart) {#remove}

Remove the specific chart.

```python
def remove(self, chart : Chart) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| chart | Chart |  |

**Returns:** None

### removeAt(int) {#removeat}

Remove a chart at the specific index.

```python
def removeAt(self, index : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The chart index. |

**Returns:** None

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

