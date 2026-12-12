---
title: "TxtSaveOptions Class"
linktitle: "TxtSaveOptions"
articleTitle: "TxtSaveOptions"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.TxtSaveOptions class. Represents the save options for csv/tab delimited/other text format."
type: docs
weight: 7820
url: "/python-java/asposecells.api/txtsaveoptions/"
keywords: "TxtSaveOptions, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## TxtSaveOptions class

Represents the save options for csv/tab delimited/other text format.

```python
class TxtSaveOptions : SaveOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [TxtSaveOptions](#constructor)() | Initializes a new instance of the TxtSaveOptions class. |
| [TxtSaveOptions](#constructor_1)(int) | Initializes a new instance of the TxtSaveOptions class. |

## Methods

| Name | Description |
| --- | --- |
| [getAlwaysQuoted](#getalwaysquoted)() | :deprecated: Use QuoteType property instead. |
| [getCachedFileFolder](../../asposecells.api/saveoptions/#getcachedfilefolder)() | The folder for temporary files that may be used as data cache. |
| [getCheckExcelRestriction](../../asposecells.api/saveoptions/#getcheckexcelrestriction)() | Whether check restriction of excel file when user modify cells related objects. For example, excel does not allow inputting string value longer than 32K. When you input a value longer than 32K, it will be truncated. |
| [getClearData](../../asposecells.api/saveoptions/#getcleardata)() | Make the workbook empty after saving the file. |
| [getCreateDirectory](../../asposecells.api/saveoptions/#getcreatedirectory)() | If true and the directory does not exist, the directory will be automatically created before saving the file. |
| [getEncoding](#getencoding)() | Gets the default encoding. |
| [getEncryptDocumentProperties](../../asposecells.api/saveoptions/#getencryptdocumentproperties)() | Indicates whether encrypt document properties when saving as .xls file. The default value is true. |
| [getExportAllSheets](#getexportallsheets)() | Indicates whether exporting all sheets to the text file. If it is false, only export the activesheet, just like MS Excel. |
| [getExportArea](#getexportarea)() | The range of cells to be exported. |
| [getExportQuotePrefix](#getexportquoteprefix)() | Indicates whether the single quote sign should be exported as part of the value of one cell when Style.getQuotePrefix() is true for it. Default is false. |
| [getFormatStrategy](#getformatstrategy)() | Gets the format strategy when exporting the cell value as string. See CellValueFormatStrategy |
| [getKeepSeparatorsForBlankRow](#getkeepseparatorsforblankrow)() | Indicates whether separators should be output for blank row. Default value is false so by default the content for blank row will be empty. |
| [getLightCellsDataProvider](#getlightcellsdataprovider)() | The data provider for saving workbook in light mode. |
| [getMergeAreas](../../asposecells.api/saveoptions/#getmergeareas)() | Indicates whether merge the areas of conditional formatting and validation before saving the file. |
| [getQuoteType](#getquotetype)() | Gets how to quote values in the exported text file. See TxtValueQuoteType |
| [getRefreshChartCache](../../asposecells.api/saveoptions/#getrefreshchartcache)() | Indicates whether to cache the latest data of the chart. |
| [getSaveFormat](../../asposecells.api/saveoptions/#getsaveformat)() | Gets the save file format. See SaveFormat |
| [getSeparator](#getseparator)() | Gets char Delimiter of text file. |
| [getSeparatorString](#getseparatorstring)() | Gets a string value as separator. |
| [getSortExternalNames](../../asposecells.api/saveoptions/#getsortexternalnames)() | Indicates whether sorting external defined names before saving file. |
| [getSortNames](../../asposecells.api/saveoptions/#getsortnames)() | Indicates whether sorting defined names before saving file. |
| [getTrimLeadingBlankRowAndColumn](#gettrimleadingblankrowandcolumn)() | Indicates whether leading blank rows and columns should be trimmed like what ms excel does. Default is true. |
| [getTrimTailingBlankCells](#gettrimtailingblankcells)() | Indicates whether tailing blank cells in one row should be trimmed. Default is false. |
| [getUpdateSmartArt](../../asposecells.api/saveoptions/#getupdatesmartart)() | Indicates whether updating smart art setting. The default value is false. |
| [getValidateMergedAreas](../../asposecells.api/saveoptions/#getvalidatemergedareas)() | Indicates whether validate merged cells before saving the file. |
| [getWarningCallback](../../asposecells.api/saveoptions/#getwarningcallback)() | Gets warning callback. |
| [setAlwaysQuoted](#setalwaysquoted)(bool) | :deprecated: Use QuoteType property instead. |
| [setCachedFileFolder](../../asposecells.api/saveoptions/#setcachedfilefolder)(str) | The folder for temporary files that may be used as data cache. |
| [setCheckExcelRestriction](../../asposecells.api/saveoptions/#setcheckexcelrestriction)(bool) | Whether check restriction of excel file when user modify cells related objects. For example, excel does not allow inputting string value longer than 32K. When you input a value longer than 32K, it will be truncated. |
| [setClearData](../../asposecells.api/saveoptions/#setcleardata)(bool) | Make the workbook empty after saving the file. |
| [setCreateDirectory](../../asposecells.api/saveoptions/#setcreatedirectory)(bool) | If true and the directory does not exist, the directory will be automatically created before saving the file. |
| [setEncoding](#setencoding)(Encoding) | Sets the default encoding. |
| [setEncryptDocumentProperties](../../asposecells.api/saveoptions/#setencryptdocumentproperties)(bool) | Indicates whether encrypt document properties when saving as .xls file. The default value is true. |
| [setExportAllSheets](#setexportallsheets)(bool) | Indicates whether exporting all sheets to the text file. If it is false, only export the activesheet, just like MS Excel. |
| [setExportArea](#setexportarea)(CellArea) | The range of cells to be exported. |
| [setExportQuotePrefix](#setexportquoteprefix)(bool) | Indicates whether the single quote sign should be exported as part of the value of one cell when Style.getQuotePrefix() is true for it. Default is false. |
| [setFormatStrategy](#setformatstrategy)(int) | Sets the format strategy when exporting the cell value as string. See CellValueFormatStrategy |
| [setKeepSeparatorsForBlankRow](#setkeepseparatorsforblankrow)(bool) | Indicates whether separators should be output for blank row. Default value is false so by default the content for blank row will be empty. |
| [setLightCellsDataProvider](#setlightcellsdataprovider)(LightCellsDataProvider) | The data provider for saving workbook in light mode. |
| [setMergeAreas](../../asposecells.api/saveoptions/#setmergeareas)(bool) | Indicates whether merge the areas of conditional formatting and validation before saving the file. |
| [setQuoteType](#setquotetype)(int) | Sets how to quote values in the exported text file. See TxtValueQuoteType |
| [setRefreshChartCache](../../asposecells.api/saveoptions/#setrefreshchartcache)(bool) | Indicates whether to cache the latest data of the chart. |
| [setSeparator](#setseparator)(str) | Sets char Delimiter of text file. |
| [setSeparatorString](#setseparatorstring)(str) | Sets a string value as separator. |
| [setSortExternalNames](../../asposecells.api/saveoptions/#setsortexternalnames)(bool) | Indicates whether sorting external defined names before saving file. |
| [setSortNames](../../asposecells.api/saveoptions/#setsortnames)(bool) | Indicates whether sorting defined names before saving file. |
| [setTrimLeadingBlankRowAndColumn](#settrimleadingblankrowandcolumn)(bool) | Indicates whether leading blank rows and columns should be trimmed like what ms excel does. Default is true. |
| [setTrimTailingBlankCells](#settrimtailingblankcells)(bool) | Indicates whether tailing blank cells in one row should be trimmed. Default is false. |
| [setUpdateSmartArt](../../asposecells.api/saveoptions/#setupdatesmartart)(bool) | Indicates whether updating smart art setting. The default value is false. |
| [setValidateMergedAreas](../../asposecells.api/saveoptions/#setvalidatemergedareas)(bool) | Indicates whether validate merged cells before saving the file. |
| [setWarningCallback](../../asposecells.api/saveoptions/#setwarningcallback)(IWarningCallback) | Sets warning callback. |

### TxtSaveOptions() {#constructor}

Initializes a new instance of the TxtSaveOptions class.

### TxtSaveOptions(int) {#constructor_1}

Initializes a new instance of the TxtSaveOptions class.

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### getAlwaysQuoted() {#getalwaysquoted}

:deprecated: Use QuoteType property instead.

```python
def getAlwaysQuoted(self) -> bool
```

**Returns:** bool

### getEncoding() {#getencoding}

Gets the default encoding.

```python
def getEncoding(self) -> Encoding
```

**Returns:** [Encoding](../../../asposecells.api/encoding/)

### getExportAllSheets() {#getexportallsheets}

Indicates whether exporting all sheets to the text file. If it is false, only export the activesheet, just like MS Excel.

```python
def getExportAllSheets(self) -> bool
```

**Returns:** bool

### getExportArea() {#getexportarea}

The range of cells to be exported.

```python
def getExportArea(self) -> CellArea
```

**Returns:** [CellArea](../../../asposecells.api/cellarea/)

### getExportQuotePrefix() {#getexportquoteprefix}

Indicates whether the single quote sign should be exported as part of the value of one cell when Style.getQuotePrefix() is true for it. Default is false.

```python
def getExportQuotePrefix(self) -> bool
```

**Returns:** bool

### getFormatStrategy() {#getformatstrategy}

Gets the format strategy when exporting the cell value as string. See CellValueFormatStrategy

```python
def getFormatStrategy(self) -> int
```

**Returns:** int

### getKeepSeparatorsForBlankRow() {#getkeepseparatorsforblankrow}

Indicates whether separators should be output for blank row. Default value is false so by default the content for blank row will be empty.

```python
def getKeepSeparatorsForBlankRow(self) -> bool
```

**Returns:** bool

### getLightCellsDataProvider() {#getlightcellsdataprovider}

The data provider for saving workbook in light mode.

```python
def getLightCellsDataProvider(self) -> LightCellsDataProvider
```

**Returns:** [LightCellsDataProvider](../../../asposecells.api/lightcellsdataprovider/)

### getQuoteType() {#getquotetype}

Gets how to quote values in the exported text file. See TxtValueQuoteType

```python
def getQuoteType(self) -> int
```

**Returns:** int

### getSeparator() {#getseparator}

Gets char Delimiter of text file.

```python
def getSeparator(self) -> str
```

**Returns:** str

### getSeparatorString() {#getseparatorstring}

Gets a string value as separator.

```python
def getSeparatorString(self) -> str
```

**Returns:** str

### getTrimLeadingBlankRowAndColumn() {#gettrimleadingblankrowandcolumn}

Indicates whether leading blank rows and columns should be trimmed like what ms excel does. Default is true.

```python
def getTrimLeadingBlankRowAndColumn(self) -> bool
```

**Returns:** bool

### getTrimTailingBlankCells() {#gettrimtailingblankcells}

Indicates whether tailing blank cells in one row should be trimmed. Default is false.

```python
def getTrimTailingBlankCells(self) -> bool
```

**Returns:** bool

### setAlwaysQuoted(bool) {#setalwaysquoted}

:deprecated: Use QuoteType property instead.

```python
def setAlwaysQuoted(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setEncoding(Encoding) {#setencoding}

Sets the default encoding.

```python
def setEncoding(self, value : Encoding) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Encoding |  |

**Returns:** None

### setExportAllSheets(bool) {#setexportallsheets}

Indicates whether exporting all sheets to the text file. If it is false, only export the activesheet, just like MS Excel.

```python
def setExportAllSheets(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setExportArea(CellArea) {#setexportarea}

The range of cells to be exported.

```python
def setExportArea(self, value : CellArea) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CellArea |  |

**Returns:** None

### setExportQuotePrefix(bool) {#setexportquoteprefix}

Indicates whether the single quote sign should be exported as part of the value of one cell when Style.getQuotePrefix() is true for it. Default is false.

```python
def setExportQuotePrefix(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setFormatStrategy(int) {#setformatstrategy}

Sets the format strategy when exporting the cell value as string. See CellValueFormatStrategy

```python
def setFormatStrategy(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setKeepSeparatorsForBlankRow(bool) {#setkeepseparatorsforblankrow}

Indicates whether separators should be output for blank row. Default value is false so by default the content for blank row will be empty.

```python
def setKeepSeparatorsForBlankRow(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setLightCellsDataProvider(LightCellsDataProvider) {#setlightcellsdataprovider}

The data provider for saving workbook in light mode.

```python
def setLightCellsDataProvider(self, value : LightCellsDataProvider) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | LightCellsDataProvider |  |

**Returns:** None

### setQuoteType(int) {#setquotetype}

Sets how to quote values in the exported text file. See TxtValueQuoteType

```python
def setQuoteType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setSeparator(str) {#setseparator}

Sets char Delimiter of text file.

```python
def setSeparator(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setSeparatorString(str) {#setseparatorstring}

Sets a string value as separator.

```python
def setSeparatorString(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setTrimLeadingBlankRowAndColumn(bool) {#settrimleadingblankrowandcolumn}

Indicates whether leading blank rows and columns should be trimmed like what ms excel does. Default is true.

```python
def setTrimLeadingBlankRowAndColumn(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setTrimTailingBlankCells(bool) {#settrimtailingblankcells}

Indicates whether tailing blank cells in one row should be trimmed. Default is false.

```python
def setTrimTailingBlankCells(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### See Also

* class [SaveOptions](../saveoptions/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

