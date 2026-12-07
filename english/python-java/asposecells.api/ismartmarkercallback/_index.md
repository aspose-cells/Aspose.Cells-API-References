---
title: "ISmartMarkerCallBack Class"
linktitle: "ISmartMarkerCallBack"
articleTitle: "ISmartMarkerCallBack"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.ISmartMarkerCallBack class. Represents callback interface of processing smartmarker."
type: docs
weight: 3480
url: "/python-java/asposecells.api/ismartmarkercallback/"
keywords: "ISmartMarkerCallBack, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## ISmartMarkerCallBack class

Represents callback interface of processing smartmarker.

```python
class ISmartMarkerCallBack
```

## Methods

| Name | Description |
| --- | --- |
| [process](#process)(int, int, int, str, str) | Callback for processing a smart marker. |

### process(int, int, int, str, str) {#process}

Callback for processing a smart marker.

```python
def process(self, sheetIndex : int, rowIndex : int, colIndex : int, tableName : str, columnName : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| sheetIndex | int | The sheet index. |
| rowIndex | int | The row index. |
| colIndex | int | The column index. |
| tableName | str | The table name of smartmarker. |
| columnName | str | The table name of smartmarker. |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

