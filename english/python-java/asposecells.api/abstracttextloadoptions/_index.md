---
title: "AbstractTextLoadOptions Class"
linktitle: "AbstractTextLoadOptions"
articleTitle: "AbstractTextLoadOptions"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.AbstractTextLoadOptions class. Common options for loading text values"
type: docs
weight: 110
url: "/python-java/asposecells.api/abstracttextloadoptions/"
keywords: "AbstractTextLoadOptions, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## AbstractTextLoadOptions class

Common options for loading text values

```python
class AbstractTextLoadOptions : LoadOptions
```

## Methods

| Name | Description |
| --- | --- |
| [getAutoFilter](../../asposecells.api/loadoptions/#getautofilter)() | Indicates whether auto filtering the data when loading the files. |
| [getAutoFitterOptions](../../asposecells.api/loadoptions/#getautofitteroptions)() | Gets the auto fitter options |
| [getCheckDataValid](../../asposecells.api/loadoptions/#getcheckdatavalid)() | Check whether data is valid in the template file. |
| [getCheckExcelRestriction](../../asposecells.api/loadoptions/#getcheckexcelrestriction)() | Whether check restriction of excel file when user modify cells related objects. For example, excel does not allow inputting string value longer than 32K. When you input a value longer than 32K such as by Cell.PutValue(string), if this property is true, you will get an Exception. If this property is false, we will accept your input string value as the cell's value so that later you can output the complete string value for other file formats such as CSV. However, if you have set such kind of value that is invalid for excel file format, you should not save the workbook as excel file format later. Otherwise there may be unexpected error for the generated excel file. |
| [getConvertDateTimeData](#getconvertdatetimedata)() | Gets a value that indicates whether the string in text file is converted to date data. Default value is true. |
| [getConvertNumericData](#getconvertnumericdata)() | Gets a value that indicates whether the string in text file is converted to numeric data. Default value is true. |
| [getDefaultStyleSettings](../../asposecells.api/loadoptions/#getdefaultstylesettings)() | Gets the default style settings for initializing styles of the workbook |
| [getEncoding](#getencoding)() | Gets the default encoding. Only applies for csv file. |
| [getFontConfigs](../../asposecells.api/loadoptions/#getfontconfigs)() | Gets individual font configs. Only works for the Workbook which uses this LoadOptions to load. |
| [getIgnoreNotPrinted](../../asposecells.api/loadoptions/#getignorenotprinted)() | Ignore the data which are not printed if directly printing the file |
| [getIgnoreUselessShapes](../../asposecells.api/loadoptions/#getignoreuselessshapes)() | Indicates whether ignoring useless shapes. |
| [getInterruptMonitor](../../asposecells.api/loadoptions/#getinterruptmonitor)() | Gets the interrupt monitor. |
| [getKeepPrecision](#getkeepprecision)() | Indicates whether not parsing a string value if the length is 15. |
| [getKeepUnparsedData](../../asposecells.api/loadoptions/#getkeepunparseddata)() | Whether keep the unparsed data in memory for the Workbook when it is loaded from template file. Default is true. |
| [getLanguageCode](../../asposecells.api/loadoptions/#getlanguagecode)() | Gets the user interface language of the Workbook version based on CountryCode that has saved the file. See CountryCode |
| [getLightCellsDataHandler](../../asposecells.api/loadoptions/#getlightcellsdatahandler)() | The data handler for processing cells data when reading template file. |
| [getLoadFilter](../../asposecells.api/loadoptions/#getloadfilter)() | The filter to denote how to load data. |
| [getLoadFormat](../../asposecells.api/loadoptions/#getloadformat)() | Gets the load format. See LoadFormat |
| [getLoadStyleStrategy](#getloadstylestrategy)() | Indicates the strategy to apply style for parsed values when converting string value to number or datetime. See TxtLoadStyleStrategy |
| [getLocale](../../asposecells.api/loadoptions/#getlocale)() | Gets the regional settings used for the Workbook that will be loaded. |
| [getMemorySetting](../../asposecells.api/loadoptions/#getmemorysetting)() | Gets the memory mode for loaded workbook. See MemorySetting |
| [getParsingFormulaOnOpen](../../asposecells.api/loadoptions/#getparsingformulaonopen)() | Indicates whether parsing the formula when reading the file. |
| [getParsingPivotCachedRecords](../../asposecells.api/loadoptions/#getparsingpivotcachedrecords)() | Indicates whether parsing pivot cached records when loading the file. The default value is false. |
| [getPassword](../../asposecells.api/loadoptions/#getpassword)() | Gets the password of the workbook. |
| [getPreservePaddingSpacesInFormula](../../asposecells.api/loadoptions/#getpreservepaddingspacesinformula)() | Indicates whether preserve those spaces and line breaks that are padded between formula tokens while getting and setting formulas. Default value is false. |
| [getRegion](../../asposecells.api/loadoptions/#getregion)() | Gets the regional settings used for the Workbook that will be loaded. See CountryCode |
| [getStandardFont](../../asposecells.api/loadoptions/#getstandardfont)() | :deprecated: Use DefaultStyleSettings.FontName property instead. |
| [getStandardFontSize](../../asposecells.api/loadoptions/#getstandardfontsize)() | :deprecated: Use DefaultStyleSettings.FontSize property instead. |
| [getWarningCallback](../../asposecells.api/loadoptions/#getwarningcallback)() | Gets warning callback. |
| [setAutoFilter](../../asposecells.api/loadoptions/#setautofilter)(bool) | Indicates whether auto filtering the data when loading the files. |
| [setAutoFitterOptions](../../asposecells.api/loadoptions/#setautofitteroptions)(AutoFitterOptions) | Sets the auto fitter options |
| [setCheckDataValid](../../asposecells.api/loadoptions/#setcheckdatavalid)(bool) | Check whether data is valid in the template file. |
| [setCheckExcelRestriction](../../asposecells.api/loadoptions/#setcheckexcelrestriction)(bool) | Whether check restriction of excel file when user modify cells related objects. For example, excel does not allow inputting string value longer than 32K. When you input a value longer than 32K such as by Cell.PutValue(string), if this property is true, you will get an Exception. If this property is false, we will accept your input string value as the cell's value so that later you can output the complete string value for other file formats such as CSV. However, if you have set such kind of value that is invalid for excel file format, you should not save the workbook as excel file format later. Otherwise there may be unexpected error for the generated excel file. |
| [setConvertDateTimeData](#setconvertdatetimedata)(bool) | Sets a value that indicates whether the string in text file is converted to date data. Default value is true. |
| [setConvertNumericData](#setconvertnumericdata)(bool) | Sets a value that indicates whether the string in text file is converted to numeric data. Default value is true. |
| [setEncoding](#setencoding)(Encoding) | Sets the default encoding. Only applies for csv file. |
| [setFontConfigs](../../asposecells.api/loadoptions/#setfontconfigs)(IndividualFontConfigs) | Sets individual font configs. Only works for the Workbook which uses this LoadOptions to load. |
| [setIgnoreNotPrinted](../../asposecells.api/loadoptions/#setignorenotprinted)(bool) | Ignore the data which are not printed if directly printing the file |
| [setIgnoreUselessShapes](../../asposecells.api/loadoptions/#setignoreuselessshapes)(bool) | Indicates whether ignoring useless shapes. |
| [setInterruptMonitor](../../asposecells.api/loadoptions/#setinterruptmonitor)(AbstractInterruptMonitor) | Sets the interrupt monitor. |
| [setKeepPrecision](#setkeepprecision)(bool) | Indicates whether not parsing a string value if the length is 15. |
| [setKeepUnparsedData](../../asposecells.api/loadoptions/#setkeepunparseddata)(bool) | Whether keep the unparsed data in memory for the Workbook when it is loaded from template file. Default is true. |
| [setLanguageCode](../../asposecells.api/loadoptions/#setlanguagecode)(int) | Sets the user interface language of the Workbook version based on CountryCode that has saved the file. See CountryCode |
| [setLightCellsDataHandler](../../asposecells.api/loadoptions/#setlightcellsdatahandler)(LightCellsDataHandler) | The data handler for processing cells data when reading template file. |
| [setLoadFilter](../../asposecells.api/loadoptions/#setloadfilter)(LoadFilter) | The filter to denote how to load data. |
| [setLoadStyleStrategy](#setloadstylestrategy)(int) | Indicates the strategy to apply style for parsed values when converting string value to number or datetime. See TxtLoadStyleStrategy |
| [setLocale](../../asposecells.api/loadoptions/#setlocale)(Locale) | Sets the regional settings used for the Workbook that will be loaded. |
| [setMemorySetting](../../asposecells.api/loadoptions/#setmemorysetting)(int) | Sets the memory mode for loaded workbook. See MemorySetting |
| [setPaperSize](../../asposecells.api/loadoptions/#setpapersize)(int) | Sets the default print paper size from default printer's setting. |
| [setParsingFormulaOnOpen](../../asposecells.api/loadoptions/#setparsingformulaonopen)(bool) | Indicates whether parsing the formula when reading the file. |
| [setParsingPivotCachedRecords](../../asposecells.api/loadoptions/#setparsingpivotcachedrecords)(bool) | Indicates whether parsing pivot cached records when loading the file. The default value is false. |
| [setPassword](../../asposecells.api/loadoptions/#setpassword)(str) | Sets the password of the workbook. |
| [setPreservePaddingSpacesInFormula](../../asposecells.api/loadoptions/#setpreservepaddingspacesinformula)(bool) | Indicates whether preserve those spaces and line breaks that are padded between formula tokens while getting and setting formulas. Default value is false. |
| [setRegion](../../asposecells.api/loadoptions/#setregion)(int) | Sets the regional settings used for the Workbook that will be loaded. See CountryCode |
| [setStandardFont](../../asposecells.api/loadoptions/#setstandardfont)(str) | :deprecated: Use DefaultStyleSettings.FontName property instead. |
| [setStandardFontSize](../../asposecells.api/loadoptions/#setstandardfontsize)(float) | :deprecated: Use DefaultStyleSettings.FontSize property instead. |
| [setWarningCallback](../../asposecells.api/loadoptions/#setwarningcallback)(IWarningCallback) | Sets warning callback. |

### getConvertDateTimeData() {#getconvertdatetimedata}

Gets a value that indicates whether the string in text file is converted to date data. Default value is true.

```python
def getConvertDateTimeData(self) -> bool
```

**Returns:** bool

### getConvertNumericData() {#getconvertnumericdata}

Gets a value that indicates whether the string in text file is converted to numeric data. Default value is true.

```python
def getConvertNumericData(self) -> bool
```

**Returns:** bool

### getEncoding() {#getencoding}

Gets the default encoding. Only applies for csv file.

```python
def getEncoding(self) -> Encoding
```

**Returns:** [Encoding](../../../asposecells.api/encoding/)

### getKeepPrecision() {#getkeepprecision}

Indicates whether not parsing a string value if the length is 15.

```python
def getKeepPrecision(self) -> bool
```

**Returns:** bool

### getLoadStyleStrategy() {#getloadstylestrategy}

Indicates the strategy to apply style for parsed values when converting string value to number or datetime. See TxtLoadStyleStrategy

```python
def getLoadStyleStrategy(self) -> int
```

**Returns:** int

### setConvertDateTimeData(bool) {#setconvertdatetimedata}

Sets a value that indicates whether the string in text file is converted to date data. Default value is true.

```python
def setConvertDateTimeData(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setConvertNumericData(bool) {#setconvertnumericdata}

Sets a value that indicates whether the string in text file is converted to numeric data. Default value is true.

```python
def setConvertNumericData(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setEncoding(Encoding) {#setencoding}

Sets the default encoding. Only applies for csv file.

```python
def setEncoding(self, value : Encoding) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Encoding |  |

**Returns:** None

### setKeepPrecision(bool) {#setkeepprecision}

Indicates whether not parsing a string value if the length is 15.

```python
def setKeepPrecision(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setLoadStyleStrategy(int) {#setloadstylestrategy}

Indicates the strategy to apply style for parsed values when converting string value to number or datetime. See TxtLoadStyleStrategy

```python
def setLoadStyleStrategy(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### See Also

* class [LoadOptions](../loadoptions/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

