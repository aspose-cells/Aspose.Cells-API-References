---
title: ComboBox.Shadow
second_title: Aspose.Cells for .NET API Reference
description: ComboBox property. Indicates whether the combobox has 3D shading
type: docs
url: /net/aspose.cells.drawing/combobox/shadow/
---
## ComboBox.Shadow property

Indicates whether the combobox has 3-D shading.

```csharp
[Obsolete("Use ComboBox.HasShadow property instead.")]
[EditorBrowsable(EditorBrowsableState.Never)]
public bool Shadow { get; set; }
```

### Remarks

NOTE: This member is now obsolete. Instead, please use ComboBox.HasShadow property. This property will be removed 12 months later since November 2026. Aspose apologizes for any inconvenience you may have experienced.

### Examples

```csharp
using Aspose.Cells;
using Aspose.Cells.Drawing;

namespace AsposeCellsExamples
{
    public class ComboBoxPropertyShadowDemo
    {
        public static void Run()
        {
            Workbook workbook = new Workbook();
            Worksheet sheet = workbook.Worksheets[0];

            ComboBox sourceCombo = sheet.Shapes.AddComboBox(1, 0, 1, 0, 100, 20);
            sourceCombo.Shadow = true;
            sourceCombo.InputRange = "A1:A3";
            sourceCombo.LinkedCell = "B1";

            ComboBox destCombo = sheet.Shapes.AddComboBox(4, 0, 4, 0, 100, 20);
            destCombo.Shadow = false;
            destCombo.InputRange = "A1:A3";
            destCombo.LinkedCell = "B2";

            workbook.Save("BeforeShadowCopy.xlsx");
            destCombo.Shadow = sourceCombo.Shadow;
            workbook.Save("AfterShadowCopy.xlsx");
        }
    }
}
```

### See Also

* class [ComboBox](../)
* namespace [Aspose.Cells.Drawing](../../../aspose.cells.drawing/)
* assembly [Aspose.Cells](../../../)


