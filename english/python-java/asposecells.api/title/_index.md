---
title: "Title Class"
linktitle: "Title"
articleTitle: "Title"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.Title class. Encapsulates the object that represents the title of chart or axis."
type: docs
weight: 7710
url: "/python-java/asposecells.api/title/"
keywords: "Title, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## Title class

Encapsulates the object that represents the title of chart or axis.

```python
class Title : ChartTextFrame
```

## Methods

| Name | Description |
| --- | --- |
| [characters](#characters)() | Gets rich text formatting of this Title. |
| [characters](../../asposecells.api/charttextframe/#characters)(int, int) | Returns a Characters object that represents a range of characters within the text. |
| [getArea](../../asposecells.api/chartframe/#getarea)() | Gets the ChartFrame.getArea(). |
| [getAutoScaleFont](../../asposecells.api/chartframe/#getautoscalefont)() | True if the text in the object changes font size when the object size changes. The default value is True. |
| [getBackground](../../asposecells.api/chartframe/#getbackground)() | :deprecated: Use ChartFrame.Area.FillFormat.FillType property instead. |
| [getBackgroundMode](../../asposecells.api/chartframe/#getbackgroundmode)() | :deprecated: Use ChartFrame.Area.FillFormat.FillType property instead. |
| [getBorder](../../asposecells.api/chartframe/#getborder)() | Gets the Line. |
| [getCharacters](#getcharacters)() | :deprecated: Use Title.Characters() method instead. |
| [getChart](../../asposecells.api/chartframe/#getchart)() | Gets the chart to which this object belongs. |
| [getDefaultHeight](../../asposecells.api/chartframe/#getdefaultheight)() | :deprecated: Use ChartFrame.DefaultHeightRatioToChart property, instead. |
| [getDefaultHeightRatioToChart](../../asposecells.api/chartframe/#getdefaultheightratiotochart)() | Represents the height of the default position in units of the fraction of the chart area. |
| [getDefaultWidth](../../asposecells.api/chartframe/#getdefaultwidth)() | :deprecated: Use ChartFrame.DefaultWidthRatioToChart property, instead. |
| [getDefaultWidthRatioToChart](../../asposecells.api/chartframe/#getdefaultwidthratiotochart)() | Represents width of default position in units of Fraction of the chart area. |
| [getDefaultX](../../asposecells.api/chartframe/#getdefaultx)() | :deprecated: Use ChartFrame.DefaultXRatioToChart property, instead. |
| [getDefaultXRatioToChart](../../asposecells.api/chartframe/#getdefaultxratiotochart)() | Represents x of default position in units of Fraction of the chart area. |
| [getDefaultY](../../asposecells.api/chartframe/#getdefaulty)() | :deprecated: Use ChartFrame.DefaultYRatioToChart property, instead. |
| [getDefaultYRatioToChart](../../asposecells.api/chartframe/#getdefaultyratiotochart)() | Represents y of the default position in units of the fraction of the chart area. |
| [getDirectionType](../../asposecells.api/charttextframe/#getdirectiontype)() | Gets the direction of text. See ChartTextDirectionType |
| [getFont](../../asposecells.api/chartframe/#getfont)() | Gets a ChartFrame.getFont() object of the specified ChartFrame object. |
| [getHeight](../../asposecells.api/chartframe/#getheight)() | :deprecated: Use ChartFrame.HeightRatioToChart property, instead. |
| [getHeightPixel](../../asposecells.api/chartframe/#getheightpixel)() | Gets the height of the frame in units of pixels. |
| [getHeightRatioToChart](../../asposecells.api/chartframe/#getheightratiotochart)() | Gets the height of the frame in units of the ratio of the chart area. |
| [getLinkedSource](../../asposecells.api/charttextframe/#getlinkedsource)() | Gets a reference to the worksheet. |
| [getOverLay](#getoverlay)() | Represents an overlay centered title on a chart without resizing the chart. |
| [getReadingOrder](../../asposecells.api/charttextframe/#getreadingorder)() | Represents text reading order. See TextDirectionType |
| [getRotationAngle](../../asposecells.api/charttextframe/#getrotationangle)() | Represents the text rotation angle. |
| [getShadow](../../asposecells.api/chartframe/#getshadow)() | True if the frame has a shadow. |
| [getShapeProperties](../../asposecells.api/chartframe/#getshapeproperties)() | Gets the ChartFrame.getShapeProperties() object. |
| [getText](#gettext)() | Gets the text of the display unit label. |
| [getTextDirection](../../asposecells.api/charttextframe/#gettextdirection)() | :deprecated: Use ChartTextFrame.ReadingOrder property instead. |
| [getTextFont](../../asposecells.api/chartframe/#gettextfont)() | :deprecated: Use ChartFrame.Font property instead. |
| [getTextHorizontalAlignment](../../asposecells.api/charttextframe/#gettexthorizontalalignment)() | Gets the text horizontal alignment. See TextAlignmentType |
| [getTextOptions](../../asposecells.api/chartframe/#gettextoptions)() | Gets the options of the text. |
| [getTextVerticalAlignment](../../asposecells.api/charttextframe/#gettextverticalalignment)() | Gets the text vertical alignment of text. See TextAlignmentType |
| [getWidth](../../asposecells.api/chartframe/#getwidth)() | :deprecated: Use ChartFrame.WidthRatioToChart property, instead. |
| [getWidthPixel](../../asposecells.api/chartframe/#getwidthpixel)() | Gets the width of frame in units of Pixel. |
| [getWidthRatioToChart](../../asposecells.api/chartframe/#getwidthratiotochart)() | Gets the width of frame in units of ratio of the chart area. |
| [getX](#getx)() | :deprecated: Use Title.XRatioToChart property, instead. |
| [getXPixel](../../asposecells.api/chartframe/#getxpixel)() | Gets the x coordinate of the upper left corner in units of Pixel. |
| [getXRatioToChart](#getxratiotochart)() | Gets the x coordinate of the upper left corner in units of Fraction of the chart area. X In Pixels = XRatioToChart * Chart.ChartObject.Width; |
| [getY](#gety)() | :deprecated: Use Title.YRatioToChart property, instead. |
| [getYPixel](../../asposecells.api/chartframe/#getypixel)() | Gets the y coordinate of the upper left corner in units of pixels. |
| [getYRatioToChart](#getyratiotochart)() | Gets the y coordinate of the upper left corner in units of Fraction of the chart area. Y In Pixels = YRatioToChart * Chart.ChartObject.Width; |
| [isAutoText](../../asposecells.api/charttextframe/#isautotext)() | Indicates the text is auto generated. |
| [isAutomaticRotation](../../asposecells.api/charttextframe/#isautomaticrotation)() | Indicates whether the text of the chart is automatically rotated. |
| [isAutomaticSize](../../asposecells.api/chartframe/#isautomaticsize)() | Indicates whether the chart frame is automatic sized. |
| [isDefaultPosBeSet](../../asposecells.api/chartframe/#isdefaultposbeset)() | Indicates whether the default position (DefaultX, DefaultY, DefaultWidth and DefaultHeight) is set. |
| [isDeleted](../../asposecells.api/charttextframe/#isdeleted)() | Indicates whether this data label is deleted. |
| [isInnerMode](../../asposecells.api/chartframe/#isinnermode)() | Indicates whether the size of the plot area size includes the tick marks, and the axis labels. False specifies that the size shall determine the size of the plot area, the tick marks, and the axis labels. |
| [isResizeShapeToFitText](../../asposecells.api/charttextframe/#isresizeshapetofittext)() | Gets whether a shape should be auto-fit to fully contain the text described within it. Auto-fitting is when text within a shape is scaled in order to contain all the text inside. |
| [isTextWrapped](../../asposecells.api/charttextframe/#istextwrapped)() | Gets a value indicating whether the text is wrapped. |
| [isVisible](#isvisible)() | Represents whether the title is visible. |
| [setAutoScaleFont](../../asposecells.api/chartframe/#setautoscalefont)(bool) | True if the text in the object changes font size when the object size changes. The default value is True. |
| [setAutoText](../../asposecells.api/charttextframe/#setautotext)(bool) | Indicates the text is auto generated. |
| [setAutomaticSize](../../asposecells.api/chartframe/#setautomaticsize)(bool) | Indicates whether the chart frame is automatic sized. |
| [setBackground](../../asposecells.api/chartframe/#setbackground)(int) | :deprecated: Use ChartFrame.Area.FillFormat.FillType property instead. |
| [setBackgroundMode](../../asposecells.api/chartframe/#setbackgroundmode)(int) | :deprecated: Use ChartFrame.Area.FillFormat.FillType property instead. |
| [setDeleted](../../asposecells.api/charttextframe/#setdeleted)(bool) | Indicates whether this data label is deleted. |
| [setDirectionType](../../asposecells.api/charttextframe/#setdirectiontype)(int) | Sets the direction of text. See ChartTextDirectionType |
| [setHeight](../../asposecells.api/chartframe/#setheight)(int) | :deprecated: Use ChartFrame.HeightRatioToChart property, instead. |
| [setHeightPixel](../../asposecells.api/chartframe/#setheightpixel)(int) | Sets the height of the frame in units of pixels. |
| [setHeightRatioToChart](../../asposecells.api/chartframe/#setheightratiotochart)(float) | Sets the height of the frame in units of the ratio of the chart area. |
| [setInnerMode](../../asposecells.api/chartframe/#setinnermode)(bool) | Indicates whether the size of the plot area size includes the tick marks, and the axis labels. False specifies that the size shall determine the size of the plot area, the tick marks, and the axis labels. |
| [setLinkedSource](../../asposecells.api/charttextframe/#setlinkedsource)(str) | Sets a reference to the worksheet. |
| [setOverLay](#setoverlay)(bool) | Represents an overlay centered title on a chart without resizing the chart. |
| [setPositionAuto](../../asposecells.api/chartframe/#setpositionauto)() | Set position of the frame to automatic |
| [setReadingOrder](../../asposecells.api/charttextframe/#setreadingorder)(int) | Represents text reading order. See TextDirectionType |
| [setResizeShapeToFitText](../../asposecells.api/charttextframe/#setresizeshapetofittext)(bool) | Sets whether a shape should be auto-fit to fully contain the text described within it. Auto-fitting is when text within a shape is scaled in order to contain all the text inside. |
| [setRotationAngle](../../asposecells.api/charttextframe/#setrotationangle)(int) | Represents the text rotation angle. |
| [setShadow](../../asposecells.api/chartframe/#setshadow)(bool) | True if the frame has a shadow. |
| [setText](#settext)(str) | Sets the text of the display unit label. |
| [setTextDirection](../../asposecells.api/charttextframe/#settextdirection)(int) | :deprecated: Use ChartTextFrame.ReadingOrder property instead. |
| [setTextHorizontalAlignment](../../asposecells.api/charttextframe/#settexthorizontalalignment)(int) | Sets the text horizontal alignment. See TextAlignmentType |
| [setTextVerticalAlignment](../../asposecells.api/charttextframe/#settextverticalalignment)(int) | Sets the text vertical alignment of text. See TextAlignmentType |
| [setTextWrapped](../../asposecells.api/charttextframe/#settextwrapped)(bool) | Sets a value indicating whether the text is wrapped. |
| [setVisible](#setvisible)(bool) | Represents whether the title is visible. |
| [setWidth](../../asposecells.api/chartframe/#setwidth)(int) | :deprecated: Use ChartFrame.WidthRatioToChart property, instead. |
| [setWidthPixel](../../asposecells.api/chartframe/#setwidthpixel)(int) | Sets the width of frame in units of Pixel. |
| [setWidthRatioToChart](../../asposecells.api/chartframe/#setwidthratiotochart)(float) | Sets the width of frame in units of ratio of the chart area. |
| [setX](#setx)(int) | :deprecated: Use Title.XRatioToChart property, instead. |
| [setXPixel](../../asposecells.api/chartframe/#setxpixel)(int) | Sets the x coordinate of the upper left corner in units of Pixel. |
| [setXRatioToChart](#setxratiotochart)(float) | Sets the x coordinate of the upper left corner in units of Fraction of the chart area. X In Pixels = XRatioToChart * Chart.ChartObject.Width; |
| [setY](#sety)(int) | :deprecated: Use Title.YRatioToChart property, instead. |
| [setYPixel](../../asposecells.api/chartframe/#setypixel)(int) | Sets the y coordinate of the upper left corner in units of pixels. |
| [setYRatioToChart](#setyratiotochart)(float) | Sets the y coordinate of the upper left corner in units of Fraction of the chart area. Y In Pixels = YRatioToChart * Chart.ChartObject.Width; |

### characters() {#characters}

Gets rich text formatting of this Title.

```python
def characters(self) -> list[FontSetting]
```

**Returns:** list[FontSetting]

### getCharacters() {#getcharacters}

:deprecated: Use Title.Characters() method instead.

```python
def getCharacters(self) -> list[FontSetting]
```

**Returns:** list[FontSetting]

### getOverLay() {#getoverlay}

Represents an overlay centered title on a chart without resizing the chart.

```python
def getOverLay(self) -> bool
```

**Returns:** bool

### getText() {#gettext}

Gets the text of the display unit label.

```python
def getText(self) -> str
```

**Returns:** str

### getX() {#getx}

:deprecated: Use Title.XRatioToChart property, instead.

```python
def getX(self) -> int
```

**Returns:** int

### getXRatioToChart() {#getxratiotochart}

Gets the x coordinate of the upper left corner in units of Fraction of the chart area. X In Pixels = XRatioToChart * Chart.ChartObject.Width;

```python
def getXRatioToChart(self) -> float
```

**Returns:** float

### getY() {#gety}

:deprecated: Use Title.YRatioToChart property, instead.

```python
def getY(self) -> int
```

**Returns:** int

### getYRatioToChart() {#getyratiotochart}

Gets the y coordinate of the upper left corner in units of Fraction of the chart area. Y In Pixels = YRatioToChart * Chart.ChartObject.Width;

```python
def getYRatioToChart(self) -> float
```

**Returns:** float

### isVisible() {#isvisible}

Represents whether the title is visible.

```python
def isVisible(self) -> bool
```

**Returns:** bool

### setOverLay(bool) {#setoverlay}

Represents an overlay centered title on a chart without resizing the chart.

```python
def setOverLay(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setText(str) {#settext}

Sets the text of the display unit label.

```python
def setText(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setVisible(bool) {#setvisible}

Represents whether the title is visible.

```python
def setVisible(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setX(int) {#setx}

:deprecated: Use Title.XRatioToChart property, instead.

```python
def setX(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setXRatioToChart(float) {#setxratiotochart}

Sets the x coordinate of the upper left corner in units of Fraction of the chart area. X In Pixels = XRatioToChart * Chart.ChartObject.Width;

```python
def setXRatioToChart(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setY(int) {#sety}

:deprecated: Use Title.YRatioToChart property, instead.

```python
def setY(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setYRatioToChart(float) {#setyratiotochart}

Sets the y coordinate of the upper left corner in units of Fraction of the chart area. Y In Pixels = YRatioToChart * Chart.ChartObject.Width;

```python
def setYRatioToChart(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### See Also

* class [ChartTextFrame](../charttextframe/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

