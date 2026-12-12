---
title: "EquationNode Class"
linktitle: "EquationNode"
articleTitle: "EquationNode"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.EquationNode class. Abstract class for deriving other equation nodes."
type: docs
weight: 2240
url: "/python-java/asposecells.api/equationnode/"
keywords: "EquationNode, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## EquationNode class

Abstract class for deriving other equation nodes.

```python
class EquationNode : FontSetting
```

## Methods

| Name | Description |
| --- | --- |
| [addChild](#addchild)(int) | Insert a node of the specified type at the end of the child node list of the current node. |
| [addChild](#addchild_1)(EquationNode) | Inserts the specified node at the end of the current node's list of child nodes. |
| [createNode](#createnode)(int, Workbook, EquationNode) | Create a node of the specified type. |
| [equals](#equals)(Any) | Determine whether the current equation node is equal to the specified node |
| [getChild](#getchild)(int) | Returns the node at the specified index among the children of the current node. |
| [getEquationType](#getequationtype)() | Get the equation type of the current node See EquationNodeType |
| [getFont](../../asposecells.api/fontsetting/#getfont)() | Returns the font of this object. |
| [getLength](../../asposecells.api/fontsetting/#getlength)() | Gets the length of the characters. |
| [getParentNode](#getparentnode)() | Specifies the parent node of the current node |
| [getStartIndex](../../asposecells.api/fontsetting/#getstartindex)() | Gets the start index of the characters. |
| [getTextOptions](../../asposecells.api/fontsetting/#gettextoptions)() | Returns the text options. |
| [getType](#gettype)() | Represents the type of the node. See TextNodeType |
| [insertAfter](#insertafter)(int) | Inserts the specified node after the current node. |
| [insertBefore](#insertbefore)(int) | Inserts the specified node before the current node. |
| [insertChild](#insertchild)(int, int) | Inserts a node of the specified type at the specified index position in the current node's child node list. |
| [remove](#remove)() | Removes itself from the parent. |
| [removeAllChildren](#removeallchildren)() | Removes all the child nodes of the current node. |
| [removeChild](#removechild)(EquationNode) | Removes the specified node from the current node's children. |
| [removeChild](#removechild_1)(int) | Removes the node at the specified index from the current node's children. |
| [setParentNode](#setparentnode)(EquationNode) | Specifies the parent node of the current node |
| [setWordArtStyle](../../asposecells.api/fontsetting/#setwordartstyle)(int) | Sets the preset WordArt style. |
| [toLaTeX](#tolatex)() | Convert this equtation to LaTeX expression. |
| [toMathML](#tomathml)() | Convert this equtation to MathML expression. |

### addChild(int) {#addchild}

Insert a node of the specified type at the end of the child node list of the current node.

```python
def addChild(self, equationType : int) -> EquationNode
```

| Parameter | Type | Description |
| --- | --- | --- |
| equationType | int | EquationNodeType. Types of Equation Nodes |

**Returns:** If the specified type exists, the corresponding node is returned, and if the type does not exist, a node of unknown type is returned.

### addChild(EquationNode) {#addchild_1}

Inserts the specified node at the end of the current node's list of child nodes.

```python
def addChild(self, node : EquationNode) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| node | EquationNode | The specified node |

**Returns:** None

### createNode(int, Workbook, EquationNode) {#createnode}

Create a node of the specified type.

```python
def createNode(self, equationType : int, workbook : Workbook, parent : EquationNode) -> EquationNode
```

| Parameter | Type | Description |
| --- | --- | --- |
| equationType | int | EquationNodeType. Types of Equation Nodes |
| workbook | Workbook | The workbook object associated with the equation |
| parent | EquationNode | The parent node where this node is located |

**Returns:** If the specified type exists, the corresponding node is returned, and if the type does not exist, a node of unknown type is returned.

### equals(Any) {#equals}

Determine whether the current equation node is equal to the specified node

```python
def equals(self, obj : Any) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | Any | The specified node |

**Returns:** bool

### getChild(int) {#getchild}

Returns the node at the specified index among the children of the current node.

```python
def getChild(self, index : int) -> EquationNode
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | Index of the node |

**Returns:** Returns the corresponding node if the specified node exists, otherwise returns null.

### getEquationType() {#getequationtype}

Get the equation type of the current node See EquationNodeType

```python
def getEquationType(self) -> int
```

**Returns:** int

### getParentNode() {#getparentnode}

Specifies the parent node of the current node

```python
def getParentNode(self) -> EquationNode
```

**Returns:** [EquationNode](../../../asposecells.api/equationnode/)

### getType() {#gettype}

Represents the type of the node. See TextNodeType

```python
def getType(self) -> int
```

**Returns:** int

### insertAfter(int) {#insertafter}

Inserts the specified node after the current node.

```python
def insertAfter(self, equationType : int) -> EquationNode
```

| Parameter | Type | Description |
| --- | --- | --- |
| equationType | int | EquationNodeType. Types of Equation Nodes |

**Returns:** If the specified type exists, the corresponding node is returned, and if the type does not exist, a node of unknown type is returned.

### insertBefore(int) {#insertbefore}

Inserts the specified node before the current node.

```python
def insertBefore(self, equationType : int) -> EquationNode
```

| Parameter | Type | Description |
| --- | --- | --- |
| equationType | int | EquationNodeType. Types of Equation Nodes |

**Returns:** If the specified type exists, the corresponding node is returned, and if the type does not exist, a node of unknown type is returned.

### insertChild(int, int) {#insertchild}

Inserts a node of the specified type at the specified index position in the current node's child node list.

```python
def insertChild(self, index : int, equationType : int) -> EquationNode
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | index value |
| equationType | int | EquationNodeType. Types of Equation Nodes |

**Returns:** If the specified type exists, the corresponding node is returned, and if the type does not exist, a node of unknown type is returned.

### remove() {#remove}

Removes itself from the parent.

```python
def remove(self) -> None
```

**Returns:** None

### removeAllChildren() {#removeallchildren}

Removes all the child nodes of the current node.

```python
def removeAllChildren(self) -> None
```

**Returns:** None

### removeChild(EquationNode) {#removechild}

Removes the specified node from the current node's children.

```python
def removeChild(self, node : EquationNode) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| node | EquationNode | Node to be deleted. |

**Returns:** None

### removeChild(int) {#removechild_1}

Removes the node at the specified index from the current node's children.

```python
def removeChild(self, index : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | Index of the node |

**Returns:** None

### setParentNode(EquationNode) {#setparentnode}

Specifies the parent node of the current node

```python
def setParentNode(self, value : EquationNode) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | EquationNode |  |

**Returns:** None

### toLaTeX() {#tolatex}

Convert this equtation to LaTeX expression.

```python
def toLaTeX(self) -> str
```

**Returns:** str

### toMathML() {#tomathml}

Convert this equtation to MathML expression.

```python
def toMathML(self) -> str
```

**Returns:** str

### See Also

* class [FontSetting](../fontsetting/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

