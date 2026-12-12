---
title: "TxtLoadOptions Class"
linktitle: "TxtLoadOptions"
articleTitle: "TxtLoadOptions"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.TxtLoadOptions class. Represents the options for loading text file."
type: docs
weight: 7800
url: "/python-java/asposecells.api/txtloadoptions/"
keywords: "TxtLoadOptions, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## TxtLoadOptions class

Represents the options for loading text file.

```python
class TxtLoadOptions : AbstractTextLoadOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [TxtLoadOptions](#constructor)() | Initializes a new instance of the TxtLoadOptions class. |
| [TxtLoadOptions](#constructor_1)(int) | Initializes a new instance of the TxtLoadOptions class. |

## Methods

| Name | Description |
| --- | --- |
| [getAutoFilter](../../asposecells.api/loadoptions/#getautofilter)() | Indicates whether auto filtering the data when loading the files. |
| [getAutoFitterOptions](../../asposecells.api/loadoptions/#getautofitteroptions)() | Gets the auto fitter options |
| [getCheckDataValid](../../asposecells.api/loadoptions/#getcheckdatavalid)() | Check whether data is valid in the template file. |
| [getCheckExcelRestriction](../../asposecells.api/loadoptions/#getcheckexcelrestriction)() | Whether check restriction of excel file when user modify cells related objects. For example, excel does not allow inputting string value longer than 32K. When you input a value longer than 32K such as by Cell.PutValue(string), if this property is true, you will get an Exception. If this property is false, we will accept your input string value as the cell's value so that later you can output the complete string value for other file formats such as CSV. However, if you have set such kind of value that is invalid for excel file format, you should not save the workbook as excel file format later. Otherwise there may be unexpected error for the generated excel file. |
| [getConvertDateTimeData](../../asposecells.api/abstracttextloadoptions/#getconvertdatetimedata)() | Gets a value that indicates whether the string in text file is converted to date data. Default value is true. |
| [getConvertNumericData](../../asposecells.api/abstracttextloadoptions/#getconvertnumericdata)() | Gets a value that indicates whether the string in text file is converted to numeric data. Default value is true. |
| [getDefaultStyleSettings](../../asposecells.api/loadoptions/#getdefaultstylesettings)() | Gets the default style settings for initializing styles of the workbook |
| [getEncoding](../../asposecells.api/abstracttextloadoptions/#getencoding)() | Gets the default encoding. Only applies for csv file. |
| [getExtendToNextSheet](#getextendtonextsheet)() | Whether extends data to next sheet when the rows or columns of data exceed limit. Default is false. |
| [getFontConfigs](../../asposecells.api/loadoptions/#getfontconfigs)() | Gets individual font configs. Only works for the Workbook which uses this LoadOptions to load. |
| [getHeaderColumnsCount](#getheadercolumnscount)() | The count of header columns to be repeated for extended sheets. |
| [getHeaderRowsCount](#getheaderrowscount)() | The count of header rows to be repeated for extended sheets. |
| [getIgnoreNotPrinted](../../asposecells.api/loadoptions/#getignorenotprinted)() | Ignore the data which are not printed if directly printing the file |
| [getIgnoreUselessShapes](../../asposecells.api/loadoptions/#getignoreuselessshapes)() | Indicates whether ignoring useless shapes. |
| [getInterruptMonitor](../../asposecells.api/loadoptions/#getinterruptmonitor)() | Gets the interrupt monitor. |
| [getKeepPrecision](../../asposecells.api/abstracttextloadoptions/#getkeepprecision)() | Indicates whether not parsing a string value if the length is 15. |
| [getKeepUnparsedData](../../asposecells.api/loadoptions/#getkeepunparseddata)() | Whether keep the unparsed data in memory for the Workbook when it is loaded from template file. Default is true. |
| [getLanguageCode](../../asposecells.api/loadoptions/#getlanguagecode)() | Gets the user interface language of the Workbook version based on CountryCode that has saved the file. See CountryCode |
| [getLightCellsDataHandler](../../asposecells.api/loadoptions/#getlightcellsdatahandler)() | The data handler for processing cells data when reading template file. |
| [getLoadFilter](../../asposecells.api/loadoptions/#getloadfilter)() | The filter to denote how to load data. |
| [getLoadFormat](../../asposecells.api/loadoptions/#getloadformat)() | Gets the load format. See LoadFormat |
| [getLoadStyleStrategy](../../asposecells.api/abstracttextloadoptions/#getloadstylestrategy)() | Indicates the strategy to apply style for parsed values when converting string value to number or datetime. See TxtLoadStyleStrategy |
| [getLocale](../../asposecells.api/loadoptions/#getlocale)() | Gets the regional settings used for the Workbook that will be loaded. |
| [getMaxColumnCount](#getmaxcolumncount)() | The maximum count of columns to be imported for one sheet. |
| [getMaxRowCount](#getmaxrowcount)() | The maximum count of rows to be imported for one sheet. |
| [getMemorySetting](../../asposecells.api/loadoptions/#getmemorysetting)() | Gets the memory mode for loaded workbook. See MemorySetting |
| [getParsingFormulaOnOpen](../../asposecells.api/loadoptions/#getparsingformulaonopen)() | Indicates whether parsing the formula when reading the file. |
| [getParsingPivotCachedRecords](../../asposecells.api/loadoptions/#getparsingpivotcachedrecords)() | Indicates whether parsing pivot cached records when loading the file. The default value is false. |
| [getPassword](../../asposecells.api/loadoptions/#getpassword)() | Gets the password of the workbook. |
| [getPreferredParsers](#getpreferredparsers)() | Gets preferred value parsers for loading text file. |
| [getPreservePaddingSpacesInFormula](../../asposecells.api/loadoptions/#getpreservepaddingspacesinformula)() | Indicates whether preserve those spaces and line breaks that are padded between formula tokens while getting and setting formulas. Default value is false. |
| [getRegion](../../asposecells.api/loadoptions/#getregion)() | Gets the regional settings used for the Workbook that will be loaded. See CountryCode |
| [getSeparator](#getseparator)() | Gets character separator of text file. |
| [getSeparatorString](#getseparatorstring)() | Gets a string value as separator. |
| [getStandardFont](../../asposecells.api/loadoptions/#getstandardfont)() | :deprecated: Use DefaultStyleSettings.FontName property instead. |
| [getStandardFontSize](../../asposecells.api/loadoptions/#getstandardfontsize)() | :deprecated: Use DefaultStyleSettings.FontSize property instead. |
| [getTextQualifier](#gettextqualifier)() | Specifies the text qualifier for cell values. Default qualifier is '"'. |
| [getTreatConsecutiveDelimitersAsOne](#gettreatconsecutivedelimitersasone)() | Whether consecutive delimiters should be treated as one. |
| [getTreatQuotePrefixAsValue](#gettreatquoteprefixasvalue)() | Indicates whether the leading single quote sign should be taken as part of the value of one cell. Default is true. If it is false, the leading single quote will be removed from corresponding cell's value and Style.getQuotePrefix() will be set as true for the cell. |
| [getWarningCallback](../../asposecells.api/loadoptions/#getwarningcallback)() | Gets warning callback. |
| [hasFormula](#hasformula)() | Indicates whether the text is formula if it starts with "=". |
| [hasTextQualifier](#hastextqualifier)() | Whether there is text qualifier for cell value. Default is true. |
| [isMultiEncoded](#ismultiencoded)() | True means that the file contains several encoding. |
| [setAutoFilter](../../asposecells.api/loadoptions/#setautofilter)(bool) | Indicates whether auto filtering the data when loading the files. |
| [setAutoFitterOptions](../../asposecells.api/loadoptions/#setautofitteroptions)(AutoFitterOptions) | Sets the auto fitter options |
| [setCheckDataValid](../../asposecells.api/loadoptions/#setcheckdatavalid)(bool) | Check whether data is valid in the template file. |
| [setCheckExcelRestriction](../../asposecells.api/loadoptions/#setcheckexcelrestriction)(bool) | Whether check restriction of excel file when user modify cells related objects. For example, excel does not allow inputting string value longer than 32K. When you input a value longer than 32K such as by Cell.PutValue(string), if this property is true, you will get an Exception. If this property is false, we will accept your input string value as the cell's value so that later you can output the complete string value for other file formats such as CSV. However, if you have set such kind of value that is invalid for excel file format, you should not save the workbook as excel file format later. Otherwise there may be unexpected error for the generated excel file. |
| [setConvertDateTimeData](../../asposecells.api/abstracttextloadoptions/#setconvertdatetimedata)(bool) | Sets a value that indicates whether the string in text file is converted to date data. Default value is true. |
| [setConvertNumericData](../../asposecells.api/abstracttextloadoptions/#setconvertnumericdata)(bool) | Sets a value that indicates whether the string in text file is converted to numeric data. Default value is true. |
| [setEncoding](../../asposecells.api/abstracttextloadoptions/#setencoding)(Encoding) | Sets the default encoding. Only applies for csv file. |
| [setExtendToNextSheet](#setextendtonextsheet)(bool) | Whether extends data to next sheet when the rows or columns of data exceed limit. Default is false. |
| [setFontConfigs](../../asposecells.api/loadoptions/#setfontconfigs)(IndividualFontConfigs) | Sets individual font configs. Only works for the Workbook which uses this LoadOptions to load. |
| [setHasFormula](#sethasformula)(bool) | Indicates whether the text is formula if it starts with "=". |
| [setHasTextQualifier](#sethastextqualifier)(bool) | Whether there is text qualifier for cell value. Default is true. |
| [setHeaderColumnsCount](#setheadercolumnscount)(int) | The count of header columns to be repeated for extended sheets. |
| [setHeaderRowsCount](#setheaderrowscount)(int) | The count of header rows to be repeated for extended sheets. |
| [setIgnoreNotPrinted](../../asposecells.api/loadoptions/#setignorenotprinted)(bool) | Ignore the data which are not printed if directly printing the file |
| [setIgnoreUselessShapes](../../asposecells.api/loadoptions/#setignoreuselessshapes)(bool) | Indicates whether ignoring useless shapes. |
| [setInterruptMonitor](../../asposecells.api/loadoptions/#setinterruptmonitor)(AbstractInterruptMonitor) | Sets the interrupt monitor. |
| [setKeepPrecision](../../asposecells.api/abstracttextloadoptions/#setkeepprecision)(bool) | Indicates whether not parsing a string value if the length is 15. |
| [setKeepUnparsedData](../../asposecells.api/loadoptions/#setkeepunparseddata)(bool) | Whether keep the unparsed data in memory for the Workbook when it is loaded from template file. Default is true. |
| [setLanguageCode](../../asposecells.api/loadoptions/#setlanguagecode)(int) | Sets the user interface language of the Workbook version based on CountryCode that has saved the file. See CountryCode |
| [setLightCellsDataHandler](../../asposecells.api/loadoptions/#setlightcellsdatahandler)(LightCellsDataHandler) | The data handler for processing cells data when reading template file. |
| [setLoadFilter](../../asposecells.api/loadoptions/#setloadfilter)(LoadFilter) | The filter to denote how to load data. |
| [setLoadStyleStrategy](../../asposecells.api/abstracttextloadoptions/#setloadstylestrategy)(int) | Indicates the strategy to apply style for parsed values when converting string value to number or datetime. See TxtLoadStyleStrategy |
| [setLocale](../../asposecells.api/loadoptions/#setlocale)(Locale) | Sets the regional settings used for the Workbook that will be loaded. |
| [setMaxColumnCount](#setmaxcolumncount)(int) | The maximum count of columns to be imported for one sheet. |
| [setMaxRowCount](#setmaxrowcount)(int) | The maximum count of rows to be imported for one sheet. |
| [setMemorySetting](../../asposecells.api/loadoptions/#setmemorysetting)(int) | Sets the memory mode for loaded workbook. See MemorySetting |
| [setMultiEncoded](#setmultiencoded)(bool) | True means that the file contains several encoding. |
| [setPaperSize](../../asposecells.api/loadoptions/#setpapersize)(int) | Sets the default print paper size from default printer's setting. |
| [setParsingFormulaOnOpen](../../asposecells.api/loadoptions/#setparsingformulaonopen)(bool) | Indicates whether parsing the formula when reading the file. |
| [setParsingPivotCachedRecords](../../asposecells.api/loadoptions/#setparsingpivotcachedrecords)(bool) | Indicates whether parsing pivot cached records when loading the file. The default value is false. |
| [setPassword](../../asposecells.api/loadoptions/#setpassword)(str) | Sets the password of the workbook. |
| [setPreferredParsers](#setpreferredparsers)(list[ICustomParser]) | Sets preferred value parsers for loading text file. |
| [setPreservePaddingSpacesInFormula](../../asposecells.api/loadoptions/#setpreservepaddingspacesinformula)(bool) | Indicates whether preserve those spaces and line breaks that are padded between formula tokens while getting and setting formulas. Default value is false. |
| [setRegion](../../asposecells.api/loadoptions/#setregion)(int) | Sets the regional settings used for the Workbook that will be loaded. See CountryCode |
| [setSeparator](#setseparator)(str) | Sets character separator of text file. |
| [setSeparatorString](#setseparatorstring)(str) | Sets a string value as separator. |
| [setStandardFont](../../asposecells.api/loadoptions/#setstandardfont)(str) | :deprecated: Use DefaultStyleSettings.FontName property instead. |
| [setStandardFontSize](../../asposecells.api/loadoptions/#setstandardfontsize)(float) | :deprecated: Use DefaultStyleSettings.FontSize property instead. |
| [setTextQualifier](#settextqualifier)(str) | Specifies the text qualifier for cell values. Default qualifier is '"'. |
| [setTreatConsecutiveDelimitersAsOne](#settreatconsecutivedelimitersasone)(bool) | Whether consecutive delimiters should be treated as one. |
| [setTreatQuotePrefixAsValue](#settreatquoteprefixasvalue)(bool) | Indicates whether the leading single quote sign should be taken as part of the value of one cell. Default is true. If it is false, the leading single quote will be removed from corresponding cell's value and Style.getQuotePrefix() will be set as true for the cell. |
| [setWarningCallback](../../asposecells.api/loadoptions/#setwarningcallback)(IWarningCallback) | Sets warning callback. |

### TxtLoadOptions() {#constructor}

Initializes a new instance of the TxtLoadOptions class.

### TxtLoadOptions(int) {#constructor_1}

Initializes a new instance of the TxtLoadOptions class.

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### getExtendToNextSheet() {#getextendtonextsheet}

Whether extends data to next sheet when the rows or columns of data exceed limit. Default is false.

```python
def getExtendToNextSheet(self) -> bool
```

**Returns:** bool

### getHeaderColumnsCount() {#getheadercolumnscount}

The count of header columns to be repeated for extended sheets.

```python
def getHeaderColumnsCount(self) -> int
```

**Returns:** int

### getHeaderRowsCount() {#getheaderrowscount}

The count of header rows to be repeated for extended sheets.

```python
def getHeaderRowsCount(self) -> int
```

**Returns:** int

### getMaxColumnCount() {#getmaxcolumncount}

The maximum count of columns to be imported for one sheet.

```python
def getMaxColumnCount(self) -> int
```

**Returns:** int

### getMaxRowCount() {#getmaxrowcount}

The maximum count of rows to be imported for one sheet.

```python
def getMaxRowCount(self) -> int
```

**Returns:** int

### getPreferredParsers() {#getpreferredparsers}

Gets preferred value parsers for loading text file.

```python
def getPreferredParsers(self) -> list[ICustomParser]
```

**Returns:** list[ICustomParser]

### getSeparator() {#getseparator}

Gets character separator of text file.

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

### getTextQualifier() {#gettextqualifier}

Specifies the text qualifier for cell values. Default qualifier is '"'.

```python
def getTextQualifier(self) -> str
```

**Returns:** str

### getTreatConsecutiveDelimitersAsOne() {#gettreatconsecutivedelimitersasone}

Whether consecutive delimiters should be treated as one.

```python
def getTreatConsecutiveDelimitersAsOne(self) -> bool
```

**Returns:** bool

### getTreatQuotePrefixAsValue() {#gettreatquoteprefixasvalue}

Indicates whether the leading single quote sign should be taken as part of the value of one cell. Default is true. If it is false, the leading single quote will be removed from corresponding cell's value and Style.getQuotePrefix() will be set as true for the cell.

```python
def getTreatQuotePrefixAsValue(self) -> bool
```

**Returns:** bool

### hasFormula() {#hasformula}

Indicates whether the text is formula if it starts with "=".

```python
def hasFormula(self) -> bool
```

**Returns:** bool

### hasTextQualifier() {#hastextqualifier}

Whether there is text qualifier for cell value. Default is true.

```python
def hasTextQualifier(self) -> bool
```

**Returns:** bool

### isMultiEncoded() {#ismultiencoded}

True means that the file contains several encoding.

```python
def isMultiEncoded(self) -> bool
```

**Returns:** bool

### setExtendToNextSheet(bool) {#setextendtonextsheet}

Whether extends data to next sheet when the rows or columns of data exceed limit. Default is false.

```python
def setExtendToNextSheet(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setHasFormula(bool) {#sethasformula}

Indicates whether the text is formula if it starts with "=".

```python
def setHasFormula(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setHasTextQualifier(bool) {#sethastextqualifier}

Whether there is text qualifier for cell value. Default is true.

```python
def setHasTextQualifier(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setHeaderColumnsCount(int) {#setheadercolumnscount}

The count of header columns to be repeated for extended sheets.

```python
def setHeaderColumnsCount(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setHeaderRowsCount(int) {#setheaderrowscount}

The count of header rows to be repeated for extended sheets.

```python
def setHeaderRowsCount(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setMaxColumnCount(int) {#setmaxcolumncount}

The maximum count of columns to be imported for one sheet.

```python
def setMaxColumnCount(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setMaxRowCount(int) {#setmaxrowcount}

The maximum count of rows to be imported for one sheet.

```python
def setMaxRowCount(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setMultiEncoded(bool) {#setmultiencoded}

True means that the file contains several encoding.

```python
def setMultiEncoded(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setPreferredParsers(list[ICustomParser]) {#setpreferredparsers}

Sets preferred value parsers for loading text file.

```python
def setPreferredParsers(self, value : list[ICustomParser]) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | list[ICustomParser] |  |

**Returns:** None

### setSeparator(str) {#setseparator}

Sets character separator of text file.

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

### setTextQualifier(str) {#settextqualifier}

Specifies the text qualifier for cell values. Default qualifier is '"'.

```python
def setTextQualifier(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setTreatConsecutiveDelimitersAsOne(bool) {#settreatconsecutivedelimitersasone}

Whether consecutive delimiters should be treated as one.

```python
def setTreatConsecutiveDelimitersAsOne(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setTreatQuotePrefixAsValue(bool) {#settreatquoteprefixasvalue}

Indicates whether the leading single quote sign should be taken as part of the value of one cell. Default is true. If it is false, the leading single quote will be removed from corresponding cell's value and Style.getQuotePrefix() will be set as true for the cell.

```python
def setTreatQuotePrefixAsValue(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### See Also

* class [AbstractTextLoadOptions](../abstracttextloadoptions/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

