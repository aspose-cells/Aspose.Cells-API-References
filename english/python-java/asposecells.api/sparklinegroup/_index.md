---
title: "SparklineGroup Class"
linktitle: "SparklineGroup"
articleTitle: "SparklineGroup"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.SparklineGroup class. Sparkline is organized into a sparkline group. A SparklineGroup contains a variable number of sparkline items. A sparkl..."
type: docs
weight: 6890
url: "/python-java/asposecells.api/sparklinegroup/"
keywords: "SparklineGroup, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## SparklineGroup class

[Sparkline](../sparkline/) is organized into a sparkline group. A SparklineGroup contains a variable number of sparkline items. A sparkline group specifies the type, display settings and axis settings for the sparklines.

```python
class SparklineGroup
```

## Methods

| Name | Description |
| --- | --- |
| [getDisplayHidden](#getdisplayhidden)() | Indicates whether to show data in hidden rows and columns. |
| [getFirstPointColor](#getfirstpointcolor)() | Gets the color of the first point of data in the sparkline group. |
| [getHighPointColor](#gethighpointcolor)() | Gets the color of the highest points of data in the sparkline group. |
| [getHorizontalAxisColor](#gethorizontalaxiscolor)() | Gets the color of the horizontal axis in the sparkline group. |
| [getHorizontalAxisDateRange](#gethorizontalaxisdaterange)() | Represents the range that contains the date values for the sparkline data. |
| [getLastPointColor](#getlastpointcolor)() | Gets the color of the last point of data in the sparkline group. |
| [getLineWeight](#getlineweight)() | Gets the line weight in each line sparkline in the sparkline group, in the unit of points. |
| [getLowPointColor](#getlowpointcolor)() | Gets the color of the lowest points of data in the sparkline group. |
| [getMarkersColor](#getmarkerscolor)() | Gets the color of points in each line sparkline in the sparkline group. |
| [getNegativePointsColor](#getnegativepointscolor)() | Gets the color of the negative values on the sparkline group. |
| [getPlotEmptyCellsType](#getplotemptycellstype)() | Indicates how to plot empty cells. See PlotEmptyCellsType |
| [getPlotRightToLeft](#getplotrighttoleft)() | Indicates whether the plot data is right to left. |
| [getPresetStyle](#getpresetstyle)() | Gets the preset style type of the sparkline group. See SparklinePresetStyleType |
| [getSeriesColor](#getseriescolor)() | Gets the color of the sparklines in the sparkline group. |
| [getShowFirstPoint](#getshowfirstpoint)() | Indicates whether to highlight the first point of data in the sparkline group. |
| [getShowHighPoint](#getshowhighpoint)() | Indicates whether to highlight the highest points of data in the sparkline group. |
| [getShowHorizontalAxis](#getshowhorizontalaxis)() | Indicates whether to show the sparkline horizontal axis. The horizontal axis appears if the sparkline has data that crosses the zero axis. |
| [getShowLastPoint](#getshowlastpoint)() | Indicates whether to highlight the last point of data in the sparkline group. |
| [getShowLowPoint](#getshowlowpoint)() | Indicates whether to highlight the lowest points of data in the sparkline group. |
| [getShowMarkers](#getshowmarkers)() | Indicates whether to highlight each point in each line sparkline in the sparkline group. |
| [getShowNegativePoints](#getshownegativepoints)() | Indicates whether to highlight the negative values on the sparkline group with a different color or marker. |
| [getSparklineCollection](#getsparklinecollection)() | :deprecated: Use SparklineGroup.Sparklines property instead. |
| [getSparklines](#getsparklines)() | Gets the collection of Sparkline object. |
| [getType](#gettype)() | Indicates the sparkline type of the sparkline group. See SparklineType |
| [getVerticalAxisMaxValue](#getverticalaxismaxvalue)() | Gets the custom maximum value for the vertical axis. |
| [getVerticalAxisMaxValueType](#getverticalaxismaxvaluetype)() | Represents the vertical axis maximum value type. See SparklineAxisMinMaxType |
| [getVerticalAxisMinValue](#getverticalaxisminvalue)() | Gets the custom minimum value for the vertical axis. |
| [getVerticalAxisMinValueType](#getverticalaxisminvaluetype)() | Represents the vertical axis minimum value type. See SparklineAxisMinMaxType |
| [resetRanges](#resetranges)(str, bool, CellArea) | Resets the data range and location range of the sparkline group. This method will clear original sparkline items in the group and creates new sparkline items for the new ranges. |
| [setDisplayHidden](#setdisplayhidden)(bool) | Indicates whether to show data in hidden rows and columns. |
| [setFirstPointColor](#setfirstpointcolor)(CellsColor) | Sets the color of the first point of data in the sparkline group. |
| [setHighPointColor](#sethighpointcolor)(CellsColor) | Sets the color of the highest points of data in the sparkline group. |
| [setHorizontalAxisColor](#sethorizontalaxiscolor)(CellsColor) | Sets the color of the horizontal axis in the sparkline group. |
| [setHorizontalAxisDateRange](#sethorizontalaxisdaterange)(str) | Represents the range that contains the date values for the sparkline data. |
| [setLastPointColor](#setlastpointcolor)(CellsColor) | Sets the color of the last point of data in the sparkline group. |
| [setLineWeight](#setlineweight)(float) | Sets the line weight in each line sparkline in the sparkline group, in the unit of points. |
| [setLowPointColor](#setlowpointcolor)(CellsColor) | Sets the color of the lowest points of data in the sparkline group. |
| [setMarkersColor](#setmarkerscolor)(CellsColor) | Sets the color of points in each line sparkline in the sparkline group. |
| [setNegativePointsColor](#setnegativepointscolor)(CellsColor) | Sets the color of the negative values on the sparkline group. |
| [setPlotEmptyCellsType](#setplotemptycellstype)(int) | Indicates how to plot empty cells. See PlotEmptyCellsType |
| [setPlotRightToLeft](#setplotrighttoleft)(bool) | Indicates whether the plot data is right to left. |
| [setPresetStyle](#setpresetstyle)(int) | Sets the preset style type of the sparkline group. See SparklinePresetStyleType |
| [setSeriesColor](#setseriescolor)(CellsColor) | Sets the color of the sparklines in the sparkline group. |
| [setShowFirstPoint](#setshowfirstpoint)(bool) | Indicates whether to highlight the first point of data in the sparkline group. |
| [setShowHighPoint](#setshowhighpoint)(bool) | Indicates whether to highlight the highest points of data in the sparkline group. |
| [setShowHorizontalAxis](#setshowhorizontalaxis)(bool) | Indicates whether to show the sparkline horizontal axis. The horizontal axis appears if the sparkline has data that crosses the zero axis. |
| [setShowLastPoint](#setshowlastpoint)(bool) | Indicates whether to highlight the last point of data in the sparkline group. |
| [setShowLowPoint](#setshowlowpoint)(bool) | Indicates whether to highlight the lowest points of data in the sparkline group. |
| [setShowMarkers](#setshowmarkers)(bool) | Indicates whether to highlight each point in each line sparkline in the sparkline group. |
| [setShowNegativePoints](#setshownegativepoints)(bool) | Indicates whether to highlight the negative values on the sparkline group with a different color or marker. |
| [setType](#settype)(int) | Indicates the sparkline type of the sparkline group. See SparklineType |
| [setVerticalAxisMaxValue](#setverticalaxismaxvalue)(float) | Sets the custom maximum value for the vertical axis. |
| [setVerticalAxisMaxValue](#setverticalaxismaxvalue_1)(int, float) | Sets the custom maximum value for the sparkline vertical axis with the specified axis value type. |
| [setVerticalAxisMaxValueType](#setverticalaxismaxvaluetype)(int) | Represents the vertical axis maximum value type. See SparklineAxisMinMaxType |
| [setVerticalAxisMinValue](#setverticalaxisminvalue)(int, float) | Sets the custom minimum value for the sparkline vertical axis with the specified axis value type. |
| [setVerticalAxisMinValue](#setverticalaxisminvalue_1)(float) | Sets the custom minimum value for the vertical axis. |
| [setVerticalAxisMinValueType](#setverticalaxisminvaluetype)(int) | Represents the vertical axis minimum value type. See SparklineAxisMinMaxType |

### getDisplayHidden() {#getdisplayhidden}

Indicates whether to show data in hidden rows and columns.

```python
def getDisplayHidden(self) -> bool
```

**Returns:** bool

### getFirstPointColor() {#getfirstpointcolor}

Gets the color of the first point of data in the sparkline group.

```python
def getFirstPointColor(self) -> CellsColor
```

**Returns:** [CellsColor](../../../asposecells.api/cellscolor/)

### getHighPointColor() {#gethighpointcolor}

Gets the color of the highest points of data in the sparkline group.

```python
def getHighPointColor(self) -> CellsColor
```

**Returns:** [CellsColor](../../../asposecells.api/cellscolor/)

### getHorizontalAxisColor() {#gethorizontalaxiscolor}

Gets the color of the horizontal axis in the sparkline group.

```python
def getHorizontalAxisColor(self) -> CellsColor
```

**Returns:** [CellsColor](../../../asposecells.api/cellscolor/)

### getHorizontalAxisDateRange() {#gethorizontalaxisdaterange}

Represents the range that contains the date values for the sparkline data.

```python
def getHorizontalAxisDateRange(self) -> str
```

**Returns:** str

### getLastPointColor() {#getlastpointcolor}

Gets the color of the last point of data in the sparkline group.

```python
def getLastPointColor(self) -> CellsColor
```

**Returns:** [CellsColor](../../../asposecells.api/cellscolor/)

### getLineWeight() {#getlineweight}

Gets the line weight in each line sparkline in the sparkline group, in the unit of points.

```python
def getLineWeight(self) -> float
```

**Returns:** float

### getLowPointColor() {#getlowpointcolor}

Gets the color of the lowest points of data in the sparkline group.

```python
def getLowPointColor(self) -> CellsColor
```

**Returns:** [CellsColor](../../../asposecells.api/cellscolor/)

### getMarkersColor() {#getmarkerscolor}

Gets the color of points in each line sparkline in the sparkline group.

```python
def getMarkersColor(self) -> CellsColor
```

**Returns:** [CellsColor](../../../asposecells.api/cellscolor/)

### getNegativePointsColor() {#getnegativepointscolor}

Gets the color of the negative values on the sparkline group.

```python
def getNegativePointsColor(self) -> CellsColor
```

**Returns:** [CellsColor](../../../asposecells.api/cellscolor/)

### getPlotEmptyCellsType() {#getplotemptycellstype}

Indicates how to plot empty cells. See PlotEmptyCellsType

```python
def getPlotEmptyCellsType(self) -> int
```

**Returns:** int

### getPlotRightToLeft() {#getplotrighttoleft}

Indicates whether the plot data is right to left.

```python
def getPlotRightToLeft(self) -> bool
```

**Returns:** bool

### getPresetStyle() {#getpresetstyle}

Gets the preset style type of the sparkline group. See SparklinePresetStyleType

```python
def getPresetStyle(self) -> int
```

**Returns:** int

### getSeriesColor() {#getseriescolor}

Gets the color of the sparklines in the sparkline group.

```python
def getSeriesColor(self) -> CellsColor
```

**Returns:** [CellsColor](../../../asposecells.api/cellscolor/)

### getShowFirstPoint() {#getshowfirstpoint}

Indicates whether to highlight the first point of data in the sparkline group.

```python
def getShowFirstPoint(self) -> bool
```

**Returns:** bool

### getShowHighPoint() {#getshowhighpoint}

Indicates whether to highlight the highest points of data in the sparkline group.

```python
def getShowHighPoint(self) -> bool
```

**Returns:** bool

### getShowHorizontalAxis() {#getshowhorizontalaxis}

Indicates whether to show the sparkline horizontal axis. The horizontal axis appears if the sparkline has data that crosses the zero axis.

```python
def getShowHorizontalAxis(self) -> bool
```

**Returns:** bool

### getShowLastPoint() {#getshowlastpoint}

Indicates whether to highlight the last point of data in the sparkline group.

```python
def getShowLastPoint(self) -> bool
```

**Returns:** bool

### getShowLowPoint() {#getshowlowpoint}

Indicates whether to highlight the lowest points of data in the sparkline group.

```python
def getShowLowPoint(self) -> bool
```

**Returns:** bool

### getShowMarkers() {#getshowmarkers}

Indicates whether to highlight each point in each line sparkline in the sparkline group.

```python
def getShowMarkers(self) -> bool
```

**Returns:** bool

### getShowNegativePoints() {#getshownegativepoints}

Indicates whether to highlight the negative values on the sparkline group with a different color or marker.

```python
def getShowNegativePoints(self) -> bool
```

**Returns:** bool

### getSparklineCollection() {#getsparklinecollection}

:deprecated: Use SparklineGroup.Sparklines property instead.

```python
def getSparklineCollection(self) -> SparklineCollection
```

**Returns:** [SparklineCollection](../../../asposecells.api/sparklinecollection/)

### getSparklines() {#getsparklines}

Gets the collection of Sparkline object.

```python
def getSparklines(self) -> SparklineCollection
```

**Returns:** [SparklineCollection](../../../asposecells.api/sparklinecollection/)

### getType() {#gettype}

Indicates the sparkline type of the sparkline group. See SparklineType

```python
def getType(self) -> int
```

**Returns:** int

### getVerticalAxisMaxValue() {#getverticalaxismaxvalue}

Gets the custom maximum value for the vertical axis.

```python
def getVerticalAxisMaxValue(self) -> float
```

**Returns:** float

### getVerticalAxisMaxValueType() {#getverticalaxismaxvaluetype}

Represents the vertical axis maximum value type. See SparklineAxisMinMaxType

```python
def getVerticalAxisMaxValueType(self) -> int
```

**Returns:** int

### getVerticalAxisMinValue() {#getverticalaxisminvalue}

Gets the custom minimum value for the vertical axis.

```python
def getVerticalAxisMinValue(self) -> float
```

**Returns:** float

### getVerticalAxisMinValueType() {#getverticalaxisminvaluetype}

Represents the vertical axis minimum value type. See SparklineAxisMinMaxType

```python
def getVerticalAxisMinValueType(self) -> int
```

**Returns:** int

### resetRanges(str, bool, CellArea) {#resetranges}

Resets the data range and location range of the sparkline group. This method will clear original sparkline items in the group and creates new sparkline items for the new ranges.

```python
def resetRanges(self, dataRange : str, isVertical : bool, locationRange : CellArea) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| dataRange | str | Specifies the new data range of the sparkline group. |
| isVertical | bool | Specifies whether to plot the sparklines from the new data range by row or by column. |
| locationRange | CellArea | Specifies where the sparklines to be placed. |

**Returns:** None

### setDisplayHidden(bool) {#setdisplayhidden}

Indicates whether to show data in hidden rows and columns.

```python
def setDisplayHidden(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setFirstPointColor(CellsColor) {#setfirstpointcolor}

Sets the color of the first point of data in the sparkline group.

```python
def setFirstPointColor(self, value : CellsColor) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CellsColor |  |

**Returns:** None

### setHighPointColor(CellsColor) {#sethighpointcolor}

Sets the color of the highest points of data in the sparkline group.

```python
def setHighPointColor(self, value : CellsColor) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CellsColor |  |

**Returns:** None

### setHorizontalAxisColor(CellsColor) {#sethorizontalaxiscolor}

Sets the color of the horizontal axis in the sparkline group.

```python
def setHorizontalAxisColor(self, value : CellsColor) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CellsColor |  |

**Returns:** None

### setHorizontalAxisDateRange(str) {#sethorizontalaxisdaterange}

Represents the range that contains the date values for the sparkline data.

```python
def setHorizontalAxisDateRange(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setLastPointColor(CellsColor) {#setlastpointcolor}

Sets the color of the last point of data in the sparkline group.

```python
def setLastPointColor(self, value : CellsColor) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CellsColor |  |

**Returns:** None

### setLineWeight(float) {#setlineweight}

Sets the line weight in each line sparkline in the sparkline group, in the unit of points.

```python
def setLineWeight(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setLowPointColor(CellsColor) {#setlowpointcolor}

Sets the color of the lowest points of data in the sparkline group.

```python
def setLowPointColor(self, value : CellsColor) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CellsColor |  |

**Returns:** None

### setMarkersColor(CellsColor) {#setmarkerscolor}

Sets the color of points in each line sparkline in the sparkline group.

```python
def setMarkersColor(self, value : CellsColor) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CellsColor |  |

**Returns:** None

### setNegativePointsColor(CellsColor) {#setnegativepointscolor}

Sets the color of the negative values on the sparkline group.

```python
def setNegativePointsColor(self, value : CellsColor) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CellsColor |  |

**Returns:** None

### setPlotEmptyCellsType(int) {#setplotemptycellstype}

Indicates how to plot empty cells. See PlotEmptyCellsType

```python
def setPlotEmptyCellsType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setPlotRightToLeft(bool) {#setplotrighttoleft}

Indicates whether the plot data is right to left.

```python
def setPlotRightToLeft(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setPresetStyle(int) {#setpresetstyle}

Sets the preset style type of the sparkline group. See SparklinePresetStyleType

```python
def setPresetStyle(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setSeriesColor(CellsColor) {#setseriescolor}

Sets the color of the sparklines in the sparkline group.

```python
def setSeriesColor(self, value : CellsColor) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CellsColor |  |

**Returns:** None

### setShowFirstPoint(bool) {#setshowfirstpoint}

Indicates whether to highlight the first point of data in the sparkline group.

```python
def setShowFirstPoint(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setShowHighPoint(bool) {#setshowhighpoint}

Indicates whether to highlight the highest points of data in the sparkline group.

```python
def setShowHighPoint(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setShowHorizontalAxis(bool) {#setshowhorizontalaxis}

Indicates whether to show the sparkline horizontal axis. The horizontal axis appears if the sparkline has data that crosses the zero axis.

```python
def setShowHorizontalAxis(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setShowLastPoint(bool) {#setshowlastpoint}

Indicates whether to highlight the last point of data in the sparkline group.

```python
def setShowLastPoint(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setShowLowPoint(bool) {#setshowlowpoint}

Indicates whether to highlight the lowest points of data in the sparkline group.

```python
def setShowLowPoint(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setShowMarkers(bool) {#setshowmarkers}

Indicates whether to highlight each point in each line sparkline in the sparkline group.

```python
def setShowMarkers(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setShowNegativePoints(bool) {#setshownegativepoints}

Indicates whether to highlight the negative values on the sparkline group with a different color or marker.

```python
def setShowNegativePoints(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setType(int) {#settype}

Indicates the sparkline type of the sparkline group. See SparklineType

```python
def setType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setVerticalAxisMaxValue(float) {#setverticalaxismaxvalue}

Sets the custom maximum value for the vertical axis.

```python
def setVerticalAxisMaxValue(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setVerticalAxisMaxValue(int, float) {#setverticalaxismaxvalue_1}

Sets the custom maximum value for the sparkline vertical axis with the specified axis value type.

```python
def setVerticalAxisMaxValue(self, type : int, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int | SparklineAxisMinMaxType. Type that specifies how the axis maximum value is applied. |
| value | float | Custom maximum value of the vertical axis. |

**Returns:** None

### setVerticalAxisMaxValueType(int) {#setverticalaxismaxvaluetype}

Represents the vertical axis maximum value type. See SparklineAxisMinMaxType

```python
def setVerticalAxisMaxValueType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setVerticalAxisMinValue(int, float) {#setverticalaxisminvalue}

Sets the custom minimum value for the sparkline vertical axis with the specified axis value type.

```python
def setVerticalAxisMinValue(self, type : int, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int | SparklineAxisMinMaxType. Type that specifies how the axis minimum value is applied. |
| value | float | Custom minimum value of the vertical axis. |

**Returns:** None

### setVerticalAxisMinValue(float) {#setverticalaxisminvalue_1}

Sets the custom minimum value for the vertical axis.

```python
def setVerticalAxisMinValue(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setVerticalAxisMinValueType(int) {#setverticalaxisminvaluetype}

Represents the vertical axis minimum value type. See SparklineAxisMinMaxType

```python
def setVerticalAxisMinValueType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

