---
title: "FilterColumn Class"
linktitle: "FilterColumn"
articleTitle: "FilterColumn"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.FilterColumn class. Represents a filter for a single column or a column in the table."
type: docs
weight: 2560
url: "/python-java/asposecells.api/filtercolumn/"
keywords: "FilterColumn, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## FilterColumn class

Represents a filter for a single column or a column in the table.

```python
class FilterColumn
```

## Methods

| Name | Description |
| --- | --- |
| [getColorFilter](#getcolorfilter)() | Gets ColorFilter for filtering data by color. |
| [getCustomFilters](#getcustomfilters)() | Gets CustomFilterCollection for filtering data by custom criteria. |
| [getDynamicFilter](#getdynamicfilter)() | Gets FilterColumn.getDynamicFilter() for filtering with dynamic criteria. |
| [getFieldIndex](#getfieldindex)() | Gets the column offset in the range. |
| [getFilter](#getfilter)() | :deprecated: Use corresponding property according to the filter type instead. |
| [getFilterType](#getfiltertype)() | Gets the type fo filtering data. See FilterType |
| [getFilterValues](#getfiltervalues)() | Gets FilterValueCollection for filtering data by labels or date time. |
| [getIconFilter](#geticonfilter)() | Gets FilterColumn.getIconFilter() for filtering data by icon. |
| [getMultipleFilters](#getmultiplefilters)() | :deprecated: Use FilterColumn.FilterValues instead. |
| [getTop10Filter](#gettop10filter)() | Gets FilterColumn.getTop10Filter() for filtering data by rank of data. |
| [isDropdownVisible](#isdropdownvisible)() | Indicates whether the AutoFilter button for this column is visible. |
| [selectAll](#selectall)() | Selects all. |
| [setCustomFilters](#setcustomfilters)(CustomFilterCollection) | Gets CustomFilterCollection for filtering data by custom criteria. |
| [setDropdownVisible](#setdropdownvisible)(bool) | Indicates whether the AutoFilter button for this column is visible. |
| [setFieldIndex](#setfieldindex)(int) | Sets the column offset in the range. |
| [setFilter](#setfilter)(Any) | :deprecated: Use corresponding property according to the filter type instead. |
| [setFilterType](#setfiltertype)(int) | Sets the type fo filtering data. See FilterType |
| [setMultipleFilters](#setmultiplefilters)(MultipleFilterCollection) | :deprecated: Use FilterColumn.FilterValues instead. |

### getColorFilter() {#getcolorfilter}

Gets ColorFilter for filtering data by color.

```python
def getColorFilter(self) -> ColorFilter
```

**Returns:** [ColorFilter](../../../asposecells.api/colorfilter/)

### getCustomFilters() {#getcustomfilters}

Gets CustomFilterCollection for filtering data by custom criteria.

```python
def getCustomFilters(self) -> CustomFilterCollection
```

**Returns:** [CustomFilterCollection](../../../asposecells.api/customfiltercollection/)

### getDynamicFilter() {#getdynamicfilter}

Gets FilterColumn.getDynamicFilter() for filtering with dynamic criteria.

```python
def getDynamicFilter(self) -> DynamicFilter
```

**Returns:** [DynamicFilter](../../../asposecells.api/dynamicfilter/)

### getFieldIndex() {#getfieldindex}

Gets the column offset in the range.

```python
def getFieldIndex(self) -> int
```

**Returns:** int

### getFilter() {#getfilter}

:deprecated: Use corresponding property according to the filter type instead.

```python
def getFilter(self) -> Any
```

**Returns:** Any

### getFilterType() {#getfiltertype}

Gets the type fo filtering data. See FilterType

```python
def getFilterType(self) -> int
```

**Returns:** int

### getFilterValues() {#getfiltervalues}

Gets FilterValueCollection for filtering data by labels or date time.

```python
def getFilterValues(self) -> FilterValueCollection
```

**Returns:** [FilterValueCollection](../../../asposecells.api/filtervaluecollection/)

### getIconFilter() {#geticonfilter}

Gets FilterColumn.getIconFilter() for filtering data by icon.

```python
def getIconFilter(self) -> IconFilter
```

**Returns:** [IconFilter](../../../asposecells.api/iconfilter/)

### getMultipleFilters() {#getmultiplefilters}

:deprecated: Use FilterColumn.FilterValues instead.

```python
def getMultipleFilters(self) -> MultipleFilterCollection
```

**Returns:** [MultipleFilterCollection](../../../asposecells.api/multiplefiltercollection/)

### getTop10Filter() {#gettop10filter}

Gets FilterColumn.getTop10Filter() for filtering data by rank of data.

```python
def getTop10Filter(self) -> Top10Filter
```

**Returns:** [Top10Filter](../../../asposecells.api/top10filter/)

### isDropdownVisible() {#isdropdownvisible}

Indicates whether the AutoFilter button for this column is visible.

```python
def isDropdownVisible(self) -> bool
```

**Returns:** bool

### selectAll() {#selectall}

Selects all.

```python
def selectAll(self) -> None
```

**Returns:** None

### setCustomFilters(CustomFilterCollection) {#setcustomfilters}

Gets CustomFilterCollection for filtering data by custom criteria.

```python
def setCustomFilters(self, value : CustomFilterCollection) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CustomFilterCollection |  |

**Returns:** None

### setDropdownVisible(bool) {#setdropdownvisible}

Indicates whether the AutoFilter button for this column is visible.

```python
def setDropdownVisible(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setFieldIndex(int) {#setfieldindex}

Sets the column offset in the range.

```python
def setFieldIndex(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setFilter(Any) {#setfilter}

:deprecated: Use corresponding property according to the filter type instead.

```python
def setFilter(self, value : Any) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Any |  |

**Returns:** None

### setFilterType(int) {#setfiltertype}

Sets the type fo filtering data. See FilterType

```python
def setFilterType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setMultipleFilters(MultipleFilterCollection) {#setmultiplefilters}

:deprecated: Use FilterColumn.FilterValues instead.

```python
def setMultipleFilters(self, value : MultipleFilterCollection) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | MultipleFilterCollection |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

