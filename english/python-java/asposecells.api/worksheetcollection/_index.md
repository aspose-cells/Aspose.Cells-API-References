---
title: "WorksheetCollection Class"
linktitle: "WorksheetCollection"
articleTitle: "WorksheetCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.WorksheetCollection class. Encapsulates a collection of Worksheet objects."
type: docs
weight: 8280
url: "/python-java/asposecells.api/worksheetcollection/"
keywords: "WorksheetCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## WorksheetCollection class

Encapsulates a collection of [Worksheet](../worksheet/) objects.

```python
class WorksheetCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(int) | Adds a worksheet to the collection. |
| [add](#add_1)() | Adds a worksheet to the collection. |
| [add](#add_2)(str) | Adds a worksheet to the collection. |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [addCopy](#addcopy)(str) | Adds a worksheet to the collection and copies data from an existed worksheet. |
| [addCopy](#addcopy_1)(int) | Adds a worksheet to the collection and copies data from an existed worksheet. |
| [addCopy](#addcopy_2)(list[Worksheet], list[str]) | Copy a group of worksheets. |
| [clear](#clear)() | Clear all worksheets. |
| [clearPivottables](#clearpivottables)() | Clears pivot tables from the spreadsheet. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [createRange](#createrange)(str, int) | Creates a Range object from an address of the range. |
| [createUnionRange](#createunionrange)(str, int) | Creates a Range object from an address of the range. |
| [get](#get)(int) | Gets the Worksheet element at the specified index. |
| [get](#get_1)(str) | Gets the Worksheet element with the specified name. |
| [getActiveSheetIndex](#getactivesheetindex)() | Represents the index of active worksheet when the spreadsheet is opened. |
| [getActiveSheetName](#getactivesheetname)() | Represents the name of active worksheet when the spreadsheet is opened. |
| [getBuiltInDocumentProperties](#getbuiltindocumentproperties)() | Returns a DocumentProperty collection that represents all the built-in document properties of the spreadsheet. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [getCustomDocumentProperties](#getcustomdocumentproperties)() | Returns a DocumentProperty collection that represents all the custom document properties of the spreadsheet. |
| [getDxfs](#getdxfs)() | Gets the master differential formatting records. |
| [getExternalLinks](#getexternallinks)() | Represents external links in a workbook. |
| [getNamedRanges](#getnamedranges)() | Gets all pre-defined named ranges in the spreadsheet. |
| [getNamedRangesAndTables](#getnamedrangesandtables)() | Gets all pre-defined named ranges in the spreadsheet. |
| [getNames](#getnames)() | Gets the collection of all the Name objects in the spreadsheet. |
| [getOleSize](#getolesize)() | Gets displayed size when Workbook file is used as an Ole object. |
| [getPivotCaches](#getpivotcaches)() | Gets all PivotCache. |
| [getRangeByName](#getrangebyname)(str) | Gets Range object by pre-defined name. |
| [getRangeByName](#getrangebyname_1)(str, int, bool) | Gets Range by pre-defined name or table's name |
| [getRevisionLogs](#getrevisionlogs)() | Represents revision logs. |
| [getSensitivityLabels](#getsensitivitylabels)() | Represents all sensitivity labels. |
| [getSheetByCodeName](#getsheetbycodename)(str) | Gets the worksheet by the code name. |
| [getTableStyles](#gettablestyles)() | Gets WorksheetCollection.getTableStyles() object. |
| [getThreadedCommentAuthors](#getthreadedcommentauthors)() | Gets the list of threaded comment authors. |
| [getWebExtensionTaskPanes](#getwebextensiontaskpanes)() | Gets the list of task panes. |
| [getWebExtensions](#getwebextensions)() | Gets the list of task panes. |
| [getXmlMaps](#getxmlmaps)() | Gets the XML maps in the workbook. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [insert](#insert)(int, int) | Insert a worksheet. |
| [insert](#insert_1)(int, int, str) | Insert a worksheet. |
| [isRefreshAllConnections](#isrefreshallconnections)() | Indicates whether refresh all connections on opening file in MS Excel. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [refreshAll](#refreshall)() | :deprecated: Use Workbook.RefreshAll() method instead. |
| [refreshPivotTables](#refreshpivottables)() | Refreshes all the PivotTables in the Excel file. |
| [refreshPivotTables](#refreshpivottables_1)(PivotTableRefreshOption) | Refreshes all the PivotTables in the Excel file. |
| [registerAddInFunction](#registeraddinfunction)(str, str, bool) | Adds addin function into the workbook |
| [registerAddInFunction](#registeraddinfunction_1)(int, str) | Adds addin function into the workbook |
| [removeAt](#removeat)(str) | Removes the element at a specified name. |
| [removeAt](#removeat_1)(int) | Removes the element at a specified index. |
| [setActiveSheetIndex](#setactivesheetindex)(int) | Represents the index of active worksheet when the spreadsheet is opened. |
| [setActiveSheetName](#setactivesheetname)(str) | Represents the name of active worksheet when the spreadsheet is opened. |
| [setOleSize](#setolesize)(Any) | Sets displayed size when Workbook file is used as an Ole object. |
| [setOleSize](#setolesize_1)(int, int, int, int) | Sets displayed size when Workbook file is used as an Ole object. |
| [setRefreshAllConnections](#setrefreshallconnections)(bool) | Indicates whether refresh all connections on opening file in MS Excel. |
| [setXmlMaps](#setxmlmaps)(XmlMapCollection) | Sets the XML maps in the workbook. |
| [sortNames](#sortnames)() | Sorts the defined names. |
| [swapSheet](#swapsheet)(int, int) | Swaps the two sheets. |

### add(int) {#add}

Adds a worksheet to the collection.

```python
def add(self, type : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int | SheetType. Worksheet type. |

**Returns:** Worksheet object index.

### add() {#add_1}

Adds a worksheet to the collection.

```python
def add(self) -> int
```

**Returns:** int

### add(str) {#add_2}

Adds a worksheet to the collection.

```python
def add(self, sheetName : str) -> Worksheet
```

| Parameter | Type | Description |
| --- | --- | --- |
| sheetName | str | Worksheet name |

**Returns:** Worksheet object.

### addCopy(str) {#addcopy}

Adds a worksheet to the collection and copies data from an existed worksheet.

```python
def addCopy(self, sheetName : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| sheetName | str | Name of source worksheet. |

**Returns:** Worksheet object index.

### addCopy(int) {#addcopy_1}

Adds a worksheet to the collection and copies data from an existed worksheet.

```python
def addCopy(self, sheetIndex : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| sheetIndex | int | Index of source worksheet. |

**Returns:** Worksheet object index.

### addCopy(list[Worksheet], list[str]) {#addcopy_2}

Copy a group of worksheets.

```python
def addCopy(self, source : list[Worksheet], destSheetNames : list[str]) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| source | list[Worksheet] | The source worksheets. |
| destSheetNames | list[str] | The names of the copied sheets. |

**Returns:** None

### clear() {#clear}

Clear all worksheets.

```python
def clear(self) -> None
```

**Returns:** None

### clearPivottables() {#clearpivottables}

Clears pivot tables from the spreadsheet.

```python
def clearPivottables(self) -> None
```

**Returns:** None

### createRange(str, int) {#createrange}

Creates a Range object from an address of the range.

```python
def createRange(self, address : str, sheetIndex : int) -> Range
```

| Parameter | Type | Description |
| --- | --- | --- |
| address | str | The address of the range. |
| sheetIndex | int | The sheet index. |

**Returns:** A Range object

### createUnionRange(str, int) {#createunionrange}

Creates a Range object from an address of the range.

```python
def createUnionRange(self, address : str, sheetIndex : int) -> UnionRange
```

| Parameter | Type | Description |
| --- | --- | --- |
| address | str | The address of the range. |
| sheetIndex | int | The sheet index. |

**Returns:** A Range object

### get(int) {#get}

Gets the Worksheet element at the specified index.

```python
def get(self, index : int) -> Worksheet
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero based index of the element. |

**Returns:** The element at the specified index.

### get(str) {#get_1}

Gets the Worksheet element with the specified name.

```python
def get(self, sheetName : str) -> Worksheet
```

| Parameter | Type | Description |
| --- | --- | --- |
| sheetName | str | Worksheet name |

**Returns:** The element with the specified name.

### getActiveSheetIndex() {#getactivesheetindex}

Represents the index of active worksheet when the spreadsheet is opened.

```python
def getActiveSheetIndex(self) -> int
```

**Returns:** int

### getActiveSheetName() {#getactivesheetname}

Represents the name of active worksheet when the spreadsheet is opened.

```python
def getActiveSheetName(self) -> str
```

**Returns:** str

### getBuiltInDocumentProperties() {#getbuiltindocumentproperties}

Returns a DocumentProperty collection that represents all the built-in document properties of the spreadsheet.

```python
def getBuiltInDocumentProperties(self) -> BuiltInDocumentPropertyCollection
```

**Returns:** [BuiltInDocumentPropertyCollection](../../../asposecells.api/builtindocumentpropertycollection/)

### getCustomDocumentProperties() {#getcustomdocumentproperties}

Returns a DocumentProperty collection that represents all the custom document properties of the spreadsheet.

```python
def getCustomDocumentProperties(self) -> CustomDocumentPropertyCollection
```

**Returns:** [CustomDocumentPropertyCollection](../../../asposecells.api/customdocumentpropertycollection/)

### getDxfs() {#getdxfs}

Gets the master differential formatting records.

```python
def getDxfs(self) -> DxfCollection
```

**Returns:** [DxfCollection](../../../asposecells.api/dxfcollection/)

### getExternalLinks() {#getexternallinks}

Represents external links in a workbook.

```python
def getExternalLinks(self) -> ExternalLinkCollection
```

**Returns:** [ExternalLinkCollection](../../../asposecells.api/externallinkcollection/)

### getNamedRanges() {#getnamedranges}

Gets all pre-defined named ranges in the spreadsheet.

```python
def getNamedRanges(self) -> list[Range]
```

**Returns:** list[Range]

### getNamedRangesAndTables() {#getnamedrangesandtables}

Gets all pre-defined named ranges in the spreadsheet.

```python
def getNamedRangesAndTables(self) -> list[Range]
```

**Returns:** list[Range]

### getNames() {#getnames}

Gets the collection of all the Name objects in the spreadsheet.

```python
def getNames(self) -> NameCollection
```

**Returns:** [NameCollection](../../../asposecells.api/namecollection/)

### getOleSize() {#getolesize}

Gets displayed size when Workbook file is used as an Ole object.

```python
def getOleSize(self) -> Any
```

**Returns:** Any

### getPivotCaches() {#getpivotcaches}

Gets all PivotCache.

```python
def getPivotCaches(self) -> PivotCacheCollection
```

**Returns:** [PivotCacheCollection](../../../asposecells.api/pivotcachecollection/)

### getRangeByName(str) {#getrangebyname}

Gets Range object by pre-defined name.

```python
def getRangeByName(self, rangeName : str) -> Range
```

| Parameter | Type | Description |
| --- | --- | --- |
| rangeName | str | Name of range. |

**Returns:** Range object.Returns null if the named range does not exist.

### getRangeByName(str, int, bool) {#getrangebyname_1}

Gets Range by pre-defined name or table's name

```python
def getRangeByName(self, rangeName : str, currentSheetIndex : int, includeTable : bool) -> Range
```

| Parameter | Type | Description |
| --- | --- | --- |
| rangeName | str | Name of range or table's name. |
| currentSheetIndex | int | The sheet index. -1 represents global . |
| includeTable | bool | Indicates whether checking all tables. |

**Returns:** [Range](../../../asposecells.api/range/)

### getRevisionLogs() {#getrevisionlogs}

Represents revision logs.

```python
def getRevisionLogs(self) -> RevisionLogCollection
```

**Returns:** [RevisionLogCollection](../../../asposecells.api/revisionlogcollection/)

### getSensitivityLabels() {#getsensitivitylabels}

Represents all sensitivity labels.

```python
def getSensitivityLabels(self) -> SensitivityLabelCollection
```

**Returns:** [SensitivityLabelCollection](../../../asposecells.api/sensitivitylabelcollection/)

### getSheetByCodeName(str) {#getsheetbycodename}

Gets the worksheet by the code name.

```python
def getSheetByCodeName(self, codeName : str) -> Worksheet
```

| Parameter | Type | Description |
| --- | --- | --- |
| codeName | str | Worksheet code name. |

**Returns:** The element with the specified code name.

### getTableStyles() {#gettablestyles}

Gets WorksheetCollection.getTableStyles() object.

```python
def getTableStyles(self) -> TableStyleCollection
```

**Returns:** [TableStyleCollection](../../../asposecells.api/tablestylecollection/)

### getThreadedCommentAuthors() {#getthreadedcommentauthors}

Gets the list of threaded comment authors.

```python
def getThreadedCommentAuthors(self) -> ThreadedCommentAuthorCollection
```

**Returns:** [ThreadedCommentAuthorCollection](../../../asposecells.api/threadedcommentauthorcollection/)

### getWebExtensionTaskPanes() {#getwebextensiontaskpanes}

Gets the list of task panes.

```python
def getWebExtensionTaskPanes(self) -> WebExtensionTaskPaneCollection
```

**Returns:** [WebExtensionTaskPaneCollection](../../../asposecells.api/webextensiontaskpanecollection/)

### getWebExtensions() {#getwebextensions}

Gets the list of task panes.

```python
def getWebExtensions(self) -> WebExtensionCollection
```

**Returns:** [WebExtensionCollection](../../../asposecells.api/webextensioncollection/)

### getXmlMaps() {#getxmlmaps}

Gets the XML maps in the workbook.

```python
def getXmlMaps(self) -> XmlMapCollection
```

**Returns:** [XmlMapCollection](../../../asposecells.api/xmlmapcollection/)

### insert(int, int) {#insert}

Insert a worksheet.

```python
def insert(self, index : int, sheetType : int) -> Worksheet
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The sheet index |
| sheetType | int | SheetType. The sheet type. |

**Returns:** Returns an inserted worksheet.

### insert(int, int, str) {#insert_1}

Insert a worksheet.

```python
def insert(self, index : int, sheetType : int, sheetName : str) -> Worksheet
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The sheet index |
| sheetType | int | SheetType. The sheet type. |
| sheetName | str | The sheet name. |

**Returns:** Returns an inserted worksheet.

### isRefreshAllConnections() {#isrefreshallconnections}

Indicates whether refresh all connections on opening file in MS Excel.

```python
def isRefreshAllConnections(self) -> bool
```

**Returns:** bool

### refreshAll() {#refreshall}

:deprecated: Use Workbook.RefreshAll() method instead.

```python
def refreshAll(self) -> None
```

**Returns:** None

### refreshPivotTables() {#refreshpivottables}

Refreshes all the PivotTables in the Excel file.

```python
def refreshPivotTables(self) -> None
```

**Returns:** None

### refreshPivotTables(PivotTableRefreshOption) {#refreshpivottables_1}

Refreshes all the PivotTables in the Excel file.

```python
def refreshPivotTables(self, option : PivotTableRefreshOption) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| option | PivotTableRefreshOption | for refreshing data source of the pivot tables. |

**Returns:** bool

### registerAddInFunction(str, str, bool) {#registeraddinfunction}

Adds addin function into the workbook

```python
def registerAddInFunction(self, addInFile : str, functionName : str, lib : bool) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| addInFile | str | the file contains the addin functions |
| functionName | str | the addin function name |
| lib | bool | whether the given addin file is in the directory or sub-directory of Workbook Add-In library. |

**Returns:** ID of the data which contains given addin function

### registerAddInFunction(int, str) {#registeraddinfunction_1}

Adds addin function into the workbook

```python
def registerAddInFunction(self, id : int, functionName : str) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| id | int | ID of the data which contains addin functions, |
| functionName | str | the addin function name |

**Returns:** URL of the addin file which contains addin functions

### removeAt(str) {#removeat}

Removes the element at a specified name.

```python
def removeAt(self, name : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | The name of the element to remove. |

**Returns:** None

### removeAt(int) {#removeat_1}

Removes the element at a specified index.

```python
def removeAt(self, index : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The index value of the element to remove. |

**Returns:** None

### setActiveSheetIndex(int) {#setactivesheetindex}

Represents the index of active worksheet when the spreadsheet is opened.

```python
def setActiveSheetIndex(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setActiveSheetName(str) {#setactivesheetname}

Represents the name of active worksheet when the spreadsheet is opened.

```python
def setActiveSheetName(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setOleSize(Any) {#setolesize}

Sets displayed size when Workbook file is used as an Ole object.

```python
def setOleSize(self, value : Any) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Any |  |

**Returns:** None

### setOleSize(int, int, int, int) {#setolesize_1}

Sets displayed size when Workbook file is used as an Ole object.

```python
def setOleSize(self, startRow : int, endRow : int, startColumn : int, endColumn : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| startRow | int | Start row index. |
| endRow | int | End row index. |
| startColumn | int | Start column index. |
| endColumn | int | End column index. |

**Returns:** None

### setRefreshAllConnections(bool) {#setrefreshallconnections}

Indicates whether refresh all connections on opening file in MS Excel.

```python
def setRefreshAllConnections(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setXmlMaps(XmlMapCollection) {#setxmlmaps}

Sets the XML maps in the workbook.

```python
def setXmlMaps(self, value : XmlMapCollection) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | XmlMapCollection |  |

**Returns:** None

### sortNames() {#sortnames}

Sorts the defined names.

```python
def sortNames(self) -> None
```

**Returns:** None

### swapSheet(int, int) {#swapsheet}

Swaps the two sheets.

```python
def swapSheet(self, sheetIndex1 : int, sheetIndex2 : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| sheetIndex1 | int | The first worksheet. |
| sheetIndex2 | int | The second worksheet. |

**Returns:** None

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

