---
title: CalculationOptions.CalcStackSize
second_title: Aspose.Cells for .NET API Reference
description: CalculationOptions property. The stack size for calculating cells recursively. Default value is 200
type: docs
url: /net/aspose.cells/calculationoptions/calcstacksize/
---
## CalculationOptions.CalcStackSize property

The stack size for calculating cells recursively. Default value is 200.

```csharp
[Obsolete("Use CalculationOptions.RecursionLimit property instead.")]
[EditorBrowsable(EditorBrowsableState.Never)]
public int CalcStackSize { get; set; }
```

### Remarks

NOTE: This member is now obsolete. Instead, please use [`RecursionLimit`](../recursionlimit/) property. This property will be removed 12 months later since December 2026. Aspose apologizes for any inconvenience you may have experienced.

### Examples

```csharp
using System;
using Aspose.Cells;

namespace AsposeCellsExamples
{
    public class CalculationOptionsPropertyCalcStackSizeDemo
    {
        public static void Run()
        {
            Workbook wb = new Workbook();
            Worksheet sheet = wb.Worksheets[0];
            Cells cells = sheet.Cells;

            // Setup sample formulas that would require stack calculation
            cells["A1"].PutValue(1);
            int last = 100;
            cells["B1"].Formula = "=SUM(A1:A" + last + ")";
            
            for (int i = 2; i <= last; i++)
            {
                cells["A" + i].Formula = "=A" + (i - 1) + "*1.1";
                cells["B" + i].Formula = "=B" + (i - 1) + "+A" + i;
            }

            // Calculate with custom stack size
            wb.CalculateFormula(new CalculationOptions() { CalcStackSize = 50 });
            
            Console.WriteLine("Calculation completed with custom stack size");
        }
    }
}
```

### See Also

* class [CalculationOptions](../)
* namespace [Aspose.Cells](../../../aspose.cells/)
* assembly [Aspose.Cells](../../../)


