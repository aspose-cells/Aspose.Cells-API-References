---
title: "OdsSaveOptions Class"
linktitle: "OdsSaveOptions"
articleTitle: "OdsSaveOptions"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.OdsSaveOptions class. Represents the options of saving ods file."
type: docs
weight: 4500
url: "/python-java/asposecells.api/odssaveoptions/"
keywords: "OdsSaveOptions, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## OdsSaveOptions class

Represents the options of saving ods file.

```python
class OdsSaveOptions : SaveOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [OdsSaveOptions](#constructor)() | Initializes a new instance of the OdsSaveOptions class. |
| [OdsSaveOptions](#constructor_1)(int) | Initializes a new instance of the OdsSaveOptions class. |

## Methods

| Name | Description |
| --- | --- |
| [getCachedFileFolder](../../asposecells.api/saveoptions/#getcachedfilefolder)() | The folder for temporary files that may be used as data cache. |
| [getCheckExcelRestriction](../../asposecells.api/saveoptions/#getcheckexcelrestriction)() | Whether check restriction of excel file when user modify cells related objects. For example, excel does not allow inputting string value longer than 32K. When you input a value longer than 32K, it will be truncated. |
| [getClearData](../../asposecells.api/saveoptions/#getcleardata)() | Make the workbook empty after saving the file. |
| [getCreateDirectory](../../asposecells.api/saveoptions/#getcreatedirectory)() | If true and the directory does not exist, the directory will be automatically created before saving the file. |
| [getEncryptDocumentProperties](../../asposecells.api/saveoptions/#getencryptdocumentproperties)() | Indicates whether encrypt document properties when saving as .xls file. The default value is true. |
| [getGeneratorType](#getgeneratortype)() | Gets the generator of the ods file. See OdsGeneratorType |
| [getIgnorePivotTables](#getignorepivottables)() | Indicates whether saving pivot tables. |
| [getMergeAreas](../../asposecells.api/saveoptions/#getmergeareas)() | Indicates whether merge the areas of conditional formatting and validation before saving the file. |
| [getOdfStrictVersion](#getodfstrictversion)() | Gets the ODF version. See OpenDocumentFormatVersionType |
| [getRefreshChartCache](../../asposecells.api/saveoptions/#getrefreshchartcache)() | Indicates whether to cache the latest data of the chart. |
| [getSaveFormat](../../asposecells.api/saveoptions/#getsaveformat)() | Gets the save file format. See SaveFormat |
| [getSortExternalNames](../../asposecells.api/saveoptions/#getsortexternalnames)() | Indicates whether sorting external defined names before saving file. |
| [getSortNames](../../asposecells.api/saveoptions/#getsortnames)() | Indicates whether sorting defined names before saving file. |
| [getUpdateSmartArt](../../asposecells.api/saveoptions/#getupdatesmartart)() | Indicates whether updating smart art setting. The default value is false. |
| [getValidateMergedAreas](../../asposecells.api/saveoptions/#getvalidatemergedareas)() | Indicates whether validate merged cells before saving the file. |
| [getWarningCallback](../../asposecells.api/saveoptions/#getwarningcallback)() | Gets warning callback. |
| [isStrictSchema11](#isstrictschema11)() | :deprecated: Use OdsSaveOptions.OdfStrictVersion property instead. |
| [setCachedFileFolder](../../asposecells.api/saveoptions/#setcachedfilefolder)(str) | The folder for temporary files that may be used as data cache. |
| [setCheckExcelRestriction](../../asposecells.api/saveoptions/#setcheckexcelrestriction)(bool) | Whether check restriction of excel file when user modify cells related objects. For example, excel does not allow inputting string value longer than 32K. When you input a value longer than 32K, it will be truncated. |
| [setClearData](../../asposecells.api/saveoptions/#setcleardata)(bool) | Make the workbook empty after saving the file. |
| [setCreateDirectory](../../asposecells.api/saveoptions/#setcreatedirectory)(bool) | If true and the directory does not exist, the directory will be automatically created before saving the file. |
| [setEncryptDocumentProperties](../../asposecells.api/saveoptions/#setencryptdocumentproperties)(bool) | Indicates whether encrypt document properties when saving as .xls file. The default value is true. |
| [setGeneratorType](#setgeneratortype)(int) | Sets the generator of the ods file. See OdsGeneratorType |
| [setIgnorePivotTables](#setignorepivottables)(bool) | Indicates whether saving pivot tables. |
| [setMergeAreas](../../asposecells.api/saveoptions/#setmergeareas)(bool) | Indicates whether merge the areas of conditional formatting and validation before saving the file. |
| [setOdfStrictVersion](#setodfstrictversion)(int) | Sets the ODF version. See OpenDocumentFormatVersionType |
| [setRefreshChartCache](../../asposecells.api/saveoptions/#setrefreshchartcache)(bool) | Indicates whether to cache the latest data of the chart. |
| [setSortExternalNames](../../asposecells.api/saveoptions/#setsortexternalnames)(bool) | Indicates whether sorting external defined names before saving file. |
| [setSortNames](../../asposecells.api/saveoptions/#setsortnames)(bool) | Indicates whether sorting defined names before saving file. |
| [setStrictSchema11](#setstrictschema11)(bool) | :deprecated: Use OdsSaveOptions.OdfStrictVersion property instead. |
| [setUpdateSmartArt](../../asposecells.api/saveoptions/#setupdatesmartart)(bool) | Indicates whether updating smart art setting. The default value is false. |
| [setValidateMergedAreas](../../asposecells.api/saveoptions/#setvalidatemergedareas)(bool) | Indicates whether validate merged cells before saving the file. |
| [setWarningCallback](../../asposecells.api/saveoptions/#setwarningcallback)(IWarningCallback) | Sets warning callback. |

### OdsSaveOptions() {#constructor}

Initializes a new instance of the OdsSaveOptions class.

### OdsSaveOptions(int) {#constructor_1}

Initializes a new instance of the OdsSaveOptions class.

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### getGeneratorType() {#getgeneratortype}

Gets the generator of the ods file. See OdsGeneratorType

```python
def getGeneratorType(self) -> int
```

**Returns:** int

### getIgnorePivotTables() {#getignorepivottables}

Indicates whether saving pivot tables.

```python
def getIgnorePivotTables(self) -> bool
```

**Returns:** bool

### getOdfStrictVersion() {#getodfstrictversion}

Gets the ODF version. See OpenDocumentFormatVersionType

```python
def getOdfStrictVersion(self) -> int
```

**Returns:** int

### isStrictSchema11() {#isstrictschema11}

:deprecated: Use OdsSaveOptions.OdfStrictVersion property instead.

```python
def isStrictSchema11(self) -> bool
```

**Returns:** bool

### setGeneratorType(int) {#setgeneratortype}

Sets the generator of the ods file. See OdsGeneratorType

```python
def setGeneratorType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setIgnorePivotTables(bool) {#setignorepivottables}

Indicates whether saving pivot tables.

```python
def setIgnorePivotTables(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setOdfStrictVersion(int) {#setodfstrictversion}

Sets the ODF version. See OpenDocumentFormatVersionType

```python
def setOdfStrictVersion(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setStrictSchema11(bool) {#setstrictschema11}

:deprecated: Use OdsSaveOptions.OdfStrictVersion property instead.

```python
def setStrictSchema11(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### See Also

* class [SaveOptions](../saveoptions/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

