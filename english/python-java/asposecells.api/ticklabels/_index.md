---
title: "TickLabels Class"
linktitle: "TickLabels"
articleTitle: "TickLabels"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.TickLabels class. Represents the tick-mark labels associated with tick marks on a chart axis."
type: docs
weight: 7610
url: "/python-java/asposecells.api/ticklabels/"
keywords: "TickLabels, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## TickLabels class

Represents the tick-mark labels associated with tick marks on a chart axis.

```python
class TickLabels
```

## Methods

| Name | Description |
| --- | --- |
| [getAlignmentType](#getalignmenttype)() | Gets the text alignment for the tick labels on the axis. See TickLabelAlignmentType |
| [getAutoScaleFont](#getautoscalefont)() | True if the text in the object changes font size when the object size changes. The default value is True. |
| [getBackgroundMode](#getbackgroundmode)() | Gets the display mode of the background See BackgroundMode |
| [getDirectionType](#getdirectiontype)() | Gets the direction of text. See ChartTextDirectionType |
| [getDisplayNumberFormat](#getdisplaynumberformat)() | Gets the display number format of tick labels. |
| [getFont](#getfont)() | Returns a TickLabels.getFont() object that represents the font of the specified TickLabels object. |
| [getNumber](#getnumber)() | Represents the format number for the TickLabels object. |
| [getNumberFormat](#getnumberformat)() | Represents the format string for the TickLabels object. |
| [getNumberFormatLinked](#getnumberformatlinked)() | True if the number format is linked to the cells (so that the number format changes in the labels when it changes in the cells). |
| [getOffset](#getoffset)() | Gets the distance of labels from the category axis. This applies only to the category (x) axis. |
| [getReadingOrder](#getreadingorder)() | Represents text reading order. See TextDirectionType |
| [getRotationAngle](#getrotationangle)() | Represents the text rotation angle clockwise. |
| [getTextDirection](#gettextdirection)() | :deprecated: Use TickLabels.ReadingOrder property instead. |
| [getTickLabelItems](#getticklabelitems)() | Gets the display tick labels of the axis. |
| [isAutomaticRotation](#isautomaticrotation)() | Indicates whether the rotation angle is automatic |
| [setAlignmentType](#setalignmenttype)(int) | Sets the text alignment for the tick labels on the axis. See TickLabelAlignmentType |
| [setAutoScaleFont](#setautoscalefont)(bool) | True if the text in the object changes font size when the object size changes. The default value is True. |
| [setAutomaticRotation](#setautomaticrotation)(bool) | Indicates whether the rotation angle is automatic |
| [setBackgroundMode](#setbackgroundmode)(int) | Sets the display mode of the background See BackgroundMode |
| [setDirectionType](#setdirectiontype)(int) | Sets the direction of text. See ChartTextDirectionType |
| [setNumber](#setnumber)(int) | Represents the format number for the TickLabels object. |
| [setNumberFormat](#setnumberformat)(str) | Represents the format string for the TickLabels object. |
| [setNumberFormatLinked](#setnumberformatlinked)(bool) | True if the number format is linked to the cells (so that the number format changes in the labels when it changes in the cells). |
| [setOffset](#setoffset)(int) | Sets the distance of labels from the category axis. This applies only to the category (x) axis. |
| [setReadingOrder](#setreadingorder)(int) | Represents text reading order. See TextDirectionType |
| [setRotationAngle](#setrotationangle)(int) | Represents the text rotation angle clockwise. |
| [setTextDirection](#settextdirection)(int) | :deprecated: Use TickLabels.ReadingOrder property instead. |

### getAlignmentType() {#getalignmenttype}

Gets the text alignment for the tick labels on the axis. See TickLabelAlignmentType

```python
def getAlignmentType(self) -> int
```

**Returns:** int

### getAutoScaleFont() {#getautoscalefont}

True if the text in the object changes font size when the object size changes. The default value is True.

```python
def getAutoScaleFont(self) -> bool
```

**Returns:** bool

### getBackgroundMode() {#getbackgroundmode}

Gets the display mode of the background See BackgroundMode

```python
def getBackgroundMode(self) -> int
```

**Returns:** int

### getDirectionType() {#getdirectiontype}

Gets the direction of text. See ChartTextDirectionType

```python
def getDirectionType(self) -> int
```

**Returns:** int

### getDisplayNumberFormat() {#getdisplaynumberformat}

Gets the display number format of tick labels.

```python
def getDisplayNumberFormat(self) -> str
```

**Returns:** str

### getFont() {#getfont}

Returns a TickLabels.getFont() object that represents the font of the specified TickLabels object.

```python
def getFont(self) -> Font
```

**Returns:** [Font](../../../asposecells.api/font/)

### getNumber() {#getnumber}

Represents the format number for the TickLabels object.

```python
def getNumber(self) -> int
```

**Returns:** int

### getNumberFormat() {#getnumberformat}

Represents the format string for the TickLabels object.

```python
def getNumberFormat(self) -> str
```

**Returns:** str

### getNumberFormatLinked() {#getnumberformatlinked}

True if the number format is linked to the cells (so that the number format changes in the labels when it changes in the cells).

```python
def getNumberFormatLinked(self) -> bool
```

**Returns:** bool

### getOffset() {#getoffset}

Gets the distance of labels from the category axis. This applies only to the category (x) axis.

```python
def getOffset(self) -> int
```

**Returns:** int

### getReadingOrder() {#getreadingorder}

Represents text reading order. See TextDirectionType

```python
def getReadingOrder(self) -> int
```

**Returns:** int

### getRotationAngle() {#getrotationangle}

Represents the text rotation angle clockwise.

```python
def getRotationAngle(self) -> int
```

**Returns:** int

### getTextDirection() {#gettextdirection}

:deprecated: Use TickLabels.ReadingOrder property instead.

```python
def getTextDirection(self) -> int
```

**Returns:** int

### getTickLabelItems() {#getticklabelitems}

Gets the display tick labels of the axis.

```python
def getTickLabelItems(self) -> list[TickLabelItem]
```

**Returns:** list[TickLabelItem]

### isAutomaticRotation() {#isautomaticrotation}

Indicates whether the rotation angle is automatic

```python
def isAutomaticRotation(self) -> bool
```

**Returns:** bool

### setAlignmentType(int) {#setalignmenttype}

Sets the text alignment for the tick labels on the axis. See TickLabelAlignmentType

```python
def setAlignmentType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setAutoScaleFont(bool) {#setautoscalefont}

True if the text in the object changes font size when the object size changes. The default value is True.

```python
def setAutoScaleFont(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setAutomaticRotation(bool) {#setautomaticrotation}

Indicates whether the rotation angle is automatic

```python
def setAutomaticRotation(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setBackgroundMode(int) {#setbackgroundmode}

Sets the display mode of the background See BackgroundMode

```python
def setBackgroundMode(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setDirectionType(int) {#setdirectiontype}

Sets the direction of text. See ChartTextDirectionType

```python
def setDirectionType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setNumber(int) {#setnumber}

Represents the format number for the TickLabels object.

```python
def setNumber(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setNumberFormat(str) {#setnumberformat}

Represents the format string for the TickLabels object.

```python
def setNumberFormat(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setNumberFormatLinked(bool) {#setnumberformatlinked}

True if the number format is linked to the cells (so that the number format changes in the labels when it changes in the cells).

```python
def setNumberFormatLinked(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setOffset(int) {#setoffset}

Sets the distance of labels from the category axis. This applies only to the category (x) axis.

```python
def setOffset(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setReadingOrder(int) {#setreadingorder}

Represents text reading order. See TextDirectionType

```python
def setReadingOrder(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setRotationAngle(int) {#setrotationangle}

Represents the text rotation angle clockwise.

```python
def setRotationAngle(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setTextDirection(int) {#settextdirection}

:deprecated: Use TickLabels.ReadingOrder property instead.

```python
def setTextDirection(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

