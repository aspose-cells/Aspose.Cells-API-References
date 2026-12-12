---
title: Aspose::Cells::Drawing::Shape::GetScaleHeight method
linktitle: GetScaleHeight
second_title: Aspose.Cells for C++ API Reference
description: 'Aspose::Cells::Drawing::Shape::GetScaleHeight method. Gets and sets the height scale,in unit of percent of the original picture height. If the shape is not picture ,the ScaleHeight property only returns 100; in C++.'
type: docs
weight: 12600
url: /cpp/aspose.cells.drawing/shape/getscaleheight/
---
## Shape::GetScaleHeight method


Gets and sets the height scale,in unit of percent of the original picture height. If the shape is not picture ,the ScaleHeight property only returns 100;.

```cpp
int32_t Aspose::Cells::Drawing::Shape::GetScaleHeight()
```

## Remarks


Corresponds to Excel UI: Format [Shape](../) -> [Shape](../) Options -> Size&[Properties](../../../aspose.cells.properties/) -> Size-> Scale Height

## Examples


```cpp
if (shape.GetScaleHeight() == 3)
    shape.SetScaleHeight(1);
```

## See Also

* Class [Vector](../../../aspose.cells/vector/)
* Class [Shape](../)
* Namespace [Aspose::Cells::Drawing](../../)
* Library [Aspose.Cells for C++](../../../)
