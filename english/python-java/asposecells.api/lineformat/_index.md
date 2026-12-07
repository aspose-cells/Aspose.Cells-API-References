---
title: "LineFormat Class"
linktitle: "LineFormat"
articleTitle: "LineFormat"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.LineFormat class. Represents all setting of the line."
type: docs
weight: 3730
url: "/python-java/asposecells.api/lineformat/"
keywords: "LineFormat, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## LineFormat class

Represents all setting of the line.

```python
class LineFormat : FillFormat
```

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Any) | Determines whether this instance has the same value as another specified LineFormat object. |
| [getBeginArrowheadLength](#getbeginarrowheadlength)() | Gets the begin arrow length type of the line. See MsoArrowheadLength |
| [getBeginArrowheadStyle](#getbeginarrowheadstyle)() | Gets the begin arrow type of the line. See MsoArrowheadStyle |
| [getBeginArrowheadWidth](#getbeginarrowheadwidth)() | Gets the begin arrow width type of the line. See MsoArrowheadWidth |
| [getCapType](#getcaptype)() | Specifies the ending caps. See LineCapType |
| [getCompoundType](#getcompoundtype)() | Specifies the line compound type. See MsoLineStyle |
| [getDashStyle](#getdashstyle)() | Specifies the line dash type. See MsoLineDashStyle |
| [getEndArrowheadLength](#getendarrowheadlength)() | Gets the end arrow length type of the line. See MsoArrowheadLength |
| [getEndArrowheadStyle](#getendarrowheadstyle)() | Gets the end arrow type of the line. See MsoArrowheadStyle |
| [getEndArrowheadWidth](#getendarrowheadwidth)() | Gets the end arrow width type of the line. See MsoArrowheadWidth |
| [getFillType](../../asposecells.api/fillformat/#getfilltype)() | Gets fill type See FillType |
| [getGradientColor1](../../asposecells.api/fillformat/#getgradientcolor1)() | Returns the gradient color 1 for the specified fill. |
| [getGradientColor2](../../asposecells.api/fillformat/#getgradientcolor2)() | Returns the gradient color 2 for the specified fill. |
| [getGradientColorType](../../asposecells.api/fillformat/#getgradientcolortype)() | Returns the gradient color type for the specified fill. See GradientColorType |
| [getGradientDegree](../../asposecells.api/fillformat/#getgradientdegree)() | Returns the gradient degree for the specified fill. Only applies for Excel 2007. |
| [getGradientFill](../../asposecells.api/fillformat/#getgradientfill)() | Gets FillFormat.getGradientFill() object. |
| [getGradientStyle](../../asposecells.api/fillformat/#getgradientstyle)() | Returns the gradient style for the specified fill. See GradientStyleType |
| [getGradientVariant](../../asposecells.api/fillformat/#getgradientvariant)() | Returns the gradient variant for the specified fill. Only applies for Excel 2007. |
| [getImageData](../../asposecells.api/fillformat/#getimagedata)() | Gets the picture image data. |
| [getJoinType](#getjointype)() | Specifies the line join type. See LineJoinType |
| [getPattern](../../asposecells.api/fillformat/#getpattern)() | Represents an area's display pattern. See FillPattern |
| [getPatternFill](../../asposecells.api/fillformat/#getpatternfill)() | Gets FillFormat.getPatternFill() object. |
| [getPictureFormatType](../../asposecells.api/fillformat/#getpictureformattype)() | Gets the picture format type. See FillPictureType |
| [getPresetColor](../../asposecells.api/fillformat/#getpresetcolor)() | Returns the gradient preset color for the specified fill. See GradientPresetType |
| [getScale](../../asposecells.api/fillformat/#getscale)() | Gets the picture format scale. |
| [getSetType](../../asposecells.api/fillformat/#getsettype)() | :deprecated: Use FillFormat.FillType instead. |
| [getSolidFill](../../asposecells.api/fillformat/#getsolidfill)() | Gets FillFormat.getSolidFill() object. |
| [getTexture](../../asposecells.api/fillformat/#gettexture)() | Represents the texture type for the specified fill. See TextureType |
| [getTextureFill](../../asposecells.api/fillformat/#gettexturefill)() | Gets FillFormat.getTextureFill() object. |
| [getTransparency](../../asposecells.api/fillformat/#gettransparency)() | Returns or sets the degree of transparency of the area as a value from 0.0 (opaque) through 1.0 (clear). |
| [getType](../../asposecells.api/fillformat/#gettype)() | :deprecated: Use FillFormat.FillType instead. |
| [getWeight](#getweight)() | Gets the weight of the line in unit of points. |
| [hashCode](#hashcode)() | Gets the hash code. |
| [setBeginArrowheadLength](#setbeginarrowheadlength)(int) | Sets the begin arrow length type of the line. See MsoArrowheadLength |
| [setBeginArrowheadStyle](#setbeginarrowheadstyle)(int) | Sets the begin arrow type of the line. See MsoArrowheadStyle |
| [setBeginArrowheadWidth](#setbeginarrowheadwidth)(int) | Sets the begin arrow width type of the line. See MsoArrowheadWidth |
| [setCapType](#setcaptype)(int) | Specifies the ending caps. See LineCapType |
| [setCompoundType](#setcompoundtype)(int) | Specifies the line compound type. See MsoLineStyle |
| [setDashStyle](#setdashstyle)(int) | Specifies the line dash type. See MsoLineDashStyle |
| [setEndArrowheadLength](#setendarrowheadlength)(int) | Sets the end arrow length type of the line. See MsoArrowheadLength |
| [setEndArrowheadStyle](#setendarrowheadstyle)(int) | Sets the end arrow type of the line. See MsoArrowheadStyle |
| [setEndArrowheadWidth](#setendarrowheadwidth)(int) | Sets the end arrow width type of the line. See MsoArrowheadWidth |
| [setFillType](../../asposecells.api/fillformat/#setfilltype)(int) | Sets fill type See FillType |
| [setImageData](../../asposecells.api/fillformat/#setimagedata)(list[int]) | Sets the picture image data. |
| [setJoinType](#setjointype)(int) | Specifies the line join type. See LineJoinType |
| [setOneColorGradient](../../asposecells.api/fillformat/#setonecolorgradient)(Color, float, int, int) | Sets the specified fill to a one-color gradient. Only applies for Excel 2007. |
| [setPattern](../../asposecells.api/fillformat/#setpattern)(int) | Represents an area's display pattern. See FillPattern |
| [setPictureFormatType](../../asposecells.api/fillformat/#setpictureformattype)(int) | Sets the picture format type. See FillPictureType |
| [setPresetColorGradient](../../asposecells.api/fillformat/#setpresetcolorgradient)(int, int, int) | Sets the specified fill to a preset-color gradient. Only applies for Excel 2007. |
| [setScale](../../asposecells.api/fillformat/#setscale)(float) | Sets the picture format scale. |
| [setSetType](../../asposecells.api/fillformat/#setsettype)(int) | :deprecated: Use FillFormat.FillType instead. |
| [setTexture](../../asposecells.api/fillformat/#settexture)(int) | Represents the texture type for the specified fill. See TextureType |
| [setTransparency](../../asposecells.api/fillformat/#settransparency)(float) | Returns or sets the degree of transparency of the area as a value from 0.0 (opaque) through 1.0 (clear). |
| [setTwoColorGradient](../../asposecells.api/fillformat/#settwocolorgradient)(Color, Color, int, int) | Sets the specified fill to a two-color gradient. Only applies for Excel 2007. |
| [setTwoColorGradient](../../asposecells.api/fillformat/#settwocolorgradient)(Color, float, Color, float, int, int) | Sets the specified fill to a two-color gradient. Only applies for Excel 2007. |
| [setType](../../asposecells.api/fillformat/#settype)(int) | :deprecated: Use FillFormat.FillType instead. |
| [setWeight](#setweight)(float) | Sets the weight of the line in unit of points. |

### equals(Any) {#equals}

Determines whether this instance has the same value as another specified LineFormat object.

```python
def equals(self, obj : Any) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | Any | The LineFormat object to compare with this instance. |

**Returns:** true if the value of the obj parameter is the same as the value of this instance; otherwise, false. If obj is null, this method returns false.

### getBeginArrowheadLength() {#getbeginarrowheadlength}

Gets the begin arrow length type of the line. See MsoArrowheadLength

```python
def getBeginArrowheadLength(self) -> int
```

**Returns:** int

### getBeginArrowheadStyle() {#getbeginarrowheadstyle}

Gets the begin arrow type of the line. See MsoArrowheadStyle

```python
def getBeginArrowheadStyle(self) -> int
```

**Returns:** int

### getBeginArrowheadWidth() {#getbeginarrowheadwidth}

Gets the begin arrow width type of the line. See MsoArrowheadWidth

```python
def getBeginArrowheadWidth(self) -> int
```

**Returns:** int

### getCapType() {#getcaptype}

Specifies the ending caps. See LineCapType

```python
def getCapType(self) -> int
```

**Returns:** int

### getCompoundType() {#getcompoundtype}

Specifies the line compound type. See MsoLineStyle

```python
def getCompoundType(self) -> int
```

**Returns:** int

### getDashStyle() {#getdashstyle}

Specifies the line dash type. See MsoLineDashStyle

```python
def getDashStyle(self) -> int
```

**Returns:** int

### getEndArrowheadLength() {#getendarrowheadlength}

Gets the end arrow length type of the line. See MsoArrowheadLength

```python
def getEndArrowheadLength(self) -> int
```

**Returns:** int

### getEndArrowheadStyle() {#getendarrowheadstyle}

Gets the end arrow type of the line. See MsoArrowheadStyle

```python
def getEndArrowheadStyle(self) -> int
```

**Returns:** int

### getEndArrowheadWidth() {#getendarrowheadwidth}

Gets the end arrow width type of the line. See MsoArrowheadWidth

```python
def getEndArrowheadWidth(self) -> int
```

**Returns:** int

### getJoinType() {#getjointype}

Specifies the line join type. See LineJoinType

```python
def getJoinType(self) -> int
```

**Returns:** int

### getWeight() {#getweight}

Gets the weight of the line in unit of points.

```python
def getWeight(self) -> float
```

**Returns:** float

### hashCode() {#hashcode}

Gets the hash code.

```python
def hashCode(self) -> int
```

**Returns:** int

### setBeginArrowheadLength(int) {#setbeginarrowheadlength}

Sets the begin arrow length type of the line. See MsoArrowheadLength

```python
def setBeginArrowheadLength(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setBeginArrowheadStyle(int) {#setbeginarrowheadstyle}

Sets the begin arrow type of the line. See MsoArrowheadStyle

```python
def setBeginArrowheadStyle(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setBeginArrowheadWidth(int) {#setbeginarrowheadwidth}

Sets the begin arrow width type of the line. See MsoArrowheadWidth

```python
def setBeginArrowheadWidth(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setCapType(int) {#setcaptype}

Specifies the ending caps. See LineCapType

```python
def setCapType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setCompoundType(int) {#setcompoundtype}

Specifies the line compound type. See MsoLineStyle

```python
def setCompoundType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setDashStyle(int) {#setdashstyle}

Specifies the line dash type. See MsoLineDashStyle

```python
def setDashStyle(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setEndArrowheadLength(int) {#setendarrowheadlength}

Sets the end arrow length type of the line. See MsoArrowheadLength

```python
def setEndArrowheadLength(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setEndArrowheadStyle(int) {#setendarrowheadstyle}

Sets the end arrow type of the line. See MsoArrowheadStyle

```python
def setEndArrowheadStyle(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setEndArrowheadWidth(int) {#setendarrowheadwidth}

Sets the end arrow width type of the line. See MsoArrowheadWidth

```python
def setEndArrowheadWidth(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setJoinType(int) {#setjointype}

Specifies the line join type. See LineJoinType

```python
def setJoinType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setWeight(float) {#setweight}

Sets the weight of the line in unit of points.

```python
def setWeight(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### See Also

* class [FillFormat](../fillformat/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

