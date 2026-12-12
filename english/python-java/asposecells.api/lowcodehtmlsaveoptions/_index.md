---
title: "LowCodeHtmlSaveOptions Class"
linktitle: "LowCodeHtmlSaveOptions"
articleTitle: "LowCodeHtmlSaveOptions"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.LowCodeHtmlSaveOptions class. Options for saving html in low code way."
type: docs
weight: 3910
url: "/python-java/asposecells.api/lowcodehtmlsaveoptions/"
keywords: "LowCodeHtmlSaveOptions, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## LowCodeHtmlSaveOptions class

Options for saving html in low code way.

```python
class LowCodeHtmlSaveOptions : LowCodeSaveOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [LowCodeHtmlSaveOptions](#constructor)() | Initializes a new instance of the LowCodeHtmlSaveOptions class. |

## Methods

| Name | Description |
| --- | --- |
| [getHtmlOptions](#gethtmloptions)() | The general options for saving html. |
| [getOutputFile](../../asposecells.api/lowcodesaveoptions/#getoutputfile)() | Gets the file(with path if needed) for saving the generated data. When setting this property with value other than null or empty string, LowCodeSaveOptions.getOutputStream() will be ignored. |
| [getOutputStream](../../asposecells.api/lowcodesaveoptions/#getoutputstream)() | Gets the Stream for writing the generated data to. When setting this property with value other than null, LowCodeSaveOptions.getOutputFile() will be ignored. |
| [getSaveFormat](#getsaveformat)() | Gets the format of spreadsheet. See SaveFormat |
| [setHtmlOptions](#sethtmloptions)(HtmlSaveOptions) | The general options for saving html. |
| [setOutputFile](../../asposecells.api/lowcodesaveoptions/#setoutputfile)(str) | Sets the file(with path if needed) for saving the generated data. When setting this property with value other than null or empty string, LowCodeSaveOptions.getOutputStream() will be ignored. |
| [setOutputStream](../../asposecells.api/lowcodesaveoptions/#setoutputstream)(InputStream) | Sets the Stream for writing the generated data to. When setting this property with value other than null, LowCodeSaveOptions.getOutputFile() will be ignored. |
| [setSaveFormat](#setsaveformat)(int) | Sets the format of spreadsheet. See SaveFormat |

### LowCodeHtmlSaveOptions() {#constructor}

Initializes a new instance of the LowCodeHtmlSaveOptions class.

### getHtmlOptions() {#gethtmloptions}

The general options for saving html.

```python
def getHtmlOptions(self) -> HtmlSaveOptions
```

**Returns:** [HtmlSaveOptions](../../../asposecells.api/htmlsaveoptions/)

### getSaveFormat() {#getsaveformat}

Gets the format of spreadsheet. See SaveFormat

```python
def getSaveFormat(self) -> int
```

**Returns:** int

### setHtmlOptions(HtmlSaveOptions) {#sethtmloptions}

The general options for saving html.

```python
def setHtmlOptions(self, value : HtmlSaveOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | HtmlSaveOptions |  |

**Returns:** None

### setSaveFormat(int) {#setsaveformat}

Sets the format of spreadsheet. See SaveFormat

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

