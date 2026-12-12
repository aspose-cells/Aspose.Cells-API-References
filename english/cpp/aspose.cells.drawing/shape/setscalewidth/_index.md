---
title: Aspose::Cells::Drawing::Shape::SetScaleWidth method
linktitle: SetScaleWidth
second_title: Aspose.Cells for C++ API Reference
description: 'Aspose::Cells::Drawing::Shape::SetScaleWidth method. Gets and sets the width scale, in unit of percent of the original picture width. If the shape is not picture ,the ScaleWidth property only returns 100; in C++.'
type: docs
weight: 12300
url: /cpp/aspose.cells.drawing/shape/setscalewidth/
---
## Shape::SetScaleWidth method


Gets and sets the width scale, in unit of percent of the original picture width. If the shape is not picture ,the ScaleWidth property only returns 100;.

```cpp
void Aspose::Cells::Drawing::Shape::SetScaleWidth(int32_t value)
```

## Remarks


Corresponds to Excel UI: Format [Shape](../) -> [Shape](../) Options -> Size&[Properties](../../../aspose.cells.properties/) -> Size-> Scale Width

## Examples


```cpp
if (shape.GetScaleWidth() == 3)
    shape.SetScaleWidth(1);
```

## See Also

* Class [Vector](../../../aspose.cells/vector/)
* Class [Shape](../)
* Namespace [Aspose::Cells::Drawing](../../)
* Library [Aspose.Cells for C++](../../../)
