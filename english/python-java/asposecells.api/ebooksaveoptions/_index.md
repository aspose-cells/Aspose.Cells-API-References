---
title: "EbookSaveOptions Class"
linktitle: "EbookSaveOptions"
articleTitle: "EbookSaveOptions"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.EbookSaveOptions class. Represents the options for saving ebook file."
type: docs
weight: 2120
url: "/python-java/asposecells.api/ebooksaveoptions/"
keywords: "EbookSaveOptions, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## EbookSaveOptions class

Represents the options for saving ebook file.

```python
class EbookSaveOptions : HtmlSaveOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [EbookSaveOptions](#constructor)() | Initializes a new instance of the EbookSaveOptions class. |
| [EbookSaveOptions](#constructor_1)(int) | Initializes a new instance of the EbookSaveOptions class. |

## Methods

| Name | Description |
| --- | --- |
| [getAddGenericFont](../../asposecells.api/htmlsaveoptions/#getaddgenericfont)() | Indicates whether to add a generic font to CSS font-family. The default value is true |
| [getAddTooltipText](../../asposecells.api/htmlsaveoptions/#getaddtooltiptext)() | Indicates whether adding tooltip text when the data can't be fully displayed. The default value is false. |
| [getAttachedFilesDirectory](../../asposecells.api/htmlsaveoptions/#getattachedfilesdirectory)() | The directory that the attached files will be saved to. Only for saving to html stream. |
| [getAttachedFilesUrlPrefix](../../asposecells.api/htmlsaveoptions/#getattachedfilesurlprefix)() | Specify the Url prefix of attached files such as image in the html file. Only for saving to html stream. |
| [getCachedFileFolder](../../asposecells.api/saveoptions/#getcachedfilefolder)() | The folder for temporary files that may be used as data cache. |
| [getCalculateFormula](../../asposecells.api/htmlsaveoptions/#getcalculateformula)() | Indicates whether to calculate formulas before saving html file. |
| [getCellCssPrefix](../../asposecells.api/htmlsaveoptions/#getcellcssprefix)() | Gets the prefix of the css name,the default value is "". |
| [getCellNameAttribute](../../asposecells.api/htmlsaveoptions/#getcellnameattribute)() | Specifies the attribute that indicates the CellName to be written. (e.g. If the value is "id", then for cell "A1", the output will be:&lt;td id='A1'&gt;). The default value is null. |
| [getCheckExcelRestriction](../../asposecells.api/saveoptions/#getcheckexcelrestriction)() | Whether check restriction of excel file when user modify cells related objects. For example, excel does not allow inputting string value longer than 32K. When you input a value longer than 32K, it will be truncated. |
| [getClearData](../../asposecells.api/saveoptions/#getcleardata)() | Make the workbook empty after saving the file. |
| [getCreateDirectory](../../asposecells.api/saveoptions/#getcreatedirectory)() | If true and the directory does not exist, the directory will be automatically created before saving the file. |
| [getCssStyles](../../asposecells.api/htmlsaveoptions/#getcssstyles)() | Gets the additional css styles for the formatter. Only works when HtmlSaveOptions.getSaveAsSingleFile() is True. |
| [getDataBarRenderMode](../../asposecells.api/htmlsaveoptions/#getdatabarrendermode)() | Represents the mode of how to render DataBar when converting Excel files to html files. Default value is DataBarRenderMode.BACKGROUND_COLOR. See DataBarRenderMode |
| [getDefaultFontName](../../asposecells.api/htmlsaveoptions/#getdefaultfontname)() | Specify the default font name for exporting html, the default font will be used when the font of style is not existing, If this property is null, Aspose.Cells will use universal font which have the same family with the original font, the default value is null. |
| [getDisableCss](../../asposecells.api/htmlsaveoptions/#getdisablecss)() | Indicates whether only inline styles are applied, without relying on CSS. The default value is false. |
| [getDisableDownlevelRevealedComments](../../asposecells.api/htmlsaveoptions/#getdisabledownlevelrevealedcomments)() | Indicates if disable Downlevel-revealed conditional comments when exporting file to html, the default value is false. |
| [getEmbeddedFontType](../../asposecells.api/htmlsaveoptions/#getembeddedfonttype)() | Gets the type of embedding font file into html file. Default value is HtmlEmbeddedFontType.NONE which indicates that no font will be embedded in html. See HtmlEmbeddedFontType |
| [getEnableCssCustomProperties](../../asposecells.api/htmlsaveoptions/#getenablecsscustomproperties)() | Optimize the output of html by using CSS custom properties. For example, for the scenario that there are multiple occurrences for one base64 image, with custom property the image data only needs to be saved once so the performance of the resultant html can be improved. The default value is false. |
| [getEncodeEntityAsCode](../../asposecells.api/htmlsaveoptions/#getencodeentityascode)() | Indicates whether the html character entities are replaced with decimal code. (e.g. "&amp;nbsp;" is replaced with "&amp;#160;"). The default value is false. |
| [getEncoding](../../asposecells.api/htmlsaveoptions/#getencoding)() | If not set,use Encoding.UTF8 as default enconding type. |
| [getEncryptDocumentProperties](../../asposecells.api/saveoptions/#getencryptdocumentproperties)() | Indicates whether encrypt document properties when saving as .xls file. The default value is true. |
| [getExcludeUnusedStyles](../../asposecells.api/htmlsaveoptions/#getexcludeunusedstyles)() | Indicating whether excludes unused styles. For the generated html files, excluding unused styles can make the file size smaller without affecting the visual effects. So the default value of this property is true. If user needs to keep all styles in the workbook for the generated html(such as the scenario that user needs to restore the workbook from the generated html later), please set this property as false. |
| [getExportActiveWorksheetOnly](../../asposecells.api/htmlsaveoptions/#getexportactiveworksheetonly)() | Indicates if only exporting the active worksheet to html file. If true then only the active worksheet will be exported to html file; If false then the whole workbook will be exported to html file. The default value is false. |
| [getExportArea](../../asposecells.api/htmlsaveoptions/#getexportarea)() | Gets the exporting CellArea of current active Worksheet. If you set this attribute, the print area of current active Worksheet will be omitted. Only the specified area will be exported when saving the file to html. |
| [getExportBogusRowData](../../asposecells.api/htmlsaveoptions/#getexportbogusrowdata)() | Indicating whether exporting bogus bottom row data. The default value is true.If you want to import the html or mht file to excel, please keep the default value. |
| [getExportCellCoordinate](../../asposecells.api/htmlsaveoptions/#getexportcellcoordinate)() | Indicates whether exporting excel coordinate of nonblank cells when saving file to html. The default value is false. If you want to import the output html to excel, please keep the default value. |
| [getExportCommentsType](../../asposecells.api/htmlsaveoptions/#getexportcommentstype)() | Represents type of exporting comments to html files. See PrintCommentsType |
| [getExportDataOptions](../../asposecells.api/htmlsaveoptions/#getexportdataoptions)() | Indicating the rule of exporting html file data.The default value is All. See HtmlExportDataOptions |
| [getExportDocumentProperties](../../asposecells.api/htmlsaveoptions/#getexportdocumentproperties)() | Indicating whether exporting document properties.The default value is true.If you want to import the html or mht file to excel, please keep the default value. |
| [getExportExtraHeadings](../../asposecells.api/htmlsaveoptions/#getexportextraheadings)() | Indicates whether exporting extra headings when the length of text is longer than max display column. The default value is false. If you want to import the html file to excel, please keep the default value. |
| [getExportFormula](../../asposecells.api/htmlsaveoptions/#getexportformula)() | Indicates whether exporting formula when saving file to html. The default value is true. If you want to import the output html to excel, please keep the default value. |
| [getExportFrameScriptsAndProperties](../../asposecells.api/htmlsaveoptions/#getexportframescriptsandproperties)() | Indicating whether exporting frame scripts and document properties. The default value is true.If you want to import the html or mht file to excel, please keep the default value. |
| [getExportGridLines](../../asposecells.api/htmlsaveoptions/#getexportgridlines)() | Indicating whether exporting the gridlines.The default value is false. |
| [getExportHeadings](../../asposecells.api/htmlsaveoptions/#getexportheadings)() | :deprecated: Use HtmlSaveOptions.ExportRowColumnHeadings instead. |
| [getExportHiddenWorksheet](../../asposecells.api/htmlsaveoptions/#getexporthiddenworksheet)() | Indicating if exporting the hidden worksheet content.The default value is true. |
| [getExportImagesAsBase64](../../asposecells.api/htmlsaveoptions/#getexportimagesasbase64)() | Specifies whether images are saved in Base64 format to HTML, MHTML or EPUB. |
| [getExportNamedRangeAnchors](../../asposecells.api/htmlsaveoptions/#getexportnamedrangeanchors)() | Indicates whether to export anchor elements for named ranges when saving as HTML. Default value is true. |
| [getExportObjectListener](../../asposecells.api/htmlsaveoptions/#getexportobjectlistener)() | :deprecated: Use HtmlSaveOptions.IStreamProvider property instead. |
| [getExportPageFooters](../../asposecells.api/htmlsaveoptions/#getexportpagefooters)() | Indicates whether exporting page headers. |
| [getExportPageHeaders](../../asposecells.api/htmlsaveoptions/#getexportpageheaders)() | Indicates whether exporting page headers. |
| [getExportPrintAreaOnly](../../asposecells.api/htmlsaveoptions/#getexportprintareaonly)() | Indicates if only exporting the print area to html file. The default value is false. |
| [getExportRowColumnHeadings](../../asposecells.api/htmlsaveoptions/#getexportrowcolumnheadings)() | Indicates whether exports sheet's row and column headings when saving to HTML files. |
| [getExportSimilarBorderStyle](../../asposecells.api/htmlsaveoptions/#getexportsimilarborderstyle)() | Indicating whether exporting the similar border style when the border style is not supported by browsers. If you want to import the html or mht file to excel, please keep the default value. The default value is false. |
| [getExportSingleTab](../../asposecells.api/htmlsaveoptions/#getexportsingletab)() | Indicates whether exporting the single tab when the file only has one worksheet. The default value is false. |
| [getExportWorkbookProperties](../../asposecells.api/htmlsaveoptions/#getexportworkbookproperties)() | Indicating whether exporting workbook properties.The default value is true.If you want to import the html or mht file to excel, please keep the default value. |
| [getExportWorksheetCSSSeparately](../../asposecells.api/htmlsaveoptions/#getexportworksheetcssseparately)() | Indicating whether export the worksheet css separately.The default value is false. |
| [getExportWorksheetProperties](../../asposecells.api/htmlsaveoptions/#getexportworksheetproperties)() | Indicating whether exporting worksheet properties.The default value is true.If you want to import the html or mht file to excel, please keep the default value. |
| [getFilePathProvider](../../asposecells.api/htmlsaveoptions/#getfilepathprovider)() | Gets the IFilePathProvider for exporting Worksheet to html separately. |
| [getFormatDataIgnoreColumnWidth](../../asposecells.api/htmlsaveoptions/#getformatdataignorecolumnwidth)() | Indicating whether show the whole formatted data of cell when overflowing the column. If true then ignore the column width and the whole data of cell will be exported. If false then the data will be exported same as Excel. The default value is false. |
| [getHiddenColDisplayType](../../asposecells.api/htmlsaveoptions/#gethiddencoldisplaytype)() | Hidden column(the width of this column is 0) in excel,before save this into html format, if HtmlHiddenColDisplayType is "Remove",the hidden column would not been output, if the value is "Hidden", the column would been output,but was hidden,the default value is "Hidden" See HtmlHiddenColDisplayType |
| [getHiddenRowDisplayType](../../asposecells.api/htmlsaveoptions/#gethiddenrowdisplaytype)() | Hidden row(the height of this row is 0) in excel,before save this into html format, if HtmlHiddenRowDisplayType is "Remove",the hidden row would not been output, if the value is "Hidden", the row would been output,but was hidden,the default value is "Hidden" See HtmlHiddenRowDisplayType |
| [getHideOverflowWrappedText](../../asposecells.api/htmlsaveoptions/#gethideoverflowwrappedtext)() | Indicates whether to hide overflow text when the cell format is set to wrap text. The default value is false |
| [getHtmlCrossStringType](../../asposecells.api/htmlsaveoptions/#gethtmlcrossstringtype)() | Indicates if a cross-cell string will be displayed in the same way as MS Excel when saving an Excel file in html format. By default the value is Default, so, for cross-cell strings, there is little difference between the html files created by Aspose.Cells and MS Excel. But the performance for creating large html files,setting the value to Cross would be several times faster than setting it to Default or Fit2Cell. See HtmlCrossType |
| [getHtmlVersion](../../asposecells.api/htmlsaveoptions/#gethtmlversion)() | Specifies version of HTML standard that should be used when saving the HTML format. Default value is HtmlVersion.Default. See HtmlVersion |
| [getIgnoreInvisibleShapes](../../asposecells.api/htmlsaveoptions/#getignoreinvisibleshapes)() | Indicate whether exporting those not visible shapes |
| [getImageOptions](../../asposecells.api/htmlsaveoptions/#getimageoptions)() | Get the ImageOrPrintOptions object before exporting |
| [getImageScalable](../../asposecells.api/htmlsaveoptions/#getimagescalable)() | Indicates whether using scalable unit to describe the image width when using scalable unit to describe the column width. The default value is true. |
| [getLayoutMode](../../asposecells.api/htmlsaveoptions/#getlayoutmode)() | Gets the layout mode when saving to HTML. The default value is HtmlLayoutMode.NORMAL See HtmlLayoutMode |
| [getLinkTargetType](../../asposecells.api/htmlsaveoptions/#getlinktargettype)() | Indicating the type of target attribute in &lt;a&gt; link. The default value is HtmlLinkTargetType.Parent. See HtmlLinkTargetType |
| [getMergeAreas](../../asposecells.api/saveoptions/#getmergeareas)() | Indicates whether merge the areas of conditional formatting and validation before saving the file. |
| [getMergeEmptyTdForcely](../../asposecells.api/htmlsaveoptions/#getmergeemptytdforcely)() | :deprecated: Use HtmlSaveOptions.MergeEmptyTdType instead. |
| [getMergeEmptyTdType](../../asposecells.api/htmlsaveoptions/#getmergeemptytdtype)() | The option to merge contiguous empty cells(empty td elements) The default value is MergeEmptyTdType.Default. See MergeEmptyTdType |
| [getOfficeMathOutputMode](../../asposecells.api/htmlsaveoptions/#getofficemathoutputmode)() | Indicates how OfficeMath objects are exported to HTML, Default value is Image. See HtmlOfficeMathOutputType |
| [getPageTitle](../../asposecells.api/htmlsaveoptions/#getpagetitle)() | The title of the html page. Only for saving to html stream. |
| [getParseHtmlTagInCell](../../asposecells.api/htmlsaveoptions/#getparsehtmltagincell)() | Indicates whether html tag(such as &lt;div&gt;&lt;/div&gt; ) in cell should be parsed as cell value or preserved as it is. The default value is true. |
| [getPresentationPreference](../../asposecells.api/htmlsaveoptions/#getpresentationpreference)() | Indicating if html or mht file is presentation preference. The default value is false. if you want to get more beautiful presentation,please set the value to true. |
| [getRefreshChartCache](../../asposecells.api/saveoptions/#getrefreshchartcache)() | Indicates whether to cache the latest data of the chart. |
| [getSaveAsSingleFile](../../asposecells.api/htmlsaveoptions/#getsaveassinglefile)() | Indicates whether save the html as single file. The default value is false. |
| [getSaveFormat](../../asposecells.api/saveoptions/#getsaveformat)() | Gets the save file format. See SaveFormat |
| [getSheetSet](../../asposecells.api/htmlsaveoptions/#getsheetset)() | Gets the sheets to render. Default is all visible sheets in the workbook: com.aspose.cells.SheetSet.getVisible(). |
| [getShowAllSheets](../../asposecells.api/htmlsaveoptions/#getshowallsheets)() | Indicates whether showing all sheets when saving as a single html file. |
| [getSortExternalNames](../../asposecells.api/saveoptions/#getsortexternalnames)() | Indicates whether sorting external defined names before saving file. |
| [getSortNames](../../asposecells.api/saveoptions/#getsortnames)() | Indicates whether sorting defined names before saving file. |
| [getSpaceMode](../../asposecells.api/htmlsaveoptions/#getspacemode)() | Indicates how spaces are rendered in HTML output. This option is currently applied only to numeric formats (e.g. accounting format). The default value is HtmlSpaceMode.CSS. See HtmlSpaceMode |
| [getStreamProvider](../../asposecells.api/htmlsaveoptions/#getstreamprovider)() | Gets the IStreamProvider for exporting objects. |
| [getTableCssId](../../asposecells.api/htmlsaveoptions/#gettablecssid)() | Gets the prefix of the type css name such as tr,col,td and so on, they are contained in the table element which has the specific TableCssId attribute. The default value is "". |
| [getUpdateSmartArt](../../asposecells.api/saveoptions/#getupdatesmartart)() | Indicates whether updating smart art setting. The default value is false. |
| [getValidateMergedAreas](../../asposecells.api/saveoptions/#getvalidatemergedareas)() | Indicates whether validate merged cells before saving the file. |
| [getWarningCallback](../../asposecells.api/saveoptions/#getwarningcallback)() | Gets warning callback. |
| [getWidthScalable](../../asposecells.api/htmlsaveoptions/#getwidthscalable)() | Indicates whether exporting column width in unit of scale to html. The default value is false. |
| [getWorksheetScalable](../../asposecells.api/htmlsaveoptions/#getworksheetscalable)() | Indicates if zooming in or out the html via worksheet zoom level when saving file to html, the default value is false. |
| [isBorderCollapsed](../../asposecells.api/htmlsaveoptions/#isbordercollapsed)() | Indicates whether the table borders are collapsed. The default value is true. |
| [isExpImageToTempDir](../../asposecells.api/htmlsaveoptions/#isexpimagetotempdir)() | Indicates whether exporting image files to temp directory. Only for saving to html stream. |
| [isExportComments](../../asposecells.api/htmlsaveoptions/#isexportcomments)() | Indicates if exporting comments when saving file to html, the default value is false. |
| [isFullPathLink](../../asposecells.api/htmlsaveoptions/#isfullpathlink)() | Indicating whether using full path link in sheet00x.htm,filelist.xml and tabstrip.htm. The default value is false. |
| [isIECompatible](../../asposecells.api/htmlsaveoptions/#isiecompatible)() | Indicating whether the output HTML is compatible with IE browser. The defalut value is false |
| [isJsBrowserCompatible](../../asposecells.api/htmlsaveoptions/#isjsbrowsercompatible)() | Indicates whether JavaScript is compatible with browsers that do not support JavaScript. The default value is true. |
| [isMobileCompatible](../../asposecells.api/htmlsaveoptions/#ismobilecompatible)() | Indicates whether the output HTML is compatible with mobile devices. The default value is false. |
| [setAddGenericFont](../../asposecells.api/htmlsaveoptions/#setaddgenericfont)(bool) | Indicates whether to add a generic font to CSS font-family. The default value is true |
| [setAddTooltipText](../../asposecells.api/htmlsaveoptions/#setaddtooltiptext)(bool) | Indicates whether adding tooltip text when the data can't be fully displayed. The default value is false. |
| [setAttachedFilesDirectory](../../asposecells.api/htmlsaveoptions/#setattachedfilesdirectory)(str) | The directory that the attached files will be saved to. Only for saving to html stream. |
| [setAttachedFilesUrlPrefix](../../asposecells.api/htmlsaveoptions/#setattachedfilesurlprefix)(str) | Specify the Url prefix of attached files such as image in the html file. Only for saving to html stream. |
| [setBorderCollapsed](../../asposecells.api/htmlsaveoptions/#setbordercollapsed)(bool) | Indicates whether the table borders are collapsed. The default value is true. |
| [setCachedFileFolder](../../asposecells.api/saveoptions/#setcachedfilefolder)(str) | The folder for temporary files that may be used as data cache. |
| [setCalculateFormula](../../asposecells.api/htmlsaveoptions/#setcalculateformula)(bool) | Indicates whether to calculate formulas before saving html file. |
| [setCellCssPrefix](../../asposecells.api/htmlsaveoptions/#setcellcssprefix)(str) | Sets the prefix of the css name,the default value is "". |
| [setCellNameAttribute](../../asposecells.api/htmlsaveoptions/#setcellnameattribute)(str) | Specifies the attribute that indicates the CellName to be written. (e.g. If the value is "id", then for cell "A1", the output will be:&lt;td id='A1'&gt;). The default value is null. |
| [setCheckExcelRestriction](../../asposecells.api/saveoptions/#setcheckexcelrestriction)(bool) | Whether check restriction of excel file when user modify cells related objects. For example, excel does not allow inputting string value longer than 32K. When you input a value longer than 32K, it will be truncated. |
| [setClearData](../../asposecells.api/saveoptions/#setcleardata)(bool) | Make the workbook empty after saving the file. |
| [setCreateDirectory](../../asposecells.api/saveoptions/#setcreatedirectory)(bool) | If true and the directory does not exist, the directory will be automatically created before saving the file. |
| [setCssStyles](../../asposecells.api/htmlsaveoptions/#setcssstyles)(str) | Sets the additional css styles for the formatter. Only works when HtmlSaveOptions.getSaveAsSingleFile() is True. |
| [setDataBarRenderMode](../../asposecells.api/htmlsaveoptions/#setdatabarrendermode)(int) | Represents the mode of how to render DataBar when converting Excel files to html files. Default value is DataBarRenderMode.BACKGROUND_COLOR. See DataBarRenderMode |
| [setDefaultFontName](../../asposecells.api/htmlsaveoptions/#setdefaultfontname)(str) | Specify the default font name for exporting html, the default font will be used when the font of style is not existing, If this property is null, Aspose.Cells will use universal font which have the same family with the original font, the default value is null. |
| [setDisableCss](../../asposecells.api/htmlsaveoptions/#setdisablecss)(bool) | Indicates whether only inline styles are applied, without relying on CSS. The default value is false. |
| [setDisableDownlevelRevealedComments](../../asposecells.api/htmlsaveoptions/#setdisabledownlevelrevealedcomments)(bool) | Indicates if disable Downlevel-revealed conditional comments when exporting file to html, the default value is false. |
| [setEmbeddedFontType](../../asposecells.api/htmlsaveoptions/#setembeddedfonttype)(int) | Sets the type of embedding font file into html file. Default value is HtmlEmbeddedFontType.NONE which indicates that no font will be embedded in html. See HtmlEmbeddedFontType |
| [setEnableCssCustomProperties](../../asposecells.api/htmlsaveoptions/#setenablecsscustomproperties)(bool) | Optimize the output of html by using CSS custom properties. For example, for the scenario that there are multiple occurrences for one base64 image, with custom property the image data only needs to be saved once so the performance of the resultant html can be improved. The default value is false. |
| [setEncodeEntityAsCode](../../asposecells.api/htmlsaveoptions/#setencodeentityascode)(bool) | Indicates whether the html character entities are replaced with decimal code. (e.g. "&amp;nbsp;" is replaced with "&amp;#160;"). The default value is false. |
| [setEncoding](../../asposecells.api/htmlsaveoptions/#setencoding)(Encoding) | If not set,use Encoding.UTF8 as default enconding type. |
| [setEncryptDocumentProperties](../../asposecells.api/saveoptions/#setencryptdocumentproperties)(bool) | Indicates whether encrypt document properties when saving as .xls file. The default value is true. |
| [setExcludeUnusedStyles](../../asposecells.api/htmlsaveoptions/#setexcludeunusedstyles)(bool) | Indicating whether excludes unused styles. For the generated html files, excluding unused styles can make the file size smaller without affecting the visual effects. So the default value of this property is true. If user needs to keep all styles in the workbook for the generated html(such as the scenario that user needs to restore the workbook from the generated html later), please set this property as false. |
| [setExpImageToTempDir](../../asposecells.api/htmlsaveoptions/#setexpimagetotempdir)(bool) | Indicates whether exporting image files to temp directory. Only for saving to html stream. |
| [setExportActiveWorksheetOnly](../../asposecells.api/htmlsaveoptions/#setexportactiveworksheetonly)(bool) | Indicates if only exporting the active worksheet to html file. If true then only the active worksheet will be exported to html file; If false then the whole workbook will be exported to html file. The default value is false. |
| [setExportArea](../../asposecells.api/htmlsaveoptions/#setexportarea)(CellArea) | Sets the exporting CellArea of current active Worksheet. If you set this attribute, the print area of current active Worksheet will be omitted. Only the specified area will be exported when saving the file to html. |
| [setExportBogusRowData](../../asposecells.api/htmlsaveoptions/#setexportbogusrowdata)(bool) | Indicating whether exporting bogus bottom row data. The default value is true.If you want to import the html or mht file to excel, please keep the default value. |
| [setExportCellCoordinate](../../asposecells.api/htmlsaveoptions/#setexportcellcoordinate)(bool) | Indicates whether exporting excel coordinate of nonblank cells when saving file to html. The default value is false. If you want to import the output html to excel, please keep the default value. |
| [setExportComments](../../asposecells.api/htmlsaveoptions/#setexportcomments)(bool) | Indicates if exporting comments when saving file to html, the default value is false. |
| [setExportCommentsType](../../asposecells.api/htmlsaveoptions/#setexportcommentstype)(int) | Represents type of exporting comments to html files. See PrintCommentsType |
| [setExportDataOptions](../../asposecells.api/htmlsaveoptions/#setexportdataoptions)(int) | Indicating the rule of exporting html file data.The default value is All. See HtmlExportDataOptions |
| [setExportDocumentProperties](../../asposecells.api/htmlsaveoptions/#setexportdocumentproperties)(bool) | Indicating whether exporting document properties.The default value is true.If you want to import the html or mht file to excel, please keep the default value. |
| [setExportExtraHeadings](../../asposecells.api/htmlsaveoptions/#setexportextraheadings)(bool) | Indicates whether exporting extra headings when the length of text is longer than max display column. The default value is false. If you want to import the html file to excel, please keep the default value. |
| [setExportFormula](../../asposecells.api/htmlsaveoptions/#setexportformula)(bool) | Indicates whether exporting formula when saving file to html. The default value is true. If you want to import the output html to excel, please keep the default value. |
| [setExportFrameScriptsAndProperties](../../asposecells.api/htmlsaveoptions/#setexportframescriptsandproperties)(bool) | Indicating whether exporting frame scripts and document properties. The default value is true.If you want to import the html or mht file to excel, please keep the default value. |
| [setExportGridLines](../../asposecells.api/htmlsaveoptions/#setexportgridlines)(bool) | Indicating whether exporting the gridlines.The default value is false. |
| [setExportHeadings](../../asposecells.api/htmlsaveoptions/#setexportheadings)(bool) | :deprecated: Use HtmlSaveOptions.ExportRowColumnHeadings instead. |
| [setExportHiddenWorksheet](../../asposecells.api/htmlsaveoptions/#setexporthiddenworksheet)(bool) | Indicating if exporting the hidden worksheet content.The default value is true. |
| [setExportImagesAsBase64](../../asposecells.api/htmlsaveoptions/#setexportimagesasbase64)(bool) | Specifies whether images are saved in Base64 format to HTML, MHTML or EPUB. |
| [setExportNamedRangeAnchors](../../asposecells.api/htmlsaveoptions/#setexportnamedrangeanchors)(bool) | Indicates whether to export anchor elements for named ranges when saving as HTML. Default value is true. |
| [setExportObjectListener](../../asposecells.api/htmlsaveoptions/#setexportobjectlistener)(IExportObjectListener) | :deprecated: Use HtmlSaveOptions.IStreamProvider property instead. |
| [setExportPageFooters](../../asposecells.api/htmlsaveoptions/#setexportpagefooters)(bool) | Indicates whether exporting page headers. |
| [setExportPageHeaders](../../asposecells.api/htmlsaveoptions/#setexportpageheaders)(bool) | Indicates whether exporting page headers. |
| [setExportPrintAreaOnly](../../asposecells.api/htmlsaveoptions/#setexportprintareaonly)(bool) | Indicates if only exporting the print area to html file. The default value is false. |
| [setExportRowColumnHeadings](../../asposecells.api/htmlsaveoptions/#setexportrowcolumnheadings)(bool) | Indicates whether exports sheet's row and column headings when saving to HTML files. |
| [setExportSimilarBorderStyle](../../asposecells.api/htmlsaveoptions/#setexportsimilarborderstyle)(bool) | Indicating whether exporting the similar border style when the border style is not supported by browsers. If you want to import the html or mht file to excel, please keep the default value. The default value is false. |
| [setExportSingleTab](../../asposecells.api/htmlsaveoptions/#setexportsingletab)(bool) | Indicates whether exporting the single tab when the file only has one worksheet. The default value is false. |
| [setExportWorkbookProperties](../../asposecells.api/htmlsaveoptions/#setexportworkbookproperties)(bool) | Indicating whether exporting workbook properties.The default value is true.If you want to import the html or mht file to excel, please keep the default value. |
| [setExportWorksheetCSSSeparately](../../asposecells.api/htmlsaveoptions/#setexportworksheetcssseparately)(bool) | Indicating whether export the worksheet css separately.The default value is false. |
| [setExportWorksheetProperties](../../asposecells.api/htmlsaveoptions/#setexportworksheetproperties)(bool) | Indicating whether exporting worksheet properties.The default value is true.If you want to import the html or mht file to excel, please keep the default value. |
| [setFilePathProvider](../../asposecells.api/htmlsaveoptions/#setfilepathprovider)(IFilePathProvider) | Sets the IFilePathProvider for exporting Worksheet to html separately. |
| [setFormatDataIgnoreColumnWidth](../../asposecells.api/htmlsaveoptions/#setformatdataignorecolumnwidth)(bool) | Indicating whether show the whole formatted data of cell when overflowing the column. If true then ignore the column width and the whole data of cell will be exported. If false then the data will be exported same as Excel. The default value is false. |
| [setFullPathLink](../../asposecells.api/htmlsaveoptions/#setfullpathlink)(bool) | Indicating whether using full path link in sheet00x.htm,filelist.xml and tabstrip.htm. The default value is false. |
| [setHiddenColDisplayType](../../asposecells.api/htmlsaveoptions/#sethiddencoldisplaytype)(int) | Hidden column(the width of this column is 0) in excel,before save this into html format, if HtmlHiddenColDisplayType is "Remove",the hidden column would not been output, if the value is "Hidden", the column would been output,but was hidden,the default value is "Hidden" See HtmlHiddenColDisplayType |
| [setHiddenRowDisplayType](../../asposecells.api/htmlsaveoptions/#sethiddenrowdisplaytype)(int) | Hidden row(the height of this row is 0) in excel,before save this into html format, if HtmlHiddenRowDisplayType is "Remove",the hidden row would not been output, if the value is "Hidden", the row would been output,but was hidden,the default value is "Hidden" See HtmlHiddenRowDisplayType |
| [setHideOverflowWrappedText](../../asposecells.api/htmlsaveoptions/#sethideoverflowwrappedtext)(bool) | Indicates whether to hide overflow text when the cell format is set to wrap text. The default value is false |
| [setHtmlCrossStringType](../../asposecells.api/htmlsaveoptions/#sethtmlcrossstringtype)(int) | Indicates if a cross-cell string will be displayed in the same way as MS Excel when saving an Excel file in html format. By default the value is Default, so, for cross-cell strings, there is little difference between the html files created by Aspose.Cells and MS Excel. But the performance for creating large html files,setting the value to Cross would be several times faster than setting it to Default or Fit2Cell. See HtmlCrossType |
| [setHtmlVersion](../../asposecells.api/htmlsaveoptions/#sethtmlversion)(int) | Specifies version of HTML standard that should be used when saving the HTML format. Default value is HtmlVersion.Default. See HtmlVersion |
| [setIECompatible](../../asposecells.api/htmlsaveoptions/#setiecompatible)(bool) | Indicating whether the output HTML is compatible with IE browser. The defalut value is false |
| [setIgnoreInvisibleShapes](../../asposecells.api/htmlsaveoptions/#setignoreinvisibleshapes)(bool) | Indicate whether exporting those not visible shapes |
| [setImageScalable](../../asposecells.api/htmlsaveoptions/#setimagescalable)(bool) | Indicates whether using scalable unit to describe the image width when using scalable unit to describe the column width. The default value is true. |
| [setJsBrowserCompatible](../../asposecells.api/htmlsaveoptions/#setjsbrowsercompatible)(bool) | Indicates whether JavaScript is compatible with browsers that do not support JavaScript. The default value is true. |
| [setLayoutMode](../../asposecells.api/htmlsaveoptions/#setlayoutmode)(int) | Sets the layout mode when saving to HTML. The default value is HtmlLayoutMode.NORMAL See HtmlLayoutMode |
| [setLinkTargetType](../../asposecells.api/htmlsaveoptions/#setlinktargettype)(int) | Indicating the type of target attribute in &lt;a&gt; link. The default value is HtmlLinkTargetType.Parent. See HtmlLinkTargetType |
| [setMergeAreas](../../asposecells.api/saveoptions/#setmergeareas)(bool) | Indicates whether merge the areas of conditional formatting and validation before saving the file. |
| [setMergeEmptyTdForcely](../../asposecells.api/htmlsaveoptions/#setmergeemptytdforcely)(bool) | :deprecated: Use HtmlSaveOptions.MergeEmptyTdType instead. |
| [setMergeEmptyTdType](../../asposecells.api/htmlsaveoptions/#setmergeemptytdtype)(int) | The option to merge contiguous empty cells(empty td elements) The default value is MergeEmptyTdType.Default. See MergeEmptyTdType |
| [setMobileCompatible](../../asposecells.api/htmlsaveoptions/#setmobilecompatible)(bool) | Indicates whether the output HTML is compatible with mobile devices. The default value is false. |
| [setOfficeMathOutputMode](../../asposecells.api/htmlsaveoptions/#setofficemathoutputmode)(int) | Indicates how OfficeMath objects are exported to HTML, Default value is Image. See HtmlOfficeMathOutputType |
| [setPageTitle](../../asposecells.api/htmlsaveoptions/#setpagetitle)(str) | The title of the html page. Only for saving to html stream. |
| [setParseHtmlTagInCell](../../asposecells.api/htmlsaveoptions/#setparsehtmltagincell)(bool) | Indicates whether html tag(such as &lt;div&gt;&lt;/div&gt; ) in cell should be parsed as cell value or preserved as it is. The default value is true. |
| [setPresentationPreference](../../asposecells.api/htmlsaveoptions/#setpresentationpreference)(bool) | Indicating if html or mht file is presentation preference. The default value is false. if you want to get more beautiful presentation,please set the value to true. |
| [setRefreshChartCache](../../asposecells.api/saveoptions/#setrefreshchartcache)(bool) | Indicates whether to cache the latest data of the chart. |
| [setSaveAsSingleFile](../../asposecells.api/htmlsaveoptions/#setsaveassinglefile)(bool) | Indicates whether save the html as single file. The default value is false. |
| [setSheetSet](../../asposecells.api/htmlsaveoptions/#setsheetset)(SheetSet) | Sets the sheets to render. Default is all visible sheets in the workbook: com.aspose.cells.SheetSet.getVisible(). |
| [setShowAllSheets](../../asposecells.api/htmlsaveoptions/#setshowallsheets)(bool) | Indicates whether showing all sheets when saving as a single html file. |
| [setSortExternalNames](../../asposecells.api/saveoptions/#setsortexternalnames)(bool) | Indicates whether sorting external defined names before saving file. |
| [setSortNames](../../asposecells.api/saveoptions/#setsortnames)(bool) | Indicates whether sorting defined names before saving file. |
| [setSpaceMode](../../asposecells.api/htmlsaveoptions/#setspacemode)(int) | Indicates how spaces are rendered in HTML output. This option is currently applied only to numeric formats (e.g. accounting format). The default value is HtmlSpaceMode.CSS. See HtmlSpaceMode |
| [setStreamProvider](../../asposecells.api/htmlsaveoptions/#setstreamprovider)(IStreamProvider) | Sets the IStreamProvider for exporting objects. |
| [setTableCssId](../../asposecells.api/htmlsaveoptions/#settablecssid)(str) | Sets the prefix of the type css name such as tr,col,td and so on, they are contained in the table element which has the specific TableCssId attribute. The default value is "". |
| [setUpdateSmartArt](../../asposecells.api/saveoptions/#setupdatesmartart)(bool) | Indicates whether updating smart art setting. The default value is false. |
| [setValidateMergedAreas](../../asposecells.api/saveoptions/#setvalidatemergedareas)(bool) | Indicates whether validate merged cells before saving the file. |
| [setWarningCallback](../../asposecells.api/saveoptions/#setwarningcallback)(IWarningCallback) | Sets warning callback. |
| [setWidthScalable](../../asposecells.api/htmlsaveoptions/#setwidthscalable)(bool) | Indicates whether exporting column width in unit of scale to html. The default value is false. |
| [setWorksheetScalable](../../asposecells.api/htmlsaveoptions/#setworksheetscalable)(bool) | Indicates if zooming in or out the html via worksheet zoom level when saving file to html, the default value is false. |

### EbookSaveOptions() {#constructor}

Initializes a new instance of the EbookSaveOptions class.

### EbookSaveOptions(int) {#constructor_1}

Initializes a new instance of the EbookSaveOptions class.

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### See Also

* class [HtmlSaveOptions](../htmlsaveoptions/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

