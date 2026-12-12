---
title: "PivotArea Class"
linktitle: "PivotArea"
articleTitle: "PivotArea"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.PivotArea class. Presents the selected area of the pivot table."
type: docs
weight: 4920
url: "/python-java/asposecells.api/pivotarea/"
keywords: "PivotArea, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## PivotArea class

Presents the selected area of the pivot table.

```python
class PivotArea
```

## Constructors

| Name | Description |
| --- | --- |
| [PivotArea](#constructor)(PivotTable) | Initializes a new instance of the PivotArea class. |

## Methods

| Name | Description |
| --- | --- |
| [getAxisType](#getaxistype)() | Gets the region of the PivotTable to which this rule applies. See PivotFieldType |
| [getCellAreas](#getcellareas)() | Gets cell areas of this pivot area. |
| [getFilters](#getfilters)() | Gets all filters for this PivotArea. |
| [getOnlyData](#getonlydata)() | Indicates whether only the data values (in the data area of the view) for an item selection are selected and does not include the item labels. |
| [getOnlyLabel](#getonlylabel)() | Indicates whether only the data labels for an item selection are selected. |
| [getRuleType](#getruletype)() | Gets the type of selection rule. See PivotAreaType |
| [isColumnGrandIncluded](#iscolumngrandincluded)() | Indicates whether the column grand total is included. |
| [isOutline](#isoutline)() | Indicates whether the rule refers to an area that is in outline mode. |
| [isRowGrandIncluded](#isrowgrandincluded)() | Indicates whether the row grand total is included. |
| [select](#select)(int, int, int) | Select the area with filters. |
| [selectField](#selectfield)(int, str) | Select a field in the region as an area. |
| [selectField](#selectfield_1)(int, PivotField) | Select a field in the region as an area. |
| [setAxisType](#setaxistype)(int) | Sets the region of the PivotTable to which this rule applies. See PivotFieldType |
| [setColumnGrandIncluded](#setcolumngrandincluded)(bool) | Indicates whether the column grand total is included. |
| [setOnlyData](#setonlydata)(bool) | Indicates whether only the data values (in the data area of the view) for an item selection are selected and does not include the item labels. |
| [setOnlyLabel](#setonlylabel)(bool) | Indicates whether only the data labels for an item selection are selected. |
| [setOutline](#setoutline)(bool) | Indicates whether the rule refers to an area that is in outline mode. |
| [setRowGrandIncluded](#setrowgrandincluded)(bool) | Indicates whether the row grand total is included. |
| [setRuleType](#setruletype)(int) | Sets the type of selection rule. See PivotAreaType |

### PivotArea(PivotTable) {#constructor}

Initializes a new instance of the PivotArea class.

| Parameter | Type | Description |
| --- | --- | --- |
| pivotTable | PivotTable |  |

### getAxisType() {#getaxistype}

Gets the region of the PivotTable to which this rule applies. See PivotFieldType

```python
def getAxisType(self) -> int
```

**Returns:** int

### getCellAreas() {#getcellareas}

Gets cell areas of this pivot area.

```python
def getCellAreas(self) -> list[CellArea]
```

**Returns:** list[CellArea]

### getFilters() {#getfilters}

Gets all filters for this PivotArea.

```python
def getFilters(self) -> PivotAreaFilterCollection
```

**Returns:** [PivotAreaFilterCollection](../../../asposecells.api/pivotareafiltercollection/)

### getOnlyData() {#getonlydata}

Indicates whether only the data values (in the data area of the view) for an item selection are selected and does not include the item labels.

```python
def getOnlyData(self) -> bool
```

**Returns:** bool

### getOnlyLabel() {#getonlylabel}

Indicates whether only the data labels for an item selection are selected.

```python
def getOnlyLabel(self) -> bool
```

**Returns:** bool

### getRuleType() {#getruletype}

Gets the type of selection rule. See PivotAreaType

```python
def getRuleType(self) -> int
```

**Returns:** int

### isColumnGrandIncluded() {#iscolumngrandincluded}

Indicates whether the column grand total is included.

```python
def isColumnGrandIncluded(self) -> bool
```

**Returns:** bool

### isOutline() {#isoutline}

Indicates whether the rule refers to an area that is in outline mode.

```python
def isOutline(self) -> bool
```

**Returns:** bool

### isRowGrandIncluded() {#isrowgrandincluded}

Indicates whether the row grand total is included.

```python
def isRowGrandIncluded(self) -> bool
```

**Returns:** bool

### select(int, int, int) {#select}

Select the area with filters.

```python
def select(self, axisType : int, fieldPosition : int, selectionType : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| axisType | int | PivotFieldType. The region of the PivotTable to which this rule applies. |
| fieldPosition | int | Position of the field within the axis to which this rule applies. |
| selectionType | int | PivotTableSelectionType. Specifies what can be selected in a PivotTable during a structured selection. |

**Returns:** None

### selectField(int, str) {#selectfield}

Select a field in the region as an area.

```python
def selectField(self, axisType : int, fieldName : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| axisType | int | PivotFieldType. The region type. |
| fieldName | str | The name of pivot field. |

**Returns:** None

### selectField(int, PivotField) {#selectfield_1}

Select a field in the region as an area.

```python
def selectField(self, axisType : int, field : PivotField) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| axisType | int | PivotFieldType. The region type. |
| field | PivotField | The pivot field. |

**Returns:** None

### setAxisType(int) {#setaxistype}

Sets the region of the PivotTable to which this rule applies. See PivotFieldType

```python
def setAxisType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setColumnGrandIncluded(bool) {#setcolumngrandincluded}

Indicates whether the column grand total is included.

```python
def setColumnGrandIncluded(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setOnlyData(bool) {#setonlydata}

Indicates whether only the data values (in the data area of the view) for an item selection are selected and does not include the item labels.

```python
def setOnlyData(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setOnlyLabel(bool) {#setonlylabel}

Indicates whether only the data labels for an item selection are selected.

```python
def setOnlyLabel(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setOutline(bool) {#setoutline}

Indicates whether the rule refers to an area that is in outline mode.

```python
def setOutline(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setRowGrandIncluded(bool) {#setrowgrandincluded}

Indicates whether the row grand total is included.

```python
def setRowGrandIncluded(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setRuleType(int) {#setruletype}

Sets the type of selection rule. See PivotAreaType

```python
def setRuleType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

