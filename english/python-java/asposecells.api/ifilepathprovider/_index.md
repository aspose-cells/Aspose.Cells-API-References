---
title: "IFilePathProvider Class"
linktitle: "IFilePathProvider"
articleTitle: "IFilePathProvider"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.IFilePathProvider class. Represents the exported file path provider."
type: docs
weight: 3340
url: "/python-java/asposecells.api/ifilepathprovider/"
keywords: "IFilePathProvider, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## IFilePathProvider class

Represents the exported file path provider.

```python
class IFilePathProvider
```

## Methods

| Name | Description |
| --- | --- |
| [getFullName](#getfullname)(str) | Gets the full path of the file by Worksheet name when exporting Worksheet to HTML separately. So the references among the Worksheets can be exported correctly. |

### getFullName(str) {#getfullname}

Gets the full path of the file by Worksheet name when exporting Worksheet to HTML separately. So the references among the Worksheets can be exported correctly.

```python
def getFullName(self, sheetName : str) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| sheetName | str | Worksheet name |

**Returns:** the full path of the file

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

