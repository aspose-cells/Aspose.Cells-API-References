---
title: "SpreadsheetConverter Class"
linktitle: "SpreadsheetConverter"
articleTitle: "SpreadsheetConverter"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.SpreadsheetConverter class. Converter for conversion between different spreadsheet file formats, such as xls, xlsx, xlsb, spreadsheet ml..."
type: docs
weight: 6960
url: "/python-java/asposecells.api/spreadsheetconverter/"
keywords: "SpreadsheetConverter, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## SpreadsheetConverter class

Converter for conversion between different spreadsheet file formats, such as xls, xlsx, xlsb, spreadsheet ml...

```python
class SpreadsheetConverter
```

## Methods

| Name | Description |
| --- | --- |
| [process](#process)(str, str) | Converts given template file between spreadsheet file formats. |
| [process](#process_1)(LowCodeLoadOptions, LowCodeSaveOptions) | Converts between different spreadsheet file formats. |

### process(str, str) {#process}

Converts given template file between spreadsheet file formats.

```python
def process(self, templateFile : str, resultFile : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| templateFile | str | The template file to be converted |
| resultFile | str | The resultant file |

**Returns:** None

### process(LowCodeLoadOptions, LowCodeSaveOptions) {#process_1}

Converts between different spreadsheet file formats.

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

