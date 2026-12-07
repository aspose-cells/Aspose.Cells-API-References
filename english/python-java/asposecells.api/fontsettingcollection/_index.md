---
title: "FontSettingCollection Class"
linktitle: "FontSettingCollection"
articleTitle: "FontSettingCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.FontSettingCollection class. Represents the list of FontSetting."
type: docs
weight: 2720
url: "/python-java/asposecells.api/fontsettingcollection/"
keywords: "FontSettingCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## FontSettingCollection class

Represents the list of [FontSetting](../fontsetting/).

```python
class FontSettingCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [appendText](#appendtext)(str) | Appends the text. |
| [clear](#clear)() | Clear all setting. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [deleteText](#deletetext)(int, int) | Delete some characters. |
| [equals](#equals)(Any) |  |
| [format](#format)(int, int, Font, StyleFlag) | Format the text with font setting. |
| [get](#get)(int) | Gets the FontSetting by the index. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [getHtmlString](#gethtmlstring)() | Gets the html string which contains data and some formats in this shape. |
| [getParagraphEnumerator](#getparagraphenumerator)() | Gets the enumerator of the paragraphs. |
| [getText](#gettext)() | Gets the text of the shape. |
| [getTextAlignment](#gettextalignment)() | Represents the alignment setting of the text body. |
| [getTextParagraphs](#gettextparagraphs)() | Gets all paragraphs. |
| [hashCode](#hashcode)() |  |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [insertText](#inserttext)(int, str) | Insert index at the position. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](../../asposecells.api/collectionbase/#removeat)(int) | Removes the item at the specified index. |
| [replace](#replace)(int, int, str) | Replace the text. |
| [replace](#replace_1)(str, str) | Replace the text. |
| [setHtmlString](#sethtmlstring)(str) | Sets the html string which contains data and some formats in this shape. |
| [setText](#settext)(str) | Sets the text of the shape. |
| [setWordArtStyle](#setwordartstyle)(int) | Sets the preset WordArt style. |

### appendText(str) {#appendtext}

Appends the text.

```python
def appendText(self, text : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| text | str | The text. |

**Returns:** None

### clear() {#clear}

Clear all setting.

```python
def clear(self) -> None
```

**Returns:** None

### deleteText(int, int) {#deletetext}

Delete some characters.

```python
def deleteText(self, index : int, count : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The start index. |
| count | int | The count of characters. |

**Returns:** None

### equals(Any) {#equals}

```python
def equals(self, obj : Any) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | Any |  |

**Returns:** bool

### format(int, int, Font, StyleFlag) {#format}

Format the text with font setting.

```python
def format(self, startIndex : int, length : int, font : Font, flag : StyleFlag) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| startIndex | int | The start index. |
| length | int | The length. |
| font | Font | The font. |
| flag | StyleFlag | The flags of the font. |

**Returns:** None

### get(int) {#get}

Gets the FontSetting by the index.

```python
def get(self, index : int) -> FontSetting
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The index. |

**Returns:** [FontSetting](../../../asposecells.api/fontsetting/)

### getHtmlString() {#gethtmlstring}

Gets the html string which contains data and some formats in this shape.

```python
def getHtmlString(self) -> str
```

**Returns:** str

### getParagraphEnumerator() {#getparagraphenumerator}

Gets the enumerator of the paragraphs.

```python
def getParagraphEnumerator(self) -> Iterator
```

**Returns:** [Iterator](https://docs.oracle.com/javase/8/docs/api/java/util/Iterator.html)

### getText() {#gettext}

Gets the text of the shape.

```python
def getText(self) -> str
```

**Returns:** str

### getTextAlignment() {#gettextalignment}

Represents the alignment setting of the text body.

```python
def getTextAlignment(self) -> ShapeTextAlignment
```

**Returns:** [ShapeTextAlignment](../../../asposecells.api/shapetextalignment/)

### getTextParagraphs() {#gettextparagraphs}

Gets all paragraphs.

```python
def getTextParagraphs(self) -> TextParagraphCollection
```

**Returns:** [TextParagraphCollection](../../../asposecells.api/textparagraphcollection/)

### hashCode() {#hashcode}

```python
def hashCode(self) -> int
```

**Returns:** int

### insertText(int, str) {#inserttext}

Insert index at the position.

```python
def insertText(self, index : int, text : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The start index. |
| text | str | The text. |

**Returns:** None

### replace(int, int, str) {#replace}

Replace the text.

```python
def replace(self, index : int, count : int, text : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The start index. |
| count | int | The count of characters. |
| text | str | The text. |

**Returns:** None

### replace(str, str) {#replace_1}

Replace the text.

```python
def replace(self, oldValue : str, newValue : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| oldValue | str | The old text. |
| newValue | str | The new text. |

**Returns:** None

### setHtmlString(str) {#sethtmlstring}

Sets the html string which contains data and some formats in this shape.

```python
def setHtmlString(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setText(str) {#settext}

Sets the text of the shape.

```python
def setText(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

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

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

