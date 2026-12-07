---
title: "ChartTextFrame Class"
linktitle: "ChartTextFrame"
articleTitle: "ChartTextFrame"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.ChartTextFrame class. Encapsulates the object that represents the frame object which contains text."
type: docs
weight: 930
url: "/python-java/asposecells.api/charttextframe/"
keywords: "ChartTextFrame, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## ChartTextFrame class

Encapsulates the object that represents the frame object which contains text.

```python
class ChartTextFrame : ChartFrame
```

## Methods

| Name | Description |
| --- | --- |
| [characters](#characters)(int, int) | Returns a Characters object that represents a range of characters within the text. |
| [getArea](../../asposecells.api/chartframe/#getarea)() | Gets the ChartFrame.getArea(). |
| [getAutoScaleFont](../../asposecells.api/chartframe/#getautoscalefont)() | True if the text in the object changes font size when the object size changes. The default value is True. |
| [getBackground](../../asposecells.api/chartframe/#getbackground)() | :deprecated: Use ChartFrame.Area.FillFormat.FillType property instead. |
| [getBackgroundMode](../../asposecells.api/chartframe/#getbackgroundmode)() | :deprecated: Use ChartFrame.Area.FillFormat.FillType property instead. |
| [getBorder](../../asposecells.api/chartframe/#getborder)() | Gets the Line. |
| [getChart](../../asposecells.api/chartframe/#getchart)() | Gets the chart to which this object belongs. |
| [getDefaultHeight](../../asposecells.api/chartframe/#getdefaultheight)() | :deprecated: Use ChartFrame.DefaultHeightRatioToChart property, instead. |
| [getDefaultHeightRatioToChart](../../asposecells.api/chartframe/#getdefaultheightratiotochart)() | Represents the height of the default position in units of the fraction of the chart area. |
| [getDefaultWidth](../../asposecells.api/chartframe/#getdefaultwidth)() | :deprecated: Use ChartFrame.DefaultWidthRatioToChart property, instead. |
| [getDefaultWidthRatioToChart](../../asposecells.api/chartframe/#getdefaultwidthratiotochart)() | Represents width of default position in units of Fraction of the chart area. |
| [getDefaultX](../../asposecells.api/chartframe/#getdefaultx)() | :deprecated: Use ChartFrame.DefaultXRatioToChart property, instead. |
| [getDefaultXRatioToChart](../../asposecells.api/chartframe/#getdefaultxratiotochart)() | Represents x of default position in units of Fraction of the chart area. |
| [getDefaultY](../../asposecells.api/chartframe/#getdefaulty)() | :deprecated: Use ChartFrame.DefaultYRatioToChart property, instead. |
| [getDefaultYRatioToChart](../../asposecells.api/chartframe/#getdefaultyratiotochart)() | Represents y of the default position in units of the fraction of the chart area. |
| [getDirectionType](#getdirectiontype)() | Gets the direction of text. See ChartTextDirectionType |
| [getFont](../../asposecells.api/chartframe/#getfont)() | Gets a ChartFrame.getFont() object of the specified ChartFrame object. |
| [getHeight](../../asposecells.api/chartframe/#getheight)() | :deprecated: Use ChartFrame.HeightRatioToChart property, instead. |
| [getHeightPixel](../../asposecells.api/chartframe/#getheightpixel)() | Gets the height of the frame in units of pixels. |
| [getHeightRatioToChart](../../asposecells.api/chartframe/#getheightratiotochart)() | Gets the height of the frame in units of the ratio of the chart area. |
| [getLinkedSource](#getlinkedsource)() | Gets a reference to the worksheet. |
| [getReadingOrder](#getreadingorder)() | Represents text reading order. See TextDirectionType |
| [getRotationAngle](#getrotationangle)() | Represents the text rotation angle. |
| [getShadow](../../asposecells.api/chartframe/#getshadow)() | True if the frame has a shadow. |
| [getShapeProperties](../../asposecells.api/chartframe/#getshapeproperties)() | Gets the ChartFrame.getShapeProperties() object. |
| [getText](#gettext)() | Gets the text of a frame's title. |
| [getTextDirection](#gettextdirection)() | :deprecated: Use ChartTextFrame.ReadingOrder property instead. |
| [getTextFont](../../asposecells.api/chartframe/#gettextfont)() | :deprecated: Use ChartFrame.Font property instead. |
| [getTextHorizontalAlignment](#gettexthorizontalalignment)() | Gets the text horizontal alignment. See TextAlignmentType |
| [getTextOptions](../../asposecells.api/chartframe/#gettextoptions)() | Gets the options of the text. |
| [getTextVerticalAlignment](#gettextverticalalignment)() | Gets the text vertical alignment of text. See TextAlignmentType |
| [getWidth](../../asposecells.api/chartframe/#getwidth)() | :deprecated: Use ChartFrame.WidthRatioToChart property, instead. |
| [getWidthPixel](../../asposecells.api/chartframe/#getwidthpixel)() | Gets the width of frame in units of Pixel. |
| [getWidthRatioToChart](../../asposecells.api/chartframe/#getwidthratiotochart)() | Gets the width of frame in units of ratio of the chart area. |
| [getX](../../asposecells.api/chartframe/#getx)() | :deprecated: Use ChartFrame.XRatioToChart property, instead. |
| [getXPixel](../../asposecells.api/chartframe/#getxpixel)() | Gets the x coordinate of the upper left corner in units of Pixel. |
| [getXRatioToChart](../../asposecells.api/chartframe/#getxratiotochart)() | Gets the x coordinate of the upper left corner in units of ratio of the chart area. |
| [getY](../../asposecells.api/chartframe/#gety)() | :deprecated: Use ChartFrame.YRatioToChart property, instead. |
| [getYPixel](../../asposecells.api/chartframe/#getypixel)() | Gets the y coordinate of the upper left corner in units of pixels. |
| [getYRatioToChart](../../asposecells.api/chartframe/#getyratiotochart)() | Gets the y coordinate of the upper left corner in units of the ratio of the chart area. |
| [isAutoText](#isautotext)() | Indicates the text is auto generated. |
| [isAutomaticRotation](#isautomaticrotation)() | Indicates whether the text of the chart is automatically rotated. |
| [isAutomaticSize](../../asposecells.api/chartframe/#isautomaticsize)() | Indicates whether the chart frame is automatic sized. |
| [isDefaultPosBeSet](../../asposecells.api/chartframe/#isdefaultposbeset)() | Indicates whether the default position (DefaultX, DefaultY, DefaultWidth and DefaultHeight) is set. |
| [isDeleted](#isdeleted)() | Indicates whether this data label is deleted. |
| [isInnerMode](../../asposecells.api/chartframe/#isinnermode)() | Indicates whether the size of the plot area size includes the tick marks, and the axis labels. False specifies that the size shall determine the size of the plot area, the tick marks, and the axis labels. |
| [isResizeShapeToFitText](#isresizeshapetofittext)() | Gets whether a shape should be auto-fit to fully contain the text described within it. Auto-fitting is when text within a shape is scaled in order to contain all the text inside. |
| [isTextWrapped](#istextwrapped)() | Gets a value indicating whether the text is wrapped. |
| [setAutoScaleFont](../../asposecells.api/chartframe/#setautoscalefont)(bool) | True if the text in the object changes font size when the object size changes. The default value is True. |
| [setAutoText](#setautotext)(bool) | Indicates the text is auto generated. |
| [setAutomaticSize](../../asposecells.api/chartframe/#setautomaticsize)(bool) | Indicates whether the chart frame is automatic sized. |
| [setBackground](../../asposecells.api/chartframe/#setbackground)(int) | :deprecated: Use ChartFrame.Area.FillFormat.FillType property instead. |
| [setBackgroundMode](../../asposecells.api/chartframe/#setbackgroundmode)(int) | :deprecated: Use ChartFrame.Area.FillFormat.FillType property instead. |
| [setDeleted](#setdeleted)(bool) | Indicates whether this data label is deleted. |
| [setDirectionType](#setdirectiontype)(int) | Sets the direction of text. See ChartTextDirectionType |
| [setHeight](../../asposecells.api/chartframe/#setheight)(int) | :deprecated: Use ChartFrame.HeightRatioToChart property, instead. |
| [setHeightPixel](../../asposecells.api/chartframe/#setheightpixel)(int) | Sets the height of the frame in units of pixels. |
| [setHeightRatioToChart](../../asposecells.api/chartframe/#setheightratiotochart)(float) | Sets the height of the frame in units of the ratio of the chart area. |
| [setInnerMode](../../asposecells.api/chartframe/#setinnermode)(bool) | Indicates whether the size of the plot area size includes the tick marks, and the axis labels. False specifies that the size shall determine the size of the plot area, the tick marks, and the axis labels. |
| [setLinkedSource](#setlinkedsource)(str) | Sets a reference to the worksheet. |
| [setPositionAuto](../../asposecells.api/chartframe/#setpositionauto)() | Set position of the frame to automatic |
| [setReadingOrder](#setreadingorder)(int) | Represents text reading order. See TextDirectionType |
| [setResizeShapeToFitText](#setresizeshapetofittext)(bool) | Sets whether a shape should be auto-fit to fully contain the text described within it. Auto-fitting is when text within a shape is scaled in order to contain all the text inside. |
| [setRotationAngle](#setrotationangle)(int) | Represents the text rotation angle. |
| [setShadow](../../asposecells.api/chartframe/#setshadow)(bool) | True if the frame has a shadow. |
| [setText](#settext)(str) | Sets the text of a frame's title. |
| [setTextDirection](#settextdirection)(int) | :deprecated: Use ChartTextFrame.ReadingOrder property instead. |
| [setTextHorizontalAlignment](#settexthorizontalalignment)(int) | Sets the text horizontal alignment. See TextAlignmentType |
| [setTextVerticalAlignment](#settextverticalalignment)(int) | Sets the text vertical alignment of text. See TextAlignmentType |
| [setTextWrapped](#settextwrapped)(bool) | Sets a value indicating whether the text is wrapped. |
| [setWidth](../../asposecells.api/chartframe/#setwidth)(int) | :deprecated: Use ChartFrame.WidthRatioToChart property, instead. |
| [setWidthPixel](../../asposecells.api/chartframe/#setwidthpixel)(int) | Sets the width of frame in units of Pixel. |
| [setWidthRatioToChart](../../asposecells.api/chartframe/#setwidthratiotochart)(float) | Sets the width of frame in units of ratio of the chart area. |
| [setX](../../asposecells.api/chartframe/#setx)(int) | :deprecated: Use ChartFrame.XRatioToChart property, instead. |
| [setXPixel](../../asposecells.api/chartframe/#setxpixel)(int) | Sets the x coordinate of the upper left corner in units of Pixel. |
| [setXRatioToChart](../../asposecells.api/chartframe/#setxratiotochart)(float) | Sets the x coordinate of the upper left corner in units of ratio of the chart area. |
| [setY](../../asposecells.api/chartframe/#sety)(int) | :deprecated: Use ChartFrame.YRatioToChart property, instead. |
| [setYPixel](../../asposecells.api/chartframe/#setypixel)(int) | Sets the y coordinate of the upper left corner in units of pixels. |
| [setYRatioToChart](../../asposecells.api/chartframe/#setyratiotochart)(float) | Sets the y coordinate of the upper left corner in units of the ratio of the chart area. |

### characters(int, int) {#characters}

Returns a Characters object that represents a range of characters within the text.

```python
def characters(self, startIndex : int, length : int) -> FontSetting
```

| Parameter | Type | Description |
| --- | --- | --- |
| startIndex | int | The index of the start of the character. |
| length | int | The number of characters. |

**Returns:** Characters object.

### getDirectionType() {#getdirectiontype}

Gets the direction of text. See ChartTextDirectionType

```python
def getDirectionType(self) -> int
```

**Returns:** int

### getLinkedSource() {#getlinkedsource}

Gets a reference to the worksheet.

```python
def getLinkedSource(self) -> str
```

**Returns:** str

### getReadingOrder() {#getreadingorder}

Represents text reading order. See TextDirectionType

```python
def getReadingOrder(self) -> int
```

**Returns:** int

### getRotationAngle() {#getrotationangle}

Represents the text rotation angle.

```python
def getRotationAngle(self) -> int
```

**Returns:** int

### getText() {#gettext}

Gets the text of a frame's title.

```python
def getText(self) -> str
```

**Returns:** str

### getTextDirection() {#gettextdirection}

:deprecated: Use ChartTextFrame.ReadingOrder property instead.

```python
def getTextDirection(self) -> int
```

**Returns:** int

### getTextHorizontalAlignment() {#gettexthorizontalalignment}

Gets the text horizontal alignment. See TextAlignmentType

```python
def getTextHorizontalAlignment(self) -> int
```

**Returns:** int

### getTextVerticalAlignment() {#gettextverticalalignment}

Gets the text vertical alignment of text. See TextAlignmentType

```python
def getTextVerticalAlignment(self) -> int
```

**Returns:** int

### isAutoText() {#isautotext}

Indicates the text is auto generated.

```python
def isAutoText(self) -> bool
```

**Returns:** bool

### isAutomaticRotation() {#isautomaticrotation}

Indicates whether the text of the chart is automatically rotated.

```python
def isAutomaticRotation(self) -> bool
```

**Returns:** bool

### isDeleted() {#isdeleted}

Indicates whether this data label is deleted.

```python
def isDeleted(self) -> bool
```

**Returns:** bool

### isResizeShapeToFitText() {#isresizeshapetofittext}

Gets whether a shape should be auto-fit to fully contain the text described within it. Auto-fitting is when text within a shape is scaled in order to contain all the text inside.

```python
def isResizeShapeToFitText(self) -> bool
```

**Returns:** bool

### isTextWrapped() {#istextwrapped}

Gets a value indicating whether the text is wrapped.

```python
def isTextWrapped(self) -> bool
```

**Returns:** bool

### setAutoText(bool) {#setautotext}

Indicates the text is auto generated.

```python
def setAutoText(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setDeleted(bool) {#setdeleted}

Indicates whether this data label is deleted.

```python
def setDeleted(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setDirectionType(int) {#setdirectiontype}

Sets the direction of text. See ChartTextDirectionType

```python
def setDirectionType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setLinkedSource(str) {#setlinkedsource}

Sets a reference to the worksheet.

```python
def setLinkedSource(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setReadingOrder(int) {#setreadingorder}

Represents text reading order. See TextDirectionType

```python
def setReadingOrder(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setResizeShapeToFitText(bool) {#setresizeshapetofittext}

Sets whether a shape should be auto-fit to fully contain the text described within it. Auto-fitting is when text within a shape is scaled in order to contain all the text inside.

```python
def setResizeShapeToFitText(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setRotationAngle(int) {#setrotationangle}

Represents the text rotation angle.

```python
def setRotationAngle(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setText(str) {#settext}

Sets the text of a frame's title.

```python
def setText(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setTextDirection(int) {#settextdirection}

:deprecated: Use ChartTextFrame.ReadingOrder property instead.

```python
def setTextDirection(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setTextHorizontalAlignment(int) {#settexthorizontalalignment}

Sets the text horizontal alignment. See TextAlignmentType

```python
def setTextHorizontalAlignment(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setTextVerticalAlignment(int) {#settextverticalalignment}

Sets the text vertical alignment of text. See TextAlignmentType

```python
def setTextVerticalAlignment(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setTextWrapped(bool) {#settextwrapped}

Sets a value indicating whether the text is wrapped.

```python
def setTextWrapped(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### See Also

* class [ChartFrame](../chartframe/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

