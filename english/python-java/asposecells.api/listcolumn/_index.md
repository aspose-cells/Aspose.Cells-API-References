---
title: "ListColumn Class"
linktitle: "ListColumn"
articleTitle: "ListColumn"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.ListColumn class. Represents a column in a Table."
type: docs
weight: 3800
url: "/python-java/asposecells.api/listcolumn/"
keywords: "ListColumn, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## ListColumn class

Represents a column in a Table.

```python
class ListColumn
```

## Methods

| Name | Description |
| --- | --- |
| [getCustomCalculatedFormula](#getcustomcalculatedformula)(bool, bool) | Gets the formula of this list column. |
| [getCustomTotalsRowFormula](#getcustomtotalsrowformula)(bool, bool) | Gets the formula of totals row of this list column. |
| [getDataStyle](#getdatastyle)() | Gets the style of the data in this column of the table. |
| [getFormula](#getformula)() | Gets the formula of the list column. |
| [getName](#getname)() | Gets the name of the column. |
| [getRange](#getrange)() | Gets the range of this list column. |
| [getTotalsCalculation](#gettotalscalculation)() | Gets the type of calculation in the Totals row of the list column. See TotalsCalculation |
| [getTotalsRowLabel](#gettotalsrowlabel)() | Gets the display labels of total row. |
| [isArrayFormula](#isarrayformula)() | Indicates whether the fomula is array formula. |
| [setCustomCalculatedFormula](#setcustomcalculatedformula)(str, bool, bool) | Sets the formula for this list column. |
| [setCustomTotalsRowFormula](#setcustomtotalsrowformula)(str, bool, bool) | Gets the formula of totals row of this list column. |
| [setDataStyle](#setdatastyle)(Style) | Sets the style of the data in this column of the table. |
| [setFormula](#setformula)(str) | Sets the formula of the list column. |
| [setName](#setname)(str) | Sets the name of the column. |
| [setTotalsCalculation](#settotalscalculation)(int) | Sets the type of calculation in the Totals row of the list column. See TotalsCalculation |
| [setTotalsRowLabel](#settotalsrowlabel)(str) | Sets the display labels of total row. |

### getCustomCalculatedFormula(bool, bool) {#getcustomcalculatedformula}

Gets the formula of this list column.

```python
def getCustomCalculatedFormula(self, isR1C1 : bool, isLocal : bool) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| isR1C1 | bool | Whether the formula needs to be formatted as R1C1. |
| isLocal | bool | Whether the formula needs to be formatted by locale. |

**Returns:** The formula of this list column.

### getCustomTotalsRowFormula(bool, bool) {#getcustomtotalsrowformula}

Gets the formula of totals row of this list column.

```python
def getCustomTotalsRowFormula(self, isR1C1 : bool, isLocal : bool) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| isR1C1 | bool | Whether the formula needs to be formatted as R1C1. |
| isLocal | bool | Whether the formula needs to be formatted by locale. |

**Returns:** The formula of this list column.

### getDataStyle() {#getdatastyle}

Gets the style of the data in this column of the table.

```python
def getDataStyle(self) -> Style
```

**Returns:** [Style](../../../asposecells.api/style/)

### getFormula() {#getformula}

Gets the formula of the list column.

```python
def getFormula(self) -> str
```

**Returns:** str

### getName() {#getname}

Gets the name of the column.

```python
def getName(self) -> str
```

**Returns:** str

### getRange() {#getrange}

Gets the range of this list column.

```python
def getRange(self) -> Range
```

**Returns:** [Range](../../../asposecells.api/range/)

### getTotalsCalculation() {#gettotalscalculation}

Gets the type of calculation in the Totals row of the list column. See TotalsCalculation

```python
def getTotalsCalculation(self) -> int
```

**Returns:** int

### getTotalsRowLabel() {#gettotalsrowlabel}

Gets the display labels of total row.

```python
def getTotalsRowLabel(self) -> str
```

**Returns:** str

### isArrayFormula() {#isarrayformula}

Indicates whether the fomula is array formula.

```python
def isArrayFormula(self) -> bool
```

**Returns:** bool

### setCustomCalculatedFormula(str, bool, bool) {#setcustomcalculatedformula}

Sets the formula for this list column.

```python
def setCustomCalculatedFormula(self, formula : str, isR1C1 : bool, isLocal : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| formula | str | the formula for this list column. |
| isR1C1 | bool | Whether the formula needs to be formatted as R1C1. |
| isLocal | bool | Whether the formula needs to be formatted by locale. |

**Returns:** None

### setCustomTotalsRowFormula(str, bool, bool) {#setcustomtotalsrowformula}

Gets the formula of totals row of this list column.

```python
def setCustomTotalsRowFormula(self, formula : str, isR1C1 : bool, isLocal : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| formula | str | the formula for this list column. |
| isR1C1 | bool | Whether the formula needs to be formatted as R1C1. |
| isLocal | bool | Whether the formula needs to be formatted by locale. |

**Returns:** None

### setDataStyle(Style) {#setdatastyle}

Sets the style of the data in this column of the table.

```python
def setDataStyle(self, style : Style) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| style | Style |  |

**Returns:** None

### setFormula(str) {#setformula}

Sets the formula of the list column.

```python
def setFormula(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setName(str) {#setname}

Sets the name of the column.

```python
def setName(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setTotalsCalculation(int) {#settotalscalculation}

Sets the type of calculation in the Totals row of the list column. See TotalsCalculation

```python
def setTotalsCalculation(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setTotalsRowLabel(str) {#settotalsrowlabel}

Sets the display labels of total row.

```python
def setTotalsRowLabel(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

