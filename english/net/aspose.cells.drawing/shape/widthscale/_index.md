---
title: Shape.WidthScale
second_title: Aspose.Cells for .NET API Reference
description: Shape property. Gets and sets the width scale in unit of percent of the original picture width. If the shape is not picture the WidthScale property only returns 100
type: docs
url: /net/aspose.cells.drawing/shape/widthscale/
---
## Shape.WidthScale property

Gets and sets the width scale, in unit of percent of the original picture width. If the shape is not picture ,the WidthScale property only returns 100;

```csharp
[Obsolete("Use Shape.ScaleWidth property instead.")]
[EditorBrowsable(EditorBrowsableState.Never)]
public int WidthScale { get; set; }
```

### Remarks

NOTE: This member is now obsolete. Instead, please use Shape.ScaleWidth property. This property will be removed 12 months later since November 2026. Aspose apologizes for any inconvenience you may have experienced.

### Examples

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Drawing;

namespace AsposeCellsExamples
{
    public class ShapePropertyWidthScaleDemo
    {
        public static void Run()
        {
            Workbook workbook = new Workbook();
            Worksheet worksheet = workbook.Worksheets[0];

            // Add a rectangle shape with correct parameters
            Shape shape = worksheet.Shapes.AddRectangle(1, 0, 0, 100, 200, 0);

            // Set initial width scale
            shape.WidthScale = 50;
            Console.WriteLine("Initial WidthScale: " + shape.WidthScale);

            // Modify width scale if condition is met
            if (shape.WidthScale == 50)
            {
                shape.WidthScale = 75;
                Console.WriteLine("Updated WidthScale: " + shape.WidthScale);
            }

            // Save the workbook
            workbook.Save("ShapeWidthScaleDemo.xlsx");
        }
    }
}
```

### See Also

* class [Shape](../)
* namespace [Aspose.Cells.Drawing](../../../aspose.cells.drawing/)
* assembly [Aspose.Cells](../../../)


