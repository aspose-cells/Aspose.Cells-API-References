---
title: "JsonUtility Class"
linktitle: "JsonUtility"
articleTitle: "JsonUtility"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.JsonUtility class. Represents the utility class of processing json."
type: docs
weight: 3570
url: "/python-java/asposecells.api/jsonutility/"
keywords: "JsonUtility, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## JsonUtility class

Represents the utility class of processing json.

```python
class JsonUtility
```

## Constructors

| Name | Description |
| --- | --- |
| [JsonUtility](#constructor)() | Initializes a new instance of the JsonUtility class. |

## Methods

| Name | Description |
| --- | --- |
| [exportRangeToJson](#exportrangetojson)(Range, ExportRangeToJsonOptions) | :deprecated: Use ExportRangeToJson(Range range, JsonSaveOptions options) method instead. |
| [exportRangeToJson](#exportrangetojson_1)(Range, JsonSaveOptions) | Exporting the range to json file. |
| [importData](#importdata)(str, Cells, int, int, JsonLayoutOptions) | Import the json string. |

### JsonUtility() {#constructor}

Initializes a new instance of the JsonUtility class.

### exportRangeToJson(Range, ExportRangeToJsonOptions) {#exportrangetojson}

:deprecated: Use ExportRangeToJson(Range range, JsonSaveOptions options) method instead.

```python
def exportRangeToJson(self, range : Range, options : ExportRangeToJsonOptions) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| range | Range |  |
| options | ExportRangeToJsonOptions |  |

**Returns:** str

### exportRangeToJson(Range, JsonSaveOptions) {#exportrangetojson_1}

Exporting the range to json file.

```python
def exportRangeToJson(self, range : Range, options : JsonSaveOptions) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| range | Range | The range. |
| options | JsonSaveOptions | The options of exporting. |

**Returns:** The json string value.

### importData(str, Cells, int, int, JsonLayoutOptions) {#importdata}

Import the json string.

```python
def importData(self, json : str, cells : Cells, row : int, column : int, option : JsonLayoutOptions) -> list[int]
```

| Parameter | Type | Description |
| --- | --- | --- |
| json | str | The json string. |
| cells | Cells | The Cells. |
| row | int | The row index. |
| column | int | The column index. |
| option | JsonLayoutOptions | The options of import json string. |

**Returns:** list[int]

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

