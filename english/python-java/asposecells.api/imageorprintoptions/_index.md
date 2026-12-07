---
title: "ImageOrPrintOptions Class"
linktitle: "ImageOrPrintOptions"
articleTitle: "ImageOrPrintOptions"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.ImageOrPrintOptions class. Allows to specify options when rendering worksheet to images, printing worksheet or rendering chart to image."
type: docs
weight: 3390
url: "/python-java/asposecells.api/imageorprintoptions/"
keywords: "ImageOrPrintOptions, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## ImageOrPrintOptions class

Allows to specify options when rendering worksheet to images, printing worksheet or rendering chart to image.

```python
class ImageOrPrintOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [ImageOrPrintOptions](#constructor)() | Initializes a new instance of the ImageOrPrintOptions class. |

## Methods

| Name | Description |
| --- | --- |
| [getAllColumnsInOnePagePerSheet](#getallcolumnsinonepagepersheet)() | If AllColumnsInOnePagePerSheet is true , all column content of one sheet will output to only one page in result. The width of paper size of pagesetup will be invalid, and the other settings of pagesetup will still take effect. |
| [getChartImageType](#getchartimagetype)() | :deprecated: Chart and Shape are always rendered as vector elements(e.g. point, line) for rendering quality. |
| [getCheckWorkbookDefaultFont](#getcheckworkbookdefaultfont)() | When characters in the Excel are Unicode and not be set with correct font in cell style, They may appear as block in pdf,image. Set this to true to try to use workbook's default font to show these characters first. |
| [getCustomRenderSettings](#getcustomrendersettings)() | Gets custom settings during rendering. |
| [getDefaultEditLanguage](#getdefaulteditlanguage)() | Gets default edit language. See DefaultEditLanguage |
| [getDefaultFont](#getdefaultfont)() | When characters in the Excel are Unicode and not be set with correct font in cell style, They may appear as block in pdf,image. Set the DefaultFont such as MingLiu or MS Gothic to show these characters. If this property is not set, Aspose.Cells will use system default font to show these unicode characters. |
| [getDrawObjectEventHandler](#getdrawobjecteventhandler)() | Implements this interface to get DrawObject and Bound when rendering. |
| [getEmbededImageNameInSvg](#getembededimagenameinsvg)() | :deprecated: Images are now always embedded in Svg with base64 format, please remove this property. |
| [getEmfRenderSetting](#getemfrendersetting)() | Setting for rendering Emf metafiles in source file. See EmfRenderSetting |
| [getGridlineColor](#getgridlinecolor)() | Gets gridline colr. |
| [getGridlineType](#getgridlinetype)() | Gets gridline type. See GridlineType |
| [getHorizontalResolution](#gethorizontalresolution)() | Gets the horizontal resolution for generated images, in dots per inch. |
| [getImageType](#getimagetype)() | Gets the format of the generated images. default value: PNG. See ImageType |
| [getOnePagePerSheet](#getonepagepersheet)() | If OnePagePerSheet is true , all content of one sheet will output to only one page in result. The paper size of pagesetup will be invalid, and the other settings of pagesetup will still take effect. |
| [getOnlyArea](#getonlyarea)() | If this property is true , one Area will be output, and no scale will take effect. |
| [getOutputBlankPageWhenNothingToPrint](#getoutputblankpagewhennothingtoprint)() | Indicates whether to output a blank page when there is nothing to print. |
| [getPageCount](#getpagecount)() | Gets the number of pages to save. |
| [getPageIndex](#getpageindex)() | Gets the 0-based index of the first page to save. |
| [getPageSavingCallback](#getpagesavingcallback)() | Control/Indicate progress of page saving process. |
| [getPrintWithStatusDialog](#getprintwithstatusdialog)() | If PrintWithStatusDialog = true , there will be a dialog that shows current print status. else no such dialog will show. |
| [getPrintingPage](#getprintingpage)() | Indicates which pages will not be printed. See PrintingPageType |
| [getQuality](#getquality)() | Gets a value determining the quality of the generated images to apply only when saving pages to the Jpeg format. The default value is 100 |
| [getSVGFitToViewPort](#getsvgfittoviewport)() | :deprecated: Use SvgImageOptions.FitToViewPort property instead. |
| [getSaveFormat](#getsaveformat)() | :deprecated: For Tiff/Svg, use ImageType; For Xps, use Workbook.Save(string, SaveOptions) with XpsSaveOptions |
| [getSheetSet](#getsheetset)() | Gets the sheets to render. Default is all visible sheets in the workbook: com.aspose.cells.SheetSet.getVisible(). |
| [getSvgCssPrefix](#getsvgcssprefix)() | :deprecated: Use SvgImageOptions.CssPrefix property instead. |
| [getTextCrossType](#gettextcrosstype)() | Gets displaying text type when the text width is larger than cell width. See TextCrossType |
| [getTiffColorDepth](#gettiffcolordepth)() | Gets bit depth to apply only when saving pages to the Tiff format. See ColorDepth |
| [getTiffCompression](#gettiffcompression)() | Gets the type of compression to apply only when saving pages to the Tiff format. See TiffCompression |
| [getTiffPhotometricInterpretation](#gettiffphotometricinterpretation)() | Gets the type of PhotometricInterpretation to apply only when saving pages to the Tiff format. |
| [getTransparent](#gettransparent)() | Indicates if the background of generated image should be transparent. |
| [getVerticalResolution](#getverticalresolution)() | Gets the vertical resolution for generated images, in dots per inch. |
| [getWarningCallback](#getwarningcallback)() | Gets warning callback. |
| [isCellAutoFit](#iscellautofit)() | :deprecated: This property is not used, please remove this property. |
| [isFontSubstitutionCharGranularity](#isfontsubstitutionchargranularity)() | Indicates whether to only substitute the font of character when the cell font is not compatibility for it. |
| [isOptimized](#isoptimized)() | Indicates whether to optimize the output elements. |
| [setAllColumnsInOnePagePerSheet](#setallcolumnsinonepagepersheet)(bool) | If AllColumnsInOnePagePerSheet is true , all column content of one sheet will output to only one page in result. The width of paper size of pagesetup will be invalid, and the other settings of pagesetup will still take effect. |
| [setCellAutoFit](#setcellautofit)(bool) | :deprecated: This property is not used, please remove this property. |
| [setChartImageType](#setchartimagetype)(ImageFormat) | :deprecated: Chart and Shape are always rendered as vector elements(e.g. point, line) for rendering quality. |
| [setCheckWorkbookDefaultFont](#setcheckworkbookdefaultfont)(bool) | When characters in the Excel are Unicode and not be set with correct font in cell style, They may appear as block in pdf,image. Set this to true to try to use workbook's default font to show these characters first. |
| [setCustomRenderSettings](#setcustomrendersettings)(CustomRenderSettings) | Sets custom settings during rendering. |
| [setDefaultEditLanguage](#setdefaulteditlanguage)(int) | Sets default edit language. See DefaultEditLanguage |
| [setDefaultFont](#setdefaultfont)(str) | When characters in the Excel are Unicode and not be set with correct font in cell style, They may appear as block in pdf,image. Set the DefaultFont such as MingLiu or MS Gothic to show these characters. If this property is not set, Aspose.Cells will use system default font to show these unicode characters. |
| [setDesiredSize](#setdesiredsize)(int, int) | :deprecated: Use SetDesiredSize(int, int, bool) by setting param keepAspectRatio to false instead. |
| [setDesiredSize](#setdesiredsize_1)(int, int, bool) | Sets desired width and height of image. |
| [setDrawObjectEventHandler](#setdrawobjecteventhandler)(DrawObjectEventHandler) | Implements this interface to get DrawObject and Bound when rendering. |
| [setEmbededImageNameInSvg](#setembededimagenameinsvg)(str) | :deprecated: Images are now always embedded in Svg with base64 format, please remove this property. |
| [setEmfRenderSetting](#setemfrendersetting)(int) | Setting for rendering Emf metafiles in source file. See EmfRenderSetting |
| [setFontSubstitutionCharGranularity](#setfontsubstitutionchargranularity)(bool) | Indicates whether to only substitute the font of character when the cell font is not compatibility for it. |
| [setGridlineColor](#setgridlinecolor)(Color) | Sets gridline colr. |
| [setGridlineType](#setgridlinetype)(int) | Sets gridline type. See GridlineType |
| [setHorizontalResolution](#sethorizontalresolution)(int) | Sets the horizontal resolution for generated images, in dots per inch. |
| [setImageType](#setimagetype)(int) | Sets the format of the generated images. default value: PNG. See ImageType |
| [setOnePagePerSheet](#setonepagepersheet)(bool) | If OnePagePerSheet is true , all content of one sheet will output to only one page in result. The paper size of pagesetup will be invalid, and the other settings of pagesetup will still take effect. |
| [setOnlyArea](#setonlyarea)(bool) | If this property is true , one Area will be output, and no scale will take effect. |
| [setOptimized](#setoptimized)(bool) | Indicates whether to optimize the output elements. |
| [setOutputBlankPageWhenNothingToPrint](#setoutputblankpagewhennothingtoprint)(bool) | Indicates whether to output a blank page when there is nothing to print. |
| [setPageCount](#setpagecount)(int) | Sets the number of pages to save. |
| [setPageIndex](#setpageindex)(int) | Sets the 0-based index of the first page to save. |
| [setPageSavingCallback](#setpagesavingcallback)(IPageSavingCallback) | Control/Indicate progress of page saving process. |
| [setPrintWithStatusDialog](#setprintwithstatusdialog)(bool) | If PrintWithStatusDialog = true , there will be a dialog that shows current print status. else no such dialog will show. |
| [setPrintingPage](#setprintingpage)(int) | Indicates which pages will not be printed. See PrintingPageType |
| [setQuality](#setquality)(int) | Sets a value determining the quality of the generated images to apply only when saving pages to the Jpeg format. The default value is 100 |
| [setRenderingHint](#setrenderinghint)(Key, Any) | Sets the value of a single preference for the rendering algorithms. Hint categories include controls for rendering quality and overall time/quality trade-off in the rendering process. Refer to the RenderingHints class for definitions of some common keys and values. |
| [setSVGFitToViewPort](#setsvgfittoviewport)(bool) | :deprecated: Use SvgImageOptions.FitToViewPort property instead. |
| [setSaveFormat](#setsaveformat)(int) | :deprecated: For Tiff/Svg, use ImageType; For Xps, use Workbook.Save(string, SaveOptions) with XpsSaveOptions |
| [setSheetSet](#setsheetset)(SheetSet) | Sets the sheets to render. Default is all visible sheets in the workbook: com.aspose.cells.SheetSet.getVisible(). |
| [setSvgCssPrefix](#setsvgcssprefix)(str) | :deprecated: Use SvgImageOptions.CssPrefix property instead. |
| [setTextCrossType](#settextcrosstype)(int) | Sets displaying text type when the text width is larger than cell width. See TextCrossType |
| [setTiffColorDepth](#settiffcolordepth)(int) | Sets bit depth to apply only when saving pages to the Tiff format. See ColorDepth |
| [setTiffCompression](#settiffcompression)(int) | Sets the type of compression to apply only when saving pages to the Tiff format. See TiffCompression |
| [setTiffPhotometricInterpretation](#settiffphotometricinterpretation)(int) | Sets the type of PhotometricInterpretation to apply only when saving pages to the Tiff format. |
| [setTransparent](#settransparent)(bool) | Indicates if the background of generated image should be transparent. |
| [setVerticalResolution](#setverticalresolution)(int) | Sets the vertical resolution for generated images, in dots per inch. |
| [setWarningCallback](#setwarningcallback)(IWarningCallback) | Sets warning callback. |

### ImageOrPrintOptions() {#constructor}

Initializes a new instance of the ImageOrPrintOptions class.

### getAllColumnsInOnePagePerSheet() {#getallcolumnsinonepagepersheet}

If AllColumnsInOnePagePerSheet is true , all column content of one sheet will output to only one page in result. The width of paper size of pagesetup will be invalid, and the other settings of pagesetup will still take effect.

```python
def getAllColumnsInOnePagePerSheet(self) -> bool
```

**Returns:** bool

### getChartImageType() {#getchartimagetype}

:deprecated: Chart and Shape are always rendered as vector elements(e.g. point, line) for rendering quality.

```python
def getChartImageType(self) -> ImageFormat
```

**Returns:** [ImageFormat](../../../asposecells.api/imageformat/)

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

### getEmbededImageNameInSvg() {#getembededimagenameinsvg}

:deprecated: Images are now always embedded in Svg with base64 format, please remove this property.

```python
def getEmbededImageNameInSvg(self) -> str
```

**Returns:** str

### getEmfRenderSetting() {#getemfrendersetting}

Setting for rendering Emf metafiles in source file. See EmfRenderSetting

```python
def getEmfRenderSetting(self) -> int
```

**Returns:** int

### getGridlineColor() {#getgridlinecolor}

Gets gridline colr.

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

### getHorizontalResolution() {#gethorizontalresolution}

Gets the horizontal resolution for generated images, in dots per inch.

```python
def getHorizontalResolution(self) -> int
```

**Returns:** int

### getImageType() {#getimagetype}

Gets the format of the generated images. default value: PNG. See ImageType

```python
def getImageType(self) -> int
```

**Returns:** int

### getOnePagePerSheet() {#getonepagepersheet}

If OnePagePerSheet is true , all content of one sheet will output to only one page in result. The paper size of pagesetup will be invalid, and the other settings of pagesetup will still take effect.

```python
def getOnePagePerSheet(self) -> bool
```

**Returns:** bool

### getOnlyArea() {#getonlyarea}

If this property is true , one Area will be output, and no scale will take effect.

```python
def getOnlyArea(self) -> bool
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

