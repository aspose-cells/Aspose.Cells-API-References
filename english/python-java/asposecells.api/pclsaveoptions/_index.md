---
title: "PclSaveOptions Class"
linktitle: "PclSaveOptions"
articleTitle: "PclSaveOptions"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.PclSaveOptions class. Represents the options for saving a Pcl file."
type: docs
weight: 4770
url: "/python-java/asposecells.api/pclsaveoptions/"
keywords: "PclSaveOptions, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## PclSaveOptions class

Represents the options for saving a Pcl file.

```python
class PclSaveOptions : PaginatedSaveOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [PclSaveOptions](#constructor)() | Initializes a new instance of the PclSaveOptions class. |

## Methods

| Name | Description |
| --- | --- |
| [addPrinterFont](#addprinterfont)(str, str) | Adds information about font that is already added to the printer by manufacturer. |
| [getAllColumnsInOnePagePerSheet](../../asposecells.api/paginatedsaveoptions/#getallcolumnsinonepagepersheet)() | If AllColumnsInOnePagePerSheet is true , all column content of one sheet will output to only one page in result. The width of paper size of pagesetup will be ignored, and the other settings of pagesetup will still take effect. |
| [getCachedFileFolder](../../asposecells.api/saveoptions/#getcachedfilefolder)() | The folder for temporary files that may be used as data cache. |
| [getCheckExcelRestriction](../../asposecells.api/saveoptions/#getcheckexcelrestriction)() | Whether check restriction of excel file when user modify cells related objects. For example, excel does not allow inputting string value longer than 32K. When you input a value longer than 32K, it will be truncated. |
| [getCheckFontCompatibility](../../asposecells.api/paginatedsaveoptions/#getcheckfontcompatibility)() | Indicates whether to check font compatibility for every character in text. |
| [getCheckWorkbookDefaultFont](../../asposecells.api/paginatedsaveoptions/#getcheckworkbookdefaultfont)() | When characters in the Excel are Unicode and not be set with correct font in cell style, They may appear as block in pdf,image. Set this to true to try to use workbook's default font to show these characters first. |
| [getClearData](../../asposecells.api/saveoptions/#getcleardata)() | Make the workbook empty after saving the file. |
| [getCreateDirectory](../../asposecells.api/saveoptions/#getcreatedirectory)() | If true and the directory does not exist, the directory will be automatically created before saving the file. |
| [getCustomRenderSettings](../../asposecells.api/paginatedsaveoptions/#getcustomrendersettings)() | Gets custom settings during rendering. |
| [getDefaultEditLanguage](../../asposecells.api/paginatedsaveoptions/#getdefaulteditlanguage)() | Gets default edit language. See DefaultEditLanguage |
| [getDefaultFont](../../asposecells.api/paginatedsaveoptions/#getdefaultfont)() | When characters in the Excel are Unicode and not be set with correct font in cell style, They may appear as block in pdf,image. Set the DefaultFont such as MingLiu or MS Gothic to show these characters. If this property is not set, Aspose.Cells will use system default font to show these unicode characters. |
| [getDrawObjectEventHandler](../../asposecells.api/paginatedsaveoptions/#getdrawobjecteventhandler)() | Implements this interface to get DrawObject and Bound when rendering. |
| [getEmbedFont](#getembedfont)() | Indicates whether to embed font into the output Pcl file. |
| [getEmfRenderSetting](../../asposecells.api/paginatedsaveoptions/#getemfrendersetting)() | Setting for rendering Emf metafile. See EmfRenderSetting |
| [getEncryptDocumentProperties](../../asposecells.api/saveoptions/#getencryptdocumentproperties)() | Indicates whether encrypt document properties when saving as .xls file. The default value is true. |
| [getGridlineColor](../../asposecells.api/paginatedsaveoptions/#getgridlinecolor)() | Gets gridline color. |
| [getGridlineType](../../asposecells.api/paginatedsaveoptions/#getgridlinetype)() | Gets gridline type. See GridlineType |
| [getIgnoreError](../../asposecells.api/paginatedsaveoptions/#getignoreerror)() | Indicates if you need to hide the error while rendering. The error can be error in shape, image, chart rendering, etc. |
| [getMergeAreas](../../asposecells.api/saveoptions/#getmergeareas)() | Indicates whether merge the areas of conditional formatting and validation before saving the file. |
| [getOnePagePerSheet](../../asposecells.api/paginatedsaveoptions/#getonepagepersheet)() | If OnePagePerSheet is true , all content of one sheet will output to only one page in result. The paper size of pagesetup will be invalid, and the other settings of pagesetup will still take effect. |
| [getOutputBlankPageWhenNothingToPrint](../../asposecells.api/paginatedsaveoptions/#getoutputblankpagewhennothingtoprint)() | Indicates whether to output a blank page when there is nothing to print. |
| [getPageCount](../../asposecells.api/paginatedsaveoptions/#getpagecount)() | Gets the number of pages to save. |
| [getPageIndex](../../asposecells.api/paginatedsaveoptions/#getpageindex)() | Gets the 0-based index of the first page to save. |
| [getPageSavingCallback](../../asposecells.api/paginatedsaveoptions/#getpagesavingcallback)() | Control/Indicate progress of page saving process. |
| [getPrintingPageType](../../asposecells.api/paginatedsaveoptions/#getprintingpagetype)() | Indicates which pages will not be printed. See PrintingPageType |
| [getRefreshChartCache](../../asposecells.api/saveoptions/#getrefreshchartcache)() | Indicates whether to cache the latest data of the chart. |
| [getRenderingBehavior](../../asposecells.api/paginatedsaveoptions/#getrenderingbehavior)() | Gets the Excel-specific rendering behaviors to apply. See ExcelRenderingBehavior |
| [getSaveFormat](../../asposecells.api/saveoptions/#getsaveformat)() | Gets the save file format. See SaveFormat |
| [getSheetSet](../../asposecells.api/paginatedsaveoptions/#getsheetset)() | Gets the sheets to render. Default is all visible sheets in the workbook: com.aspose.cells.SheetSet.getVisible(). The following code only renders active sheet to pdf. |
| [getSortExternalNames](../../asposecells.api/saveoptions/#getsortexternalnames)() | Indicates whether sorting external defined names before saving file. |
| [getSortNames](../../asposecells.api/saveoptions/#getsortnames)() | Indicates whether sorting defined names before saving file. |
| [getTextCrossType](../../asposecells.api/paginatedsaveoptions/#gettextcrosstype)() | Gets displaying text type when the text width is larger than cell width. See TextCrossType |
| [getUpdateSmartArt](../../asposecells.api/saveoptions/#getupdatesmartart)() | Indicates whether updating smart art setting. The default value is false. |
| [getValidateMergedAreas](../../asposecells.api/saveoptions/#getvalidatemergedareas)() | Indicates whether validate merged cells before saving the file. |
| [getWarningCallback](../../asposecells.api/saveoptions/#getwarningcallback)() | Gets warning callback. |
| [isFontSubstitutionCharGranularity](../../asposecells.api/paginatedsaveoptions/#isfontsubstitutionchargranularity)() | Indicates whether to only substitute the font of character when the cell font is not compatibility for it. |
| [setAllColumnsInOnePagePerSheet](../../asposecells.api/paginatedsaveoptions/#setallcolumnsinonepagepersheet)(bool) | If AllColumnsInOnePagePerSheet is true , all column content of one sheet will output to only one page in result. The width of paper size of pagesetup will be ignored, and the other settings of pagesetup will still take effect. |
| [setCachedFileFolder](../../asposecells.api/saveoptions/#setcachedfilefolder)(str) | The folder for temporary files that may be used as data cache. |
| [setCheckExcelRestriction](../../asposecells.api/saveoptions/#setcheckexcelrestriction)(bool) | Whether check restriction of excel file when user modify cells related objects. For example, excel does not allow inputting string value longer than 32K. When you input a value longer than 32K, it will be truncated. |
| [setCheckFontCompatibility](../../asposecells.api/paginatedsaveoptions/#setcheckfontcompatibility)(bool) | Indicates whether to check font compatibility for every character in text. |
| [setCheckWorkbookDefaultFont](../../asposecells.api/paginatedsaveoptions/#setcheckworkbookdefaultfont)(bool) | When characters in the Excel are Unicode and not be set with correct font in cell style, They may appear as block in pdf,image. Set this to true to try to use workbook's default font to show these characters first. |
| [setClearData](../../asposecells.api/saveoptions/#setcleardata)(bool) | Make the workbook empty after saving the file. |
| [setCreateDirectory](../../asposecells.api/saveoptions/#setcreatedirectory)(bool) | If true and the directory does not exist, the directory will be automatically created before saving the file. |
| [setCustomRenderSettings](../../asposecells.api/paginatedsaveoptions/#setcustomrendersettings)(CustomRenderSettings) | Sets custom settings during rendering. |
| [setDefaultEditLanguage](../../asposecells.api/paginatedsaveoptions/#setdefaulteditlanguage)(int) | Sets default edit language. See DefaultEditLanguage |
| [setDefaultFont](../../asposecells.api/paginatedsaveoptions/#setdefaultfont)(str) | When characters in the Excel are Unicode and not be set with correct font in cell style, They may appear as block in pdf,image. Set the DefaultFont such as MingLiu or MS Gothic to show these characters. If this property is not set, Aspose.Cells will use system default font to show these unicode characters. |
| [setDrawObjectEventHandler](../../asposecells.api/paginatedsaveoptions/#setdrawobjecteventhandler)(DrawObjectEventHandler) | Implements this interface to get DrawObject and Bound when rendering. |
| [setEmbedFont](#setembedfont)(bool) | Indicates whether to embed font into the output Pcl file. |
| [setEmfRenderSetting](../../asposecells.api/paginatedsaveoptions/#setemfrendersetting)(int) | Setting for rendering Emf metafile. See EmfRenderSetting |
| [setEncryptDocumentProperties](../../asposecells.api/saveoptions/#setencryptdocumentproperties)(bool) | Indicates whether encrypt document properties when saving as .xls file. The default value is true. |
| [setFontSubstitutionCharGranularity](../../asposecells.api/paginatedsaveoptions/#setfontsubstitutionchargranularity)(bool) | Indicates whether to only substitute the font of character when the cell font is not compatibility for it. |
| [setGridlineColor](../../asposecells.api/paginatedsaveoptions/#setgridlinecolor)(Color) | Sets gridline color. |
| [setGridlineType](../../asposecells.api/paginatedsaveoptions/#setgridlinetype)(int) | Sets gridline type. See GridlineType |
| [setIgnoreError](../../asposecells.api/paginatedsaveoptions/#setignoreerror)(bool) | Indicates if you need to hide the error while rendering. The error can be error in shape, image, chart rendering, etc. |
| [setMergeAreas](../../asposecells.api/saveoptions/#setmergeareas)(bool) | Indicates whether merge the areas of conditional formatting and validation before saving the file. |
| [setOnePagePerSheet](../../asposecells.api/paginatedsaveoptions/#setonepagepersheet)(bool) | If OnePagePerSheet is true , all content of one sheet will output to only one page in result. The paper size of pagesetup will be invalid, and the other settings of pagesetup will still take effect. |
| [setOutputBlankPageWhenNothingToPrint](../../asposecells.api/paginatedsaveoptions/#setoutputblankpagewhennothingtoprint)(bool) | Indicates whether to output a blank page when there is nothing to print. |
| [setPageCount](../../asposecells.api/paginatedsaveoptions/#setpagecount)(int) | Sets the number of pages to save. |
| [setPageIndex](../../asposecells.api/paginatedsaveoptions/#setpageindex)(int) | Sets the 0-based index of the first page to save. |
| [setPageSavingCallback](../../asposecells.api/paginatedsaveoptions/#setpagesavingcallback)(IPageSavingCallback) | Control/Indicate progress of page saving process. |
| [setPrintingPageType](../../asposecells.api/paginatedsaveoptions/#setprintingpagetype)(int) | Indicates which pages will not be printed. See PrintingPageType |
| [setRefreshChartCache](../../asposecells.api/saveoptions/#setrefreshchartcache)(bool) | Indicates whether to cache the latest data of the chart. |
| [setRenderingBehavior](../../asposecells.api/paginatedsaveoptions/#setrenderingbehavior)(int) | Sets the Excel-specific rendering behaviors to apply. See ExcelRenderingBehavior |
| [setSheetSet](../../asposecells.api/paginatedsaveoptions/#setsheetset)(SheetSet) | Sets the sheets to render. Default is all visible sheets in the workbook: com.aspose.cells.SheetSet.getVisible(). |
| [setSortExternalNames](../../asposecells.api/saveoptions/#setsortexternalnames)(bool) | Indicates whether sorting external defined names before saving file. |
| [setSortNames](../../asposecells.api/saveoptions/#setsortnames)(bool) | Indicates whether sorting defined names before saving file. |
| [setTextCrossType](../../asposecells.api/paginatedsaveoptions/#settextcrosstype)(int) | Sets displaying text type when the text width is larger than cell width. See TextCrossType |
| [setUpdateSmartArt](../../asposecells.api/saveoptions/#setupdatesmartart)(bool) | Indicates whether updating smart art setting. The default value is false. |
| [setValidateMergedAreas](../../asposecells.api/saveoptions/#setvalidatemergedareas)(bool) | Indicates whether validate merged cells before saving the file. |
| [setWarningCallback](../../asposecells.api/saveoptions/#setwarningcallback)(IWarningCallback) | Sets warning callback. |

### PclSaveOptions() {#constructor}

Initializes a new instance of the PclSaveOptions class.

### addPrinterFont(str, str) {#addprinterfont}

Adds information about font that is already added to the printer by manufacturer.

```python
def addPrinterFont(self, fontFullName : str, fontPclName : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| fontFullName | str | Full name of the font (e.g. "Times New Roman Bold Italic") used in the source file. |
| fontPclName | str | Name of the font that will be used in the output Pcl document. |

**Returns:** None

### getEmbedFont() {#getembedfont}

Indicates whether to embed font into the output Pcl file.

```python
def getEmbedFont(self) -> bool
```

**Returns:** bool

### setEmbedFont(bool) {#setembedfont}

Indicates whether to embed font into the output Pcl file.

```python
def setEmbedFont(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### See Also

* class [PaginatedSaveOptions](../paginatedsaveoptions/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

