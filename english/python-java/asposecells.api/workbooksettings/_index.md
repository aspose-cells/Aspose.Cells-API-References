---
title: "WorkbookSettings Class"
linktitle: "WorkbookSettings"
articleTitle: "WorkbookSettings"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.WorkbookSettings class. Represents all settings of the workbook."
type: docs
weight: 8260
url: "/python-java/asposecells.api/workbooksettings/"
keywords: "WorkbookSettings, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## WorkbookSettings class

Represents all settings of the workbook.

```python
class WorkbookSettings
```

## Methods

| Name | Description |
| --- | --- |
| [dispose](#dispose)() | Releases resources. |
| [getAuthor](#getauthor)() | Gets the author of the file. |
| [getAutoCompressPictures](#getautocompresspictures)() | Specifies a boolean value that indicates the application automatically compressed pictures in the workbook. |
| [getAutoRecover](#getautorecover)() | Indicates whether the file is marked for auto-recovery. |
| [getBuildVersion](#getbuildversion)() | Specifies the incremental public release of the application. |
| [getCheckCompatibility](#getcheckcompatibility)() | Indicates whether check compatibility with earlier versions when saving workbook. |
| [getCheckCustomNumberFormat](#getcheckcustomnumberformat)() | Indicates whether checking custom number format when setting Style.Custom. |
| [getCheckExcelRestriction](#getcheckexcelrestriction)() | Whether check restriction of excel file when user modify cells related objects. For example, excel does not allow inputting string value longer than 32K. When you input a value longer than 32K such as by Cell.PutValue(string), if this property is true, you will get an Exception. If this property is false, we will accept your input string value as the cell's value so that later you can output the complete string value for other file formats such as CSV. However, if you have set such kind of value that is invalid for excel file format, you should not save the workbook as excel file format later. Otherwise there may be unexpected error for the generated excel file. |
| [getCompliance](#getcompliance)() | Specifies the OOXML version for the output document. The default value is Ecma376_2006. See OoxmlCompliance |
| [getCrashSave](#getcrashsave)() | indicates whether the application last saved the workbook file after a crash. |
| [getDataExtractLoad](#getdataextractload)() | indicates whether the application last opened the workbook for data recovery. |
| [getDate1904](#getdate1904)() | Gets a value which represents if the workbook uses the 1904 date system. |
| [getDefaultImageResolution](#getdefaultimageresolution)() | Gets default resolution of image. |
| [getDefaultStyleSettings](#getdefaultstylesettings)() | Gets the settings for default values of style-related properties for this workbook. |
| [getDiscardImageEditData](#getdiscardimageeditdata)() | Indicates whether discarding editting image data. |
| [getDisplayDrawingObjects](#getdisplaydrawingobjects)() | Indicates whether and how to show objects in the workbook. See DisplayDrawingObjects |
| [getEnableMacros](#getenablemacros)() | Enable macros; |
| [getFirstVisibleTab](#getfirstvisibletab)() | Gets the first visible worksheet tab. |
| [getFormulaSettings](#getformulasettings)() | Gets the settings for formula-related features. |
| [getGlobalizationSettings](#getglobalizationsettings)() | Gets the globalization settings. |
| [getHidePivotFieldList](#gethidepivotfieldlist)() | Gets whether hide the field list for the PivotTable. |
| [getLanguageCode](#getlanguagecode)() | Gets the user interface language of the Workbook version based on CountryCode that has saved the file. See CountryCode |
| [getLocale](#getlocale)() | Gets the Locale used by this workbook. |
| [getMaxColumn](#getmaxcolumn)() | Gets the max column index, zero-based. |
| [getMaxRow](#getmaxrow)() | Gets the max row index, zero-based. |
| [getMaxRowsOfSharedFormula](#getmaxrowsofsharedformula)() | Gets the max row number of shared formula. |
| [getMaxUniqueItemsPerField](#getmaxuniqueitemsperfield)() | Gets the limitation of unique items per field |
| [getMemorySetting](#getmemorysetting)() | Gets the memory usage options. The new option will be taken as the default option for newly created worksheets but does not take effect for existing worksheets. See MemorySetting |
| [getNumberDecimalSeparator](#getnumberdecimalseparator)() | Gets the decimal separator for formatting/parsing numeric values. Default is the decimal separator of current Region. |
| [getNumberGroupSeparator](#getnumbergroupseparator)() | Gets the character that separates groups of digits to the left of the decimal in numeric values. Default is the group separator of current Region. |
| [getPaperSize](#getpapersize)() | Gets the default print paper size. See PaperSizeType |
| [getPassword](#getpassword)() | Represents Workbook file encryption password. |
| [getPropertiesFollowChartPoint](#getpropertiesfollowchartpoint)() | Indicates whether datapoint properties and datalabels in all charts in this workbook follow their reference. |
| [getProtectionType](#getprotectiontype)() | Gets the protection type of the workbook. See ProtectionType |
| [getQuotePrefixToStyle](#getquoteprefixtostyle)() | Indicates whether setting Style.getQuotePrefix() property when entering the string value(which starts with single quote mark ) to the cell |
| [getRegion](#getregion)() | Gets the regional settings for workbook. See CountryCode |
| [getRemovePersonalInformation](#getremovepersonalinformation)() | True if personal information can be removed from the specified workbook. |
| [getRepairLoad](#getrepairload)() | Indicates whether the application last opened the workbook in safe or repair mode. |
| [getResourceProvider](#getresourceprovider)() | Gets the stream provider for external resource, such as loading image data for picture of type "LinkToFile". |
| [getShapeDisplayType](#getshapedisplaytype)() | Gets how the application displays shapes in this workbook See ShapeDisplayType |
| [getShared](#getshared)() | Gets a value that indicates whether the Workbook is shared. |
| [getSheetTabBarWidth](#getsheettabbarwidth)() | Width of worksheet tab bar (in 1/1000 of window width). |
| [getShowTabs](#getshowtabs)() | Gets a value whether the Workbook tabs are displayed. |
| [getSignificantDigits](#getsignificantdigits)() | :deprecated: Use SignificantDigitsType property instead. |
| [getSignificantDigitsType](#getsignificantdigitstype)() | Gets the type of significant digits for outputting numeric values in this workbook. Default value is CellsHelper.getSignificantDigitsType(). See SignificantDigitsType |
| [getSmartTagOptions](#getsmarttagoptions)() | Gets the options of the smart tag. |
| [getStreamProvider](#getstreamprovider)() | :deprecated: Use ResourceProvider property instead. |
| [getThemeFont](#getthemefont)(int) | Gets the default theme font name. |
| [getUpdateAdjacentCellsBorder](#getupdateadjacentcellsborder)() | Indicates whether update adjacent cells' border. |
| [getUpdateLinksType](#getupdatelinkstype)() | Gets how updates external links when the workbook is opened. See UpdateLinksType |
| [getWarningCallback](#getwarningcallback)() | Gets warning callback. |
| [getWindowHeight](#getwindowheight)() | The height of the window, in unit of point. |
| [getWindowHeightCM](#getwindowheightcm)() | The height of the window, in unit of centimeter. |
| [getWindowHeightInch](#getwindowheightinch)() | The height of the window, in unit of inch. |
| [getWindowLeft](#getwindowleft)() | The distance from the left edge of the client area to the left edge of the window, in unit of point. |
| [getWindowLeftCM](#getwindowleftcm)() | The distance from the left edge of the client area to the left edge of the window. In unit of centimeter. |
| [getWindowLeftInch](#getwindowleftinch)() | The distance from the left edge of the client area to the left edge of the window. In unit of inch. |
| [getWindowTop](#getwindowtop)() | The distance from the top edge of the client area to the top edge of the window, in unit of point. |
| [getWindowTopCM](#getwindowtopcm)() | The distance from the top edge of the client area to the top edge of the window, in unit of centimeter. |
| [getWindowTopInch](#getwindowtopinch)() | The distance from the top edge of the client area to the top edge of the window, in unit of inch. |
| [getWindowWidth](#getwindowwidth)() | The width of the window, in unit of point. |
| [getWindowWidthCM](#getwindowwidthcm)() | The width of the window, in unit of centimeter. |
| [getWindowWidthInch](#getwindowwidthinch)() | The width of the window, in unit of inch. |
| [getWpsCompatibility](#getwpscompatibility)() | Indicates whether to be compatible with WPS. |
| [getWriteProtection](#getwriteprotection)() | Provides access to the workbook write protection options. |
| [isDefaultEncrypted](#isdefaultencrypted)() | Indicates whether encrypting the workbook with default password if Structure and Windows of the workbook are locked. |
| [isEncrypted](#isencrypted)() | Gets a value that indicates whether a password is required to open this workbook. |
| [isHScrollBarVisible](#ishscrollbarvisible)() | Gets a value indicating whether the generated spreadsheet will contain a horizontal scroll bar. |
| [isHidden](#ishidden)() | Indicates whether this workbook is hidden. |
| [isMinimized](#isminimized)() | Represents whether the generated spreadsheet will be opened Minimized. |
| [isProtected](#isprotected)() | Gets a value that indicates whether the structure or window of the Workbook is protected. |
| [isVScrollBarVisible](#isvscrollbarvisible)() | Gets a value indicating whether the generated spreadsheet will contain a vertical scroll bar. |
| [setAuthor](#setauthor)(str) | Sets the author of the file. |
| [setAutoCompressPictures](#setautocompresspictures)(bool) | Specifies a boolean value that indicates the application automatically compressed pictures in the workbook. |
| [setAutoRecover](#setautorecover)(bool) | Indicates whether the file is marked for auto-recovery. |
| [setBuildVersion](#setbuildversion)(str) | Specifies the incremental public release of the application. |
| [setCheckCompatibility](#setcheckcompatibility)(bool) | Indicates whether check compatibility with earlier versions when saving workbook. |
| [setCheckCustomNumberFormat](#setcheckcustomnumberformat)(bool) | Indicates whether checking custom number format when setting Style.Custom. |
| [setCheckExcelRestriction](#setcheckexcelrestriction)(bool) | Whether check restriction of excel file when user modify cells related objects. For example, excel does not allow inputting string value longer than 32K. When you input a value longer than 32K such as by Cell.PutValue(string), if this property is true, you will get an Exception. If this property is false, we will accept your input string value as the cell's value so that later you can output the complete string value for other file formats such as CSV. However, if you have set such kind of value that is invalid for excel file format, you should not save the workbook as excel file format later. Otherwise there may be unexpected error for the generated excel file. |
| [setCompliance](#setcompliance)(int) | Specifies the OOXML version for the output document. The default value is Ecma376_2006. See OoxmlCompliance |
| [setCrashSave](#setcrashsave)(bool) | indicates whether the application last saved the workbook file after a crash. |
| [setDataExtractLoad](#setdataextractload)(bool) | indicates whether the application last opened the workbook for data recovery. |
| [setDate1904](#setdate1904)(bool) | Sets a value which represents if the workbook uses the 1904 date system. |
| [setDefaultEncrypted](#setdefaultencrypted)(bool) | Indicates whether encrypting the workbook with default password if Structure and Windows of the workbook are locked. |
| [setDefaultImageResolution](#setdefaultimageresolution)(int) | Sets default resolution of image. |
| [setDiscardImageEditData](#setdiscardimageeditdata)(bool) | Indicates whether discarding editting image data. |
| [setDisplayDrawingObjects](#setdisplaydrawingobjects)(int) | Indicates whether and how to show objects in the workbook. See DisplayDrawingObjects |
| [setEnableMacros](#setenablemacros)(bool) | Enable macros; |
| [setFirstVisibleTab](#setfirstvisibletab)(int) | Sets the first visible worksheet tab. |
| [setGlobalizationSettings](#setglobalizationsettings)(GlobalizationSettings) | Sets the globalization settings. |
| [setHScrollBarVisible](#sethscrollbarvisible)(bool) | Sets a value indicating whether the generated spreadsheet will contain a horizontal scroll bar. |
| [setHidden](#sethidden)(bool) | Indicates whether this workbook is hidden. |
| [setHidePivotFieldList](#sethidepivotfieldlist)(bool) | Sets whether hide the field list for the PivotTable. |
| [setLanguageCode](#setlanguagecode)(int) | Sets the user interface language of the Workbook version based on CountryCode that has saved the file. See CountryCode |
| [setLocale](#setlocale)(Locale) | Sets the Locale used by this workbook. |
| [setMaxRowsOfSharedFormula](#setmaxrowsofsharedformula)(int) | Sets the max row number of shared formula. |
| [setMaxUniqueItemsPerField](#setmaxuniqueitemsperfield)(int) | Sets the limitation of unique items per field |
| [setMemorySetting](#setmemorysetting)(int) | Sets the memory usage options. The new option will be taken as the default option for newly created worksheets but does not take effect for existing worksheets. See MemorySetting |
| [setMinimized](#setminimized)(bool) | Represents whether the generated spreadsheet will be opened Minimized. |
| [setNumberDecimalSeparator](#setnumberdecimalseparator)(str) | Sets the decimal separator for formatting/parsing numeric values. Default is the decimal separator of current Region. |
| [setNumberGroupSeparator](#setnumbergroupseparator)(str) | Sets the character that separates groups of digits to the left of the decimal in numeric values. Default is the group separator of current Region. |
| [setPageOrientationType](#setpageorientationtype)(int) | Set the type of print orientation for the whole workbook. |
| [setPaperSize](#setpapersize)(int) | Sets the default print paper size. See PaperSizeType |
| [setPassword](#setpassword)(str) | Represents Workbook file encryption password. |
| [setPropertiesFollowChartPoint](#setpropertiesfollowchartpoint)(bool) | Indicates whether datapoint properties and datalabels in all charts in this workbook follow their reference. |
| [setQuotePrefixToStyle](#setquoteprefixtostyle)(bool) | Indicates whether setting Style.getQuotePrefix() property when entering the string value(which starts with single quote mark ) to the cell |
| [setRegion](#setregion)(int) | Sets the regional settings for workbook. See CountryCode |
| [setRemovePersonalInformation](#setremovepersonalinformation)(bool) | True if personal information can be removed from the specified workbook. |
| [setRepairLoad](#setrepairload)(bool) | Indicates whether the application last opened the workbook in safe or repair mode. |
| [setResourceProvider](#setresourceprovider)(IStreamProvider) | Sets the stream provider for external resource, such as loading image data for picture of type "LinkToFile". |
| [setShapeDisplayType](#setshapedisplaytype)(int) | Sets how the application displays shapes in this workbook See ShapeDisplayType |
| [setShared](#setshared)(bool) | Sets a value that indicates whether the Workbook is shared. |
| [setSheetTabBarWidth](#setsheettabbarwidth)(int) | Width of worksheet tab bar (in 1/1000 of window width). |
| [setShowTabs](#setshowtabs)(bool) | Sets a value whether the Workbook tabs are displayed. |
| [setSignificantDigits](#setsignificantdigits)(int) | :deprecated: Use SignificantDigitsType property instead. |
| [setSignificantDigitsType](#setsignificantdigitstype)(int) | Sets the type of significant digits for outputting numeric values in this workbook. Default value is CellsHelper.getSignificantDigitsType(). See SignificantDigitsType |
| [setStreamProvider](#setstreamprovider)(IStreamProvider) | :deprecated: Use ResourceProvider property instead. |
| [setUpdateAdjacentCellsBorder](#setupdateadjacentcellsborder)(bool) | Indicates whether update adjacent cells' border. |
| [setUpdateLinksType](#setupdatelinkstype)(int) | Sets how updates external links when the workbook is opened. See UpdateLinksType |
| [setVScrollBarVisible](#setvscrollbarvisible)(bool) | Sets a value indicating whether the generated spreadsheet will contain a vertical scroll bar. |
| [setWarningCallback](#setwarningcallback)(IWarningCallback) | Sets warning callback. |
| [setWindowHeight](#setwindowheight)(float) | The height of the window, in unit of point. |
| [setWindowHeightCM](#setwindowheightcm)(float) | The height of the window, in unit of centimeter. |
| [setWindowHeightInch](#setwindowheightinch)(float) | The height of the window, in unit of inch. |
| [setWindowLeft](#setwindowleft)(float) | The distance from the left edge of the client area to the left edge of the window, in unit of point. |
| [setWindowLeftCM](#setwindowleftcm)(float) | The distance from the left edge of the client area to the left edge of the window. In unit of centimeter. |
| [setWindowLeftInch](#setwindowleftinch)(float) | The distance from the left edge of the client area to the left edge of the window. In unit of inch. |
| [setWindowTop](#setwindowtop)(float) | The distance from the top edge of the client area to the top edge of the window, in unit of point. |
| [setWindowTopCM](#setwindowtopcm)(float) | The distance from the top edge of the client area to the top edge of the window, in unit of centimeter. |
| [setWindowTopInch](#setwindowtopinch)(float) | The distance from the top edge of the client area to the top edge of the window, in unit of inch. |
| [setWindowWidth](#setwindowwidth)(float) | The width of the window, in unit of point. |
| [setWindowWidthCM](#setwindowwidthcm)(float) | The width of the window, in unit of centimeter. |
| [setWindowWidthInch](#setwindowwidthinch)(float) | The width of the window, in unit of inch. |
| [setWpsCompatibility](#setwpscompatibility)(bool) | Indicates whether to be compatible with WPS. |

### dispose() {#dispose}

Releases resources.

```python
def dispose(self) -> None
```

**Returns:** None

### getAuthor() {#getauthor}

Gets the author of the file.

```python
def getAuthor(self) -> str
```

**Returns:** str

### getAutoCompressPictures() {#getautocompresspictures}

Specifies a boolean value that indicates the application automatically compressed pictures in the workbook.

```python
def getAutoCompressPictures(self) -> bool
```

**Returns:** bool

### getAutoRecover() {#getautorecover}

Indicates whether the file is marked for auto-recovery.

```python
def getAutoRecover(self) -> bool
```

**Returns:** bool

### getBuildVersion() {#getbuildversion}

Specifies the incremental public release of the application.

```python
def getBuildVersion(self) -> str
```

**Returns:** str

### getCheckCompatibility() {#getcheckcompatibility}

Indicates whether check compatibility with earlier versions when saving workbook.

```python
def getCheckCompatibility(self) -> bool
```

**Returns:** bool

### getCheckCustomNumberFormat() {#getcheckcustomnumberformat}

Indicates whether checking custom number format when setting Style.Custom.

```python
def getCheckCustomNumberFormat(self) -> bool
```

**Returns:** bool

### getCheckExcelRestriction() {#getcheckexcelrestriction}

Whether check restriction of excel file when user modify cells related objects. For example, excel does not allow inputting string value longer than 32K. When you input a value longer than 32K such as by Cell.PutValue(string), if this property is true, you will get an Exception. If this property is false, we will accept your input string value as the cell's value so that later you can output the complete string value for other file formats such as CSV. However, if you have set such kind of value that is invalid for excel file format, you should not save the workbook as excel file format later. Otherwise there may be unexpected error for the generated excel file.

```python
def getCheckExcelRestriction(self) -> bool
```

**Returns:** bool

### getCompliance() {#getcompliance}

Specifies the OOXML version for the output document. The default value is Ecma376_2006. See OoxmlCompliance

```python
def getCompliance(self) -> int
```

**Returns:** int

### getCrashSave() {#getcrashsave}

indicates whether the application last saved the workbook file after a crash.

```python
def getCrashSave(self) -> bool
```

**Returns:** bool

### getDataExtractLoad() {#getdataextractload}

indicates whether the application last opened the workbook for data recovery.

```python
def getDataExtractLoad(self) -> bool
```

**Returns:** bool

### getDate1904() {#getdate1904}

Gets a value which represents if the workbook uses the 1904 date system.

```python
def getDate1904(self) -> bool
```

**Returns:** bool

### getDefaultImageResolution() {#getdefaultimageresolution}

Gets default resolution of image.

```python
def getDefaultImageResolution(self) -> int
```

**Returns:** int

### getDefaultStyleSettings() {#getdefaultstylesettings}

Gets the settings for default values of style-related properties for this workbook.

```python
def getDefaultStyleSettings(self) -> DefaultStyleSettings
```

**Returns:** [DefaultStyleSettings](../../../asposecells.api/defaultstylesettings/)

### getDiscardImageEditData() {#getdiscardimageeditdata}

Indicates whether discarding editting image data.

```python
def getDiscardImageEditData(self) -> bool
```

**Returns:** bool

### getDisplayDrawingObjects() {#getdisplaydrawingobjects}

Indicates whether and how to show objects in the workbook. See DisplayDrawingObjects

```python
def getDisplayDrawingObjects(self) -> int
```

**Returns:** int

### getEnableMacros() {#getenablemacros}

Enable macros;

```python
def getEnableMacros(self) -> bool
```

**Returns:** bool

### getFirstVisibleTab() {#getfirstvisibletab}

Gets the first visible worksheet tab.

```python
def getFirstVisibleTab(self) -> int
```

**Returns:** int

### getFormulaSettings() {#getformulasettings}

Gets the settings for formula-related features.

```python
def getFormulaSettings(self) -> FormulaSettings
```

**Returns:** [FormulaSettings](../../../asposecells.api/formulasettings/)

### getGlobalizationSettings() {#getglobalizationsettings}

Gets the globalization settings.

```python
def getGlobalizationSettings(self) -> GlobalizationSettings
```

**Returns:** [GlobalizationSettings](../../../asposecells.api/globalizationsettings/)

### getHidePivotFieldList() {#gethidepivotfieldlist}

Gets whether hide the field list for the PivotTable.

```python
def getHidePivotFieldList(self) -> bool
```

**Returns:** bool

### getLanguageCode() {#getlanguagecode}

Gets the user interface language of the Workbook version based on CountryCode that has saved the file. See CountryCode

```python
def getLanguageCode(self) -> int
```

**Returns:** int

### getLocale() {#getlocale}

Gets the Locale used by this workbook.

```python
def getLocale(self) -> Locale
```

**Returns:** Locale

### getMaxColumn() {#getmaxcolumn}

Gets the max column index, zero-based.

```python
def getMaxColumn(self) -> int
```

**Returns:** int

### getMaxRow() {#getmaxrow}

Gets the max row index, zero-based.

```python
def getMaxRow(self) -> int
```

**Returns:** int

### getMaxRowsOfSharedFormula() {#getmaxrowsofsharedformula}

Gets the max row number of shared formula.

```python
def getMaxRowsOfSharedFormula(self) -> int
```

**Returns:** int

### getMaxUniqueItemsPerField() {#getmaxuniqueitemsperfield}

Gets the limitation of unique items per field

```python
def getMaxUniqueItemsPerField(self) -> int
```

**Returns:** int

### getMemorySetting() {#getmemorysetting}

Gets the memory usage options. The new option will be taken as the default option for newly created worksheets but does not take effect for existing worksheets. See MemorySetting

```python
def getMemorySetting(self) -> int
```

**Returns:** int

### getNumberDecimalSeparator() {#getnumberdecimalseparator}

Gets the decimal separator for formatting/parsing numeric values. Default is the decimal separator of current Region.

```python
def getNumberDecimalSeparator(self) -> str
```

**Returns:** str

### getNumberGroupSeparator() {#getnumbergroupseparator}

Gets the character that separates groups of digits to the left of the decimal in numeric values. Default is the group separator of current Region.

```python
def getNumberGroupSeparator(self) -> str
```

**Returns:** str

### getPaperSize() {#getpapersize}

Gets the default print paper size. See PaperSizeType

```python
def getPaperSize(self) -> int
```

**Returns:** int

### getPassword() {#getpassword}

Represents Workbook file encryption password.

```python
def getPassword(self) -> str
```

**Returns:** str

### getPropertiesFollowChartPoint() {#getpropertiesfollowchartpoint}

Indicates whether datapoint properties and datalabels in all charts in this workbook follow their reference.

```python
def getPropertiesFollowChartPoint(self) -> bool
```

**Returns:** bool

### getProtectionType() {#getprotectiontype}

Gets the protection type of the workbook. See ProtectionType

```python
def getProtectionType(self) -> int
```

**Returns:** int

### getQuotePrefixToStyle() {#getquoteprefixtostyle}

Indicates whether setting Style.getQuotePrefix() property when entering the string value(which starts  with single quote mark ) to the cell

```python
def getQuotePrefixToStyle(self) -> bool
```

**Returns:** bool

### getRegion() {#getregion}

Gets the regional settings for workbook. See CountryCode

```python
def getRegion(self) -> int
```

**Returns:** int

### getRemovePersonalInformation() {#getremovepersonalinformation}

True if personal information can be removed from the specified workbook.

```python
def getRemovePersonalInformation(self) -> bool
```

**Returns:** bool

### getRepairLoad() {#getrepairload}

Indicates whether the application last opened the workbook in safe or repair mode.

```python
def getRepairLoad(self) -> bool
```

**Returns:** bool

### getResourceProvider() {#getresourceprovider}

Gets the stream provider for external resource, such as loading image data for picture of type "LinkToFile".

```python
def getResourceProvider(self) -> IStreamProvider
```

**Returns:** [IStreamProvider](../../../asposecells.api/istreamprovider/)

### getShapeDisplayType() {#getshapedisplaytype}

Gets how the application displays shapes in this workbook See ShapeDisplayType

```python
def getShapeDisplayType(self) -> int
```

**Returns:** int

### getShared() {#getshared}

Gets a value that indicates whether the Workbook is shared.

```python
def getShared(self) -> bool
```

**Returns:** bool

### getSheetTabBarWidth() {#getsheettabbarwidth}

Width of worksheet tab bar (in 1/1000 of window width).

```python
def getSheetTabBarWidth(self) -> int
```

**Returns:** int

### getShowTabs() {#getshowtabs}

Gets a value whether the Workbook tabs are displayed.

```python
def getShowTabs(self) -> bool
```

**Returns:** bool

### getSignificantDigits() {#getsignificantdigits}

:deprecated: Use SignificantDigitsType property instead.

```python
def getSignificantDigits(self) -> int
```

**Returns:** int

### getSignificantDigitsType() {#getsignificantdigitstype}

Gets the type of significant digits for outputting numeric values in this workbook. Default value is CellsHelper.getSignificantDigitsType(). See SignificantDigitsType

```python
def getSignificantDigitsType(self) -> int
```

**Returns:** int

### getSmartTagOptions() {#getsmarttagoptions}

Gets the options of the smart tag.

```python
def getSmartTagOptions(self) -> SmartTagOptions
```

**Returns:** [SmartTagOptions](../../../asposecells.api/smarttagoptions/)

### getStreamProvider() {#getstreamprovider}

:deprecated: Use ResourceProvider property instead.

```python
def getStreamProvider(self) -> IStreamProvider
```

**Returns:** [IStreamProvider](../../../asposecells.api/istreamprovider/)

### getThemeFont(int) {#getthemefont}

Gets the default theme font name.

```python
def getThemeFont(self, type : int) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int | FontSchemeType. The scheme type of the font. |

**Returns:** str

### getUpdateAdjacentCellsBorder() {#getupdateadjacentcellsborder}

Indicates whether update adjacent cells' border.

```python
def getUpdateAdjacentCellsBorder(self) -> bool
```

**Returns:** bool

### getUpdateLinksType() {#getupdatelinkstype}

Gets how updates external links when the workbook is opened. See UpdateLinksType

```python
def getUpdateLinksType(self) -> int
```

**Returns:** int

### getWarningCallback() {#getwarningcallback}

Gets warning callback.

```python
def getWarningCallback(self) -> IWarningCallback
```

**Returns:** [IWarningCallback](../../../asposecells.api/iwarningcallback/)

### getWindowHeight() {#getwindowheight}

The height of the window, in unit of point.

```python
def getWindowHeight(self) -> float
```

**Returns:** float

### getWindowHeightCM() {#getwindowheightcm}

The height of the window, in unit of centimeter.

```python
def getWindowHeightCM(self) -> float
```

**Returns:** float

### getWindowHeightInch() {#getwindowheightinch}

The height of the window, in unit of inch.

```python
def getWindowHeightInch(self) -> float
```

**Returns:** float

### getWindowLeft() {#getwindowleft}

The distance from the left edge of the client area to the left edge of the window, in unit of point.

```python
def getWindowLeft(self) -> float
```

**Returns:** float

### getWindowLeftCM() {#getwindowleftcm}

The distance from the left edge of the client area to the left edge of the window. In unit of centimeter.

```python
def getWindowLeftCM(self) -> float
```

**Returns:** float

### getWindowLeftInch() {#getwindowleftinch}

The distance from the left edge of the client area to the left edge of the window. In unit of inch.

```python
def getWindowLeftInch(self) -> float
```

**Returns:** float

### getWindowTop() {#getwindowtop}

The distance from the top edge of the client area to the top edge of the window, in unit of point.

```python
def getWindowTop(self) -> float
```

**Returns:** float

### getWindowTopCM() {#getwindowtopcm}

The distance from the top edge of the client area to the top edge of the window, in unit of centimeter.

```python
def getWindowTopCM(self) -> float
```

**Returns:** float

### getWindowTopInch() {#getwindowtopinch}

The distance from the top edge of the client area to the top edge of the window, in unit of inch.

```python
def getWindowTopInch(self) -> float
```

**Returns:** float

### getWindowWidth() {#getwindowwidth}

The width of the window, in unit of point.

```python
def getWindowWidth(self) -> float
```

**Returns:** float

### getWindowWidthCM() {#getwindowwidthcm}

The width of the window, in unit of centimeter.

```python
def getWindowWidthCM(self) -> float
```

**Returns:** float

### getWindowWidthInch() {#getwindowwidthinch}

The width of the window, in unit of inch.

```python
def getWindowWidthInch(self) -> float
```

**Returns:** float

### getWpsCompatibility() {#getwpscompatibility}

Indicates whether to be compatible with WPS.

```python
def getWpsCompatibility(self) -> bool
```

**Returns:** bool

### getWriteProtection() {#getwriteprotection}

Provides access to the workbook write protection options.

```python
def getWriteProtection(self) -> WriteProtection
```

**Returns:** [WriteProtection](../../../asposecells.api/writeprotection/)

### isDefaultEncrypted() {#isdefaultencrypted}

Indicates whether encrypting the workbook with default password if Structure and Windows of the workbook are locked.

```python
def isDefaultEncrypted(self) -> bool
```

**Returns:** bool

### isEncrypted() {#isencrypted}

Gets a value that indicates whether a password is required to open this workbook.

```python
def isEncrypted(self) -> bool
```

**Returns:** bool

### isHScrollBarVisible() {#ishscrollbarvisible}

Gets a value indicating whether the generated spreadsheet will contain a horizontal scroll bar.

```python
def isHScrollBarVisible(self) -> bool
```

**Returns:** bool

### isHidden() {#ishidden}

Indicates whether this workbook is hidden.

```python
def isHidden(self) -> bool
```

**Returns:** bool

### isMinimized() {#isminimized}

Represents whether the generated spreadsheet will be opened Minimized.

```python
def isMinimized(self) -> bool
```

**Returns:** bool

### isProtected() {#isprotected}

Gets a value that indicates whether the structure or window of the Workbook is protected.

```python
def isProtected(self) -> bool
```

**Returns:** bool

### isVScrollBarVisible() {#isvscrollbarvisible}

Gets a value indicating whether the generated spreadsheet will contain a vertical scroll bar.

```python
def isVScrollBarVisible(self) -> bool
```

**Returns:** bool

### setAuthor(str) {#setauthor}

Sets the author of the file.

```python
def setAuthor(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setAutoCompressPictures(bool) {#setautocompresspictures}

Specifies a boolean value that indicates the application automatically compressed pictures in the workbook.

```python
def setAutoCompressPictures(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setAutoRecover(bool) {#setautorecover}

Indicates whether the file is marked for auto-recovery.

```python
def setAutoRecover(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setBuildVersion(str) {#setbuildversion}

Specifies the incremental public release of the application.

```python
def setBuildVersion(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setCheckCompatibility(bool) {#setcheckcompatibility}

Indicates whether check compatibility with earlier versions when saving workbook.

```python
def setCheckCompatibility(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setCheckCustomNumberFormat(bool) {#setcheckcustomnumberformat}

Indicates whether checking custom number format when setting Style.Custom.

```python
def setCheckCustomNumberFormat(self, value : bool) -> None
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

### setCompliance(int) {#setcompliance}

Specifies the OOXML version for the output document. The default value is Ecma376_2006. See OoxmlCompliance

```python
def setCompliance(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setCrashSave(bool) {#setcrashsave}

indicates whether the application last saved the workbook file after a crash.

```python
def setCrashSave(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setDataExtractLoad(bool) {#setdataextractload}

indicates whether the application last opened the workbook for data recovery.

```python
def setDataExtractLoad(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setDate1904(bool) {#setdate1904}

Sets a value which represents if the workbook uses the 1904 date system.

```python
def setDate1904(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setDefaultEncrypted(bool) {#setdefaultencrypted}

Indicates whether encrypting the workbook with default password if Structure and Windows of the workbook are locked.

```python
def setDefaultEncrypted(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setDefaultImageResolution(int) {#setdefaultimageresolution}

Sets default resolution of image.

```python
def setDefaultImageResolution(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setDiscardImageEditData(bool) {#setdiscardimageeditdata}

Indicates whether discarding editting image data.

```python
def setDiscardImageEditData(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setDisplayDrawingObjects(int) {#setdisplaydrawingobjects}

Indicates whether and how to show objects in the workbook. See DisplayDrawingObjects

```python
def setDisplayDrawingObjects(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setEnableMacros(bool) {#setenablemacros}

Enable macros;

```python
def setEnableMacros(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setFirstVisibleTab(int) {#setfirstvisibletab}

Sets the first visible worksheet tab.

```python
def setFirstVisibleTab(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setGlobalizationSettings(GlobalizationSettings) {#setglobalizationsettings}

Sets the globalization settings.

```python
def setGlobalizationSettings(self, value : GlobalizationSettings) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | GlobalizationSettings |  |

**Returns:** None

### setHScrollBarVisible(bool) {#sethscrollbarvisible}

Sets a value indicating whether the generated spreadsheet will contain a horizontal scroll bar.

```python
def setHScrollBarVisible(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setHidden(bool) {#sethidden}

Indicates whether this workbook is hidden.

```python
def setHidden(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setHidePivotFieldList(bool) {#sethidepivotfieldlist}

Sets whether hide the field list for the PivotTable.

```python
def setHidePivotFieldList(self, value : bool) -> None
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

### setLocale(Locale) {#setlocale}

Sets the Locale used by this workbook.

```python
def setLocale(self, value : Locale) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Locale |  |

**Returns:** None

### setMaxRowsOfSharedFormula(int) {#setmaxrowsofsharedformula}

Sets the max row number of shared formula.

```python
def setMaxRowsOfSharedFormula(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setMaxUniqueItemsPerField(int) {#setmaxuniqueitemsperfield}

Sets the limitation of unique items per field

```python
def setMaxUniqueItemsPerField(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setMemorySetting(int) {#setmemorysetting}

Sets the memory usage options. The new option will be taken as the default option for newly created worksheets but does not take effect for existing worksheets. See MemorySetting

```python
def setMemorySetting(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setMinimized(bool) {#setminimized}

Represents whether the generated spreadsheet will be opened Minimized.

```python
def setMinimized(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setNumberDecimalSeparator(str) {#setnumberdecimalseparator}

Sets the decimal separator for formatting/parsing numeric values. Default is the decimal separator of current Region.

```python
def setNumberDecimalSeparator(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setNumberGroupSeparator(str) {#setnumbergroupseparator}

Sets the character that separates groups of digits to the left of the decimal in numeric values. Default is the group separator of current Region.

```python
def setNumberGroupSeparator(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setPageOrientationType(int) {#setpageorientationtype}

Set the type of  print orientation for the whole workbook.

```python
def setPageOrientationType(self, pageOrientationType : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| pageOrientationType | int | PageOrientationType. The page orientation type |

**Returns:** None

### setPaperSize(int) {#setpapersize}

Sets the default print paper size. See PaperSizeType

```python
def setPaperSize(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setPassword(str) {#setpassword}

Represents Workbook file encryption password.

```python
def setPassword(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setPropertiesFollowChartPoint(bool) {#setpropertiesfollowchartpoint}

Indicates whether datapoint properties and datalabels in all charts in this workbook follow their reference.

```python
def setPropertiesFollowChartPoint(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setQuotePrefixToStyle(bool) {#setquoteprefixtostyle}

Indicates whether setting Style.getQuotePrefix() property when entering the string value(which starts  with single quote mark ) to the cell

```python
def setQuotePrefixToStyle(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setRegion(int) {#setregion}

Sets the regional settings for workbook. See CountryCode

```python
def setRegion(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setRemovePersonalInformation(bool) {#setremovepersonalinformation}

True if personal information can be removed from the specified workbook.

```python
def setRemovePersonalInformation(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setRepairLoad(bool) {#setrepairload}

Indicates whether the application last opened the workbook in safe or repair mode.

```python
def setRepairLoad(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setResourceProvider(IStreamProvider) {#setresourceprovider}

Sets the stream provider for external resource, such as loading image data for picture of type "LinkToFile".

```python
def setResourceProvider(self, value : IStreamProvider) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IStreamProvider |  |

**Returns:** None

### setShapeDisplayType(int) {#setshapedisplaytype}

Sets how the application displays shapes in this workbook See ShapeDisplayType

```python
def setShapeDisplayType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setShared(bool) {#setshared}

Sets a value that indicates whether the Workbook is shared.

```python
def setShared(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setSheetTabBarWidth(int) {#setsheettabbarwidth}

Width of worksheet tab bar (in 1/1000 of window width).

```python
def setSheetTabBarWidth(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setShowTabs(bool) {#setshowtabs}

Sets a value whether the Workbook tabs are displayed.

```python
def setShowTabs(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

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

Sets the type of significant digits for outputting numeric values in this workbook. Default value is CellsHelper.getSignificantDigitsType(). See SignificantDigitsType

```python
def setSignificantDigitsType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setStreamProvider(IStreamProvider) {#setstreamprovider}

:deprecated: Use ResourceProvider property instead.

```python
def setStreamProvider(self, value : IStreamProvider) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IStreamProvider |  |

**Returns:** None

### setUpdateAdjacentCellsBorder(bool) {#setupdateadjacentcellsborder}

Indicates whether update adjacent cells' border.

```python
def setUpdateAdjacentCellsBorder(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setUpdateLinksType(int) {#setupdatelinkstype}

Sets how updates external links when the workbook is opened. See UpdateLinksType

```python
def setUpdateLinksType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setVScrollBarVisible(bool) {#setvscrollbarvisible}

Sets a value indicating whether the generated spreadsheet will contain a vertical scroll bar.

```python
def setVScrollBarVisible(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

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

### setWindowHeight(float) {#setwindowheight}

The height of the window, in unit of point.

```python
def setWindowHeight(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setWindowHeightCM(float) {#setwindowheightcm}

The height of the window, in unit of centimeter.

```python
def setWindowHeightCM(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setWindowHeightInch(float) {#setwindowheightinch}

The height of the window, in unit of inch.

```python
def setWindowHeightInch(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setWindowLeft(float) {#setwindowleft}

The distance from the left edge of the client area to the left edge of the window, in unit of point.

```python
def setWindowLeft(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setWindowLeftCM(float) {#setwindowleftcm}

The distance from the left edge of the client area to the left edge of the window. In unit of centimeter.

```python
def setWindowLeftCM(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setWindowLeftInch(float) {#setwindowleftinch}

The distance from the left edge of the client area to the left edge of the window. In unit of inch.

```python
def setWindowLeftInch(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setWindowTop(float) {#setwindowtop}

The distance from the top edge of the client area to the top edge of the window, in unit of point.

```python
def setWindowTop(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setWindowTopCM(float) {#setwindowtopcm}

The distance from the top edge of the client area to the top edge of the window, in unit of centimeter.

```python
def setWindowTopCM(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setWindowTopInch(float) {#setwindowtopinch}

The distance from the top edge of the client area to the top edge of the window, in unit of inch.

```python
def setWindowTopInch(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setWindowWidth(float) {#setwindowwidth}

The width of the window, in unit of point.

```python
def setWindowWidth(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setWindowWidthCM(float) {#setwindowwidthcm}

The width of the window, in unit of centimeter.

```python
def setWindowWidthCM(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setWindowWidthInch(float) {#setwindowwidthinch}

The width of the window, in unit of inch.

```python
def setWindowWidthInch(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setWpsCompatibility(bool) {#setwpscompatibility}

Indicates whether to be compatible with WPS.

```python
def setWpsCompatibility(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

