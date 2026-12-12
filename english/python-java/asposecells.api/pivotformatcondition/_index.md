---
title: "PivotFormatCondition Class"
linktitle: "PivotFormatCondition"
articleTitle: "PivotFormatCondition"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.PivotFormatCondition class. Represents a PivotTable Format Condition in PivotFormatCondition Collection."
type: docs
weight: 5190
url: "/python-java/asposecells.api/pivotformatcondition/"
keywords: "PivotFormatCondition, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## PivotFormatCondition class

Represents a [PivotTable](../pivottable/) Format Condition in PivotFormatCondition Collection.

```python
class PivotFormatCondition
```

## Methods

| Name | Description |
| --- | --- |
| [addColumnAreaCondition](#addcolumnareacondition)(str) | Adds PivotTable conditional format limit in the column fields. |
| [addColumnAreaCondition](#addcolumnareacondition_1)(PivotField) | Adds PivotTable conditional format limit in the column fields. |
| [addDataAreaCondition](#adddataareacondition)(str) | Adds PivotTable conditional format limit in the data fields. |
| [addDataAreaCondition](#adddataareacondition_1)(PivotField) | Adds PivotTable conditional format limit in the data fields. |
| [addRowAreaCondition](#addrowareacondition)(str) | Adds PivotTable conditional format limit in the row fields. |
| [addRowAreaCondition](#addrowareacondition_1)(PivotField) | Adds PivotTable conditional format limit in the row fields. |
| [getFormatConditions](#getformatconditions)() | Get conditions for the pivot table conditional format . |
| [getRuleType](#getruletype)() | Gets rule type for the pivot table condition format . See PivotConditionFormatRuleType |
| [getScopeType](#getscopetype)() | Gets scope type for the pivot table conditional format . See PivotConditionFormatScopeType |
| [setConditionalAreas](#setconditionalareas)() | Sets conditional areas of PivotFormatCondition object. |
| [setRuleType](#setruletype)(int) | Sets rule type for the pivot table condition format . See PivotConditionFormatRuleType |
| [setScopeType](#setscopetype)(int) | Sets scope type for the pivot table conditional format . See PivotConditionFormatScopeType |

### addColumnAreaCondition(str) {#addcolumnareacondition}

Adds PivotTable conditional format limit in the column fields.

```python
def addColumnAreaCondition(self, fieldName : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| fieldName | str | The name of PivotField. |

**Returns:** None

### addColumnAreaCondition(PivotField) {#addcolumnareacondition_1}

Adds PivotTable conditional format limit in the column fields.

```python
def addColumnAreaCondition(self, columnField : PivotField) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| columnField | PivotField | The PivotField in the column fields. |

**Returns:** None

### addDataAreaCondition(str) {#adddataareacondition}

Adds PivotTable conditional format limit in the data fields.

```python
def addDataAreaCondition(self, fieldName : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| fieldName | str | The name of PivotField. |

**Returns:** None

### addDataAreaCondition(PivotField) {#adddataareacondition_1}

Adds PivotTable conditional format limit in the data fields.

```python
def addDataAreaCondition(self, dataField : PivotField) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| dataField | PivotField | The PivotField in the data fields. |

**Returns:** None

### addRowAreaCondition(str) {#addrowareacondition}

Adds PivotTable conditional format limit in the row fields.

```python
def addRowAreaCondition(self, fieldName : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| fieldName | str | The name of PivotField. |

**Returns:** None

### addRowAreaCondition(PivotField) {#addrowareacondition_1}

Adds PivotTable conditional format limit in the row fields.

```python
def addRowAreaCondition(self, rowField : PivotField) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| rowField | PivotField | The PivotField in the row fields. |

**Returns:** None

### getFormatConditions() {#getformatconditions}

Get conditions for the pivot table conditional format .

```python
def getFormatConditions(self) -> FormatConditionCollection
```

**Returns:** [FormatConditionCollection](../../../asposecells.api/formatconditioncollection/)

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

### setConditionalAreas() {#setconditionalareas}

Sets conditional areas of PivotFormatCondition object.

```python
def setConditionalAreas(self) -> None
```

**Returns:** None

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

