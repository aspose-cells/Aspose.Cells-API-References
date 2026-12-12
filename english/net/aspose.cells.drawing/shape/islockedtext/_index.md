---
title: Shape.IsLockedText
second_title: Aspose.Cells for .NET API Reference
description: Shape property. Indicates whether to allow text editing within this drawing object when the worksheet is protected
type: docs
url: /net/aspose.cells.drawing/shape/islockedtext/
---
## Shape.IsLockedText property

Indicates whether to allow text editing within this drawing object when the worksheet is protected.

```csharp
public bool IsLockedText { get; set; }
```

### Remarks

Only works when worksheet is protected.

### Examples

```csharp

[C#]
// Gets or sets the text lock status of a specified shape.
if (shape.Worksheet.IsProtected && !shape.IsLockedText)
{
    shape.IsLockedText = true;
}

```

### See Also

* class [Shape](../)
* namespace [Aspose.Cells.Drawing](../../../aspose.cells.drawing/)
* assembly [Aspose.Cells](../../../)


