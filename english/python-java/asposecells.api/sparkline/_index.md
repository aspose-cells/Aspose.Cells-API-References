---
title: "Sparkline Class"
linktitle: "Sparkline"
articleTitle: "Sparkline"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.Sparkline class. A sparkline represents a tiny chart or graphic in a worksheet cell that provides a visual representation of data."
type: docs
weight: 6860
url: "/python-java/asposecells.api/sparkline/"
keywords: "Sparkline, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## Sparkline class

A sparkline represents a tiny chart or graphic in a worksheet cell that provides a visual representation of data.

```python
class Sparkline
```

## Methods

| Name | Description |
| --- | --- |
| [getColumn](#getcolumn)() | Gets the column index of the sparkline. |
| [getDataRange](#getdatarange)() | Represents the data range of the sparkline. |
| [getRow](#getrow)() | Gets the row index of the sparkline. |
| [setDataRange](#setdatarange)(str) | Represents the data range of the sparkline. |
| [toImage](#toimage)(str, ImageOrPrintOptions) | Converts a sparkline to an image. |
| [toImage](#toimage_1)(OutputStream, ImageOrPrintOptions) | Converts a sparkline to an image. |

### getColumn() {#getcolumn}

Gets the column index of the sparkline.

```python
def getColumn(self) -> int
```

**Returns:** int

### getDataRange() {#getdatarange}

Represents the data range of the sparkline.

```python
def getDataRange(self) -> str
```

**Returns:** str

### getRow() {#getrow}

Gets the row index of the sparkline.

```python
def getRow(self) -> int
```

**Returns:** int

### setDataRange(str) {#setdatarange}

Represents the data range of the sparkline.

```python
def setDataRange(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### toImage(str, ImageOrPrintOptions) {#toimage}

Converts a sparkline to an image.

```python
def toImage(self, fileName : str, options : ImageOrPrintOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| fileName | str | The image file name. |
| options | ImageOrPrintOptions | The image options |

**Returns:** None

### toImage(OutputStream, ImageOrPrintOptions) {#toimage_1}

Converts a sparkline to an image.

```python
def toImage(self, stream : OutputStream, options : ImageOrPrintOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | OutputStream | The image stream. |
| options | ImageOrPrintOptions | The image options. |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

