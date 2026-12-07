---
title: "SettableGlobalizationSettings Class"
linktitle: "SettableGlobalizationSettings"
articleTitle: "SettableGlobalizationSettings"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.SettableGlobalizationSettings class. Implementation of GlobalizationSettings that supports user to set/change pre-defined texts."
type: docs
weight: 6360
url: "/python-java/asposecells.api/settableglobalizationsettings/"
keywords: "SettableGlobalizationSettings, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## SettableGlobalizationSettings class

Implementation of [GlobalizationSettings](../globalizationsettings/) that supports user to set/change pre-defined texts.

```python
class SettableGlobalizationSettings : GlobalizationSettings
```

## Constructors

| Name | Description |
| --- | --- |
| [SettableGlobalizationSettings](#constructor)() | Initializes a new instance of the SettableGlobalizationSettings class. |

## Methods

| Name | Description |
| --- | --- |
| [compare](../../asposecells.api/globalizationsettings/#compare)(str, str, bool) | Compares two string values according to certain collation rules. |
| [getAllName](../../asposecells.api/globalizationsettings/#getallname)() | :deprecated: Use PivotGlobalizationSettings.GetTextOfAll() method instead. |
| [getBooleanValueString](#getbooleanvaluestring)(bool) | Gets the display string value for cell's boolean value |
| [getChartSettings](../../asposecells.api/globalizationsettings/#getchartsettings)() | Gets the globalization settings for Chart. |
| [getCollationKey](../../asposecells.api/globalizationsettings/#getcollationkey)(str, bool) | Transforms the string into a comparable object according to certain collation rules. |
| [getColumnLabelsOfPivotTable](../../asposecells.api/globalizationsettings/#getcolumnlabelsofpivottable)() | :deprecated: Use PivotGlobalizationSettings.GetTextOfColumnLabels() method instead. |
| [getColumnSeparatorOfFormulaArray](#getcolumnseparatorofformulaarray)() | Gets the separator for the items in array's row data in formula. |
| [getCommentTitleName](#getcommenttitlename)(int) | Gets the locale dependent comment title name according to comment title type. |
| [getDataFieldHeaderNameOfPivotTable](../../asposecells.api/globalizationsettings/#getdatafieldheadernameofpivottable)() | :deprecated: Use PivotGlobalizationSettings.GetTextOfDataFieldHeader() method instead. |
| [getDefaultSheetName](../../asposecells.api/globalizationsettings/#getdefaultsheetname)() | Gets the default sheet name for adding worksheet automatically. Default is "Sheet". |
| [getEmptyDataName](../../asposecells.api/globalizationsettings/#getemptydataname)() | :deprecated: Use PivotGlobalizationSettings.GetTextOfEmptyData() method instead. |
| [getErrorValueString](#geterrorvaluestring)(str) | Gets the display string value for cell's error value |
| [getGrandTotalName](#getgrandtotalname)(int) | Gets the grand total name of the function. |
| [getListSeparator](#getlistseparator)() | Gets the separator for list, parameters of function, ...etc. |
| [getLocalBuiltInName](#getlocalbuiltinname)(str) | Gets the locale dependent text for built-in Name according to given standard text. |
| [getLocalFunctionName](#getlocalfunctionname)(str) | Gets the locale dependent function name according to given standard function name. |
| [getMultipleItemsName](../../asposecells.api/globalizationsettings/#getmultipleitemsname)() | :deprecated: Use PivotGlobalizationSettings.GetTextOfMultipleItems() method instead. |
| [getPivotGrandTotalName](../../asposecells.api/globalizationsettings/#getpivotgrandtotalname)() | :deprecated: Use PivotGlobalizationSettings.GetTextOfGrandTotal() method instead. |
| [getPivotSettings](../../asposecells.api/globalizationsettings/#getpivotsettings)() | Gets the globalization settings for the pivot table. |
| [getPivotTotalName](../../asposecells.api/globalizationsettings/#getpivottotalname)() | :deprecated: Use PivotGlobalizationSettings.GetTextOfTotal() method instead. |
| [getProtectionNameOfPivotTable](../../asposecells.api/globalizationsettings/#getprotectionnameofpivottable)() | :deprecated: Use PivotGlobalizationSettings.GetTextOfProtectedName(string) method instead. |
| [getRowLabelsNameOfPivotTable](../../asposecells.api/globalizationsettings/#getrowlabelsnameofpivottable)() | :deprecated: Use PivotGlobalizationSettings.GetTextOfRowLabels() method instead. |
| [getRowSeparatorOfFormulaArray](#getrowseparatorofformulaarray)() | Gets the separator for rows in array data in formula. |
| [getStandardBuiltInName](#getstandardbuiltinname)(str) | Gets the standard text of built-in Name according to given locale dependent text. |
| [getStandardFunctionName](#getstandardfunctionname)(str) | Gets the standard function name according to given locale dependent function name. |
| [getStandardHeaderFooterFontStyleName](#getstandardheaderfooterfontstylename)(str) | Gets standard English font style name(Regular, Bold, Italic) for Header/Footer according to given locale font style name. |
| [getSubTotalName](../../asposecells.api/globalizationsettings/#getsubtotalname)(int) | :deprecated: Use PivotGlobalizationSettings.GetTextOfSubTotal() method instead. |
| [getTableRowTypeOfAll](#gettablerowtypeofall)() | Gets the type name of table rows that consists of all rows in referenced table. |
| [getTableRowTypeOfCurrent](#gettablerowtypeofcurrent)() | Gets the type name of table rows that consists of the current row in referenced table. |
| [getTableRowTypeOfData](#gettablerowtypeofdata)() | Gets the type name of table rows that consists of data region of referenced table. Default is "Data", so in formula "#Data" represents the data region of the table. |
| [getTableRowTypeOfHeaders](#gettablerowtypeofheaders)() | Gets the type name of table rows that consists of the table header. Default is "Headers", so in formula "#Headers" represents the table header. |
| [getTableRowTypeOfTotals](#gettablerowtypeoftotals)() | Gets the type name of table rows that consists of the total row of referenced table. |
| [getTotalName](#gettotalname)(int) | Gets the total name of specific function. |
| [setBooleanValueString](#setbooleanvaluestring)(bool, str) | Sets the display string value for cell's boolean value |
| [setChartSettings](../../asposecells.api/globalizationsettings/#setchartsettings)(ChartGlobalizationSettings) | Sets the globalization settings for Chart. |
| [setColumnSeparatorOfFormulaArray](#setcolumnseparatorofformulaarray)(str) | Sets the separator for the items in array's row data in formula. |
| [setCommentTitleName](#setcommenttitlename)(int, str) | Gets the locale dependent comment title name according to comment title type. |
| [setGrandTotalName](#setgrandtotalname)(int, str) | Sets the grand total name of specific function. |
| [setListSeparator](#setlistseparator)(str) | Sets the separator for list, parameters of function, ...etc. |
| [setLocalBuiltInName](#setlocalbuiltinname)(str, str, bool) | Sets the locale dependent text for the built-in name with given standard name text. |
| [setLocalFunctionName](#setlocalfunctionname)(str, str, bool) | Sets the locale dependent function name corresponding to given standard function name. |
| [setPivotSettings](../../asposecells.api/globalizationsettings/#setpivotsettings)(PivotGlobalizationSettings) | Sets the globalization settings for the pivot table. |
| [setRowSeparatorOfFormulaArray](#setrowseparatorofformulaarray)(str) | Sets the separator for rows in array data in formula. |
| [setStandardBuiltInName](#setstandardbuiltinname)(str, str, bool) | Sets the locale dependent function name according to given standard function name. |
| [setStandardFunctionName](#setstandardfunctionname)(str, str, bool) | Sets the locale dependent function name according to given standard function name. |
| [setStandardHeaderFooterFontStyleName](#setstandardheaderfooterfontstylename)(str, str) | Sets the locale dependent function name according to given standard function name. |
| [setTableRowTypeOfAll](#settablerowtypeofall)(str) | Sets the type name of table rows that consists of all rows in referenced table. |
| [setTableRowTypeOfCurrent](#settablerowtypeofcurrent)(str) | Sets the type name of table rows that consists of the current row in referenced table. |
| [setTableRowTypeOfData](#settablerowtypeofdata)(str) | Sets the type name of table rows that consists of data region of referenced table. |
| [setTableRowTypeOfHeaders](#settablerowtypeofheaders)(str) | Sets the type name of table rows that consists of the table header. |
| [setTableRowTypeOfTotals](#settablerowtypeoftotals)(str) | Sets the type name of table rows that consists of the total row of referenced table. |
| [setTotalName](#settotalname)(int, str) | Sets the total name of specific function. |

### SettableGlobalizationSettings() {#constructor}

Initializes a new instance of the SettableGlobalizationSettings class.

### getBooleanValueString(bool) {#getbooleanvaluestring}

Gets the display string value for cell's boolean value

```python
def getBooleanValueString(self, bv : bool) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| bv | bool | boolean value |

**Returns:** By default returns "TRUE" for true value and "FALSE" for false value.

### getColumnSeparatorOfFormulaArray() {#getcolumnseparatorofformulaarray}

Gets the separator for the items in array's row data in formula.

```python
def getColumnSeparatorOfFormulaArray(self) -> str
```

**Returns:** str

### getCommentTitleName(int) {#getcommenttitlename}

Gets the locale dependent comment title name according to comment title type.

```python
def getCommentTitleName(self, type : int) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int | CommentTitleType. type of comment title |

**Returns:** locale dependent comment title name

### getErrorValueString(str) {#geterrorvaluestring}

Gets the display string value for cell's error value

```python
def getErrorValueString(self, err : str) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| err | str | error values such as #VALUE!,#NAME? |

**Returns:** By default returns the error value itself

### getGrandTotalName(int) {#getgrandtotalname}

Gets the grand total name of the function.

```python
def getGrandTotalName(self, functionType : int) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| functionType | int | ConsolidationFunction. The function type. |

**Returns:** The grand total name of the function.

### getListSeparator() {#getlistseparator}

Gets the separator for list, parameters of function, ...etc.

```python
def getListSeparator(self) -> str
```

**Returns:** str

### getLocalBuiltInName(str) {#getlocalbuiltinname}

Gets the locale dependent text for built-in Name according to given standard text.

```python
def getLocalBuiltInName(self, standardName : str) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| standardName | str | Standard(en-US locale) text of built-in Name. |

**Returns:** Locale dependent text. The locale was specified by the Workbook for which this settings is used.

### getLocalFunctionName(str) {#getlocalfunctionname}

Gets the locale dependent function name according to given standard function name.

```python
def getLocalFunctionName(self, standardName : str) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| standardName | str | Standard(en-US locale) function name. |

**Returns:** Locale dependent function name. The locale was specified by the Workbook for which this settings is used.

### getRowSeparatorOfFormulaArray() {#getrowseparatorofformulaarray}

Gets the separator for rows in array data in formula.

```python
def getRowSeparatorOfFormulaArray(self) -> str
```

**Returns:** str

### getStandardBuiltInName(str) {#getstandardbuiltinname}

Gets the standard text of built-in Name according to given locale dependent text.

```python
def getStandardBuiltInName(self, localName : str) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| localName | str | Locale dependent text of built-in Name. The locale was specified by the Workbook for which this settings is used. |

**Returns:** Standard(en-US locale) text.

### getStandardFunctionName(str) {#getstandardfunctionname}

Gets the standard function name according to given locale dependent function name.

```python
def getStandardFunctionName(self, localName : str) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| localName | str | Locale dependent function name. The locale was specified by the Workbook for which this settings is used. |

**Returns:** Standard(en-US locale) function name.

### getStandardHeaderFooterFontStyleName(str) {#getstandardheaderfooterfontstylename}

Gets standard English font style name(Regular, Bold, Italic) for Header/Footer according to given locale font style name.

```python
def getStandardHeaderFooterFontStyleName(self, localfontStyleName : str) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| localfontStyleName | str | Locale font style name for Header/Footer. |

**Returns:** Standard English font style name(Regular, Bold, Italic)

### getTableRowTypeOfAll() {#gettablerowtypeofall}

Gets the type name of table rows that consists of all rows in referenced table.

```python
def getTableRowTypeOfAll(self) -> str
```

**Returns:** str

### getTableRowTypeOfCurrent() {#gettablerowtypeofcurrent}

Gets the type name of table rows that consists of the current row in referenced table.

```python
def getTableRowTypeOfCurrent(self) -> str
```

**Returns:** str

### getTableRowTypeOfData() {#gettablerowtypeofdata}

Gets the type name of table rows that consists of data region of referenced table. Default is "Data", so in formula "#Data" represents the data region of the table.

```python
def getTableRowTypeOfData(self) -> str
```

**Returns:** str

### getTableRowTypeOfHeaders() {#gettablerowtypeofheaders}

Gets the type name of table rows that consists of the table header. Default is "Headers", so in formula "#Headers" represents the table header.

```python
def getTableRowTypeOfHeaders(self) -> str
```

**Returns:** str

### getTableRowTypeOfTotals() {#gettablerowtypeoftotals}

Gets the type name of table rows that consists of the total row of referenced table.

```python
def getTableRowTypeOfTotals(self) -> str
```

**Returns:** str

### getTotalName(int) {#gettotalname}

Gets the total name of specific function.

```python
def getTotalName(self, functionType : int) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| functionType | int | ConsolidationFunction. The function type. |

**Returns:** The total name of the function.

### setBooleanValueString(bool, str) {#setbooleanvaluestring}

Sets the display string value for cell's boolean value

```python
def setBooleanValueString(self, bv : bool, name : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| bv | bool | boolean value |
| name | str | string value of the boolean value |

**Returns:** None

### setColumnSeparatorOfFormulaArray(str) {#setcolumnseparatorofformulaarray}

Sets the separator for the items in array's row data in formula.

```python
def setColumnSeparatorOfFormulaArray(self, c : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| c | str | the specified separator |

**Returns:** None

### setCommentTitleName(int, str) {#setcommenttitlename}

Gets the locale dependent comment title name according to comment title type.

```python
def setCommentTitleName(self, type : int, name : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int | CommentTitleType. type of comment title |
| name | str | locale dependent comment title name |

**Returns:** None

### setGrandTotalName(int, str) {#setgrandtotalname}

Sets the grand total name of specific function.

```python
def setGrandTotalName(self, functionType : int, name : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| functionType | int | ConsolidationFunction. The function type. |
| name | str | The grand total name of the function. |

**Returns:** None

### setListSeparator(str) {#setlistseparator}

Sets the separator for list, parameters of function, ...etc.

```python
def setListSeparator(self, c : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| c | str | the specified separator |

**Returns:** None

### setLocalBuiltInName(str, str, bool) {#setlocalbuiltinname}

Sets the locale dependent text for the built-in name with given standard name text.

```python
def setLocalBuiltInName(self, standardName : str, localName : str, bidirectional : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| standardName | str | Standard(en-US locale) name text of built-in name. |
| localName | str | Locale dependent name text |
| bidirectional | bool | Whether map the local name text to standard name text automatically. |

**Returns:** None

### setLocalFunctionName(str, str, bool) {#setlocalfunctionname}

Sets the locale dependent function name corresponding to given standard function name.

```python
def setLocalFunctionName(self, standardName : str, localName : str, bidirectional : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| standardName | str | Standard(en-US locale) function name. |
| localName | str | Locale dependent function name |
| bidirectional | bool | Whether map the local function name to standard function name automatically. |

**Returns:** None

### setRowSeparatorOfFormulaArray(str) {#setrowseparatorofformulaarray}

Sets the separator for rows in array data in formula.

```python
def setRowSeparatorOfFormulaArray(self, c : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| c | str | the specified separator |

**Returns:** None

### setStandardBuiltInName(str, str, bool) {#setstandardbuiltinname}

Sets the locale dependent function name according to given standard function name.

```python
def setStandardBuiltInName(self, localName : str, standardName : str, bidirectional : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| localName | str | Locale dependent function name |
| standardName | str | Standard(en-US locale) function name. |
| bidirectional | bool | Whether map the standard name text to local name text automatically. |

**Returns:** None

### setStandardFunctionName(str, str, bool) {#setstandardfunctionname}

Sets the locale dependent function name according to given standard function name.

```python
def setStandardFunctionName(self, localName : str, standardName : str, bidirectional : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| localName | str | Locale dependent function name |
| standardName | str | Standard(en-US locale) function name. |
| bidirectional | bool | Whether map the standard function name to local function name automatically. |

**Returns:** None

### setStandardHeaderFooterFontStyleName(str, str) {#setstandardheaderfooterfontstylename}

Sets the locale dependent function name according to given standard function name.

```python
def setStandardHeaderFooterFontStyleName(self, localfontStyleName : str, standardName : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| localfontStyleName | str | Locale font style name for Header/Footer. |
| standardName | str | Standard(en-US locale) function name. |

**Returns:** None

### setTableRowTypeOfAll(str) {#settablerowtypeofall}

Sets the type name of table rows that consists of all rows in referenced table.

```python
def setTableRowTypeOfAll(self, name : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | the type name of table rows |

**Returns:** None

### setTableRowTypeOfCurrent(str) {#settablerowtypeofcurrent}

Sets the type name of table rows that consists of the current row in referenced table.

```python
def setTableRowTypeOfCurrent(self, name : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | the type name of table rows |

**Returns:** None

### setTableRowTypeOfData(str) {#settablerowtypeofdata}

Sets the type name of table rows that consists of data region of referenced table.

```python
def setTableRowTypeOfData(self, name : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | the type name of table rows |

**Returns:** None

### setTableRowTypeOfHeaders(str) {#settablerowtypeofheaders}

Sets the type name of table rows that consists of the table header.

```python
def setTableRowTypeOfHeaders(self, name : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | the type name of table rows |

**Returns:** None

### setTableRowTypeOfTotals(str) {#settablerowtypeoftotals}

Sets the type name of table rows that consists of the total row of referenced table.

```python
def setTableRowTypeOfTotals(self, name : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | the type name of table rows |

**Returns:** None

### setTotalName(int, str) {#settotalname}

Sets the total name of specific function.

```python
def setTotalName(self, functionType : int, name : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| functionType | int | ConsolidationFunction. The function type. |
| name | str | The total name of the function. |

**Returns:** None

### See Also

* class [GlobalizationSettings](../globalizationsettings/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

