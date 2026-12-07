---
title: "ListObject Class"
linktitle: "ListObject"
articleTitle: "ListObject"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.ListObject class. Represents a table in a worksheet."
type: docs
weight: 3820
url: "/python-java/asposecells.api/listobject/"
keywords: "ListObject, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## ListObject class

Represents a table in a worksheet.

```python
class ListObject
```

## Methods

| Name | Description |
| --- | --- |
| [applyStyleToRange](#applystyletorange)() | Apply the table style to the range. |
| [convertToRange](#converttorange)() | Convert the table to range. |
| [convertToRange](#converttorange_1)(TableToRangeOptions) | Convert the table to range. |
| [filter](#filter)() | :deprecated: Use set ListObject.HasAutoFilter property |
| [getAlternativeDescription](#getalternativedescription)() | Gets the alternative description. |
| [getAlternativeText](#getalternativetext)() | Gets the alternative text. |
| [getAutoFilter](#getautofilter)() | Gets auto filter of this table. |
| [getComment](#getcomment)() | Gets the comment of the table. |
| [getDataRange](#getdatarange)() | Gets the data range of the Table. |
| [getDataSourceType](#getdatasourcetype)() | Gets the data source type of the table. See TableDataSourceType |
| [getDisplayName](#getdisplayname)() | Gets the display name of the table. |
| [getEndColumn](#getendcolumn)() | Gets the end column of the range. |
| [getEndRow](#getendrow)() | Gets the end row of the range. |
| [getListColumns](#getlistcolumns)() | Gets the ListColumn list of this table. |
| [getQueryTable](#getquerytable)() | Gets the linked QueryTable. |
| [getShowHeaderRow](#getshowheaderrow)() | Gets whether this Table shows header row. |
| [getShowTableStyleColumnStripes](#getshowtablestylecolumnstripes)() | Indicates whether column stripe formatting is applied to. |
| [getShowTableStyleFirstColumn](#getshowtablestylefirstcolumn)() | Indicates whether the first column in the table is the style applied to. |
| [getShowTableStyleLastColumn](#getshowtablestylelastcolumn)() | Indicates whether the last column in the table is the style applied to. |
| [getShowTableStyleRowStripes](#getshowtablestylerowstripes)() | Indicates whether row stripe formatting is applied to. |
| [getShowTotals](#getshowtotals)() | Gets whether this TAble shows total row. |
| [getStartColumn](#getstartcolumn)() | Gets the start column of the range. |
| [getStartRow](#getstartrow)() | Gets the start row of the range. |
| [getTableStyleName](#gettablestylename)() | Gets the table style name. |
| [getTableStyleType](#gettablestyletype)() | Gets and the built-in table style. See TableStyleType |
| [getXmlMap](#getxmlmap)() | Gets an ListObject.getXmlMap() used for this list. |
| [hasAutoFilter](#hasautofilter)() | Indicates whether auto filter is applied to this table. |
| [putCellFormula](#putcellformula)(int, int, str) | Put the formula to the cell in the table. |
| [putCellFormula](#putcellformula_1)(int, int, str, bool) | Put the formula to the cell in the table. |
| [putCellValue](#putcellvalue)(int, int, Any) | Put the value to the cell. |
| [putCellValue](#putcellvalue_1)(int, int, Any, bool) | Put the value to the cell. |
| [removeAutoFilter](#removeautofilter)() | Removes auto filter which is applied to this table. |
| [resize](#resize)(int, int, int, int, bool) | Resize the range of the list object. |
| [setAlternativeDescription](#setalternativedescription)(str) | Sets the alternative description. |
| [setAlternativeText](#setalternativetext)(str) | Sets the alternative text. |
| [setComment](#setcomment)(str) | Sets the comment of the table. |
| [setDisplayName](#setdisplayname)(str) | Sets the display name of the table. |
| [setHasAutoFilter](#sethasautofilter)(bool) | Indicates whether auto filter is applied to this table. |
| [setShowHeaderRow](#setshowheaderrow)(bool) | Sets whether this Table shows header row. |
| [setShowTableStyleColumnStripes](#setshowtablestylecolumnstripes)(bool) | Indicates whether column stripe formatting is applied to. |
| [setShowTableStyleFirstColumn](#setshowtablestylefirstcolumn)(bool) | Indicates whether the first column in the table is the style applied to. |
| [setShowTableStyleLastColumn](#setshowtablestylelastcolumn)(bool) | Indicates whether the last column in the table is the style applied to. |
| [setShowTableStyleRowStripes](#setshowtablestylerowstripes)(bool) | Indicates whether row stripe formatting is applied to. |
| [setShowTotals](#setshowtotals)(bool) | Sets whether this TAble shows total row. |
| [setTableStyleName](#settablestylename)(str) | Sets the table style name. |
| [setTableStyleType](#settablestyletype)(int) | Gets and the built-in table style. See TableStyleType |
| [updateColumnName](#updatecolumnname)() | Updates all list columns' name to cells in the table. |

### applyStyleToRange() {#applystyletorange}

Apply the table style to the range.

```python
def applyStyleToRange(self) -> None
```

**Returns:** None

### convertToRange() {#converttorange}

Convert the table to range.

```python
def convertToRange(self) -> None
```

**Returns:** None

### convertToRange(TableToRangeOptions) {#converttorange_1}

Convert the table to range.

```python
def convertToRange(self, options : TableToRangeOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| options | TableToRangeOptions | the options when converting table to range. |

**Returns:** None

### filter() {#filter}

:deprecated: Use set ListObject.HasAutoFilter property

```python
def filter(self) -> AutoFilter
```

**Returns:** [AutoFilter](../../../asposecells.api/autofilter/)

### getAlternativeDescription() {#getalternativedescription}

Gets the alternative description.

```python
def getAlternativeDescription(self) -> str
```

**Returns:** str

### getAlternativeText() {#getalternativetext}

Gets the alternative text.

```python
def getAlternativeText(self) -> str
```

**Returns:** str

### getAutoFilter() {#getautofilter}

Gets auto filter of this table.

```python
def getAutoFilter(self) -> AutoFilter
```

**Returns:** [AutoFilter](../../../asposecells.api/autofilter/)

### getComment() {#getcomment}

Gets the comment of the table.

```python
def getComment(self) -> str
```

**Returns:** str

### getDataRange() {#getdatarange}

Gets the data range of the Table.

```python
def getDataRange(self) -> Range
```

**Returns:** [Range](../../../asposecells.api/range/)

### getDataSourceType() {#getdatasourcetype}

Gets the data source type of the table. See TableDataSourceType

```python
def getDataSourceType(self) -> int
```

**Returns:** int

### getDisplayName() {#getdisplayname}

Gets the display name of the table.

```python
def getDisplayName(self) -> str
```

**Returns:** str

### getEndColumn() {#getendcolumn}

Gets the end column of the range.

```python
def getEndColumn(self) -> int
```

**Returns:** int

### getEndRow() {#getendrow}

Gets the end  row of the range.

```python
def getEndRow(self) -> int
```

**Returns:** int

### getListColumns() {#getlistcolumns}

Gets the ListColumn list of this table.

```python
def getListColumns(self) -> ListColumnCollection
```

**Returns:** [ListColumnCollection](../../../asposecells.api/listcolumncollection/)

### getQueryTable() {#getquerytable}

Gets the linked QueryTable.

```python
def getQueryTable(self) -> QueryTable
```

**Returns:** [QueryTable](../../../asposecells.api/querytable/)

### getShowHeaderRow() {#getshowheaderrow}

Gets whether this Table shows header row.

```python
def getShowHeaderRow(self) -> bool
```

**Returns:** bool

### getShowTableStyleColumnStripes() {#getshowtablestylecolumnstripes}

Indicates whether column stripe formatting is applied to.

```python
def getShowTableStyleColumnStripes(self) -> bool
```

**Returns:** bool

### getShowTableStyleFirstColumn() {#getshowtablestylefirstcolumn}

Indicates whether the first column in the table is the style applied to.

```python
def getShowTableStyleFirstColumn(self) -> bool
```

**Returns:** bool

### getShowTableStyleLastColumn() {#getshowtablestylelastcolumn}

Indicates whether the last column in the table is the style applied to.

```python
def getShowTableStyleLastColumn(self) -> bool
```

**Returns:** bool

### getShowTableStyleRowStripes() {#getshowtablestylerowstripes}

Indicates whether row stripe formatting is applied to.

```python
def getShowTableStyleRowStripes(self) -> bool
```

**Returns:** bool

### getShowTotals() {#getshowtotals}

Gets whether this TAble shows total row.

```python
def getShowTotals(self) -> bool
```

**Returns:** bool

### getStartColumn() {#getstartcolumn}

Gets the start column of the range.

```python
def getStartColumn(self) -> int
```

**Returns:** int

### getStartRow() {#getstartrow}

Gets the start row of the range.

```python
def getStartRow(self) -> int
```

**Returns:** int

### getTableStyleName() {#gettablestylename}

Gets the table style name.

```python
def getTableStyleName(self) -> str
```

**Returns:** str

### getTableStyleType() {#gettablestyletype}

Gets and the built-in table style. See TableStyleType

```python
def getTableStyleType(self) -> int
```

**Returns:** int

### getXmlMap() {#getxmlmap}

Gets an ListObject.getXmlMap() used for this list.

```python
def getXmlMap(self) -> XmlMap
```

**Returns:** [XmlMap](../../../asposecells.api/xmlmap/)

### hasAutoFilter() {#hasautofilter}

Indicates whether auto filter is applied to this table.

```python
def hasAutoFilter(self) -> bool
```

**Returns:** bool

### putCellFormula(int, int, str) {#putcellformula}

Put the formula to the cell in the table.

```python
def putCellFormula(self, rowOffset : int, columnOffset : int, formula : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| rowOffset | int | The row offset in the table. |
| columnOffset | int | The column offset in the table. |
| formula | str | The formula of the cell. |

**Returns:** None

### putCellFormula(int, int, str, bool) {#putcellformula_1}

Put the formula to the cell in the table.

```python
def putCellFormula(self, rowOffset : int, columnOffset : int, formula : str, isTotalsRowFormula : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| rowOffset | int | The row offset in the table. |
| columnOffset | int | The column offset in the table. |
| formula | str | The formula of the cell. |
| isTotalsRowFormula | bool |  |

**Returns:** None

### putCellValue(int, int, Any) {#putcellvalue}

Put the value to the cell.

```python
def putCellValue(self, rowOffset : int, columnOffset : int, value : Any) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| rowOffset | int | The row offset in the table. |
| columnOffset | int | The column offset in the table. |
| value | Any | The cell value. |

**Returns:** None

### putCellValue(int, int, Any, bool) {#putcellvalue_1}

Put the value to the cell.

```python
def putCellValue(self, rowOffset : int, columnOffset : int, value : Any, isTotalsRowLabel : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| rowOffset | int | The row offset in the table. |
| columnOffset | int | The column offset in the table. |
| value | Any | The cell value. |
| isTotalsRowLabel | bool |  |

**Returns:** None

### removeAutoFilter() {#removeautofilter}

Removes auto filter which is applied to this table.

```python
def removeAutoFilter(self) -> None
```

**Returns:** None

### resize(int, int, int, int, bool) {#resize}

Resize the range of the list object.

```python
def resize(self, startRow : int, startColumn : int, endRow : int, endColumn : int, hasHeaders : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| startRow | int | The start row index of the new range. |
| startColumn | int | The start column index of the new range. |
| endRow | int | The end row index of the new range. |
| endColumn | int | The end column index of the new range. |
| hasHeaders | bool | Whether this table has headers. |

**Returns:** None

### setAlternativeDescription(str) {#setalternativedescription}

Sets the alternative description.

```python
def setAlternativeDescription(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setAlternativeText(str) {#setalternativetext}

Sets the alternative text.

```python
def setAlternativeText(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setComment(str) {#setcomment}

Sets the comment of the table.

```python
def setComment(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setDisplayName(str) {#setdisplayname}

Sets the display name of the table.

```python
def setDisplayName(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setHasAutoFilter(bool) {#sethasautofilter}

Indicates whether auto filter is applied to this table.

```python
def setHasAutoFilter(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setShowHeaderRow(bool) {#setshowheaderrow}

Sets whether this Table shows header row.

```python
def setShowHeaderRow(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setShowTableStyleColumnStripes(bool) {#setshowtablestylecolumnstripes}

Indicates whether column stripe formatting is applied to.

```python
def setShowTableStyleColumnStripes(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setShowTableStyleFirstColumn(bool) {#setshowtablestylefirstcolumn}

Indicates whether the first column in the table is the style applied to.

```python
def setShowTableStyleFirstColumn(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setShowTableStyleLastColumn(bool) {#setshowtablestylelastcolumn}

Indicates whether the last column in the table is the style applied to.

```python
def setShowTableStyleLastColumn(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setShowTableStyleRowStripes(bool) {#setshowtablestylerowstripes}

Indicates whether row stripe formatting is applied to.

```python
def setShowTableStyleRowStripes(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setShowTotals(bool) {#setshowtotals}

Sets whether this TAble shows total row.

```python
def setShowTotals(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setTableStyleName(str) {#settablestylename}

Sets the table style name.

```python
def setTableStyleName(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setTableStyleType(int) {#settablestyletype}

Gets and the built-in table style. See TableStyleType

```python
def setTableStyleType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### updateColumnName() {#updatecolumnname}

Updates all list columns' name to cells in the table.

```python
def updateColumnName(self) -> None
```

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

