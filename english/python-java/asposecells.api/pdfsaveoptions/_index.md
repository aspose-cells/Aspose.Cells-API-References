---
title: "PdfSaveOptions Class"
linktitle: "PdfSaveOptions"
articleTitle: "PdfSaveOptions"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.PdfSaveOptions class. Represents the options for saving pdf file."
type: docs
weight: 4850
url: "/python-java/asposecells.api/pdfsaveoptions/"
keywords: "PdfSaveOptions, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## PdfSaveOptions class

Represents the options for saving pdf file.

```python
class PdfSaveOptions : PaginatedSaveOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [PdfSaveOptions](#constructor)() | Initializes a new instance of the PdfSaveOptions class. |

## Methods

| Name | Description |
| --- | --- |
| [getAllColumnsInOnePagePerSheet](../../asposecells.api/paginatedsaveoptions/#getallcolumnsinonepagepersheet)() | If AllColumnsInOnePagePerSheet is true , all column content of one sheet will output to only one page in result. The width of paper size of pagesetup will be ignored, and the other settings of pagesetup will still take effect. |
| [getBookmark](#getbookmark)() | Gets the PdfBookmarkEntry object. |
| [getCachedFileFolder](../../asposecells.api/saveoptions/#getcachedfilefolder)() | The folder for temporary files that may be used as data cache. |
| [getCalculateFormula](#getcalculateformula)() | Indicates whether to calculate formulas before saving pdf file. |
| [getCheckExcelRestriction](../../asposecells.api/saveoptions/#getcheckexcelrestriction)() | Whether check restriction of excel file when user modify cells related objects. For example, excel does not allow inputting string value longer than 32K. When you input a value longer than 32K, it will be truncated. |
| [getCheckFontCompatibility](../../asposecells.api/paginatedsaveoptions/#getcheckfontcompatibility)() | Indicates whether to check font compatibility for every character in text. |
| [getCheckWorkbookDefaultFont](../../asposecells.api/paginatedsaveoptions/#getcheckworkbookdefaultfont)() | When characters in the Excel are Unicode and not be set with correct font in cell style, They may appear as block in pdf,image. Set this to true to try to use workbook's default font to show these characters first. |
| [getClearData](../../asposecells.api/saveoptions/#getcleardata)() | Make the workbook empty after saving the file. |
| [getCompliance](#getcompliance)() | Gets the PDF standards compliance level for output documents. See PdfCompliance |
| [getCreateDirectory](../../asposecells.api/saveoptions/#getcreatedirectory)() | If true and the directory does not exist, the directory will be automatically created before saving the file. |
| [getCreatedTime](#getcreatedtime)() | Gets the time of generating the pdf document. |
| [getCustomPropertiesExport](#getcustompropertiesexport)() | Gets a value determining the way CustomDocumentPropertyCollection are exported to PDF file. Default value is None. See PdfCustomPropertiesExport |
| [getCustomRenderSettings](../../asposecells.api/paginatedsaveoptions/#getcustomrendersettings)() | Gets custom settings during rendering. |
| [getDefaultEditLanguage](../../asposecells.api/paginatedsaveoptions/#getdefaulteditlanguage)() | Gets default edit language. See DefaultEditLanguage |
| [getDefaultFont](../../asposecells.api/paginatedsaveoptions/#getdefaultfont)() | When characters in the Excel are Unicode and not be set with correct font in cell style, They may appear as block in pdf,image. Set the DefaultFont such as MingLiu or MS Gothic to show these characters. If this property is not set, Aspose.Cells will use system default font to show these unicode characters. |
| [getDisplayDocTitle](#getdisplaydoctitle)() | Indicates whether the window's title bar should display the document title. |
| [getDrawObjectEventHandler](../../asposecells.api/paginatedsaveoptions/#getdrawobjecteventhandler)() | Implements this interface to get DrawObject and Bound when rendering. |
| [getEmbedAttachments](#getembedattachments)() | Indicates whether to embed attachment for Ole objects in Excel. |
| [getEmbedStandardWindowsFonts](#getembedstandardwindowsfonts)() | True to embed true type fonts. Affects only ASCII characters 32-127. Fonts for character codes greater than 127 are always embedded. Fonts are always embedded for PDF/A-1a, PDF/A-1b standard. Default is true. |
| [getEmfRenderSetting](../../asposecells.api/paginatedsaveoptions/#getemfrendersetting)() | Setting for rendering Emf metafile. See EmfRenderSetting |
| [getEncryptDocumentProperties](../../asposecells.api/saveoptions/#getencryptdocumentproperties)() | Indicates whether encrypt document properties when saving as .xls file. The default value is true. |
| [getExportDocumentStructure](#getexportdocumentstructure)() | Indicates whether to export document structure. |
| [getFontEncoding](#getfontencoding)() | Gets embedded font encoding in pdf. See PdfFontEncoding |
| [getGridlineColor](../../asposecells.api/paginatedsaveoptions/#getgridlinecolor)() | Gets gridline color. |
| [getGridlineType](../../asposecells.api/paginatedsaveoptions/#getgridlinetype)() | Gets gridline type. See GridlineType |
| [getIgnoreError](../../asposecells.api/paginatedsaveoptions/#getignoreerror)() | Indicates if you need to hide the error while rendering. The error can be error in shape, image, chart rendering, etc. |
| [getImageType](#getimagetype)() | :deprecated: Chart and Shape are always rendered as vector elements(e.g. point, line) for rendering quality. |
| [getMergeAreas](../../asposecells.api/saveoptions/#getmergeareas)() | Indicates whether merge the areas of conditional formatting and validation before saving the file. |
| [getOnePagePerSheet](../../asposecells.api/paginatedsaveoptions/#getonepagepersheet)() | If OnePagePerSheet is true , all content of one sheet will output to only one page in result. The paper size of pagesetup will be invalid, and the other settings of pagesetup will still take effect. |
| [getOptimizationType](#getoptimizationtype)() | Gets pdf optimization type. See PdfOptimizationType |
| [getOutputBlankPageWhenNothingToPrint](../../asposecells.api/paginatedsaveoptions/#getoutputblankpagewhennothingtoprint)() | Indicates whether to output a blank page when there is nothing to print. |
| [getPageCount](../../asposecells.api/paginatedsaveoptions/#getpagecount)() | Gets the number of pages to save. |
| [getPageIndex](../../asposecells.api/paginatedsaveoptions/#getpageindex)() | Gets the 0-based index of the first page to save. |
| [getPageSavingCallback](../../asposecells.api/paginatedsaveoptions/#getpagesavingcallback)() | Control/Indicate progress of page saving process. |
| [getPdfCompression](#getpdfcompression)() | Indicate the compression algorithm See PdfCompressionCore |
| [getPrintingPageType](../../asposecells.api/paginatedsaveoptions/#getprintingpagetype)() | Indicates which pages will not be printed. See PrintingPageType |
| [getProducer](#getproducer)() | Gets producer of generated pdf document. |
| [getRefreshChartCache](../../asposecells.api/saveoptions/#getrefreshchartcache)() | Indicates whether to cache the latest data of the chart. |
| [getRenderingBehavior](../../asposecells.api/paginatedsaveoptions/#getrenderingbehavior)() | Gets the Excel-specific rendering behaviors to apply. See ExcelRenderingBehavior |
| [getSaveFormat](../../asposecells.api/saveoptions/#getsaveformat)() | Gets the save file format. See SaveFormat |
| [getSecurityOptions](#getsecurityoptions)() | Set these options, when security is needed in xls2pdf result. The following code sets height resolution print permisson for the output pdf. |
| [getSheetSet](../../asposecells.api/paginatedsaveoptions/#getsheetset)() | Gets the sheets to render. Default is all visible sheets in the workbook: com.aspose.cells.SheetSet.getVisible(). The following code only renders active sheet to pdf. |
| [getSortExternalNames](../../asposecells.api/saveoptions/#getsortexternalnames)() | Indicates whether sorting external defined names before saving file. |
| [getSortNames](../../asposecells.api/saveoptions/#getsortnames)() | Indicates whether sorting defined names before saving file. |
| [getTextCrossType](../../asposecells.api/paginatedsaveoptions/#gettextcrosstype)() | Gets displaying text type when the text width is larger than cell width. See TextCrossType |
| [getUpdateSmartArt](../../asposecells.api/saveoptions/#getupdatesmartart)() | Indicates whether updating smart art setting. The default value is false. |
| [getValidateMergedAreas](../../asposecells.api/saveoptions/#getvalidatemergedareas)() | Indicates whether validate merged cells before saving the file. |
| [getWarningCallback](../../asposecells.api/saveoptions/#getwarningcallback)() | Gets warning callback. |
| [getWatermark](#getwatermark)() | Gets watermark to output. The following code sets watermark in the output pdf. |
| [getZoomBehavior](#getzoombehavior)() | Gets the initial view mode when the generated PDF document is opened. The default value is PdfZoomBehavior.NONE. See PdfZoomBehavior |
| [getZoomFactor](#getzoomfactor)() | Gets the zoom percentage used when PdfSaveOptions.getZoomBehavior() is PdfZoomBehavior.ZOOM_FACTOR. |
| [isFontSubstitutionCharGranularity](../../asposecells.api/paginatedsaveoptions/#isfontsubstitutionchargranularity)() | Indicates whether to only substitute the font of character when the cell font is not compatibility for it. |
| [setAllColumnsInOnePagePerSheet](../../asposecells.api/paginatedsaveoptions/#setallcolumnsinonepagepersheet)(bool) | If AllColumnsInOnePagePerSheet is true , all column content of one sheet will output to only one page in result. The width of paper size of pagesetup will be ignored, and the other settings of pagesetup will still take effect. |
| [setBookmark](#setbookmark)(PdfBookmarkEntry) | Sets the PdfBookmarkEntry object. |
| [setCachedFileFolder](../../asposecells.api/saveoptions/#setcachedfilefolder)(str) | The folder for temporary files that may be used as data cache. |
| [setCalculateFormula](#setcalculateformula)(bool) | Indicates whether to calculate formulas before saving pdf file. |
| [setCheckExcelRestriction](../../asposecells.api/saveoptions/#setcheckexcelrestriction)(bool) | Whether check restriction of excel file when user modify cells related objects. For example, excel does not allow inputting string value longer than 32K. When you input a value longer than 32K, it will be truncated. |
| [setCheckFontCompatibility](../../asposecells.api/paginatedsaveoptions/#setcheckfontcompatibility)(bool) | Indicates whether to check font compatibility for every character in text. |
| [setCheckWorkbookDefaultFont](../../asposecells.api/paginatedsaveoptions/#setcheckworkbookdefaultfont)(bool) | When characters in the Excel are Unicode and not be set with correct font in cell style, They may appear as block in pdf,image. Set this to true to try to use workbook's default font to show these characters first. |
| [setClearData](../../asposecells.api/saveoptions/#setcleardata)(bool) | Make the workbook empty after saving the file. |
| [setCompliance](#setcompliance)(int) | Sets the PDF standards compliance level for output documents. See PdfCompliance |
| [setCreateDirectory](../../asposecells.api/saveoptions/#setcreatedirectory)(bool) | If true and the directory does not exist, the directory will be automatically created before saving the file. |
| [setCreatedTime](#setcreatedtime)(DateTime) | Sets the time of generating the pdf document. |
| [setCustomPropertiesExport](#setcustompropertiesexport)(int) | Sets a value determining the way CustomDocumentPropertyCollection are exported to PDF file. Default value is None. See PdfCustomPropertiesExport |
| [setCustomRenderSettings](../../asposecells.api/paginatedsaveoptions/#setcustomrendersettings)(CustomRenderSettings) | Sets custom settings during rendering. |
| [setDefaultEditLanguage](../../asposecells.api/paginatedsaveoptions/#setdefaulteditlanguage)(int) | Sets default edit language. See DefaultEditLanguage |
| [setDefaultFont](../../asposecells.api/paginatedsaveoptions/#setdefaultfont)(str) | When characters in the Excel are Unicode and not be set with correct font in cell style, They may appear as block in pdf,image. Set the DefaultFont such as MingLiu or MS Gothic to show these characters. If this property is not set, Aspose.Cells will use system default font to show these unicode characters. |
| [setDisplayDocTitle](#setdisplaydoctitle)(bool) | Indicates whether the window's title bar should display the document title. |
| [setDrawObjectEventHandler](../../asposecells.api/paginatedsaveoptions/#setdrawobjecteventhandler)(DrawObjectEventHandler) | Implements this interface to get DrawObject and Bound when rendering. |
| [setEmbedAttachments](#setembedattachments)(bool) | Indicates whether to embed attachment for Ole objects in Excel. |
| [setEmbedStandardWindowsFonts](#setembedstandardwindowsfonts)(bool) | True to embed true type fonts. Affects only ASCII characters 32-127. Fonts for character codes greater than 127 are always embedded. Fonts are always embedded for PDF/A-1a, PDF/A-1b standard. Default is true. |
| [setEmfRenderSetting](../../asposecells.api/paginatedsaveoptions/#setemfrendersetting)(int) | Setting for rendering Emf metafile. See EmfRenderSetting |
| [setEncryptDocumentProperties](../../asposecells.api/saveoptions/#setencryptdocumentproperties)(bool) | Indicates whether encrypt document properties when saving as .xls file. The default value is true. |
| [setExportDocumentStructure](#setexportdocumentstructure)(bool) | Indicates whether to export document structure. |
| [setFontEncoding](#setfontencoding)(int) | Sets embedded font encoding in pdf. See PdfFontEncoding |
| [setFontSubstitutionCharGranularity](../../asposecells.api/paginatedsaveoptions/#setfontsubstitutionchargranularity)(bool) | Indicates whether to only substitute the font of character when the cell font is not compatibility for it. |
| [setGridlineColor](../../asposecells.api/paginatedsaveoptions/#setgridlinecolor)(Color) | Sets gridline color. |
| [setGridlineType](../../asposecells.api/paginatedsaveoptions/#setgridlinetype)(int) | Sets gridline type. See GridlineType |
| [setIgnoreError](../../asposecells.api/paginatedsaveoptions/#setignoreerror)(bool) | Indicates if you need to hide the error while rendering. The error can be error in shape, image, chart rendering, etc. |
| [setImageResample](#setimageresample)(int, int) | Sets desired PPI(pixels per inch) of resample images and jpeg quality. All images will be converted to JPEG with the specified quality setting, and images that are greater than the specified PPI (pixels per inch) will be resampled. The following code sets desired PPI as 96 and jpeg quality as 80 for images in the output pdf. |
| [setImageType](#setimagetype)(ImageFormat) | :deprecated: Chart and Shape are always rendered as vector elements(e.g. point, line) for rendering quality. |
| [setMergeAreas](../../asposecells.api/saveoptions/#setmergeareas)(bool) | Indicates whether merge the areas of conditional formatting and validation before saving the file. |
| [setOnePagePerSheet](../../asposecells.api/paginatedsaveoptions/#setonepagepersheet)(bool) | If OnePagePerSheet is true , all content of one sheet will output to only one page in result. The paper size of pagesetup will be invalid, and the other settings of pagesetup will still take effect. |
| [setOptimizationType](#setoptimizationtype)(int) | Sets pdf optimization type. See PdfOptimizationType |
| [setOutputBlankPageWhenNothingToPrint](../../asposecells.api/paginatedsaveoptions/#setoutputblankpagewhennothingtoprint)(bool) | Indicates whether to output a blank page when there is nothing to print. |
| [setPageCount](../../asposecells.api/paginatedsaveoptions/#setpagecount)(int) | Sets the number of pages to save. |
| [setPageIndex](../../asposecells.api/paginatedsaveoptions/#setpageindex)(int) | Sets the 0-based index of the first page to save. |
| [setPageSavingCallback](../../asposecells.api/paginatedsaveoptions/#setpagesavingcallback)(IPageSavingCallback) | Control/Indicate progress of page saving process. |
| [setPdfCompression](#setpdfcompression)(int) | Indicate the compression algorithm See PdfCompressionCore |
| [setPrintingPageType](../../asposecells.api/paginatedsaveoptions/#setprintingpagetype)(int) | Indicates which pages will not be printed. See PrintingPageType |
| [setProducer](#setproducer)(str) | Sets producer of generated pdf document. |
| [setRefreshChartCache](../../asposecells.api/saveoptions/#setrefreshchartcache)(bool) | Indicates whether to cache the latest data of the chart. |
| [setRenderingBehavior](../../asposecells.api/paginatedsaveoptions/#setrenderingbehavior)(int) | Sets the Excel-specific rendering behaviors to apply. See ExcelRenderingBehavior |
| [setSecurityOptions](#setsecurityoptions)(PdfSecurityOptions) | Set these options, when security is needed in xls2pdf result. |
| [setSheetSet](../../asposecells.api/paginatedsaveoptions/#setsheetset)(SheetSet) | Sets the sheets to render. Default is all visible sheets in the workbook: com.aspose.cells.SheetSet.getVisible(). |
| [setSortExternalNames](../../asposecells.api/saveoptions/#setsortexternalnames)(bool) | Indicates whether sorting external defined names before saving file. |
| [setSortNames](../../asposecells.api/saveoptions/#setsortnames)(bool) | Indicates whether sorting defined names before saving file. |
| [setTextCrossType](../../asposecells.api/paginatedsaveoptions/#settextcrosstype)(int) | Sets displaying text type when the text width is larger than cell width. See TextCrossType |
| [setUpdateSmartArt](../../asposecells.api/saveoptions/#setupdatesmartart)(bool) | Indicates whether updating smart art setting. The default value is false. |
| [setValidateMergedAreas](../../asposecells.api/saveoptions/#setvalidatemergedareas)(bool) | Indicates whether validate merged cells before saving the file. |
| [setWarningCallback](../../asposecells.api/saveoptions/#setwarningcallback)(IWarningCallback) | Sets warning callback. |
| [setWatermark](#setwatermark)(RenderingWatermark) | Sets watermark to output. |
| [setZoomBehavior](#setzoombehavior)(int) | Sets the initial view mode when the generated PDF document is opened. The default value is PdfZoomBehavior.NONE. See PdfZoomBehavior |
| [setZoomFactor](#setzoomfactor)(int) | Sets the zoom percentage used when PdfSaveOptions.getZoomBehavior() is PdfZoomBehavior.ZOOM_FACTOR. |

### PdfSaveOptions() {#constructor}

Initializes a new instance of the PdfSaveOptions class.

### getBookmark() {#getbookmark}

Gets the PdfBookmarkEntry object.

```python
def getBookmark(self) -> PdfBookmarkEntry
```

**Returns:** [PdfBookmarkEntry](../../../asposecells.api/pdfbookmarkentry/)

### getCalculateFormula() {#getcalculateformula}

Indicates whether to calculate formulas before saving pdf file.

```python
def getCalculateFormula(self) -> bool
```

**Returns:** bool

### getCompliance() {#getcompliance}

Gets the PDF standards compliance level for output documents. See PdfCompliance

```python
def getCompliance(self) -> int
```

**Returns:** int

### getCreatedTime() {#getcreatedtime}

Gets the time of generating the pdf document.

```python
def getCreatedTime(self) -> DateTime
```

**Returns:** [DateTime](../../../asposecells.api/datetime/)

### getCustomPropertiesExport() {#getcustompropertiesexport}

Gets a value determining the way CustomDocumentPropertyCollection are exported to PDF file. Default value is None. See PdfCustomPropertiesExport

```python
def getCustomPropertiesExport(self) -> int
```

**Returns:** int

### getDisplayDocTitle() {#getdisplaydoctitle}

Indicates whether the window's title bar should display the document title.

```python
def getDisplayDocTitle(self) -> bool
```

**Returns:** bool

### getEmbedAttachments() {#getembedattachments}

Indicates whether to embed attachment for Ole objects in Excel.

```python
def getEmbedAttachments(self) -> bool
```

**Returns:** bool

### getEmbedStandardWindowsFonts() {#getembedstandardwindowsfonts}

True to embed true type fonts. Affects only ASCII characters 32-127. Fonts for character codes greater than 127 are always embedded. Fonts are always embedded for PDF/A-1a, PDF/A-1b standard. Default is true.

```python
def getEmbedStandardWindowsFonts(self) -> bool
```

**Returns:** bool

### getExportDocumentStructure() {#getexportdocumentstructure}

Indicates whether to export document structure.

```python
def getExportDocumentStructure(self) -> bool
```

**Returns:** bool

### getFontEncoding() {#getfontencoding}

Gets embedded font encoding in pdf. See PdfFontEncoding

```python
def getFontEncoding(self) -> int
```

**Returns:** int

### getImageType() {#getimagetype}

:deprecated: Chart and Shape are always rendered as vector elements(e.g. point, line) for rendering quality.

```python
def getImageType(self) -> ImageFormat
```

**Returns:** [ImageFormat](../../../asposecells.api/imageformat/)

### getOptimizationType() {#getoptimizationtype}

Gets pdf optimization type. See PdfOptimizationType

```python
def getOptimizationType(self) -> int
```

**Returns:** int

### getPdfCompression() {#getpdfcompression}

Indicate the compression algorithm See PdfCompressionCore

```python
def getPdfCompression(self) -> int
```

**Returns:** int

### getProducer() {#getproducer}

Gets producer of generated pdf document.

```python
def getProducer(self) -> str
```

**Returns:** str

### getSecurityOptions() {#getsecurityoptions}

Set these options, when security is needed in xls2pdf result. The following code sets height resolution print permisson for the output pdf.

```python
def getSecurityOptions(self) -> PdfSecurityOptions
```

**Returns:** [PdfSecurityOptions](../../../asposecells.api/pdfsecurityoptions/)

### getWatermark() {#getwatermark}

Gets watermark to output. The following code sets watermark in the output pdf.

```python
def getWatermark(self) -> RenderingWatermark
```

**Returns:** [RenderingWatermark](../../../asposecells.api/renderingwatermark/)

### getZoomBehavior() {#getzoombehavior}

Gets the initial view mode when the generated PDF document is opened. The default value is PdfZoomBehavior.NONE. See PdfZoomBehavior

```python
def getZoomBehavior(self) -> int
```

**Returns:** int

### getZoomFactor() {#getzoomfactor}

Gets the zoom percentage used when PdfSaveOptions.getZoomBehavior() is PdfZoomBehavior.ZOOM_FACTOR.

```python
def getZoomFactor(self) -> int
```

**Returns:** int

### setBookmark(PdfBookmarkEntry) {#setbookmark}

Sets the PdfBookmarkEntry object.

```python
def setBookmark(self, value : PdfBookmarkEntry) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | PdfBookmarkEntry |  |

