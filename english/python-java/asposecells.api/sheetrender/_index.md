---
title: "SheetRender Class"
linktitle: "SheetRender"
articleTitle: "SheetRender"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.SheetRender class. Represents a worksheet render which can render worksheet to various images such as (BMP, PNG, JPEG, TIFF..) The constructo..."
type: docs
weight: 6580
url: "/python-java/asposecells.api/sheetrender/"
keywords: "SheetRender, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## SheetRender class

Represents a worksheet render which can render worksheet to various images such as (BMP, PNG, JPEG, TIFF..) The constructor of this class , must be used after modification of pagesetup, cell style.

```python
class SheetRender
```

## Constructors

| Name | Description |
| --- | --- |
| [SheetRender](#constructor)(Worksheet, ImageOrPrintOptions) | Initializes a new instance of the SheetRender class. |

## Methods

| Name | Description |
| --- | --- |
| [dispose](#dispose)() | Releases resources created and used for rendering. |
| [getPageCount](#getpagecount)() | Gets the total page count of current worksheet. |
| [getPageScale](#getpagescale)() | Gets calculated page scale of the sheet. Returns the set scale if PageSetup.getZoom() is set. Otherwise, returns the calculated scale according to PageSetup.getFitToPagesWide() and PageSetup.getFitToPagesTall(). |
| [getPageSizeInch](#getpagesizeinch)(int) | Get page size in inch of output image. |
| [toImage](#toimage)(int, str) | Render certain page to a file. The following code outputs the first page of the first sheet to png image. |
| [toImage](#toimage_1)(int, InputStream) | Render certain page to a stream. |
| [toImage](#toimage_2)(int, OutputStream) | Render certain page to a stream. |
| [toPrinter](#toprinter)(str) | Render worksheet to Printer |
| [toPrinter](#toprinter_1)(str, str) | Render worksheet to Printer |
| [toPrinter](#toprinter_2)(str, int, int) | :deprecated: Use ToPrinter(string PrinterName) and ImageOrPrintOptions.PageIndex, PageCount instead. |
| [toTiff](#totiff)(InputStream) | Render whole worksheet as Tiff Image to stream. |

### SheetRender(Worksheet, ImageOrPrintOptions) {#constructor}

Initializes a new instance of the SheetRender class.

| Parameter | Type | Description |
| --- | --- | --- |
| worksheet | Worksheet |  |
| imageOrPrintOptions | ImageOrPrintOptions |  |

### dispose() {#dispose}

Releases resources created and used for rendering.

```python
def dispose(self) -> None
```

**Returns:** None

### getPageCount() {#getpagecount}

Gets the total page count of current worksheet.

```python
def getPageCount(self) -> int
```

**Returns:** int

### getPageScale() {#getpagescale}

Gets calculated page scale of the sheet. Returns the set scale if PageSetup.getZoom() is set. Otherwise, returns the calculated scale according to PageSetup.getFitToPagesWide() and PageSetup.getFitToPagesTall().

```python
def getPageScale(self) -> float
```

**Returns:** float

### getPageSizeInch(int) {#getpagesizeinch}

Get page size in inch of output image.

```python
def getPageSizeInch(self, pageIndex : int) -> list[float]
```

| Parameter | Type | Description |
| --- | --- | --- |
| pageIndex | int | The page index is based on zero. |

**Returns:** Page size of image, [0] for width and [1] for height

### toImage(int, str) {#toimage}

Render certain page to a file. The following code outputs the first page of the first sheet to png image.

```python
def toImage(self, pageIndex : int, fileName : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| pageIndex | int | indicate which page is to be converted |
| fileName | str | filename of the output image |

**Returns:** None

### toImage(int, InputStream) {#toimage_1}

Render certain page to a stream.

```python
def toImage(self, pageIndex : int, stream : java.io.InputStream) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| pageIndex | int | indicate which page is to be converted |
| stream | InputStream | the stream of the output image |

**Returns:** None

### toImage(int, OutputStream) {#toimage_2}

Render certain page to a stream.

```python
def toImage(self, pageIndex : int, stream : OutputStream) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| pageIndex | int | indicate which page is to be converted |
| stream | OutputStream | the stream of the output image |

**Returns:** None

### toPrinter(str) {#toprinter}

Render worksheet to Printer

```python
def toPrinter(self, printerName : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| printerName | str | the name of the printer , for example: "Microsoft Office Document Image Writer" |

**Returns:** None

### toPrinter(str, str) {#toprinter_1}

Render worksheet to Printer

```python
def toPrinter(self, printerName : str, jobName : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| printerName | str | the name of the printer , for example: "Microsoft Office Document Image Writer" |
| jobName | str | set the print job name |

**Returns:** None

### toPrinter(str, int, int) {#toprinter_2}

:deprecated: Use ToPrinter(string PrinterName) and ImageOrPrintOptions.PageIndex, PageCount instead.

```python
def toPrinter(self, printerName : str, printPageIndex : int, printPageCount : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| printerName | str |  |
| printPageIndex | int |  |
| printPageCount | int |  |

**Returns:** None

### toTiff(InputStream) {#totiff}

Render whole worksheet as Tiff Image to stream.

```python
def toTiff(self, stream : InputStream) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | InputStream | the stream of the output image |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

