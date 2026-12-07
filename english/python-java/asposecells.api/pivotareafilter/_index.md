---
title: "PivotAreaFilter Class"
linktitle: "PivotAreaFilter"
articleTitle: "PivotAreaFilter"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.PivotAreaFilter class. Represents the filter of PivotArea for PivotTable."
type: docs
weight: 4940
url: "/python-java/asposecells.api/pivotareafilter/"
keywords: "PivotAreaFilter, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## PivotAreaFilter class

Represents the filter of [PivotArea](../pivotarea/) for [PivotTable](../pivottable/).

```python
class PivotAreaFilter
```

## Constructors

| Name | Description |
| --- | --- |
| [PivotAreaFilter](#constructor)() | Initializes a new instance of the PivotAreaFilter class. |

## Methods

| Name | Description |
| --- | --- |
| [getFieldIndex](#getfieldindex)() | Gets the index of the field in the source fields which this filter refers to. A value of -2 indicates the values field. |
| [getSelected](#getselected)() | Indicates whether this field has selection. Only works when the PivotTable is in Outline view. |
| [isSubtotalSet](#issubtotalset)(int) | Gets which subtotal is set for this filter. |
| [setSelected](#setselected)(bool) | Indicates whether this field has selection. Only works when the PivotTable is in Outline view. |
| [setSubtotals](#setsubtotals)(int, bool) | Subtotal for the filter. |

### PivotAreaFilter() {#constructor}

Initializes a new instance of the PivotAreaFilter class.

### getFieldIndex() {#getfieldindex}

Gets the index of the field in the source fields which this filter refers to. A value of -2 indicates the values field.

```python
def getFieldIndex(self) -> int
```

**Returns:** int

### getSelected() {#getselected}

Indicates whether this field has selection. Only works when the PivotTable is in Outline view.

```python
def getSelected(self) -> bool
```

**Returns:** bool

### isSubtotalSet(int) {#issubtotalset}

Gets which subtotal is set for this filter.

```python
def isSubtotalSet(self, subtotalType : int) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| subtotalType | int | PivotFieldSubtotalType. The subtotal function type. |

**Returns:** bool

### setSelected(bool) {#setselected}

Indicates whether this field has selection. Only works when the PivotTable is in Outline view.

```python
def setSelected(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setSubtotals(int, bool) {#setsubtotals}

Subtotal for the filter.

```python
def setSubtotals(self, subtotalType : int, shown : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| subtotalType | int | PivotFieldSubtotalType. The subtotal function. |
| shown | bool | Indicates if showing this subtotal data. |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

