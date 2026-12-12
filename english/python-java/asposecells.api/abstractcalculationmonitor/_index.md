---
title: "AbstractCalculationMonitor Class"
linktitle: "AbstractCalculationMonitor"
articleTitle: "AbstractCalculationMonitor"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.AbstractCalculationMonitor class. Monitor for the user to track the progress of the formula calculation."
type: docs
weight: 40
url: "/python-java/asposecells.api/abstractcalculationmonitor/"
keywords: "AbstractCalculationMonitor, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## AbstractCalculationMonitor class

Monitor for the user to track the progress of the formula calculation.

```python
class AbstractCalculationMonitor
```

## Constructors

| Name | Description |
| --- | --- |
| [AbstractCalculationMonitor](#constructor)() | Initializes a new instance of the AbstractCalculationMonitor class. |

## Methods

| Name | Description |
| --- | --- |
| [afterCalculate](#aftercalculate)(int, int, int) | Implement this method to do business after one cell has been calculated. |
| [beforeCalculate](#beforecalculate)(int, int, int) | Implement this method to do business before calculating one cell. |
| [getCalculatedValue](#getcalculatedvalue)() | Gets the newly calculated value of the cell. Should be used only in AbstractCalculationMonitor.afterCalculate(int,int,int). |
| [getOriginalValue](#getoriginalvalue)() | Gets the old value of the calculated cell. Should be used only in AbstractCalculationMonitor.beforeCalculate(int,int,int) and AbstractCalculationMonitor.afterCalculate(int,int,int). |
| [getValueChanged](#getvaluechanged)() | Whether the cell's value has been changed after the calculation. Should be used only in AbstractCalculationMonitor.afterCalculate(int,int,int). |
| [onCircular](#oncircular)(Iterator) | Implement this method to do business when calculating formulas with circular references. |

### AbstractCalculationMonitor() {#constructor}

Initializes a new instance of the AbstractCalculationMonitor class.

### afterCalculate(int, int, int) {#aftercalculate}

Implement this method to do business after one cell has been calculated.

```python
def afterCalculate(self, sheetIndex : int, rowIndex : int, colIndex : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| sheetIndex | int | Index of the sheet that the cell belongs to. |
| rowIndex | int | Row index of the cell |
| colIndex | int | Column index of the cell |

**Returns:** None

### beforeCalculate(int, int, int) {#beforecalculate}

Implement this method to do business before calculating one cell.

```python
def beforeCalculate(self, sheetIndex : int, rowIndex : int, colIndex : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| sheetIndex | int | Index of the sheet that the cell belongs to. |
| rowIndex | int | Row index of the cell |
| colIndex | int | Column index of the cell |

**Returns:** None

### getCalculatedValue() {#getcalculatedvalue}

Gets the newly calculated value of the cell. Should be used only in AbstractCalculationMonitor.afterCalculate(int,int,int).

```python
def getCalculatedValue(self) -> Any
```

**Returns:** Any

### getOriginalValue() {#getoriginalvalue}

Gets the old value of the calculated cell. Should be used only in AbstractCalculationMonitor.beforeCalculate(int,int,int) and AbstractCalculationMonitor.afterCalculate(int,int,int).

```python
def getOriginalValue(self) -> Any
```

**Returns:** Any

### getValueChanged() {#getvaluechanged}

Whether the cell's value has been changed after the calculation. Should be used only in AbstractCalculationMonitor.afterCalculate(int,int,int).

```python
def getValueChanged(self) -> bool
```

**Returns:** bool

### onCircular(Iterator) {#oncircular}

Implement this method to do business when calculating formulas with circular references.

```python
def onCircular(self, circularCellsData : Iterator) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| circularCellsData | Iterator | IEnumerator with CalculationCell items representing cells that |

**Returns:** Whether the formula engine needs to calculate those cells in circular after this call. True to let the formula engine continue to do calculation for them. False to let the formula engine just mark those cells as Calculated.

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

