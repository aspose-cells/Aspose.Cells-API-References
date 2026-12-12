---
title: "TextParagraph Class"
linktitle: "TextParagraph"
articleTitle: "TextParagraph"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.TextParagraph class. Represents the text paragraph setting."
type: docs
weight: 7400
url: "/python-java/asposecells.api/textparagraph/"
keywords: "TextParagraph, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## TextParagraph class

Represents the text paragraph setting.

```python
class TextParagraph : FontSetting
```

## Methods

| Name | Description |
| --- | --- |
| [getAlignmentType](#getalignmenttype)() | Gets the text horizontal alignment type of the paragraph. See TextAlignmentType |
| [getBullet](#getbullet)() | Gets the bullet. |
| [getChildren](#getchildren)() | Gets all text runs in this paragraph. If this paragraph is empty, return paragraph itself. |
| [getDefaultTabSize](#getdefaulttabsize)() | Gets the default size for a tab character within this paragraph. |
| [getFirstLineIndent](#getfirstlineindent)() | Specifies the indent size that will be applied to the first line of text in the paragraph. |
| [getFont](../../asposecells.api/fontsetting/#getfont)() | Returns the font of this object. |
| [getFontAlignType](#getfontaligntype)() | Determines where vertically on a line of text the actual words are positioned. This deals with vertical placement of the characters with respect to the baselines. See TextFontAlignType |
| [getLeftMargin](#getleftmargin)() | Specifies the left margin of the paragraph. |
| [getLength](../../asposecells.api/fontsetting/#getlength)() | Gets the length of the characters. |
| [getLineSpace](#getlinespace)() | Gets the amount of vertical white space that will be used within a paragraph. |
| [getLineSpaceSizeType](#getlinespacesizetype)() | Gets the amount of vertical white space that will be used within a paragraph. See LineSpaceSizeType |
| [getRightMargin](#getrightmargin)() | Specifies the right margin of the paragraph. |
| [getSpaceAfter](#getspaceafter)() | Gets the amount of vertical white space that will be present after a paragraph. |
| [getSpaceAfterSizeType](#getspaceaftersizetype)() | Gets the amount of vertical white space that will be present after a paragraph. See LineSpaceSizeType |
| [getSpaceBefore](#getspacebefore)() | Gets the amount of vertical white space that will be present before a paragraph. |
| [getSpaceBeforeSizeType](#getspacebeforesizetype)() | Gets the amount of vertical white space that will be present before a paragraph. See LineSpaceSizeType |
| [getStartIndex](../../asposecells.api/fontsetting/#getstartindex)() | Gets the start index of the characters. |
| [getStops](#getstops)() | Gets tab stop list. |
| [getTextOptions](../../asposecells.api/fontsetting/#gettextoptions)() | Returns the text options. |
| [getType](#gettype)() | Gets the type of text node. See TextNodeType |
| [isEastAsianLineBreak](#iseastasianlinebreak)() | Specifies whether an East Asian word can be broken in half and wrapped onto the next line without a hyphen being added. |
| [isHangingPunctuation](#ishangingpunctuation)() | Specifies whether punctuation is to be forcefully laid out on a line of text or put on a different line of text. |
| [isLatinLineBreak](#islatinlinebreak)() | Specifies whether a Latin word can be broken in half and wrapped onto the next line without a hyphen being added. |
| [setAlignmentType](#setalignmenttype)(int) | Sets the text horizontal alignment type of the paragraph. See TextAlignmentType |
| [setDefaultTabSize](#setdefaulttabsize)(float) | Sets the default size for a tab character within this paragraph. |
| [setEastAsianLineBreak](#seteastasianlinebreak)(bool) | Specifies whether an East Asian word can be broken in half and wrapped onto the next line without a hyphen being added. |
| [setFirstLineIndent](#setfirstlineindent)(float) | Specifies the indent size that will be applied to the first line of text in the paragraph. |
| [setFontAlignType](#setfontaligntype)(int) | Determines where vertically on a line of text the actual words are positioned. This deals with vertical placement of the characters with respect to the baselines. See TextFontAlignType |
| [setHangingPunctuation](#sethangingpunctuation)(bool) | Specifies whether punctuation is to be forcefully laid out on a line of text or put on a different line of text. |
| [setLatinLineBreak](#setlatinlinebreak)(bool) | Specifies whether a Latin word can be broken in half and wrapped onto the next line without a hyphen being added. |
| [setLeftMargin](#setleftmargin)(float) | Specifies the left margin of the paragraph. |
| [setLineSpace](#setlinespace)(float) | Sets the amount of vertical white space that will be used within a paragraph. |
| [setLineSpaceSizeType](#setlinespacesizetype)(int) | Sets the amount of vertical white space that will be used within a paragraph. See LineSpaceSizeType |
| [setRightMargin](#setrightmargin)(float) | Specifies the right margin of the paragraph. |
| [setSpaceAfter](#setspaceafter)(float) | Sets the amount of vertical white space that will be present after a paragraph. |
| [setSpaceAfterSizeType](#setspaceaftersizetype)(int) | Sets the amount of vertical white space that will be present after a paragraph. See LineSpaceSizeType |
| [setSpaceBefore](#setspacebefore)(float) | Sets the amount of vertical white space that will be present before a paragraph. |
| [setSpaceBeforeSizeType](#setspacebeforesizetype)(int) | Sets the amount of vertical white space that will be present before a paragraph. See LineSpaceSizeType |
| [setWordArtStyle](../../asposecells.api/fontsetting/#setwordartstyle)(int) | Sets the preset WordArt style. |

### getAlignmentType() {#getalignmenttype}

Gets the text horizontal alignment type of the paragraph. See TextAlignmentType

```python
def getAlignmentType(self) -> int
```

**Returns:** int

### getBullet() {#getbullet}

Gets the bullet.

```python
def getBullet(self) -> Bullet
```

**Returns:** [Bullet](../../../asposecells.api/bullet/)

### getChildren() {#getchildren}

Gets all text runs in this paragraph. If this paragraph is empty, return paragraph itself.

```python
def getChildren(self) -> list[FontSetting]
```

**Returns:** list[FontSetting]

### getDefaultTabSize() {#getdefaulttabsize}

Gets the default size for a tab character within this paragraph.

```python
def getDefaultTabSize(self) -> float
```

**Returns:** float

### getFirstLineIndent() {#getfirstlineindent}

Specifies the indent size that will be applied to the first line of text in the paragraph.

```python
def getFirstLineIndent(self) -> float
```

**Returns:** float

### getFontAlignType() {#getfontaligntype}

Determines where vertically on a line of text the actual words are positioned. This deals with vertical placement of the characters with respect to the baselines. See TextFontAlignType

```python
def getFontAlignType(self) -> int
```

**Returns:** int

### getLeftMargin() {#getleftmargin}

Specifies the left margin of the paragraph.

```python
def getLeftMargin(self) -> float
```

**Returns:** float

### getLineSpace() {#getlinespace}

Gets the amount of vertical white space that will be used within a paragraph.

```python
def getLineSpace(self) -> float
```

**Returns:** float

### getLineSpaceSizeType() {#getlinespacesizetype}

Gets the amount of vertical white space that will be used within a paragraph. See LineSpaceSizeType

```python
def getLineSpaceSizeType(self) -> int
```

**Returns:** int

### getRightMargin() {#getrightmargin}

Specifies the right margin of the paragraph.

```python
def getRightMargin(self) -> float
```

**Returns:** float

### getSpaceAfter() {#getspaceafter}

Gets the amount of vertical white space that will be present after a paragraph.

```python
def getSpaceAfter(self) -> float
```

**Returns:** float

### getSpaceAfterSizeType() {#getspaceaftersizetype}

Gets the amount of vertical white space that will be present after a paragraph. See LineSpaceSizeType

```python
def getSpaceAfterSizeType(self) -> int
```

**Returns:** int

### getSpaceBefore() {#getspacebefore}

Gets the amount of vertical white space that will be present before a paragraph.

```python
def getSpaceBefore(self) -> float
```

**Returns:** float

### getSpaceBeforeSizeType() {#getspacebeforesizetype}

Gets the amount of vertical white space that will be present before a paragraph. See LineSpaceSizeType

```python
def getSpaceBeforeSizeType(self) -> int
```

**Returns:** int

### getStops() {#getstops}

Gets tab stop list.

```python
def getStops(self) -> TextTabStopCollection
```

**Returns:** [TextTabStopCollection](../../../asposecells.api/texttabstopcollection/)

### getType() {#gettype}

Gets the type of text node. See TextNodeType

```python
def getType(self) -> int
```

**Returns:** int

### isEastAsianLineBreak() {#iseastasianlinebreak}

Specifies whether an East Asian word can be broken in half and wrapped onto the next line without a hyphen being added.

```python
def isEastAsianLineBreak(self) -> bool
```

**Returns:** bool

### isHangingPunctuation() {#ishangingpunctuation}

Specifies whether punctuation is to be forcefully laid out on a line of text or put on a different line of text.

```python
def isHangingPunctuation(self) -> bool
```

**Returns:** bool

### isLatinLineBreak() {#islatinlinebreak}

Specifies whether a Latin word can be broken in half and wrapped onto the next line without a hyphen being added.

```python
def isLatinLineBreak(self) -> bool
```

**Returns:** bool

### setAlignmentType(int) {#setalignmenttype}

Sets the text horizontal alignment type of the paragraph. See TextAlignmentType

```python
def setAlignmentType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setDefaultTabSize(float) {#setdefaulttabsize}

Sets the default size for a tab character within this paragraph.

```python
def setDefaultTabSize(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setEastAsianLineBreak(bool) {#seteastasianlinebreak}

Specifies whether an East Asian word can be broken in half and wrapped onto the next line without a hyphen being added.

```python
def setEastAsianLineBreak(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setFirstLineIndent(float) {#setfirstlineindent}

Specifies the indent size that will be applied to the first line of text in the paragraph.

```python
def setFirstLineIndent(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setFontAlignType(int) {#setfontaligntype}

Determines where vertically on a line of text the actual words are positioned. This deals with vertical placement of the characters with respect to the baselines. See TextFontAlignType

```python
def setFontAlignType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setHangingPunctuation(bool) {#sethangingpunctuation}

Specifies whether punctuation is to be forcefully laid out on a line of text or put on a different line of text.

```python
def setHangingPunctuation(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setLatinLineBreak(bool) {#setlatinlinebreak}

Specifies whether a Latin word can be broken in half and wrapped onto the next line without a hyphen being added.

```python
def setLatinLineBreak(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setLeftMargin(float) {#setleftmargin}

Specifies the left margin of the paragraph.

```python
def setLeftMargin(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setLineSpace(float) {#setlinespace}

Sets the amount of vertical white space that will be used within a paragraph.

```python
def setLineSpace(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setLineSpaceSizeType(int) {#setlinespacesizetype}

Sets the amount of vertical white space that will be used within a paragraph. See LineSpaceSizeType

```python
def setLineSpaceSizeType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setRightMargin(float) {#setrightmargin}

Specifies the right margin of the paragraph.

```python
def setRightMargin(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setSpaceAfter(float) {#setspaceafter}

Sets the amount of vertical white space that will be present after a paragraph.

```python
def setSpaceAfter(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setSpaceAfterSizeType(int) {#setspaceaftersizetype}

Sets the amount of vertical white space that will be present after a paragraph. See LineSpaceSizeType

```python
def setSpaceAfterSizeType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setSpaceBefore(float) {#setspacebefore}

Sets the amount of vertical white space that will be present before a paragraph.

```python
def setSpaceBefore(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setSpaceBeforeSizeType(int) {#setspacebeforesizetype}

Sets the amount of vertical white space that will be present before a paragraph. See LineSpaceSizeType

```python
def setSpaceBeforeSizeType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### See Also

* class [FontSetting](../fontsetting/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

