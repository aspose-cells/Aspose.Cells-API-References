---
title: "PivotFieldGroupOptions Class"
linktitle: "PivotFieldGroupOptions"
articleTitle: "PivotFieldGroupOptions"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.PivotFieldGroupOptions class. Options for pivot field grouping settings."
type: docs
weight: 5090
url: "/python-java/asposecells.api/pivotfieldgroupoptions/"
keywords: "PivotFieldGroupOptions, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## PivotFieldGroupOptions class

Options for pivot field grouping settings.

```python
class PivotFieldGroupOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [PivotFieldGroupOptions](#constructor)() | Initializes a new instance of the PivotFieldGroupOptions class. |

## Methods

| Name | Description |
| --- | --- |
| [getDiscreteGroupItems](#getdiscretegroupitems)() | Gets discrete group items. |
| [getEndDate](#getenddate)() | Gets the end value of the grouping range. |
| [getEndNumber](#getendnumber)() | Gets the end value of the grouping range. |
| [getGroupType](#getgrouptype)() | Gets the grouping type for pivot field. Only for grouping date time pivot field. See PivotGroupByType |
| [getGroupTypes](#getgrouptypes)() | Gets the grouping type for pivot field. See PivotGroupByType |
| [getInterval](#getinterval)() | Gets the interval size for each group. |
| [getNewPivotField](#getnewpivotfield)() | Gets a value indicating whether new pivot fields should be created after grouping. |
| [getStartDate](#getstartdate)() | Gets the start value of the grouping range. |
| [getStartNumber](#getstartnumber)() | Gets the start value of the grouping range. |
| [isAutoEnd](#isautoend)() | Gets a value indicating whether the end value is automatically determined. |
| [isAutoStart](#isautostart)() | Gets a value indicating whether the start value is automatically determined. |
| [setAutoEnd](#setautoend)(bool) | Sets a value indicating whether the end value is automatically determined. |
| [setAutoStart](#setautostart)(bool) | Sets a value indicating whether the start value is automatically determined. |
| [setDiscreteGroupItems](#setdiscretegroupitems)(list[DiscreteGroupItem]) | Sets discrete group items. |
| [setEndDate](#setenddate)(DateTime) | Sets the end value of the grouping range. |
| [setEndNumber](#setendnumber)(float) | Sets the end value of the grouping range. |
| [setGroupType](#setgrouptype)(int) | Sets the grouping type for pivot field. Only for grouping date time pivot field. See PivotGroupByType |
| [setGroupTypes](#setgrouptypes)(list[int]) | Sets the grouping type for pivot field. See PivotGroupByType |
| [setInterval](#setinterval)(float) | Sets the interval size for each group. |
| [setNewPivotField](#setnewpivotfield)(bool) | Sets a value indicating whether new pivot fields should be created after grouping. |
| [setStartDate](#setstartdate)(DateTime) | Sets the start value of the grouping range. |
| [setStartNumber](#setstartnumber)(float) | Sets the start value of the grouping range. |

### PivotFieldGroupOptions() {#constructor}

Initializes a new instance of the PivotFieldGroupOptions class.

### getDiscreteGroupItems() {#getdiscretegroupitems}

Gets discrete group items.

```python
def getDiscreteGroupItems(self) -> list[DiscreteGroupItem]
```

**Returns:** list[DiscreteGroupItem]

### getEndDate() {#getenddate}

Gets the end value of the grouping range.

```python
def getEndDate(self) -> DateTime
```

**Returns:** [DateTime](../../../asposecells.api/datetime/)

### getEndNumber() {#getendnumber}

Gets the end value of the grouping range.

```python
def getEndNumber(self) -> float
```

**Returns:** float

### getGroupType() {#getgrouptype}

Gets the grouping type for pivot field. Only for grouping date time pivot field. See PivotGroupByType

```python
def getGroupType(self) -> int
```

**Returns:** int

### getGroupTypes() {#getgrouptypes}

Gets the grouping type for pivot field. See PivotGroupByType

```python
def getGroupTypes(self) -> list[int]
```

**Returns:** list[int]

### getInterval() {#getinterval}

Gets the interval size for each group.

```python
def getInterval(self) -> float
```

**Returns:** float

### getNewPivotField() {#getnewpivotfield}

Gets a value indicating whether new pivot fields should be created after grouping.

```python
def getNewPivotField(self) -> bool
```

**Returns:** bool

### getStartDate() {#getstartdate}

Gets the start value of the grouping range.

```python
def getStartDate(self) -> DateTime
```

**Returns:** [DateTime](../../../asposecells.api/datetime/)

### getStartNumber() {#getstartnumber}

Gets the start value of the grouping range.

```python
def getStartNumber(self) -> float
```

**Returns:** float

### isAutoEnd() {#isautoend}

Gets a value indicating whether the end value is automatically determined.

```python
def isAutoEnd(self) -> bool
```

**Returns:** bool

### isAutoStart() {#isautostart}

Gets a value indicating whether the start value is automatically determined.

```python
def isAutoStart(self) -> bool
```

**Returns:** bool

### setAutoEnd(bool) {#setautoend}

Sets a value indicating whether the end value is automatically determined.

```python
def setAutoEnd(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setAutoStart(bool) {#setautostart}

Sets a value indicating whether the start value is automatically determined.

```python
def setAutoStart(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setDiscreteGroupItems(list[DiscreteGroupItem]) {#setdiscretegroupitems}

Sets discrete group items.

```python
def setDiscreteGroupItems(self, value : list[DiscreteGroupItem]) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | list[DiscreteGroupItem] |  |

**Returns:** None

### setEndDate(DateTime) {#setenddate}

Sets the end value of the grouping range.

```python
def setEndDate(self, value : DateTime) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | DateTime |  |

**Returns:** None

### setEndNumber(float) {#setendnumber}

Sets the end value of the grouping range.

```python
def setEndNumber(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setGroupType(int) {#setgrouptype}

Sets the grouping type for pivot field. Only for grouping date time pivot field. See PivotGroupByType

```python
def setGroupType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setGroupTypes(list[int]) {#setgrouptypes}

Sets the grouping type for pivot field. See PivotGroupByType

```python
def setGroupTypes(self, value : list[int]) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | list[int] |  |

**Returns:** None

### setInterval(float) {#setinterval}

Sets the interval size for each group.

```python
def setInterval(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setNewPivotField(bool) {#setnewpivotfield}

Sets a value indicating whether new pivot fields should be created after grouping.

```python
def setNewPivotField(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setStartDate(DateTime) {#setstartdate}

Sets the start value of the grouping range.

```python
def setStartDate(self, value : DateTime) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | DateTime |  |

**Returns:** None

### setStartNumber(float) {#setstartnumber}

Sets the start value of the grouping range.

```python
def setStartNumber(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

