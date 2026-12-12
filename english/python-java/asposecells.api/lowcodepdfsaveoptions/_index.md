---
title: "LowCodePdfSaveOptions Class"
linktitle: "LowCodePdfSaveOptions"
articleTitle: "LowCodePdfSaveOptions"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.LowCodePdfSaveOptions class. Options for saving pdf in low code way."
type: docs
weight: 3950
url: "/python-java/asposecells.api/lowcodepdfsaveoptions/"
keywords: "LowCodePdfSaveOptions, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## LowCodePdfSaveOptions class

Options for saving pdf in low code way.

```python
class LowCodePdfSaveOptions : LowCodeSaveOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [LowCodePdfSaveOptions](#constructor)() | Initializes a new instance of the LowCodePdfSaveOptions class. |

## Methods

| Name | Description |
| --- | --- |
| [getOutputFile](../../asposecells.api/lowcodesaveoptions/#getoutputfile)() | Gets the file(with path if needed) for saving the generated data. When setting this property with value other than null or empty string, LowCodeSaveOptions.getOutputStream() will be ignored. |
| [getOutputStream](../../asposecells.api/lowcodesaveoptions/#getoutputstream)() | Gets the Stream for writing the generated data to. When setting this property with value other than null, LowCodeSaveOptions.getOutputFile() will be ignored. |
| [getPdfOptions](#getpdfoptions)() | The options for saving Pdf file. |
| [getSaveFormat](#getsaveformat)() | The save format for the output. For converting to pdf, it can only be SaveFormat.PDF. See SaveFormat |
| [setOutputFile](../../asposecells.api/lowcodesaveoptions/#setoutputfile)(str) | Sets the file(with path if needed) for saving the generated data. When setting this property with value other than null or empty string, LowCodeSaveOptions.getOutputStream() will be ignored. |
| [setOutputStream](../../asposecells.api/lowcodesaveoptions/#setoutputstream)(InputStream) | Sets the Stream for writing the generated data to. When setting this property with value other than null, LowCodeSaveOptions.getOutputFile() will be ignored. |
| [setPdfOptions](#setpdfoptions)(PdfSaveOptions) | The options for saving Pdf file. |
| [setSaveFormat](#setsaveformat)(int) | The save format for the output. For converting to pdf, it can only be SaveFormat.PDF. See SaveFormat |

### LowCodePdfSaveOptions() {#constructor}

Initializes a new instance of the LowCodePdfSaveOptions class.

### getPdfOptions() {#getpdfoptions}

The options for saving Pdf file.

```python
def getPdfOptions(self) -> PdfSaveOptions
```

**Returns:** [PdfSaveOptions](../../../asposecells.api/pdfsaveoptions/)

### getSaveFormat() {#getsaveformat}

The save format for the output. For converting to pdf, it can only be SaveFormat.PDF. See SaveFormat

```python
def getSaveFormat(self) -> int
```

**Returns:** int

### setPdfOptions(PdfSaveOptions) {#setpdfoptions}

The options for saving Pdf file.

```python
def setPdfOptions(self, value : PdfSaveOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | PdfSaveOptions |  |

**Returns:** None

### setSaveFormat(int) {#setsaveformat}

The save format for the output. For converting to pdf, it can only be SaveFormat.PDF. See SaveFormat

```python
def setSaveFormat(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### See Also

* class [LowCodeSaveOptions](../lowcodesaveoptions/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