### getPrintWithStatusDialog() {#getprintwithstatusdialog}

If PrintWithStatusDialog = true , there will be a dialog that shows current print status. else no such dialog will show.

```python
def getPrintWithStatusDialog(self) -> bool
```

**Returns:** bool

### getPrintingPage() {#getprintingpage}

Indicates which pages will not be printed. See PrintingPageType

```python
def getPrintingPage(self) -> int
```

**Returns:** int

### getQuality() {#getquality}

Gets a value determining the quality of the generated  images to apply only when saving pages to the Jpeg format. The default value is 100

```python
def getQuality(self) -> int
```

**Returns:** int

### getSVGFitToViewPort() {#getsvgfittoviewport}

:deprecated: Use SvgImageOptions.FitToViewPort property instead.

```python
def getSVGFitToViewPort(self) -> bool
```

**Returns:** bool

### getSaveFormat() {#getsaveformat}

:deprecated: For Tiff/Svg, use ImageType; For Xps, use Workbook.Save(string, SaveOptions) with XpsSaveOptions

```python
def getSaveFormat(self) -> int
```

**Returns:** int

### getSheetSet() {#getsheetset}

Gets the sheets to render. Default is all visible sheets in the workbook: com.aspose.cells.SheetSet.getVisible().

```python
def getSheetSet(self) -> SheetSet
```

