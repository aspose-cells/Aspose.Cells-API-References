---
title: "AbstractFormulaChangeMonitor Class"
linktitle: "AbstractFormulaChangeMonitor"
articleTitle: "AbstractFormulaChangeMonitor"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.AbstractFormulaChangeMonitor class. Monitor for the user to track the change of formulas during certain operations."
type: docs
weight: 50
url: "/python-java/asposecells.api/abstractformulachangemonitor/"
keywords: "AbstractFormulaChangeMonitor, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## AbstractFormulaChangeMonitor class

Monitor for the user to track the change of formulas during certain operations.

```python
class AbstractFormulaChangeMonitor
```

## Constructors

| Name | Description |
| --- | --- |
| [AbstractFormulaChangeMonitor](#constructor)() | Initializes a new instance of the AbstractFormulaChangeMonitor class. |

## Methods

| Name | Description |
| --- | --- |
| [onCellFormulaChanged](#oncellformulachanged)(int, int, int) | The event that will be triggered when the formula in a cell is changed. |
| [onFormatConditionFormulaChanged](#onformatconditionformulachanged)(FormatCondition) | The event that will be triggered when the formula of FormatCondition is changed. |

### AbstractFormulaChangeMonitor() {#constructor}

Initializes a new instance of the AbstractFormulaChangeMonitor class.

### onCellFormulaChanged(int, int, int) {#oncellformulachanged}

The event that will be triggered when the formula in a cell is changed.

```python
def onCellFormulaChanged(self, sheetIndex : int, rowIndex : int, columnIndex : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| sheetIndex | int | The sheet index of the changed cell |
| rowIndex | int | The row index of the changed cell |
| columnIndex | int | The column index of the changed cell |

**Returns:** None

### onFormatConditionFormulaChanged(FormatCondition) {#onformatconditionformulachanged}

The event that will be triggered when the formula of FormatCondition is changed.

```python
def onFormatConditionFormulaChanged(self, fc : FormatCondition) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| fc | FormatCondition | The FormatCondition object whose formula is changed |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

