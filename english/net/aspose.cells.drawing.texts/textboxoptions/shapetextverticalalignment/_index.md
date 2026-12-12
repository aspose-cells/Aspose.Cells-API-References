---
title: TextBoxOptions.ShapeTextVerticalAlignment
second_title: Aspose.Cells for .NET API Reference
description: TextBoxOptions property. It corresponds to Format Shape  Text Options  Text Box  Vertical Alignment in Excel
type: docs
url: /net/aspose.cells.drawing.texts/textboxoptions/shapetextverticalalignment/
---
## TextBoxOptions.ShapeTextVerticalAlignment property

It corresponds to "Format Shape - Text Options - Text Box - Vertical Alignment" in Excel.

```csharp
[Obsolete("Use TextBoxOptions.VerticalAlignment property instead.")]
[EditorBrowsable(EditorBrowsableState.Never)]
public ShapeTextVerticalAlignmentType ShapeTextVerticalAlignment { get; set; }
```

### Remarks

NOTE: This member is now obsolete. Instead, please use TextBoxOptions.VerticalAlignment property. This property will be removed 12 months later since November 2026. Aspose apologizes for any inconvenience you may have experienced.

### Examples

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Drawing;
using Aspose.Cells.Drawing.Texts;

namespace AsposeCellsExamples
{
    public class TextBoxOptionsPropertyShapeTextVerticalAlignmentDemo
    {
        public static void Run()
        {
            Workbook workbook = new Workbook();
            Worksheet worksheet = workbook.Worksheets[0];
            
            Aspose.Cells.Drawing.Shape textBox = worksheet.Shapes.AddTextBox(0, 0, 100, 200, 200, 400);
            textBox.Text = "Vertical Alignment Example";
            
            textBox.TextBoxOptions.ShapeTextVerticalAlignment = ShapeTextVerticalAlignmentType.Top;
            
            workbook.Save("output.xlsx");
        }
    }
}
```

### See Also

* enum [ShapeTextVerticalAlignmentType](../../shapetextverticalalignmenttype/)
* class [TextBoxOptions](../)
* namespace [Aspose.Cells.Drawing.Texts](../../../aspose.cells.drawing.texts/)
* assembly [Aspose.Cells](../../../)


