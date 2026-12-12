---
title: "PivotField Class"
linktitle: "PivotField"
articleTitle: "PivotField"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.PivotField class. Represents a field in a PivotTable report."
type: docs
weight: 5060
url: "/python-java/asposecells.api/pivotfield/"
keywords: "PivotField, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## PivotField class

Represents a field in a [PivotTable](../pivottable/) report.

```python
class PivotField
```

## Methods

| Name | Description |
| --- | --- |
| [addCalculatedItem](#addcalculateditem)(str, str) | Add a calculated formula item to the pivot field. |
| [clearFilter](#clearfilter)() | Clears filter setting on this pivot field. |
| [dispose](#dispose)() | Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources. |
| [filterByDate](#filterbydate)(int, DateTime, DateTime) | Filters by date values of row or column pivot field. |
| [filterByLabel](#filterbylabel)(int, str, str) | Filters by captions of row or column pivot field. |
| [filterByValue](#filterbyvalue)(int, int, float, float) | Filters by values of data pivot field. |
| [filterTop10](#filtertop10)(int, int, bool, int) | Filters by values of data pivot field. |
| [getAllowDraggingToColumn](#getallowdraggingtocolumn)() | Indicates whether the specified field can be dragged to the column region. The default value is true. |
| [getAllowDraggingToData](#getallowdraggingtodata)() | Indicates whether the specified field can be dragged to the values region. The default value is true. |
| [getAllowDraggingToPage](#getallowdraggingtopage)() | Indicates whether the specified field can be dragged to the page region. The default value is true. |
| [getAllowDraggingToRow](#getallowdraggingtorow)() | Indicates whether the specified field can be dragged to the row region. The default value is true. |
| [getAllowRemovingFromView](#getallowremovingfromview)() | Indicates whether this pivot field can be removed from the PivotTable view. The default value is true. |
| [getAutoShowCount](#getautoshowcount)() | :deprecated: Use PivotField.Top10AutoShowSettings.AutoShowCount property or PivotField.Top10AutoShow() method instead. |
| [getAutoShowField](#getautoshowfield)() | :deprecated: Use PivotField.Top10AutoShowSettings.RankBy property or PivotField.Top10AutoShow() method instead. |
| [getAutoSortField](#getautosortfield)() | :deprecated: Use PivotField.SortSetting.SortBy property or PivotField.SortBy() method instead. |
| [getBaseIndex](#getbaseindex)() | Represents the index in the source pivot fields. |
| [getCalculatedFieldFormula](#getcalculatedfieldformula)() | :deprecated: Use PivotField.GetFormula() method instead. |
| [getCurrentPageItem](#getcurrentpageitem)() | Gets the currently displayed page item for this pivot field (page field only). |
| [getCurrentPageItemText](#getcurrentpageitemtext)() | Gets the display text of the current page item for this pivot field (page field only). |
| [getDisplayName](#getdisplayname)() | Represents the display name of pivot field in the pivot table view. |
| [getDragToColumn](#getdragtocolumn)() | :deprecated: Use PivotField.AllowDraggingToColumn property instead. |
| [getDragToData](#getdragtodata)() | :deprecated: Use PivotField.AllowDraggingToData property instead. |
| [getDragToHide](#getdragtohide)() | :deprecated: Use PivotField.AllowRemovingFromView property instead. |
| [getDragToPage](#getdragtopage)() | :deprecated: Use PivotField.AllowDraggingToPage property instead. |
| [getDragToRow](#getdragtorow)() | :deprecated: Use PivotField.AllowDraggingToRow property instead. |
| [getFilters](#getfilters)() | Gets all pivot filters applied for this pivot field. |
| [getFormula](#getformula)() | Gets the formula of the calculated field . Only works for the calculated field. |
| [getFunction](#getfunction)() | Represents the function used to summarize this PivotTable data field. See ConsolidationFunction |
| [getGroupSettings](#getgroupsettings)() | Gets the group settings of the pivot field. |
| [getInsertBlankRow](#getinsertblankrow)() | Indicates whether to insert a blank line after each item. Only for row fields. |
| [getItemCount](#getitemcount)() | :deprecated: Use PivotField.PivotItems.Count instead. |
| [getItems](#getitems)() | Get all labels of pivot items in this field. |
| [getMaxValue](#getmaxvalue)() | Gets the max value of this field. |
| [getMinValue](#getminvalue)() | Gets the max value of this field. |
| [getName](#getname)() | Represents the name of PivotField. |
| [getNonAutoSortDefault](#getnonautosortdefault)() | :deprecated: Use !PivotField.SortSetting.IsSimpleSort property instead. |
| [getNumber](#getnumber)() | Represents the built-in display format of numbers and dates. |
| [getNumberFormat](#getnumberformat)() | Represents the custom display format of numbers and dates. |
| [getOriginalItems](#getoriginalitems)() | Get the original base items; |
| [getPivotFilterByType](#getpivotfilterbytype)(int) | Gets the pivot filter of the pivot field by type |
| [getPivotFilters](#getpivotfilters)() | :deprecated: Use PivotField.GetFilters() instead. |
| [getPivotItems](#getpivotitems)() | Gets the pivot items of the pivot field |
| [getPosition](#getposition)() | Represents the index of PivotField in the region. |
| [getRegionType](#getregiontype)() | Specifies the region of the pivot table that this field is displayed. See PivotFieldType |
| [getShowAllItems](#getshowallitems)() | Indicates whether to display all items in the PivotTable view, even if they don't contain summary data. The default value is false. |
| [getShowCompact](#getshowcompact)() | :deprecated: Use PivotField.ShowInCompactForm instead. |
| [getShowInCompactForm](#getshowincompactform)() | Gets a value indicating whether this row field uses compact form layout. Only applies to row fields. |
| [getShowInOutlineForm](#getshowinoutlineform)() | Gets a value indicating whether this row field uses outline layout. Only applies to row fields. |
| [getShowSubtotalAtTop](#getshowsubtotalattop)() | Indicates whether to display subtotals at the top or bottom of items. |
| [getShowValuesSetting](#getshowvaluessetting)() | Gets the settings of showing values as when the ShowDataAs calculation is in use. |
| [getSortSetting](#getsortsetting)() | Gets all settings of auto sorting |
| [getSubtotals](#getsubtotals)(int) | Indicates whether to show specified subtotal for this pivot field. |
| [getSubtotals](#getsubtotals_1)() | Gets the subtotals of the field. Only for Row or Column pivot field. See PivotFieldSubtotalType |
| [getTop10AutoShowSettings](#gettop10autoshowsettings)() | Gets the Top 10 AutoShow settings for a pivot field. |
| [group](#group)() | Automatically group the field. |
| [group](#group_1)(PivotFieldGroupOptions) | Groups the pivot field with options. |
| [groupBy](#groupby)(float, bool) | :deprecated: Use PivotField.GroupBy(PivotFieldGroupOptions) method instead. |
| [groupBy](#groupby_1)(list[int], float, bool) | :deprecated: Use PivotField.GroupBy(PivotFieldGroupOptions) method instead. |
| [groupBy](#groupby_2)(DateTime, DateTime, list[int], float, bool) | :deprecated: Use PivotField.GroupBy(PivotFieldGroupOptions) method instead. |
| [groupBy](#groupby_3)(bool, DateTime, bool, DateTime, list[int], float, bool) | :deprecated: Use PivotField.GroupBy(PivotFieldGroupOptions) method instead. |
| [groupBy](#groupby_4)(float, float, float, bool) | :deprecated: Use PivotField.GroupBy(PivotFieldGroupOptions) method instead. |
| [groupBy](#groupby_5)(bool, float, bool, float, float, bool) | :deprecated: Use PivotField.GroupBy(PivotFieldGroupOptions) method instead. |
| [groupBy](#groupby_6)(list[CustomPiovtFieldGroupItem], bool) | :deprecated: Use PivotField.Group(PivotFieldGroupOptions options) method with PivotFieldGroupOptions.DiscreteGroupItems property instead. |
| [groupBy](#groupby_7)(list[DiscreteGroupItem], bool) | :deprecated: Use PivotField.Group(PivotFieldGroupOptions options) method with PivotFieldGroupOptions.DiscreteGroupItems property instead. |
| [hideAllDetails](#hidealldetails)() | Hides all details of each pivot item. |
| [hideDetail](#hidedetail)(bool) | :deprecated: Use PivotItemsCollection.HideAllDetails() and UnhideAllDetails() method instead. |
| [hideItem](#hideitem)(int, bool) | :deprecated: Use PivotField.PivotItems[int].IsHidden instead. |
| [hideItem](#hideitem_1)(str, bool) | :deprecated: Use PivotField.PivotItems[string].IsHidden instead. |
| [hideItemDetail](#hideitemdetail)(int, bool) | :deprecated: Use PivotField.PivotItems[int].IsDetailHidden instead. |
| [initPivotItems](#initpivotitems)() | :deprecated: Please simply remove calling this method. |
| [isAscendShow](#isascendshow)() | :deprecated: Use PivotField.Top10AutoShowSettings.IsTop property or PivotField.Top10AutoShow() method instead. |
| [isAscendSort](#isascendsort)() | :deprecated: Use PivotField.SortSetting.SortType property or PivotField.SortBy() method instead. |
| [isAutoShow](#isautoshow)() | :deprecated: Use PivotField.Top10AutoShowSettings.IsAutoShow property or PivotField.Top10AutoShow() method instead. |
| [isAutoSort](#isautosort)() | :deprecated: Use PivotField.SortSetting.SortType property or PivotField.SortBy() method instead. |
| [isAutoSubtotals](#isautosubtotals)() | Indicates whether the specified field shows automatic subtotals. Default is true. |
| [isCalculatedField](#iscalculatedfield)() | Indicates whether the this pivot field is a calculated field. |
| [isHiddenItem](#ishiddenitem)(int) | :deprecated: Use PivotField.PivotItems[int].IsHidden instead. |
| [isHiddenItemDetail](#ishiddenitemdetail)(int) | :deprecated: Use PivotField.PivotItems[int].IsDetailHidden instead. |
| [isIncludeNewItemsInFilter](#isincludenewitemsinfilter)() | Indicates whether to include new items to the field in manual filter. The default value is false. |
| [isInsertPageBreaksBetweenItems](#isinsertpagebreaksbetweenitems)() | Indicates whether to insert page breaks after each item. The default value is false. |
| [isMultipleItemSelectionAllowed](#ismultipleitemselectionallowed)() | Indicates whether multiple items could be selected in the page field. The default value is false. |
| [isRepeatItemLabels](#isrepeatitemlabels)() | Indicates whether to repeat labels of the field in the row or column region. The default value is false. |
| [isValueFields](#isvaluefields)() | :deprecated: Use PivotField.IsValuesField property instead. |
| [isValuesField](#isvaluesfield)() | Indicates whether this field represents values field. |
| [setAllowDraggingToColumn](#setallowdraggingtocolumn)(bool) | Indicates whether the specified field can be dragged to the column region. The default value is true. |
| [setAllowDraggingToData](#setallowdraggingtodata)(bool) | Indicates whether the specified field can be dragged to the values region. The default value is true. |
| [setAllowDraggingToPage](#setallowdraggingtopage)(bool) | Indicates whether the specified field can be dragged to the page region. The default value is true. |
| [setAllowDraggingToRow](#setallowdraggingtorow)(bool) | Indicates whether the specified field can be dragged to the row region. The default value is true. |
| [setAllowRemovingFromView](#setallowremovingfromview)(bool) | Indicates whether this pivot field can be removed from the PivotTable view. The default value is true. |
| [setAscendShow](#setascendshow)(bool) | :deprecated: Use PivotField.Top10AutoShowSettings.IsTop property or PivotField.Top10AutoShow() method instead. |
| [setAscendSort](#setascendsort)(bool) | :deprecated: Use PivotField.SortSetting.SortType property or PivotField.SortBy() method instead. |
| [setAutoShow](#setautoshow)(bool) | :deprecated: Use PivotField.Top10AutoShowSettings.IsAutoShow property or PivotField.Top10AutoShow() method instead. |
| [setAutoShowCount](#setautoshowcount)(int) | :deprecated: Use PivotField.Top10AutoShowSettings.AutoShowCount property or PivotField.Top10AutoShow() method instead. |
| [setAutoShowField](#setautoshowfield)(int) | :deprecated: Use PivotField.Top10AutoShowSettings.RankBy property or PivotField.Top10AutoShow() method instead. |
| [setAutoSort](#setautosort)(bool) | :deprecated: Use PivotField.SortSetting.SortType property or PivotField.SortBy() method instead. |
| [setAutoSortField](#setautosortfield)(int) | :deprecated: Use PivotField.SortSetting.SortBy property or PivotField.SortBy() method instead. |
| [setAutoSubtotals](#setautosubtotals)(bool) | Indicates whether the specified field shows automatic subtotals. Default is true. |
| [setBaseIndex](#setbaseindex)(int) | Represents the index in the source pivot fields. |
| [setCurrentPageItem](#setcurrentpageitem)(int) | Sets the currently displayed page item for this pivot field (page field only). |
| [setCurrentPageItemText](#setcurrentpageitemtext)(str) | Gets the display text of the current page item for this pivot field (page field only). |
| [setDisplayName](#setdisplayname)(str) | Represents the display name of pivot field in the pivot table view. |
| [setDragToColumn](#setdragtocolumn)(bool) | :deprecated: Use PivotField.AllowDraggingToColumn property instead. |
| [setDragToData](#setdragtodata)(bool) | :deprecated: Use PivotField.AllowDraggingToData property instead. |
| [setDragToHide](#setdragtohide)(bool) | :deprecated: Use PivotField.AllowRemovingFromView property instead. |
| [setDragToPage](#setdragtopage)(bool) | :deprecated: Use PivotField.AllowDraggingToPage property instead. |
| [setDragToRow](#setdragtorow)(bool) | :deprecated: Use PivotField.AllowDraggingToRow property instead. |
| [setFunction](#setfunction)(int) | Represents the function used to summarize this PivotTable data field. See ConsolidationFunction |
| [setIncludeNewItemsInFilter](#setincludenewitemsinfilter)(bool) | Indicates whether to include new items to the field in manual filter. The default value is false. |
| [setInsertBlankRow](#setinsertblankrow)(bool) | Indicates whether to insert a blank line after each item. Only for row fields. |
| [setInsertPageBreaksBetweenItems](#setinsertpagebreaksbetweenitems)(bool) | Indicates whether to insert page breaks after each item. The default value is false. |
| [setMultipleItemSelectionAllowed](#setmultipleitemselectionallowed)(bool) | Indicates whether multiple items could be selected in the page field. The default value is false. |
| [setName](#setname)(str) | Represents the name of PivotField. |
| [setNonAutoSortDefault](#setnonautosortdefault)(bool) | :deprecated: Use !PivotField.SortSetting.IsSimpleSort property instead. |
| [setNumber](#setnumber)(int) | Represents the built-in display format of numbers and dates. |
| [setNumberFormat](#setnumberformat)(str) | Represents the custom display format of numbers and dates. |
| [setRepeatItemLabels](#setrepeatitemlabels)(bool) | Indicates whether to repeat labels of the field in the row or column region. The default value is false. |
| [setShowAllItems](#setshowallitems)(bool) | Indicates whether to display all items in the PivotTable view, even if they don't contain summary data. The default value is false. |
| [setShowCompact](#setshowcompact)(bool) | :deprecated: Use PivotField.ShowInCompactForm instead. |
| [setShowInCompactForm](#setshowincompactform)(bool) | Sets a value indicating whether this row field uses compact form layout. Only applies to row fields. |
| [setShowInOutlineForm](#setshowinoutlineform)(bool) | Sets a value indicating whether this row field uses outline layout. Only applies to row fields. |
| [setShowSubtotalAtTop](#setshowsubtotalattop)(bool) | Indicates whether to display subtotals at the top or bottom of items. |
| [setSubtotals](#setsubtotals)(int, bool) | Sets how to subtotal the specified field. |
| [setSubtotals](#setsubtotals_1)(int) | Sets the subtotals of the field. Only for Row or Column pivot field. See PivotFieldSubtotalType |
| [showAllDetails](#showalldetails)() | Show all details of each pivot item. |
| [showValuesAs](#showvaluesas)(int, int, int, int) | :deprecated: Use PivotField.ShowValuesAs(PivotShowValuesAsType,int int) method instead. |
| [showValuesAs](#showvaluesas_1)(int, int, int) | Sets the "Show Values As" calculation for this pivot field. |
| [showValuesAs](#showvaluesas_2)(int, str, str) | Configures the "Show Values As" calculation for this data field. |
| [sortBy](#sortby)(int) | Sorts this pivot field. |
| [sortBy](#sortby_1)(int, int) | :deprecated: Use PivotField.SortBy(SortOrder, int,string) method or PivotField.IsAutoSort property instead. |
| [sortBy](#sortby_2)(int, int, int, str) | :deprecated: Use PivotField.SortBy(SortOrder, int,string) method instead. |
| [sortBy](#sortby_3)(int, int, str) | Sorts this pivot field. |
| [top10AutoShow](#top10autoshow)(bool, bool, int, int) | Configures Top10 AutoShow settings for this pivot field. |
| [ungroup](#ungroup)() | Ungroup the pivot field. |

### addCalculatedItem(str, str) {#addcalculateditem}

Add a calculated formula item to the pivot field.

```python
def addCalculatedItem(self, name : str, formula : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | The item's name. |
| formula | str | The formula of pivot item. |

**Returns:** None

### clearFilter() {#clearfilter}

Clears filter setting on this pivot field.

```python
def clearFilter(self) -> None
```

**Returns:** None

### dispose() {#dispose}

Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources.

```python
def dispose(self) -> None
```

**Returns:** None

### filterByDate(int, DateTime, DateTime) {#filterbydate}

Filters by date values of row or column pivot field.

```python
def filterByDate(self, type : int, dateTime1 : DateTime, dateTime2 : DateTime) -> PivotFilter
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int | PivotFilterType. The type of filtering data. |
| dateTime1 | DateTime | The date label of filter condition |
| dateTime2 | DateTime | The upper-bound date label of between filter condition |

**Returns:** [PivotFilter](../../../asposecells.api/pivotfilter/)

### filterByLabel(int, str, str) {#filterbylabel}

Filters by captions of row or column pivot field.

```python
def filterByLabel(self, type : int, label1 : str, label2 : str) -> PivotFilter
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int | PivotFilterType. The type of filtering data. |
| label1 | str | The label of filter condition |
| label2 | str | The upper-bound label of between filter condition |

**Returns:** [PivotFilter](../../../asposecells.api/pivotfilter/)

### filterByValue(int, int, float, float) {#filterbyvalue}

Filters by values of data pivot field.

```python
def filterByValue(self, valueFieldIndex : int, type : int, value1 : float, value2 : float) -> PivotFilter
```

| Parameter | Type | Description |
| --- | --- | --- |
| valueFieldIndex | int | The index of value field in the value region. |
| type | int | PivotFilterType. The type of filtering data. |
| value1 | float | The value of filter condition |
| value2 | float | The upper-bound value of between filter condition |

**Returns:** [PivotFilter](../../../asposecells.api/pivotfilter/)

### filterTop10(int, int, bool, int) {#filtertop10}

Filters by values of data pivot field.

```python
def filterTop10(self, valueFieldIndex : int, type : int, isTop : bool, itemCount : int) -> PivotFilter
```

| Parameter | Type | Description |
| --- | --- | --- |
| valueFieldIndex | int | The index of data field in the data region. |
| type | int | PivotFilterType. The type of filtering data. Only can be Count,Sum and Percent. |
| isTop | bool | Indicates whether filter from top or bottom |
| itemCount | int | The item count |

**Returns:** [PivotFilter](../../../asposecells.api/pivotfilter/)

### getAllowDraggingToColumn() {#getallowdraggingtocolumn}

Indicates whether the specified field can be dragged to the column region. The default value is true.

```python
def getAllowDraggingToColumn(self) -> bool
```

**Returns:** bool

### getAllowDraggingToData() {#getallowdraggingtodata}

Indicates whether the specified field can be dragged to the values region. The default value is true.

```python
def getAllowDraggingToData(self) -> bool
```

**Returns:** bool

### getAllowDraggingToPage() {#getallowdraggingtopage}

Indicates whether the specified field can be dragged to the page region. The default value is true.

```python
def getAllowDraggingToPage(self) -> bool
```

**Returns:** bool

### getAllowDraggingToRow() {#getallowdraggingtorow}

Indicates whether the specified field can be dragged to the row region. The default value is true.

```python
def getAllowDraggingToRow(self) -> bool
```

**Returns:** bool

### getAllowRemovingFromView() {#getallowremovingfromview}

Indicates whether this pivot field can be removed from the PivotTable view. The default value is true.

```python
def getAllowRemovingFromView(self) -> bool
```

**Returns:** bool

### getAutoShowCount() {#getautoshowcount}

:deprecated: Use  PivotField.Top10AutoShowSettings.AutoShowCount property or PivotField.Top10AutoShow() method instead.

```python
def getAutoShowCount(self) -> int
```

**Returns:** int

### getAutoShowField() {#getautoshowfield}

:deprecated: Use  PivotField.Top10AutoShowSettings.RankBy property or PivotField.Top10AutoShow() method instead.

```python
def getAutoShowField(self) -> int
```

**Returns:** int

### getAutoSortField() {#getautosortfield}

:deprecated: Use PivotField.SortSetting.SortBy property or PivotField.SortBy() method instead.

```python
def getAutoSortField(self) -> int
```

**Returns:** int

### getBaseIndex() {#getbaseindex}

Represents the index in the source pivot fields.

```python
def getBaseIndex(self) -> int
```

**Returns:** int

### getCalculatedFieldFormula() {#getcalculatedfieldformula}

:deprecated: Use PivotField.GetFormula() method instead.

```python
def getCalculatedFieldFormula(self) -> str
```

**Returns:** str

### getCurrentPageItem() {#getcurrentpageitem}

Gets the currently displayed page item for this pivot field (page field only).

```python
def getCurrentPageItem(self) -> int
```

**Returns:** int

### getCurrentPageItemText() {#getcurrentpageitemtext}

Gets the display text of the current page item for this pivot field (page field only).

```python
def getCurrentPageItemText(self) -> str
```

**Returns:** str

### getDisplayName() {#getdisplayname}

Represents the display name of pivot field in the pivot table view.

```python
def getDisplayName(self) -> str
```

**Returns:** str

### getDragToColumn() {#getdragtocolumn}

:deprecated: Use PivotField.AllowDraggingToColumn property instead.

```python
def getDragToColumn(self) -> bool
```

**Returns:** bool

### getDragToData() {#getdragtodata}

:deprecated: Use PivotField.AllowDraggingToData property instead.

```python
def getDragToData(self) -> bool
```

**Returns:** bool

### getDragToHide() {#getdragtohide}

:deprecated: Use PivotField.AllowRemovingFromView property instead.

```python
def getDragToHide(self) -> bool
```

**Returns:** bool

### getDragToPage() {#getdragtopage}

:deprecated: Use PivotField.AllowDraggingToPage property instead.

```python
def getDragToPage(self) -> bool
```

**Returns:** bool

### getDragToRow() {#getdragtorow}

:deprecated: Use PivotField.AllowDraggingToRow property instead.

```python
def getDragToRow(self) -> bool
```

**Returns:** bool

### getFilters() {#getfilters}

Gets all pivot filters applied for this pivot field.

```python
def getFilters(self) -> list[PivotFilter]
```

**Returns:** list[PivotFilter]

### getFormula() {#getformula}

Gets the formula of the calculated field . Only works for the calculated field.

```python
def getFormula(self) -> str
```

**Returns:** str

### getFunction() {#getfunction}

Represents the function used to summarize this PivotTable data field. See ConsolidationFunction

```python
def getFunction(self) -> int
```

**Returns:** int

### getGroupSettings() {#getgroupsettings}

Gets the group settings of the pivot field.

```python
def getGroupSettings(self) -> PivotFieldGroupSettings
```

**Returns:** [PivotFieldGroupSettings](../../../asposecells.api/pivotfieldgroupsettings/)

### getInsertBlankRow() {#getinsertblankrow}

Indicates whether to insert a blank line after each item. Only for row fields.

```python
def getInsertBlankRow(self) -> bool
```

**Returns:** bool

### getItemCount() {#getitemcount}

:deprecated: Use PivotField.PivotItems.Count instead.

```python
def getItemCount(self) -> int
```

**Returns:** int

### getItems() {#getitems}

Get all labels of pivot items in this field.

```python
def getItems(self) -> list[str]
```

**Returns:** list[str]

### getMaxValue() {#getmaxvalue}

Gets the max value of this field.

```python
def getMaxValue(self) -> CellValue
```

**Returns:** [CellValue](../../../asposecells.api/cellvalue/)

### getMinValue() {#getminvalue}

Gets the max value of this field.

```python
def getMinValue(self) -> CellValue
```

**Returns:** [CellValue](../../../asposecells.api/cellvalue/)

### getName() {#getname}

Represents the name of PivotField.

```python
def getName(self) -> str
```

**Returns:** str

### getNonAutoSortDefault() {#getnonautosortdefault}

:deprecated: Use !PivotField.SortSetting.IsSimpleSort property instead.

```python
def getNonAutoSortDefault(self) -> bool
```

**Returns:** bool

### getNumber() {#getnumber}

Represents the built-in display format of numbers and dates.

```python
def getNumber(self) -> int
```

**Returns:** int

### getNumberFormat() {#getnumberformat}

Represents the custom display format of numbers and dates.

```python
def getNumberFormat(self) -> str
```

**Returns:** str

### getOriginalItems() {#getoriginalitems}

Get the original base items;

```python
def getOriginalItems(self) -> list[str]
```

**Returns:** list[str]

### getPivotFilterByType(int) {#getpivotfilterbytype}

Gets the pivot filter of the pivot field by type

```python
def getPivotFilterByType(self, type : int) -> PivotFilter
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int |  |

**Returns:** [PivotFilter](../../../asposecells.api/pivotfilter/)

### getPivotFilters() {#getpivotfilters}

:deprecated: Use PivotField.GetFilters() instead.

```python
def getPivotFilters(self) -> list[Any]
```

**Returns:** list[Any]

### getPivotItems() {#getpivotitems}

Gets the pivot items of the pivot field

```python
def getPivotItems(self) -> PivotItemCollection
```

**Returns:** [PivotItemCollection](../../../asposecells.api/pivotitemcollection/)

### getPosition() {#getposition}

Represents the index of PivotField in the region.

```python
def getPosition(self) -> int
```

**Returns:** int

### getRegionType() {#getregiontype}

Specifies the region of the pivot table that this field is displayed. See PivotFieldType

```python
def getRegionType(self) -> int
```

**Returns:** int

### getShowAllItems() {#getshowallitems}

Indicates whether to display all items in the PivotTable view, even if they don't contain summary data. The default value is false.

```python
def getShowAllItems(self) -> bool
```

**Returns:** bool

### getShowCompact() {#getshowcompact}

:deprecated: Use PivotField.ShowInCompactForm instead.

```python
def getShowCompact(self) -> bool
```

**Returns:** bool

### getShowInCompactForm() {#getshowincompactform}

Gets a value indicating whether this row field uses compact form layout. Only applies to row fields.

```python
def getShowInCompactForm(self) -> bool
```

**Returns:** bool

### getShowInOutlineForm() {#getshowinoutlineform}

Gets a value indicating whether this row field uses outline layout. Only applies to row fields.

```python
def getShowInOutlineForm(self) -> bool
```

**Returns:** bool

### getShowSubtotalAtTop() {#getshowsubtotalattop}

Indicates whether to display subtotals at the top or bottom of items.

```python
def getShowSubtotalAtTop(self) -> bool
```

**Returns:** bool

### getShowValuesSetting() {#getshowvaluessetting}

Gets the settings of showing values as when the ShowDataAs calculation is in use.

```python
def getShowValuesSetting(self) -> PivotShowValuesSetting
```

**Returns:** [PivotShowValuesSetting](../../../asposecells.api/pivotshowvaluessetting/)

### getSortSetting() {#getsortsetting}

Gets all settings of auto sorting

```python
def getSortSetting(self) -> PivotFieldSortSetting
```

**Returns:** [PivotFieldSortSetting](../../../asposecells.api/pivotfieldsortsetting/)

### getSubtotals(int) {#getsubtotals}

Indicates whether to show specified subtotal for this pivot field.

```python
def getSubtotals(self, subtotalType : int) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| subtotalType | int | PivotFieldSubtotalType. Subtotal type. |

**Returns:** Returns whether showing specified subtotal.

### getSubtotals() {#getsubtotals_1}

Gets the subtotals of the field. Only for Row or Column pivot field. See PivotFieldSubtotalType

```python
def getSubtotals(self) -> int
```

**Returns:** int

### getTop10AutoShowSettings() {#gettop10autoshowsettings}

Gets the Top 10 AutoShow settings for a pivot field.

```python
def getTop10AutoShowSettings(self) -> PivotFieldTop10AutoShowSettings
```

**Returns:** [PivotFieldTop10AutoShowSettings](../../../asposecells.api/pivotfieldtop10autoshowsettings/)

### group() {#group}

Automatically group the field.

```python
def group(self) -> bool
```

**Returns:** bool

### group(PivotFieldGroupOptions) {#group_1}

Groups the pivot field with options.

```python
def group(self, options : PivotFieldGroupOptions) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| options | PivotFieldGroupOptions | Options for pivot field grouping settings. |

**Returns:** bool

### groupBy(float, bool) {#groupby}

:deprecated: Use PivotField.GroupBy(PivotFieldGroupOptions) method instead.

```python
def groupBy(self, interval : float, newField : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| interval | float |  |
| newField | bool |  |

**Returns:** None

### groupBy(list[int], float, bool) {#groupby_1}

:deprecated: Use PivotField.GroupBy(PivotFieldGroupOptions) method instead.

```python
def groupBy(self, groups : list[int], interval : float, newField : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| groups | list[int] |  |
| interval | float |  |
| newField | bool |  |

**Returns:** None

### groupBy(DateTime, DateTime, list[int], float, bool) {#groupby_2}

:deprecated: Use PivotField.GroupBy(PivotFieldGroupOptions) method instead.

```python
def groupBy(self, start : DateTime, end : DateTime, groups : list[int], interval : float, firstAsNewField : bool) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| start | DateTime |  |
| end | DateTime |  |
| groups | list[int] |  |
| interval | float |  |
| firstAsNewField | bool |  |

**Returns:** bool

### groupBy(bool, DateTime, bool, DateTime, list[int], float, bool) {#groupby_3}

:deprecated: Use PivotField.GroupBy(PivotFieldGroupOptions) method instead.

```python
def groupBy(self, isAutoStart : bool, start : DateTime, isAutoEnd : bool, end : DateTime, groups : list[int], interval : float, firstAsNewField : bool) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| isAutoStart | bool |  |
| start | DateTime |  |
| isAutoEnd | bool |  |
| end | DateTime |  |
| groups | list[int] |  |
| interval | float |  |
| firstAsNewField | bool |  |

**Returns:** bool

### groupBy(float, float, float, bool) {#groupby_4}

:deprecated: Use PivotField.GroupBy(PivotFieldGroupOptions) method instead.

```python
def groupBy(self, start : float, end : float, interval : float, newField : bool) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| start | float |  |
| end | float |  |
| interval | float |  |
| newField | bool |  |

**Returns:** bool

### groupBy(bool, float, bool, float, float, bool) {#groupby_5}

:deprecated: Use PivotField.GroupBy(PivotFieldGroupOptions) method instead.

```python
def groupBy(self, isAutoStart : bool, start : float, isAutoEnd : bool, end : float, interval : float, newField : bool) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| isAutoStart | bool |  |
| start | float |  |
| isAutoEnd | bool |  |
| end | float |  |
| interval | float |  |
| newField | bool |  |

**Returns:** bool

### groupBy(list[CustomPiovtFieldGroupItem], bool) {#groupby_6}

:deprecated: Use PivotField.Group(PivotFieldGroupOptions options) method with PivotFieldGroupOptions.DiscreteGroupItems property instead.

```python
def groupBy(self, customGroupItems : list[CustomPiovtFieldGroupItem], newField : bool) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| customGroupItems | list[CustomPiovtFieldGroupItem] |  |
| newField | bool |  |

**Returns:** bool

### groupBy(list[DiscreteGroupItem], bool) {#groupby_7}

:deprecated: Use PivotField.Group(PivotFieldGroupOptions options) method with PivotFieldGroupOptions.DiscreteGroupItems property instead.

```python
def groupBy(self, customGroupItems : list[DiscreteGroupItem], newField : bool) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| customGroupItems | list[DiscreteGroupItem] |  |
| newField | bool |  |

**Returns:** bool

### hideAllDetails() {#hidealldetails}

Hides all details of each pivot item.

```python
def hideAllDetails(self) -> None
```

**Returns:** None

### hideDetail(bool) {#hidedetail}

:deprecated: Use PivotItemsCollection.HideAllDetails() and UnhideAllDetails() method instead.

```python
def hideDetail(self, isHiddenDetail : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| isHiddenDetail | bool |  |

**Returns:** None

### hideItem(int, bool) {#hideitem}

:deprecated: Use PivotField.PivotItems[int].IsHidden instead.

```python
def hideItem(self, index : int, isHidden : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |
| isHidden | bool |  |

**Returns:** None

### hideItem(str, bool) {#hideitem_1}

:deprecated: Use PivotField.PivotItems[string].IsHidden instead.

```python
def hideItem(self, itemValue : str, isHidden : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| itemValue | str |  |
| isHidden | bool |  |

**Returns:** None

### hideItemDetail(int, bool) {#hideitemdetail}

:deprecated: Use PivotField.PivotItems[int].IsDetailHidden instead.

```python
def hideItemDetail(self, index : int, isHiddenDetail : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |
| isHiddenDetail | bool |  |

**Returns:** None

### initPivotItems() {#initpivotitems}

:deprecated: Please simply remove calling this method.

```python
def initPivotItems(self) -> None
```

**Returns:** None

### isAscendShow() {#isascendshow}

:deprecated: Use  PivotField.Top10AutoShowSettings.IsTop property or PivotField.Top10AutoShow() method instead.

```python
def isAscendShow(self) -> bool
```

**Returns:** bool

### isAscendSort() {#isascendsort}

:deprecated: Use PivotField.SortSetting.SortType property or PivotField.SortBy() method instead.

```python
def isAscendSort(self) -> bool
```

**Returns:** bool

### isAutoShow() {#isautoshow}

:deprecated: Use  PivotField.Top10AutoShowSettings.IsAutoShow property  or PivotField.Top10AutoShow() method instead.

```python
def isAutoShow(self) -> bool
```

**Returns:** bool

### isAutoSort() {#isautosort}

:deprecated: Use PivotField.SortSetting.SortType property or PivotField.SortBy() method instead.

```python
def isAutoSort(self) -> bool
```

**Returns:** bool

### isAutoSubtotals() {#isautosubtotals}

Indicates whether the specified field shows automatic subtotals. Default is true.

```python
def isAutoSubtotals(self) -> bool
```

**Returns:** bool

### isCalculatedField() {#iscalculatedfield}

Indicates whether the this pivot field is a calculated field.

```python
def isCalculatedField(self) -> bool
```

**Returns:** bool

### isHiddenItem(int) {#ishiddenitem}

:deprecated: Use PivotField.PivotItems[int].IsHidden instead.

```python
def isHiddenItem(self, index : int) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

**Returns:** bool

### isHiddenItemDetail(int) {#ishiddenitemdetail}

:deprecated: Use PivotField.PivotItems[int].IsDetailHidden instead.

```python
def isHiddenItemDetail(self, index : int) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

**Returns:** bool

### isIncludeNewItemsInFilter() {#isincludenewitemsinfilter}

Indicates whether to include new items to the field in manual filter. The default value is false.

```python
def isIncludeNewItemsInFilter(self) -> bool
```

**Returns:** bool

### isInsertPageBreaksBetweenItems() {#isinsertpagebreaksbetweenitems}

Indicates whether to insert page breaks after each item. The default value is false.

```python
def isInsertPageBreaksBetweenItems(self) -> bool
```

**Returns:** bool

### isMultipleItemSelectionAllowed() {#ismultipleitemselectionallowed}

Indicates whether multiple items could be selected in the page field. The default value is false.

```python
def isMultipleItemSelectionAllowed(self) -> bool
```

**Returns:** bool

### isRepeatItemLabels() {#isrepeatitemlabels}

Indicates whether to repeat labels of the field in the row or column region. The default value is false.

```python
def isRepeatItemLabels(self) -> bool
```

**Returns:** bool

### isValueFields() {#isvaluefields}

:deprecated: Use PivotField.IsValuesField property instead.

```python
def isValueFields(self) -> bool
```

**Returns:** bool

### isValuesField() {#isvaluesfield}

Indicates whether this field represents values field.

```python
def isValuesField(self) -> bool
```

**Returns:** bool

### setAllowDraggingToColumn(bool) {#setallowdraggingtocolumn}

Indicates whether the specified field can be dragged to the column region. The default value is true.

```python
def setAllowDraggingToColumn(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setAllowDraggingToData(bool) {#setallowdraggingtodata}

Indicates whether the specified field can be dragged to the values region. The default value is true.

```python
def setAllowDraggingToData(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setAllowDraggingToPage(bool) {#setallowdraggingtopage}

Indicates whether the specified field can be dragged to the page region. The default value is true.

```python
def setAllowDraggingToPage(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setAllowDraggingToRow(bool) {#setallowdraggingtorow}

Indicates whether the specified field can be dragged to the row region. The default value is true.

```python
def setAllowDraggingToRow(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setAllowRemovingFromView(bool) {#setallowremovingfromview}

Indicates whether this pivot field can be removed from the PivotTable view. The default value is true.

```python
def setAllowRemovingFromView(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setAscendShow(bool) {#setascendshow}

:deprecated: Use  PivotField.Top10AutoShowSettings.IsTop property or PivotField.Top10AutoShow() method instead.

```python
def setAscendShow(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setAscendSort(bool) {#setascendsort}

:deprecated: Use PivotField.SortSetting.SortType property or PivotField.SortBy() method instead.

```python
def setAscendSort(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setAutoShow(bool) {#setautoshow}

:deprecated: Use  PivotField.Top10AutoShowSettings.IsAutoShow property  or PivotField.Top10AutoShow() method instead.

```python
def setAutoShow(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setAutoShowCount(int) {#setautoshowcount}

:deprecated: Use  PivotField.Top10AutoShowSettings.AutoShowCount property or PivotField.Top10AutoShow() method instead.

```python
def setAutoShowCount(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setAutoShowField(int) {#setautoshowfield}

:deprecated: Use  PivotField.Top10AutoShowSettings.RankBy property or PivotField.Top10AutoShow() method instead.

```python
def setAutoShowField(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setAutoSort(bool) {#setautosort}

:deprecated: Use PivotField.SortSetting.SortType property or PivotField.SortBy() method instead.

```python
def setAutoSort(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setAutoSortField(int) {#setautosortfield}

:deprecated: Use PivotField.SortSetting.SortBy property or PivotField.SortBy() method instead.

```python
def setAutoSortField(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setAutoSubtotals(bool) {#setautosubtotals}

Indicates whether the specified field shows automatic subtotals. Default is true.

```python
def setAutoSubtotals(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setBaseIndex(int) {#setbaseindex}

Represents the index in the source pivot fields.

```python
def setBaseIndex(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setCurrentPageItem(int) {#setcurrentpageitem}

Sets the currently displayed page item for this pivot field (page field only).

```python
def setCurrentPageItem(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setCurrentPageItemText(str) {#setcurrentpageitemtext}

Gets the display text of the current page item for this pivot field (page field only).

```python
def setCurrentPageItemText(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setDisplayName(str) {#setdisplayname}

Represents the display name of pivot field in the pivot table view.

```python
def setDisplayName(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setDragToColumn(bool) {#setdragtocolumn}

:deprecated: Use PivotField.AllowDraggingToColumn property instead.

```python
def setDragToColumn(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setDragToData(bool) {#setdragtodata}

:deprecated: Use PivotField.AllowDraggingToData property instead.

```python
def setDragToData(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setDragToHide(bool) {#setdragtohide}

:deprecated: Use PivotField.AllowRemovingFromView property instead.

```python
def setDragToHide(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setDragToPage(bool) {#setdragtopage}

:deprecated: Use PivotField.AllowDraggingToPage property instead.

```python
def setDragToPage(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setDragToRow(bool) {#setdragtorow}

:deprecated: Use PivotField.AllowDraggingToRow property instead.

```python
def setDragToRow(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setFunction(int) {#setfunction}

Represents the function used to summarize this PivotTable data field. See ConsolidationFunction

```python
def setFunction(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setIncludeNewItemsInFilter(bool) {#setincludenewitemsinfilter}

Indicates whether to include new items to the field in manual filter. The default value is false.

```python
def setIncludeNewItemsInFilter(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setInsertBlankRow(bool) {#setinsertblankrow}

Indicates whether to insert a blank line after each item. Only for row fields.

```python
def setInsertBlankRow(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setInsertPageBreaksBetweenItems(bool) {#setinsertpagebreaksbetweenitems}

Indicates whether to insert page breaks after each item. The default value is false.

```python
def setInsertPageBreaksBetweenItems(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setMultipleItemSelectionAllowed(bool) {#setmultipleitemselectionallowed}

Indicates whether multiple items could be selected in the page field. The default value is false.

```python
def setMultipleItemSelectionAllowed(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setName(str) {#setname}

Represents the name of PivotField.

```python
def setName(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setNonAutoSortDefault(bool) {#setnonautosortdefault}

:deprecated: Use !PivotField.SortSetting.IsSimpleSort property instead.

```python
def setNonAutoSortDefault(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setNumber(int) {#setnumber}

Represents the built-in display format of numbers and dates.

```python
def setNumber(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setNumberFormat(str) {#setnumberformat}

Represents the custom display format of numbers and dates.

```python
def setNumberFormat(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setRepeatItemLabels(bool) {#setrepeatitemlabels}

Indicates whether to repeat labels of the field in the row or column region. The default value is false.

```python
def setRepeatItemLabels(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setShowAllItems(bool) {#setshowallitems}

Indicates whether to display all items in the PivotTable view, even if they don't contain summary data. The default value is false.

```python
def setShowAllItems(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setShowCompact(bool) {#setshowcompact}

:deprecated: Use PivotField.ShowInCompactForm instead.

```python
def setShowCompact(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setShowInCompactForm(bool) {#setshowincompactform}

Sets a value indicating whether this row field uses compact form layout. Only applies to row fields.

```python
def setShowInCompactForm(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setShowInOutlineForm(bool) {#setshowinoutlineform}

Sets a value indicating whether this row field uses outline layout. Only applies to row fields.

```python
def setShowInOutlineForm(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setShowSubtotalAtTop(bool) {#setshowsubtotalattop}

Indicates whether to display subtotals at the top or bottom of items.

```python
def setShowSubtotalAtTop(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setSubtotals(int, bool) {#setsubtotals}

Sets how to subtotal the specified field.

```python
def setSubtotals(self, subtotalType : int, shown : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| subtotalType | int | PivotFieldSubtotalType. PivotFieldSubtotalType |
| shown | bool | Whether the specified field shows that subtotals. |

**Returns:** None

### setSubtotals(int) {#setsubtotals_1}

Sets the subtotals of the field. Only for Row or Column pivot field. See PivotFieldSubtotalType

```python
def setSubtotals(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### showAllDetails() {#showalldetails}

Show all details of each pivot item.

```python
def showAllDetails(self) -> None
```

**Returns:** None

### showValuesAs(int, int, int, int) {#showvaluesas}

:deprecated: Use PivotField.ShowValuesAs(PivotShowValuesAsType,int int) method instead.

```python
def showValuesAs(self, displayFormat : int, baseField : int, baseItemPositionType : int, baseItem : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| displayFormat | int |  |
| baseField | int |  |
| baseItemPositionType | int |  |
| baseItem | int |  |

**Returns:** None

### showValuesAs(int, int, int) {#showvaluesas_1}

Sets the "Show Values As" calculation for this pivot field.

```python
def showValuesAs(self, showValuesAsType : int, baseField : int, baseItem : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| showValuesAsType | int | PivotShowValuesAsType. Type of the "Show Values As" calculation. |
| baseField | int | Index of the base field used for the calculation. |
| baseItem | int |  |

**Returns:** None

### showValuesAs(int, str, str) {#showvaluesas_2}

Configures the "Show Values As" calculation for this data field.

```python
def showValuesAs(self, showValuesAsType : int, baseField : str, baseItem : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| showValuesAsType | int | PivotShowValuesAsType. The calculation type for Show Values As. |
| baseField | str | The name of the base field used in the calculation. |
| baseItem | str |  |

**Returns:** None

### sortBy(int) {#sortby}

Sorts this pivot field.

```python
def sortBy(self, sortType : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| sortType | int | SortOrder. The type of sorting this field. |

**Returns:** None

### sortBy(int, int) {#sortby_1}

:deprecated: Use PivotField.SortBy(SortOrder, int,string) method or PivotField.IsAutoSort property instead.

```python
def sortBy(self, sortType : int, fieldSortedBy : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| sortType | int |  |
| fieldSortedBy | int |  |

**Returns:** None

### sortBy(int, int, int, str) {#sortby_2}

:deprecated: Use PivotField.SortBy(SortOrder, int,string) method instead.

```python
def sortBy(self, sortType : int, fieldSortedBy : int, dataType : int, cellName : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| sortType | int |  |
| fieldSortedBy | int |  |
| dataType | int |  |
| cellName | str |  |

**Returns:** None

### sortBy(int, int, str) {#sortby_3}

Sorts this pivot field.

```python
def sortBy(self, sortType : int, fieldSortedBy : int, cellName : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| sortType | int | SortOrder. The type of sorting this field. |
| fieldSortedBy | int | The index of pivot field sorted by. |
| cellName | str | Sort by values in the row or column. |

**Returns:** None

### top10AutoShow(bool, bool, int, int) {#top10autoshow}

Configures Top10 AutoShow settings for this pivot field.

```python
def top10AutoShow(self, isAutoShow : bool, isTop : bool, count : int, rankBy : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| isAutoShow | bool | true to enable AutoShow; false to disable. |
| isTop | bool | If true, shows top items; false shows bottom items. |
| count | int | Number of top/bottom items to display. |
| rankBy | int | Index of data field used for ranking. Use -1 to rank by pivot item's own values. |

**Returns:** None

### ungroup() {#ungroup}

Ungroup the pivot field.

```python
def ungroup(self) -> None
```

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

