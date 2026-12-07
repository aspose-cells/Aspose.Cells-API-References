---
title: "Font Class"
linktitle: "Font"
articleTitle: "Font"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.Font class. Encapsulates the font object used in a spreadsheet."
type: docs
weight: 2660
url: "/python-java/asposecells.api/font/"
keywords: "Font, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## Font class

Encapsulates the font object used in a spreadsheet.

```python
class Font
```

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Font) | Checks if two fonts are equals. |
| [getArgbColor](#getargbcolor)() | Gets the color with a 32-bit ARGB value. |
| [getCapsType](#getcapstype)() | :deprecated: Use TextOptions.CapsType property instead. |
| [getCharset](#getcharset)() | Represent the character set. |
| [getColor](#getcolor)() | Gets the Color of the font. |
| [getDoubleSize](#getdoublesize)() | Gets the double size of the font. |
| [getName](#getname)() | Gets the name of the Font. |
| [getSchemeType](#getschemetype)() | Gets the scheme type of the font. See FontSchemeType |
| [getScriptOffset](#getscriptoffset)() | Gets the script offset,in unit of percentage |
| [getSize](#getsize)() | Gets the size of the font. |
| [getStrikeType](#getstriketype)() | Gets the strike type of the text. See TextStrikeType |
| [getThemeColor](#getthemecolor)() | Gets the theme color. |
| [getUnderline](#getunderline)() | Gets the font underline type. See FontUnderlineType |
| [isBold](#isbold)() | Gets a value indicating whether the font is bold. |
| [isItalic](#isitalic)() | Gets a value indicating whether the font is italic. |
| [isNormalizeHeights](#isnormalizeheights)() | :deprecated: Use TextOptions.IsNormalizeHeights property instead. |
| [isStrikeout](#isstrikeout)() | Gets a value indicating whether the font is single strikeout. |
| [isSubscript](#issubscript)() | Gets a value indicating whether the font is subscript. |
| [isSuperscript](#issuperscript)() | Gets a value indicating whether the font is super script. |
| [setArgbColor](#setargbcolor)(int) | Sets the color with a 32-bit ARGB value. |
| [setBold](#setbold)(bool) | Sets a value indicating whether the font is bold. |
| [setCapsType](#setcapstype)(int) | :deprecated: Use TextOptions.CapsType property instead. |
| [setCharset](#setcharset)(int) | Represent the character set. |
| [setColor](#setcolor)(Color) | Sets the Color of the font. |
| [setDoubleSize](#setdoublesize)(float) | Sets the double size of the font. |
| [setItalic](#setitalic)(bool) | Sets a value indicating whether the font is italic. |
| [setName](#setname)(str) | Sets the name of the Font. |
| [setName](#setname_1)(str, int) | Sets name and scheme of the font. |
| [setNormalizeHeights](#setnormalizeheights)(bool) | :deprecated: Use TextOptions.IsNormalizeHeights property instead. |
| [setSchemeType](#setschemetype)(int) | Sets the scheme type of the font. See FontSchemeType |
| [setScriptOffset](#setscriptoffset)(float) | Sets the script offset,in unit of percentage |
| [setSize](#setsize)(int) | Sets the size of the font. |
| [setStrikeType](#setstriketype)(int) | Gets the strike type of the text. See TextStrikeType |
| [setStrikeout](#setstrikeout)(bool) | Sets a value indicating whether the font is single strikeout. |
| [setSubscript](#setsubscript)(bool) | Sets a value indicating whether the font is subscript. |
| [setSuperscript](#setsuperscript)(bool) | Sets a value indicating whether the font is super script. |
| [setThemeColor](#setthemecolor)(ThemeColor) | Sets the theme color. |
| [setUnderline](#setunderline)(int) | Sets the font underline type. See FontUnderlineType |
| [toString](#tostring)() | Returns a string represents the current Cell object. |

### equals(Font) {#equals}

Checks if two fonts are equals.

```python
def equals(self, font : Font) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| font | Font | Compared font object. |

**Returns:** True if equal to the compared font object.

### getArgbColor() {#getargbcolor}

Gets the color with a 32-bit ARGB value.

```python
def getArgbColor(self) -> int
```

**Returns:** int

### getCapsType() {#getcapstype}

:deprecated: Use TextOptions.CapsType property instead.

```python
def getCapsType(self) -> int
```

**Returns:** int

### getCharset() {#getcharset}

Represent the character set.

```python
def getCharset(self) -> int
```

**Returns:** int

### getColor() {#getcolor}

Gets the Color of the font.

```python
def getColor(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getDoubleSize() {#getdoublesize}

Gets the double size of the font.

```python
def getDoubleSize(self) -> float
```

**Returns:** float

### getName() {#getname}

Gets the name of the Font.

```python
def getName(self) -> str
```

**Returns:** str

### getSchemeType() {#getschemetype}

Gets the scheme type of the font. See FontSchemeType

```python
def getSchemeType(self) -> int
```

**Returns:** int

### getScriptOffset() {#getscriptoffset}

Gets the script offset,in unit of percentage

```python
def getScriptOffset(self) -> float
```

**Returns:** float

### getSize() {#getsize}

Gets the size of the font.

```python
def getSize(self) -> int
```

**Returns:** int

### getStrikeType() {#getstriketype}

Gets the strike type of the text. See TextStrikeType

```python
def getStrikeType(self) -> int
```

**Returns:** int

### getThemeColor() {#getthemecolor}

Gets the theme color.

```python
def getThemeColor(self) -> ThemeColor
```

**Returns:** [ThemeColor](../../../asposecells.api/themecolor/)

### getUnderline() {#getunderline}

Gets the font underline type. See FontUnderlineType

```python
def getUnderline(self) -> int
```

**Returns:** int

### isBold() {#isbold}

Gets a value indicating whether the font is bold.

```python
def isBold(self) -> bool
```

**Returns:** bool

### isItalic() {#isitalic}

Gets a value indicating whether the font is italic.

```python
def isItalic(self) -> bool
```

**Returns:** bool

### isNormalizeHeights() {#isnormalizeheights}

:deprecated: Use TextOptions.IsNormalizeHeights property instead.

```python
def isNormalizeHeights(self) -> bool
```

**Returns:** bool

### isStrikeout() {#isstrikeout}

Gets a value indicating whether the font is single strikeout.

```python
def isStrikeout(self) -> bool
```

**Returns:** bool

### isSubscript() {#issubscript}

Gets a value indicating whether the font is subscript.

```python
def isSubscript(self) -> bool
```

**Returns:** bool

### isSuperscript() {#issuperscript}

Gets a value indicating whether the font is super script.

```python
def isSuperscript(self) -> bool
```

**Returns:** bool

### setArgbColor(int) {#setargbcolor}

Sets the color with a 32-bit ARGB value.

```python
def setArgbColor(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setBold(bool) {#setbold}

Sets a value indicating whether the font is bold.

```python
def setBold(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setCapsType(int) {#setcapstype}

:deprecated: Use TextOptions.CapsType property instead.

```python
def setCapsType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setCharset(int) {#setcharset}

Represent the character set.

```python
def setCharset(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setColor(Color) {#setcolor}

Sets the Color of the font.

```python
def setColor(self, value : Color) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Color |  |

**Returns:** None

### setDoubleSize(float) {#setdoublesize}

Sets the double size of the font.

```python
def setDoubleSize(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setItalic(bool) {#setitalic}

Sets a value indicating whether the font is italic.

```python
def setItalic(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setName(str) {#setname}

Sets the name of the Font.

```python
def setName(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setName(str, int) {#setname_1}

Sets name and scheme of the font.

```python
def setName(self, name : str, type : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str |  |
| type | int | FontSchemeType. |

**Returns:** None

### setNormalizeHeights(bool) {#setnormalizeheights}

:deprecated: Use TextOptions.IsNormalizeHeights property instead.

```python
def setNormalizeHeights(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setSchemeType(int) {#setschemetype}

Sets the scheme type of the font. See FontSchemeType

```python
def setSchemeType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setScriptOffset(float) {#setscriptoffset}

Sets the script offset,in unit of percentage

```python
def setScriptOffset(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setSize(int) {#setsize}

Sets the size of the font.

```python
def setSize(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setStrikeType(int) {#setstriketype}

Gets the strike type of the text. See TextStrikeType

```python
def setStrikeType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setStrikeout(bool) {#setstrikeout}

Sets a value indicating whether the font is single strikeout.

```python
def setStrikeout(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setSubscript(bool) {#setsubscript}

Sets a value indicating whether the font is subscript.

```python
def setSubscript(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setSuperscript(bool) {#setsuperscript}

Sets a value indicating whether the font is super script.

```python
def setSuperscript(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setThemeColor(ThemeColor) {#setthemecolor}

Sets the theme color.

```python
def setThemeColor(self, value : ThemeColor) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | ThemeColor |  |

**Returns:** None

### setUnderline(int) {#setunderline}

Sets the font underline type. See FontUnderlineType

```python
def setUnderline(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### toString() {#tostring}

Returns a string represents the current Cell object.

```python
def toString(self) -> str
```

**Returns:** str

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

