---
title: "PivotFilter Class"
linktitle: "PivotFilter"
articleTitle: "PivotFilter"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.PivotFilter class. Represents a PivotFilter in PivotFilter Collection."
type: docs
weight: 5160
url: "/python-java/asposecells.api/pivotfilter/"
keywords: "PivotFilter, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## PivotFilter class

Represents a PivotFilter in PivotFilter Collection.

```python
class PivotFilter
```

## Methods

| Name | Description |
| --- | --- |
| [getAutoFilter](#getautofilter)() | :deprecated: Use FilterLabel, FilterValue,FilterDate or FilterTop10 method. |
| [getDateTimeValues](#getdatetimevalues)() | Gets values of the number filter. |
| [getEvaluationOrder](#getevaluationorder)() | Gets the Evaluation Order of the pivot filter. |
| [getFieldIndex](#getfieldindex)() | Gets the index of source field which this pivot filter is applied to. |
| [getFilterCategory](#getfiltercategory)() | Gets the category of this filter. See FilterCategory |
| [getFilterType](#getfiltertype)() | Gets the filter type of the pivot filter. See PivotFilterType |
| [getLabels](#getlabels)() | Gets labels of the caption filter. |
| [getMeasureCubeFieldIndex](#getmeasurecubefieldindex)() | Specifies the index of the measure cube field. this property is used only by filters in OLAP pivots and specifies on which measure a value filter should apply. |
| [getMeasureFldIndex](#getmeasurefldindex)() | :deprecated: Use PivotFilter.ValueFieldIndex property. |
| [getMemberPropertyFieldIndex](#getmemberpropertyfieldindex)() | Gets the member property field index of the pivot filter. |
| [getName](#getname)() | Gets the name of the pivot filter. |
| [getNumberValues](#getnumbervalues)() | Gets values of the number filter. |
| [getTop10Value](#gettop10value)() | Gets top 10 setting of the filter. |
| [getUseWholeDay](#getusewholeday)() | Indicates whether to use whole days in its date filtering criteria. |
| [getValue1](#getvalue1)() | Gets the string value1 of the label pivot filter. |
| [getValue2](#getvalue2)() | Gets the string value2 of the label pivot filter. |
| [getValueFieldIndex](#getvaluefieldindex)() | Gets the index of value field in the value region. |
| [setEvaluationOrder](#setevaluationorder)(int) | Gets the Evaluation Order of the pivot filter. |
| [setMeasureFldIndex](#setmeasurefldindex)(int) | :deprecated: Use PivotFilter.ValueFieldIndex property. |
| [setMemberPropertyFieldIndex](#setmemberpropertyfieldindex)(int) | Gets the member property field index of the pivot filter. |
| [setName](#setname)(str) | Gets the name of the pivot filter. |
| [setUseWholeDay](#setusewholeday)(bool) | Indicates whether to use whole days in its date filtering criteria. |
| [setValue1](#setvalue1)(str) | Gets the string value1 of the label pivot filter. |
| [setValue2](#setvalue2)(str) | Gets the string value2 of the label pivot filter. |
| [setValueFieldIndex](#setvaluefieldindex)(int) | Gets the index of value field in the value region. |

### getAutoFilter() {#getautofilter}

:deprecated: Use FilterLabel, FilterValue,FilterDate or FilterTop10 method.

```python
def getAutoFilter(self) -> AutoFilter
```

**Returns:** [AutoFilter](../../../asposecells.api/autofilter/)

### getDateTimeValues() {#getdatetimevalues}

Gets values of the number filter.

```python
def getDateTimeValues(self) -> list[DateTime]
```

**Returns:** list[DateTime]

### getEvaluationOrder() {#getevaluationorder}

Gets the Evaluation Order of the pivot filter.

```python
def getEvaluationOrder(self) -> int
```

**Returns:** int

### getFieldIndex() {#getfieldindex}

Gets the index of source field which this pivot filter is applied to.

```python
def getFieldIndex(self) -> int
```

**Returns:** int

### getFilterCategory() {#getfiltercategory}

Gets the category of this filter. See FilterCategory

```python
def getFilterCategory(self) -> int
```

**Returns:** int

### getFilterType() {#getfiltertype}

Gets the filter type of the pivot filter. See PivotFilterType

```python
def getFilterType(self) -> int
```

**Returns:** int

### getLabels() {#getlabels}

Gets labels of the caption filter.

```python
def getLabels(self) -> list[str]
```

**Returns:** list[str]

### getMeasureCubeFieldIndex() {#getmeasurecubefieldindex}

Specifies the index of the measure cube field. this property is used only by filters in OLAP pivots and specifies on which measure a value filter should apply.

```python
def getMeasureCubeFieldIndex(self) -> int
```

**Returns:** int

### getMeasureFldIndex() {#getmeasurefldindex}

:deprecated: Use PivotFilter.ValueFieldIndex property.

```python
def getMeasureFldIndex(self) -> int
```

**Returns:** int

### getMemberPropertyFieldIndex() {#getmemberpropertyfieldindex}

Gets the member property field index of the pivot filter.

```python
def getMemberPropertyFieldIndex(self) -> int
```

**Returns:** int

### getName() {#getname}

Gets the name of the pivot filter.

```python
def getName(self) -> str
```

**Returns:** str

### getNumberValues() {#getnumbervalues}

Gets values of the number filter.

```python
def getNumberValues(self) -> list[float]
```

**Returns:** list[float]

### getTop10Value() {#gettop10value}

Gets top 10 setting of the filter.

```python
def getTop10Value(self) -> Top10Filter
```

**Returns:** [Top10Filter](../../../asposecells.api/top10filter/)

### getUseWholeDay() {#getusewholeday}

Indicates whether to use whole days in its date filtering criteria.

```python
def getUseWholeDay(self) -> bool
```

**Returns:** bool

### getValue1() {#getvalue1}

Gets the string value1 of the label pivot filter.

```python
def getValue1(self) -> str
```

**Returns:** str

### getValue2() {#getvalue2}

Gets the string value2 of the label pivot filter.

```python
def getValue2(self) -> str
```

**Returns:** str

### getValueFieldIndex() {#getvaluefieldindex}

Gets the index of value field in the value region.

```python
def getValueFieldIndex(self) -> int
```

**Returns:** int

### setEvaluationOrder(int) {#setevaluationorder}

Gets the Evaluation Order of the pivot filter.

```python
def setEvaluationOrder(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setMeasureFldIndex(int) {#setmeasurefldindex}

:deprecated: Use PivotFilter.ValueFieldIndex property.

```python
def setMeasureFldIndex(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setMemberPropertyFieldIndex(int) {#setmemberpropertyfieldindex}

Gets the member property field index of the pivot filter.

```python
def setMemberPropertyFieldIndex(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setName(str) {#setname}

Gets the name of the pivot filter.

```python
def setName(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setUseWholeDay(bool) {#setusewholeday}

Indicates whether to use whole days in its date filtering criteria.

```python
def setUseWholeDay(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setValue1(str) {#setvalue1}

Gets the string value1 of the label pivot filter.

```python
def setValue1(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setValue2(str) {#setvalue2}

Gets the string value2 of the label pivot filter.

```python
def setValue2(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setValueFieldIndex(int) {#setvaluefieldindex}

Gets the index of value field in the value region.

```python
def setValueFieldIndex(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

