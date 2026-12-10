---
title: Aspose::Cells::Drawing::Texts::TextOptions::GetTextbox method
linktitle: GetTextbox
second_title: Aspose.Cells for C++ API Reference
description: 'Aspose::Cells::Drawing::Texts::TextOptions::GetTextbox method. Gets the text information in the shape in C++.'
type: docs
weight: 2800
url: /cpp/aspose.cells.drawing.texts/textoptions/gettextbox/
---
## TextOptions::GetTextbox method


Gets the text information in the shape.

```cpp
TextBoxOptions Aspose::Cells::Drawing::Texts::TextOptions::GetTextbox()
```

## Remarks


Corresponds to Excel UI: Format [Shape](../../../aspose.cells.drawing/shape/) -> [Shape](../../../aspose.cells.drawing/shape/) Options -> Size&[Properties](../../../aspose.cells.properties/) -> Text Box Or Format [Shape](../../../aspose.cells.drawing/shape/) -> Text Options -> Textbox Note: This generally only takes effect when the parent object is a graphic. 

## Examples


```cpp
TextBoxOptions textBoxOpt = shape.GetTextOptions().GetTextbox();
textBoxOpt.SetVerticalAlignment(ShapeTextVerticalAlignmentType::Left);
textBoxOpt.SetTopMarginPt(0.2);
textBoxOpt.SetLeftMarginPt(0.2);
textBoxOpt.SetRightMarginPt(0.2);
textBoxOpt.SetBottomMarginPt(0.2);
```

## See Also

* Class [TextBoxOptions](../../textboxoptions/)
* Class [TextOptions](../)
* Namespace [Aspose::Cells::Drawing::Texts](../../)
* Library [Aspose.Cells for C++](../../../)
