---
title: "GradientFill Class"
linktitle: "GradientFill"
articleTitle: "GradientFill"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.GradientFill class. Represents the gradient fill."
type: docs
weight: 2920
url: "/python-java/asposecells.api/gradientfill/"
keywords: "GradientFill, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## GradientFill class

Represents the gradient fill.

```python
class GradientFill : Fill
```

## Methods

| Name | Description |
| --- | --- |
| [equals](../../asposecells.api/fill/#equals)(Any) | / |
| [getAngle](#getangle)() | The angle of linear fill. |
| [getDirectionType](#getdirectiontype)() | Gets the gradient direction type. See GradientDirectionType |
| [getFillType](#getfilltype)() | Gets the gradient fill type. See GradientFillType |
| [getGradientColor1](#getgradientcolor1)() | Gets gradient color 1. Applies to Excel97-2003 |
| [getGradientColor2](#getgradientcolor2)() | Gets gradient color 2. Applies to Excel97-2003 |
| [getGradientColorType](#getgradientcolortype)() | Gets gradient color type. Applies to Excel97-2003 See GradientColorType |
| [getGradientDegree](#getgradientdegree)() | Gets gradient degree. Applies to Excel97-2003 |
| [getGradientStops](#getgradientstops)() | Represents the gradient stop collection. |
| [getGradientStyle](#getgradientstyle)() | Gets gradient style type. Applies to Excel97-2003 See GradientStyleType |
| [getPresetColor](#getpresetcolor)() | Returns the gradient preset color for the specified fill. Applies to Excel97-2003 See GradientPresetType |
| [getVariant](#getvariant)() | Gets variant. Applies to Excel97-2003 |
| [hashCode](../../asposecells.api/fill/#hashcode)() | Gets the hash code. |
| [setAngle](#setangle)(float) | The angle of linear fill. |
| [setGradient](#setgradient)(int, float, int) | Set the gradient fill type and direction. |
| [setOneColorGradient](#setonecolorgradient)(Color, float, int, int) | Sets the specified fill to a one-color gradient. Only applies for Excel 2007. |
| [setPresetColor](#setpresetcolor)(int) | Returns the gradient preset color for the specified fill. Applies to Excel97-2003 See GradientPresetType |
| [setPresetColorGradient](#setpresetcolorgradient)(int, int, int) | Sets the specified fill to a preset-color gradient. Only applies for Excel 97-2003 |
| [setPresetThemeGradient](#setpresetthemegradient)(int, int) | Sets preset theme gradient fill. |
| [setTwoColorGradient](#settwocolorgradient)(Color, Color, int, int) | Sets the specified fill to a two-color gradient. Only applies for Excel 2007. |
| [setTwoColorGradient](#settwocolorgradient_1)(Color, float, Color, float, int, int) | Sets the specified fill to a two-color gradient. Only applies for Excel 2007. |

### getAngle() {#getangle}

The angle of linear fill.

```python
def getAngle(self) -> float
```

**Returns:** float

### getDirectionType() {#getdirectiontype}

Gets the gradient direction type. See GradientDirectionType

```python
def getDirectionType(self) -> int
```

**Returns:** int

### getFillType() {#getfilltype}

Gets the gradient fill type. See GradientFillType

```python
def getFillType(self) -> int
```

**Returns:** int

### getGradientColor1() {#getgradientcolor1}

Gets gradient color 1. Applies to Excel97-2003

```python
def getGradientColor1(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getGradientColor2() {#getgradientcolor2}

Gets gradient color 2. Applies to Excel97-2003

```python
def getGradientColor2(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getGradientColorType() {#getgradientcolortype}

Gets gradient color type. Applies to Excel97-2003 See GradientColorType

```python
def getGradientColorType(self) -> int
```

**Returns:** int

### getGradientDegree() {#getgradientdegree}

Gets gradient degree. Applies to Excel97-2003

```python
def getGradientDegree(self) -> float
```

**Returns:** float

### getGradientStops() {#getgradientstops}

Represents the gradient stop collection.

```python
def getGradientStops(self) -> GradientStopCollection
```

**Returns:** [GradientStopCollection](../../../asposecells.api/gradientstopcollection/)

### getGradientStyle() {#getgradientstyle}

Gets gradient style type. Applies to Excel97-2003 See GradientStyleType

```python
def getGradientStyle(self) -> int
```

**Returns:** int

### getPresetColor() {#getpresetcolor}

Returns the gradient preset color for the specified fill. Applies to Excel97-2003 See GradientPresetType

```python
def getPresetColor(self) -> int
```

**Returns:** int

### getVariant() {#getvariant}

Gets variant. Applies to Excel97-2003

```python
def getVariant(self) -> int
```

**Returns:** int

### setAngle(float) {#setangle}

The angle of linear fill.

```python
def setAngle(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setGradient(int, float, int) {#setgradient}

Set the gradient fill type and direction.

```python
def setGradient(self, type : int, angle : float, direction : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int | GradientFillType. Gradient fill type. |
| angle | float | The angle. Only applies for GradientFillType.Linear. |
| direction | int | GradientDirectionType. The direction type. Only applies for GradientFillType.Radial and GradientFillType.Rectangle. |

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

### setPresetColor(int) {#setpresetcolor}

Returns the gradient preset color for the specified fill. Applies to Excel97-2003 See GradientPresetType

```python
def setPresetColor(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setPresetColorGradient(int, int, int) {#setpresetcolorgradient}

Sets the specified fill to a preset-color gradient. Only applies for Excel 97-2003

```python
def setPresetColorGradient(self, presetColor : int, style : int, variant : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| presetColor | int | GradientPresetType. Preset color type |
| style | int | GradientStyleType. Gradient shading style. |
| variant | int | The gradient variant. Can be a value from 1 through 4, corresponding to one of the four variants on the Gradient tab in the Fill Effects dialog box. If style is GradientStyle.FromCenter, the Variant argument can only be 1 or 2. |

**Returns:** None

### setPresetThemeGradient(int, int) {#setpresetthemegradient}

Sets preset theme gradient fill.

```python
def setPresetThemeGradient(self, gradientType : int, themeColorType : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| gradientType | int | PresetThemeGradientType. The preset gradient type. |
| themeColorType | int | ThemeColorType. The theme color type. |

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

### See Also

* class [Fill](../fill/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

