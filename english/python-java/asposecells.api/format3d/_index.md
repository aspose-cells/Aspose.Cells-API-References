---
title: "Format3D Class"
linktitle: "Format3D"
articleTitle: "Format3D"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.Format3D class. This class specifies the 3D shape properties for a chart element or shape."
type: docs
weight: 2760
url: "/python-java/asposecells.api/format3d/"
keywords: "Format3D, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## Format3D class

This class specifies the 3D shape properties for a chart element or shape.

```python
class Format3D
```

## Methods

| Name | Description |
| --- | --- |
| [getLightingAngle](#getlightingangle)() | Gets the lighting angle. Range from 0 to 359.9 degrees. |
| [getSurfaceLightingType](#getsurfacelightingtype)() | Gets the lighting type which is to be applied to the scene of the shape. Default value is LightRigType.ThreePoint. See LightRigType |
| [getSurfaceMaterialType](#getsurfacematerialtype)() | Gets the material type which is combined with the lighting properties to give the final look and feel of a shape. Default value is PresetMaterialType.WarmMatte. See PresetMaterialType |
| [getTopBevel](#gettopbevel)() | Gets the Bevel object that holds the properties associated with defining a bevel on the top or front face of a shape. |
| [hasTopBevelData](#hastopbeveldata)() | Indicates if the shape has top bevel data. |
| [setLightingAngle](#setlightingangle)(float) | Sets the lighting angle. Range from 0 to 359.9 degrees. |
| [setSurfaceLightingType](#setsurfacelightingtype)(int) | Sets the lighting type which is to be applied to the scene of the shape. Default value is LightRigType.ThreePoint. See LightRigType |
| [setSurfaceMaterialType](#setsurfacematerialtype)(int) | Sets the material type which is combined with the lighting properties to give the final look and feel of a shape. Default value is PresetMaterialType.WarmMatte. See PresetMaterialType |

### getLightingAngle() {#getlightingangle}

Gets the lighting angle. Range from 0 to 359.9 degrees.

```python
def getLightingAngle(self) -> float
```

**Returns:** float

### getSurfaceLightingType() {#getsurfacelightingtype}

Gets the lighting type which is to be applied to the scene of the shape. Default value is LightRigType.ThreePoint. See LightRigType

```python
def getSurfaceLightingType(self) -> int
```

**Returns:** int

### getSurfaceMaterialType() {#getsurfacematerialtype}

Gets the material type which is combined with the lighting properties to give the final look and feel of a shape. Default value is PresetMaterialType.WarmMatte. See PresetMaterialType

```python
def getSurfaceMaterialType(self) -> int
```

**Returns:** int

### getTopBevel() {#gettopbevel}

Gets the Bevel object that holds the properties associated with defining a bevel on the top or front face of a shape.

```python
def getTopBevel(self) -> Bevel
```

**Returns:** [Bevel](../../../asposecells.api/bevel/)

### hasTopBevelData() {#hastopbeveldata}

Indicates if the shape has top bevel data.

```python
def hasTopBevelData(self) -> bool
```

**Returns:** bool

### setLightingAngle(float) {#setlightingangle}

Sets the lighting angle. Range from 0 to 359.9 degrees.

```python
def setLightingAngle(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setSurfaceLightingType(int) {#setsurfacelightingtype}

Sets the lighting type which is to be applied to the scene of the shape. Default value is LightRigType.ThreePoint. See LightRigType

```python
def setSurfaceLightingType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setSurfaceMaterialType(int) {#setsurfacematerialtype}

Sets the material type which is combined with the lighting properties to give the final look and feel of a shape. Default value is PresetMaterialType.WarmMatte. See PresetMaterialType

```python
def setSurfaceMaterialType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

