---
title: Shape.ScaleWidth
second_title: Aspose.Cells for .NET API Reference
description: Shape property. Gets and sets the width scale in unit of percent of the original picture width. If the shape is not picture the ScaleWidth property only returns 100
type: docs
url: /net/aspose.cells.drawing/shape/scalewidth/
---
## Shape.ScaleWidth property

Gets and sets the width scale, in unit of percent of the original picture width. If the shape is not picture ,the ScaleWidth property only returns 100;

```csharp
public int ScaleWidth { get; set; }
```

### Remarks

Corresponds to Excel UI: Format Shape -&gt; Shape Options -&gt; Size&amp;Properties -&gt; Size-&gt; Scale Width

### Examples

```csharp

[C#]
if (shape.ScaleWidth == 3)
    shape.ScaleWidth = 1;
```

### See Also

* class [Shape](../)
* namespace [Aspose.Cells.Drawing](../../../aspose.cells.drawing/)
* assembly [Aspose.Cells](../../../)


