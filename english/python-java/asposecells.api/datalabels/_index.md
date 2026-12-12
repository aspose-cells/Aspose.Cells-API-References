---
title: "DataLabels Class"
linktitle: "DataLabels"
articleTitle: "DataLabels"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.DataLabels class. Encapsulates a collection of all the DataLabel objects for the specified Series."
type: docs
weight: 1660
url: "/python-java/asposecells.api/datalabels/"
keywords: "DataLabels, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## DataLabels class

Encapsulates a collection of all the DataLabel objects for the specified [Series](../series/).

```python
class DataLabels : ChartTextFrame
```

## Methods

| Name | Description |
| --- | --- |
| [applyFont](#applyfont)() | Apply the font of the datalabels to all child nodes. |
| [characters](../../asposecells.api/charttextframe/#characters)(int, int) | Returns a Characters object that represents a range of characters within the text. |
| [getArea](#getarea)() | Gets the DataLabels.getArea(). |
| [getAutoScaleFont](../../asposecells.api/chartframe/#getautoscalefont)() | True if the text in the object changes font size when the object size changes. The default value is True. |
| [getBackground](../../asposecells.api/chartframe/#getbackground)() | :deprecated: Use ChartFrame.Area.FillFormat.FillType property instead. |
| [getBackgroundMode](#getbackgroundmode)() | Gets the display mode of the background See BackgroundMode |
| [getBorder](#getborder)() | Gets the Line. |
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
| [getFont](#getfont)() | Gets the font of the DataLabels; |
| [getHeight](../../asposecells.api/chartframe/#getheight)() | :deprecated: Use ChartFrame.HeightRatioToChart property, instead. |
| [getHeightPixel](../../asposecells.api/chartframe/#getheightpixel)() | Gets the height of the frame in units of pixels. |
| [getHeightRatioToChart](../../asposecells.api/chartframe/#getheightratiotochart)() | Gets the height of the frame in units of the ratio of the chart area. |
| [getLinkedSource](../../asposecells.api/charttextframe/#getlinkedsource)() | Gets a reference to the worksheet. |
| [getNumber](#getnumber)() | Gets the built-in number format. |
| [getNumberFormat](#getnumberformat)() | Represents the format string for the DataLabels object. |
| [getNumberFormatLinked](#getnumberformatlinked)() | True if the number format is linked to the cells (so that the number format changes in the labels when it changes in the cells). |
| [getPosition](#getposition)() | Represents the position of the data label. See LabelPositionType |
| [getReadingOrder](../../asposecells.api/charttextframe/#getreadingorder)() | Represents text reading order. See TextDirectionType |
| [getRotationAngle](../../asposecells.api/charttextframe/#getrotationangle)() | Represents the text rotation angle. |
| [getSeparatorType](#getseparatortype)() | Gets the separator type used for the data labels on a chart. See DataLabelsSeparatorType |
| [getSeparatorValue](#getseparatorvalue)() | Gets the separator value used for the data labels on a chart. |
| [getShadow](../../asposecells.api/chartframe/#getshadow)() | True if the frame has a shadow. |
| [getShapeProperties](../../asposecells.api/chartframe/#getshapeproperties)() | Gets the ChartFrame.getShapeProperties() object. |
| [getShapeType](#getshapetype)() | Gets shape type of data label. See DataLabelShapeType |
| [getShowBubbleSize](#getshowbubblesize)() | Represents a specified chart's data label percentage value display behavior. True displays the percentage value. False hides the percentage value. |
| [getShowCategoryName](#getshowcategoryname)() | Represents a specified chart's data label category name display behavior.True to display the category name for the data labels on a chart. False to hide. |
| [getShowCellRange](#getshowcellrange)() | Indicates whether to show cell range as the data labels. |
| [getShowLegendKey](#getshowlegendkey)() | Represents a specified chart's data label legend key display behavior. True if the data label legend key is visible. |
| [getShowPercentage](#getshowpercentage)() | Represents a specified chart's data label percentage value display behavior. True displays the percentage value. False to hide. |
| [getShowSeriesName](#getshowseriesname)() | Indicates whether the series name displays on the data labels on a chart. True to show the series name. False to hide. |
| [getShowValue](#getshowvalue)() | Represents a specified chart's data label values display behavior. True displays the values. False to hide. |
| [getText](#gettext)() | Gets the text of the data label. |
| [getTextDirection](../../asposecells.api/charttextframe/#gettextdirection)() | :deprecated: Use ChartTextFrame.ReadingOrder property instead. |
| [getTextFont](../../asposecells.api/chartframe/#gettextfont)() | :deprecated: Use ChartFrame.Font property instead. |
| [getTextHorizontalAlignment](../../asposecells.api/charttextframe/#gettexthorizontalalignment)() | Gets the text horizontal alignment. See TextAlignmentType |
| [getTextOptions](../../asposecells.api/chartframe/#gettextoptions)() | Gets the options of the text. |
| [getTextVerticalAlignment](../../asposecells.api/charttextframe/#gettextverticalalignment)() | Gets the text vertical alignment of text. See TextAlignmentType |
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
| [isAutomaticRotation](../../asposecells.api/charttextframe/#isautomaticrotation)() | Indicates whether the text of the chart is automatically rotated. |
| [isAutomaticSize](../../asposecells.api/chartframe/#isautomaticsize)() | Indicates whether the chart frame is automatic sized. |
| [isDefaultPosBeSet](../../asposecells.api/chartframe/#isdefaultposbeset)() | Indicates whether the default position (DefaultX, DefaultY, DefaultWidth and DefaultHeight) is set. |
| [isDeleted](../../asposecells.api/charttextframe/#isdeleted)() | Indicates whether this data label is deleted. |
| [isInnerMode](../../asposecells.api/chartframe/#isinnermode)() | Indicates whether the size of the plot area size includes the tick marks, and the axis labels. False specifies that the size shall determine the size of the plot area, the tick marks, and the axis labels. |
| [isNeverOverlap](#isneveroverlap)() | Indicates whether Datalabels never overlap when performing a Pie Chart to image. |
| [isResizeShapeToFitText](../../asposecells.api/charttextframe/#isresizeshapetofittext)() | Gets whether a shape should be auto-fit to fully contain the text described within it. Auto-fitting is when text within a shape is scaled in order to contain all the text inside. |
| [isTextWrapped](#istextwrapped)() | Gets a value indicating whether the text is wrapped. |
| [setAutoScaleFont](../../asposecells.api/chartframe/#setautoscalefont)(bool) | True if the text in the object changes font size when the object size changes. The default value is True. |
| [setAutoText](#setautotext)(bool) | Indicates the text is auto generated. |
| [setAutomaticSize](../../asposecells.api/chartframe/#setautomaticsize)(bool) | Indicates whether the chart frame is automatic sized. |
| [setBackground](../../asposecells.api/chartframe/#setbackground)(int) | :deprecated: Use ChartFrame.Area.FillFormat.FillType property instead. |
| [setBackgroundMode](#setbackgroundmode)(int) | Sets the display mode of the background See BackgroundMode |
| [setDeleted](../../asposecells.api/charttextframe/#setdeleted)(bool) | Indicates whether this data label is deleted. |
| [setDirectionType](#setdirectiontype)(int) | Sets the direction of text. See ChartTextDirectionType |
| [setHeight](../../asposecells.api/chartframe/#setheight)(int) | :deprecated: Use ChartFrame.HeightRatioToChart property, instead. |
| [setHeightPixel](../../asposecells.api/chartframe/#setheightpixel)(int) | Sets the height of the frame in units of pixels. |
| [setHeightRatioToChart](../../asposecells.api/chartframe/#setheightratiotochart)(float) | Sets the height of the frame in units of the ratio of the chart area. |
| [setInnerMode](../../asposecells.api/chartframe/#setinnermode)(bool) | Indicates whether the size of the plot area size includes the tick marks, and the axis labels. False specifies that the size shall determine the size of the plot area, the tick marks, and the axis labels. |
| [setLinkedSource](../../asposecells.api/charttextframe/#setlinkedsource)(str) | Sets a reference to the worksheet. |
| [setNeverOverlap](#setneveroverlap)(bool) | Indicates whether Datalabels never overlap when performing a Pie Chart to image. |
| [setNumber](#setnumber)(int) | Sets the built-in number format. |
| [setNumberFormat](#setnumberformat)(str) | Represents the format string for the DataLabels object. |
| [setNumberFormatLinked](#setnumberformatlinked)(bool) | True if the number format is linked to the cells (so that the number format changes in the labels when it changes in the cells). |
| [setPosition](#setposition)(int) | Represents the position of the data label. See LabelPositionType |
| [setPositionAuto](../../asposecells.api/chartframe/#setpositionauto)() | Set position of the frame to automatic |
| [setReadingOrder](../../asposecells.api/charttextframe/#setreadingorder)(int) | Represents text reading order. See TextDirectionType |
| [setResizeShapeToFitText](../../asposecells.api/charttextframe/#setresizeshapetofittext)(bool) | Sets whether a shape should be auto-fit to fully contain the text described within it. Auto-fitting is when text within a shape is scaled in order to contain all the text inside. |
| [setRotationAngle](../../asposecells.api/charttextframe/#setrotationangle)(int) | Represents the text rotation angle. |
| [setSeparatorType](#setseparatortype)(int) | Sets the separator type used for the data labels on a chart. See DataLabelsSeparatorType |
| [setSeparatorValue](#setseparatorvalue)(str) | Sets the separator value used for the data labels on a chart. |
| [setShadow](../../asposecells.api/chartframe/#setshadow)(bool) | True if the frame has a shadow. |
| [setShapeType](#setshapetype)(int) | Sets shape type of data label. See DataLabelShapeType |
| [setShowBubbleSize](#setshowbubblesize)(bool) | Represents a specified chart's data label percentage value display behavior. True displays the percentage value. False hides the percentage value. |
| [setShowCategoryName](#setshowcategoryname)(bool) | Represents a specified chart's data label category name display behavior.True to display the category name for the data labels on a chart. False to hide. |
| [setShowCellRange](#setshowcellrange)(bool) | Indicates whether to show cell range as the data labels. |
| [setShowLegendKey](#setshowlegendkey)(bool) | Represents a specified chart's data label legend key display behavior. True if the data label legend key is visible. |
| [setShowPercentage](#setshowpercentage)(bool) | Represents a specified chart's data label percentage value display behavior. True displays the percentage value. False to hide. |
| [setShowSeriesName](#setshowseriesname)(bool) | Indicates whether the series name displays on the data labels on a chart. True to show the series name. False to hide. |
| [setShowValue](#setshowvalue)(bool) | Represents a specified chart's data label values display behavior. True displays the values. False to hide. |
| [setText](#settext)(str) | Sets the text of the data label. |
| [setTextDirection](../../asposecells.api/charttextframe/#settextdirection)(int) | :deprecated: Use ChartTextFrame.ReadingOrder property instead. |
| [setTextHorizontalAlignment](../../asposecells.api/charttextframe/#settexthorizontalalignment)(int) | Sets the text horizontal alignment. See TextAlignmentType |
| [setTextVerticalAlignment](../../asposecells.api/charttextframe/#settextverticalalignment)(int) | Sets the text vertical alignment of text. See TextAlignmentType |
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

### applyFont() {#applyfont}

Apply the font of the datalabels to all child nodes.

```python
def applyFont(self) -> None
```

**Returns:** None

### getArea() {#getarea}

Gets the DataLabels.getArea().

```python
def getArea(self) -> Area
```

**Returns:** [Area](../../../asposecells.api/area/)

### getBackgroundMode() {#getbackgroundmode}

Gets the display mode of the background See BackgroundMode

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

### getDirectionType() {#getdirectiontype}

Gets the direction of text. See ChartTextDirectionType

```python
def getDirectionType(self) -> int
```

**Returns:** int

### getFont() {#getfont}

Gets the font of the DataLabels;

```python
def getFont(self) -> Font
```

**Returns:** [Font](../../../asposecells.api/font/)

### getNumber() {#getnumber}

Gets the built-in number format.

```python
def getNumber(self) -> int
```

**Returns:** int

### getNumberFormat() {#getnumberformat}

Represents the format string for the DataLabels object.

```python
def getNumberFormat(self) -> str
```

**Returns:** str

### getNumberFormatLinked() {#getnumberformatlinked}

True if the number format is linked to the cells (so that the number format changes in the labels when it changes in the cells).

```python
def getNumberFormatLinked(self) -> bool
```

**Returns:** bool

### getPosition() {#getposition}

Represents the position of the data label. See LabelPositionType

```python
def getPosition(self) -> int
```

**Returns:** int

### getSeparatorType() {#getseparatortype}

Gets the separator type used for the data labels on a chart. See DataLabelsSeparatorType

```python
def getSeparatorType(self) -> int
```

**Returns:** int

### getSeparatorValue() {#getseparatorvalue}

Gets the separator value used for the data labels on a chart.

```python
def getSeparatorValue(self) -> str
```

**Returns:** str

### getShapeType() {#getshapetype}

Gets shape type of data label. See DataLabelShapeType

```python
def getShapeType(self) -> int
```

**Returns:** int

### getShowBubbleSize() {#getshowbubblesize}

Represents a specified chart's data label percentage value display behavior. True displays the percentage value. False hides the percentage value.

```python
def getShowBubbleSize(self) -> bool
```

**Returns:** bool

### getShowCategoryName() {#getshowcategoryname}

Represents a specified chart's data label category name display behavior.True to display the category name for the data labels on a chart. False to hide.

```python
def getShowCategoryName(self) -> bool
```

**Returns:** bool

### getShowCellRange() {#getshowcellrange}

Indicates whether to show cell range as the data labels.

```python
def getShowCellRange(self) -> bool
```

**Returns:** bool

### getShowLegendKey() {#getshowlegendkey}

Represents a specified chart's data label legend key display behavior. True if the data label legend key is visible.

```python
def getShowLegendKey(self) -> bool
```

**Returns:** bool

### getShowPercentage() {#getshowpercentage}

Represents a specified chart's data label percentage value display behavior. True displays the percentage value. False to hide.

```python
def getShowPercentage(self) -> bool
```

**Returns:** bool

### getShowSeriesName() {#getshowseriesname}

Indicates whether the series name displays on the data labels on a chart. True to show the series name. False to hide.

```python
def getShowSeriesName(self) -> bool
```

**Returns:** bool

### getShowValue() {#getshowvalue}

Represents a specified chart's data label values display behavior. True displays the values. False to hide.

```python
def getShowValue(self) -> bool
```

**Returns:** bool

### getText() {#gettext}

Gets the text of the data label.

```python
def getText(self) -> str
```

**Returns:** str

### isAutoText() {#isautotext}

Indicates the text is auto generated.

```python
def isAutoText(self) -> bool
```

**Returns:** bool

### isNeverOverlap() {#isneveroverlap}

Indicates whether Datalabels never overlap when performing a Pie Chart to image.

```python
def isNeverOverlap(self) -> bool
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

### setBackgroundMode(int) {#setbackgroundmode}

Sets the display mode of the background See BackgroundMode

```python
def setBackgroundMode(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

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

### setNeverOverlap(bool) {#setneveroverlap}

Indicates whether Datalabels never overlap when performing a Pie Chart to image.

```python
def setNeverOverlap(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setNumber(int) {#setnumber}

Sets the built-in number format.

```python
def setNumber(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setNumberFormat(str) {#setnumberformat}

Represents the format string for the DataLabels object.

```python
def setNumberFormat(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setNumberFormatLinked(bool) {#setnumberformatlinked}

True if the number format is linked to the cells (so that the number format changes in the labels when it changes in the cells).

```python
def setNumberFormatLinked(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setPosition(int) {#setposition}

Represents the position of the data label. See LabelPositionType

```python
def setPosition(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setSeparatorType(int) {#setseparatortype}

Sets the separator type used for the data labels on a chart. See DataLabelsSeparatorType

```python
def setSeparatorType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setSeparatorValue(str) {#setseparatorvalue}

Sets the separator value used for the data labels on a chart.

```python
def setSeparatorValue(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setShapeType(int) {#setshapetype}

Sets shape type of data label. See DataLabelShapeType

```python
def setShapeType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setShowBubbleSize(bool) {#setshowbubblesize}

Represents a specified chart's data label percentage value display behavior. True displays the percentage value. False hides the percentage value.

```python
def setShowBubbleSize(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setShowCategoryName(bool) {#setshowcategoryname}

Represents a specified chart's data label category name display behavior.True to display the category name for the data labels on a chart. False to hide.

```python
def setShowCategoryName(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setShowCellRange(bool) {#setshowcellrange}

Indicates whether to show cell range as the data labels.

```python
def setShowCellRange(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setShowLegendKey(bool) {#setshowlegendkey}

Represents a specified chart's data label legend key display behavior. True if the data label legend key is visible.

```python
def setShowLegendKey(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setShowPercentage(bool) {#setshowpercentage}

Represents a specified chart's data label percentage value display behavior. True displays the percentage value. False to hide.

```python
def setShowPercentage(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setShowSeriesName(bool) {#setshowseriesname}

Indicates whether the series name displays on the data labels on a chart. True to show the series name. False to hide.

```python
def setShowSeriesName(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setShowValue(bool) {#setshowvalue}

Represents a specified chart's data label values display behavior. True displays the values. False to hide.

```python
def setShowValue(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setText(str) {#settext}

Sets the text of the data label.

```python
def setText(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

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

* class [ChartTextFrame](../charttextframe/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