**Returns:** [SheetSet](../../../asposecells.api/sheetset/)

### getSvgCssPrefix() {#getsvgcssprefix}

:deprecated: Use SvgImageOptions.CssPrefix property instead.

```python
def getSvgCssPrefix(self) -> str
```

**Returns:** str

### getTextCrossType() {#gettextcrosstype}

Gets displaying text type when the text width is larger than cell width. See TextCrossType

```python
def getTextCrossType(self) -> int
```

**Returns:** int

### getTiffColorDepth() {#gettiffcolordepth}

Gets bit depth to apply only when saving pages to the Tiff format. See ColorDepth

```python
def getTiffColorDepth(self) -> int
```

**Returns:** int

### getTiffCompression() {#gettiffcompression}

Gets the type of compression to apply only when saving pages to the Tiff format. See TiffCompression

```python
def getTiffCompression(self) -> int
```

**Returns:** int

### getTiffPhotometricInterpretation() {#gettiffphotometricinterpretation}

Gets the type of PhotometricInterpretation to apply only when saving pages to the Tiff format.

```python
def getTiffPhotometricInterpretation(self) -> int
```

**Returns:** int

### getTransparent() {#gettransparent}

Indicates if the background of generated image should be transparent.

```python
def getTransparent(self) -> bool
```

