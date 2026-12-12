---
title: "RenderingWatermark Class"
linktitle: "RenderingWatermark"
articleTitle: "RenderingWatermark"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.RenderingWatermark class. Watermark for rendering."
type: docs
weight: 5930
url: "/python-java/asposecells.api/renderingwatermark/"
keywords: "RenderingWatermark, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## RenderingWatermark class

Watermark for rendering.

```python
class RenderingWatermark
```

## Constructors

| Name | Description |
| --- | --- |
| [RenderingWatermark](#constructor)(str, RenderingFont) | Initializes a new instance of the RenderingWatermark class. |
| [RenderingWatermark](#constructor_1)(list[int]) | Initializes a new instance of the RenderingWatermark class. |

## Methods

| Name | Description |
| --- | --- |
| [getFont](#getfont)() | Gets font of the watermark. |
| [getHAlignment](#gethalignment)() | Gets horizontal alignment of the watermark to the page. See TextAlignmentType |
| [getImage](#getimage)() | Gets image of the watermark. |
| [getOffsetX](#getoffsetx)() | Gets offset value to RenderingWatermark.getHAlignment() |
| [getOffsetY](#getoffsety)() | Gets offset value to RenderingWatermark.getVAlignment() |
| [getOpacity](#getopacity)() | Gets opacity of the watermark in range [0, 1]. |
| [getRotation](#getrotation)() | Gets roation of the watermark in degrees. |
| [getScaleToPagePercent](#getscaletopagepercent)() | Gets scale relative to target page in percent. |
| [getText](#gettext)() | Gets text of the watermark. |
| [getVAlignment](#getvalignment)() | Gets vertical alignment of the watermark to the page. See TextAlignmentType |
| [isBackground](#isbackground)() | Indicates whether the watermark is placed behind page contents. |
| [setBackground](#setbackground)(bool) | Indicates whether the watermark is placed behind page contents. |
| [setHAlignment](#sethalignment)(int) | Sets horizontal alignment of the watermark to the page. See TextAlignmentType |
| [setOffsetX](#setoffsetx)(float) | Sets offset value to RenderingWatermark.getHAlignment() |
| [setOffsetY](#setoffsety)(float) | Sets offset value to RenderingWatermark.getVAlignment() |
| [setOpacity](#setopacity)(float) | Sets opacity of the watermark in range [0, 1]. |
| [setRotation](#setrotation)(float) | Sets roation of the watermark in degrees. |
| [setScaleToPagePercent](#setscaletopagepercent)(int) | Sets scale relative to target page in percent. |
| [setVAlignment](#setvalignment)(int) | Sets vertical alignment of the watermark to the page. See TextAlignmentType |

### RenderingWatermark(str, RenderingFont) {#constructor}

Initializes a new instance of the RenderingWatermark class.

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |
| renderingFont | RenderingFont |  |

### RenderingWatermark(list[int]) {#constructor_1}

Initializes a new instance of the RenderingWatermark class.

| Parameter | Type | Description |
| --- | --- | --- |
| values | list[int] |  |

### getFont() {#getfont}

Gets font of the watermark.

```python
def getFont(self) -> RenderingFont
```

**Returns:** [RenderingFont](../../../asposecells.api/renderingfont/)

### getHAlignment() {#gethalignment}

Gets horizontal alignment of the watermark to the page. See TextAlignmentType

```python
def getHAlignment(self) -> int
```

**Returns:** int

### getImage() {#getimage}

Gets image of the watermark.

```python
def getImage(self) -> list[int]
```

**Returns:** list[int]

### getOffsetX() {#getoffsetx}

Gets offset value to RenderingWatermark.getHAlignment()

```python
def getOffsetX(self) -> float
```

**Returns:** float

### getOffsetY() {#getoffsety}

Gets offset value to RenderingWatermark.getVAlignment()

```python
def getOffsetY(self) -> float
```

**Returns:** float

### getOpacity() {#getopacity}

Gets opacity of the watermark in range [0, 1].

```python
def getOpacity(self) -> float
```

**Returns:** float

### getRotation() {#getrotation}

Gets roation of the watermark in degrees.

```python
def getRotation(self) -> float
```

**Returns:** float

### getScaleToPagePercent() {#getscaletopagepercent}

Gets scale relative to target page in percent.

```python
def getScaleToPagePercent(self) -> int
```

**Returns:** int

### getText() {#gettext}

Gets text of the watermark.

```python
def getText(self) -> str
```

**Returns:** str

### getVAlignment() {#getvalignment}

Gets vertical alignment of the watermark to the page. See TextAlignmentType

```python
def getVAlignment(self) -> int
```

**Returns:** int

### isBackground() {#isbackground}

Indicates whether the watermark is placed behind page contents.

```python
def isBackground(self) -> bool
```

**Returns:** bool

### setBackground(bool) {#setbackground}

Indicates whether the watermark is placed behind page contents.

```python
def setBackground(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setHAlignment(int) {#sethalignment}

Sets horizontal alignment of the watermark to the page. See TextAlignmentType

```python
def setHAlignment(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setOffsetX(float) {#setoffsetx}

Sets offset value to RenderingWatermark.getHAlignment()

```python
def setOffsetX(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setOffsetY(float) {#setoffsety}

Sets offset value to RenderingWatermark.getVAlignment()

```python
def setOffsetY(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setOpacity(float) {#setopacity}

Sets opacity of the watermark in range [0, 1].

```python
def setOpacity(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setRotation(float) {#setrotation}

Sets roation of the watermark in degrees.

```python
def setRotation(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setScaleToPagePercent(int) {#setscaletopagepercent}

Sets scale relative to target page in percent.

```python
def setScaleToPagePercent(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setVAlignment(int) {#setvalignment}

Sets vertical alignment of the watermark to the page. See TextAlignmentType

```python
def setVAlignment(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

