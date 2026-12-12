---
title: "Worksheet Class"
linktitle: "Worksheet"
articleTitle: "Worksheet"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.Worksheet class. Encapsulates the object that represents a single worksheet. The following example shows how to freeze panes and insert hyper..."
type: docs
weight: 8270
url: "/python-java/asposecells.api/worksheet/"
keywords: "Worksheet, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## Worksheet class

Encapsulates the object that represents a single worksheet. The following example shows how to freeze panes and insert hyperlink to worksheet with .Net or VB.

```python
class Worksheet
```

## Methods

| Name | Description |
| --- | --- |
| [addPageBreaks](#addpagebreaks)(str) | Adds page break. |
| [advancedFilter](#advancedfilter)(bool, str, str, str, bool) | Filters data using complex criteria. |
| [autoFitColumn](#autofitcolumn)(int, int, int) | Autofits the column width. |
| [autoFitColumn](#autofitcolumn_1)(int) | Autofits the column width. |
| [autoFitColumns](#autofitcolumns)() | Autofits all columns in this worksheet. |
| [autoFitColumns](#autofitcolumns_1)(AutoFitterOptions) | Autofits all columns in this worksheet. |
| [autoFitColumns](#autofitcolumns_2)(int, int) | Autofits the columns width. |
| [autoFitColumns](#autofitcolumns_3)(int, int, AutoFitterOptions) | Autofits the columns width. |
| [autoFitColumns](#autofitcolumns_4)(int, int, int, int) | Autofits the columns width. |
| [autoFitColumns](#autofitcolumns_5)(int, int, int, int, AutoFitterOptions) | Autofits the columns width. |
| [autoFitRow](#autofitrow)(int, int, int) | Autofits the row height. |
| [autoFitRow](#autofitrow_1)(int, int, int, AutoFitterOptions) | Autofits the row height. |
| [autoFitRow](#autofitrow_2)(int, int, int, int) | Autofits row height in a rectangle range. |
| [autoFitRow](#autofitrow_3)(int) | Autofits the row height. |
| [autoFitRows](#autofitrows)() | Autofits all rows in this worksheet. |
| [autoFitRows](#autofitrows_1)(bool) | Autofits all rows in this worksheet. |
| [autoFitRows](#autofitrows_2)(AutoFitterOptions) | Autofits all rows in this worksheet. |
| [autoFitRows](#autofitrows_3)(int, int) | Autofits row height in a range. |
| [autoFitRows](#autofitrows_4)(int, int, AutoFitterOptions) | Autofits row height in a range. |
| [calculateArrayFormula](#calculatearrayformula)(str, CalculationOptions) | Calculates a formula as array formula. |
| [calculateArrayFormula](#calculatearrayformula_1)(str, CalculationOptions, int, int) | Calculates a formula as array formula. |
| [calculateArrayFormula](#calculatearrayformula_2)(str, FormulaParseOptions, CalculationOptions, int, int, int, int, CalculationData) | Calculates a formula as array formula. |
| [calculateFormula](#calculateformula)(str) | Calculates a formula. |
| [calculateFormula](#calculateformula_1)(str, CalculationOptions) | Calculates a formula expression directly. |
| [calculateFormula](#calculateformula_2)(str, FormulaParseOptions, CalculationOptions, int, int, CalculationData) | Calculates a formula expression directly. |
| [calculateFormula](#calculateformula_3)(CalculationOptions, bool) | Calculates all formulas in this worksheet. |
| [clearComments](#clearcomments)() | Clears all comments in designer spreadsheet. |
| [closeAccessCache](#closeaccesscache)(int) | Closes the session that uses caches to access the data in this worksheet. |
| [convertFormulaReferenceStyle](#convertformulareferencestyle)(str, bool, int, int) | Converts the formula reference style. |
| [copy](#copy)(Worksheet) | Copies contents and formats from another worksheet. |
| [copy](#copy_1)(Worksheet, CopyOptions) | Copies contents and formats from another worksheet. |
| [dispose](#dispose)() | Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources. |
| [filter](#filter)(CellArea) | Filters the range. |
| [freezePanes](#freezepanes)(int, int, int, int) | Freezes panes at the specified cell in the worksheet. |
| [freezePanes](#freezepanes_1)(str, int, int) | Freezes panes at the specified cell in the worksheet. |
| [getActiveCell](#getactivecell)() | Gets the active cell in the worksheet. |
| [getAdvancedFilter](#getadvancedfilter)() | Gets the settings of advanced filter. |
| [getAllPictures](#getallpictures)() | Gets all pictures includes images are embedded in the cell and over the cells. |
| [getAllowEditRanges](#getalloweditranges)() | Gets the allow edit range collection in the worksheet. |
| [getAreasOfXmlMapQuery](#getareasofxmlmapquery)(str, XmlMap) | Query cell areas that mapped/linked to the specific path of xml map. |
| [getAutoFilter](#getautofilter)() | Represents auto filter for the specified worksheet. |
| [getBackgroundImage](#getbackgroundimage)() | Gets worksheet background image. |
| [getCellWatches](#getcellwatches)() | Gets collection of cells on this worksheet being watched in the 'watch window'. |
| [getCells](#getcells)() | Gets the Cells collection. |
| [getCharts](#getcharts)() | Gets a Chart collection |
| [getCheckBoxes](#getcheckboxes)() | Gets a CheckBox collection. |
| [getCodeName](#getcodename)() | Gets worksheet code name. |
| [getComments](#getcomments)() | Gets the Comment collection. |
| [getConditionalFormattings](#getconditionalformattings)() | Gets the ConditionalFormattings in the worksheet. |
| [getCustomProperties](#getcustomproperties)() | Gets an object representing the identifier information associated with a worksheet. |
| [getDisplayRightToLeft](#getdisplayrighttoleft)() | Indicates if the specified worksheet is displayed from right to left instead of from left to right. Default is false. |
| [getDisplayZeros](#getdisplayzeros)() | True if zero values are displayed. |
| [getErrorCheckOptions](#geterrorcheckoptions)() | Gets error check setting applied on certain ranges. |
| [getFirstVisibleColumn](#getfirstvisiblecolumn)() | Represents first visible column index. |
| [getFirstVisibleRow](#getfirstvisiblerow)() | Represents first visible row index. |
| [getFreezedPanes](#getfreezedpanes)() | Gets the freeze panes. |
| [getGridlineColor](#getgridlinecolor)() | Gets the color of gridline |
| [getHorizontalPageBreaks](#gethorizontalpagebreaks)() | Gets the HorizontalPageBreakCollection collection. |
| [getHyperlinks](#gethyperlinks)() | Gets the HyperlinkCollection collection. |
| [getIndex](#getindex)() | Gets the index of sheet in the worksheet collection. |
| [getListObjects](#getlistobjects)() | Gets all ListObjects in this worksheet. |
| [getName](#getname)() | Gets the name of the worksheet. |
| [getOleObjects](#getoleobjects)() | Represents a collection of OleObject in a worksheet. |
| [getOutline](#getoutline)() | Gets the outline on this worksheet. |
| [getPageSetup](#getpagesetup)() | Represents the page setup description in this sheet. |
| [getPaneState](#getpanestate)() | Indicates whether the pane has horizontal or vertical splits, and whether those splits are frozen. See PaneStateType |
| [getPanes](#getpanes)() | Gets the window panes. |
| [getPictures](#getpictures)() | Gets a Picture collection. |
| [getPivotTables](#getpivottables)() | Gets all pivot tables in this worksheet. |
| [getPrintingPageBreaks](#getprintingpagebreaks)(ImageOrPrintOptions) | Gets automatic page breaks. |
| [getProtection](#getprotection)() | Represents the various types of protection options available for a worksheet. Supports advanced protection options in ExcelXP and above version. |
| [getQueryTables](#getquerytables)() | Gets QueryTableCollection in the worksheet. |
| [getScenarios](#getscenarios)() | Gets the collection of Scenario. |
| [getSelectedAreas](#getselectedareas)() | Gets selected ranges of cells in the designer spreadsheet. |
| [getSelectedRanges](#getselectedranges)() | :deprecated: Use Worksheet.GetSelectedAreas() method instead. |
| [getShapes](#getshapes)() | Returns all drawing shapes in this worksheet. |
| [getShowDataTypeIcons](#getshowdatatypeicons)() | Indicates whether to show data type icons. |
| [getShowFormulas](#getshowformulas)() | Indicates whether to show formulas or their results. |
| [getSlicers](#getslicers)() | Get the Slicer collection in the worksheet |
| [getSmartTagSetting](#getsmarttagsetting)() | Gets all SmartTagCollection objects of the worksheet. |
| [getSparklineGroups](#getsparklinegroups)() | Gets the sparkline groups in the worksheet. |
| [getTabColor](#gettabcolor)() | Represents worksheet tab color. |
| [getTabId](#gettabid)() | Specifies the internal identifier for the sheet. |
| [getTextBoxes](#gettextboxes)() | Gets a TextBox collection. |
| [getTimelines](#gettimelines)() | Get the Timeline collection in the worksheet |
| [getTransitionEntry](#gettransitionentry)() | Indicates whether the Transition Formula Entry (Lotus compatibility) option is enabled. |
| [getTransitionEvaluation](#gettransitionevaluation)() | Indicates whether the Transition Formula Evaluation (Lotus compatibility) option is enabled. |
| [getType](#gettype)() | Represents worksheet type. See SheetType |
| [getUniqueId](#getuniqueid)() | Gets the unique id, it is same as {15DB5C3C-A5A1-48AF-8F25-3D86AC232D4F}. |
| [getValidations](#getvalidations)() | Gets the data validation setting collection in the worksheet. |
| [getVerticalPageBreaks](#getverticalpagebreaks)() | Gets the VerticalPageBreakCollection collection. |
| [getViewType](#getviewtype)() | Gets the view type. See ViewType |
| [getVisibilityType](#getvisibilitytype)() | Indicates the visible state for this sheet. See VisibilityType |
| [getWorkbook](#getworkbook)() | Gets the workbook object which contains this sheet. |
| [getZoom](#getzoom)() | Represents the scaling factor in percentage. It should be between 10 and 400. |
| [hasAutofilter](#hasautofilter)() | Indicates whether this worksheet has auto filter. |
| [isGridlinesVisible](#isgridlinesvisible)() | Gets a value indicating whether the gridlines are visible.Default is true. |
| [isOutlineShown](#isoutlineshown)() | Indicates whether to show outline. |
| [isPageBreakPreview](#ispagebreakpreview)() | Indicates whether the specified worksheet is shown in normal view or page break preview. |
| [isProtected](#isprotected)() | Indicates if the worksheet is protected. |
| [isRowColumnHeadersVisible](#isrowcolumnheadersvisible)() | Gets a value indicating whether the worksheet will display row and column headers. Default is true. |
| [isRulerVisible](#isrulervisible)() | Indicates whether the ruler is visible. This property is only applied for page break preview. |
| [isSelected](#isselected)() | Indicates whether this worksheet is selected when the workbook is opened. |
| [isVisible](#isvisible)() | Represents if the worksheet is visible. |
| [moveTo](#moveto)(int) | Moves the sheet to another location in the spreadsheet. |
| [protect](#protect)(int) | Protects worksheet. |
| [protect](#protect_1)(int, str, str) | Protects worksheet. |
| [refreshPivotTables](#refreshpivottables)() | Refreshes all the PivotTables in this Worksheet. |
| [refreshPivotTables](#refreshpivottables_1)(PivotTableRefreshOption) | Refreshes all the PivotTables in this Worksheet. |
| [removeAllDrawingObjects](#removealldrawingobjects)() | Removes all drawing objects in this worksheet. |
| [removeAutoFilter](#removeautofilter)() | Removes the auto filter of the worksheet. |
| [removeSplit](#removesplit)() | Removes split window. |
| [replace](#replace)(str, str) | Replaces all cells' text with a new string. |
| [selectRange](#selectrange)(int, int, int, int, bool) | Selects a range. |
| [setActiveCell](#setactivecell)(str) | Sets the active cell in the worksheet. |
| [setBackgroundImage](#setbackgroundimage)(list[int]) | Sets worksheet background image. |
| [setCodeName](#setcodename)(str) | Gets worksheet code name. |
| [setDisplayRightToLeft](#setdisplayrighttoleft)(bool) | Indicates if the specified worksheet is displayed from right to left instead of from left to right. Default is false. |
| [setDisplayZeros](#setdisplayzeros)(bool) | True if zero values are displayed. |
| [setFirstVisibleColumn](#setfirstvisiblecolumn)(int) | Represents first visible column index. |
| [setFirstVisibleRow](#setfirstvisiblerow)(int) | Represents first visible row index. |
| [setGridlineColor](#setgridlinecolor)(Color) | Sets the color of gridline |
| [setGridlinesVisible](#setgridlinesvisible)(bool) | Sets a value indicating whether the gridlines are visible.Default is true. |
| [setName](#setname)(str) | Sets the name of the worksheet. |
| [setOutlineShown](#setoutlineshown)(bool) | Indicates whether to show outline. |
| [setPageBreakPreview](#setpagebreakpreview)(bool) | Indicates whether the specified worksheet is shown in normal view or page break preview. |
| [setRowColumnHeadersVisible](#setrowcolumnheadersvisible)(bool) | Sets a value indicating whether the worksheet will display row and column headers. Default is true. |
| [setRulerVisible](#setrulervisible)(bool) | Indicates whether the ruler is visible. This property is only applied for page break preview. |
| [setSelected](#setselected)(bool) | Indicates whether this worksheet is selected when the workbook is opened. |
| [setShowDataTypeIcons](#setshowdatatypeicons)(bool) | Indicates whether to show data type icons. |
| [setShowFormulas](#setshowformulas)(bool) | Indicates whether to show formulas or their results. |
| [setTabColor](#settabcolor)(Color) | Represents worksheet tab color. |
| [setTabId](#settabid)(int) | Specifies the internal identifier for the sheet. |
| [setTransitionEntry](#settransitionentry)(bool) | Indicates whether the Transition Formula Entry (Lotus compatibility) option is enabled. |
| [setTransitionEvaluation](#settransitionevaluation)(bool) | Indicates whether the Transition Formula Evaluation (Lotus compatibility) option is enabled. |
| [setType](#settype)(int) | Represents worksheet type. See SheetType |
| [setUniqueId](#setuniqueid)(str) | Sets the unique id, it is same as {15DB5C3C-A5A1-48AF-8F25-3D86AC232D4F}. |
| [setViewType](#setviewtype)(int) | Sets the view type. See ViewType |
| [setVisibilityType](#setvisibilitytype)(int) | Indicates the visible state for this sheet. See VisibilityType |
| [setVisible](#setvisible)(bool, bool) | Sets the visible options. |
| [setVisible](#setvisible_1)(bool) | Represents if the worksheet is visible. |
| [setZoom](#setzoom)(int) | Represents the scaling factor in percentage. It should be between 10 and 400. |
| [split](#split)() | Splits window. |
| [startAccessCache](#startaccesscache)(int) | Starts the session that uses caches to access the data in this worksheet. |
| [toString](#tostring)() | Returns a string represents the current Worksheet object. |
| [unFreezePanes](#unfreezepanes)() | Unfreezes panes in the worksheet. |
| [unprotect](#unprotect)() | Unprotects worksheet. |
| [unprotect](#unprotect_1)(str) | Unprotects worksheet. |
| [xmlMapQuery](#xmlmapquery)(str, XmlMap) | :deprecated: Use Worksheet.GetAreasOfXmlMapQuery() method instead. |

### addPageBreaks(str) {#addpagebreaks}

Adds page break.

```python
def addPageBreaks(self, cellName : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| cellName | str |  |

**Returns:** None

### advancedFilter(bool, str, str, str, bool) {#advancedfilter}

Filters data using complex criteria.

```python
def advancedFilter(self, isFilter : bool, listRange : str, criteriaRange : str, copyTo : str, uniqueRecordOnly : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| isFilter | bool | Indicates whether filtering the list in place. |
| listRange | str | The list range. |
| criteriaRange | str | The criteria range. |
| copyTo | str | The range where copying data to. |
| uniqueRecordOnly | bool | Only displaying or copying unique rows. |

**Returns:** None

### autoFitColumn(int, int, int) {#autofitcolumn}

Autofits the column width.

```python
def autoFitColumn(self, columnIndex : int, firstRow : int, lastRow : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| columnIndex | int | Column index. |
| firstRow | int | First row index. |
| lastRow | int | Last row index. |

**Returns:** None

### autoFitColumn(int) {#autofitcolumn_1}

Autofits the column width.

```python
def autoFitColumn(self, columnIndex : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| columnIndex | int | Column index. |

**Returns:** None

### autoFitColumns() {#autofitcolumns}

Autofits all columns in this worksheet.

```python
def autoFitColumns(self) -> None
```

**Returns:** None

### autoFitColumns(AutoFitterOptions) {#autofitcolumns_1}

Autofits all columns in this worksheet.

```python
def autoFitColumns(self, options : AutoFitterOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| options | AutoFitterOptions | The auto fitting options |

**Returns:** None

### autoFitColumns(int, int) {#autofitcolumns_2}

Autofits the columns width.

```python
def autoFitColumns(self, firstColumn : int, lastColumn : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| firstColumn | int | First column index. |
| lastColumn | int | Last column index. |

**Returns:** None

### autoFitColumns(int, int, AutoFitterOptions) {#autofitcolumns_3}

Autofits the columns width.

```python
def autoFitColumns(self, firstColumn : int, lastColumn : int, options : AutoFitterOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| firstColumn | int | First column index. |
| lastColumn | int | Last column index. |
| options | AutoFitterOptions | The auto fitting options |

**Returns:** None

### autoFitColumns(int, int, int, int) {#autofitcolumns_4}

Autofits the columns width.

```python
def autoFitColumns(self, firstRow : int, firstColumn : int, lastRow : int, lastColumn : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| firstRow | int | First row index. |
| firstColumn | int | First column index. |
| lastRow | int | Last row index. |
| lastColumn | int | Last column index. |

**Returns:** None

### autoFitColumns(int, int, int, int, AutoFitterOptions) {#autofitcolumns_5}

Autofits the columns width.

```python
def autoFitColumns(self, firstRow : int, firstColumn : int, lastRow : int, lastColumn : int, options : AutoFitterOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| firstRow | int | First row index. |
| firstColumn | int | First column index. |
| lastRow | int | Last row index. |
| lastColumn | int | Last column index. |
| options | AutoFitterOptions | The auto fitting options |

**Returns:** None

### autoFitRow(int, int, int) {#autofitrow}

Autofits the row height.

```python
def autoFitRow(self, rowIndex : int, firstColumn : int, lastColumn : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| rowIndex | int | Row index. |
| firstColumn | int | First column index. |
| lastColumn | int | Last column index. |

**Returns:** None

### autoFitRow(int, int, int, AutoFitterOptions) {#autofitrow_1}

Autofits the row height.

```python
def autoFitRow(self, rowIndex : int, firstColumn : int, lastColumn : int, options : AutoFitterOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| rowIndex | int | Row index. |
| firstColumn | int | First column index. |
| lastColumn | int | Last column index. |
| options | AutoFitterOptions | The auto fitter options |

**Returns:** None

### autoFitRow(int, int, int, int) {#autofitrow_2}

Autofits row height in a rectangle range.

```python
def autoFitRow(self, startRow : int, endRow : int, startColumn : int, endColumn : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| startRow | int | Start row index. |
| endRow | int | End row index. |
| startColumn | int | Start column index. |
| endColumn | int | End column index. |

**Returns:** None

### autoFitRow(int) {#autofitrow_3}

Autofits the row height.

```python
def autoFitRow(self, rowIndex : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| rowIndex | int | Row index. |

**Returns:** None

### autoFitRows() {#autofitrows}

Autofits all rows in this worksheet.

```python
def autoFitRows(self) -> None
```

**Returns:** None

### autoFitRows(bool) {#autofitrows_1}

Autofits all rows in this worksheet.

```python
def autoFitRows(self, onlyAuto : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| onlyAuto | bool |  |

**Returns:** None

### autoFitRows(AutoFitterOptions) {#autofitrows_2}

Autofits all rows in this worksheet.

```python
def autoFitRows(self, options : AutoFitterOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| options | AutoFitterOptions | The auto fitter options |

**Returns:** None

### autoFitRows(int, int) {#autofitrows_3}

Autofits row height in a range.

```python
def autoFitRows(self, startRow : int, endRow : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| startRow | int | Start row index. |
| endRow | int | End row index. |

**Returns:** None

### autoFitRows(int, int, AutoFitterOptions) {#autofitrows_4}

Autofits row height in a range.

```python
def autoFitRows(self, startRow : int, endRow : int, options : AutoFitterOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| startRow | int | Start row index. |
| endRow | int | End row index. |
| options | AutoFitterOptions | The options of auto fitter. |

**Returns:** None

### calculateArrayFormula(str, CalculationOptions) {#calculatearrayformula}

Calculates a formula as array formula.

```python
def calculateArrayFormula(self, formula : str, opts : CalculationOptions) -> list[list[Any]]
```

| Parameter | Type | Description |
| --- | --- | --- |
| formula | str | Formula to be calculated. |
| opts | CalculationOptions | Options for calculating formula |

**Returns:** list[list[Any]]

### calculateArrayFormula(str, CalculationOptions, int, int) {#calculatearrayformula_1}

Calculates a formula as array formula.

```python
def calculateArrayFormula(self, formula : str, opts : CalculationOptions, maxRowCount : int, maxColumnCount : int) -> list[list[Any]]
```

| Parameter | Type | Description |
| --- | --- | --- |
| formula | str | Formula to be calculated. |
| opts | CalculationOptions | Options for calculating formula |
| maxRowCount | int | the maximum row count of resultant data. |
| maxColumnCount | int | the maximum column count of resultant data. |

**Returns:** Calculated formula result.

### calculateArrayFormula(str, FormulaParseOptions, CalculationOptions, int, int, int, int, CalculationData) {#calculatearrayformula_2}

Calculates a formula as array formula.

```python
def calculateArrayFormula(self, formula : str, pOpts : FormulaParseOptions, cOpts : CalculationOptions, baseCellRow : int, baseCellColumn : int, maxRowCount : int, maxColumnCount : int, calculationData : CalculationData) -> list[list[Any]]
```

| Parameter | Type | Description |
| --- | --- | --- |
| formula | str | Formula to be calculated. |
| pOpts | FormulaParseOptions | Options for parsing formula |
| cOpts | CalculationOptions | Options for calculating formula |
| baseCellRow | int | The row index of the base cell. |
| baseCellColumn | int | The column index of the base cell. |
| maxRowCount | int | The maximum row count of resultant data. |
| maxColumnCount | int | The maximum column count of resultant data. |
| calculationData | CalculationData | The calculation data. It is used for the situation |

**Returns:** Calculated formula result.

### calculateFormula(str) {#calculateformula}

Calculates a formula.

```python
def calculateFormula(self, formula : str) -> Any
```

| Parameter | Type | Description |
| --- | --- | --- |
| formula | str | Formula to be calculated. |

**Returns:** Calculated formula result.

### calculateFormula(str, CalculationOptions) {#calculateformula_1}

Calculates a formula expression directly.

```python
def calculateFormula(self, formula : str, opts : CalculationOptions) -> Any
```

| Parameter | Type | Description |
| --- | --- | --- |
| formula | str | Formula to be calculated. |
| opts | CalculationOptions | Options for calculating formula |

**Returns:** Calculated result of given formula. The returned object may be of possible types of Cell.getValue(), or ReferredArea.

### calculateFormula(str, FormulaParseOptions, CalculationOptions, int, int, CalculationData) {#calculateformula_2}

Calculates a formula expression directly.

```python
def calculateFormula(self, formula : str, pOpts : FormulaParseOptions, cOpts : CalculationOptions, baseCellRow : int, baseCellColumn : int, calculationData : CalculationData) -> Any
```

| Parameter | Type | Description |
| --- | --- | --- |
| formula | str | Formula to be calculated. |
| pOpts | FormulaParseOptions | Options for parsing formula. |
| cOpts | CalculationOptions | Options for calculating formula. |
| baseCellRow | int | The row index of the base cell. |
| baseCellColumn | int | The column index of the base cell. |
| calculationData | CalculationData | The calculation data. It is used for the situation |

**Returns:** Calculated result of given formula. The returned object may be of possible types of Cell.getValue(), or ReferredArea.

### calculateFormula(CalculationOptions, bool) {#calculateformula_3}

Calculates all formulas in this worksheet.

```python
def calculateFormula(self, options : CalculationOptions, recursive : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| options | CalculationOptions | Options for calculation |
| recursive | bool | True means if the worksheet' cells depend on the cells of other worksheets, |

**Returns:** None

### clearComments() {#clearcomments}

Clears all comments in designer spreadsheet.

```python
def clearComments(self) -> None
```

**Returns:** None

### closeAccessCache(int) {#closeaccesscache}

Closes the session that uses caches to access the data in this worksheet.

```python
def closeAccessCache(self, opts : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| opts | int | AccessCacheOptions. options of data access |

**Returns:** None

### convertFormulaReferenceStyle(str, bool, int, int) {#convertformulareferencestyle}

Converts the formula reference style.

```python
def convertFormulaReferenceStyle(self, formula : str, toR1C1 : bool, baseCellRow : int, baseCellColumn : int) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| formula | str | The formula to be converted. |
| toR1C1 | bool | Which reference style to convert the formula to. |
| baseCellRow | int | The row index of the base cell. |
| baseCellColumn | int | The column index of the base cell. |

**Returns:** The converted formula.

### copy(Worksheet) {#copy}

Copies contents and formats from another worksheet.

```python
def copy(self, sourceSheet : Worksheet) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| sourceSheet | Worksheet | Source worksheet. |

**Returns:** None

### copy(Worksheet, CopyOptions) {#copy_1}

Copies contents and formats from another worksheet.

```python
def copy(self, sourceSheet : Worksheet, copyOptions : CopyOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| sourceSheet | Worksheet | Source worksheet. |
| copyOptions | CopyOptions |  |

**Returns:** None

### dispose() {#dispose}

Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources.

```python
def dispose(self) -> None
```

**Returns:** None

### filter(CellArea) {#filter}

Filters the range.

```python
def filter(self, ca : CellArea) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| ca | CellArea | The range |

**Returns:** None

### freezePanes(int, int, int, int) {#freezepanes}

Freezes panes at the specified cell in the worksheet.

```python
def freezePanes(self, row : int, column : int, freezedRows : int, freezedColumns : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | Row index. |
| column | int | Column index. |
| freezedRows | int | Number of visible rows in top pane, no more than row index. |
| freezedColumns | int | Number of visible columns in left pane, no more than column index. |

**Returns:** None

### freezePanes(str, int, int) {#freezepanes_1}

Freezes panes at the specified cell in the worksheet.

```python
def freezePanes(self, cellName : str, freezedRows : int, freezedColumns : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| cellName | str | Cell name. |
| freezedRows | int | Number of visible rows in top pane, no more than row index. |
| freezedColumns | int | Number of visible columns in left pane, no more than column index. |

**Returns:** None

### getActiveCell() {#getactivecell}

Gets the active cell in the worksheet.

```python
def getActiveCell(self) -> str
```

**Returns:** str

### getAdvancedFilter() {#getadvancedfilter}

Gets the settings of advanced filter.

```python
def getAdvancedFilter(self) -> AdvancedFilter
```

**Returns:** [AdvancedFilter](../../../asposecells.api/advancedfilter/)

### getAllPictures() {#getallpictures}

Gets all pictures includes images are embedded in the cell and over the cells.

```python
def getAllPictures(self) -> list[Picture]
```

**Returns:** list[Picture]

### getAllowEditRanges() {#getalloweditranges}

Gets the allow edit range collection in the worksheet.

```python
def getAllowEditRanges(self) -> ProtectedRangeCollection
```

**Returns:** [ProtectedRangeCollection](../../../asposecells.api/protectedrangecollection/)

### getAreasOfXmlMapQuery(str, XmlMap) {#getareasofxmlmapquery}

Query cell areas that mapped/linked to the specific path of xml map.

```python
def getAreasOfXmlMapQuery(self, path : str, xmlMap : XmlMap) -> list[CellArea]
```

| Parameter | Type | Description |
| --- | --- | --- |
| path | str | xml element path |
| xmlMap | XmlMap | Specify an xml map if you want to query for the specific path within a specific map |

**Returns:** CellArea list that mapped/linked to the specific path of xml map, an empty list is returned if nothing is mapped/linked.

### getAutoFilter() {#getautofilter}

Represents auto filter for the specified worksheet.

```python
def getAutoFilter(self) -> AutoFilter
```

**Returns:** [AutoFilter](../../../asposecells.api/autofilter/)

### getBackgroundImage() {#getbackgroundimage}

Gets worksheet background image.

```python
def getBackgroundImage(self) -> list[int]
```

**Returns:** list[int]

### getCellWatches() {#getcellwatches}

Gets collection of cells on this worksheet being watched in the 'watch window'.

```python
def getCellWatches(self) -> CellWatchCollection
```

**Returns:** [CellWatchCollection](../../../asposecells.api/cellwatchcollection/)

### getCells() {#getcells}

Gets the Cells collection.

```python
def getCells(self) -> Cells
```

**Returns:** [Cells](../../../asposecells.api/cells/)

### getCharts() {#getcharts}

Gets a Chart collection

```python
def getCharts(self) -> ChartCollection
```

**Returns:** [ChartCollection](../../../asposecells.api/chartcollection/)

### getCheckBoxes() {#getcheckboxes}

Gets a CheckBox collection.

```python
def getCheckBoxes(self) -> CheckBoxCollection
```

**Returns:** [CheckBoxCollection](../../../asposecells.api/checkboxcollection/)

### getCodeName() {#getcodename}

Gets worksheet code name.

```python
def getCodeName(self) -> str
```

**Returns:** str

### getComments() {#getcomments}

Gets the Comment collection.

```python
def getComments(self) -> CommentCollection
```

**Returns:** [CommentCollection](../../../asposecells.api/commentcollection/)

### getConditionalFormattings() {#getconditionalformattings}

Gets the ConditionalFormattings in the worksheet.

```python
def getConditionalFormattings(self) -> ConditionalFormattingCollection
```

**Returns:** [ConditionalFormattingCollection](../../../asposecells.api/conditionalformattingcollection/)

### getCustomProperties() {#getcustomproperties}

Gets an object representing the identifier information associated with a worksheet.

```python
def getCustomProperties(self) -> CustomPropertyCollection
```

**Returns:** [CustomPropertyCollection](../../../asposecells.api/custompropertycollection/)

### getDisplayRightToLeft() {#getdisplayrighttoleft}

Indicates if the specified worksheet is displayed from right to left instead of from left to right. Default is false.

```python
def getDisplayRightToLeft(self) -> bool
```

**Returns:** bool

### getDisplayZeros() {#getdisplayzeros}

True if zero values are displayed.

```python
def getDisplayZeros(self) -> bool
```

**Returns:** bool

### getErrorCheckOptions() {#geterrorcheckoptions}

Gets error check setting applied on certain ranges.

```python
def getErrorCheckOptions(self) -> ErrorCheckOptionCollection
```

**Returns:** [ErrorCheckOptionCollection](../../../asposecells.api/errorcheckoptioncollection/)

### getFirstVisibleColumn() {#getfirstvisiblecolumn}

Represents first visible column index.

```python
def getFirstVisibleColumn(self) -> int
```

**Returns:** int

### getFirstVisibleRow() {#getfirstvisiblerow}

Represents first visible row index.

```python
def getFirstVisibleRow(self) -> int
```

**Returns:** int

### getFreezedPanes() {#getfreezedpanes}

Gets the freeze panes.

```python
def getFreezedPanes(self) -> list[int]
```

**Returns:** list[int]

### getGridlineColor() {#getgridlinecolor}

Gets the color of gridline

```python
def getGridlineColor(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getHorizontalPageBreaks() {#gethorizontalpagebreaks}

Gets the HorizontalPageBreakCollection collection.

```python
def getHorizontalPageBreaks(self) -> HorizontalPageBreakCollection
```

**Returns:** [HorizontalPageBreakCollection](../../../asposecells.api/horizontalpagebreakcollection/)

### getHyperlinks() {#gethyperlinks}

Gets the HyperlinkCollection collection.

```python
def getHyperlinks(self) -> HyperlinkCollection
```

**Returns:** [HyperlinkCollection](../../../asposecells.api/hyperlinkcollection/)

### getIndex() {#getindex}

Gets the index of sheet in the worksheet collection.

```python
def getIndex(self) -> int
```

**Returns:** int

### getListObjects() {#getlistobjects}

Gets all ListObjects in this worksheet.

```python
def getListObjects(self) -> ListObjectCollection
```

**Returns:** [ListObjectCollection](../../../asposecells.api/listobjectcollection/)

### getName() {#getname}

Gets the name of the worksheet.

```python
def getName(self) -> str
```

**Returns:** str

### getOleObjects() {#getoleobjects}

Represents a collection of OleObject in a worksheet.

```python
def getOleObjects(self) -> OleObjectCollection
```

**Returns:** [OleObjectCollection](../../../asposecells.api/oleobjectcollection/)

### getOutline() {#getoutline}

Gets the outline on this worksheet.

```python
def getOutline(self) -> Outline
```

**Returns:** [Outline](../../../asposecells.api/outline/)

### getPageSetup() {#getpagesetup}

Represents the page setup description in this sheet.

```python
def getPageSetup(self) -> PageSetup
```

**Returns:** [PageSetup](../../../asposecells.api/pagesetup/)

### getPaneState() {#getpanestate}

Indicates whether the pane has horizontal or vertical splits, and whether those splits are frozen. See PaneStateType

```python
def getPaneState(self) -> int
```

**Returns:** int

### getPanes() {#getpanes}

Gets the window panes.

```python
def getPanes(self) -> PaneCollection
```

**Returns:** [PaneCollection](../../../asposecells.api/panecollection/)

### getPictures() {#getpictures}

Gets a Picture collection.

```python
def getPictures(self) -> PictureCollection
```

**Returns:** [PictureCollection](../../../asposecells.api/picturecollection/)

### getPivotTables() {#getpivottables}

Gets all pivot tables in this worksheet.

```python
def getPivotTables(self) -> PivotTableCollection
```

**Returns:** [PivotTableCollection](../../../asposecells.api/pivottablecollection/)

### getPrintingPageBreaks(ImageOrPrintOptions) {#getprintingpagebreaks}

Gets automatic page breaks.

```python
def getPrintingPageBreaks(self, options : ImageOrPrintOptions) -> list[CellArea]
```

| Parameter | Type | Description |
| --- | --- | --- |
| options | ImageOrPrintOptions | The print options |

**Returns:** The automatic page breaks areas.

### getProtection() {#getprotection}

Represents the various types of protection options available for a worksheet. Supports advanced protection options in ExcelXP and above version.

```python
def getProtection(self) -> Protection
```

**Returns:** [Protection](../../../asposecells.api/protection/)

### getQueryTables() {#getquerytables}

Gets QueryTableCollection in the worksheet.

```python
def getQueryTables(self) -> QueryTableCollection
```

**Returns:** [QueryTableCollection](../../../asposecells.api/querytablecollection/)

### getScenarios() {#getscenarios}

Gets the collection of Scenario.

```python
def getScenarios(self) -> ScenarioCollection
```

**Returns:** [ScenarioCollection](../../../asposecells.api/scenariocollection/)

### getSelectedAreas() {#getselectedareas}

Gets selected ranges of cells in the designer spreadsheet.

```python
def getSelectedAreas(self) -> list[Range]
```

**Returns:** list[Range]

### getSelectedRanges() {#getselectedranges}

:deprecated: Use Worksheet.GetSelectedAreas() method instead.

```python
def getSelectedRanges(self) -> list[Any]
```

**Returns:** list[Any]

### getShapes() {#getshapes}

Returns all drawing shapes in this worksheet.

```python
def getShapes(self) -> ShapeCollection
```

**Returns:** [ShapeCollection](../../../asposecells.api/shapecollection/)

### getShowDataTypeIcons() {#getshowdatatypeicons}

Indicates whether to show data type icons.

```python
def getShowDataTypeIcons(self) -> bool
```

**Returns:** bool

### getShowFormulas() {#getshowformulas}

Indicates whether to show formulas or their results.

```python
def getShowFormulas(self) -> bool
```

**Returns:** bool

### getSlicers() {#getslicers}

Get the Slicer collection in the worksheet

```python
def getSlicers(self) -> SlicerCollection
```

**Returns:** [SlicerCollection](../../../asposecells.api/slicercollection/)

### getSmartTagSetting() {#getsmarttagsetting}

Gets all SmartTagCollection objects of the worksheet.

```python
def getSmartTagSetting(self) -> SmartTagSetting
```

**Returns:** [SmartTagSetting](../../../asposecells.api/smarttagsetting/)

### getSparklineGroups() {#getsparklinegroups}

Gets the sparkline groups in the worksheet.

```python
def getSparklineGroups(self) -> SparklineGroupCollection
```

**Returns:** [SparklineGroupCollection](../../../asposecells.api/sparklinegroupcollection/)

### getTabColor() {#gettabcolor}

Represents worksheet tab color.

```python
def getTabColor(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getTabId() {#gettabid}

Specifies the internal identifier for the sheet.

```python
def getTabId(self) -> int
```

**Returns:** int

### getTextBoxes() {#gettextboxes}

Gets a TextBox collection.

```python
def getTextBoxes(self) -> TextBoxCollection
```

**Returns:** [TextBoxCollection](../../../asposecells.api/textboxcollection/)

### getTimelines() {#gettimelines}

Get the Timeline collection in the worksheet

```python
def getTimelines(self) -> TimelineCollection
```

**Returns:** [TimelineCollection](../../../asposecells.api/timelinecollection/)

### getTransitionEntry() {#gettransitionentry}

Indicates whether the Transition Formula Entry (Lotus compatibility) option is enabled.

```python
def getTransitionEntry(self) -> bool
```

**Returns:** bool

### getTransitionEvaluation() {#gettransitionevaluation}

Indicates whether the Transition Formula Evaluation (Lotus compatibility) option is enabled.

```python
def getTransitionEvaluation(self) -> bool
```

**Returns:** bool

### getType() {#gettype}

Represents worksheet type. See SheetType

```python
def getType(self) -> int
```

**Returns:** int

### getUniqueId() {#getuniqueid}

Gets the unique id, it is same as {15DB5C3C-A5A1-48AF-8F25-3D86AC232D4F}.

```python
def getUniqueId(self) -> str
```

**Returns:** str

### getValidations() {#getvalidations}

Gets the data validation setting collection in the worksheet.

```python
def getValidations(self) -> ValidationCollection
```

**Returns:** [ValidationCollection](../../../asposecells.api/validationcollection/)

### getVerticalPageBreaks() {#getverticalpagebreaks}

Gets the VerticalPageBreakCollection collection.

```python
def getVerticalPageBreaks(self) -> VerticalPageBreakCollection
```

**Returns:** [VerticalPageBreakCollection](../../../asposecells.api/verticalpagebreakcollection/)

### getViewType() {#getviewtype}

Gets the view type. See ViewType

```python
def getViewType(self) -> int
```

**Returns:** int

### getVisibilityType() {#getvisibilitytype}

Indicates the visible state for this sheet. See VisibilityType

```python
def getVisibilityType(self) -> int
```

**Returns:** int

### getWorkbook() {#getworkbook}

Gets the workbook object which contains this sheet.

```python
def getWorkbook(self) -> Workbook
```

**Returns:** [Workbook](../../../asposecells.api/workbook/)

### getZoom() {#getzoom}

Represents the scaling factor in percentage. It should be between 10 and 400.

```python
def getZoom(self) -> int
```

**Returns:** int

### hasAutofilter() {#hasautofilter}

Indicates whether this worksheet has auto filter.

```python
def hasAutofilter(self) -> bool
```

**Returns:** bool

### isGridlinesVisible() {#isgridlinesvisible}

Gets a value indicating whether the gridlines are visible.Default is true.

```python
def isGridlinesVisible(self) -> bool
```

**Returns:** bool

### isOutlineShown() {#isoutlineshown}

Indicates whether to show outline.

```python
def isOutlineShown(self) -> bool
```

**Returns:** bool

### isPageBreakPreview() {#ispagebreakpreview}

Indicates whether the specified worksheet is shown in normal view or page break preview.

```python
def isPageBreakPreview(self) -> bool
```

**Returns:** bool

### isProtected() {#isprotected}

Indicates if the worksheet is protected.

```python
def isProtected(self) -> bool
```

**Returns:** bool

### isRowColumnHeadersVisible() {#isrowcolumnheadersvisible}

Gets a value indicating whether the worksheet will display row and column headers. Default is true.

```python
def isRowColumnHeadersVisible(self) -> bool
```

**Returns:** bool

### isRulerVisible() {#isrulervisible}

Indicates whether the ruler is visible. This property is only applied for page break preview.

```python
def isRulerVisible(self) -> bool
```

**Returns:** bool

### isSelected() {#isselected}

Indicates whether this worksheet is selected when the workbook is opened.

```python
def isSelected(self) -> bool
```

**Returns:** bool

### isVisible() {#isvisible}

Represents if the worksheet is visible.

```python
def isVisible(self) -> bool
```

**Returns:** bool

### moveTo(int) {#moveto}

Moves the sheet to another location in the spreadsheet.

```python
def moveTo(self, index : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | Destination sheet index. |

**Returns:** None

### protect(int) {#protect}

Protects worksheet.

```python
def protect(self, type : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int | ProtectionType. Protection type. |

**Returns:** None

### protect(int, str, str) {#protect_1}

Protects worksheet.

```python
def protect(self, type : int, password : str, oldPassword : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int | ProtectionType. Protection type. |
| password | str | Password. |
| oldPassword | str | If the worksheet is already protected by a password, please supply the old password. |

**Returns:** None

### refreshPivotTables() {#refreshpivottables}

Refreshes all the PivotTables in this Worksheet.

```python
def refreshPivotTables(self) -> None
```

**Returns:** None

### refreshPivotTables(PivotTableRefreshOption) {#refreshpivottables_1}

Refreshes all the PivotTables in this Worksheet.

```python
def refreshPivotTables(self, option : PivotTableRefreshOption) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| option | PivotTableRefreshOption | for refreshing data source of pivot table. |

**Returns:** bool

### removeAllDrawingObjects() {#removealldrawingobjects}

Removes all drawing objects in this worksheet.

```python
def removeAllDrawingObjects(self) -> None
```

**Returns:** None

### removeAutoFilter() {#removeautofilter}

Removes the auto filter of the worksheet.

```python
def removeAutoFilter(self) -> None
```

**Returns:** None

### removeSplit() {#removesplit}

Removes split window.

```python
def removeSplit(self) -> None
```

**Returns:** None

### replace(str, str) {#replace}

Replaces all cells' text with a new string.

```python
def replace(self, oldString : str, newString : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| oldString | str | Old string value. |
| newString | str | New string value. |

**Returns:** int

### selectRange(int, int, int, int, bool) {#selectrange}

Selects a range.

```python
def selectRange(self, startRow : int, startColumn : int, totalRows : int, totalColumns : int, removeOthers : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| startRow | int | The start row. |
| startColumn | int | The start column |
| totalRows | int | The number of rows. |
| totalColumns | int | The number of columns |
| removeOthers | bool | True means removing other selected range and only select this range. |

**Returns:** None

### setActiveCell(str) {#setactivecell}

Sets the active cell in the worksheet.

```python
def setActiveCell(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setBackgroundImage(list[int]) {#setbackgroundimage}

Sets worksheet background image.

```python
def setBackgroundImage(self, value : list[int]) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | list[int] |  |

**Returns:** None

### setCodeName(str) {#setcodename}

Gets worksheet code name.

```python
def setCodeName(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setDisplayRightToLeft(bool) {#setdisplayrighttoleft}

Indicates if the specified worksheet is displayed from right to left instead of from left to right. Default is false.

```python
def setDisplayRightToLeft(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setDisplayZeros(bool) {#setdisplayzeros}

True if zero values are displayed.

```python
def setDisplayZeros(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setFirstVisibleColumn(int) {#setfirstvisiblecolumn}

Represents first visible column index.

```python
def setFirstVisibleColumn(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setFirstVisibleRow(int) {#setfirstvisiblerow}

Represents first visible row index.

```python
def setFirstVisibleRow(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setGridlineColor(Color) {#setgridlinecolor}

Sets the color of gridline

```python
def setGridlineColor(self, value : Color) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Color |  |

**Returns:** None

### setGridlinesVisible(bool) {#setgridlinesvisible}

Sets a value indicating whether the gridlines are visible.Default is true.

```python
def setGridlinesVisible(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setName(str) {#setname}

Sets the name of the worksheet.

```python
def setName(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setOutlineShown(bool) {#setoutlineshown}

Indicates whether to show outline.

```python
def setOutlineShown(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setPageBreakPreview(bool) {#setpagebreakpreview}

Indicates whether the specified worksheet is shown in normal view or page break preview.

```python
def setPageBreakPreview(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setRowColumnHeadersVisible(bool) {#setrowcolumnheadersvisible}

Sets a value indicating whether the worksheet will display row and column headers. Default is true.

```python
def setRowColumnHeadersVisible(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setRulerVisible(bool) {#setrulervisible}

Indicates whether the ruler is visible. This property is only applied for page break preview.

```python
def setRulerVisible(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setSelected(bool) {#setselected}

Indicates whether this worksheet is selected when the workbook is opened.

```python
def setSelected(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setShowDataTypeIcons(bool) {#setshowdatatypeicons}

Indicates whether to show data type icons.

```python
def setShowDataTypeIcons(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setShowFormulas(bool) {#setshowformulas}

Indicates whether to show formulas or their results.

```python
def setShowFormulas(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setTabColor(Color) {#settabcolor}

Represents worksheet tab color.

```python
def setTabColor(self, value : Color) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Color |  |

**Returns:** None

### setTabId(int) {#settabid}

Specifies the internal identifier for the sheet.

```python
def setTabId(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setTransitionEntry(bool) {#settransitionentry}

Indicates whether the Transition Formula Entry (Lotus compatibility) option is enabled.

```python
def setTransitionEntry(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setTransitionEvaluation(bool) {#settransitionevaluation}

Indicates whether the Transition Formula Evaluation (Lotus compatibility) option is enabled.

```python
def setTransitionEvaluation(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setType(int) {#settype}

Represents worksheet type. See SheetType

```python
def setType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setUniqueId(str) {#setuniqueid}

Sets the unique id, it is same as {15DB5C3C-A5A1-48AF-8F25-3D86AC232D4F}.

```python
def setUniqueId(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setViewType(int) {#setviewtype}

Sets the view type. See ViewType

```python
def setViewType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setVisibilityType(int) {#setvisibilitytype}

Indicates the visible state for this sheet. See VisibilityType

```python
def setVisibilityType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setVisible(bool, bool) {#setvisible}

Sets the visible options.

```python
def setVisible(self, isVisible : bool, ignoreError : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| isVisible | bool | Whether the worksheet is visible |
| ignoreError | bool | Whether to ignore error if this option is not valid. |

**Returns:** None

### setVisible(bool) {#setvisible_1}

Represents if the worksheet is visible.

```python
def setVisible(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setZoom(int) {#setzoom}

Represents the scaling factor in percentage. It should be between 10 and 400.

```python
def setZoom(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### split() {#split}

Splits window.

```python
def split(self) -> None
```

**Returns:** None

### startAccessCache(int) {#startaccesscache}

Starts the session that uses caches to access the data in this worksheet.

```python
def startAccessCache(self, opts : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| opts | int | AccessCacheOptions. options of data access |

**Returns:** None

### toString() {#tostring}

Returns a string represents the current Worksheet object.

```python
def toString(self) -> str
```

**Returns:** str

### unFreezePanes() {#unfreezepanes}

Unfreezes panes in the worksheet.

```python
def unFreezePanes(self) -> None
```

**Returns:** None

### unprotect() {#unprotect}

Unprotects worksheet.

```python
def unprotect(self) -> None
```

**Returns:** None

### unprotect(str) {#unprotect_1}

Unprotects worksheet.

```python
def unprotect(self, password : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| password | str | Password |

**Returns:** None

### xmlMapQuery(str, XmlMap) {#xmlmapquery}

:deprecated: Use Worksheet.GetAreasOfXmlMapQuery() method instead.

```python
def xmlMapQuery(self, path : str, xmlMap : XmlMap) -> list[Any]
```

| Parameter | Type | Description |
| --- | --- | --- |
| path | str |  |
| xmlMap | XmlMap |  |

**Returns:** list[Any]

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

