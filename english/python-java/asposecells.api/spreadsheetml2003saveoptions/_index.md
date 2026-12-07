---
title: "SpreadsheetML2003SaveOptions Class"
linktitle: "SpreadsheetML2003SaveOptions"
articleTitle: "SpreadsheetML2003SaveOptions"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.SpreadsheetML2003SaveOptions class. Represents the options for saving Excel 2003 spreadml file."
type: docs
weight: 6990
url: "/python-java/asposecells.api/spreadsheetml2003saveoptions/"
keywords: "SpreadsheetML2003SaveOptions, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## SpreadsheetML2003SaveOptions class

Represents the options for saving Excel 2003 spreadml file.

```python
class SpreadsheetML2003SaveOptions : SaveOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [SpreadsheetML2003SaveOptions](#constructor)() | Initializes a new instance of the SpreadsheetML2003SaveOptions class. |
| [SpreadsheetML2003SaveOptions](#constructor_1)(int) | Initializes a new instance of the SpreadsheetML2003SaveOptions class. |

## Methods

| Name | Description |
| --- | --- |
| [getCachedFileFolder](../../asposecells.api/saveoptions/#getcachedfilefolder)() | The folder for temporary files that may be used as data cache. |
| [getCheckExcelRestriction](../../asposecells.api/saveoptions/#getcheckexcelrestriction)() | Whether check restriction of excel file when user modify cells related objects. For example, excel does not allow inputting string value longer than 32K. When you input a value longer than 32K, it will be truncated. |
| [getClearData](../../asposecells.api/saveoptions/#getcleardata)() | Make the workbook empty after saving the file. |
| [getCreateDirectory](../../asposecells.api/saveoptions/#getcreatedirectory)() | If true and the directory does not exist, the directory will be automatically created before saving the file. |
| [getEncryptDocumentProperties](../../asposecells.api/saveoptions/#getencryptdocumentproperties)() | Indicates whether encrypt document properties when saving as .xls file. The default value is true. |
| [getExportColumnIndexOfCell](#getexportcolumnindexofcell)() | The default value is false, it means that column index will be ignored if the cell is contiguous to the previous cell. |
| [getLimitAsXls](#getlimitasxls)() | Limit as xls, the max row index is 65535 and the max column index is 255. |
| [getMergeAreas](../../asposecells.api/saveoptions/#getmergeareas)() | Indicates whether merge the areas of conditional formatting and validation before saving the file. |
| [getRefreshChartCache](../../asposecells.api/saveoptions/#getrefreshchartcache)() | Indicates whether to cache the latest data of the chart. |
| [getSaveFormat](../../asposecells.api/saveoptions/#getsaveformat)() | Gets the save file format. See SaveFormat |
| [getSortExternalNames](../../asposecells.api/saveoptions/#getsortexternalnames)() | Indicates whether sorting external defined names before saving file. |
| [getSortNames](../../asposecells.api/saveoptions/#getsortnames)() | Indicates whether sorting defined names before saving file. |
| [getUpdateSmartArt](../../asposecells.api/saveoptions/#getupdatesmartart)() | Indicates whether updating smart art setting. The default value is false. |
| [getValidateMergedAreas](../../asposecells.api/saveoptions/#getvalidatemergedareas)() | Indicates whether validate merged cells before saving the file. |
| [getWarningCallback](../../asposecells.api/saveoptions/#getwarningcallback)() | Gets warning callback. |
| [isIndentedFormatting](#isindentedformatting)() | Causes child elements to be indented. |
| [setCachedFileFolder](../../asposecells.api/saveoptions/#setcachedfilefolder)(str) | The folder for temporary files that may be used as data cache. |
| [setCheckExcelRestriction](../../asposecells.api/saveoptions/#setcheckexcelrestriction)(bool) | Whether check restriction of excel file when user modify cells related objects. For example, excel does not allow inputting string value longer than 32K. When you input a value longer than 32K, it will be truncated. |
| [setClearData](../../asposecells.api/saveoptions/#setcleardata)(bool) | Make the workbook empty after saving the file. |
| [setCreateDirectory](../../asposecells.api/saveoptions/#setcreatedirectory)(bool) | If true and the directory does not exist, the directory will be automatically created before saving the file. |
| [setEncryptDocumentProperties](../../asposecells.api/saveoptions/#setencryptdocumentproperties)(bool) | Indicates whether encrypt document properties when saving as .xls file. The default value is true. |
| [setExportColumnIndexOfCell](#setexportcolumnindexofcell)(bool) | The default value is false, it means that column index will be ignored if the cell is contiguous to the previous cell. |
| [setIndentedFormatting](#setindentedformatting)(bool) | Causes child elements to be indented. |
| [setLimitAsXls](#setlimitasxls)(bool) | Limit as xls, the max row index is 65535 and the max column index is 255. |
| [setMergeAreas](../../asposecells.api/saveoptions/#setmergeareas)(bool) | Indicates whether merge the areas of conditional formatting and validation before saving the file. |
| [setRefreshChartCache](../../asposecells.api/saveoptions/#setrefreshchartcache)(bool) | Indicates whether to cache the latest data of the chart. |
| [setSortExternalNames](../../asposecells.api/saveoptions/#setsortexternalnames)(bool) | Indicates whether sorting external defined names before saving file. |
| [setSortNames](../../asposecells.api/saveoptions/#setsortnames)(bool) | Indicates whether sorting defined names before saving file. |
| [setUpdateSmartArt](../../asposecells.api/saveoptions/#setupdatesmartart)(bool) | Indicates whether updating smart art setting. The default value is false. |
| [setValidateMergedAreas](../../asposecells.api/saveoptions/#setvalidatemergedareas)(bool) | Indicates whether validate merged cells before saving the file. |
| [setWarningCallback](../../asposecells.api/saveoptions/#setwarningcallback)(IWarningCallback) | Sets warning callback. |

### SpreadsheetML2003SaveOptions() {#constructor}

Initializes a new instance of the SpreadsheetML2003SaveOptions class.

### SpreadsheetML2003SaveOptions(int) {#constructor_1}

Initializes a new instance of the SpreadsheetML2003SaveOptions class.

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### getExportColumnIndexOfCell() {#getexportcolumnindexofcell}

The default value is false, it means that column index  will be ignored if the cell is contiguous to the previous cell.

```python
def getExportColumnIndexOfCell(self) -> bool
```

**Returns:** bool

### getLimitAsXls() {#getlimitasxls}

Limit as xls, the max row index is 65535 and the max column index is 255.

```python
def getLimitAsXls(self) -> bool
```

**Returns:** bool

### isIndentedFormatting() {#isindentedformatting}

Causes child elements to be indented.

```python
def isIndentedFormatting(self) -> bool
```

**Returns:** bool

### setExportColumnIndexOfCell(bool) {#setexportcolumnindexofcell}

The default value is false, it means that column index  will be ignored if the cell is contiguous to the previous cell.

```python
def setExportColumnIndexOfCell(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setIndentedFormatting(bool) {#setindentedformatting}

Causes child elements to be indented.

```python
def setIndentedFormatting(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setLimitAsXls(bool) {#setlimitasxls}

Limit as xls, the max row index is 65535 and the max column index is 255.

```python
def setLimitAsXls(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### See Also

* class [SaveOptions](../saveoptions/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

