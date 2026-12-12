---
title: "XlsbSaveOptions Class"
linktitle: "XlsbSaveOptions"
articleTitle: "XlsbSaveOptions"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.XlsbSaveOptions class. Represents the options for saving xlsb file."
type: docs
weight: 8310
url: "/python-java/asposecells.api/xlsbsaveoptions/"
keywords: "XlsbSaveOptions, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## XlsbSaveOptions class

Represents the options for saving xlsb file.

```python
class XlsbSaveOptions : SaveOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [XlsbSaveOptions](#constructor)() | Initializes a new instance of the XlsbSaveOptions class. |
| [XlsbSaveOptions](#constructor_1)(int) | Initializes a new instance of the XlsbSaveOptions class. |

## Methods

| Name | Description |
| --- | --- |
| [getCachedFileFolder](../../asposecells.api/saveoptions/#getcachedfilefolder)() | The folder for temporary files that may be used as data cache. |
| [getCheckExcelRestriction](../../asposecells.api/saveoptions/#getcheckexcelrestriction)() | Whether check restriction of excel file when user modify cells related objects. For example, excel does not allow inputting string value longer than 32K. When you input a value longer than 32K, it will be truncated. |
| [getClearData](../../asposecells.api/saveoptions/#getcleardata)() | Make the workbook empty after saving the file. |
| [getCompressionType](#getcompressiontype)() | Gets the compression type for ooxml file. See OoxmlCompressionType |
| [getCreateDirectory](../../asposecells.api/saveoptions/#getcreatedirectory)() | If true and the directory does not exist, the directory will be automatically created before saving the file. |
| [getEncryptDocumentProperties](../../asposecells.api/saveoptions/#getencryptdocumentproperties)() | Indicates whether encrypt document properties when saving as .xls file. The default value is true. |
| [getExportAllColumnIndexes](#getexportallcolumnindexes)() | Indicates whether exporting all column indexes for cells. |
| [getLightCellsDataProvider](#getlightcellsdataprovider)() | The data provider for saving workbook in light mode. |
| [getMergeAreas](../../asposecells.api/saveoptions/#getmergeareas)() | Indicates whether merge the areas of conditional formatting and validation before saving the file. |
| [getRefreshChartCache](../../asposecells.api/saveoptions/#getrefreshchartcache)() | Indicates whether to cache the latest data of the chart. |
| [getSaveFormat](../../asposecells.api/saveoptions/#getsaveformat)() | Gets the save file format. See SaveFormat |
| [getSortExternalNames](../../asposecells.api/saveoptions/#getsortexternalnames)() | Indicates whether sorting external defined names before saving file. |
| [getSortNames](../../asposecells.api/saveoptions/#getsortnames)() | Indicates whether sorting defined names before saving file. |
| [getUpdateSmartArt](../../asposecells.api/saveoptions/#getupdatesmartart)() | Indicates whether updating smart art setting. The default value is false. |
| [getValidateMergedAreas](../../asposecells.api/saveoptions/#getvalidatemergedareas)() | Indicates whether validate merged cells before saving the file. |
| [getWarningCallback](../../asposecells.api/saveoptions/#getwarningcallback)() | Gets warning callback. |
| [setCachedFileFolder](../../asposecells.api/saveoptions/#setcachedfilefolder)(str) | The folder for temporary files that may be used as data cache. |
| [setCheckExcelRestriction](../../asposecells.api/saveoptions/#setcheckexcelrestriction)(bool) | Whether check restriction of excel file when user modify cells related objects. For example, excel does not allow inputting string value longer than 32K. When you input a value longer than 32K, it will be truncated. |
| [setClearData](../../asposecells.api/saveoptions/#setcleardata)(bool) | Make the workbook empty after saving the file. |
| [setCompressionType](#setcompressiontype)(int) | Sets the compression type for ooxml file. See OoxmlCompressionType |
| [setCreateDirectory](../../asposecells.api/saveoptions/#setcreatedirectory)(bool) | If true and the directory does not exist, the directory will be automatically created before saving the file. |
| [setEncryptDocumentProperties](../../asposecells.api/saveoptions/#setencryptdocumentproperties)(bool) | Indicates whether encrypt document properties when saving as .xls file. The default value is true. |
| [setExportAllColumnIndexes](#setexportallcolumnindexes)(bool) | Indicates whether exporting all column indexes for cells. |
| [setLightCellsDataProvider](#setlightcellsdataprovider)(LightCellsDataProvider) | The data provider for saving workbook in light mode. |
| [setMergeAreas](../../asposecells.api/saveoptions/#setmergeareas)(bool) | Indicates whether merge the areas of conditional formatting and validation before saving the file. |
| [setRefreshChartCache](../../asposecells.api/saveoptions/#setrefreshchartcache)(bool) | Indicates whether to cache the latest data of the chart. |
| [setSortExternalNames](../../asposecells.api/saveoptions/#setsortexternalnames)(bool) | Indicates whether sorting external defined names before saving file. |
| [setSortNames](../../asposecells.api/saveoptions/#setsortnames)(bool) | Indicates whether sorting defined names before saving file. |
| [setUpdateSmartArt](../../asposecells.api/saveoptions/#setupdatesmartart)(bool) | Indicates whether updating smart art setting. The default value is false. |
| [setValidateMergedAreas](../../asposecells.api/saveoptions/#setvalidatemergedareas)(bool) | Indicates whether validate merged cells before saving the file. |
| [setWarningCallback](../../asposecells.api/saveoptions/#setwarningcallback)(IWarningCallback) | Sets warning callback. |

### XlsbSaveOptions() {#constructor}

Initializes a new instance of the XlsbSaveOptions class.

### XlsbSaveOptions(int) {#constructor_1}

Initializes a new instance of the XlsbSaveOptions class.

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### getCompressionType() {#getcompressiontype}

Gets the compression type for ooxml file. See OoxmlCompressionType

```python
def getCompressionType(self) -> int
```

**Returns:** int

### getExportAllColumnIndexes() {#getexportallcolumnindexes}

Indicates whether exporting all column indexes for cells.

```python
def getExportAllColumnIndexes(self) -> bool
```

**Returns:** bool

### getLightCellsDataProvider() {#getlightcellsdataprovider}

The data provider for saving workbook in light mode.

```python
def getLightCellsDataProvider(self) -> LightCellsDataProvider
```

**Returns:** [LightCellsDataProvider](../../../asposecells.api/lightcellsdataprovider/)

### setCompressionType(int) {#setcompressiontype}

Sets the compression type for ooxml file. See OoxmlCompressionType

```python
def setCompressionType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setExportAllColumnIndexes(bool) {#setexportallcolumnindexes}

Indicates whether exporting all column indexes for cells.

```python
def setExportAllColumnIndexes(self, value : bool) -> None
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

### See Also

* class [SaveOptions](../saveoptions/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

