---
title: "ShapePath Class"
linktitle: "ShapePath"
articleTitle: "ShapePath"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.ShapePath class. Represents a creation path consisting of a series of moves, lines and curves that when combined will form a geometric shape."
type: docs
weight: 6460
url: "/python-java/asposecells.api/shapepath/"
keywords: "ShapePath, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## ShapePath class

Represents a creation path consisting of a series of moves, lines and curves that when combined will form a geometric shape.

```python
class ShapePath
```

## Constructors

| Name | Description |
| --- | --- |
| [ShapePath](#constructor)() | Initializes a new instance of the ShapePath class. |

## Methods

| Name | Description |
| --- | --- |
| [arcTo](#arcto)(float, float, float, float) | Appends an elliptical arc to the current figure. The starting point is the end point of the current figure. |
| [close](#close)() | Closes the current figure and starts a new figure. If the current figure contains a sequence of connected lines and curves, the method closes the loop by connecting a line from the endpoint to the starting point. |
| [cubicBezierTo](#cubicbezierto)(float, float, float, float, float, float) | Appends a cubic B茅zier curve to the current figure. The starting point is the end point of the current figure.Unit: Pixel. |
| [getHeightPixel](#getheightpixel)() | Gets the height of this path in unit of pixels. |
| [getPathSegementList](#getpathsegementlist)() | :deprecated: Use ShapePath.PathSegments property instead. |
| [getPathSegments](#getpathsegments)() | Gets ShapeSegmentPathCollection list |
| [getWidthPixel](#getwidthpixel)() | Gets the width of this path in unit of pixels. |
| [lineTo](#lineto)(float, float) | Appends a line segment to the current figure. The starting point is the end point of the current figure.Unit: Pixel. |
| [moveTo](#moveto)(float, float) | Starts a new figure from the specified point without closing the current figure. All subsequent points added to the path are added to this new figure.Unit: Pixel. |
| [setHeightPixel](#setheightpixel)(int) | Gets the height of this path in unit of pixels. |
| [setWidthPixel](#setwidthpixel)(int) | Gets the width of this path in unit of pixels. |

### ShapePath() {#constructor}

Initializes a new instance of the ShapePath class.

### arcTo(float, float, float, float) {#arcto}

Appends an elliptical arc to the current figure. The starting point is the end point of the current figure.

```python
def arcTo(self, wR : float, hR : float, stAng : float, swAng : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| wR | float | The half-width of the rectangular area of 鈥嬧€媡he ellipse that draws the arc(Unit: Pixel). |
| hR | float | The half-height of the rectangular area of 鈥嬧€媡he ellipse that draws the arc(Unit: Pixel). |
| stAng | float | The starting angle of the arc, measured in degrees clockwise from the x-axis(Unit: Degree). This angle will specify what angle along the supposed circle path will be used as the start position for drawing the arc. This start angle will be locked to the last known pen position in the shape path. Thus guaranteeing a continuos shape path. |
| swAng | float | The swing angle for an arc. This angle will specify how far angle-wise along the supposed cicle path the arc will be extended. The extension from the start angle will always be in the clockwise direction around the supposed circle.(Unit: Degree) |

**Returns:** None

### close() {#close}

Closes the current figure and starts a new figure. If the current figure contains a sequence of connected lines and curves, the method closes the loop by connecting a line from the endpoint to the starting point.

```python
def close(self) -> None
```

**Returns:** None

### cubicBezierTo(float, float, float, float, float, float) {#cubicbezierto}

Appends a cubic B茅zier curve to the current figure. The starting point is the end point of the current figure.Unit: Pixel.

```python
def cubicBezierTo(self, ctrX1 : float, ctrY1 : float, ctrX2 : float, ctrY2 : float, endX : float, endY : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| ctrX1 | float | The x-coordinate of the first control point for the curve(Unit: Pixel). |
| ctrY1 | float | The y-coordinate of the first control point for the curve(Unit: Pixel). |
| ctrX2 | float | The x-coordinate of the second control point for the curve(Unit: Pixel). |
| ctrY2 | float | The y-coordinate of the second control point for the curve(Unit: Pixel). |
| endX | float | The x-coordinate of the endpoint of the curve(Unit: Pixel). |
| endY | float | The y-coordinate of the endpoint of the curve(Unit: Pixel). |

**Returns:** None

### getHeightPixel() {#getheightpixel}

Gets the height of this path in unit of pixels.

```python
def getHeightPixel(self) -> int
```

**Returns:** int

### getPathSegementList() {#getpathsegementlist}

:deprecated: Use ShapePath.PathSegments property instead.

```python
def getPathSegementList(self) -> ShapeSegmentPathCollection
```

**Returns:** [ShapeSegmentPathCollection](../../../asposecells.api/shapesegmentpathcollection/)

### getPathSegments() {#getpathsegments}

Gets ShapeSegmentPathCollection list

```python
def getPathSegments(self) -> ShapeSegmentPathCollection
```

**Returns:** [ShapeSegmentPathCollection](../../../asposecells.api/shapesegmentpathcollection/)

### getWidthPixel() {#getwidthpixel}

Gets the width of this path in unit of pixels.

```python
def getWidthPixel(self) -> int
```

**Returns:** int

### lineTo(float, float) {#lineto}

Appends a line segment to the current figure. The starting point is the end point of the current figure.Unit: Pixel.

```python
def lineTo(self, x : float, y : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| x | float | The x-coordinate of the endpoint of the line segment(Unit: Pixel). |
| y | float | The y-coordinate of the endpoint of the line segment(Unit: Pixel). |

**Returns:** None

### moveTo(float, float) {#moveto}

Starts a new figure from the specified point without closing the current figure. All subsequent points added to the path are added to this new figure.Unit: Pixel.

```python
def moveTo(self, x : float, y : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| x | float | The x-coordinate of the starting point of the figure(Unit: Pixel). |
| y | float | The y-coordinate of the starting point of the figure(Unit: Pixel). |

**Returns:** None

### setHeightPixel(int) {#setheightpixel}

Gets the height of this path in unit of pixels.

```python
def setHeightPixel(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setWidthPixel(int) {#setwidthpixel}

Gets the width of this path in unit of pixels.

```python
def setWidthPixel(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

