---
title: "Area Class"
linktitle: "Area"
articleTitle: "Area"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.Area class. Encapsulates the object that represents an area format."
type: docs
weight: 200
url: "/python-java/asposecells.api/area/"
keywords: "Area, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## Area class

Encapsulates the object that represents an area format.

```python
class Area
```

## Methods

| Name | Description |
| --- | --- |
| [getBackgroundColor](#getbackgroundcolor)() | Gets the background Color of the Area. |
| [getFillFormat](#getfillformat)() | Represents a Area.getFillFormat() object that contains fill formatting properties for the specified chart or shape. |
| [getForegroundColor](#getforegroundcolor)() | Gets the foreground Color. |
| [getFormatting](#getformatting)() | Represents the formatting of the area. See FormattingType |
| [getInvertIfNegative](#getinvertifnegative)() | If the property is true and the value of chart point is a negative number, the foreground color and background color will be exchanged. |
| [getTransparency](#gettransparency)() | Returns or sets the degree of transparency of the area as a value from 0.0 (opaque) through 1.0 (clear). |
| [setBackgroundColor](#setbackgroundcolor)(Color) | Sets the background Color of the Area. |
| [setForegroundColor](#setforegroundcolor)(Color) | Sets the foreground Color. |
| [setFormatting](#setformatting)(int) | Represents the formatting of the area. See FormattingType |
| [setInvertIfNegative](#setinvertifnegative)(bool) | If the property is true and the value of chart point is a negative number, the foreground color and background color will be exchanged. |
| [setTransparency](#settransparency)(float) | Returns or sets the degree of transparency of the area as a value from 0.0 (opaque) through 1.0 (clear). |

### getBackgroundColor() {#getbackgroundcolor}

Gets the background Color of the Area.

```python
def getBackgroundColor(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getFillFormat() {#getfillformat}

Represents a Area.getFillFormat() object that contains fill formatting properties for the specified chart or shape.

```python
def getFillFormat(self) -> FillFormat
```

**Returns:** [FillFormat](../../../asposecells.api/fillformat/)

### getForegroundColor() {#getforegroundcolor}

Gets the foreground Color.

```python
def getForegroundColor(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getFormatting() {#getformatting}

Represents the formatting of the area. See FormattingType

```python
def getFormatting(self) -> int
```

**Returns:** int

### getInvertIfNegative() {#getinvertifnegative}

If the property is true and the value of chart point is a negative number, the foreground color and background color will be exchanged.

```python
def getInvertIfNegative(self) -> bool
```

**Returns:** bool

### getTransparency() {#gettransparency}

Returns or sets the degree of transparency of the area as a value from 0.0 (opaque) through 1.0 (clear).

```python
def getTransparency(self) -> float
```

**Returns:** float

### setBackgroundColor(Color) {#setbackgroundcolor}

Sets the background Color of the Area.

```python
def setBackgroundColor(self, value : Color) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Color |  |

**Returns:** None

### setForegroundColor(Color) {#setforegroundcolor}

Sets the foreground Color.

```python
def setForegroundColor(self, value : Color) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Color |  |

**Returns:** None

### setFormatting(int) {#setformatting}

Represents the formatting of the area. See FormattingType

```python
def setFormatting(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setInvertIfNegative(bool) {#setinvertifnegative}

If the property is true and the value of chart point is a negative number, the foreground color and background color will be exchanged.

```python
def setInvertIfNegative(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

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

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

