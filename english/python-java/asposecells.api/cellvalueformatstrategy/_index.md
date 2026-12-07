---
title: "CellValueFormatStrategy Enum"
linktitle: "CellValueFormatStrategy"
articleTitle: "CellValueFormatStrategy"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.CellValueFormatStrategy enum. Specifies how to apply style for the value of the cell."
type: docs
weight: 720
url: "/python-java/asposecells.api/cellvalueformatstrategy/"
product_version: "26.11"
---
## CellValueFormatStrategy enumeration

Specifies how to apply style for the value of the cell.

```python
enum CellValueFormatStrategy
```

### Values

| Name | Value | Description |
| --- | --- | --- |
| NONE |  | Not formatted. |
| CELL_STYLE |  | Only formatted with the cell's original style. |
| DISPLAY_STYLE |  | Formatted with the cell's displayed style. |
| DISPLAY_STRING |  | Gets the displayed string shown in MS Excel. The main difference from CellValueFormatStrategy.DISPLAY_STYLE is this option also considers the effect of column width. If the column width is too small to show the formatted string completely, "#" may be shown, just like what MS Excel does. |

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

