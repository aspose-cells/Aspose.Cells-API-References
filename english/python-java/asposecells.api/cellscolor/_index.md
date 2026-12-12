---
title: "CellsColor Class"
linktitle: "CellsColor"
articleTitle: "CellsColor"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.CellsColor class. Represents all types of color."
type: docs
weight: 640
url: "/python-java/asposecells.api/cellscolor/"
keywords: "CellsColor, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## CellsColor class

Represents all types of color.

```python
class CellsColor
```

## Methods

| Name | Description |
| --- | --- |
| [getArgb](#getargb)() | Gets the color from a 32-bit ARGB value. |
| [getColor](#getcolor)() | Gets the RGB color. |
| [getColorIndex](#getcolorindex)() | Gets the color index in the color palette. Only applies of indexed color. |
| [getThemeColor](#getthemecolor)() | Gets the theme color. Only applies for theme color type. |
| [getTransparency](#gettransparency)() | Gets transparency as a value from 0.0 (opaque) through 1.0 (clear). |
| [getType](#gettype)() | The color type. See ColorType |
| [isShapeColor](#isshapecolor)() | Gets the color which should apply to cell or shape. |
| [setArgb](#setargb)(int) | Sets the color from a 32-bit ARGB value. |
| [setColor](#setcolor)(Color) | Sets the RGB color. |
| [setColorIndex](#setcolorindex)(int) | Sets the color index in the color palette. Only applies of indexed color. |
| [setShapeColor](#setshapecolor)(bool) | Sets the color which should apply to cell or shape. |
| [setThemeColor](#setthemecolor)(ThemeColor) | Gets the theme color. Only applies for theme color type. |
| [setTintOfShapeColor](#settintofshapecolor)(float) | Set the tint of the shape color |
| [setTransparency](#settransparency)(float) | Sets transparency as a value from 0.0 (opaque) through 1.0 (clear). |

### getArgb() {#getargb}

Gets the color from a 32-bit ARGB value.

```python
def getArgb(self) -> int
```

**Returns:** int

### getColor() {#getcolor}

Gets the RGB color.

```python
def getColor(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getColorIndex() {#getcolorindex}

Gets the color index in the color palette. Only applies of indexed color.

```python
def getColorIndex(self) -> int
```

**Returns:** int

### getThemeColor() {#getthemecolor}

Gets the theme color. Only applies for theme color type.

```python
def getThemeColor(self) -> ThemeColor
```

**Returns:** [ThemeColor](../../../asposecells.api/themecolor/)

### getTransparency() {#gettransparency}

Gets transparency as a value from 0.0 (opaque) through 1.0 (clear).

```python
def getTransparency(self) -> float
```

**Returns:** float

### getType() {#gettype}

The color type. See ColorType

```python
def getType(self) -> int
```

**Returns:** int

### isShapeColor() {#isshapecolor}

Gets the color which should apply to cell or shape.

```python
def isShapeColor(self) -> bool
```

**Returns:** bool

### setArgb(int) {#setargb}

Sets the color from a 32-bit ARGB value.

```python
def setArgb(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setColor(Color) {#setcolor}

Sets the RGB color.

```python
def setColor(self, value : Color) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Color |  |

**Returns:** None

### setColorIndex(int) {#setcolorindex}

Sets the color index in the color palette. Only applies of indexed color.

```python
def setColorIndex(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setShapeColor(bool) {#setshapecolor}

Sets the color which should apply to cell or shape.

```python
def setShapeColor(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setThemeColor(ThemeColor) {#setthemecolor}

Gets the theme color. Only applies for theme color type.

```python
def setThemeColor(self, value : ThemeColor) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | ThemeColor |  |

**Returns:** None

### setTintOfShapeColor(float) {#settintofshapecolor}

Set the tint of the shape color

```python
def setTintOfShapeColor(self, tint : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| tint | float |  |

**Returns:** None

### setTransparency(float) {#settransparency}

Sets transparency as a value from 0.0 (opaque) through 1.0 (clear).

```python
def setTransparency(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

