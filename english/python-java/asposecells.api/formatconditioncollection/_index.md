---
title: "FormatConditionCollection Class"
linktitle: "FormatConditionCollection"
articleTitle: "FormatConditionCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.FormatConditionCollection class. Represents conditional formatting. The FormatConditions can contain up to three conditional formats."
type: docs
weight: 2780
url: "/python-java/asposecells.api/formatconditioncollection/"
keywords: "FormatConditionCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## FormatConditionCollection class

Represents conditional formatting. The FormatConditions can contain up to three conditional formats.

```python
class FormatConditionCollection
```

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(CellArea, int, int, str, str) | Adds a formatting condition and effected cell rang to the FormatConditions The FormatConditions can contain up to three conditional formats. References to the other sheets are not allowed in the formulas of conditional formatting. |
| [addArea](#addarea)(CellArea) | Adds a conditional formatted cell range. |
| [addCondition](#addcondition)(int, int, str, str) | Adds a formatting condition. |
| [addCondition](#addcondition_1)(int) | Add a format condition. |
| [get](#get)(int) | Gets the formatting condition by index. |
| [getCellArea](#getcellarea)(int) | Gets the conditional formatted cell range by index. |
| [getCount](#getcount)() | Gets the count of the conditions. |
| [getRangeCount](#getrangecount)() | Gets count of conditionally formatted ranges. |
| [removeArea](#removearea)(int) | Removes conditional formatted cell range by index. |
| [removeArea](#removearea_1)(int, int, int, int) | Remove conditional formatting int the range. |
| [removeCondition](#removecondition)(int) | Removes the formatting condition by index. |

### add(CellArea, int, int, str, str) {#add}

Adds a formatting condition and effected cell rang to the FormatConditions The FormatConditions can contain up to three conditional formats. References to the other sheets are not allowed in the formulas of conditional formatting.

```python
def add(self, cellArea : CellArea, type : int, operatorType : int, formula1 : str, formula2 : str) -> list[int]
```

| Parameter | Type | Description |
| --- | --- | --- |
| cellArea | CellArea | Conditional formatted cell range. |
| type | int | FormatConditionType. Type of conditional formatting.It could be one of the members of FormatConditionType. |
| operatorType | int | OperatorType. Comparison operator.It could be one of the members of OperatorType. |
| formula1 | str | The value or expression associated with conditional formatting. |
| formula2 | str | The value or expression associated with conditional formatting |

**Returns:** [0]:Formatting condition object index;[1] Effected cell rang index.

### addArea(CellArea) {#addarea}

Adds a conditional formatted cell range.

```python
def addArea(self, cellArea : CellArea) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| cellArea | CellArea | Conditional formatted cell range. |

**Returns:** Conditional formatted cell rang index.

### addCondition(int, int, str, str) {#addcondition}

Adds a formatting condition.

```python
def addCondition(self, type : int, operatorType : int, formula1 : str, formula2 : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int | FormatConditionType. The type of format condition. |
| operatorType | int | OperatorType. The operator type |
| formula1 | str | The value or expression associated with conditional formatting. |
| formula2 | str | The value or expression associated with conditional formatting. |

**Returns:** Formatting condition object index;

### addCondition(int) {#addcondition_1}

Add a format condition.

```python
def addCondition(self, type : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int | FormatConditionType. Format condition type. |

**Returns:** Formatting condition object index;

### get(int) {#get}

Gets the formatting condition by index.

```python
def get(self, index : int) -> FormatCondition
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | the index of the formatting condition to return. |

**Returns:** the formatting condition

### getCellArea(int) {#getcellarea}

Gets the conditional formatted cell range by index.

```python
def getCellArea(self, index : int) -> CellArea
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | the index of the conditional formatted cell range. |

**Returns:** the conditional formatted cell range

### getCount() {#getcount}

Gets the count of the conditions.

```python
def getCount(self) -> int
```

**Returns:** int

### getRangeCount() {#getrangecount}

Gets count of conditionally formatted ranges.

```python
def getRangeCount(self) -> int
```

**Returns:** int

### removeArea(int) {#removearea}

Removes conditional formatted cell range by index.

```python
def removeArea(self, index : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The index of the conditional formatted cell range to be removed. |

**Returns:** None

### removeArea(int, int, int, int) {#removearea_1}

Remove conditional formatting int the range.

```python
def removeArea(self, startRow : int, startColumn : int, totalRows : int, totalColumns : int) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| startRow | int | The startRow of the range. |
| startColumn | int | The startColumn of the range. |
| totalRows | int | The number of rows of the range. |
| totalColumns | int | The number of columns of the range. |

**Returns:** Returns TRUE, this FormatCondtionCollection should be removed.

### removeCondition(int) {#removecondition}

Removes the formatting condition by index.

```python
def removeCondition(self, index : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The index of the formatting condition to be removed. |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

