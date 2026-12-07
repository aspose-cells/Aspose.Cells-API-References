---
title: "MergedCellsShrinkType Enum"
linktitle: "MergedCellsShrinkType"
articleTitle: "MergedCellsShrinkType"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.MergedCellsShrinkType enum. Represents the strategy to shrink merged cells for operations such as deleting blank rows/columns."
type: docs
weight: 4110
url: "/python-java/asposecells.api/mergedcellsshrinktype/"
product_version: "26.11"
---
## MergedCellsShrinkType enumeration

Represents the strategy to shrink merged cells for operations such as deleting blank rows/columns.

```python
enum MergedCellsShrinkType
```

### Values

| Name | Value | Description |
| --- | --- | --- |
| NONE |  | Leaves the merged cells as it is without any modification. |
| SHRINK_TO_FIT |  | Shrinks the merged area if needed, by removing rows from the bottom or columns from the right, while ensuring all content remains visible. |
| KEEP_HEADER_ONLY |  | Only keeps the header rows/columns of the merged area when the top-left cell of the merged area is not blank. |

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

