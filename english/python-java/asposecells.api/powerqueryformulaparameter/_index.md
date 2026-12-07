---
title: "PowerQueryFormulaParameter Class"
linktitle: "PowerQueryFormulaParameter"
articleTitle: "PowerQueryFormulaParameter"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.PowerQueryFormulaParameter class. Represents the parameter of power query formula."
type: docs
weight: 5570
url: "/python-java/asposecells.api/powerqueryformulaparameter/"
keywords: "PowerQueryFormulaParameter, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## PowerQueryFormulaParameter class

Represents the parameter of power query formula.

```python
class PowerQueryFormulaParameter : PowerQueryFormula
```

## Methods

| Name | Description |
| --- | --- |
| [getDescription](../../asposecells.api/powerqueryformula/#getdescription)() | Gets the description of the power query formula. |
| [getFormulaDefinition](#getformuladefinition)() | Gets the definition of the parameter. |
| [getGroupName](../../asposecells.api/powerqueryformula/#getgroupname)() | Gets the name of group which contains this power query formula. |
| [getName](../../asposecells.api/powerqueryformula/#getname)() | Gets the name of the power query formula. |
| [getParameterDefinition](#getparameterdefinition)() | :deprecated: Use PowerQueryFormulaParameter.FormulaDefinition property, instead. |
| [getPowerQueryFormulaItems](../../asposecells.api/powerqueryformula/#getpowerqueryformulaitems)() | Gets all items of power query formula. |
| [getType](#gettype)() | Gets the type of power query formula. See PowerQueryFormulaType |
| [getValue](#getvalue)() | Gets the value of parameter. |
| [setDescription](../../asposecells.api/powerqueryformula/#setdescription)(str) | Sets the description of the power query formula. |
| [setName](../../asposecells.api/powerqueryformula/#setname)(str) | Sets the name of the power query formula. |
| [setValue](#setvalue)(str) | Gets the value of parameter. |

### getFormulaDefinition() {#getformuladefinition}

Gets the definition of the parameter.

```python
def getFormulaDefinition(self) -> str
```

**Returns:** str

### getParameterDefinition() {#getparameterdefinition}

:deprecated: Use PowerQueryFormulaParameter.FormulaDefinition property, instead.

```python
def getParameterDefinition(self) -> str
```

**Returns:** str

### getType() {#gettype}

Gets the type of power query formula. See PowerQueryFormulaType

```python
def getType(self) -> int
```

**Returns:** int

### getValue() {#getvalue}

Gets the value of parameter.

```python
def getValue(self) -> str
```

**Returns:** str

### setValue(str) {#setvalue}

Gets the value of parameter.

```python
def setValue(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### See Also

* class [PowerQueryFormula](../powerqueryformula/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

