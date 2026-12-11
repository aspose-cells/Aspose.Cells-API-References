---
title: TextParagraph.Children
second_title: Aspose.Cells for .NET API Reference
description: TextParagraph property. Gets all text runs in this paragraph. If this paragraph is empty return paragraph itself
type: docs
url: /net/aspose.cells.drawing.texts/textparagraph/children/
---
## TextParagraph.Children property

Gets all text runs in this paragraph. If this paragraph is empty, return paragraph itself.

```csharp
public FontSetting[] Children { get; }
```

### Examples

```csharp
namespace AsposeCellsExamples
{
    using Aspose.Cells;
    using Aspose.Cells.Drawing;
    using Aspose.Cells.Drawing.Texts;
    using System;

    public class TextParagraphPropertyChildrenDemo
    {
        public static void Run()
        {
            // Create a new workbook
            Workbook workbook = new Workbook();
            Worksheet worksheet = workbook.Worksheets[0];

            // Add a text box to the worksheet
            TextBox textBox = worksheet.Shapes.AddTextBox(0, 0, 100, 200, 100, 200);
            textBox.Text = "Single text run";

            TextParagraph textParagraph = textBox.TextBody.TextParagraphs[0];
            FontSetting[] children = textParagraph.Children;

            // Display the number of children (text runs) in the paragraph
            Console.WriteLine("Number of children (text runs): " + children.Length);

            // Save the workbook
            workbook.Save("TextParagraphChildrenDemo.xlsx");
        }
    }
}
```

### See Also

* class [FontSetting](../../../aspose.cells/fontsetting/)
* class [TextParagraph](../)
* namespace [Aspose.Cells.Drawing.Texts](../../../aspose.cells.drawing.texts/)
* assembly [Aspose.Cells](../../../)


