---
title: "Trendline Class"
linktitle: "Trendline"
articleTitle: "Trendline"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.Trendline class. Represents a trendline in a chart."
type: docs
weight: 7760
url: "/python-java/asposecells.api/trendline/"
keywords: "Trendline, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## Trendline class

Represents a trendline in a chart.

```python
class Trendline : Line
```

## Methods

| Name | Description |
| --- | --- |
| [getBackward](#getbackward)() | Returns or sets the number of periods (or units on a scatter chart) that the trendline extends backward. The number of periods must be greater than or equal to zero. If the chart type is column ,the number of periods must be between 0 and 0.5 |
| [getBeginArrowLength](../../asposecells.api/line/#getbeginarrowlength)() | Specifies the length of the arrowhead for the begin of a line. See MsoArrowheadLength |
| [getBeginArrowWidth](../../asposecells.api/line/#getbeginarrowwidth)() | Specifies the width of the arrowhead for the begin of a line. See MsoArrowheadWidth |
| [getBeginType](../../asposecells.api/line/#getbegintype)() | Specifies an arrowhead for the begin of a line. See MsoArrowheadStyle |
| [getCapType](../../asposecells.api/line/#getcaptype)() | Specifies the ending caps. See LineCapType |
| [getColor](../../asposecells.api/line/#getcolor)() | Represents the Color of the line. |
| [getCompoundType](../../asposecells.api/line/#getcompoundtype)() | Specifies the compound line type See MsoLineStyle |
| [getDashType](../../asposecells.api/line/#getdashtype)() | Specifies the dash line type See MsoLineDashStyle |
| [getDataLabels](#getdatalabels)() | Represents the DataLabels object for the specified series. |
| [getDisplayEquation](#getdisplayequation)() | Represents if the equation for the trendline is displayed on the chart (in the same data label as the R-squared value). Setting this property to True automatically turns on data labels. |
| [getDisplayRSquared](#getdisplayrsquared)() | Represents if the R-squared value of the trendline is displayed on the chart (in the same data label as the equation). Setting this property to True automatically turns on data labels. |
| [getEndArrowLength](../../asposecells.api/line/#getendarrowlength)() | Specifies the length of the arrowhead for the end of a line. See MsoArrowheadLength |
| [getEndArrowWidth](../../asposecells.api/line/#getendarrowwidth)() | Specifies the width of the arrowhead for the end of a line. See MsoArrowheadWidth |
| [getEndType](../../asposecells.api/line/#getendtype)() | Specifies an arrowhead for the end of a line. See MsoArrowheadStyle |
| [getFormattingType](../../asposecells.api/line/#getformattingtype)() | Gets format type. See ChartLineFormattingType |
| [getForward](#getforward)() | Returns or sets the number of periods (or units on a scatter chart) that the trendline extends forward. The number of periods must be greater than or equal to zero. |
| [getGradientFill](../../asposecells.api/line/#getgradientfill)() | Represents gradient fill. |
| [getIntercept](#getintercept)() | Returns or sets the point where the trendline crosses the value axis. |
| [getJoinType](../../asposecells.api/line/#getjointype)() | Specifies the joining caps. See LineJoinType |
| [getLegendEntry](#getlegendentry)() | Gets the legend entry according to this trendline |
| [getName](#getname)() | Returns the name of the trendline. |
| [getOrder](#getorder)() | Returns or sets the trendline order (an integer greater than 1) when the trendline type is Polynomial. The order must be between 2 and 6. |
| [getPeriod](#getperiod)() | Returns or sets the period for the moving-average trendline. |
| [getStyle](../../asposecells.api/line/#getstyle)() | Represents the style of the line. See LineType |
| [getThemeColor](../../asposecells.api/line/#getthemecolor)() | Gets the theme color. |
| [getTransparency](../../asposecells.api/line/#gettransparency)() | Returns or sets the degree of transparency of the line as a value from 0.0 (opaque) through 1.0 (clear). |
| [getType](#gettype)() | Returns the trendline type. See TrendlineType |
| [getWeight](../../asposecells.api/line/#getweight)() | Gets the WeightType of the line. See WeightType |
| [getWeightPt](../../asposecells.api/line/#getweightpt)() | Gets the weight of the line in unit of points. |
| [getWeightPx](../../asposecells.api/line/#getweightpx)() | Gets the weight of the line in unit of pixels. |
| [isAuto](../../asposecells.api/line/#isauto)() | Indicates whether this line style is auto assigned. |
| [isAutomaticColor](../../asposecells.api/line/#isautomaticcolor)() | Indicates whether the color of line is automatic assigned. |
| [isInterceptAuto](#isinterceptauto)() | Indicates whether Microsoft Workbook automatically determines the intercept of the trendline. |
| [isNameAuto](#isnameauto)() | Returns if Microsoft Excel automatically determines the name of the trendline. |
| [isVisible](../../asposecells.api/line/#isvisible)() | Represents whether the line is visible. |
| [setAuto](../../asposecells.api/line/#setauto)(bool) | Indicates whether this line style is auto assigned. |
| [setBackward](#setbackward)(float) | Returns or sets the number of periods (or units on a scatter chart) that the trendline extends backward. The number of periods must be greater than or equal to zero. If the chart type is column ,the number of periods must be between 0 and 0.5 |
| [setBeginArrowLength](../../asposecells.api/line/#setbeginarrowlength)(int) | Specifies the length of the arrowhead for the begin of a line. See MsoArrowheadLength |
| [setBeginArrowWidth](../../asposecells.api/line/#setbeginarrowwidth)(int) | Specifies the width of the arrowhead for the begin of a line. See MsoArrowheadWidth |
| [setBeginType](../../asposecells.api/line/#setbegintype)(int) | Specifies an arrowhead for the begin of a line. See MsoArrowheadStyle |
| [setCapType](../../asposecells.api/line/#setcaptype)(int) | Specifies the ending caps. See LineCapType |
| [setColor](../../asposecells.api/line/#setcolor)(Color) | Represents the Color of the line. |
| [setCompoundType](../../asposecells.api/line/#setcompoundtype)(int) | Specifies the compound line type See MsoLineStyle |
| [setDashType](../../asposecells.api/line/#setdashtype)(int) | Specifies the dash line type See MsoLineDashStyle |
| [setDisplayEquation](#setdisplayequation)(bool) | Represents if the equation for the trendline is displayed on the chart (in the same data label as the R-squared value). Setting this property to True automatically turns on data labels. |
| [setDisplayRSquared](#setdisplayrsquared)(bool) | Represents if the R-squared value of the trendline is displayed on the chart (in the same data label as the equation). Setting this property to True automatically turns on data labels. |
| [setEndArrowLength](../../asposecells.api/line/#setendarrowlength)(int) | Specifies the length of the arrowhead for the end of a line. See MsoArrowheadLength |
| [setEndArrowWidth](../../asposecells.api/line/#setendarrowwidth)(int) | Specifies the width of the arrowhead for the end of a line. See MsoArrowheadWidth |
| [setEndType](../../asposecells.api/line/#setendtype)(int) | Specifies an arrowhead for the end of a line. See MsoArrowheadStyle |
| [setFormattingType](../../asposecells.api/line/#setformattingtype)(int) | Sets format type. See ChartLineFormattingType |
| [setForward](#setforward)(float) | Returns or sets the number of periods (or units on a scatter chart) that the trendline extends forward. The number of periods must be greater than or equal to zero. |
| [setIntercept](#setintercept)(float) | Returns or sets the point where the trendline crosses the value axis. |
| [setInterceptAuto](#setinterceptauto)(bool) | Sets whether Microsoft Workbook automatically determines the intercept of the trendline. |
| [setJoinType](../../asposecells.api/line/#setjointype)(int) | Specifies the joining caps. See LineJoinType |
| [setName](#setname)(str) | Returns the name of the trendline. |
| [setNameAuto](#setnameauto)(bool) | Returns if Microsoft Excel automatically determines the name of the trendline. |
| [setOrder](#setorder)(int) | Returns or sets the trendline order (an integer greater than 1) when the trendline type is Polynomial. The order must be between 2 and 6. |
| [setPeriod](#setperiod)(int) | Returns or sets the period for the moving-average trendline. |
| [setStyle](../../asposecells.api/line/#setstyle)(int) | Represents the style of the line. See LineType |
| [setThemeColor](../../asposecells.api/line/#setthemecolor)(ThemeColor) | Sets the theme color. |
| [setTransparency](../../asposecells.api/line/#settransparency)(float) | Returns or sets the degree of transparency of the line as a value from 0.0 (opaque) through 1.0 (clear). |
| [setVisible](../../asposecells.api/line/#setvisible)(bool) | Represents whether the line is visible. |
| [setWeight](../../asposecells.api/line/#setweight)(int) | Sets the WeightType of the line. See WeightType |
| [setWeightPt](../../asposecells.api/line/#setweightpt)(float) | Sets the weight of the line in unit of points. |
| [setWeightPx](../../asposecells.api/line/#setweightpx)(float) | Sets the weight of the line in unit of pixels. |

### getBackward() {#getbackward}

Returns or sets the number of periods (or units on a scatter chart) that the trendline extends backward. The number of periods must be greater than or equal to zero. If the chart type is column ,the number of periods must be between 0 and 0.5

```python
def getBackward(self) -> float
```

**Returns:** float

### getDataLabels() {#getdatalabels}

Represents the DataLabels object for the specified series.

```python
def getDataLabels(self) -> DataLabels
```

**Returns:** [DataLabels](../../../asposecells.api/datalabels/)

### getDisplayEquation() {#getdisplayequation}

Represents if the equation for the trendline is displayed on the chart (in the same data label as the R-squared value). Setting this property to True automatically turns on data labels.

```python
def getDisplayEquation(self) -> bool
```

**Returns:** bool

### getDisplayRSquared() {#getdisplayrsquared}

Represents if the R-squared value of the trendline is displayed on the chart (in the same data label as the equation). Setting this property to True automatically turns on data labels.

```python
def getDisplayRSquared(self) -> bool
```

**Returns:** bool

### getForward() {#getforward}

Returns or sets the number of periods (or units on a scatter chart) that the trendline extends forward. The number of periods must be greater than or equal to zero.

```python
def getForward(self) -> float
```

**Returns:** float

### getIntercept() {#getintercept}

Returns or sets the point where the trendline crosses the value axis.

```python
def getIntercept(self) -> float
```

**Returns:** float

### getLegendEntry() {#getlegendentry}

Gets the legend entry according to this trendline

```python
def getLegendEntry(self) -> LegendEntry
```

**Returns:** [LegendEntry](../../../asposecells.api/legendentry/)

### getName() {#getname}

Returns the name of the trendline.

```python
def getName(self) -> str
```

**Returns:** str

### getOrder() {#getorder}

Returns or sets the trendline order (an integer greater than 1) when the trendline type is Polynomial. The order must be between 2 and 6.

```python
def getOrder(self) -> int
```

**Returns:** int

### getPeriod() {#getperiod}

Returns or sets the period for the moving-average trendline.

```python
def getPeriod(self) -> int
```

**Returns:** int

### getType() {#gettype}

Returns the trendline type. See TrendlineType

```python
def getType(self) -> int
```

**Returns:** int

### isInterceptAuto() {#isinterceptauto}

Indicates whether Microsoft Workbook automatically determines the intercept of the trendline.

```python
def isInterceptAuto(self) -> bool
```

**Returns:** bool

### isNameAuto() {#isnameauto}

Returns if Microsoft Excel automatically determines the name of the trendline.

```python
def isNameAuto(self) -> bool
```

**Returns:** bool

### setBackward(float) {#setbackward}

Returns or sets the number of periods (or units on a scatter chart) that the trendline extends backward. The number of periods must be greater than or equal to zero. If the chart type is column ,the number of periods must be between 0 and 0.5

```python
def setBackward(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setDisplayEquation(bool) {#setdisplayequation}

Represents if the equation for the trendline is displayed on the chart (in the same data label as the R-squared value). Setting this property to True automatically turns on data labels.

```python
def setDisplayEquation(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setDisplayRSquared(bool) {#setdisplayrsquared}

Represents if the R-squared value of the trendline is displayed on the chart (in the same data label as the equation). Setting this property to True automatically turns on data labels.

```python
def setDisplayRSquared(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setForward(float) {#setforward}

Returns or sets the number of periods (or units on a scatter chart) that the trendline extends forward. The number of periods must be greater than or equal to zero.

```python
def setForward(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setIntercept(float) {#setintercept}

Returns or sets the point where the trendline crosses the value axis.

```python
def setIntercept(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setInterceptAuto(bool) {#setinterceptauto}

Sets whether Microsoft Workbook automatically determines the intercept of the trendline.

```python
def setInterceptAuto(self, isInterceptAuto : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| isInterceptAuto | bool |  |

**Returns:** None

### setName(str) {#setname}

Returns the name of the trendline.

```python
def setName(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setNameAuto(bool) {#setnameauto}

Returns if Microsoft Excel automatically determines the name of the trendline.

```python
def setNameAuto(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setOrder(int) {#setorder}

Returns or sets the trendline order (an integer greater than 1) when the trendline type is Polynomial. The order must be between 2 and 6.

```python
def setOrder(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setPeriod(int) {#setperiod}

Returns or sets the period for the moving-average trendline.

```python
def setPeriod(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### See Also

* class [Line](../line/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

