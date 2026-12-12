---
title: "ErrorBar Class"
linktitle: "ErrorBar"
articleTitle: "ErrorBar"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.ErrorBar class. Represents error bar of data series."
type: docs
weight: 2280
url: "/python-java/asposecells.api/errorbar/"
keywords: "ErrorBar, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## ErrorBar class

Represents error bar of data series.

```python
class ErrorBar : Line
```

## Methods

| Name | Description |
| --- | --- |
| [getAmount](#getamount)() | Represents the amount of error bar. |
| [getBeginArrowLength](../../asposecells.api/line/#getbeginarrowlength)() | Specifies the length of the arrowhead for the begin of a line. See MsoArrowheadLength |
| [getBeginArrowWidth](../../asposecells.api/line/#getbeginarrowwidth)() | Specifies the width of the arrowhead for the begin of a line. See MsoArrowheadWidth |
| [getBeginType](../../asposecells.api/line/#getbegintype)() | Specifies an arrowhead for the begin of a line. See MsoArrowheadStyle |
| [getCapType](../../asposecells.api/line/#getcaptype)() | Specifies the ending caps. See LineCapType |
| [getColor](../../asposecells.api/line/#getcolor)() | Represents the Color of the line. |
| [getCompoundType](../../asposecells.api/line/#getcompoundtype)() | Specifies the compound line type See MsoLineStyle |
| [getDashType](../../asposecells.api/line/#getdashtype)() | Specifies the dash line type See MsoLineDashStyle |
| [getDisplayType](#getdisplaytype)() | Represents the display type of error bar. See ErrorBarDisplayType |
| [getEndArrowLength](../../asposecells.api/line/#getendarrowlength)() | Specifies the length of the arrowhead for the end of a line. See MsoArrowheadLength |
| [getEndArrowWidth](../../asposecells.api/line/#getendarrowwidth)() | Specifies the width of the arrowhead for the end of a line. See MsoArrowheadWidth |
| [getEndType](../../asposecells.api/line/#getendtype)() | Specifies an arrowhead for the end of a line. See MsoArrowheadStyle |
| [getFormattingType](../../asposecells.api/line/#getformattingtype)() | Gets format type. See ChartLineFormattingType |
| [getGradientFill](../../asposecells.api/line/#getgradientfill)() | Represents gradient fill. |
| [getJoinType](../../asposecells.api/line/#getjointype)() | Specifies the joining caps. See LineJoinType |
| [getMinusValue](#getminusvalue)() | Represents negative error amount when error bar type is Custom. |
| [getPlusValue](#getplusvalue)() | Represents positive error amount when error bar type is Custom. |
| [getShowMarkerTTop](#getshowmarkerttop)() | Indicates if formatting error bars with a T-top. |
| [getStyle](../../asposecells.api/line/#getstyle)() | Represents the style of the line. See LineType |
| [getThemeColor](../../asposecells.api/line/#getthemecolor)() | Gets the theme color. |
| [getTransparency](../../asposecells.api/line/#gettransparency)() | Returns or sets the degree of transparency of the line as a value from 0.0 (opaque) through 1.0 (clear). |
| [getType](#gettype)() | Represents error bar amount type. See ErrorBarType |
| [getWeight](../../asposecells.api/line/#getweight)() | Gets the WeightType of the line. See WeightType |
| [getWeightPt](../../asposecells.api/line/#getweightpt)() | Gets the weight of the line in unit of points. |
| [getWeightPx](../../asposecells.api/line/#getweightpx)() | Gets the weight of the line in unit of pixels. |
| [isAuto](../../asposecells.api/line/#isauto)() | Indicates whether this line style is auto assigned. |
| [isAutomaticColor](../../asposecells.api/line/#isautomaticcolor)() | Indicates whether the color of line is automatic assigned. |
| [isVisible](../../asposecells.api/line/#isvisible)() | Represents whether the line is visible. |
| [setAmount](#setamount)(float) | Represents the amount of error bar. |
| [setAuto](../../asposecells.api/line/#setauto)(bool) | Indicates whether this line style is auto assigned. |
| [setBeginArrowLength](../../asposecells.api/line/#setbeginarrowlength)(int) | Specifies the length of the arrowhead for the begin of a line. See MsoArrowheadLength |
| [setBeginArrowWidth](../../asposecells.api/line/#setbeginarrowwidth)(int) | Specifies the width of the arrowhead for the begin of a line. See MsoArrowheadWidth |
| [setBeginType](../../asposecells.api/line/#setbegintype)(int) | Specifies an arrowhead for the begin of a line. See MsoArrowheadStyle |
| [setCapType](../../asposecells.api/line/#setcaptype)(int) | Specifies the ending caps. See LineCapType |
| [setColor](../../asposecells.api/line/#setcolor)(Color) | Represents the Color of the line. |
| [setCompoundType](../../asposecells.api/line/#setcompoundtype)(int) | Specifies the compound line type See MsoLineStyle |
| [setDashType](../../asposecells.api/line/#setdashtype)(int) | Specifies the dash line type See MsoLineDashStyle |
| [setDisplayType](#setdisplaytype)(int) | Represents the display type of error bar. See ErrorBarDisplayType |
| [setEndArrowLength](../../asposecells.api/line/#setendarrowlength)(int) | Specifies the length of the arrowhead for the end of a line. See MsoArrowheadLength |
| [setEndArrowWidth](../../asposecells.api/line/#setendarrowwidth)(int) | Specifies the width of the arrowhead for the end of a line. See MsoArrowheadWidth |
| [setEndType](../../asposecells.api/line/#setendtype)(int) | Specifies an arrowhead for the end of a line. See MsoArrowheadStyle |
| [setFormattingType](../../asposecells.api/line/#setformattingtype)(int) | Sets format type. See ChartLineFormattingType |
| [setJoinType](../../asposecells.api/line/#setjointype)(int) | Specifies the joining caps. See LineJoinType |
| [setMinusValue](#setminusvalue)(str) | Represents negative error amount when error bar type is Custom. |
| [setPlusValue](#setplusvalue)(str) | Represents positive error amount when error bar type is Custom. |
| [setShowMarkerTTop](#setshowmarkerttop)(bool) | Indicates if formatting error bars with a T-top. |
| [setStyle](../../asposecells.api/line/#setstyle)(int) | Represents the style of the line. See LineType |
| [setThemeColor](../../asposecells.api/line/#setthemecolor)(ThemeColor) | Sets the theme color. |
| [setTransparency](../../asposecells.api/line/#settransparency)(float) | Returns or sets the degree of transparency of the line as a value from 0.0 (opaque) through 1.0 (clear). |
| [setType](#settype)(int) | Represents error bar amount type. See ErrorBarType |
| [setVisible](../../asposecells.api/line/#setvisible)(bool) | Represents whether the line is visible. |
| [setWeight](../../asposecells.api/line/#setweight)(int) | Sets the WeightType of the line. See WeightType |
| [setWeightPt](../../asposecells.api/line/#setweightpt)(float) | Sets the weight of the line in unit of points. |
| [setWeightPx](../../asposecells.api/line/#setweightpx)(float) | Sets the weight of the line in unit of pixels. |

### getAmount() {#getamount}

Represents the amount of error bar.

```python
def getAmount(self) -> float
```

**Returns:** float

### getDisplayType() {#getdisplaytype}

Represents the display type of error bar. See ErrorBarDisplayType

```python
def getDisplayType(self) -> int
```

**Returns:** int

### getMinusValue() {#getminusvalue}

Represents negative error amount when error bar type is Custom.

```python
def getMinusValue(self) -> str
```

**Returns:** str

### getPlusValue() {#getplusvalue}

Represents positive error amount when error bar type is Custom.

```python
def getPlusValue(self) -> str
```

**Returns:** str

### getShowMarkerTTop() {#getshowmarkerttop}

Indicates if formatting error bars with a T-top.

```python
def getShowMarkerTTop(self) -> bool
```

**Returns:** bool

### getType() {#gettype}

Represents error bar amount type. See ErrorBarType

```python
def getType(self) -> int
```

**Returns:** int

### setAmount(float) {#setamount}

Represents the amount of error bar.

```python
def setAmount(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setDisplayType(int) {#setdisplaytype}

Represents the display type of error bar. See ErrorBarDisplayType

```python
def setDisplayType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setMinusValue(str) {#setminusvalue}

Represents negative error amount when error bar type is Custom.

```python
def setMinusValue(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setPlusValue(str) {#setplusvalue}

Represents positive error amount when error bar type is Custom.

```python
def setPlusValue(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setShowMarkerTTop(bool) {#setshowmarkerttop}

Indicates if formatting error bars with a T-top.

```python
def setShowMarkerTTop(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setType(int) {#settype}

Represents error bar amount type. See ErrorBarType

```python
def setType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### See Also

* class [Line](../line/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

