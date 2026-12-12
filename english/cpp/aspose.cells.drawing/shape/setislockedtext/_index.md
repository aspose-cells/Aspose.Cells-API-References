---
title: Aspose::Cells::Drawing::Shape::SetIsLockedText method
linktitle: SetIsLockedText
second_title: Aspose.Cells for C++ API Reference
description: 'Aspose::Cells::Drawing::Shape::SetIsLockedText method. Indicates whether to allow text editing within this drawing object when the worksheet is protected in C++.'
type: docs
weight: 5400
url: /cpp/aspose.cells.drawing/shape/setislockedtext/
---
## Shape::SetIsLockedText method


Indicates whether to allow text editing within this drawing object when the worksheet is protected.

```cpp
void Aspose::Cells::Drawing::Shape::SetIsLockedText(bool value)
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
