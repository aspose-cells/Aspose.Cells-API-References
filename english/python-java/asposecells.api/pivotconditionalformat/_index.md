---
title: "PivotConditionalFormat Class"
linktitle: "PivotConditionalFormat"
articleTitle: "PivotConditionalFormat"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.PivotConditionalFormat class. Represents the conditional format of pivot table."
type: docs
weight: 5000
url: "/python-java/asposecells.api/pivotconditionalformat/"
keywords: "PivotConditionalFormat, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## PivotConditionalFormat class

Represents the conditional format of pivot table.

```python
class PivotConditionalFormat
```

## Methods

| Name | Description |
| --- | --- |
| [addCellArea](#addcellarea)(CellArea) | Adds an area based on pivot table view. |
| [addFieldArea](#addfieldarea)(int, str) | Adds an area of pivot field. |
| [addFieldArea](#addfieldarea_1)(int, PivotField) | Adds an area of pivot field. |
| [applyTo](#applyto)(int, int, int) | Applies the conditional format to range which must in data region. |
| [getCellAreas](#getcellareas)() | Gets all cell areas where this conditional format applies to. |
| [getFormatConditions](#getformatconditions)() | Get conditions for the pivot table conditional format . |
| [getPivotAreas](#getpivotareas)() | Gets all pivot areas. |
| [getRuleType](#getruletype)() | Gets rule type for the pivot table condition format . See PivotConditionFormatRuleType |
| [getScopeType](#getscopetype)() | Gets scope type for the pivot table conditional format . See PivotConditionFormatScopeType |
| [setRuleType](#setruletype)(int) | Sets rule type for the pivot table condition format . See PivotConditionFormatRuleType |
| [setScopeType](#setscopetype)(int) | Sets scope type for the pivot table conditional format . See PivotConditionFormatScopeType |

### addCellArea(CellArea) {#addcellarea}

Adds an area based on pivot table view.

```python
def addCellArea(self, ca : CellArea) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| ca | CellArea | The cell area. |

**Returns:** None

### addFieldArea(int, str) {#addfieldarea}

Adds an area of pivot field.

```python
def addFieldArea(self, axisType : int, fieldName : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| axisType | int | PivotFieldType. The region type. |
| fieldName | str | The name of pivot field. |

**Returns:** None

### addFieldArea(int, PivotField) {#addfieldarea_1}

Adds an area of pivot field.

```python
def addFieldArea(self, axisType : int, field : PivotField) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| axisType | int | PivotFieldType. The region type. |
| field | PivotField | The pivot field. |

**Returns:** None

### applyTo(int, int, int) {#applyto}

Applies the conditional format to range which must in data region.

```python
def applyTo(self, row : int, column : int, scope : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | The selected row. |
| column | int | The selected column. |
| scope | int | PivotConditionFormatScopeType. The scope |

**Returns:** None

### getCellAreas() {#getcellareas}

Gets all cell areas where this conditional format applies to.

```python
def getCellAreas(self) -> list[CellArea]
```

**Returns:** list[CellArea]

### getFormatConditions() {#getformatconditions}

Get conditions for the pivot table conditional format .

```python
def getFormatConditions(self) -> FormatConditionCollection
```

**Returns:** [FormatConditionCollection](../../../asposecells.api/formatconditioncollection/)

### getPivotAreas() {#getpivotareas}

Gets all pivot areas.

```python
def getPivotAreas(self) -> PivotAreaCollection
```

**Returns:** [PivotAreaCollection](../../../asposecells.api/pivotareacollection/)

### getRuleType() {#getruletype}

Gets rule type for the pivot table condition format . See PivotConditionFormatRuleType

```python
def getRuleType(self) -> int
```

**Returns:** int

### getScopeType() {#getscopetype}

Gets scope type for the pivot table conditional format . See PivotConditionFormatScopeType

```python
def getScopeType(self) -> int
```

**Returns:** int

### setRuleType(int) {#setruletype}

Sets rule type for the pivot table condition format . See PivotConditionFormatRuleType

```python
def setRuleType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setScopeType(int) {#setscopetype}

Sets scope type for the pivot table conditional format . See PivotConditionFormatScopeType

```python
def setScopeType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