**Returns:** None

### setCalculateFormula(bool) {#setcalculateformula}

Indicates whether to calculate formulas before saving pdf file.

```python
def setCalculateFormula(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setCompliance(int) {#setcompliance}

Sets the PDF standards compliance level for output documents. See PdfCompliance

```python
def setCompliance(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setCreatedTime(DateTime) {#setcreatedtime}

Sets the time of generating the pdf document.

```python
def setCreatedTime(self, value : DateTime) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | DateTime |  |

**Returns:** None

### setCustomPropertiesExport(int) {#setcustompropertiesexport}

Sets a value determining the way CustomDocumentPropertyCollection are exported to PDF file. Default value is None. See PdfCustomPropertiesExport

```python
def setCustomPropertiesExport(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setDisplayDocTitle(bool) {#setdisplaydoctitle}

Indicates whether the window's title bar should display the document title.

```python
def setDisplayDocTitle(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setEmbedAttachments(bool) {#setembedattachments}

Indicates whether to embed attachment for Ole objects in Excel.

```python
def setEmbedAttachments(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setEmbedStandardWindowsFonts(bool) {#setembedstandardwindowsfonts}

True to embed true type fonts. Affects only ASCII characters 32-127. Fonts for character codes greater than 127 are always embedded. Fonts are always embedded for PDF/A-1a, PDF/A-1b standard. Default is true.

```python
def setEmbedStandardWindowsFonts(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setExportDocumentStructure(bool) {#setexportdocumentstructure}

Indicates whether to export document structure.

```python
def setExportDocumentStructure(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setFontEncoding(int) {#setfontencoding}

Sets embedded font encoding in pdf. See PdfFontEncoding

```python
def setFontEncoding(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setImageResample(int, int) {#setimageresample}

Sets desired PPI(pixels per inch) of resample images and jpeg quality. All images will be converted to JPEG with the specified quality setting, and images that are greater than the specified PPI (pixels per inch) will be resampled. The following code sets desired PPI as 96 and jpeg quality as 80 for images in the output pdf.

```python
def setImageResample(self, desiredPPI : int, jpegQuality : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| desiredPPI | int | Desired pixels per inch. 220 high quality. 150 screen quality. 96 email quality. |
| jpegQuality | int | 0 - 100% JPEG quality. |

**Returns:** None

### setImageType(ImageFormat) {#setimagetype}

:deprecated: Chart and Shape are always rendered as vector elements(e.g. point, line) for rendering quality.

```python
def setImageType(self, value : ImageFormat) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | ImageFormat |  |

**Returns:** None

### setOptimizationType(int) {#setoptimizationtype}

Sets pdf optimization type. See PdfOptimizationType

```python
def setOptimizationType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setPdfCompression(int) {#setpdfcompression}

Indicate the compression algorithm See PdfCompressionCore

```python
def setPdfCompression(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setProducer(str) {#setproducer}

Sets producer of generated pdf document.

```python
def setProducer(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setSecurityOptions(PdfSecurityOptions) {#setsecurityoptions}

Set these options, when security is needed in xls2pdf result.

```python
def setSecurityOptions(self, value : PdfSecurityOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | PdfSecurityOptions |  |

**Returns:** None

### setWatermark(RenderingWatermark) {#setwatermark}

Sets watermark to output.

```python
def setWatermark(self, value : RenderingWatermark) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | RenderingWatermark |  |

**Returns:** None

### setZoomBehavior(int) {#setzoombehavior}

Sets the initial view mode when the generated PDF document is opened. The default value is PdfZoomBehavior.NONE. See PdfZoomBehavior

```python
def setZoomBehavior(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setZoomFactor(int) {#setzoomfactor}

Sets the zoom percentage used when PdfSaveOptions.getZoomBehavior() is PdfZoomBehavior.ZOOM_FACTOR.

```python
def setZoomFactor(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### See Also

* class [PaginatedSaveOptions](../paginatedsaveoptions/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

