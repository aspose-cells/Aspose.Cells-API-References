---
title: "JsonSaveOptions Class"
linktitle: "JsonSaveOptions"
articleTitle: "JsonSaveOptions"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.JsonSaveOptions class. Represents the options of saving the workbook as a JSON file."
type: docs
weight: 3560
url: "/python-java/asposecells.api/jsonsaveoptions/"
keywords: "JsonSaveOptions, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## JsonSaveOptions class

Represents the options of saving the workbook as a JSON file.

```python
class JsonSaveOptions : SaveOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [JsonSaveOptions](#constructor)() | Initializes a new instance of the JsonSaveOptions class. |

## Methods

| Name | Description |
| --- | --- |
| [getAlwaysExportAsJsonObject](#getalwaysexportasjsonobject)() | Indicates whether always exporting excel to json as object, even there is only a worksheet in the file. |
| [getCachedFileFolder](../../asposecells.api/saveoptions/#getcachedfilefolder)() | The folder for temporary files that may be used as data cache. |
| [getCheckExcelRestriction](../../asposecells.api/saveoptions/#getcheckexcelrestriction)() | Whether check restriction of excel file when user modify cells related objects. For example, excel does not allow inputting string value longer than 32K. When you input a value longer than 32K, it will be truncated. |
| [getClearData](../../asposecells.api/saveoptions/#getcleardata)() | Make the workbook empty after saving the file. |
| [getCreateDirectory](../../asposecells.api/saveoptions/#getcreatedirectory)() | If true and the directory does not exist, the directory will be automatically created before saving the file. |
| [getEncryptDocumentProperties](../../asposecells.api/saveoptions/#getencryptdocumentproperties)() | Indicates whether encrypt document properties when saving as .xls file. The default value is true. |
| [getExportArea](#getexportarea)() | Gets the exporting range. |
| [getExportAsString](#getexportasstring)() | Exports the string value of the cells to json. |
| [getExportEmptyCells](#getexportemptycells)() | Indicates whether exporting empty cells as null. |
| [getExportHyperlinkType](#getexporthyperlinktype)() | Represents the type of exporting hyperlink to json. See JsonExportHyperlinkType |
| [getExportNestedStructure](#getexportnestedstructure)() | Exported as parent-child hierarchy Json structure. |
| [getExportStylePool](#getexportstylepool)() | Indicates whether to export styles collectively or individually to each cell. |
| [getIndent](#getindent)() | Indicates the indent. |
| [getMergeAreas](../../asposecells.api/saveoptions/#getmergeareas)() | Indicates whether merge the areas of conditional formatting and validation before saving the file. |
| [getRefreshChartCache](../../asposecells.api/saveoptions/#getrefreshchartcache)() | Indicates whether to cache the latest data of the chart. |
| [getSaveFormat](../../asposecells.api/saveoptions/#getsaveformat)() | Gets the save file format. See SaveFormat |
| [getSchemas](#getschemas)() | The original json schema of each worksheet. |
| [getSheetIndexes](#getsheetindexes)() | Represents the indexes of exported sheets. |
| [getSkipEmptyRows](#getskipemptyrows)() | Indicates whether skipping emtpy rows. |
| [getSortExternalNames](../../asposecells.api/saveoptions/#getsortexternalnames)() | Indicates whether sorting external defined names before saving file. |
| [getSortNames](../../asposecells.api/saveoptions/#getsortnames)() | Indicates whether sorting defined names before saving file. |
| [getToExcelStruct](#gettoexcelstruct)() | Indicates whether converting to json struct of the Excel file. |
| [getUpdateSmartArt](../../asposecells.api/saveoptions/#getupdatesmartart)() | Indicates whether updating smart art setting. The default value is false. |
| [getValidateMergedAreas](../../asposecells.api/saveoptions/#getvalidatemergedareas)() | Indicates whether validate merged cells before saving the file. |
| [getWarningCallback](../../asposecells.api/saveoptions/#getwarningcallback)() | Gets warning callback. |
| [hasHeaderRow](#hasheaderrow)() | Indicates whether the range contains header row. |
| [setAlwaysExportAsJsonObject](#setalwaysexportasjsonobject)(bool) | Indicates whether always exporting excel to json as object, even there is only a worksheet in the file. |
| [setCachedFileFolder](../../asposecells.api/saveoptions/#setcachedfilefolder)(str) | The folder for temporary files that may be used as data cache. |
| [setCheckExcelRestriction](../../asposecells.api/saveoptions/#setcheckexcelrestriction)(bool) | Whether check restriction of excel file when user modify cells related objects. For example, excel does not allow inputting string value longer than 32K. When you input a value longer than 32K, it will be truncated. |
| [setClearData](../../asposecells.api/saveoptions/#setcleardata)(bool) | Make the workbook empty after saving the file. |
| [setCreateDirectory](../../asposecells.api/saveoptions/#setcreatedirectory)(bool) | If true and the directory does not exist, the directory will be automatically created before saving the file. |
| [setEncryptDocumentProperties](../../asposecells.api/saveoptions/#setencryptdocumentproperties)(bool) | Indicates whether encrypt document properties when saving as .xls file. The default value is true. |
| [setExportArea](#setexportarea)(CellArea) | Sets the exporting range. |
| [setExportAsString](#setexportasstring)(bool) | Exports the string value of the cells to json. |
| [setExportEmptyCells](#setexportemptycells)(bool) | Indicates whether exporting empty cells as null. |
| [setExportHyperlinkType](#setexporthyperlinktype)(int) | Represents the type of exporting hyperlink to json. See JsonExportHyperlinkType |
| [setExportNestedStructure](#setexportnestedstructure)(bool) | Exported as parent-child hierarchy Json structure. |
| [setExportStylePool](#setexportstylepool)(bool) | Indicates whether to export styles collectively or individually to each cell. |
| [setHasHeaderRow](#sethasheaderrow)(bool) | Indicates whether the range contains header row. |
| [setIndent](#setindent)(str) | Indicates the indent. |
| [setMergeAreas](../../asposecells.api/saveoptions/#setmergeareas)(bool) | Indicates whether merge the areas of conditional formatting and validation before saving the file. |
| [setRefreshChartCache](../../asposecells.api/saveoptions/#setrefreshchartcache)(bool) | Indicates whether to cache the latest data of the chart. |
| [setSchemas](#setschemas)(list[str]) | The original json schema of each worksheet. |
| [setSheetIndexes](#setsheetindexes)(list[int]) | Represents the indexes of exported sheets. |
| [setSkipEmptyRows](#setskipemptyrows)(bool) | Indicates whether skipping emtpy rows. |
| [setSortExternalNames](../../asposecells.api/saveoptions/#setsortexternalnames)(bool) | Indicates whether sorting external defined names before saving file. |
| [setSortNames](../../asposecells.api/saveoptions/#setsortnames)(bool) | Indicates whether sorting defined names before saving file. |
| [setToExcelStruct](#settoexcelstruct)(bool) | Indicates whether converting to json struct of the Excel file. |
| [setUpdateSmartArt](../../asposecells.api/saveoptions/#setupdatesmartart)(bool) | Indicates whether updating smart art setting. The default value is false. |
| [setValidateMergedAreas](../../asposecells.api/saveoptions/#setvalidatemergedareas)(bool) | Indicates whether validate merged cells before saving the file. |
| [setWarningCallback](../../asposecells.api/saveoptions/#setwarningcallback)(IWarningCallback) | Sets warning callback. |

### JsonSaveOptions() {#constructor}

Initializes a new instance of the JsonSaveOptions class.

### getAlwaysExportAsJsonObject() {#getalwaysexportasjsonobject}

Indicates whether always exporting excel to json as object, even there is only a worksheet in the file.

```python
def getAlwaysExportAsJsonObject(self) -> bool
```

**Returns:** bool

### getExportArea() {#getexportarea}

Gets the exporting range.

```python
def getExportArea(self) -> CellArea
```

**Returns:** [CellArea](../../../asposecells.api/cellarea/)

### getExportAsString() {#getexportasstring}

Exports the string value of the cells to json.

```python
def getExportAsString(self) -> bool
```

**Returns:** bool

### getExportEmptyCells() {#getexportemptycells}

Indicates whether exporting empty cells as null.

```python
def getExportEmptyCells(self) -> bool
```

**Returns:** bool

### getExportHyperlinkType() {#getexporthyperlinktype}

Represents the type of exporting hyperlink to json. See JsonExportHyperlinkType

```python
def getExportHyperlinkType(self) -> int
```

**Returns:** int

### getExportNestedStructure() {#getexportnestedstructure}

Exported as parent-child hierarchy Json structure.

```python
def getExportNestedStructure(self) -> bool
```

**Returns:** bool

### getExportStylePool() {#getexportstylepool}

Indicates whether to export styles collectively or individually to each cell.

```python
def getExportStylePool(self) -> bool
```

**Returns:** bool

### getIndent() {#getindent}

Indicates the indent.

```python
def getIndent(self) -> str
```

**Returns:** str

### getSchemas() {#getschemas}

The original json schema of each worksheet.

```python
def getSchemas(self) -> list[str]
```

**Returns:** list[str]

### getSheetIndexes() {#getsheetindexes}

Represents the indexes of exported sheets.

```python
def getSheetIndexes(self) -> list[int]
```

**Returns:** list[int]

### getSkipEmptyRows() {#getskipemptyrows}

Indicates whether skipping emtpy rows.

```python
def getSkipEmptyRows(self) -> bool
```

**Returns:** bool

### getToExcelStruct() {#gettoexcelstruct}

Indicates whether converting to json struct of the Excel file.

```python
def getToExcelStruct(self) -> bool
```

**Returns:** bool

### hasHeaderRow() {#hasheaderrow}

Indicates whether the range contains header row.

```python
def hasHeaderRow(self) -> bool
```

**Returns:** bool

### setAlwaysExportAsJsonObject(bool) {#setalwaysexportasjsonobject}

Indicates whether always exporting excel to json as object, even there is only a worksheet in the file.

```python
def setAlwaysExportAsJsonObject(self, value : bool) -> None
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

