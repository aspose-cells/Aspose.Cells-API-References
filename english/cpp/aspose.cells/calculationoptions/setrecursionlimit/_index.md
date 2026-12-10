---
title: Aspose::Cells::CalculationOptions::SetRecursionLimit method
linktitle: SetRecursionLimit
second_title: Aspose.Cells for C++ API Reference
description: 'Aspose::Cells::CalculationOptions::SetRecursionLimit method. The maximum number of cells permitted for recursive calculation. Default value is 200 in C++.'
type: docs
weight: 1600
url: /cpp/aspose.cells/calculationoptions/setrecursionlimit/
---
## CalculationOptions::SetRecursionLimit method


The maximum number of cells permitted for recursive calculation. Default value is 200.

```cpp
void Aspose::Cells::CalculationOptions::SetRecursionLimit(int32_t value)
```

## Remarks


When there are large amount of cells require to be calculated recursively in the dependency tree, StackOverflowException may be caused in the calculation process. If so, user should specify smaller value for this property. Another thing to note is that too small value may cause performance degradation for the formula calculation, and it should not be less than 2 because that will make it impossible to calculate formulas that depend on other cells. So, for complicated situation, user should determine the proper value for this property according to the actual formulas and data. 
## See Also

* Class [CalculationOptions](../)
* Namespace [Aspose::Cells](../../)
* Library [Aspose.Cells for C++](../../../)
