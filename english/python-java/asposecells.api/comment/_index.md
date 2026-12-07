---
title: "Comment Class"
linktitle: "Comment"
articleTitle: "Comment"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.Comment class. Encapsulates the object that represents a cell comment."
type: docs
weight: 1110
url: "/python-java/asposecells.api/comment/"
keywords: "Comment, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## Comment class

Encapsulates the object that represents a cell comment.

```python
class Comment
```

## Methods

| Name | Description |
| --- | --- |
| [characters](#characters)(int, int) | Returns a Characters object that represents a range of characters within the comment text. |
| [formatCharacters](#formatcharacters)(int, int, Font, StyleFlag) | Format some characters with the font setting. |
| [getAuthor](#getauthor)() | Gets Name of the original comment author |
| [getAutoSize](#getautosize)() | Indicates if size of comment is adjusted automatically according to its content. |
| [getColumn](#getcolumn)() | Gets the column index of the comment. |
| [getCommentShape](#getcommentshape)() | Get a Shape object that represents the shape attached to the specified comment. |
| [getFont](#getfont)() | Gets the font of comment. |
| [getHeight](#getheight)() | Represents the Height of the comment, in unit of pixels. |
| [getHeightCM](#getheightcm)() | Represents the height of the comment, in unit of centimeters. |
| [getHeightInch](#getheightinch)() | Represents the height of the comment, in unit of inches. |
| [getHtmlNote](#gethtmlnote)() | Gets the html string which contains data and some formats in this comment. |
| [getNote](#getnote)() | Represents the content of comment. |
| [getRichFormattings](#getrichformattings)() | Returns all Characters objects that represents a range of characters within the comment text. |
| [getRow](#getrow)() | Gets the row index of the comment. |
| [getTextHorizontalAlignment](#gettexthorizontalalignment)() | Gets the text horizontal alignment type of the comment. See TextAlignmentType |
| [getTextOrientationType](#gettextorientationtype)() | Gets the text orientation type of the comment. See TextOrientationType |
| [getTextVerticalAlignment](#gettextverticalalignment)() | Gets the text vertical alignment type of the comment. See TextAlignmentType |
| [getThreadedComments](#getthreadedcomments)() | Gets the list of threaded comments; |
| [getWidth](#getwidth)() | Represents the width of the comment, in unit of pixels. |
| [getWidthCM](#getwidthcm)() | Represents the width of the comment, in unit of centimeters. |
| [getWidthInch](#getwidthinch)() | Represents the width of the comment, in unit of inches. |
| [isThreadedComment](#isthreadedcomment)() | Indicates whether this comment is a threaded comment. |
| [isVisible](#isvisible)() | Represents if the comment is visible or not. |
| [setAuthor](#setauthor)(str) | Sets Name of the original comment author |
| [setAutoSize](#setautosize)(bool) | Indicates if size of comment is adjusted automatically according to its content. |
| [setHeight](#setheight)(int) | Represents the Height of the comment, in unit of pixels. |
| [setHeightCM](#setheightcm)(float) | Represents the height of the comment, in unit of centimeters. |
| [setHeightInch](#setheightinch)(float) | Represents the height of the comment, in unit of inches. |
| [setHtmlNote](#sethtmlnote)(str) | Sets the html string which contains data and some formats in this comment. |
| [setNote](#setnote)(str) | Represents the content of comment. |
| [setTextHorizontalAlignment](#settexthorizontalalignment)(int) | Sets the text horizontal alignment type of the comment. See TextAlignmentType |
| [setTextOrientationType](#settextorientationtype)(int) | Sets the text orientation type of the comment. See TextOrientationType |
| [setTextVerticalAlignment](#settextverticalalignment)(int) | Sets the text vertical alignment type of the comment. See TextAlignmentType |
| [setVisible](#setvisible)(bool) | Represents if the comment is visible or not. |
| [setWidth](#setwidth)(int) | Represents the width of the comment, in unit of pixels. |
| [setWidthCM](#setwidthcm)(float) | Represents the width of the comment, in unit of centimeters. |
| [setWidthInch](#setwidthinch)(float) | Represents the width of the comment, in unit of inches. |

### characters(int, int) {#characters}

Returns a Characters object that represents a range of characters within the comment text.

```python
def characters(self, startIndex : int, length : int) -> FontSetting
```

| Parameter | Type | Description |
| --- | --- | --- |
| startIndex | int | The index of the start of the character. |
| length | int | The number of characters. |

**Returns:** Characters object.

### formatCharacters(int, int, Font, StyleFlag) {#formatcharacters}

Format some characters with the font setting.

```python
def formatCharacters(self, startIndex : int, length : int, font : Font, flag : StyleFlag) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| startIndex | int | The start index. |
| length | int | The length. |
| font | Font | The font setting. |
| flag | StyleFlag | The flag of the font setting. |

**Returns:** None

### getAuthor() {#getauthor}

Gets Name of the original comment author

```python
def getAuthor(self) -> str
```

**Returns:** str

### getAutoSize() {#getautosize}

Indicates if size of comment is adjusted automatically according to its content.

```python
def getAutoSize(self) -> bool
```

**Returns:** bool

### getColumn() {#getcolumn}

Gets the column index of the comment.

```python
def getColumn(self) -> int
```

**Returns:** int

### getCommentShape() {#getcommentshape}

Get a Shape object that represents the shape attached to the specified comment.

```python
def getCommentShape(self) -> CommentShape
```

**Returns:** [CommentShape](../../../asposecells.api/commentshape/)

### getFont() {#getfont}

Gets the font of comment.

```python
def getFont(self) -> Font
```

**Returns:** [Font](../../../asposecells.api/font/)

### getHeight() {#getheight}

Represents the Height of the comment, in unit of pixels.

```python
def getHeight(self) -> int
```

**Returns:** int

### getHeightCM() {#getheightcm}

Represents the height of the comment, in unit of centimeters.

```python
def getHeightCM(self) -> float
```

**Returns:** float

### getHeightInch() {#getheightinch}

Represents the height of the comment, in unit of inches.

```python
def getHeightInch(self) -> float
```

**Returns:** float

### getHtmlNote() {#gethtmlnote}

Gets the html string which contains data and some formats in this comment.

```python
def getHtmlNote(self) -> str
```

**Returns:** str

### getNote() {#getnote}

Represents the content of comment.

```python
def getNote(self) -> str
```

**Returns:** str

### getRichFormattings() {#getrichformattings}

Returns all Characters objects that represents a range of characters within the comment text.

```python
def getRichFormattings(self) -> list[FontSetting]
```

**Returns:** list[FontSetting]

### getRow() {#getrow}

Gets the row index of the comment.

```python
def getRow(self) -> int
```

**Returns:** int

### getTextHorizontalAlignment() {#gettexthorizontalalignment}

Gets the text horizontal alignment type of the comment. See TextAlignmentType

```python
def getTextHorizontalAlignment(self) -> int
```

**Returns:** int

### getTextOrientationType() {#gettextorientationtype}

Gets the text orientation type of the comment. See TextOrientationType

```python
def getTextOrientationType(self) -> int
```

**Returns:** int

### getTextVerticalAlignment() {#gettextverticalalignment}

Gets the text vertical alignment type of the comment. See TextAlignmentType

```python
def getTextVerticalAlignment(self) -> int
```

**Returns:** int

### getThreadedComments() {#getthreadedcomments}

Gets the list of threaded comments;

```python
def getThreadedComments(self) -> ThreadedCommentCollection
```

**Returns:** [ThreadedCommentCollection](../../../asposecells.api/threadedcommentcollection/)

### getWidth() {#getwidth}

Represents the width of the comment, in unit of pixels.

```python
def getWidth(self) -> int
```

**Returns:** int

### getWidthCM() {#getwidthcm}

Represents the width of the comment, in unit of centimeters.

```python
def getWidthCM(self) -> float
```

**Returns:** float

### getWidthInch() {#getwidthinch}

Represents the width of the comment, in unit of inches.

```python
def getWidthInch(self) -> float
```

**Returns:** float

### isThreadedComment() {#isthreadedcomment}

Indicates whether this comment is a threaded comment.

```python
def isThreadedComment(self) -> bool
```

**Returns:** bool

### isVisible() {#isvisible}

Represents if the comment is visible or not.

```python
def isVisible(self) -> bool
```

**Returns:** bool

### setAuthor(str) {#setauthor}

Sets Name of the original comment author

```python
def setAuthor(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setAutoSize(bool) {#setautosize}

Indicates if size of comment is adjusted automatically according to its content.

```python
def setAutoSize(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setHeight(int) {#setheight}

Represents the Height of the comment, in unit of pixels.

```python
def setHeight(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setHeightCM(float) {#setheightcm}

Represents the height of the comment, in unit of centimeters.

```python
def setHeightCM(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setHeightInch(float) {#setheightinch}

Represents the height of the comment, in unit of inches.

```python
def setHeightInch(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setHtmlNote(str) {#sethtmlnote}

Sets the html string which contains data and some formats in this comment.

```python
def setHtmlNote(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setNote(str) {#setnote}

Represents the content of comment.

```python
def setNote(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setTextHorizontalAlignment(int) {#settexthorizontalalignment}

Sets the text horizontal alignment type of the comment. See TextAlignmentType

```python
def setTextHorizontalAlignment(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setTextOrientationType(int) {#settextorientationtype}

Sets the text orientation type of the comment. See TextOrientationType

```python
def setTextOrientationType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setTextVerticalAlignment(int) {#settextverticalalignment}

Sets the text vertical alignment type of the comment. See TextAlignmentType

```python
def setTextVerticalAlignment(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setVisible(bool) {#setvisible}

Represents if the comment is visible or not.

```python
def setVisible(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setWidth(int) {#setwidth}

Represents the width of the comment, in unit of pixels.

```python
def setWidth(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setWidthCM(float) {#setwidthcm}

Represents the width of the comment, in unit of centimeters.

```python
def setWidthCM(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setWidthInch(float) {#setwidthinch}

Represents the width of the comment, in unit of inches.

```python
def setWidthInch(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

