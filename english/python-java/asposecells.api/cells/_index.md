---
title: "Cells Class"
linktitle: "Cells"
articleTitle: "Cells"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.Cells class. Encapsulates a collection of cell relevant objects, such as Cell, Row, ...etc."
type: docs
weight: 630
url: "/python-java/asposecells.api/cells/"
keywords: "Cells, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## Cells class

Encapsulates a collection of cell relevant objects, such as [Cell](../cell/), [Row](../row/), ...etc.

```python
class Cells
```

## Methods

| Name | Description |
| --- | --- |
| [addRange](#addrange)(Range) | Adds a range object reference to cells |
| [applyColumnStyle](#applycolumnstyle)(int, Style, StyleFlag) | Applies formats for a whole column. |
| [applyRowStyle](#applyrowstyle)(int, Style, StyleFlag) | Applies formats for a whole row. |
| [applyStyle](#applystyle)(Style, StyleFlag) | Applies formats for a whole worksheet. |
| [checkCell](#checkcell)(int, int) | Gets the Cell element or null at the specified cell row index and column index. |
| [checkColumn](#checkcolumn)(int) | Gets the Column element or null at the specified column index. |
| [checkRow](#checkrow)(int) | Gets the Row element or null at the specified cell row index. |
| [clear](#clear)() | Clears all data of the worksheet. |
| [clearContents](#clearcontents)(CellArea) | Clears contents of a range. |
| [clearContents](#clearcontents_1)(int, int, int, int) | Clears contents of a range. |
| [clearFormats](#clearformats)(CellArea) | Clears formatting of a range. |
| [clearFormats](#clearformats_1)(int, int, int, int) | Clears formatting of a range. |
| [clearMergedCells](#clearmergedcells)() | Clears all merged ranges. |
| [clearRange](#clearrange)(CellArea) | Clears contents and formatting of a range. |
| [clearRange](#clearrange_1)(int, int, int, int) | Clears contents and formatting of a range. |
| [convertStringToNumericValue](#convertstringtonumericvalue)() | Converts all string data in the worksheet to numeric value if possible. |
| [copyColumn](#copycolumn)(Cells, int, int) | Copies data and formats of a whole column. |
| [copyColumns](#copycolumns)(Cells, int, int, int, PasteOptions) | Copies data and formats of a whole column. |
| [copyColumns](#copycolumns_1)(Cells, int, int, int) | Copies data and formats of whole columns. |
| [copyColumns](#copycolumns_2)(Cells, int, int, int, int) | Copies data and formats of the whole columns. |
| [copyRow](#copyrow)(Cells, int, int) | Copies data and formats of a whole row. |
| [copyRows](#copyrows)(Cells, int, int, int) | Copies data and formats of some whole rows. |
| [copyRows](#copyrows_1)(Cells, int, int, int, CopyOptions) | Copies data and formats of some whole rows. |
| [copyRows](#copyrows_2)(Cells, int, int, int, CopyOptions, PasteOptions) | Copies data and formats of some whole rows. |
| [createRange](#createrange)(str, str) | Creates a Range object from a range of cells. |
| [createRange](#createrange_1)(int, int, int, int) | Creates a Range object from a range of cells. |
| [createRange](#createrange_2)(str) | Creates a Range object from an address of the range. |
| [createRange](#createrange_3)(int, int, bool) | Creates a Range object from rows of cells or columns of cells. |
| [deleteBlankColumns](#deleteblankcolumns)() | Delete all blank columns which do not contain any data. |
| [deleteBlankColumns](#deleteblankcolumns_1)(DeleteOptions) | Delete all blank columns which do not contain any data. |
| [deleteBlankRows](#deleteblankrows)() | Delete all blank rows which do not contain any data or other object. |
| [deleteBlankRows](#deleteblankrows_1)(DeleteOptions) | Delete all blank rows which do not contain any data or some special objects such as visible comment, pivot table. |
| [deleteColumn](#deletecolumn)(int, bool) | Deletes a column. |
| [deleteColumn](#deletecolumn_1)(int) | Deletes a column. |
| [deleteColumns](#deletecolumns)(int, int, bool) | Deletes several columns. |
| [deleteColumns](#deletecolumns_1)(int, int, DeleteOptions) | Deletes several columns. |
| [deleteRange](#deleterange)(int, int, int, int, int) | Deletes a range of cells and shift cells according to the shift option. |
| [deleteRow](#deleterow)(int) | Deletes a row. |
| [deleteRow](#deleterow_1)(int, bool) | Deletes a row. |
| [deleteRows](#deleterows)(int, int) | Deletes multiple rows. |
| [deleteRows](#deleterows_1)(int, int, bool) | Deletes multiple rows in the worksheet. |
| [deleteRows](#deleterows_2)(int, int, DeleteOptions) | Deletes multiple rows in the worksheet. |
| [dispose](#dispose)() | Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources. |
| [endCellInColumn](#endcellincolumn)(int) | Gets the last cell in this column. |
| [endCellInColumn](#endcellincolumn_1)(int, int, int, int) | Gets the last cell with maximum column index in this range. |
| [endCellInRow](#endcellinrow)(int) | Gets the last cell in this row. |
| [endCellInRow](#endcellinrow_1)(int, int, int, int) | Gets the last cell with maximum row index in this range. |
| [exportArray](#exportarray)(int, int, int, int) | Exports data in the Cells collection to a two-dimension array object. |
| [exportTypeArray](#exporttypearray)(int, int, int, int) | Exports cell value type in the Cells collection to a two-dimension array object. |
| [find](#find)(Any, Cell) | Finds the cell containing with the input object. |
| [find](#find_1)(Any, Cell, FindOptions) | Finds the cell containing with the input object. |
| [get](#get)(int, int) | Gets the Cell element at the specified cell row index and column index. |
| [get](#get_1)(str) | Gets the Cell element at the specified cell name. |
| [getCellDisplayStyle](#getcelldisplaystyle)(int, int) | Get the display style of given cell. |
| [getCellDisplayStyle](#getcelldisplaystyle_1)(int, int, int) | Get the display style of given cell. |
| [getCellStyle](#getcellstyle)(int, int) | Get the style of given cell. |
| [getCellsWithPlaceInCellPicture](#getcellswithplaceincellpicture)() | Gets all cells that contain embedded picture. |
| [getColumnOriginalWidthPoint](#getcolumnoriginalwidthpoint)(int) | :deprecated: Use Cells.GetColumnWidth(int ,bool , CellsUnitType ) method, instead. |
| [getColumnWidth](#getcolumnwidth)(int, bool, int) | Gets the column width. |
| [getColumnWidth](#getcolumnwidth_1)(int) | Gets the width(in unit of characters) of the specified column in normal view |
| [getColumnWidthInch](#getcolumnwidthinch)(int) | :deprecated: Use Cells.GetColumnWidth(int ,bool , CellsUnitType ) method, instead. |
| [getColumnWidthPixel](#getcolumnwidthpixel)(int) | Gets the width of the specified column in normal view, in units of pixel. |
| [getColumnWidthPixel](#getcolumnwidthpixel_1)(int, bool) | :deprecated: Use Cells.GetColumnWidth(int ,bool , CellsUnitType ) method, instead. |
| [getColumns](#getcolumns)() | Gets the collection of Column objects that represents the individual columns in this worksheet. |
| [getCount](#getcount)() | Gets the total count of instantiated Cell objects. |
| [getCountLarge](#getcountlarge)() | Gets the total count of instantiated Cell objects. |
| [getDependents](#getdependents)(bool, int, int) | Get all cells which refer to the specific cell. |
| [getDependentsInCalculation](#getdependentsincalculation)(int, int, bool) | Gets all cells whose calculated result depends on specific cell. |
| [getFirstCell](#getfirstcell)() | Gets the first cell in this worksheet. |
| [getFirstDataRow](#getfirstdatarow)(int) | Gets the first row index of cell which contains data in the specified column. |
| [getGroupedColumnOutlineLevel](#getgroupedcolumnoutlinelevel)(int) | Gets the outline level (zero-based) of the column. |
| [getGroupedRowOutlineLevel](#getgroupedrowoutlinelevel)(int) | Gets the outline level (zero-based) of the row. |
| [getLastCell](#getlastcell)() | Gets the last cell in this worksheet. |
| [getLastDataRow](#getlastdatarow)(int) | Gets the last row index of cell which contains data in the specified column. |
| [getMaxColumn](#getmaxcolumn)() | Maximum column index of those cells that have been instantiated in the collection(does not include the column where style is defined for the whole column but no cell has been instantiated in it). |
| [getMaxDataColumn](#getmaxdatacolumn)() | Maximum column index of cell which contains data. |
| [getMaxDataRow](#getmaxdatarow)() | Maximum row index of cell which contains data. |
| [getMaxDisplayRange](#getmaxdisplayrange)() | Gets the max range which includes data, merged cells and shapes. |
| [getMaxGroupedColumnOutlineLevel](#getmaxgroupedcolumnoutlinelevel)() | Gets the max grouped column outline level (zero-based). |
| [getMaxGroupedRowOutlineLevel](#getmaxgroupedrowoutlinelevel)() | Gets the max grouped row outline level (zero-based). |
| [getMaxRow](#getmaxrow)() | Maximum row index of cell which contains data or style. |
| [getMemorySetting](#getmemorysetting)() | Gets the memory usage option for this cells. See MemorySetting |
| [getMergedAreas](#getmergedareas)() | Gets all merged cells. |
| [getMergedCells](#getmergedcells)() | :deprecated: Use Cells.GetMergedAreas() instead. |
| [getMinColumn](#getmincolumn)() | Minimum column index of those cells that have been instantiated in the collection(does not include the column where style is defined for the whole column but no cell has been instantiated in it). |
| [getMinDataColumn](#getmindatacolumn)() | Minimum column index of cell which contains data. |
| [getMinDataRow](#getmindatarow)() | Minimum row index of cell which contains data. |
| [getMinRow](#getminrow)() | Minimum row index of cell which contains data or style. |
| [getMultiThreadReading](#getmultithreadreading)() | Gets whether the cells data model should support Multi-Thread reading. Default value of this property is false. |
| [getOdsCellFields](#getodscellfields)() | Gets the list of fields of ods. |
| [getPreserveString](#getpreservestring)() | Gets a value indicating whether all worksheet values are preserved as strings. Default is false. |
| [getRanges](#getranges)() | Gets the collection of Range objects created at run time. |
| [getRowEnumerator](#getrowenumerator)() | :deprecated: Use RowCollection.GetEnumerator() method, instead. |
| [getRowHeight](#getrowheight)(int, bool, int) | Gets row's height. |
| [getRowHeight](#getrowheight_1)(int) | Gets the height of a specified row, in unit of points. |
| [getRowHeightInch](#getrowheightinch)(int) | Gets the height of a specified row in unit of inches. |
| [getRowHeightPixel](#getrowheightpixel)(int) | Gets the height of a specified row in unit of pixel. |
| [getRowOriginalHeightPoint](#getroworiginalheightpoint)(int) | :deprecated: Use Cells.GetRowHeight(int,bool,CellsUnitType) method, instead. |
| [getRows](#getrows)() | Gets the collection of Row objects that represents the individual rows in this worksheet. |
| [getStandardHeight](#getstandardheight)() | Gets the default row height in this worksheet, in unit of points. |
| [getStandardHeightInch](#getstandardheightinch)() | Gets the default row height in this worksheet, in unit of inches. |
| [getStandardHeightPixels](#getstandardheightpixels)() | Gets the default row height in this worksheet, in unit of pixels. |
| [getStandardWidth](#getstandardwidth)() | Gets the default column width in the worksheet, in unit of characters. |
| [getStandardWidthInch](#getstandardwidthinch)() | Gets the default column width in the worksheet, in unit of inches. |
| [getStandardWidthPixels](#getstandardwidthpixels)() | Gets the default column width in the worksheet, in unit of pixels. |
| [getStyle](#getstyle)() | Gets the default style of the worksheet. |
| [getViewColumnWidthPixel](#getviewcolumnwidthpixel)(int) | Get the width in different view type. |
| [getViewRowHeight](#getviewrowheight)(int) | Gets the height of a specified row. |
| [getViewRowHeightInch](#getviewrowheightinch)(int) | Gets the height of a specified row in unit of inches. |
| [groupColumns](#groupcolumns)(int, int) | Groups columns. |
| [groupColumns](#groupcolumns_1)(int, int, bool) | Groups columns. |
| [groupRows](#grouprows)(int, int, bool) | Groups rows. |
| [groupRows](#grouprows_1)(int, int) | Groups rows. |
| [hideColumn](#hidecolumn)(int) | Hides a column. |
| [hideColumns](#hidecolumns)(int, int) | Hide multiple columns. |
| [hideGroupDetail](#hidegroupdetail)(bool, int) | Collapses the grouped rows/columns. |
| [hideRow](#hiderow)(int) | Hides a row. |
| [hideRows](#hiderows)(int, int) | Hides multiple rows. |
| [importArray](#importarray)(list[list[str]], int, int) | Imports a two-dimension array of string into a worksheet. |
| [importArray](#importarray_1)(list[str], int, int, bool) | Imports an array of string into a worksheet. |
| [importArray](#importarray_2)(list[list[int]], int, int) | Imports a two-dimension array of integer into a worksheet. |
| [importArray](#importarray_3)(list[int], int, int, bool) | Imports an array of integer into a worksheet. |
| [importArray](#importarray_4)(list[list[float]], int, int) | Imports a two-dimension array of double into a worksheet. |
| [importArray](#importarray_5)(list[float], int, int, bool) | Imports an array of double into a worksheet. |
| [importArrayList](#importarraylist)(list[Any], int, int, bool) | Imports an arraylist of data into a worksheet. |
| [importCSV](#importcsv)(str, str, bool, int, int) | Import a CSV file to the cells. |
| [importCSV](#importcsv_1)(InputStream, str, bool, int, int) | Import a CSV file to the cells. |
| [importCSV](#importcsv_2)(str, TxtLoadOptions, int, int) | Import a CSV file to the cells. |
| [importCSV](#importcsv_3)(InputStream, TxtLoadOptions, int, int) | Import a CSV file to the cells. |
| [importCustomObjects](#importcustomobjects)(Collection, list[str], bool, int, int, int, bool, str, bool) | Imports custom objects. |
| [importCustomObjects](#importcustomobjects_1)(Collection, int, int, ImportTableOptions) | Imports custom objects. |
| [importData](#importdata)(ICellsDataTable, int, int, ImportTableOptions) | Import data from custom data table. |
| [importFormulaArray](#importformulaarray)(list[str], int, int, bool) | Imports an array of formula into a worksheet. |
| [importObjectArray](#importobjectarray)(list[Any], int, int, bool) | Imports an array of data into a worksheet. |
| [importObjectArray](#importobjectarray_1)(list[Any], int, int, bool, int) | Imports an array of data into a worksheet. |
| [importResultSet](#importresultset)(ResultSet, str, ImportTableOptions) | Imports data in a ResultSet object to the worksheet. |
| [importResultSet](#importresultset_1)(ResultSet, int, int, ImportTableOptions) | Imports data in a ResultSet object to the worksheet. |
| [importResultSet](#importresultset_2)(ResultSet, int, int, int, int, bool) | Imports data in a ResultSet object to the worksheet. |
| [importResultSet](#importresultset_3)(ResultSet, str, int, int, bool) | Imports data in a ResultSet object to the worksheet. |
| [importResultSet](#importresultset_4)(ResultSet, int, int, bool) | Imports data in a ResultSet object to the worksheet. |
| [importResultSet](#importresultset_5)(ResultSet, str, bool) | Imports data in a ResultSet object to the worksheet. |
| [importResultSet](#importresultset_6)(ResultSet, int, int, int, int, bool, str, bool) | Imports data in a ResultSet object to the worksheet. |
| [importResultSet](#importresultset_7)(ResultSet, int, int, bool, str, bool) | Imports data in a ResultSet object to the worksheet. |
| [importTwoDimensionArray](#importtwodimensionarray)(list[list[Any]], int, int) | Imports a two-dimension array of data into a worksheet. |
| [importTwoDimensionArray](#importtwodimensionarray_1)(list[list[Any]], int, int, bool) | Imports a two-dimension array of data into a worksheet. |
| [importTwoDimensionArray](#importtwodimensionarray_2)(list[list[Any]], list[list[Any]], int, int, bool) | Imports a two-dimension array of data into a worksheet. |
| [importTwoDimensionArray](#importtwodimensionarray_3)(list[list[Any]], list[list[Any]], int, int, TxtLoadOptions) | Imports a two-dimension array of data into a worksheet. |
| [insertColumn](#insertcolumn)(int, bool) | Inserts a new column into the worksheet. |
| [insertColumn](#insertcolumn_1)(int) | Inserts a new column into the worksheet. |
| [insertColumns](#insertcolumns)(int, int) | Inserts some columns into the worksheet. |
| [insertColumns](#insertcolumns_1)(int, int, bool) | Inserts some columns into the worksheet. |
| [insertColumns](#insertcolumns_2)(int, int, InsertOptions) | Inserts some columns into the worksheet. |
| [insertCutCells](#insertcutcells)(Range, int, int, int) | Insert cut range. |
| [insertRange](#insertrange)(CellArea, int, int, bool) | Inserts a range of cells and shift cells according to the shift option. |
| [insertRange](#insertrange_1)(CellArea, int) | Inserts a range of cells and shift cells according to the shift option. |
| [insertRange](#insertrange_2)(CellArea, int, int) | Inserts a range of cells and shift cells according to the shift option. |
| [insertRow](#insertrow)(int) | Inserts a new row into the worksheet. |
| [insertRows](#insertrows)(int, int, bool) | Inserts multiple rows into the worksheet. |
| [insertRows](#insertrows_1)(int, int, InsertOptions) | Inserts multiple rows into the worksheet. |
| [insertRows](#insertrows_2)(int, int) | Inserts multiple rows into the worksheet. |
| [isBlankColumn](#isblankcolumn)(int) | Checks whether given column is blank(does not contain any data). |
| [isColumnHidden](#iscolumnhidden)(int) | Checks whether a column at given index is hidden. |
| [isDefaultColumnHidden](#isdefaultcolumnhidden)() |  |
| [isDefaultRowHeightMatched](#isdefaultrowheightmatched)() | Indicates that row height and default font height matches |
| [isDefaultRowHidden](#isdefaultrowhidden)() | Indicates whether the row is default hidden. |
| [isDeletingRangeEnabled](#isdeletingrangeenabled)(int, int, int, int) | Check whether the range could be deleted. |
| [isRowHidden](#isrowhidden)(int) | Checks whether a row at given index is hidden. |
| [iterator](#iterator)() | Gets the cells enumerator. |
| [linkToXmlMap](#linktoxmlmap)(str, int, int, str) | Link to a xml map. |
| [merge](#merge)(int, int, int, int) | Merges a specified range of cells into a single cell. |
| [merge](#merge_1)(int, int, int, int, bool) | Merges a specified range of cells into a single cell. |
| [merge](#merge_2)(int, int, int, int, bool, bool) | Merges a specified range of cells into a single cell. |
| [moveRange](#moverange)(CellArea, int, int) | Moves the range. |
| [removeDuplicates](#removeduplicates)() | Removes duplicate rows in the sheet. |
| [removeDuplicates](#removeduplicates_1)(int, int, int, int) | Removes duplicate values in the range. |
| [removeDuplicates](#removeduplicates_2)(int, int, int, int, bool, list[int]) | Removes duplicate data of the range. |
| [removeFormulas](#removeformulas)() | Removes all formula and replaces with the value of the formula. |
| [retrieveSubtotalSetting](#retrievesubtotalsetting)(CellArea) | Retrieves subtotals setting of the range. |
| [setColumnWidth](#setcolumnwidth)(int, float) | Sets the width of the specified column in normal view. |
| [setColumnWidthInch](#setcolumnwidthinch)(int, float) | Sets column width in unit of inches in normal view. |
| [setColumnWidthPixel](#setcolumnwidthpixel)(int, int) | Sets column width in unit of pixels in normal view. |
| [setDefaultColumnHidden](#setdefaultcolumnhidden)(bool) |  |
| [setDefaultRowHeightMatched](#setdefaultrowheightmatched)(bool) | Indicates that row height and default font height matches |
| [setDefaultRowHidden](#setdefaultrowhidden)(bool) | Indicates whether the row is default hidden. |
| [setMemorySetting](#setmemorysetting)(int) | Sets the memory usage option for this cells. See MemorySetting |
| [setMultiThreadReading](#setmultithreadreading)(bool) | Sets whether the cells data model should support Multi-Thread reading. Default value of this property is false. |
| [setPreserveString](#setpreservestring)(bool) | Sets a value indicating whether all worksheet values are preserved as strings. Default is false. |
| [setRowHeight](#setrowheight)(int, float) | Sets the height of the specified row. |
| [setRowHeightInch](#setrowheightinch)(int, float) | Sets row height in unit of inches. |
| [setRowHeightPixel](#setrowheightpixel)(int, int) | Sets row height in unit of pixels. |
| [setStandardHeight](#setstandardheight)(float) | Sets the default row height in this worksheet, in unit of points. |
| [setStandardHeightInch](#setstandardheightinch)(float) | Sets the default row height in this worksheet, in unit of inches. |
| [setStandardHeightPixels](#setstandardheightpixels)(int) | Sets the default row height in this worksheet, in unit of pixels. |
| [setStandardWidth](#setstandardwidth)(float) | Sets the default column width in the worksheet, in unit of characters. |
| [setStandardWidthInch](#setstandardwidthinch)(float) | Sets the default column width in the worksheet, in unit of inches. |
| [setStandardWidthPixels](#setstandardwidthpixels)(int) | Sets the default column width in the worksheet, in unit of pixels. |
| [setStyle](#setstyle)(Style) | Sets the default style of the worksheet. |
| [setViewColumnWidthPixel](#setviewcolumnwidthpixel)(int, int) | Sets the width of the column in different view. |
| [showGroupDetail](#showgroupdetail)(bool, int) | Expands the grouped rows/columns. |
| [subtotal](#subtotal)(CellArea, int, int, list[int]) | Creates subtotals for the range. |
| [subtotal](#subtotal_1)(CellArea, int, int, list[int], bool, bool, bool) | Creates subtotals for the range. |
| [textToColumns](#texttocolumns)(int, int, int, TxtLoadOptions) | Splits content in specified column into multiple columns.. |
| [unMerge](#unmerge)(int, int, int, int) | Unmerges a specified range of merged cells. |
| [ungroupColumns](#ungroupcolumns)(int, int) | Ungroups columns. |
| [ungroupRows](#ungrouprows)(int, int, bool) | Ungroups rows. |
| [ungroupRows](#ungrouprows_1)(int, int) | Ungroups rows. |
| [unhideColumn](#unhidecolumn)(int, float) | Unhides a column |
| [unhideColumns](#unhidecolumns)(int, int, float) | Unhide multiple columns. |
| [unhideRow](#unhiderow)(int, float) | Unhides a row. |
| [unhideRows](#unhiderows)(int, int, float) | Unhides the hidden rows. |

### addRange(Range) {#addrange}

Adds a range object reference to cells

```python
def addRange(self, rangeObject : Range) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| rangeObject | Range | The range object will be contained in the cells |

**Returns:** None

### applyColumnStyle(int, Style, StyleFlag) {#applycolumnstyle}

Applies formats for a whole column.

```python
def applyColumnStyle(self, column : int, style : Style, flag : StyleFlag) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| column | int | The column index. |
| style | Style | The style object which will be applied. |
| flag | StyleFlag | Flags which indicates applied formatting properties. |

**Returns:** None

### applyRowStyle(int, Style, StyleFlag) {#applyrowstyle}

Applies formats for a whole row.

```python
def applyRowStyle(self, row : int, style : Style, flag : StyleFlag) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | The row index. |
| style | Style | The style object which will be applied. |
| flag | StyleFlag | Flags which indicates applied formatting properties. |

**Returns:** None

### applyStyle(Style, StyleFlag) {#applystyle}

Applies formats for a whole worksheet.

```python
def applyStyle(self, style : Style, flag : StyleFlag) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| style | Style | The style object which will be applied. |
| flag | StyleFlag | Flags which indicates applied formatting properties. |

**Returns:** None

### checkCell(int, int) {#checkcell}

Gets the Cell element or null at the specified cell row index and column index.

```python
def checkCell(self, row : int, column : int) -> Cell
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | Row index |
| column | int | Column index |

**Returns:** Return Cell object if a Cell object exists. Return null if the cell does not exist.

### checkColumn(int) {#checkcolumn}

Gets the Column element or null at the specified column index.

```python
def checkColumn(self, columnIndex : int) -> Column
```

| Parameter | Type | Description |
| --- | --- | --- |
| columnIndex | int | The column index. |

**Returns:** The Column object.

### checkRow(int) {#checkrow}

Gets the Row element or null at the specified cell row index.

```python
def checkRow(self, row : int) -> Row
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | Row index |

**Returns:** Returns Row object If the row object does exist, otherwise returns null.

### clear() {#clear}

Clears all data of the worksheet.

```python
def clear(self) -> None
```

**Returns:** None

### clearContents(CellArea) {#clearcontents}

Clears contents of a range.

```python
def clearContents(self, range : CellArea) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| range | CellArea | Range to be cleared. |

**Returns:** None

### clearContents(int, int, int, int) {#clearcontents_1}

Clears contents of a range.

```python
def clearContents(self, startRow : int, startColumn : int, endRow : int, endColumn : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| startRow | int | Start row index. |
| startColumn | int | Start column index. |
| endRow | int | End row index. |
| endColumn | int | End column index. |

**Returns:** None

### clearFormats(CellArea) {#clearformats}

Clears formatting of a range.

```python
def clearFormats(self, range : CellArea) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| range | CellArea | Range to be cleared. |

**Returns:** None

### clearFormats(int, int, int, int) {#clearformats_1}

Clears formatting of a range.

```python
def clearFormats(self, startRow : int, startColumn : int, endRow : int, endColumn : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| startRow | int | Start row index. |
| startColumn | int | Start column index. |
| endRow | int | End row index. |
| endColumn | int | End column index. |

**Returns:** None

### clearMergedCells() {#clearmergedcells}

Clears all merged ranges.

```python
def clearMergedCells(self) -> None
```

**Returns:** None

### clearRange(CellArea) {#clearrange}

Clears contents and formatting of a range.

```python
def clearRange(self, range : CellArea) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| range | CellArea | Range to be cleared. |

**Returns:** None

### clearRange(int, int, int, int) {#clearrange_1}

Clears contents and formatting of a range.

```python
def clearRange(self, startRow : int, startColumn : int, endRow : int, endColumn : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| startRow | int | Start row index. |
| startColumn | int | Start column index. |
| endRow | int | End row index. |
| endColumn | int | End column index. |

**Returns:** None

### convertStringToNumericValue() {#convertstringtonumericvalue}

Converts all string data in the worksheet to numeric value if possible.

```python
def convertStringToNumericValue(self) -> None
```

**Returns:** None

### copyColumn(Cells, int, int) {#copycolumn}

Copies data and formats of a whole column.

```python
def copyColumn(self, sourceCells : Cells, sourceColumnIndex : int, destinationColumnIndex : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| sourceCells | Cells | Source Cells object contains data and formats to copy. |
| sourceColumnIndex | int | Source column index. |
| destinationColumnIndex | int | Destination column index. |

**Returns:** None

### copyColumns(Cells, int, int, int, PasteOptions) {#copycolumns}

Copies data and formats of a whole column.

```python
def copyColumns(self, sourceCells : Cells, sourceColumnIndex : int, destinationColumnIndex : int, columnNumber : int, pasteOptions : PasteOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| sourceCells | Cells | Source Cells object contains data and formats to copy. |
| sourceColumnIndex | int | Source column index. |
| destinationColumnIndex | int | Destination column index. |
| columnNumber | int | The copied column number. |
| pasteOptions | PasteOptions | the options of pasting. |

**Returns:** None

### copyColumns(Cells, int, int, int) {#copycolumns_1}

Copies data and formats of whole columns.

```python
def copyColumns(self, sourceCells : Cells, sourceColumnIndex : int, destinationColumnIndex : int, columnNumber : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| sourceCells | Cells | Source Cells object contains data and formats to copy. |
| sourceColumnIndex | int | Source column index. |
| destinationColumnIndex | int | Destination column index. |
| columnNumber | int | The copied column number. |

**Returns:** None

### copyColumns(Cells, int, int, int, int) {#copycolumns_2}

Copies data and formats of the whole columns.

```python
def copyColumns(self, sourceCells : Cells, sourceColumnIndex : int, sourceTotalColumns : int, destinationColumnIndex : int, destinationTotalColumns : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| sourceCells | Cells | Source Cells object contains data and formats to copy. |
| sourceColumnIndex | int | Source column index. |
| sourceTotalColumns | int | The number of the source columns. |
| destinationColumnIndex | int | Destination column index. |
| destinationTotalColumns | int | The number of the destination columns. |

**Returns:** None

### copyRow(Cells, int, int) {#copyrow}

Copies data and formats of a whole row.

```python
def copyRow(self, sourceCells : Cells, sourceRowIndex : int, destinationRowIndex : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| sourceCells | Cells | Source Cells object contains data and formats to copy. |
| sourceRowIndex | int | Source row index. |
| destinationRowIndex | int | Destination row index. |

**Returns:** None

### copyRows(Cells, int, int, int) {#copyrows}

Copies data and formats of some whole rows.

```python
def copyRows(self, sourceCells : Cells, sourceRowIndex : int, destinationRowIndex : int, rowNumber : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| sourceCells | Cells | Source Cells object contains data and formats to copy. |
| sourceRowIndex | int | Source row index. |
| destinationRowIndex | int | Destination row index. |
| rowNumber | int | The copied row number. |

**Returns:** None

### copyRows(Cells, int, int, int, CopyOptions) {#copyrows_1}

Copies data and formats of some whole rows.

```python
def copyRows(self, sourceCells : Cells, sourceRowIndex : int, destinationRowIndex : int, rowNumber : int, copyOptions : CopyOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| sourceCells | Cells | Source Cells object contains data and formats to copy. |
| sourceRowIndex | int | Source row index. |
| destinationRowIndex | int | Destination row index. |
| rowNumber | int | The copied row number. |
| copyOptions | CopyOptions | The copy options. |

**Returns:** None

### copyRows(Cells, int, int, int, CopyOptions, PasteOptions) {#copyrows_2}

Copies data and formats of some whole rows.

```python
def copyRows(self, sourceCells0 : Cells, sourceRowIndex : int, destinationRowIndex : int, rowNumber : int, copyOptions : CopyOptions, pasteOptions : PasteOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| sourceCells0 | Cells | Source Cells object contains data and formats to copy. |
| sourceRowIndex | int | Source row index. |
| destinationRowIndex | int | Destination row index. |
| rowNumber | int | The copied row number. |
| copyOptions | CopyOptions | The copy options. |
| pasteOptions | PasteOptions | the options of pasting. |

**Returns:** None

### createRange(str, str) {#createrange}

Creates a Range object from a range of cells.

```python
def createRange(self, upperLeftCell : str, lowerRightCell : str) -> Range
```

| Parameter | Type | Description |
| --- | --- | --- |
| upperLeftCell | str | Upper left cell name. |
| lowerRightCell | str | Lower right cell name. |

**Returns:** A Range object

### createRange(int, int, int, int) {#createrange_1}

Creates a Range object from a range of cells.

```python
def createRange(self, firstRow : int, firstColumn : int, totalRows : int, totalColumns : int) -> Range
```

| Parameter | Type | Description |
| --- | --- | --- |
| firstRow | int | First row of this range |
| firstColumn | int | First column of this range |
| totalRows | int | Number of rows |
| totalColumns | int | Number of columns |

**Returns:** A Range object

### createRange(str) {#createrange_2}

Creates a Range object from an address of the range.

```python
def createRange(self, address : str) -> Range
```

| Parameter | Type | Description |
| --- | --- | --- |
| address | str | The address of the range. |

**Returns:** A Range object

### createRange(int, int, bool) {#createrange_3}

Creates a Range object from rows of cells or columns of cells.

```python
def createRange(self, firstIndex : int, number : int, isVertical : bool) -> Range
```

| Parameter | Type | Description |
| --- | --- | --- |
| firstIndex | int | First row index or first column index, zero based. |
| number | int | Total number of rows or columns, one based. |
| isVertical | bool | True - Range created from columns of cells. False - Range created from rows of cells. |

**Returns:** A Range object.

### deleteBlankColumns() {#deleteblankcolumns}

Delete all blank columns which do not contain any data.

```python
def deleteBlankColumns(self) -> None
```

**Returns:** None

### deleteBlankColumns(DeleteOptions) {#deleteblankcolumns_1}

Delete all blank columns which do not contain any data.

```python
def deleteBlankColumns(self, options : DeleteOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| options | DeleteOptions | The options of deleting range. |

**Returns:** None

### deleteBlankRows() {#deleteblankrows}

Delete all blank rows which do not contain any data or other object.

```python
def deleteBlankRows(self) -> None
```

**Returns:** None

### deleteBlankRows(DeleteOptions) {#deleteblankrows_1}

Delete all blank rows which do not contain any data or some special objects such as visible comment, pivot table.

```python
def deleteBlankRows(self, options : DeleteOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| options | DeleteOptions | The options of deleting range. |

**Returns:** None

### deleteColumn(int, bool) {#deletecolumn}

Deletes a column.

```python
def deleteColumn(self, columnIndex : int, updateReference : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| columnIndex | int | Index of the column to be deleted. |
| updateReference | bool | Indicates whether update references in other worksheets. |

**Returns:** None

### deleteColumn(int) {#deletecolumn_1}

Deletes a column.

```python
def deleteColumn(self, columnIndex : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| columnIndex | int | Index of the column to be deleted. |

**Returns:** None

### deleteColumns(int, int, bool) {#deletecolumns}

Deletes several columns.

```python
def deleteColumns(self, columnIndex : int, totalColumns : int, updateReference : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| columnIndex | int | Index of the first column to be deleted. |
| totalColumns | int | Count of columns to be deleted. |
| updateReference | bool | Indicates whether update references in other worksheets. |

**Returns:** None

### deleteColumns(int, int, DeleteOptions) {#deletecolumns_1}

Deletes several columns.

```python
def deleteColumns(self, columnIndex : int, totalColumns : int, options : DeleteOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| columnIndex | int | Index of the first column to be deleted. |
| totalColumns | int | Count of columns to be deleted. |
| options | DeleteOptions | Options for the deleting operation |

**Returns:** None

### deleteRange(int, int, int, int, int) {#deleterange}

Deletes a range of cells and shift cells according to the shift option.

```python
def deleteRange(self, startRow : int, startColumn : int, endRow : int, endColumn : int, shiftType : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| startRow | int | Start row index. |
| startColumn | int | Start column index. |
| endRow | int | End row index. |
| endColumn | int | End column index. |
| shiftType | int | ShiftType. Shift cells option. |

**Returns:** None

### deleteRow(int) {#deleterow}

Deletes a row.

```python
def deleteRow(self, rowIndex : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| rowIndex | int | Index of the row to be deleted. |

**Returns:** None

### deleteRow(int, bool) {#deleterow_1}

Deletes a row.

```python
def deleteRow(self, rowIndex : int, updateReference : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| rowIndex | int | Index of the row to be deleted. |
| updateReference | bool | Indicates whether update references in other worksheets. |

**Returns:** None

### deleteRows(int, int) {#deleterows}

Deletes multiple rows.

```python
def deleteRows(self, rowIndex : int, totalRows : int) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| rowIndex | int | The first row index to be deleted. |
| totalRows | int | Count of rows to be deleted. |

**Returns:** bool

### deleteRows(int, int, bool) {#deleterows_1}

Deletes multiple rows in the worksheet.

```python
def deleteRows(self, rowIndex : int, totalRows : int, updateReference : bool) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| rowIndex | int | Index of the first row to be deleted. |
| totalRows | int | Count of rows to be deleted. |
| updateReference | bool | Indicates whether update references in other worksheets. |

**Returns:** bool

### deleteRows(int, int, DeleteOptions) {#deleterows_2}

Deletes multiple rows in the worksheet.

```python
def deleteRows(self, rowIndex : int, totalRows : int, options : DeleteOptions) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| rowIndex | int | Index of the first row to be deleted. |
| totalRows | int | Count of rows to be deleted. |
| options | DeleteOptions | Options for the deleting operation |

**Returns:** bool

### dispose() {#dispose}

Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources.

```python
def dispose(self) -> None
```

**Returns:** None

### endCellInColumn(int) {#endcellincolumn}

Gets the last cell in this column.

```python
def endCellInColumn(self, columnIndex : int) -> Cell
```

| Parameter | Type | Description |
| --- | --- | --- |
| columnIndex | int | Column index. |

**Returns:** Cell object.

### endCellInColumn(int, int, int, int) {#endcellincolumn_1}

Gets the last cell with maximum column index in this range.

```python
def endCellInColumn(self, startRow : int, endRow : int, startColumn : int, endColumn : int) -> Cell
```

| Parameter | Type | Description |
| --- | --- | --- |
| startRow | int | Start row index. |
| endRow | int | End row index. |
| startColumn | int | Start column index. |
| endColumn | int | End column index. |

**Returns:** Cell object.

### endCellInRow(int) {#endcellinrow}

Gets the last cell in this row.

```python
def endCellInRow(self, rowIndex : int) -> Cell
```

| Parameter | Type | Description |
| --- | --- | --- |
| rowIndex | int | Row index. |

**Returns:** Cell object.

### endCellInRow(int, int, int, int) {#endcellinrow_1}

Gets the last cell with maximum row index in this range.

```python
def endCellInRow(self, startRow : int, endRow : int, startColumn : int, endColumn : int) -> Cell
```

| Parameter | Type | Description |
| --- | --- | --- |
| startRow | int | Start row index. |
| endRow | int | End row index. |
| startColumn | int | Start column index. |
| endColumn | int | End column index. |

**Returns:** Cell object.

### exportArray(int, int, int, int) {#exportarray}

Exports data in the Cells collection to a two-dimension array object.

```python
def exportArray(self, firstRow : int, firstColumn : int, totalRows : int, totalColumns : int) -> list[list[Any]]
```

| Parameter | Type | Description |
| --- | --- | --- |
| firstRow | int | The row number of the first cell to export out. |
| firstColumn | int | The column number of the first cell to export out. |
| totalRows | int | Number of rows to be exported |
| totalColumns | int | Number of columns to be exported |

**Returns:** Exported cell value array object.

### exportTypeArray(int, int, int, int) {#exporttypearray}

Exports cell value type in the Cells collection to a two-dimension array object.

```python
def exportTypeArray(self, firstRow : int, firstColumn : int, totalRows : int, totalColumns : int) -> list[list[int]]
```

| Parameter | Type | Description |
| --- | --- | --- |
| firstRow | int | The row number of the first cell to export out. |
| firstColumn | int | The column number of the first cell to export out. |
| totalRows | int | Number of rows to be exported. |
| totalColumns | int | Number of columns to be exported. |

**Returns:** CellValueType. Exported array object representing cell value types.

### find(Any, Cell) {#find}

Finds the cell containing with the input object.

```python
def find(self, what : Any, previousCell : Cell) -> Cell
```

| Parameter | Type | Description |
| --- | --- | --- |
| what | Any | The object to search for. |
| previousCell | Cell | Previous cell with the same object. |

**Returns:** Cell object.

### find(Any, Cell, FindOptions) {#find_1}

Finds the cell containing with the input object.

```python
def find(self, what : Any, previousCell : Cell, findOptions : FindOptions) -> Cell
```

| Parameter | Type | Description |
| --- | --- | --- |
| what | Any | The object to search for. |
| previousCell | Cell | Previous cell with the same object. |
| findOptions | FindOptions | Find options |

**Returns:** Cell object.

### get(int, int) {#get}

Gets the Cell element at the specified cell row index and column index.

```python
def get(self, row : int, column : int) -> Cell
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | Row index. |
| column | int | Column index. |

**Returns:** The Cell object.

### get(str) {#get_1}

Gets the Cell element at the specified cell name.

```python
def get(self, cellName : str) -> Cell
```

| Parameter | Type | Description |
| --- | --- | --- |
| cellName | str | Cell name,including its column letter and row number, for example A5. |

**Returns:** A Cell object

### getCellDisplayStyle(int, int) {#getcelldisplaystyle}

Get the display style of given cell.

```python
def getCellDisplayStyle(self, row : int, column : int) -> Style
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | row index of given cell |
| column | int | column of given cell |

**Returns:** the display style of given cell.

### getCellDisplayStyle(int, int, int) {#getcelldisplaystyle_1}

Get the display style of given cell.

```python
def getCellDisplayStyle(self, row : int, column : int, adjacentBorders : int) -> Style
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | row index of given cell |
| column | int | column of given cell |
| adjacentBorders | int | BorderType. |

**Returns:** the display style of given cell.

### getCellStyle(int, int) {#getcellstyle}

Get the style of given cell.

```python
def getCellStyle(self, row : int, column : int) -> Style
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | row index |
| column | int | column |

**Returns:** the style of given cell.

### getCellsWithPlaceInCellPicture() {#getcellswithplaceincellpicture}

Gets all cells that contain embedded picture.

```python
def getCellsWithPlaceInCellPicture(self) -> Iterator
```

**Returns:** [Iterator](https://docs.oracle.com/javase/8/docs/api/java/util/Iterator.html)

### getColumnOriginalWidthPoint(int) {#getcolumnoriginalwidthpoint}

:deprecated: Use Cells.GetColumnWidth(int ,bool , CellsUnitType ) method, instead.

```python
def getColumnOriginalWidthPoint(self, column : int) -> float
```

| Parameter | Type | Description |
| --- | --- | --- |
| column | int |  |

**Returns:** float

### getColumnWidth(int, bool, int) {#getcolumnwidth}

Gets the column width.

```python
def getColumnWidth(self, column : int, isOriginal : bool, unitType : int) -> float
```

| Parameter | Type | Description |
| --- | --- | --- |
| column | int | The column index. |
| isOriginal | bool | Indicates whether getting original width. |
| unitType | int | CellsUnitType. |

**Returns:** float

### getColumnWidth(int) {#getcolumnwidth_1}

Gets the width(in unit of characters) of the specified column in normal view

```python
def getColumnWidth(self, column : int) -> float
```

| Parameter | Type | Description |
| --- | --- | --- |
| column | int | Column index |

**Returns:** Width of column. For spreadsheet, column width is measured as the number of characters of the maximum digit width of the numbers 0~9 as rendered in the normal style's font.

### getColumnWidthInch(int) {#getcolumnwidthinch}

:deprecated: Use Cells.GetColumnWidth(int ,bool , CellsUnitType ) method, instead.

```python
def getColumnWidthInch(self, column : int) -> float
```

| Parameter | Type | Description |
| --- | --- | --- |
| column | int |  |

**Returns:** float

### getColumnWidthPixel(int) {#getcolumnwidthpixel}

Gets the width of the specified column in normal view, in units of pixel.

```python
def getColumnWidthPixel(self, column : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| column | int | Column index |

**Returns:** Width of column in normal view.

### getColumnWidthPixel(int, bool) {#getcolumnwidthpixel_1}

:deprecated: Use Cells.GetColumnWidth(int ,bool , CellsUnitType ) method, instead.

```python
def getColumnWidthPixel(self, column : int, original : bool) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| column | int |  |
| original | bool |  |

**Returns:** int

### getColumns() {#getcolumns}

Gets the collection of Column objects that represents the individual columns in this worksheet.

```python
def getColumns(self) -> ColumnCollection
```

**Returns:** [ColumnCollection](../../../asposecells.api/columncollection/)

### getCount() {#getcount}

Gets the total count of instantiated Cell objects.

```python
def getCount(self) -> int
```

**Returns:** int

### getCountLarge() {#getcountlarge}

Gets the total count of instantiated Cell objects.

```python
def getCountLarge(self) -> int
```

**Returns:** int

### getDependents(bool, int, int) {#getdependents}

Get all cells which refer to the specific cell.

```python
def getDependents(self, isAll : bool, row : int, column : int) -> list[Cell]
```

| Parameter | Type | Description |
| --- | --- | --- |
| isAll | bool | Indicates whether check other worksheets |
| row | int | The row index. |
| column | int | The column index. |

**Returns:** list[Cell]

### getDependentsInCalculation(int, int, bool) {#getdependentsincalculation}

Gets all cells whose calculated result depends on specific cell.

```python
def getDependentsInCalculation(self, row : int, column : int, recursive : bool) -> Iterator
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | Row index of the specific cell |
| column | int | Column index of the specific cell. |
| recursive | bool | Whether returns those dependents which do not reference to the specific cell directly |

**Returns:** Enumerator to enumerate all dependents(Cell objects)

### getFirstCell() {#getfirstcell}

Gets the first cell in this worksheet.

```python
def getFirstCell(self) -> Cell
```

**Returns:** [Cell](../../../asposecells.api/cell/)

### getFirstDataRow(int) {#getfirstdatarow}

Gets the first row index of cell which contains data in the specified column.

```python
def getFirstDataRow(self, column : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| column | int | Column index. |

**Returns:** first row index.

### getGroupedColumnOutlineLevel(int) {#getgroupedcolumnoutlinelevel}

Gets the outline level (zero-based) of the column.

```python
def getGroupedColumnOutlineLevel(self, columnIndex : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| columnIndex | int | The column index |

**Returns:** The outline level of the column

### getGroupedRowOutlineLevel(int) {#getgroupedrowoutlinelevel}

Gets the outline level (zero-based) of the row.

```python
def getGroupedRowOutlineLevel(self, rowIndex : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| rowIndex | int | The row index. |

**Returns:** The outline level (zero-based) of the row.

### getLastCell() {#getlastcell}

Gets the last cell in this worksheet.

```python
def getLastCell(self) -> Cell
```

**Returns:** [Cell](../../../asposecells.api/cell/)

### getLastDataRow(int) {#getlastdatarow}

Gets the last row index of cell which contains data in the specified column.

```python
def getLastDataRow(self, column : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| column | int | Column index. |

**Returns:** last row index.

### getMaxColumn() {#getmaxcolumn}

Maximum column index of those cells that have been instantiated in the collection(does not include the column where style is defined for the whole column but no cell has been instantiated in it).

```python
def getMaxColumn(self) -> int
```

**Returns:** int

### getMaxDataColumn() {#getmaxdatacolumn}

Maximum column index of cell which contains data.

```python
def getMaxDataColumn(self) -> int
```

**Returns:** int

### getMaxDataRow() {#getmaxdatarow}

Maximum row index of cell which contains data.

```python
def getMaxDataRow(self) -> int
```

**Returns:** int

### getMaxDisplayRange() {#getmaxdisplayrange}

Gets the max range which includes data, merged cells and shapes.

```python
def getMaxDisplayRange(self) -> Range
```

**Returns:** [Range](../../../asposecells.api/range/)

### getMaxGroupedColumnOutlineLevel() {#getmaxgroupedcolumnoutlinelevel}

Gets the max grouped column outline level (zero-based).

```python
def getMaxGroupedColumnOutlineLevel(self) -> int
```

**Returns:** int

### getMaxGroupedRowOutlineLevel() {#getmaxgroupedrowoutlinelevel}

Gets the max grouped row outline level (zero-based).

```python
def getMaxGroupedRowOutlineLevel(self) -> int
```

**Returns:** int

### getMaxRow() {#getmaxrow}

Maximum row index of cell which contains data or style.

```python
def getMaxRow(self) -> int
```

**Returns:** int

### getMemorySetting() {#getmemorysetting}

Gets the memory usage option for this cells. See MemorySetting

```python
def getMemorySetting(self) -> int
```

**Returns:** int

### getMergedAreas() {#getmergedareas}

Gets all merged cells.

```python
def getMergedAreas(self) -> list[CellArea]
```

**Returns:** list[CellArea]

### getMergedCells() {#getmergedcells}

:deprecated: Use Cells.GetMergedAreas() instead.

```python
def getMergedCells(self) -> list[Any]
```

**Returns:** list[Any]

### getMinColumn() {#getmincolumn}

Minimum column index of those cells that have been instantiated in the collection(does not include the column where style is defined for the whole column but no cell has been instantiated in it).

```python
def getMinColumn(self) -> int
```

**Returns:** int

### getMinDataColumn() {#getmindatacolumn}

Minimum column index of cell which contains data.

```python
def getMinDataColumn(self) -> int
```

**Returns:** int

### getMinDataRow() {#getmindatarow}

Minimum row index of cell which contains data.

```python
def getMinDataRow(self) -> int
```

**Returns:** int

### getMinRow() {#getminrow}

Minimum row index of cell which contains data or style.

```python
def getMinRow(self) -> int
```

**Returns:** int

### getMultiThreadReading() {#getmultithreadreading}

Gets whether the cells data model should support Multi-Thread reading. Default value of this property is false.

```python
def getMultiThreadReading(self) -> bool
```

**Returns:** bool

### getOdsCellFields() {#getodscellfields}

Gets the list of fields of ods.

```python
def getOdsCellFields(self) -> OdsCellFieldCollection
```

**Returns:** [OdsCellFieldCollection](../../../asposecells.api/odscellfieldcollection/)

### getPreserveString() {#getpreservestring}

Gets a value indicating whether all worksheet values are preserved as strings. Default is false.

```python
def getPreserveString(self) -> bool
```

**Returns:** bool

### getRanges() {#getranges}

Gets the collection of Range objects created at run time.

```python
def getRanges(self) -> RangeCollection
```

**Returns:** [RangeCollection](../../../asposecells.api/rangecollection/)

### getRowEnumerator() {#getrowenumerator}

:deprecated: Use RowCollection.GetEnumerator() method, instead.

```python
def getRowEnumerator(self) -> Iterator
```

**Returns:** [Iterator](https://docs.oracle.com/javase/8/docs/api/java/util/Iterator.html)

### getRowHeight(int, bool, int) {#getrowheight}

Gets row's height.

```python
def getRowHeight(self, row : int, isOriginal : bool, unitType : int) -> float
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | The row index. |
| isOriginal | bool | Whether returns the original row height or 0 for hidden row. |
| unitType | int | CellsUnitType. Unit type of the returned height value |

**Returns:** Row's height

### getRowHeight(int) {#getrowheight_1}

Gets the height of a specified row, in unit of points.

```python
def getRowHeight(self, row : int) -> float
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | Row index |

**Returns:** Height of row

### getRowHeightInch(int) {#getrowheightinch}

Gets the height of a specified row in unit of inches.

```python
def getRowHeightInch(self, row : int) -> float
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | Row index |

**Returns:** Height of row

### getRowHeightPixel(int) {#getrowheightpixel}

Gets the height of a specified row in unit of pixel.

```python
def getRowHeightPixel(self, row : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | Row index |

**Returns:** Height of row

### getRowOriginalHeightPoint(int) {#getroworiginalheightpoint}

:deprecated: Use Cells.GetRowHeight(int,bool,CellsUnitType) method, instead.

```python
def getRowOriginalHeightPoint(self, row : int) -> float
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int |  |

**Returns:** float

### getRows() {#getrows}

Gets the collection of Row objects that represents the individual rows in this worksheet.

```python
def getRows(self) -> RowCollection
```

**Returns:** [RowCollection](../../../asposecells.api/rowcollection/)

### getStandardHeight() {#getstandardheight}

Gets the default row height in this worksheet, in unit of points.

```python
def getStandardHeight(self) -> float
```

**Returns:** float

### getStandardHeightInch() {#getstandardheightinch}

Gets the default row height in this worksheet, in unit of inches.

```python
def getStandardHeightInch(self) -> float
```

**Returns:** float

### getStandardHeightPixels() {#getstandardheightpixels}

Gets the default row height in this worksheet, in unit of pixels.

```python
def getStandardHeightPixels(self) -> int
```

**Returns:** int

### getStandardWidth() {#getstandardwidth}

Gets the default column width in the worksheet, in unit of characters.

```python
def getStandardWidth(self) -> float
```

**Returns:** float

### getStandardWidthInch() {#getstandardwidthinch}

Gets the default column width in the worksheet, in unit of inches.

```python
def getStandardWidthInch(self) -> float
```

**Returns:** float

### getStandardWidthPixels() {#getstandardwidthpixels}

Gets the default column width in the worksheet, in unit of pixels.

```python
def getStandardWidthPixels(self) -> int
```

**Returns:** int

### getStyle() {#getstyle}

Gets the default style of the worksheet.

```python
def getStyle(self) -> Style
```

**Returns:** [Style](../../../asposecells.api/style/)

### getViewColumnWidthPixel(int) {#getviewcolumnwidthpixel}

Get the width in different view type.

```python
def getViewColumnWidthPixel(self, column : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| column | int | The column index. |

**Returns:** the column width in unit of pixels

### getViewRowHeight(int) {#getviewrowheight}

Gets the height of a specified row.

```python
def getViewRowHeight(self, row : int) -> float
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | Row index. |

**Returns:** Height of row.

### getViewRowHeightInch(int) {#getviewrowheightinch}

Gets the height of a specified row in unit of inches.

```python
def getViewRowHeightInch(self, row : int) -> float
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | Row index |

**Returns:** Height of row

### groupColumns(int, int) {#groupcolumns}

Groups columns.

```python
def groupColumns(self, firstIndex : int, lastIndex : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| firstIndex | int | The first column index to be grouped. |
| lastIndex | int | The last column index to be grouped. |

**Returns:** None

### groupColumns(int, int, bool) {#groupcolumns_1}

Groups columns.

```python
def groupColumns(self, firstIndex : int, lastIndex : int, isHidden : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| firstIndex | int | The first column index to be grouped. |
| lastIndex | int | The last column index to be grouped. |
| isHidden | bool | Specifies if the grouped columns are hidden. |

**Returns:** None

### groupRows(int, int, bool) {#grouprows}

Groups rows.

```python
def groupRows(self, firstIndex : int, lastIndex : int, isHidden : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| firstIndex | int | The first row index to be grouped. |
| lastIndex | int | The last row index to be grouped. |
| isHidden | bool | Specifies if the grouped rows are hidden. |

**Returns:** None

### groupRows(int, int) {#grouprows_1}

Groups rows.

```python
def groupRows(self, firstIndex : int, lastIndex : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| firstIndex | int | The first row index to be grouped. |
| lastIndex | int | The last row index to be grouped. |

**Returns:** None

### hideColumn(int) {#hidecolumn}

Hides a column.

```python
def hideColumn(self, column : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| column | int | Column index. |

**Returns:** None

### hideColumns(int, int) {#hidecolumns}

Hide multiple columns.

```python
def hideColumns(self, column : int, totalColumns : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| column | int | Column index. |
| totalColumns | int | Column number. |

**Returns:** None

### hideGroupDetail(bool, int) {#hidegroupdetail}

Collapses the grouped rows/columns.

```python
def hideGroupDetail(self, isVertical : bool, index : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| isVertical | bool | True, collapse the grouped rows. |
| index | int | The row/column index |

**Returns:** None

### hideRow(int) {#hiderow}

Hides a row.

```python
def hideRow(self, row : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | Row index. |

**Returns:** None

### hideRows(int, int) {#hiderows}

Hides multiple rows.

```python
def hideRows(self, row : int, totalRows : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | The row index. |
| totalRows | int | The row number. |

**Returns:** None

### importArray(list[list[str]], int, int) {#importarray}

Imports a two-dimension array of string into a worksheet.

```python
def importArray(self, stringArray : list[list[str]], firstRow : int, firstColumn : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| stringArray | list[list[str]] | Two-dimension string array. |
| firstRow | int | The row number of the first cell to import in. |
| firstColumn | int | The column number of the first cell to import in. |

**Returns:** None

### importArray(list[str], int, int, bool) {#importarray_1}

Imports an array of string into a worksheet.

```python
def importArray(self, stringArray : list[str], firstRow : int, firstColumn : int, isVertical : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| stringArray | list[str] | String array. |
| firstRow | int | The row number of the first cell to import in. |
| firstColumn | int | The column number of the first cell to import in. |
| isVertical | bool | Specifies to import data vertically or horizontally. |

**Returns:** None

### importArray(list[list[int]], int, int) {#importarray_2}

Imports a two-dimension array of integer into a worksheet.

```python
def importArray(self, intArray : list[list[int]], firstRow : int, firstColumn : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| intArray | list[list[int]] | Two-dimension integer array. |
| firstRow | int | The row number of the first cell to import in. |
| firstColumn | int | The column number of the first cell to import in. |

**Returns:** None

### importArray(list[int], int, int, bool) {#importarray_3}

Imports an array of integer into a worksheet.

```python
def importArray(self, intArray : list[int], firstRow : int, firstColumn : int, isVertical : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| intArray | list[int] | Integer array. |
| firstRow | int | The row number of the first cell to import in. |
| firstColumn | int | The column number of the first cell to import in. |
| isVertical | bool | Specifies to import data vertically or horizontally. |

**Returns:** None

### importArray(list[list[float]], int, int) {#importarray_4}

Imports a two-dimension array of double into a worksheet.

```python
def importArray(self, doubleArray : list[list[float]], firstRow : int, firstColumn : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| doubleArray | list[list[float]] | Two-dimension double array. |
| firstRow | int | The row number of the first cell to import in. |
| firstColumn | int | The column number of the first cell to import in. |

**Returns:** None

### importArray(list[float], int, int, bool) {#importarray_5}

Imports an array of double into a worksheet.

```python
def importArray(self, doubleArray : list[float], firstRow : int, firstColumn : int, isVertical : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| doubleArray | list[float] | Double array. |
| firstRow | int | The row number of the first cell to import in. |
| firstColumn | int | The column number of the first cell to import in. |
| isVertical | bool | Specifies to import data vertically or horizontally. |

**Returns:** None

### importArrayList(list[Any], int, int, bool) {#importarraylist}

Imports an arraylist of data into a worksheet.

```python
def importArrayList(self, arrayList : list[Any], firstRow : int, firstColumn : int, isVertical : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| arrayList | list[Any] | Data arraylist. |
| firstRow | int | The row number of the first cell to import in. |
| firstColumn | int | The column number of the first cell to import in. |
| isVertical | bool | Specifies to import data vertically or horizontally. |

**Returns:** None

### importCSV(str, str, bool, int, int) {#importcsv}

Import a CSV file to the cells.

```python
def importCSV(self, fileName : str, splitter : str, convertNumericData : bool, firstRow : int, firstColumn : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| fileName | str | The CSV file name. |
| splitter | str | The splitter |
| convertNumericData | bool | Whether the string in text file is converted to numeric data. |
| firstRow | int | The row number of the first cell to import in. |
| firstColumn | int | The column number of the first cell to import in. |

**Returns:** None

### importCSV(InputStream, str, bool, int, int) {#importcsv_1}

Import a CSV file to the cells.

```python
def importCSV(self, stream : InputStream, splitter : str, convertNumericData : bool, firstRow : int, firstColumn : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | InputStream | The CSV file stream. |
| splitter | str | The splitter |
| convertNumericData | bool | Whether the string in text file is converted to numeric data. |
| firstRow | int | The row number of the first cell to import in. |
| firstColumn | int | The column number of the first cell to import in. |

**Returns:** None

### importCSV(str, TxtLoadOptions, int, int) {#importcsv_2}

Import a CSV file to the cells.

```python
def importCSV(self, fileName : str, options : TxtLoadOptions, firstRow : int, firstColumn : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| fileName | str | The CSV file name. |
| options | TxtLoadOptions | The load options for reading text file |
| firstRow | int | The row number of the first cell to import in. |
| firstColumn | int | The column number of the first cell to import in. |

**Returns:** None

### importCSV(InputStream, TxtLoadOptions, int, int) {#importcsv_3}

Import a CSV file to the cells.

```python
def importCSV(self, stream : InputStream, options : TxtLoadOptions, firstRow : int, firstColumn : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | InputStream | The CSV file stream. |
| options | TxtLoadOptions | The load options for reading text file |
| firstRow | int | The row number of the first cell to import in. |
| firstColumn | int | The column number of the first cell to import in. |

**Returns:** None

### importCustomObjects(Collection, list[str], bool, int, int, int, bool, str, bool) {#importcustomobjects}

Imports custom objects.

```python
def importCustomObjects(self, list : Collection, propertyNames : list[str], isPropertyNameShown : bool, firstRow : int, firstColumn : int, rowNumber : int, insertRows : bool, dateFormatString : str, convertStringToNumber : bool) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| list | Collection | The custom object |
| propertyNames | list[str] | The property names.If it is null,we will import all properties of the object. |
| isPropertyNameShown | bool |  |
| firstRow | int | The row number of the first cell to import in. |
| firstColumn | int | The column number of the first cell to import in. |
| rowNumber | int | Number of rows to be imported. |
| insertRows | bool | Indicates whether extra rows are added to fit data. |
| dateFormatString | str | Date format string for cells. |
| convertStringToNumber | bool | Indicates if this method will try to convert string to number. |

**Returns:** Total number of rows imported.

### importCustomObjects(Collection, int, int, ImportTableOptions) {#importcustomobjects_1}

Imports custom objects.

```python
def importCustomObjects(self, list : Collection, firstRow : int, firstColumn : int, options : ImportTableOptions) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| list | Collection | The custom object |
| firstRow | int | The row number of the first cell to import in. |
| firstColumn | int | The column number of the first cell to import in. |
| options | ImportTableOptions | The import options. |

**Returns:** Total number of rows imported.

### importData(ICellsDataTable, int, int, ImportTableOptions) {#importdata}

Import data from custom data table.

```python
def importData(self, table : ICellsDataTable, firstRow : int, firstColumn : int, options : ImportTableOptions) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| table | ICellsDataTable | The custom data table. |
| firstRow | int | First row index. |
| firstColumn | int | First column index. |
| options | ImportTableOptions | The import options |

**Returns:** int

### importFormulaArray(list[str], int, int, bool) {#importformulaarray}

Imports an array of formula into a worksheet.

```python
def importFormulaArray(self, stringArray : list[str], firstRow : int, firstColumn : int, isVertical : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| stringArray | list[str] | Formula array. |
| firstRow | int | The row number of the first cell to import in. |
| firstColumn | int | The column number of the first cell to import in. |
| isVertical | bool | Specifies to import data vertically or horizontally. |

**Returns:** None

### importObjectArray(list[Any], int, int, bool) {#importobjectarray}

Imports an array of data into a worksheet.

```python
def importObjectArray(self, objArray : list[Any], firstRow : int, firstColumn : int, isVertical : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| objArray | list[Any] | Data array. |
| firstRow | int | The row number of the first cell to import in. |
| firstColumn | int | The column number of the first cell to import in. |
| isVertical | bool | Specifies to import data vertically or horizontally. |

**Returns:** None

### importObjectArray(list[Any], int, int, bool, int) {#importobjectarray_1}

Imports an array of data into a worksheet.

```python
def importObjectArray(self, objArray : list[Any], firstRow : int, firstColumn : int, isVertical : bool, skip : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| objArray | list[Any] | Data array. |
| firstRow | int | The row number of the first cell to import in. |
| firstColumn | int | The column number of the first cell to import in. |
| isVertical | bool | Specifies to import data vertically or horizontally. |
| skip | int | Skipped number of rows or columns. |

**Returns:** None

### importResultSet(ResultSet, str, ImportTableOptions) {#importresultset}

Imports data in a ResultSet object to the worksheet.

```python
def importResultSet(self, rs : ResultSet, startCell : str, options : ImportTableOptions) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| rs | ResultSet | the ResultSet object to import from. |
| startCell | str | name of start cell to insert the resultset, such as "A1". |
| options | ImportTableOptions | The import options |

**Returns:** how many rows actually imported.

### importResultSet(ResultSet, int, int, ImportTableOptions) {#importresultset_1}

Imports data in a ResultSet object to the worksheet.

```python
def importResultSet(self, rs : ResultSet, rowIndex : int, columnIndex : int, options : ImportTableOptions) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| rs | ResultSet | the ResultSet object to import from. |
| rowIndex | int | start row index in the worksheet. |
| columnIndex | int | start column index in the worksheet. |
| options | ImportTableOptions | The import options |

**Returns:** how many rows actually imported.

### importResultSet(ResultSet, int, int, int, int, bool) {#importresultset_2}

Imports data in a ResultSet object to the worksheet.

```python
def importResultSet(self, rs : ResultSet, rowIndex : int, columnIndex : int, rowNum : int, columnNum : int, isFieldNameShown : bool) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| rs | ResultSet | the ResultSet object to import from. |
| rowIndex | int | start row index in the worksheet. |
| columnIndex | int | start column index in the worksheet. |
| rowNum | int | number of rows to import. -1 to import all records in given resultset. |
| columnNum | int | number of columns to import. -1 to import all columns in given resultset. |
| isFieldNameShown | bool | Indicates whether the field name of the resultset will be imported to the first row. |

**Returns:** how many rows actually imported.

### importResultSet(ResultSet, str, int, int, bool) {#importresultset_3}

Imports data in a ResultSet object to the worksheet.

```python
def importResultSet(self, rs : ResultSet, startCell : str, rowNum : int, columnNum : int, isFieldNameShown : bool) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| rs | ResultSet | the ResultSet object to import from. |
| startCell | str | name of start cell to insert the resultset, such as "A1". |
| rowNum | int | number of rows to import. -1 to import all records in given resultset. |
| columnNum | int | number of columns to import. -1 to import all columns in given resultset. |
| isFieldNameShown | bool | Indicates whether the field name of the resultset will be imported to the first row. |

**Returns:** how many rows actually imported.

### importResultSet(ResultSet, int, int, bool) {#importresultset_4}

Imports data in a ResultSet object to the worksheet.

```python
def importResultSet(self, rs : ResultSet, rowIndex : int, columnIndex : int, isFieldNameShown : bool) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| rs | ResultSet | the ResultSet object to import from. |
| rowIndex | int | start row index in the worksheet. |
| columnIndex | int | start column index in the worksheet. |
| isFieldNameShown | bool | Indicates whether the field name of the resultset will be imported to the first row. |

**Returns:** how many rows actually imported.

### importResultSet(ResultSet, str, bool) {#importresultset_5}

Imports data in a ResultSet object to the worksheet.

```python
def importResultSet(self, rs : ResultSet, startCell : str, isFieldNameShown : bool) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| rs | ResultSet | the ResultSet object to import from. |
| startCell | str | name of start cell to insert the resultset, such as "A1". |
| isFieldNameShown | bool | Indicates whether the field name of the resultset will be imported to the first row. |

**Returns:** how many rows actually imported.

### importResultSet(ResultSet, int, int, int, int, bool, str, bool) {#importresultset_6}

Imports data in a ResultSet object to the worksheet.

```python
def importResultSet(self, rs : ResultSet, rowIndex : int, columnIndex : int, rowNum : int, columnNum : int, isFieldNameShown : bool, customDateFormatString : str, convertStringToNumber : bool) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| rs | ResultSet | the ResultSet object to import from. |
| rowIndex | int | start row index in the worksheet. |
| columnIndex | int | start column index in the worksheet. |
| rowNum | int | number of rows to import. -1 to import all records in given resultset. |
| columnNum | int | number of columns to import. -1 to import all columns in given resultset. |
| isFieldNameShown | bool | Indicates whether the field name of the resultset will be imported to the first row. |
| customDateFormatString | str | Date format string for cells which contain date value. |
| convertStringToNumber | bool | Indicates if this method will try to convert string to number. |

**Returns:** how many rows actually imported.

### importResultSet(ResultSet, int, int, bool, str, bool) {#importresultset_7}

Imports data in a ResultSet object to the worksheet.

```python
def importResultSet(self, rs : ResultSet, rowIndex : int, columnIndex : int, isFieldNameShown : bool, customDateFormatString : str, convertStringToNumber : bool) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| rs | ResultSet | the ResultSet object to import from. |
| rowIndex | int | start row index in the worksheet. |
| columnIndex | int | start column index in the worksheet. |
| isFieldNameShown | bool | Indicates whether the field name of the resultset will be imported to the first row. |
| customDateFormatString | str | Date format string for cells which contain date value. |
| convertStringToNumber | bool | Indicates if this method will try to convert string to number. |

**Returns:** how many rows actually imported.

### importTwoDimensionArray(list[list[Any]], int, int) {#importtwodimensionarray}

Imports a two-dimension array of data into a worksheet.

```python
def importTwoDimensionArray(self, objArray : list[list[Any]], firstRow : int, firstColumn : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| objArray | list[list[Any]] | Two-dimension data array. |
| firstRow | int | The row number of the first cell to import in. |
| firstColumn | int | The column number of the first cell to import in. |

**Returns:** None

### importTwoDimensionArray(list[list[Any]], int, int, bool) {#importtwodimensionarray_1}

Imports a two-dimension array of data into a worksheet.

```python
def importTwoDimensionArray(self, objArray : list[list[Any]], firstRow : int, firstColumn : int, convertStringToNumber : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| objArray | list[list[Any]] | Two-dimension data array. |
| firstRow | int | The row number of the first cell to import in. |
| firstColumn | int | The column number of the first cell to import in. |
| convertStringToNumber | bool | Indicates if this method will try to convert string to number. |

**Returns:** None

### importTwoDimensionArray(list[list[Any]], list[list[Any]], int, int, bool) {#importtwodimensionarray_2}

Imports a two-dimension array of data into a worksheet.

```python
def importTwoDimensionArray(self, objArray : list[list[Any]], styles : list[list[Any]], firstRow : int, firstColumn : int, convertStringToNumber : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| objArray | list[list[Any]] | Two-dimension data array. |
| styles | list[list[Any]] | Two-dimension data style. |
| firstRow | int | The row number of the first cell to import in. |
| firstColumn | int | The column number of the first cell to import in. |
| convertStringToNumber | bool | Indicates if this method will try to convert string to number. |

**Returns:** None

### importTwoDimensionArray(list[list[Any]], list[list[Any]], int, int, TxtLoadOptions) {#importtwodimensionarray_3}

Imports a two-dimension array of data into a worksheet.

```python
def importTwoDimensionArray(self, objArray : list[list[Any]], styles : list[list[Any]], firstRow : int, firstColumn : int, opts : TxtLoadOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| objArray | list[list[Any]] | Two-dimension data array. |
| styles | list[list[Any]] | Two-dimension data style. |
| firstRow | int | The row number of the first cell to import in. |
| firstColumn | int | The column number of the first cell to import in. |
| opts | TxtLoadOptions | Options for converting string values |

**Returns:** None

### insertColumn(int, bool) {#insertcolumn}

Inserts a new column into the worksheet.

```python
def insertColumn(self, columnIndex : int, updateReference : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| columnIndex | int | Column index. |
| updateReference | bool | Indicates if references in other worksheets will be updated. |

**Returns:** None

### insertColumn(int) {#insertcolumn_1}

Inserts a new column into the worksheet.

```python
def insertColumn(self, columnIndex : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| columnIndex | int | Column index. |

**Returns:** None

### insertColumns(int, int) {#insertcolumns}

Inserts some columns into the worksheet.

```python
def insertColumns(self, columnIndex : int, totalColumns : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| columnIndex | int | Column index. |
| totalColumns | int | The number of columns. |

**Returns:** None

### insertColumns(int, int, bool) {#insertcolumns_1}

Inserts some columns into the worksheet.

```python
def insertColumns(self, columnIndex : int, totalColumns : int, updateReference : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| columnIndex | int | Column index. |
| totalColumns | int | The number of columns. |
| updateReference | bool | Indicates if references in other worksheets will be updated. |

**Returns:** None

### insertColumns(int, int, InsertOptions) {#insertcolumns_2}

Inserts some columns into the worksheet.

```python
def insertColumns(self, columnIndex : int, totalColumns : int, options : InsertOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| columnIndex | int | Column index. |
| totalColumns | int | The number of columns. |
| options | InsertOptions | The options for inserting operation. |

**Returns:** None

### insertCutCells(Range, int, int, int) {#insertcutcells}

Insert cut range.

```python
def insertCutCells(self, cutRange : Range, row : int, column : int, shiftType : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| cutRange | Range | The cut range. |
| row | int | The row. |
| column | int | The column. |
| shiftType | int | ShiftType. Indicates how to shift other objects of the target range when inserting cut range. |

**Returns:** None

### insertRange(CellArea, int, int, bool) {#insertrange}

Inserts a range of cells and shift cells according to the shift option.

```python
def insertRange(self, area : CellArea, shiftNumber : int, shiftType : int, updateReference : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| area | CellArea | Shift area. |
| shiftNumber | int | Number of rows or columns to be inserted. |
| shiftType | int | ShiftType. Shift cells option. |
| updateReference | bool | Indicates whether update references in other worksheets. |

**Returns:** None

### insertRange(CellArea, int) {#insertrange_1}

Inserts a range of cells and shift cells according to the shift option.

```python
def insertRange(self, area : CellArea, shiftType : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| area | CellArea | Shift area. |
| shiftType | int | ShiftType. Shift cells option. |

**Returns:** None

### insertRange(CellArea, int, int) {#insertrange_2}

Inserts a range of cells and shift cells according to the shift option.

```python
def insertRange(self, area : CellArea, shiftNumber : int, shiftType : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| area | CellArea | Shift area. |
| shiftNumber | int | Number of rows or columns to be inserted. |
| shiftType | int | ShiftType. Shift cells option. |

**Returns:** None

### insertRow(int) {#insertrow}

Inserts a new row into the worksheet.

```python
def insertRow(self, rowIndex : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| rowIndex | int | Row index. |

**Returns:** None

### insertRows(int, int, bool) {#insertrows}

Inserts multiple rows into the worksheet.

```python
def insertRows(self, rowIndex : int, totalRows : int, updateReference : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| rowIndex | int | Row index. |
| totalRows | int | Number of rows to be inserted. |
| updateReference | bool | Indicates if references in other worksheets will be updated. |

**Returns:** None

### insertRows(int, int, InsertOptions) {#insertrows_1}

Inserts multiple rows into the worksheet.

```python
def insertRows(self, rowIndex : int, totalRows : int, options : InsertOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| rowIndex | int | Row index. |
| totalRows | int | Number of rows to be inserted. |
| options | InsertOptions | Options for inserting operation. |

**Returns:** None

### insertRows(int, int) {#insertrows_2}

Inserts multiple rows into the worksheet.

```python
def insertRows(self, rowIndex : int, totalRows : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| rowIndex | int | Row index. |
| totalRows | int | Number of rows to be inserted. |

**Returns:** None

### isBlankColumn(int) {#isblankcolumn}

Checks whether given column is blank(does not contain any data).

```python
def isBlankColumn(self, columnIndex : int) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| columnIndex | int | the column index |

**Returns:** true if given column does not contain any data

### isColumnHidden(int) {#iscolumnhidden}

Checks whether a column at given index is hidden.

```python
def isColumnHidden(self, columnIndex : int) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| columnIndex | int | column index |

**Returns:** true if the column is hidden.

### isDefaultColumnHidden() {#isdefaultcolumnhidden}

```python
def isDefaultColumnHidden(self) -> bool
```

**Returns:** bool

### isDefaultRowHeightMatched() {#isdefaultrowheightmatched}

Indicates that row height and default font height matches

```python
def isDefaultRowHeightMatched(self) -> bool
```

**Returns:** bool

### isDefaultRowHidden() {#isdefaultrowhidden}

Indicates whether the row is default hidden.

```python
def isDefaultRowHidden(self) -> bool
```

**Returns:** bool

### isDeletingRangeEnabled(int, int, int, int) {#isdeletingrangeenabled}

Check whether the range could be deleted.

```python
def isDeletingRangeEnabled(self, startRow : int, startColumn : int, totalRows : int, totalColumns : int) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| startRow | int | The start row index of the range. |
| startColumn | int | The start column index of the range. |
| totalRows | int | The number of the rows in the range. |
| totalColumns | int | The number of the columns in the range. |

**Returns:** bool

### isRowHidden(int) {#isrowhidden}

Checks whether a row at given index is hidden.

```python
def isRowHidden(self, rowIndex : int) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| rowIndex | int | row index |

**Returns:** true if the row is hidden

### iterator() {#iterator}

Gets the cells enumerator.

```python
def iterator(self) -> Iterator
```

**Returns:** [Iterator](https://docs.oracle.com/javase/8/docs/api/java/util/Iterator.html)

### linkToXmlMap(str, int, int, str) {#linktoxmlmap}

Link to a xml map.

```python
def linkToXmlMap(self, mapName : str, row : int, column : int, path : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| mapName | str | name of xml map |
| row | int | row of the destination cell |
| column | int | column of the destination cell |
| path | str | path of xml element in xml map |

**Returns:** None

### merge(int, int, int, int) {#merge}

Merges a specified range of cells into a single cell.

```python
def merge(self, firstRow : int, firstColumn : int, totalRows : int, totalColumns : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| firstRow | int | First row of this range(zero based) |
| firstColumn | int | First column of this range(zero based) |
| totalRows | int | Number of rows(one based) |
| totalColumns | int | Number of columns(one based) |

**Returns:** None

### merge(int, int, int, int, bool) {#merge_1}

Merges a specified range of cells into a single cell.

```python
def merge(self, firstRow : int, firstColumn : int, totalRows : int, totalColumns : int, mergeConflict : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| firstRow | int | First row of this range(zero based) |
| firstColumn | int | First column of this range(zero based) |
| totalRows | int | Number of rows(one based) |
| totalColumns | int | Number of columns(one based) |
| mergeConflict | bool | Merge conflict merged ranges. |

**Returns:** None

### merge(int, int, int, int, bool, bool) {#merge_2}

Merges a specified range of cells into a single cell.

```python
def merge(self, firstRow : int, firstColumn : int, totalRows : int, totalColumns : int, checkConflict : bool, mergeConflict : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| firstRow | int | First row of this range(zero based) |
| firstColumn | int | First column of this range(zero based) |
| totalRows | int | Number of rows(one based) |
| totalColumns | int | Number of columns(one based) |
| checkConflict | bool | Indicates whether check the merged cells intersects other merged cells |
| mergeConflict | bool | Merge conflict merged ranges. |

**Returns:** None

### moveRange(CellArea, int, int) {#moverange}

Moves the range.

```python
def moveRange(self, sourceArea : CellArea, destRow : int, destColumn : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| sourceArea | CellArea | The range which should be moved. |
| destRow | int | The dest row. |
| destColumn | int | The dest column. |

**Returns:** None

### removeDuplicates() {#removeduplicates}

Removes duplicate rows in the sheet.

```python
def removeDuplicates(self) -> None
```

**Returns:** None

### removeDuplicates(int, int, int, int) {#removeduplicates_1}

Removes duplicate values in the range.

```python
def removeDuplicates(self, startRow : int, startColumn : int, endRow : int, endColumn : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| startRow | int | The start row. |
| startColumn | int | The start column |
| endRow | int | The end row index. |
| endColumn | int | The end column index. |

**Returns:** None

### removeDuplicates(int, int, int, int, bool, list[int]) {#removeduplicates_2}

Removes duplicate data of the range.

```python
def removeDuplicates(self, startRow : int, startColumn : int, endRow : int, endColumn : int, hasHeaders : bool, columnOffsets : list[int]) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| startRow | int | The start row. |
| startColumn | int | The start column |
| endRow | int | The end row index. |
| endColumn | int | The end column index. |
| hasHeaders | bool | Indicates whether the range contains headers. |
| columnOffsets | list[int] | The column offsets. |

**Returns:** None

### removeFormulas() {#removeformulas}

Removes all formula and replaces with the value of the formula.

```python
def removeFormulas(self) -> None
```

**Returns:** None

### retrieveSubtotalSetting(CellArea) {#retrievesubtotalsetting}

Retrieves subtotals setting of the range.

```python
def retrieveSubtotalSetting(self, ca : CellArea) -> SubtotalSetting
```

| Parameter | Type | Description |
| --- | --- | --- |
| ca | CellArea | The range |

**Returns:** [SubtotalSetting](../../../asposecells.api/subtotalsetting/)

### setColumnWidth(int, float) {#setcolumnwidth}

Sets the width of the specified column in normal view.

```python
def setColumnWidth(self, column : int, width : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| column | int | Column index. |
| width | float | Width of column in unit of characters.Column width must be between 0 and 255. |

**Returns:** None

### setColumnWidthInch(int, float) {#setcolumnwidthinch}

Sets column width in unit of inches  in normal view.

```python
def setColumnWidthInch(self, column : int, inches : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| column | int | Column index. |
| inches | float | Number of inches. |

**Returns:** None

### setColumnWidthPixel(int, int) {#setcolumnwidthpixel}

Sets column width in unit of pixels in normal view.

```python
def setColumnWidthPixel(self, column : int, pixels : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| column | int | Column index. |
| pixels | int | Number of pixels. |

**Returns:** None

### setDefaultColumnHidden(bool) {#setdefaultcolumnhidden}

```python
def setDefaultColumnHidden(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setDefaultRowHeightMatched(bool) {#setdefaultrowheightmatched}

Indicates that row height and default font height matches

```python
def setDefaultRowHeightMatched(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setDefaultRowHidden(bool) {#setdefaultrowhidden}

Indicates whether the row is default hidden.

```python
def setDefaultRowHidden(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setMemorySetting(int) {#setmemorysetting}

Sets the memory usage option for this cells. See MemorySetting

```python
def setMemorySetting(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setMultiThreadReading(bool) {#setmultithreadreading}

Sets whether the cells data model should support Multi-Thread reading. Default value of this property is false.

```python
def setMultiThreadReading(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setPreserveString(bool) {#setpreservestring}

Sets a value indicating whether all worksheet values are preserved as strings. Default is false.

```python
def setPreserveString(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setRowHeight(int, float) {#setrowheight}

Sets the height of the specified row.

```python
def setRowHeight(self, row : int, height : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | Row index. |
| height | float | Height of row.In unit of point It should be between 0 and 409.5. |

**Returns:** None

### setRowHeightInch(int, float) {#setrowheightinch}

Sets row height in unit of inches.

```python
def setRowHeightInch(self, row : int, inches : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | Row index. |
| inches | float | Number of inches. It should be between 0 and 409.5/72. |

**Returns:** None

### setRowHeightPixel(int, int) {#setrowheightpixel}

Sets row height in unit of pixels.

```python
def setRowHeightPixel(self, row : int, pixels : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | Row index. |
| pixels | int | Number of pixels. |

**Returns:** None

### setStandardHeight(float) {#setstandardheight}

Sets the default row height in this worksheet, in unit of points.

```python
def setStandardHeight(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setStandardHeightInch(float) {#setstandardheightinch}

Sets the default row height in this worksheet, in unit of inches.

```python
def setStandardHeightInch(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setStandardHeightPixels(int) {#setstandardheightpixels}

Sets the default row height in this worksheet, in unit of pixels.

```python
def setStandardHeightPixels(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setStandardWidth(float) {#setstandardwidth}

Sets the default column width in the worksheet, in unit of characters.

```python
def setStandardWidth(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setStandardWidthInch(float) {#setstandardwidthinch}

Sets the default column width in the worksheet, in unit of inches.

```python
def setStandardWidthInch(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setStandardWidthPixels(int) {#setstandardwidthpixels}

Sets the default column width in the worksheet, in unit of pixels.

```python
def setStandardWidthPixels(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setStyle(Style) {#setstyle}

Sets the default style of the worksheet.

```python
def setStyle(self, value : Style) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Style |  |

**Returns:** None

### setViewColumnWidthPixel(int, int) {#setviewcolumnwidthpixel}

Sets the width of the column in different view.

```python
def setViewColumnWidthPixel(self, column : int, pixels : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| column | int | The column index. |
| pixels | int | The width in unit of pixels. |

**Returns:** None

### showGroupDetail(bool, int) {#showgroupdetail}

Expands the grouped rows/columns.

```python
def showGroupDetail(self, isVertical : bool, index : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| isVertical | bool | True, expands the grouped rows. |
| index | int | The row/column index |

**Returns:** None

### subtotal(CellArea, int, int, list[int]) {#subtotal}

Creates subtotals for the range.

```python
def subtotal(self, ca : CellArea, groupBy : int, function : int, totalList : list[int]) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| ca | CellArea | The range |
| groupBy | int | The field to group by, as a zero-based integer offset |
| function | int | ConsolidationFunction. The subtotal function. |
| totalList | list[int] | An array of zero-based field offsets, indicating the fields to which the subtotals are added. |

**Returns:** None

### subtotal(CellArea, int, int, list[int], bool, bool, bool) {#subtotal_1}

Creates subtotals for the range.

```python
def subtotal(self, ca : CellArea, groupBy : int, function : int, totalList : list[int], replace : bool, pageBreaks : bool, summaryBelowData : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| ca | CellArea | The range |
| groupBy | int | The field to group by, as a zero-based integer offset |
| function | int | ConsolidationFunction. The subtotal function. |
| totalList | list[int] | An array of zero-based field offsets, indicating the fields to which the subtotals are added. |
| replace | bool | Indicates whether replace the current subtotals |
| pageBreaks | bool | Indicates whether add page break between groups |
| summaryBelowData | bool | Indicates whether add summary below data. |

**Returns:** None

### textToColumns(int, int, int, TxtLoadOptions) {#texttocolumns}

Splits content in specified column into multiple columns..

```python
def textToColumns(self, row : int, column : int, totalRows : int, options : TxtLoadOptions) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | The row index. |
| column | int | The column index. |
| totalRows | int | The number of rows. |
| options | TxtLoadOptions | The split options. |

**Returns:** Total column count of the split values.

### unMerge(int, int, int, int) {#unmerge}

Unmerges a specified range of merged cells.

```python
def unMerge(self, firstRow : int, firstColumn : int, totalRows : int, totalColumns : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| firstRow | int | First row of this range(zero based) |
| firstColumn | int | First column of this range(zero based) |
| totalRows | int | Number of rows(one based) |
| totalColumns | int | Number of columns(one based) |

**Returns:** None

### ungroupColumns(int, int) {#ungroupcolumns}

Ungroups columns.

```python
def ungroupColumns(self, firstIndex : int, lastIndex : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| firstIndex | int | The first column index to be ungrouped. |
| lastIndex | int | The last column index to be ungrouped. |

**Returns:** None

### ungroupRows(int, int, bool) {#ungrouprows}

Ungroups rows.

```python
def ungroupRows(self, firstIndex : int, lastIndex : int, isAll : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| firstIndex | int | The first row index to be ungrouped. |
| lastIndex | int | The last row index to be ungrouped. |
| isAll | bool | True, removes all grouped info.Otherwise, remove the outer group info. |

**Returns:** None

### ungroupRows(int, int) {#ungrouprows_1}

Ungroups rows.

```python
def ungroupRows(self, firstIndex : int, lastIndex : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| firstIndex | int | The first row index to be ungrouped. |
| lastIndex | int | The last row index to be ungrouped. |

**Returns:** None

### unhideColumn(int, float) {#unhidecolumn}

Unhides a column

```python
def unhideColumn(self, column : int, width : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| column | int | Column index. |
| width | float | Column width. |

**Returns:** None

### unhideColumns(int, int, float) {#unhidecolumns}

Unhide multiple columns.

```python
def unhideColumns(self, column : int, totalColumns : int, width : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| column | int | Column index. |
| totalColumns | int | Column number |
| width | float | Column width. |

**Returns:** None

### unhideRow(int, float) {#unhiderow}

Unhides a row.

```python
def unhideRow(self, row : int, height : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | Row index. |
| height | float | Row height. The row's height will be changed only when the row is hidden and given height value is positive. |

**Returns:** None

### unhideRows(int, int, float) {#unhiderows}

Unhides the hidden rows.

```python
def unhideRows(self, row : int, totalRows : int, height : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | The row index. |
| totalRows | int | The row number. |
| height | float | Row height. The row's height will be changed only when the row is hidden and given height value is positive. |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

