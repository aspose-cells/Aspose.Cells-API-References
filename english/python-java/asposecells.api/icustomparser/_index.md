---
title: "ICustomParser Class"
linktitle: "ICustomParser"
articleTitle: "ICustomParser"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.ICustomParser class. Allows users to add their custom value parser for parsing string values to other proper cell value object."
type: docs
weight: 3320
url: "/python-java/asposecells.api/icustomparser/"
keywords: "ICustomParser, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## ICustomParser class

Allows users to add their custom value parser for parsing string values to other proper cell value object.

```python
class ICustomParser
```

## Methods

| Name | Description |
| --- | --- |
| [getFormat](#getformat)() | Gets the formatting pattern corresponding to the parsed value by last invocation of ICustomParser.parseObject(String). |
| [parseObject](#parseobject)(str) | Parses given string to proper value object. |

### getFormat() {#getformat}

Gets the formatting pattern corresponding to the parsed value by last invocation of ICustomParser.parseObject(String).

```python
def getFormat(self) -> str
```

**Returns:** str

### parseObject(str) {#parseobject}

Parses given string to proper value object.

```python
def parseObject(self, value : str) -> Any
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str | The string value to be parsed |

**Returns:** Parsed value object from given string. If given string cannot be parsed to proper value object, returns null.

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

