---
title: "TextConverter Class"
linktitle: "TextConverter"
articleTitle: "TextConverter"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.TextConverter class. Converter for conversion between text based formats(csv, tsv, dif...) and other spreadsheet file formats."
type: docs
weight: 7310
url: "/python-java/asposecells.api/textconverter/"
keywords: "TextConverter, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## TextConverter class

Converter for conversion between text based formats(csv, tsv, dif...) and other spreadsheet file formats.

```python
class TextConverter
```

## Methods

| Name | Description |
| --- | --- |
| [process](#process)(str, str) | Converts given template file between text based files and other formats. |
| [process](#process_1)(LowCodeLoadOptions, LowCodeSaveOptions) | Converts file format between text based formats and other spreadsheet file formats |

### process(str, str) {#process}

Converts given template file between text based files and other formats.

```python
def process(self, templateFile : str, resultFile : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| templateFile | str | The template file to be converted |
| resultFile | str | The resultant file |

**Returns:** None

### process(LowCodeLoadOptions, LowCodeSaveOptions) {#process_1}

Converts file format between text based formats and other spreadsheet file formats

```python
def process(self, loadOptions : LowCodeLoadOptions, saveOptions : LowCodeSaveOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| loadOptions | LowCodeLoadOptions | Options for input and loading |
| saveOptions | LowCodeSaveOptions | Options for output and saving |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

