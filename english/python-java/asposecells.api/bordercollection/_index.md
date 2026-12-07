---
title: "BorderCollection Class"
linktitle: "BorderCollection"
articleTitle: "BorderCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.BorderCollection class. Encapsulates a collection of Border objects."
type: docs
weight: 430
url: "/python-java/asposecells.api/bordercollection/"
keywords: "BorderCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## BorderCollection class

Encapsulates a collection of [Border](../border/) objects.

```python
class BorderCollection
```

## Methods

| Name | Description |
| --- | --- |
| [getByBorderType](#getbybordertype)(int) | Gets the Border element at the specified index. |
| [getDiagonalColor](#getdiagonalcolor)() | Gets the Color of Diagonal lines. |
| [getDiagonalStyle](#getdiagonalstyle)() | Gets the style of Diagonal lines. See CellBorderType |
| [isOutline](#isoutline)() | Indicates if left, right, top, and bottom borders should be applied only to outside borders of a cell range. Default value is true. |
| [setColor](#setcolor)(Color) | Sets the Color of all borders in the collection. |
| [setDiagonalColor](#setdiagonalcolor)(Color) | Sets the Color of Diagonal lines. |
| [setDiagonalStyle](#setdiagonalstyle)(int) | Sets the style of Diagonal lines. See CellBorderType |
| [setOutline](#setoutline)(bool) | Indicates if left, right, top, and bottom borders should be applied only to outside borders of a cell range. Default value is true. |
| [setStyle](#setstyle)(int) | Sets the style of all borders of the collection. |

### getByBorderType(int) {#getbybordertype}

Gets the Border element at the specified index.

```python
def getByBorderType(self, borderType : int) -> Border
```

| Parameter | Type | Description |
| --- | --- | --- |
| borderType | int | BorderType. The border to be retrieved. |

**Returns:** The element at the specified index.

### getDiagonalColor() {#getdiagonalcolor}

Gets the Color of Diagonal lines.

```python
def getDiagonalColor(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getDiagonalStyle() {#getdiagonalstyle}

Gets the style of Diagonal lines. See CellBorderType

```python
def getDiagonalStyle(self) -> int
```

**Returns:** int

### isOutline() {#isoutline}

Indicates if left, right, top, and bottom borders should be applied only to outside borders of a cell range. Default value is true.

```python
def isOutline(self) -> bool
```

**Returns:** bool

### setColor(Color) {#setcolor}

Sets the Color of all borders in the collection.

```python
def setColor(self, color : Color) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| color | Color | Borders' Color. |

**Returns:** None

### setDiagonalColor(Color) {#setdiagonalcolor}

Sets the Color of Diagonal lines.

```python
def setDiagonalColor(self, value : Color) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Color |  |

**Returns:** None

### setDiagonalStyle(int) {#setdiagonalstyle}

Sets the style of Diagonal lines. See CellBorderType

```python
def setDiagonalStyle(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setOutline(bool) {#setoutline}

Indicates if left, right, top, and bottom borders should be applied only to outside borders of a cell range. Default value is true.

```python
def setOutline(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setStyle(int) {#setstyle}

Sets the style of all borders of the collection.

```python
def setStyle(self, style : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| style | int | CellBorderType. Borders' style |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

