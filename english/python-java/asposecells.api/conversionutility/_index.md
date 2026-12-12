---
title: "ConversionUtility Class"
linktitle: "ConversionUtility"
articleTitle: "ConversionUtility"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.ConversionUtility class. Represents utility to convert files to other formats."
type: docs
weight: 1400
url: "/python-java/asposecells.api/conversionutility/"
keywords: "ConversionUtility, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## ConversionUtility class

Represents utility to convert files to other formats.

```python
class ConversionUtility
```

## Methods

| Name | Description |
| --- | --- |
| [convert](#convert)(str, str) | Converts Excel files to other formats. |
| [convert](#convert_1)(str, LoadOptions, str, SaveOptions) | Converts Excel files to other formats. |

### convert(str, str) {#convert}

Converts Excel files to other formats.

```python
def convert(self, source : str, saveAs : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| source | str | The source file name. |
| saveAs | str | The file name of expected file. |

**Returns:** None

### convert(str, LoadOptions, str, SaveOptions) {#convert_1}

Converts Excel files to other formats.

```python
def convert(self, source : str, loadOptions : LoadOptions, saveAs : str, saveOptions : SaveOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| source | str | The source file name. |
| loadOptions | LoadOptions | The options of loading the source file. |
| saveAs | str | The file name of expected file. |
| saveOptions | SaveOptions | The options of saving the file. |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

