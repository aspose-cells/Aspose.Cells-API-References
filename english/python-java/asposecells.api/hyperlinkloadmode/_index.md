---
title: "HyperlinkLoadMode Enum"
linktitle: "HyperlinkLoadMode"
articleTitle: "HyperlinkLoadMode"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.HyperlinkLoadMode enum. Specifies how hyperlinks are handled when loading HTML."
type: docs
weight: 3270
url: "/python-java/asposecells.api/hyperlinkloadmode/"
product_version: "26.11"
---
## HyperlinkLoadMode enumeration

Specifies how hyperlinks are handled when loading HTML.

```python
enum HyperlinkLoadMode
```

### Values

| Name | Value | Description |
| --- | --- | --- |
| NORMAL |  | Only the first hyperlink in a cell is loaded, subsequent ones are ignored. |
| ALLOW_MULTIPLE |  | All hyperlinks in a cell are added to Worksheet.getHyperlinks(). Note that MS Excel itself supports only one hyperlink per cell, so this option may produce files that Excel cannot fully render. |

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

