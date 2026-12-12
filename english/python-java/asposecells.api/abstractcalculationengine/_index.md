---
title: "AbstractCalculationEngine Class"
linktitle: "AbstractCalculationEngine"
articleTitle: "AbstractCalculationEngine"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.AbstractCalculationEngine class. Represents user's custom calculation engine to extend the default calculation engine of Aspose.Cells."
type: docs
weight: 30
url: "/python-java/asposecells.api/abstractcalculationengine/"
keywords: "AbstractCalculationEngine, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## AbstractCalculationEngine class

Represents user's custom calculation engine to extend the default calculation engine of Aspose.[Cells](../cells/).

```python
class AbstractCalculationEngine
```

## Constructors

| Name | Description |
| --- | --- |
| [AbstractCalculationEngine](#constructor)() | Initializes a new instance of the AbstractCalculationEngine class. |

## Methods

| Name | Description |
| --- | --- |
| [calculate](#calculate)(CalculationData) | Calculates one function with given data. |
| [forceRecalculate](#forcerecalculate)(str) | Whether to force the given function to be recalculated always when calculating shared formulas. |
| [getProcessBuiltInFunctions](#getprocessbuiltinfunctions)() | Whether built-in functions that have been supported by the built-in engine should be checked and processed by this implementation. Default is false. |
| [isParamArrayModeRequired](#isparamarraymoderequired)() | Indicates whether this engine needs the parameter to be calculated in array mode. Default value is false. If CalculationData.getParamValueInArrayMode(int,int,int) is required when calculating custom functions and user has not updated the definition for them (by Workbook.updateCustomFunctionDefinition(CustomFunctionDefinition)), this property needs to be set as true. |
| [isParamLiteralRequired](#isparamliteralrequired)() | Indicates whether this engine needs the literal text of the parameter while doing a calculation. Default value is false. |
| [skipCalculation](#skipcalculation)() | Skips the calculation for the entire formula that references the function currently under evaluation. |

### AbstractCalculationEngine() {#constructor}

Initializes a new instance of the AbstractCalculationEngine class.

### calculate(CalculationData) {#calculate}

Calculates one function with given data.

```python
def calculate(self, data : CalculationData) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| data | CalculationData | the required data to calculate function such as function name, parameters, ...etc. |

**Returns:** None

### forceRecalculate(str) {#forcerecalculate}

Whether to force the given function to be recalculated always when calculating shared formulas.

```python
def forceRecalculate(self, functionName : str) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| functionName | str | name of the function. Generally it is custom function's name. |

**Returns:** true if the specified function needs to be recalculated always.

### getProcessBuiltInFunctions() {#getprocessbuiltinfunctions}

Whether built-in functions that have been supported by the built-in engine should be checked and processed by this implementation. Default is false.

```python
def getProcessBuiltInFunctions(self) -> bool
```

**Returns:** bool

### isParamArrayModeRequired() {#isparamarraymoderequired}

Indicates whether this engine needs the parameter to be calculated in array mode. Default value is false. If CalculationData.getParamValueInArrayMode(int,int,int) is required when calculating custom functions and user has not updated the definition for them (by Workbook.updateCustomFunctionDefinition(CustomFunctionDefinition)), this property needs to be set as true.

```python
def isParamArrayModeRequired(self) -> bool
```

**Returns:** bool

### isParamLiteralRequired() {#isparamliteralrequired}

Indicates whether this engine needs the literal text of the parameter while doing a calculation. Default value is false.

```python
def isParamLiteralRequired(self) -> bool
```

**Returns:** bool

### skipCalculation() {#skipcalculation}

Skips the calculation for the entire formula that references the function currently under evaluation.

```python
def skipCalculation(self) -> None
```

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

