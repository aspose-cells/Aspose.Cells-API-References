---
title: "MsoFillFormatHelper Class"
linktitle: "MsoFillFormatHelper"
articleTitle: "MsoFillFormatHelper"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.MsoFillFormatHelper class. Represents fill formatting for a shape."
type: docs
weight: 4220
url: "/python-java/asposecells.api/msofillformathelper/"
keywords: "MsoFillFormatHelper, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## MsoFillFormatHelper class

Represents fill formatting for a shape.

```python
class MsoFillFormatHelper
```

## Methods

| Name | Description |
| --- | --- |
| [getBackColor](#getbackcolor)() | Gets the file back color. |
| [getForeColor](#getforecolor)() | Gets the fill fore color. |
| [getForeColorTransparency](#getforecolortransparency)() | Returns or sets the degree of fore color of the specified fill as a value from 0.0 (opaque) through 1.0 (clear). |
| [getImageData](#getimagedata)() | Gets the Texture and Picture fill data. |
| [getTexture](#gettexture)() | Gets the texture fill type. See TextureType |
| [isVisible](#isvisible)() | Indicates whether there is fill. |
| [setBackColor](#setbackcolor)(Color) | Sets the file back color. |
| [setForeColor](#setforecolor)(Color) | Sets the fill fore color. |
| [setForeColorTransparency](#setforecolortransparency)(float) | Returns or sets the degree of fore color of the specified fill as a value from 0.0 (opaque) through 1.0 (clear). |
| [setImageData](#setimagedata)(list[int]) | Sets the Texture and Picture fill data. |
| [setOneColorGradient](#setonecolorgradient)(Color, float, int, int) | Sets the specified fill to a one-color gradient. |
| [setVisible](#setvisible)(bool) | Indicates whether there is fill. |

### getBackColor() {#getbackcolor}

Gets the file back color.

```python
def getBackColor(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getForeColor() {#getforecolor}

Gets the fill fore color.

```python
def getForeColor(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getForeColorTransparency() {#getforecolortransparency}

Returns or sets the degree of fore color of the specified fill as a value from 0.0 (opaque) through 1.0 (clear).

```python
def getForeColorTransparency(self) -> float
```

**Returns:** float

### getImageData() {#getimagedata}

Gets the Texture and Picture fill data.

```python
def getImageData(self) -> list[int]
```

**Returns:** list[int]

### getTexture() {#gettexture}

Gets the texture fill type. See TextureType

```python
def getTexture(self) -> int
```

**Returns:** int

### isVisible() {#isvisible}

Indicates whether there is fill.

```python
def isVisible(self) -> bool
```

**Returns:** bool

### setBackColor(Color) {#setbackcolor}

Sets the file back color.

```python
def setBackColor(self, value : Color) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Color |  |

**Returns:** None

### setForeColor(Color) {#setforecolor}

Sets the fill fore color.

```python
def setForeColor(self, value : Color) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Color |  |

**Returns:** None

### setForeColorTransparency(float) {#setforecolortransparency}

Returns or sets the degree of fore color of the specified fill as a value from 0.0 (opaque) through 1.0 (clear).

```python
def setForeColorTransparency(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setImageData(list[int]) {#setimagedata}

Sets the Texture and Picture fill data.

```python
def setImageData(self, value : list[int]) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | list[int] |  |

**Returns:** None

### setOneColorGradient(Color, float, int, int) {#setonecolorgradient}

Sets the specified fill to a one-color gradient.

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

### setVisible(bool) {#setvisible}

Indicates whether there is fill.

```python
def setVisible(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

