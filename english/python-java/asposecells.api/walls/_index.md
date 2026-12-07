---
title: "Walls Class"
linktitle: "Walls"
articleTitle: "Walls"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.Walls class. Encapsulates the object that represents the walls of a 3-D chart."
type: docs
weight: 8040
url: "/python-java/asposecells.api/walls/"
keywords: "Walls, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## Walls class

Encapsulates the object that represents the walls of a 3-D chart.

```python
class Walls : Floor
```

## Methods

| Name | Description |
| --- | --- |
| [getBackgroundColor](../../asposecells.api/area/#getbackgroundcolor)() | Gets the background Color of the Area. |
| [getBorder](../../asposecells.api/floor/#getborder)() | Gets the border Line. |
| [getCenterX](#getcenterx)() | Gets the x coordinate of the left-bottom corner of Wall center in units of 1/4000 of chart's width after calls Chart.Calculate() method. |
| [getCenterXPx](#getcenterxpx)() | Gets the x coordinate of the bottom-left corner of Wall center in units of pixels after calling the Chart.Calculate() method. |
| [getCenterY](#getcentery)() | Gets the y coordinate of the left-bottom corner of the Wall center in units of 1/4000 of chart's height after calling the Chart.Calculate() method. |
| [getCenterYPx](#getcenterypx)() | Gets the y coordinate of the left-bottom corner of Wall center in units of pixels after calls Chart.Calculate() method. |
| [getCubePointCount](#getcubepointcount)() | Gets the number of cube points after calls Chart.Calculate() method. |
| [getCubePointXPx](#getcubepointxpx)(int) | Gets x-coordinate of the apex point of walls cube after calling the Chart.Calculate() method. The number of apex points of walls cube is eight |
| [getCubePointYPx](#getcubepointypx)(int) | Gets y-coordinate of the apex point of walls cube after calls Chart.Calculate() method. The number of apex points of walls cube is eight. |
| [getDepth](#getdepth)() | Gets the depth front to back in units of 1/4000 of chart's width after calling the Chart.Calculate() method. |
| [getDepthPx](#getdepthpx)() | Gets the depth front to back in units of pixels after calls Chart.Calculate() method. |
| [getFillFormat](../../asposecells.api/area/#getfillformat)() | Represents a Area.getFillFormat() object that contains fill formatting properties for the specified chart or shape. |
| [getForegroundColor](../../asposecells.api/area/#getforegroundcolor)() | Gets the foreground Color. |
| [getFormatting](../../asposecells.api/area/#getformatting)() | Represents the formatting of the area. See FormattingType |
| [getHeight](#getheight)() | Gets the height of top to bottom in units of 1/4000 of chart's height after calls Chart.Calculate() method. |
| [getHeightPx](#getheightpx)() | Gets the height from top to bottom in units of pixels after calling the Chart.Calculate() method. |
| [getInvertIfNegative](../../asposecells.api/area/#getinvertifnegative)() | If the property is true and the value of chart point is a negative number, the foreground color and background color will be exchanged. |
| [getTransparency](../../asposecells.api/area/#gettransparency)() | Returns or sets the degree of transparency of the area as a value from 0.0 (opaque) through 1.0 (clear). |
| [getWidth](#getwidth)() | Gets the width of left to right in units of 1/4000 of chart's width after calls Chart.Calculate() method. |
| [getWidthPx](#getwidthpx)() | Gets the width of left to right in units of pixels after calling the Chart.Calculate() method. |
| [setBackgroundColor](../../asposecells.api/area/#setbackgroundcolor)(Color) | Sets the background Color of the Area. |
| [setBorder](../../asposecells.api/floor/#setborder)(Line) | Sets the border Line. |
| [setForegroundColor](../../asposecells.api/area/#setforegroundcolor)(Color) | Sets the foreground Color. |
| [setFormatting](../../asposecells.api/area/#setformatting)(int) | Represents the formatting of the area. See FormattingType |
| [setInvertIfNegative](../../asposecells.api/area/#setinvertifnegative)(bool) | If the property is true and the value of chart point is a negative number, the foreground color and background color will be exchanged. |
| [setTransparency](../../asposecells.api/area/#settransparency)(float) | Returns or sets the degree of transparency of the area as a value from 0.0 (opaque) through 1.0 (clear). |

### getCenterX() {#getcenterx}

Gets the x coordinate of the left-bottom corner of Wall center in units of 1/4000 of chart's width after calls Chart.Calculate() method.

```python
def getCenterX(self) -> int
```

**Returns:** int

### getCenterXPx() {#getcenterxpx}

Gets the x coordinate of the bottom-left corner of Wall center in units of pixels after calling the Chart.Calculate() method.

```python
def getCenterXPx(self) -> int
```

**Returns:** int

### getCenterY() {#getcentery}

Gets the y coordinate of the left-bottom corner of the Wall center in units of 1/4000 of chart's height after calling the Chart.Calculate() method.

```python
def getCenterY(self) -> int
```

**Returns:** int

### getCenterYPx() {#getcenterypx}

Gets the y coordinate of the left-bottom corner of Wall center in units of pixels after calls Chart.Calculate() method.

```python
def getCenterYPx(self) -> int
```

**Returns:** int

### getCubePointCount() {#getcubepointcount}

Gets the number of cube points after calls Chart.Calculate() method.

```python
def getCubePointCount(self) -> int
```

**Returns:** int

### getCubePointXPx(int) {#getcubepointxpx}

Gets x-coordinate of the apex point of walls cube after calling the Chart.Calculate() method. The number of apex points of walls cube is eight

```python
def getCubePointXPx(self, index : int) -> float
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

**Returns:** float

### getCubePointYPx(int) {#getcubepointypx}

Gets y-coordinate of the apex point of walls cube after calls Chart.Calculate() method. The number of apex points of walls cube is eight.

```python
def getCubePointYPx(self, index : int) -> float
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

**Returns:** float

### getDepth() {#getdepth}

Gets the depth front to back in units of 1/4000 of chart's width after calling the Chart.Calculate() method.

```python
def getDepth(self) -> int
```

**Returns:** int

### getDepthPx() {#getdepthpx}

Gets the depth front to back in units of pixels after calls Chart.Calculate() method.

```python
def getDepthPx(self) -> int
```

**Returns:** int

### getHeight() {#getheight}

Gets the height of top to bottom in units of 1/4000 of chart's height after calls Chart.Calculate() method.

```python
def getHeight(self) -> int
```

**Returns:** int

### getHeightPx() {#getheightpx}

Gets the height from top to bottom in units of pixels after calling the Chart.Calculate() method.

```python
def getHeightPx(self) -> int
```

**Returns:** int

### getWidth() {#getwidth}

Gets the width of left to right in units of 1/4000 of chart's width after calls Chart.Calculate() method.

```python
def getWidth(self) -> int
```

**Returns:** int

### getWidthPx() {#getwidthpx}

Gets the width of left to right in units of pixels after calling the Chart.Calculate() method.

```python
def getWidthPx(self) -> int
```

**Returns:** int

### See Also

* class [Floor](../floor/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

