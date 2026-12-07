---
title: "JsonConverter Class"
linktitle: "JsonConverter"
articleTitle: "JsonConverter"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.JsonConverter class. Converter for conversion between json data structure and other spreadsheet file formats."
type: docs
weight: 3520
url: "/python-java/asposecells.api/jsonconverter/"
keywords: "JsonConverter, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## JsonConverter class

Converter for conversion between json data structure and other spreadsheet file formats.

```python
class JsonConverter
```

## Methods

| Name | Description |
| --- | --- |
| [process](#process)(str, str) | Converts given template file between json and other formats. |
| [process](#process_1)(LowCodeLoadOptions, LowCodeSaveOptions) | Converts between json data and other spreadsheet file formats. |

### process(str, str) {#process}

Converts given template file between json and other formats.

```python
def process(self, templateFile : str, resultFile : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| templateFile | str | The template file to be converted |
| resultFile | str | The resultant file |

**Returns:** None

### process(LowCodeLoadOptions, LowCodeSaveOptions) {#process_1}

Converts between json data and other spreadsheet file formats.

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

