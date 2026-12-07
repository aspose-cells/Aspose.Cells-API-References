---
title: "FormulaParseOptions Class"
linktitle: "FormulaParseOptions"
articleTitle: "FormulaParseOptions"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.FormulaParseOptions class. Represents options when parsing formula."
type: docs
weight: 2830
url: "/python-java/asposecells.api/formulaparseoptions/"
keywords: "FormulaParseOptions, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## FormulaParseOptions class

Represents options when parsing formula.

```python
class FormulaParseOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [FormulaParseOptions](#constructor)() | Initializes a new instance of the FormulaParseOptions class. |

## Methods

| Name | Description |
| --- | --- |
| [getCheckAddIn](#getcheckaddin)() | Whether check addins in existing external links of current workbook for user defined function without external link. Default is true(if user defined function matches one addin in existing external links, then take it as the addin). |
| [getCustomFunctionDefinition](#getcustomfunctiondefinition)() | Definition for parsing custom functions. |
| [getLocaleDependent](#getlocaledependent)() | Whether the formula is locale formatted. Default is false. |
| [getParse](#getparse)() | Whether parse given formula. Default is true. If it is false, then given formula string will be kept as it is for the cell until user call other methods to parse them or parsed formula data is required by other operations such as calculating formulas. |
| [getR1C1Style](#getr1c1style)() | Whether the formula is R1C1 reference style. Default is false. |
| [setCheckAddIn](#setcheckaddin)(bool) | Whether check addins in existing external links of current workbook for user defined function without external link. Default is true(if user defined function matches one addin in existing external links, then take it as the addin). |
| [setCustomFunctionDefinition](#setcustomfunctiondefinition)(CustomFunctionDefinition) | Definition for parsing custom functions. |
| [setLocaleDependent](#setlocaledependent)(bool) | Whether the formula is locale formatted. Default is false. |
| [setParse](#setparse)(bool) | Whether parse given formula. Default is true. If it is false, then given formula string will be kept as it is for the cell until user call other methods to parse them or parsed formula data is required by other operations such as calculating formulas. |
| [setR1C1Style](#setr1c1style)(bool) | Whether the formula is R1C1 reference style. Default is false. |

### FormulaParseOptions() {#constructor}

Initializes a new instance of the FormulaParseOptions class.

### getCheckAddIn() {#getcheckaddin}

Whether check addins in existing external links of current workbook for user defined function without external link. Default is true(if user defined function matches one addin in existing external links, then take it as the addin).

```python
def getCheckAddIn(self) -> bool
```

**Returns:** bool

### getCustomFunctionDefinition() {#getcustomfunctiondefinition}

Definition for parsing custom functions.

```python
def getCustomFunctionDefinition(self) -> CustomFunctionDefinition
```

**Returns:** [CustomFunctionDefinition](../../../asposecells.api/customfunctiondefinition/)

### getLocaleDependent() {#getlocaledependent}

Whether the formula is locale formatted. Default is false.

```python
def getLocaleDependent(self) -> bool
```

**Returns:** bool

### getParse() {#getparse}

Whether parse given formula. Default is true. If it is false, then given formula string will be kept as it is for the cell until user call other methods to parse them or parsed formula data is required by other operations such as calculating formulas.

```python
def getParse(self) -> bool
```

**Returns:** bool

### getR1C1Style() {#getr1c1style}

Whether the formula is R1C1 reference style. Default is false.

```python
def getR1C1Style(self) -> bool
```

**Returns:** bool

### setCheckAddIn(bool) {#setcheckaddin}

Whether check addins in existing external links of current workbook for user defined function without external link. Default is true(if user defined function matches one addin in existing external links, then take it as the addin).

```python
def setCheckAddIn(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setCustomFunctionDefinition(CustomFunctionDefinition) {#setcustomfunctiondefinition}

Definition for parsing custom functions.

```python
def setCustomFunctionDefinition(self, value : CustomFunctionDefinition) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CustomFunctionDefinition |  |

**Returns:** None

### setLocaleDependent(bool) {#setlocaledependent}

Whether the formula is locale formatted. Default is false.

```python
def setLocaleDependent(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setParse(bool) {#setparse}

Whether parse given formula. Default is true. If it is false, then given formula string will be kept as it is for the cell until user call other methods to parse them or parsed formula data is required by other operations such as calculating formulas.

```python
def setParse(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setR1C1Style(bool) {#setr1c1style}

Whether the formula is R1C1 reference style. Default is false.

```python
def setR1C1Style(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

