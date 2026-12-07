---
title: "TextRunEquationNode Class"
linktitle: "TextRunEquationNode"
articleTitle: "TextRunEquationNode"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.TextRunEquationNode class. This class in the equation node is used to store the actual content(a sequence of mathematical text) of the equati..."
type: docs
weight: 7420
url: "/python-java/asposecells.api/textrunequationnode/"
keywords: "TextRunEquationNode, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## TextRunEquationNode class

This class in the equation node is used to store the actual content(a sequence of mathematical text) of the equation. Usually a node object per character.

```python
class TextRunEquationNode : EquationNode
```

## Methods

| Name | Description |
| --- | --- |
| [addChild](../../asposecells.api/equationnode/#addchild)(int) | Insert a node of the specified type at the end of the child node list of the current node. |
| [addChild](../../asposecells.api/equationnode/#addchild)(EquationNode) | Inserts the specified node at the end of the current node's list of child nodes. |
| [createNode](../../asposecells.api/equationnode/#createnode)(int, Workbook, EquationNode) | Create a node of the specified type. |
| [equals](#equals)(Any) | Determine whether the current equation node is equal to the specified node |
| [getChild](../../asposecells.api/equationnode/#getchild)(int) | Returns the node at the specified index among the children of the current node. |
| [getEquationType](../../asposecells.api/equationnode/#getequationtype)() | Get the equation type of the current node See EquationNodeType |
| [getFont](../../asposecells.api/fontsetting/#getfont)() | Returns the font of this object. |
| [getLength](../../asposecells.api/fontsetting/#getlength)() | Gets the length of the characters. |
| [getParentNode](../../asposecells.api/equationnode/#getparentnode)() | Specifies the parent node of the current node |
| [getStartIndex](../../asposecells.api/fontsetting/#getstartindex)() | Gets the start index of the characters. |
| [getText](#gettext)() | Set the content of the text node(Usually a node object per character). |
| [getTextOptions](../../asposecells.api/fontsetting/#gettextoptions)() | Returns the text options. |
| [getType](../../asposecells.api/equationnode/#gettype)() | Represents the type of the node. See TextNodeType |
| [insertAfter](../../asposecells.api/equationnode/#insertafter)(int) | Inserts the specified node after the current node. |
| [insertBefore](../../asposecells.api/equationnode/#insertbefore)(int) | Inserts the specified node before the current node. |
| [insertChild](../../asposecells.api/equationnode/#insertchild)(int, int) | Inserts a node of the specified type at the specified index position in the current node's child node list. |
| [remove](../../asposecells.api/equationnode/#remove)() | Removes itself from the parent. |
| [removeAllChildren](../../asposecells.api/equationnode/#removeallchildren)() | Removes all the child nodes of the current node. |
| [removeChild](../../asposecells.api/equationnode/#removechild)(EquationNode) | Removes the specified node from the current node's children. |
| [removeChild](../../asposecells.api/equationnode/#removechild)(int) | Removes the node at the specified index from the current node's children. |
| [setParentNode](../../asposecells.api/equationnode/#setparentnode)(EquationNode) | Specifies the parent node of the current node |
| [setText](#settext)(str) | Set the content of the text node(Usually a node object per character). |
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

### getText() {#gettext}

Set the content of the text node(Usually a node object per character).

```python
def getText(self) -> str
```

**Returns:** str

### setText(str) {#settext}

Set the content of the text node(Usually a node object per character).

```python
def setText(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### See Also

* class [EquationNode](../equationnode/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

