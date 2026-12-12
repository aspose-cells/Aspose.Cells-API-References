---
title: "FillFormat Class"
linktitle: "FillFormat"
articleTitle: "FillFormat"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.FillFormat class. Encapsulates the object that represents fill formatting for a shape."
type: docs
weight: 2510
url: "/python-java/asposecells.api/fillformat/"
keywords: "FillFormat, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## FillFormat class

Encapsulates the object that represents fill formatting for a shape.

```python
class FillFormat
```

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Any) |  |
| [getFillType](#getfilltype)() | Gets fill type See FillType |
| [getGradientColor1](#getgradientcolor1)() | Returns the gradient color 1 for the specified fill. |
| [getGradientColor2](#getgradientcolor2)() | Returns the gradient color 2 for the specified fill. |
| [getGradientColorType](#getgradientcolortype)() | Returns the gradient color type for the specified fill. See GradientColorType |
| [getGradientDegree](#getgradientdegree)() | Returns the gradient degree for the specified fill. Only applies for Excel 2007. |
| [getGradientFill](#getgradientfill)() | Gets FillFormat.getGradientFill() object. |
| [getGradientStyle](#getgradientstyle)() | Returns the gradient style for the specified fill. See GradientStyleType |
| [getGradientVariant](#getgradientvariant)() | Returns the gradient variant for the specified fill. Only applies for Excel 2007. |
| [getImageData](#getimagedata)() | Gets the picture image data. |
| [getPattern](#getpattern)() | Represents an area's display pattern. See FillPattern |
| [getPatternFill](#getpatternfill)() | Gets FillFormat.getPatternFill() object. |
| [getPictureFormatType](#getpictureformattype)() | Gets the picture format type. See FillPictureType |
| [getPresetColor](#getpresetcolor)() | Returns the gradient preset color for the specified fill. See GradientPresetType |
| [getScale](#getscale)() | Gets the picture format scale. |
| [getSetType](#getsettype)() | :deprecated: Use FillFormat.FillType instead. |
| [getSolidFill](#getsolidfill)() | Gets FillFormat.getSolidFill() object. |
| [getTexture](#gettexture)() | Represents the texture type for the specified fill. See TextureType |
| [getTextureFill](#gettexturefill)() | Gets FillFormat.getTextureFill() object. |
| [getTransparency](#gettransparency)() | Returns or sets the degree of transparency of the area as a value from 0.0 (opaque) through 1.0 (clear). |
| [getType](#gettype)() | :deprecated: Use FillFormat.FillType instead. |
| [hashCode](#hashcode)() | Gets the hash code. |
| [setFillType](#setfilltype)(int) | Sets fill type See FillType |
| [setImageData](#setimagedata)(list[int]) | Sets the picture image data. |
| [setOneColorGradient](#setonecolorgradient)(Color, float, int, int) | Sets the specified fill to a one-color gradient. Only applies for Excel 2007. |
| [setPattern](#setpattern)(int) | Represents an area's display pattern. See FillPattern |
| [setPictureFormatType](#setpictureformattype)(int) | Sets the picture format type. See FillPictureType |
| [setPresetColorGradient](#setpresetcolorgradient)(int, int, int) | Sets the specified fill to a preset-color gradient. Only applies for Excel 2007. |
| [setScale](#setscale)(float) | Sets the picture format scale. |
| [setSetType](#setsettype)(int) | :deprecated: Use FillFormat.FillType instead. |
| [setTexture](#settexture)(int) | Represents the texture type for the specified fill. See TextureType |
| [setTransparency](#settransparency)(float) | Returns or sets the degree of transparency of the area as a value from 0.0 (opaque) through 1.0 (clear). |
| [setTwoColorGradient](#settwocolorgradient)(Color, Color, int, int) | Sets the specified fill to a two-color gradient. Only applies for Excel 2007. |
| [setTwoColorGradient](#settwocolorgradient_1)(Color, float, Color, float, int, int) | Sets the specified fill to a two-color gradient. Only applies for Excel 2007. |
| [setType](#settype)(int) | :deprecated: Use FillFormat.FillType instead. |

### equals(Any) {#equals}

```python
def equals(self, obj : Any) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | Any |  |

**Returns:** bool

### getFillType() {#getfilltype}

Gets fill type See FillType

```python
def getFillType(self) -> int
```

**Returns:** int

### getGradientColor1() {#getgradientcolor1}

Returns the gradient color 1 for the specified fill.

```python
def getGradientColor1(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getGradientColor2() {#getgradientcolor2}

Returns the gradient color 2 for the specified fill.

```python
def getGradientColor2(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getGradientColorType() {#getgradientcolortype}

Returns the gradient color type for the specified fill. See GradientColorType

```python
def getGradientColorType(self) -> int
```

**Returns:** int

### getGradientDegree() {#getgradientdegree}

Returns the gradient degree for the specified fill. Only applies for Excel 2007.

```python
def getGradientDegree(self) -> float
```

**Returns:** float

### getGradientFill() {#getgradientfill}

Gets FillFormat.getGradientFill() object.

```python
def getGradientFill(self) -> GradientFill
```

**Returns:** [GradientFill](../../../asposecells.api/gradientfill/)

### getGradientStyle() {#getgradientstyle}

Returns the gradient style for the specified fill. See GradientStyleType

```python
def getGradientStyle(self) -> int
```

**Returns:** int

### getGradientVariant() {#getgradientvariant}

Returns the gradient variant for the specified fill. Only applies for Excel 2007.

```python
def getGradientVariant(self) -> int
```

**Returns:** int

### getImageData() {#getimagedata}

Gets the picture image data.

```python
def getImageData(self) -> list[int]
```

**Returns:** list[int]

### getPattern() {#getpattern}

Represents an area's display pattern. See FillPattern

```python
def getPattern(self) -> int
```

**Returns:** int

### getPatternFill() {#getpatternfill}

Gets FillFormat.getPatternFill() object.

```python
def getPatternFill(self) -> PatternFill
```

**Returns:** [PatternFill](../../../asposecells.api/patternfill/)

### getPictureFormatType() {#getpictureformattype}

Gets the picture format type. See FillPictureType

```python
def getPictureFormatType(self) -> int
```

**Returns:** int

### getPresetColor() {#getpresetcolor}

Returns the gradient preset color for the specified fill. See GradientPresetType

```python
def getPresetColor(self) -> int
```

**Returns:** int

### getScale() {#getscale}

Gets the picture format scale.

```python
def getScale(self) -> float
```

**Returns:** float

### getSetType() {#getsettype}

:deprecated: Use FillFormat.FillType instead.

```python
def getSetType(self) -> int
```

**Returns:** int

### getSolidFill() {#getsolidfill}

Gets FillFormat.getSolidFill() object.

```python
def getSolidFill(self) -> SolidFill
```

**Returns:** [SolidFill](../../../asposecells.api/solidfill/)

### getTexture() {#gettexture}

Represents the texture type for the specified fill. See TextureType

```python
def getTexture(self) -> int
```

**Returns:** int

### getTextureFill() {#gettexturefill}

Gets FillFormat.getTextureFill() object.

```python
def getTextureFill(self) -> TextureFill
```

**Returns:** [TextureFill](../../../asposecells.api/texturefill/)

### getTransparency() {#gettransparency}

Returns or sets the degree of transparency of the area as a value from 0.0 (opaque) through 1.0 (clear).

```python
def getTransparency(self) -> float
```

**Returns:** float

### getType() {#gettype}

:deprecated: Use FillFormat.FillType  instead.

```python
def getType(self) -> int
```

**Returns:** int

### hashCode() {#hashcode}

Gets the hash code.

```python
def hashCode(self) -> int
```

**Returns:** int

### setFillType(int) {#setfilltype}

Sets fill type See FillType

```python
def setFillType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setImageData(list[int]) {#setimagedata}

Sets the picture image data.

```python
def setImageData(self, value : list[int]) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | list[int] |  |

**Returns:** None

### setOneColorGradient(Color, float, int, int) {#setonecolorgradient}

Sets the specified fill to a one-color gradient. Only applies for Excel 2007.

```python
def setOneColorGradient(self, color : Color, degree : float, style : int, variant : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| color | Color | One gradient color. |
| degree | float | The gradient degree. Can be a value from 0.0 (dark) through 1.0 (light). |
| style | int | GradientStyleType. Gradient shading style. |
| variant | int | The gradient variant. Can be a value from 1 through 4, corresponding to one of the four variants on the Gradient tab in the Fill Effects dialog box. If style is GradientStyle.FromCenter, the Variant argument can only be 1 or 2. |

**Returns:** None

### setPattern(int) {#setpattern}

Represents an area's display pattern. See FillPattern

```python
def setPattern(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setPictureFormatType(int) {#setpictureformattype}

Sets the picture format type. See FillPictureType

```python
def setPictureFormatType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setPresetColorGradient(int, int, int) {#setpresetcolorgradient}

Sets the specified fill to a preset-color gradient. Only applies for Excel 2007.

```python
def setPresetColorGradient(self, presetColor : int, style : int, variant : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| presetColor | int | GradientPresetType. Preset color type |
| style | int | GradientStyleType. Gradient shading style. |
| variant | int | The gradient variant. Can be a value from 1 through 4, corresponding to one of the four variants on the Gradient tab in the Fill Effects dialog box. If style is GradientStyle.FromCenter, the Variant argument can only be 1 or 2. |

**Returns:** None

### setScale(float) {#setscale}

Sets the picture format scale.

```python
def setScale(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setSetType(int) {#setsettype}

:deprecated: Use FillFormat.FillType instead.

```python
def setSetType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setTexture(int) {#settexture}

Represents the texture type for the specified fill. See TextureType

```python
def setTexture(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setTransparency(float) {#settransparency}

Returns or sets the degree of transparency of the area as a value from 0.0 (opaque) through 1.0 (clear).

```python
def setTransparency(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setTwoColorGradient(Color, Color, int, int) {#settwocolorgradient}

Sets the specified fill to a two-color gradient. Only applies for Excel 2007.

```python
def setTwoColorGradient(self, color1 : Color, color2 : Color, style : int, variant : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| color1 | Color | One gradient color. |
| color2 | Color | Two gradient color. |
| style | int | GradientStyleType. Gradient shading style. |
| variant | int | The gradient variant. Can be a value from 1 through 4, corresponding to one of the four variants on the Gradient tab in the Fill Effects dialog box. If style is GradientStyle.FromCenter, the Variant argument can only be 1 or 2. |

**Returns:** None

### setTwoColorGradient(Color, float, Color, float, int, int) {#settwocolorgradient_1}

Sets the specified fill to a two-color gradient. Only applies for Excel 2007.

```python
def setTwoColorGradient(self, color1 : Color, transparency1 : float, color2 : Color, transparency2 : float, style : int, variant : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| color1 | Color | One gradient color. |
| transparency1 | float | The degree of transparency of the color1 as a value from 0.0 (opaque) through 1.0 (clear). |
| color2 | Color | Two gradient color. |
| transparency2 | float | The degree of transparency of the color2 as a value from 0.0 (opaque) through 1.0 (clear). |
| style | int | GradientStyleType. Gradient shading style. |
| variant | int | The gradient variant. Can be a value from 1 through 4, corresponding to one of the four variants on the Gradient tab in the Fill Effects dialog box. If style is GradientStyle.FromCenter, the Variant argument can only be 1 or 2. |

**Returns:** None

### setType(int) {#settype}

:deprecated: Use FillFormat.FillType  instead.

```python
def setType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

