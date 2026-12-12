---
title: "Column Class"
linktitle: "Column"
articleTitle: "Column"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.Column class. Represents a single column in a worksheet."
type: docs
weight: 1060
url: "/python-java/asposecells.api/column/"
keywords: "Column, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## Column class

Represents a single column in a worksheet.

```python
class Column
```

## Methods

| Name | Description |
| --- | --- |
| [applyStyle](#applystyle)(Style, StyleFlag) | Applies formats for a whole column. |
| [getGroupLevel](#getgrouplevel)() | Gets the group level of the column. |
| [getIndex](#getindex)() | Gets the index of this column. |
| [getStyle](#getstyle)() | Gets the style of this column. |
| [getWidth](#getwidth)() | Gets the column width in unit of characters. |
| [hasCustomStyle](#hascustomstyle)() | Indicates whether this column has custom style settings(different from the default one inherited from workbook). |
| [isCollapsed](#iscollapsed)() | whether the column is collapsed |
| [isHidden](#ishidden)() | Indicates whether the column is hidden. |
| [setCollapsed](#setcollapsed)(bool) | whether the column is collapsed |
| [setGroupLevel](#setgrouplevel)(int) | Gets the group level of the column. |
| [setHidden](#sethidden)(bool) | Indicates whether the column is hidden. |
| [setStyle](#setstyle)(Style) | Sets the style of this column. |
| [setWidth](#setwidth)(float) | Sets the column width in unit of characters. |

### applyStyle(Style, StyleFlag) {#applystyle}

Applies formats for a whole column.

```python
def applyStyle(self, style : Style, flag : StyleFlag) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| style | Style | The style object which will be applied. |
| flag | StyleFlag | Flags which indicates applied formatting properties. |

**Returns:** None

### getGroupLevel() {#getgrouplevel}

Gets the group level of the column.

```python
def getGroupLevel(self) -> int
```

**Returns:** int

### getIndex() {#getindex}

Gets the index of this column.

```python
def getIndex(self) -> int
```

**Returns:** int

### getStyle() {#getstyle}

Gets the style of this column.

```python
def getStyle(self) -> Style
```

**Returns:** [Style](../../../asposecells.api/style/)

### getWidth() {#getwidth}

Gets the column width in unit of characters.

```python
def getWidth(self) -> float
```

**Returns:** float

### hasCustomStyle() {#hascustomstyle}

Indicates whether this column has custom style settings(different from the default one inherited from workbook).

```python
def hasCustomStyle(self) -> bool
```

**Returns:** bool

### isCollapsed() {#iscollapsed}

whether the column is collapsed

```python
def isCollapsed(self) -> bool
```

**Returns:** bool

### isHidden() {#ishidden}

Indicates whether the column is hidden.

```python
def isHidden(self) -> bool
```

**Returns:** bool

### setCollapsed(bool) {#setcollapsed}

whether the column is collapsed

```python
def setCollapsed(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setGroupLevel(int) {#setgrouplevel}

Gets the group level of the column.

```python
def setGroupLevel(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setHidden(bool) {#sethidden}

Indicates whether the column is hidden.

```python
def setHidden(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setStyle(Style) {#setstyle}

Sets the style of this column.

```python
def setStyle(self, style : Style) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| style | Style | the style to be used as the default style for cells in this column. |

**Returns:** None

### setWidth(float) {#setwidth}

Sets the column width in unit of characters.

```python
def setWidth(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

