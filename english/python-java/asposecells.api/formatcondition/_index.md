---
title: "FormatCondition Class"
linktitle: "FormatCondition"
articleTitle: "FormatCondition"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.FormatCondition class. Represents conditional formatting condition."
type: docs
weight: 2770
url: "/python-java/asposecells.api/formatcondition/"
keywords: "FormatCondition, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## FormatCondition class

Represents conditional formatting condition.

```python
class FormatCondition
```

## Methods

| Name | Description |
| --- | --- |
| [getAboveAverage](#getaboveaverage)() | Get the conditional formatting's "AboveAverage" instance. The default instance's rule highlights cells that are above the average for all values in the range. Valid only for type = AboveAverage. |
| [getColorScale](#getcolorscale)() | Get the conditional formatting's "ColorScale" instance. The default instance is a "green-yellow-red" 3ColorScale . Valid only for type = ColorScale. |
| [getDataBar](#getdatabar)() | Get the conditional formatting's "DataBar" instance. The default instance's color is blue. Valid only for type is DataBar. |
| [getFormula1](#getformula1)(bool, bool) | Gets the value or expression associated with this format condition. |
| [getFormula1](#getformula1_1)(bool, bool, int, int) | Gets the value or expression of the conditional formatting of the cell. |
| [getFormula1](#getformula1_2)() | Gets the value or expression associated with conditional formatting. |
| [getFormula1](#getformula1_3)(int, int) | Gets the formula of the conditional formatting of the cell. |
| [getFormula2](#getformula2)(bool, bool) | Gets the value or expression associated with this format condition. |
| [getFormula2](#getformula2_1)(bool, bool, int, int) | Gets the value or expression of the conditional formatting of the cell. |
| [getFormula2](#getformula2_2)() | Gets the value or expression associated with conditional formatting. |
| [getFormula2](#getformula2_3)(int, int) | Gets the formula of the conditional formatting of the cell. |
| [getIconSet](#geticonset)() | Get the conditional formatting's "IconSet" instance. The default instance's IconSetType is TrafficLights31. Valid only for type = IconSet. |
| [getOperator](#getoperator)() | Gets the conditional format operator type. See OperatorType |
| [getPriority](#getpriority)() | The priority of this conditional formatting rule. This value is used to determine which format should be evaluated and rendered. Lower numeric values are higher priority than higher numeric values, where '1' is the highest priority. |
| [getStopIfTrue](#getstopiftrue)() | True, no rules with lower priority may be applied over this rule, when this rule evaluates to true. Only applies for Excel 2007; |
| [getStyle](#getstyle)() | Gets or setts style of conditional formatted cell ranges. |
| [getText](#gettext)() | The text value in a "text contains" conditional formatting rule. Valid only for type = containsText, notContainsText, beginsWith and endsWith. The default value is null. |
| [getTimePeriod](#gettimeperiod)() | The applicable time period in a "date occurrin" conditional formatting rule. Valid only for type is timePeriod. The default value is TimePeriodType.Today. See TimePeriodType |
| [getTop10](#gettop10)() | Get the conditional formatting's "Top10" instance. The default instance's rule highlights cells whose values fall in the top 10 bracket. Valid only for type is Top10. |
| [getType](#gettype)() | Gets whether the conditional format Type. See FormatConditionType |
| [setFormula1](#setformula1)(str, bool, bool) | Sets the value or expression associated with this format condition. |
| [setFormula1](#setformula1_1)(str) | Sets the value or expression associated with conditional formatting. |
| [setFormula2](#setformula2)(str, bool, bool) | Sets the value or expression associated with this format condition. |
| [setFormula2](#setformula2_1)(str) | Sets the value or expression associated with conditional formatting. |
| [setFormulas](#setformulas)(str, str, bool, bool) | Sets the value or expression associated with this format condition. |
| [setOperator](#setoperator)(int) | Sets the conditional format operator type. See OperatorType |
| [setPriority](#setpriority)(int) | The priority of this conditional formatting rule. This value is used to determine which format should be evaluated and rendered. Lower numeric values are higher priority than higher numeric values, where '1' is the highest priority. |
| [setStopIfTrue](#setstopiftrue)(bool) | True, no rules with lower priority may be applied over this rule, when this rule evaluates to true. Only applies for Excel 2007; |
| [setStyle](#setstyle)(Style) | Gets or setts style of conditional formatted cell ranges. |
| [setText](#settext)(str) | The text value in a "text contains" conditional formatting rule. Valid only for type = containsText, notContainsText, beginsWith and endsWith. The default value is null. |
| [setTimePeriod](#settimeperiod)(int) | The applicable time period in a "date occurrin" conditional formatting rule. Valid only for type is timePeriod. The default value is TimePeriodType.Today. See TimePeriodType |
| [setType](#settype)(int) | Sets whether the conditional format Type. See FormatConditionType |

### getAboveAverage() {#getaboveaverage}

Get the conditional formatting's "AboveAverage" instance. The default instance's rule highlights cells that are above the average for all values in the range. Valid only for type = AboveAverage.

```python
def getAboveAverage(self) -> AboveAverage
```

**Returns:** [AboveAverage](../../../asposecells.api/aboveaverage/)

### getColorScale() {#getcolorscale}

Get the conditional formatting's "ColorScale" instance. The default instance is a "green-yellow-red" 3ColorScale . Valid only for type = ColorScale.

```python
def getColorScale(self) -> ColorScale
```

**Returns:** [ColorScale](../../../asposecells.api/colorscale/)

### getDataBar() {#getdatabar}

Get the conditional formatting's "DataBar" instance. The default instance's color is blue. Valid only for type is DataBar.

```python
def getDataBar(self) -> DataBar
```

**Returns:** [DataBar](../../../asposecells.api/databar/)

### getFormula1(bool, bool) {#getformula1}

Gets the value or expression associated with this format condition.

```python
def getFormula1(self, isR1C1 : bool, isLocal : bool) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| isR1C1 | bool | Whether the formula needs to be formatted as R1C1. |
| isLocal | bool | Whether the formula needs to be formatted by locale. |

**Returns:** The value or expression associated with this format condition.

### getFormula1(bool, bool, int, int) {#getformula1_1}

Gets the value or expression of the conditional formatting of the cell.

```python
def getFormula1(self, isR1C1 : bool, isLocal : bool, row : int, column : int) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| isR1C1 | bool | Whether the formula needs to be formatted as R1C1. |
| isLocal | bool | Whether the formula needs to be formatted by locale. |
| row | int | The row index. |
| column | int | The column index. |

**Returns:** The value or expression associated with the conditional formatting of the cell.

### getFormula1() {#getformula1_2}

Gets the value or expression associated with conditional formatting.

```python
def getFormula1(self) -> str
```

**Returns:** str

### getFormula1(int, int) {#getformula1_3}

Gets the formula of the conditional formatting of the cell.

```python
def getFormula1(self, row : int, column : int) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | The row index. |
| column | int | The column index. |

**Returns:** The formula.

### getFormula2(bool, bool) {#getformula2}

Gets the value or expression associated with this format condition.

```python
def getFormula2(self, isR1C1 : bool, isLocal : bool) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| isR1C1 | bool | Whether the formula needs to be formatted as R1C1. |
| isLocal | bool | Whether the formula needs to be formatted by locale. |

**Returns:** The value or expression associated with this format condition.

### getFormula2(bool, bool, int, int) {#getformula2_1}

Gets the value or expression of the conditional formatting of the cell.

```python
def getFormula2(self, isR1C1 : bool, isLocal : bool, row : int, column : int) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| isR1C1 | bool | Whether the formula needs to be formatted as R1C1. |
| isLocal | bool | Whether the formula needs to be formatted by locale. |
| row | int | The row index. |
| column | int | The column index. |

**Returns:** The value or expression associated with the conditional formatting of the cell.

### getFormula2() {#getformula2_2}

Gets the value or expression associated with conditional formatting.

```python
def getFormula2(self) -> str
```

**Returns:** str

### getFormula2(int, int) {#getformula2_3}

Gets the formula of the conditional formatting of the cell.

```python
def getFormula2(self, row : int, column : int) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | The row index. |
| column | int | The column index. |

**Returns:** The formula.

### getIconSet() {#geticonset}

Get the conditional formatting's "IconSet" instance. The default instance's IconSetType is TrafficLights31. Valid only for type = IconSet.

```python
def getIconSet(self) -> IconSet
```

**Returns:** [IconSet](../../../asposecells.api/iconset/)

### getOperator() {#getoperator}

Gets the conditional format operator type. See OperatorType

```python
def getOperator(self) -> int
```

**Returns:** int

### getPriority() {#getpriority}

The priority of this conditional formatting rule. This value is used to determine which format should be evaluated and rendered. Lower numeric values are higher priority than higher numeric values, where '1' is the highest priority.

```python
def getPriority(self) -> int
```

**Returns:** int

### getStopIfTrue() {#getstopiftrue}

True, no rules with lower priority may be applied over this rule, when this rule evaluates to true. Only applies for Excel 2007;

```python
def getStopIfTrue(self) -> bool
```

**Returns:** bool

### getStyle() {#getstyle}

Gets or setts style of conditional formatted cell ranges.

```python
def getStyle(self) -> Style
```

**Returns:** [Style](../../../asposecells.api/style/)

### getText() {#gettext}

The text value in a "text contains" conditional formatting rule. Valid only for type = containsText, notContainsText, beginsWith and endsWith. The default value is null.

```python
def getText(self) -> str
```

**Returns:** str

### getTimePeriod() {#gettimeperiod}

The applicable time period in a "date occurrin" conditional formatting rule. Valid only for type is timePeriod. The default value is TimePeriodType.Today. See TimePeriodType

```python
def getTimePeriod(self) -> int
```

**Returns:** int

### getTop10() {#gettop10}

Get the conditional formatting's "Top10" instance. The default instance's rule highlights cells whose values fall in the top 10 bracket. Valid only for type is Top10.

```python
def getTop10(self) -> Top10
```

**Returns:** [Top10](../../../asposecells.api/top10/)

### getType() {#gettype}

Gets whether the conditional format Type. See FormatConditionType

```python
def getType(self) -> int
```

**Returns:** int

### setFormula1(str, bool, bool) {#setformula1}

Sets the value or expression associated with this format condition.

```python
def setFormula1(self, formula : str, isR1C1 : bool, isLocal : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| formula | str | The value or expression associated with this format condition. |
| isR1C1 | bool | Whether the formula is R1C1 formula. |
| isLocal | bool | Whether the formula is locale formatted. |

**Returns:** None

### setFormula1(str) {#setformula1_1}

Sets the value or expression associated with conditional formatting.

```python
def setFormula1(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setFormula2(str, bool, bool) {#setformula2}

Sets the value or expression associated with this format condition.

```python
def setFormula2(self, formula : str, isR1C1 : bool, isLocal : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| formula | str | The value or expression associated with this format condition. |
| isR1C1 | bool | Whether the formula is R1C1 formula. |
| isLocal | bool | Whether the formula is locale formatted. |

**Returns:** None

### setFormula2(str) {#setformula2_1}

Sets the value or expression associated with conditional formatting.

```python
def setFormula2(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setFormulas(str, str, bool, bool) {#setformulas}

Sets the value or expression associated with this format condition.

```python
def setFormulas(self, formula1 : str, formula2 : str, isR1C1 : bool, isLocal : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| formula1 | str | The value or expression associated with this format condition. |
| formula2 | str | The value or expression associated with this format condition. The input format is same with formula1 |
| isR1C1 | bool | Whether the formula is R1C1 formula. |
| isLocal | bool | Whether the formula is locale formatted. |

**Returns:** None

### setOperator(int) {#setoperator}

Sets the conditional format operator type. See OperatorType

```python
def setOperator(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setPriority(int) {#setpriority}

The priority of this conditional formatting rule. This value is used to determine which format should be evaluated and rendered. Lower numeric values are higher priority than higher numeric values, where '1' is the highest priority.

```python
def setPriority(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setStopIfTrue(bool) {#setstopiftrue}

True, no rules with lower priority may be applied over this rule, when this rule evaluates to true. Only applies for Excel 2007;

```python
def setStopIfTrue(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setStyle(Style) {#setstyle}

Gets or setts style of conditional formatted cell ranges.

```python
def setStyle(self, value : Style) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Style |  |

**Returns:** None

### setText(str) {#settext}

The text value in a "text contains" conditional formatting rule. Valid only for type = containsText, notContainsText, beginsWith and endsWith. The default value is null.

```python
def setText(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setTimePeriod(int) {#settimeperiod}

The applicable time period in a "date occurrin" conditional formatting rule. Valid only for type is timePeriod. The default value is TimePeriodType.Today. See TimePeriodType

```python
def setTimePeriod(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setType(int) {#settype}

Sets whether the conditional format Type. See FormatConditionType

```python
def setType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

