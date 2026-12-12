---
title: "PivotTable Class"
linktitle: "PivotTable"
articleTitle: "PivotTable"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.PivotTable class. Summary description for PivotTable."
type: docs
weight: 5350
url: "/python-java/asposecells.api/pivottable/"
keywords: "PivotTable, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## PivotTable class

Summary description for PivotTable.

```python
class PivotTable
```

## Methods

| Name | Description |
| --- | --- |
| [addCalculatedField](#addcalculatedfield)(str, str, bool) | Adds a calculated field to pivot field. |
| [addCalculatedField](#addcalculatedfield_1)(str, str) | Adds a calculated field to pivot field and drag it to data area. |
| [addFieldToArea](#addfieldtoarea)(int, str) | Adds the field to the specific area. |
| [addFieldToArea](#addfieldtoarea_1)(int, int) | Adds the field to the specific area. |
| [addFieldToArea](#addfieldtoarea_2)(int, PivotField) | Adds the field to the specific area. |
| [calculateData](#calculatedata)() | Calculates data of pivottable to cells. |
| [calculateData](#calculatedata_1)(PivotTableCalculateOption) | Calculates pivot table with options. |
| [calculateRange](#calculaterange)() | Calculates pivottable's range. |
| [changeDataSource](#changedatasource)(list[str]) | Change data source of the pivot table. |
| [clearAll](#clearall)() | Remove all fields from regions. |
| [clearData](#cleardata)() | Clear data and formatting of PivotTable view. |
| [clearFilters](#clearfilters)() | Clears all filters of this pivot table. |
| [copyStyle](#copystyle)(PivotTable) | Copies named style from another pivot table. |
| [dispose](#dispose)() | Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources. |
| [exportViewToJson](#exportviewtojson)(PivotViewToJsonOptions) | Exports pivot view as JSON. |
| [fields](#fields)(int) | :deprecated: Use PivotField.GetFields(PivotFieldType) method instead. |
| [format](#format)(PivotArea, Style) | Formats selected area of the PivotTable. |
| [format](#format_1)(CellArea, Style) | Formats selected area of the PivotTable. |
| [format](#format_2)(int, int, Style) | Formats the cell in the pivottable area |
| [formatAll](#formatall)(Style) | Format all the cell in the pivottable area |
| [formatRow](#formatrow)(int, Style) | Format the row data in the pivottable area |
| [getAllowMultipleFiltersPerField](#getallowmultiplefiltersperfield)() | Specifies a boolean value that indicates whether the fields of a PivotTable can have multiple filters set on them. |
| [getAltTextDescription](#getalttextdescription)() | Gets the description of the alt text. |
| [getAltTextTitle](#getalttexttitle)() | Gets the title of the alter text. |
| [getAutoFormatType](#getautoformattype)() | Gets the auto format type of PivotTable. See PivotTableAutoFormatType |
| [getAutofitColumnWidthOnUpdate](#getautofitcolumnwidthonupdate)() | Indicates whether to autofit column width on update |
| [getBaseFields](#getbasefields)() | Returns all base pivot fields in the PivotTable. |
| [getButtonArea](#getbuttonarea)(int) | Gets the area contains field button. |
| [getCellByDisplayName](#getcellbydisplayname)(str) | Gets the Cell object by the display name of PivotField. |
| [getChildren](#getchildren)() | :deprecated: Use PivotTable.GetDependentPivotTables() method instead. |
| [getColumnFields](#getcolumnfields)() | Returns a PivotFields object that are currently shown as column fields. |
| [getColumnGrand](#getcolumngrand)() | :deprecated: Use PivotTable.ShowColumnGrandTotals property instead. |
| [getColumnHeaderCaption](#getcolumnheadercaption)() | Gets the custom Caption of the Column Header of the PivotTable. |
| [getColumnRange](#getcolumnrange)() | Returns a CellArea object that represents the range that contains the column area in the PivotTable report. Read-only. |
| [getConditionalFormats](#getconditionalformats)() | Gets the conditional formats of the pivot table. |
| [getCustomListSort](#getcustomlistsort)() | Indicates whether consider built-in custom list when sort data |
| [getDataBodyRange](#getdatabodyrange)() | Returns a CellArea object that represents the range that contains the data area in the list between the header row and the insert row. Read-only. |
| [getDataField](#getdatafield)() | :deprecated: Use PivotTable.ValuesField property instead. |
| [getDataFieldHeaderName](#getdatafieldheadername)() | Gets the name of the value area field header in the PivotTable. |
| [getDataFields](#getdatafields)() | Gets a PivotFieldCollection that represents all the data fields in a PivotTable. |
| [getDataSource](#getdatasource)() | Gets the data source of the pivot table. |
| [getDependentPivotTables](#getdependentpivottables)() | Gets all PivotTables that use this PivotTable as their data source. |
| [getDisplayErrorString](#getdisplayerrorstring)() | Indicates whether the PivotTable report displays a custom string in cells that contain errors. |
| [getDisplayImmediateItems](#getdisplayimmediateitems)() | Indicates whether items in the row and column areas are visible when the data area of the PivotTable is empty. The default value is true. |
| [getDisplayNullString](#getdisplaynullstring)() | Indicates whether the PivotTable report displays a custom string if the value is null. |
| [getEnableDataValueEditing](#getenabledatavalueediting)() | Specifies a boolean value that indicates whether the user is allowed to edit the cells in the data area of the pivottable. The default value is false. |
| [getEnableDrilldown](#getenabledrilldown)() | Indicates whether drilldown is enabled. |
| [getEnableFieldDialog](#getenablefielddialog)() | Indicates whether the PivotTable Field dialog box is available when the user double-clicks the PivotTable field. |
| [getEnableFieldList](#getenablefieldlist)() | Indicates whether the field list for the PivotTable is available on the view of Excel. |
| [getEnableWizard](#getenablewizard)() | Indicates whether the PivotTable Wizard is available. |
| [getErrorString](#geterrorstring)() | Gets the string displayed in cells that contain errors when the DisplayErrorString property is true.The default value is an empty string. |
| [getExternalConnectionDataSource](#getexternalconnectiondatasource)() | :deprecated: Use PivotTable.GetSourceDataConnections() method instead. |
| [getFieldListSortAscending](#getfieldlistsortascending)() | Indicates whether fields in the PivotTable are sorted in non-default order in the field list. |
| [getFields](#getfields)(int) | Gets the specific pivot field list by the region. |
| [getFilterArea](#getfilterarea)() | Gets the area of filter region. |
| [getGrandTotalName](#getgrandtotalname)() | Returns the label that is displayed in the grand total column or row heading. The default value is the string "Grand Total". |
| [getHorizontalBreaks](#gethorizontalbreaks)() | :deprecated: Use ivotTable.GetHorizontalPageBreaks() method instead. |
| [getHorizontalPageBreaks](#gethorizontalpagebreaks)() | Gets horizontal page breaks of this pivot table. |
| [getIndent](#getindent)() | Specifies the indentation increment for compact axis and can be used to set the Report Layout to Compact Form. |
| [getItemPrintTitles](#getitemprinttitles)() | :deprecated: Use PivotTable.RepeatItemsOnEachPrintedPage property instead. |
| [getManualUpdate](#getmanualupdate)() | Indicates whether the PivotTable report is recalculated only at the user's request. |
| [getMergeLabels](#getmergelabels)() | Gets whether to merge row/column field labels that span multiple cells. |
| [getMissingItemsLimit](#getmissingitemslimit)() | :deprecated: Use PivotCache.MissingItemsLimit propery instead. |
| [getName](#getname)() | Gets the name of the PivotTable |
| [getNamesOfSourceDataConnections](#getnamesofsourcedataconnections)() | Gets the names of external source data connections. |
| [getNullString](#getnullstring)() | Gets the string displayed in cells that contain null values when the DisplayNullString property is true.The default value is an empty string. |
| [getPageFieldOrder](#getpagefieldorder)() | Gets the order in which page fields are added to the PivotTable report's layout. See PrintOrderType |
| [getPageFieldWrapCount](#getpagefieldwrapcount)() | Gets the number of page fields in each column or row in the PivotTable report. |
| [getPageFields](#getpagefields)() | Returns a PivotFieldCollection that are currently shown as page fields. |
| [getPivotCache](#getpivotcache)() | Gets the data source. |
| [getPivotFilters](#getpivotfilters)() | Returns all filters in the pivot table. |
| [getPivotFormatConditions](#getpivotformatconditions)() | :deprecated: Use PivotTable.ConditionalFormats property instead. |
| [getPivotFormats](#getpivotformats)() | Gets all cell formats applied to this pivot table. |
| [getPivotTableStyle](#getpivottablestyle)() | Gets TableStyle settings of this pivot table. |
| [getPivotTableStyleName](#getpivottablestylename)() | Gets style name of the pivot table. |
| [getPivotTableStyleType](#getpivottablestyletype)() | Gets the built-in pivot table style. See PivotTableStyleType |
| [getPivotTablesWithSamePivotCache](#getpivottableswithsamepivotcache)() | Gets all pivot tables with same pivot cache. |
| [getPreserveCellFormattingOnUpdate](#getpreservecellformattingonupdate)() | Indicates whether to preserve cell formatting (PivotTableFormat) when the pivot table is refreshed or recalculated. |
| [getPreserveFormatting](#getpreserveformatting)() | :deprecated: Use PivotTable.PreserveCellFormattingOnUpdate property instead. |
| [getPrintDrill](#getprintdrill)() | Specifies a boolean value that indicates whether drill indicators should be printed. Print expand/collapse buttons when displayed on pivottable. |
| [getPrintTitles](#getprinttitles)() | Indicates whether the print titles for the worksheet are set based on the PivotTable report. The default value is false. |
| [getRefreshDataOnOpeningFile](#getrefreshdataonopeningfile)() | Indicates whether Refresh Data when Opening File. |
| [getRefreshDate](#getrefreshdate)() | Gets the last date time when the PivotTable was refreshed. |
| [getRefreshedByWho](#getrefreshedbywho)() | Gets the name of the last user who refreshed this PivotTable |
| [getRepeatItemsOnEachPrintedPage](#getrepeatitemsoneachprintedpage)() | Indicates whether captions of pivot item on the row area are repeated on each printed page for pivot fields in tabular form. |
| [getRowFields](#getrowfields)() | Returns a PivotFieldCollection that are currently shown as row fields. |
| [getRowGrand](#getrowgrand)() | :deprecated: Use PivotTable.ShowRowGrandTotals property instead. |
| [getRowHeaderCaption](#getrowheadercaption)() | Gets custom caption of the Row Header in this PivotTable. |
| [getRowRange](#getrowrange)() | Returns a CellArea object that represents the range that contains the row area in the PivotTable report. Read-only. |
| [getSaveData](#getsavedata)() | Indicates whether data for the PivotTable report is saved with the workbook. |
| [getShowColumnGrandTotals](#getshowcolumngrandtotals)() | Indicates whether to show grand totals for columns of this pivot table. |
| [getShowDataTips](#getshowdatatips)() | Indicates whether tooltips should be displayed for PivotTable data cells. |
| [getShowDrill](#getshowdrill)() | Gets whether showing expand/collapse buttons. |
| [getShowEmptyCol](#getshowemptycol)() | Indicates whether to include empty columns in the table |
| [getShowEmptyRow](#getshowemptyrow)() | Indicates whether to include empty rows in the table. |
| [getShowHeaders](#getshowheaders)() | Whether to show data field captions and pivot field captions on the row axis and the column axis in the PivotTable view. |
| [getShowMemberPropertyTips](#getshowmemberpropertytips)() | Specifies a boolean value that indicates whether member property information should be omitted from PivotTable tooltips. |
| [getShowPivotStyleColumnHeader](#getshowpivotstylecolumnheader)() | Indicates whether the column header in the pivot table should have the style applied. |
| [getShowPivotStyleColumnStripes](#getshowpivotstylecolumnstripes)() | Indicates whether stripe formatting is applied for column. |
| [getShowPivotStyleLastColumn](#getshowpivotstylelastcolumn)() | Indicates whether the column formatting is applied. |
| [getShowPivotStyleRowHeader](#getshowpivotstylerowheader)() | Indicates whether the row header in the pivot table should have the style applied. |
| [getShowPivotStyleRowStripes](#getshowpivotstylerowstripes)() | Indicates whether row stripe formatting is applied. |
| [getShowRowGrandTotals](#getshowrowgrandtotals)() | Indicates whether to show grand totals for rows of the pivot table. |
| [getShowRowHeaderCaption](#getshowrowheadercaption)() | :deprecated: Use PivotTable.ShowHeaders property instead. |
| [getShowValuesRow](#getshowvaluesrow)() | Indicates whether showing values row. |
| [getSource](#getsource)() | Get the data source of this pivot table. |
| [getSource](#getsource_1)(bool) | Get the data source of this pivot table. |
| [getSourceDataConnections](#getsourcedataconnections)() | Gets the external connection data sources. |
| [getSourceType](#getsourcetype)() | Gets the data source type of the pivot table. See PivotTableSourceType |
| [getSubtotalHiddenPageItems](#getsubtotalhiddenpageitems)() | Indicates whether hidden page field items in the PivotTable report are included in row and column subtotals, block totals, and grand totals. The default value is False. |
| [getTableRange1](#gettablerange1)() | Returns a CellArea object that represents the range containing the entire PivotTable report, but doesn't include page fields. Read-only. |
| [getTableRange2](#gettablerange2)() | Returns a CellArea object that represents the range containing the entire PivotTable report, includes page fields. Read-only. |
| [getTag](#gettag)() | Gets a user-defined string that is associated with this PivotTable view. |
| [getTopRightArea](#gettoprightarea)() | Represents the blank area at the top-right of the PivotTable (top-left for RTL sheets). |
| [getValuesField](#getvaluesfield)() | Gets a PivotField object that represents all the data fields in a PivotTable. Read-only. It would only be created when there are two or more data fields in the Data region. Defaultly it is in row region. You can drag it to the row/column region with PivotTable.AddFieldToArea() method . |
| [hasBlankRows](#hasblankrows)() | :deprecated: Use PivotField.InsertBlankRow property instead. |
| [isAutoFormat](#isautoformat)() | Indicates whether the PivotTable report is automatically formatted. Checkbox "autoformat table " which is in pivottable option for Excel 2003 |
| [isExcel2003Compatible](#isexcel2003compatible)() | Specifies whether the PivotTable is compatible for Excel2003 when refreshing PivotTable, if true, a string must be less than or equal to 255 characters, so if the string is greater than 255 characters, it will be truncated. if false, a string will not have the aforementioned restriction. The default value is true. |
| [isGridDropZones](#isgriddropzones)() | Indicates whether the PivotTable report displays classic pivottable layout. (enables dragging fields in the grid) |
| [isMultipleFieldFilters](#ismultiplefieldfilters)() | :deprecated: Use PivotTable.AllowMultipleFiltersPerField property instead. |
| [isSelected](#isselected)() | Indicates whether this PivotTable is selected. |
| [move](#move)(int, int) | :deprecated: Use PivotTable.MoveTo() method instead. |
| [move](#move_1)(str) | :deprecated: Use PivotTable.MoveTo() method instead. |
| [moveItem](#moveitem)(int, list[str], bool, int) | Move one item up or down. |
| [moveTo](#moveto)(int, int) | Moves the PivotTable to a different location in the worksheet. |
| [moveTo](#moveto_1)(int, int, int) | Moves the PivotTable to a different location in the worksheet. |
| [moveTo](#moveto_2)(str) | Moves the PivotTable to a different location in the worksheet. |
| [refresh](#refresh)(PivotTableRefreshOption) | Refresh PivotTable.getPivotCache() from data source and calculate data and style for pivot view. |
| [refresh](#refresh_1)() | Refresh PivotTable.getPivotCache() from data source and calculate data and style for pivot view. |
| [refreshData](#refreshdata)() | :deprecated: Use PivotCache.Refresh() method instead. |
| [refreshData](#refreshdata_1)(PivotTableRefreshOption) | :deprecated: Use PivotCache.Refresh() method instead. |
| [removeField](#removefield)(int, str) | Removes a field from specific field area |
| [removeField](#removefield_1)(int, int) | Removes a field from specific pivot region. |
| [removeField](#removefield_2)(int, PivotField) | Remove field from specific field area |
| [selectArea](#selectarea)(CellArea) | Select an area of pivot table view. |
| [setAllowMultipleFiltersPerField](#setallowmultiplefiltersperfield)(bool) | Specifies a boolean value that indicates whether the fields of a PivotTable can have multiple filters set on them. |
| [setAltTextDescription](#setalttextdescription)(str) | Gets the description of the alt text. |
| [setAltTextTitle](#setalttexttitle)(str) | Sets the title of the alter text. |
| [setAutoFormat](#setautoformat)(bool) | Indicates whether the PivotTable report is automatically formatted. Checkbox "autoformat table " which is in pivottable option for Excel 2003 |
| [setAutoFormatType](#setautoformattype)(int) | Sets the auto format type of PivotTable. See PivotTableAutoFormatType |
| [setAutofitColumnWidthOnUpdate](#setautofitcolumnwidthonupdate)(bool) | Indicates whether to autofit column width on update |
| [setColumnGrand](#setcolumngrand)(bool) | :deprecated: Use PivotTable.ShowColumnGrandTotals property instead. |
| [setColumnHeaderCaption](#setcolumnheadercaption)(str) | Sets the custom Caption of the Column Header of the PivotTable. |
| [setCustomListSort](#setcustomlistsort)(bool) | Indicates whether consider built-in custom list when sort data |
| [setDataFieldHeaderName](#setdatafieldheadername)(str) | Sets the name of the value area field header in the PivotTable. |
| [setDataSource](#setdatasource)(list[str]) | Sets the data source of the pivot table. |
| [setDisplayErrorString](#setdisplayerrorstring)(bool) | Indicates whether the PivotTable report displays a custom string in cells that contain errors. |
| [setDisplayImmediateItems](#setdisplayimmediateitems)(bool) | Indicates whether items in the row and column areas are visible when the data area of the PivotTable is empty. The default value is true. |
| [setDisplayNullString](#setdisplaynullstring)(bool) | Indicates whether the PivotTable report displays a custom string if the value is null. |
| [setEnableDataValueEditing](#setenabledatavalueediting)(bool) | Specifies a boolean value that indicates whether the user is allowed to edit the cells in the data area of the pivottable. The default value is false. |
| [setEnableDrilldown](#setenabledrilldown)(bool) | Indicates whether drilldown is enabled. |
| [setEnableFieldDialog](#setenablefielddialog)(bool) | Indicates whether the PivotTable Field dialog box is available when the user double-clicks the PivotTable field. |
| [setEnableFieldList](#setenablefieldlist)(bool) | Indicates whether the field list for the PivotTable is available on the view of Excel. |
| [setEnableWizard](#setenablewizard)(bool) | Indicates whether the PivotTable Wizard is available. |
| [setErrorString](#seterrorstring)(str) | Gets the string displayed in cells that contain errors when the DisplayErrorString property is true.The default value is an empty string. |
| [setExcel2003Compatible](#setexcel2003compatible)(bool) | Specifies whether the PivotTable is compatible for Excel2003 when refreshing PivotTable, if true, a string must be less than or equal to 255 characters, so if the string is greater than 255 characters, it will be truncated. if false, a string will not have the aforementioned restriction. The default value is true. |
| [setFieldListSortAscending](#setfieldlistsortascending)(bool) | Indicates whether fields in the PivotTable are sorted in non-default order in the field list. |
| [setGrandTotalName](#setgrandtotalname)(str) | Returns the label that is displayed in the grand total column or row heading. The default value is the string "Grand Total". |
| [setGridDropZones](#setgriddropzones)(bool) | Indicates whether the PivotTable report displays classic pivottable layout. (enables dragging fields in the grid) |
| [setHasBlankRows](#sethasblankrows)(bool) | :deprecated: Use PivotField.InsertBlankRow property instead. |
| [setIndent](#setindent)(int) | Specifies the indentation increment for compact axis and can be used to set the Report Layout to Compact Form. |
| [setItemPrintTitles](#setitemprinttitles)(bool) | :deprecated: Use PivotTable.RepeatItemsOnEachPrintedPage property instead. |
| [setManualUpdate](#setmanualupdate)(bool) | Indicates whether the PivotTable report is recalculated only at the user's request. |
| [setMergeLabels](#setmergelabels)(bool) | Sets whether to merge row/column field labels that span multiple cells. |
| [setMissingItemsLimit](#setmissingitemslimit)(int) | :deprecated: Use PivotCache.MissingItemsLimit propery instead. |
| [setMultipleFieldFilters](#setmultiplefieldfilters)(bool) | :deprecated: Use PivotTable.AllowMultipleFiltersPerField property instead. |
| [setName](#setname)(str) | Gets the name of the PivotTable |
| [setNullString](#setnullstring)(str) | Gets the string displayed in cells that contain null values when the DisplayNullString property is true.The default value is an empty string. |
| [setPageFieldOrder](#setpagefieldorder)(int) | Sets the order in which page fields are added to the PivotTable report's layout. See PrintOrderType |
| [setPageFieldWrapCount](#setpagefieldwrapcount)(int) | Gets the number of page fields in each column or row in the PivotTable report. |
| [setPivotTableStyle](#setpivottablestyle)(TableStyle) | Gets TableStyle settings of this pivot table. |
| [setPivotTableStyleName](#setpivottablestylename)(str) | Sets style name of the pivot table. |
| [setPivotTableStyleType](#setpivottablestyletype)(int) | Sets the built-in pivot table style. See PivotTableStyleType |
| [setPreserveCellFormattingOnUpdate](#setpreservecellformattingonupdate)(bool) | Indicates whether to preserve cell formatting (PivotTableFormat) when the pivot table is refreshed or recalculated. |
| [setPreserveFormatting](#setpreserveformatting)(bool) | :deprecated: Use PivotTable.PreserveCellFormattingOnUpdate property instead. |
| [setPrintDrill](#setprintdrill)(bool) | Specifies a boolean value that indicates whether drill indicators should be printed. Print expand/collapse buttons when displayed on pivottable. |
| [setPrintTitles](#setprinttitles)(bool) | Indicates whether the print titles for the worksheet are set based on the PivotTable report. The default value is false. |
| [setRefreshDataOnOpeningFile](#setrefreshdataonopeningfile)(bool) | Indicates whether Refresh Data when Opening File. |
| [setRepeatItemsOnEachPrintedPage](#setrepeatitemsoneachprintedpage)(bool) | Indicates whether captions of pivot item on the row area are repeated on each printed page for pivot fields in tabular form. |
| [setRowGrand](#setrowgrand)(bool) | :deprecated: Use PivotTable.ShowRowGrandTotals property instead. |
| [setRowHeaderCaption](#setrowheadercaption)(str) | Sets custom caption of the Row Header in this PivotTable. |
| [setSaveData](#setsavedata)(bool) | Indicates whether data for the PivotTable report is saved with the workbook. |
| [setSelected](#setselected)(bool) | Indicates whether this PivotTable is selected. |
| [setShowColumnGrandTotals](#setshowcolumngrandtotals)(bool) | Indicates whether to show grand totals for columns of this pivot table. |
| [setShowDataTips](#setshowdatatips)(bool) | Indicates whether tooltips should be displayed for PivotTable data cells. |
| [setShowDrill](#setshowdrill)(bool) | Sets whether showing expand/collapse buttons. |
| [setShowEmptyCol](#setshowemptycol)(bool) | Indicates whether to include empty columns in the table |
| [setShowEmptyRow](#setshowemptyrow)(bool) | Indicates whether to include empty rows in the table. |
| [setShowHeaders](#setshowheaders)(bool) | Whether to show data field captions and pivot field captions on the row axis and the column axis in the PivotTable view. |
| [setShowMemberPropertyTips](#setshowmemberpropertytips)(bool) | Specifies a boolean value that indicates whether member property information should be omitted from PivotTable tooltips. |
| [setShowPivotStyleColumnHeader](#setshowpivotstylecolumnheader)(bool) | Indicates whether the column header in the pivot table should have the style applied. |
| [setShowPivotStyleColumnStripes](#setshowpivotstylecolumnstripes)(bool) | Indicates whether stripe formatting is applied for column. |
| [setShowPivotStyleLastColumn](#setshowpivotstylelastcolumn)(bool) | Indicates whether the column formatting is applied. |
| [setShowPivotStyleRowHeader](#setshowpivotstylerowheader)(bool) | Indicates whether the row header in the pivot table should have the style applied. |
| [setShowPivotStyleRowStripes](#setshowpivotstylerowstripes)(bool) | Indicates whether row stripe formatting is applied. |
| [setShowRowGrandTotals](#setshowrowgrandtotals)(bool) | Indicates whether to show grand totals for rows of the pivot table. |
| [setShowRowHeaderCaption](#setshowrowheadercaption)(bool) | :deprecated: Use PivotTable.ShowHeaders property instead. |
| [setShowValuesRow](#setshowvaluesrow)(bool) | Indicates whether showing values row. |
| [setSubtotalHiddenPageItems](#setsubtotalhiddenpageitems)(bool) | Indicates whether hidden page field items in the PivotTable report are included in row and column subtotals, block totals, and grand totals. The default value is False. |
| [setTag](#settag)(str) | Sets a user-defined string that is associated with this PivotTable view. |
| [showDetail](#showdetail)(int, int, bool, int, int) | Show the detail of one item in the data region to a new Table. |
| [showInCompactForm](#showincompactform)() | Layouts the PivotTable view in compact form. |
| [showInOutlineForm](#showinoutlineform)() | Layouts the PivotTable in outline form. |
| [showInTabularForm](#showintabularform)() | Layouts the PivotTable in tabular form. |
| [showReportFilterPage](#showreportfilterpage)(PivotField) | Show all the report filter pages according to PivotField, the PivotField must be located in the PageFields. |
| [showReportFilterPageByIndex](#showreportfilterpagebyindex)(int) | Show all the report filter pages according to the position index in the PageFields |
| [showReportFilterPageByName](#showreportfilterpagebyname)(str) | Show all the report filter pages according to PivotField's name, the PivotField must be located in the PageFields. |

### addCalculatedField(str, str, bool) {#addcalculatedfield}

Adds a calculated field to pivot field.

```python
def addCalculatedField(self, name : str, formula : str, dragToDataArea : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | The name of the calculated field |
| formula | str | The formula of the calculated field. |
| dragToDataArea | bool | True,drag this field to data area immediately |

**Returns:** None

### addCalculatedField(str, str) {#addcalculatedfield_1}

Adds a calculated field to pivot field and drag it to data area.

```python
def addCalculatedField(self, name : str, formula : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | The name of the calculated field |
| formula | str | The formula of the calculated field. |

**Returns:** None

### addFieldToArea(int, str) {#addfieldtoarea}

Adds the field to the specific area.

```python
def addFieldToArea(self, fieldType : int, fieldName : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| fieldType | int | PivotFieldType. The fields area type. |
| fieldName | str | The name in the base fields. |

**Returns:** The field position in the specific fields.If there is no field named as it, return -1.

### addFieldToArea(int, int) {#addfieldtoarea_1}

Adds the field to the specific area.

```python
def addFieldToArea(self, fieldType : int, baseFieldIndex : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| fieldType | int | PivotFieldType. The fields area type. |
| baseFieldIndex | int | The index in the base fields. |

**Returns:** The field position in the specific fields.

### addFieldToArea(int, PivotField) {#addfieldtoarea_2}

Adds the field to the specific area.

```python
def addFieldToArea(self, fieldType : int, pivotField : PivotField) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| fieldType | int | PivotFieldType. the fields area type. |
| pivotField | PivotField | the field in the base fields. |

**Returns:** the field position in the specific fields.

### calculateData() {#calculatedata}

Calculates data of pivottable to cells.

```python
def calculateData(self) -> None
```

**Returns:** None

### calculateData(PivotTableCalculateOption) {#calculatedata_1}

Calculates pivot table with options.

```python
def calculateData(self, option : PivotTableCalculateOption) -> list[PivotTable]
```

| Parameter | Type | Description |
| --- | --- | --- |
| option | PivotTableCalculateOption | The options for calculating the pivot table |

**Returns:** Returns all pivot tables which have been calculated. If PivotTableCalculateOption.getRefreshData() is true,all pivot tables based on same pivot cache will be calculated together.

### calculateRange() {#calculaterange}

Calculates pivottable's range.

```python
def calculateRange(self) -> None
```

**Returns:** None

### changeDataSource(list[str]) {#changedatasource}

Change data source of the pivot table.

```python
def changeDataSource(self, source : list[str]) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| source | list[str] |  |

**Returns:** None

### clearAll() {#clearall}

Remove all fields from regions.

```python
def clearAll(self) -> None
```

**Returns:** None

### clearData() {#cleardata}

Clear data and formatting of PivotTable view.

```python
def clearData(self) -> None
```

**Returns:** None

### clearFilters() {#clearfilters}

Clears all filters of this pivot table.

```python
def clearFilters(self) -> None
```

**Returns:** None

### copyStyle(PivotTable) {#copystyle}

Copies named style from another pivot table.

```python
def copyStyle(self, pivotTable : PivotTable) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| pivotTable | PivotTable | Source pivot table. |

**Returns:** None

### dispose() {#dispose}

Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources.

```python
def dispose(self) -> None
```

**Returns:** None

### exportViewToJson(PivotViewToJsonOptions) {#exportviewtojson}

Exports pivot view as JSON.

```python
def exportViewToJson(self, options : PivotViewToJsonOptions) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| options | PivotViewToJsonOptions |  |

**Returns:** str

### fields(int) {#fields}

:deprecated: Use PivotField.GetFields(PivotFieldType) method instead.

```python
def fields(self, fieldType : int) -> PivotFieldCollection
```

| Parameter | Type | Description |
| --- | --- | --- |
| fieldType | int |  |

**Returns:** [PivotFieldCollection](../../../asposecells.api/pivotfieldcollection/)

### format(PivotArea, Style) {#format}

Formats selected area of the PivotTable.

```python
def format(self, pivotArea : PivotArea, style : Style) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| pivotArea | PivotArea | The selected pivot view area. |
| style | Style | The formatted setting. |

**Returns:** None

### format(CellArea, Style) {#format_1}

Formats selected area of the PivotTable.

```python
def format(self, ca : CellArea, style : Style) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| ca | CellArea | The range of the cells. |
| style | Style | The style |

**Returns:** None

### format(int, int, Style) {#format_2}

Formats the cell in the pivottable area

```python
def format(self, row : int, column : int, style : Style) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | Row Index of the cell |
| column | int | Column index of the cell |
| style | Style | Style which is to format the cell |

**Returns:** None

### formatAll(Style) {#formatall}

Format all the cell in the pivottable area

```python
def formatAll(self, style : Style) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| style | Style | Style which is to format |

**Returns:** None

### formatRow(int, Style) {#formatrow}

Format the row data in the pivottable area

```python
def formatRow(self, row : int, style : Style) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | Row Index of the Row object |
| style | Style | Style which is to format |

**Returns:** None

### getAllowMultipleFiltersPerField() {#getallowmultiplefiltersperfield}

Specifies a boolean value that indicates whether the fields of a PivotTable can have multiple filters set on them.

```python
def getAllowMultipleFiltersPerField(self) -> bool
```

**Returns:** bool

### getAltTextDescription() {#getalttextdescription}

Gets the description of the alt text.

```python
def getAltTextDescription(self) -> str
```

**Returns:** str

### getAltTextTitle() {#getalttexttitle}

Gets the title of the alter text.

```python
def getAltTextTitle(self) -> str
```

**Returns:** str

### getAutoFormatType() {#getautoformattype}

Gets the auto format type of PivotTable. See PivotTableAutoFormatType

```python
def getAutoFormatType(self) -> int
```

**Returns:** int

### getAutofitColumnWidthOnUpdate() {#getautofitcolumnwidthonupdate}

Indicates whether to autofit column width on update

```python
def getAutofitColumnWidthOnUpdate(self) -> bool
```

**Returns:** bool

### getBaseFields() {#getbasefields}

Returns all base pivot fields in the PivotTable.

```python
def getBaseFields(self) -> PivotFieldCollection
```

**Returns:** [PivotFieldCollection](../../../asposecells.api/pivotfieldcollection/)

### getButtonArea(int) {#getbuttonarea}

Gets the area contains field button.

```python
def getButtonArea(self, axisType : int) -> CellArea
```

| Parameter | Type | Description |
| --- | --- | --- |
| axisType | int | PivotFieldType. The region type. |

**Returns:** [CellArea](../../../asposecells.api/cellarea/)

### getCellByDisplayName(str) {#getcellbydisplayname}

Gets the Cell object by the display name of PivotField.

```python
def getCellByDisplayName(self, displayName : str) -> Cell
```

| Parameter | Type | Description |
| --- | --- | --- |
| displayName | str | the DisplayName of PivotField |

**Returns:** the Cell object

### getChildren() {#getchildren}

:deprecated: Use PivotTable.GetDependentPivotTables() method instead.

```python
def getChildren(self) -> list[PivotTable]
```

**Returns:** list[PivotTable]

### getColumnFields() {#getcolumnfields}

Returns a PivotFields object that are currently shown as column fields.

```python
def getColumnFields(self) -> PivotFieldCollection
```

**Returns:** [PivotFieldCollection](../../../asposecells.api/pivotfieldcollection/)

### getColumnGrand() {#getcolumngrand}

:deprecated: Use PivotTable.ShowColumnGrandTotals property instead.

```python
def getColumnGrand(self) -> bool
```

**Returns:** bool

### getColumnHeaderCaption() {#getcolumnheadercaption}

Gets the custom Caption of the Column Header of the PivotTable.

```python
def getColumnHeaderCaption(self) -> str
```

**Returns:** str

### getColumnRange() {#getcolumnrange}

Returns a CellArea object that represents the range that contains the column area in the PivotTable report. Read-only.

```python
def getColumnRange(self) -> CellArea
```

**Returns:** [CellArea](../../../asposecells.api/cellarea/)

### getConditionalFormats() {#getconditionalformats}

Gets the conditional formats of the pivot table.

```python
def getConditionalFormats(self) -> PivotConditionalFormatCollection
```

**Returns:** [PivotConditionalFormatCollection](../../../asposecells.api/pivotconditionalformatcollection/)

### getCustomListSort() {#getcustomlistsort}

Indicates whether consider built-in custom list when sort data

```python
def getCustomListSort(self) -> bool
```

**Returns:** bool

### getDataBodyRange() {#getdatabodyrange}

Returns a CellArea object that represents the range that contains the data area in the list between the header row and the insert row. Read-only.

```python
def getDataBodyRange(self) -> CellArea
```

**Returns:** [CellArea](../../../asposecells.api/cellarea/)

### getDataField() {#getdatafield}

:deprecated: Use PivotTable.ValuesField property instead.

```python
def getDataField(self) -> PivotField
```

**Returns:** [PivotField](../../../asposecells.api/pivotfield/)

### getDataFieldHeaderName() {#getdatafieldheadername}

Gets the name of the value area field header in the PivotTable.

```python
def getDataFieldHeaderName(self) -> str
```

**Returns:** str

### getDataFields() {#getdatafields}

Gets a PivotFieldCollection that represents all the data fields in a PivotTable.

```python
def getDataFields(self) -> PivotFieldCollection
```

**Returns:** [PivotFieldCollection](../../../asposecells.api/pivotfieldcollection/)

### getDataSource() {#getdatasource}

Gets the data source of the pivot table.

```python
def getDataSource(self) -> list[str]
```

**Returns:** list[str]

### getDependentPivotTables() {#getdependentpivottables}

Gets all PivotTables that use this PivotTable as their data source.

```python
def getDependentPivotTables(self) -> list[PivotTable]
```

**Returns:** list[PivotTable]

### getDisplayErrorString() {#getdisplayerrorstring}

Indicates whether the PivotTable report displays a custom string in cells that contain errors.

```python
def getDisplayErrorString(self) -> bool
```

**Returns:** bool

### getDisplayImmediateItems() {#getdisplayimmediateitems}

Indicates whether items in the row and column areas are visible when the data area of the PivotTable is empty. The default value is true.

```python
def getDisplayImmediateItems(self) -> bool
```

**Returns:** bool

### getDisplayNullString() {#getdisplaynullstring}

Indicates whether the PivotTable report displays a custom string if the value is null.

```python
def getDisplayNullString(self) -> bool
```

**Returns:** bool

### getEnableDataValueEditing() {#getenabledatavalueediting}

Specifies a boolean value that indicates whether the user is allowed to edit the cells in the data area of the pivottable. The default value is false.

```python
def getEnableDataValueEditing(self) -> bool
```

**Returns:** bool

### getEnableDrilldown() {#getenabledrilldown}

Indicates whether drilldown is enabled.

```python
def getEnableDrilldown(self) -> bool
```

**Returns:** bool

### getEnableFieldDialog() {#getenablefielddialog}

Indicates whether the PivotTable Field dialog box is available when the user double-clicks the PivotTable field.

```python
def getEnableFieldDialog(self) -> bool
```

**Returns:** bool

### getEnableFieldList() {#getenablefieldlist}

Indicates whether the field list for the PivotTable is available on the view of Excel.

```python
def getEnableFieldList(self) -> bool
```

**Returns:** bool

### getEnableWizard() {#getenablewizard}

Indicates whether the PivotTable Wizard is available.

```python
def getEnableWizard(self) -> bool
```

**Returns:** bool

### getErrorString() {#geterrorstring}

Gets the string displayed in cells that contain errors when the DisplayErrorString property is true.The default value is an empty string.

```python
def getErrorString(self) -> str
```

**Returns:** str

### getExternalConnectionDataSource() {#getexternalconnectiondatasource}

:deprecated: Use PivotTable.GetSourceDataConnections() method instead.

```python
def getExternalConnectionDataSource(self) -> ExternalConnection
```

**Returns:** [ExternalConnection](../../../asposecells.api/externalconnection/)

### getFieldListSortAscending() {#getfieldlistsortascending}

Indicates whether fields in the PivotTable are sorted in non-default order in the field list.

```python
def getFieldListSortAscending(self) -> bool
```

**Returns:** bool

### getFields(int) {#getfields}

Gets the specific pivot field list by the region.

```python
def getFields(self, fieldType : int) -> PivotFieldCollection
```

| Parameter | Type | Description |
| --- | --- | --- |
| fieldType | int | PivotFieldType. the region type. |

**Returns:** the specific pivot field collection

### getFilterArea() {#getfilterarea}

Gets the area of filter region.

```python
def getFilterArea(self) -> CellArea
```

**Returns:** [CellArea](../../../asposecells.api/cellarea/)

### getGrandTotalName() {#getgrandtotalname}

Returns the label that is displayed in the grand total column or row heading. The default value is the string "Grand Total".

```python
def getGrandTotalName(self) -> str
```

**Returns:** str

### getHorizontalBreaks() {#gethorizontalbreaks}

:deprecated: Use ivotTable.GetHorizontalPageBreaks() method instead.

```python
def getHorizontalBreaks(self) -> list[Any]
```

**Returns:** list[Any]

### getHorizontalPageBreaks() {#gethorizontalpagebreaks}

Gets horizontal page breaks of this pivot table.

```python
def getHorizontalPageBreaks(self) -> list[int]
```

**Returns:** list[int]

### getIndent() {#getindent}

Specifies the indentation increment for compact axis and can be used to set the Report Layout to Compact Form.

```python
def getIndent(self) -> int
```

**Returns:** int

### getItemPrintTitles() {#getitemprinttitles}

:deprecated: Use PivotTable.RepeatItemsOnEachPrintedPage property instead.

```python
def getItemPrintTitles(self) -> bool
```

**Returns:** bool

### getManualUpdate() {#getmanualupdate}

Indicates whether the PivotTable report is recalculated only at the user's request.

```python
def getManualUpdate(self) -> bool
```

**Returns:** bool

### getMergeLabels() {#getmergelabels}

Gets whether to merge row/column field labels that span multiple cells.

```python
def getMergeLabels(self) -> bool
```

**Returns:** bool

### getMissingItemsLimit() {#getmissingitemslimit}

:deprecated: Use PivotCache.MissingItemsLimit propery  instead.

```python
def getMissingItemsLimit(self) -> int
```

**Returns:** int

### getName() {#getname}

Gets the name of the PivotTable

```python
def getName(self) -> str
```

**Returns:** str

### getNamesOfSourceDataConnections() {#getnamesofsourcedataconnections}

Gets the names of external source data connections.

```python
def getNamesOfSourceDataConnections(self) -> list[str]
```

**Returns:** list[str]

### getNullString() {#getnullstring}

Gets the string displayed in cells that contain null values when the DisplayNullString property is true.The default value is an empty string.

```python
def getNullString(self) -> str
```

**Returns:** str

### getPageFieldOrder() {#getpagefieldorder}

Gets the order in which page fields are added to the PivotTable report's layout. See PrintOrderType

```python
def getPageFieldOrder(self) -> int
```

**Returns:** int

### getPageFieldWrapCount() {#getpagefieldwrapcount}

Gets the number of page fields in each column or row in the PivotTable report.

```python
def getPageFieldWrapCount(self) -> int
```

**Returns:** int

### getPageFields() {#getpagefields}

Returns a PivotFieldCollection that are currently shown as page fields.

```python
def getPageFields(self) -> PivotFieldCollection
```

**Returns:** [PivotFieldCollection](../../../asposecells.api/pivotfieldcollection/)

### getPivotCache() {#getpivotcache}

Gets the data source.

```python
def getPivotCache(self) -> PivotCache
```

**Returns:** [PivotCache](../../../asposecells.api/pivotcache/)

### getPivotFilters() {#getpivotfilters}

Returns all filters in the pivot table.

```python
def getPivotFilters(self) -> PivotFilterCollection
```

**Returns:** [PivotFilterCollection](../../../asposecells.api/pivotfiltercollection/)

### getPivotFormatConditions() {#getpivotformatconditions}

:deprecated: Use PivotTable.ConditionalFormats property instead.

```python
def getPivotFormatConditions(self) -> PivotFormatConditionCollection
```

**Returns:** [PivotFormatConditionCollection](../../../asposecells.api/pivotformatconditioncollection/)

### getPivotFormats() {#getpivotformats}

Gets all cell formats applied to this pivot table.

```python
def getPivotFormats(self) -> PivotTableFormatCollection
```

**Returns:** [PivotTableFormatCollection](../../../asposecells.api/pivottableformatcollection/)

### getPivotTableStyle() {#getpivottablestyle}

Gets TableStyle settings of this pivot table.

```python
def getPivotTableStyle(self) -> TableStyle
```

**Returns:** [TableStyle](../../../asposecells.api/tablestyle/)

### getPivotTableStyleName() {#getpivottablestylename}

Gets style name of the pivot table.

```python
def getPivotTableStyleName(self) -> str
```

**Returns:** str

### getPivotTableStyleType() {#getpivottablestyletype}

Gets the built-in pivot table style. See PivotTableStyleType

```python
def getPivotTableStyleType(self) -> int
```

**Returns:** int

### getPivotTablesWithSamePivotCache() {#getpivottableswithsamepivotcache}

Gets all pivot tables with same pivot cache.

```python
def getPivotTablesWithSamePivotCache(self) -> list[PivotTable]
```

**Returns:** list[PivotTable]

### getPreserveCellFormattingOnUpdate() {#getpreservecellformattingonupdate}

Indicates whether to preserve cell formatting (PivotTableFormat) when the pivot table is refreshed or recalculated.

```python
def getPreserveCellFormattingOnUpdate(self) -> bool
```

**Returns:** bool

### getPreserveFormatting() {#getpreserveformatting}

:deprecated: Use PivotTable.PreserveCellFormattingOnUpdate property instead.

```python
def getPreserveFormatting(self) -> bool
```

**Returns:** bool

### getPrintDrill() {#getprintdrill}

Specifies a boolean value that indicates whether drill indicators should be printed. Print expand/collapse buttons when displayed on pivottable.

```python
def getPrintDrill(self) -> bool
```

**Returns:** bool

### getPrintTitles() {#getprinttitles}

Indicates whether the print titles for the worksheet are set based on the PivotTable report. The default value is false.

```python
def getPrintTitles(self) -> bool
```

**Returns:** bool

### getRefreshDataOnOpeningFile() {#getrefreshdataonopeningfile}

Indicates whether Refresh Data when Opening File.

```python
def getRefreshDataOnOpeningFile(self) -> bool
```

**Returns:** bool

### getRefreshDate() {#getrefreshdate}

Gets the last date time when the PivotTable was refreshed.

```python
def getRefreshDate(self) -> DateTime
```

**Returns:** [DateTime](../../../asposecells.api/datetime/)

### getRefreshedByWho() {#getrefreshedbywho}

Gets the name of the last user who refreshed this PivotTable

```python
def getRefreshedByWho(self) -> str
```

**Returns:** str

### getRepeatItemsOnEachPrintedPage() {#getrepeatitemsoneachprintedpage}

Indicates whether captions of pivot item  on the row area are repeated on each printed page for pivot fields in tabular form.

```python
def getRepeatItemsOnEachPrintedPage(self) -> bool
```

**Returns:** bool

### getRowFields() {#getrowfields}

Returns a PivotFieldCollection that are currently shown as row fields.

```python
def getRowFields(self) -> PivotFieldCollection
```

**Returns:** [PivotFieldCollection](../../../asposecells.api/pivotfieldcollection/)

### getRowGrand() {#getrowgrand}

:deprecated: Use PivotTable.ShowRowGrandTotals property instead.

```python
def getRowGrand(self) -> bool
```

**Returns:** bool

### getRowHeaderCaption() {#getrowheadercaption}

Gets custom caption of the Row Header in this PivotTable.

```python
def getRowHeaderCaption(self) -> str
```

**Returns:** str

### getRowRange() {#getrowrange}

Returns a CellArea object that represents the range that contains the row area in the PivotTable report. Read-only.

```python
def getRowRange(self) -> CellArea
```

**Returns:** [CellArea](../../../asposecells.api/cellarea/)

### getSaveData() {#getsavedata}

Indicates whether data for the PivotTable report is saved with the workbook.

```python
def getSaveData(self) -> bool
```

**Returns:** bool

### getShowColumnGrandTotals() {#getshowcolumngrandtotals}

Indicates whether to show grand totals for columns of this pivot table.

```python
def getShowColumnGrandTotals(self) -> bool
```

**Returns:** bool

### getShowDataTips() {#getshowdatatips}

Indicates whether tooltips should be displayed for PivotTable data cells.

```python
def getShowDataTips(self) -> bool
```

**Returns:** bool

### getShowDrill() {#getshowdrill}

Gets whether showing expand/collapse buttons.

```python
def getShowDrill(self) -> bool
```

**Returns:** bool

### getShowEmptyCol() {#getshowemptycol}

Indicates whether to include empty columns in the table

```python
def getShowEmptyCol(self) -> bool
```

**Returns:** bool

### getShowEmptyRow() {#getshowemptyrow}

Indicates whether to include empty rows in the table.

```python
def getShowEmptyRow(self) -> bool
```

**Returns:** bool

### getShowHeaders() {#getshowheaders}

Whether to show data field captions and pivot field captions on the row axis and the column axis in the PivotTable view.

```python
def getShowHeaders(self) -> bool
```

**Returns:** bool

### getShowMemberPropertyTips() {#getshowmemberpropertytips}

Specifies a boolean value that indicates whether member property information should be omitted from PivotTable tooltips.

```python
def getShowMemberPropertyTips(self) -> bool
```

**Returns:** bool

### getShowPivotStyleColumnHeader() {#getshowpivotstylecolumnheader}

Indicates whether the column header in the pivot table should have the style applied.

```python
def getShowPivotStyleColumnHeader(self) -> bool
```

**Returns:** bool

### getShowPivotStyleColumnStripes() {#getshowpivotstylecolumnstripes}

Indicates whether stripe formatting is applied for column.

```python
def getShowPivotStyleColumnStripes(self) -> bool
```

**Returns:** bool

### getShowPivotStyleLastColumn() {#getshowpivotstylelastcolumn}

Indicates whether the column formatting is applied.

```python
def getShowPivotStyleLastColumn(self) -> bool
```

**Returns:** bool

### getShowPivotStyleRowHeader() {#getshowpivotstylerowheader}

Indicates whether the row header in the pivot table should have the style applied.

```python
def getShowPivotStyleRowHeader(self) -> bool
```

**Returns:** bool

### getShowPivotStyleRowStripes() {#getshowpivotstylerowstripes}

Indicates whether row stripe formatting is applied.

```python
def getShowPivotStyleRowStripes(self) -> bool
```

**Returns:** bool

### getShowRowGrandTotals() {#getshowrowgrandtotals}

Indicates whether to show grand totals for rows of the pivot table.

```python
def getShowRowGrandTotals(self) -> bool
```

**Returns:** bool

### getShowRowHeaderCaption() {#getshowrowheadercaption}

:deprecated: Use PivotTable.ShowHeaders property instead.

```python
def getShowRowHeaderCaption(self) -> bool
```

**Returns:** bool

### getShowValuesRow() {#getshowvaluesrow}

Indicates whether showing values row.

```python
def getShowValuesRow(self) -> bool
```

**Returns:** bool

### getSource() {#getsource}

Get the data source of this pivot table.

```python
def getSource(self) -> list[str]
```

**Returns:** list[str]

### getSource(bool) {#getsource_1}

Get the data source of this pivot table.

```python
def getSource(self, isOriginal : bool) -> list[str]
```

| Parameter | Type | Description |
| --- | --- | --- |
| isOriginal | bool | Indicates whether to return original or display data source. |

**Returns:** list[str]

### getSourceDataConnections() {#getsourcedataconnections}

Gets the external connection data sources.

```python
def getSourceDataConnections(self) -> list[ExternalConnection]
```

**Returns:** list[ExternalConnection]

### getSourceType() {#getsourcetype}

Gets the data source type of the pivot table. See PivotTableSourceType

```python
def getSourceType(self) -> int
```

**Returns:** int

### getSubtotalHiddenPageItems() {#getsubtotalhiddenpageitems}

Indicates whether hidden page field items in the PivotTable report are included in row and column subtotals, block totals, and grand totals. The default value is False.

```python
def getSubtotalHiddenPageItems(self) -> bool
```

**Returns:** bool

### getTableRange1() {#gettablerange1}

Returns a CellArea object that represents the range containing the entire PivotTable report, but doesn't include page fields. Read-only.

```python
def getTableRange1(self) -> CellArea
```

**Returns:** [CellArea](../../../asposecells.api/cellarea/)

### getTableRange2() {#gettablerange2}

Returns a CellArea object that represents the range containing the entire PivotTable report, includes page fields. Read-only.

```python
def getTableRange2(self) -> CellArea
```

**Returns:** [CellArea](../../../asposecells.api/cellarea/)

### getTag() {#gettag}

Gets a user-defined string that is associated with this PivotTable view.

```python
def getTag(self) -> str
```

**Returns:** str

### getTopRightArea() {#gettoprightarea}

Represents the blank area at the top-right of the PivotTable (top-left for RTL sheets).

```python
def getTopRightArea(self) -> CellArea
```

**Returns:** [CellArea](../../../asposecells.api/cellarea/)

### getValuesField() {#getvaluesfield}

Gets a PivotField object that represents all the data fields in a PivotTable. Read-only. It would only be created when there are two or more data fields in the Data region. Defaultly it is in row region. You can drag it to the row/column region with PivotTable.AddFieldToArea() method .

```python
def getValuesField(self) -> PivotField
```

**Returns:** [PivotField](../../../asposecells.api/pivotfield/)

### hasBlankRows() {#hasblankrows}

:deprecated: Use PivotField.InsertBlankRow property instead.

```python
def hasBlankRows(self) -> bool
```

**Returns:** bool

### isAutoFormat() {#isautoformat}

Indicates whether the PivotTable report is automatically formatted. Checkbox "autoformat table " which is in pivottable option for Excel 2003

```python
def isAutoFormat(self) -> bool
```

**Returns:** bool

### isExcel2003Compatible() {#isexcel2003compatible}

Specifies whether the PivotTable is compatible for Excel2003 when refreshing PivotTable, if true, a string must be less than or equal to 255 characters, so if the string is greater than 255 characters, it will be truncated. if false, a string will not have the aforementioned restriction. The default value is true.

```python
def isExcel2003Compatible(self) -> bool
```

**Returns:** bool

### isGridDropZones() {#isgriddropzones}

Indicates whether the PivotTable report displays classic pivottable layout. (enables dragging fields in the grid)

```python
def isGridDropZones(self) -> bool
```

**Returns:** bool

### isMultipleFieldFilters() {#ismultiplefieldfilters}

:deprecated: Use PivotTable.AllowMultipleFiltersPerField property instead.

```python
def isMultipleFieldFilters(self) -> bool
```

**Returns:** bool

### isSelected() {#isselected}

Indicates whether this PivotTable is selected.

```python
def isSelected(self) -> bool
```

**Returns:** bool

### move(int, int) {#move}

:deprecated: Use PivotTable.MoveTo() method instead.

```python
def move(self, row : int, column : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int |  |
| column | int |  |

**Returns:** None

### move(str) {#move_1}

:deprecated: Use PivotTable.MoveTo() method instead.

```python
def move(self, destCellName : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| destCellName | str |  |

**Returns:** None

### moveItem(int, list[str], bool, int) {#moveitem}

Move one item up or down.

```python
def moveItem(self, region : int, nodes : list[str], absolute : bool, offset : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| region | int | PivotFieldType. The region. Only for row or column. |
| nodes | list[str] | The item. |
| absolute | bool | Indicates whether offset is absolute position. |
| offset | int | is a relative position. |

**Returns:** None

### moveTo(int, int) {#moveto}

Moves the PivotTable to a different location in the worksheet.

```python
def moveTo(self, row : int, column : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | row index. |
| column | int | column index. |

**Returns:** None

### moveTo(int, int, int) {#moveto_1}

Moves the PivotTable to a different location in the worksheet.

```python
def moveTo(self, sheetIndex : int, row : int, column : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| sheetIndex | int | the index of the target worksheet |
| row | int | row index. |
| column | int | column index. |

**Returns:** None

### moveTo(str) {#moveto_2}

Moves the PivotTable to a different location in the worksheet.

```python
def moveTo(self, destCellName : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| destCellName | str | the dest cell name. |

**Returns:** None

### refresh(PivotTableRefreshOption) {#refresh}

Refresh PivotTable.getPivotCache() from data source and calculate data and style for pivot view.

```python
def refresh(self, option : PivotTableRefreshOption) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| option | PivotTableRefreshOption |  |

**Returns:** PivotRefreshState.

### refresh() {#refresh_1}

Refresh PivotTable.getPivotCache() from data source and calculate data and style for pivot view.

```python
def refresh(self) -> int
```

**Returns:** int

### refreshData() {#refreshdata}

:deprecated: Use PivotCache.Refresh() method instead.

```python
def refreshData(self) -> int
```

**Returns:** int

### refreshData(PivotTableRefreshOption) {#refreshdata_1}

:deprecated: Use PivotCache.Refresh() method instead.

```python
def refreshData(self, option : PivotTableRefreshOption) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| option | PivotTableRefreshOption |  |

**Returns:** int

### removeField(int, str) {#removefield}

Removes a field from specific field area

```python
def removeField(self, fieldType : int, fieldName : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| fieldType | int | PivotFieldType. The fields area type. |
| fieldName | str | The name in the base fields. |

**Returns:** None

### removeField(int, int) {#removefield_1}

Removes a field from specific pivot region.

```python
def removeField(self, fieldType : int, baseFieldIndex : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| fieldType | int | PivotFieldType. The fields area type. |
| baseFieldIndex | int | The field index in the base fields. |

**Returns:** None

### removeField(int, PivotField) {#removefield_2}

Remove field from specific field area

```python
def removeField(self, fieldType : int, pivotField : PivotField) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| fieldType | int | PivotFieldType. the fields area type. |
| pivotField | PivotField | the field in the base fields. |

**Returns:** None

### selectArea(CellArea) {#selectarea}

Select an area of pivot table view.

```python
def selectArea(self, ca : CellArea) -> PivotAreaCollection
```

| Parameter | Type | Description |
| --- | --- | --- |
| ca | CellArea | The cell area. |

**Returns:** [PivotAreaCollection](../../../asposecells.api/pivotareacollection/)

### setAllowMultipleFiltersPerField(bool) {#setallowmultiplefiltersperfield}

Specifies a boolean value that indicates whether the fields of a PivotTable can have multiple filters set on them.

```python
def setAllowMultipleFiltersPerField(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setAltTextDescription(str) {#setalttextdescription}

Gets the description of the alt text.

```python
def setAltTextDescription(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setAltTextTitle(str) {#setalttexttitle}

Sets the title of the alter text.

```python
def setAltTextTitle(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setAutoFormat(bool) {#setautoformat}

Indicates whether the PivotTable report is automatically formatted. Checkbox "autoformat table " which is in pivottable option for Excel 2003

```python
def setAutoFormat(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setAutoFormatType(int) {#setautoformattype}

Sets the auto format type of PivotTable. See PivotTableAutoFormatType

```python
def setAutoFormatType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setAutofitColumnWidthOnUpdate(bool) {#setautofitcolumnwidthonupdate}

Indicates whether to autofit column width on update

```python
def setAutofitColumnWidthOnUpdate(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setColumnGrand(bool) {#setcolumngrand}

:deprecated: Use PivotTable.ShowColumnGrandTotals property instead.

```python
def setColumnGrand(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setColumnHeaderCaption(str) {#setcolumnheadercaption}

Sets the custom Caption of the Column Header of the PivotTable.

```python
def setColumnHeaderCaption(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setCustomListSort(bool) {#setcustomlistsort}

Indicates whether consider built-in custom list when sort data

```python
def setCustomListSort(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setDataFieldHeaderName(str) {#setdatafieldheadername}

Sets the name of the value area field header in the PivotTable.

```python
def setDataFieldHeaderName(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setDataSource(list[str]) {#setdatasource}

Sets the data source of the pivot table.

```python
def setDataSource(self, value : list[str]) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | list[str] |  |

**Returns:** None

### setDisplayErrorString(bool) {#setdisplayerrorstring}

Indicates whether the PivotTable report displays a custom string in cells that contain errors.

```python
def setDisplayErrorString(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setDisplayImmediateItems(bool) {#setdisplayimmediateitems}

Indicates whether items in the row and column areas are visible when the data area of the PivotTable is empty. The default value is true.

```python
def setDisplayImmediateItems(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setDisplayNullString(bool) {#setdisplaynullstring}

Indicates whether the PivotTable report displays a custom string if the value is null.

```python
def setDisplayNullString(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setEnableDataValueEditing(bool) {#setenabledatavalueediting}

Specifies a boolean value that indicates whether the user is allowed to edit the cells in the data area of the pivottable. The default value is false.

```python
def setEnableDataValueEditing(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setEnableDrilldown(bool) {#setenabledrilldown}

Indicates whether drilldown is enabled.

```python
def setEnableDrilldown(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setEnableFieldDialog(bool) {#setenablefielddialog}

Indicates whether the PivotTable Field dialog box is available when the user double-clicks the PivotTable field.

```python
def setEnableFieldDialog(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setEnableFieldList(bool) {#setenablefieldlist}

Indicates whether the field list for the PivotTable is available on the view of Excel.

```python
def setEnableFieldList(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setEnableWizard(bool) {#setenablewizard}

Indicates whether the PivotTable Wizard is available.

```python
def setEnableWizard(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setErrorString(str) {#seterrorstring}

Gets the string displayed in cells that contain errors when the DisplayErrorString property is true.The default value is an empty string.

```python
def setErrorString(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setExcel2003Compatible(bool) {#setexcel2003compatible}

Specifies whether the PivotTable is compatible for Excel2003 when refreshing PivotTable, if true, a string must be less than or equal to 255 characters, so if the string is greater than 255 characters, it will be truncated. if false, a string will not have the aforementioned restriction. The default value is true.

```python
def setExcel2003Compatible(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setFieldListSortAscending(bool) {#setfieldlistsortascending}

Indicates whether fields in the PivotTable are sorted in non-default order in the field list.

```python
def setFieldListSortAscending(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setGrandTotalName(str) {#setgrandtotalname}

Returns the label that is displayed in the grand total column or row heading. The default value is the string "Grand Total".

```python
def setGrandTotalName(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setGridDropZones(bool) {#setgriddropzones}

Indicates whether the PivotTable report displays classic pivottable layout. (enables dragging fields in the grid)

```python
def setGridDropZones(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setHasBlankRows(bool) {#sethasblankrows}

:deprecated: Use PivotField.InsertBlankRow property instead.

```python
def setHasBlankRows(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setIndent(int) {#setindent}

Specifies the indentation increment for compact axis and can be used to set the Report Layout to Compact Form.

```python
def setIndent(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setItemPrintTitles(bool) {#setitemprinttitles}

:deprecated: Use PivotTable.RepeatItemsOnEachPrintedPage property instead.

```python
def setItemPrintTitles(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setManualUpdate(bool) {#setmanualupdate}

Indicates whether the PivotTable report is recalculated only at the user's request.

```python
def setManualUpdate(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setMergeLabels(bool) {#setmergelabels}

Sets whether to merge row/column field labels that span multiple cells.

```python
def setMergeLabels(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setMissingItemsLimit(int) {#setmissingitemslimit}

:deprecated: Use PivotCache.MissingItemsLimit propery  instead.

```python
def setMissingItemsLimit(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setMultipleFieldFilters(bool) {#setmultiplefieldfilters}

:deprecated: Use PivotTable.AllowMultipleFiltersPerField property instead.

```python
def setMultipleFieldFilters(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setName(str) {#setname}

Gets the name of the PivotTable

```python
def setName(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setNullString(str) {#setnullstring}

Gets the string displayed in cells that contain null values when the DisplayNullString property is true.The default value is an empty string.

```python
def setNullString(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setPageFieldOrder(int) {#setpagefieldorder}

Sets the order in which page fields are added to the PivotTable report's layout. See PrintOrderType

```python
def setPageFieldOrder(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setPageFieldWrapCount(int) {#setpagefieldwrapcount}

Gets the number of page fields in each column or row in the PivotTable report.

```python
def setPageFieldWrapCount(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setPivotTableStyle(TableStyle) {#setpivottablestyle}

Gets TableStyle settings of this pivot table.

```python
def setPivotTableStyle(self, value : TableStyle) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | TableStyle |  |

**Returns:** None

### setPivotTableStyleName(str) {#setpivottablestylename}

Sets style name of the pivot table.

```python
def setPivotTableStyleName(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setPivotTableStyleType(int) {#setpivottablestyletype}

Sets the built-in pivot table style. See PivotTableStyleType

```python
def setPivotTableStyleType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setPreserveCellFormattingOnUpdate(bool) {#setpreservecellformattingonupdate}

Indicates whether to preserve cell formatting (PivotTableFormat) when the pivot table is refreshed or recalculated.

```python
def setPreserveCellFormattingOnUpdate(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setPreserveFormatting(bool) {#setpreserveformatting}

:deprecated: Use PivotTable.PreserveCellFormattingOnUpdate property instead.

```python
def setPreserveFormatting(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setPrintDrill(bool) {#setprintdrill}

Specifies a boolean value that indicates whether drill indicators should be printed. Print expand/collapse buttons when displayed on pivottable.

```python
def setPrintDrill(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setPrintTitles(bool) {#setprinttitles}

Indicates whether the print titles for the worksheet are set based on the PivotTable report. The default value is false.

```python
def setPrintTitles(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setRefreshDataOnOpeningFile(bool) {#setrefreshdataonopeningfile}

Indicates whether Refresh Data when Opening File.

```python
def setRefreshDataOnOpeningFile(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setRepeatItemsOnEachPrintedPage(bool) {#setrepeatitemsoneachprintedpage}

Indicates whether captions of pivot item  on the row area are repeated on each printed page for pivot fields in tabular form.

```python
def setRepeatItemsOnEachPrintedPage(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setRowGrand(bool) {#setrowgrand}

:deprecated: Use PivotTable.ShowRowGrandTotals property instead.

```python
def setRowGrand(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setRowHeaderCaption(str) {#setrowheadercaption}

Sets custom caption of the Row Header in this PivotTable.

```python
def setRowHeaderCaption(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setSaveData(bool) {#setsavedata}

Indicates whether data for the PivotTable report is saved with the workbook.

```python
def setSaveData(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setSelected(bool) {#setselected}

Indicates whether this PivotTable is selected.

```python
def setSelected(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setShowColumnGrandTotals(bool) {#setshowcolumngrandtotals}

Indicates whether to show grand totals for columns of this pivot table.

```python
def setShowColumnGrandTotals(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setShowDataTips(bool) {#setshowdatatips}

Indicates whether tooltips should be displayed for PivotTable data cells.

```python
def setShowDataTips(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setShowDrill(bool) {#setshowdrill}

Sets whether showing expand/collapse buttons.

```python
def setShowDrill(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setShowEmptyCol(bool) {#setshowemptycol}

Indicates whether to include empty columns in the table

```python
def setShowEmptyCol(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setShowEmptyRow(bool) {#setshowemptyrow}

Indicates whether to include empty rows in the table.

```python
def setShowEmptyRow(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setShowHeaders(bool) {#setshowheaders}

Whether to show data field captions and pivot field captions on the row axis and the column axis in the PivotTable view.

```python
def setShowHeaders(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setShowMemberPropertyTips(bool) {#setshowmemberpropertytips}

Specifies a boolean value that indicates whether member property information should be omitted from PivotTable tooltips.

```python
def setShowMemberPropertyTips(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setShowPivotStyleColumnHeader(bool) {#setshowpivotstylecolumnheader}

Indicates whether the column header in the pivot table should have the style applied.

```python
def setShowPivotStyleColumnHeader(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setShowPivotStyleColumnStripes(bool) {#setshowpivotstylecolumnstripes}

Indicates whether stripe formatting is applied for column.

```python
def setShowPivotStyleColumnStripes(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setShowPivotStyleLastColumn(bool) {#setshowpivotstylelastcolumn}

Indicates whether the column formatting is applied.

```python
def setShowPivotStyleLastColumn(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setShowPivotStyleRowHeader(bool) {#setshowpivotstylerowheader}

Indicates whether the row header in the pivot table should have the style applied.

```python
def setShowPivotStyleRowHeader(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setShowPivotStyleRowStripes(bool) {#setshowpivotstylerowstripes}

Indicates whether row stripe formatting is applied.

```python
def setShowPivotStyleRowStripes(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setShowRowGrandTotals(bool) {#setshowrowgrandtotals}

Indicates whether to show grand totals for rows of the pivot table.

```python
def setShowRowGrandTotals(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setShowRowHeaderCaption(bool) {#setshowrowheadercaption}

:deprecated: Use PivotTable.ShowHeaders property instead.

```python
def setShowRowHeaderCaption(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setShowValuesRow(bool) {#setshowvaluesrow}

Indicates whether showing values row.

```python
def setShowValuesRow(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setSubtotalHiddenPageItems(bool) {#setsubtotalhiddenpageitems}

Indicates whether hidden page field items in the PivotTable report are included in row and column subtotals, block totals, and grand totals. The default value is False.

```python
def setSubtotalHiddenPageItems(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setTag(str) {#settag}

Sets a user-defined string that is associated with this PivotTable view.

```python
def setTag(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### showDetail(int, int, bool, int, int) {#showdetail}

Show the detail of one item in the data region to a new Table.

```python
def showDetail(self, rowOffset : int, columnOffset : int, newSheet : bool, destRow : int, destColumn : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| rowOffset | int | Offset to the first data row in the data region. |
| columnOffset | int | Offset to the first data column in the data region. |
| newSheet | bool | Show the detail to a new worksheet. |
| destRow | int | The target row. |
| destColumn | int | The target column. |

**Returns:** None

### showInCompactForm() {#showincompactform}

Layouts the PivotTable view in compact form.

```python
def showInCompactForm(self) -> None
```

**Returns:** None

### showInOutlineForm() {#showinoutlineform}

Layouts the PivotTable in outline form.

```python
def showInOutlineForm(self) -> None
```

**Returns:** None

### showInTabularForm() {#showintabularform}

Layouts the PivotTable in tabular form.

```python
def showInTabularForm(self) -> None
```

**Returns:** None

### showReportFilterPage(PivotField) {#showreportfilterpage}

Show all the report filter pages according to PivotField, the PivotField must be located in the PageFields.

```python
def showReportFilterPage(self, pageField : PivotField) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| pageField | PivotField | The PivotField object |

**Returns:** None

### showReportFilterPageByIndex(int) {#showreportfilterpagebyindex}

Show all the report filter pages according to the position index in the PageFields

```python
def showReportFilterPageByIndex(self, posIndex : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| posIndex | int | The position index in the PageFields |

**Returns:** None

### showReportFilterPageByName(str) {#showreportfilterpagebyname}

Show all the report filter pages according to PivotField's name, the PivotField must be located in the PageFields.

```python
def showReportFilterPageByName(self, fieldName : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| fieldName | str | The name of PivotField |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

