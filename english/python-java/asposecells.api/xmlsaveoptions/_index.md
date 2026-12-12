---
title: "XmlSaveOptions Class"
linktitle: "XmlSaveOptions"
articleTitle: "XmlSaveOptions"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.XmlSaveOptions class. Represents the options of saving the workbook as an xml file."
type: docs
weight: 8370
url: "/python-java/asposecells.api/xmlsaveoptions/"
keywords: "XmlSaveOptions, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## XmlSaveOptions class

Represents the options of saving the workbook as an xml file.

```python
class XmlSaveOptions : SaveOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [XmlSaveOptions](#constructor)() | Initializes a new instance of the XmlSaveOptions class. |

## Methods

| Name | Description |
| --- | --- |
| [getCachedFileFolder](../../asposecells.api/saveoptions/#getcachedfilefolder)() | The folder for temporary files that may be used as data cache. |
| [getCheckExcelRestriction](../../asposecells.api/saveoptions/#getcheckexcelrestriction)() | Whether check restriction of excel file when user modify cells related objects. For example, excel does not allow inputting string value longer than 32K. When you input a value longer than 32K, it will be truncated. |
| [getClearData](../../asposecells.api/saveoptions/#getcleardata)() | Make the workbook empty after saving the file. |
| [getCreateDirectory](../../asposecells.api/saveoptions/#getcreatedirectory)() | If true and the directory does not exist, the directory will be automatically created before saving the file. |
| [getDataAsAttribute](#getdataasattribute)() | Indicates whether exporting data as attributes of element. |
| [getEncryptDocumentProperties](../../asposecells.api/saveoptions/#getencryptdocumentproperties)() | Indicates whether encrypt document properties when saving as .xls file. The default value is true. |
| [getExportArea](#getexportarea)() | Gets the exporting range. |
| [getMergeAreas](../../asposecells.api/saveoptions/#getmergeareas)() | Indicates whether merge the areas of conditional formatting and validation before saving the file. |
| [getRefreshChartCache](../../asposecells.api/saveoptions/#getrefreshchartcache)() | Indicates whether to cache the latest data of the chart. |
| [getSaveFormat](../../asposecells.api/saveoptions/#getsaveformat)() | Gets the save file format. See SaveFormat |
| [getSheetIndexes](#getsheetindexes)() | Represents the indexes of exported sheets. |
| [getSheetNameAsElementName](#getsheetnameaselementname)() | Indicates whether exporting sheet's name as the name of the element. |
| [getSortExternalNames](../../asposecells.api/saveoptions/#getsortexternalnames)() | Indicates whether sorting external defined names before saving file. |
| [getSortNames](../../asposecells.api/saveoptions/#getsortnames)() | Indicates whether sorting defined names before saving file. |
| [getUpdateSmartArt](../../asposecells.api/saveoptions/#getupdatesmartart)() | Indicates whether updating smart art setting. The default value is false. |
| [getValidateMergedAreas](../../asposecells.api/saveoptions/#getvalidatemergedareas)() | Indicates whether validate merged cells before saving the file. |
| [getWarningCallback](../../asposecells.api/saveoptions/#getwarningcallback)() | Gets warning callback. |
| [getXmlMapName](#getxmlmapname)() | Indicates whether exporting xml map in the file. |
| [hasHeaderRow](#hasheaderrow)() | Indicates whether the range contains header row. |
| [setCachedFileFolder](../../asposecells.api/saveoptions/#setcachedfilefolder)(str) | The folder for temporary files that may be used as data cache. |
| [setCheckExcelRestriction](../../asposecells.api/saveoptions/#setcheckexcelrestriction)(bool) | Whether check restriction of excel file when user modify cells related objects. For example, excel does not allow inputting string value longer than 32K. When you input a value longer than 32K, it will be truncated. |
| [setClearData](../../asposecells.api/saveoptions/#setcleardata)(bool) | Make the workbook empty after saving the file. |
| [setCreateDirectory](../../asposecells.api/saveoptions/#setcreatedirectory)(bool) | If true and the directory does not exist, the directory will be automatically created before saving the file. |
| [setDataAsAttribute](#setdataasattribute)(bool) | Indicates whether exporting data as attributes of element. |
| [setEncryptDocumentProperties](../../asposecells.api/saveoptions/#setencryptdocumentproperties)(bool) | Indicates whether encrypt document properties when saving as .xls file. The default value is true. |
| [setExportArea](#setexportarea)(CellArea) | Sets the exporting range. |
| [setHasHeaderRow](#sethasheaderrow)(bool) | Indicates whether the range contains header row. |
| [setMergeAreas](../../asposecells.api/saveoptions/#setmergeareas)(bool) | Indicates whether merge the areas of conditional formatting and validation before saving the file. |
| [setRefreshChartCache](../../asposecells.api/saveoptions/#setrefreshchartcache)(bool) | Indicates whether to cache the latest data of the chart. |
| [setSheetIndexes](#setsheetindexes)(list[int]) | Represents the indexes of exported sheets. |
| [setSheetNameAsElementName](#setsheetnameaselementname)(bool) | Indicates whether exporting sheet's name as the name of the element. |
| [setSortExternalNames](../../asposecells.api/saveoptions/#setsortexternalnames)(bool) | Indicates whether sorting external defined names before saving file. |
| [setSortNames](../../asposecells.api/saveoptions/#setsortnames)(bool) | Indicates whether sorting defined names before saving file. |
| [setUpdateSmartArt](../../asposecells.api/saveoptions/#setupdatesmartart)(bool) | Indicates whether updating smart art setting. The default value is false. |
| [setValidateMergedAreas](../../asposecells.api/saveoptions/#setvalidatemergedareas)(bool) | Indicates whether validate merged cells before saving the file. |
| [setWarningCallback](../../asposecells.api/saveoptions/#setwarningcallback)(IWarningCallback) | Sets warning callback. |
| [setXmlMapName](#setxmlmapname)(str) | Indicates whether exporting xml map in the file. |

### XmlSaveOptions() {#constructor}

Initializes a new instance of the XmlSaveOptions class.

### getDataAsAttribute() {#getdataasattribute}

Indicates whether exporting data as attributes of element.

```python
def getDataAsAttribute(self) -> bool
```

**Returns:** bool

### getExportArea() {#getexportarea}

Gets the exporting range.

```python
def getExportArea(self) -> CellArea
```

**Returns:** [CellArea](../../../asposecells.api/cellarea/)

### getSheetIndexes() {#getsheetindexes}

Represents the indexes of exported sheets.

```python
def getSheetIndexes(self) -> list[int]
```

**Returns:** list[int]

### getSheetNameAsElementName() {#getsheetnameaselementname}

Indicates whether exporting sheet's name as the name of the element.

```python
def getSheetNameAsElementName(self) -> bool
```

**Returns:** bool

### getXmlMapName() {#getxmlmapname}

Indicates whether exporting xml map in the file.

```python
def getXmlMapName(self) -> str
```

**Returns:** str

### hasHeaderRow() {#hasheaderrow}

Indicates whether the range contains header row.

```python
def hasHeaderRow(self) -> bool
```

**Returns:** bool

### setDataAsAttribute(bool) {#setdataasattribute}

Indicates whether exporting data as attributes of element.

```python
def setDataAsAttribute(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setExportArea(CellArea) {#setexportarea}

Sets the exporting range.

```python
def setExportArea(self, value : CellArea) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CellArea |  |

**Returns:** None

### setHasHeaderRow(bool) {#sethasheaderrow}

Indicates whether the range contains header row.

```python
def setHasHeaderRow(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setSheetIndexes(list[int]) {#setsheetindexes}

Represents the indexes of exported sheets.

```python
def setSheetIndexes(self, value : list[int]) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | list[int] |  |

**Returns:** None

### setSheetNameAsElementName(bool) {#setsheetnameaselementname}

Indicates whether exporting sheet's name as the name of the element.

```python
def setSheetNameAsElementName(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setXmlMapName(str) {#setxmlmapname}

Indicates whether exporting xml map in the file.

```python
def setXmlMapName(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### See Also

* class [SaveOptions](../saveoptions/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

