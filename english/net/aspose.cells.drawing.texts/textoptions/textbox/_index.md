---
title: TextOptions.Textbox
second_title: Aspose.Cells for .NET API Reference
description: TextOptions property. Gets the text information in the shape
type: docs
url: /net/aspose.cells.drawing.texts/textoptions/textbox/
---
## TextOptions.Textbox property

Gets the text information in the shape

```csharp
public TextBoxOptions Textbox { get; }
```

### Remarks

Corresponds to Excel UI: Format Shape -&gt; Shape Options -&gt; Size&amp;Properties -&gt; Text Box Or Format Shape -&gt; Text Options -&gt; Textbox Note: This generally only takes effect when the parent object is a graphic.

### Examples

```csharp

[C#]
TextBoxOptions textBoxOpt = shape.TextOptions.Textbox;
textBoxOpt.VerticalAlignment = ShapeTextVerticalAlignmentType.Left;
textBoxOpt.TopMarginPt = 0.2d;
textBoxOpt.LeftMarginPt = 0.2d;
textBoxOpt.RightMarginPt = 0.2d;
textBoxOpt.BottomMarginPt = 0.2d;
```

### See Also

* class [TextBoxOptions](../../textboxoptions/)
* class [TextOptions](../)
* namespace [Aspose.Cells.Drawing.Texts](../../../aspose.cells.drawing.texts/)
* assembly [Aspose.Cells](../../../)


