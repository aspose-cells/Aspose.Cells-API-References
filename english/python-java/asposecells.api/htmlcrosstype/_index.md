---
title: "HtmlCrossType Enum"
linktitle: "HtmlCrossType"
articleTitle: "HtmlCrossType"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.HtmlCrossType enum. Represents five types of html cross string."
type: docs
weight: 3090
url: "/python-java/asposecells.api/htmlcrosstype/"
product_version: "26.11"
---
## HtmlCrossType enumeration

Represents five types of html cross string.

```python
enum HtmlCrossType
```

### Values

| Name | Value | Description |
| --- | --- | --- |
| DEFAULT |  | Display like MS Excel,depends on the next cell. If the next cell is null,the string will cross,or it will be truncated |
| MS_EXPORT |  | Display the string like MS Excel exporting html. |
| CROSS |  | Display HTML cross string, this performance for creating large html files will be more than ten times faster than setting the value to Default or FitToCell. |
| CROSS_HIDE_RIGHT |  | Display HTML cross string and hide the right string when the texts overlap. |
| FIT_TO_CELL |  | Only displaying the string within the width of cell. |

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

