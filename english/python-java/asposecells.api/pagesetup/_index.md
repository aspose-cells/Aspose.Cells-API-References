---
title: "PageSetup Class"
linktitle: "PageSetup"
articleTitle: "PageSetup"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.PageSetup class. Encapsulates the object that represents the page setup description. The PageSetup object contains all page setup options."
type: docs
weight: 4660
url: "/python-java/asposecells.api/pagesetup/"
keywords: "PageSetup, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## PageSetup class

Encapsulates the object that represents the page setup description. The PageSetup object contains all page setup options.

```python
class PageSetup
```

## Methods

| Name | Description |
| --- | --- |
| [clearHeaderFooter](#clearheaderfooter)() | Clears header and footer setting. |
| [copy](#copy)(PageSetup, CopyOptions) | Copies the setting of the page setup. |
| [customPaperSize](#custompapersize)(float, float) | Sets the custom paper size, in unit of inches. |
| [getBlackAndWhite](#getblackandwhite)() | Represents if elements of the document will be printed in black and white. |
| [getBottomMargin](#getbottommargin)() | Represents the size of the bottom margin, in unit of centimeters. |
| [getBottomMarginInch](#getbottommargininch)() | Represents the size of the bottom margin, in unit of inches. |
| [getCenterHorizontally](#getcenterhorizontally)() | Represent if the sheet is printed centered horizontally. |
| [getCenterVertically](#getcentervertically)() | Represent if the sheet is printed centered vertically. |
| [getCommands](#getcommands)(str) | Gets all commands of header or footer. |
| [getEvenFooter](#getevenfooter)(int) | Gets a script formatting the even footer of an Excel file. |
| [getEvenHeader](#getevenheader)(int) | Gets a script formatting the even header of an Excel file. |
| [getFirstPageFooter](#getfirstpagefooter)(int) | Gets a script formatting the first page footer of an Excel file. |
| [getFirstPageHeader](#getfirstpageheader)(int) | Gets a script formatting the first page header of an Excel file. |
| [getFirstPageNumber](#getfirstpagenumber)() | Represents the first page number that will be used when this sheet is printed. |
| [getFitToPagesTall](#getfittopagestall)() | Represents the number of pages tall the worksheet will be scaled to when it's printed. The default value is 1. |
| [getFitToPagesWide](#getfittopageswide)() | Represents the number of pages wide the worksheet will be scaled to when it's printed. The default value is 1. |
| [getFooter](#getfooter)(int) | Gets a script formatting the footer of an Excel file. |
| [getFooterMargin](#getfootermargin)() | Represents the distance from the bottom of the page to the footer, in unit of centimeters. |
| [getFooterMarginInch](#getfootermargininch)() | Represents the distance from the bottom of the page to the footer, in unit of inches. |
| [getHeader](#getheader)(int) | Gets a script formatting the header of an Excel file. |
| [getHeaderMargin](#getheadermargin)() | Represents the distance from the top of the page to the header, in unit of centimeters. |
| [getHeaderMarginInch](#getheadermargininch)() | Represents the distance from the top of the page to the header, in unit of inches. |
| [getLeftMargin](#getleftmargin)() | Represents the size of the left margin, in unit of centimeters. |
| [getLeftMarginInch](#getleftmargininch)() | Represents the size of the left margin, in unit of inches. |
| [getODSPageBackground](#getodspagebackground)() | Gets the background of ODS. |
| [getOrder](#getorder)() | Represents the order that Microsoft Excel uses to number pages when printing a large worksheet. See PrintOrderType |
| [getOrientation](#getorientation)() | Represents page print orientation. See PageOrientationType |
| [getPaperHeight](#getpaperheight)() | Gets the height of the paper in unit of inches , considered page orientation. |
| [getPaperSize](#getpapersize)() | Represents the size of the paper. See PaperSizeType |
| [getPaperWidth](#getpaperwidth)() | Gets the width of the paper in unit of inches, considered page orientation. |
| [getPicture](#getpicture)(bool, int) | Gets the Picture object of the header / footer. |
| [getPicture](#getpicture_1)(bool, bool, bool, int) | Gets the Picture object of the header / footer. |
| [getPrintArea](#getprintarea)() | Represents the range to be printed. |
| [getPrintComments](#getprintcomments)() | Represents the way comments are printed with the sheet. See PrintCommentsType |
| [getPrintCopies](#getprintcopies)() | Gets number of copies to print. |
| [getPrintDraft](#getprintdraft)() | Represents if the sheet will be printed without graphics. |
| [getPrintErrors](#getprinterrors)() | Specifies the type of print error displayed. See PrintErrorsType |
| [getPrintGridlines](#getprintgridlines)() | Represents if cell gridlines are printed on the page. |
| [getPrintHeadings](#getprintheadings)() | Represents if row and column headings are printed with this page. |
| [getPrintQuality](#getprintquality)() | Represents the print quality. |
| [getPrintTitleColumns](#getprinttitlecolumns)() | Represents the columns that contain the cells to be repeated on the left side of each page. |
| [getPrintTitleRows](#getprinttitlerows)() | Represents the rows that contain the cells to be repeated at the top of each page. |
| [getPrinterSettings](#getprintersettings)() | Gets the settings of the default printer. |
| [getRightMargin](#getrightmargin)() | Represents the size of the right margin, in unit of centimeters. |
| [getRightMarginInch](#getrightmargininch)() | Represents the size of the right margin, in unit of inches. |
| [getTopMargin](#gettopmargin)() | Represents the size of the top margin, in unit of centimeters. |
| [getTopMarginInch](#gettopmargininch)() | Represents the size of the top margin, in unit of inches. |
| [getZoom](#getzoom)() | Represents the scaling factor in percent. It should be between 10 and 400. |
| [isAutoFirstPageNumber](#isautofirstpagenumber)() | Indicates whether the first the page number is automatically assigned. |
| [isAutomaticPaperSize](#isautomaticpapersize)() | Indicates whether the paper size is automatic. |
| [isHFAlignMargins](#ishfalignmargins)() | Indicates whether header and footer margins are aligned with the page margins. If this property is true, the left header and footer will be aligned with the left margin, and the right header and footer will be aligned with the right margin. This option is enabled by default. |
| [isHFDiffFirst](#ishfdifffirst)() | True means that the header/footer of the first page is different with other pages. |
| [isHFDiffOddEven](#ishfdiffoddeven)() | True means that the header/footer of the odd pages is different with odd pages. |
| [isHFScaleWithDoc](#ishfscalewithdoc)() | Indicates whether header and footer are scaled with document scaling. Only applies for Excel 2007. |
| [isPercentScale](#ispercentscale)() | If this property is False, the FitToPagesWide and FitToPagesTall properties control how the worksheet is scaled. |
| [setAutoFirstPageNumber](#setautofirstpagenumber)(bool) | Indicates whether the first the page number is automatically assigned. |
| [setBlackAndWhite](#setblackandwhite)(bool) | Represents if elements of the document will be printed in black and white. |
| [setBottomMargin](#setbottommargin)(float) | Represents the size of the bottom margin, in unit of centimeters. |
| [setBottomMarginInch](#setbottommargininch)(float) | Represents the size of the bottom margin, in unit of inches. |
| [setCenterHorizontally](#setcenterhorizontally)(bool) | Represent if the sheet is printed centered horizontally. |
| [setCenterVertically](#setcentervertically)(bool) | Represent if the sheet is printed centered vertically. |
| [setEvenFooter](#setevenfooter)(int, str) | Sets a script formatting the even page footer of an Excel file. Only effect in Excel 2007 when IsHFDiffOddEven is true. |
| [setEvenHeader](#setevenheader)(int, str) | Sets a script formatting the even page header of an Excel file. Only effect in Excel 2007 when IsHFDiffOddEven is true. |
| [setFirstPageFooter](#setfirstpagefooter)(int, str) | Sets a script formatting the first page footer of an Excel file. |
| [setFirstPageHeader](#setfirstpageheader)(int, str) | Sets a script formatting the first page header of an Excel file. Only effect in Excel 2007 when IsHFDiffFirst is true. |
| [setFirstPageNumber](#setfirstpagenumber)(int) | Represents the first page number that will be used when this sheet is printed. |
| [setFitToPages](#setfittopages)(int, int) | Sets the number of pages the worksheet will be scaled to when it's printed. |
| [setFitToPagesTall](#setfittopagestall)(int) | Represents the number of pages tall the worksheet will be scaled to when it's printed. The default value is 1. |
| [setFitToPagesWide](#setfittopageswide)(int) | Represents the number of pages wide the worksheet will be scaled to when it's printed. The default value is 1. |
| [setFooter](#setfooter)(int, str) | Sets a script formatting the footer of an Excel file. |
| [setFooterMargin](#setfootermargin)(float) | Represents the distance from the bottom of the page to the footer, in unit of centimeters. |
| [setFooterMarginInch](#setfootermargininch)(float) | Represents the distance from the bottom of the page to the footer, in unit of inches. |
| [setFooterPicture](#setfooterpicture)(int, list[int]) | Sets an image in the footer of a worksheet. |
| [setHFAlignMargins](#sethfalignmargins)(bool) | Indicates whether header and footer margins are aligned with the page margins. If this property is true, the left header and footer will be aligned with the left margin, and the right header and footer will be aligned with the right margin. This option is enabled by default. |
| [setHFDiffFirst](#sethfdifffirst)(bool) | True means that the header/footer of the first page is different with other pages. |
| [setHFDiffOddEven](#sethfdiffoddeven)(bool) | True means that the header/footer of the odd pages is different with odd pages. |
| [setHFScaleWithDoc](#sethfscalewithdoc)(bool) | Indicates whether header and footer are scaled with document scaling. Only applies for Excel 2007. |
| [setHeader](#setheader)(int, str) | Sets a script formatting the header of an Excel file. |
| [setHeaderMargin](#setheadermargin)(float) | Represents the distance from the top of the page to the header, in unit of centimeters. |
| [setHeaderMarginInch](#setheadermargininch)(float) | Represents the distance from the top of the page to the header, in unit of inches. |
| [setHeaderPicture](#setheaderpicture)(int, list[int]) | Sets an image in the header of a worksheet. |
| [setLeftMargin](#setleftmargin)(float) | Represents the size of the left margin, in unit of centimeters. |
| [setLeftMarginInch](#setleftmargininch)(float) | Represents the size of the left margin, in unit of inches. |
| [setOrder](#setorder)(int) | Represents the order that Microsoft Excel uses to number pages when printing a large worksheet. See PrintOrderType |
| [setOrientation](#setorientation)(int) | Represents page print orientation. See PageOrientationType |
| [setPaperSize](#setpapersize)(int) | Represents the size of the paper. See PaperSizeType |
| [setPercentScale](#setpercentscale)(bool) | If this property is False, the FitToPagesWide and FitToPagesTall properties control how the worksheet is scaled. |
| [setPicture](#setpicture)(bool, bool, bool, int, list[int]) | Sets an image in the header/footer of a worksheet. |
| [setPrintArea](#setprintarea)(str) | Represents the range to be printed. |
| [setPrintComments](#setprintcomments)(int) | Represents the way comments are printed with the sheet. See PrintCommentsType |
| [setPrintCopies](#setprintcopies)(int) | Sets number of copies to print. |
| [setPrintDraft](#setprintdraft)(bool) | Represents if the sheet will be printed without graphics. |
| [setPrintErrors](#setprinterrors)(int) | Specifies the type of print error displayed. See PrintErrorsType |
| [setPrintGridlines](#setprintgridlines)(bool) | Represents if cell gridlines are printed on the page. |
| [setPrintHeadings](#setprintheadings)(bool) | Represents if row and column headings are printed with this page. |
| [setPrintQuality](#setprintquality)(int) | Represents the print quality. |
| [setPrintTitleColumns](#setprinttitlecolumns)(str) | Represents the columns that contain the cells to be repeated on the left side of each page. |
| [setPrintTitleRows](#setprinttitlerows)(str) | Represents the rows that contain the cells to be repeated at the top of each page. |
| [setPrinterSettings](#setprintersettings)(list[int]) | Sets the settings of the default printer. |
| [setRightMargin](#setrightmargin)(float) | Represents the size of the right margin, in unit of centimeters. |
| [setRightMarginInch](#setrightmargininch)(float) | Represents the size of the right margin, in unit of inches. |
| [setTopMargin](#settopmargin)(float) | Represents the size of the top margin, in unit of centimeters. |
| [setTopMarginInch](#settopmargininch)(float) | Represents the size of the top margin, in unit of inches. |
| [setZoom](#setzoom)(int) | Represents the scaling factor in percent. It should be between 10 and 400. |

### clearHeaderFooter() {#clearheaderfooter}

Clears header and footer setting.

```python
def clearHeaderFooter(self) -> None
```

**Returns:** None

### copy(PageSetup, CopyOptions) {#copy}

Copies the setting of the page setup.

```python
def copy(self, source : PageSetup, copyOptions : CopyOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| source | PageSetup | The source. |
| copyOptions | CopyOptions | The copy options. |

**Returns:** None

### customPaperSize(float, float) {#custompapersize}

Sets the custom paper size, in unit of inches.

```python
def customPaperSize(self, width : float, height : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| width | float | The width of the paper. |
| height | float | The height of the paper. |

**Returns:** None

### getBlackAndWhite() {#getblackandwhite}

Represents if elements of the document will be printed in black and white.

```python
def getBlackAndWhite(self) -> bool
```

**Returns:** bool

### getBottomMargin() {#getbottommargin}

Represents the size of the bottom margin, in unit of centimeters.

```python
def getBottomMargin(self) -> float
```

**Returns:** float

### getBottomMarginInch() {#getbottommargininch}

Represents the size of the bottom margin, in unit of inches.

```python
def getBottomMarginInch(self) -> float
```

**Returns:** float

### getCenterHorizontally() {#getcenterhorizontally}

Represent if the sheet is printed centered horizontally.

```python
def getCenterHorizontally(self) -> bool
```

**Returns:** bool

### getCenterVertically() {#getcentervertically}

Represent if the sheet is printed centered vertically.

```python
def getCenterVertically(self) -> bool
```

**Returns:** bool

### getCommands(str) {#getcommands}

Gets all commands of header or footer.

```python
def getCommands(self, headerFooterScript : str) -> list[HeaderFooterCommand]
```

| Parameter | Type | Description |
| --- | --- | --- |
| headerFooterScript | str | The header/footer script |

**Returns:** Returns all commands of header or footer.

### getEvenFooter(int) {#getevenfooter}

Gets a script formatting the even footer of an Excel file.

```python
def getEvenFooter(self, section : int) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| section | int | 0: Left Section, 1: Center Section, 2: Right Section. |

**Returns:** str

### getEvenHeader(int) {#getevenheader}

Gets a script formatting the even header of an Excel file.

```python
def getEvenHeader(self, section : int) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| section | int | 0: Left Section, 1: Center Section, 2: Right Section. |

**Returns:** str

### getFirstPageFooter(int) {#getfirstpagefooter}

Gets a script formatting the first page footer of an Excel file.

```python
def getFirstPageFooter(self, section : int) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| section | int | 0: Left Section, 1: Center Section, 2: Right Section. |

**Returns:** str

### getFirstPageHeader(int) {#getfirstpageheader}

Gets a script formatting the first page header of an Excel file.

```python
def getFirstPageHeader(self, section : int) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| section | int | 0: Left Section, 1: Center Section, 2: Right Section. |

**Returns:** str

### getFirstPageNumber() {#getfirstpagenumber}

Represents the first page number that will be used when this sheet is printed.

```python
def getFirstPageNumber(self) -> int
```

**Returns:** int

### getFitToPagesTall() {#getfittopagestall}

Represents  the number of pages tall the worksheet will be scaled to when it's printed. The default value is 1.

```python
def getFitToPagesTall(self) -> int
```

**Returns:** int

### getFitToPagesWide() {#getfittopageswide}

Represents the number of pages wide the worksheet will be scaled to when it's printed. The default value is 1.

```python
def getFitToPagesWide(self) -> int
```

**Returns:** int

### getFooter(int) {#getfooter}

Gets a script formatting the footer of an Excel file.

```python
def getFooter(self, section : int) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| section | int | 0: Left Section, 1: Center Section, 2: Right Section. |

**Returns:** str

### getFooterMargin() {#getfootermargin}

Represents the distance from the bottom of the page to the footer, in unit of centimeters.

```python
def getFooterMargin(self) -> float
```

**Returns:** float

### getFooterMarginInch() {#getfootermargininch}

Represents the distance from the bottom of the page to the footer, in unit of inches.

```python
def getFooterMarginInch(self) -> float
```

**Returns:** float

### getHeader(int) {#getheader}

Gets a script formatting the header of an Excel file.

```python
def getHeader(self, section : int) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| section | int | 0: Left Section, 1: Center Section, 2: Right Section. |

**Returns:** str

### getHeaderMargin() {#getheadermargin}

Represents the distance from the top of the page to the header, in unit of centimeters.

```python
def getHeaderMargin(self) -> float
```

**Returns:** float

### getHeaderMarginInch() {#getheadermargininch}

Represents the distance from the top of the page to the header, in unit of inches.

```python
def getHeaderMarginInch(self) -> float
```

**Returns:** float

### getLeftMargin() {#getleftmargin}

Represents the size of the left margin, in unit of centimeters.

```python
def getLeftMargin(self) -> float
```

**Returns:** float

### getLeftMarginInch() {#getleftmargininch}

Represents the size of the left margin, in unit of inches.

```python
def getLeftMarginInch(self) -> float
```

**Returns:** float

### getODSPageBackground() {#getodspagebackground}

Gets the background of ODS.

```python
def getODSPageBackground(self) -> OdsPageBackground
```

**Returns:** [OdsPageBackground](../../../asposecells.api/odspagebackground/)

### getOrder() {#getorder}

Represents the order that Microsoft Excel uses to number pages when printing a large worksheet. See PrintOrderType

```python
def getOrder(self) -> int
```

**Returns:** int

### getOrientation() {#getorientation}

Represents page print orientation. See PageOrientationType

```python
def getOrientation(self) -> int
```

**Returns:** int

### getPaperHeight() {#getpaperheight}

Gets the height of the paper in unit of inches , considered page orientation.

```python
def getPaperHeight(self) -> float
```

**Returns:** float

### getPaperSize() {#getpapersize}

Represents the size of the paper. See PaperSizeType

```python
def getPaperSize(self) -> int
```

**Returns:** int

### getPaperWidth() {#getpaperwidth}

Gets the width of the paper in unit of inches, considered page orientation.

```python
def getPaperWidth(self) -> float
```

**Returns:** float

### getPicture(bool, int) {#getpicture}

Gets the Picture object of the header / footer.

```python
def getPicture(self, isHeader : bool, section : int) -> Picture
```

| Parameter | Type | Description |
| --- | --- | --- |
| isHeader | bool | Indicates whether it is in the header or footer. |
| section | int | 0: Left Section, 1: Center Section, 2: Right Section. |

**Returns:** Returns Picture object. Returns null if there is no picture.

### getPicture(bool, bool, bool, int) {#getpicture_1}

Gets the Picture object of the header / footer.

```python
def getPicture(self, isFirst : bool, isEven : bool, isHeader : bool, section : int) -> Picture
```

| Parameter | Type | Description |
| --- | --- | --- |
| isFirst | bool | Indicates whether getting the picture of first page header/footer. |
| isEven | bool | Indicates whether getting the picture of even page header/footer. |
| isHeader | bool | Indicates whether getting the picture of header/footer. |
| section | int | 0: Left Section, 1: Center Section, 2: Right Section. |

**Returns:** Returns Picture object.

### getPrintArea() {#getprintarea}

Represents the range to be printed.

```python
def getPrintArea(self) -> str
```

**Returns:** str

### getPrintComments() {#getprintcomments}

Represents the way comments are printed with the sheet. See PrintCommentsType

```python
def getPrintComments(self) -> int
```

**Returns:** int

### getPrintCopies() {#getprintcopies}

Gets number of copies to print.

```python
def getPrintCopies(self) -> int
```

**Returns:** int

### getPrintDraft() {#getprintdraft}

Represents if the sheet will be printed without graphics.

```python
def getPrintDraft(self) -> bool
```

**Returns:** bool

### getPrintErrors() {#getprinterrors}

Specifies the type of print error displayed. See PrintErrorsType

```python
def getPrintErrors(self) -> int
```

**Returns:** int

### getPrintGridlines() {#getprintgridlines}

Represents if cell gridlines are printed on the page.

```python
def getPrintGridlines(self) -> bool
```

**Returns:** bool

### getPrintHeadings() {#getprintheadings}

Represents if row and column headings are printed with this page.

```python
def getPrintHeadings(self) -> bool
```

**Returns:** bool

### getPrintQuality() {#getprintquality}

Represents the print quality.

```python
def getPrintQuality(self) -> int
```

**Returns:** int

### getPrintTitleColumns() {#getprinttitlecolumns}

Represents the columns that contain the cells to be repeated on the left side of each page.

```python
def getPrintTitleColumns(self) -> str
```

**Returns:** str

### getPrintTitleRows() {#getprinttitlerows}

Represents the rows that contain the cells to be repeated at the top of each page.

```python
def getPrintTitleRows(self) -> str
```

**Returns:** str

### getPrinterSettings() {#getprintersettings}

Gets the settings of the default printer.

```python
def getPrinterSettings(self) -> list[int]
```

**Returns:** list[int]

### getRightMargin() {#getrightmargin}

Represents the size of the right margin, in unit of centimeters.

```python
def getRightMargin(self) -> float
```

**Returns:** float

### getRightMarginInch() {#getrightmargininch}

Represents the size of the right margin, in unit of inches.

```python
def getRightMarginInch(self) -> float
```

**Returns:** float

### getTopMargin() {#gettopmargin}

Represents the size of the top margin, in unit of centimeters.

```python
def getTopMargin(self) -> float
```

**Returns:** float

### getTopMarginInch() {#gettopmargininch}

Represents the size of the top margin, in unit of inches.

```python
def getTopMarginInch(self) -> float
```

**Returns:** float

### getZoom() {#getzoom}

Represents the scaling factor in percent. It should be between 10 and 400.

```python
def getZoom(self) -> int
```

**Returns:** int

### isAutoFirstPageNumber() {#isautofirstpagenumber}

Indicates whether the first the page number is automatically assigned.

```python
def isAutoFirstPageNumber(self) -> bool
```

**Returns:** bool

### isAutomaticPaperSize() {#isautomaticpapersize}

Indicates whether the paper size is automatic.

```python
def isAutomaticPaperSize(self) -> bool
```

**Returns:** bool

### isHFAlignMargins() {#ishfalignmargins}

Indicates whether header and footer margins are aligned with the page margins. If this property is true, the left header and footer will be aligned with the left margin, and the right header and footer will be aligned with the right margin. This option is enabled by default.

```python
def isHFAlignMargins(self) -> bool
```

**Returns:** bool

### isHFDiffFirst() {#ishfdifffirst}

True means that the header/footer of the first page is different with other pages.

```python
def isHFDiffFirst(self) -> bool
```

**Returns:** bool

### isHFDiffOddEven() {#ishfdiffoddeven}

True means that the header/footer of the odd pages is different with odd pages.

```python
def isHFDiffOddEven(self) -> bool
```

**Returns:** bool

### isHFScaleWithDoc() {#ishfscalewithdoc}

Indicates whether header and footer are scaled with document scaling. Only applies for Excel 2007.

```python
def isHFScaleWithDoc(self) -> bool
```

**Returns:** bool

### isPercentScale() {#ispercentscale}

If this property is False, the FitToPagesWide and FitToPagesTall properties control how the worksheet is scaled.

```python
def isPercentScale(self) -> bool
```

**Returns:** bool

### setAutoFirstPageNumber(bool) {#setautofirstpagenumber}

Indicates whether the first the page number is automatically assigned.

```python
def setAutoFirstPageNumber(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setBlackAndWhite(bool) {#setblackandwhite}

Represents if elements of the document will be printed in black and white.

```python
def setBlackAndWhite(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setBottomMargin(float) {#setbottommargin}

Represents the size of the bottom margin, in unit of centimeters.

```python
def setBottomMargin(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setBottomMarginInch(float) {#setbottommargininch}

Represents the size of the bottom margin, in unit of inches.

```python
def setBottomMarginInch(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setCenterHorizontally(bool) {#setcenterhorizontally}

Represent if the sheet is printed centered horizontally.

```python
def setCenterHorizontally(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setCenterVertically(bool) {#setcentervertically}

Represent if the sheet is printed centered vertically.

```python
def setCenterVertically(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setEvenFooter(int, str) {#setevenfooter}

Sets a script formatting the even page footer of an Excel file. Only effect in Excel 2007 when IsHFDiffOddEven is true.

```python
def setEvenFooter(self, section : int, footerScript : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| section | int | 0: Left Section, 1: Center Section, 2: Right Section. |
| footerScript | str | Footer format script. |

**Returns:** None

### setEvenHeader(int, str) {#setevenheader}

Sets a script formatting the even page header of an Excel file. Only effect in Excel 2007 when IsHFDiffOddEven is true.

```python
def setEvenHeader(self, section : int, headerScript : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| section | int | 0: Left Section, 1: Center Section, 2: Right Section. |
| headerScript | str | Header format script. |

**Returns:** None

### setFirstPageFooter(int, str) {#setfirstpagefooter}

Sets a script formatting the first page footer of an Excel file.

```python
def setFirstPageFooter(self, section : int, footerScript : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| section | int | 0: Left Section, 1: Center Section, 2: Right Section. |
| footerScript | str | Footer format script. |

**Returns:** None

### setFirstPageHeader(int, str) {#setfirstpageheader}

Sets a script formatting the first page header of an Excel file. Only effect in Excel 2007 when IsHFDiffFirst is true.

```python
def setFirstPageHeader(self, section : int, headerScript : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| section | int | 0: Left Section, 1: Center Section, 2: Right Section. |
| headerScript | str | Header format script. |

**Returns:** None

### setFirstPageNumber(int) {#setfirstpagenumber}

Represents the first page number that will be used when this sheet is printed.

```python
def setFirstPageNumber(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setFitToPages(int, int) {#setfittopages}

Sets the number of pages the worksheet will be scaled to when it's printed.

```python
def setFitToPages(self, wide : int, tall : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| wide | int | Pages wide. |
| tall | int | Pages tall. |

**Returns:** None

### setFitToPagesTall(int) {#setfittopagestall}

Represents  the number of pages tall the worksheet will be scaled to when it's printed. The default value is 1.

```python
def setFitToPagesTall(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setFitToPagesWide(int) {#setfittopageswide}

Represents the number of pages wide the worksheet will be scaled to when it's printed. The default value is 1.

```python
def setFitToPagesWide(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setFooter(int, str) {#setfooter}

Sets a script formatting the footer of an Excel file.

```python
def setFooter(self, section : int, footerScript : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| section | int | 0: Left Section, 1: Center Section, 2: Right Section. |
| footerScript | str | Footer format script. |

**Returns:** None

### setFooterMargin(float) {#setfootermargin}

Represents the distance from the bottom of the page to the footer, in unit of centimeters.

```python
def setFooterMargin(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setFooterMarginInch(float) {#setfootermargininch}

Represents the distance from the bottom of the page to the footer, in unit of inches.

```python
def setFooterMarginInch(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setFooterPicture(int, list[int]) {#setfooterpicture}

Sets an image in the footer of a worksheet.

```python
def setFooterPicture(self, section : int, footerPicture : list[int]) -> Picture
```

| Parameter | Type | Description |
| --- | --- | --- |
| section | int | 0: Left Section, 1: Center Section, 2: Right Section. |
| footerPicture | list[int] | Image data. |

**Returns:** Returns Picture object.

### setHFAlignMargins(bool) {#sethfalignmargins}

Indicates whether header and footer margins are aligned with the page margins. If this property is true, the left header and footer will be aligned with the left margin, and the right header and footer will be aligned with the right margin. This option is enabled by default.

```python
def setHFAlignMargins(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setHFDiffFirst(bool) {#sethfdifffirst}

True means that the header/footer of the first page is different with other pages.

```python
def setHFDiffFirst(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setHFDiffOddEven(bool) {#sethfdiffoddeven}

True means that the header/footer of the odd pages is different with odd pages.

```python
def setHFDiffOddEven(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setHFScaleWithDoc(bool) {#sethfscalewithdoc}

Indicates whether header and footer are scaled with document scaling. Only applies for Excel 2007.

```python
def setHFScaleWithDoc(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setHeader(int, str) {#setheader}

Sets a script formatting the header of an Excel file.

```python
def setHeader(self, section : int, headerScript : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| section | int | 0: Left Section, 1: Center Section, 2: Right Section. |
| headerScript | str | Header format script. |

**Returns:** None

### setHeaderMargin(float) {#setheadermargin}

Represents the distance from the top of the page to the header, in unit of centimeters.

```python
def setHeaderMargin(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setHeaderMarginInch(float) {#setheadermargininch}

Represents the distance from the top of the page to the header, in unit of inches.

```python
def setHeaderMarginInch(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setHeaderPicture(int, list[int]) {#setheaderpicture}

Sets an image in the header of a worksheet.

```python
def setHeaderPicture(self, section : int, headerPicture : list[int]) -> Picture
```

| Parameter | Type | Description |
| --- | --- | --- |
| section | int | 0: Left Section, 1: Center Section, 2: Right Section. |
| headerPicture | list[int] | Image data. |

**Returns:** Returns Picture object.

### setLeftMargin(float) {#setleftmargin}

Represents the size of the left margin, in unit of centimeters.

```python
def setLeftMargin(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setLeftMarginInch(float) {#setleftmargininch}

Represents the size of the left margin, in unit of inches.

```python
def setLeftMarginInch(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setOrder(int) {#setorder}

Represents the order that Microsoft Excel uses to number pages when printing a large worksheet. See PrintOrderType

```python
def setOrder(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setOrientation(int) {#setorientation}

Represents page print orientation. See PageOrientationType

```python
def setOrientation(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setPaperSize(int) {#setpapersize}

Represents the size of the paper. See PaperSizeType

```python
def setPaperSize(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setPercentScale(bool) {#setpercentscale}

If this property is False, the FitToPagesWide and FitToPagesTall properties control how the worksheet is scaled.

```python
def setPercentScale(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setPicture(bool, bool, bool, int, list[int]) {#setpicture}

Sets an image in the header/footer of a worksheet.

```python
def setPicture(self, isFirst : bool, isEven : bool, isHeader : bool, section : int, imageData : list[int]) -> Picture
```

| Parameter | Type | Description |
| --- | --- | --- |
| isFirst | bool | Indicates whether setting the picture of first page header/footer. |
| isEven | bool | Indicates whether setting the picture of even page header/footer. |
| isHeader | bool | Indicates whether setting the picture of header/footer. |
| section | int | 0: Left Section, 1: Center Section, 2: Right Section. |
| imageData | list[int] | Image data. |

**Returns:** Returns Picture object.

### setPrintArea(str) {#setprintarea}

Represents the range to be printed.

```python
def setPrintArea(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setPrintComments(int) {#setprintcomments}

Represents the way comments are printed with the sheet. See PrintCommentsType

```python
def setPrintComments(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setPrintCopies(int) {#setprintcopies}

Sets number of copies to print.

```python
def setPrintCopies(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setPrintDraft(bool) {#setprintdraft}

Represents if the sheet will be printed without graphics.

```python
def setPrintDraft(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setPrintErrors(int) {#setprinterrors}

Specifies the type of print error displayed. See PrintErrorsType

```python
def setPrintErrors(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setPrintGridlines(bool) {#setprintgridlines}

Represents if cell gridlines are printed on the page.

```python
def setPrintGridlines(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setPrintHeadings(bool) {#setprintheadings}

Represents if row and column headings are printed with this page.

```python
def setPrintHeadings(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setPrintQuality(int) {#setprintquality}

Represents the print quality.

```python
def setPrintQuality(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setPrintTitleColumns(str) {#setprinttitlecolumns}

Represents the columns that contain the cells to be repeated on the left side of each page.

```python
def setPrintTitleColumns(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setPrintTitleRows(str) {#setprinttitlerows}

Represents the rows that contain the cells to be repeated at the top of each page.

```python
def setPrintTitleRows(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setPrinterSettings(list[int]) {#setprintersettings}

Sets the settings of the default printer.

```python
def setPrinterSettings(self, value : list[int]) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | list[int] |  |

**Returns:** None

### setRightMargin(float) {#setrightmargin}

Represents the size of the right margin, in unit of centimeters.

```python
def setRightMargin(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setRightMarginInch(float) {#setrightmargininch}

Represents the size of the right margin, in unit of inches.

```python
def setRightMarginInch(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setTopMargin(float) {#settopmargin}

Represents the size of the top margin, in unit of centimeters.

```python
def setTopMargin(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setTopMarginInch(float) {#settopmargininch}

Represents the size of the top margin, in unit of inches.

```python
def setTopMarginInch(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setZoom(int) {#setzoom}

Represents the scaling factor in percent. It should be between 10 and 400.

```python
def setZoom(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

