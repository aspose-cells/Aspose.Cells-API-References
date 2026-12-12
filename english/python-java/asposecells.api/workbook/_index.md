---
title: "Workbook Class"
linktitle: "Workbook"
articleTitle: "Workbook"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.Workbook class. Represents a root object to create an Excel spreadsheet."
type: docs
weight: 8210
url: "/python-java/asposecells.api/workbook/"
keywords: "Workbook, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## Workbook class

Represents a root object to create an Excel spreadsheet.

```python
class Workbook
```

## Constructors

| Name | Description |
| --- | --- |
| [Workbook](#constructor)() | Initializes a new instance of the Workbook class. |
| [Workbook](#constructor_1)(int) | Initializes a new instance of the Workbook class. |
| [Workbook](#constructor_2)(LoadOptions) | Initializes a new instance of the Workbook class. |
| [Workbook](#constructor_3)(str) | Initializes a new instance of the Workbook class. |
| [Workbook](#constructor_4)(InputStream) | Initializes a new instance of the Workbook class. |
| [Workbook](#constructor_5)(str, LoadOptions) | Initializes a new instance of the Workbook class. |
| [Workbook](#constructor_6)(InputStream, LoadOptions) | Initializes a new instance of the Workbook class. |

## Methods

| Name | Description |
| --- | --- |
| [acceptAllRevisions](#acceptallrevisions)() | Accepts all tracked changes in the workbook. |
| [addDigitalSignature](#adddigitalsignature)(DigitalSignatureCollection) | Adds digital signature to an OOXML spreadsheet file (Excel2007 and later). |
| [calculateFormula](#calculateformula)() | Calculates the result of formulas. |
| [calculateFormula](#calculateformula_1)(bool) | Calculates the result of formulas. |
| [calculateFormula](#calculateformula_2)(CalculationOptions) | Calculating formulas in this workbook. |
| [changePalette](#changepalette)(Color, int) | Changes the palette for the spreadsheet in the specified index. |
| [closeAccessCache](#closeaccesscache)(int) | Closes the session that uses caches to access data. |
| [combine](#combine)(Workbook) | Combines another Workbook object. |
| [copy](#copy)(Workbook, CopyOptions) | Copies another Workbook object. |
| [copy](#copy_1)(Workbook) | Copies data from a source Workbook object. |
| [copyTheme](#copytheme)(Workbook) | Copies the theme from another workbook. |
| [createBuiltinStyle](#createbuiltinstyle)(int) | Creates built-in style by given type. |
| [createCellsColor](#createcellscolor)() | Creates a CellsColor object. |
| [createStyle](#createstyle)() | Creates a new style. |
| [createStyle](#createstyle_1)(bool) | Creates a new style. |
| [customTheme](#customtheme)(str, list[Color]) | Customs the theme. |
| [dispose](#dispose)() | Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources. |
| [exportXml](#exportxml)(str, str) | Export XML data linked by the specified XML map. The following code exported the data linked by the first XmlMap. |
| [exportXml](#exportxml_1)(str, OutputStream) | Export XML data linked by the specified XML map. |
| [getAbsolutePath](#getabsolutepath)() | Gets the absolute path of the file. |
| [getBuiltInDocumentProperties](#getbuiltindocumentproperties)() | Returns a DocumentProperty collection that represents all the built-in document properties of the spreadsheet. |
| [getCellsDataTableFactory](#getcellsdatatablefactory)() | Gets the factory for building ICellsDataTable from custom objects |
| [getColors](#getcolors)() | Returns colors in the palette for the spreadsheet. |
| [getContentTypeProperties](#getcontenttypeproperties)() | Gets the list of ContentTypeProperty objects in the workbook. |
| [getCountOfStylesInPool](#getcountofstylesinpool)() | Gets number of the styles in the style pool. |
| [getCustomDocumentProperties](#getcustomdocumentproperties)() | Returns a DocumentProperty collection that represents all the custom document properties of the spreadsheet. |
| [getCustomXmlParts](#getcustomxmlparts)() | Represents a Custom XML Data Storage Part (custom XML data within a package). |
| [getDataConnections](#getdataconnections)() | Gets the ExternalConnection collection. |
| [getDataMashup](#getdatamashup)() | Gets mashup data. |
| [getDataModel](#getdatamodel)() | Gets data model in the workbook. |
| [getDataSorter](#getdatasorter)() | Gets a DataSorter object to sort data. |
| [getDefaultStyle](#getdefaultstyle)() | Gets the default Style object of the workbook. |
| [getDigitalSignature](#getdigitalsignature)() | Gets digital signature from file. |
| [getFileFormat](#getfileformat)() | Gets the file format. See FileFormatType |
| [getFileName](#getfilename)() | Gets the current file name. |
| [getFonts](#getfonts)() | Gets all fonts in the style pool. |
| [getInterruptMonitor](#getinterruptmonitor)() | Gets the interrupt monitor. |
| [getMatchingColor](#getmatchingcolor)(Color) | Find best matching Color in current palette. |
| [getNamedStyle](#getnamedstyle)(str) | Gets the named style in the style pool. |
| [getRibbonXml](#getribbonxml)() | Gets the XML file that defines the Ribbon UI. |
| [getSettings](#getsettings)() | Represents the workbook settings. |
| [getStyleInPool](#getstyleinpool)(int) | Gets the style in the style pool. All styles in the workbook will be gathered into a pool. There is only a simple reference index in the cells. |
| [getTheme](#gettheme)() | Gets the theme name. |
| [getThemeColor](#getthemecolor)(int) | Gets theme color. |
| [getVbaProject](#getvbaproject)() | Gets the Workbook.getVbaProject() in a spreadsheet. |
| [getWorksheets](#getworksheets)() | Gets the WorksheetCollection collection in the spreadsheet. |
| [hasCustomFunction](#hascustomfunction)() | Detects whether there is custom function used in this workbook, such as in cell's formula, in defined names... |
| [hasExernalLinks](#hasexernallinks)() | :deprecated: Use ExternalLinkCollection.Count property instead. |
| [hasMacro](#hasmacro)() | Indicates if this spreadsheet contains macro/VBA. |
| [hasRevisions](#hasrevisions)() | Gets if the workbook has any tracked changes |
| [importXml](#importxml)(str, str, int, int) | Imports/Updates an XML data file into the workbook. The following code imports xml data into worksheet 'Sheet 1' at Cell A1. |
| [importXml](#importxml_1)(InputStream, str, int, int) | Imports/Updates an XML data file into the workbook. |
| [isColorInPalette](#iscolorinpalette)(Color) | Checks if a color is in the palette for the spreadsheet. |
| [isDigitallySigned](#isdigitallysigned)() | Indicates if this spreadsheet is digitally signed. |
| [isLicensed](#islicensed)() | Indicates whether license is set. |
| [isWorkbookProtectedWithPassword](#isworkbookprotectedwithpassword)() | Indicates whether structure or window is protected with password. |
| [mergeNamedStyles](#mergenamedstyles)(Workbook) | Merges named styles from the other Excel file. |
| [parseFormulas](#parseformulas)(bool) | Parses all formulas which have not been parsed when they were loaded from template file or set to a cell. |
| [protect](#protect)(int, str) | Protects a workbook. |
| [protectSharedWorkbook](#protectsharedworkbook)(str) | Protects a shared workbook. |
| [refreshAll](#refreshall)() | Refresh linked shapes, all pivot tables and charts with pivot source. |
| [refreshDynamicArrayFormulas](#refreshdynamicarrayformulas)(bool) | Refreshes dynamic array formulas(spill into new range of neighboring cells according to current data) Other formulas in the workbook will not be calculated recursively even if they were used by dynamic array formulas. |
| [refreshDynamicArrayFormulas](#refreshdynamicarrayformulas_1)(bool, CalculationOptions) | Refreshes dynamic array formulas(spill into new range of neighboring cells according to current data) |
| [removeDigitalSignature](#removedigitalsignature)() | Removes digital signature from this spreadsheet. |
| [removeExternalLinks](#removeexternallinks)() | :deprecated: Use ExternalLinkCollection.Clear() method instead. |
| [removeMacro](#removemacro)() | Removes VBA/macro from this spreadsheet. |
| [removePersonalInformation](#removepersonalinformation)() | Removes personal information. |
| [removeUnusedStyles](#removeunusedstyles)() | Remove all unused styles. |
| [replace](#replace)(str, str) | Replaces a cell's value with a new string. |
| [replace](#replace_1)(str, int) | Replaces a cell's value with a new integer. |
| [replace](#replace_2)(str, float) | Replaces a cell's value with a new double. |
| [replace](#replace_3)(str, list[str], bool) | Replaces a cell's value with a new string array. |
| [replace](#replace_4)(str, list[int], bool) | Replaces cells' values with an integer array. |
| [replace](#replace_5)(str, list[float], bool) | Replaces cells' values with a double array. |
| [replace](#replace_6)(bool, Any) | Replaces cells' values with new data. |
| [replace](#replace_7)(int, Any) | Replaces cells' values with new data. |
| [replace](#replace_8)(str, str, ReplaceOptions) | Replaces a cell's value with a new string. |
| [save](#save)(str, int) | Saves the workbook to the disk. |
| [save](#save_1)(str) | Save the workbook to the disk. |
| [save](#save_2)(str, SaveOptions) | Saves the workbook to the disk. |
| [save](#save_3)(OutputStream, SaveOptions) | Save the workbook to the stream. |
| [save](#save_4)(OutputStream, int) | Save the workbook to the stream. |
| [setAbsolutePath](#setabsolutepath)(str) | Sets the absolute path of the file. |
| [setDefaultStyle](#setdefaultstyle)(Style) | Sets the default Style object of the workbook. |
| [setDigitalSignature](#setdigitalsignature)(DigitalSignatureCollection) | Sets digital signature to an spreadsheet file (Excel2007 and later). |
| [setEncryptionOptions](#setencryptionoptions)(int, int) | Set Encryption Options. |
| [setFileFormat](#setfileformat)(int) | Sets the file format. See FileFormatType |
| [setFileName](#setfilename)(str) | Sets the current file name. |
| [setInterruptMonitor](#setinterruptmonitor)(AbstractInterruptMonitor) | Sets the interrupt monitor. |
| [setRibbonXml](#setribbonxml)(str) | Sets the XML file that defines the Ribbon UI. |
| [setThemeColor](#setthemecolor)(int, Color) | Sets the theme color |
| [startAccessCache](#startaccesscache)(int) | Starts the session that uses caches to access data. |
| [unprotect](#unprotect)(str) | Unprotects a workbook. |
| [unprotectSharedWorkbook](#unprotectsharedworkbook)(str) | Unprotects a shared workbook. |
| [updateCustomFunctionDefinition](#updatecustomfunctiondefinition)(CustomFunctionDefinition) | Updates definition of custom functions. |
| [updateLinkedDataSource](#updatelinkeddatasource)(list[Workbook]) | If this workbook contains external links to other data source, Aspose.Cells will attempt to retrieve the latest data from give sources. |

### Workbook() {#constructor}

Initializes a new instance of the Workbook class.

### Workbook(int) {#constructor_1}

Initializes a new instance of the Workbook class.

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### Workbook(LoadOptions) {#constructor_2}

Initializes a new instance of the Workbook class.

| Parameter | Type | Description |
| --- | --- | --- |
| loadOptions | LoadOptions |  |

### Workbook(str) {#constructor_3}

Initializes a new instance of the Workbook class.

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

### Workbook(InputStream) {#constructor_4}

Initializes a new instance of the Workbook class.

| Parameter | Type | Description |
| --- | --- | --- |
| inputStream | InputStream |  |

### Workbook(str, LoadOptions) {#constructor_5}

Initializes a new instance of the Workbook class.

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |
| loadOptions | LoadOptions |  |

### Workbook(InputStream, LoadOptions) {#constructor_6}

Initializes a new instance of the Workbook class.

| Parameter | Type | Description |
| --- | --- | --- |
| inputStream | InputStream |  |
| loadOptions | LoadOptions |  |

### acceptAllRevisions() {#acceptallrevisions}

Accepts all tracked changes in the workbook.

```python
def acceptAllRevisions(self) -> None
```

**Returns:** None

### addDigitalSignature(DigitalSignatureCollection) {#adddigitalsignature}

Adds digital signature to an OOXML spreadsheet file (Excel2007 and later).

```python
def addDigitalSignature(self, digitalSignatureCollection : DigitalSignatureCollection) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| digitalSignatureCollection | DigitalSignatureCollection |  |

**Returns:** None

### calculateFormula() {#calculateformula}

Calculates the result of formulas.

```python
def calculateFormula(self) -> None
```

**Returns:** None

### calculateFormula(bool) {#calculateformula_1}

Calculates the result of formulas.

```python
def calculateFormula(self, ignoreError : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| ignoreError | bool | Indicates if hide the error in calculating formulas. The error may be unsupported function, external links, etc. |

**Returns:** None

### calculateFormula(CalculationOptions) {#calculateformula_2}

Calculating formulas in this workbook.

```python
def calculateFormula(self, options : CalculationOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| options | CalculationOptions | Options for calculation |

**Returns:** None

### changePalette(Color, int) {#changepalette}

Changes the palette for the spreadsheet in the specified index.

```python
def changePalette(self, color : Color, index : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| color | Color | Color structure. |
| index | int | Palette index, 0 - 55. |

**Returns:** None

### closeAccessCache(int) {#closeaccesscache}

Closes the session that uses caches to access data.

```python
def closeAccessCache(self, opts : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| opts | int | AccessCacheOptions. options of data access |

**Returns:** None

### combine(Workbook) {#combine}

Combines another Workbook object.

```python
def combine(self, secondWorkbook : Workbook) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| secondWorkbook | Workbook | Another Workbook object. |

**Returns:** None

### copy(Workbook, CopyOptions) {#copy}

Copies another Workbook object.

```python
def copy(self, source : Workbook, copyOptions : CopyOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| source | Workbook | Source Workbook object. |
| copyOptions | CopyOptions | The options of copying other workbook. |

**Returns:** None

### copy(Workbook) {#copy_1}

Copies data from a source Workbook object.

```python
def copy(self, source : Workbook) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| source | Workbook | Source Workbook object. |

**Returns:** None

### copyTheme(Workbook) {#copytheme}

Copies the theme from another workbook.

```python
def copyTheme(self, source : Workbook) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| source | Workbook | Source workbook. |

**Returns:** None

### createBuiltinStyle(int) {#createbuiltinstyle}

Creates built-in style by given type.

```python
def createBuiltinStyle(self, type : int) -> Style
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int | BuiltinStyleType. The builtin style stype. |

**Returns:** Style object

### createCellsColor() {#createcellscolor}

Creates a CellsColor object.

```python
def createCellsColor(self) -> CellsColor
```

**Returns:** [CellsColor](../../../asposecells.api/cellscolor/)

### createStyle() {#createstyle}

Creates a new style.

```python
def createStyle(self) -> Style
```

**Returns:** [Style](../../../asposecells.api/style/)

### createStyle(bool) {#createstyle_1}

Creates a new style.

```python
def createStyle(self, cloneDefaultStyle : bool) -> Style
```

| Parameter | Type | Description |
| --- | --- | --- |
| cloneDefaultStyle | bool | Incidates whether clones the default style |

**Returns:** Returns a style object.

### customTheme(str, list[Color]) {#customtheme}

Customs the theme.

```python
def customTheme(self, themeName : str, colors : list[Color]) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| themeName | str | The theme name |
| colors | list[Color] | The theme colors |

**Returns:** None

### dispose() {#dispose}

Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources.

```python
def dispose(self) -> None
```

**Returns:** None

### exportXml(str, str) {#exportxml}

Export XML data linked by the specified XML map. The following code exported the data linked by the first XmlMap.

```python
def exportXml(self, mapName : str, path : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| mapName | str | name of the XML map that need to be exported |
| path | str | the export path |

**Returns:** None

### exportXml(str, OutputStream) {#exportxml_1}

Export XML data linked by the specified XML map.

```python
def exportXml(self, mapName : str, stream : OutputStream) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| mapName | str | name of the XML map that need to be exported |
| stream | OutputStream | the export stream |

**Returns:** None

### getAbsolutePath() {#getabsolutepath}

Gets the absolute path of the file.

```python
def getAbsolutePath(self) -> str
```

**Returns:** str

### getBuiltInDocumentProperties() {#getbuiltindocumentproperties}

Returns a DocumentProperty collection that represents all the built-in document properties of the spreadsheet.

```python
def getBuiltInDocumentProperties(self) -> BuiltInDocumentPropertyCollection
```

**Returns:** [BuiltInDocumentPropertyCollection](../../../asposecells.api/builtindocumentpropertycollection/)

### getCellsDataTableFactory() {#getcellsdatatablefactory}

Gets the factory for building ICellsDataTable from custom objects

```python
def getCellsDataTableFactory(self) -> CellsDataTableFactory
```

**Returns:** [CellsDataTableFactory](../../../asposecells.api/cellsdatatablefactory/)

### getColors() {#getcolors}

Returns colors in the palette for the spreadsheet.

```python
def getColors(self) -> list[Color]
```

**Returns:** list[Color]

### getContentTypeProperties() {#getcontenttypeproperties}

Gets the list of  ContentTypeProperty objects in the workbook.

```python
def getContentTypeProperties(self) -> ContentTypePropertyCollection
```

**Returns:** [ContentTypePropertyCollection](../../../asposecells.api/contenttypepropertycollection/)

### getCountOfStylesInPool() {#getcountofstylesinpool}

Gets number of the styles in the style pool.

```python
def getCountOfStylesInPool(self) -> int
```

**Returns:** int

### getCustomDocumentProperties() {#getcustomdocumentproperties}

Returns a DocumentProperty collection that represents all the custom document properties of the spreadsheet.

```python
def getCustomDocumentProperties(self) -> CustomDocumentPropertyCollection
```

**Returns:** [CustomDocumentPropertyCollection](../../../asposecells.api/customdocumentpropertycollection/)

### getCustomXmlParts() {#getcustomxmlparts}

Represents a Custom XML Data Storage Part (custom XML data within a package).

```python
def getCustomXmlParts(self) -> CustomXmlPartCollection
```

**Returns:** [CustomXmlPartCollection](../../../asposecells.api/customxmlpartcollection/)

### getDataConnections() {#getdataconnections}

Gets the ExternalConnection collection.

```python
def getDataConnections(self) -> ExternalConnectionCollection
```

**Returns:** [ExternalConnectionCollection](../../../asposecells.api/externalconnectioncollection/)

### getDataMashup() {#getdatamashup}

Gets mashup data.

```python
def getDataMashup(self) -> DataMashup
```

**Returns:** [DataMashup](../../../asposecells.api/datamashup/)

### getDataModel() {#getdatamodel}

Gets data model in the workbook.

```python
def getDataModel(self) -> DataModel
```

**Returns:** [DataModel](../../../asposecells.api/datamodel/)

### getDataSorter() {#getdatasorter}

Gets a DataSorter object to sort data.

```python
def getDataSorter(self) -> DataSorter
```

**Returns:** [DataSorter](../../../asposecells.api/datasorter/)

### getDefaultStyle() {#getdefaultstyle}

Gets the default Style object of the workbook.

```python
def getDefaultStyle(self) -> Style
```

**Returns:** [Style](../../../asposecells.api/style/)

### getDigitalSignature() {#getdigitalsignature}

Gets digital signature from file.

```python
def getDigitalSignature(self) -> DigitalSignatureCollection
```

**Returns:** [DigitalSignatureCollection](../../../asposecells.api/digitalsignaturecollection/)

### getFileFormat() {#getfileformat}

Gets the file format. See FileFormatType

```python
def getFileFormat(self) -> int
```

**Returns:** int

### getFileName() {#getfilename}

Gets the current file name.

```python
def getFileName(self) -> str
```

**Returns:** str

### getFonts() {#getfonts}

Gets all fonts in the style pool.

```python
def getFonts(self) -> list[Font]
```

**Returns:** list[Font]

### getInterruptMonitor() {#getinterruptmonitor}

Gets the interrupt monitor.

```python
def getInterruptMonitor(self) -> AbstractInterruptMonitor
```

**Returns:** [AbstractInterruptMonitor](../../../asposecells.api/abstractinterruptmonitor/)

### getMatchingColor(Color) {#getmatchingcolor}

Find best matching Color in current palette.

```python
def getMatchingColor(self, rawColor : Color) -> Color
```

| Parameter | Type | Description |
| --- | --- | --- |
| rawColor | Color | Raw color. |

**Returns:** Best matching color.

### getNamedStyle(str) {#getnamedstyle}

Gets the named style in the style pool.

```python
def getNamedStyle(self, name : str) -> Style
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | name of the style |

**Returns:** named style, maybe null.

### getRibbonXml() {#getribbonxml}

Gets the XML file that defines the Ribbon UI.

```python
def getRibbonXml(self) -> str
```

**Returns:** str

### getSettings() {#getsettings}

Represents the workbook settings.

```python
def getSettings(self) -> WorkbookSettings
```

**Returns:** [WorkbookSettings](../../../asposecells.api/workbooksettings/)

### getStyleInPool(int) {#getstyleinpool}

Gets the style in the style pool. All styles in the workbook will be gathered into a pool. There is only a simple reference index in the cells.

```python
def getStyleInPool(self, index : int) -> Style
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The index. |

**Returns:** The style in the pool corresponds to given index, may be null.

### getTheme() {#gettheme}

Gets the theme name.

```python
def getTheme(self) -> str
```

**Returns:** str

### getThemeColor(int) {#getthemecolor}

Gets theme color.

```python
def getThemeColor(self, type : int) -> Color
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int | ThemeColorType. The theme color type. |

**Returns:** The theme color.

### getVbaProject() {#getvbaproject}

Gets the Workbook.getVbaProject() in a spreadsheet.

```python
def getVbaProject(self) -> VbaProject
```

**Returns:** [VbaProject](../../../asposecells.api/vbaproject/)

### getWorksheets() {#getworksheets}

Gets the WorksheetCollection collection in the spreadsheet.

```python
def getWorksheets(self) -> WorksheetCollection
```

**Returns:** [WorksheetCollection](../../../asposecells.api/worksheetcollection/)

### hasCustomFunction() {#hascustomfunction}

Detects whether there is custom function used in this workbook, such as in cell's formula, in defined names...

```python
def hasCustomFunction(self) -> bool
```

**Returns:** bool

### hasExernalLinks() {#hasexernallinks}

:deprecated: Use ExternalLinkCollection.Count property instead.

```python
def hasExernalLinks(self) -> bool
```

**Returns:** bool

### hasMacro() {#hasmacro}

Indicates if this spreadsheet contains macro/VBA.

```python
def hasMacro(self) -> bool
```

**Returns:** bool

### hasRevisions() {#hasrevisions}

Gets if the workbook has any tracked changes

```python
def hasRevisions(self) -> bool
```

**Returns:** bool

### importXml(str, str, int, int) {#importxml}

Imports/Updates an XML data file into the workbook. The following code imports xml data into worksheet 'Sheet 1' at Cell A1.

```python
def importXml(self, url : str, sheetName : str, row : int, col : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| url | str | the url/path of the xml file. |
| sheetName | str | the destination sheet name. |
| row | int | the destination row |
| col | int | the destination column |

**Returns:** None

### importXml(InputStream, str, int, int) {#importxml_1}

Imports/Updates an XML data file into the workbook.

```python
def importXml(self, stream : InputStream, sheetName : str, row : int, col : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | InputStream | the xml file stream. |
| sheetName | str | the destination sheet name. |
| row | int | the destination row. |
| col | int | the destination column. |

**Returns:** None

### isColorInPalette(Color) {#iscolorinpalette}

Checks if a color is in the palette for the spreadsheet.

```python
def isColorInPalette(self, color : Color) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| color | Color | Color structure. |

**Returns:** Returns true if this color is in the palette. Otherwise, returns false

### isDigitallySigned() {#isdigitallysigned}

Indicates if this spreadsheet is digitally signed.

```python
def isDigitallySigned(self) -> bool
```

**Returns:** bool

### isLicensed() {#islicensed}

Indicates whether license is set.

```python
def isLicensed(self) -> bool
```

**Returns:** bool

### isWorkbookProtectedWithPassword() {#isworkbookprotectedwithpassword}

Indicates whether structure or window is protected with password.

```python
def isWorkbookProtectedWithPassword(self) -> bool
```

**Returns:** bool

### mergeNamedStyles(Workbook) {#mergenamedstyles}

Merges named styles from the other Excel file.

```python
def mergeNamedStyles(self, source : Workbook) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| source | Workbook | The other file |

**Returns:** None

### parseFormulas(bool) {#parseformulas}

Parses all formulas which have not been parsed when they were loaded from template file or set to a cell.

```python
def parseFormulas(self, ignoreError : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| ignoreError | bool | Whether ignore error for invalid formula. |

**Returns:** None

### protect(int, str) {#protect}

Protects a workbook.

```python
def protect(self, protectionType : int, password : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| protectionType | int | ProtectionType. Protection type. |
| password | str | Password to protect the workbook. |

**Returns:** None

### protectSharedWorkbook(str) {#protectsharedworkbook}

Protects a shared workbook.

```python
def protectSharedWorkbook(self, password : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| password | str | Password to protect the workbook. |

**Returns:** None

### refreshAll() {#refreshall}

Refresh linked shapes, all pivot tables and charts with pivot source.

```python
def refreshAll(self) -> None
```

**Returns:** None

### refreshDynamicArrayFormulas(bool) {#refreshdynamicarrayformulas}

Refreshes dynamic array formulas(spill into new range of neighboring cells according to current data) Other formulas in the workbook will not be calculated recursively even if they were used by dynamic array formulas.

```python
def refreshDynamicArrayFormulas(self, calculate : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| calculate | bool | Whether calculates and updates cell values for those dynamic array formulas |

**Returns:** None

### refreshDynamicArrayFormulas(bool, CalculationOptions) {#refreshdynamicarrayformulas_1}

Refreshes dynamic array formulas(spill into new range of neighboring cells according to current data)

```python
def refreshDynamicArrayFormulas(self, calculate : bool, copts : CalculationOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| calculate | bool | Whether calculates and updates cell values for those dynamic array formulas |
| copts | CalculationOptions | The options for calculating formulas |

**Returns:** None

### removeDigitalSignature() {#removedigitalsignature}

Removes digital signature from this spreadsheet.

```python
def removeDigitalSignature(self) -> None
```

**Returns:** None

### removeExternalLinks() {#removeexternallinks}

:deprecated: Use ExternalLinkCollection.Clear() method instead.

```python
def removeExternalLinks(self) -> None
```

**Returns:** None

### removeMacro() {#removemacro}

Removes VBA/macro from this spreadsheet.

```python
def removeMacro(self) -> None
```

**Returns:** None

### removePersonalInformation() {#removepersonalinformation}

Removes personal information.

```python
def removePersonalInformation(self) -> None
```

**Returns:** None

### removeUnusedStyles() {#removeunusedstyles}

Remove all unused styles.

```python
def removeUnusedStyles(self) -> None
```

**Returns:** None

### replace(str, str) {#replace}

Replaces a cell's value with a new string.

```python
def replace(self, placeHolder : str, newValue : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| placeHolder | str | Cell placeholder |
| newValue | str | String value to replace |

**Returns:** int

### replace(str, int) {#replace_1}

Replaces a cell's value with a new integer.

```python
def replace(self, placeHolder : str, newValue : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| placeHolder | str | Cell placeholder |
| newValue | int | Integer value to replace |

**Returns:** int

### replace(str, float) {#replace_2}

Replaces a cell's value with a new double.

```python
def replace(self, placeHolder : str, newValue : float) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| placeHolder | str | Cell placeholder |
| newValue | float | Double value to replace |

**Returns:** int

### replace(str, list[str], bool) {#replace_3}

Replaces a cell's value with a new string array.

```python
def replace(self, placeHolder : str, newValues : list[str], isVertical : bool) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| placeHolder | str | Cell placeholder |
| newValues | list[str] | String array to replace |
| isVertical | bool | True - Vertical, False - Horizontal |

**Returns:** int

### replace(str, list[int], bool) {#replace_4}

Replaces cells' values with an integer array.

```python
def replace(self, placeHolder : str, newValues : list[int], isVertical : bool) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| placeHolder | str | Cell placeholder |
| newValues | list[int] | Integer array to replace |
| isVertical | bool | True - Vertical, False - Horizontal |

**Returns:** int

### replace(str, list[float], bool) {#replace_5}

Replaces cells' values with a double array.

```python
def replace(self, placeHolder : str, newValues : list[float], isVertical : bool) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| placeHolder | str | Cell placeholder |
| newValues | list[float] | Double array to replace |
| isVertical | bool | True - Vertical, False - Horizontal |

**Returns:** int

### replace(bool, Any) {#replace_6}

Replaces cells' values with new data.

```python
def replace(self, boolValue : bool, newValue : Any) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| boolValue | bool | The boolean value to be replaced. |
| newValue | Any | New value. Can be string, integer, double or DateTime value. |

**Returns:** int

### replace(int, Any) {#replace_7}

Replaces cells' values with new data.

```python
def replace(self, intValue : int, newValue : Any) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| intValue | int | The integer value to be replaced. |
| newValue | Any | New value. Can be string, integer, double or DateTime value. |

**Returns:** int

### replace(str, str, ReplaceOptions) {#replace_8}

Replaces a cell's value with a new string.

```python
def replace(self, placeHolder : str, newValue : str, options : ReplaceOptions) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| placeHolder | str | Cell placeholder |
| newValue | str | String value to replace |
| options | ReplaceOptions | The replace options |

**Returns:** int

### save(str, int) {#save}

Saves the workbook to the disk.

```python
def save(self, fileName : str, saveFormat : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| fileName | str | The file name. |
| saveFormat | int | SaveFormat. The save format type. |

**Returns:** None

### save(str) {#save_1}

Save the workbook to the disk.

```python
def save(self, fileName : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| fileName | str |  |

**Returns:** None

### save(str, SaveOptions) {#save_2}

Saves the workbook to the disk.

```python
def save(self, fileName : str, saveOptions : SaveOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| fileName | str | The file name. |
| saveOptions | SaveOptions | The save options. |

**Returns:** None

### save(OutputStream, SaveOptions) {#save_3}

Save the workbook to the stream.

```python
def save(self, stream : OutputStream, saveOptions : SaveOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | OutputStream | The file stream. |
| saveOptions | SaveOptions | The save options. |

**Returns:** None

### save(OutputStream, int) {#save_4}

Save the workbook to the stream.

```python
def save(self, stream : OutputStream, saveFormat : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | OutputStream | The file stream. |
| saveFormat | int | SaveFormat. The save file format type. |

**Returns:** None

### setAbsolutePath(str) {#setabsolutepath}

Sets the absolute path of the file.

```python
def setAbsolutePath(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setDefaultStyle(Style) {#setdefaultstyle}

Sets the default Style object of the workbook.

```python
def setDefaultStyle(self, value : Style) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Style |  |

**Returns:** None

### setDigitalSignature(DigitalSignatureCollection) {#setdigitalsignature}

Sets digital signature to an spreadsheet file (Excel2007 and later).

```python
def setDigitalSignature(self, digitalSignatureCollection : DigitalSignatureCollection) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| digitalSignatureCollection | DigitalSignatureCollection |  |

**Returns:** None

### setEncryptionOptions(int, int) {#setencryptionoptions}

Set Encryption Options.

```python
def setEncryptionOptions(self, encryptionType : int, keyLength : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| encryptionType | int | EncryptionType. The encryption type. |
| keyLength | int | The key length. |

**Returns:** None

### setFileFormat(int) {#setfileformat}

Sets the file format. See FileFormatType

```python
def setFileFormat(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setFileName(str) {#setfilename}

Sets the current file name.

```python
def setFileName(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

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

### setRibbonXml(str) {#setribbonxml}

Sets the XML file that defines the Ribbon UI.

```python
def setRibbonXml(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setThemeColor(int, Color) {#setthemecolor}

Sets the theme color

```python
def setThemeColor(self, type : int, color : Color) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int | ThemeColorType. The theme color type. |
| color | Color | the theme color |

**Returns:** None

### startAccessCache(int) {#startaccesscache}

Starts the session that uses caches to access data.

```python
def startAccessCache(self, opts : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| opts | int | AccessCacheOptions. options of data access |

**Returns:** None

### unprotect(str) {#unprotect}

Unprotects a workbook.

```python
def unprotect(self, password : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| password | str | Password to unprotect the workbook. |

**Returns:** None

### unprotectSharedWorkbook(str) {#unprotectsharedworkbook}

Unprotects a shared workbook.

```python
def unprotectSharedWorkbook(self, password : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| password | str | Password to unprotect the workbook. |

**Returns:** None

### updateCustomFunctionDefinition(CustomFunctionDefinition) {#updatecustomfunctiondefinition}

Updates definition of custom functions.

```python
def updateCustomFunctionDefinition(self, definition : CustomFunctionDefinition) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| definition | CustomFunctionDefinition | Special definition of custom functions for user's special requirement. |

**Returns:** None

### updateLinkedDataSource(list[Workbook]) {#updatelinkeddatasource}

If this workbook contains external links to other data source, Aspose.Cells will attempt to retrieve the latest data from give sources.

```python
def updateLinkedDataSource(self, externalWorkbooks : list[Workbook]) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| externalWorkbooks | list[Workbook] |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

