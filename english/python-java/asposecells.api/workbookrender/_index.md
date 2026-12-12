---
title: "WorkbookRender Class"
linktitle: "WorkbookRender"
articleTitle: "WorkbookRender"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.WorkbookRender class. Represents a Workbook render. The constructor of this class , must be used after modification of pagesetup, cell style."
type: docs
weight: 8250
url: "/python-java/asposecells.api/workbookrender/"
keywords: "WorkbookRender, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## WorkbookRender class

Represents a [Workbook](../workbook/) render. The constructor of this class , must be used after modification of pagesetup, cell style.

```python
class WorkbookRender
```

## Constructors

| Name | Description |
| --- | --- |
| [WorkbookRender](#constructor)(Workbook, ImageOrPrintOptions) | Initializes a new instance of the WorkbookRender class. |

## Methods

| Name | Description |
| --- | --- |
| [dispose](#dispose)() | Releases resources created and used for rendering. |
| [getPageCount](#getpagecount)() | Gets the total page count of workbook. |
| [getPageSizeInch](#getpagesizeinch)(int) | Get page size in inch of output image. |
| [toImage](#toimage)(OutputStream) | Render whole workbook as Tiff Image to stream. |
| [toImage](#toimage_1)(str) | Render whole workbook as Tiff Image to a file. |
| [toImage](#toimage_2)(int, str) | Render certain page to a file. |
| [toImage](#toimage_3)(int, InputStream) | Render certain page to a stream. |
| [toImage](#toimage_4)(int, OutputStream) | Render certain page to a stream. |
| [toPrinter](#toprinter)(str) | Render workbook to Printer |
| [toPrinter](#toprinter_1)(str, str) | Render workbook to Printer |
| [toPrinter](#toprinter_2)(str, int, int) | :deprecated: Use ToPrinter(string PrinterName) and ImageOrPrintOptions.PageIndex, PageCount instead. |

### WorkbookRender(Workbook, ImageOrPrintOptions) {#constructor}

Initializes a new instance of the WorkbookRender class.

| Parameter | Type | Description |
| --- | --- | --- |
| workbook | Workbook |  |
| imageOrPrintOptions | ImageOrPrintOptions |  |

### dispose() {#dispose}

Releases resources created and used for rendering.

```python
def dispose(self) -> None
```

**Returns:** None

### getPageCount() {#getpagecount}

Gets the total page count of workbook.

```python
def getPageCount(self) -> int
```

**Returns:** int

### getPageSizeInch(int) {#getpagesizeinch}

Get page size in inch of output image.

```python
def getPageSizeInch(self, pageIndex : int) -> list[float]
```

| Parameter | Type | Description |
| --- | --- | --- |
| pageIndex | int | The page index is based on zero. |

**Returns:** Page size of image, [0] for width and [1] for height

### toImage(OutputStream) {#toimage}

Render whole workbook as Tiff Image to stream.

```python
def toImage(self, stream : OutputStream) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | OutputStream | the stream of the output image |

**Returns:** None

### toImage(str) {#toimage_1}

Render whole workbook as Tiff Image to a file.

```python
def toImage(self, filename : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| filename | str | the filename of the output image |

**Returns:** None

### toImage(int, str) {#toimage_2}

Render certain page to a file.

```python
def toImage(self, pageIndex : int, fileName : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| pageIndex | int | indicate which page is to be converted |
| fileName | str | filename of the output image |

**Returns:** None

### toImage(int, InputStream) {#toimage_3}

Render certain page to a stream.

```python
def toImage(self, pageIndex : int, stream : java.io.InputStream) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| pageIndex | int | indicate which page is to be converted |
| stream | InputStream | the stream of the output image |

**Returns:** None

### toImage(int, OutputStream) {#toimage_4}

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

Render workbook to Printer

```python
def toPrinter(self, printerName : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| printerName | str | the name of the printer , for example: "Microsoft Office Document Image Writer" |

**Returns:** None

### toPrinter(str, str) {#toprinter_1}

Render workbook to Printer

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

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

