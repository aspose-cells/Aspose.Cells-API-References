---
title: "ConditionalFormattingIcon Class"
linktitle: "ConditionalFormattingIcon"
articleTitle: "ConditionalFormattingIcon"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.ConditionalFormattingIcon class. Represents the custom icon of conditional formatting rule."
type: docs
weight: 1160
url: "/python-java/asposecells.api/conditionalformattingicon/"
keywords: "ConditionalFormattingIcon, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## ConditionalFormattingIcon class

Represents  the custom  icon of conditional formatting rule.

```python
class ConditionalFormattingIcon
```

## Methods

| Name | Description |
| --- | --- |
| [getIconImageData](#geticonimagedata)(int, int) | Get the icon set data |
| [getImageData](#getimagedata)(Cell) | Gets the image data with the setting of cell. |
| [getImageData](#getimagedata_1)() | Gets the icon set data. |
| [getIndex](#getindex)() | Gets the icon's index in the icon set. |
| [getType](#gettype)() | Gets the icon set type. See IconSetType |
| [setIndex](#setindex)(int) | Sets the icon's index in the icon set. |
| [setType](#settype)(int) | Sets the icon set type. See IconSetType |

### getIconImageData(int, int) {#geticonimagedata}

Get the icon set data

```python
def getIconImageData(self, type : int, index : int) -> list[int]
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int | IconSetType. icon's type |
| index | int | icon's index |

**Returns:** list[int]

### getImageData(Cell) {#getimagedata}

Gets the image data with the setting of cell.

```python
def getImageData(self, cell : Cell) -> list[int]
```

| Parameter | Type | Description |
| --- | --- | --- |
| cell | Cell | The setting of cell. |

**Returns:** Returns the image data of icon.

### getImageData() {#getimagedata_1}

Gets the icon set data.

```python
def getImageData(self) -> list[int]
```

**Returns:** list[int]

### getIndex() {#getindex}

Gets the icon's index in the icon set.

```python
def getIndex(self) -> int
```

**Returns:** int

### getType() {#gettype}

Gets the icon set type. See IconSetType

```python
def getType(self) -> int
```

**Returns:** int

### setIndex(int) {#setindex}

Sets the icon's index in the icon set.

```python
def setIndex(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setType(int) {#settype}

Sets the icon set type. See IconSetType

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

