---
title: RadioButton.Shadow
second_title: Aspose.Cells for .NET API Reference
description: RadioButton property. Indicates whether the RadioButton has 3D shading
type: docs
url: /net/aspose.cells.drawing/radiobutton/shadow/
---
## RadioButton.Shadow property

Indicates whether the RadioButton has 3-D shading.

```csharp
[Obsolete("Use RadioButton.HasShadow property instead.")]
[EditorBrowsable(EditorBrowsableState.Never)]
public bool Shadow { get; set; }
```

### Remarks

NOTE: This member is now obsolete. Instead, please use RadioButton.HasShadow property. This property will be removed 12 months later since November 2026. Aspose apologizes for any inconvenience you may have experienced.

### Examples

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Drawing;

namespace AsposeCellsExamples
{
    public class RadioButtonPropertyShadowDemo
    {
        public static void Run()
        {
            Workbook workbook = new Workbook();
            Worksheet worksheet = workbook.Worksheets[0];

            RadioButton radio = worksheet.Shapes.AddRadioButton(0, 0, 100, 50, 0, 0);
            radio.Text = "Option 1";
            radio.Shadow = true;

            workbook.Save("RadioButtonShadowDemo.xlsx", SaveFormat.Xlsx);

            Workbook loadedWorkbook = new Workbook("RadioButtonShadowDemo.xlsx");
            RadioButton loadedRadio = (RadioButton)loadedWorkbook.Worksheets[0].Shapes[0];

            Console.WriteLine("Shadow visible: " + loadedRadio.Shadow);
        }
    }
}
```

### See Also

* class [RadioButton](../)
* namespace [Aspose.Cells.Drawing](../../../aspose.cells.drawing/)
* assembly [Aspose.Cells](../../../)


