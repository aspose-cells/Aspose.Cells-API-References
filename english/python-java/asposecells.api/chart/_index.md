---
title: "Chart Class"
linktitle: "Chart"
articleTitle: "Chart"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.Chart class. Encapsulates the object that represents a single Excel chart. The following codes show how to create a chart with .NET codes."
type: docs
weight: 770
url: "/python-java/asposecells.api/chart/"
keywords: "Chart, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## Chart class

Encapsulates the object that represents a single Excel chart. The following codes show how to create a chart with .NET codes.

```python
class Chart
```

## Methods

| Name | Description |
| --- | --- |
| [calculate](#calculate)() | Calculates the custom positions of the plot area and axes if their positions are auto-assigned. |
| [calculate](#calculate_1)(ChartCalculateOptions) | Calculates the custom position of plot area, axes if the position of them are auto assigned, with Chart Calculate Options. |
| [changeTemplate](#changetemplate)(list[int]) | Change chart type with a preset template. |
| [getActualChartSize](#getactualchartsize)() | :deprecated: Use Chart.getActualSize() method instead. |
| [getActualSize](#getactualsize)() | Gets actual size of chart in unit of pixels. |
| [getAutoScaling](#getautoscaling)() | True if Microsoft Excel scales a 3-D chart so that it's closer in size to the equivalent 2-D chart. The RightAngleAxes property must be True. |
| [getBackWall](#getbackwall)() | Returns a Chart.getWalls() object that represents the back wall of a 3-D chart. |
| [getCategoryAxis](#getcategoryaxis)() | Gets the chart's X axis. |
| [getChartArea](#getchartarea)() | Gets the chart area in the worksheet. |
| [getChartDataRange](#getchartdatarange)() | Gets the data source range of the chart. |
| [getChartDataTable](#getchartdatatable)() | Represents the chart data table. |
| [getChartObject](#getchartobject)() | Represents the chartShape; |
| [getChartShape](#getchartshape)() | :deprecated: Use Aspose.Cells.Charts.Chart.ChartObject property instead. |
| [getDepthPercent](#getdepthpercent)() | Represents the depth of a 3-D chart as a percentage of the chart width (between 20 and 2000 percent). |
| [getDisplayNaAsBlank](#getdisplaynaasblank)() | Indicates whether to display #N/A as a blank value. |
| [getElevation](#getelevation)() | Represents the elevation of the 3-D chart view, in degrees. |
| [getFilteredNSeries](#getfilterednseries)() | Gets a SeriesCollection collection representing the data series that are filtered in the chart. |
| [getFirstSliceAngle](#getfirstsliceangle)() | Gets the angle of the first pie-chart or doughnut-chart slice, in degrees (clockwise from vertical). Applies only to pie, 3-D pie, and doughnut charts, 0 to 360. |
| [getFloor](#getfloor)() | Returns a Chart.getFloor() object that represents the walls of a 3-D chart. |
| [getGapDepth](#getgapdepth)() | Gets the distance between the data series in a 3-D chart, as a percentage of the marker width. The value of this property must be between 0 and 500. |
| [getGapWidth](#getgapwidth)() | Returns or sets the space between bar or column clusters, as a percentage of the bar or column width. The value of this property must be between 0 and 500. |
| [getHeightPercent](#getheightpercent)() | Returns or sets the height of a 3-D chart as a percentage of the chart width (between 5 and 500 percent). |
| [getHidePivotFieldButtons](#gethidepivotfieldbuttons)() | Indicates whether hide the pivot chart field buttons only when the chart is PivotChart. |
| [getIs3D](#getis3d)() | Indicates whether the chart is a 3d chart. |
| [getLegend](#getlegend)() | Gets the chart legend. |
| [getLine](#getline)() | Gets the line. |
| [getNSeries](#getnseries)() | Gets a SeriesCollection collection representing the data series in the chart. |
| [getName](#getname)() | Gets the name of the chart. |
| [getPageSetup](#getpagesetup)() | Represents the page setup description in this chart. |
| [getPerspective](#getperspective)() | Returns or sets the perspective for the three鈥慸imensional chart view. Must be between 0 and 100. This property is ignored if the RightAngleAxes property is True. |
| [getPivotOptions](#getpivotoptions)() | Specifies the pivot controls that appear on the chart |
| [getPivotSource](#getpivotsource)() | The source is the data of the pivot table. If PivotSource is not empty, the chart is PivotChart. |
| [getPlacement](#getplacement)() | Represents the way the chart is attached to the cells below it. See PlacementType |
| [getPlotArea](#getplotarea)() | Gets the chart's plot area which includes axis tick labels. |
| [getPlotBy](#getplotby)() | Gets whether plot by row or column. See PlotDataByType |
| [getPlotEmptyCellsType](#getplotemptycellstype)() | Gets how to plot the empty cells. See PlotEmptyCellsType |
| [getPlotVisibleCells](#getplotvisiblecells)() | :deprecated: Use PlotVisibleCellsOnly property instead. |
| [getPlotVisibleCellsOnly](#getplotvisiblecellsonly)() | Indicates whether plot visible cells only. |
| [getPrintSize](#getprintsize)() | Gets the printed chart size. See PrintSizeType |
| [getRightAngleAxes](#getrightangleaxes)() | True if the chart axes are at right angles. Applies only for 3-D charts(except Column3D and 3-D Pie Charts). |
| [getRotationAngle](#getrotationangle)() | Represents the rotation of the 3-D chart view (the rotation of the plot area around the z-axis, in degrees). |
| [getSecondCategoryAxis](#getsecondcategoryaxis)() | Gets the chart's second X axis. |
| [getSecondValueAxis](#getsecondvalueaxis)() | Gets the chart's second Y axis. |
| [getSeriesAxis](#getseriesaxis)() | Gets the chart's series axis. |
| [getShapes](#getshapes)() | Returns all drawing shapes in this chart. |
| [getShowDataTable](#getshowdatatable)() | Gets a value indicating whether the chart displays a data table. |
| [getShowLegend](#getshowlegend)() | Gets a value indicating whether the chart legend will be displayed. Default is true. |
| [getSideWall](#getsidewall)() | Returns a Chart.getWalls() object that represents the side wall of a 3-D chart. |
| [getSizeWithWindow](#getsizewithwindow)() | True if Microsoft Excel resizes the chart to match the size of the chart sheet window. |
| [getStyle](#getstyle)() | Gets the builtin style. |
| [getSubTitle](#getsubtitle)() | Gets the chart's sub-title. Only applies to ODS files. |
| [getTitle](#gettitle)() | Gets the chart's title. |
| [getType](#gettype)() | Gets a chart's type. See ChartType |
| [getValueAxis](#getvalueaxis)() | Gets the chart's Y axis. |
| [getWalls](#getwalls)() | Returns a Chart.getWalls() object that represents the walls of a 3-D chart. |
| [getWallsAndGridlines2D](#getwallsandgridlines2d)() | True if gridlines are drawn two-dimensionally on a 3-D chart. |
| [getWorksheet](#getworksheet)() | Gets the worksheet which contains this chart. |
| [hasAxis](#hasaxis)(int, bool) | Returns which axes exist on the chart. |
| [isCellReferedByChart](#iscellreferedbychart)(int, int, int) | Returns whether the cell refered by the chart. |
| [isChartDataChanged](#ischartdatachanged)() | Detects if a chart's data source has changed. |
| [isRectangularCornered](#isrectangularcornered)() | Gets a value indicating whether the chart area is rectangular cornered. Default is true. |
| [isReferedByChart](#isreferedbychart)(int, int) | :deprecated: Use Chart.IsCellReferedByChart(int,int,int) method instead. |
| [move](#move)(int, int, int, int) | Moves the chart to a specified location. |
| [refreshPivotData](#refreshpivotdata)() | Refreshes chart's data from pivot table. |
| [setAutoScaling](#setautoscaling)(bool) | True if Microsoft Excel scales a 3-D chart so that it's closer in size to the equivalent 2-D chart. The RightAngleAxes property must be True. |
| [setChartDataRange](#setchartdatarange)(str, bool) | Specifies data range for a chart. |
| [setDepthPercent](#setdepthpercent)(int) | Represents the depth of a 3-D chart as a percentage of the chart width (between 20 and 2000 percent). |
| [setDisplayNaAsBlank](#setdisplaynaasblank)(bool) | Indicates whether to display #N/A as a blank value. |
| [setElevation](#setelevation)(int) | Represents the elevation of the 3-D chart view, in degrees. |
| [setFirstSliceAngle](#setfirstsliceangle)(int) | Sets the angle of the first pie-chart or doughnut-chart slice, in degrees (clockwise from vertical). Applies only to pie, 3-D pie, and doughnut charts, 0 to 360. |
| [setGapDepth](#setgapdepth)(int) | Sets the distance between the data series in a 3-D chart, as a percentage of the marker width. The value of this property must be between 0 and 500. |
| [setGapWidth](#setgapwidth)(int) | Returns or sets the space between bar or column clusters, as a percentage of the bar or column width. The value of this property must be between 0 and 500. |
| [setHeightPercent](#setheightpercent)(int) | Returns or sets the height of a 3-D chart as a percentage of the chart width (between 5 and 500 percent). |
| [setHidePivotFieldButtons](#sethidepivotfieldbuttons)(bool) | Indicates whether hide the pivot chart field buttons only when the chart is PivotChart. |
| [setName](#setname)(str) | Sets the name of the chart. |
| [setPerspective](#setperspective)(int) | Returns or sets the perspective for the three鈥慸imensional chart view. Must be between 0 and 100. This property is ignored if the RightAngleAxes property is True. |
| [setPivotSource](#setpivotsource)(str) | The source is the data of the pivot table. If PivotSource is not empty, the chart is PivotChart. |
| [setPlacement](#setplacement)(int) | Represents the way the chart is attached to the cells below it. See PlacementType |
| [setPlotEmptyCellsType](#setplotemptycellstype)(int) | Sets how to plot the empty cells. See PlotEmptyCellsType |
| [setPlotVisibleCells](#setplotvisiblecells)(bool) | :deprecated: Use PlotVisibleCellsOnly property instead. |
| [setPlotVisibleCellsOnly](#setplotvisiblecellsonly)(bool) | Indicates whether plot visible cells only. |
| [setPrintSize](#setprintsize)(int) | Sets the printed chart size. See PrintSizeType |
| [setRectangularCornered](#setrectangularcornered)(bool) | Sets a value indicating whether the chart area is rectangular cornered. Default is true. |
| [setRightAngleAxes](#setrightangleaxes)(bool) | True if the chart axes are at right angles. Applies only for 3-D charts(except Column3D and 3-D Pie Charts). |
| [setRotationAngle](#setrotationangle)(int) | Represents the rotation of the 3-D chart view (the rotation of the plot area around the z-axis, in degrees). |
| [setShowDataTable](#setshowdatatable)(bool) | Sets a value indicating whether the chart displays a data table. |
| [setShowLegend](#setshowlegend)(bool) | Sets a value indicating whether the chart legend will be displayed. Default is true. |
| [setSizeWithWindow](#setsizewithwindow)(bool) | True if Microsoft Excel resizes the chart to match the size of the chart sheet window. |
| [setStyle](#setstyle)(int) | Sets the builtin style. |
| [setType](#settype)(int) | Sets a chart's type. See ChartType |
| [setWallsAndGridlines2D](#setwallsandgridlines2d)(bool) | True if gridlines are drawn two-dimensionally on a 3-D chart. |
| [switchRowColumn](#switchrowcolumn)() | Switches row/column. |
| [toImage](#toimage)(str) | Creates the chart image and saves it to a file. The extension of the file name determines the format of the image. |
| [toImage](#toimage_1)(str, ImageFormat) | :deprecated: Use Chart.ToImage(string, ImageType) method instead. |
| [toImage](#toimage_2)(str, int) | Creates the chart image and saves it to a file in the specified image type. |
| [toImage](#toimage_3)(str, int) | :deprecated: Use Chart.ToImage(string,ImageOrPrintOptions) method instead. |
| [toImage](#toimage_4)(str, ImageOrPrintOptions) | Creates the chart image and saves it to a file. The extension of the file name determines the format of the image. |
| [toImage](#toimage_5)(OutputStream, ImageOrPrintOptions) | Creates the chart image and saves it to a stream in the specified format. |
| [toPdf](#topdf)(str) | Saves the chart to a pdf file. |
| [toPdf](#topdf_1)(str, float, float, int, int) | Saves the chart to a pdf file. |
| [toPdf](#topdf_2)(OutputStream) | Creates the chart pdf and saves it to a stream. |
| [toPdf](#topdf_3)(OutputStream, float, float, int, int) | Creates the chart pdf and saves it to a stream. |

### calculate() {#calculate}

Calculates the custom positions of the plot area and axes if their positions are auto-assigned.

```python
def calculate(self) -> None
```

**Returns:** None

### calculate(ChartCalculateOptions) {#calculate_1}

Calculates the custom position of plot area, axes if the position of them are auto assigned, with Chart Calculate Options.

```python
def calculate(self, calculateOptions : ChartCalculateOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| calculateOptions | ChartCalculateOptions |  |

**Returns:** None

### changeTemplate(list[int]) {#changetemplate}

Change chart type with a preset template.

```python
def changeTemplate(self, data : list[int]) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| data | list[int] | The data of chart template file(.crtx). |

**Returns:** None

### getActualChartSize() {#getactualchartsize}

:deprecated: Use Chart.getActualSize() method instead.

```python
def getActualChartSize(self) -> list[int]
```

**Returns:** list[int]

### getActualSize() {#getactualsize}

Gets actual size of chart in unit of pixels.

```python
def getActualSize(self) -> list[int]
```

**Returns:** list[int]

### getAutoScaling() {#getautoscaling}

True if Microsoft Excel scales a 3-D chart so that it's closer in size to the equivalent 2-D chart. The RightAngleAxes property must be True.

```python
def getAutoScaling(self) -> bool
```

**Returns:** bool

### getBackWall() {#getbackwall}

Returns a Chart.getWalls() object that represents the back wall of a 3-D chart.

```python
def getBackWall(self) -> Walls
```

**Returns:** [Walls](../../../asposecells.api/walls/)

### getCategoryAxis() {#getcategoryaxis}

Gets the chart's X axis.

```python
def getCategoryAxis(self) -> Axis
```

**Returns:** [Axis](../../../asposecells.api/axis/)

### getChartArea() {#getchartarea}

Gets the chart area in the worksheet.

```python
def getChartArea(self) -> ChartArea
```

**Returns:** [ChartArea](../../../asposecells.api/chartarea/)

### getChartDataRange() {#getchartdatarange}

Gets the data source range of the chart.

```python
def getChartDataRange(self) -> str
```

**Returns:** str

### getChartDataTable() {#getchartdatatable}

Represents the chart data table.

```python
def getChartDataTable(self) -> ChartDataTable
```

**Returns:** [ChartDataTable](../../../asposecells.api/chartdatatable/)

### getChartObject() {#getchartobject}

Represents the chartShape;

```python
def getChartObject(self) -> ChartShape
```

**Returns:** [ChartShape](../../../asposecells.api/chartshape/)

### getChartShape() {#getchartshape}

:deprecated: Use Aspose.Cells.Charts.Chart.ChartObject property instead.

```python
def getChartShape(self) -> ChartShape
```

**Returns:** [ChartShape](../../../asposecells.api/chartshape/)

### getDepthPercent() {#getdepthpercent}

Represents the depth of a 3-D chart as a percentage of the chart width (between 20 and 2000 percent).

```python
def getDepthPercent(self) -> int
```

**Returns:** int

### getDisplayNaAsBlank() {#getdisplaynaasblank}

Indicates whether to display #N/A as a blank value.

```python
def getDisplayNaAsBlank(self) -> bool
```

**Returns:** bool

### getElevation() {#getelevation}

Represents the elevation of the 3-D chart view, in degrees.

```python
def getElevation(self) -> int
```

**Returns:** int

### getFilteredNSeries() {#getfilterednseries}

Gets a SeriesCollection collection representing the data series that are filtered in the chart.

```python
def getFilteredNSeries(self) -> SeriesCollection
```

**Returns:** [SeriesCollection](../../../asposecells.api/seriescollection/)

### getFirstSliceAngle() {#getfirstsliceangle}

Gets the angle of the first pie-chart or doughnut-chart slice, in degrees (clockwise from vertical). Applies only to pie, 3-D pie, and doughnut charts, 0 to 360.

```python
def getFirstSliceAngle(self) -> int
```

**Returns:** int

### getFloor() {#getfloor}

Returns a Chart.getFloor() object that represents the walls of a 3-D chart.

```python
def getFloor(self) -> Floor
```

**Returns:** [Floor](../../../asposecells.api/floor/)

### getGapDepth() {#getgapdepth}

Gets the distance between the data series in a 3-D chart, as a percentage of the marker width. The value of this property must be between 0 and 500.

```python
def getGapDepth(self) -> int
```

**Returns:** int

### getGapWidth() {#getgapwidth}

Returns or sets the space between bar or column clusters, as a percentage of the bar or column width. The value of this property must be between 0 and 500.

```python
def getGapWidth(self) -> int
```

**Returns:** int

### getHeightPercent() {#getheightpercent}

Returns or sets the height of a 3-D chart as a percentage of the chart width (between 5 and 500 percent).

```python
def getHeightPercent(self) -> int
```

**Returns:** int

### getHidePivotFieldButtons() {#gethidepivotfieldbuttons}

Indicates whether hide the pivot chart field buttons only when the chart is PivotChart.

```python
def getHidePivotFieldButtons(self) -> bool
```

**Returns:** bool

### getIs3D() {#getis3d}

Indicates whether the chart is a 3d chart.

```python
def getIs3D(self) -> bool
```

**Returns:** bool

### getLegend() {#getlegend}

Gets the chart legend.

```python
def getLegend(self) -> Legend
```

**Returns:** [Legend](../../../asposecells.api/legend/)

### getLine() {#getline}

Gets the line.

```python
def getLine(self) -> Line
```

**Returns:** [Line](../../../asposecells.api/line/)

### getNSeries() {#getnseries}

Gets a SeriesCollection collection representing the data series in the chart.

```python
def getNSeries(self) -> SeriesCollection
```

**Returns:** [SeriesCollection](../../../asposecells.api/seriescollection/)

### getName() {#getname}

Gets the name of the chart.

```python
def getName(self) -> str
```

**Returns:** str

### getPageSetup() {#getpagesetup}

Represents the page setup description in this chart.

```python
def getPageSetup(self) -> PageSetup
```

**Returns:** [PageSetup](../../../asposecells.api/pagesetup/)

### getPerspective() {#getperspective}

Returns or sets the perspective for the three鈥慸imensional chart view. Must be between 0 and 100. This property is ignored if the RightAngleAxes property is True.

```python
def getPerspective(self) -> int
```

**Returns:** int

### getPivotOptions() {#getpivotoptions}

Specifies the pivot controls that appear on the chart

```python
def getPivotOptions(self) -> PivotOptions
```

**Returns:** [PivotOptions](../../../asposecells.api/pivotoptions/)

### getPivotSource() {#getpivotsource}

The source is the data of the pivot table. If PivotSource is not empty, the chart is PivotChart.

```python
def getPivotSource(self) -> str
```

**Returns:** str

### getPlacement() {#getplacement}

Represents the way the chart is attached to the cells below it. See PlacementType

```python
def getPlacement(self) -> int
```

**Returns:** int

### getPlotArea() {#getplotarea}

Gets the chart's plot area which includes axis tick labels.

```python
def getPlotArea(self) -> PlotArea
```

**Returns:** [PlotArea](../../../asposecells.api/plotarea/)

### getPlotBy() {#getplotby}

Gets whether plot by row or column. See PlotDataByType

```python
def getPlotBy(self) -> int
```

**Returns:** int

### getPlotEmptyCellsType() {#getplotemptycellstype}

Gets how to plot the empty cells. See PlotEmptyCellsType

```python
def getPlotEmptyCellsType(self) -> int
```

**Returns:** int

### getPlotVisibleCells() {#getplotvisiblecells}

:deprecated: Use PlotVisibleCellsOnly property instead.

```python
def getPlotVisibleCells(self) -> bool
```

**Returns:** bool

### getPlotVisibleCellsOnly() {#getplotvisiblecellsonly}

Indicates whether plot visible cells only.

```python
def getPlotVisibleCellsOnly(self) -> bool
```

**Returns:** bool

### getPrintSize() {#getprintsize}

Gets the printed chart size. See PrintSizeType

```python
def getPrintSize(self) -> int
```

**Returns:** int

### getRightAngleAxes() {#getrightangleaxes}

True if the chart axes are at right angles. Applies only for 3-D charts(except Column3D and 3-D Pie Charts).

```python
def getRightAngleAxes(self) -> bool
```

**Returns:** bool

### getRotationAngle() {#getrotationangle}

Represents the rotation of the 3-D chart view (the rotation of the plot area around the z-axis, in degrees).

```python
def getRotationAngle(self) -> int
```

**Returns:** int

### getSecondCategoryAxis() {#getsecondcategoryaxis}

Gets the chart's second X axis.

```python
def getSecondCategoryAxis(self) -> Axis
```

**Returns:** [Axis](../../../asposecells.api/axis/)

### getSecondValueAxis() {#getsecondvalueaxis}

Gets the chart's second Y axis.

```python
def getSecondValueAxis(self) -> Axis
```

**Returns:** [Axis](../../../asposecells.api/axis/)

### getSeriesAxis() {#getseriesaxis}

Gets the chart's series axis.

```python
def getSeriesAxis(self) -> Axis
```

**Returns:** [Axis](../../../asposecells.api/axis/)

### getShapes() {#getshapes}

Returns all drawing shapes in this chart.

```python
def getShapes(self) -> ShapeCollection
```

**Returns:** [ShapeCollection](../../../asposecells.api/shapecollection/)

### getShowDataTable() {#getshowdatatable}

Gets a value indicating whether the chart displays a data table.

```python
def getShowDataTable(self) -> bool
```

**Returns:** bool

### getShowLegend() {#getshowlegend}

Gets a value indicating whether the chart legend will be displayed. Default is true.

```python
def getShowLegend(self) -> bool
```

**Returns:** bool

### getSideWall() {#getsidewall}

Returns a Chart.getWalls() object that represents the side wall of a 3-D chart.

```python
def getSideWall(self) -> Walls
```

**Returns:** [Walls](../../../asposecells.api/walls/)

### getSizeWithWindow() {#getsizewithwindow}

True if Microsoft Excel resizes the chart to match the size of the chart sheet window.

```python
def getSizeWithWindow(self) -> bool
```

**Returns:** bool

### getStyle() {#getstyle}

Gets the builtin style.

```python
def getStyle(self) -> int
```

**Returns:** int

### getSubTitle() {#getsubtitle}

Gets the chart's sub-title. Only applies to ODS files.

```python
def getSubTitle(self) -> Title
```

**Returns:** [Title](../../../asposecells.api/title/)

### getTitle() {#gettitle}

Gets the chart's title.

```python
def getTitle(self) -> Title
```

**Returns:** [Title](../../../asposecells.api/title/)

### getType() {#gettype}

Gets a chart's type. See ChartType

```python
def getType(self) -> int
```

**Returns:** int

### getValueAxis() {#getvalueaxis}

Gets the chart's Y axis.

```python
def getValueAxis(self) -> Axis
```

**Returns:** [Axis](../../../asposecells.api/axis/)

### getWalls() {#getwalls}

Returns a Chart.getWalls() object that represents the walls of a 3-D chart.

```python
def getWalls(self) -> Walls
```

**Returns:** [Walls](../../../asposecells.api/walls/)

### getWallsAndGridlines2D() {#getwallsandgridlines2d}

True if gridlines are drawn two-dimensionally on a 3-D chart.

```python
def getWallsAndGridlines2D(self) -> bool
```

**Returns:** bool

### getWorksheet() {#getworksheet}

Gets the worksheet which contains this chart.

```python
def getWorksheet(self) -> Worksheet
```

**Returns:** [Worksheet](../../../asposecells.api/worksheet/)

### hasAxis(int, bool) {#hasaxis}

Returns which axes exist on the chart.

```python
def hasAxis(self, aixsType : int, isPrimary : bool) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| aixsType | int |  |
| isPrimary | bool |  |

**Returns:** bool

### isCellReferedByChart(int, int, int) {#iscellreferedbychart}

Returns whether the cell refered by the chart.

```python
def isCellReferedByChart(self, sheetIndex : int, rowIndex : int, columnIndex : int) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| sheetIndex | int |  |
| rowIndex | int | The row index |
| columnIndex | int | The column index |

**Returns:** bool

### isChartDataChanged() {#ischartdatachanged}

Detects if a chart's data source has changed.

```python
def isChartDataChanged(self) -> bool
```

**Returns:** bool

### isRectangularCornered() {#isrectangularcornered}

Gets a value indicating whether the chart area is rectangular cornered. Default is true.

```python
def isRectangularCornered(self) -> bool
```

**Returns:** bool

### isReferedByChart(int, int) {#isreferedbychart}

:deprecated: Use Chart.IsCellReferedByChart(int,int,int) method instead.

```python
def isReferedByChart(self, rowIndex : int, columnIndex : int) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| rowIndex | int |  |
| columnIndex | int |  |

**Returns:** bool

### move(int, int, int, int) {#move}

Moves the chart to a specified location.

```python
def move(self, topRow : int, leftColumn : int, bottomRow : int, rightColumn : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| topRow | int | Upper left row index. |
| leftColumn | int | Upper left column index. |
| bottomRow | int | Lower right row index |
| rightColumn | int | Lower right column index |

**Returns:** None

### refreshPivotData() {#refreshpivotdata}

Refreshes chart's data from pivot table.

```python
def refreshPivotData(self) -> None
```

**Returns:** None

### setAutoScaling(bool) {#setautoscaling}

True if Microsoft Excel scales a 3-D chart so that it's closer in size to the equivalent 2-D chart. The RightAngleAxes property must be True.

```python
def setAutoScaling(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setChartDataRange(str, bool) {#setchartdatarange}

Specifies data range for a chart.

```python
def setChartDataRange(self, area : str, isVertical : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| area | str | Specifies values from which to plot the data series |
| isVertical | bool | Specifies whether to plot the series from a range of cell values by row or by column. |

**Returns:** None

### setDepthPercent(int) {#setdepthpercent}

Represents the depth of a 3-D chart as a percentage of the chart width (between 20 and 2000 percent).

```python
def setDepthPercent(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setDisplayNaAsBlank(bool) {#setdisplaynaasblank}

Indicates whether to display #N/A as a blank value.

```python
def setDisplayNaAsBlank(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setElevation(int) {#setelevation}

Represents the elevation of the 3-D chart view, in degrees.

```python
def setElevation(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setFirstSliceAngle(int) {#setfirstsliceangle}

Sets the angle of the first pie-chart or doughnut-chart slice, in degrees (clockwise from vertical). Applies only to pie, 3-D pie, and doughnut charts, 0 to 360.

```python
def setFirstSliceAngle(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setGapDepth(int) {#setgapdepth}

Sets the distance between the data series in a 3-D chart, as a percentage of the marker width. The value of this property must be between 0 and 500.

```python
def setGapDepth(self, value : int) -> None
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

### setHeightPercent(int) {#setheightpercent}

Returns or sets the height of a 3-D chart as a percentage of the chart width (between 5 and 500 percent).

```python
def setHeightPercent(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setHidePivotFieldButtons(bool) {#sethidepivotfieldbuttons}

Indicates whether hide the pivot chart field buttons only when the chart is PivotChart.

```python
def setHidePivotFieldButtons(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setName(str) {#setname}

Sets the name of the chart.

```python
def setName(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setPerspective(int) {#setperspective}

Returns or sets the perspective for the three鈥慸imensional chart view. Must be between 0 and 100. This property is ignored if the RightAngleAxes property is True.

```python
def setPerspective(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setPivotSource(str) {#setpivotsource}

The source is the data of the pivot table. If PivotSource is not empty, the chart is PivotChart.

```python
def setPivotSource(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setPlacement(int) {#setplacement}

Represents the way the chart is attached to the cells below it. See PlacementType

```python
def setPlacement(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setPlotEmptyCellsType(int) {#setplotemptycellstype}

Sets how to plot the empty cells. See PlotEmptyCellsType

```python
def setPlotEmptyCellsType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setPlotVisibleCells(bool) {#setplotvisiblecells}

:deprecated: Use PlotVisibleCellsOnly property instead.

```python
def setPlotVisibleCells(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setPlotVisibleCellsOnly(bool) {#setplotvisiblecellsonly}

Indicates whether plot visible cells only.

```python
def setPlotVisibleCellsOnly(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setPrintSize(int) {#setprintsize}

Sets the printed chart size. See PrintSizeType

```python
def setPrintSize(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setRectangularCornered(bool) {#setrectangularcornered}

Sets a value indicating whether the chart area is rectangular cornered. Default is true.

```python
def setRectangularCornered(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setRightAngleAxes(bool) {#setrightangleaxes}

True if the chart axes are at right angles. Applies only for 3-D charts(except Column3D and 3-D Pie Charts).

```python
def setRightAngleAxes(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setRotationAngle(int) {#setrotationangle}

Represents the rotation of the 3-D chart view (the rotation of the plot area around the z-axis, in degrees).

```python
def setRotationAngle(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setShowDataTable(bool) {#setshowdatatable}

Sets a value indicating whether the chart displays a data table.

```python
def setShowDataTable(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setShowLegend(bool) {#setshowlegend}

Sets a value indicating whether the chart legend will be displayed. Default is true.

```python
def setShowLegend(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setSizeWithWindow(bool) {#setsizewithwindow}

True if Microsoft Excel resizes the chart to match the size of the chart sheet window.

```python
def setSizeWithWindow(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setStyle(int) {#setstyle}

Sets the builtin style.

```python
def setStyle(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setType(int) {#settype}

Sets a chart's type. See ChartType

```python
def setType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setWallsAndGridlines2D(bool) {#setwallsandgridlines2d}

True if gridlines are drawn two-dimensionally on a 3-D chart.

```python
def setWallsAndGridlines2D(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### switchRowColumn() {#switchrowcolumn}

Switches row/column.

```python
def switchRowColumn(self) -> bool
```

**Returns:** bool

### toImage(str) {#toimage}

Creates the chart image and saves it to a file. The extension of the file name determines the format of the image.

```python
def toImage(self, imageFile : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| imageFile | str | The image file name with full path. |

**Returns:** None

### toImage(str, ImageFormat) {#toimage_1}

:deprecated: Use Chart.ToImage(string, ImageType) method instead.

```python
def toImage(self, imageFile : str, imageFormat : ImageFormat) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| imageFile | str |  |
| imageFormat | ImageFormat |  |

**Returns:** None

### toImage(str, int) {#toimage_2}

Creates the chart image and saves it to a file in the specified image type.

```python
def toImage(self, imageFile : str, imageType : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| imageFile | str | The image file name with full path. |
| imageType | int | ImageType. The image type in which to save the image. |

**Returns:** None

### toImage(str, int) {#toimage_3}

:deprecated: Use Chart.ToImage(string,ImageOrPrintOptions) method instead.

```python
def toImage(self, imageFile : str, jpegQuality : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| imageFile | str |  |
| jpegQuality | int |  |

**Returns:** None

### toImage(str, ImageOrPrintOptions) {#toimage_4}

Creates the chart image and saves it to a file. The extension of the file name determines the format of the image.

```python
def toImage(self, imageFile : str, options : ImageOrPrintOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| imageFile | str | The image file name with full path. |
| options | ImageOrPrintOptions | Additional image creation options |

**Returns:** None

### toImage(OutputStream, ImageOrPrintOptions) {#toimage_5}

Creates the chart image and saves it to a stream in the specified format.

```python
def toImage(self, stream : OutputStream, options : ImageOrPrintOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | OutputStream | The output stream. |
| options | ImageOrPrintOptions | Additional image creation options |

**Returns:** None

### toPdf(str) {#topdf}

Saves the chart to a pdf file.

```python
def toPdf(self, fileName : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| fileName | str | the pdf file name with full path |

**Returns:** None

### toPdf(str, float, float, int, int) {#topdf_1}

Saves the chart to a pdf file.

```python
def toPdf(self, fileName : str, desiredPageWidth : float, desiredPageHeight : float, hAlignmentType : int, vAlignmentType : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| fileName | str | the pdf file name with full path |
| desiredPageWidth | float | The desired page width in inches. |
| desiredPageHeight | float | The desired page height in inches. |
| hAlignmentType | int | PageLayoutAlignmentType. The chart horizontal alignment type in the output page. |
| vAlignmentType | int | PageLayoutAlignmentType. The chart vertical alignment type in the output page. |

**Returns:** None

### toPdf(OutputStream) {#topdf_2}

Creates the chart pdf and saves it to a stream.

```python
def toPdf(self, stream : OutputStream) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | OutputStream | The output stream. |

**Returns:** None

### toPdf(OutputStream, float, float, int, int) {#topdf_3}

Creates the chart pdf and saves it to a stream.

```python
def toPdf(self, stream : OutputStream, desiredPageWidth : float, desiredPageHeight : float, hAlignmentType : int, vAlignmentType : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | OutputStream | The output stream. |
| desiredPageWidth | float | The desired page width in inches. |
| desiredPageHeight | float | The desired page height in inches. |
| hAlignmentType | int | PageLayoutAlignmentType. The chart horizontal alignment type in the output page. |
| vAlignmentType | int | PageLayoutAlignmentType. The chart vertical alignment type in the output page. |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

