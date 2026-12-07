---
title: "Axis Class"
linktitle: "Axis"
articleTitle: "Axis"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.Axis class. Encapsulates the object that represents an axis of a chart. From the following codes , you can learn how to set unit, maximum and..."
type: docs
weight: 300
url: "/python-java/asposecells.api/axis/"
keywords: "Axis, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## Axis class

Encapsulates the object that represents an axis of a chart. From the following codes , you can learn how to set unit, maximum and minimum value  of Axis.

```python
class Axis
```

## Methods

| Name | Description |
| --- | --- |
| [getArea](#getarea)() | Gets the Axis.getArea(). |
| [getAxisBetweenCategories](#getaxisbetweencategories)() | Represents if the value axis crosses the category axis between categories. |
| [getAxisLabels](#getaxislabels)() | :deprecated: Use Axis.GetAxisTexts method, instead. |
| [getAxisLine](#getaxisline)() | Gets the appearance of an Axis. |
| [getAxisTexts](#getaxistexts)() | Gets the labels of the axis after call Chart.Calculate() method. |
| [getBaseUnitScale](#getbaseunitscale)() | Represents the base unit scale for the category axis. See TimeUnit |
| [getBins](#getbins)() | Represents bins on a chart(Histogram/Pareto) axis |
| [getCategoryType](#getcategorytype)() | Represents the type of the category axis. See CategoryType |
| [getCrossAt](#getcrossat)() | Represents the point on the value axis where the category axis crosses it. |
| [getCrossType](#getcrosstype)() | Represents the Axis.getCrossType() on the specified axis where the other axis crosses. See CrossType |
| [getCustUnit](#getcustunit)() | :deprecated: Use Axis.CustomUnit property, instead. |
| [getCustomDisplayUnit](#getcustomdisplayunit)() | Specifies a custom value for the display unit. |
| [getCustomUnit](#getcustomunit)() | :deprecated: Use Axis.CustomDisplayUnit property, instead. |
| [getDisplayUnit](#getdisplayunit)() | Represents the unit label for the specified axis. See DisplayUnitType |
| [getDisplayUnitLabel](#getdisplayunitlabel)() | Represents a unit label on an axis in the specified chart. Unit labels are useful for charting large values - for example, in the millions or billions. |
| [getLogBase](#getlogbase)() | Represents the logarithmic base. Default value is 10. |
| [getMajorGridLines](#getmajorgridlines)() | Represents major gridlines on a chart axis. |
| [getMajorTickMark](#getmajortickmark)() | Represents the type of major tick mark for the specified axis. See TickMarkType |
| [getMajorUnit](#getmajorunit)() | Represents the major units for the axis. |
| [getMajorUnitScale](#getmajorunitscale)() | Represents the major unit scale for the category axis. See TimeUnit |
| [getMaxValue](#getmaxvalue)() | Represents the maximum value on the value axis. |
| [getMinValue](#getminvalue)() | Represents the minimum value on the value axis. |
| [getMinorGridLines](#getminorgridlines)() | Represents minor gridlines on a chart axis. |
| [getMinorTickMark](#getminortickmark)() | Represents the type of minor tick mark for the specified axis. See TickMarkType |
| [getMinorUnit](#getminorunit)() | Represents the minor units for the axis. |
| [getMinorUnitScale](#getminorunitscale)() | Represents the major unit scale for the category axis. See TimeUnit |
| [getTickLabelPosition](#getticklabelposition)() | Represents the position of tick-mark labels on the specified axis. See TickLabelPositionType |
| [getTickLabelSpacing](#getticklabelspacing)() | Represents the number of categories or series between tick-mark labels. Applies only to category and series axes. |
| [getTickLabels](#getticklabels)() | Returns a Axis.getTickLabels() object that represents the tick-mark labels for the specified axis. |
| [getTickMarkSpacing](#gettickmarkspacing)() | Returns or sets the number of categories or series between tick marks. Applies only to category and series axes. |
| [getTitle](#gettitle)() | Gets the title of this axis in the chart. |
| [hasMultiLevelLabels](#hasmultilevellabels)() | Indicates whether the labels shall be shown as multi level. |
| [isAutoTickLabelSpacing](#isautoticklabelspacing)() | Indicates whether the spacing of tick label is automatic |
| [isAutomaticMajorUnit](#isautomaticmajorunit)() | Indicates whether the major unit of the axis is automatically assigned. |
| [isAutomaticMaxValue](#isautomaticmaxvalue)() | Indicates whether the max value is automatically assigned. |
| [isAutomaticMinValue](#isautomaticminvalue)() | Indicates whether the min value is automatically assigned. |
| [isAutomaticMinorUnit](#isautomaticminorunit)() | Indicates whether the minor unit of the axis is automatically assigned. |
| [isBaseUnitAuto](#isbaseunitauto)() | Represents whether the base unit is automatic. |
| [isDisplayUnitLabelShown](#isdisplayunitlabelshown)() | Represents if the display unit label is shown on the specified axis. |
| [isLogarithmic](#islogarithmic)() | Represents if the value axis scale type is logarithmic or not. |
| [isPlotOrderReversed](#isplotorderreversed)() | Represents if Microsoft Excel plots data points from last to first. |
| [isVisible](#isvisible)() | Represents if the axis is visible. |
| [setAutoTickLabelSpacing](#setautoticklabelspacing)(bool) | Indicates whether the spacing of tick label is automatic |
| [setAutomaticMajorUnit](#setautomaticmajorunit)(bool) | Indicates whether the major unit of the axis is automatically assigned. |
| [setAutomaticMaxValue](#setautomaticmaxvalue)(bool) | Indicates whether the max value is automatically assigned. |
| [setAutomaticMinValue](#setautomaticminvalue)(bool) | Indicates whether the min value is automatically assigned. |
| [setAutomaticMinorUnit](#setautomaticminorunit)(bool) | Indicates whether the minor unit of the axis is automatically assigned. |
| [setAxisBetweenCategories](#setaxisbetweencategories)(bool) | Represents if the value axis crosses the category axis between categories. |
| [setBaseUnitAuto](#setbaseunitauto)(bool) | Represents whether the base unit is automatic. |
| [setBaseUnitScale](#setbaseunitscale)(int) | Represents the base unit scale for the category axis. See TimeUnit |
| [setCategoryType](#setcategorytype)(int) | Represents the type of the category axis. See CategoryType |
| [setCrossAt](#setcrossat)(float) | Represents the point on the value axis where the category axis crosses it. |
| [setCrossType](#setcrosstype)(int) | Represents the Axis.getCrossType() on the specified axis where the other axis crosses. See CrossType |
| [setCustUnit](#setcustunit)(int) | :deprecated: Use Axis.CustomUnit property, instead. |
| [setCustomDisplayUnit](#setcustomdisplayunit)(float) | Specifies a custom value for the display unit. |
| [setCustomUnit](#setcustomunit)(int) | :deprecated: Use Axis.CustomDisplayUnit property, instead. |
| [setDisplayUnit](#setdisplayunit)(int) | Represents the unit label for the specified axis. See DisplayUnitType |
| [setDisplayUnitLabelShown](#setdisplayunitlabelshown)(bool) | Represents if the display unit label is shown on the specified axis. |
| [setHasMultiLevelLabels](#sethasmultilevellabels)(bool) | Indicates whether the labels shall be shown as multi level. |
| [setLogBase](#setlogbase)(float) | Represents the logarithmic base. Default value is 10. |
| [setLogarithmic](#setlogarithmic)(bool) | Represents if the value axis scale type is logarithmic or not. |
| [setMajorTickMark](#setmajortickmark)(int) | Represents the type of major tick mark for the specified axis. See TickMarkType |
| [setMajorUnit](#setmajorunit)(float) | Represents the major units for the axis. |
| [setMajorUnitScale](#setmajorunitscale)(int) | Represents the major unit scale for the category axis. See TimeUnit |
| [setMaxValue](#setmaxvalue)(Any) | Represents the maximum value on the value axis. |
| [setMinValue](#setminvalue)(Any) | Represents the minimum value on the value axis. |
| [setMinorTickMark](#setminortickmark)(int) | Represents the type of minor tick mark for the specified axis. See TickMarkType |
| [setMinorUnit](#setminorunit)(float) | Represents the minor units for the axis. |
| [setMinorUnitScale](#setminorunitscale)(int) | Represents the major unit scale for the category axis. See TimeUnit |
| [setPlotOrderReversed](#setplotorderreversed)(bool) | Represents if Microsoft Excel plots data points from last to first. |
| [setTickLabelPosition](#setticklabelposition)(int) | Represents the position of tick-mark labels on the specified axis. See TickLabelPositionType |
| [setTickLabelSpacing](#setticklabelspacing)(int) | Represents the number of categories or series between tick-mark labels. Applies only to category and series axes. |
| [setTickMarkSpacing](#settickmarkspacing)(int) | Returns or sets the number of categories or series between tick marks. Applies only to category and series axes. |
| [setVisible](#setvisible)(bool) | Represents if the axis is visible. |

### getArea() {#getarea}

Gets the Axis.getArea().

```python
def getArea(self) -> Area
```

**Returns:** [Area](../../../asposecells.api/area/)

### getAxisBetweenCategories() {#getaxisbetweencategories}

Represents if the value axis crosses the category axis between categories.

```python
def getAxisBetweenCategories(self) -> bool
```

**Returns:** bool

### getAxisLabels() {#getaxislabels}

:deprecated: Use Axis.GetAxisTexts method, instead.

```python
def getAxisLabels(self) -> list[Any]
```

**Returns:** list[Any]

### getAxisLine() {#getaxisline}

Gets the appearance of an Axis.

```python
def getAxisLine(self) -> Line
```

**Returns:** [Line](../../../asposecells.api/line/)

### getAxisTexts() {#getaxistexts}

Gets the labels of the axis after call Chart.Calculate() method.

```python
def getAxisTexts(self) -> list[str]
```

**Returns:** list[str]

### getBaseUnitScale() {#getbaseunitscale}

Represents the base unit scale for the category axis. See TimeUnit

```python
def getBaseUnitScale(self) -> int
```

**Returns:** int

### getBins() {#getbins}

Represents bins on a chart(Histogram/Pareto) axis

```python
def getBins(self) -> AxisBins
```

**Returns:** [AxisBins](../../../asposecells.api/axisbins/)

### getCategoryType() {#getcategorytype}

Represents the type of the category axis. See CategoryType

```python
def getCategoryType(self) -> int
```

**Returns:** int

### getCrossAt() {#getcrossat}

Represents the point on the value axis where the category axis crosses it.

```python
def getCrossAt(self) -> float
```

**Returns:** float

### getCrossType() {#getcrosstype}

Represents the Axis.getCrossType() on the specified axis where the other axis crosses. See CrossType

```python
def getCrossType(self) -> int
```

**Returns:** int

### getCustUnit() {#getcustunit}

:deprecated: Use Axis.CustomUnit property, instead.

```python
def getCustUnit(self) -> int
```

**Returns:** int

### getCustomDisplayUnit() {#getcustomdisplayunit}

Specifies a custom value for the display unit.

```python
def getCustomDisplayUnit(self) -> float
```

**Returns:** float

### getCustomUnit() {#getcustomunit}

:deprecated: Use Axis.CustomDisplayUnit property, instead.

```python
def getCustomUnit(self) -> int
```

**Returns:** int

### getDisplayUnit() {#getdisplayunit}

Represents the unit label for the specified axis. See DisplayUnitType

```python
def getDisplayUnit(self) -> int
```

**Returns:** int

### getDisplayUnitLabel() {#getdisplayunitlabel}

Represents a unit label on an axis in the specified chart. Unit labels are useful for charting large values - for example, in the millions or billions.

```python
def getDisplayUnitLabel(self) -> DisplayUnitLabel
```

**Returns:** [DisplayUnitLabel](../../../asposecells.api/displayunitlabel/)

### getLogBase() {#getlogbase}

Represents the logarithmic base. Default value is 10.

```python
def getLogBase(self) -> float
```

**Returns:** float

### getMajorGridLines() {#getmajorgridlines}

Represents major gridlines on a chart axis.

```python
def getMajorGridLines(self) -> Line
```

**Returns:** [Line](../../../asposecells.api/line/)

### getMajorTickMark() {#getmajortickmark}

Represents the type of major tick mark for the specified axis. See TickMarkType

```python
def getMajorTickMark(self) -> int
```

**Returns:** int

### getMajorUnit() {#getmajorunit}

Represents the major units for the axis.

```python
def getMajorUnit(self) -> float
```

**Returns:** float

### getMajorUnitScale() {#getmajorunitscale}

Represents the major unit scale for the category axis. See TimeUnit

```python
def getMajorUnitScale(self) -> int
```

**Returns:** int

### getMaxValue() {#getmaxvalue}

Represents the maximum value on the value axis.

```python
def getMaxValue(self) -> Any
```

**Returns:** Any

### getMinValue() {#getminvalue}

Represents the minimum value on the value axis.

```python
def getMinValue(self) -> Any
```

**Returns:** Any

### getMinorGridLines() {#getminorgridlines}

Represents minor gridlines on a chart axis.

```python
def getMinorGridLines(self) -> Line
```

**Returns:** [Line](../../../asposecells.api/line/)

### getMinorTickMark() {#getminortickmark}

Represents the type of minor tick mark for the specified axis. See TickMarkType

```python
def getMinorTickMark(self) -> int
```

**Returns:** int

### getMinorUnit() {#getminorunit}

Represents the minor units for the axis.

```python
def getMinorUnit(self) -> float
```

**Returns:** float

### getMinorUnitScale() {#getminorunitscale}

Represents the major unit scale for the category axis. See TimeUnit

```python
def getMinorUnitScale(self) -> int
```

**Returns:** int

### getTickLabelPosition() {#getticklabelposition}

Represents the position of tick-mark labels on the specified axis. See TickLabelPositionType

```python
def getTickLabelPosition(self) -> int
```

**Returns:** int

### getTickLabelSpacing() {#getticklabelspacing}

Represents the number of categories or series between tick-mark labels. Applies only to category and series axes.

```python
def getTickLabelSpacing(self) -> int
```

**Returns:** int

### getTickLabels() {#getticklabels}

Returns a Axis.getTickLabels() object that represents the tick-mark labels for the specified axis.

```python
def getTickLabels(self) -> TickLabels
```

**Returns:** [TickLabels](../../../asposecells.api/ticklabels/)

### getTickMarkSpacing() {#gettickmarkspacing}

Returns or sets the number of categories or series between tick marks. Applies only to category and series axes.

```python
def getTickMarkSpacing(self) -> int
```

**Returns:** int

### getTitle() {#gettitle}

Gets the title of this axis in the chart.

```python
def getTitle(self) -> Title
```

**Returns:** [Title](../../../asposecells.api/title/)

### hasMultiLevelLabels() {#hasmultilevellabels}

Indicates whether the labels shall be shown as multi level.

```python
def hasMultiLevelLabels(self) -> bool
```

**Returns:** bool

### isAutoTickLabelSpacing() {#isautoticklabelspacing}

Indicates whether the spacing of tick label is automatic

```python
def isAutoTickLabelSpacing(self) -> bool
```

**Returns:** bool

### isAutomaticMajorUnit() {#isautomaticmajorunit}

Indicates whether the major unit of the axis is automatically assigned.

```python
def isAutomaticMajorUnit(self) -> bool
```

**Returns:** bool

### isAutomaticMaxValue() {#isautomaticmaxvalue}

Indicates whether the max value is automatically assigned.

```python
def isAutomaticMaxValue(self) -> bool
```

**Returns:** bool

### isAutomaticMinValue() {#isautomaticminvalue}

Indicates whether the min value is automatically assigned.

```python
def isAutomaticMinValue(self) -> bool
```

**Returns:** bool

### isAutomaticMinorUnit() {#isautomaticminorunit}

Indicates whether the minor unit of the axis is automatically assigned.

```python
def isAutomaticMinorUnit(self) -> bool
```

**Returns:** bool

### isBaseUnitAuto() {#isbaseunitauto}

Represents whether the base unit is automatic.

```python
def isBaseUnitAuto(self) -> bool
```

**Returns:** bool

### isDisplayUnitLabelShown() {#isdisplayunitlabelshown}

Represents if the display unit label is shown on the specified axis.

```python
def isDisplayUnitLabelShown(self) -> bool
```

**Returns:** bool

### isLogarithmic() {#islogarithmic}

Represents if the value axis scale type is logarithmic or not.

```python
def isLogarithmic(self) -> bool
```

**Returns:** bool

### isPlotOrderReversed() {#isplotorderreversed}

Represents if Microsoft Excel plots data points from last to first.

```python
def isPlotOrderReversed(self) -> bool
```

**Returns:** bool

### isVisible() {#isvisible}

Represents if the axis is visible.

```python
def isVisible(self) -> bool
```

**Returns:** bool

### setAutoTickLabelSpacing(bool) {#setautoticklabelspacing}

Indicates whether the spacing of tick label is automatic

```python
def setAutoTickLabelSpacing(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setAutomaticMajorUnit(bool) {#setautomaticmajorunit}

Indicates whether the major unit of the axis is automatically assigned.

```python
def setAutomaticMajorUnit(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setAutomaticMaxValue(bool) {#setautomaticmaxvalue}

Indicates whether the max value is automatically assigned.

```python
def setAutomaticMaxValue(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setAutomaticMinValue(bool) {#setautomaticminvalue}

Indicates whether the min value is automatically assigned.

```python
def setAutomaticMinValue(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setAutomaticMinorUnit(bool) {#setautomaticminorunit}

Indicates whether the minor unit of the axis is automatically assigned.

```python
def setAutomaticMinorUnit(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setAxisBetweenCategories(bool) {#setaxisbetweencategories}

Represents if the value axis crosses the category axis between categories.

```python
def setAxisBetweenCategories(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setBaseUnitAuto(bool) {#setbaseunitauto}

Represents whether the base unit is automatic.

```python
def setBaseUnitAuto(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setBaseUnitScale(int) {#setbaseunitscale}

Represents the base unit scale for the category axis. See TimeUnit

```python
def setBaseUnitScale(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setCategoryType(int) {#setcategorytype}

Represents the type of the category axis. See CategoryType

```python
def setCategoryType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setCrossAt(float) {#setcrossat}

Represents the point on the value axis where the category axis crosses it.

```python
def setCrossAt(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setCrossType(int) {#setcrosstype}

Represents the Axis.getCrossType() on the specified axis where the other axis crosses. See CrossType

```python
def setCrossType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setCustUnit(int) {#setcustunit}

:deprecated: Use Axis.CustomUnit property, instead.

```python
def setCustUnit(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setCustomDisplayUnit(float) {#setcustomdisplayunit}

Specifies a custom value for the display unit.

```python
def setCustomDisplayUnit(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setCustomUnit(int) {#setcustomunit}

:deprecated: Use Axis.CustomDisplayUnit property, instead.

```python
def setCustomUnit(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setDisplayUnit(int) {#setdisplayunit}

Represents the unit label for the specified axis. See DisplayUnitType

```python
def setDisplayUnit(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setDisplayUnitLabelShown(bool) {#setdisplayunitlabelshown}

Represents if the display unit label is shown on the specified axis.

```python
def setDisplayUnitLabelShown(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setHasMultiLevelLabels(bool) {#sethasmultilevellabels}

Indicates whether the labels shall be shown as multi level.

```python
def setHasMultiLevelLabels(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setLogBase(float) {#setlogbase}

Represents the logarithmic base. Default value is 10.

```python
def setLogBase(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setLogarithmic(bool) {#setlogarithmic}

Represents if the value axis scale type is logarithmic or not.

```python
def setLogarithmic(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setMajorTickMark(int) {#setmajortickmark}

Represents the type of major tick mark for the specified axis. See TickMarkType

```python
def setMajorTickMark(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setMajorUnit(float) {#setmajorunit}

Represents the major units for the axis.

```python
def setMajorUnit(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setMajorUnitScale(int) {#setmajorunitscale}

Represents the major unit scale for the category axis. See TimeUnit

```python
def setMajorUnitScale(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setMaxValue(Any) {#setmaxvalue}

Represents the maximum value on the value axis.

```python
def setMaxValue(self, value : Any) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Any |  |

**Returns:** None

### setMinValue(Any) {#setminvalue}

Represents the minimum value on the value axis.

```python
def setMinValue(self, value : Any) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Any |  |

**Returns:** None

### setMinorTickMark(int) {#setminortickmark}

Represents the type of minor tick mark for the specified axis. See TickMarkType

```python
def setMinorTickMark(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setMinorUnit(float) {#setminorunit}

Represents the minor units for the axis.

```python
def setMinorUnit(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setMinorUnitScale(int) {#setminorunitscale}

Represents the major unit scale for the category axis. See TimeUnit

```python
def setMinorUnitScale(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setPlotOrderReversed(bool) {#setplotorderreversed}

Represents if Microsoft Excel plots data points from last to first.

```python
def setPlotOrderReversed(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setTickLabelPosition(int) {#setticklabelposition}

Represents the position of tick-mark labels on the specified axis. See TickLabelPositionType

```python
def setTickLabelPosition(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setTickLabelSpacing(int) {#setticklabelspacing}

Represents the number of categories or series between tick-mark labels. Applies only to category and series axes.

```python
def setTickLabelSpacing(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setTickMarkSpacing(int) {#settickmarkspacing}

Returns or sets the number of categories or series between tick marks. Applies only to category and series axes.

```python
def setTickMarkSpacing(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setVisible(bool) {#setvisible}

Represents if the axis is visible.

```python
def setVisible(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

