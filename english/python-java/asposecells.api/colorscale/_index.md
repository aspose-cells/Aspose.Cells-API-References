---
title: "ColorScale Class"
linktitle: "ColorScale"
articleTitle: "ColorScale"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.ColorScale class. Describe the ColorScale conditional formatting rule. This conditional formatting rule creates a gradated color scale on the..."
type: docs
weight: 1040
url: "/python-java/asposecells.api/colorscale/"
keywords: "ColorScale, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## ColorScale class

Describe the ColorScale conditional formatting rule. This conditional formatting rule creates a gradated color scale on the cells.

```python
class ColorScale
```

## Methods

| Name | Description |
| --- | --- |
| [getIs3ColorScale](#getis3colorscale)() | Indicates whether conditional formatting is 3 color scale. |
| [getMaxCfvo](#getmaxcfvo)() | Gets this ColorScale's max value object. Cannot set null or CFValueObject with type FormatConditionValueType.Min to it. |
| [getMaxColor](#getmaxcolor)() | Gets the gradient color for the maximum value in the range. |
| [getMidCfvo](#getmidcfvo)() | Gets this ColorScale's mid value object. Cannot set CFValueObject with type FormatConditionValueType.Max or FormatConditionValueType.Min to it. |
| [getMidColor](#getmidcolor)() | Gets the gradient color for the middle value in the range. |
| [getMinCfvo](#getmincfvo)() | Gets this ColorScale's min value object. Cannot set null or CFValueObject with type FormatConditionValueType.Max to it. |
| [getMinColor](#getmincolor)() | Gets the gradient color for the minimum value in the range. |
| [setIs3ColorScale](#setis3colorscale)(bool) | Indicates whether conditional formatting is 3 color scale. |
| [setMaxColor](#setmaxcolor)(Color) | Sets the gradient color for the maximum value in the range. |
| [setMidColor](#setmidcolor)(Color) | Sets the gradient color for the middle value in the range. |
| [setMinColor](#setmincolor)(Color) | Sets the gradient color for the minimum value in the range. |

### getIs3ColorScale() {#getis3colorscale}

Indicates whether conditional formatting is 3 color scale.

```python
def getIs3ColorScale(self) -> bool
```

**Returns:** bool

### getMaxCfvo() {#getmaxcfvo}

Gets this ColorScale's max value object. Cannot set null or CFValueObject with type FormatConditionValueType.Min to it.

```python
def getMaxCfvo(self) -> ConditionalFormattingValue
```

**Returns:** [ConditionalFormattingValue](../../../asposecells.api/conditionalformattingvalue/)

### getMaxColor() {#getmaxcolor}

Gets the gradient color for the maximum value in the range.

```python
def getMaxColor(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getMidCfvo() {#getmidcfvo}

Gets this ColorScale's mid value object. Cannot set CFValueObject with type FormatConditionValueType.Max or FormatConditionValueType.Min to it.

```python
def getMidCfvo(self) -> ConditionalFormattingValue
```

**Returns:** [ConditionalFormattingValue](../../../asposecells.api/conditionalformattingvalue/)

### getMidColor() {#getmidcolor}

Gets the gradient color for the middle value in the range.

```python
def getMidColor(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getMinCfvo() {#getmincfvo}

Gets this ColorScale's min value object. Cannot set null or CFValueObject with type FormatConditionValueType.Max to it.

```python
def getMinCfvo(self) -> ConditionalFormattingValue
```

**Returns:** [ConditionalFormattingValue](../../../asposecells.api/conditionalformattingvalue/)

### getMinColor() {#getmincolor}

Gets the gradient color for the minimum value in the range.

```python
def getMinColor(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### setIs3ColorScale(bool) {#setis3colorscale}

Indicates whether conditional formatting is 3 color scale.

```python
def setIs3ColorScale(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setMaxColor(Color) {#setmaxcolor}

Sets the gradient color for the maximum value in the range.

```python
def setMaxColor(self, value : Color) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Color |  |

**Returns:** None

### setMidColor(Color) {#setmidcolor}

Sets the gradient color for the middle value in the range.

```python
def setMidColor(self, value : Color) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Color |  |

**Returns:** None

### setMinColor(Color) {#setmincolor}

Sets the gradient color for the minimum value in the range.

```python
def setMinColor(self, value : Color) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Color |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

