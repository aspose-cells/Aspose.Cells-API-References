---
title: "SqlScriptSaveOptions Class"
linktitle: "SqlScriptSaveOptions"
articleTitle: "SqlScriptSaveOptions"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.SqlScriptSaveOptions class. Represents the options of saving sql."
type: docs
weight: 7040
url: "/python-java/asposecells.api/sqlscriptsaveoptions/"
keywords: "SqlScriptSaveOptions, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## SqlScriptSaveOptions class

Represents the options of saving sql.

```python
class SqlScriptSaveOptions : SaveOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [SqlScriptSaveOptions](#constructor)() | Initializes a new instance of the SqlScriptSaveOptions class. |

## Methods

| Name | Description |
| --- | --- |
| [getAddBlankLineBetweenRows](#getaddblanklinebetweenrows)() | Insert blank line between each data. |
| [getCachedFileFolder](../../asposecells.api/saveoptions/#getcachedfilefolder)() | The folder for temporary files that may be used as data cache. |
| [getCheckAllDataForColumnType](#getcheckalldataforcolumntype)() | Check all data to find columns' data type. |
| [getCheckExcelRestriction](../../asposecells.api/saveoptions/#getcheckexcelrestriction)() | Whether check restriction of excel file when user modify cells related objects. For example, excel does not allow inputting string value longer than 32K. When you input a value longer than 32K, it will be truncated. |
| [getCheckIfTableExists](#getcheckiftableexists)() | Check if the table name exists before creating |
| [getClearData](../../asposecells.api/saveoptions/#getcleardata)() | Make the workbook empty after saving the file. |
| [getColumnTypeMap](#getcolumntypemap)() | Gets the map of column type for different database. |
| [getCreateDirectory](../../asposecells.api/saveoptions/#getcreatedirectory)() | If true and the directory does not exist, the directory will be automatically created before saving the file. |
| [getCreateTable](#getcreatetable)() | Indicates whether exporting sql of creating table. |
| [getEncryptDocumentProperties](../../asposecells.api/saveoptions/#getencryptdocumentproperties)() | Indicates whether encrypt document properties when saving as .xls file. The default value is true. |
| [getExportArea](#getexportarea)() | Gets the exporting range. |
| [getExportAsString](#getexportasstring)() | Indicates whether exporting all data as string value. |
| [getIdName](#getidname)() | Gets the name of id column. |
| [getMergeAreas](../../asposecells.api/saveoptions/#getmergeareas)() | Indicates whether merge the areas of conditional formatting and validation before saving the file. |
| [getOperatorType](#getoperatortype)() | Gets the operator type of sql. See SqlScriptOperatorType |
| [getPrimaryKey](#getprimarykey)() | Represents which column is primary key of the data table. |
| [getRefreshChartCache](../../asposecells.api/saveoptions/#getrefreshchartcache)() | Indicates whether to cache the latest data of the chart. |
| [getSaveFormat](../../asposecells.api/saveoptions/#getsaveformat)() | Gets the save file format. See SaveFormat |
| [getSeparator](#getseparator)() | Gets character separator of sql script. |
| [getSheetIndexes](#getsheetindexes)() | Represents the indexes of exported sheets. |
| [getSortExternalNames](../../asposecells.api/saveoptions/#getsortexternalnames)() | Indicates whether sorting external defined names before saving file. |
| [getSortNames](../../asposecells.api/saveoptions/#getsortnames)() | Indicates whether sorting defined names before saving file. |
| [getStartId](#getstartid)() | Gets the start id. |
| [getTableName](#gettablename)() | Gets the table name. |
| [getUpdateSmartArt](../../asposecells.api/saveoptions/#getupdatesmartart)() | Indicates whether updating smart art setting. The default value is false. |
| [getValidateMergedAreas](../../asposecells.api/saveoptions/#getvalidatemergedareas)() | Indicates whether validate merged cells before saving the file. |
| [getWarningCallback](../../asposecells.api/saveoptions/#getwarningcallback)() | Gets warning callback. |
| [hasHeaderRow](#hasheaderrow)() | Indicates whether the range contains header row. |
| [setAddBlankLineBetweenRows](#setaddblanklinebetweenrows)(bool) | Insert blank line between each data. |
| [setCachedFileFolder](../../asposecells.api/saveoptions/#setcachedfilefolder)(str) | The folder for temporary files that may be used as data cache. |
| [setCheckAllDataForColumnType](#setcheckalldataforcolumntype)(bool) | Check all data to find columns' data type. |
| [setCheckExcelRestriction](../../asposecells.api/saveoptions/#setcheckexcelrestriction)(bool) | Whether check restriction of excel file when user modify cells related objects. For example, excel does not allow inputting string value longer than 32K. When you input a value longer than 32K, it will be truncated. |
| [setCheckIfTableExists](#setcheckiftableexists)(bool) | Check if the table name exists before creating |
| [setClearData](../../asposecells.api/saveoptions/#setcleardata)(bool) | Make the workbook empty after saving the file. |
| [setColumnTypeMap](#setcolumntypemap)(SqlScriptColumnTypeMap) | Sets the map of column type for different database. |
| [setCreateDirectory](../../asposecells.api/saveoptions/#setcreatedirectory)(bool) | If true and the directory does not exist, the directory will be automatically created before saving the file. |
| [setCreateTable](#setcreatetable)(bool) | Indicates whether exporting sql of creating table. |
| [setEncryptDocumentProperties](../../asposecells.api/saveoptions/#setencryptdocumentproperties)(bool) | Indicates whether encrypt document properties when saving as .xls file. The default value is true. |
| [setExportArea](#setexportarea)(CellArea) | Sets the exporting range. |
| [setExportAsString](#setexportasstring)(bool) | Indicates whether exporting all data as string value. |
| [setHasHeaderRow](#sethasheaderrow)(bool) | Indicates whether the range contains header row. |
| [setIdName](#setidname)(str) | Sets the name of id column. |
| [setMergeAreas](../../asposecells.api/saveoptions/#setmergeareas)(bool) | Indicates whether merge the areas of conditional formatting and validation before saving the file. |
| [setOperatorType](#setoperatortype)(int) | Sets the operator type of sql. See SqlScriptOperatorType |
| [setPrimaryKey](#setprimarykey)(int) | Represents which column is primary key of the data table. |
| [setRefreshChartCache](../../asposecells.api/saveoptions/#setrefreshchartcache)(bool) | Indicates whether to cache the latest data of the chart. |
| [setSeparator](#setseparator)(str) | Sets character separator of sql script. |
| [setSheetIndexes](#setsheetindexes)(list[int]) | Represents the indexes of exported sheets. |
| [setSortExternalNames](../../asposecells.api/saveoptions/#setsortexternalnames)(bool) | Indicates whether sorting external defined names before saving file. |
| [setSortNames](../../asposecells.api/saveoptions/#setsortnames)(bool) | Indicates whether sorting defined names before saving file. |
| [setStartId](#setstartid)(int) | Sets the start id. |
| [setTableName](#settablename)(str) | Sets the table name. |
| [setUpdateSmartArt](../../asposecells.api/saveoptions/#setupdatesmartart)(bool) | Indicates whether updating smart art setting. The default value is false. |
| [setValidateMergedAreas](../../asposecells.api/saveoptions/#setvalidatemergedareas)(bool) | Indicates whether validate merged cells before saving the file. |
| [setWarningCallback](../../asposecells.api/saveoptions/#setwarningcallback)(IWarningCallback) | Sets warning callback. |

### SqlScriptSaveOptions() {#constructor}

Initializes a new instance of the SqlScriptSaveOptions class.

### getAddBlankLineBetweenRows() {#getaddblanklinebetweenrows}

Insert blank line between each data.

```python
def getAddBlankLineBetweenRows(self) -> bool
```

**Returns:** bool

### getCheckAllDataForColumnType() {#getcheckalldataforcolumntype}

Check all data to find columns' data type.

```python
def getCheckAllDataForColumnType(self) -> bool
```

**Returns:** bool

### getCheckIfTableExists() {#getcheckiftableexists}

Check if the table name exists before creating

```python
def getCheckIfTableExists(self) -> bool
```

**Returns:** bool

### getColumnTypeMap() {#getcolumntypemap}

Gets the map of column type for different database.

```python
def getColumnTypeMap(self) -> SqlScriptColumnTypeMap
```

**Returns:** [SqlScriptColumnTypeMap](../../../asposecells.api/sqlscriptcolumntypemap/)

### getCreateTable() {#getcreatetable}

Indicates whether exporting sql of creating table.

```python
def getCreateTable(self) -> bool
```

**Returns:** bool

### getExportArea() {#getexportarea}

Gets the exporting range.

```python
def getExportArea(self) -> CellArea
```

**Returns:** [CellArea](../../../asposecells.api/cellarea/)

### getExportAsString() {#getexportasstring}

Indicates whether exporting all data as string value.

```python
def getExportAsString(self) -> bool
```

**Returns:** bool

### getIdName() {#getidname}

Gets the name of id column.

```python
def getIdName(self) -> str
```

**Returns:** str

### getOperatorType() {#getoperatortype}

Gets the operator type of sql. See SqlScriptOperatorType

```python
def getOperatorType(self) -> int
```

**Returns:** int

### getPrimaryKey() {#getprimarykey}

Represents which column is primary key of the data table.

```python
def getPrimaryKey(self) -> int
```

**Returns:** int

### getSeparator() {#getseparator}

Gets character separator of sql script.

```python
def getSeparator(self) -> str
```

**Returns:** str

### getSheetIndexes() {#getsheetindexes}

Represents the indexes of exported sheets.

```python
def getSheetIndexes(self) -> list[int]
```

**Returns:** list[int]

### getStartId() {#getstartid}

Gets the start id.

```python
def getStartId(self) -> int
```

**Returns:** int

### getTableName() {#gettablename}

Gets the table name.

```python
def getTableName(self) -> str
```

**Returns:** str

### hasHeaderRow() {#hasheaderrow}

Indicates whether the range contains header row.

```python
def hasHeaderRow(self) -> bool
```

**Returns:** bool

### setAddBlankLineBetweenRows(bool) {#setaddblanklinebetweenrows}

Insert blank line between each data.

```python
def setAddBlankLineBetweenRows(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setCheckAllDataForColumnType(bool) {#setcheckalldataforcolumntype}

Check all data to find columns' data type.

```python
def setCheckAllDataForColumnType(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setCheckIfTableExists(bool) {#setcheckiftableexists}

Check if the table name exists before creating

```python
def setCheckIfTableExists(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setColumnTypeMap(SqlScriptColumnTypeMap) {#setcolumntypemap}

Sets the map of column type for different database.

```python
def setColumnTypeMap(self, value : SqlScriptColumnTypeMap) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | SqlScriptColumnTypeMap |  |

**Returns:** None

### setCreateTable(bool) {#setcreatetable}

Indicates whether exporting sql of creating table.

```python
def setCreateTable(self, value : bool) -> None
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

Indicates whether exporting all data as string value.

```python
def setExportAsString(self, value : bool) -> None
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

### setIdName(str) {#setidname}

Sets the name of id column.

```python
def setIdName(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setOperatorType(int) {#setoperatortype}

Sets the operator type of sql. See SqlScriptOperatorType

```python
def setOperatorType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setPrimaryKey(int) {#setprimarykey}

Represents which column is primary key of the data table.

```python
def setPrimaryKey(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setSeparator(str) {#setseparator}

Sets character separator of sql script.

```python
def setSeparator(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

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

### setStartId(int) {#setstartid}

Sets the start id.

```python
def setStartId(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setTableName(str) {#settablename}

Sets the table name.

```python
def setTableName(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### See Also

* class [SaveOptions](../saveoptions/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

