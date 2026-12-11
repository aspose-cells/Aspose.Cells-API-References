---
title: CalculationOptions.RecursionLimit
second_title: Aspose.Cells for .NET API Reference
description: CalculationOptions property. The maximum number of cells permitted for recursive calculation. Default value is 200
type: docs
url: /net/aspose.cells/calculationoptions/recursionlimit/
---
## CalculationOptions.RecursionLimit property

The maximum number of cells permitted for recursive calculation. Default value is 200.

```csharp
public int RecursionLimit { get; set; }
```

### Remarks

When there are large amount of cells require to be calculated recursively in the dependency tree, StackOverflowException may be caused in the calculation process. If so, user should specify smaller value for this property. Another thing to note is that too small value may cause performance degradation for the formula calculation, and it should not be less than 2 because that will make it impossible to calculate formulas that depend on other cells. So, for complicated situation, user should determine the proper value for this property according to the actual formulas and data.

### See Also

* class [CalculationOptions](../)
* namespace [Aspose.Cells](../../../aspose.cells/)
* assembly [Aspose.Cells](../../../)


