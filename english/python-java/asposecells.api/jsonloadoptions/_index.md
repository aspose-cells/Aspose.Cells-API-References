---
title: "JsonLoadOptions Class"
linktitle: "JsonLoadOptions"
articleTitle: "JsonLoadOptions"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.JsonLoadOptions class. Represents the options of loading JSON files"
type: docs
weight: 3550
url: "/python-java/asposecells.api/jsonloadoptions/"
keywords: "JsonLoadOptions, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## JsonLoadOptions class

Represents the options of loading JSON files

```python
class JsonLoadOptions : LoadOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [JsonLoadOptions](#constructor)() | Initializes a new instance of the JsonLoadOptions class. |

## Methods

| Name | Description |
| --- | --- |
| [getAutoFilter](../../asposecells.api/loadoptions/#getautofilter)() | Indicates whether auto filtering the data when loading the files. |
| [getAutoFitterOptions](../../asposecells.api/loadoptions/#getautofitteroptions)() | Gets the auto fitter options |
| [getCheckDataValid](../../asposecells.api/loadoptions/#getcheckdatavalid)() | Check whether data is valid in the template file. |
| [getCheckExcelRestriction](../../asposecells.api/loadoptions/#getcheckexcelrestriction)() | Whether check restriction of excel file when user modify cells related objects. For example, excel does not allow inputting string value longer than 32K. When you input a value longer than 32K such as by Cell.PutValue(string), if this property is true, you will get an Exception. If this property is false, we will accept your input string value as the cell's value so that later you can output the complete string value for other file formats such as CSV. However, if you have set such kind of value that is invalid for excel file format, you should not save the workbook as excel file format later. Otherwise there may be unexpected error for the generated excel file. |
| [getDefaultStyleSettings](../../asposecells.api/loadoptions/#getdefaultstylesettings)() | Gets the default style settings for initializing styles of the workbook |
| [getFontConfigs](../../asposecells.api/loadoptions/#getfontconfigs)() | Gets individual font configs. Only works for the Workbook which uses this LoadOptions to load. |
| [getIgnoreNotPrinted](../../asposecells.api/loadoptions/#getignorenotprinted)() | Ignore the data which are not printed if directly printing the file |
| [getIgnoreUselessShapes](../../asposecells.api/loadoptions/#getignoreuselessshapes)() | Indicates whether ignoring useless shapes. |
| [getInterruptMonitor](../../asposecells.api/loadoptions/#getinterruptmonitor)() | Gets the interrupt monitor. |
| [getKeepUnparsedData](../../asposecells.api/loadoptions/#getkeepunparseddata)() | Whether keep the unparsed data in memory for the Workbook when it is loaded from template file. Default is true. |
| [getKeptSchema](#getkeptschema)() | Indicates whether keeping schema of this json. |
| [getLanguageCode](../../asposecells.api/loadoptions/#getlanguagecode)() | Gets the user interface language of the Workbook version based on CountryCode that has saved the file. See CountryCode |
| [getLayoutOptions](#getlayoutoptions)() | The options of import json. |
| [getLightCellsDataHandler](../../asposecells.api/loadoptions/#getlightcellsdatahandler)() | The data handler for processing cells data when reading template file. |
| [getLoadFilter](../../asposecells.api/loadoptions/#getloadfilter)() | The filter to denote how to load data. |
| [getLoadFormat](../../asposecells.api/loadoptions/#getloadformat)() | Gets the load format. See LoadFormat |
| [getLocale](../../asposecells.api/loadoptions/#getlocale)() | Gets the regional settings used for the Workbook that will be loaded. |
| [getMemorySetting](../../asposecells.api/loadoptions/#getmemorysetting)() | Gets the memory mode for loaded workbook. See MemorySetting |
| [getMultipleWorksheets](#getmultipleworksheets)() | Indicates whether importing each attribute of JsonObject object as one worksheet when all child nodes are array nodes. |
| [getParsingFormulaOnOpen](../../asposecells.api/loadoptions/#getparsingformulaonopen)() | Indicates whether parsing the formula when reading the file. |
| [getParsingPivotCachedRecords](../../asposecells.api/loadoptions/#getparsingpivotcachedrecords)() | Indicates whether parsing pivot cached records when loading the file. The default value is false. |
| [getPassword](../../asposecells.api/loadoptions/#getpassword)() | Gets the password of the workbook. |
| [getPreservePaddingSpacesInFormula](../../asposecells.api/loadoptions/#getpreservepaddingspacesinformula)() | Indicates whether preserve those spaces and line breaks that are padded between formula tokens while getting and setting formulas. Default value is false. |
| [getRegion](../../asposecells.api/loadoptions/#getregion)() | Gets the regional settings used for the Workbook that will be loaded. See CountryCode |
| [getStandardFont](../../asposecells.api/loadoptions/#getstandardfont)() | :deprecated: Use DefaultStyleSettings.FontName property instead. |
| [getStandardFontSize](../../asposecells.api/loadoptions/#getstandardfontsize)() | :deprecated: Use DefaultStyleSettings.FontSize property instead. |
| [getStartCell](#getstartcell)() | Gets the start cell. |
| [getWarningCallback](../../asposecells.api/loadoptions/#getwarningcallback)() | Gets warning callback. |
| [setAutoFilter](../../asposecells.api/loadoptions/#setautofilter)(bool) | Indicates whether auto filtering the data when loading the files. |
| [setAutoFitterOptions](../../asposecells.api/loadoptions/#setautofitteroptions)(AutoFitterOptions) | Sets the auto fitter options |
| [setCheckDataValid](../../asposecells.api/loadoptions/#setcheckdatavalid)(bool) | Check whether data is valid in the template file. |
| [setCheckExcelRestriction](../../asposecells.api/loadoptions/#setcheckexcelrestriction)(bool) | Whether check restriction of excel file when user modify cells related objects. For example, excel does not allow inputting string value longer than 32K. When you input a value longer than 32K such as by Cell.PutValue(string), if this property is true, you will get an Exception. If this property is false, we will accept your input string value as the cell's value so that later you can output the complete string value for other file formats such as CSV. However, if you have set such kind of value that is invalid for excel file format, you should not save the workbook as excel file format later. Otherwise there may be unexpected error for the generated excel file. |
| [setFontConfigs](../../asposecells.api/loadoptions/#setfontconfigs)(IndividualFontConfigs) | Sets individual font configs. Only works for the Workbook which uses this LoadOptions to load. |
| [setIgnoreNotPrinted](../../asposecells.api/loadoptions/#setignorenotprinted)(bool) | Ignore the data which are not printed if directly printing the file |
| [setIgnoreUselessShapes](../../asposecells.api/loadoptions/#setignoreuselessshapes)(bool) | Indicates whether ignoring useless shapes. |
| [setInterruptMonitor](../../asposecells.api/loadoptions/#setinterruptmonitor)(AbstractInterruptMonitor) | Sets the interrupt monitor. |
| [setKeepUnparsedData](../../asposecells.api/loadoptions/#setkeepunparseddata)(bool) | Whether keep the unparsed data in memory for the Workbook when it is loaded from template file. Default is true. |
| [setKeptSchema](#setkeptschema)(bool) | Indicates whether keeping schema of this json. |
| [setLanguageCode](../../asposecells.api/loadoptions/#setlanguagecode)(int) | Sets the user interface language of the Workbook version based on CountryCode that has saved the file. See CountryCode |
| [setLayoutOptions](#setlayoutoptions)(JsonLayoutOptions) | The options of import json. |
| [setLightCellsDataHandler](../../asposecells.api/loadoptions/#setlightcellsdatahandler)(LightCellsDataHandler) | The data handler for processing cells data when reading template file. |
| [setLoadFilter](../../asposecells.api/loadoptions/#setloadfilter)(LoadFilter) | The filter to denote how to load data. |
| [setLocale](../../asposecells.api/loadoptions/#setlocale)(Locale) | Sets the regional settings used for the Workbook that will be loaded. |
| [setMemorySetting](../../asposecells.api/loadoptions/#setmemorysetting)(int) | Sets the memory mode for loaded workbook. See MemorySetting |
| [setMultipleWorksheets](#setmultipleworksheets)(bool) | Indicates whether importing each attribute of JsonObject object as one worksheet when all child nodes are array nodes. |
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

### JsonLoadOptions() {#constructor}

Initializes a new instance of the JsonLoadOptions class.

### getKeptSchema() {#getkeptschema}

Indicates whether keeping schema of this json.

```python
def getKeptSchema(self) -> bool
```

**Returns:** bool

### getLayoutOptions() {#getlayoutoptions}

The options of import json.

```python
def getLayoutOptions(self) -> JsonLayoutOptions
```

**Returns:** [JsonLayoutOptions](../../../asposecells.api/jsonlayoutoptions/)

### getMultipleWorksheets() {#getmultipleworksheets}

Indicates whether importing each attribute of JsonObject object as one worksheet when all child nodes are array nodes.

```python
def getMultipleWorksheets(self) -> bool
```

**Returns:** bool

### getStartCell() {#getstartcell}

Gets the start cell.

```python
def getStartCell(self) -> str
```

**Returns:** str

### setKeptSchema(bool) {#setkeptschema}

Indicates whether keeping schema of this json.

```python
def setKeptSchema(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setLayoutOptions(JsonLayoutOptions) {#setlayoutoptions}

The options of import json.

```python
def setLayoutOptions(self, value : JsonLayoutOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | JsonLayoutOptions |  |

**Returns:** None

### setMultipleWorksheets(bool) {#setmultipleworksheets}

Indicates whether importing each attribute of JsonObject object as one worksheet when all child nodes are array nodes.

```python
def setMultipleWorksheets(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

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

### See Also

* class [LoadOptions](../loadoptions/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

