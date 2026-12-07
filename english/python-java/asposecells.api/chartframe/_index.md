---
title: "ChartFrame Class"
linktitle: "ChartFrame"
articleTitle: "ChartFrame"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.ChartFrame class. Encapsulates the object that represents the frame object in a chart."
type: docs
weight: 840
url: "/python-java/asposecells.api/chartframe/"
keywords: "ChartFrame, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## ChartFrame class

Encapsulates the object that represents the frame object in a chart.

```python
class ChartFrame
```

## Methods

| Name | Description |
| --- | --- |
| [getArea](#getarea)() | Gets the ChartFrame.getArea(). |
| [getAutoScaleFont](#getautoscalefont)() | True if the text in the object changes font size when the object size changes. The default value is True. |
| [getBackground](#getbackground)() | :deprecated: Use ChartFrame.Area.FillFormat.FillType property instead. |
| [getBackgroundMode](#getbackgroundmode)() | :deprecated: Use ChartFrame.Area.FillFormat.FillType property instead. |
| [getBorder](#getborder)() | Gets the Line. |
| [getChart](#getchart)() | Gets the chart to which this object belongs. |
| [getDefaultHeight](#getdefaultheight)() | :deprecated: Use ChartFrame.DefaultHeightRatioToChart property, instead. |
| [getDefaultHeightRatioToChart](#getdefaultheightratiotochart)() | Represents the height of the default position in units of the fraction of the chart area. |
| [getDefaultWidth](#getdefaultwidth)() | :deprecated: Use ChartFrame.DefaultWidthRatioToChart property, instead. |
| [getDefaultWidthRatioToChart](#getdefaultwidthratiotochart)() | Represents width of default position in units of Fraction of the chart area. |
| [getDefaultX](#getdefaultx)() | :deprecated: Use ChartFrame.DefaultXRatioToChart property, instead. |
| [getDefaultXRatioToChart](#getdefaultxratiotochart)() | Represents x of default position in units of Fraction of the chart area. |
| [getDefaultY](#getdefaulty)() | :deprecated: Use ChartFrame.DefaultYRatioToChart property, instead. |
| [getDefaultYRatioToChart](#getdefaultyratiotochart)() | Represents y of the default position in units of the fraction of the chart area. |
| [getFont](#getfont)() | Gets a ChartFrame.getFont() object of the specified ChartFrame object. |
| [getHeight](#getheight)() | :deprecated: Use ChartFrame.HeightRatioToChart property, instead. |
| [getHeightPixel](#getheightpixel)() | Gets the height of the frame in units of pixels. |
| [getHeightRatioToChart](#getheightratiotochart)() | Gets the height of the frame in units of the ratio of the chart area. |
| [getShadow](#getshadow)() | True if the frame has a shadow. |
| [getShapeProperties](#getshapeproperties)() | Gets the ChartFrame.getShapeProperties() object. |
| [getTextFont](#gettextfont)() | :deprecated: Use ChartFrame.Font property instead. |
| [getTextOptions](#gettextoptions)() | Gets the options of the text. |
| [getWidth](#getwidth)() | :deprecated: Use ChartFrame.WidthRatioToChart property, instead. |
| [getWidthPixel](#getwidthpixel)() | Gets the width of frame in units of Pixel. |
| [getWidthRatioToChart](#getwidthratiotochart)() | Gets the width of frame in units of ratio of the chart area. |
| [getX](#getx)() | :deprecated: Use ChartFrame.XRatioToChart property, instead. |
| [getXPixel](#getxpixel)() | Gets the x coordinate of the upper left corner in units of Pixel. |
| [getXRatioToChart](#getxratiotochart)() | Gets the x coordinate of the upper left corner in units of ratio of the chart area. |
| [getY](#gety)() | :deprecated: Use ChartFrame.YRatioToChart property, instead. |
| [getYPixel](#getypixel)() | Gets the y coordinate of the upper left corner in units of pixels. |
| [getYRatioToChart](#getyratiotochart)() | Gets the y coordinate of the upper left corner in units of the ratio of the chart area. |
| [isAutomaticSize](#isautomaticsize)() | Indicates whether the chart frame is automatic sized. |
| [isDefaultPosBeSet](#isdefaultposbeset)() | Indicates whether the default position (DefaultX, DefaultY, DefaultWidth and DefaultHeight) is set. |
| [isInnerMode](#isinnermode)() | Indicates whether the size of the plot area size includes the tick marks, and the axis labels. False specifies that the size shall determine the size of the plot area, the tick marks, and the axis labels. |
| [setAutoScaleFont](#setautoscalefont)(bool) | True if the text in the object changes font size when the object size changes. The default value is True. |
| [setAutomaticSize](#setautomaticsize)(bool) | Indicates whether the chart frame is automatic sized. |
| [setBackground](#setbackground)(int) | :deprecated: Use ChartFrame.Area.FillFormat.FillType property instead. |
| [setBackgroundMode](#setbackgroundmode)(int) | :deprecated: Use ChartFrame.Area.FillFormat.FillType property instead. |
| [setHeight](#setheight)(int) | :deprecated: Use ChartFrame.HeightRatioToChart property, instead. |
| [setHeightPixel](#setheightpixel)(int) | Sets the height of the frame in units of pixels. |
| [setHeightRatioToChart](#setheightratiotochart)(float) | Sets the height of the frame in units of the ratio of the chart area. |
| [setInnerMode](#setinnermode)(bool) | Indicates whether the size of the plot area size includes the tick marks, and the axis labels. False specifies that the size shall determine the size of the plot area, the tick marks, and the axis labels. |
| [setPositionAuto](#setpositionauto)() | Set position of the frame to automatic |
| [setShadow](#setshadow)(bool) | True if the frame has a shadow. |
| [setWidth](#setwidth)(int) | :deprecated: Use ChartFrame.WidthRatioToChart property, instead. |
| [setWidthPixel](#setwidthpixel)(int) | Sets the width of frame in units of Pixel. |
| [setWidthRatioToChart](#setwidthratiotochart)(float) | Sets the width of frame in units of ratio of the chart area. |
| [setX](#setx)(int) | :deprecated: Use ChartFrame.XRatioToChart property, instead. |
| [setXPixel](#setxpixel)(int) | Sets the x coordinate of the upper left corner in units of Pixel. |
| [setXRatioToChart](#setxratiotochart)(float) | Sets the x coordinate of the upper left corner in units of ratio of the chart area. |
| [setY](#sety)(int) | :deprecated: Use ChartFrame.YRatioToChart property, instead. |
| [setYPixel](#setypixel)(int) | Sets the y coordinate of the upper left corner in units of pixels. |
| [setYRatioToChart](#setyratiotochart)(float) | Sets the y coordinate of the upper left corner in units of the ratio of the chart area. |

### getArea() {#getarea}

Gets the ChartFrame.getArea().

```python
def getArea(self) -> Area
```

**Returns:** [Area](../../../asposecells.api/area/)

### getAutoScaleFont() {#getautoscalefont}

True if the text in the object changes font size when the object size changes. The default value is True.

```python
def getAutoScaleFont(self) -> bool
```

**Returns:** bool

### getBackground() {#getbackground}

:deprecated: Use ChartFrame.Area.FillFormat.FillType property instead.

```python
def getBackground(self) -> int
```

**Returns:** int

### getBackgroundMode() {#getbackgroundmode}

:deprecated: Use ChartFrame.Area.FillFormat.FillType property instead.

```python
def getBackgroundMode(self) -> int
```

**Returns:** int

### getBorder() {#getborder}

Gets the Line.

```python
def getBorder(self) -> Line
```

**Returns:** [Line](../../../asposecells.api/line/)

### getChart() {#getchart}

Gets the chart to which this object belongs.

```python
def getChart(self) -> Chart
```

**Returns:** [Chart](../../../asposecells.api/chart/)

### getDefaultHeight() {#getdefaultheight}

:deprecated: Use ChartFrame.DefaultHeightRatioToChart property, instead.

```python
def getDefaultHeight(self) -> int
```

**Returns:** int

### getDefaultHeightRatioToChart() {#getdefaultheightratiotochart}

Represents the height of the default position in units of the fraction of the chart area.

```python
def getDefaultHeightRatioToChart(self) -> float
```

**Returns:** float

### getDefaultWidth() {#getdefaultwidth}

:deprecated: Use ChartFrame.DefaultWidthRatioToChart property, instead.

```python
def getDefaultWidth(self) -> int
```

**Returns:** int

### getDefaultWidthRatioToChart() {#getdefaultwidthratiotochart}

Represents width of default position in units of Fraction of the chart area.

```python
def getDefaultWidthRatioToChart(self) -> float
```

**Returns:** float

### getDefaultX() {#getdefaultx}

:deprecated: Use ChartFrame.DefaultXRatioToChart property, instead.

```python
def getDefaultX(self) -> int
```

**Returns:** int

### getDefaultXRatioToChart() {#getdefaultxratiotochart}

Represents x of default position in units of Fraction of the chart area.

```python
def getDefaultXRatioToChart(self) -> float
```

**Returns:** float

### getDefaultY() {#getdefaulty}

:deprecated: Use ChartFrame.DefaultYRatioToChart property, instead.

```python
def getDefaultY(self) -> int
```

**Returns:** int

### getDefaultYRatioToChart() {#getdefaultyratiotochart}

Represents y of the default position in units of the fraction of the chart area.

```python
def getDefaultYRatioToChart(self) -> float
```

**Returns:** float

### getFont() {#getfont}

Gets a ChartFrame.getFont() object of the specified ChartFrame object.

```python
def getFont(self) -> Font
```

**Returns:** [Font](../../../asposecells.api/font/)

### getHeight() {#getheight}

:deprecated: Use ChartFrame.HeightRatioToChart property, instead.

```python
def getHeight(self) -> int
```

**Returns:** int

### getHeightPixel() {#getheightpixel}

Gets the height of the frame in units of pixels.

```python
def getHeightPixel(self) -> int
```

**Returns:** int

### getHeightRatioToChart() {#getheightratiotochart}

Gets the height of the frame in units of the ratio of the chart area.

```python
def getHeightRatioToChart(self) -> float
```

**Returns:** float

### getShadow() {#getshadow}

True if the frame has a shadow.

```python
def getShadow(self) -> bool
```

**Returns:** bool

### getShapeProperties() {#getshapeproperties}

Gets the ChartFrame.getShapeProperties() object.

```python
def getShapeProperties(self) -> ShapePropertyCollection
```

**Returns:** [ShapePropertyCollection](../../../asposecells.api/shapepropertycollection/)

### getTextFont() {#gettextfont}

:deprecated: Use ChartFrame.Font property instead.

```python
def getTextFont(self) -> Font
```

**Returns:** [Font](../../../asposecells.api/font/)

### getTextOptions() {#gettextoptions}

Gets the options of the text.

```python
def getTextOptions(self) -> TextOptions
```

**Returns:** [TextOptions](../../../asposecells.api/textoptions/)

### getWidth() {#getwidth}

:deprecated: Use ChartFrame.WidthRatioToChart property, instead.

```python
def getWidth(self) -> int
```

**Returns:** int

### getWidthPixel() {#getwidthpixel}

Gets the width of frame in units of Pixel.

```python
def getWidthPixel(self) -> int
```

**Returns:** int

### getWidthRatioToChart() {#getwidthratiotochart}

Gets the width of frame in units of ratio of the chart area.

```python
def getWidthRatioToChart(self) -> float
```

**Returns:** float

### getX() {#getx}

:deprecated: Use ChartFrame.XRatioToChart property, instead.

```python
def getX(self) -> int
```

**Returns:** int

### getXPixel() {#getxpixel}

Gets the x coordinate of the upper left corner in units of Pixel.

```python
def getXPixel(self) -> int
```

**Returns:** int

### getXRatioToChart() {#getxratiotochart}

Gets the x coordinate of the upper left corner in units of ratio of the chart area.

```python
def getXRatioToChart(self) -> float
```

**Returns:** float

### getY() {#gety}

:deprecated: Use ChartFrame.YRatioToChart property, instead.

```python
def getY(self) -> int
```

**Returns:** int

### getYPixel() {#getypixel}

Gets the y coordinate of the upper left corner in units of pixels.

```python
def getYPixel(self) -> int
```

**Returns:** int

### getYRatioToChart() {#getyratiotochart}

Gets the y coordinate of the upper left corner in units of the ratio of the chart area.

```python
def getYRatioToChart(self) -> float
```

**Returns:** float

### isAutomaticSize() {#isautomaticsize}

Indicates whether the chart frame is automatic sized.

```python
def isAutomaticSize(self) -> bool
```

**Returns:** bool

### isDefaultPosBeSet() {#isdefaultposbeset}

Indicates whether the default position (DefaultX, DefaultY, DefaultWidth and DefaultHeight) is set.

```python
def isDefaultPosBeSet(self) -> bool
```

**Returns:** bool

### isInnerMode() {#isinnermode}

Indicates whether the size of the plot area size includes the tick marks, and the axis labels. False specifies that the size shall determine the size of the plot area, the tick marks, and the axis labels.

```python
def isInnerMode(self) -> bool
```

**Returns:** bool

### setAutoScaleFont(bool) {#setautoscalefont}

True if the text in the object changes font size when the object size changes. The default value is True.

```python
def setAutoScaleFont(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setAutomaticSize(bool) {#setautomaticsize}

Indicates whether the chart frame is automatic sized.

```python
def setAutomaticSize(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setBackground(int) {#setbackground}

:deprecated: Use ChartFrame.Area.FillFormat.FillType property instead.

```python
def setBackground(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setBackgroundMode(int) {#setbackgroundmode}

:deprecated: Use ChartFrame.Area.FillFormat.FillType property instead.

```python
def setBackgroundMode(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setHeight(int) {#setheight}

:deprecated: Use ChartFrame.HeightRatioToChart property, instead.

```python
def setHeight(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setHeightPixel(int) {#setheightpixel}

Sets the height of the frame in units of pixels.

```python
def setHeightPixel(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setHeightRatioToChart(float) {#setheightratiotochart}

Sets the height of the frame in units of the ratio of the chart area.

```python
def setHeightRatioToChart(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setInnerMode(bool) {#setinnermode}

Indicates whether the size of the plot area size includes the tick marks, and the axis labels. False specifies that the size shall determine the size of the plot area, the tick marks, and the axis labels.

```python
def setInnerMode(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setPositionAuto() {#setpositionauto}

Set position of the frame to automatic

```python
def setPositionAuto(self) -> None
```

**Returns:** None

### setShadow(bool) {#setshadow}

True if the frame has a shadow.

```python
def setShadow(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setWidth(int) {#setwidth}

:deprecated: Use ChartFrame.WidthRatioToChart property, instead.

```python
def setWidth(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setWidthPixel(int) {#setwidthpixel}

Sets the width of frame in units of Pixel.

```python
def setWidthPixel(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setWidthRatioToChart(float) {#setwidthratiotochart}

Sets the width of frame in units of ratio of the chart area.

```python
def setWidthRatioToChart(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setX(int) {#setx}

:deprecated: Use ChartFrame.XRatioToChart property, instead.

```python
def setX(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setXPixel(int) {#setxpixel}

Sets the x coordinate of the upper left corner in units of Pixel.

```python
def setXPixel(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setXRatioToChart(float) {#setxratiotochart}

Sets the x coordinate of the upper left corner in units of ratio of the chart area.

```python
def setXRatioToChart(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setY(int) {#sety}

:deprecated: Use ChartFrame.YRatioToChart property, instead.

```python
def setY(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setYPixel(int) {#setypixel}

Sets the y coordinate of the upper left corner in units of pixels.

```python
def setYPixel(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setYRatioToChart(float) {#setyratiotochart}

Sets the y coordinate of the upper left corner in units of the ratio of the chart area.

```python
def setYRatioToChart(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

