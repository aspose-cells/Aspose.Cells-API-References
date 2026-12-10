---
title: Aspose::Cells::Drawing::Shape::GetScaleWidth method
linktitle: GetScaleWidth
second_title: Aspose.Cells for C++ API Reference
description: 'Aspose::Cells::Drawing::Shape::GetScaleWidth method. Gets and sets the width scale, in unit of percent of the original picture width. If the shape is not picture ,the ScaleWidth property only returns 100; in C++.'
type: docs
weight: 12200
url: /cpp/aspose.cells.drawing/shape/getscalewidth/
---
## Shape::GetScaleWidth method


Gets and sets the width scale, in unit of percent of the original picture width. If the shape is not picture ,the ScaleWidth property only returns 100;.

```cpp
int32_t Aspose::Cells::Drawing::Shape::GetScaleWidth()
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
