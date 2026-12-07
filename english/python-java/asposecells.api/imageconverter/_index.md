---
title: "ImageConverter Class"
linktitle: "ImageConverter"
articleTitle: "ImageConverter"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.ImageConverter class. Converter for converting template file to images."
type: docs
weight: 3370
url: "/python-java/asposecells.api/imageconverter/"
keywords: "ImageConverter, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## ImageConverter class

Converter for converting template file to images.

```python
class ImageConverter
```

## Methods

| Name | Description |
| --- | --- |
| [process](#process)(str, str) | Converts template file to images. |
| [process](#process_1)(LowCodeLoadOptions, LowCodeSaveOptions) | Converts template file to images |
| [process](#process_2)(LowCodeLoadOptions, LowCodeSaveOptions, AbstractLowCodeSaveOptionsProvider) | Converts template file to images |

### process(str, str) {#process}

Converts template file to images.

```python
def process(self, templateFile : str, resultFile : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| templateFile | str | The template file to be converted to images. |
| resultFile | str | The resultant file(name pattern) for generated images. |

**Returns:** None

### process(LowCodeLoadOptions, LowCodeSaveOptions) {#process_1}

Converts template file to images

```python
def process(self, loadOptions : LowCodeLoadOptions, saveOptions : LowCodeSaveOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| loadOptions | LowCodeLoadOptions | Options for input and loading |
| saveOptions | LowCodeSaveOptions | Options for output and saving |

**Returns:** None

### process(LowCodeLoadOptions, LowCodeSaveOptions, AbstractLowCodeSaveOptionsProvider) {#process_2}

Converts template file to images

```python
def process(self, loadOptions : LowCodeLoadOptions, saveOptions : LowCodeSaveOptions, provider : AbstractLowCodeSaveOptionsProvider) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| loadOptions | LowCodeLoadOptions | Options for input and loading |
| saveOptions | LowCodeSaveOptions | Options for saving. |
| provider | AbstractLowCodeSaveOptionsProvider | Provider of save options for saving the generated images |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

