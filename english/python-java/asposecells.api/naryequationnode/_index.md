---
title: "NaryEquationNode Class"
linktitle: "NaryEquationNode"
articleTitle: "NaryEquationNode"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.NaryEquationNode class. This class specifies an n-ary operator equation consisting of an n-ary operator, a base (or operand), and optional up..."
type: docs
weight: 4350
url: "/python-java/asposecells.api/naryequationnode/"
keywords: "NaryEquationNode, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## NaryEquationNode class

This class specifies an n-ary operator equation consisting of an n-ary operator, a base (or operand), and optional upper and lower bounds.

```python
class NaryEquationNode : EquationNode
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
| [getLimitLocation](#getlimitlocation)() | This attribute specifies the location of limits in n-ary operators. Limits can be either centered above and below the n-ary operator, or positioned just to the right of the operator. See EquationLimitLocationType |
| [getNaryGrow](#getnarygrow)() | This attribute specifies the growth property of n-ary operators at the document level. When off, n-ary operators such as integrals and summations do not grow to match the size of their operand height. When on, the n-ary operator grows vertically to match its operand height. |
| [getNaryOperator](#getnaryoperator)() | an n-ary operator.e.g "鈭?. It is strongly recommended to use attribute NaryOperatorType to set n-ary operator. Use this property setting if you cannot find the character you need in a known type. |
| [getNaryOperatorType](#getnaryoperatortype)() | an n-ary operator.e.g "鈭? See EquationMathematicalOperatorType |
| [getParentNode](../../asposecells.api/equationnode/#getparentnode)() | Specifies the parent node of the current node |
| [getStartIndex](../../asposecells.api/fontsetting/#getstartindex)() | Gets the start index of the characters. |
| [getTextOptions](../../asposecells.api/fontsetting/#gettextoptions)() | Returns the text options. |
| [getType](../../asposecells.api/equationnode/#gettype)() | Represents the type of the node. See TextNodeType |
| [insertAfter](../../asposecells.api/equationnode/#insertafter)(int) | Inserts the specified node after the current node. |
| [insertBefore](../../asposecells.api/equationnode/#insertbefore)(int) | Inserts the specified node before the current node. |
| [insertChild](../../asposecells.api/equationnode/#insertchild)(int, int) | Inserts a node of the specified type at the specified index position in the current node's child node list. |
| [isHideSubscript](#ishidesubscript)() | Whether to display the lower bound |
| [isHideSuperscript](#ishidesuperscript)() | Whether to display the upper bound |
| [remove](../../asposecells.api/equationnode/#remove)() | Removes itself from the parent. |
| [removeAllChildren](../../asposecells.api/equationnode/#removeallchildren)() | Removes all the child nodes of the current node. |
| [removeChild](../../asposecells.api/equationnode/#removechild)(EquationNode) | Removes the specified node from the current node's children. |
| [removeChild](../../asposecells.api/equationnode/#removechild)(int) | Removes the node at the specified index from the current node's children. |
| [setHideSubscript](#sethidesubscript)(bool) | Whether to display the lower bound |
| [setHideSuperscript](#sethidesuperscript)(bool) | Whether to display the upper bound |
| [setLimitLocation](#setlimitlocation)(int) | This attribute specifies the location of limits in n-ary operators. Limits can be either centered above and below the n-ary operator, or positioned just to the right of the operator. See EquationLimitLocationType |
| [setNaryGrow](#setnarygrow)(bool) | This attribute specifies the growth property of n-ary operators at the document level. When off, n-ary operators such as integrals and summations do not grow to match the size of their operand height. When on, the n-ary operator grows vertically to match its operand height. |
| [setNaryOperator](#setnaryoperator)(str) | an n-ary operator.e.g "鈭?. It is strongly recommended to use attribute NaryOperatorType to set n-ary operator. Use this property setting if you cannot find the character you need in a known type. |
| [setNaryOperatorType](#setnaryoperatortype)(int) | an n-ary operator.e.g "鈭? See EquationMathematicalOperatorType |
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

### getLimitLocation() {#getlimitlocation}

This attribute specifies the location of limits in n-ary operators. Limits can be either centered above and below the n-ary operator, or positioned just to the right of the operator. See EquationLimitLocationType

```python
def getLimitLocation(self) -> int
```

**Returns:** int

### getNaryGrow() {#getnarygrow}

This attribute specifies the growth property of n-ary operators at the document level. When off, n-ary operators such as integrals and summations do not grow to match the size of their operand height. When on, the n-ary operator grows vertically to match its operand height.

```python
def getNaryGrow(self) -> bool
```

**Returns:** bool

### getNaryOperator() {#getnaryoperator}

an n-ary operator.e.g "鈭?. It is strongly recommended to use attribute NaryOperatorType to set n-ary operator. Use this property setting if you cannot find the character you need in a known type.

```python
def getNaryOperator(self) -> str
```

**Returns:** str

### getNaryOperatorType() {#getnaryoperatortype}

an n-ary operator.e.g "鈭? See EquationMathematicalOperatorType

```python
def getNaryOperatorType(self) -> int
```

**Returns:** int

### isHideSubscript() {#ishidesubscript}

Whether to display the lower bound

```python
def isHideSubscript(self) -> bool
```

**Returns:** bool

### isHideSuperscript() {#ishidesuperscript}

Whether to display the upper bound

```python
def isHideSuperscript(self) -> bool
```

**Returns:** bool

### setHideSubscript(bool) {#sethidesubscript}

Whether to display the lower bound

```python
def setHideSubscript(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setHideSuperscript(bool) {#sethidesuperscript}

Whether to display the upper bound

```python
def setHideSuperscript(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setLimitLocation(int) {#setlimitlocation}

This attribute specifies the location of limits in n-ary operators. Limits can be either centered above and below the n-ary operator, or positioned just to the right of the operator. See EquationLimitLocationType

```python
def setLimitLocation(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setNaryGrow(bool) {#setnarygrow}

This attribute specifies the growth property of n-ary operators at the document level. When off, n-ary operators such as integrals and summations do not grow to match the size of their operand height. When on, the n-ary operator grows vertically to match its operand height.

```python
def setNaryGrow(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setNaryOperator(str) {#setnaryoperator}

an n-ary operator.e.g "鈭?. It is strongly recommended to use attribute NaryOperatorType to set n-ary operator. Use this property setting if you cannot find the character you need in a known type.

```python
def setNaryOperator(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setNaryOperatorType(int) {#setnaryoperatortype}

an n-ary operator.e.g "鈭? See EquationMathematicalOperatorType

```python
def setNaryOperatorType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### See Also

* class [EquationNode](../equationnode/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