### setExportAsString(bool) {#setexportasstring}

Exports the string value of the cells to json.

```python
def setExportAsString(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setExportEmptyCells(bool) {#setexportemptycells}

Indicates whether exporting empty cells as null.

```python
def setExportEmptyCells(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setExportHyperlinkType(int) {#setexporthyperlinktype}

Represents the type of exporting hyperlink to json. See JsonExportHyperlinkType

```python
def setExportHyperlinkType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setExportNestedStructure(bool) {#setexportnestedstructure}

Exported as parent-child hierarchy Json structure.

```python
def setExportNestedStructure(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setExportStylePool(bool) {#setexportstylepool}

Indicates whether to export styles collectively or individually to each cell.

```python
def setExportStylePool(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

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

### setIndent(str) {#setindent}

Indicates the indent.

```python
def setIndent(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setSchemas(list[str]) {#setschemas}

The original json schema of each worksheet.

```python
def setSchemas(self, value : list[str]) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | list[str] |  |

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

### setSkipEmptyRows(bool) {#setskipemptyrows}

Indicates whether skipping emtpy rows.

```python
def setSkipEmptyRows(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setToExcelStruct(bool) {#settoexcelstruct}

Indicates whether converting to json struct of the Excel file.

```python
def setToExcelStruct(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### See Also

* class [SaveOptions](../saveoptions/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

