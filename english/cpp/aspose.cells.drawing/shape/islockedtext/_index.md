---
title: Aspose::Cells::Drawing::Shape::IsLockedText method
linktitle: IsLockedText
second_title: Aspose.Cells for C++ API Reference
description: 'Aspose::Cells::Drawing::Shape::IsLockedText method. Indicates whether to allow text editing within this drawing object when the worksheet is protected in C++.'
type: docs
weight: 5300
url: /cpp/aspose.cells.drawing/shape/islockedtext/
---
## Shape::IsLockedText method


Indicates whether to allow text editing within this drawing object when the worksheet is protected.

```cpp
bool Aspose::Cells::Drawing::Shape::IsLockedText()
```

## Remarks


Only works when worksheet is protected. 

## Examples


```cpp
// Gets or sets the text lock status of a specified shape.
if (shape.GetWorksheet().IsProtected() && !shape.IsLockedText())
{
    shape.SetIsLockedText(true);
}
```

## See Also

* Class [Vector](../../../aspose.cells/vector/)
* Class [Shape](../)
* Namespace [Aspose::Cells::Drawing](../../)
* Library [Aspose.Cells for C++](../../../)
