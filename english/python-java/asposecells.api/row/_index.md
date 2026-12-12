---
title: "Row Class"
linktitle: "Row"
articleTitle: "Row"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.Row class. Represents a single row in a worksheet."
type: docs
weight: 6160
url: "/python-java/asposecells.api/row/"
keywords: "Row, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## Row class

Represents a single row in a worksheet.

```python
class Row
```

## Methods

| Name | Description |
| --- | --- |
| [applyStyle](#applystyle)(Style, StyleFlag) | Applies formats for a whole row. |
| [copySettings](#copysettings)(Row, bool) | Copy settings of row, such as style, height, visibility, ...etc. |
| [equals](#equals)(Any) | Checks whether this object refers to the same row with another. |
| [equals](#equals_1)(Row) | Checks whether this object refers to the same row with another row object. |
| [get](#get)(int) | Gets the cell. |
| [getCellByIndex](#getcellbyindex)(int) | Get the cell by specific index in the cells collection of this row. |
| [getCellOrNull](#getcellornull)(int) | Gets the cell or null in the specific index. |
| [getFirstCell](#getfirstcell)() | Gets the first cell object in the row. |
| [getFirstDataCell](#getfirstdatacell)() | Gets the first non-blank cell in the row. |
| [getGroupLevel](#getgrouplevel)() | Gets the group level of the row. |
| [getHeight](#getheight)() | Gets the row height in unit of Points. |
| [getIndex](#getindex)() | Gets the index of this row. |
| [getLastCell](#getlastcell)() | Gets the last cell object in the row. |
| [getLastDataCell](#getlastdatacell)() | Gets the last non-blank cell in the row. |
| [getStyle](#getstyle)() | Gets the style of this row. |
| [hasCustomStyle](#hascustomstyle)() | Indicates whether this row has custom style settings(different from the default one inherited from workbook). |
| [isBlank](#isblank)() | Indicates whether the row contains any data |
| [isCollapsed](#iscollapsed)() | whether the row is collapsed |
| [isHeightMatched](#isheightmatched)() | Indicates whether the row height matches current default font setting of the workbook. True of this property also denotes the row height is "automatic" without custom height value set by user. |
| [isHidden](#ishidden)() | Indicates whether the row is hidden. |
| [iterator](#iterator)() | Gets the cells enumerator |
| [iterator](#iterator_1)(bool, bool) | Gets an enumerator that iterates cells through this row. |
| [setCollapsed](#setcollapsed)(bool) | whether the row is collapsed |
| [setGroupLevel](#setgrouplevel)(int) | Gets the group level of the row. |
| [setHeight](#setheight)(float) | Sets the row height in unit of Points. |
| [setHeightMatched](#setheightmatched)(bool) | Indicates whether the row height matches current default font setting of the workbook. True of this property also denotes the row height is "automatic" without custom height value set by user. |
| [setHidden](#sethidden)(bool) | Indicates whether the row is hidden. |
| [setStyle](#setstyle)(Style) | Sets the style of this row. |

### applyStyle(Style, StyleFlag) {#applystyle}

Applies formats for a whole row.

```python
def applyStyle(self, style : Style, flag : StyleFlag) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| style | Style | The style object which will be applied. |
| flag | StyleFlag | Flags which indicates applied formatting properties. |

**Returns:** None

### copySettings(Row, bool) {#copysettings}

Copy settings of row, such as style, height, visibility, ...etc.

```python
def copySettings(self, source : Row, checkStyle : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| source | Row | the source row whose settings will be copied to this one |
| checkStyle | bool | whether check and gather style. |

**Returns:** None

### equals(Any) {#equals}

Checks whether this object refers to the same row with another.

```python
def equals(self, obj : Any) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | Any | another object |

**Returns:** true if two objects refers to the same row.

### equals(Row) {#equals_1}

Checks whether this object refers to the same row with another row object.

```python
def equals(self, row : Row) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | Row | another row object |

**Returns:** true if two row objects refers to the same row.

### get(int) {#get}

Gets the cell.

```python
def get(self, column : int) -> Cell
```

| Parameter | Type | Description |
| --- | --- | --- |
| column | int | The column index |

**Returns:** [Cell](../../../asposecells.api/cell/)

### getCellByIndex(int) {#getcellbyindex}

Get the cell by specific index in the cells collection of this row.

```python
def getCellByIndex(self, index : int) -> Cell
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The index(position) of the cell in the cells collection of this row. |

**Returns:** The Cell object at given position.

### getCellOrNull(int) {#getcellornull}

Gets the cell or null in the specific index.

```python
def getCellOrNull(self, column : int) -> Cell
```

| Parameter | Type | Description |
| --- | --- | --- |
| column | int | The column index |

**Returns:** Returns the cell object if the cell exists. Or returns null if the cell object does not exist.

### getFirstCell() {#getfirstcell}

Gets the first cell object in the row.

```python
def getFirstCell(self) -> Cell
```

**Returns:** [Cell](../../../asposecells.api/cell/)

### getFirstDataCell() {#getfirstdatacell}

Gets the first non-blank cell in the row.

```python
def getFirstDataCell(self) -> Cell
```

**Returns:** [Cell](../../../asposecells.api/cell/)

### getGroupLevel() {#getgrouplevel}

Gets the group level of the row.

```python
def getGroupLevel(self) -> int
```

**Returns:** int

### getHeight() {#getheight}

Gets the row height in unit of Points.

```python
def getHeight(self) -> float
```

**Returns:** float

### getIndex() {#getindex}

Gets the index of this row.

```python
def getIndex(self) -> int
```

**Returns:** int

### getLastCell() {#getlastcell}

Gets the last cell object in the row.

```python
def getLastCell(self) -> Cell
```

**Returns:** [Cell](../../../asposecells.api/cell/)

### getLastDataCell() {#getlastdatacell}

Gets the last non-blank cell in the row.

```python
def getLastDataCell(self) -> Cell
```

**Returns:** [Cell](../../../asposecells.api/cell/)

### getStyle() {#getstyle}

Gets the style of this row.

```python
def getStyle(self) -> Style
```

**Returns:** [Style](../../../asposecells.api/style/)

### hasCustomStyle() {#hascustomstyle}

Indicates whether this row has custom style settings(different from the default one inherited from workbook).

```python
def hasCustomStyle(self) -> bool
```

**Returns:** bool

### isBlank() {#isblank}

Indicates whether the row contains any data

```python
def isBlank(self) -> bool
```

**Returns:** bool

### isCollapsed() {#iscollapsed}

whether the row is collapsed

```python
def isCollapsed(self) -> bool
```

**Returns:** bool

### isHeightMatched() {#isheightmatched}

Indicates whether the row height matches current default font setting of the workbook. True of this property also denotes the row height is "automatic" without custom height value set by user.

```python
def isHeightMatched(self) -> bool
```

**Returns:** bool

### isHidden() {#ishidden}

Indicates whether the row is hidden.

```python
def isHidden(self) -> bool
```

**Returns:** bool

### iterator() {#iterator}

Gets the cells enumerator

```python
def iterator(self) -> Iterator
```

**Returns:** [Iterator](https://docs.oracle.com/javase/8/docs/api/java/util/Iterator.html)

### iterator(bool, bool) {#iterator_1}

Gets an enumerator that iterates cells through this row.

```python
def iterator(self, reversed : bool, sync : bool) -> Iterator
```

| Parameter | Type | Description |
| --- | --- | --- |
| reversed | bool | whether enumerate cells in reversed order |
| sync | bool | whether the returned enumerator should check the modification of cells in this row |

**Returns:** The cells enumerator which will traverse all existing cells in this row.

### setCollapsed(bool) {#setcollapsed}

whether the row is collapsed

```python
def setCollapsed(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setGroupLevel(int) {#setgrouplevel}

Gets the group level of the row.

```python
def setGroupLevel(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setHeight(float) {#setheight}

Sets the row height in unit of Points.

```python
def setHeight(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setHeightMatched(bool) {#setheightmatched}

Indicates whether the row height matches current default font setting of the workbook. True of this property also denotes the row height is "automatic" without custom height value set by user.

```python
def setHeightMatched(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setHidden(bool) {#sethidden}

Indicates whether the row is hidden.

```python
def setHidden(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setStyle(Style) {#setstyle}

Sets the style of this row.

```python
def setStyle(self, style : Style) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| style | Style | the style to be used as the default style for cells in this row. |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

