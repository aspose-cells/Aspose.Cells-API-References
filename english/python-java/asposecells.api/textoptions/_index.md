---
title: "TextOptions Class"
linktitle: "TextOptions"
articleTitle: "TextOptions"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.TextOptions class. Represents the text options."
type: docs
weight: 7370
url: "/python-java/asposecells.api/textoptions/"
keywords: "TextOptions, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## TextOptions class

Represents the text options.

```python
class TextOptions : Font
```

## Methods

| Name | Description |
| --- | --- |
| [equals](../../asposecells.api/font/#equals)(Font) | Checks if two fonts are equals. |
| [getArgbColor](../../asposecells.api/font/#getargbcolor)() | Gets the color with a 32-bit ARGB value. |
| [getCapsType](#getcapstype)() | Gets the caps type for texts of the shape. See TextCapsType |
| [getCharset](../../asposecells.api/font/#getcharset)() | Represent the character set. |
| [getColor](../../asposecells.api/font/#getcolor)() | Gets the Color of the font. |
| [getDoubleSize](../../asposecells.api/font/#getdoublesize)() | Gets the double size of the font. |
| [getFarEastName](#getfareastname)() | Gets the FarEast name. |
| [getFill](#getfill)() | Represents the fill format of the text. |
| [getKerning](#getkerning)() | Specifies the minimum font size at which character kerning will occur for this text run. |
| [getLanguageCode](#getlanguagecode)() | Gets the user interface language. See CountryCode |
| [getLatinName](#getlatinname)() | Gets the latin name. |
| [getName](#getname)() | Gets the name of the shape. |
| [getOutline](#getoutline)() | Represents the outline format of the text. |
| [getSchemeType](../../asposecells.api/font/#getschemetype)() | Gets the scheme type of the font. See FontSchemeType |
| [getScriptOffset](../../asposecells.api/font/#getscriptoffset)() | Gets the script offset,in unit of percentage |
| [getShadow](#getshadow)() | Represents a ShadowEffect object that specifies shadow effect for the chart element or shape. |
| [getSize](../../asposecells.api/font/#getsize)() | Gets the size of the font. |
| [getSpacing](#getspacing)() | Specifies the spacing between characters within a text run. |
| [getStrikeType](../../asposecells.api/font/#getstriketype)() | Gets the strike type of the text. See TextStrikeType |
| [getThemeColor](../../asposecells.api/font/#getthemecolor)() | Gets the theme color. |
| [getUnderline](../../asposecells.api/font/#getunderline)() | Gets the font underline type. See FontUnderlineType |
| [getUnderlineColor](#getunderlinecolor)() | Gets the color of underline. |
| [isBold](../../asposecells.api/font/#isbold)() | Gets a value indicating whether the font is bold. |
| [isItalic](../../asposecells.api/font/#isitalic)() | Gets a value indicating whether the font is italic. |
| [isNormalizeHeights](#isnormalizeheights)() | Indicates whether the normalization of height that is to be applied to the text run. |
| [isStrikeout](../../asposecells.api/font/#isstrikeout)() | Gets a value indicating whether the font is single strikeout. |
| [isSubscript](../../asposecells.api/font/#issubscript)() | Gets a value indicating whether the font is subscript. |
| [isSuperscript](../../asposecells.api/font/#issuperscript)() | Gets a value indicating whether the font is super script. |
| [setArgbColor](../../asposecells.api/font/#setargbcolor)(int) | Sets the color with a 32-bit ARGB value. |
| [setBold](../../asposecells.api/font/#setbold)(bool) | Sets a value indicating whether the font is bold. |
| [setCapsType](#setcapstype)(int) | Sets the caps type for texts of the shape. See TextCapsType |
| [setCharset](../../asposecells.api/font/#setcharset)(int) | Represent the character set. |
| [setColor](../../asposecells.api/font/#setcolor)(Color) | Sets the Color of the font. |
| [setDoubleSize](../../asposecells.api/font/#setdoublesize)(float) | Sets the double size of the font. |
| [setFarEastName](#setfareastname)(str) | Sets the FarEast name. |
| [setItalic](../../asposecells.api/font/#setitalic)(bool) | Sets a value indicating whether the font is italic. |
| [setKerning](#setkerning)(float) | Specifies the minimum font size at which character kerning will occur for this text run. |
| [setLanguageCode](#setlanguagecode)(int) | Sets the user interface language. See CountryCode |
| [setLatinName](#setlatinname)(str) | Sets the latin name. |
| [setName](#setname)(str) | Sets the name of the shape. |
| [setName](../../asposecells.api/font/#setname)(str, int) | Sets name and scheme of the font. |
| [setNormalizeHeights](#setnormalizeheights)(bool) | Indicates whether the normalization of height that is to be applied to the text run. |
| [setSchemeType](../../asposecells.api/font/#setschemetype)(int) | Sets the scheme type of the font. See FontSchemeType |
| [setScriptOffset](../../asposecells.api/font/#setscriptoffset)(float) | Sets the script offset,in unit of percentage |
| [setSize](../../asposecells.api/font/#setsize)(int) | Sets the size of the font. |
| [setSpacing](#setspacing)(float) | Specifies the spacing between characters within a text run. |
| [setStrikeType](../../asposecells.api/font/#setstriketype)(int) | Gets the strike type of the text. See TextStrikeType |
| [setStrikeout](../../asposecells.api/font/#setstrikeout)(bool) | Sets a value indicating whether the font is single strikeout. |
| [setSubscript](../../asposecells.api/font/#setsubscript)(bool) | Sets a value indicating whether the font is subscript. |
| [setSuperscript](../../asposecells.api/font/#setsuperscript)(bool) | Sets a value indicating whether the font is super script. |
| [setThemeColor](../../asposecells.api/font/#setthemecolor)(ThemeColor) | Sets the theme color. |
| [setUnderline](../../asposecells.api/font/#setunderline)(int) | Sets the font underline type. See FontUnderlineType |
| [setUnderlineColor](#setunderlinecolor)(CellsColor) | Sets the color of underline. |
| [toString](../../asposecells.api/font/#tostring)() | Returns a string represents the current Cell object. |

### getCapsType() {#getcapstype}

Gets the caps type for texts of the shape. See TextCapsType

```python
def getCapsType(self) -> int
```

**Returns:** int

### getFarEastName() {#getfareastname}

Gets the FarEast name.

```python
def getFarEastName(self) -> str
```

**Returns:** str

### getFill() {#getfill}

Represents the fill format of the text.

```python
def getFill(self) -> FillFormat
```

**Returns:** [FillFormat](../../../asposecells.api/fillformat/)

### getKerning() {#getkerning}

Specifies the minimum font size at which character kerning will occur for this text run.

```python
def getKerning(self) -> float
```

**Returns:** float

### getLanguageCode() {#getlanguagecode}

Gets the user interface language. See CountryCode

```python
def getLanguageCode(self) -> int
```

**Returns:** int

### getLatinName() {#getlatinname}

Gets the latin name.

```python
def getLatinName(self) -> str
```

**Returns:** str

### getName() {#getname}

Gets the name of the shape.

```python
def getName(self) -> str
```

**Returns:** str

### getOutline() {#getoutline}

Represents the outline format of the text.

```python
def getOutline(self) -> LineFormat
```

**Returns:** [LineFormat](../../../asposecells.api/lineformat/)

### getShadow() {#getshadow}

Represents a ShadowEffect object that specifies shadow effect for the chart element or shape.

```python
def getShadow(self) -> ShadowEffect
```

**Returns:** [ShadowEffect](../../../asposecells.api/shadoweffect/)

### getSpacing() {#getspacing}

Specifies the spacing between characters within a text run.

```python
def getSpacing(self) -> float
```

**Returns:** float

### getUnderlineColor() {#getunderlinecolor}

Gets the color of underline.

```python
def getUnderlineColor(self) -> CellsColor
```

**Returns:** [CellsColor](../../../asposecells.api/cellscolor/)

### isNormalizeHeights() {#isnormalizeheights}

Indicates whether the normalization of height that is to be applied to the text run.

```python
def isNormalizeHeights(self) -> bool
```

**Returns:** bool

### setCapsType(int) {#setcapstype}

Sets the caps type for texts of the shape. See TextCapsType

```python
def setCapsType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setFarEastName(str) {#setfareastname}

Sets the FarEast name.

```python
def setFarEastName(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setKerning(float) {#setkerning}

Specifies the minimum font size at which character kerning will occur for this text run.

```python
def setKerning(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setLanguageCode(int) {#setlanguagecode}

Sets the user interface language. See CountryCode

```python
def setLanguageCode(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setLatinName(str) {#setlatinname}

Sets the latin name.

```python
def setLatinName(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setName(str) {#setname}

Sets the name of the shape.

```python
def setName(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setNormalizeHeights(bool) {#setnormalizeheights}

Indicates whether the normalization of height that is to be applied to the text run.

```python
def setNormalizeHeights(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setSpacing(float) {#setspacing}

Specifies the spacing between characters within a text run.

```python
def setSpacing(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setUnderlineColor(CellsColor) {#setunderlinecolor}

Sets the color of underline.

```python
def setUnderlineColor(self, value : CellsColor) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CellsColor |  |

**Returns:** None

### See Also

* class [Font](../font/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

