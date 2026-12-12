---
title: "XlsSaveOptions Class"
linktitle: "XlsSaveOptions"
articleTitle: "XlsSaveOptions"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.XlsSaveOptions class. Represents the save options for the Excel 97-2003 file format: xls and xlt."
type: docs
weight: 8320
url: "/python-java/asposecells.api/xlssaveoptions/"
keywords: "XlsSaveOptions, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## XlsSaveOptions class

Represents the save options for the Excel 97-2003 file format: xls and xlt.

```python
class XlsSaveOptions : SaveOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [XlsSaveOptions](#constructor)() | Initializes a new instance of the XlsSaveOptions class. |
| [XlsSaveOptions](#constructor_1)(int) | Initializes a new instance of the XlsSaveOptions class. |

## Methods

| Name | Description |
| --- | --- |
| [getCachedFileFolder](../../asposecells.api/saveoptions/#getcachedfilefolder)() | The folder for temporary files that may be used as data cache. |
| [getCheckExcelRestriction](../../asposecells.api/saveoptions/#getcheckexcelrestriction)() | Whether check restriction of excel file when user modify cells related objects. For example, excel does not allow inputting string value longer than 32K. When you input a value longer than 32K, it will be truncated. |
| [getClearData](../../asposecells.api/saveoptions/#getcleardata)() | Make the workbook empty after saving the file. |
| [getCreateDirectory](../../asposecells.api/saveoptions/#getcreatedirectory)() | If true and the directory does not exist, the directory will be automatically created before saving the file. |
| [getEncryptDocumentProperties](../../asposecells.api/saveoptions/#getencryptdocumentproperties)() | Indicates whether encrypt document properties when saving as .xls file. The default value is true. |
| [getLightCellsDataProvider](#getlightcellsdataprovider)() | The data provider for saving workbook in light mode. |
| [getMatchColor](#getmatchcolor)() | Indicates whether matching font color because there are 56 colors in the standard color palette. |
| [getMergeAreas](../../asposecells.api/saveoptions/#getmergeareas)() | Indicates whether merge the areas of conditional formatting and validation before saving the file. |
| [getRefreshChartCache](../../asposecells.api/saveoptions/#getrefreshchartcache)() | Indicates whether to cache the latest data of the chart. |
| [getSaveFormat](../../asposecells.api/saveoptions/#getsaveformat)() | Gets the save file format. See SaveFormat |
| [getSortExternalNames](../../asposecells.api/saveoptions/#getsortexternalnames)() | Indicates whether sorting external defined names before saving file. |
| [getSortNames](../../asposecells.api/saveoptions/#getsortnames)() | Indicates whether sorting defined names before saving file. |
| [getUpdateSmartArt](../../asposecells.api/saveoptions/#getupdatesmartart)() | Indicates whether updating smart art setting. The default value is false. |
| [getValidateMergedAreas](../../asposecells.api/saveoptions/#getvalidatemergedareas)() | Indicates whether validate merged cells before saving the file. |
| [getWarningCallback](../../asposecells.api/saveoptions/#getwarningcallback)() | Gets warning callback. |
| [getWpsCompatibility](#getwpscompatibility)() | :deprecated: Use WorkbookSetting.WpsCompatibility property instead. |
| [isTemplate](#istemplate)() | :deprecated: Use XlsSaveOptions(SaveFormat.Xlt) when it is template, otherwise use XlsSaveOptions(). |
| [setCachedFileFolder](../../asposecells.api/saveoptions/#setcachedfilefolder)(str) | The folder for temporary files that may be used as data cache. |
| [setCheckExcelRestriction](../../asposecells.api/saveoptions/#setcheckexcelrestriction)(bool) | Whether check restriction of excel file when user modify cells related objects. For example, excel does not allow inputting string value longer than 32K. When you input a value longer than 32K, it will be truncated. |
| [setClearData](../../asposecells.api/saveoptions/#setcleardata)(bool) | Make the workbook empty after saving the file. |
| [setCreateDirectory](../../asposecells.api/saveoptions/#setcreatedirectory)(bool) | If true and the directory does not exist, the directory will be automatically created before saving the file. |
| [setEncryptDocumentProperties](../../asposecells.api/saveoptions/#setencryptdocumentproperties)(bool) | Indicates whether encrypt document properties when saving as .xls file. The default value is true. |
| [setLightCellsDataProvider](#setlightcellsdataprovider)(LightCellsDataProvider) | The data provider for saving workbook in light mode. |
| [setMatchColor](#setmatchcolor)(bool) | Indicates whether matching font color because there are 56 colors in the standard color palette. |
| [setMergeAreas](../../asposecells.api/saveoptions/#setmergeareas)(bool) | Indicates whether merge the areas of conditional formatting and validation before saving the file. |
| [setRefreshChartCache](../../asposecells.api/saveoptions/#setrefreshchartcache)(bool) | Indicates whether to cache the latest data of the chart. |
| [setSortExternalNames](../../asposecells.api/saveoptions/#setsortexternalnames)(bool) | Indicates whether sorting external defined names before saving file. |
| [setSortNames](../../asposecells.api/saveoptions/#setsortnames)(bool) | Indicates whether sorting defined names before saving file. |
| [setTemplate](#settemplate)(bool) | :deprecated: Use XlsSaveOptions(SaveFormat.Xlt) when it is template, otherwise use XlsSaveOptions(). |
| [setUpdateSmartArt](../../asposecells.api/saveoptions/#setupdatesmartart)(bool) | Indicates whether updating smart art setting. The default value is false. |
| [setValidateMergedAreas](../../asposecells.api/saveoptions/#setvalidatemergedareas)(bool) | Indicates whether validate merged cells before saving the file. |
| [setWarningCallback](../../asposecells.api/saveoptions/#setwarningcallback)(IWarningCallback) | Sets warning callback. |
| [setWpsCompatibility](#setwpscompatibility)(bool) | :deprecated: Use WorkbookSetting.WpsCompatibility property instead. |

### XlsSaveOptions() {#constructor}

Initializes a new instance of the XlsSaveOptions class.

### XlsSaveOptions(int) {#constructor_1}

Initializes a new instance of the XlsSaveOptions class.

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### getLightCellsDataProvider() {#getlightcellsdataprovider}

The data provider for saving workbook in light mode.

```python
def getLightCellsDataProvider(self) -> LightCellsDataProvider
```

**Returns:** [LightCellsDataProvider](../../../asposecells.api/lightcellsdataprovider/)

### getMatchColor() {#getmatchcolor}

Indicates whether matching font color because there are 56 colors in the standard color palette.

```python
def getMatchColor(self) -> bool
```

**Returns:** bool

### getWpsCompatibility() {#getwpscompatibility}

:deprecated: Use WorkbookSetting.WpsCompatibility property instead.

```python
def getWpsCompatibility(self) -> bool
```

**Returns:** bool

### isTemplate() {#istemplate}

:deprecated: Use XlsSaveOptions(SaveFormat.Xlt) when it is template, otherwise use XlsSaveOptions().

```python
def isTemplate(self) -> bool
```

**Returns:** bool

### setLightCellsDataProvider(LightCellsDataProvider) {#setlightcellsdataprovider}

The data provider for saving workbook in light mode.

```python
def setLightCellsDataProvider(self, value : LightCellsDataProvider) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | LightCellsDataProvider |  |

**Returns:** None

### setMatchColor(bool) {#setmatchcolor}

Indicates whether matching font color because there are 56 colors in the standard color palette.

```python
def setMatchColor(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setTemplate(bool) {#settemplate}

:deprecated: Use XlsSaveOptions(SaveFormat.Xlt) when it is template, otherwise use XlsSaveOptions().

```python
def setTemplate(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setWpsCompatibility(bool) {#setwpscompatibility}

:deprecated: Use WorkbookSetting.WpsCompatibility property instead.

```python
def setWpsCompatibility(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### See Also

* class [SaveOptions](../saveoptions/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

