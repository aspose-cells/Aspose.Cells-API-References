---
title: "AccentEquationNode Class"
linktitle: "AccentEquationNode"
articleTitle: "AccentEquationNode"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.AccentEquationNode class. This class specifies an accent equation, consisting of a base component and a combining diacritic."
type: docs
weight: 120
url: "/python-java/asposecells.api/accentequationnode/"
keywords: "AccentEquationNode, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## AccentEquationNode class

This class specifies an accent equation, consisting of a base component and a combining diacritic.

```python
class AccentEquationNode : EquationNode
```

## Methods

| Name | Description |
| --- | --- |
| [addChild](../../asposecells.api/equationnode/#addchild)(int) | Insert a node of the specified type at the end of the child node list of the current node. |
| [addChild](../../asposecells.api/equationnode/#addchild)(EquationNode) | Inserts the specified node at the end of the current node's list of child nodes. |
| [createNode](../../asposecells.api/equationnode/#createnode)(int, Workbook, EquationNode) | Create a node of the specified type. |
| [equals](#equals)(Any) | Determine whether the current equation node is equal to the specified node |
| [getAccentCharacter](#getaccentcharacter)() | This attribute specifies the type of combining diacritical mark attached to the base of the accent function. The default accent character is U+0302. It is strongly recommended to use attribute AccentType to set accent character. Use this property setting if you cannot find the character you need in a known type. |
| [getAccentCharacterType](#getaccentcharactertype)() | Specify combining characters by type value. See EquationCombiningCharacterType |
| [getChild](../../asposecells.api/equationnode/#getchild)(int) | Returns the node at the specified index among the children of the current node. |
| [getEquationType](../../asposecells.api/equationnode/#getequationtype)() | Get the equation type of the current node See EquationNodeType |
| [getFont](../../asposecells.api/fontsetting/#getfont)() | Returns the font of this object. |
| [getLength](../../asposecells.api/fontsetting/#getlength)() | Gets the length of the characters. |
| [getParentNode](../../asposecells.api/equationnode/#getparentnode)() | Specifies the parent node of the current node |
| [getStartIndex](../../asposecells.api/fontsetting/#getstartindex)() | Gets the start index of the characters. |
| [getTextOptions](../../asposecells.api/fontsetting/#gettextoptions)() | Returns the text options. |
| [getType](../../asposecells.api/equationnode/#gettype)() | Represents the type of the node. See TextNodeType |
| [insertAfter](../../asposecells.api/equationnode/#insertafter)(int) | Inserts the specified node after the current node. |
| [insertBefore](../../asposecells.api/equationnode/#insertbefore)(int) | Inserts the specified node before the current node. |
| [insertChild](../../asposecells.api/equationnode/#insertchild)(int, int) | Inserts a node of the specified type at the specified index position in the current node's child node list. |
| [remove](../../asposecells.api/equationnode/#remove)() | Removes itself from the parent. |
| [removeAllChildren](../../asposecells.api/equationnode/#removeallchildren)() | Removes all the child nodes of the current node. |
| [removeChild](../../asposecells.api/equationnode/#removechild)(EquationNode) | Removes the specified node from the current node's children. |
| [removeChild](../../asposecells.api/equationnode/#removechild)(int) | Removes the node at the specified index from the current node's children. |
| [setAccentCharacter](#setaccentcharacter)(str) | This attribute specifies the type of combining diacritical mark attached to the base of the accent function. The default accent character is U+0302. It is strongly recommended to use attribute AccentType to set accent character. Use this property setting if you cannot find the character you need in a known type. |
| [setAccentCharacterType](#setaccentcharactertype)(int) | Specify combining characters by type value. See EquationCombiningCharacterType |
| [setParentNode](../../asposecells.api/equationnode/#setparentnode)(EquationNode) | Specifies the parent node of the current node |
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

### getAccentCharacter() {#getaccentcharacter}

This attribute specifies the type of combining diacritical mark attached to the base of the accent function. The default accent character is U+0302. It is strongly recommended to use attribute AccentType to set accent character. Use this property setting if you cannot find the character you need in a known type.

```python
def getAccentCharacter(self) -> str
```

**Returns:** str

### getAccentCharacterType() {#getaccentcharactertype}

Specify combining characters by type value. See EquationCombiningCharacterType

```python
def getAccentCharacterType(self) -> int
```

**Returns:** int

### setAccentCharacter(str) {#setaccentcharacter}

This attribute specifies the type of combining diacritical mark attached to the base of the accent function. The default accent character is U+0302. It is strongly recommended to use attribute AccentType to set accent character. Use this property setting if you cannot find the character you need in a known type.

```python
def setAccentCharacter(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setAccentCharacterType(int) {#setaccentcharactertype}

Specify combining characters by type value. See EquationCombiningCharacterType

```python
def setAccentCharacterType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### See Also

* class [EquationNode](../equationnode/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

