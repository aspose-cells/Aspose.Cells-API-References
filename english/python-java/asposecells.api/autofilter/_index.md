---
title: "AutoFilter Class"
linktitle: "AutoFilter"
articleTitle: "AutoFilter"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.AutoFilter class. Represents autofiltering for the specified worksheet."
type: docs
weight: 230
url: "/python-java/asposecells.api/autofilter/"
keywords: "AutoFilter, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## AutoFilter class

Represents autofiltering for the specified worksheet.

```python
class AutoFilter
```

## Methods

| Name | Description |
| --- | --- |
| [addDateFilter](#adddatefilter)(int, int, int, int, int, int, int, int) | Adds a date filter. |
| [addFillColorFilter](#addfillcolorfilter)(int, int, CellsColor, CellsColor) | Adds a fill color filter. |
| [addFilter](#addfilter)(int, str) | Adds a filter for a filter column. |
| [addFontColorFilter](#addfontcolorfilter)(int, CellsColor) | Adds a font color filter. |
| [addIconFilter](#addiconfilter)(int, int, int) | Adds an icon filter. |
| [custom](#custom)(int, int, Any) | Filters a list with a custom criterion. |
| [custom](#custom_1)(int, int, Any, bool, int, Any) | Filters a list with custom criteria. |
| [dynamicFilter](#dynamicfilter)(int, int) | Adds a dynamic filter. |
| [filter](#filter)(int, str) | Filters a list with specified criteria. |
| [filterTop10](#filtertop10)(int, bool, bool, int) | Filter the top 10 items in the list |
| [getCellArea](#getcellarea)() | Gets the CellArea where the this AutoFilter applies to. |
| [getCellArea](#getcellarea_1)(bool) | Gets the CellArea where the specified AutoFilter applies. |
| [getFilterColumns](#getfiltercolumns)() | Gets the collection of the filter columns. |
| [getRange](#getrange)() | Represents the range to which the specified AutoFilter applies. |
| [getShowFilterButton](#getshowfilterbutton)() | Indicates whether the AutoFilter button for this column is visible. |
| [getSorter](#getsorter)() | Gets the data sorter. |
| [matchBlanks](#matchblanks)(int) | Match all blank cells in the list. |
| [matchNonBlanks](#matchnonblanks)(int) | Match all not-blank cells in the list. |
| [refresh](#refresh)() | Refresh auto filters to hide or unhide the rows. |
| [refresh](#refresh_1)(bool) | Gets all hidden rows' indexes. |
| [removeDateFilter](#removedatefilter)(int, int, int, int, int, int, int, int) | Removes a date filter. |
| [removeFilter](#removefilter)(int, str) | Removes a filter for a filter column. |
| [removeFilter](#removefilter_1)(int) | Remove the specific filter. |
| [setRange](#setrange)(int, int, int) | Sets the range to which the specified AutoFilter applies. |
| [setRange](#setrange_1)(str) | Represents the range to which the specified AutoFilter applies. |
| [setShowFilterButton](#setshowfilterbutton)(bool) | Indicates whether the AutoFilter button for this column is visible. |
| [showAll](#showall)() | Unhide all rows. |

### addDateFilter(int, int, int, int, int, int, int, int) {#adddatefilter}

Adds a date filter.

```python
def addDateFilter(self, fieldIndex : int, dateTimeGroupingType : int, year : int, month : int, day : int, hour : int, minute : int, second : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| fieldIndex | int | The integer offset of the field on which you want to base the filter |
| dateTimeGroupingType | int | DateTimeGroupingType. The grouping type |
| year | int | The year. |
| month | int | The month. |
| day | int | The day. |
| hour | int | The hour. |
| minute | int | The minute. |
| second | int | The second. |

**Returns:** None

### addFillColorFilter(int, int, CellsColor, CellsColor) {#addfillcolorfilter}

Adds a fill color filter.

```python
def addFillColorFilter(self, fieldIndex : int, pattern : int, foregroundColor : CellsColor, backgroundColor : CellsColor) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| fieldIndex | int | The integer offset of the field on which you want to base the filter |
| pattern | int | BackgroundType. The background pattern type. |
| foregroundColor | CellsColor | The foreground color. |
| backgroundColor | CellsColor | The background color. |

**Returns:** None

### addFilter(int, str) {#addfilter}

Adds a filter for a filter column.

```python
def addFilter(self, fieldIndex : int, criteria : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| fieldIndex | int | The integer offset of the field on which you want to base the filter |
| criteria | str | The specified criteria (a string; for example, "101"). |

**Returns:** None

### addFontColorFilter(int, CellsColor) {#addfontcolorfilter}

Adds a font color filter.

```python
def addFontColorFilter(self, fieldIndex : int, color : CellsColor) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| fieldIndex | int | The integer offset of the field on which you want to base the filter |
| color | CellsColor | The CellsColor object. |

**Returns:** None

### addIconFilter(int, int, int) {#addiconfilter}

Adds an icon filter.

```python
def addIconFilter(self, fieldIndex : int, iconSetType : int, iconId : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| fieldIndex | int | The integer offset of the field on which you want to base the filter |
| iconSetType | int | IconSetType. The icon set type. |
| iconId | int | The icon id. |

**Returns:** None

### custom(int, int, Any) {#custom}

Filters a list with a custom criterion.

```python
def custom(self, fieldIndex : int, operatorType1 : int, criteria1 : Any) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| fieldIndex | int | The integer offset of the field on which you want to base the filter |
| operatorType1 | int | FilterOperatorType. The filter operator type |
| criteria1 | Any | The custom criteria |

**Returns:** None

### custom(int, int, Any, bool, int, Any) {#custom_1}

Filters a list with custom criteria.

```python
def custom(self, fieldIndex : int, operatorType1 : int, criteria1 : Any, isAnd : bool, operatorType2 : int, criteria2 : Any) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| fieldIndex | int | The integer offset of the field on which you want to base the filter |
| operatorType1 | int | FilterOperatorType. The filter operator type |
| criteria1 | Any | The custom criteria |
| isAnd | bool |  |
| operatorType2 | int | FilterOperatorType. The filter operator type |
| criteria2 | Any | The custom criteria |

**Returns:** None

### dynamicFilter(int, int) {#dynamicfilter}

Adds a dynamic filter.

```python
def dynamicFilter(self, fieldIndex : int, dynamicFilterType : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| fieldIndex | int | The integer offset of the field on which you want to base the filter |
| dynamicFilterType | int | DynamicFilterType. |

**Returns:** None

### filter(int, str) {#filter}

Filters a list with specified criteria.

```python
def filter(self, fieldIndex : int, criteria : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| fieldIndex | int | The integer offset of the field on which you want to base the filter |
| criteria | str | The specified criteria (a string; for example, "101"). |

**Returns:** None

### filterTop10(int, bool, bool, int) {#filtertop10}

Filter the top 10 items in the list

```python
def filterTop10(self, fieldIndex : int, isTop : bool, isPercent : bool, itemCount : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| fieldIndex | int | The integer offset of the field on which you want to base the filter |
| isTop | bool | Indicates whether filter from top or bottom |
| isPercent | bool | Indicates whether the items is percent or count |
| itemCount | int | The item count |

**Returns:** None

### getCellArea() {#getcellarea}

Gets the CellArea where the this AutoFilter applies to.

```python
def getCellArea(self) -> CellArea
```

**Returns:** [CellArea](../../../asposecells.api/cellarea/)

### getCellArea(bool) {#getcellarea_1}

Gets the CellArea where the specified AutoFilter applies.

```python
def getCellArea(self, refreshAppliedRange : bool) -> CellArea
```

| Parameter | Type | Description |
| --- | --- | --- |
| refreshAppliedRange | bool | Whether refresh the applied range. |

**Returns:** the area this filter applies to

### getFilterColumns() {#getfiltercolumns}

Gets the collection of the filter columns.

```python
def getFilterColumns(self) -> FilterColumnCollection
```

**Returns:** [FilterColumnCollection](../../../asposecells.api/filtercolumncollection/)

### getRange() {#getrange}

Represents the range to which the specified AutoFilter applies.

```python
def getRange(self) -> str
```

**Returns:** str

### getShowFilterButton() {#getshowfilterbutton}

Indicates whether the AutoFilter button for this column is visible.

```python
def getShowFilterButton(self) -> bool
```

**Returns:** bool

### getSorter() {#getsorter}

Gets the data sorter.

```python
def getSorter(self) -> DataSorter
```

**Returns:** [DataSorter](../../../asposecells.api/datasorter/)

### matchBlanks(int) {#matchblanks}

Match all blank cells in the list.

```python
def matchBlanks(self, fieldIndex : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| fieldIndex | int | The integer offset of the field on which you want to base the filter |

**Returns:** None

### matchNonBlanks(int) {#matchnonblanks}

Match all not-blank cells in the list.

```python
def matchNonBlanks(self, fieldIndex : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| fieldIndex | int | The integer offset of the field on which you want to base the filter |

**Returns:** None

### refresh() {#refresh}

Refresh auto filters to hide or unhide the rows.

```python
def refresh(self) -> list[int]
```

**Returns:** list[int]

### refresh(bool) {#refresh_1}

Gets all hidden rows' indexes.

```python
def refresh(self, hideRows : bool) -> list[int]
```

| Parameter | Type | Description |
| --- | --- | --- |
| hideRows | bool |  |

**Returns:** Returns all hidden rows indexes.

### removeDateFilter(int, int, int, int, int, int, int, int) {#removedatefilter}

Removes a date filter.

```python
def removeDateFilter(self, fieldIndex : int, dateTimeGroupingType : int, year : int, month : int, day : int, hour : int, minute : int, second : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| fieldIndex | int | The integer offset of the field on which you want to base the filter |
| dateTimeGroupingType | int | DateTimeGroupingType. The grouping type |
| year | int | The year. |
| month | int | The month. |
| day | int | The day. |
| hour | int | The hour. |
| minute | int | The minute. |
| second | int | The second. |

**Returns:** None

### removeFilter(int, str) {#removefilter}

Removes a filter for a filter column.

```python
def removeFilter(self, fieldIndex : int, criteria : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| fieldIndex | int | The integer offset of the field on which you want to base the filter |
| criteria | str | The specified criteria (a string; for example, "101"). |

**Returns:** None

### removeFilter(int) {#removefilter_1}

Remove the specific filter.

```python
def removeFilter(self, fieldIndex : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| fieldIndex | int | The specific filter index |

**Returns:** None

### setRange(int, int, int) {#setrange}

Sets the range to which the specified AutoFilter applies.

```python
def setRange(self, row : int, startColumn : int, endColumn : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | Row index. |
| startColumn | int | Start column index. |
| endColumn | int | End column Index. |

**Returns:** None

### setRange(str) {#setrange_1}

Represents the range to which the specified AutoFilter applies.

```python
def setRange(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setShowFilterButton(bool) {#setshowfilterbutton}

Indicates whether the AutoFilter button for this column is visible.

```python
def setShowFilterButton(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### showAll() {#showall}

Unhide all rows.

```python
def showAll(self) -> None
```

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

