---
title: "CalculationPrecisionStrategy Enum"
linktitle: "CalculationPrecisionStrategy"
articleTitle: "CalculationPrecisionStrategy"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.CalculationPrecisionStrategy enum. Enumerates strategies for handling calculation precision. Because of the precision issue of IEEE 754 Float..."
type: docs
weight: 570
url: "/python-java/asposecells.api/calculationprecisionstrategy/"
product_version: "26.11"
---
## CalculationPrecisionStrategy enumeration

Enumerates strategies for handling calculation precision. Because of the precision issue of IEEE 754 Floating-Point Arithmetic, some "seemingly simple" formulas may not be calculated as the expected result. Such as formula "=-0.45+0.43+0.02", when calculating operands by '+' operator directly, the result is not zero. For such kind of precision issue, some special strategies may give the expected result.

```python
enum CalculationPrecisionStrategy
```

### Values

| Name | Value | Description |
| --- | --- | --- |
| NONE |  | No strategy applied on calculation. When calculating just use the original double value as operand and return the result directly. Most efficient for performance and applicable for most cases. |
| ROUND |  | Rounds the calculation result according with significant digits. |
| DECIMAL |  | Uses decimal as operands when possible. Most inefficient for performance. |

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

