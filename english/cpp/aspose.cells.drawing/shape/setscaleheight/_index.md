---
title: Aspose::Cells::Drawing::Shape::SetScaleHeight method
linktitle: SetScaleHeight
second_title: Aspose.Cells for C++ API Reference
description: 'Aspose::Cells::Drawing::Shape::SetScaleHeight method. Gets and sets the height scale,in unit of percent of the original picture height. If the shape is not picture ,the ScaleHeight property only returns 100; in C++.'
type: docs
weight: 12700
url: /cpp/aspose.cells.drawing/shape/setscaleheight/
---
## Shape::SetScaleHeight method


Gets and sets the height scale,in unit of percent of the original picture height. If the shape is not picture ,the ScaleHeight property only returns 100;.

```cpp
void Aspose::Cells::Drawing::Shape::SetScaleHeight(int32_t value)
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
