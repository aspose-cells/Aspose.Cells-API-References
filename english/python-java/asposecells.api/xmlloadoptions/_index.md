---
title: "XmlLoadOptions Class"
linktitle: "XmlLoadOptions"
articleTitle: "XmlLoadOptions"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.XmlLoadOptions class. Represents the options of loading xml."
type: docs
weight: 8340
url: "/python-java/asposecells.api/xmlloadoptions/"
keywords: "XmlLoadOptions, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## XmlLoadOptions class

Represents the options of loading xml.

```python
class XmlLoadOptions : LoadOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [XmlLoadOptions](#constructor)() | Initializes a new instance of the XmlLoadOptions class. |
| [XmlLoadOptions](#constructor_1)(int) | Initializes a new instance of the XmlLoadOptions class. |

## Methods

| Name | Description |
| --- | --- |
| [containsMultipleWorksheets](#containsmultipleworksheets)() | Indicates whether importing xml as multiple worksheets. |
| [getAutoFilter](../../asposecells.api/loadoptions/#getautofilter)() | Indicates whether auto filtering the data when loading the files. |
| [getAutoFitterOptions](../../asposecells.api/loadoptions/#getautofitteroptions)() | Gets the auto fitter options |
| [getCheckDataValid](../../asposecells.api/loadoptions/#getcheckdatavalid)() | Check whether data is valid in the template file. |
| [getCheckExcelRestriction](../../asposecells.api/loadoptions/#getcheckexcelrestriction)() | Whether check restriction of excel file when user modify cells related objects. For example, excel does not allow inputting string value longer than 32K. When you input a value longer than 32K such as by Cell.PutValue(string), if this property is true, you will get an Exception. If this property is false, we will accept your input string value as the cell's value so that later you can output the complete string value for other file formats such as CSV. However, if you have set such kind of value that is invalid for excel file format, you should not save the workbook as excel file format later. Otherwise there may be unexpected error for the generated excel file. |
| [getConvertNumericOrDate](#getconvertnumericordate)() | Indicates whether converting the value in xml file to numeric or date. |
| [getDateFormat](#getdateformat)() | Gets the format of date value. |
| [getDefaultStyleSettings](../../asposecells.api/loadoptions/#getdefaultstylesettings)() | Gets the default style settings for initializing styles of the workbook |
| [getFontConfigs](../../asposecells.api/loadoptions/#getfontconfigs)() | Gets individual font configs. Only works for the Workbook which uses this LoadOptions to load. |
| [getIgnoreNotPrinted](../../asposecells.api/loadoptions/#getignorenotprinted)() | Ignore the data which are not printed if directly printing the file |
| [getIgnoreRootAttributes](#getignorerootattributes)() | Indicates whether ignore attributes of the root element. |
| [getIgnoreUselessShapes](../../asposecells.api/loadoptions/#getignoreuselessshapes)() | Indicates whether ignoring useless shapes. |
| [getInterruptMonitor](../../asposecells.api/loadoptions/#getinterruptmonitor)() | Gets the interrupt monitor. |
| [getKeepUnparsedData](../../asposecells.api/loadoptions/#getkeepunparseddata)() | Whether keep the unparsed data in memory for the Workbook when it is loaded from template file. Default is true. |
| [getLanguageCode](../../asposecells.api/loadoptions/#getlanguagecode)() | Gets the user interface language of the Workbook version based on CountryCode that has saved the file. See CountryCode |
| [getLightCellsDataHandler](../../asposecells.api/loadoptions/#getlightcellsdatahandler)() | The data handler for processing cells data when reading template file. |
| [getLoadFilter](../../asposecells.api/loadoptions/#getloadfilter)() | The filter to denote how to load data. |
| [getLoadFormat](../../asposecells.api/loadoptions/#getloadformat)() | Gets the load format. See LoadFormat |
| [getLocale](../../asposecells.api/loadoptions/#getlocale)() | Gets the regional settings used for the Workbook that will be loaded. |
| [getMemorySetting](../../asposecells.api/loadoptions/#getmemorysetting)() | Gets the memory mode for loaded workbook. See MemorySetting |
| [getNumberFormat](#getnumberformat)() | Gets the format of numeric value. |
| [getParsingFormulaOnOpen](../../asposecells.api/loadoptions/#getparsingformulaonopen)() | Indicates whether parsing the formula when reading the file. |
| [getParsingPivotCachedRecords](../../asposecells.api/loadoptions/#getparsingpivotcachedrecords)() | Indicates whether parsing pivot cached records when loading the file. The default value is false. |
| [getPassword](../../asposecells.api/loadoptions/#getpassword)() | Gets the password of the workbook. |
| [getPreservePaddingSpacesInFormula](../../asposecells.api/loadoptions/#getpreservepaddingspacesinformula)() | Indicates whether preserve those spaces and line breaks that are padded between formula tokens while getting and setting formulas. Default value is false. |
| [getRegion](../../asposecells.api/loadoptions/#getregion)() | Gets the regional settings used for the Workbook that will be loaded. See CountryCode |
| [getStandardFont](../../asposecells.api/loadoptions/#getstandardfont)() | :deprecated: Use DefaultStyleSettings.FontName property instead. |
| [getStandardFontSize](../../asposecells.api/loadoptions/#getstandardfontsize)() | :deprecated: Use DefaultStyleSettings.FontSize property instead. |
| [getStartCell](#getstartcell)() | Gets the start cell. |
| [getWarningCallback](../../asposecells.api/loadoptions/#getwarningcallback)() | Gets warning callback. |
| [isXmlMap](#isxmlmap)() | Indicates whether mapping xml to Excel. The default value is false. |
| [setAutoFilter](../../asposecells.api/loadoptions/#setautofilter)(bool) | Indicates whether auto filtering the data when loading the files. |
| [setAutoFitterOptions](../../asposecells.api/loadoptions/#setautofitteroptions)(AutoFitterOptions) | Sets the auto fitter options |
| [setCheckDataValid](../../asposecells.api/loadoptions/#setcheckdatavalid)(bool) | Check whether data is valid in the template file. |
| [setCheckExcelRestriction](../../asposecells.api/loadoptions/#setcheckexcelrestriction)(bool) | Whether check restriction of excel file when user modify cells related objects. For example, excel does not allow inputting string value longer than 32K. When you input a value longer than 32K such as by Cell.PutValue(string), if this property is true, you will get an Exception. If this property is false, we will accept your input string value as the cell's value so that later you can output the complete string value for other file formats such as CSV. However, if you have set such kind of value that is invalid for excel file format, you should not save the workbook as excel file format later. Otherwise there may be unexpected error for the generated excel file. |
| [setContainsMultipleWorksheets](#setcontainsmultipleworksheets)(bool) | Indicates whether importing xml as multiple worksheets. |
| [setConvertNumericOrDate](#setconvertnumericordate)(bool) | Indicates whether converting the value in xml file to numeric or date. |
| [setDateFormat](#setdateformat)(str) | Sets the format of date value. |
| [setFontConfigs](../../asposecells.api/loadoptions/#setfontconfigs)(IndividualFontConfigs) | Sets individual font configs. Only works for the Workbook which uses this LoadOptions to load. |
| [setIgnoreNotPrinted](../../asposecells.api/loadoptions/#setignorenotprinted)(bool) | Ignore the data which are not printed if directly printing the file |
| [setIgnoreRootAttributes](#setignorerootattributes)(bool) | Indicates whether ignore attributes of the root element. |
| [setIgnoreUselessShapes](../../asposecells.api/loadoptions/#setignoreuselessshapes)(bool) | Indicates whether ignoring useless shapes. |
| [setInterruptMonitor](../../asposecells.api/loadoptions/#setinterruptmonitor)(AbstractInterruptMonitor) | Sets the interrupt monitor. |
| [setKeepUnparsedData](../../asposecells.api/loadoptions/#setkeepunparseddata)(bool) | Whether keep the unparsed data in memory for the Workbook when it is loaded from template file. Default is true. |
| [setLanguageCode](../../asposecells.api/loadoptions/#setlanguagecode)(int) | Sets the user interface language of the Workbook version based on CountryCode that has saved the file. See CountryCode |
| [setLightCellsDataHandler](../../asposecells.api/loadoptions/#setlightcellsdatahandler)(LightCellsDataHandler) | The data handler for processing cells data when reading template file. |
| [setLoadFilter](../../asposecells.api/loadoptions/#setloadfilter)(LoadFilter) | The filter to denote how to load data. |
| [setLocale](../../asposecells.api/loadoptions/#setlocale)(Locale) | Sets the regional settings used for the Workbook that will be loaded. |
| [setMemorySetting](../../asposecells.api/loadoptions/#setmemorysetting)(int) | Sets the memory mode for loaded workbook. See MemorySetting |
| [setNumberFormat](#setnumberformat)(str) | Sets the format of numeric value. |
| [setPaperSize](../../asposecells.api/loadoptions/#setpapersize)(int) | Sets the default print paper size from default printer's setting. |
| [setParsingFormulaOnOpen](../../asposecells.api/loadoptions/#setparsingformulaonopen)(bool) | Indicates whether parsing the formula when reading the file. |
| [setParsingPivotCachedRecords](../../asposecells.api/loadoptions/#setparsingpivotcachedrecords)(bool) | Indicates whether parsing pivot cached records when loading the file. The default value is false. |
| [setPassword](../../asposecells.api/loadoptions/#setpassword)(str) | Sets the password of the workbook. |
| [setPreservePaddingSpacesInFormula](../../asposecells.api/loadoptions/#setpreservepaddingspacesinformula)(bool) | Indicates whether preserve those spaces and line breaks that are padded between formula tokens while getting and setting formulas. Default value is false. |
| [setRegion](../../asposecells.api/loadoptions/#setregion)(int) | Sets the regional settings used for the Workbook that will be loaded. See CountryCode |
| [setStandardFont](../../asposecells.api/loadoptions/#setstandardfont)(str) | :deprecated: Use DefaultStyleSettings.FontName property instead. |
| [setStandardFontSize](../../asposecells.api/loadoptions/#setstandardfontsize)(float) | :deprecated: Use DefaultStyleSettings.FontSize property instead. |
| [setStartCell](#setstartcell)(str) | Sets the start cell. |
| [setWarningCallback](../../asposecells.api/loadoptions/#setwarningcallback)(IWarningCallback) | Sets warning callback. |
| [setXmlMap](#setxmlmap)(bool) | Indicates whether mapping xml to Excel. The default value is false. |

### XmlLoadOptions() {#constructor}

Initializes a new instance of the XmlLoadOptions class.

### XmlLoadOptions(int) {#constructor_1}

Initializes a new instance of the XmlLoadOptions class.

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### containsMultipleWorksheets() {#containsmultipleworksheets}

Indicates whether importing xml as multiple worksheets.

```python
def containsMultipleWorksheets(self) -> bool
```

**Returns:** bool

### getConvertNumericOrDate() {#getconvertnumericordate}

Indicates whether converting the value in xml file to numeric or date.

```python
def getConvertNumericOrDate(self) -> bool
```

**Returns:** bool

### getDateFormat() {#getdateformat}

Gets the format of date value.

```python
def getDateFormat(self) -> str
```

**Returns:** str

### getIgnoreRootAttributes() {#getignorerootattributes}

Indicates whether ignore attributes of the root element.

```python
def getIgnoreRootAttributes(self) -> bool
```

**Returns:** bool

### getNumberFormat() {#getnumberformat}

Gets the format of numeric value.

```python
def getNumberFormat(self) -> str
```

**Returns:** str

### getStartCell() {#getstartcell}

Gets the start cell.

```python
def getStartCell(self) -> str
```

**Returns:** str

### isXmlMap() {#isxmlmap}

Indicates whether mapping xml to Excel. The default value is false.

```python
def isXmlMap(self) -> bool
```

**Returns:** bool

### setContainsMultipleWorksheets(bool) {#setcontainsmultipleworksheets}

Indicates whether importing xml as multiple worksheets.

```python
def setContainsMultipleWorksheets(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setConvertNumericOrDate(bool) {#setconvertnumericordate}

Indicates whether converting the value in xml file to numeric or date.

```python
def setConvertNumericOrDate(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setDateFormat(str) {#setdateformat}

Sets the format of date value.

```python
def setDateFormat(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setIgnoreRootAttributes(bool) {#setignorerootattributes}

Indicates whether ignore attributes of the root element.

```python
def setIgnoreRootAttributes(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setNumberFormat(str) {#setnumberformat}

Sets the format of numeric value.

```python
def setNumberFormat(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setStartCell(str) {#setstartcell}

Sets the start cell.

```python
def setStartCell(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setXmlMap(bool) {#setxmlmap}

Indicates whether mapping xml to Excel. The default value is false.

```python
def setXmlMap(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### See Also

* class [LoadOptions](../loadoptions/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

