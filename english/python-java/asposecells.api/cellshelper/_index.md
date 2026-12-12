---
title: "CellsHelper Class"
linktitle: "CellsHelper"
articleTitle: "CellsHelper"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.CellsHelper class. Provides helper functions."
type: docs
weight: 690
url: "/python-java/asposecells.api/cellshelper/"
keywords: "CellsHelper, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## CellsHelper class

Provides helper functions.

```python
class CellsHelper
```

## Methods

| Name | Description |
| --- | --- |
| [addAddInFunction](#addaddinfunction)(str, int, int, list[int], int) | :deprecated: Use WorksheetCollection.RegisterAddInFunction() methods instead. |
| [cellIndexToName](#cellindextoname)(int, int) | Gets cell name according to its row and column indexes. |
| [cellNameToIndex](#cellnametoindex)(str) | Gets the cell row and column indexes according to its name. |
| [columnIndexToName](#columnindextoname)(int) | Gets column name according to column index. |
| [columnNameToIndex](#columnnametoindex)(str) | Gets column index according to column name. |
| [convertA1FormulaToR1C1](#converta1formulator1c1)(str, int, int) | :deprecated: Use Worksheet.ConvertFormulaReferenceStyle() method instead. |
| [convertR1C1FormulaToA1](#convertr1c1formulatoa1)(str, int, int) | :deprecated: Use Worksheet.ConvertFormulaReferenceStyle() method instead. |
| [createSafeSheetName](#createsafesheetname)(str) | Checks given sheet name and create a valid one when needed. If given sheet name conforms to the rules of excel sheet name, then return it. Otherwise string will be truncated if length exceeds the limit and invalid characters will be replaced with ' ', then return the rebuilt string value. |
| [createSafeSheetName](#createsafesheetname_1)(str, str) | Checks given sheet name and create a valid one when needed. If given sheet name conforms to the rules of excel sheet name, then return it. Otherwise string will be truncated if length exceeds the limit and invalid characters will be replaced with given character, then return the rebuilt string value. |
| [getAltStartPath](#getaltstartpath)() | Gets the alternate startup path, which is referred to by some external formula references. |
| [getCacheFolder](#getcachefolder)() | Gets the folder for temporary files that may be used as data cache. |
| [getCustomImplementationFactory](#getcustomimplementationfactory)() | Gets the factory for creating instances with special implementation. |
| [getDPI](#getdpi)() | Gets the DPI of the machine. |
| [getDateTimeFromDouble](#getdatetimefromdouble)(float, bool) | Convert the double value to the date time value. |
| [getDoubleFromDateTime](#getdoublefromdatetime)(DateTime, bool) | Convert the date time to double value. |
| [getLibraryPath](#getlibrarypath)() | Gets the library path which is referred to by some external formula references. |
| [getSignificantDigits](#getsignificantdigits)() | :deprecated: Use SignificantDigitsType property instead. |
| [getSignificantDigitsType](#getsignificantdigitstype)() | Gets the default type of significant digits for outputting numeric values. Default value is SignificantDigitsType.G_17. See SignificantDigitsType |
| [getStartupPath](#getstartuppath)() | Gets the startup path, which is referred to by some external formula references. |
| [getTextWidth](#gettextwidth)(str, Font, float) | Get width of text in unit of points. |
| [getUsedColors](#getusedcolors)(Workbook) | Gets all used colors in the workbook. |
| [getVersion](#getversion)() | Get the release version. |
| [isCloudPlatform](#iscloudplatform)() | Please set this property True when running on a cloud platform, such as: Azure, AWSLambda, etc, |
| [mergeFiles](#mergefiles)(list[str], str, str) | Merges some large xls files to a xls file. |
| [needQuoteInFormula](#needquoteinformula)(str) | Indicates whether the name of the sheet should be enclosed in single quotes |
| [rowIndexToName](#rowindextoname)(int) | Gets row name according to row index. |
| [rowNameToIndex](#rownametoindex)(str) | Gets row index according to row name. |
| [setAltStartPath](#setaltstartpath)(str) | Sets the alternate startup path, which is referred to by some external formula references. |
| [setCacheFolder](#setcachefolder)(str) | Sets the folder for temporary files that may be used as data cache. |
| [setCloudPlatform](#setcloudplatform)(bool) | Please set this property True when running on a cloud platform, such as: Azure, AWSLambda, etc, |
| [setCustomImplementationFactory](#setcustomimplementationfactory)(CustomImplementationFactory) | Sets the factory for creating instances with special implementation. |
| [setDPI](#setdpi)(float) | Gets the DPI of the machine. |
| [setLibraryPath](#setlibrarypath)(str) | Sets the library path which is referred to by some external formula references. |
| [setSignificantDigits](#setsignificantdigits)(int) | :deprecated: Use SignificantDigitsType property instead. |
| [setSignificantDigitsType](#setsignificantdigitstype)(int) | Sets the default type of significant digits for outputting numeric values. Default value is SignificantDigitsType.G_17. See SignificantDigitsType |
| [setStartupPath](#setstartuppath)(str) | Sets the startup path, which is referred to by some external formula references. |

### addAddInFunction(str, int, int, list[int], int) {#addaddinfunction}

:deprecated: Use WorksheetCollection.RegisterAddInFunction() methods instead.

```python
def addAddInFunction(self, function : str, minCountOfParameters : int, maxCountOfParameters : int, paramersType : list[int], functionValueType : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| function | str |  |
| minCountOfParameters | int |  |
| maxCountOfParameters | int |  |
| paramersType | list[int] |  |
| functionValueType | int |  |

**Returns:** None

### cellIndexToName(int, int) {#cellindextoname}

Gets cell name according to its row and column indexes.

```python
def cellIndexToName(self, row : int, column : int) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | Row index. |
| column | int | Column index. |

**Returns:** Name of cell.

### cellNameToIndex(str) {#cellnametoindex}

Gets the cell row and column indexes according to its name.

```python
def cellNameToIndex(self, cellName : str) -> list[int]
```

| Parameter | Type | Description |
| --- | --- | --- |
| cellName | str | Name of cell |

**Returns:** [0] is the row index and [1] is the column index.

### columnIndexToName(int) {#columnindextoname}

Gets column name according to column index.

```python
def columnIndexToName(self, column : int) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| column | int | Column index. |

**Returns:** Name of column.

### columnNameToIndex(str) {#columnnametoindex}

Gets column index according to column name.

```python
def columnNameToIndex(self, columnName : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| columnName | str | Column name. |

**Returns:** Column index.

### convertA1FormulaToR1C1(str, int, int) {#converta1formulator1c1}

:deprecated: Use Worksheet.ConvertFormulaReferenceStyle() method instead.

```python
def convertA1FormulaToR1C1(self, formula : str, row : int, column : int) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| formula | str |  |
| row | int |  |
| column | int |  |

**Returns:** str

### convertR1C1FormulaToA1(str, int, int) {#convertr1c1formulatoa1}

:deprecated: Use Worksheet.ConvertFormulaReferenceStyle() method instead.

```python
def convertR1C1FormulaToA1(self, r1c1Formula : str, row : int, column : int) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| r1c1Formula | str |  |
| row | int |  |
| column | int |  |

**Returns:** str

### createSafeSheetName(str) {#createsafesheetname}

Checks given sheet name and create a valid one when needed. If given sheet name conforms to the rules of excel sheet name, then return it. Otherwise string will be truncated if length exceeds the limit and invalid characters will be replaced with ' ', then return the rebuilt string value.

```python
def createSafeSheetName(self, nameProposal : str) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| nameProposal | str | sheet name to be used |

**Returns:** str

### createSafeSheetName(str, str) {#createsafesheetname_1}

Checks given sheet name and create a valid one when needed. If given sheet name conforms to the rules of excel sheet name, then return it. Otherwise string will be truncated if length exceeds the limit and invalid characters will be replaced with given character, then return the rebuilt string value.

```python
def createSafeSheetName(self, nameProposal : str, replaceChar : str) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| nameProposal | str | sheet name to be used |
| replaceChar | str | character which will be used to replace invalid characters in given sheet name |

**Returns:** str

### getAltStartPath() {#getaltstartpath}

Gets the alternate startup path, which is referred to by some external formula references.

```python
def getAltStartPath(self) -> str
```

**Returns:** str

### getCacheFolder() {#getcachefolder}

Gets the folder for temporary files that may be used as data cache.

```python
def getCacheFolder(self) -> str
```

**Returns:** str

### getCustomImplementationFactory() {#getcustomimplementationfactory}

Gets the factory for creating instances with special implementation.

```python
def getCustomImplementationFactory(self) -> CustomImplementationFactory
```

**Returns:** [CustomImplementationFactory](../../../asposecells.api/customimplementationfactory/)

### getDPI() {#getdpi}

Gets the DPI of the machine.

```python
def getDPI(self) -> float
```

**Returns:** float

### getDateTimeFromDouble(float, bool) {#getdatetimefromdouble}

Convert the double value to the date time value.

```python
def getDateTimeFromDouble(self, doubleValue : float, date1904 : bool) -> DateTime
```

| Parameter | Type | Description |
| --- | --- | --- |
| doubleValue | float | The double value. |
| date1904 | bool | Date 1904 system. |

**Returns:** [DateTime](../../../asposecells.api/datetime/)

### getDoubleFromDateTime(DateTime, bool) {#getdoublefromdatetime}

Convert the date time to double value.

```python
def getDoubleFromDateTime(self, dateTime : DateTime, date1904 : bool) -> float
```

| Parameter | Type | Description |
| --- | --- | --- |
| dateTime | DateTime | The date time. |
| date1904 | bool | Date 1904 system. |

**Returns:** float

### getLibraryPath() {#getlibrarypath}

Gets the library path which is referred to by some external formula references.

```python
def getLibraryPath(self) -> str
```

**Returns:** str

### getSignificantDigits() {#getsignificantdigits}

:deprecated: Use SignificantDigitsType property instead.

```python
def getSignificantDigits(self) -> int
```

**Returns:** int

### getSignificantDigitsType() {#getsignificantdigitstype}

Gets the default type of significant digits for outputting numeric values. Default value is SignificantDigitsType.G_17. See SignificantDigitsType

```python
def getSignificantDigitsType(self) -> int
```

**Returns:** int

### getStartupPath() {#getstartuppath}

Gets the startup path, which is referred to by some external formula references.

```python
def getStartupPath(self) -> str
```

**Returns:** str

### getTextWidth(str, Font, float) {#gettextwidth}

Get width of text in unit of points.

```python
def getTextWidth(self, text : str, font : Font, scaling : float) -> float
```

| Parameter | Type | Description |
| --- | --- | --- |
| text | str | The text. |
| font | Font | The font of the text. |
| scaling | float | The scaling of text. |

**Returns:** float

### getUsedColors(Workbook) {#getusedcolors}

Gets all used colors in the workbook.

```python
def getUsedColors(self, workbook : Workbook) -> list[Color]
```

| Parameter | Type | Description |
| --- | --- | --- |
| workbook | Workbook | The workbook object. |

**Returns:** The used colors.

### getVersion() {#getversion}

Get the release version.

```python
def getVersion(self) -> str
```

**Returns:** str

### isCloudPlatform() {#iscloudplatform}

Please set this property True when running on a cloud platform, such as: Azure, AWSLambda, etc,

```python
def isCloudPlatform(self) -> bool
```

**Returns:** bool

### mergeFiles(list[str], str, str) {#mergefiles}

Merges some large xls files to a xls file.

```python
def mergeFiles(self, files : list[str], cachedFile : str, destFile : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| files | list[str] | The files. |
| cachedFile | str | The cached file. |
| destFile | str | The dest file. |

**Returns:** None

### needQuoteInFormula(str) {#needquoteinformula}

Indicates whether the name of the sheet should be enclosed in single quotes

```python
def needQuoteInFormula(self, sheetName : str) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| sheetName | str | The name of the sheet |

**Returns:** bool

### rowIndexToName(int) {#rowindextoname}

Gets row name according to row index.

```python
def rowIndexToName(self, row : int) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | Row index. |

**Returns:** Name of row.

### rowNameToIndex(str) {#rownametoindex}

Gets row index according to row name.

```python
def rowNameToIndex(self, rowName : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| rowName | str | Row name. |

**Returns:** Row index.

### setAltStartPath(str) {#setaltstartpath}

Sets the alternate startup path, which is referred to by some external formula references.

```python
def setAltStartPath(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setCacheFolder(str) {#setcachefolder}

Sets the folder for temporary files that may be used as data cache.

```python
def setCacheFolder(self, cache : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| cache | str |  |

**Returns:** None

### setCloudPlatform(bool) {#setcloudplatform}

Please set this property True when running on a cloud platform, such as: Azure, AWSLambda, etc,

```python
def setCloudPlatform(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setCustomImplementationFactory(CustomImplementationFactory) {#setcustomimplementationfactory}

Sets the factory for creating instances with special implementation.

```python
def setCustomImplementationFactory(self, value : CustomImplementationFactory) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CustomImplementationFactory |  |

**Returns:** None

### setDPI(float) {#setdpi}

Gets the DPI of the machine.

```python
def setDPI(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setLibraryPath(str) {#setlibrarypath}

Sets the library path which is referred to by some external formula references.

```python
def setLibraryPath(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setSignificantDigits(int) {#setsignificantdigits}

:deprecated: Use SignificantDigitsType property instead.

```python
def setSignificantDigits(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setSignificantDigitsType(int) {#setsignificantdigitstype}

Sets the default type of significant digits for outputting numeric values. Default value is SignificantDigitsType.G_17. See SignificantDigitsType

```python
def setSignificantDigitsType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setStartupPath(str) {#setstartuppath}

Sets the startup path, which is referred to by some external formula references.

```python
def setStartupPath(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

