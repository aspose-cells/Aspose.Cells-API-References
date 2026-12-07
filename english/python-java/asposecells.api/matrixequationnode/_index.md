---
title: "MatrixEquationNode Class"
linktitle: "MatrixEquationNode"
articleTitle: "MatrixEquationNode"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.MatrixEquationNode class. This class specifies the Matrix equation, consisting of one or more elements laid out in one or more rows and one o..."
type: docs
weight: 4080
url: "/python-java/asposecells.api/matrixequationnode/"
keywords: "MatrixEquationNode, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## MatrixEquationNode class

This class specifies the Matrix equation, consisting of one or more elements laid out in one or more rows and one or more columns.

```python
class MatrixEquationNode : EquationNode
```

## Methods

| Name | Description |
| --- | --- |
| [addChild](../../asposecells.api/equationnode/#addchild)(int) | Insert a node of the specified type at the end of the child node list of the current node. |
| [addChild](../../asposecells.api/equationnode/#addchild)(EquationNode) | Inserts the specified node at the end of the current node's list of child nodes. |
| [createNode](../../asposecells.api/equationnode/#createnode)(int, Workbook, EquationNode) | Create a node of the specified type. |
| [equals](#equals)(Any) | Determine whether the current equation node is equal to the specified node |
| [getBaseJc](#getbasejc)() | This attribute specifies the justification of the matrix. Text outside of the matrix can be aligned with the bottom, top, or center of a matrix function. Default, the matrix assumes center justification. See EquationVerticalJustificationType |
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
| [isHidePlaceholder](#ishideplaceholder)() | This attribute specifies the Hide Placeholders property on a matrix. When this property is on, placeholders do not appear in the matrix.Default, placeholders do appear such that the locations where text can be inserted are made visible. |
| [remove](../../asposecells.api/equationnode/#remove)() | Removes itself from the parent. |
| [removeAllChildren](../../asposecells.api/equationnode/#removeallchildren)() | Removes all the child nodes of the current node. |
| [removeChild](../../asposecells.api/equationnode/#removechild)(EquationNode) | Removes the specified node from the current node's children. |
| [removeChild](../../asposecells.api/equationnode/#removechild)(int) | Removes the node at the specified index from the current node's children. |
| [setBaseJc](#setbasejc)(int) | This attribute specifies the justification of the matrix. Text outside of the matrix can be aligned with the bottom, top, or center of a matrix function. Default, the matrix assumes center justification. See EquationVerticalJustificationType |
| [setHidePlaceholder](#sethideplaceholder)(bool) | This attribute specifies the Hide Placeholders property on a matrix. When this property is on, placeholders do not appear in the matrix.Default, placeholders do appear such that the locations where text can be inserted are made visible. |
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

### getBaseJc() {#getbasejc}

This attribute specifies the justification of the matrix. Text outside of the matrix can be aligned with the bottom, top, or center of a matrix function. Default, the matrix assumes center justification. See EquationVerticalJustificationType

```python
def getBaseJc(self) -> int
```

**Returns:** int

### isHidePlaceholder() {#ishideplaceholder}

This attribute specifies the Hide Placeholders property on a matrix. When this property is on, placeholders do not appear in the matrix.Default, placeholders do appear such that the locations where text can be inserted are made visible.

```python
def isHidePlaceholder(self) -> bool
```

**Returns:** bool

### setBaseJc(int) {#setbasejc}

This attribute specifies the justification of the matrix. Text outside of the matrix can be aligned with the bottom, top, or center of a matrix function. Default, the matrix assumes center justification. See EquationVerticalJustificationType

```python
def setBaseJc(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setHidePlaceholder(bool) {#sethideplaceholder}

This attribute specifies the Hide Placeholders property on a matrix. When this property is on, placeholders do not appear in the matrix.Default, placeholders do appear such that the locations where text can be inserted are made visible.

```python
def setHidePlaceholder(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### See Also

* class [EquationNode](../equationnode/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

