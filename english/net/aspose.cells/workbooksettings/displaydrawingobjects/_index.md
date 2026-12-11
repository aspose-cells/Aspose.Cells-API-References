---
title: WorkbookSettings.DisplayDrawingObjects
second_title: Aspose.Cells for .NET API Reference
description: WorkbookSettings property. Indicates whether and how to show objects in the workbook
type: docs
url: /net/aspose.cells/workbooksettings/displaydrawingobjects/
---
## WorkbookSettings.DisplayDrawingObjects property

Indicates whether and how to show objects in the workbook.

```csharp
[Obsolete("Use WorkbookSettings.ShapeDisplayType property instead.")]
[EditorBrowsable(EditorBrowsableState.Never)]
public DisplayDrawingObjects DisplayDrawingObjects { get; set; }
```

### Remarks

NOTE: This property is now obsolete. Instead, please use WorkbookSettings.ShapeDisplayType v instead. This method will be removed 12 months later since November 2026. Aspose apologizes for any inconvenience you may have experienced.

### Examples

```csharp
using System;
using Aspose.Cells;

namespace AsposeCellsExamples
{
    public class WorkbookSettingsPropertyDisplayDrawingObjectsDemo
    {
        public static void Run()
        {
            // Create a new workbook
            Workbook workbook = new Workbook();

            // Access the workbook settings
            WorkbookSettings settings = workbook.Settings;

            // Add a sample shape to demonstrate the property
            Worksheet worksheet = workbook.Worksheets[0];
            worksheet.Shapes.AddRectangle(1, 0, 0, 100, 100, 100);

            // Set to display all shapes
            settings.DisplayDrawingObjects = DisplayDrawingObjects.DisplayShapes;
            workbook.Save("DisplayShapes.xlsx");

            // Set to show placeholders
            settings.DisplayDrawingObjects = DisplayDrawingObjects.Placeholders;
            workbook.Save("Placeholders.xlsx");

            // Set to hide all shapes
            settings.DisplayDrawingObjects = DisplayDrawingObjects.Hide;
            workbook.Save("Hide.xlsx");
        }
    }
}
```

### See Also

* enum [DisplayDrawingObjects](../../displaydrawingobjects/)
* class [WorkbookSettings](../)
* namespace [Aspose.Cells](../../../aspose.cells/)
* assembly [Aspose.Cells](../../../)


