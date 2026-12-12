---
title: "LookInType Enum"
linktitle: "LookInType"
articleTitle: "LookInType"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.LookInType enum. Represents look in type."
type: docs
weight: 3900
url: "/python-java/asposecells.api/lookintype/"
product_version: "26.11"
---
## LookInType enumeration

Represents look in type.

```python
enum LookInType
```

### Values

| Name | Value | Description |
| --- | --- | --- |
| FORMULAS |  | Finds the searched object from formula(Cell.getFormula()) if the cell is formula, otherwise finds from cell's original value(same with LookInType.ORIGINAL_VALUES). |
| VALUES |  | Finds object from cell's original value(Cell.getValue()) and formatted value(Cell.getStringValue()). |
| VALUES_EXCLUDE_FORMULA_CELL |  | Ignores cells that are formula. For those cells that are not formula, it is same with LookInType.VALUES. |
| COMMENTS |  | Finds object from cell's comment only. Ignores those cells that have no comment. |
| ONLY_FORMULAS |  | Ignores cells that are not formula. For those cells that are formula, finds the searched object from formula(Cell.getFormula()). |
| ORIGINAL_VALUES |  | Find object from cell's original value only. |
| FORMATTED_VALUES |  | Find object from cell's formatted value(Cell.getStringValue()) only. |

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

