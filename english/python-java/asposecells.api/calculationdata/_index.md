---
title: "CalculationData Class"
linktitle: "CalculationData"
articleTitle: "CalculationData"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.CalculationData class. Represents the required data when calculating one function, such as function name, parameters, ...etc."
type: docs
weight: 550
url: "/python-java/asposecells.api/calculationdata/"
keywords: "CalculationData, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## CalculationData class

Represents the required data when calculating one function, such as function name, parameters, ...etc.

```python
class CalculationData
```

## Methods

| Name | Description |
| --- | --- |
| [getCalculatedValue](#getcalculatedvalue)() | Gets the calculated value for this function. |
| [getCell](#getcell)() | Gets the Cell object where the function is. |
| [getCellColumn](#getcellcolumn)() | Gets the column index of the cell where the function is. |
| [getCellRow](#getcellrow)() | Gets the row index of the cell where the function is. |
| [getFunctionName](#getfunctionname)() | Gets the function name to be calculated. |
| [getParamCount](#getparamcount)() | Gets the count of parameters |
| [getParamText](#getparamtext)(int) | Gets the literal text of the parameter at the given index. |
| [getParamValue](#getparamvalue)(int) | Gets the represented value object of the parameter at a given index. |
| [getParamValueInArrayMode](#getparamvalueinarraymode)(int, int, int) | Gets the value(s) of the parameter at a given index. If the parameter is some kind of expression that needs to be calculated, then it will be calculated in array mode. |
| [getWorkbook](#getworkbook)() | Gets the Workbook object where the function is. |
| [getWorksheet](#getworksheet)() | Gets the Worksheet object where the function is. |
| [setCalculatedValue](#setcalculatedvalue)(Any) | Sets the calculated value for this function. |

### getCalculatedValue() {#getcalculatedvalue}

Gets the calculated value for this function.

```python
def getCalculatedValue(self) -> Any
```

**Returns:** Any

### getCell() {#getcell}

Gets the Cell object where the function is.

```python
def getCell(self) -> Cell
```

**Returns:** [Cell](../../../asposecells.api/cell/)

### getCellColumn() {#getcellcolumn}

Gets the column index of the cell where the function is.

```python
def getCellColumn(self) -> int
```

**Returns:** int

### getCellRow() {#getcellrow}

Gets the row index of the cell where the function is.

```python
def getCellRow(self) -> int
```

**Returns:** int

### getFunctionName() {#getfunctionname}

Gets the function name to be calculated.

```python
def getFunctionName(self) -> str
```

**Returns:** str

### getParamCount() {#getparamcount}

Gets the count of parameters

```python
def getParamCount(self) -> int
```

**Returns:** int

### getParamText(int) {#getparamtext}

Gets the literal text of the parameter at the given index.

```python
def getParamText(self, index : int) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | index of the parameter(0 based) |

**Returns:** literal text of the parameter

### getParamValue(int) {#getparamvalue}

Gets the represented value object of the parameter at a given index.

```python
def getParamValue(self, index : int) -> Any
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The index of the parameter(0 based) |

**Returns:** The calculated value of the parameter.

### getParamValueInArrayMode(int, int, int) {#getparamvalueinarraymode}

Gets the value(s) of the parameter at a given index. If the parameter is some kind of expression that needs to be calculated, then it will be calculated in array mode.

```python
def getParamValueInArrayMode(self, index : int, maxRowCount : int, maxColumnCount : int) -> list[list[Any]]
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The index of the parameter(0 based) |
| maxRowCount | int | The row count limit for the returned array. |
| maxColumnCount | int | The column count limit for the returned array. |

**Returns:** An array which contains all items represented by the specified parameter.

### getWorkbook() {#getworkbook}

Gets the Workbook object where the function is.

```python
def getWorkbook(self) -> Workbook
```

**Returns:** [Workbook](../../../asposecells.api/workbook/)

### getWorksheet() {#getworksheet}

Gets the Worksheet object where the function is.

```python
def getWorksheet(self) -> Worksheet
```

**Returns:** [Worksheet](../../../asposecells.api/worksheet/)

### setCalculatedValue(Any) {#setcalculatedvalue}

Sets the calculated value for this function.

```python
def setCalculatedValue(self, value : Any) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Any |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

