---
title: "LoadOptions Class"
linktitle: "LoadOptions"
articleTitle: "LoadOptions"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.LoadOptions class. Represents the options of loading the file."
type: docs
weight: 3880
url: "/python-java/asposecells.api/loadoptions/"
keywords: "LoadOptions, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## LoadOptions class

Represents the options of loading the file.

```python
class LoadOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [LoadOptions](#constructor)() | Initializes a new instance of the LoadOptions class. |
| [LoadOptions](#constructor_1)(int) | Initializes a new instance of the LoadOptions class. |

## Methods

| Name | Description |
| --- | --- |
| [getAutoFilter](#getautofilter)() | Indicates whether auto filtering the data when loading the files. |
| [getAutoFitterOptions](#getautofitteroptions)() | Gets the auto fitter options |
| [getCheckDataValid](#getcheckdatavalid)() | Check whether data is valid in the template file. |
| [getCheckExcelRestriction](#getcheckexcelrestriction)() | Whether check restriction of excel file when user modify cells related objects. For example, excel does not allow inputting string value longer than 32K. When you input a value longer than 32K such as by Cell.PutValue(string), if this property is true, you will get an Exception. If this property is false, we will accept your input string value as the cell's value so that later you can output the complete string value for other file formats such as CSV. However, if you have set such kind of value that is invalid for excel file format, you should not save the workbook as excel file format later. Otherwise there may be unexpected error for the generated excel file. |
| [getDefaultStyleSettings](#getdefaultstylesettings)() | Gets the default style settings for initializing styles of the workbook |
| [getFontConfigs](#getfontconfigs)() | Gets individual font configs. Only works for the Workbook which uses this LoadOptions to load. |
| [getIgnoreNotPrinted](#getignorenotprinted)() | Ignore the data which are not printed if directly printing the file |
| [getIgnoreUselessShapes](#getignoreuselessshapes)() | Indicates whether ignoring useless shapes. |
| [getInterruptMonitor](#getinterruptmonitor)() | Gets the interrupt monitor. |
| [getKeepUnparsedData](#getkeepunparseddata)() | Whether keep the unparsed data in memory for the Workbook when it is loaded from template file. Default is true. |
| [getLanguageCode](#getlanguagecode)() | Gets the user interface language of the Workbook version based on CountryCode that has saved the file. See CountryCode |
| [getLightCellsDataHandler](#getlightcellsdatahandler)() | The data handler for processing cells data when reading template file. |
| [getLoadFilter](#getloadfilter)() | The filter to denote how to load data. |
| [getLoadFormat](#getloadformat)() | Gets the load format. See LoadFormat |
| [getLocale](#getlocale)() | Gets the regional settings used for the Workbook that will be loaded. |
| [getMemorySetting](#getmemorysetting)() | Gets the memory mode for loaded workbook. See MemorySetting |
| [getParsingFormulaOnOpen](#getparsingformulaonopen)() | Indicates whether parsing the formula when reading the file. |
| [getParsingPivotCachedRecords](#getparsingpivotcachedrecords)() | Indicates whether parsing pivot cached records when loading the file. The default value is false. |
| [getPassword](#getpassword)() | Gets the password of the workbook. |
| [getPreservePaddingSpacesInFormula](#getpreservepaddingspacesinformula)() | Indicates whether preserve those spaces and line breaks that are padded between formula tokens while getting and setting formulas. Default value is false. |
| [getRegion](#getregion)() | Gets the regional settings used for the Workbook that will be loaded. See CountryCode |
| [getStandardFont](#getstandardfont)() | :deprecated: Use DefaultStyleSettings.FontName property instead. |
| [getStandardFontSize](#getstandardfontsize)() | :deprecated: Use DefaultStyleSettings.FontSize property instead. |
| [getWarningCallback](#getwarningcallback)() | Gets warning callback. |
| [setAutoFilter](#setautofilter)(bool) | Indicates whether auto filtering the data when loading the files. |
| [setAutoFitterOptions](#setautofitteroptions)(AutoFitterOptions) | Sets the auto fitter options |
| [setCheckDataValid](#setcheckdatavalid)(bool) | Check whether data is valid in the template file. |
| [setCheckExcelRestriction](#setcheckexcelrestriction)(bool) | Whether check restriction of excel file when user modify cells related objects. For example, excel does not allow inputting string value longer than 32K. When you input a value longer than 32K such as by Cell.PutValue(string), if this property is true, you will get an Exception. If this property is false, we will accept your input string value as the cell's value so that later you can output the complete string value for other file formats such as CSV. However, if you have set such kind of value that is invalid for excel file format, you should not save the workbook as excel file format later. Otherwise there may be unexpected error for the generated excel file. |
| [setFontConfigs](#setfontconfigs)(IndividualFontConfigs) | Sets individual font configs. Only works for the Workbook which uses this LoadOptions to load. |
| [setIgnoreNotPrinted](#setignorenotprinted)(bool) | Ignore the data which are not printed if directly printing the file |
| [setIgnoreUselessShapes](#setignoreuselessshapes)(bool) | Indicates whether ignoring useless shapes. |
| [setInterruptMonitor](#setinterruptmonitor)(AbstractInterruptMonitor) | Sets the interrupt monitor. |
| [setKeepUnparsedData](#setkeepunparseddata)(bool) | Whether keep the unparsed data in memory for the Workbook when it is loaded from template file. Default is true. |
| [setLanguageCode](#setlanguagecode)(int) | Sets the user interface language of the Workbook version based on CountryCode that has saved the file. See CountryCode |
| [setLightCellsDataHandler](#setlightcellsdatahandler)(LightCellsDataHandler) | The data handler for processing cells data when reading template file. |
| [setLoadFilter](#setloadfilter)(LoadFilter) | The filter to denote how to load data. |
| [setLocale](#setlocale)(Locale) | Sets the regional settings used for the Workbook that will be loaded. |
| [setMemorySetting](#setmemorysetting)(int) | Sets the memory mode for loaded workbook. See MemorySetting |
| [setPaperSize](#setpapersize)(int) | Sets the default print paper size from default printer's setting. |
| [setParsingFormulaOnOpen](#setparsingformulaonopen)(bool) | Indicates whether parsing the formula when reading the file. |
| [setParsingPivotCachedRecords](#setparsingpivotcachedrecords)(bool) | Indicates whether parsing pivot cached records when loading the file. The default value is false. |
| [setPassword](#setpassword)(str) | Sets the password of the workbook. |
| [setPreservePaddingSpacesInFormula](#setpreservepaddingspacesinformula)(bool) | Indicates whether preserve those spaces and line breaks that are padded between formula tokens while getting and setting formulas. Default value is false. |
| [setRegion](#setregion)(int) | Sets the regional settings used for the Workbook that will be loaded. See CountryCode |
| [setStandardFont](#setstandardfont)(str) | :deprecated: Use DefaultStyleSettings.FontName property instead. |
| [setStandardFontSize](#setstandardfontsize)(float) | :deprecated: Use DefaultStyleSettings.FontSize property instead. |
| [setWarningCallback](#setwarningcallback)(IWarningCallback) | Sets warning callback. |

### LoadOptions() {#constructor}

Initializes a new instance of the LoadOptions class.

### LoadOptions(int) {#constructor_1}

Initializes a new instance of the LoadOptions class.

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### getAutoFilter() {#getautofilter}

Indicates whether auto filtering the data when loading the files.

```python
def getAutoFilter(self) -> bool
```

**Returns:** bool

### getAutoFitterOptions() {#getautofitteroptions}

Gets the auto fitter options

```python
def getAutoFitterOptions(self) -> AutoFitterOptions
```

**Returns:** [AutoFitterOptions](../../../asposecells.api/autofitteroptions/)

### getCheckDataValid() {#getcheckdatavalid}

Check whether data is valid in the template file.

```python
def getCheckDataValid(self) -> bool
```

**Returns:** bool

### getCheckExcelRestriction() {#getcheckexcelrestriction}

Whether check restriction of excel file when user modify cells related objects. For example, excel does not allow inputting string value longer than 32K. When you input a value longer than 32K such as by Cell.PutValue(string), if this property is true, you will get an Exception. If this property is false, we will accept your input string value as the cell's value so that later you can output the complete string value for other file formats such as CSV. However, if you have set such kind of value that is invalid for excel file format, you should not save the workbook as excel file format later. Otherwise there may be unexpected error for the generated excel file.

```python
def getCheckExcelRestriction(self) -> bool
```

**Returns:** bool

### getDefaultStyleSettings() {#getdefaultstylesettings}

Gets the default style settings for initializing styles of the workbook

```python
def getDefaultStyleSettings(self) -> DefaultStyleSettings
```

**Returns:** [DefaultStyleSettings](../../../asposecells.api/defaultstylesettings/)

### getFontConfigs() {#getfontconfigs}

Gets individual font configs. Only works for the Workbook which uses this LoadOptions to load.

```python
def getFontConfigs(self) -> IndividualFontConfigs
```

**Returns:** [IndividualFontConfigs](../../../asposecells.api/individualfontconfigs/)

### getIgnoreNotPrinted() {#getignorenotprinted}

Ignore the data which are not printed if directly printing the file

```python
def getIgnoreNotPrinted(self) -> bool
```

**Returns:** bool

### getIgnoreUselessShapes() {#getignoreuselessshapes}

Indicates whether ignoring useless shapes.

```python
def getIgnoreUselessShapes(self) -> bool
```

**Returns:** bool

### getInterruptMonitor() {#getinterruptmonitor}

Gets the interrupt monitor.

```python
def getInterruptMonitor(self) -> AbstractInterruptMonitor
```

**Returns:** [AbstractInterruptMonitor](../../../asposecells.api/abstractinterruptmonitor/)

### getKeepUnparsedData() {#getkeepunparseddata}

Whether keep the unparsed data in memory for the Workbook when it is loaded from template file. Default is true.

```python
def getKeepUnparsedData(self) -> bool
```

**Returns:** bool

### getLanguageCode() {#getlanguagecode}

Gets the user interface language of the Workbook version based on CountryCode that has saved the file. See CountryCode

```python
def getLanguageCode(self) -> int
```

**Returns:** int

### getLightCellsDataHandler() {#getlightcellsdatahandler}

The data handler for processing cells data when reading template file.

```python
def getLightCellsDataHandler(self) -> LightCellsDataHandler
```

**Returns:** [LightCellsDataHandler](../../../asposecells.api/lightcellsdatahandler/)

### getLoadFilter() {#getloadfilter}

The filter to denote how to load data.

```python
def getLoadFilter(self) -> LoadFilter
```

**Returns:** [LoadFilter](../../../asposecells.api/loadfilter/)

### getLoadFormat() {#getloadformat}

Gets the load format. See LoadFormat

```python
def getLoadFormat(self) -> int
```

**Returns:** int

### getLocale() {#getlocale}

Gets the regional settings used for the Workbook that will be loaded.

```python
def getLocale(self) -> Locale
```

**Returns:** Locale

### getMemorySetting() {#getmemorysetting}

Gets the memory mode for loaded workbook. See MemorySetting

```python
def getMemorySetting(self) -> int
```

**Returns:** int

### getParsingFormulaOnOpen() {#getparsingformulaonopen}

Indicates whether parsing the formula when reading the file.

```python
def getParsingFormulaOnOpen(self) -> bool
```

**Returns:** bool

### getParsingPivotCachedRecords() {#getparsingpivotcachedrecords}

Indicates whether parsing pivot cached records when loading the file. The default value is false.

```python
def getParsingPivotCachedRecords(self) -> bool
```

**Returns:** bool

### getPassword() {#getpassword}

Gets the password of the workbook.

```python
def getPassword(self) -> str
```

**Returns:** str

### getPreservePaddingSpacesInFormula() {#getpreservepaddingspacesinformula}

Indicates whether preserve those spaces and line breaks that are padded between formula tokens while getting and setting formulas. Default value is false.

```python
def getPreservePaddingSpacesInFormula(self) -> bool
```

**Returns:** bool

### getRegion() {#getregion}

Gets the regional settings used for the Workbook that will be loaded. See CountryCode

```python
def getRegion(self) -> int
```

**Returns:** int

### getStandardFont() {#getstandardfont}

:deprecated: Use DefaultStyleSettings.FontName property instead.

```python
def getStandardFont(self) -> str
```

**Returns:** str

### getStandardFontSize() {#getstandardfontsize}

:deprecated: Use DefaultStyleSettings.FontSize property instead.

```python
def getStandardFontSize(self) -> float
```

**Returns:** float

### getWarningCallback() {#getwarningcallback}

Gets warning callback.

```python
def getWarningCallback(self) -> IWarningCallback
```

**Returns:** [IWarningCallback](../../../asposecells.api/iwarningcallback/)

### setAutoFilter(bool) {#setautofilter}

Indicates whether auto filtering the data when loading the files.

```python
def setAutoFilter(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setAutoFitterOptions(AutoFitterOptions) {#setautofitteroptions}

Sets the auto fitter options

```python
def setAutoFitterOptions(self, value : AutoFitterOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | AutoFitterOptions |  |

**Returns:** None

### setCheckDataValid(bool) {#setcheckdatavalid}

Check whether data is valid in the template file.

```python
def setCheckDataValid(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setCheckExcelRestriction(bool) {#setcheckexcelrestriction}

Whether check restriction of excel file when user modify cells related objects. For example, excel does not allow inputting string value longer than 32K. When you input a value longer than 32K such as by Cell.PutValue(string), if this property is true, you will get an Exception. If this property is false, we will accept your input string value as the cell's value so that later you can output the complete string value for other file formats such as CSV. However, if you have set such kind of value that is invalid for excel file format, you should not save the workbook as excel file format later. Otherwise there may be unexpected error for the generated excel file.

```python
def setCheckExcelRestriction(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setFontConfigs(IndividualFontConfigs) {#setfontconfigs}

Sets individual font configs. Only works for the Workbook which uses this LoadOptions to load.

```python
def setFontConfigs(self, value : IndividualFontConfigs) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IndividualFontConfigs |  |

**Returns:** None

### setIgnoreNotPrinted(bool) {#setignorenotprinted}

Ignore the data which are not printed if directly printing the file

```python
def setIgnoreNotPrinted(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setIgnoreUselessShapes(bool) {#setignoreuselessshapes}

Indicates whether ignoring useless shapes.

```python
def setIgnoreUselessShapes(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setInterruptMonitor(AbstractInterruptMonitor) {#setinterruptmonitor}

Sets the interrupt monitor.

```python
def setInterruptMonitor(self, value : AbstractInterruptMonitor) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | AbstractInterruptMonitor |  |

**Returns:** None

### setKeepUnparsedData(bool) {#setkeepunparseddata}

Whether keep the unparsed data in memory for the Workbook when it is loaded from template file. Default is true.

```python
def setKeepUnparsedData(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setLanguageCode(int) {#setlanguagecode}

Sets the user interface language of the Workbook version based on CountryCode that has saved the file. See CountryCode

```python
def setLanguageCode(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setLightCellsDataHandler(LightCellsDataHandler) {#setlightcellsdatahandler}

The data handler for processing cells data when reading template file.

```python
def setLightCellsDataHandler(self, value : LightCellsDataHandler) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | LightCellsDataHandler |  |

**Returns:** None

### setLoadFilter(LoadFilter) {#setloadfilter}

The filter to denote how to load data.

```python
def setLoadFilter(self, value : LoadFilter) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | LoadFilter |  |

**Returns:** None

### setLocale(Locale) {#setlocale}

Sets the regional settings used for the Workbook that will be loaded.

```python
def setLocale(self, value : Locale) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Locale |  |

**Returns:** None

### setMemorySetting(int) {#setmemorysetting}

Sets the memory mode for loaded workbook. See MemorySetting

```python
def setMemorySetting(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setPaperSize(int) {#setpapersize}

Sets the default print paper size from default printer's setting.

```python
def setPaperSize(self, type : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int | PaperSizeType. The default paper size. |

**Returns:** None

### setParsingFormulaOnOpen(bool) {#setparsingformulaonopen}

Indicates whether parsing the formula when reading the file.

```python
def setParsingFormulaOnOpen(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setParsingPivotCachedRecords(bool) {#setparsingpivotcachedrecords}

Indicates whether parsing pivot cached records when loading the file. The default value is false.

```python
def setParsingPivotCachedRecords(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setPassword(str) {#setpassword}

Sets the password of the workbook.

```python
def setPassword(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setPreservePaddingSpacesInFormula(bool) {#setpreservepaddingspacesinformula}

Indicates whether preserve those spaces and line breaks that are padded between formula tokens while getting and setting formulas. Default value is false.

```python
def setPreservePaddingSpacesInFormula(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setRegion(int) {#setregion}

Sets the regional settings used for the Workbook that will be loaded. See CountryCode

```python
def setRegion(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setStandardFont(str) {#setstandardfont}

:deprecated: Use DefaultStyleSettings.FontName property instead.

```python
def setStandardFont(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setStandardFontSize(float) {#setstandardfontsize}

:deprecated: Use DefaultStyleSettings.FontSize property instead.

```python
def setStandardFontSize(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setWarningCallback(IWarningCallback) {#setwarningcallback}

Sets warning callback.

```python
def setWarningCallback(self, value : IWarningCallback) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IWarningCallback |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