**Returns:** bool

### getVerticalResolution() {#getverticalresolution}

Gets the vertical resolution for generated images, in dots per inch.

```python
def getVerticalResolution(self) -> int
```

**Returns:** int

### getWarningCallback() {#getwarningcallback}

Gets warning callback.

```python
def getWarningCallback(self) -> IWarningCallback
```

**Returns:** [IWarningCallback](../../../asposecells.api/iwarningcallback/)

### isCellAutoFit() {#iscellautofit}

:deprecated: This property is not used, please remove this property.

```python
def isCellAutoFit(self) -> bool
```

**Returns:** bool

### isFontSubstitutionCharGranularity() {#isfontsubstitutionchargranularity}

Indicates whether to only substitute the font of character when the cell font is not compatibility for it.

```python
def isFontSubstitutionCharGranularity(self) -> bool
```

**Returns:** bool

### isOptimized() {#isoptimized}

Indicates whether to optimize the output elements.

```python
def isOptimized(self) -> bool
```

**Returns:** bool

### setAllColumnsInOnePagePerSheet(bool) {#setallcolumnsinonepagepersheet}

If AllColumnsInOnePagePerSheet is true , all column content of one sheet will output to only one page in result. The width of paper size of pagesetup will be invalid, and the other settings of pagesetup will still take effect.

