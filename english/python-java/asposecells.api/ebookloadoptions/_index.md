---
title: "EbookLoadOptions Class"
linktitle: "EbookLoadOptions"
articleTitle: "EbookLoadOptions"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.EbookLoadOptions class. Represents options when importing an ebook file."
type: docs
weight: 2110
url: "/python-java/asposecells.api/ebookloadoptions/"
keywords: "EbookLoadOptions, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## EbookLoadOptions class

Represents options when importing an ebook file.

```python
class EbookLoadOptions : HtmlLoadOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [EbookLoadOptions](#constructor)() | Initializes a new instance of the EbookLoadOptions class. |
| [EbookLoadOptions](#constructor_1)(int) | Initializes a new instance of the EbookLoadOptions class. |

## Methods

| Name | Description |
| --- | --- |
| [getAttachedFilesDirectory](../../asposecells.api/htmlloadoptions/#getattachedfilesdirectory)() | :deprecated: Use HtmlLoadOptions.StreamProvider property instead. |
| [getAutoFilter](../../asposecells.api/loadoptions/#getautofilter)() | Indicates whether auto filtering the data when loading the files. |
| [getAutoFitColsAndRows](../../asposecells.api/htmlloadoptions/#getautofitcolsandrows)() | Indicates whether auto-fit columns and rows. The default value is false. |
| [getAutoFitterOptions](../../asposecells.api/loadoptions/#getautofitteroptions)() | Gets the auto fitter options |
| [getCheckDataValid](../../asposecells.api/loadoptions/#getcheckdatavalid)() | Check whether data is valid in the template file. |
| [getCheckExcelRestriction](../../asposecells.api/loadoptions/#getcheckexcelrestriction)() | Whether check restriction of excel file when user modify cells related objects. For example, excel does not allow inputting string value longer than 32K. When you input a value longer than 32K such as by Cell.PutValue(string), if this property is true, you will get an Exception. If this property is false, we will accept your input string value as the cell's value so that later you can output the complete string value for other file formats such as CSV. However, if you have set such kind of value that is invalid for excel file format, you should not save the workbook as excel file format later. Otherwise there may be unexpected error for the generated excel file. |
| [getConvertDateTimeData](../../asposecells.api/abstracttextloadoptions/#getconvertdatetimedata)() | Gets a value that indicates whether the string in text file is converted to date data. Default value is true. |
| [getConvertFormulasData](../../asposecells.api/htmlloadoptions/#getconvertformulasdata)() | :deprecated: Use HtmlLoadOptions.HasFormula property instead. |
| [getConvertNumericData](../../asposecells.api/abstracttextloadoptions/#getconvertnumericdata)() | Gets a value that indicates whether the string in text file is converted to numeric data. Default value is true. |
| [getDefaultStyleSettings](../../asposecells.api/loadoptions/#getdefaultstylesettings)() | Gets the default style settings for initializing styles of the workbook |
| [getDeleteRedundantSpaces](../../asposecells.api/htmlloadoptions/#getdeleteredundantspaces)() | Indicates whether delete redundant spaces when the text wraps lines using &lt;br&gt; tag. The default value is false. |
| [getDetectLaTeX](../../asposecells.api/htmlloadoptions/#getdetectlatex)() | Indicates whether to detect LaTeX formula in the HTML file. The default value is false. |
| [getEncoding](../../asposecells.api/abstracttextloadoptions/#getencoding)() | Gets the default encoding. Only applies for csv file. |
| [getFontConfigs](../../asposecells.api/loadoptions/#getfontconfigs)() | Gets individual font configs. Only works for the Workbook which uses this LoadOptions to load. |
| [getHyperlinkLoadMode](../../asposecells.api/htmlloadoptions/#gethyperlinkloadmode)() | Specifies how hyperlinks are loaded when loading HTML. See HyperlinkLoadMode |
| [getIgnoreNotPrinted](../../asposecells.api/loadoptions/#getignorenotprinted)() | Ignore the data which are not printed if directly printing the file |
| [getIgnoreUselessShapes](../../asposecells.api/loadoptions/#getignoreuselessshapes)() | Indicates whether ignoring useless shapes. |
| [getInterruptMonitor](../../asposecells.api/loadoptions/#getinterruptmonitor)() | Gets the interrupt monitor. |
| [getKeepPrecision](../../asposecells.api/abstracttextloadoptions/#getkeepprecision)() | Indicates whether not parsing a string value if the length is 15. |
| [getKeepUnparsedData](../../asposecells.api/loadoptions/#getkeepunparseddata)() | Whether keep the unparsed data in memory for the Workbook when it is loaded from template file. Default is true. |
| [getLanguageCode](../../asposecells.api/loadoptions/#getlanguagecode)() | Gets the user interface language of the Workbook version based on CountryCode that has saved the file. See CountryCode |
| [getLightCellsDataHandler](../../asposecells.api/loadoptions/#getlightcellsdatahandler)() | The data handler for processing cells data when reading template file. |
| [getLoadFilter](../../asposecells.api/loadoptions/#getloadfilter)() | The filter to denote how to load data. |
| [getLoadFormat](../../asposecells.api/loadoptions/#getloadformat)() | Gets the load format. See LoadFormat |
| [getLoadFormulas](../../asposecells.api/htmlloadoptions/#getloadformulas)() | Indicates whether importing formulas if the original html file contains formulas |
| [getLoadStyleStrategy](../../asposecells.api/abstracttextloadoptions/#getloadstylestrategy)() | Indicates the strategy to apply style for parsed values when converting string value to number or datetime. See TxtLoadStyleStrategy |
| [getLocale](../../asposecells.api/loadoptions/#getlocale)() | Gets the regional settings used for the Workbook that will be loaded. |
| [getMemorySetting](../../asposecells.api/loadoptions/#getmemorysetting)() | Gets the memory mode for loaded workbook. See MemorySetting |
| [getParagrahLayoutMode](../../asposecells.api/htmlloadoptions/#getparagrahlayoutmode)() | :deprecated: Use HtmlLoadOptions.ParagraphLayoutMode property instead. |
| [getParagraphLayoutMode](../../asposecells.api/htmlloadoptions/#getparagraphlayoutmode)() | Specifies how HTML &lt;p&gt; elements are rendered when loading HTML. The default value is HtmlParagraphLayoutMode.NORMAL. See HtmlParagraphLayoutMode |
| [getParsingFormulaOnOpen](../../asposecells.api/loadoptions/#getparsingformulaonopen)() | Indicates whether parsing the formula when reading the file. |
| [getParsingPivotCachedRecords](../../asposecells.api/loadoptions/#getparsingpivotcachedrecords)() | Indicates whether parsing pivot cached records when loading the file. The default value is false. |
| [getPassword](../../asposecells.api/loadoptions/#getpassword)() | Gets the password of the workbook. |
| [getPreservePaddingSpacesInFormula](../../asposecells.api/loadoptions/#getpreservepaddingspacesinformula)() | Indicates whether preserve those spaces and line breaks that are padded between formula tokens while getting and setting formulas. Default value is false. |
| [getProgId](../../asposecells.api/htmlloadoptions/#getprogid)() | Gets the program id of creating the file. Only for MHT files. |
| [getRegion](../../asposecells.api/loadoptions/#getregion)() | Gets the regional settings used for the Workbook that will be loaded. See CountryCode |
| [getStandardFont](../../asposecells.api/loadoptions/#getstandardfont)() | :deprecated: Use DefaultStyleSettings.FontName property instead. |
| [getStandardFontSize](../../asposecells.api/loadoptions/#getstandardfontsize)() | :deprecated: Use DefaultStyleSettings.FontSize property instead. |
| [getStreamProvider](../../asposecells.api/htmlloadoptions/#getstreamprovider)() | Gets the StreamProviderImportHtmlFile for importing objects. |
| [getSupportDivTag](../../asposecells.api/htmlloadoptions/#getsupportdivtag)() | Indicates whether support the layout of &lt;div&gt; tag when the html file contains it. The default value is false. |
| [getTableLoadOptions](../../asposecells.api/htmlloadoptions/#gettableloadoptions)() | Get the HtmlTableLoadOptionCollection instance |
| [getWarningCallback](../../asposecells.api/loadoptions/#getwarningcallback)() | Gets warning callback. |
| [hasFormula](../../asposecells.api/htmlloadoptions/#hasformula)() | Indicates whether the text is formula if it starts with "=". |
| [setAttachedFilesDirectory](../../asposecells.api/htmlloadoptions/#setattachedfilesdirectory)(str) | :deprecated: Use HtmlLoadOptions.StreamProvider property instead. |
| [setAutoFilter](../../asposecells.api/loadoptions/#setautofilter)(bool) | Indicates whether auto filtering the data when loading the files. |
| [setAutoFitColsAndRows](../../asposecells.api/htmlloadoptions/#setautofitcolsandrows)(bool) | Indicates whether auto-fit columns and rows. The default value is false. |
| [setAutoFitterOptions](../../asposecells.api/loadoptions/#setautofitteroptions)(AutoFitterOptions) | Sets the auto fitter options |
| [setCheckDataValid](../../asposecells.api/loadoptions/#setcheckdatavalid)(bool) | Check whether data is valid in the template file. |
| [setCheckExcelRestriction](../../asposecells.api/loadoptions/#setcheckexcelrestriction)(bool) | Whether check restriction of excel file when user modify cells related objects. For example, excel does not allow inputting string value longer than 32K. When you input a value longer than 32K such as by Cell.PutValue(string), if this property is true, you will get an Exception. If this property is false, we will accept your input string value as the cell's value so that later you can output the complete string value for other file formats such as CSV. However, if you have set such kind of value that is invalid for excel file format, you should not save the workbook as excel file format later. Otherwise there may be unexpected error for the generated excel file. |
| [setConvertDateTimeData](../../asposecells.api/abstracttextloadoptions/#setconvertdatetimedata)(bool) | Sets a value that indicates whether the string in text file is converted to date data. Default value is true. |
| [setConvertFormulasData](../../asposecells.api/htmlloadoptions/#setconvertformulasdata)(bool) | :deprecated: Use HtmlLoadOptions.HasFormula property instead. |
| [setConvertNumericData](../../asposecells.api/abstracttextloadoptions/#setconvertnumericdata)(bool) | Sets a value that indicates whether the string in text file is converted to numeric data. Default value is true. |
| [setDeleteRedundantSpaces](../../asposecells.api/htmlloadoptions/#setdeleteredundantspaces)(bool) | Indicates whether delete redundant spaces when the text wraps lines using &lt;br&gt; tag. The default value is false. |
| [setDetectLaTeX](../../asposecells.api/htmlloadoptions/#setdetectlatex)(bool) | Indicates whether to detect LaTeX formula in the HTML file. The default value is false. |
| [setEncoding](../../asposecells.api/abstracttextloadoptions/#setencoding)(Encoding) | Sets the default encoding. Only applies for csv file. |
| [setFontConfigs](../../asposecells.api/loadoptions/#setfontconfigs)(IndividualFontConfigs) | Sets individual font configs. Only works for the Workbook which uses this LoadOptions to load. |
| [setHasFormula](../../asposecells.api/htmlloadoptions/#sethasformula)(bool) | Indicates whether the text is formula if it starts with "=". |
| [setHyperlinkLoadMode](../../asposecells.api/htmlloadoptions/#sethyperlinkloadmode)(int) | Specifies how hyperlinks are loaded when loading HTML. See HyperlinkLoadMode |
| [setIgnoreNotPrinted](../../asposecells.api/loadoptions/#setignorenotprinted)(bool) | Ignore the data which are not printed if directly printing the file |
| [setIgnoreUselessShapes](../../asposecells.api/loadoptions/#setignoreuselessshapes)(bool) | Indicates whether ignoring useless shapes. |
| [setInterruptMonitor](../../asposecells.api/loadoptions/#setinterruptmonitor)(AbstractInterruptMonitor) | Sets the interrupt monitor. |
| [setKeepPrecision](../../asposecells.api/abstracttextloadoptions/#setkeepprecision)(bool) | Indicates whether not parsing a string value if the length is 15. |
| [setKeepUnparsedData](../../asposecells.api/loadoptions/#setkeepunparseddata)(bool) | Whether keep the unparsed data in memory for the Workbook when it is loaded from template file. Default is true. |
| [setLanguageCode](../../asposecells.api/loadoptions/#setlanguagecode)(int) | Sets the user interface language of the Workbook version based on CountryCode that has saved the file. See CountryCode |
| [setLightCellsDataHandler](../../asposecells.api/loadoptions/#setlightcellsdatahandler)(LightCellsDataHandler) | The data handler for processing cells data when reading template file. |
| [setLoadFilter](../../asposecells.api/loadoptions/#setloadfilter)(LoadFilter) | The filter to denote how to load data. |
| [setLoadFormulas](../../asposecells.api/htmlloadoptions/#setloadformulas)(bool) | Indicates whether importing formulas if the original html file contains formulas |
| [setLoadStyleStrategy](../../asposecells.api/abstracttextloadoptions/#setloadstylestrategy)(int) | Indicates the strategy to apply style for parsed values when converting string value to number or datetime. See TxtLoadStyleStrategy |
| [setLocale](../../asposecells.api/loadoptions/#setlocale)(Locale) | Sets the regional settings used for the Workbook that will be loaded. |
| [setMemorySetting](../../asposecells.api/loadoptions/#setmemorysetting)(int) | Sets the memory mode for loaded workbook. See MemorySetting |
| [setPaperSize](../../asposecells.api/loadoptions/#setpapersize)(int) | Sets the default print paper size from default printer's setting. |
| [setParagrahLayoutMode](../../asposecells.api/htmlloadoptions/#setparagrahlayoutmode)(int) | :deprecated: Use HtmlLoadOptions.ParagraphLayoutMode property instead. |
| [setParagraphLayoutMode](../../asposecells.api/htmlloadoptions/#setparagraphlayoutmode)(int) | Specifies how HTML &lt;p&gt; elements are rendered when loading HTML. The default value is HtmlParagraphLayoutMode.NORMAL. See HtmlParagraphLayoutMode |
| [setParsingFormulaOnOpen](../../asposecells.api/loadoptions/#setparsingformulaonopen)(bool) | Indicates whether parsing the formula when reading the file. |
| [setParsingPivotCachedRecords](../../asposecells.api/loadoptions/#setparsingpivotcachedrecords)(bool) | Indicates whether parsing pivot cached records when loading the file. The default value is false. |
| [setPassword](../../asposecells.api/loadoptions/#setpassword)(str) | Sets the password of the workbook. |
| [setPreservePaddingSpacesInFormula](../../asposecells.api/loadoptions/#setpreservepaddingspacesinformula)(bool) | Indicates whether preserve those spaces and line breaks that are padded between formula tokens while getting and setting formulas. Default value is false. |
| [setRegion](../../asposecells.api/loadoptions/#setregion)(int) | Sets the regional settings used for the Workbook that will be loaded. See CountryCode |
| [setStandardFont](../../asposecells.api/loadoptions/#setstandardfont)(str) | :deprecated: Use DefaultStyleSettings.FontName property instead. |
| [setStandardFontSize](../../asposecells.api/loadoptions/#setstandardfontsize)(float) | :deprecated: Use DefaultStyleSettings.FontSize property instead. |
| [setStreamProvider](../../asposecells.api/htmlloadoptions/#setstreamprovider)(IStreamProvider) | Sets the StreamProviderImportHtmlFile for importing objects. |
| [setSupportDivTag](../../asposecells.api/htmlloadoptions/#setsupportdivtag)(bool) | Indicates whether support the layout of &lt;div&gt; tag when the html file contains it. The default value is false. |
| [setWarningCallback](../../asposecells.api/loadoptions/#setwarningcallback)(IWarningCallback) | Sets warning callback. |

### EbookLoadOptions() {#constructor}

Initializes a new instance of the EbookLoadOptions class.

### EbookLoadOptions(int) {#constructor_1}

Initializes a new instance of the EbookLoadOptions class.

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### See Also

* class [HtmlLoadOptions](../htmlloadoptions/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

