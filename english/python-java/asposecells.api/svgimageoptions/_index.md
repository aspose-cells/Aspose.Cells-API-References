---
title: "SvgImageOptions Class"
linktitle: "SvgImageOptions"
articleTitle: "SvgImageOptions"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.SvgImageOptions class. Options for generating Svg image."
type: docs
weight: 7120
url: "/python-java/asposecells.api/svgimageoptions/"
keywords: "SvgImageOptions, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## SvgImageOptions class

Options for generating Svg image.

```python
class SvgImageOptions : ImageOrPrintOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [SvgImageOptions](#constructor)() | Initializes a new instance of the SvgImageOptions class. |

## Methods

| Name | Description |
| --- | --- |
| [getAllColumnsInOnePagePerSheet](../../asposecells.api/imageorprintoptions/#getallcolumnsinonepagepersheet)() | If AllColumnsInOnePagePerSheet is true , all column content of one sheet will output to only one page in result. The width of paper size of pagesetup will be invalid, and the other settings of pagesetup will still take effect. |
| [getChartImageType](../../asposecells.api/imageorprintoptions/#getchartimagetype)() | :deprecated: Chart and Shape are always rendered as vector elements(e.g. point, line) for rendering quality. |
| [getCheckWorkbookDefaultFont](../../asposecells.api/imageorprintoptions/#getcheckworkbookdefaultfont)() | When characters in the Excel are Unicode and not be set with correct font in cell style, They may appear as block in pdf,image. Set this to true to try to use workbook's default font to show these characters first. |
| [getCssPrefix](#getcssprefix)() | Gets the prefix of the css name in svg,the default value is empty string. |
| [getCustomRenderSettings](../../asposecells.api/imageorprintoptions/#getcustomrendersettings)() | Gets custom settings during rendering. |
| [getDefaultEditLanguage](../../asposecells.api/imageorprintoptions/#getdefaulteditlanguage)() | Gets default edit language. See DefaultEditLanguage |
| [getDefaultFont](../../asposecells.api/imageorprintoptions/#getdefaultfont)() | When characters in the Excel are Unicode and not be set with correct font in cell style, They may appear as block in pdf,image. Set the DefaultFont such as MingLiu or MS Gothic to show these characters. If this property is not set, Aspose.Cells will use system default font to show these unicode characters. |
| [getDrawObjectEventHandler](../../asposecells.api/imageorprintoptions/#getdrawobjecteventhandler)() | Implements this interface to get DrawObject and Bound when rendering. |
| [getEmbeddedFontType](#getembeddedfonttype)() | Gets the type of font that embedded in Svg. See SvgEmbeddedFontType |
| [getEmbededImageNameInSvg](../../asposecells.api/imageorprintoptions/#getembededimagenameinsvg)() | :deprecated: Images are now always embedded in Svg with base64 format, please remove this property. |
| [getEmfRenderSetting](../../asposecells.api/imageorprintoptions/#getemfrendersetting)() | Setting for rendering Emf metafiles in source file. See EmfRenderSetting |
| [getFitToViewPort](#getfittoviewport)() | if this property is true, the generated svg will fit to view port. |
| [getGridlineColor](../../asposecells.api/imageorprintoptions/#getgridlinecolor)() | Gets gridline colr. |
| [getGridlineType](../../asposecells.api/imageorprintoptions/#getgridlinetype)() | Gets gridline type. See GridlineType |
| [getHorizontalResolution](../../asposecells.api/imageorprintoptions/#gethorizontalresolution)() | Gets the horizontal resolution for generated images, in dots per inch. |
| [getImageType](#getimagetype)() | Gets the format of the generated images. default value: PNG. See ImageType |
| [getOnePagePerSheet](../../asposecells.api/imageorprintoptions/#getonepagepersheet)() | If OnePagePerSheet is true , all content of one sheet will output to only one page in result. The paper size of pagesetup will be invalid, and the other settings of pagesetup will still take effect. |
| [getOnlyArea](../../asposecells.api/imageorprintoptions/#getonlyarea)() | If this property is true , one Area will be output, and no scale will take effect. |
| [getOutputBlankPageWhenNothingToPrint](../../asposecells.api/imageorprintoptions/#getoutputblankpagewhennothingtoprint)() | Indicates whether to output a blank page when there is nothing to print. |
| [getPageCount](../../asposecells.api/imageorprintoptions/#getpagecount)() | Gets the number of pages to save. |
| [getPageIndex](../../asposecells.api/imageorprintoptions/#getpageindex)() | Gets the 0-based index of the first page to save. |
| [getPageSavingCallback](../../asposecells.api/imageorprintoptions/#getpagesavingcallback)() | Control/Indicate progress of page saving process. |
| [getPrintWithStatusDialog](../../asposecells.api/imageorprintoptions/#getprintwithstatusdialog)() | If PrintWithStatusDialog = true , there will be a dialog that shows current print status. else no such dialog will show. |
| [getPrintingPage](../../asposecells.api/imageorprintoptions/#getprintingpage)() | Indicates which pages will not be printed. See PrintingPageType |
| [getQuality](../../asposecells.api/imageorprintoptions/#getquality)() | Gets a value determining the quality of the generated images to apply only when saving pages to the Jpeg format. The default value is 100 |
| [getSVGFitToViewPort](../../asposecells.api/imageorprintoptions/#getsvgfittoviewport)() | :deprecated: Use SvgImageOptions.FitToViewPort property instead. |
| [getSaveFormat](../../asposecells.api/imageorprintoptions/#getsaveformat)() | :deprecated: For Tiff/Svg, use ImageType; For Xps, use Workbook.Save(string, SaveOptions) with XpsSaveOptions |
| [getSheetSet](../../asposecells.api/imageorprintoptions/#getsheetset)() | Gets the sheets to render. Default is all visible sheets in the workbook: com.aspose.cells.SheetSet.getVisible(). |
| [getSvgCssPrefix](../../asposecells.api/imageorprintoptions/#getsvgcssprefix)() | :deprecated: Use SvgImageOptions.CssPrefix property instead. |
| [getTextCrossType](../../asposecells.api/imageorprintoptions/#gettextcrosstype)() | Gets displaying text type when the text width is larger than cell width. See TextCrossType |
| [getTiffColorDepth](../../asposecells.api/imageorprintoptions/#gettiffcolordepth)() | Gets bit depth to apply only when saving pages to the Tiff format. See ColorDepth |
| [getTiffCompression](../../asposecells.api/imageorprintoptions/#gettiffcompression)() | Gets the type of compression to apply only when saving pages to the Tiff format. See TiffCompression |
| [getTiffPhotometricInterpretation](../../asposecells.api/imageorprintoptions/#gettiffphotometricinterpretation)() | Gets the type of PhotometricInterpretation to apply only when saving pages to the Tiff format. |
| [getTransparent](../../asposecells.api/imageorprintoptions/#gettransparent)() | Indicates if the background of generated image should be transparent. |
| [getVerticalResolution](../../asposecells.api/imageorprintoptions/#getverticalresolution)() | Gets the vertical resolution for generated images, in dots per inch. |
| [getWarningCallback](../../asposecells.api/imageorprintoptions/#getwarningcallback)() | Gets warning callback. |
| [isCellAutoFit](../../asposecells.api/imageorprintoptions/#iscellautofit)() | :deprecated: This property is not used, please remove this property. |
| [isFontSubstitutionCharGranularity](../../asposecells.api/imageorprintoptions/#isfontsubstitutionchargranularity)() | Indicates whether to only substitute the font of character when the cell font is not compatibility for it. |
| [isOptimized](../../asposecells.api/imageorprintoptions/#isoptimized)() | Indicates whether to optimize the output elements. |
| [setAllColumnsInOnePagePerSheet](../../asposecells.api/imageorprintoptions/#setallcolumnsinonepagepersheet)(bool) | If AllColumnsInOnePagePerSheet is true , all column content of one sheet will output to only one page in result. The width of paper size of pagesetup will be invalid, and the other settings of pagesetup will still take effect. |
| [setCellAutoFit](../../asposecells.api/imageorprintoptions/#setcellautofit)(bool) | :deprecated: This property is not used, please remove this property. |
| [setChartImageType](../../asposecells.api/imageorprintoptions/#setchartimagetype)(ImageFormat) | :deprecated: Chart and Shape are always rendered as vector elements(e.g. point, line) for rendering quality. |
| [setCheckWorkbookDefaultFont](../../asposecells.api/imageorprintoptions/#setcheckworkbookdefaultfont)(bool) | When characters in the Excel are Unicode and not be set with correct font in cell style, They may appear as block in pdf,image. Set this to true to try to use workbook's default font to show these characters first. |
| [setCssPrefix](#setcssprefix)(str) | Sets the prefix of the css name in svg,the default value is empty string. |
| [setCustomRenderSettings](../../asposecells.api/imageorprintoptions/#setcustomrendersettings)(CustomRenderSettings) | Sets custom settings during rendering. |
| [setDefaultEditLanguage](../../asposecells.api/imageorprintoptions/#setdefaulteditlanguage)(int) | Sets default edit language. See DefaultEditLanguage |
| [setDefaultFont](../../asposecells.api/imageorprintoptions/#setdefaultfont)(str) | When characters in the Excel are Unicode and not be set with correct font in cell style, They may appear as block in pdf,image. Set the DefaultFont such as MingLiu or MS Gothic to show these characters. If this property is not set, Aspose.Cells will use system default font to show these unicode characters. |
| [setDesiredSize](../../asposecells.api/imageorprintoptions/#setdesiredsize)(int, int) | :deprecated: Use SetDesiredSize(int, int, bool) by setting param keepAspectRatio to false instead. |
| [setDesiredSize](../../asposecells.api/imageorprintoptions/#setdesiredsize)(int, int, bool) | Sets desired width and height of image. |
| [setDrawObjectEventHandler](../../asposecells.api/imageorprintoptions/#setdrawobjecteventhandler)(DrawObjectEventHandler) | Implements this interface to get DrawObject and Bound when rendering. |
| [setEmbeddedFontType](#setembeddedfonttype)(int) | Sets the type of font that embedded in Svg. See SvgEmbeddedFontType |
| [setEmbededImageNameInSvg](../../asposecells.api/imageorprintoptions/#setembededimagenameinsvg)(str) | :deprecated: Images are now always embedded in Svg with base64 format, please remove this property. |
| [setEmfRenderSetting](../../asposecells.api/imageorprintoptions/#setemfrendersetting)(int) | Setting for rendering Emf metafiles in source file. See EmfRenderSetting |
| [setFitToViewPort](#setfittoviewport)(bool) | if this property is true, the generated svg will fit to view port. |
| [setFontSubstitutionCharGranularity](../../asposecells.api/imageorprintoptions/#setfontsubstitutionchargranularity)(bool) | Indicates whether to only substitute the font of character when the cell font is not compatibility for it. |
| [setGridlineColor](../../asposecells.api/imageorprintoptions/#setgridlinecolor)(Color) | Sets gridline colr. |
| [setGridlineType](../../asposecells.api/imageorprintoptions/#setgridlinetype)(int) | Sets gridline type. See GridlineType |
| [setHorizontalResolution](../../asposecells.api/imageorprintoptions/#sethorizontalresolution)(int) | Sets the horizontal resolution for generated images, in dots per inch. |
| [setImageType](#setimagetype)(int) | Sets the format of the generated images. default value: PNG. See ImageType |
| [setOnePagePerSheet](../../asposecells.api/imageorprintoptions/#setonepagepersheet)(bool) | If OnePagePerSheet is true , all content of one sheet will output to only one page in result. The paper size of pagesetup will be invalid, and the other settings of pagesetup will still take effect. |
| [setOnlyArea](../../asposecells.api/imageorprintoptions/#setonlyarea)(bool) | If this property is true , one Area will be output, and no scale will take effect. |
| [setOptimized](../../asposecells.api/imageorprintoptions/#setoptimized)(bool) | Indicates whether to optimize the output elements. |
| [setOutputBlankPageWhenNothingToPrint](../../asposecells.api/imageorprintoptions/#setoutputblankpagewhennothingtoprint)(bool) | Indicates whether to output a blank page when there is nothing to print. |
| [setPageCount](../../asposecells.api/imageorprintoptions/#setpagecount)(int) | Sets the number of pages to save. |
| [setPageIndex](../../asposecells.api/imageorprintoptions/#setpageindex)(int) | Sets the 0-based index of the first page to save. |
| [setPageSavingCallback](../../asposecells.api/imageorprintoptions/#setpagesavingcallback)(IPageSavingCallback) | Control/Indicate progress of page saving process. |
| [setPrintWithStatusDialog](../../asposecells.api/imageorprintoptions/#setprintwithstatusdialog)(bool) | If PrintWithStatusDialog = true , there will be a dialog that shows current print status. else no such dialog will show. |
| [setPrintingPage](../../asposecells.api/imageorprintoptions/#setprintingpage)(int) | Indicates which pages will not be printed. See PrintingPageType |
| [setQuality](../../asposecells.api/imageorprintoptions/#setquality)(int) | Sets a value determining the quality of the generated images to apply only when saving pages to the Jpeg format. The default value is 100 |
| [setRenderingHint](../../asposecells.api/imageorprintoptions/#setrenderinghint)(Key, Any) | Sets the value of a single preference for the rendering algorithms. Hint categories include controls for rendering quality and overall time/quality trade-off in the rendering process. Refer to the RenderingHints class for definitions of some common keys and values. |
| [setSVGFitToViewPort](../../asposecells.api/imageorprintoptions/#setsvgfittoviewport)(bool) | :deprecated: Use SvgImageOptions.FitToViewPort property instead. |
| [setSaveFormat](../../asposecells.api/imageorprintoptions/#setsaveformat)(int) | :deprecated: For Tiff/Svg, use ImageType; For Xps, use Workbook.Save(string, SaveOptions) with XpsSaveOptions |
| [setSheetSet](../../asposecells.api/imageorprintoptions/#setsheetset)(SheetSet) | Sets the sheets to render. Default is all visible sheets in the workbook: com.aspose.cells.SheetSet.getVisible(). |
| [setSvgCssPrefix](../../asposecells.api/imageorprintoptions/#setsvgcssprefix)(str) | :deprecated: Use SvgImageOptions.CssPrefix property instead. |
| [setTextCrossType](../../asposecells.api/imageorprintoptions/#settextcrosstype)(int) | Sets displaying text type when the text width is larger than cell width. See TextCrossType |
| [setTiffColorDepth](../../asposecells.api/imageorprintoptions/#settiffcolordepth)(int) | Sets bit depth to apply only when saving pages to the Tiff format. See ColorDepth |
| [setTiffCompression](../../asposecells.api/imageorprintoptions/#settiffcompression)(int) | Sets the type of compression to apply only when saving pages to the Tiff format. See TiffCompression |
| [setTiffPhotometricInterpretation](../../asposecells.api/imageorprintoptions/#settiffphotometricinterpretation)(int) | Sets the type of PhotometricInterpretation to apply only when saving pages to the Tiff format. |
| [setTransparent](../../asposecells.api/imageorprintoptions/#settransparent)(bool) | Indicates if the background of generated image should be transparent. |
| [setVerticalResolution](../../asposecells.api/imageorprintoptions/#setverticalresolution)(int) | Sets the vertical resolution for generated images, in dots per inch. |
| [setWarningCallback](../../asposecells.api/imageorprintoptions/#setwarningcallback)(IWarningCallback) | Sets warning callback. |

### SvgImageOptions() {#constructor}

Initializes a new instance of the SvgImageOptions class.

### getCssPrefix() {#getcssprefix}

Gets the prefix of the css name in svg,the default value is empty string.

```python
def getCssPrefix(self) -> str
```

**Returns:** str

### getEmbeddedFontType() {#getembeddedfonttype}

Gets the type of font that embedded in Svg. See SvgEmbeddedFontType

```python
def getEmbeddedFontType(self) -> int
```

**Returns:** int

### getFitToViewPort() {#getfittoviewport}

if this property is true, the generated svg will fit to view port.

```python
def getFitToViewPort(self) -> bool
```

**Returns:** bool

### getImageType() {#getimagetype}

Gets the format of the generated images. default value: PNG. See ImageType

```python
def getImageType(self) -> int
```

**Returns:** int

### setCssPrefix(str) {#setcssprefix}

Sets the prefix of the css name in svg,the default value is empty string.

```python
def setCssPrefix(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setEmbeddedFontType(int) {#setembeddedfonttype}

Sets the type of font that embedded in Svg. See SvgEmbeddedFontType

```python
def setEmbeddedFontType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setFitToViewPort(bool) {#setfittoviewport}

if this property is true, the generated svg will fit to view port.

```python
def setFitToViewPort(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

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

### See Also

* class [ImageOrPrintOptions](../imageorprintoptions/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

