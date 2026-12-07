---
title: "PaginatedSaveOptions Class"
linktitle: "PaginatedSaveOptions"
articleTitle: "PaginatedSaveOptions"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.PaginatedSaveOptions class. Represents the options for pagination."
type: docs
weight: 4680
url: "/python-java/asposecells.api/paginatedsaveoptions/"
keywords: "PaginatedSaveOptions, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## PaginatedSaveOptions class

Represents the options for pagination.

```python
class PaginatedSaveOptions : SaveOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [PaginatedSaveOptions](#constructor)() | Initializes a new instance of the PaginatedSaveOptions class. |

## Methods

| Name | Description |
| --- | --- |
| [getAllColumnsInOnePagePerSheet](#getallcolumnsinonepagepersheet)() | If AllColumnsInOnePagePerSheet is true , all column content of one sheet will output to only one page in result. The width of paper size of pagesetup will be ignored, and the other settings of pagesetup will still take effect. |
| [getCachedFileFolder](../../asposecells.api/saveoptions/#getcachedfilefolder)() | The folder for temporary files that may be used as data cache. |
| [getCheckExcelRestriction](../../asposecells.api/saveoptions/#getcheckexcelrestriction)() | Whether check restriction of excel file when user modify cells related objects. For example, excel does not allow inputting string value longer than 32K. When you input a value longer than 32K, it will be truncated. |
| [getCheckFontCompatibility](#getcheckfontcompatibility)() | Indicates whether to check font compatibility for every character in text. |
| [getCheckWorkbookDefaultFont](#getcheckworkbookdefaultfont)() | When characters in the Excel are Unicode and not be set with correct font in cell style, They may appear as block in pdf,image. Set this to true to try to use workbook's default font to show these characters first. |
| [getClearData](../../asposecells.api/saveoptions/#getcleardata)() | Make the workbook empty after saving the file. |
| [getCreateDirectory](../../asposecells.api/saveoptions/#getcreatedirectory)() | If true and the directory does not exist, the directory will be automatically created before saving the file. |
| [getCustomRenderSettings](#getcustomrendersettings)() | Gets custom settings during rendering. |
| [getDefaultEditLanguage](#getdefaulteditlanguage)() | Gets default edit language. See DefaultEditLanguage |
| [getDefaultFont](#getdefaultfont)() | When characters in the Excel are Unicode and not be set with correct font in cell style, They may appear as block in pdf,image. Set the DefaultFont such as MingLiu or MS Gothic to show these characters. If this property is not set, Aspose.Cells will use system default font to show these unicode characters. |
| [getDrawObjectEventHandler](#getdrawobjecteventhandler)() | Implements this interface to get DrawObject and Bound when rendering. |
| [getEmfRenderSetting](#getemfrendersetting)() | Setting for rendering Emf metafile. See EmfRenderSetting |
| [getEncryptDocumentProperties](../../asposecells.api/saveoptions/#getencryptdocumentproperties)() | Indicates whether encrypt document properties when saving as .xls file. The default value is true. |
| [getGridlineColor](#getgridlinecolor)() | Gets gridline color. |
| [getGridlineType](#getgridlinetype)() | Gets gridline type. See GridlineType |
| [getIgnoreError](#getignoreerror)() | Indicates if you need to hide the error while rendering. The error can be error in shape, image, chart rendering, etc. |
| [getMergeAreas](../../asposecells.api/saveoptions/#getmergeareas)() | Indicates whether merge the areas of conditional formatting and validation before saving the file. |
| [getOnePagePerSheet](#getonepagepersheet)() | If OnePagePerSheet is true , all content of one sheet will output to only one page in result. The paper size of pagesetup will be invalid, and the other settings of pagesetup will still take effect. |
| [getOutputBlankPageWhenNothingToPrint](#getoutputblankpagewhennothingtoprint)() | Indicates whether to output a blank page when there is nothing to print. |
| [getPageCount](#getpagecount)() | Gets the number of pages to save. |
| [getPageIndex](#getpageindex)() | Gets the 0-based index of the first page to save. |
| [getPageSavingCallback](#getpagesavingcallback)() | Control/Indicate progress of page saving process. |
| [getPrintingPageType](#getprintingpagetype)() | Indicates which pages will not be printed. See PrintingPageType |
| [getRefreshChartCache](../../asposecells.api/saveoptions/#getrefreshchartcache)() | Indicates whether to cache the latest data of the chart. |
| [getRenderingBehavior](#getrenderingbehavior)() | Gets the Excel-specific rendering behaviors to apply. See ExcelRenderingBehavior |
| [getSaveFormat](../../asposecells.api/saveoptions/#getsaveformat)() | Gets the save file format. See SaveFormat |
| [getSheetSet](#getsheetset)() | Gets the sheets to render. Default is all visible sheets in the workbook: com.aspose.cells.SheetSet.getVisible(). The following code only renders active sheet to pdf. |
| [getSortExternalNames](../../asposecells.api/saveoptions/#getsortexternalnames)() | Indicates whether sorting external defined names before saving file. |
| [getSortNames](../../asposecells.api/saveoptions/#getsortnames)() | Indicates whether sorting defined names before saving file. |
| [getTextCrossType](#gettextcrosstype)() | Gets displaying text type when the text width is larger than cell width. See TextCrossType |
| [getUpdateSmartArt](../../asposecells.api/saveoptions/#getupdatesmartart)() | Indicates whether updating smart art setting. The default value is false. |
| [getValidateMergedAreas](../../asposecells.api/saveoptions/#getvalidatemergedareas)() | Indicates whether validate merged cells before saving the file. |
| [getWarningCallback](../../asposecells.api/saveoptions/#getwarningcallback)() | Gets warning callback. |
| [isFontSubstitutionCharGranularity](#isfontsubstitutionchargranularity)() | Indicates whether to only substitute the font of character when the cell font is not compatibility for it. |
| [setAllColumnsInOnePagePerSheet](#setallcolumnsinonepagepersheet)(bool) | If AllColumnsInOnePagePerSheet is true , all column content of one sheet will output to only one page in result. The width of paper size of pagesetup will be ignored, and the other settings of pagesetup will still take effect. |
| [setCachedFileFolder](../../asposecells.api/saveoptions/#setcachedfilefolder)(str) | The folder for temporary files that may be used as data cache. |
| [setCheckExcelRestriction](../../asposecells.api/saveoptions/#setcheckexcelrestriction)(bool) | Whether check restriction of excel file when user modify cells related objects. For example, excel does not allow inputting string value longer than 32K. When you input a value longer than 32K, it will be truncated. |
| [setCheckFontCompatibility](#setcheckfontcompatibility)(bool) | Indicates whether to check font compatibility for every character in text. |
| [setCheckWorkbookDefaultFont](#setcheckworkbookdefaultfont)(bool) | When characters in the Excel are Unicode and not be set with correct font in cell style, They may appear as block in pdf,image. Set this to true to try to use workbook's default font to show these characters first. |
| [setClearData](../../asposecells.api/saveoptions/#setcleardata)(bool) | Make the workbook empty after saving the file. |
| [setCreateDirectory](../../asposecells.api/saveoptions/#setcreatedirectory)(bool) | If true and the directory does not exist, the directory will be automatically created before saving the file. |
| [setCustomRenderSettings](#setcustomrendersettings)(CustomRenderSettings) | Sets custom settings during rendering. |
| [setDefaultEditLanguage](#setdefaulteditlanguage)(int) | Sets default edit language. See DefaultEditLanguage |
| [setDefaultFont](#setdefaultfont)(str) | When characters in the Excel are Unicode and not be set with correct font in cell style, They may appear as block in pdf,image. Set the DefaultFont such as MingLiu or MS Gothic to show these characters. If this property is not set, Aspose.Cells will use system default font to show these unicode characters. |
| [setDrawObjectEventHandler](#setdrawobjecteventhandler)(DrawObjectEventHandler) | Implements this interface to get DrawObject and Bound when rendering. |
| [setEmfRenderSetting](#setemfrendersetting)(int) | Setting for rendering Emf metafile. See EmfRenderSetting |
| [setEncryptDocumentProperties](../../asposecells.api/saveoptions/#setencryptdocumentproperties)(bool) | Indicates whether encrypt document properties when saving as .xls file. The default value is true. |
| [setFontSubstitutionCharGranularity](#setfontsubstitutionchargranularity)(bool) | Indicates whether to only substitute the font of character when the cell font is not compatibility for it. |
| [setGridlineColor](#setgridlinecolor)(Color) | Sets gridline color. |
| [setGridlineType](#setgridlinetype)(int) | Sets gridline type. See GridlineType |
| [setIgnoreError](#setignoreerror)(bool) | Indicates if you need to hide the error while rendering. The error can be error in shape, image, chart rendering, etc. |
| [setMergeAreas](../../asposecells.api/saveoptions/#setmergeareas)(bool) | Indicates whether merge the areas of conditional formatting and validation before saving the file. |
| [setOnePagePerSheet](#setonepagepersheet)(bool) | If OnePagePerSheet is true , all content of one sheet will output to only one page in result. The paper size of pagesetup will be invalid, and the other settings of pagesetup will still take effect. |
| [setOutputBlankPageWhenNothingToPrint](#setoutputblankpagewhennothingtoprint)(bool) | Indicates whether to output a blank page when there is nothing to print. |
| [setPageCount](#setpagecount)(int) | Sets the number of pages to save. |
| [setPageIndex](#setpageindex)(int) | Sets the 0-based index of the first page to save. |
| [setPageSavingCallback](#setpagesavingcallback)(IPageSavingCallback) | Control/Indicate progress of page saving process. |
| [setPrintingPageType](#setprintingpagetype)(int) | Indicates which pages will not be printed. See PrintingPageType |
| [setRefreshChartCache](../../asposecells.api/saveoptions/#setrefreshchartcache)(bool) | Indicates whether to cache the latest data of the chart. |
| [setRenderingBehavior](#setrenderingbehavior)(int) | Sets the Excel-specific rendering behaviors to apply. See ExcelRenderingBehavior |
| [setSheetSet](#setsheetset)(SheetSet) | Sets the sheets to render. Default is all visible sheets in the workbook: com.aspose.cells.SheetSet.getVisible(). |
| [setSortExternalNames](../../asposecells.api/saveoptions/#setsortexternalnames)(bool) | Indicates whether sorting external defined names before saving file. |
| [setSortNames](../../asposecells.api/saveoptions/#setsortnames)(bool) | Indicates whether sorting defined names before saving file. |
| [setTextCrossType](#settextcrosstype)(int) | Sets displaying text type when the text width is larger than cell width. See TextCrossType |
| [setUpdateSmartArt](../../asposecells.api/saveoptions/#setupdatesmartart)(bool) | Indicates whether updating smart art setting. The default value is false. |
| [setValidateMergedAreas](../../asposecells.api/saveoptions/#setvalidatemergedareas)(bool) | Indicates whether validate merged cells before saving the file. |
| [setWarningCallback](../../asposecells.api/saveoptions/#setwarningcallback)(IWarningCallback) | Sets warning callback. |

### PaginatedSaveOptions() {#constructor}

Initializes a new instance of the PaginatedSaveOptions class.

### getAllColumnsInOnePagePerSheet() {#getallcolumnsinonepagepersheet}

If AllColumnsInOnePagePerSheet is true , all column content of one sheet will output to only one page in result. The width of paper size of pagesetup will be ignored, and the other settings of pagesetup will still take effect.

```python
def getAllColumnsInOnePagePerSheet(self) -> bool
```

**Returns:** bool

### getCheckFontCompatibility() {#getcheckfontcompatibility}

Indicates whether to check font compatibility for every character in text.

```python
def getCheckFontCompatibility(self) -> bool
```

**Returns:** bool

### getCheckWorkbookDefaultFont() {#getcheckworkbookdefaultfont}

When characters in the Excel are Unicode and not be set with correct font in cell style, They may appear as block in pdf,image. Set this to true to try to use workbook's default font to show these characters first.

```python
def getCheckWorkbookDefaultFont(self) -> bool
```

**Returns:** bool

### getCustomRenderSettings() {#getcustomrendersettings}

Gets custom settings during rendering.

```python
def getCustomRenderSettings(self) -> CustomRenderSettings
```

**Returns:** [CustomRenderSettings](../../../asposecells.api/customrendersettings/)

### getDefaultEditLanguage() {#getdefaulteditlanguage}

Gets default edit language. See DefaultEditLanguage

```python
def getDefaultEditLanguage(self) -> int
```

**Returns:** int

### getDefaultFont() {#getdefaultfont}

When characters in the Excel are Unicode and not be set with correct font in cell style, They may appear as block in pdf,image. Set the DefaultFont such as MingLiu or MS Gothic to show these characters. If this property is not set, Aspose.Cells will use system default font to show these unicode characters.

```python
def getDefaultFont(self) -> str
```

**Returns:** str

### getDrawObjectEventHandler() {#getdrawobjecteventhandler}

Implements this interface to get DrawObject and Bound when rendering.

```python
def getDrawObjectEventHandler(self) -> DrawObjectEventHandler
```

**Returns:** [DrawObjectEventHandler](../../../asposecells.api/drawobjecteventhandler/)

### getEmfRenderSetting() {#getemfrendersetting}

Setting for rendering Emf metafile. See EmfRenderSetting

```python
def getEmfRenderSetting(self) -> int
```

**Returns:** int

### getGridlineColor() {#getgridlinecolor}

Gets gridline color.

```python
def getGridlineColor(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getGridlineType() {#getgridlinetype}

Gets gridline type. See GridlineType

```python
def getGridlineType(self) -> int
```

**Returns:** int

### getIgnoreError() {#getignoreerror}

Indicates if you need to hide the error while rendering. The error can be error in shape, image, chart rendering, etc.

```python
def getIgnoreError(self) -> bool
```

**Returns:** bool

### getOnePagePerSheet() {#getonepagepersheet}

If OnePagePerSheet is true , all content of one sheet will output to only one page in result. The paper size of pagesetup will be invalid, and the other settings of pagesetup will still take effect.

```python
def getOnePagePerSheet(self) -> bool
```

**Returns:** bool

### getOutputBlankPageWhenNothingToPrint() {#getoutputblankpagewhennothingtoprint}

Indicates whether to output a blank page when there is nothing to print.

```python
def getOutputBlankPageWhenNothingToPrint(self) -> bool
```

**Returns:** bool

### getPageCount() {#getpagecount}

Gets the number of pages to save.

```python
def getPageCount(self) -> int
```

**Returns:** int

### getPageIndex() {#getpageindex}

Gets the 0-based index of the first page to save.

```python
def getPageIndex(self) -> int
```

**Returns:** int

### getPageSavingCallback() {#getpagesavingcallback}

Control/Indicate progress of page saving process.

```python
def getPageSavingCallback(self) -> IPageSavingCallback
```

**Returns:** [IPageSavingCallback](../../../asposecells.api/ipagesavingcallback/)

### getPrintingPageType() {#getprintingpagetype}

Indicates which pages will not be printed. See PrintingPageType

```python
def getPrintingPageType(self) -> int
```

**Returns:** int

### getRenderingBehavior() {#getrenderingbehavior}

Gets the Excel-specific rendering behaviors to apply. See ExcelRenderingBehavior

```python
def getRenderingBehavior(self) -> int
```

**Returns:** int

### getSheetSet() {#getsheetset}

Gets the sheets to render. Default is all visible sheets in the workbook: com.aspose.cells.SheetSet.getVisible(). The following code only renders active sheet to pdf.

```python
def getSheetSet(self) -> SheetSet
```

**Returns:** [SheetSet](../../../asposecells.api/sheetset/)

### getTextCrossType() {#gettextcrosstype}

Gets displaying text type when the text width is larger than cell width. See TextCrossType

```python
def getTextCrossType(self) -> int
```

**Returns:** int

### isFontSubstitutionCharGranularity() {#isfontsubstitutionchargranularity}

Indicates whether to only substitute the font of character when the cell font is not compatibility for it.

```python
def isFontSubstitutionCharGranularity(self) -> bool
```

**Returns:** bool

### setAllColumnsInOnePagePerSheet(bool) {#setallcolumnsinonepagepersheet}

If AllColumnsInOnePagePerSheet is true , all column content of one sheet will output to only one page in result. The width of paper size of pagesetup will be ignored, and the other settings of pagesetup will still take effect.

```python
def setAllColumnsInOnePagePerSheet(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setCheckFontCompatibility(bool) {#setcheckfontcompatibility}

Indicates whether to check font compatibility for every character in text.

```python
def setCheckFontCompatibility(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setCheckWorkbookDefaultFont(bool) {#setcheckworkbookdefaultfont}

When characters in the Excel are Unicode and not be set with correct font in cell style, They may appear as block in pdf,image. Set this to true to try to use workbook's default font to show these characters first.

```python
def setCheckWorkbookDefaultFont(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setCustomRenderSettings(CustomRenderSettings) {#setcustomrendersettings}

Sets custom settings during rendering.

```python
def setCustomRenderSettings(self, value : CustomRenderSettings) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CustomRenderSettings |  |

**Returns:** None

### setDefaultEditLanguage(int) {#setdefaulteditlanguage}

Sets default edit language. See DefaultEditLanguage

```python
def setDefaultEditLanguage(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setDefaultFont(str) {#setdefaultfont}

When characters in the Excel are Unicode and not be set with correct font in cell style, They may appear as block in pdf,image. Set the DefaultFont such as MingLiu or MS Gothic to show these characters. If this property is not set, Aspose.Cells will use system default font to show these unicode characters.

```python
def setDefaultFont(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setDrawObjectEventHandler(DrawObjectEventHandler) {#setdrawobjecteventhandler}

Implements this interface to get DrawObject and Bound when rendering.

```python
def setDrawObjectEventHandler(self, value : DrawObjectEventHandler) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | DrawObjectEventHandler |  |

**Returns:** None

### setEmfRenderSetting(int) {#setemfrendersetting}

Setting for rendering Emf metafile. See EmfRenderSetting

```python
def setEmfRenderSetting(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setFontSubstitutionCharGranularity(bool) {#setfontsubstitutionchargranularity}

Indicates whether to only substitute the font of character when the cell font is not compatibility for it.

```python
def setFontSubstitutionCharGranularity(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setGridlineColor(Color) {#setgridlinecolor}

Sets gridline color.

```python
def setGridlineColor(self, value : Color) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Color |  |

**Returns:** None

### setGridlineType(int) {#setgridlinetype}

Sets gridline type. See GridlineType

```python
def setGridlineType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setIgnoreError(bool) {#setignoreerror}

Indicates if you need to hide the error while rendering. The error can be error in shape, image, chart rendering, etc.

```python
def setIgnoreError(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setOnePagePerSheet(bool) {#setonepagepersheet}

If OnePagePerSheet is true , all content of one sheet will output to only one page in result. The paper size of pagesetup will be invalid, and the other settings of pagesetup will still take effect.

```python
def setOnePagePerSheet(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setOutputBlankPageWhenNothingToPrint(bool) {#setoutputblankpagewhennothingtoprint}

Indicates whether to output a blank page when there is nothing to print.

```python
def setOutputBlankPageWhenNothingToPrint(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setPageCount(int) {#setpagecount}

Sets the number of pages to save.

```python
def setPageCount(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setPageIndex(int) {#setpageindex}

Sets the 0-based index of the first page to save.

```python
def setPageIndex(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setPageSavingCallback(IPageSavingCallback) {#setpagesavingcallback}

Control/Indicate progress of page saving process.

```python
def setPageSavingCallback(self, value : IPageSavingCallback) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IPageSavingCallback |  |

**Returns:** None

### setPrintingPageType(int) {#setprintingpagetype}

Indicates which pages will not be printed. See PrintingPageType

```python
def setPrintingPageType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setRenderingBehavior(int) {#setrenderingbehavior}

Sets the Excel-specific rendering behaviors to apply. See ExcelRenderingBehavior

```python
def setRenderingBehavior(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setSheetSet(SheetSet) {#setsheetset}

Sets the sheets to render. Default is all visible sheets in the workbook: com.aspose.cells.SheetSet.getVisible().

```python
def setSheetSet(self, value : SheetSet) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | SheetSet |  |

**Returns:** None

### setTextCrossType(int) {#settextcrosstype}

Sets displaying text type when the text width is larger than cell width. See TextCrossType

```python
def setTextCrossType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### See Also

* class [SaveOptions](../saveoptions/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

