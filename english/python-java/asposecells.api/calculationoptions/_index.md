---
title: "CalculationOptions Class"
linktitle: "CalculationOptions"
articleTitle: "CalculationOptions"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.CalculationOptions class. Represents options for calculation."
type: docs
weight: 560
url: "/python-java/asposecells.api/calculationoptions/"
keywords: "CalculationOptions, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## CalculationOptions class

Represents options for calculation.

```python
class CalculationOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [CalculationOptions](#constructor)() | Initializes a new instance of the CalculationOptions class. |

## Methods

| Name | Description |
| --- | --- |
| [getCalcStackSize](#getcalcstacksize)() | The stack size for calculating cells recursively. Default value is 200. |
| [getCalculationMonitor](#getcalculationmonitor)() | The monitor for user to track the progress of formula calculation. |
| [getCharacterEncoding](#getcharacterencoding)() | Specifies the encoding used for encoding/decoding characters when calculating formulas. For functions such as CHAR, CODE, the calculated result depends on the region settings and default charset of the environment. With this property user can specify the proper encoding used for those function to get the expected result. |
| [getCustomEngine](#getcustomengine)() | The custom formula calculation engine to extend the default calculation engine of Aspose.Cells. |
| [getIgnoreError](#getignoreerror)() | Indicates whether errors encountered while calculating formulas should be ignored. The error may be unsupported function, external links, etc. The default value is true. |
| [getLinkedDataSources](#getlinkeddatasources)() | Specifies the data sources for external links used in formulas. |
| [getPrecisionStrategy](#getprecisionstrategy)() | Specifies the strategy for processing precision of calculation. See CalculationPrecisionStrategy |
| [getRecursive](#getrecursive)() | Indicates whether calculate the dependent cells recursively when calculating one cell and it depends on other cells. The default value is true. |
| [getRefreshDynamicArrayFormula](#getrefreshdynamicarrayformula)() | Indicates whether dynamic array formulas should be refreshed before calculating formulas. |
| [getUserSpecifiedRefreshDynamicArrayFormula](#getuserspecifiedrefreshdynamicarrayformula)() | Indicates whether user has explicitly specified the behavior of refreshing dynamic array formulas before calculating specified formulas. |
| [setCalcStackSize](#setcalcstacksize)(int) | The stack size for calculating cells recursively. Default value is 200. |
| [setCalculationMonitor](#setcalculationmonitor)(AbstractCalculationMonitor) | The monitor for user to track the progress of formula calculation. |
| [setCharacterEncoding](#setcharacterencoding)(Encoding) | Specifies the encoding used for encoding/decoding characters when calculating formulas. For functions such as CHAR, CODE, the calculated result depends on the region settings and default charset of the environment. With this property user can specify the proper encoding used for those function to get the expected result. |
| [setCustomEngine](#setcustomengine)(AbstractCalculationEngine) | The custom formula calculation engine to extend the default calculation engine of Aspose.Cells. |
| [setIgnoreError](#setignoreerror)(bool) | Indicates whether errors encountered while calculating formulas should be ignored. The error may be unsupported function, external links, etc. The default value is true. |
| [setLinkedDataSources](#setlinkeddatasources)(list[Workbook]) | Specifies the data sources for external links used in formulas. |
| [setPrecisionStrategy](#setprecisionstrategy)(int) | Specifies the strategy for processing precision of calculation. See CalculationPrecisionStrategy |
| [setRecursive](#setrecursive)(bool) | Indicates whether calculate the dependent cells recursively when calculating one cell and it depends on other cells. The default value is true. |
| [setRefreshDynamicArrayFormula](#setrefreshdynamicarrayformula)(bool) | Indicates whether dynamic array formulas should be refreshed before calculating formulas. |

### CalculationOptions() {#constructor}

Initializes a new instance of the CalculationOptions class.

### getCalcStackSize() {#getcalcstacksize}

The stack size for calculating cells recursively. Default value is 200.

```python
def getCalcStackSize(self) -> int
```

**Returns:** int

### getCalculationMonitor() {#getcalculationmonitor}

The monitor for user to track the progress of formula calculation.

```python
def getCalculationMonitor(self) -> AbstractCalculationMonitor
```

**Returns:** [AbstractCalculationMonitor](../../../asposecells.api/abstractcalculationmonitor/)

### getCharacterEncoding() {#getcharacterencoding}

Specifies the encoding used for encoding/decoding characters when calculating formulas. For functions such as CHAR, CODE, the calculated result depends on the region settings and default charset of the environment. With this property user can specify the proper encoding used for those function to get the expected result.

```python
def getCharacterEncoding(self) -> Encoding
```

**Returns:** [Encoding](../../../asposecells.api/encoding/)

### getCustomEngine() {#getcustomengine}

The custom formula calculation engine to extend the default calculation engine of Aspose.Cells.

```python
def getCustomEngine(self) -> AbstractCalculationEngine
```

**Returns:** [AbstractCalculationEngine](../../../asposecells.api/abstractcalculationengine/)

### getIgnoreError() {#getignoreerror}

Indicates whether errors encountered while calculating formulas should be ignored. The error may be unsupported function, external links, etc. The default value is true.

```python
def getIgnoreError(self) -> bool
```

**Returns:** bool

### getLinkedDataSources() {#getlinkeddatasources}

Specifies the data sources for external links used in formulas.

```python
def getLinkedDataSources(self) -> list[Workbook]
```

**Returns:** list[Workbook]

### getPrecisionStrategy() {#getprecisionstrategy}

Specifies the strategy for processing precision of calculation. See CalculationPrecisionStrategy

```python
def getPrecisionStrategy(self) -> int
```

**Returns:** int

### getRecursive() {#getrecursive}

Indicates whether calculate the dependent cells recursively when calculating one cell and it depends on other cells. The default value is true.

```python
def getRecursive(self) -> bool
```

**Returns:** bool

### getRefreshDynamicArrayFormula() {#getrefreshdynamicarrayformula}

Indicates whether dynamic array formulas should be refreshed before calculating formulas.

```python
def getRefreshDynamicArrayFormula(self) -> bool
```

**Returns:** bool

### getUserSpecifiedRefreshDynamicArrayFormula() {#getuserspecifiedrefreshdynamicarrayformula}

Indicates whether user has explicitly specified the behavior of refreshing dynamic array formulas before calculating specified formulas.

```python
def getUserSpecifiedRefreshDynamicArrayFormula(self) -> bool
```

**Returns:** bool

### setCalcStackSize(int) {#setcalcstacksize}

The stack size for calculating cells recursively. Default value is 200.

```python
def setCalcStackSize(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setCalculationMonitor(AbstractCalculationMonitor) {#setcalculationmonitor}

The monitor for user to track the progress of formula calculation.

```python
def setCalculationMonitor(self, value : AbstractCalculationMonitor) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | AbstractCalculationMonitor |  |

**Returns:** None

### setCharacterEncoding(Encoding) {#setcharacterencoding}

Specifies the encoding used for encoding/decoding characters when calculating formulas. For functions such as CHAR, CODE, the calculated result depends on the region settings and default charset of the environment. With this property user can specify the proper encoding used for those function to get the expected result.

```python
def setCharacterEncoding(self, value : Encoding) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Encoding |  |

**Returns:** None

### setCustomEngine(AbstractCalculationEngine) {#setcustomengine}

The custom formula calculation engine to extend the default calculation engine of Aspose.Cells.

```python
def setCustomEngine(self, value : AbstractCalculationEngine) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | AbstractCalculationEngine |  |

**Returns:** None

### setIgnoreError(bool) {#setignoreerror}

Indicates whether errors encountered while calculating formulas should be ignored. The error may be unsupported function, external links, etc. The default value is true.

```python
def setIgnoreError(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setLinkedDataSources(list[Workbook]) {#setlinkeddatasources}

Specifies the data sources for external links used in formulas.

```python
def setLinkedDataSources(self, value : list[Workbook]) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | list[Workbook] |  |

**Returns:** None

### setPrecisionStrategy(int) {#setprecisionstrategy}

Specifies the strategy for processing precision of calculation. See CalculationPrecisionStrategy

```python
def setPrecisionStrategy(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setRecursive(bool) {#setrecursive}

Indicates whether calculate the dependent cells recursively when calculating one cell and it depends on other cells. The default value is true.

```python
def setRecursive(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setRefreshDynamicArrayFormula(bool) {#setrefreshdynamicarrayformula}

Indicates whether dynamic array formulas should be refreshed before calculating formulas.

```python
def setRefreshDynamicArrayFormula(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

