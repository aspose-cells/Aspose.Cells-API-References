---
title: "Series Class"
linktitle: "Series"
articleTitle: "Series"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.Series class. Encapsulates the object that represents a single data series in a chart."
type: docs
weight: 6320
url: "/python-java/asposecells.api/series/"
keywords: "Series, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## Series class

Encapsulates the object that represents a single data series in a chart.

```python
class Series
```

## Methods

| Name | Description |
| --- | --- |
| [getArea](#getarea)() | Represents the background area of the Series object. |
| [getBar3DShapeType](#getbar3dshapetype)() | Gets the 3D shape type used with the 3-D bar or column chart. See Bar3DShapeType |
| [getBorder](#getborder)() | Represents the border of a Series object. |
| [getBubbleScale](#getbubblescale)() | Gets the scale factor for bubbles in the specified chart group. It can be an integer value from 0 (zero) to 300, corresponding to a percentage of the default size. Applies only to bubble charts. |
| [getBubbleSizeRepresents](#getbubblesizerepresents)() | :deprecated: Use Aspose.Cells.Charts.Series.SizeRepresents property instead. |
| [getBubbleSizes](#getbubblesizes)() | Gets the bubble size values of the chart series. |
| [getCachedCategoryValues](#getcachedcategoryvalues)() | :deprecated: internal use only |
| [getCachedValues](#getcachedvalues)() | :deprecated: internal use only |
| [getCategoryValues](#getcategoryvalues)() | Gets the actual category values that are used to plot every point of this series in the chart. |
| [getCountOfDataValues](#getcountofdatavalues)() | Gets the number of the data values. |
| [getDataLabels](#getdatalabels)() | Represents the DataLabels object for the specified ASeries. |
| [getDisplayName](#getdisplayname)() | Gets the series's name that displays on the chart graph. |
| [getDoughnutHoleSize](#getdoughnutholesize)() | Returns or sets the size of the hole in a doughnut chart group. The hole size is expressed as a percentage of the chart size, between 10 and 90 percent. |
| [getDownBars](#getdownbars)() | Returns a DropBars object that represents the down bars on a line chart. Applies only to line charts. |
| [getDropLines](#getdroplines)() | Returns a Line object that represents the drop lines for a series on the line chart or area chart. Applies only to line charts or area charts. |
| [getExplosion](#getexplosion)() | The distance of an open pie slice from the center of the pie chart is expressed as a percentage of the pie diameter. |
| [getFirstSliceAngle](#getfirstsliceangle)() | Gets the angle of the first pie-chart or doughnut-chart slice, in degrees (clockwise from vertical). Applies only to pie, 3-D pie, and doughnut charts, with values from 0 to 360. |
| [getGapWidth](#getgapwidth)() | Returns or sets the space between bar or column clusters, as a percentage of the bar or column width. The value of this property must be between 0 and 500. |
| [getHas3DEffect](#gethas3deffect)() | True if the series has a three-dimensional appearance. |
| [getHiLoLines](#gethilolines)() | Returns a HiLoLines object that represents the high-low lines for a series on a line chart. Applies only to line charts. |
| [getLayoutProperties](#getlayoutproperties)() | Represents the properties of layout. |
| [getLeaderLines](#getleaderlines)() | Represents leader lines on a chart. Leader lines connect data labels to data points. This object isn't a collection; there's no object that represents a single leader line. |
| [getLegendEntry](#getlegendentry)() | Gets the legend entry according to this series. |
| [getMarker](#getmarker)() | Gets the Series.getMarker(). |
| [getName](#getname)() | Gets the name of the data series. |
| [getOverlap](#getoverlap)() | Specifies how bars and columns are positioned. Can be a value between -100 and 100. Applies only to 2-D bar and 2-D column charts. |
| [getPlotOnSecondAxis](#getplotonsecondaxis)() | Indicates if this series is plotted on the second value axis. |
| [getPointValues](#getpointvalues)() | Gets the actual values that are used to plot every point of this series in the chart. |
| [getPoints](#getpoints)() | Gets the collection of points in a series in a chart. |
| [getSecondPlotSize](#getsecondplotsize)() | Returns or sets the size of the secondary section of either a pie of pie chart or a bar of pie chart, as a percentage of the size of the primary pie. Can be a value from 5 to 200. |
| [getSeriesLines](#getserieslines)() | Returns a SeriesLines object that represents the series lines for a stacked bar chart or a stacked column chart. Applies only to stacked bar and stacked column charts. |
| [getShadow](#getshadow)() | True if the series has a shadow. |
| [getShapeProperties](#getshapeproperties)() | Gets the ShapePropertyCollection object that holds the visual shape properties of the Series. |
| [getShowNegativeBubbles](#getshownegativebubbles)() | True if negative bubbles are shown for the chart group. Valid only for bubble charts. |
| [getSizeRepresents](#getsizerepresents)() | Gets what the bubble size represents on a bubble chart. See BubbleSizeRepresents |
| [getSmooth](#getsmooth)() | Represents curve smoothing. True if curve smoothing is turned on for the line chart or scatter chart. Applies only to line charts and scatter charts with lines. |
| [getSplitType](#getsplittype)() | Returns or sets a value that how to determine which data points are in the second pie or bar on a pie of pie or bar of pie chart. See ChartSplitType |
| [getSplitValue](#getsplitvalue)() | Returns or sets a value that shall be used to determine which data points are in the second pie or bar on a pie of pie or bar of pie chart. |
| [getTrendLines](#gettrendlines)() | Returns all the trendlines of this series. |
| [getType](#gettype)() | Gets a data series' type. See ChartType |
| [getUpBars](#getupbars)() | Returns a DropBars object that represents the up bars on a line chart. Applies only to line charts. |
| [getValues](#getvalues)() | Represents the Y values of this chart series. |
| [getValuesFormatCode](#getvaluesformatcode)() | Represents the format code of the Values NumberList. |
| [getXErrorBar](#getxerrorbar)() | Represents X direction error bar of the series. |
| [getXValues](#getxvalues)() | Represents the X values of this chart series. |
| [getXValuesFormatCode](#getxvaluesformatcode)() | Represents format code of X Values' NumberList. |
| [getYErrorBar](#getyerrorbar)() | Represents Y direction error bar of the series. |
| [hasDropLines](#hasdroplines)() | True if the chart has drop lines. Applies only to line chart or area charts. |
| [hasHiLoLines](#hashilolines)() | True if the line chart has high-low lines. Applies only to line charts. |
| [hasLeaderLines](#hasleaderlines)() | True if the series has leader lines. |
| [hasRadarAxisLabels](#hasradaraxislabels)() | True if a radar chart has category axis labels. Applies only to radar charts. |
| [hasSeriesLines](#hasserieslines)() | True if a stacked column chart or bar chart has series lines or if a Pie of Pie chart or Bar of Pie chart has connector lines between the two sections. Applies only to stacked column charts, bar charts, Pie of Pie charts, or Bar of Pie charts. |
| [hasUpDownBars](#hasupdownbars)() | True if a line chart has up and down bars. Applies only to line charts. |
| [isAutoSplit](#isautosplit)() | Indicates whether the threshold value is automatic. |
| [isColorVaried](#iscolorvaried)() | Represents whether the color of points is varied. The chart must contain only one series or this chart is a pie chart. |
| [isFiltered](#isfiltered)() | Indicates whether the series is selected or filtered. True indicates that this series is filtered, and it will not be displayed on the chart. |
| [isVerticalValues](#isverticalvalues)() | Indicates whether the data source is vertical. |
| [move](#move)(int) | Moves the series up or down. |
| [setBar3DShapeType](#setbar3dshapetype)(int) | Sets the 3D shape type used with the 3-D bar or column chart. See Bar3DShapeType |
| [setBubbleScale](#setbubblescale)(int) | Sets the scale factor for bubbles in the specified chart group. It can be an integer value from 0 (zero) to 300, corresponding to a percentage of the default size. Applies only to bubble charts. |
| [setBubbleSizeRepresents](#setbubblesizerepresents)(int) | :deprecated: Use Aspose.Cells.Charts.Series.SizeRepresents property instead. |
| [setBubbleSizes](#setbubblesizes)(str) | Sets the bubble size values of the chart series. |
| [setColorVaried](#setcolorvaried)(bool) | Represents whether the color of points is varied. The chart must contain only one series or this chart is a pie chart. |
| [setDoughnutHoleSize](#setdoughnutholesize)(int) | Returns or sets the size of the hole in a doughnut chart group. The hole size is expressed as a percentage of the chart size, between 10 and 90 percent. |
| [setExplosion](#setexplosion)(int) | The distance of an open pie slice from the center of the pie chart is expressed as a percentage of the pie diameter. |
| [setFiltered](#setfiltered)(bool) | Indicates whether the series is selected or filtered. True indicates that this series is filtered, and it will not be displayed on the chart. |
| [setFirstSliceAngle](#setfirstsliceangle)(int) | Sets the angle of the first pie-chart or doughnut-chart slice, in degrees (clockwise from vertical). Applies only to pie, 3-D pie, and doughnut charts, with values from 0 to 360. |
| [setGapWidth](#setgapwidth)(int) | Returns or sets the space between bar or column clusters, as a percentage of the bar or column width. The value of this property must be between 0 and 500. |
| [setHas3DEffect](#sethas3deffect)(bool) | True if the series has a three-dimensional appearance. |
| [setHasDropLines](#sethasdroplines)(bool) | True if the chart has drop lines. Applies only to line chart or area charts. |
| [setHasHiLoLines](#sethashilolines)(bool) | True if the line chart has high-low lines. Applies only to line charts. |
| [setHasLeaderLines](#sethasleaderlines)(bool) | True if the series has leader lines. |
| [setHasRadarAxisLabels](#sethasradaraxislabels)(bool) | True if a radar chart has category axis labels. Applies only to radar charts. |
| [setHasSeriesLines](#sethasserieslines)(bool) | True if a stacked column chart or bar chart has series lines or if a Pie of Pie chart or Bar of Pie chart has connector lines between the two sections. Applies only to stacked column charts, bar charts, Pie of Pie charts, or Bar of Pie charts. |
| [setHasUpDownBars](#sethasupdownbars)(bool) | True if a line chart has up and down bars. Applies only to line charts. |
| [setName](#setname)(str) | Sets the name of the data series. |
| [setOverlap](#setoverlap)(int) | Specifies how bars and columns are positioned. Can be a value between -100 and 100. Applies only to 2-D bar and 2-D column charts. |
| [setPlotOnSecondAxis](#setplotonsecondaxis)(bool) | Indicates if this series is plotted on the second value axis. |
| [setSecondPlotSize](#setsecondplotsize)(int) | Returns or sets the size of the secondary section of either a pie of pie chart or a bar of pie chart, as a percentage of the size of the primary pie. Can be a value from 5 to 200. |
| [setShadow](#setshadow)(bool) | True if the series has a shadow. |
| [setShowNegativeBubbles](#setshownegativebubbles)(bool) | True if negative bubbles are shown for the chart group. Valid only for bubble charts. |
| [setSizeRepresents](#setsizerepresents)(int) | Sets what the bubble size represents on a bubble chart. See BubbleSizeRepresents |
| [setSmooth](#setsmooth)(bool) | Represents curve smoothing. True if curve smoothing is turned on for the line chart or scatter chart. Applies only to line charts and scatter charts with lines. |
| [setSplitType](#setsplittype)(int) | Returns or sets a value that how to determine which data points are in the second pie or bar on a pie of pie or bar of pie chart. See ChartSplitType |
| [setSplitValue](#setsplitvalue)(float) | Returns or sets a value that shall be used to determine which data points are in the second pie or bar on a pie of pie or bar of pie chart. |
| [setType](#settype)(int) | Sets a data series' type. See ChartType |
| [setValues](#setvalues)(str) | Represents the Y values of this chart series. |
| [setValuesFormatCode](#setvaluesformatcode)(str) | Represents the format code of the Values NumberList. |
| [setXValues](#setxvalues)(str) | Represents the X values of this chart series. |
| [setXValuesFormatCode](#setxvaluesformatcode)(str) | Represents format code of X Values' NumberList. |

### getArea() {#getarea}

Represents the background area of the Series object.

```python
def getArea(self) -> Area
```

**Returns:** [Area](../../../asposecells.api/area/)

### getBar3DShapeType() {#getbar3dshapetype}

Gets the 3D shape type used with the 3-D bar or column chart. See Bar3DShapeType

```python
def getBar3DShapeType(self) -> int
```

**Returns:** int

### getBorder() {#getborder}

Represents the border of a Series object.

```python
def getBorder(self) -> Line
```

**Returns:** [Line](../../../asposecells.api/line/)

### getBubbleScale() {#getbubblescale}

Gets the scale factor for bubbles in the specified chart group. It can be an integer value from 0 (zero) to 300, corresponding to a percentage of the default size. Applies only to bubble charts.

```python
def getBubbleScale(self) -> int
```

**Returns:** int

### getBubbleSizeRepresents() {#getbubblesizerepresents}

:deprecated: Use Aspose.Cells.Charts.Series.SizeRepresents property instead.

```python
def getBubbleSizeRepresents(self) -> int
```

**Returns:** int

### getBubbleSizes() {#getbubblesizes}

Gets the bubble size values of the chart series.

```python
def getBubbleSizes(self) -> str
```

**Returns:** str

### getCachedCategoryValues() {#getcachedcategoryvalues}

:deprecated: internal use only

```python
def getCachedCategoryValues(self) -> list[Any]
```

**Returns:** list[Any]

### getCachedValues() {#getcachedvalues}

:deprecated: internal use only

```python
def getCachedValues(self) -> list[Any]
```

**Returns:** list[Any]

### getCategoryValues() {#getcategoryvalues}

Gets the actual category values that are used to plot every point of this series in the chart.

```python
def getCategoryValues(self) -> list[list[ChartDataValue]]
```

**Returns:** list[list[ChartDataValue]]

### getCountOfDataValues() {#getcountofdatavalues}

Gets the number of the data values.

```python
def getCountOfDataValues(self) -> int
```

**Returns:** int

### getDataLabels() {#getdatalabels}

Represents the DataLabels object for the specified ASeries.

```python
def getDataLabels(self) -> DataLabels
```

**Returns:** [DataLabels](../../../asposecells.api/datalabels/)

### getDisplayName() {#getdisplayname}

Gets the series's name that displays on the chart graph.

```python
def getDisplayName(self) -> str
```

**Returns:** str

### getDoughnutHoleSize() {#getdoughnutholesize}

Returns or sets the size of the hole in a doughnut chart group. The hole size is expressed as a percentage of the chart size, between 10 and 90 percent.

```python
def getDoughnutHoleSize(self) -> int
```

**Returns:** int

### getDownBars() {#getdownbars}

Returns a DropBars object that represents the down bars on a line chart. Applies only to line charts.

```python
def getDownBars(self) -> DropBars
```

**Returns:** [DropBars](../../../asposecells.api/dropbars/)

### getDropLines() {#getdroplines}

Returns a Line object that represents the drop lines for a series on the line chart or area chart. Applies only to line charts or area charts.

```python
def getDropLines(self) -> Line
```

**Returns:** [Line](../../../asposecells.api/line/)

### getExplosion() {#getexplosion}

The distance of an open pie slice from the center of the pie chart is expressed as a percentage of the pie diameter.

```python
def getExplosion(self) -> int
```

**Returns:** int

### getFirstSliceAngle() {#getfirstsliceangle}

Gets the angle of the first pie-chart or doughnut-chart slice, in degrees (clockwise from vertical). Applies only to pie, 3-D pie, and doughnut charts, with values from 0 to 360.

```python
def getFirstSliceAngle(self) -> int
```

**Returns:** int

### getGapWidth() {#getgapwidth}

Returns or sets the space between bar or column clusters, as a percentage of the bar or column width. The value of this property must be between 0 and 500.

```python
def getGapWidth(self) -> int
```

**Returns:** int

### getHas3DEffect() {#gethas3deffect}

True if the series has a three-dimensional appearance.

```python
def getHas3DEffect(self) -> bool
```

**Returns:** bool

### getHiLoLines() {#gethilolines}

Returns a HiLoLines object that represents the high-low lines for a series on a line chart. Applies only to line charts.

```python
def getHiLoLines(self) -> Line
```

**Returns:** [Line](../../../asposecells.api/line/)

### getLayoutProperties() {#getlayoutproperties}

Represents the properties of layout.

```python
def getLayoutProperties(self) -> SeriesLayoutProperties
```

**Returns:** [SeriesLayoutProperties](../../../asposecells.api/serieslayoutproperties/)

### getLeaderLines() {#getleaderlines}

Represents leader lines on a chart. Leader lines connect data labels to data points. This object isn't a collection; there's no object that represents a single leader line.

```python
def getLeaderLines(self) -> Line
```

**Returns:** [Line](../../../asposecells.api/line/)

### getLegendEntry() {#getlegendentry}

Gets the legend entry according to this series.

```python
def getLegendEntry(self) -> LegendEntry
```

**Returns:** [LegendEntry](../../../asposecells.api/legendentry/)

### getMarker() {#getmarker}

Gets the Series.getMarker().

```python
def getMarker(self) -> Marker
```

**Returns:** [Marker](../../../asposecells.api/marker/)

### getName() {#getname}

Gets the name of the data series.

```python
def getName(self) -> str
```

**Returns:** str

### getOverlap() {#getoverlap}

Specifies how bars and columns are positioned. Can be a value between -100 and 100. Applies only to 2-D bar and 2-D column charts.

```python
def getOverlap(self) -> int
```

**Returns:** int

### getPlotOnSecondAxis() {#getplotonsecondaxis}

Indicates if this series is plotted on the second value axis.

```python
def getPlotOnSecondAxis(self) -> bool
```

**Returns:** bool

### getPointValues() {#getpointvalues}

Gets the actual values that are used to plot every point of this series in the chart.

```python
def getPointValues(self) -> list[ChartDataValue]
```

**Returns:** list[ChartDataValue]

### getPoints() {#getpoints}

Gets the collection of points in a series in a chart.

```python
def getPoints(self) -> ChartPointCollection
```

**Returns:** [ChartPointCollection](../../../asposecells.api/chartpointcollection/)

### getSecondPlotSize() {#getsecondplotsize}

Returns or sets the size of the secondary section of either a pie of pie chart or a bar of pie chart, as a percentage of the size of the primary pie. Can be a value from 5 to 200.

```python
def getSecondPlotSize(self) -> int
```

**Returns:** int

### getSeriesLines() {#getserieslines}

Returns a SeriesLines object that represents the series lines for a stacked bar chart or a stacked column chart. Applies only to stacked bar and stacked column charts.

```python
def getSeriesLines(self) -> Line
```

**Returns:** [Line](../../../asposecells.api/line/)

### getShadow() {#getshadow}

True if the series has a shadow.

```python
def getShadow(self) -> bool
```

**Returns:** bool

### getShapeProperties() {#getshapeproperties}

Gets the ShapePropertyCollection object that holds the visual shape properties of the Series.

```python
def getShapeProperties(self) -> ShapePropertyCollection
```

**Returns:** [ShapePropertyCollection](../../../asposecells.api/shapepropertycollection/)

### getShowNegativeBubbles() {#getshownegativebubbles}

True if negative bubbles are shown for the chart group. Valid only for bubble charts.

```python
def getShowNegativeBubbles(self) -> bool
```

**Returns:** bool

### getSizeRepresents() {#getsizerepresents}

Gets what the bubble size represents on a bubble chart. See BubbleSizeRepresents

```python
def getSizeRepresents(self) -> int
```

**Returns:** int

### getSmooth() {#getsmooth}

Represents curve smoothing. True if curve smoothing is turned on for the line chart or scatter chart. Applies only to line charts and scatter charts with lines.

```python
def getSmooth(self) -> bool
```

**Returns:** bool

### getSplitType() {#getsplittype}

Returns or sets a value that how to determine which data points are in the second pie or bar on a pie of pie or bar of pie chart. See ChartSplitType

```python
def getSplitType(self) -> int
```

**Returns:** int

### getSplitValue() {#getsplitvalue}

Returns or sets a value that shall be used to determine which data points are in the second pie or bar on a pie of pie or bar of pie chart.

```python
def getSplitValue(self) -> float
```

**Returns:** float

### getTrendLines() {#gettrendlines}

Returns all the trendlines of this series.

```python
def getTrendLines(self) -> TrendlineCollection
```

**Returns:** [TrendlineCollection](../../../asposecells.api/trendlinecollection/)

### getType() {#gettype}

Gets a data series' type. See ChartType

```python
def getType(self) -> int
```

**Returns:** int

### getUpBars() {#getupbars}

Returns a DropBars object that represents the up bars on a line chart. Applies only to line charts.

```python
def getUpBars(self) -> DropBars
```

**Returns:** [DropBars](../../../asposecells.api/dropbars/)

### getValues() {#getvalues}

Represents the Y values of this chart series.

```python
def getValues(self) -> str
```

**Returns:** str

### getValuesFormatCode() {#getvaluesformatcode}

Represents the format code of the Values NumberList.

```python
def getValuesFormatCode(self) -> str
```

**Returns:** str

### getXErrorBar() {#getxerrorbar}

Represents X direction error bar of the series.

```python
def getXErrorBar(self) -> ErrorBar
```

**Returns:** [ErrorBar](../../../asposecells.api/errorbar/)

### getXValues() {#getxvalues}

Represents the X values of this chart series.

```python
def getXValues(self) -> str
```

**Returns:** str

### getXValuesFormatCode() {#getxvaluesformatcode}

Represents format code of X Values' NumberList.

```python
def getXValuesFormatCode(self) -> str
```

**Returns:** str

### getYErrorBar() {#getyerrorbar}

Represents Y direction error bar of the series.

```python
def getYErrorBar(self) -> ErrorBar
```

**Returns:** [ErrorBar](../../../asposecells.api/errorbar/)

### hasDropLines() {#hasdroplines}

True if the chart has drop lines. Applies only to line chart or area charts.

```python
def hasDropLines(self) -> bool
```

**Returns:** bool

### hasHiLoLines() {#hashilolines}

True if the line chart has high-low lines. Applies only to line charts.

```python
def hasHiLoLines(self) -> bool
```

**Returns:** bool

### hasLeaderLines() {#hasleaderlines}

True if the series has leader lines.

```python
def hasLeaderLines(self) -> bool
```

**Returns:** bool

### hasRadarAxisLabels() {#hasradaraxislabels}

True if a radar chart has category axis labels. Applies only to radar charts.

```python
def hasRadarAxisLabels(self) -> bool
```

**Returns:** bool

### hasSeriesLines() {#hasserieslines}

True if a stacked column chart or bar chart has series lines or if a Pie of Pie chart or Bar of Pie chart has connector lines between the two sections. Applies only to stacked column charts, bar charts, Pie of Pie charts, or Bar of Pie charts.

```python
def hasSeriesLines(self) -> bool
```

**Returns:** bool

### hasUpDownBars() {#hasupdownbars}

True if a line chart has up and down bars. Applies only to line charts.

```python
def hasUpDownBars(self) -> bool
```

**Returns:** bool

### isAutoSplit() {#isautosplit}

Indicates whether the threshold value is automatic.

```python
def isAutoSplit(self) -> bool
```

**Returns:** bool

### isColorVaried() {#iscolorvaried}

Represents whether the color of points is varied. The chart must contain only one series or this chart is a pie chart.

```python
def isColorVaried(self) -> bool
```

**Returns:** bool

### isFiltered() {#isfiltered}

Indicates whether the series is selected or filtered. True indicates that this series is filtered, and it will not be displayed on the chart.

```python
def isFiltered(self) -> bool
```

**Returns:** bool

### isVerticalValues() {#isverticalvalues}

Indicates whether the data source is vertical.

```python
def isVerticalValues(self) -> bool
```

**Returns:** bool

### move(int) {#move}

Moves the series up or down.

```python
def move(self, count : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| count | int | The number of moving up or down. |

**Returns:** None

### setBar3DShapeType(int) {#setbar3dshapetype}

Sets the 3D shape type used with the 3-D bar or column chart. See Bar3DShapeType

```python
def setBar3DShapeType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setBubbleScale(int) {#setbubblescale}

Sets the scale factor for bubbles in the specified chart group. It can be an integer value from 0 (zero) to 300, corresponding to a percentage of the default size. Applies only to bubble charts.

```python
def setBubbleScale(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setBubbleSizeRepresents(int) {#setbubblesizerepresents}

:deprecated: Use Aspose.Cells.Charts.Series.SizeRepresents property instead.

```python
def setBubbleSizeRepresents(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setBubbleSizes(str) {#setbubblesizes}

Sets the bubble size values of the chart series.

```python
def setBubbleSizes(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setColorVaried(bool) {#setcolorvaried}

Represents whether the color of points is varied. The chart must contain only one series or this chart is a pie chart.

```python
def setColorVaried(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setDoughnutHoleSize(int) {#setdoughnutholesize}

Returns or sets the size of the hole in a doughnut chart group. The hole size is expressed as a percentage of the chart size, between 10 and 90 percent.

```python
def setDoughnutHoleSize(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setExplosion(int) {#setexplosion}

The distance of an open pie slice from the center of the pie chart is expressed as a percentage of the pie diameter.

```python
def setExplosion(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setFiltered(bool) {#setfiltered}

Indicates whether the series is selected or filtered. True indicates that this series is filtered, and it will not be displayed on the chart.

```python
def setFiltered(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setFirstSliceAngle(int) {#setfirstsliceangle}

Sets the angle of the first pie-chart or doughnut-chart slice, in degrees (clockwise from vertical). Applies only to pie, 3-D pie, and doughnut charts, with values from 0 to 360.

```python
def setFirstSliceAngle(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setGapWidth(int) {#setgapwidth}

Returns or sets the space between bar or column clusters, as a percentage of the bar or column width. The value of this property must be between 0 and 500.

```python
def setGapWidth(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setHas3DEffect(bool) {#sethas3deffect}

True if the series has a three-dimensional appearance.

```python
def setHas3DEffect(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setHasDropLines(bool) {#sethasdroplines}

True if the chart has drop lines. Applies only to line chart or area charts.

```python
def setHasDropLines(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setHasHiLoLines(bool) {#sethashilolines}

True if the line chart has high-low lines. Applies only to line charts.

```python
def setHasHiLoLines(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setHasLeaderLines(bool) {#sethasleaderlines}

True if the series has leader lines.

```python
def setHasLeaderLines(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setHasRadarAxisLabels(bool) {#sethasradaraxislabels}

True if a radar chart has category axis labels. Applies only to radar charts.

```python
def setHasRadarAxisLabels(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setHasSeriesLines(bool) {#sethasserieslines}

True if a stacked column chart or bar chart has series lines or if a Pie of Pie chart or Bar of Pie chart has connector lines between the two sections. Applies only to stacked column charts, bar charts, Pie of Pie charts, or Bar of Pie charts.

```python
def setHasSeriesLines(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setHasUpDownBars(bool) {#sethasupdownbars}

True if a line chart has up and down bars. Applies only to line charts.

```python
def setHasUpDownBars(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setName(str) {#setname}

Sets the name of the data series.

```python
def setName(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setOverlap(int) {#setoverlap}

Specifies how bars and columns are positioned. Can be a value between -100 and 100. Applies only to 2-D bar and 2-D column charts.

```python
def setOverlap(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setPlotOnSecondAxis(bool) {#setplotonsecondaxis}

Indicates if this series is plotted on the second value axis.

```python
def setPlotOnSecondAxis(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setSecondPlotSize(int) {#setsecondplotsize}

Returns or sets the size of the secondary section of either a pie of pie chart or a bar of pie chart, as a percentage of the size of the primary pie. Can be a value from 5 to 200.

```python
def setSecondPlotSize(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setShadow(bool) {#setshadow}

True if the series has a shadow.

```python
def setShadow(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setShowNegativeBubbles(bool) {#setshownegativebubbles}

True if negative bubbles are shown for the chart group. Valid only for bubble charts.

```python
def setShowNegativeBubbles(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setSizeRepresents(int) {#setsizerepresents}

Sets what the bubble size represents on a bubble chart. See BubbleSizeRepresents

```python
def setSizeRepresents(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setSmooth(bool) {#setsmooth}

Represents curve smoothing. True if curve smoothing is turned on for the line chart or scatter chart. Applies only to line charts and scatter charts with lines.

```python
def setSmooth(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setSplitType(int) {#setsplittype}

Returns or sets a value that how to determine which data points are in the second pie or bar on a pie of pie or bar of pie chart. See ChartSplitType

```python
def setSplitType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setSplitValue(float) {#setsplitvalue}

Returns or sets a value that shall be used to determine which data points are in the second pie or bar on a pie of pie or bar of pie chart.

```python
def setSplitValue(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setType(int) {#settype}

Sets a data series' type. See ChartType

```python
def setType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setValues(str) {#setvalues}

Represents the Y values of this chart series.

```python
def setValues(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setValuesFormatCode(str) {#setvaluesformatcode}

Represents the format code of the Values NumberList.

```python
def setValuesFormatCode(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setXValues(str) {#setxvalues}

Represents the X values of this chart series.

```python
def setXValues(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setXValuesFormatCode(str) {#setxvaluesformatcode}

Represents format code of X Values' NumberList.

```python
def setXValuesFormatCode(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

