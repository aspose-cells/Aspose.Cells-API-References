---
title: "LowCodeImageSaveOptions Class"
linktitle: "LowCodeImageSaveOptions"
articleTitle: "LowCodeImageSaveOptions"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.LowCodeImageSaveOptions class. Options for saving image in low code way."
type: docs
weight: 3920
url: "/python-java/asposecells.api/lowcodeimagesaveoptions/"
keywords: "LowCodeImageSaveOptions, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## LowCodeImageSaveOptions class

Options for saving image in low code way.

```python
class LowCodeImageSaveOptions : LowCodeSaveOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [LowCodeImageSaveOptions](#constructor)() | Initializes a new instance of the LowCodeImageSaveOptions class. |

## Methods

| Name | Description |
| --- | --- |
| [getImageOptions](#getimageoptions)() | The options for rendering images. |
| [getOutputFile](../../asposecells.api/lowcodesaveoptions/#getoutputfile)() | Gets the file(with path if needed) for saving the generated data. When setting this property with value other than null or empty string, LowCodeSaveOptions.getOutputStream() will be ignored. |
| [getOutputStream](../../asposecells.api/lowcodesaveoptions/#getoutputstream)() | Gets the Stream for writing the generated data to. When setting this property with value other than null, LowCodeSaveOptions.getOutputFile() will be ignored. |
| [getSaveFormat](#getsaveformat)() | Gets the save format. See SaveFormat |
| [getSaveOptionsProvider](#getsaveoptionsprovider)() | Provider of save options for saving generated images. |
| [setImageOptions](#setimageoptions)(ImageOrPrintOptions) | The options for rendering images. |
| [setOutputFile](../../asposecells.api/lowcodesaveoptions/#setoutputfile)(str) | Sets the file(with path if needed) for saving the generated data. When setting this property with value other than null or empty string, LowCodeSaveOptions.getOutputStream() will be ignored. |
| [setOutputStream](../../asposecells.api/lowcodesaveoptions/#setoutputstream)(InputStream) | Sets the Stream for writing the generated data to. When setting this property with value other than null, LowCodeSaveOptions.getOutputFile() will be ignored. |
| [setSaveFormat](#setsaveformat)(int) | Sets the save format. See SaveFormat |
| [setSaveOptionsProvider](#setsaveoptionsprovider)(AbstractLowCodeSaveOptionsProvider) | Provider of save options for saving generated images. |

### LowCodeImageSaveOptions() {#constructor}

Initializes a new instance of the LowCodeImageSaveOptions class.

### getImageOptions() {#getimageoptions}

The options for rendering images.

```python
def getImageOptions(self) -> ImageOrPrintOptions
```

**Returns:** [ImageOrPrintOptions](../../../asposecells.api/imageorprintoptions/)

### getSaveFormat() {#getsaveformat}

Gets the save format. See SaveFormat

```python
def getSaveFormat(self) -> int
```

**Returns:** int

### getSaveOptionsProvider() {#getsaveoptionsprovider}

Provider of save options for saving generated images.

```python
def getSaveOptionsProvider(self) -> AbstractLowCodeSaveOptionsProvider
```

**Returns:** [AbstractLowCodeSaveOptionsProvider](../../../asposecells.api/abstractlowcodesaveoptionsprovider/)

### setImageOptions(ImageOrPrintOptions) {#setimageoptions}

The options for rendering images.

```python
def setImageOptions(self, value : ImageOrPrintOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | ImageOrPrintOptions |  |

**Returns:** None

### setSaveFormat(int) {#setsaveformat}

Sets the save format. See SaveFormat

```python
def setSaveFormat(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setSaveOptionsProvider(AbstractLowCodeSaveOptionsProvider) {#setsaveoptionsprovider}

Provider of save options for saving generated images.

```python
def setSaveOptionsProvider(self, value : AbstractLowCodeSaveOptionsProvider) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | AbstractLowCodeSaveOptionsProvider |  |

**Returns:** None

### See Also

* class [LowCodeSaveOptions](../lowcodesaveoptions/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