```python
def setAllColumnsInOnePagePerSheet(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setCellAutoFit(bool) {#setcellautofit}

:deprecated: This property is not used, please remove this property.

```python
def setCellAutoFit(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setChartImageType(ImageFormat) {#setchartimagetype}

:deprecated: Chart and Shape are always rendered as vector elements(e.g. point, line) for rendering quality.

```python
def setChartImageType(self, value : ImageFormat) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | ImageFormat |  |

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

### setDesiredSize(int, int) {#setdesiredsize}

:deprecated: Use SetDesiredSize(int, int, bool) by setting param keepAspectRatio to false instead.

```python
def setDesiredSize(self, desiredWidth : int, desiredHeight : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| desiredWidth | int |  |
| desiredHeight | int |  |

**Returns:** None

### setDesiredSize(int, int, bool) {#setdesiredsize_1}

Sets desired width and height of image.

```python
def setDesiredSize(self, desiredWidth : int, desiredHeight : int, keepAspectRatio : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| desiredWidth | int | desired width in pixels |
| desiredHeight | int | desired height in pixels |
| keepAspectRatio | bool | whether to keep aspect ratio of origin image |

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

### setEmbededImageNameInSvg(str) {#setembededimagenameinsvg}

:deprecated: Images are now always embedded in Svg with base64 format, please remove this property.

```python
def setEmbededImageNameInSvg(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setEmfRenderSetting(int) {#setemfrendersetting}

Setting for rendering Emf metafiles in source file. See EmfRenderSetting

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

Sets gridline colr.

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

### setHorizontalResolution(int) {#sethorizontalresolution}

Sets the horizontal resolution for generated images, in dots per inch.

```python
def setHorizontalResolution(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setImageType(int) {#setimagetype}

Sets the format of the generated images. default value: PNG. See ImageType

```python
def setImageType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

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

### setOnlyArea(bool) {#setonlyarea}

If this property is true , one Area will be output, and no scale will take effect.

```python
def setOnlyArea(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setOptimized(bool) {#setoptimized}

Indicates whether to optimize the output elements.

```python
def setOptimized(self, value : bool) -> None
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

### setPrintWithStatusDialog(bool) {#setprintwithstatusdialog}

If PrintWithStatusDialog = true , there will be a dialog that shows current print status. else no such dialog will show.

```python
def setPrintWithStatusDialog(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setPrintingPage(int) {#setprintingpage}

Indicates which pages will not be printed. See PrintingPageType

```python
def setPrintingPage(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setQuality(int) {#setquality}

Sets a value determining the quality of the generated  images to apply only when saving pages to the Jpeg format. The default value is 100

```python
def setQuality(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setRenderingHint(Key, Any) {#setrenderinghint}

Sets the value of a single preference for the rendering algorithms. Hint categories include controls for rendering quality and overall time/quality trade-off in the rendering process. Refer to the RenderingHints class for definitions of some common keys and values.

```python
def setRenderingHint(self, key : Key, value : Any) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| key | Key | the key of the hint to be set. |
| value | Any | the value indicating preferences for the specified hint category. |

**Returns:** None

### setSVGFitToViewPort(bool) {#setsvgfittoviewport}

:deprecated: Use SvgImageOptions.FitToViewPort property instead.

```python
def setSVGFitToViewPort(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setSaveFormat(int) {#setsaveformat}

:deprecated: For Tiff/Svg, use ImageType; For Xps, use Workbook.Save(string, SaveOptions) with XpsSaveOptions

```python
def setSaveFormat(self, value : int) -> None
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

### setSvgCssPrefix(str) {#setsvgcssprefix}

:deprecated: Use SvgImageOptions.CssPrefix property instead.

```python
def setSvgCssPrefix(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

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

### setTiffColorDepth(int) {#settiffcolordepth}

Sets bit depth to apply only when saving pages to the Tiff format. See ColorDepth

```python
def setTiffColorDepth(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setTiffCompression(int) {#settiffcompression}

Sets the type of compression to apply only when saving pages to the Tiff format. See TiffCompression

```python
def setTiffCompression(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setTiffPhotometricInterpretation(int) {#settiffphotometricinterpretation}

Sets the type of PhotometricInterpretation to apply only when saving pages to the Tiff format.

```python
def setTiffPhotometricInterpretation(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setTransparent(bool) {#settransparent}

Indicates if the background of generated image should be transparent.

```python
def setTransparent(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setVerticalResolution(int) {#setverticalresolution}

Sets the vertical resolution for generated images, in dots per inch.

```python
def setVerticalResolution(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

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

