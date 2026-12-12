---
title: "GlobalizationSettings Class"
linktitle: "GlobalizationSettings"
articleTitle: "GlobalizationSettings"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.GlobalizationSettings class. Represents the globalization settings."
type: docs
weight: 2880
url: "/python-java/asposecells.api/globalizationsettings/"
keywords: "GlobalizationSettings, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## GlobalizationSettings class

Represents the globalization settings.

```python
class GlobalizationSettings
```

## Constructors

| Name | Description |
| --- | --- |
| [GlobalizationSettings](#constructor)() | Initializes a new instance of the GlobalizationSettings class. |

## Methods

| Name | Description |
| --- | --- |
| [compare](#compare)(str, str, bool) | Compares two string values according to certain collation rules. |
| [getAllName](#getallname)() | :deprecated: Use PivotGlobalizationSettings.GetTextOfAll() method instead. |
| [getBooleanValueString](#getbooleanvaluestring)(bool) | Gets the display string value for cell's boolean value |
| [getChartSettings](#getchartsettings)() | Gets the globalization settings for Chart. |
| [getCollationKey](#getcollationkey)(str, bool) | Transforms the string into a comparable object according to certain collation rules. |
| [getColumnLabelsOfPivotTable](#getcolumnlabelsofpivottable)() | :deprecated: Use PivotGlobalizationSettings.GetTextOfColumnLabels() method instead. |
| [getColumnSeparatorOfFormulaArray](#getcolumnseparatorofformulaarray)() | Gets the separator for the items in array's row data in formula. |
| [getCommentTitleName](#getcommenttitlename)(int) | Gets the locale dependent comment title name according to comment title type. |
| [getDataFieldHeaderNameOfPivotTable](#getdatafieldheadernameofpivottable)() | :deprecated: Use PivotGlobalizationSettings.GetTextOfDataFieldHeader() method instead. |
| [getDefaultSheetName](#getdefaultsheetname)() | Gets the default sheet name for adding worksheet automatically. Default is "Sheet". |
| [getEmptyDataName](#getemptydataname)() | :deprecated: Use PivotGlobalizationSettings.GetTextOfEmptyData() method instead. |
| [getErrorValueString](#geterrorvaluestring)(str) | Gets the display string value for cell's error value |
| [getGrandTotalName](#getgrandtotalname)(int) | Gets the grand total name of the function. |
| [getListSeparator](#getlistseparator)() | Gets the separator for list, parameters of function, ...etc. |
| [getLocalBuiltInName](#getlocalbuiltinname)(str) | Gets the locale dependent text for built-in Name according to given standard text. |
| [getLocalFunctionName](#getlocalfunctionname)(str) | Gets the locale dependent function name according to given standard function name. |
| [getMultipleItemsName](#getmultipleitemsname)() | :deprecated: Use PivotGlobalizationSettings.GetTextOfMultipleItems() method instead. |
| [getPivotGrandTotalName](#getpivotgrandtotalname)() | :deprecated: Use PivotGlobalizationSettings.GetTextOfGrandTotal() method instead. |
| [getPivotSettings](#getpivotsettings)() | Gets the globalization settings for the pivot table. |
| [getPivotTotalName](#getpivottotalname)() | :deprecated: Use PivotGlobalizationSettings.GetTextOfTotal() method instead. |
| [getProtectionNameOfPivotTable](#getprotectionnameofpivottable)() | :deprecated: Use PivotGlobalizationSettings.GetTextOfProtectedName(string) method instead. |
| [getRowLabelsNameOfPivotTable](#getrowlabelsnameofpivottable)() | :deprecated: Use PivotGlobalizationSettings.GetTextOfRowLabels() method instead. |
| [getRowSeparatorOfFormulaArray](#getrowseparatorofformulaarray)() | Gets the separator for rows in array data in formula. |
| [getStandardBuiltInName](#getstandardbuiltinname)(str) | Gets the standard text of built-in Name according to given locale dependent text. |
| [getStandardFunctionName](#getstandardfunctionname)(str) | Gets the standard function name according to given locale dependent function name. |
| [getStandardHeaderFooterFontStyleName](#getstandardheaderfooterfontstylename)(str) | Gets standard English font style name(Regular, Bold, Italic) for Header/Footer according to given locale font style name. |
| [getSubTotalName](#getsubtotalname)(int) | :deprecated: Use PivotGlobalizationSettings.GetTextOfSubTotal() method instead. |
| [getTableRowTypeOfAll](#gettablerowtypeofall)() | Gets the type name of table rows that consists of all rows in referenced table. Default is "All", so in formula "#All" represents all rows in referenced table. |
| [getTableRowTypeOfCurrent](#gettablerowtypeofcurrent)() | Gets the type name of table rows that consists of the current row in referenced table. Default is "This Row", so in formula "#This Row" represents the current row in referenced table. |
| [getTableRowTypeOfData](#gettablerowtypeofdata)() | Gets the type name of table rows that consists of data region of referenced table. Default is "Data", so in formula "#Data" represents the data region of the table. |
| [getTableRowTypeOfHeaders](#gettablerowtypeofheaders)() | Gets the type name of table rows that consists of the table header. Default is "Headers", so in formula "#Headers" represents the table header. |
| [getTableRowTypeOfTotals](#gettablerowtypeoftotals)() | Gets the type name of table rows that consists of the total row of referenced table. Default is "Totals", so in formula "#Totals" represents the total row of referenced table. |
| [getTotalName](#gettotalname)(int) | Gets the total name of the function. |
| [setChartSettings](#setchartsettings)(ChartGlobalizationSettings) | Sets the globalization settings for Chart. |
| [setPivotSettings](#setpivotsettings)(PivotGlobalizationSettings) | Sets the globalization settings for the pivot table. |

### GlobalizationSettings() {#constructor}

Initializes a new instance of the GlobalizationSettings class.

### compare(str, str, bool) {#compare}

Compares two string values according to certain collation rules.

```python
def compare(self, v1 : str, v2 : str, ignoreCase : bool) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| v1 | str | the first string |
| v2 | str | the second string |
| ignoreCase | bool | whether ignore case when comparing values |

**Returns:** Integer that indicates the lexical relationship between the two comparands

### getAllName() {#getallname}

:deprecated: Use PivotGlobalizationSettings.GetTextOfAll() method instead.

```python
def getAllName(self) -> str
```

**Returns:** str

### getBooleanValueString(bool) {#getbooleanvaluestring}

Gets the display string value for cell's boolean value

```python
def getBooleanValueString(self, bv : bool) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| bv | bool | boolean value |

**Returns:** By default returns "TRUE" for true value and "FALSE" for false value.

### getChartSettings() {#getchartsettings}

Gets the globalization settings for Chart.

```python
def getChartSettings(self) -> ChartGlobalizationSettings
```

**Returns:** [ChartGlobalizationSettings](../../../asposecells.api/chartglobalizationsettings/)

### getCollationKey(str, bool) {#getcollationkey}

Transforms the string into a comparable object according to certain collation rules.

```python
def getCollationKey(self, v : str, ignoreCase : bool) -> Comparable
```

| Parameter | Type | Description |
| --- | --- | --- |
| v | str | String value needs to be compared with others. |
| ignoreCase | bool | whether ignore case when comparing values |

**Returns:** Object can be used to compare or sort string values

### getColumnLabelsOfPivotTable() {#getcolumnlabelsofpivottable}

:deprecated: Use PivotGlobalizationSettings.GetTextOfColumnLabels() method instead.

```python
def getColumnLabelsOfPivotTable(self) -> str
```

**Returns:** str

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
| type | int | CommentTitleType. |

**Returns:** str

### getDataFieldHeaderNameOfPivotTable() {#getdatafieldheadernameofpivottable}

:deprecated: Use PivotGlobalizationSettings.GetTextOfDataFieldHeader() method instead.

```python
def getDataFieldHeaderNameOfPivotTable(self) -> str
```

**Returns:** str

### getDefaultSheetName() {#getdefaultsheetname}

Gets the default sheet name for adding worksheet automatically. Default is "Sheet".

```python
def getDefaultSheetName(self) -> str
```

**Returns:** str

### getEmptyDataName() {#getemptydataname}

:deprecated: Use PivotGlobalizationSettings.GetTextOfEmptyData() method instead.

```python
def getEmptyDataName(self) -> str
```

**Returns:** str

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

### getMultipleItemsName() {#getmultipleitemsname}

:deprecated: Use PivotGlobalizationSettings.GetTextOfMultipleItems() method instead.

```python
def getMultipleItemsName(self) -> str
```

**Returns:** str

### getPivotGrandTotalName() {#getpivotgrandtotalname}

:deprecated: Use PivotGlobalizationSettings.GetTextOfGrandTotal() method instead.

```python
def getPivotGrandTotalName(self) -> str
```

**Returns:** str

### getPivotSettings() {#getpivotsettings}

Gets the globalization settings for the pivot table.

```python
def getPivotSettings(self) -> PivotGlobalizationSettings
```

**Returns:** [PivotGlobalizationSettings](../../../asposecells.api/pivotglobalizationsettings/)

### getPivotTotalName() {#getpivottotalname}

:deprecated: Use PivotGlobalizationSettings.GetTextOfTotal() method instead.

```python
def getPivotTotalName(self) -> str
```

**Returns:** str

### getProtectionNameOfPivotTable() {#getprotectionnameofpivottable}

:deprecated: Use PivotGlobalizationSettings.GetTextOfProtectedName(string) method instead.

```python
def getProtectionNameOfPivotTable(self) -> str
```

**Returns:** str

### getRowLabelsNameOfPivotTable() {#getrowlabelsnameofpivottable}

:deprecated: Use PivotGlobalizationSettings.GetTextOfRowLabels() method instead.

```python
def getRowLabelsNameOfPivotTable(self) -> str
```

**Returns:** str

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

### getSubTotalName(int) {#getsubtotalname}

:deprecated: Use PivotGlobalizationSettings.GetTextOfSubTotal() method instead.

```python
def getSubTotalName(self, subTotalType : int) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| subTotalType | int |  |

**Returns:** str

### getTableRowTypeOfAll() {#gettablerowtypeofall}

Gets the type name of table rows that consists of all rows in referenced table. Default is "All", so in formula "#All" represents all rows in referenced table.

```python
def getTableRowTypeOfAll(self) -> str
```

**Returns:** str

### getTableRowTypeOfCurrent() {#gettablerowtypeofcurrent}

Gets the type name of table rows that consists of the current row in referenced table. Default is "This Row", so in formula "#This Row" represents the current row in referenced table.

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

Gets the type name of table rows that consists of the total row of referenced table. Default is "Totals", so in formula "#Totals" represents the total row of referenced table.

```python
def getTableRowTypeOfTotals(self) -> str
```

**Returns:** str

### getTotalName(int) {#gettotalname}

Gets the total name of the function.

```python
def getTotalName(self, functionType : int) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| functionType | int | ConsolidationFunction. The function type. |

**Returns:** The total name of the function.

### setChartSettings(ChartGlobalizationSettings) {#setchartsettings}

Sets the globalization settings for Chart.

```python
def setChartSettings(self, value : ChartGlobalizationSettings) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | ChartGlobalizationSettings |  |

**Returns:** None

### setPivotSettings(PivotGlobalizationSettings) {#setpivotsettings}

Sets the globalization settings for the pivot table.

```python
def setPivotSettings(self, value : PivotGlobalizationSettings) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | PivotGlobalizationSettings |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

