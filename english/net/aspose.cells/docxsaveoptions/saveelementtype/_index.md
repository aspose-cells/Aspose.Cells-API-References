---
title: DocxSaveOptions.SaveElementType
second_title: Aspose.Cells for .NET API Reference
description: DocxSaveOptions property. Indicates which elements should be saved
type: docs
url: /net/aspose.cells/docxsaveoptions/saveelementtype/
---
## DocxSaveOptions.SaveElementType property

Indicates which elements should be saved.

```csharp
public SaveElementType SaveElementType { get; set; }
```

### Examples

```csharp
using Aspose.Cells;
using Aspose.Cells.Charts;
using Aspose.Cells.Saving;
using System;

namespace AsposeCellsExamples
{
    public class DocxSaveOptionsPropertySaveElementTypeDemo
    {
        public static void Run()
        {
            using Workbook workbook = new Workbook();
            Worksheet sheet = workbook.Worksheets[0];
            sheet.Cells["A1"].PutValue(10);
            sheet.Cells["A2"].PutValue(20);

            int chartIndex = sheet.Charts.Add(ChartType.Column, 2, 0, 15, 8);
            sheet.Charts[chartIndex].NSeries.Add("A1:A2", true);

            DocxSaveOptions saveOptions = new DocxSaveOptions
            {
                SaveElementType = SaveElementType.Chart,
                SaveAsEditableShapes = true
            };

            workbook.Save("SaveElementTypeDemo.docx", saveOptions);
            Console.WriteLine("SaveElementType: " + saveOptions.SaveElementType);
        }
    }
}
```

### See Also

* enum [SaveElementType](../../../aspose.cells.saving/saveelementtype/)
* class [DocxSaveOptions](../)
* namespace [Aspose.Cells](../../../aspose.cells/)
* assembly [Aspose.Cells](../../../)


