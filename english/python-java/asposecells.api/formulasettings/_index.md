---
title: "FormulaSettings Class"
linktitle: "FormulaSettings"
articleTitle: "FormulaSettings"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.FormulaSettings class. Settings of formulas and calculation."
type: docs
weight: 2840
url: "/python-java/asposecells.api/formulasettings/"
keywords: "FormulaSettings, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## FormulaSettings class

Settings of formulas and calculation.

```python
class FormulaSettings
```

## Methods

| Name | Description |
| --- | --- |
| [getCalculateOnOpen](#getcalculateonopen)() | Indicates whether the application is required to perform a full calculation when the workbook is opened. |
| [getCalculateOnSave](#getcalculateonsave)() | Indicates whether to recalculate the workbook before saving the document, when in manual calculation mode. |
| [getCalculationId](#getcalculationid)() | Specifies the version of the calculation engine used to calculate values in the workbook. |
| [getCalculationMode](#getcalculationmode)() | Gets the mode for workbook calculation in MS Excel. See CalcModeType |
| [getEnableCalculationChain](#getenablecalculationchain)() | Indicates whether to enable calculation chain for formulas. Default is false. |
| [getEnableIterativeCalculation](#getenableiterativecalculation)() | Indicates whether to enable iterative calculation to resolve circular references. |
| [getForceFullCalculation](#getforcefullcalculation)() | Indicates whether it calculates all formulas every time when a calculation is triggered. |
| [getMaxChange](#getmaxchange)() | The maximum change to resolve a circular reference. |
| [getMaxIteration](#getmaxiteration)() | The maximum iterations to resolve a circular reference. |
| [getPrecisionAsDisplayed](#getprecisionasdisplayed)() | Indicates whether the precision of calculated result be set as they are displayed while calculating formulas. |
| [getPreservePaddingSpaces](#getpreservepaddingspaces)() | Indicates whether to preserve those spaces and line breaks that are padded between formula tokens while getting and setting formulas. Default value is false. |
| [setCalculateOnOpen](#setcalculateonopen)(bool) | Indicates whether the application is required to perform a full calculation when the workbook is opened. |
| [setCalculateOnSave](#setcalculateonsave)(bool) | Indicates whether to recalculate the workbook before saving the document, when in manual calculation mode. |
| [setCalculationId](#setcalculationid)(str) | Specifies the version of the calculation engine used to calculate values in the workbook. |
| [setCalculationMode](#setcalculationmode)(int) | Sets the mode for workbook calculation in MS Excel. See CalcModeType |
| [setEnableCalculationChain](#setenablecalculationchain)(bool) | Indicates whether to enable calculation chain for formulas. Default is false. |
| [setEnableIterativeCalculation](#setenableiterativecalculation)(bool) | Indicates whether to enable iterative calculation to resolve circular references. |
| [setForceFullCalculation](#setforcefullcalculation)(bool) | Indicates whether it calculates all formulas every time when a calculation is triggered. |
| [setMaxChange](#setmaxchange)(float) | The maximum change to resolve a circular reference. |
| [setMaxIteration](#setmaxiteration)(int) | The maximum iterations to resolve a circular reference. |
| [setPrecisionAsDisplayed](#setprecisionasdisplayed)(bool) | Indicates whether the precision of calculated result be set as they are displayed while calculating formulas. |
| [setPreservePaddingSpaces](#setpreservepaddingspaces)(bool) | Indicates whether to preserve those spaces and line breaks that are padded between formula tokens while getting and setting formulas. Default value is false. |

### getCalculateOnOpen() {#getcalculateonopen}

Indicates whether the application is required to perform a full calculation when the workbook is opened.

```python
def getCalculateOnOpen(self) -> bool
```

**Returns:** bool

### getCalculateOnSave() {#getcalculateonsave}

Indicates whether to recalculate the workbook before saving the document, when in manual calculation mode.

```python
def getCalculateOnSave(self) -> bool
```

**Returns:** bool

### getCalculationId() {#getcalculationid}

Specifies the version of the calculation engine used to calculate values in the workbook.

```python
def getCalculationId(self) -> str
```

**Returns:** str

### getCalculationMode() {#getcalculationmode}

Gets the mode for workbook calculation in MS Excel. See CalcModeType

```python
def getCalculationMode(self) -> int
```

**Returns:** int

### getEnableCalculationChain() {#getenablecalculationchain}

Indicates whether to enable calculation chain for formulas. Default is false.

```python
def getEnableCalculationChain(self) -> bool
```

**Returns:** bool

### getEnableIterativeCalculation() {#getenableiterativecalculation}

Indicates whether to enable iterative calculation to resolve circular references.

```python
def getEnableIterativeCalculation(self) -> bool
```

**Returns:** bool

### getForceFullCalculation() {#getforcefullcalculation}

Indicates whether it calculates all formulas every time when a calculation is triggered.

```python
def getForceFullCalculation(self) -> bool
```

**Returns:** bool

### getMaxChange() {#getmaxchange}

The maximum change to resolve a circular reference.

```python
def getMaxChange(self) -> float
```

**Returns:** float

### getMaxIteration() {#getmaxiteration}

The maximum iterations to resolve a circular reference.

```python
def getMaxIteration(self) -> int
```

**Returns:** int

### getPrecisionAsDisplayed() {#getprecisionasdisplayed}

Indicates whether the precision of calculated result be set as they are displayed while calculating formulas.

```python
def getPrecisionAsDisplayed(self) -> bool
```

**Returns:** bool

### getPreservePaddingSpaces() {#getpreservepaddingspaces}

Indicates whether to preserve those spaces and line breaks that are padded between formula tokens while getting and setting formulas. Default value is false.

```python
def getPreservePaddingSpaces(self) -> bool
```

**Returns:** bool

### setCalculateOnOpen(bool) {#setcalculateonopen}

Indicates whether the application is required to perform a full calculation when the workbook is opened.

```python
def setCalculateOnOpen(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setCalculateOnSave(bool) {#setcalculateonsave}

Indicates whether to recalculate the workbook before saving the document, when in manual calculation mode.

```python
def setCalculateOnSave(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setCalculationId(str) {#setcalculationid}

Specifies the version of the calculation engine used to calculate values in the workbook.

```python
def setCalculationId(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setCalculationMode(int) {#setcalculationmode}

Sets the mode for workbook calculation in MS Excel. See CalcModeType

```python
def setCalculationMode(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setEnableCalculationChain(bool) {#setenablecalculationchain}

Indicates whether to enable calculation chain for formulas. Default is false.

```python
def setEnableCalculationChain(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setEnableIterativeCalculation(bool) {#setenableiterativecalculation}

Indicates whether to enable iterative calculation to resolve circular references.

```python
def setEnableIterativeCalculation(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setForceFullCalculation(bool) {#setforcefullcalculation}

Indicates whether it calculates all formulas every time when a calculation is triggered.

```python
def setForceFullCalculation(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setMaxChange(float) {#setmaxchange}

The maximum change to resolve a circular reference.

```python
def setMaxChange(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setMaxIteration(int) {#setmaxiteration}

The maximum iterations to resolve a circular reference.

```python
def setMaxIteration(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setPrecisionAsDisplayed(bool) {#setprecisionasdisplayed}

Indicates whether the precision of calculated result be set as they are displayed while calculating formulas.

```python
def setPrecisionAsDisplayed(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setPreservePaddingSpaces(bool) {#setpreservepaddingspaces}

Indicates whether to preserve those spaces and line breaks that are padded between formula tokens while getting and setting formulas. Default value is false.

```python
def setPreservePaddingSpaces(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

