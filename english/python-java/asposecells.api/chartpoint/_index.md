---
title: "ChartPoint Class"
linktitle: "ChartPoint"
articleTitle: "ChartPoint"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.ChartPoint class. Represents a single point in a series in a chart."
type: docs
weight: 880
url: "/python-java/asposecells.api/chartpoint/"
keywords: "ChartPoint, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## ChartPoint class

Represents a single point in a series in a chart.

```python
class ChartPoint
```

## Methods

| Name | Description |
| --- | --- |
| [getArcEndPointXPx](#getarcendpointxpx)() | Gets the x coordinate of the ending point for the pie section after calling the Chart.Calculate() method. Applies to Pie and Doughnut charts. |
| [getArcEndPointYPx](#getarcendpointypx)() | Gets the y coordinate of ending point for the pie section after calls Chart.Calculate() method. Applies to Pie and Doughnut chart. |
| [getArcStartPointXPx](#getarcstartpointxpx)() | Gets the x coordinate of the starting point for the pie section after calling the Chart.Calculate() method. Applies to Pie and Doughnut charts. |
| [getArcStartPointYPx](#getarcstartpointypx)() | Gets the y coordinate of starting point for the pie section after calls Chart.Calculate() method. Applies to Pie and Doughnut chart. |
| [getArea](#getarea)() | Gets the ChartPoint.getArea(). |
| [getBorder](#getborder)() | Gets the Line. |
| [getBorderWidthPx](#getborderwidthpx)() | Gets the width of border in units of pixels after calling the Chart.Calculate() method. |
| [getBottomPointCount](#getbottompointcount)() | Gets the number of bottom points after calls Chart.Calculate() method. |
| [getBottomPointXPx](#getbottompointxpx)(int) | Gets x-coordinate of the bottom point of the shape after calling the Chart.Calculate() method. Applies to 3D charts: Column3D, Bar3D, Cone, Cylinder, Pyramid |
| [getBottomPointYPx](#getbottompointypx)(int) | Gets y-coordinate of the bottom point of shape after calls Chart.Calculate() method. Applies 3D charts: Column3D, Bar3D, Cone, Cylinder, Pyramid |
| [getDataLabels](#getdatalabels)() | Returns a ChartPoint.getDataLabels() object that represents the data label associated with this chart point. |
| [getDoughnutInnerRadius](#getdoughnutinnerradius)() | Gets the inner radius of doughnut slice in units of pixels after calling the Chart.Calculate() method. Applies to Doughnut chart. |
| [getEndAngle](#getendangle)() | Gets the ending angle for the pie section, measured in degrees clockwise from the x-axis after calls Chart.Calculate() method. Applies to Pie chart. |
| [getExplosion](#getexplosion)() | The distance of an open pie slice from the center of the pie chart is expressed as a percentage of the pie diameter. |
| [getInnerArcEndPointXPx](#getinnerarcendpointxpx)() | Gets the x coordinate of the ending point for the pie section after calling the Chart.Calculate() method. Applies to Doughnut charts. |
| [getInnerArcEndPointYPx](#getinnerarcendpointypx)() | Gets the y coordinate of ending point for the pie section after calls Chart.Calculate() method. Applies to Doughnut chart. |
| [getInnerArcStartPointXPx](#getinnerarcstartpointxpx)() | Gets the x coordinate of the starting point for the pie section after calling the Chart.Calculate() method. Applies to the Doughnut chart. |
| [getInnerArcStartPointYPx](#getinnerarcstartpointypx)() | Gets the y coordinate of starting point for the pie section after calls Chart.Calculate() method. Applies to Doughnut chart. |
| [getInnerRadiusPx](#getinnerradiuspx)() | :deprecated: Use ChartPoint.DoughnutInnerRadius property, instead. |
| [getMarker](#getmarker)() | Gets the ChartPoint.getMarker(). |
| [getOnCategoryAxisPointCount](#getoncategoryaxispointcount)() | Gets the number of the points on the category axis after calling the Chart.Calculate() method. Only applies to area charts. |
| [getOnCategoryAxisPointXPx](#getoncategoryaxispointxpx)(int) | Gets x-coordinate of the point on category axis after calls Chart.Calculate() method. Only applies to Area chart. |
| [getOnCategoryAxisPointYPx](#getoncategoryaxispointypx)(int) | Gets y-coordinate of the point on category axis after calling the Chart.Calculate() method. Only applies to Area chart. |
| [getRadiusPx](#getradiuspx)() | Gets the radius of bubble, pie or doughnut in units of pixels after calls Chart.Calculate() method. |
| [getShadow](#getshadow)() | True if the chartpoint has a shadow. |
| [getShapeHeight](#getshapeheight)() | Gets the height in units of 1/4000 of chart's height after calls Chart.Calculate() method. |
| [getShapeHeightPx](#getshapeheightpx)() | Gets the height in units of pixels after calls Chart.Calculate() method. |
| [getShapeProperties](#getshapeproperties)() | Gets the ShapePropertyCollection object that holds the visual shape properties of the ChartPoint. |
| [getShapeWidth](#getshapewidth)() | Gets the width in units of 1/4000 of the chart's width after calling the Chart.Calculate() method. |
| [getShapeWidthPx](#getshapewidthpx)() | Gets the width in units of pixels after calling the Chart.Calculate() method. |
| [getShapeX](#getshapex)() | Gets the x coordinate of the upper left corner in units of 1/4000 of chart's width after calling the Chart.Calculate() method. |
| [getShapeXPx](#getshapexpx)() | Gets the x coordinate of the upper left corner in units of pixels after calling the Chart.Calculate() method. |
| [getShapeY](#getshapey)() | Gets the y coordinate of the upper left corner in units of 1/4000 of chart's height after calls Chart.Calculate() method. |
| [getShapeYPx](#getshapeypx)() | Gets the y coordinate of the upper left corner in units of pixels after calls Chart.Calculate() method. |
| [getStartAngle](#getstartangle)() | Gets the starting angle for the pie section, measured in degrees clockwise from the x-axis after calling the Chart.Calculate() method. Applies to Pie chart. |
| [getTopPointCount](#gettoppointcount)() | Gets the number of top points after calling the Chart.Calculate() method. |
| [getTopPointXPx](#gettoppointxpx)(int) | Gets x-coordinate of the top point of shape after calls Chart.Calculate() method. Applies 3D charts: Column3D, Bar3D, Cone, Cylinder, Pyramid and Area3D |
| [getTopPointYPx](#gettoppointypx)(int) | Gets y-coordinate of the top point of the shape after calling the Chart.Calculate() method. Applies 3D charts: Column3D, Bar3D, Cone, Cylinder, Pyramid, and Area3D. |
| [getXValue](#getxvalue)() | Gets the X value of the chart point. |
| [getXValueType](#getxvaluetype)() | Gets X value type of the chart point. See CellValueType |
| [getYValue](#getyvalue)() | Gets the Y value of the chart point. |
| [getYValueType](#getyvaluetype)() | Gets Y value type of the chart point. See CellValueType |
| [isInSecondaryPlot](#isinsecondaryplot)() | Gets a value indicates whether this data points is in the second pie or bar on a pie of pie or bar of pie chart |
| [setExplosion](#setexplosion)(int) | The distance of an open pie slice from the center of the pie chart is expressed as a percentage of the pie diameter. |
| [setInSecondaryPlot](#setinsecondaryplot)(bool) | Sets a value indicates whether this data points is in the second pie or bar on a pie of pie or bar of pie chart |
| [setShadow](#setshadow)(bool) | True if the chartpoint has a shadow. |
| [setXValue](#setxvalue)(Any) | Sets the X value of the chart point. |
| [setYValue](#setyvalue)(Any) | Sets the Y value of the chart point. |

### getArcEndPointXPx() {#getarcendpointxpx}

Gets the x coordinate of the ending point for the pie section after calling the Chart.Calculate() method. Applies to Pie and Doughnut charts.

```python
def getArcEndPointXPx(self) -> float
```

**Returns:** float

### getArcEndPointYPx() {#getarcendpointypx}

Gets the y coordinate of ending point for the pie section after calls Chart.Calculate() method. Applies to Pie and Doughnut chart.

```python
def getArcEndPointYPx(self) -> float
```

**Returns:** float

### getArcStartPointXPx() {#getarcstartpointxpx}

Gets the x coordinate of the starting point for the pie section after calling the Chart.Calculate() method. Applies to Pie and Doughnut charts.

```python
def getArcStartPointXPx(self) -> float
```

**Returns:** float

### getArcStartPointYPx() {#getarcstartpointypx}

Gets the y coordinate of starting point for the pie section after calls Chart.Calculate() method. Applies to Pie and Doughnut  chart.

```python
def getArcStartPointYPx(self) -> float
```

**Returns:** float

### getArea() {#getarea}

Gets the ChartPoint.getArea().

```python
def getArea(self) -> Area
```

**Returns:** [Area](../../../asposecells.api/area/)

### getBorder() {#getborder}

Gets the Line.

```python
def getBorder(self) -> Line
```

**Returns:** [Line](../../../asposecells.api/line/)

### getBorderWidthPx() {#getborderwidthpx}

Gets the width of border in units of pixels after calling the Chart.Calculate() method.

```python
def getBorderWidthPx(self) -> int
```

**Returns:** int

### getBottomPointCount() {#getbottompointcount}

Gets the number of bottom points  after calls Chart.Calculate() method.

```python
def getBottomPointCount(self) -> int
```

**Returns:** int

### getBottomPointXPx(int) {#getbottompointxpx}

Gets x-coordinate of the bottom point of the shape after calling the Chart.Calculate() method. Applies to 3D charts: Column3D, Bar3D, Cone, Cylinder, Pyramid

```python
def getBottomPointXPx(self, index : int) -> float
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

**Returns:** float

### getBottomPointYPx(int) {#getbottompointypx}

Gets y-coordinate of the bottom point of shape  after calls Chart.Calculate() method. Applies 3D charts: Column3D, Bar3D, Cone, Cylinder, Pyramid

```python
def getBottomPointYPx(self, index : int) -> float
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

**Returns:** float

### getDataLabels() {#getdatalabels}

Returns a ChartPoint.getDataLabels() object that represents the data label associated with this chart point.

```python
def getDataLabels(self) -> DataLabels
```

**Returns:** [DataLabels](../../../asposecells.api/datalabels/)

### getDoughnutInnerRadius() {#getdoughnutinnerradius}

Gets the inner radius of doughnut slice in units of pixels after calling the Chart.Calculate() method. Applies to Doughnut chart.

```python
def getDoughnutInnerRadius(self) -> int
```

**Returns:** int

### getEndAngle() {#getendangle}

Gets the ending angle for the pie section, measured in degrees clockwise from the x-axis after calls Chart.Calculate() method. Applies to Pie chart.

```python
def getEndAngle(self) -> float
```

**Returns:** float

### getExplosion() {#getexplosion}

The distance of an open pie slice from the center of the pie chart is expressed as a percentage of the pie diameter.

```python
def getExplosion(self) -> int
```

**Returns:** int

### getInnerArcEndPointXPx() {#getinnerarcendpointxpx}

Gets the x coordinate of the ending point for the pie section after calling the Chart.Calculate() method. Applies to Doughnut charts.

```python
def getInnerArcEndPointXPx(self) -> float
```

**Returns:** float

### getInnerArcEndPointYPx() {#getinnerarcendpointypx}

Gets the y coordinate of ending point for the pie section after calls Chart.Calculate() method. Applies to Doughnut chart.

```python
def getInnerArcEndPointYPx(self) -> float
```

**Returns:** float

### getInnerArcStartPointXPx() {#getinnerarcstartpointxpx}

Gets the x coordinate of the starting point for the pie section after calling the Chart.Calculate() method. Applies to the Doughnut chart.

```python
def getInnerArcStartPointXPx(self) -> float
```

**Returns:** float

### getInnerArcStartPointYPx() {#getinnerarcstartpointypx}

Gets the y coordinate of starting point for the pie section after calls Chart.Calculate() method. Applies to Doughnut chart.

```python
def getInnerArcStartPointYPx(self) -> float
```

**Returns:** float

### getInnerRadiusPx() {#getinnerradiuspx}

:deprecated: Use ChartPoint.DoughnutInnerRadius property, instead.

```python
def getInnerRadiusPx(self) -> int
```

**Returns:** int

### getMarker() {#getmarker}

Gets the ChartPoint.getMarker().

```python
def getMarker(self) -> Marker
```

**Returns:** [Marker](../../../asposecells.api/marker/)

### getOnCategoryAxisPointCount() {#getoncategoryaxispointcount}

Gets the number of the points on the category axis after calling the Chart.Calculate() method. Only applies to area charts.

```python
def getOnCategoryAxisPointCount(self) -> int
```

**Returns:** int

### getOnCategoryAxisPointXPx(int) {#getoncategoryaxispointxpx}

Gets x-coordinate of the point on category axis after calls Chart.Calculate() method. Only applies to Area chart.

```python
def getOnCategoryAxisPointXPx(self, index : int) -> float
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

**Returns:** float

### getOnCategoryAxisPointYPx(int) {#getoncategoryaxispointypx}

Gets y-coordinate of the point on category axis after calling the Chart.Calculate() method. Only applies to Area chart.

```python
def getOnCategoryAxisPointYPx(self, index : int) -> float
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

**Returns:** float

### getRadiusPx() {#getradiuspx}

Gets the radius of bubble, pie or doughnut in units of pixels after calls Chart.Calculate() method.

```python
def getRadiusPx(self) -> int
```

**Returns:** int

### getShadow() {#getshadow}

True if the chartpoint has a shadow.

```python
def getShadow(self) -> bool
```

**Returns:** bool

### getShapeHeight() {#getshapeheight}

Gets the height in units of 1/4000 of chart's height after calls Chart.Calculate() method.

```python
def getShapeHeight(self) -> int
```

**Returns:** int

### getShapeHeightPx() {#getshapeheightpx}

Gets the height in units of pixels after calls Chart.Calculate() method.

```python
def getShapeHeightPx(self) -> int
```

**Returns:** int

### getShapeProperties() {#getshapeproperties}

Gets the ShapePropertyCollection object that holds the visual shape properties of the ChartPoint.

```python
def getShapeProperties(self) -> ShapePropertyCollection
```

**Returns:** [ShapePropertyCollection](../../../asposecells.api/shapepropertycollection/)

### getShapeWidth() {#getshapewidth}

Gets the width in units of 1/4000 of the chart's width after calling the Chart.Calculate() method.

```python
def getShapeWidth(self) -> int
```

**Returns:** int

### getShapeWidthPx() {#getshapewidthpx}

Gets the width in units of pixels after calling the Chart.Calculate() method.

```python
def getShapeWidthPx(self) -> int
```

**Returns:** int

### getShapeX() {#getshapex}

Gets the x coordinate of the upper left corner in units of 1/4000 of chart's width after calling the Chart.Calculate() method.

```python
def getShapeX(self) -> int
```

**Returns:** int

### getShapeXPx() {#getshapexpx}

Gets the x coordinate of the upper left corner in units of pixels after calling the Chart.Calculate() method.

```python
def getShapeXPx(self) -> int
```

**Returns:** int

### getShapeY() {#getshapey}

Gets the y coordinate of the upper left corner in units of 1/4000 of chart's height after calls Chart.Calculate() method.

```python
def getShapeY(self) -> int
```

**Returns:** int

### getShapeYPx() {#getshapeypx}

Gets the y coordinate of the upper left corner in units of pixels after calls Chart.Calculate() method.

```python
def getShapeYPx(self) -> int
```

**Returns:** int

### getStartAngle() {#getstartangle}

Gets the starting angle for the pie section, measured in degrees clockwise from the x-axis after calling the Chart.Calculate() method. Applies to Pie chart.

```python
def getStartAngle(self) -> float
```

**Returns:** float

### getTopPointCount() {#gettoppointcount}

Gets the number of top points after calling the Chart.Calculate() method.

```python
def getTopPointCount(self) -> int
```

**Returns:** int

### getTopPointXPx(int) {#gettoppointxpx}

Gets x-coordinate of the top point of shape after calls Chart.Calculate() method. Applies 3D charts: Column3D, Bar3D, Cone, Cylinder, Pyramid and Area3D

```python
def getTopPointXPx(self, index : int) -> float
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

**Returns:** float

### getTopPointYPx(int) {#gettoppointypx}

Gets y-coordinate of the top point of the shape after calling the Chart.Calculate() method. Applies 3D charts: Column3D, Bar3D, Cone, Cylinder, Pyramid, and Area3D.

```python
def getTopPointYPx(self, index : int) -> float
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

**Returns:** float

### getXValue() {#getxvalue}

Gets the X value of the chart point.

```python
def getXValue(self) -> Any
```

**Returns:** Any

### getXValueType() {#getxvaluetype}

Gets X value type of the chart point. See CellValueType

```python
def getXValueType(self) -> int
```

**Returns:** int

### getYValue() {#getyvalue}

Gets the Y value of the chart point.

```python
def getYValue(self) -> Any
```

**Returns:** Any

### getYValueType() {#getyvaluetype}

Gets Y value type of the chart point. See CellValueType

```python
def getYValueType(self) -> int
```

**Returns:** int

### isInSecondaryPlot() {#isinsecondaryplot}

Gets a value indicates whether this data points is in the second pie or bar on a pie of pie or bar of pie chart

```python
def isInSecondaryPlot(self) -> bool
```

**Returns:** bool

### setExplosion(int) {#setexplosion}

The distance of an open pie slice from the center of the pie chart is expressed as a percentage of the pie diameter.

```python
def setExplosion(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setInSecondaryPlot(bool) {#setinsecondaryplot}

Sets a value indicates whether this data points is in the second pie or bar on a pie of pie or bar of pie chart

```python
def setInSecondaryPlot(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setShadow(bool) {#setshadow}

True if the chartpoint has a shadow.

```python
def setShadow(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setXValue(Any) {#setxvalue}

Sets the X value of the chart point.

```python
def setXValue(self, value : Any) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Any |  |

**Returns:** None

### setYValue(Any) {#setyvalue}

Sets the Y value of the chart point.

```python
def setYValue(self, value : Any) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Any |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

