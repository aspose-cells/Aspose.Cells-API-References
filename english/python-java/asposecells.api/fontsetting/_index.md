---
title: "FontSetting Class"
linktitle: "FontSetting"
articleTitle: "FontSetting"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.FontSetting class. Represents a range of characters within the cell text."
type: docs
weight: 2710
url: "/python-java/asposecells.api/fontsetting/"
keywords: "FontSetting, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## FontSetting class

Represents a range of characters within the cell text.

```python
class FontSetting
```

## Constructors

| Name | Description |
| --- | --- |
| [FontSetting](#constructor)(int, int, WorksheetCollection) | Initializes a new instance of the FontSetting class. |

## Methods

| Name | Description |
| --- | --- |
| [getFont](#getfont)() | Returns the font of this object. |
| [getLength](#getlength)() | Gets the length of the characters. |
| [getStartIndex](#getstartindex)() | Gets the start index of the characters. |
| [getTextOptions](#gettextoptions)() | Returns the text options. |
| [getType](#gettype)() | Gets the type of text node. See TextNodeType |
| [setWordArtStyle](#setwordartstyle)(int) | Sets the preset WordArt style. |

### FontSetting(int, int, WorksheetCollection) {#constructor}

Initializes a new instance of the FontSetting class.

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |
| value2 | int |  |
| worksheetCollection | WorksheetCollection |  |

### getFont() {#getfont}

Returns the font of this object.

```python
def getFont(self) -> Font
```

**Returns:** [Font](../../../asposecells.api/font/)

### getLength() {#getlength}

Gets the length of the characters.

```python
def getLength(self) -> int
```

**Returns:** int

### getStartIndex() {#getstartindex}

Gets the start index of the characters.

```python
def getStartIndex(self) -> int
```

**Returns:** int

### getTextOptions() {#gettextoptions}

Returns the text options.

```python
def getTextOptions(self) -> TextOptions
```

**Returns:** [TextOptions](../../../asposecells.api/textoptions/)

### getType() {#gettype}

Gets the type of text node. See TextNodeType

```python
def getType(self) -> int
```

**Returns:** int

### setWordArtStyle(int) {#setwordartstyle}

Sets the preset WordArt style.

```python
def setWordArtStyle(self, style : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| style | int | PresetWordArtStyle. The preset WordArt style. |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

