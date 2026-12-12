---
title: "GroupCharacterEquationNode Class"
linktitle: "GroupCharacterEquationNode"
articleTitle: "GroupCharacterEquationNode"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.GroupCharacterEquationNode class. This class specifies the Group-Character function, consisting of a character drawn above or below text, oft..."
type: docs
weight: 3000
url: "/python-java/asposecells.api/groupcharacterequationnode/"
keywords: "GroupCharacterEquationNode, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## GroupCharacterEquationNode class

This class specifies the Group-Character function, consisting of a character drawn above or below text, often with the purpose of visually grouping items.

```python
class GroupCharacterEquationNode : EquationNode
```

## Methods

| Name | Description |
| --- | --- |
| [addChild](../../asposecells.api/equationnode/#addchild)(int) | Insert a node of the specified type at the end of the child node list of the current node. |
| [addChild](../../asposecells.api/equationnode/#addchild)(EquationNode) | Inserts the specified node at the end of the current node's list of child nodes. |
| [createNode](../../asposecells.api/equationnode/#createnode)(int, Workbook, EquationNode) | Create a node of the specified type. |
| [equals](#equals)(Any) | Determine whether the current equation node is equal to the specified node |
| [getChild](../../asposecells.api/equationnode/#getchild)(int) | Returns the node at the specified index among the children of the current node. |
| [getChrType](#getchrtype)() | Specify combining characters by type value. See EquationCombiningCharacterType |
| [getEquationType](../../asposecells.api/equationnode/#getequationtype)() | Get the equation type of the current node See EquationNodeType |
| [getFont](../../asposecells.api/fontsetting/#getfont)() | Returns the font of this object. |
| [getGroupChr](#getgroupchr)() | Specifies a symbol(default U+23DF). It is strongly recommended to use attribute ChrType to set accent character. Use this property setting if you cannot find the character you need in a known type. |
| [getLength](../../asposecells.api/fontsetting/#getlength)() | Gets the length of the characters. |
| [getParentNode](../../asposecells.api/equationnode/#getparentnode)() | Specifies the parent node of the current node |
| [getPosition](#getposition)() | This attribute specifies the position of the character in the object See EquationCharacterPositionType |
| [getStartIndex](../../asposecells.api/fontsetting/#getstartindex)() | Gets the start index of the characters. |
| [getTextOptions](../../asposecells.api/fontsetting/#gettextoptions)() | Returns the text options. |
| [getType](../../asposecells.api/equationnode/#gettype)() | Represents the type of the node. See TextNodeType |
| [getVertJc](#getvertjc)() | This attribute, combined with pos of groupChrPr, specifies the vertical layout of the groupChr object. Where pos specifies the position of the grouping character, vertJc specifies the alignment of the object with respect to the baseline. See EquationCharacterPositionType |
| [insertAfter](../../asposecells.api/equationnode/#insertafter)(int) | Inserts the specified node after the current node. |
| [insertBefore](../../asposecells.api/equationnode/#insertbefore)(int) | Inserts the specified node before the current node. |
| [insertChild](../../asposecells.api/equationnode/#insertchild)(int, int) | Inserts a node of the specified type at the specified index position in the current node's child node list. |
| [remove](../../asposecells.api/equationnode/#remove)() | Removes itself from the parent. |
| [removeAllChildren](../../asposecells.api/equationnode/#removeallchildren)() | Removes all the child nodes of the current node. |
| [removeChild](../../asposecells.api/equationnode/#removechild)(EquationNode) | Removes the specified node from the current node's children. |
| [removeChild](../../asposecells.api/equationnode/#removechild)(int) | Removes the node at the specified index from the current node's children. |
| [setChrType](#setchrtype)(int) | Specify combining characters by type value. See EquationCombiningCharacterType |
| [setGroupChr](#setgroupchr)(str) | Specifies a symbol(default U+23DF). It is strongly recommended to use attribute ChrType to set accent character. Use this property setting if you cannot find the character you need in a known type. |
| [setParentNode](../../asposecells.api/equationnode/#setparentnode)(EquationNode) | Specifies the parent node of the current node |
| [setPosition](#setposition)(int) | This attribute specifies the position of the character in the object See EquationCharacterPositionType |
| [setVertJc](#setvertjc)(int) | This attribute, combined with pos of groupChrPr, specifies the vertical layout of the groupChr object. Where pos specifies the position of the grouping character, vertJc specifies the alignment of the object with respect to the baseline. See EquationCharacterPositionType |
| [setWordArtStyle](../../asposecells.api/fontsetting/#setwordartstyle)(int) | Sets the preset WordArt style. |
| [toLaTeX](../../asposecells.api/equationnode/#tolatex)() | Convert this equtation to LaTeX expression. |
| [toMathML](../../asposecells.api/equationnode/#tomathml)() | Convert this equtation to MathML expression. |

### equals(Any) {#equals}

Determine whether the current equation node is equal to the specified node

```python
def equals(self, obj : Any) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | Any | The specified node |

**Returns:** bool

### getChrType() {#getchrtype}

Specify combining characters by type value. See EquationCombiningCharacterType

```python
def getChrType(self) -> int
```

**Returns:** int

### getGroupChr() {#getgroupchr}

Specifies a symbol(default U+23DF). It is strongly recommended to use attribute ChrType to set accent character. Use this property setting if you cannot find the character you need in a known type.

```python
def getGroupChr(self) -> str
```

**Returns:** str

### getPosition() {#getposition}

This attribute specifies the position of the character in the object See EquationCharacterPositionType

```python
def getPosition(self) -> int
```

**Returns:** int

### getVertJc() {#getvertjc}

This attribute, combined with pos of groupChrPr, specifies the vertical layout of the groupChr object. Where pos specifies the position of the grouping character, vertJc specifies the alignment of the object with respect to the baseline. See EquationCharacterPositionType

```python
def getVertJc(self) -> int
```

**Returns:** int

### setChrType(int) {#setchrtype}

Specify combining characters by type value. See EquationCombiningCharacterType

```python
def setChrType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setGroupChr(str) {#setgroupchr}

Specifies a symbol(default U+23DF). It is strongly recommended to use attribute ChrType to set accent character. Use this property setting if you cannot find the character you need in a known type.

```python
def setGroupChr(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setPosition(int) {#setposition}

This attribute specifies the position of the character in the object See EquationCharacterPositionType

```python
def setPosition(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setVertJc(int) {#setvertjc}

This attribute, combined with pos of groupChrPr, specifies the vertical layout of the groupChr object. Where pos specifies the position of the grouping character, vertJc specifies the alignment of the object with respect to the baseline. See EquationCharacterPositionType

```python
def setVertJc(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### See Also

* class [EquationNode](../equationnode/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

