---
title: "HtmlSaveOptions Class"
linktitle: "HtmlSaveOptions"
articleTitle: "HtmlSaveOptions"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.HtmlSaveOptions class. Represents the options for saving html file."
type: docs
weight: 3200
url: "/python-java/asposecells.api/htmlsaveoptions/"
keywords: "HtmlSaveOptions, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## HtmlSaveOptions class

Represents the options for saving html file.

```python
class HtmlSaveOptions : SaveOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [HtmlSaveOptions](#constructor)() | Initializes a new instance of the HtmlSaveOptions class. |
| [HtmlSaveOptions](#constructor_1)(int) | Initializes a new instance of the HtmlSaveOptions class. |

## Methods

| Name | Description |
| --- | --- |
| [getAddGenericFont](#getaddgenericfont)() | Indicates whether to add a generic font to CSS font-family. The default value is true |
| [getAddTooltipText](#getaddtooltiptext)() | Indicates whether adding tooltip text when the data can't be fully displayed. The default value is false. |
| [getAttachedFilesDirectory](#getattachedfilesdirectory)() | The directory that the attached files will be saved to. Only for saving to html stream. |
| [getAttachedFilesUrlPrefix](#getattachedfilesurlprefix)() | Specify the Url prefix of attached files such as image in the html file. Only for saving to html stream. |
| [getCachedFileFolder](../../asposecells.api/saveoptions/#getcachedfilefolder)() | The folder for temporary files that may be used as data cache. |
| [getCalculateFormula](#getcalculateformula)() | Indicates whether to calculate formulas before saving html file. |
| [getCellCssPrefix](#getcellcssprefix)() | Gets the prefix of the css name,the default value is "". |
| [getCellNameAttribute](#getcellnameattribute)() | Specifies the attribute that indicates the CellName to be written. (e.g. If the value is "id", then for cell "A1", the output will be:&lt;td id='A1'&gt;). The default value is null. |
| [getCheckExcelRestriction](../../asposecells.api/saveoptions/#getcheckexcelrestriction)() | Whether check restriction of excel file when user modify cells related objects. For example, excel does not allow inputting string value longer than 32K. When you input a value longer than 32K, it will be truncated. |
| [getClearData](../../asposecells.api/saveoptions/#getcleardata)() | Make the workbook empty after saving the file. |
| [getCreateDirectory](../../asposecells.api/saveoptions/#getcreatedirectory)() | If true and the directory does not exist, the directory will be automatically created before saving the file. |
| [getCssStyles](#getcssstyles)() | Gets the additional css styles for the formatter. Only works when HtmlSaveOptions.getSaveAsSingleFile() is True. |
| [getDataBarRenderMode](#getdatabarrendermode)() | Represents the mode of how to render DataBar when converting Excel files to html files. Default value is DataBarRenderMode.BACKGROUND_COLOR. See DataBarRenderMode |
| [getDefaultFontName](#getdefaultfontname)() | Specify the default font name for exporting html, the default font will be used when the font of style is not existing, If this property is null, Aspose.Cells will use universal font which have the same family with the original font, the default value is null. |
| [getDisableCss](#getdisablecss)() | Indicates whether only inline styles are applied, without relying on CSS. The default value is false. |
| [getDisableDownlevelRevealedComments](#getdisabledownlevelrevealedcomments)() | Indicates if disable Downlevel-revealed conditional comments when exporting file to html, the default value is false. |
| [getEmbeddedFontType](#getembeddedfonttype)() | Gets the type of embedding font file into html file. Default value is HtmlEmbeddedFontType.NONE which indicates that no font will be embedded in html. See HtmlEmbeddedFontType |
| [getEnableCssCustomProperties](#getenablecsscustomproperties)() | Optimize the output of html by using CSS custom properties. For example, for the scenario that there are multiple occurrences for one base64 image, with custom property the image data only needs to be saved once so the performance of the resultant html can be improved. The default value is false. |
| [getEncodeEntityAsCode](#getencodeentityascode)() | Indicates whether the html character entities are replaced with decimal code. (e.g. "&amp;nbsp;" is replaced with "&amp;#160;"). The default value is false. |
| [getEncoding](#getencoding)() | If not set,use Encoding.UTF8 as default enconding type. |
| [getEncryptDocumentProperties](../../asposecells.api/saveoptions/#getencryptdocumentproperties)() | Indicates whether encrypt document properties when saving as .xls file. The default value is true. |
| [getExcludeUnusedStyles](#getexcludeunusedstyles)() | Indicating whether excludes unused styles. For the generated html files, excluding unused styles can make the file size smaller without affecting the visual effects. So the default value of this property is true. If user needs to keep all styles in the workbook for the generated html(such as the scenario that user needs to restore the workbook from the generated html later), please set this property as false. |
| [getExportActiveWorksheetOnly](#getexportactiveworksheetonly)() | Indicates if only exporting the active worksheet to html file. If true then only the active worksheet will be exported to html file; If false then the whole workbook will be exported to html file. The default value is false. |
| [getExportArea](#getexportarea)() | Gets the exporting CellArea of current active Worksheet. If you set this attribute, the print area of current active Worksheet will be omitted. Only the specified area will be exported when saving the file to html. |
| [getExportBogusRowData](#getexportbogusrowdata)() | Indicating whether exporting bogus bottom row data. The default value is true.If you want to import the html or mht file to excel, please keep the default value. |
| [getExportCellCoordinate](#getexportcellcoordinate)() | Indicates whether exporting excel coordinate of nonblank cells when saving file to html. The default value is false. If you want to import the output html to excel, please keep the default value. |
| [getExportCommentsType](#getexportcommentstype)() | Represents type of exporting comments to html files. See PrintCommentsType |
| [getExportDataOptions](#getexportdataoptions)() | Indicating the rule of exporting html file data.The default value is All. See HtmlExportDataOptions |
| [getExportDocumentProperties](#getexportdocumentproperties)() | Indicating whether exporting document properties.The default value is true.If you want to import the html or mht file to excel, please keep the default value. |
| [getExportExtraHeadings](#getexportextraheadings)() | Indicates whether exporting extra headings when the length of text is longer than max display column. The default value is false. If you want to import the html file to excel, please keep the default value. |
| [getExportFormula](#getexportformula)() | Indicates whether exporting formula when saving file to html. The default value is true. If you want to import the output html to excel, please keep the default value. |
| [getExportFrameScriptsAndProperties](#getexportframescriptsandproperties)() | Indicating whether exporting frame scripts and document properties. The default value is true.If you want to import the html or mht file to excel, please keep the default value. |
| [getExportGridLines](#getexportgridlines)() | Indicating whether exporting the gridlines.The default value is false. |
| [getExportHeadings](#getexportheadings)() | :deprecated: Use HtmlSaveOptions.ExportRowColumnHeadings instead. |
| [getExportHiddenWorksheet](#getexporthiddenworksheet)() | Indicating if exporting the hidden worksheet content.The default value is true. |
| [getExportImagesAsBase64](#getexportimagesasbase64)() | Specifies whether images are saved in Base64 format to HTML, MHTML or EPUB. |
| [getExportNamedRangeAnchors](#getexportnamedrangeanchors)() | Indicates whether to export anchor elements for named ranges when saving as HTML. Default value is true. |
| [getExportObjectListener](#getexportobjectlistener)() | :deprecated: Use HtmlSaveOptions.IStreamProvider property instead. |
| [getExportPageFooters](#getexportpagefooters)() | Indicates whether exporting page headers. |
| [getExportPageHeaders](#getexportpageheaders)() | Indicates whether exporting page headers. |
| [getExportPrintAreaOnly](#getexportprintareaonly)() | Indicates if only exporting the print area to html file. The default value is false. |
| [getExportRowColumnHeadings](#getexportrowcolumnheadings)() | Indicates whether exports sheet's row and column headings when saving to HTML files. |
| [getExportSimilarBorderStyle](#getexportsimilarborderstyle)() | Indicating whether exporting the similar border style when the border style is not supported by browsers. If you want to import the html or mht file to excel, please keep the default value. The default value is false. |
| [getExportSingleTab](#getexportsingletab)() | Indicates whether exporting the single tab when the file only has one worksheet. The default value is false. |
| [getExportWorkbookProperties](#getexportworkbookproperties)() | Indicating whether exporting workbook properties.The default value is true.If you want to import the html or mht file to excel, please keep the default value. |
| [getExportWorksheetCSSSeparately](#getexportworksheetcssseparately)() | Indicating whether export the worksheet css separately.The default value is false. |
| [getExportWorksheetProperties](#getexportworksheetproperties)() | Indicating whether exporting worksheet properties.The default value is true.If you want to import the html or mht file to excel, please keep the default value. |
| [getFilePathProvider](#getfilepathprovider)() | Gets the IFilePathProvider for exporting Worksheet to html separately. |
| [getFormatDataIgnoreColumnWidth](#getformatdataignorecolumnwidth)() | Indicating whether show the whole formatted data of cell when overflowing the column. If true then ignore the column width and the whole data of cell will be exported. If false then the data will be exported same as Excel. The default value is false. |
| [getHiddenColDisplayType](#gethiddencoldisplaytype)() | Hidden column(the width of this column is 0) in excel,before save this into html format, if HtmlHiddenColDisplayType is "Remove",the hidden column would not been output, if the value is "Hidden", the column would been output,but was hidden,the default value is "Hidden" See HtmlHiddenColDisplayType |
| [getHiddenRowDisplayType](#gethiddenrowdisplaytype)() | Hidden row(the height of this row is 0) in excel,before save this into html format, if HtmlHiddenRowDisplayType is "Remove",the hidden row would not been output, if the value is "Hidden", the row would been output,but was hidden,the default value is "Hidden" See HtmlHiddenRowDisplayType |
| [getHideOverflowWrappedText](#gethideoverflowwrappedtext)() | Indicates whether to hide overflow text when the cell format is set to wrap text. The default value is false |
| [getHtmlCrossStringType](#gethtmlcrossstringtype)() | Indicates if a cross-cell string will be displayed in the same way as MS Excel when saving an Excel file in html format. By default the value is Default, so, for cross-cell strings, there is little difference between the html files created by Aspose.Cells and MS Excel. But the performance for creating large html files,setting the value to Cross would be several times faster than setting it to Default or Fit2Cell. See HtmlCrossType |
| [getHtmlVersion](#gethtmlversion)() | Specifies version of HTML standard that should be used when saving the HTML format. Default value is HtmlVersion.Default. See HtmlVersion |
| [getIgnoreInvisibleShapes](#getignoreinvisibleshapes)() | Indicate whether exporting those not visible shapes |
| [getImageOptions](#getimageoptions)() | Get the ImageOrPrintOptions object before exporting |
| [getImageScalable](#getimagescalable)() | Indicates whether using scalable unit to describe the image width when using scalable unit to describe the column width. The default value is true. |
| [getLayoutMode](#getlayoutmode)() | Gets the layout mode when saving to HTML. The default value is HtmlLayoutMode.NORMAL See HtmlLayoutMode |
| [getLinkTargetType](#getlinktargettype)() | Indicating the type of target attribute in &lt;a&gt; link. The default value is HtmlLinkTargetType.Parent. See HtmlLinkTargetType |
| [getMergeAreas](../../asposecells.api/saveoptions/#getmergeareas)() | Indicates whether merge the areas of conditional formatting and validation before saving the file. |
| [getMergeEmptyTdForcely](#getmergeemptytdforcely)() | :deprecated: Use HtmlSaveOptions.MergeEmptyTdType instead. |
| [getMergeEmptyTdType](#getmergeemptytdtype)() | The option to merge contiguous empty cells(empty td elements) The default value is MergeEmptyTdType.Default. See MergeEmptyTdType |
| [getOfficeMathOutputMode](#getofficemathoutputmode)() | Indicates how OfficeMath objects are exported to HTML, Default value is Image. See HtmlOfficeMathOutputType |
| [getPageTitle](#getpagetitle)() | The title of the html page. Only for saving to html stream. |
| [getParseHtmlTagInCell](#getparsehtmltagincell)() | Indicates whether html tag(such as &lt;div&gt;&lt;/div&gt; ) in cell should be parsed as cell value or preserved as it is. The default value is true. |
| [getPresentationPreference](#getpresentationpreference)() | Indicating if html or mht file is presentation preference. The default value is false. if you want to get more beautiful presentation,please set the value to true. |
| [getRefreshChartCache](../../asposecells.api/saveoptions/#getrefreshchartcache)() | Indicates whether to cache the latest data of the chart. |
| [getSaveAsSingleFile](#getsaveassinglefile)() | Indicates whether save the html as single file. The default value is false. |
| [getSaveFormat](../../asposecells.api/saveoptions/#getsaveformat)() | Gets the save file format. See SaveFormat |
| [getSheetSet](#getsheetset)() | Gets the sheets to render. Default is all visible sheets in the workbook: com.aspose.cells.SheetSet.getVisible(). |
| [getShowAllSheets](#getshowallsheets)() | Indicates whether showing all sheets when saving as a single html file. |
| [getSortExternalNames](../../asposecells.api/saveoptions/#getsortexternalnames)() | Indicates whether sorting external defined names before saving file. |
| [getSortNames](../../asposecells.api/saveoptions/#getsortnames)() | Indicates whether sorting defined names before saving file. |
| [getSpaceMode](#getspacemode)() | Indicates how spaces are rendered in HTML output. This option is currently applied only to numeric formats (e.g. accounting format). The default value is HtmlSpaceMode.CSS. See HtmlSpaceMode |
| [getStreamProvider](#getstreamprovider)() | Gets the IStreamProvider for exporting objects. |
| [getTableCssId](#gettablecssid)() | Gets the prefix of the type css name such as tr,col,td and so on, they are contained in the table element which has the specific TableCssId attribute. The default value is "". |
| [getUpdateSmartArt](../../asposecells.api/saveoptions/#getupdatesmartart)() | Indicates whether updating smart art setting. The default value is false. |
| [getValidateMergedAreas](../../asposecells.api/saveoptions/#getvalidatemergedareas)() | Indicates whether validate merged cells before saving the file. |
| [getWarningCallback](../../asposecells.api/saveoptions/#getwarningcallback)() | Gets warning callback. |
| [getWidthScalable](#getwidthscalable)() | Indicates whether exporting column width in unit of scale to html. The default value is false. |
| [getWorksheetScalable](#getworksheetscalable)() | Indicates if zooming in or out the html via worksheet zoom level when saving file to html, the default value is false. |
| [isBorderCollapsed](#isbordercollapsed)() | Indicates whether the table borders are collapsed. The default value is true. |
| [isExpImageToTempDir](#isexpimagetotempdir)() | Indicates whether exporting image files to temp directory. Only for saving to html stream. |
| [isExportComments](#isexportcomments)() | Indicates if exporting comments when saving file to html, the default value is false. |
| [isFullPathLink](#isfullpathlink)() | Indicating whether using full path link in sheet00x.htm,filelist.xml and tabstrip.htm. The default value is false. |
| [isIECompatible](#isiecompatible)() | Indicating whether the output HTML is compatible with IE browser. The defalut value is false |
| [isJsBrowserCompatible](#isjsbrowsercompatible)() | Indicates whether JavaScript is compatible with browsers that do not support JavaScript. The default value is true. |
| [isMobileCompatible](#ismobilecompatible)() | Indicates whether the output HTML is compatible with mobile devices. The default value is false. |
| [setAddGenericFont](#setaddgenericfont)(bool) | Indicates whether to add a generic font to CSS font-family. The default value is true |
| [setAddTooltipText](#setaddtooltiptext)(bool) | Indicates whether adding tooltip text when the data can't be fully displayed. The default value is false. |
| [setAttachedFilesDirectory](#setattachedfilesdirectory)(str) | The directory that the attached files will be saved to. Only for saving to html stream. |
| [setAttachedFilesUrlPrefix](#setattachedfilesurlprefix)(str) | Specify the Url prefix of attached files such as image in the html file. Only for saving to html stream. |
| [setBorderCollapsed](#setbordercollapsed)(bool) | Indicates whether the table borders are collapsed. The default value is true. |
| [setCachedFileFolder](../../asposecells.api/saveoptions/#setcachedfilefolder)(str) | The folder for temporary files that may be used as data cache. |
| [setCalculateFormula](#setcalculateformula)(bool) | Indicates whether to calculate formulas before saving html file. |
| [setCellCssPrefix](#setcellcssprefix)(str) | Sets the prefix of the css name,the default value is "". |
| [setCellNameAttribute](#setcellnameattribute)(str) | Specifies the attribute that indicates the CellName to be written. (e.g. If the value is "id", then for cell "A1", the output will be:&lt;td id='A1'&gt;). The default value is null. |
| [setCheckExcelRestriction](../../asposecells.api/saveoptions/#setcheckexcelrestriction)(bool) | Whether check restriction of excel file when user modify cells related objects. For example, excel does not allow inputting string value longer than 32K. When you input a value longer than 32K, it will be truncated. |
| [setClearData](../../asposecells.api/saveoptions/#setcleardata)(bool) | Make the workbook empty after saving the file. |
| [setCreateDirectory](../../asposecells.api/saveoptions/#setcreatedirectory)(bool) | If true and the directory does not exist, the directory will be automatically created before saving the file. |
| [setCssStyles](#setcssstyles)(str) | Sets the additional css styles for the formatter. Only works when HtmlSaveOptions.getSaveAsSingleFile() is True. |
| [setDataBarRenderMode](#setdatabarrendermode)(int) | Represents the mode of how to render DataBar when converting Excel files to html files. Default value is DataBarRenderMode.BACKGROUND_COLOR. See DataBarRenderMode |
| [setDefaultFontName](#setdefaultfontname)(str) | Specify the default font name for exporting html, the default font will be used when the font of style is not existing, If this property is null, Aspose.Cells will use universal font which have the same family with the original font, the default value is null. |
| [setDisableCss](#setdisablecss)(bool) | Indicates whether only inline styles are applied, without relying on CSS. The default value is false. |
| [setDisableDownlevelRevealedComments](#setdisabledownlevelrevealedcomments)(bool) | Indicates if disable Downlevel-revealed conditional comments when exporting file to html, the default value is false. |
| [setEmbeddedFontType](#setembeddedfonttype)(int) | Sets the type of embedding font file into html file. Default value is HtmlEmbeddedFontType.NONE which indicates that no font will be embedded in html. See HtmlEmbeddedFontType |
| [setEnableCssCustomProperties](#setenablecsscustomproperties)(bool) | Optimize the output of html by using CSS custom properties. For example, for the scenario that there are multiple occurrences for one base64 image, with custom property the image data only needs to be saved once so the performance of the resultant html can be improved. The default value is false. |
| [setEncodeEntityAsCode](#setencodeentityascode)(bool) | Indicates whether the html character entities are replaced with decimal code. (e.g. "&amp;nbsp;" is replaced with "&amp;#160;"). The default value is false. |
| [setEncoding](#setencoding)(Encoding) | If not set,use Encoding.UTF8 as default enconding type. |
| [setEncryptDocumentProperties](../../asposecells.api/saveoptions/#setencryptdocumentproperties)(bool) | Indicates whether encrypt document properties when saving as .xls file. The default value is true. |
| [setExcludeUnusedStyles](#setexcludeunusedstyles)(bool) | Indicating whether excludes unused styles. For the generated html files, excluding unused styles can make the file size smaller without affecting the visual effects. So the default value of this property is true. If user needs to keep all styles in the workbook for the generated html(such as the scenario that user needs to restore the workbook from the generated html later), please set this property as false. |
| [setExpImageToTempDir](#setexpimagetotempdir)(bool) | Indicates whether exporting image files to temp directory. Only for saving to html stream. |
| [setExportActiveWorksheetOnly](#setexportactiveworksheetonly)(bool) | Indicates if only exporting the active worksheet to html file. If true then only the active worksheet will be exported to html file; If false then the whole workbook will be exported to html file. The default value is false. |
| [setExportArea](#setexportarea)(CellArea) | Sets the exporting CellArea of current active Worksheet. If you set this attribute, the print area of current active Worksheet will be omitted. Only the specified area will be exported when saving the file to html. |
| [setExportBogusRowData](#setexportbogusrowdata)(bool) | Indicating whether exporting bogus bottom row data. The default value is true.If you want to import the html or mht file to excel, please keep the default value. |
| [setExportCellCoordinate](#setexportcellcoordinate)(bool) | Indicates whether exporting excel coordinate of nonblank cells when saving file to html. The default value is false. If you want to import the output html to excel, please keep the default value. |
| [setExportComments](#setexportcomments)(bool) | Indicates if exporting comments when saving file to html, the default value is false. |
| [setExportCommentsType](#setexportcommentstype)(int) | Represents type of exporting comments to html files. See PrintCommentsType |
| [setExportDataOptions](#setexportdataoptions)(int) | Indicating the rule of exporting html file data.The default value is All. See HtmlExportDataOptions |
| [setExportDocumentProperties](#setexportdocumentproperties)(bool) | Indicating whether exporting document properties.The default value is true.If you want to import the html or mht file to excel, please keep the default value. |
| [setExportExtraHeadings](#setexportextraheadings)(bool) | Indicates whether exporting extra headings when the length of text is longer than max display column. The default value is false. If you want to import the html file to excel, please keep the default value. |
| [setExportFormula](#setexportformula)(bool) | Indicates whether exporting formula when saving file to html. The default value is true. If you want to import the output html to excel, please keep the default value. |
| [setExportFrameScriptsAndProperties](#setexportframescriptsandproperties)(bool) | Indicating whether exporting frame scripts and document properties. The default value is true.If you want to import the html or mht file to excel, please keep the default value. |
| [setExportGridLines](#setexportgridlines)(bool) | Indicating whether exporting the gridlines.The default value is false. |
| [setExportHeadings](#setexportheadings)(bool) | :deprecated: Use HtmlSaveOptions.ExportRowColumnHeadings instead. |
| [setExportHiddenWorksheet](#setexporthiddenworksheet)(bool) | Indicating if exporting the hidden worksheet content.The default value is true. |
| [setExportImagesAsBase64](#setexportimagesasbase64)(bool) | Specifies whether images are saved in Base64 format to HTML, MHTML or EPUB. |
| [setExportNamedRangeAnchors](#setexportnamedrangeanchors)(bool) | Indicates whether to export anchor elements for named ranges when saving as HTML. Default value is true. |
| [setExportObjectListener](#setexportobjectlistener)(IExportObjectListener) | :deprecated: Use HtmlSaveOptions.IStreamProvider property instead. |
| [setExportPageFooters](#setexportpagefooters)(bool) | Indicates whether exporting page headers. |
| [setExportPageHeaders](#setexportpageheaders)(bool) | Indicates whether exporting page headers. |
| [setExportPrintAreaOnly](#setexportprintareaonly)(bool) | Indicates if only exporting the print area to html file. The default value is false. |
| [setExportRowColumnHeadings](#setexportrowcolumnheadings)(bool) | Indicates whether exports sheet's row and column headings when saving to HTML files. |
| [setExportSimilarBorderStyle](#setexportsimilarborderstyle)(bool) | Indicating whether exporting the similar border style when the border style is not supported by browsers. If you want to import the html or mht file to excel, please keep the default value. The default value is false. |
| [setExportSingleTab](#setexportsingletab)(bool) | Indicates whether exporting the single tab when the file only has one worksheet. The default value is false. |
| [setExportWorkbookProperties](#setexportworkbookproperties)(bool) | Indicating whether exporting workbook properties.The default value is true.If you want to import the html or mht file to excel, please keep the default value. |
| [setExportWorksheetCSSSeparately](#setexportworksheetcssseparately)(bool) | Indicating whether export the worksheet css separately.The default value is false. |
| [setExportWorksheetProperties](#setexportworksheetproperties)(bool) | Indicating whether exporting worksheet properties.The default value is true.If you want to import the html or mht file to excel, please keep the default value. |
| [setFilePathProvider](#setfilepathprovider)(IFilePathProvider) | Sets the IFilePathProvider for exporting Worksheet to html separately. |
| [setFormatDataIgnoreColumnWidth](#setformatdataignorecolumnwidth)(bool) | Indicating whether show the whole formatted data of cell when overflowing the column. If true then ignore the column width and the whole data of cell will be exported. If false then the data will be exported same as Excel. The default value is false. |
| [setFullPathLink](#setfullpathlink)(bool) | Indicating whether using full path link in sheet00x.htm,filelist.xml and tabstrip.htm. The default value is false. |
| [setHiddenColDisplayType](#sethiddencoldisplaytype)(int) | Hidden column(the width of this column is 0) in excel,before save this into html format, if HtmlHiddenColDisplayType is "Remove",the hidden column would not been output, if the value is "Hidden", the column would been output,but was hidden,the default value is "Hidden" See HtmlHiddenColDisplayType |
| [setHiddenRowDisplayType](#sethiddenrowdisplaytype)(int) | Hidden row(the height of this row is 0) in excel,before save this into html format, if HtmlHiddenRowDisplayType is "Remove",the hidden row would not been output, if the value is "Hidden", the row would been output,but was hidden,the default value is "Hidden" See HtmlHiddenRowDisplayType |
| [setHideOverflowWrappedText](#sethideoverflowwrappedtext)(bool) | Indicates whether to hide overflow text when the cell format is set to wrap text. The default value is false |
| [setHtmlCrossStringType](#sethtmlcrossstringtype)(int) | Indicates if a cross-cell string will be displayed in the same way as MS Excel when saving an Excel file in html format. By default the value is Default, so, for cross-cell strings, there is little difference between the html files created by Aspose.Cells and MS Excel. But the performance for creating large html files,setting the value to Cross would be several times faster than setting it to Default or Fit2Cell. See HtmlCrossType |
| [setHtmlVersion](#sethtmlversion)(int) | Specifies version of HTML standard that should be used when saving the HTML format. Default value is HtmlVersion.Default. See HtmlVersion |
| [setIECompatible](#setiecompatible)(bool) | Indicating whether the output HTML is compatible with IE browser. The defalut value is false |
| [setIgnoreInvisibleShapes](#setignoreinvisibleshapes)(bool) | Indicate whether exporting those not visible shapes |
| [setImageScalable](#setimagescalable)(bool) | Indicates whether using scalable unit to describe the image width when using scalable unit to describe the column width. The default value is true. |
| [setJsBrowserCompatible](#setjsbrowsercompatible)(bool) | Indicates whether JavaScript is compatible with browsers that do not support JavaScript. The default value is true. |
| [setLayoutMode](#setlayoutmode)(int) | Sets the layout mode when saving to HTML. The default value is HtmlLayoutMode.NORMAL See HtmlLayoutMode |
| [setLinkTargetType](#setlinktargettype)(int) | Indicating the type of target attribute in &lt;a&gt; link. The default value is HtmlLinkTargetType.Parent. See HtmlLinkTargetType |
| [setMergeAreas](../../asposecells.api/saveoptions/#setmergeareas)(bool) | Indicates whether merge the areas of conditional formatting and validation before saving the file. |
| [setMergeEmptyTdForcely](#setmergeemptytdforcely)(bool) | :deprecated: Use HtmlSaveOptions.MergeEmptyTdType instead. |
| [setMergeEmptyTdType](#setmergeemptytdtype)(int) | The option to merge contiguous empty cells(empty td elements) The default value is MergeEmptyTdType.Default. See MergeEmptyTdType |
| [setMobileCompatible](#setmobilecompatible)(bool) | Indicates whether the output HTML is compatible with mobile devices. The default value is false. |
| [setOfficeMathOutputMode](#setofficemathoutputmode)(int) | Indicates how OfficeMath objects are exported to HTML, Default value is Image. See HtmlOfficeMathOutputType |
| [setPageTitle](#setpagetitle)(str) | The title of the html page. Only for saving to html stream. |
| [setParseHtmlTagInCell](#setparsehtmltagincell)(bool) | Indicates whether html tag(such as &lt;div&gt;&lt;/div&gt; ) in cell should be parsed as cell value or preserved as it is. The default value is true. |
| [setPresentationPreference](#setpresentationpreference)(bool) | Indicating if html or mht file is presentation preference. The default value is false. if you want to get more beautiful presentation,please set the value to true. |
| [setRefreshChartCache](../../asposecells.api/saveoptions/#setrefreshchartcache)(bool) | Indicates whether to cache the latest data of the chart. |
| [setSaveAsSingleFile](#setsaveassinglefile)(bool) | Indicates whether save the html as single file. The default value is false. |
| [setSheetSet](#setsheetset)(SheetSet) | Sets the sheets to render. Default is all visible sheets in the workbook: com.aspose.cells.SheetSet.getVisible(). |
| [setShowAllSheets](#setshowallsheets)(bool) | Indicates whether showing all sheets when saving as a single html file. |
| [setSortExternalNames](../../asposecells.api/saveoptions/#setsortexternalnames)(bool) | Indicates whether sorting external defined names before saving file. |
| [setSortNames](../../asposecells.api/saveoptions/#setsortnames)(bool) | Indicates whether sorting defined names before saving file. |
| [setSpaceMode](#setspacemode)(int) | Indicates how spaces are rendered in HTML output. This option is currently applied only to numeric formats (e.g. accounting format). The default value is HtmlSpaceMode.CSS. See HtmlSpaceMode |
| [setStreamProvider](#setstreamprovider)(IStreamProvider) | Sets the IStreamProvider for exporting objects. |
| [setTableCssId](#settablecssid)(str) | Sets the prefix of the type css name such as tr,col,td and so on, they are contained in the table element which has the specific TableCssId attribute. The default value is "". |
| [setUpdateSmartArt](../../asposecells.api/saveoptions/#setupdatesmartart)(bool) | Indicates whether updating smart art setting. The default value is false. |
| [setValidateMergedAreas](../../asposecells.api/saveoptions/#setvalidatemergedareas)(bool) | Indicates whether validate merged cells before saving the file. |
| [setWarningCallback](../../asposecells.api/saveoptions/#setwarningcallback)(IWarningCallback) | Sets warning callback. |
| [setWidthScalable](#setwidthscalable)(bool) | Indicates whether exporting column width in unit of scale to html. The default value is false. |
| [setWorksheetScalable](#setworksheetscalable)(bool) | Indicates if zooming in or out the html via worksheet zoom level when saving file to html, the default value is false. |

### HtmlSaveOptions() {#constructor}

Initializes a new instance of the HtmlSaveOptions class.

### HtmlSaveOptions(int) {#constructor_1}

Initializes a new instance of the HtmlSaveOptions class.

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### getAddGenericFont() {#getaddgenericfont}

Indicates whether to add a generic font to CSS font-family. The default value is true

```python
def getAddGenericFont(self) -> bool
```

**Returns:** bool

### getAddTooltipText() {#getaddtooltiptext}

Indicates whether adding tooltip text when the data can't be fully displayed. The default value is false.

```python
def getAddTooltipText(self) -> bool
```

**Returns:** bool

### getAttachedFilesDirectory() {#getattachedfilesdirectory}

The directory that the attached files will be saved to. Only for saving to html stream.

```python
def getAttachedFilesDirectory(self) -> str
```

**Returns:** str

### getAttachedFilesUrlPrefix() {#getattachedfilesurlprefix}

Specify the Url prefix of attached files such as image in the html file. Only for saving to html stream.

```python
def getAttachedFilesUrlPrefix(self) -> str
```

**Returns:** str

### getCalculateFormula() {#getcalculateformula}

Indicates whether to calculate formulas before saving html file.

```python
def getCalculateFormula(self) -> bool
```

**Returns:** bool

### getCellCssPrefix() {#getcellcssprefix}

Gets the prefix of the css name,the default value is "".

```python
def getCellCssPrefix(self) -> str
```

**Returns:** str

### getCellNameAttribute() {#getcellnameattribute}

Specifies the attribute that indicates the CellName to be written. (e.g. If the value is "id", then for cell "A1", the output will be:&lt;td id='A1'&gt;). The default value is null.

```python
def getCellNameAttribute(self) -> str
```

**Returns:** str

### getCssStyles() {#getcssstyles}

Gets the additional css styles for the formatter. Only works when HtmlSaveOptions.getSaveAsSingleFile() is True.

```python
def getCssStyles(self) -> str
```

**Returns:** str

### getDataBarRenderMode() {#getdatabarrendermode}

Represents the mode of how to render DataBar when converting Excel files to html files. Default value is DataBarRenderMode.BACKGROUND_COLOR. See DataBarRenderMode

```python
def getDataBarRenderMode(self) -> int
```

**Returns:** int

### getDefaultFontName() {#getdefaultfontname}

Specify the default font name for exporting html, the default font will be used  when the font of style is not existing, If this property is null, Aspose.Cells will use universal font which have the same family with the original font, the default value is null.

```python
def getDefaultFontName(self) -> str
```

**Returns:** str

### getDisableCss() {#getdisablecss}

Indicates whether only inline styles are applied, without relying on CSS. The default value is false.

```python
def getDisableCss(self) -> bool
```

**Returns:** bool

### getDisableDownlevelRevealedComments() {#getdisabledownlevelrevealedcomments}

Indicates if disable Downlevel-revealed conditional comments when exporting file to html, the default value is false.

```python
def getDisableDownlevelRevealedComments(self) -> bool
```

**Returns:** bool

### getEmbeddedFontType() {#getembeddedfonttype}

Gets the type of embedding font file into html file. Default value is HtmlEmbeddedFontType.NONE which indicates that no font will be embedded in html. See HtmlEmbeddedFontType

```python
def getEmbeddedFontType(self) -> int
```

**Returns:** int

### getEnableCssCustomProperties() {#getenablecsscustomproperties}

Optimize the output of html by using CSS custom properties. For example, for the scenario that there are multiple occurrences for one base64 image, with custom property the image data only needs to be saved once so the performance of the resultant html can be improved. The default value is false.

```python
def getEnableCssCustomProperties(self) -> bool
```

**Returns:** bool

### getEncodeEntityAsCode() {#getencodeentityascode}

Indicates whether the html character entities are replaced with decimal code. (e.g. "&amp;nbsp;" is replaced with "&amp;#160;"). The default value is false.

```python
def getEncodeEntityAsCode(self) -> bool
```

**Returns:** bool

### getEncoding() {#getencoding}

If not set,use Encoding.UTF8 as default enconding type.

```python
def getEncoding(self) -> Encoding
```

**Returns:** [Encoding](../../../asposecells.api/encoding/)

### getExcludeUnusedStyles() {#getexcludeunusedstyles}

Indicating whether excludes unused styles. For the generated html files, excluding unused styles can make the file size smaller without affecting the visual effects. So the default value of this property is true. If user needs to keep all styles in the workbook for the generated html(such as the scenario that user needs to restore the workbook from the generated html later), please set this property as false.

```python
def getExcludeUnusedStyles(self) -> bool
```

**Returns:** bool

### getExportActiveWorksheetOnly() {#getexportactiveworksheetonly}

Indicates if only exporting the active worksheet to html file. If true then only the active worksheet will be exported to html file; If false then the whole workbook will be exported to html file. The default value is false.

```python
def getExportActiveWorksheetOnly(self) -> bool
```

**Returns:** bool

### getExportArea() {#getexportarea}

Gets the exporting CellArea of current active Worksheet. If you set this attribute, the print area of current active Worksheet will be omitted. Only the specified area will be exported when saving the file to html.

```python
def getExportArea(self) -> CellArea
```

**Returns:** [CellArea](../../../asposecells.api/cellarea/)

### getExportBogusRowData() {#getexportbogusrowdata}

Indicating whether exporting bogus bottom row data. The default value is true.If you want to import the html or mht file to excel, please keep the default value.

```python
def getExportBogusRowData(self) -> bool
```

**Returns:** bool

### getExportCellCoordinate() {#getexportcellcoordinate}

Indicates whether exporting excel coordinate of nonblank cells when saving file to html. The default value is false. If you want to import the output html to excel, please keep the default value.

```python
def getExportCellCoordinate(self) -> bool
```

**Returns:** bool

### getExportCommentsType() {#getexportcommentstype}

Represents type of exporting comments to html files. See PrintCommentsType

```python
def getExportCommentsType(self) -> int
```

**Returns:** int

### getExportDataOptions() {#getexportdataoptions}

Indicating the rule of exporting html file data.The default value is All. See HtmlExportDataOptions

```python
def getExportDataOptions(self) -> int
```

**Returns:** int

### getExportDocumentProperties() {#getexportdocumentproperties}

Indicating whether exporting document properties.The default value is true.If you want to import the html or mht file to excel, please keep the default value.

```python
def getExportDocumentProperties(self) -> bool
```

**Returns:** bool

### getExportExtraHeadings() {#getexportextraheadings}

Indicates whether exporting extra headings when the length of text is longer than max display column. The default value is false. If you want to import the html file to excel, please keep the default value.

```python
def getExportExtraHeadings(self) -> bool
```

**Returns:** bool

### getExportFormula() {#getexportformula}

Indicates whether exporting formula when saving file to html. The default value is true. If you want to import the output html to excel, please keep the default value.

```python
def getExportFormula(self) -> bool
```

**Returns:** bool

### getExportFrameScriptsAndProperties() {#getexportframescriptsandproperties}

Indicating whether exporting frame scripts and document properties. The default value is true.If you want to import the html or mht file to excel, please keep the default value.

```python
def getExportFrameScriptsAndProperties(self) -> bool
```

**Returns:** bool

### getExportGridLines() {#getexportgridlines}

Indicating whether exporting the gridlines.The default value is false.

```python
def getExportGridLines(self) -> bool
```

**Returns:** bool

### getExportHeadings() {#getexportheadings}

:deprecated: Use HtmlSaveOptions.ExportRowColumnHeadings instead.

```python
def getExportHeadings(self) -> bool
```

**Returns:** bool

### getExportHiddenWorksheet() {#getexporthiddenworksheet}

Indicating if exporting the hidden worksheet content.The default value is true.

```python
def getExportHiddenWorksheet(self) -> bool
```

**Returns:** bool

### getExportImagesAsBase64() {#getexportimagesasbase64}

Specifies whether images are saved in Base64 format to HTML, MHTML or EPUB.

```python
def getExportImagesAsBase64(self) -> bool
```

**Returns:** bool

### getExportNamedRangeAnchors() {#getexportnamedrangeanchors}

Indicates whether to export anchor elements for named ranges when saving as HTML. Default value is true.

```python
def getExportNamedRangeAnchors(self) -> bool
```

**Returns:** bool

### getExportObjectListener() {#getexportobjectlistener}

:deprecated: Use HtmlSaveOptions.IStreamProvider property instead.

```python
def getExportObjectListener(self) -> IExportObjectListener
```

**Returns:** [IExportObjectListener](../../../asposecells.api/iexportobjectlistener/)

### getExportPageFooters() {#getexportpagefooters}

Indicates whether exporting page headers.

```python
def getExportPageFooters(self) -> bool
```

**Returns:** bool

### getExportPageHeaders() {#getexportpageheaders}

Indicates whether exporting page headers.

```python
def getExportPageHeaders(self) -> bool
```

**Returns:** bool

### getExportPrintAreaOnly() {#getexportprintareaonly}

Indicates if only exporting the print area to html file. The default value is false.

```python
def getExportPrintAreaOnly(self) -> bool
```

**Returns:** bool

### getExportRowColumnHeadings() {#getexportrowcolumnheadings}

Indicates whether exports sheet's row and column headings when saving to HTML files.

```python
def getExportRowColumnHeadings(self) -> bool
```

**Returns:** bool

### getExportSimilarBorderStyle() {#getexportsimilarborderstyle}

Indicating whether exporting the similar border style when the border style is not supported by browsers. If you want to import the html or mht file to excel, please keep the default value. The default value is false.

```python
def getExportSimilarBorderStyle(self) -> bool
```

**Returns:** bool

### getExportSingleTab() {#getexportsingletab}

Indicates whether exporting the single tab when the file only has one worksheet. The default value is false.

```python
def getExportSingleTab(self) -> bool
```

**Returns:** bool

### getExportWorkbookProperties() {#getexportworkbookproperties}

Indicating whether exporting workbook properties.The default value is true.If you want to import the html or mht file to excel, please keep the default value.

```python
def getExportWorkbookProperties(self) -> bool
```

**Returns:** bool

### getExportWorksheetCSSSeparately() {#getexportworksheetcssseparately}

Indicating whether export the worksheet css separately.The default value is false.

```python
def getExportWorksheetCSSSeparately(self) -> bool
```

**Returns:** bool

### getExportWorksheetProperties() {#getexportworksheetproperties}

Indicating whether exporting worksheet properties.The default value is true.If you want to import the html or mht file to excel, please keep the default value.

```python
def getExportWorksheetProperties(self) -> bool
```

**Returns:** bool

### getFilePathProvider() {#getfilepathprovider}

Gets the IFilePathProvider for exporting Worksheet to html separately.

```python
def getFilePathProvider(self) -> IFilePathProvider
```

**Returns:** [IFilePathProvider](../../../asposecells.api/ifilepathprovider/)

### getFormatDataIgnoreColumnWidth() {#getformatdataignorecolumnwidth}

Indicating whether show the whole formatted data of cell when overflowing the column. If true then ignore the column width and the whole data of cell will be exported. If false then the data will be exported same as Excel. The default value is false.

```python
def getFormatDataIgnoreColumnWidth(self) -> bool
```

**Returns:** bool

### getHiddenColDisplayType() {#gethiddencoldisplaytype}

Hidden column(the width of this column is 0) in excel,before save this into html format, if HtmlHiddenColDisplayType is "Remove",the hidden column would not been output, if the value is "Hidden", the column would been output,but was hidden,the default value is "Hidden" See HtmlHiddenColDisplayType

```python
def getHiddenColDisplayType(self) -> int
```

**Returns:** int

### getHiddenRowDisplayType() {#gethiddenrowdisplaytype}

Hidden row(the height of this row is 0) in excel,before save this into html format, if HtmlHiddenRowDisplayType is "Remove",the hidden row would not been output, if the value is "Hidden", the row would been output,but was hidden,the default value is "Hidden" See HtmlHiddenRowDisplayType

```python
def getHiddenRowDisplayType(self) -> int
```

**Returns:** int

### getHideOverflowWrappedText() {#gethideoverflowwrappedtext}

Indicates whether to hide overflow text when the cell format is set to wrap text. The default value is false

```python
def getHideOverflowWrappedText(self) -> bool
```

**Returns:** bool

### getHtmlCrossStringType() {#gethtmlcrossstringtype}

Indicates if a cross-cell string will be displayed in the same way as MS Excel when saving an Excel file in html format. By default the value is Default, so, for cross-cell strings, there is little difference between the html files created by Aspose.Cells and MS Excel. But the performance for creating large html files,setting the value to Cross would be several times faster than setting it to Default or Fit2Cell. See HtmlCrossType

```python
def getHtmlCrossStringType(self) -> int
```

**Returns:** int

### getHtmlVersion() {#gethtmlversion}

Specifies version of HTML standard that should be used when saving the HTML format. Default value is HtmlVersion.Default. See HtmlVersion

```python
def getHtmlVersion(self) -> int
```

**Returns:** int

### getIgnoreInvisibleShapes() {#getignoreinvisibleshapes}

Indicate whether exporting those not visible shapes

```python
def getIgnoreInvisibleShapes(self) -> bool
```

**Returns:** bool

### getImageOptions() {#getimageoptions}

Get the ImageOrPrintOptions object before exporting

```python
def getImageOptions(self) -> ImageOrPrintOptions
```

**Returns:** [ImageOrPrintOptions](../../../asposecells.api/imageorprintoptions/)

### getImageScalable() {#getimagescalable}

Indicates whether using scalable unit to describe the image width when using scalable unit to describe the column width. The default value is true.

```python
def getImageScalable(self) -> bool
```

**Returns:** bool

### getLayoutMode() {#getlayoutmode}

Gets the layout mode when saving to HTML. The default value is HtmlLayoutMode.NORMAL See HtmlLayoutMode

```python
def getLayoutMode(self) -> int
```

**Returns:** int

### getLinkTargetType() {#getlinktargettype}

Indicating the type of target attribute in &lt;a&gt; link. The default value is HtmlLinkTargetType.Parent. See HtmlLinkTargetType

```python
def getLinkTargetType(self) -> int
```

**Returns:** int

### getMergeEmptyTdForcely() {#getmergeemptytdforcely}

:deprecated: Use HtmlSaveOptions.MergeEmptyTdType instead.

```python
def getMergeEmptyTdForcely(self) -> bool
```

**Returns:** bool

### getMergeEmptyTdType() {#getmergeemptytdtype}

The option to merge contiguous empty cells(empty td elements) The default value is MergeEmptyTdType.Default. See MergeEmptyTdType

```python
def getMergeEmptyTdType(self) -> int
```

**Returns:** int

### getOfficeMathOutputMode() {#getofficemathoutputmode}

Indicates how OfficeMath objects are exported to HTML, Default value is Image. See HtmlOfficeMathOutputType

```python
def getOfficeMathOutputMode(self) -> int
```

**Returns:** int

### getPageTitle() {#getpagetitle}

The title of the html page. Only for saving to html stream.

```python
def getPageTitle(self) -> str
```

**Returns:** str

### getParseHtmlTagInCell() {#getparsehtmltagincell}

Indicates whether html tag(such as &lt;div&gt;&lt;/div&gt;) in cell should be parsed as cell value or preserved as it is. The default value is true.

```python
def getParseHtmlTagInCell(self) -> bool
```

**Returns:** bool

### getPresentationPreference() {#getpresentationpreference}

Indicating if html or mht file is presentation preference. The default value is false. if you want to get more beautiful presentation,please set the value to true.

```python
def getPresentationPreference(self) -> bool
```

**Returns:** bool

### getSaveAsSingleFile() {#getsaveassinglefile}

Indicates whether save the html as single file. The default value is false.

```python
def getSaveAsSingleFile(self) -> bool
```

**Returns:** bool

### getSheetSet() {#getsheetset}

Gets the sheets to render. Default is all visible sheets in the workbook: com.aspose.cells.SheetSet.getVisible().

```python
def getSheetSet(self) -> SheetSet
```

**Returns:** [SheetSet](../../../asposecells.api/sheetset/)

### getShowAllSheets() {#getshowallsheets}

Indicates whether showing all sheets when saving  as a single html file.

```python
def getShowAllSheets(self) -> bool
```

**Returns:** bool

### getSpaceMode() {#getspacemode}

Indicates how spaces are rendered in HTML output. This option is currently applied only to numeric formats (e.g. accounting format). The default value is HtmlSpaceMode.CSS. See HtmlSpaceMode

```python
def getSpaceMode(self) -> int
```

**Returns:** int

### getStreamProvider() {#getstreamprovider}

Gets the IStreamProvider for exporting objects.

```python
def getStreamProvider(self) -> IStreamProvider
```

**Returns:** [IStreamProvider](../../../asposecells.api/istreamprovider/)

### getTableCssId() {#gettablecssid}

Gets the prefix of the type css name such as tr,col,td and so on, they are contained in the table element which has the specific TableCssId attribute. The default value is "".

```python
def getTableCssId(self) -> str
```

**Returns:** str

### getWidthScalable() {#getwidthscalable}

Indicates whether exporting column width in unit of scale to html. The default value is false.

```python
def getWidthScalable(self) -> bool
```

**Returns:** bool

### getWorksheetScalable() {#getworksheetscalable}

Indicates if zooming in or out the html via worksheet zoom level when saving file to html, the default value is false.

```python
def getWorksheetScalable(self) -> bool
```

**Returns:** bool

### isBorderCollapsed() {#isbordercollapsed}

Indicates whether the table borders are collapsed. The default value is true.

```python
def isBorderCollapsed(self) -> bool
```

**Returns:** bool

### isExpImageToTempDir() {#isexpimagetotempdir}

Indicates whether exporting image files to temp directory. Only for saving to html stream.

```python
def isExpImageToTempDir(self) -> bool
```

**Returns:** bool

### isExportComments() {#isexportcomments}

Indicates if exporting comments when saving file to html, the default value is false.

```python
def isExportComments(self) -> bool
```

**Returns:** bool

### isFullPathLink() {#isfullpathlink}

Indicating whether using full path link in sheet00x.htm,filelist.xml and tabstrip.htm. The default value is false.

```python
def isFullPathLink(self) -> bool
```

**Returns:** bool

### isIECompatible() {#isiecompatible}

Indicating whether the output HTML is compatible with IE browser. The defalut value is false

```python
def isIECompatible(self) -> bool
```

**Returns:** bool

### isJsBrowserCompatible() {#isjsbrowsercompatible}

Indicates whether JavaScript is compatible with browsers that do not support JavaScript. The default value is true.

```python
def isJsBrowserCompatible(self) -> bool
```

**Returns:** bool

### isMobileCompatible() {#ismobilecompatible}

Indicates whether the output HTML is compatible with mobile devices. The default value is false.

```python
def isMobileCompatible(self) -> bool
```

**Returns:** bool

### setAddGenericFont(bool) {#setaddgenericfont}

Indicates whether to add a generic font to CSS font-family. The default value is true

```python
def setAddGenericFont(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setAddTooltipText(bool) {#setaddtooltiptext}

Indicates whether adding tooltip text when the data can't be fully displayed. The default value is false.

```python
def setAddTooltipText(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setAttachedFilesDirectory(str) {#setattachedfilesdirectory}

The directory that the attached files will be saved to. Only for saving to html stream.

```python
def setAttachedFilesDirectory(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setAttachedFilesUrlPrefix(str) {#setattachedfilesurlprefix}

Specify the Url prefix of attached files such as image in the html file. Only for saving to html stream.

```python
def setAttachedFilesUrlPrefix(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setBorderCollapsed(bool) {#setbordercollapsed}

Indicates whether the table borders are collapsed. The default value is true.

```python
def setBorderCollapsed(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setCalculateFormula(bool) {#setcalculateformula}

Indicates whether to calculate formulas before saving html file.

```python
def setCalculateFormula(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setCellCssPrefix(str) {#setcellcssprefix}

Sets the prefix of the css name,the default value is "".

```python
def setCellCssPrefix(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setCellNameAttribute(str) {#setcellnameattribute}

Specifies the attribute that indicates the CellName to be written. (e.g. If the value is "id", then for cell "A1", the output will be:&lt;td id='A1'&gt;). The default value is null.

```python
def setCellNameAttribute(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setCssStyles(str) {#setcssstyles}

Sets the additional css styles for the formatter. Only works when HtmlSaveOptions.getSaveAsSingleFile() is True.

```python
def setCssStyles(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setDataBarRenderMode(int) {#setdatabarrendermode}

Represents the mode of how to render DataBar when converting Excel files to html files. Default value is DataBarRenderMode.BACKGROUND_COLOR. See DataBarRenderMode

```python
def setDataBarRenderMode(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setDefaultFontName(str) {#setdefaultfontname}

Specify the default font name for exporting html, the default font will be used  when the font of style is not existing, If this property is null, Aspose.Cells will use universal font which have the same family with the original font, the default value is null.

```python
def setDefaultFontName(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setDisableCss(bool) {#setdisablecss}

Indicates whether only inline styles are applied, without relying on CSS. The default value is false.

```python
def setDisableCss(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setDisableDownlevelRevealedComments(bool) {#setdisabledownlevelrevealedcomments}

Indicates if disable Downlevel-revealed conditional comments when exporting file to html, the default value is false.

```python
def setDisableDownlevelRevealedComments(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setEmbeddedFontType(int) {#setembeddedfonttype}

Sets the type of embedding font file into html file. Default value is HtmlEmbeddedFontType.NONE which indicates that no font will be embedded in html. See HtmlEmbeddedFontType

```python
def setEmbeddedFontType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setEnableCssCustomProperties(bool) {#setenablecsscustomproperties}

Optimize the output of html by using CSS custom properties. For example, for the scenario that there are multiple occurrences for one base64 image, with custom property the image data only needs to be saved once so the performance of the resultant html can be improved. The default value is false.

```python
def setEnableCssCustomProperties(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setEncodeEntityAsCode(bool) {#setencodeentityascode}

Indicates whether the html character entities are replaced with decimal code. (e.g. "&amp;nbsp;" is replaced with "&amp;#160;"). The default value is false.

```python
def setEncodeEntityAsCode(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setEncoding(Encoding) {#setencoding}

If not set,use Encoding.UTF8 as default enconding type.

```python
def setEncoding(self, value : Encoding) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Encoding |  |

**Returns:** None

### setExcludeUnusedStyles(bool) {#setexcludeunusedstyles}

Indicating whether excludes unused styles. For the generated html files, excluding unused styles can make the file size smaller without affecting the visual effects. So the default value of this property is true. If user needs to keep all styles in the workbook for the generated html(such as the scenario that user needs to restore the workbook from the generated html later), please set this property as false.

```python
def setExcludeUnusedStyles(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setExpImageToTempDir(bool) {#setexpimagetotempdir}

Indicates whether exporting image files to temp directory. Only for saving to html stream.

```python
def setExpImageToTempDir(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setExportActiveWorksheetOnly(bool) {#setexportactiveworksheetonly}

Indicates if only exporting the active worksheet to html file. If true then only the active worksheet will be exported to html file; If false then the whole workbook will be exported to html file. The default value is false.

```python
def setExportActiveWorksheetOnly(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setExportArea(CellArea) {#setexportarea}

Sets the exporting CellArea of current active Worksheet. If you set this attribute, the print area of current active Worksheet will be omitted. Only the specified area will be exported when saving the file to html.

```python
def setExportArea(self, value : CellArea) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CellArea |  |

**Returns:** None

### setExportBogusRowData(bool) {#setexportbogusrowdata}

Indicating whether exporting bogus bottom row data. The default value is true.If you want to import the html or mht file to excel, please keep the default value.

```python
def setExportBogusRowData(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setExportCellCoordinate(bool) {#setexportcellcoordinate}

Indicates whether exporting excel coordinate of nonblank cells when saving file to html. The default value is false. If you want to import the output html to excel, please keep the default value.

```python
def setExportCellCoordinate(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setExportComments(bool) {#setexportcomments}

Indicates if exporting comments when saving file to html, the default value is false.

```python
def setExportComments(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setExportCommentsType(int) {#setexportcommentstype}

Represents type of exporting comments to html files. See PrintCommentsType

```python
def setExportCommentsType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setExportDataOptions(int) {#setexportdataoptions}

Indicating the rule of exporting html file data.The default value is All. See HtmlExportDataOptions

```python
def setExportDataOptions(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setExportDocumentProperties(bool) {#setexportdocumentproperties}

Indicating whether exporting document properties.The default value is true.If you want to import the html or mht file to excel, please keep the default value.

```python
def setExportDocumentProperties(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setExportExtraHeadings(bool) {#setexportextraheadings}

Indicates whether exporting extra headings when the length of text is longer than max display column. The default value is false. If you want to import the html file to excel, please keep the default value.

```python
def setExportExtraHeadings(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setExportFormula(bool) {#setexportformula}

Indicates whether exporting formula when saving file to html. The default value is true. If you want to import the output html to excel, please keep the default value.

```python
def setExportFormula(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setExportFrameScriptsAndProperties(bool) {#setexportframescriptsandproperties}

Indicating whether exporting frame scripts and document properties. The default value is true.If you want to import the html or mht file to excel, please keep the default value.

```python
def setExportFrameScriptsAndProperties(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setExportGridLines(bool) {#setexportgridlines}

Indicating whether exporting the gridlines.The default value is false.

```python
def setExportGridLines(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setExportHeadings(bool) {#setexportheadings}

:deprecated: Use HtmlSaveOptions.ExportRowColumnHeadings instead.

```python
def setExportHeadings(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setExportHiddenWorksheet(bool) {#setexporthiddenworksheet}

Indicating if exporting the hidden worksheet content.The default value is true.

```python
def setExportHiddenWorksheet(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setExportImagesAsBase64(bool) {#setexportimagesasbase64}

Specifies whether images are saved in Base64 format to HTML, MHTML or EPUB.

```python
def setExportImagesAsBase64(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setExportNamedRangeAnchors(bool) {#setexportnamedrangeanchors}

Indicates whether to export anchor elements for named ranges when saving as HTML. Default value is true.

```python
def setExportNamedRangeAnchors(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setExportObjectListener(IExportObjectListener) {#setexportobjectlistener}

:deprecated: Use HtmlSaveOptions.IStreamProvider property instead.

```python
def setExportObjectListener(self, value : IExportObjectListener) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IExportObjectListener |  |

**Returns:** None

### setExportPageFooters(bool) {#setexportpagefooters}

Indicates whether exporting page headers.

```python
def setExportPageFooters(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setExportPageHeaders(bool) {#setexportpageheaders}

Indicates whether exporting page headers.

```python
def setExportPageHeaders(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setExportPrintAreaOnly(bool) {#setexportprintareaonly}

Indicates if only exporting the print area to html file. The default value is false.

```python
def setExportPrintAreaOnly(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setExportRowColumnHeadings(bool) {#setexportrowcolumnheadings}

Indicates whether exports sheet's row and column headings when saving to HTML files.

```python
def setExportRowColumnHeadings(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setExportSimilarBorderStyle(bool) {#setexportsimilarborderstyle}

Indicating whether exporting the similar border style when the border style is not supported by browsers. If you want to import the html or mht file to excel, please keep the default value. The default value is false.

```python
def setExportSimilarBorderStyle(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setExportSingleTab(bool) {#setexportsingletab}

Indicates whether exporting the single tab when the file only has one worksheet. The default value is false.

```python
def setExportSingleTab(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setExportWorkbookProperties(bool) {#setexportworkbookproperties}

Indicating whether exporting workbook properties.The default value is true.If you want to import the html or mht file to excel, please keep the default value.

```python
def setExportWorkbookProperties(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setExportWorksheetCSSSeparately(bool) {#setexportworksheetcssseparately}

Indicating whether export the worksheet css separately.The default value is false.

```python
def setExportWorksheetCSSSeparately(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setExportWorksheetProperties(bool) {#setexportworksheetproperties}

Indicating whether exporting worksheet properties.The default value is true.If you want to import the html or mht file to excel, please keep the default value.

```python
def setExportWorksheetProperties(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setFilePathProvider(IFilePathProvider) {#setfilepathprovider}

Sets the IFilePathProvider for exporting Worksheet to html separately.

```python
def setFilePathProvider(self, value : IFilePathProvider) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IFilePathProvider |  |

**Returns:** None

### setFormatDataIgnoreColumnWidth(bool) {#setformatdataignorecolumnwidth}

Indicating whether show the whole formatted data of cell when overflowing the column. If true then ignore the column width and the whole data of cell will be exported. If false then the data will be exported same as Excel. The default value is false.

```python
def setFormatDataIgnoreColumnWidth(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setFullPathLink(bool) {#setfullpathlink}

Indicating whether using full path link in sheet00x.htm,filelist.xml and tabstrip.htm. The default value is false.

```python
def setFullPathLink(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setHiddenColDisplayType(int) {#sethiddencoldisplaytype}

Hidden column(the width of this column is 0) in excel,before save this into html format, if HtmlHiddenColDisplayType is "Remove",the hidden column would not been output, if the value is "Hidden", the column would been output,but was hidden,the default value is "Hidden" See HtmlHiddenColDisplayType

```python
def setHiddenColDisplayType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setHiddenRowDisplayType(int) {#sethiddenrowdisplaytype}

Hidden row(the height of this row is 0) in excel,before save this into html format, if HtmlHiddenRowDisplayType is "Remove",the hidden row would not been output, if the value is "Hidden", the row would been output,but was hidden,the default value is "Hidden" See HtmlHiddenRowDisplayType

```python
def setHiddenRowDisplayType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setHideOverflowWrappedText(bool) {#sethideoverflowwrappedtext}

Indicates whether to hide overflow text when the cell format is set to wrap text. The default value is false

```python
def setHideOverflowWrappedText(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setHtmlCrossStringType(int) {#sethtmlcrossstringtype}

Indicates if a cross-cell string will be displayed in the same way as MS Excel when saving an Excel file in html format. By default the value is Default, so, for cross-cell strings, there is little difference between the html files created by Aspose.Cells and MS Excel. But the performance for creating large html files,setting the value to Cross would be several times faster than setting it to Default or Fit2Cell. See HtmlCrossType

```python
def setHtmlCrossStringType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setHtmlVersion(int) {#sethtmlversion}

Specifies version of HTML standard that should be used when saving the HTML format. Default value is HtmlVersion.Default. See HtmlVersion

```python
def setHtmlVersion(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setIECompatible(bool) {#setiecompatible}

Indicating whether the output HTML is compatible with IE browser. The defalut value is false

```python
def setIECompatible(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setIgnoreInvisibleShapes(bool) {#setignoreinvisibleshapes}

Indicate whether exporting those not visible shapes

```python
def setIgnoreInvisibleShapes(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setImageScalable(bool) {#setimagescalable}

Indicates whether using scalable unit to describe the image width when using scalable unit to describe the column width. The default value is true.

```python
def setImageScalable(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setJsBrowserCompatible(bool) {#setjsbrowsercompatible}

Indicates whether JavaScript is compatible with browsers that do not support JavaScript. The default value is true.

```python
def setJsBrowserCompatible(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setLayoutMode(int) {#setlayoutmode}

Sets the layout mode when saving to HTML. The default value is HtmlLayoutMode.NORMAL See HtmlLayoutMode

```python
def setLayoutMode(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setLinkTargetType(int) {#setlinktargettype}

Indicating the type of target attribute in &lt;a&gt; link. The default value is HtmlLinkTargetType.Parent. See HtmlLinkTargetType

```python
def setLinkTargetType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setMergeEmptyTdForcely(bool) {#setmergeemptytdforcely}

:deprecated: Use HtmlSaveOptions.MergeEmptyTdType instead.

```python
def setMergeEmptyTdForcely(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setMergeEmptyTdType(int) {#setmergeemptytdtype}

The option to merge contiguous empty cells(empty td elements) The default value is MergeEmptyTdType.Default. See MergeEmptyTdType

```python
def setMergeEmptyTdType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setMobileCompatible(bool) {#setmobilecompatible}

Indicates whether the output HTML is compatible with mobile devices. The default value is false.

```python
def setMobileCompatible(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setOfficeMathOutputMode(int) {#setofficemathoutputmode}

Indicates how OfficeMath objects are exported to HTML, Default value is Image. See HtmlOfficeMathOutputType

```python
def setOfficeMathOutputMode(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setPageTitle(str) {#setpagetitle}

The title of the html page. Only for saving to html stream.

```python
def setPageTitle(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setParseHtmlTagInCell(bool) {#setparsehtmltagincell}

Indicates whether html tag(such as &lt;div&gt;&lt;/div&gt;) in cell should be parsed as cell value or preserved as it is. The default value is true.

```python
def setParseHtmlTagInCell(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setPresentationPreference(bool) {#setpresentationpreference}

Indicating if html or mht file is presentation preference. The default value is false. if you want to get more beautiful presentation,please set the value to true.

```python
def setPresentationPreference(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setSaveAsSingleFile(bool) {#setsaveassinglefile}

Indicates whether save the html as single file. The default value is false.

```python
def setSaveAsSingleFile(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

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

### setShowAllSheets(bool) {#setshowallsheets}

Indicates whether showing all sheets when saving  as a single html file.

```python
def setShowAllSheets(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setSpaceMode(int) {#setspacemode}

Indicates how spaces are rendered in HTML output. This option is currently applied only to numeric formats (e.g. accounting format). The default value is HtmlSpaceMode.CSS. See HtmlSpaceMode

```python
def setSpaceMode(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setStreamProvider(IStreamProvider) {#setstreamprovider}

Sets the IStreamProvider for exporting objects.

```python
def setStreamProvider(self, value : IStreamProvider) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IStreamProvider |  |

**Returns:** None

### setTableCssId(str) {#settablecssid}

Sets the prefix of the type css name such as tr,col,td and so on, they are contained in the table element which has the specific TableCssId attribute. The default value is "".

```python
def setTableCssId(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setWidthScalable(bool) {#setwidthscalable}

Indicates whether exporting column width in unit of scale to html. The default value is false.

```python
def setWidthScalable(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setWorksheetScalable(bool) {#setworksheetscalable}

Indicates if zooming in or out the html via worksheet zoom level when saving file to html, the default value is false.

```python
def setWorksheetScalable(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### See Also

* class [SaveOptions](../saveoptions/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

