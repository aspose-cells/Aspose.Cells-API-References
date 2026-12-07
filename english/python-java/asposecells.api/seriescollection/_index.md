---
title: "SeriesCollection Class"
linktitle: "SeriesCollection"
articleTitle: "SeriesCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.SeriesCollection class. Encapsulates a collection of Series objects."
type: docs
weight: 6330
url: "/python-java/asposecells.api/seriescollection/"
keywords: "SeriesCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## SeriesCollection class

Encapsulates a collection of [Series](../series/) objects.

```python
class SeriesCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(str, bool) | Adds the Series collection to a chart. |
| [add](#add_1)(str, bool, bool) | Adds the Series collection to a chart. |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [addR1C1](#addr1c1)(str, bool) | Adds the Series collection to a chart. |
| [changeColors](#changecolors)(int) | Set Monochromatic Palette for chart series. |
| [changeSeriesOrder](#changeseriesorder)(int, int) | :deprecated: Use SeriesCollection.SwapSeries property, instead. |
| [clear](#clear)() | Clears the collection |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets the Series element at the specified index. |
| [getCategoryData](#getcategorydata)() | Gets the range of category Axis values. It can be a range of cells (such as "d1:e10") or a sequence of values (such as "{2,6,8,10}"). |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [getSecondCategoryData](#getsecondcategorydata)() | Gets the range of second category Axis values. It can be a range of cells (such as, "d1:e10"), or a sequence of values (such as,"{2,6,8,10}"). Only effects when some series were plotted on the second axis. |
| [getSeriesByOrder](#getseriesbyorder)(int) | Gets the Series element by order. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [isColorVaried](#iscolorvaried)() | Represents if the color of points is varied. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](#removeat)(int) | Remove at a series at the specific index. |
| [setCategoryData](#setcategorydata)(str) | Sets the range of category Axis values. It can be a range of cells (such as "d1:e10") or a sequence of values (such as "{2,6,8,10}"). |
| [setColorVaried](#setcolorvaried)(bool) | Represents if the color of points is varied. |
| [setSecondCategoryData](#setsecondcategorydata)(str) | Sets the range of second category Axis values. It can be a range of cells (such as, "d1:e10"), or a sequence of values (such as,"{2,6,8,10}"). Only effects when some series were plotted on the second axis. |
| [setSeriesNames](#setseriesnames)(int, str, bool) | Sets the names of all the series in the chart. |
| [swapSeries](#swapseries)(int, int) | Directly changes the orders of the two series. |

### add(str, bool) {#add}

Adds the Series collection to a chart.

```python
def add(self, dataArea : str, isVertical : bool) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| dataArea | str | Specifies values from which to plot the data series |
| isVertical | bool |  |

**Returns:** Return the first index of the added ASeries in the NSeries.

### add(str, bool, bool) {#add_1}

Adds the Series collection to a chart.

```python
def add(self, area : str, isVertical : bool, checkLabels : bool) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| area | str | Specifies values from which to plot the data series |
| isVertical | bool | Specifies whether to plot the series from a range of cell values by row or by column. |
| checkLabels | bool | Indicates whether the range contains series's name |

**Returns:** Return the first index of the added ASeries in the NSeries.

### addR1C1(str, bool) {#addr1c1}

Adds the Series collection to a chart.

```python
def addR1C1(self, area : str, isVertical : bool) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| area | str | Specifies values from which to plot the data series |
| isVertical | bool | Specifies whether to plot the series from a range of cell values by row or by column. |

**Returns:** Return the first index of the added ASeries in the NSeries.

### changeColors(int) {#changecolors}

Set Monochromatic Palette for chart series.

```python
def changeColors(self, type : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int | ChartColorPaletteType. The Monochromatic Type. |

**Returns:** None

### changeSeriesOrder(int, int) {#changeseriesorder}

:deprecated: Use SeriesCollection.SwapSeries property, instead.

```python
def changeSeriesOrder(self, sourceIndex : int, destIndex : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| sourceIndex | int |  |
| destIndex | int |  |

**Returns:** None

### clear() {#clear}

Clears the collection

```python
def clear(self) -> None
```

**Returns:** None

### get(int) {#get}

Gets the Series element at the specified index.

```python
def get(self, index : int) -> Series
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero based index of the element. |

**Returns:** The element at the specified index.

### getCategoryData() {#getcategorydata}

Gets the range of category Axis values. It can be a range of cells (such as "d1:e10") or a sequence of values (such as "{2,6,8,10}").

```python
def getCategoryData(self) -> str
```

**Returns:** str

### getSecondCategoryData() {#getsecondcategorydata}

Gets the range of second category Axis values. It can be a range of cells (such as, "d1:e10"), or a sequence of values (such as,"{2,6,8,10}"). Only effects when some series were plotted on the second axis.

```python
def getSecondCategoryData(self) -> str
```

**Returns:** str

### getSeriesByOrder(int) {#getseriesbyorder}

Gets the Series element by order.

```python
def getSeriesByOrder(self, order : int) -> Series
```

| Parameter | Type | Description |
| --- | --- | --- |
| order | int | The order of series |

**Returns:** The element series

### isColorVaried() {#iscolorvaried}

Represents if the color of points is varied.

```python
def isColorVaried(self) -> bool
```

**Returns:** bool

### removeAt(int) {#removeat}

Remove at a series at the specific index.

```python
def removeAt(self, index : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The index. |

**Returns:** None

### setCategoryData(str) {#setcategorydata}

Sets the range of category Axis values. It can be a range of cells (such as "d1:e10") or a sequence of values (such as "{2,6,8,10}").

```python
def setCategoryData(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setColorVaried(bool) {#setcolorvaried}

Represents if the color of points is varied.

```python
def setColorVaried(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setSecondCategoryData(str) {#setsecondcategorydata}

Sets the range of second category Axis values. It can be a range of cells (such as, "d1:e10"), or a sequence of values (such as,"{2,6,8,10}"). Only effects when some series were plotted on the second axis.

```python
def setSecondCategoryData(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setSeriesNames(int, str, bool) {#setseriesnames}

Sets the names of all the series in the chart.

```python
def setSeriesNames(self, startIndex : int, area : str, isVertical : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| startIndex | int | The index of the first series which you want to set the name. |
| area | str | Specifies the area for the series name. |
| isVertical | bool | >Specifies whether to plot the series from a range of cell values by row or by column. |

**Returns:** None

### swapSeries(int, int) {#swapseries}

Directly changes the orders of the two series.

```python
def swapSeries(self, sourceIndex : int, destIndex : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| sourceIndex | int | The current index |
| destIndex | int | The dest index |

**Returns:** None

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

