---
title: "DelimiterEquationNode Class"
linktitle: "DelimiterEquationNode"
articleTitle: "DelimiterEquationNode"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.DelimiterEquationNode class. This class specifies the delimiter equation, consisting of opening and closing delimiters (such as parentheses, ..."
type: docs
weight: 1890
url: "/python-java/asposecells.api/delimiterequationnode/"
keywords: "DelimiterEquationNode, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## DelimiterEquationNode class

This class specifies the delimiter equation, consisting of opening and closing delimiters (such as parentheses, braces, brackets, and vertical bars), and a component contained inside. The delimiter may have more than one component, with a designated separator character between each component.

```python
class DelimiterEquationNode : EquationNode
```

## Methods

| Name | Description |
| --- | --- |
| [addChild](../../asposecells.api/equationnode/#addchild)(int) | Insert a node of the specified type at the end of the child node list of the current node. |
| [addChild](../../asposecells.api/equationnode/#addchild)(EquationNode) | Inserts the specified node at the end of the current node's list of child nodes. |
| [createNode](../../asposecells.api/equationnode/#createnode)(int, Workbook, EquationNode) | Create a node of the specified type. |
| [equals](#equals)(Any) | Determine whether the current equation node is equal to the specified node |
| [getBeginChar](#getbeginchar)() | Delimiter beginning character. |
| [getChild](../../asposecells.api/equationnode/#getchild)(int) | Returns the node at the specified index among the children of the current node. |
| [getDelimiterShape](#getdelimitershape)() | Specifies the shape of delimiters in the delimiter object. See EquationDelimiterShapeType |
| [getEndChar](#getendchar)() | Delimiter ending character. |
| [getEquationType](../../asposecells.api/equationnode/#getequationtype)() | Get the equation type of the current node See EquationNodeType |
| [getFont](../../asposecells.api/fontsetting/#getfont)() | Returns the font of this object. |
| [getLength](../../asposecells.api/fontsetting/#getlength)() | Gets the length of the characters. |
| [getNaryGrow](#getnarygrow)() | Specifies whether the delimiter should automatically expand and contract with the height of the formula. |
| [getParentNode](../../asposecells.api/equationnode/#getparentnode)() | Specifies the parent node of the current node |
| [getSeparatorChar](#getseparatorchar)() | Delimiter separator character. |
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
| [setBeginChar](#setbeginchar)(str) | Delimiter beginning character. |
| [setDelimiterShape](#setdelimitershape)(int) | Specifies the shape of delimiters in the delimiter object. See EquationDelimiterShapeType |
| [setEndChar](#setendchar)(str) | Delimiter ending character. |
| [setNaryGrow](#setnarygrow)(bool) | Specifies whether the delimiter should automatically expand and contract with the height of the formula. |
| [setParentNode](../../asposecells.api/equationnode/#setparentnode)(EquationNode) | Specifies the parent node of the current node |
| [setSeparatorChar](#setseparatorchar)(str) | Delimiter separator character. |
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

### getBeginChar() {#getbeginchar}

Delimiter beginning character.

```python
def getBeginChar(self) -> str
```

**Returns:** str

### getDelimiterShape() {#getdelimitershape}

Specifies the shape of delimiters in the delimiter object. See EquationDelimiterShapeType

```python
def getDelimiterShape(self) -> int
```

**Returns:** int

### getEndChar() {#getendchar}

Delimiter ending character.

```python
def getEndChar(self) -> str
```

**Returns:** str

### getNaryGrow() {#getnarygrow}

Specifies whether the delimiter should automatically expand and contract with the height of the formula.

```python
def getNaryGrow(self) -> bool
```

**Returns:** bool

### getSeparatorChar() {#getseparatorchar}

Delimiter separator character.

```python
def getSeparatorChar(self) -> str
```

**Returns:** str

### setBeginChar(str) {#setbeginchar}

Delimiter beginning character.

```python
def setBeginChar(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setDelimiterShape(int) {#setdelimitershape}

Specifies the shape of delimiters in the delimiter object. See EquationDelimiterShapeType

```python
def setDelimiterShape(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setEndChar(str) {#setendchar}

Delimiter ending character.

```python
def setEndChar(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setNaryGrow(bool) {#setnarygrow}

Specifies whether the delimiter should automatically expand and contract with the height of the formula.

```python
def setNaryGrow(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setSeparatorChar(str) {#setseparatorchar}

Delimiter separator character.

```python
def setSeparatorChar(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### See Also

* class [EquationNode](../equationnode/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

